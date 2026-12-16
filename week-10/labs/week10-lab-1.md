# Week 10 — Lab 1: Investigate What Needs Protection

Learner: Joya Jones
Case: Cloud Heights Family Clinic — Risk & Threat Investigation
Scenario date: Friday 13 March 2026, 09:00 (clinic local time)
Report generated: 2026-12-16T00:29:30.693Z
Study mode: Guided (hints available)

Completion checklist: all required work for Lab 1 is present.

## Evidence added to my findings
- EV-REC-01 — Email received at the reception mailbox
- EV-REC-02 — Sender address comparison card
- EV-REC-03 — Reception desk log note
- EV-REC-OFF-01 — Records application account list
- EV-REC-OFF-02 — Records access log extract
- EV-REC-OFF-03 — Practice manager statement — leavers
- EV-WKS-01 — Update status report (IT contractor, 13 March 2026)
- EV-WKS-02 — IT contractor statement
- EV-WKS-03 — Desk photo — signed-in laptop
- EV-WEB-01 — Website certificate details (captured 13 March 2026)
- EV-WEB-02 — Renewal process note
- EV-WEB-03 — What the public website actually holds
- EV-BAK-01 — Backup job history
- EV-BAK-02 — Restore testing statement
- EV-BAK-03 — Backup drive photo

## My investigation notebook
RECEPTION - I noticed that this is a persistent message that has gone out to all staff at the front desk. They delete the messages, but that does not stop them from receiving them. There is still a threat given that new staff may receive the message and mistakenly follow the instructions. EV-REC-03
The sender domain is not from within the organization, and is also not affiliated with the scheduling vendor. It is not a known, trusted sender, regardless of the display name "Clinic IT Support." EV-REC-02

RECORDS OFFICE - The frontdesk account is shared by several people \(EV-REC-OFF-01\), the password is not stored securely or changed regularly, and people who leave the organization maintain privileged access \(EV-REC-OFF-03\). There is no way of knowing which individual is accessing which records and when. \(EV-REC-OFF-02\)

STAFF WORKSPACE - Two laptops with access to critical data and communications do not have updated security \(EV-WKS-01\). No one person is taking responsibility for making sure those critical updates happen, and the two laptops in question are constantly in use \(EV-WKS-02\). A laptop is left with critical data unsecured, in a location that is accessible to strangers \(EV-WKS-03\).

WEBSITE STATION - Would be helpful to have a process in place to keep the website certificate current, without needing to rely on visitor warnings. No one owns this task \(EV-WEB-02\).

BACKUP ROOM - Drive stays connected to the networked machine, so anything that compromises the machine its connected to could also affect the backup \(EV-BAK-03\); attached permanently \(EV-BAK-01\). Unknown whether the backup is actually functional, as it has never been tested to see if it restores successfully \(EV-BAK-02\).

## Risk scenarios

| ID | Asset | Evidence | Threat / event | Vulnerability | Consequence | CIA | Unknown / question |
| --- | --- | --- | --- | --- | --- | --- | --- |
| SC-01 | Appointment scheduling account | EV\-REC\-01 \(Email received at the reception mailbox\); EV\-REC\-03 \(Reception desk log note\) | Staff may click on the link in the phishing email and provide login credentials that allow a threat actor to access private patient data in the appointment scheduling account. | Staff that may follow the message instructions. | Information collected from patients during appointment scheduling could become accessible by threat actors who may use it for any number of damaging purposes. | Confidentiality | We don't know whether or not someone has clicked on the link and provided credentials. We also do not know, in the event that credentials are submitted, whether the patient data has been accessed by the party responsible for the phishing email. |
| SC-02 | Patient records application | EV\-REC\-OFF\-03 \(Practice manager statement — leavers\); EV\-REC\-OFF\-02 \(Records access log extract\); EV\-REC\-OFF\-01 \(Records application account list\) | Former front desk staff could log back into patient records application after leaving the organization. | There is one login for the patient records application that is shared by the front desk, and the password has not been changed in months. | Patient information should only be accessible to current staff that have the proper authorization. Former staff, who could potentially be disgruntled, could  access patient records for any number of nefarious purposes. Simply accessing the information is a breach of privacy. | Confidentiality, Integrity | We do not know if any of the front desk log in sessions were initiated by former staff, what information was accessed, or whether information was changed. |
| SC-03 | Staff laptops | EV\-WKS\-01 \(Update status report \(IT contractor, 13 March 2026\)\); EV\-WKS\-02 \(IT contractor statement\) | A known, preventable malware attack could affect the laptop that has not had its security updates. | The laptop has not run security updates in several cycles. | Depending on the type of malware, the clinic's access to patient records could be disrupted, thus blocking staff ability to serve patients based on the latest information in their files. | Availability | We do not know if the patient records application was affected by malware, or whether all patient files are accessible, present, or unchanged. |
| SC-04 | Public information website | EV\-WEB\-02 \(Renewal process note\); EV\-WEB\-01 \(Website certificate details \(captured 13 March 2026\)\) | The website certificate may expire and remain so, without an alert by an external site visitor that received a warning. | The lack of proactive staff oversight over website certificate renewal. | When site visitors receive expired certificate warnings, they may conclude that the website is not safe and move on to seek services from another clinic. The clinic's reputation may suffer, and it may consistently lose business over time. | Availability | How many potential patients have clicked away after seeing an expired website certificate? Is there a difference in rate of scheduling during expired certificate dates vs valid certificate dates? |
| SC-05 | Backup archive | EV\-BAK\-01 \(Backup job history\); EV\-BAK\-02 \(Restore testing statement\) | A new machine may not be able to restore the system from backup. | Errors were visible in previous backup attempts, and no restore from backup had ever been attempted. | Without a working backup, any attack on a computer network, accident, or event that results in a loss of the clinic's system functionality or data may constitute a total loss. If there are no paper record\-based processes, the clinic will be unable to operate until they figure out how to recover lost data. | Availability | Are there paper records, and are they up\-to\-date? Are there clinic services that to not rely on immediate access to the computer system? |

## Email analysis
1. Message arrived from unknown domain that represents neither the clinic, nor the real scheduling vendor - "clinic-support.example"
2. The email demands "URGENT" action, with the threat of a drastic outcome - the appointment system for the whole clinic being locked.
3. The email is recurring.

**Safe response / reporting step:** I would keep the email as evidence as opposed to deleting it, but avoid clicking on the link or replying. I would notify the IT contractor of the incident and CC the practice manager and scheduling lead. Then, I would want to know if any staff members who had received one of these emails had ever entered in their credentials.

**Suspicious vs proven:** This message proves that there is an unrecognized third party repeatedly requesting the login credentials for the clinic's scheduling account, with urgency. To know more, I would want to check previously received emails to see their origin domain and wording of the email. I would also want to confirm with the scheduling vendor what their process is for managing credentials.
