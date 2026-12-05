# Week 9 Reflection - Vault Exchange Digital Trust

**Student Name:** Joya Jones

**Week:** 9

1. What clicked for you this week?

```text
The mechanics behind digital trust. I understand better what makes a client trust a certificate, how certificate authorities are organized in a hierarchy, and how trust is established by tracing a certificate back to a trusted root.
```

2. What's still confusing?

```text
I understand that the public key is used to verify that the server possesses the corresponding private key, but I still don't have an intuitive sense of HOW that verification works. The process still feels abstract to me.
```

3. How does this week's material connect to a cybersecurity career path you're interested in?

```text
As a SOC analyst, I may need to look into certificate verification failures and be able to tell the difference between a configuration issue or a potential security threat. This week's material also showed me how to differentiate between a certificate verification failure and a connection failure, which can be useful when troubleshooting.
```

4. One thing you would tell a friend just starting this course:

```text
It may feel like you are "going through the motions" when it comes to some lab work. It may seem overwhelming, and you may not retain even half of what you are doing AS you are moving through it. Take your time and complete the lab in as many sessions as you need. Answer and erase and answer again as many times as you need until you understand.
```

## Professional Growth Check

- [x] I can explain why a working key’s label does not prove who owns it.

- [x] I can read the digital badge and describe the list of signing offices I actually saw.

- [x] I can explain the service’s key, its badge application, the office’s key, and the finished badge.

- [x] I can explain why correct information passed and why an intentionally wrong input was refused.

- [x] I can tell the difference between a service not answering and its badge failing a check.

- [x] I can share useful screenshots while keeping private keys and passwords secret.

## Portfolio Deliverable 3 Reflection

Write 5–7 sentences. What can a correctly checked digital badge tell you about the service? What can it NOT promise? Describe one problem using the message you actually saw, and explain what you checked next. Compare the real website with your practice service. You may start with “I used to think…”, “My check showed…”, and “I now know…”.

```text
A correctly checked digital badge can tell you whether the certificate covers the intended hostname, is valid at the time of observation, and can be linked back to a trusted certificate authority. It cannot promise that the website's content or downloads are safe, or that the certificate has not been revoked. In Lab 2, I received a "Connection refused" error with exit status: 1 after I stopped the listening service. I had checked that the service was no longer listening before repeating the previously successful connection attempt. I now know that certificate verification could not proceed because a connection to the server could not be established. The real website I inspected, example.com, used a certificate that could be traced back to a certificate authority already trusted by my browser, while my practice TLS service used a certificate issued by a certificate authority I created myself. For my practice service, I had to specifically tell the client to accept the Week 9 Lesson CA.
```
