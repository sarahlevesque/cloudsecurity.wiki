# Access Control Infrastructure
(~15 hours to implement through trial and error)


******
**(For detailed trial and error process please visit: [Docs Notes](https://docs.google.com/document/d/1ryFrxxTJS_Iy2HgAox5W6hS_gvgnpfGwHFQPgIrk8N0/edit?usp=sharing)**
**********




## Video of Site Usage (with edge cases):

https://github.com/user-attachments/assets/1f8f6708-af31-4e26-9754-6407b4781f08


## Login Page:
<img width="1440" alt="Screenshot 2024-08-15 at 10 42 30 AM" src="https://github.com/user-attachments/assets/947a300f-a88f-4c64-bd5c-76095ffcea84">

### How the system works:
* Admins, staff, and clients are all assigned a _public key (.pub)_ using SSH keys
* **3 buckets** in **S3** were created to store these 3 respective types of keys
* When the user logs in, they upload their public key to the website
* A _PHP script_ is used to process the file and encode it in base64 as a JSON object.
* The script sends this data to a **lambda function** via an **API Gateway URL**.
* If the key matches a key in any of the S3 buckets, the user is given access; else, they are denied.

### Examples of use:
Demonstrates that only public key files are supported:
<img width="1001" alt="Screenshot 2024-08-15 at 10 52 46 AM" src="https://github.com/user-attachments/assets/a8d17159-1029-4f8a-a88a-7b2bcb94f4fa">

Uploading key file and loading:
<img width="818" alt="Screenshot 2024-08-15 at 10 53 34 AM" src="https://github.com/user-attachments/assets/0130f3cc-62ad-4da6-a642-993fde5d98ed">

Followed by redirection to admin dashboard (because of admin key, clients would redirect to clients, etc):
<img width="600" alt="Screenshot 2024-08-15 at 10 56 19 AM" src="https://github.com/user-attachments/assets/594b7c25-2f0e-46b9-af11-a5a77cd5ca45">
(Note this is before the admin html was finalized, testing purposes)


## PHP Script:
```
<?php
// Debugging purposes
error_reporting(E_ALL);
ini_set('display_errors', 1);

if ($_SERVER['REQUEST_METHOD'] === 'POST') {
    // Check for file upload errors
    if (!isset($_FILES['keyfile']) || $_FILES['keyfile']['error'] !== UPLOAD_ERR_OK) {
        echo 'Error: File upload failed with error code ' . $_FILES['keyfile']['error'];
        exit;
    }

    $file = $_FILES['keyfile']['tmp_name'];
    $filename = $_FILES['keyfile']['name'];

    // Read the file content
    $fileContent = file_get_contents($file);
    if ($fileContent === false) {
        echo 'Error: Failed to read the uploaded file.';
        exit;
    }

    // Prepare the data for the POST request
    $postData = json_encode(array(
        'keyfile' => $filename,
        'content' => base64_encode($fileContent) // Encode the file content
    ));

    // Output the postData for debugging
    echo "Debug: Sending data to Lambda:<br>";
    echo "<pre>" . htmlspecialchars($postData) . "</pre>";

    // Initialize cURL
    $ch = curl_init();

    // API Gateway endpoint URL
    $url = 'https://ztjg3r1ybf.execute-api.us-east-1.amazonaws.com/deploy/keyverification';

    // Set cURL options
    curl_setopt($ch, CURLOPT_URL, $url);
    curl_setopt($ch, CURLOPT_RETURNTRANSFER, true);
    curl_setopt($ch, CURLOPT_POST, true);
    curl_setopt($ch, CURLOPT_POSTFIELDS, $postData);
    curl_setopt($ch, CURLOPT_HTTPHEADER, array('Content-Type: application/json'));

    // Execute the request
    $response = curl_exec($ch);

    // Get the HTTP status code
    $httpStatusCode = curl_getinfo($ch, CURLINFO_HTTP_CODE);

    // Check for cURL errors
    if (curl_errno($ch)) {
        echo 'Error: cURL request failed with error: ' . curl_error($ch);
        curl_close($ch);
        exit;
    }

    // Close cURL resource
    curl_close($ch);

    // Output the raw response for debugging
    echo "Debug: Raw response from Lambda:<br>";
    echo "<pre>" . htmlspecialchars($response) . "</pre>";

    // Process the response based on the HTTP status code
    if ($httpStatusCode === 302) {
        // Decode the response as JSON
        $responseData = json_decode($response, true);

        if (isset($responseData['headers']['Location'])) {
            // Redirect to the appropriate dashboard
            header('Location: ' . $responseData['headers']['Location']);
            exit;
        } else {
            echo 'Error: No Location header in the response.';
        }
    } elseif ($httpStatusCode === 200) {
        // Decode the response as JSON
        $responseData = json_decode($response, true);

        if (isset($responseData['redirect_url'])) {
            // Redirect based on the JSON response
            header('Location: ' . $responseData['redirect_url']);
            exit;
        } else {
            echo 'Error: ' . ($responseData['message'] ?? 'Unknown error.');
        }
    } else {
        echo 'Error: HTTP request failed with status code ' . $httpStatusCode . '. Response: ' . htmlspecialchars($response);
    }
} else {
    echo 'Invalid request method.';
}
?>
```

## API Gateway Configuration:
* Why an API Gateway?
** This was necessary to facilitate a connection and communication between our web server and AWS Lambda. This gateway allowed us to use HTTP methods to communicate with Lambda, which allowed us to send our POST method with our public key information.
<img width="1074" alt="Screenshot 2024-08-15 at 11 12 28 AM" src="https://github.com/user-attachments/assets/bd19db44-7dc9-477e-90e0-ca8c12d15b32">

## IAM Permission for S3 and Lambda
<img width="1142" alt="Screenshot 2024-08-15 at 11 14 19 AM" src="https://github.com/user-attachments/assets/8e4be023-9b40-4813-a5db-83eb0b69b106">


## AWS Lambda Function:
```Python
import json
import boto3
import logging
import base64

# boto allows python to communicate with AWS
s3 = boto3.client('s3')  

# set up logging services into cloudwatch to debug
logging.basicConfig(level=logging.INFO)
logger = logging.getLogger()

# function that receives keyfile name and contents and checks s3 bucket
def lambda_handler(event, context):
    # used for debugging 
    logger.info(f"Event: {json.dumps(event)}")

    try:
        # try to load the body the func gets into json format
        body = json.loads(event.get('body', '{}'))
    except json.JSONDecodeError:
        return {
            # couldn't get the json right
            'statusCode': 400,
            'body': json.dumps('Invalid JSON format.')
        }

    # extract keyfile and the content password from parsed body
    keyfile = body.get('keyfile')
    content = body.get('content')

    if not keyfile or not content:
        return {
            ## invalid formatting in body
            'statusCode': 400,
            'body': json.dumps('No file uploaded.')
        }

    # decode the content from base64 (change the ASCII text to its original binary data)
    # debugging process to just ensure the text is coming in the expected format
    try:
        decoded_content = base64.b64decode(content).decode('utf-8')
    except Exception as e:
        return {
            'statusCode': 500,
            'body': json.dumps(f'Error decoding content: {str(e)}')
        }
    ## testing to make sure its now finally the right format
    logger.info(f"Keyfile: {keyfile}")
    logger.info(f"Decoded Content: {decoded_content}")

    # all our buckets to check
    admin_bucket = 'lcadminkeys'
    staff_bucket = 'lcstaffkeys'
    client_bucket = 'lcclientkeys'

    buckets = {
        # buckets mapped to their redirect urls
        admin_bucket: 'http://54.83.232.114/admindashboard.html',
        staff_bucket: 'http://54.83.232.114/staffdashboard.html',
        client_bucket: 'http://54.83.232.114/clientdashboard.html'
    }

    # for every bucket, check the s3 bucket and compare its keys to the decoded key content
    for bucket_name, url in buckets.items():
        try:
            # fetch the stored bucket from S3
            response = s3.get_object(Bucket=bucket_name, Key=keyfile)
            stored_content = response['Body'].read().decode('utf-8')

            # compare the stored content with the decoded content
            # essentially comparing passkeys of both keys
            if stored_content.strip() == decoded_content.strip():
                logger.info(f"Redirecting to: {url}")
                # successful redirect
                return {
                    'statusCode': 200,
                    'headers': {
                        'Content-Type': 'application/json'
                    },
                    'body': json.dumps({
                        'message': 'Redirect',
                        'redirect_url': url
                    })
                }
        # edge case errors
        except s3.exceptions.NoSuchKey:
            continue
        except Exception as e:
            logger.error(f'Error accessing S3: {str(e)}')
            return {
                'statusCode': 500,
                'body': json.dumps(f'Error accessing S3: {str(e)}')
            }

    return {
        'statusCode': 404,
        'body': json.dumps('File not found.')
    }

```