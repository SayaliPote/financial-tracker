import json

def lambda_handler(event, context):

    print("Event Received:", event)

    # S3 Trigger
    if 'Records' in event:
        for record in event['Records']:
            bucket = record['s3']['bucket']['name']
            file_name = record['s3']['object']['key']

            print("S3 Upload Detected")
            print("Bucket Name:", bucket)
            print("File Name:", file_name)

        return {
            'statusCode': 200,
            'body': json.dumps('S3 Trigger Executed Successfully!')
        }

    # HTTP API Trigger
    else:
        print("HTTP API Trigger Executed")

        return {
            'statusCode': 200,
            'body': json.dumps('Hello from Lambda HTTP Trigger!')
        }
