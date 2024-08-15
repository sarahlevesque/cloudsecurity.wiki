# Access Control Infrastructure

(For detailed trial and error process please visit: [Docs Notes](https://docs.google.com/document/d/1ryFrxxTJS_Iy2HgAox5W6hS_gvgnpfGwHFQPgIrk8N0/edit?usp=sharing)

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

Followed by redirection to admin dashboard (because of admin key):
<img width="600" alt="Screenshot 2024-08-15 at 10 56 19 AM" src="https://github.com/user-attachments/assets/594b7c25-2f0e-46b9-af11-a5a77cd5ca45">
(Note this is before the admin html was finalized, testing purposes)


## PHP Script:

## API Gateway Configuration:

## AWS Lambda Function: