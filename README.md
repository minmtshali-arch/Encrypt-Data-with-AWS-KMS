<img src="https://cdn.prod.website-files.com/677c400686e724409a5a7409/6790ad949cf622dc8dcd9fe4_nextwork-logo-leather.svg" alt="NextWork" width="300" />

# Encrypt Data with AWS KMS

**Project Link:** [View Project](http://nextwork.ai/projects/aws-security-kms)

**Author:** Minenhle Mtshali  
**Email:** minmtshali@gmail.com

---

![Image](http://nextwork.ai/warm_magenta_elegant_emu/uploads/aws-security-kms_w0x1y2z3)

---

## Introducing Today's Project!

In this project, I will demonstrate how to use AWS Key Management Service (KMS) to secure data through encryption. The goal was to create a customer managed encryption key, use it to encrypt an Amazon DynamoDB table, and the test access using an IAM user with different permission levels.

### Tools and concepts

Services I used include AWS KMS(Key Management Service), DynamoDB, AWS IAM. Key concepts I learnt include encryption, Database tables, KMS using permission to actions rather than just access to the key itself, creating a user to test access. Customer managed encryption keys(CMKs).

### Project reflection

This project took me approximately 1.5 hours including testing and documenting the results. The most challenging part was understanding how AWS KMS permissions differ from standard IAM permissions. I learned that having access to KMS key does not automatically allow someone to use it, they must also have permission to perform cryptographic actions such as decrypt. The most rewarding party was successfully testing access with an IAM user and seeing how encryption protected the data until the correct permissions were granted .

I chose to do this project to gain deeper understanding of encryption, data security, and AWS KMS . It gave me practical experience with encryption keys and how administrators manage secure access to encrypted resources.  

---

## Encryption and KMS

Encryption is the process of converting readable data into an unreadable format so that only authorized users can access it. Organizations use encryption to protect sensitive information from unauthorized access. Encryption relies on encryption keys which are secret values used by cryptographic algorithms to encrypt and decrypt data.


AWS Key Management Service (KMS) securely creates, stores, and manages these encryption keys. Proper key management is essential because if unauthorized users gain access to an encryption key, they may also gain access to the encrypted data.

There are two main types of encryption keys,
Symmetric keys use the same key for both encryption and decryption.
Asymmetric keys use one key for encryption and a different key for decryption.

For this project, I created a symmetric customer managed key (CMK) because DynamoDB server side encryption uses symmetric encryption.

![Image](http://nextwork.ai/warm_magenta_elegant_emu/uploads/aws-security-kms_a2b3c4d5)

---

## Encrypting Data

I used my customer managed KMS key to encrypt an Amazon DynamoDB table. Amazon DynamoDB is a fully managed NoSQL database service that provides fast and flexible performance, making it ideal for applications such as gaming, e-commerce, and real time systems.

DynamoDB supports three server-side encryption options:
AWS owned keys
AWS managed keys
Customer-managed keys (CMKs)
The main difference between these options is who creates and manages the encryption key and how much visibility and control the customer has.

For this project, I selected a customer managed key so I could configure and manage the encryption permissions myself.

![Image](http://nextwork.ai/warm_magenta_elegant_emu/uploads/aws-security-kms_q8r9s0t1)

---

## Data Visibility

AWS KMS controls what users are allowed to do with an encryption key through specific permissions such as Encrypt, Decrypt, Re-encrypt, Generate Data Key.
Simply allowing a user to view a KMS key does not allow them to decrypt data encrypted with that key.

Although my DynamoDB table was encrypted, I could still view the data because my administrator account had permission to use the KMS key. This is possible because DynamoDB uses transparent server side encryption. DynamoDB automatically encrypts and decrypts data behind the scenes whenever an authorized user accesses the table.

![Image](http://nextwork.ai/warm_magenta_elegant_emu/uploads/aws-security-kms_c0d1e2f3)

---

## Denying Access

To test the security of the encrypted table, I created a new IAM user. The test user received Amazon DynamoDB full access but no AWS KMS decrypt permissions .

When I signed in as the test user and attempted to view the table's data, I received an Access Denied error because the user was not authorized to use the KMS key for decryption.

This confirmed that encryption successfully protected the underlying data, even though the user had permission to access the DynamoDB service itself.

![Image](http://nextwork.ai/warm_magenta_elegant_emu/uploads/aws-security-kms_w0x1y2z3)

---

## EXTRA: Granting Access

To let my test user use the encryption key, I made it a key user in the KMS console . My key's policy was updated to allow the nextwork-kms-user to encrypt, decrypt, re-encrypt using a key.

Using the test user, I retried accessing the DynamoDB table. I observed that the user can see the data inside again, which confirmed that making it a key user is an effective way to authorized someone to see encrypted data.

Encryption secures data instead of an entire resources or service. I could combine encryption with other access control tools like security groups and permission policies to have two layers of security, the resources level and then the data level.

![Image](http://nextwork.ai/warm_magenta_elegant_emu/uploads/aws-security-kms_feffb2fb8)

---

---
