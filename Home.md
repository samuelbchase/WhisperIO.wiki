Welcome to the WhisperIO wiki!


How architectural design addresses NFRs:
The system will use an uncompromised protocol to encrypt sent messages, and use an encryption grade hash plus salt to encrypt stored data. In order to protect emails addresses, we hash the e-mail addresses with SHA-256. While data is in transit, the packets will be encrypted with TLS 1.2.

The system shall allow secure third party identity authentications. To accomplish this, all third party authentications must follow the OAUTH2.0 standard with encrypted tokens. So far we have implemented Google authentication and plan to use other secure services in the future. 

The system shall not store or share personal information of its users. When a user logs in using OAUTH2.0 all information other than a hashed email address is immediately deleted.

