# Cloud security solution

## **Data Confidentiality at Rest**

We wanted to ensure the client and staff data was properly stored in a s3 bucket. Apart from s3's built-in automatic encrytion process, we added an extra layer of protection: session IDs. The staff role (managed by IAM) is allowed to create sessions, this generates a unique key ID that is encrypted and stored within the S3 bucket under a new subfolder called the sessionID. (If we knew the client ahead of time there would be an assummed process of encryption with the clients public key) The client who would obtain the session ID can only get the session key from the s3 bucket, and decrypt the key using that key to both encrypt and decrypt messages to the staff. The admin would be the only role with the ability to view all sessions. 

By employing session-based encryption in combination with AWS KMS and strict IAM policies, the solution ensures that sensitive data remains secure, even if access to the S3 bucket is compromised. The layered encryption approach guarantees that unauthorized users cannot access plaintext data without the appropriate decryption keys and permissions.

<img width="1271" alt="Screenshot 2024-08-27 at 2 09 51 AM" src="https://github.com/user-attachments/assets/57585ec5-5062-48b4-a040-ae2d546dcfc3">

What you see in the screenshot are session IDs created by the staff themselves :)

## **Session-Based Encryption**

We first created a s3 bucket meant for storing information on the chat. To further add to the confidentiality goal of this solution we restricted access to the public unless the condition that the key is a staff key or admin key (manually entered in the settings for configuring the s3 bucket. Furthermore, the keys that are being referenced are changed every year, to ensure protection. 

Session Creation by Staff: The staff role, managed by AWS IAM (Identity and Access Management), has exclusive permission to create sessions. When a session is initiated, a unique Session ID is generated.

<img width="1258" alt="Screenshot 2024-08-27 at 2 02 54 AM" src="https://github.com/user-attachments/assets/ff47310c-0cbb-4e25-8076-ea3e77b441fc">

As you can see in the image above, we created a unique policy that allows the staff to create and access s3 buckets (but only the ones that they have created -- this is to ensure that staff cannot access other message sessions created by other staff). This policy is used along with the lc-staff-lambda role for the lambda function to create session IDs. 

<img width="1163" alt="Screenshot 2024-08-27 at 2 16 15 AM" src="https://github.com/user-attachments/assets/3a1620e0-c8f1-47c1-9689-f395126178d8">

This lambda function uses an API gateway attached to the HTML javascript functions that await the staff to click the button. (It is important to note in this scenario we used Open when creating the API Gateway for ease of access, while JWT Authorizers like OAuth would be more efficient, it seemed best to use this approach as we intended to use the network for verification.

<img width="1282" alt="Screenshot 2024-08-27 at 2 19 08 AM" src="https://github.com/user-attachments/assets/2554518d-dbbe-40e2-b7ce-a3fa1ce3ac21">

Now if we inspect inside this bucket we can see that the encrypted data (helpful for finding out if the key works) as well as the encryption key for the session (this would only be accessible to the staff who created it and the admin but it would be better to store the session keys in a separate database -- this is just for demonstration purposes to showcase the APIs successful functionality)

NEXT, its the client's turn, since this project aims to solve data confidentiality at rest, the process of transfer for how the client receives the session ID is irrelevant, let's assume its safety measures to be sufficient. Attached to the lc-client-role is the policy that allows the client to GET objects but not create objects. (This is the read-only level of limitation to ensure the client cannot interfere with the s3 bucket and doesn't have access to upload or store anything in the database only to pull and retrieve the session key)

<img width="1290" alt="Screenshot 2024-08-27 at 2 26 41 AM" src="https://github.com/user-attachments/assets/a4a75177-73ef-410e-9ca8-ec3662449818">

Now if we take a look at the function that uses this role we can successfully retrieve the key from the s3 database and return it in this test case. But in the case of the API function, the client would type in the session ID and prompt the fetch-session-ID lambda function. 

<img width="1150" alt="Screenshot 2024-08-27 at 2 30 54 AM" src="https://github.com/user-attachments/assets/5fc4a939-2458-4851-97b0-a1c94c3fff11">

The result returns what looks like Base64 Encoding which is where things get veeeeeeerrrrrryyyyy tricky. 
Amazon's KMS allows us to encrypt and decrypt using direct keys _however it will not_ allow us to use decrypted keys to encrypt or decrypt messages. This would mean we would have to use a third party library ...

...
...
...

Now at this point, we have established what exact encryption method we are using to store the data in each table, each file under the session ID that is uploaded is encrypted using a unique session ID that only the client can create. Since we have ensured the data at rest is successfully encrypted at this point, we spent more time adding layers to this process, by tampering with more AWS services. 

 









