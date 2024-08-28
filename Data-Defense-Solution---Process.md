# Cloud security solution

## **Data Confidentiality at Rest**
(~15-16 hours to implement through trial and error)

We wanted to ensure the client and staff data was properly stored in a s3 bucket. Apart from s3's built-in automatic encrytion process, we added an extra layer of protection: session IDs. The staff role (managed by IAM) is allowed to create sessions, this generates a unique key ID that is encrypted and stored within the S3 bucket under a new subfolder called the sessionID. (If we knew the client ahead of time there would be an assummed process of encryption with the clients public key) The client who would obtain the session ID can only get the session key from the s3 bucket, and decrypt the key using that key to both encrypt and decrypt messages to the staff. The admin would be the only role with the ability to view all sessions. 

By employing session-based encryption in combination with AWS KMS and strict IAM policies, the solution ensures that sensitive data remains secure, even if access to the S3 bucket is compromised. The layered encryption approach guarantees that unauthorized users cannot access plaintext data without the appropriate decryption keys and permissions.

<img width="1271" alt="Screenshot 2024-08-27 at 2 09 51 AM" src="https://github.com/user-attachments/assets/57585ec5-5062-48b4-a040-ae2d546dcfc3">

What you see in the screenshot are session IDs created by the staff themselves :)

## **Session-Based Encryption**

We first created a s3 bucket meant for storing information on the chat. To add to the confidentiality goal of this solution we restricted access to the public unless the condition that the key is a staff key or admin key (manually entered in the settings for configuring the s3 bucket). Furthermore, the keys that are being referenced are changed every year, to ensure protection. 

Session Creation by Staff: The staff role, managed by AWS IAM (Identity and Access Management), has exclusive permission to create sessions. When a session is initiated, a unique Session ID is generated.

<img width="1258" alt="Screenshot 2024-08-27 at 2 02 54 AM" src="https://github.com/user-attachments/assets/ff47310c-0cbb-4e25-8076-ea3e77b441fc">

As you can see in the image above, we created a unique policy that allows the staff to create and access s3 buckets (but only the ones that they have created -- this is to ensure that staff cannot access other message sessions created by other staff). This policy is used along with the lc-staff-lambda role for the lambda function to create session IDs. 

<img width="1163" alt="Screenshot 2024-08-27 at 2 16 15 AM" src="https://github.com/user-attachments/assets/3a1620e0-c8f1-47c1-9689-f395126178d8">

This lambda function uses an API gateway attached to the HTML javascript functions that await the staff to click the button. (It is important to note in this scenario we used Open when creating the API Gateway for ease of access, while JWT Authorizers like OAuth would be more efficient, it seemed best to use this approach as we intended to use the network for verification.

<img width="1282" alt="Screenshot 2024-08-27 at 2 19 08 AM" src="https://github.com/user-attachments/assets/2554518d-dbbe-40e2-b7ce-a3fa1ce3ac21">

Now if we inspect inside this bucket we can see that the encrypted data (helpful for finding out if the key works) as well as the encryption key for the session (this would only be accessible to the staff who created it and the admin but it would be better to store the session keys in a separate database, the use of AWS Secrets Manager would have been worth exploring -- this is just for demonstration purposes to showcase the APIs successful functionality)

NEXT, its the client's turn, since this project aims to solve data confidentiality at rest, the process of transfer for how the client receives the session ID is irrelevant, let's assume its safety measures to be sufficient. Attached to the lc-client-role is the policy that allows the client to GET objects but not create objects. (This is the read-only level of limitation to ensure the client cannot interfere with the s3 bucket and doesn't have access to upload or store anything in the database only to pull and retrieve the session key)

<img width="1290" alt="Screenshot 2024-08-27 at 2 26 41 AM" src="https://github.com/user-attachments/assets/a4a75177-73ef-410e-9ca8-ec3662449818">

Now if we take a look at the function that uses this role we can successfully retrieve the key from the s3 database and return it in this test case. But in the case of the API function, the client would type in the session ID and prompt the fetch-session-ID lambda function. 

<img width="1150" alt="Screenshot 2024-08-27 at 2 30 54 AM" src="https://github.com/user-attachments/assets/5fc4a939-2458-4851-97b0-a1c94c3fff11">

The result returns what looks like Base64 Encoding which is where things get veeeeeeerrrrrryyyyy tricky. 
Amazon's KMS allows us to encrypt and decrypt using direct keys _however it will not_ allow us to use decrypted keys to encrypt or decrypt messages as this is now considered user provided. This would mean we would have to use a third-party library that allows us to use a decrypted KMS key like Cryptography. 

When trying to use this library in an AWS Lambda function, you need to package it along with your Lambda function code. AWS Lambda does not come with third-party libraries like cryptography pre-installed, so you must include these dependencies in the deployment package. So I opened my terminal and first created a virtual environment. Within that virtual environment, I installed cryptography successfully, then I made a directory called lambda package and made a lambda function py script within that directory, as well as copy the python's cryptography packages into the folder. 

<img width="1048" alt="Screenshot 2024-08-27 at 3 27 52 AM" src="https://github.com/user-attachments/assets/1cd3e8a3-c596-4787-a62d-10877d0194c3">

This folder is then compressed and uploaded within the AWS Lambda function, completely replacing the prior scripting (this is important). This process took a large chunk of time as Amazon doesn't allow inline script editing for imported packages so I have to rezip the file every time I make a change that is not guaranteed to work. 

<img width="1095" alt="Screenshot 2024-08-27 at 3 34 29 AM" src="https://github.com/user-attachments/assets/3748b435-559d-40d0-b4d3-06aca28a469e">

Another thing I would like to note is that this is the most important lesson of version control, I learned from my mistake as well as other people online. Since there is a lack of versioning on my function, I can't replace the script with one that allows inline editing unless I have a small enough script that works, it doesn't let me revert because it's unsure what that is as this (the uploaded zip) is the new default. So I either delete this function and create a new one without the dependencies essentially starting over or I can continue this loop of trial and error with extended repackaging in-betweens. 

I think for the sake of this project goal, we assume that since the client can retrieve the key successfully (especially in a possible scenario where the client is known ahead of time and the key is encrypted before being stored in the s3 bucket using the clients public key -- further ensuring security) that through KMS key decryption, we would use a third party decryption/encryption process to now send messages securely to the staff.

## **Additional Secure Layers**

Now at this point, we have established what exact encryption method we are using to store the data in each table, each file under the session ID that is uploaded is encrypted using a unique session ID that only the client can create. Since we have ensured the data at rest is successfully encrypted at this point, we spent more time adding layers to this process, by tampering with more AWS services. 

## **AWS Cloudwatch**

We decided to use AWS Cloudwatch and AWS Cloudtrail together as one serves the purpose of logging activity to a database and the other serves as a monitoring application for anomaly detection. 

We first set up a trail in the AWS Cloudtrail dashboard to monitor all S3 activity, this means that whenever activity is documented, not only is it stored in a separate encrypted s3 bucket but also sends its logs to Cloudwatch for it to monitor the traffic to the s3 bucket.

<img width="801" alt="Screenshot 2024-08-27 at 6 24 17 PM" src="https://github.com/user-attachments/assets/edf2d78f-facc-4218-9379-e918e53385d5">

If we examine the s3 bucket where this data is stored we can see our cloud trail log file for accessing aws. 

<img width="1272" alt="Screenshot 2024-08-27 at 6 32 19 PM" src="https://github.com/user-attachments/assets/b2c77485-e5eb-44f0-976a-64b13a722529">

Now on Cloudwatch, I made a log group meant to trigger alarms based on several cases.

<img width="1301" alt="Screenshot 2024-08-27 at 6 47 52 PM" src="https://github.com/user-attachments/assets/7af43284-a1a6-427c-844f-0d9051d91566">

## Several Metric Filters that are connected to a Cloudwatch Alarm

**Unauthorized API Calls:** This case deals with scenarios where the API call was denied due to insufficient permissions

**IAM Role Change:** This case deals with changes to IAM policies, including adding or deleting inline policies.

**Changing Cloudwatch Logging Protocol (Delete/Update/Stop):** This case tracks changes to CloudTrail configuration, such as stopping the logging, deleting, or updating the trail.

**Deleting Keys:** This case detects when a KMS key is scheduled for deletion, which could be a critical action.

**Bucket Deletion:** This case detects changes to S3 bucket policies, including the creation or deletion of policies.

**Unauthorized User:** This case deals with EC2 instances that are launched by entities other than IAM users, which might indicate suspicious activity.

<img width="1319" alt="Screenshot 2024-08-27 at 8 48 09 PM" src="https://github.com/user-attachments/assets/076d13b2-478c-4086-b57f-678e1eeb343a">

Now whenever our alarms are triggered we can potentially have lambda functions to handle the confidentiality protocol, whether its moving the data to a new location or shutting down the s3 bucket, we set the conditions in place for future scenarios of a more fleshed out system to handle the anomalies. This is all connected to the dashboard that showcases all the alarms when examining up close. 

![image](https://github.com/user-attachments/assets/3c33c920-eeae-475a-a606-d02ee1d02692)

Additionally we toggled on the Anomaly detection that uses machine learning to filter out suspicious messages that we arent used to seeing, that way in scenarios where there are clauses we failed to consider we are able to catch the new data log ahead of time and think of an effective prevention solution. 

## **Amazon GuardDuty**

Amazon GuardDuty would also help in this scenario using AI trained monitoring techniques and threat detection, while it functions similarly to Cloudtrails alarms, but it differs with a focus on the files being uploaded them selves. So while our protect gaurantees the confidentiality of data at rest it should also monitor the files themselves for any malware attachments that can pose as a potential threat. 

It does this with scans and attach tags to the s3 uploads, so in a more efficient sense before any file is retrieved for the client or the staff, it will check for the tags like _NO THREAT DETECTED_

<img width="880" alt="Screenshot 2024-08-27 at 9 20 00 PM" src="https://github.com/user-attachments/assets/89206c25-6b86-4169-9fad-9a0c08b90bfc">

Ideally, it would have been beneficial to get this system working, we could not have enough time to implement and verify file contents. But essentially it would operate as an extra layer to the Cloudtrail detection protocols.

## **Additional Thoughts and More Lessons Learned**

Originally we had the certificate management idea to verify the staff in the system, but then eventually moved on to using KMS for this process. Before we figured out we could encode and decode files with the session ID generated by the staff, there were lambda functions for the client, admin, and staff. 

Each role had their own key (using AWS KMS) which would be used to decrypt and encrypt the messages before uploading it to the s3 bucket. 

### IAM Role
<img width="1302" alt="Screenshot 2024-08-27 at 10 55 34 PM" src="https://github.com/user-attachments/assets/8c11b6cb-e849-4b1d-bcb9-4a9c04230c43">

### Lambda Function

```python
import json
import boto3
import base64

def lambda_handler(event, context):
    try:
        # Extract parameters from event
        asymm_key_id = event['asymmetric_key_id']
        symm_key_id = event['symmetric_key_id']
        bucket_name = event['bucket_name']
        s3_key = 'encrypted-symmetric-key'  # The S3 key (path) for storing the encrypted symmetric key

        # Create a KMS client
        kms_client = boto3.client('kms')
        s3_client = boto3.client('s3')

        # Generate a symmetric data key
        response = kms_client.generate_data_key(
            KeyId=symm_key_id,  # Symmetric KMS Key ID
            KeySpec='AES_256'
        )
        
        symmetric_key_plaintext = response['Plaintext']  # The plaintext symmetric key
        encrypted_symmetric_key = response['CiphertextBlob']  # Encrypted symmetric key

        # Encrypt the symmetric key using the RSA key
        encrypted_symmetric_key_response = kms_client.encrypt(
            KeyId=asymm_key_id,  # Asymmetric KMS Key ID
            Plaintext=symmetric_key_plaintext,
            EncryptionAlgorithm='RSAES_OAEP_SHA_256'  # Specify the encryption algorithm
        )
        
        encrypted_symmetric_key_for_storage = encrypted_symmetric_key_response['CiphertextBlob']
        
        # Encode the binary data as a base64 string for safe transport
        encrypted_symmetric_key_base64 = base64.b64encode(encrypted_symmetric_key_for_storage).decode('utf-8')

        # Store the encrypted symmetric key in S3
        s3_client.put_object(
            Bucket=bucket_name,
            Key=s3_key,  # The path (key) where the encrypted symmetric key will be stored
            Body=encrypted_symmetric_key_base64  # Store base64-encoded data
        )
        
        return {
            'statusCode': 200,
            'body': json.dumps('Key encrypted and stored successfully')
        }
    
    except Exception as e:
        return {
            'statusCode': 500,
            'body': json.dumps(f'Error: {str(e)}')
        }

```

### S3 Bucket Results

Client
<img width="1294" alt="Screenshot 2024-08-27 at 11 04 18 PM" src="https://github.com/user-attachments/assets/5187f35c-3989-4b61-a48b-f329ce3e6606">

Staff
<img width="1283" alt="Screenshot 2024-08-27 at 11 04 46 PM" src="https://github.com/user-attachments/assets/dd85848d-dc71-48ca-bbc5-af6af2e95b82">

Admin
<img width="1289" alt="Screenshot 2024-08-27 at 11 05 00 PM" src="https://github.com/user-attachments/assets/eeeed938-f2b3-4a5a-866f-69170d1583e3">

Where this process failed, is that we realized that that these keys are more long term while session keys are typically generated for short-lived sessions, which reduces the risk associated with key exposure. If a session key is compromised, only the data from that specific session is at risk, rather than all communications. 











