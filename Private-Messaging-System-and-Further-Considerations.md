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

## Encrypt and Decrypt Lambda Functions

## Secure Software Implementations: Other Factors We Would Want to Consider if We Fully Implemented the Software

- URL Masking: We would want to have added more URL masking to secure the html pages when being privately accessed by our users. For example, URLs like "http://54.83.232.114/sessions/user_66ce74068e0e93.27883626.html" are dangerous because they use the users information as a local host in creating the html file, and thus can be used to gain access to the messaging dashboard. We would have masked these and potentially used a php script to redirect them, shortening the URL and increasing its defense.

- Session Expiry: We would have liked to implement an automatic session expiry and cleanup for all inactive sessions

- Full User Role Permissions: We would have liked to ensure that only admin and staff in the S3 buckets could access the lambda function to create new sessions with clients.

- Data Integrity in Transit: We would love to see software that examines the integrity of the messages in transit to ensure they have not been tampered with or injected with malware.

- Disaster Recovery Plan: With more time, we would have loved to design a complete disaster recovery plan in the event of a risk event by an attacker. We would have fully considered and examined the potential risks. We would have planned our responses in the event that our extensive logging and incident identification detected an attack. For our project, we did ensure that if an unauthorized user tries to call our API route more than twice, on top of our other security measures, they are banned; however, we would have loved to have more time to strengthen these levels even further, maybe even with a system that notifies our companies admin.

- Session Timeout: We would have liked to cap our sessions to a one hour timer, with an option for staff to reinsert their pub keys to extend the session, for security purposes.

- Penetration Testing or Fuzz Testing: We learned about this in our software development course (COSC 50) and we had talked about to test edge cases and secure access to our software. We would have loved to find a way to fuzz test our access control and test all kinds of unauthorized and malicious script into our pub/ssh files to try to break our software.



