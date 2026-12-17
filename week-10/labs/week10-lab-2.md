# Week 10 — Lab 2: Prioritize Risks and Recommend Controls

Learner: Joya Jones
Case: Cloud Heights Family Clinic — Risk & Threat Investigation
Scenario date: Friday 13 March 2026, 09:00 (clinic local time)
Report generated: 2026-12-17T22:17:42.464Z
Study mode: Guided (hints available)

Completion checklist: all required work for Lab 2 is present.

## Risk ratings

| ID | Asset | Likelihood | Why | Impact | Why | Score (L x I) | Classroom band |
| --- | --- | --- | --- | --- | --- | --- | --- |
| SC-01 | Appointment scheduling account | 3 | Current staff have received this email several times, and they have developed the habit of simply deleting them \(EV\-REC\-03\). However, there is nothing blocking new and/or unfamiliar staff with access to email from mistakenly following the message instructions \(EV\-REC\-01\). | 2 | Unauthorized access to the appointment scheduling account could compromise the privacy of patient information. A threat actor could also change or cancel appointments, disrupting clinic operations. Account access may be recovered with assistance from the scheduling vendor, but time required for recovery is unknown. | 6 | High (6–9) |
| SC-02 | Patient records application | 2 | The same login credentials have been shared among multiple staff and have not been changed in 8 months \(EV\-REC\-OFF\-01\). Two staff members left the clinic within the past year \(EV\-REC\-OFF\-03\). This leaves an ongoing opportunity for unauthorized access. However, we do not know whether former staff can still access the clinic's network or can reach the records application remotely. | 3 | Unauthorized access by former staff would result in a breach of patient data privacy. Although this would not necessarily interrupt clinic operations, it would compromise confidentiality of patient records. | 6 | High (6–9) |
| SC-03 | Staff laptops | 3 | Two staff laptops have not received security updates in 90 days \(EV\-WKS\-01\), leaving them potentially vulnerable to known threats. These laptops are used constantly, and security updates have been repeatedly postposed because of it \(EV\-WKS\-02\). The available evidence does not indicate another protection that could reliably prevent the attack. | 3 | A successful malware attack could disrupt access to patient records and drastically interfere with clinic operations. Depending on the type of malware, it could also result in the disclosure, alteration, or deletion of information. | 9 | High (6–9) |
| SC-04 | Public information website | 2 | The website certificate expires in 7 days \(EV\-WEB\-01\). There is no designated owner for renewals, no calendar reminder, and the last two renewals were prompted by website visitor warnings \(EV\-WEB\-02\). It is highly likely that the certificate will expire again, although it may once again be brought to the attention of clinic staff by a website visitor. | 1 | The public website provides general information about the clinic and neither contains nor connects to protected patient records \(EV\-WEB\-03\). Although an expired certificate may discourage potential patients from continuing to seek services through the website, the clinic can continue operating as usual. The potential loss of business is unknown. | 2 | Low (1–2) |
| SC-05 | Backup archive | 3 | The last successful backup was 14 days ago, and six subsequent backup attempts completed with errors \(EV\-BAK\-01\). Additionally, the clinic has never attempted to restore its data from backup \(EV\-BAK\-02\). There is no assurance that the clinic could successfully recover its data if a total restoration were necessary. | 3 | Without a functioning backup, a threat event that results in loss of patient records or other critical systems data could constitute a permanent loss. The clinic's ability to serve patients could be severely compromised, particularly if there are no up\-to\-date paper records or alternative processes in place. Time required to recover is also unknown. | 9 | High (6–9) |

Bands (1–2 low, 3–4 medium, 6–9 high) are a classroom teaching aid, not a compliance standard.

## Priority risks
- SC-03 — Staff laptops
- SC-05 — Backup archive

**Why these:** I would prioritize the risks associated with staff laptops and the backup archive because both pose significant threats to the clinic's ability to continue operating entirely. The laptops most frequently in use are also the least protected against security incidents, without the latest security updates. Malware that infects either machine could conceivably move through other networked devices. At the same time, recurring backup errors and uncertainty around backup restore ability make the loss or damage of system data even more of a problem. Handling these two risks first would reduce the likelihood of a successful attack, and increase the clinic's ability to recover from any damage to digital systems.

## Recommended controls
### SC-03
- **Control:** Implement a mandatory security update schedule for all devices, managed by the IT contractor and co-owned by one chosen staff member. The schedule should be made available to all staff and posted in a prominent location so that they know when certain laptops will be unavailable and can plan accordingly. The IT contractor should verify that scheduled updates have been successfully installed.
- **How it helps:** Regular security updates address known software vulnerabilities, which reduces the likelihood of a successful malware attack. Communicating the schedule in advance allows staff to plan around temporary laptop unavailability instead of needing to postpone updates.
- **Risk remaining afterwards:** Even with regular security updates, laptops may still be vulnerable to newly discovered threats.

### SC-05
- **Control:** Implement an automated daily backup process managed by the IT contractor and co-owned by a designated staff member. The clinic should maintain a separate, securely stored backup copy that is not continuously connected to the network. The IT contractor should complete an initial restoration test upon implementing this control, followed by monthly restoration tests in a separate environment to ensure that system data can be successfully restored.
- **How it helps:** Regular restoration testing would allow the clinic to address backup issues before recovery is ever needed. Maintaining a separate, secure backup copy would reduce the likelihood of both the original data and the system backup being affected by the same security incident. Both testing and separate storage reduce the potential for permanent data loss and disruption to clinic operations.
- **Risk remaining afterwards:** Data created or modified since the last successful backup can still be lost. Also, even with a working backup, time to restore the clinic's systems from backup is unknown.

## Owner briefing
Word count: 188 (guide: 100–150)

I was able to review five different operational areas of the clinic and found several opportunities to improve security and reduce the risk of incidents that could interrupt daily work or expose private patient information.

My first priority would be the two most frequently used laptops whose security updates have repeatedly been postponed. I recommend making updates mandatory and sharing the schedule with staff so they can plan around downtime.

I'd also prioritize backups. Although the clinic does back up data, we haven't confirmed that you can recover that information and resume normal operations. Backups could also be damaged during an attack if the backup drive remains connected to your computer systems. I recommend monthly recovery tests and keeping a separate backup disconnected from the network.

While my suggestions would improve security, the clinic would still be vulnerable to new security threats for which there aren't yet fixes, and could still lose information recorded after the last successful backup. Beyond these priorities, we should also address the continued use of shared, unchanged login credentials, suspicious emails that could affect scheduling, and website security warnings that might discourage visitors.
