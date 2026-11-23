# Automated Private-Server Backup Pipeline on AWS

A private EC2 application server that backs itself up to S3 on a schedule, cannot delete its own backups, and has every new backup recorded in an audit table automatically.

**Region:** Europe (London) `eu-west-2`
**Tag used on all resources:** `exam = project`

---

## Table of contents

1. [Overview](#overview)
2. [Architecture](#architecture)
3. [Design decisions](#design-decisions)
4. [Prerequisites](#prerequisites)
5. [Build guide](#build-guide)
6. [Verification](#verification)
7. [Problems encountered and fixes](#problems-encountered-and-fixes)
8. [Cost control and cleanup](#cost-control-and-cleanup)
9. [Possible improvements](#possible-improvements)
10. [Repository contents](#repository-contents)

---

## Overview

The pipeline meets four requirements:

| Requirement | How it is met |
|---|---|
| Server is private | App server sits in a private subnet with no public IP; only reachable via a bastion host |
| Server backs itself up automatically | `backup.sh` run by cron every 10 minutes |
| Server cannot delete old backups | IAM role allows only `s3:PutObject` on `backups/*` |
| Every backup is logged with no human involvement | S3 PUT event triggers a Lambda that writes a record to DynamoDB |

## Architecture

```
                         Internet
                            |
                     [Internet Gateway]
                            |
   +------------------ VPC 10.0.0.0/16 ---------------------------+
   |                                                               |
   |   Public subnet                  Private subnet               |
   |   +-----------------+  SSH(22)   +----------------------+     |
   |   | Bastion host    | ---------> | App server           |     |
   |   | (SSH from my IP)|            | no public IP         |     |
   |   +-----------------+            | data-generator (systemd)   |
   |                                  | backup.sh (cron)     |     |
   |                                  | IAM role: PutObject  |     |
   |                                  +----------+-----------+     |
   |                                             | HTTPS           |
   |                                   [S3 Gateway Endpoint]       |
   +---------------------------------------------+-----------------+
                                                 |
                                       +---------v----------+
                                       | S3 bucket          |
                                       | sem1-exam-project- |
                                       | bucket (private)   |
                                       | backups/           |
                                       +---------+----------+
                                                 | ObjectCreated:Put
                                                 | prefix: backups/
                                       +---------v----------+
                                       | Lambda (Python)    |
                                       +---------+----------+
                                                 | PutItem
                                       +---------v----------+
                                       | DynamoDB           |
                                       | table: backup-log  |
                                       +--------------------+
```

> Replace this diagram with a screenshot of your VPC resource map if you prefer: `![VPC resource map](docs/images/vpc-resource-map.png)`

## Design decisions

**Bastion host plus private subnet.** The app server has no route to the internet gateway and no public IP, so nothing on the internet can reach it directly. The bastion is the only way in, and its security group allows SSH from a single IP address, never `0.0.0.0/0`.

**Security group chaining.** The app server's security group allows port 22 only from the bastion's security group, not from an IP range.

**IAM role instead of access keys.** The instance receives short-lived credentials automatically. No access keys are stored on the server, so there is nothing to leak from disk.

**Least privilege.** The role allows one action on one prefix. Because IAM denies by default, `aws s3 rm` is refused.

**S3 Gateway VPC Endpoint instead of a NAT Gateway.** The endpoint gives the private subnet a route to S3 over the AWS network. It has no hourly charge and no data processing fee, while a NAT Gateway bills hourly. The NAT was created only temporarily to install software and deleted straight after.

**Event-driven audit trail.** An S3 event notification invokes Lambda on each upload. Lambda writes the record, so no one has to remember to log anything. The Lambda role is limited to `dynamodb:PutItem` on one table plus CloudWatch Logs.

## Prerequisites

- An AWS account and an IAM user with enough permissions (do not use the root user for the work)
- A budget alert configured before building anything
- Two EC2 key pairs (one for the bastion, one for the app server), stored locally and never committed to this repository
- SSH client with agent forwarding (`ssh -A`)

## Build guide

### 1. Storage and IAM

**S3 bucket:** `sem1-exam-project-bucket`, Block Public Access on, with a `backups/` prefix.

**IAM policy** (`app-server-backup-put-only`):

```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Action": "s3:PutObject",
    "Resource": "arn:aws:s3:::sem1-exam-project-bucket/backups/*"
  }]
}
```

**IAM role** `app-server-backup-role` (trusted entity: EC2) with only the policy above, attached to the app server as its instance profile.

### 2. Audit trail

**DynamoDB table:** `backup-log`, partition key `backup_id` (String), on-demand capacity.

**Lambda function** (Python), triggered by S3 PUT events on prefix `backups/`:

```python
import boto3, urllib.parse

table = boto3.resource("dynamodb").Table("backup-log")

def lambda_handler(event, context):
    for rec in event["Records"]:
        key = urllib.parse.unquote_plus(rec["s3"]["object"]["key"])
        table.put_item(Item={
            "backup_id": key,
            "size_bytes": rec["s3"]["object"]["size"],
            "uploaded_at": rec["eventTime"],
            "bucket": rec["s3"]["bucket"]["name"],
        })
    return {"statusCode": 200}
```

**Lambda execution role:** the basic CloudWatch Logs policy plus an inline policy:

```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Action": "dynamodb:PutItem",
    "Resource": "arn:aws:dynamodb:eu-west-2:<ACCOUNT_ID>:table/backup-log"
  }]
}
```

### 3. Network

| Component | Configuration |
|---|---|
| VPC | `10.0.0.0/16` |
| Public subnet | Route `0.0.0.0/0` to the Internet Gateway; auto-assign public IPv4 on |
| Private subnet | No internet route; auto-assign public IPv4 off |
| S3 Gateway Endpoint | `com.amazonaws.eu-west-2.s3`, attached to the private route table only |
| Bastion security group | Inbound SSH (22) from my IP only |
| App server security group | Inbound SSH (22) from the bastion's security group only |

**Temporary NAT Gateway:** created in the public subnet and routed from the private route table solely to install `unzip` and AWS CLI v2. Deleted immediately afterwards. The private route table then shows a `blackhole` route, which is expected.

### 4. Instances and SSH access

Both instances run Ubuntu 24.04 on a free-tier-eligible type. The app server has no public IP and the IAM role attached.

SSH to the app server through the bastion using agent forwarding, so no private key is ever copied onto the bastion:

```bash
ssh-add bastion-key.pem
ssh-add app-server-key.pem
ssh -A ubuntu@<bastion-public-ip>
# then, from the bastion:
ssh ubuntu@<app-server-private-ip>
```

### 5. Data generator service

`/etc/systemd/system/data-generator.service`:

```ini
[Unit]
Description=Data generator

[Service]
ExecStart=/bin/bash -c 'while true; do date >> /var/app/data/app.log; sleep 30; done'
Restart=always
RestartSec=5

[Install]
WantedBy=multi-user.target
```

```bash
sudo mkdir -p /var/app/data
sudo systemctl daemon-reload
sudo systemctl enable --now data-generator
```

`Restart=always` brings the service back if it stops, and `WantedBy=multi-user.target` starts it on boot.

### 6. Backup script

`/usr/local/bin/backup.sh` (make executable with `sudo chmod +x`):

```bash
#!/bin/bash
set -euo pipefail

BUCKET="sem1-exam-project-bucket"
TIMESTAMP=$(date +%Y-%m-%d-%H%M)
ARCHIVE="/tmp/backup-${TIMESTAMP}.tar.gz"
LOG="/var/log/backup.log"
export AWS_DEFAULT_REGION=eu-west-2

log() {
    echo "$(date '+%F %T') $1" >> "$LOG"
}

if tar -czf "$ARCHIVE" /var/app/data && /usr/local/bin/aws s3 cp "$ARCHIVE" "s3://$BUCKET/backups/"; then
    log "SUCCESS: uploaded $ARCHIVE to s3://$BUCKET/backups/"
    rm -f "$ARCHIVE"
else
    log "FAILURE: backup of /var/app/data failed"
    rm -f "$ARCHIVE"
    exit 1
fi
```

> Replace this block with the exact contents of your own `backup.sh` if it differs.

The `if` structure matters: with `set -e`, a bare failing command would end the script without writing a log line, so the check is wrapped in a conditional to record failures.

### 7. Schedule

Root's crontab (`sudo crontab -e`), because the script writes to `/var/log`:

```
*/10 * * * * /usr/local/bin/backup.sh
```

The IAM role still supplies the AWS permissions when cron runs the script as root.

## Verification

| Check | How to verify | Expected result |
|---|---|---|
| Server is private | EC2 console, instance details | No public IPv4 address |
| Service runs | `systemctl status data-generator` and `tail /var/app/data/app.log` | Active (running), new line every 30 seconds |
| Backups run on schedule | `cat /var/log/backup.log` | A `SUCCESS` line every 10 minutes |
| Backups land in S3 | S3 console, `backups/` | 3 or more `.tar.gz` files |
| Audit records exist | DynamoDB, Explore items | 3 or more records matching the S3 keys |
| Server cannot delete | `aws s3 rm s3://sem1-exam-project-bucket/backups/<file>` | `AccessDenied` |
| Endpoint works without NAT | `curl -m 5 https://example.com`, then run `backup.sh` | `curl` fails, backup still succeeds |
| Lambda ran cleanly | CloudWatch log group for the function | `START`, `END`, `REPORT`, no errors |

### Screenshots

Add your screenshots to `docs/images/` and link them here.

- ![VPC resource map and route tables](docs/images/a-vpc-route-tables.png)
- ![Security group rules](docs/images/b-security-groups.png)
- ![SSH hop through the bastion](docs/images/c-ssh-hop.png)
- ![Data generator status and log](docs/images/d-data-generator.png)
- ![crontab -l](docs/images/e-crontab.png)
- ![IAM role and attachment](docs/images/f-iam-role.png)
- ![Access Denied on delete](docs/images/g-access-denied.png)
- ![S3 listing and backup.log](docs/images/h-s3-and-log.png)
- ![DynamoDB records](docs/images/i-dynamodb.png)
- ![Lambda trigger, role and logs](docs/images/j-lambda.png)
- ![curl failing, backup succeeding](docs/images/k-after-nat.png)
- ![Budget alert and empty consoles](docs/images/l-cleanup.png)

## Problems encountered and fixes

| Problem | Cause | Fix |
|---|---|---|
| Lambda `Runtime.UserCodeSyntaxError` | Indentation was lost when the code was pasted | Re-pasted with correct indentation and clicked **Deploy** |
| Lambda `AccessDeniedException` on `PutItem` | Execution role had no DynamoDB permission | Added an inline policy allowing `dynamodb:PutItem` on the table |
| Lambda `ResourceNotFoundException` | Table was created with a different name than the code expects | Recreated the table as `backup-log` and reverted the policy ARN |
| Lambda `KeyError: 'Records'` | A manual test event had no S3 `Records` list | Tested with the S3 Put template and with real uploads |
| `systemd` "bad unit file setting" | `%` characters in `ExecStart` are treated as systemd specifiers | Used plain `date` (or `%%` to escape) |
| `No such file or directory` running the script | Used `./usr/local/bin/...` (relative) instead of `/usr/local/bin/...` | Used the absolute path |
| No Elastic IP to release after deleting the NAT | NAT was created with automatic EIP allocation, which AWS cleans up | Verified the Elastic IPs list was empty |

## Cost control and cleanup

- Budget alert created before any resources
- NAT Gateway existed only for the software install, then was deleted
- All resources shared the `exam = project` tag to make cleanup easy

Cleanup order (dependencies block deletion): Lambda, DynamoDB table, S3 bucket (emptied first), EC2 instances, key pairs, NAT Gateway and Elastic IPs, VPC endpoint, Internet Gateway (detach, then delete), security groups, route tables, subnets, VPC, IAM roles and policies, and finally the Lambda's CloudWatch log group, which is not deleted with the function.

## Possible improvements

- **S3 Versioning and Object Lock** so that even a compromised administrator cannot erase backups
- **Bucket policy with an explicit Deny** on delete actions
- **Lifecycle rules** to move older backups to cheaper storage classes and expire them
- **Encryption with KMS** and a restricted key policy
- **Alerting** (CloudWatch alarms or SNS) when a backup does not arrive on schedule
- **Systems Manager Session Manager** instead of a bastion host and SSH keys
- **Infrastructure as code** (Terraform or CloudFormation) so the whole environment is reproducible
- **Dead-letter queue** on the Lambda so failed audit writes are not lost

## Repository contents

```
.
├── README.md
├── scripts/
│   ├── backup.sh
│   └── data-generator.service
├── lambda/
│   └── lambda_function.py
├── iam/
│   ├── ec2-role-policy.json
│   └── lambda-dynamodb-policy.json
└── docs/
    └── images/
```

> **Security note:** never commit `.pem` files, access keys, or screenshots that reveal them. Redact account IDs and IP addresses where practical.

