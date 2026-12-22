# Week 10 Notes — Security Fundamentals and Risk

**Student Name:** Joya Jones

**Date:** 12/21/2026

Use your own words and everyday examples. These notes support your thinking; they are not your lab answers. Do not copy clinic scenario answers here — those belong in the Demo Lab.

## 1. Assets and Business Purpose

An asset is something a business depends on. Pick an everyday example (a bakery, a gym, a school).

```text
My everyday business: A wine and spirits retailer.
One asset it depends on: The point-of-sale (POS) system.
Why the business needs that asset: The POS system allows employees to scan items and process transactions. It tracks which items are sold and helps keep inventory up to date.
```

## 2. Confidentiality, Integrity, Availability

Define each goal in your own words, then describe one situation where more than one goal is affected and explain why.

```text
Confidentiality means: Making sure that only authorized individuals have access to private or protected information.
Integrity means: Knowing that information is reliable, correct, and free from unauthorized modifications.
Availability means: Being able to access information or systems when they are needed.
A situation where goals overlap, and why: If the POS system were to experience an outage during business hours, employees may still be able to conduct business by accepting cash payments and manually recording sales. When the system came back online, they would need to enter those transactions into the system, in order to keep inventory and accounting current. Availability would be affected when the POS system went down. Integrity would also be affected if an employee made a mistake while manually recording sales, causing inaccurate inventory or accounting.
```

## 3. Event, Weakness, Consequence and Risk

Use your OWN non-clinic example to separate these four ideas.

```text
My example setting: A fictional commercial printing company that produces confidential materials for clients, including product catalogs for upcoming launches. The company conducts facility tours for prospective clients.
Threat / event (what could happen): A visitor could gain unauthorized access to confidential client materials during a facility tour.
Vulnerability (the weakness that lets it cause harm): As printed materials move through various stages of production, they may be left unsecured in areas accessible to visitors along the tour route.
Consequence (what goes wrong if it happens): Confidential information about a client's upcoming product launches, pricing, or marketing strategies could end up in the hands of a direct competitor who has targeted this company as a known vendor.
Risk (how the pieces combine into something to manage): If confidential client materials are left unsecured during facility tours, unauthorized access could damage a client's competitive advantage. The printing company could lose contracts, damage its reputation, or face contractual penalties from the affected client.
```

## 4. Observed, Inferred and Unknown

Evidence you saw is different from a guess. If you did not see a safeguard, it is unknown — not proof it is missing.

```text
Something I observed directly: A client document folder marked "CONFIDENTIAL" on top of a box of completed product, in a main walkway.
Something I inferred from it: There are confidential documents that are privileged to authorized individuals that are out in the open, possible to be picked up or read by any passers by.
Something that is still unknown: What type of information is in the document folder? To what degree would the information be damaging to the client, if in the hands of an unauthorized individual?
How I will label a safeguard I did not see: I would label the safeguard as "unknown" until I could verify whether it exists. For example, I cannot assume that access to the walkway is unrestricted simply because I did not see access controls.
```

## 5. Warning Signs and Safe Reporting

Suspicious is not the same as proven.

```text
Warning signs I would look for: Taking the example of emailed vendor communication with a request for payment - 
- Is there urgency behind the request for payment?
- Is the sender's email address any different from the vendor's usual address?
- Has the vendor provided a different link or account information for payment?
- Is this behavior that is normal, or within agreed-upon payment terms?
How I would safely verify without clicking or replying: I would safely verify by contacting the vendor via a known, pre-established communication channel.
Who I would report to, and how: I would report the suspicious email communication to the person indicated in escalation procedures regarding company finances, via the listed contact method.
Why suspicion alone does not prove compromise: People, processes, and policies are in constant flux in modern business. Suspicion alone does not prove compromise because there may be legitimate explanations for changes in communication or payment procedures.
```

## 6. Likelihood and Impact

Likelihood and impact are each rated 1–3. The classroom score is Likelihood x Impact. Bands: 1–2 low, 3–4 medium, 6–9 high. These are classroom judgments, not measured probabilities.

```text
What a likelihood of 1, 2 or 3 means to me: I would give a likelihood of 1 (low) if there is little opportunity for something to go wrong and safeguards in place would likely prevent it. A 2 (medium) means there is a real possibility of something going wrong because of a weakness that is only partially addressed. A 3 (high) means the business is regularly exposed to a threat, and I haven't identified anything that would reliably prevent it from causing harm.
What an impact of 1, 2 or 3 means to me: I would give an impact of 1 (low) if the incident were a minor inconvenience that could be resolved quickly without affecting sensitive information. A 2 (medium) means the incident could disrupt part of the business day, affect a limited amount of sensitive information, or take some effort to resolve. A 3 (high) means the business could be forced to stop operating or sensitive information could be exposed or lost, and it may be very difficult to recover.
Existing controls vs proposed controls, in my words: Existing controls are security measures that have already been put in place to protect the confidentiality, integrity, or availability of an organization's assets. Proposed controls are security measures that have been recommended but have not yet been implemented to address vulnerabilities or improve existing controls.
Why recording my reason matters more than the number: Recording my reason matters more than the number because different organizations may use different numerical scales to assess risk. Regardless of the scale being used, it's the reasoning behind those numbers that helps us understand the risk and direct our attention and resources where they will be most effective.
```

## 7. Controls and Residual Risk

Use a non-clinic example.

```text
A specific control: Returning to the example of the fictional commercial printing company, I would recommend establishing a designated tour route for prospective clients, accompanied by a tour guide. As part of the tour process, the guide would check the route before each tour to ensure that confidential client materials were out of sight and reach of visitors. This control would be considered preventive and administrative.
How it helps: It helps by making it less likely that visitors will be exposed to sensitive information, because they’re kept on a set route, with a guide, and the area is checked beforehand.
Risk remaining afterwards: A visitor could still stray from the designated tour route, intentionally or unintentionally, and discover sensitive materials outside the route. Also, because the pre-tour check relies on people, materials could be overlooked or placed near the route after the check is complete.
```

## 8. Talking to a Manager

```text
How I would explain a risk in plain language to a non-technical manager: "One of the security risks I found during my walkthrough was the potential for visitors to access confidential client information during your facility tours. I noticed a folder sitting on top of a box in the main walkway. It had a client's name on it and was marked 'CONFIDENTIAL.' If that folder contains highly sensitive information, perhaps about the client's upcoming products or business plans, a visitor could easily gain access to that information, and it could end up in the hands of a competitor. Even worse, word could get back to the client about how their confidential materials are being handled. You risk losing their business, but you also run the risk of having to pay damages from exposing their information. I'd recommend two things to decrease this risk. First, have a guide lead visitors along a designated tour route. Second, make checking that route for sensitive materials part of the process before every tour."
```

## 9. Questions and Terms to Revisit

```text
Terms I want to review: More than reviewing terms, I'd like to practice choosing likelihood and impact ratings, because the boundaries between low, medium, and high in practice still seem fuzzy.
Questions for my instructor: In our labs, we were given specific areas to investigate and evidence to examine. When conducting a threat assessment from scratch, how would I determine what to examine, what questions to ask, what evidence to gather, and when enough was enough? Is there a checklist or framework you would recommend to help make sure that I haven't overlooked any significant threats or vulnerabilities?
```
