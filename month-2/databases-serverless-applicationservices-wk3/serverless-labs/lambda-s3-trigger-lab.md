# S3-Triggered Lambda Function (AWS Lab)

A hands-on lab where uploading a file to an S3 bucket automatically triggers a Lambda function that reads the file's content type. It also documents an `AccessDenied` error I hit along the way and how I fixed it.

## What I learned

In serverless computing, a function needs a trigger to run. Here the trigger is an S3 upload event.

## Architecture

```
Upload file to S3 (1-lab-s3)
        |
        v
S3 event notification (All object create events)
        |
        v
Lambda function (my1-labfunction)
        |
        v
Reads the object and logs its content type to CloudWatch Logs
```

## Resources

| Resource | Name |
|---|---|
| S3 bucket | `1-lab-s3` |
| Lambda function | `my1-labfunction` |
| Execution role | Created during function creation (custom execution role) |
| Trigger | S3, event type: All object create events |

## Setup steps

### 1. Create the S3 bucket

- Create the bucket and note the region (the function must be in the same region as the bucket).
- Don't upload anything yet.

### 2. Create the Lambda function

1. Go to Lambda and choose **Create function**.
2. Set the function name and runtime.
3. Under the execution role, choose **Create a new role** and give it a name.
4. Under additional policies, tick **Use existing policy**, search for `s3` and select a read-only S3 policy. *(This is where I picked the wrong one. See [The error](#the-error) below.)*
5. Click **Create function**.

### 3. Add the code and deploy

```python
import json
import urllib.parse
import boto3

print('Loading function')

s3 = boto3.client('s3')


def lambda_handler(event, context):
    #print("Received event: " + json.dumps(event, indent=2))

    # Get the object from the event and show its content type
    bucket = event['Records'][0]['s3']['bucket']['name']
    key = urllib.parse.unquote_plus(event['Records'][0]['s3']['object']['key'], encoding='utf-8')
    try:
        response = s3.get_object(Bucket=bucket, Key=key)
        print("CONTENT TYPE: " + response['ContentType'])
        return response['ContentType']
    except Exception as e:
        print(e)
        print('Error getting object {} from bucket {}. Make sure they exist and your bucket is in the same region as this function.'.format(key, bucket))
        raise e
```

Paste the code and click **Deploy**.

### 4. Add the S3 trigger

1. Click **Add trigger** and choose **S3**.
2. Select the bucket created earlier (`1-lab-s3`).
3. Event type: **All object create events**.
4. Tick the acknowledgement about recursive invocations. This is safe here because the function only reads the object and doesn't write back to the same bucket.
5. Click **Add**. AWS configures the event notification on the bucket in the background.

### 5. Test it

1. Upload a file (I used an image) to the bucket.
2. In the function, open the **Monitor** tab.
3. Set the time range to custom, 3 minutes, to see near real-time metrics.
4. Click **View CloudWatch logs** and open the latest log stream.

## The error

The trigger fired and the function ran, but the logs showed:

```
AccessDenied: An error occurred (AccessDenied) when calling the GetObject operation:
User: arn:aws:sts::<account-id>:assumed-role/<role-name>/my1-labfunction is not authorized
to perform: s3:GetObject on resource: "arn:aws:s3:::1-lab-s3/<file-name>"
because no identity-based policy allows the s3:GetObject action
```

### What I tried first

I assumed the uploaded image was the problem and deleted it from the bucket. The error stayed the same. The file was never the issue.

### Root cause

When creating the execution role, I attached `AmazonS3FilesReadOnlyAccess` because it looked like a read-only S3 policy. It did not grant `s3:GetObject`, so the function's role had no permission to read objects from the bucket.

### The fix

1. Function **Configuration** tab, then **Edit execution role**, then **Edit role**.
2. Remove `AmazonS3FilesReadOnlyAccess`.
3. Attach `AmazonS3ReadOnlyAccess`.
4. Upload another image to the bucket.
5. Check the **Monitor** tab and CloudWatch Logs for the latest log stream. No errors.

## Key takeaways

- A Lambda function runs with its own **execution role** and can only do what that role allows.
- By default, a new role only gets basic CloudWatch Logs access. Anything else, like reading from S3, must be granted explicitly.
- Read the error message closely. It names the role, the action and the resource.
- Similar policy names can mean different things. Check what a policy actually allows before assuming.
- When a function fails with `AccessDenied`, check the role's permissions before blaming the input file.

## Possible improvement

`AmazonS3ReadOnlyAccess` allows read access to every bucket in the account. For anything beyond a lab, scope it to one bucket with a custom policy (least privilege):

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::1-lab-s3/*"
    }
  ]
}
```

## Screenshots

Add screenshots to a `/screenshots` folder and link them here (blur your AWS account ID first):

![Lambda function with S3 trigger](screenshots/lambda-s3-trigger.png)

![CloudWatch error log](screenshots/log-error.png)

![CloudWatch success log](screenshots/log-success.png)
