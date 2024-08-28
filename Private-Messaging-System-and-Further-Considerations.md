* _Note we did not fully develop this software, we focused our efforts into securing this type of software and its messages at rest and in transit. We designed the software and outline here how we would fully design it for optimal security, however, due to the project time constraints we did not fully implement the software._*

# Design of our Messaging System

https://github.com/user-attachments/assets/d9d334dc-9ad5-41d0-9a58-7ad7712fbe93

## Security Layers
- As documented in our access control and milestone 4 wiki pages, there are two layers of security to access the messaging software. 
### Layers
- IAM Roles and SSH keys to access user dashboards
- KMS keys to initiate messaging sessions

### Dashboard Page Design: (software not fully implemented)
<img width="1440" alt="Screenshot 2024-08-27 at 8 44 50 PM" src="https://github.com/user-attachments/assets/1b393851-ee31-404f-b07c-39030b8c7d3f">
- This is the view of the admin and staff dashboard. For security reasons, staff and admin of the company are the only people that are able to host these sessions (the client dashboard only has a button to join sessions)
- Admin are the only people who can add new clients to the S3 bucket and allow them access to the site. If a client is permitted by the company, they would be sent an encrypted pub key file and decrypt it on their end for use (in an ideal world, we did not have time to implement this part). 

## Messaging System 
<img width="1440" alt="Screenshot 2024-08-27 at 8 49 17 PM" src="https://github.com/user-attachments/assets/104d7d5d-cd1c-459a-a956-51224ca476cb">
The design of our software involved a php script for creating new sessions, in which a new html script would be generated for each new session with a unique link to access the private messaging session. This link would have been (with more time for software development) privately encrypted and sent to the client so they could access this WebSocket server we tried to implement with node.js (see bottom of page for the code script we used. 

- As software development was not a major component of our project, we focused our energies on how the encryption and decryption of our messaging would work, implemented by the software using an API gateway. 

- To see how we secured this proposed software, see the _Milestone 4_ page

## API Gateway Configuration

<img width="1284" alt="Screenshot 2024-08-27 at 10 10 46 PM" src="https://github.com/user-attachments/assets/55205cd9-e0b5-42dd-a0cb-49ccea5b82e2">

## IAM Permission for S3 and Lambda

<img width="1291" alt="Screenshot 2024-08-27 at 10 11 40 PM" src="https://github.com/user-attachments/assets/bac9db9c-6ad6-4aed-8b65-5727b0254c01">

## Create Session (Staff Side) Lambda Function
```python
import json
import boto3
import base64
import uuid

def lambda_handler(event, context):
    # Initialize Boto3 clients for KMS and S3
    kms_client = boto3.client('kms')
    s3_client = boto3.client('s3')

    # Generate a unique session ID
    session_id = str(uuid.uuid4())

    # Generate a new data key using KMS
    kms_key_id = 'arn:aws:kms:us-east-1:219568053538:key/5cd54195-0e62-44ff-ba6d-703d9aae8a9c'
    response = kms_client.generate_data_key(KeyId=kms_key_id, KeySpec='AES_256')

    # Get the plaintext and ciphertext versions of the key
    plaintext_key = response['Plaintext']
    ciphertext_key = response['CiphertextBlob']

    # Encrypt some data using KMS 
    data_to_encrypt = "Your secret message goes here"
    encrypted_data = kms_client.encrypt(
        KeyId=kms_key_id,
        Plaintext=data_to_encrypt
    )['CiphertextBlob']

    # Store the encrypted session key and data in S3
    bucket_name = 'lc-message-sessions'
    s3_key = f'{session_id}/encrypted-session-key'
    s3_client.put_object(
        Bucket=bucket_name,
        Key=s3_key,
        Body=ciphertext_key,
        ServerSideEncryption='aws:kms',
        SSEKMSKeyId=kms_key_id
    )

    encrypted_data_s3_key = f'{session_id}/encrypted-data'
    s3_client.put_object(
        Bucket=bucket_name,
        Key=encrypted_data_s3_key,
        Body=encrypted_data,
        ServerSideEncryption='aws:kms',
        SSEKMSKeyId=kms_key_id
    )

    return {
        'statusCode': 200,
        'body': json.dumps({
            'message': 'Session key generated, data encrypted, and stored successfully',
            'session_id': session_id,
            'encrypted_data_s3_key': encrypted_data_s3_key
        })
    }

def decrypt_data(ciphertext_blob):
    kms_client = boto3.client('kms')
    decrypted_data = kms_client.decrypt(CiphertextBlob=ciphertext_blob)
    return decrypted_data['Plaintext'].decode('utf-8')
```

## API Gateway Configuration

<img width="1283" alt="Screenshot 2024-08-27 at 10 15 57 PM" src="https://github.com/user-attachments/assets/bebc2c10-0cfb-46f8-bce4-edeaa9b82141">

## IAM Permission for S3 and Lambda

<img width="1284" alt="Screenshot 2024-08-27 at 10 15 17 PM" src="https://github.com/user-attachments/assets/8bbaa1fd-fd68-4484-b879-953f4bf2aa60">

## Fetch Session ID (Client Side) Lambda Function
```python
import boto3
import base64

def get_encrypted_session_key(bucket_name, session_id, s3_key):
    # Initialize the S3 client
    s3_client = boto3.client('s3')

    # Download the encrypted session key from S3
    response = s3_client.get_object(Bucket=bucket_name, Key=s3_key)
    encrypted_session_key = response['Body'].read()
    return encrypted_session_key

def decrypt_session_key(encrypted_session_key):
    kms_client = boto3.client('kms')
    response = kms_client.decrypt(CiphertextBlob=encrypted_session_key)
    decrypted_key = response['Plaintext']
    return decrypted_key

def lambda_handler(event, context):
    bucket_name = event['bucket_name']
    session_id = event['session_id']
    s3_key = event['s3_key']

    # Get the encrypted session key
    encrypted_session_key = get_encrypted_session_key(bucket_name, session_id, s3_key)

    # Decrypt the session key
    decrypted_key = decrypt_session_key(encrypted_session_key)

    # Base64 encode the decrypted key before returning
    base64_encoded_key = base64.b64encode(decrypted_key).decode('utf-8')

    return {
        'statusCode': 200,
        'decrypted_key': base64_encoded_key
    }
```

## Encrypt and Decrypt Lambda Functions

One thing I would like to note is that initially, these lambda functions did work in a test s3 bucket as you can see in the screenshot below

<img width="1283" alt="Screenshot 2024-08-27 at 10 03 22 PM" src="https://github.com/user-attachments/assets/1e61f643-7d8c-452d-a7f7-86502d5b4312">

But as we migrated environments there were lots of policy changes we had to fix that would cause the function to fail do to denial of access, but we know our functions work through previous testing, so linked below are the lambda functions.

Encrypt Keys for storage in S3 Bucket

```python
import json
import boto3
import base64

def lambda_handler(event, context):
    try:
        # Extract parameters from event
        symmetric_key_id = event['symmetric_key_id']
        plaintext = event['plaintext']
        bucket_name = event['bucket']
        object_key = event['key']

        # Create a KMS client
        kms_client = boto3.client('kms')

        # Encrypt the data using the symmetric KMS key
        encrypted_response = kms_client.encrypt(
            KeyId=symmetric_key_id,  # Symmetric KMS Key ID
            Plaintext=plaintext.encode('utf-8'),  # Encode plaintext as bytes
            EncryptionAlgorithm='SYMMETRIC_DEFAULT'  # Default symmetric encryption algorithm
        )

        encrypted_data = encrypted_response['CiphertextBlob']

        # Encode the binary data as a base64 string for safe storage
        encrypted_data_base64 = base64.b64encode(encrypted_data).decode('utf-8')

        # Create an S3 client
        s3_client = boto3.client('s3')

        # Upload the encrypted data to S3
        s3_client.put_object(
            Bucket=bucket_name,
            Key=object_key,
            Body=encrypted_data_base64
        )

        return {
            'statusCode': 200,
            'body': json.dumps({
                'message': 'Text encrypted and stored successfully'
            })
        }

    except Exception as e:
        return {
            'statusCode': 500,
            'body': json.dumps(f'Error: {str(e)}')
        }
```

Decrypt Function using the KMS upon retrieval

```python
import json
import boto3
import base64

def lambda_handler(event, context):
    try:
        # Extract parameters from event
        bucket_name = event['bucket_name']
        object_key = event['key']
        symmetric_key_id = event['symmetric_key_id']

        # Create S3 client to fetch the encrypted data
        s3_client = boto3.client('s3')
        s3_object = s3_client.get_object(Bucket=bucket_name, Key=object_key)
        encrypted_data_base64 = s3_object['Body'].read().decode('utf-8')

        # Decode the base64-encoded encrypted data
        encrypted_data = base64.b64decode(encrypted_data_base64)

        # Create KMS client to decrypt the data
        kms_client = boto3.client('kms')

        # Decrypt the data using KMS
        decrypt_response = kms_client.decrypt(
            KeyId=symmetric_key_id,  # Symmetric KMS Key ID
            CiphertextBlob=encrypted_data
        )

        # Extract the decrypted plaintext
        plaintext = decrypt_response['Plaintext'].decode('utf-8')

        return {
            'statusCode': 200,
            'body': json.dumps({
                'decrypted_data': plaintext  # Return the decrypted plaintext data
            })
        }

    except Exception as e:
        return {
            'statusCode': 500,
            'body': json.dumps(f'Error: {str(e)}')
        }
```

## PHP Script to Create Sessions 
We did not have time to successfully connect this to our lambda function and make it work, we tried but could not make it work. Thus, in theory it would have this functionality.

- This script creates a new html file for each user that clicks to host a new session, allowing for unique and secure messaging sessions:
```
<?php
// generate a unique ID for the user
$userId = uniqid('user_', true);

// sessions dir
$directory = 'sessions/';

// create the directory if it doesn't exist
if (!is_dir($directory)) {
    mkdir($directory, 0777, true);
}
$userPage = $directory . $userId . '.html';

// template for users private sessions (recreated with each use)
$userPageContent = "
<!DOCTYPE html>
<html lang='en'>
<head>
    <meta charset='UTF-8'>
    <meta name='viewport' content='width=device-width, initial-scale=1.0'>
    <title>Messaging Session - $userId</title>
    <link rel='stylesheet' href='../styles.css'>
    <style>
        .message-container {
            max-width: 600px;
            margin: 0 auto;
            padding: 20px;
            border: 1px solid #ccc;
            border-radius: 10px;
            background-color: #f9f9f9;
        }
        .chat-window {
            height: 300px;
            border: 1px solid #ccc;
            padding: 10px;
            overflow-y: scroll;
            background-color: #fff;
            border-radius: 5px;
            margin-bottom: 10px;
        }
        .message {
            margin-bottom: 5px;
        }
        #message-input {
            width: calc(100% - 80px);
            padding: 10px;
            border: 1px solid #ccc;
            border-radius: 5px;
            margin-right: 10px;
        }
        #send-button {
            padding: 10px 20px;
            border: none;
            border-radius: 5px;
            background-color: #4CAF50;
            color: #fff;
            cursor: pointer;
        }
        #send-button:hover {
            background-color: #45a049;
        }
    </style>
</head>
<body>
    <div class='message-container'>
        <h1>Welcome, $userId</h1>
        <div id='chat-window' class='chat-window'></div>
        <input type='text' id='message-input' placeholder='Type your message...'>
        <button id='send-button'>Send</button>
    </div>

    <script>
        // initialize WebSocket connection
        const ws = new WebSocket('ws://localhost:8080');
        // WE WOULD HAVE LIKED TO HAVE MORE CONNECT WITH LAMBDA HERE (ran out of time in debugging this issue)

        // when WebSocket connection is established
        ws.onopen = () => {
            console.log('Connected to WebSocket server');
            ws.send('$userId has joined the chat.');
        };

        // When a message is received from the WebSocket server
        ws.onmessage = (event) => {
            const chatWindow = document.getElementById('chat-window');
            const message = document.createElement('div');
            message.className = 'message';
            message.textContent = event.data;
            chatWindow.appendChild(message);
            chatWindow.scrollTop = chatWindow.scrollHeight; // Auto-scroll to the bottom
        };

        // when the send button is clicked
        document.getElementById('send-button').addEventListener('click', () => {
            const input = document.getElementById('message-input');
            const message = input.value;
            if (message) {
                ws.send('$userId: ' + message);
                input.value = '';
            }
        // WE WOULD HAVE LIKED TO HAVE MORE CONNECT WITH LAMBDA HERE (ran out of time in debugging this issue)

        });

        // when the Enter key is pressed in the input field
        document.getElementById('message-input').addEventListener('keyup', (event) => {
            if (event.key === 'Enter') {
                document.getElementById('send-button').click();
            }
        });

        // handle  connection close
        ws.onclose = () => {
            const chatWindow = document.getElementById('chat-window');
            const message = document.createElement('div');
            message.className = 'message';
            message.textContent = 'Connection closed.';
            chatWindow.appendChild(message);
            chatWindow.scrollTop = chatWindow.scrollHeight;
        };

        // handle the socket errors
        ws.onerror = (error) => {
            console.error('WebSocket error:', error);
        };
    </script>
</body>
</html>
";

// create the HTML file for the users
file_put_contents($userPage, $userPageContent);

// redirects the user to their specific messaging page crated for them
header('Location: ' . $userPage);
exit();
?>
``` 

## Secure Software Implementations: Other Factors We Would Want to Consider if We Fully Implemented the Software

- URL Masking: We would want to have added more URL masking to secure the html pages when being privately accessed by our users. For example, URLs like "http://54.83.232.114/sessions/user_66ce74068e0e93.27883626.html" are dangerous because they use the users information as a local host in creating the html file, and thus can be used to gain access to the messaging dashboard. We would have masked these and potentially used a php script to redirect them, shortening the URL and increasing its defense.

- Session Expiry: We would have liked to implement an automatic session expiry and cleanup for all inactive sessions

- Full User Role Permissions: We would have liked to ensure that only admin and staff in the S3 buckets could access the lambda function to create new sessions with clients.

- Data Integrity in Transit: We would love to see software that examines the integrity of the messages in transit to ensure they have not been tampered with or injected with malware.

- Disaster Recovery Plan: With more time, we would have loved to design a complete disaster recovery plan in the event of a risk event by an attacker. We would have fully considered and examined the potential risks. We would have planned our responses in the event that our extensive logging and incident identification detected an attack. For our project, we did ensure that if an unauthorized user tries to call our API route more than twice, on top of our other security measures, they are banned; however, we would have loved to have more time to strengthen these levels even further, maybe even with a system that notifies our companies admin.

- Session Timeout: We would have liked to cap our sessions to a one hour timer, with an option for staff to reinsert their pub keys to extend the session, for security purposes.

- Penetration Testing or Fuzz Testing: We learned about this in our software development course (COSC 50) and we had talked about to test edge cases and secure access to our software. We would have loved to find a way to fuzz test our access control and test all kinds of unauthorized and malicious script into our pub/ssh files to try to break our software.



