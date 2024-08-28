* _Note we did not fully develop this software, we focused our efforts into securing this type of software and its messages at rest and in transit. We designed the software and outline here how we would fully design it for optimal security, however, due to the project time constraints we did not fully implement the software._*

# Design of our Messaging System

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
