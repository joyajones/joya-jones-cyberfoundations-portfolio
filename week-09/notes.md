# Week 9 Notes - Vault Exchange Digital Trust

**Student Name:** Joya Jones

**Week:** 9

Use your own words. Short notes and everyday examples are welcome. You do not need to memorize commands.

## From a Key to an Identity

Ivy has two keys with the same label. Why is the label not enough? How can checking a visitor badge help explain the problem?

```text
My explanation: The label alone is not enough because anyone can make a key pair and call it whatever they like. Just like with a visitor badge, we need to check who issued it and whether we trust that issuer. We establish that trust by checking whether the issuing certificate authority can be traced back to a trusted certificate authority, known as a trust anchor.
```

## Certificate Fields

A certificate is a digital badge. Explain the name list (SAN), signing office (issuer), start/end dates, public key, signature method, and allowed job (purpose). Which field would you check to see whether the badge covers the right website?

```text
Field and its job: SAN (Subject Alternative Name): Lists the identities or hostnames that the certificate covers. This is the field you would check to see whether the badge covers the right website.
Issuer: Tells you which certificate authority signed the certificate.
Validity dates: Tell you when the certificate becomes valid and when it expires.
Public key: Allows the client to verify that the server has the corresponding private key without the server having to reveal it.
Signature method: Details the algorithm that was used to create the certificate's digital signature.
Allowed purpose: Tells you what the certificate is permitted to be used for.
```

## Issuers and Accepted Trust

Who signed the badge? Who chooses whether to accept the top office? Explain why an office signing its own badge is not enough to make your browser trust it.

```text
My explanation: The issuer signed the badge, and it is the client that chooses whether to accept the top office. An office signing its own badge is not enough to make my browser trust it because the office must already be recognized as a trusted certificate authority by the browser or be traceable to one.
```

## Key CSR and Certificate Roles

The CSR is a badge application. Explain the separate jobs of the service’s private key, application, office’s private key, and finished certificate. Who signs the application? Who signs the finished badge?

```text
My explanation: The badge application includes the hostnames being submitted for approval and a public key linked to the service's private key. The service's private key is used to sign the badge application. The office's private key is used to create the digital signature for the finished certificate. The finished certificate links the service's identity to its public key. The client can later use the service's public key to verify that the service has the corresponding private key.
```

## TLS and Verification Evidence

Compare looking at a certificate, checking its saved file, and connecting to a running service. TLS sets up a protected connection. What did you observe in each activity?

```text
I looked at: Subject, issuer, the SAN list, validity dates, public key, signature algorithm, basic constraints, and allowed purpose of the certificate. I observed that localhost was included in the SAN, Week 9 Lesson CA was the issuer, and the certificate was valid at time of observation.
I checked: the saved certificate file using the Week 9 Lesson CA, the expected hostname localhost, the wrong hostname, and an unrelated CA file. I observed that verification passed when I used the correct hostname and CA file from the issuing authority, but verification failed with wrong.test and the unrelated CA. I could complete these checks offline without connecting to a running service.
I connected to: the practice TLS server at 127.0.0.1 on port 8443. I observed that I successfully established a TLS 1.3 connection using the Week 9 Lesson CA and localhost when the server was listening. Certificate verification failed when I used the wrong hostname. When I stopped the listening service, the connection was refused and certificate verification could not proceed.
```

## Troubleshooting and Remediation

These words mean finding and fixing a problem. Record an actual message, what it meant, and your next step. Consider a wrong name, expired dates, wrong office, canceled certificate, or service that is not running. Label situations you only discussed; do not claim to have tested them.

```text
Message or situation: error 62 at 0 depth lookup: hostname mismatch
error certificates/service.cert.pem: verification failed
Exit status: 2
What it means: This error occurred when I used wrong.test as the expected hostname during offline certificate verification. Verification failed because the wrong.test was not included in the certificate's SAN list.
What I would check or fix: I would check the SAN list to confirm which hostnames the certificate covers. Since localhost was the actual intended hostname and included in the SAN, I would change the expected hostname back to localhost.
Which check I would repeat: I would repeat the offline certificate verification using localhost as the expected hostname, while keeping the certificate and the Week 9 Lesson CA file the same.
```

## Questions I Still Have

```text
A word or step I want explained again: How exactly the client uses the certificate's public key to verify that the server possesses the corresponding private key.
```
