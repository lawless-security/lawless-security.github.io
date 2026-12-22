---
layout: resource
title: "Blueprint for Email Security Platforms"
description: "An examination of the evolving email threat landscape, common security challenges, and architectural approaches to evaluating email security platforms."
resource_type: "Research Note"
date: 2026-12-21
categories:
  - Email Security
  - Security Architecture
---

# Blueprint for Email Security Platforms

Email remains a primary attack vector for organizations, providing threat actors with an inexpensive way to conduct social engineering campaigns while creating significant operational and financial costs for targeted companies. As phishing techniques evolve and artificial intelligence becomes more accessible, organizations face increasing challenges in identifying malicious messages and protecting employee inboxes.

This resource examines the changing email security landscape, common challenges facing employees and security teams, and the architectural options available when evaluating email security platforms.

## 1. The Changing Email Security Landscape

Organizations are experiencing an increasingly complex email threat environment. Threats reaching employee inboxes include phishing, malware, business email compromise (BEC), and telephone-oriented attack delivery (TOAD).

The threat distribution outlined in the source material includes:

- **68%:** Phishing
- **20%:** Malware
- **8%:** Business email compromise (BEC)
- **3.5%:** Telephone-oriented attack delivery (TOAD)

Beyond traditional malicious emails, organizations must also contend with increasingly targeted attacks and disruptions to normal email operations.

Common sources of email-related disruption include:

- **Graymail:** Unwanted but potentially legitimate messages that compete for employee attention.
- **Spam bombing:** Attackers overwhelm a user's inbox with large volumes of messages, potentially distracting the individual or making malicious activity harder to identify.
- **Missing emails:** Important messages may become difficult to locate amid inbox disruptions.
- **Reported email triage:** Security teams must review and investigate messages reported by employees, adding to operational workloads.

These challenges demonstrate that email security extends beyond blocking malicious messages. Organizations must also consider the impact of email-related disruptions on employees and security operations.

## 2. The Growing Sophistication of Email-Based Attacks

Email remains an attractive attack vector because social engineering is relatively inexpensive for attackers to execute compared with the potential costs to the organization being targeted.

The source material identifies email as the delivery method for 94% of attacks. It also highlights the growing use of encrypted email abuse and increasingly targeted campaigns.

Artificial intelligence is adding another layer of complexity. According to the statistics presented in the source material, approximately 40% of BEC emails are now generated using AI.

AI can support the creation of convincing fraudulent communications, including:

- Fake customer records.
- Employee impersonation attempts.
- Fake consultations.
- Fraudulent customer surveys.
- False product recall notices.
- Imitations of billing statements.

These capabilities lower the barrier to producing convincing impersonation attempts and fraudulent business communications. Activities that previously required more time and effort can now be facilitated through readily accessible AI tools.

The source material also reports a 45.8% increase in email threats delivered to users since 2023, raising concerns about the effectiveness of existing email security controls, including Microsoft 365 security capabilities.

## 3. Email Security Platform Architecture Options

When evaluating email security platforms, organizations generally encounter two primary architectural approaches: Secure Email Gateways (SEGs) and API-based solutions, also referred to as Integrated Cloud Email Security (ICES).

### Secure Email Gateway (SEG)

A Secure Email Gateway operates primarily before email delivery.

In a traditional SEG architecture, an organization's MX records point to the gateway, which processes incoming email before it reaches the recipient's mailbox. These solutions may be delivered as cloud-based services or hosted infrastructure.

Depending on the platform, SEG capabilities may also extend beyond initial delivery to include post-delivery protection and click-time inspection.

**Key characteristics:**

- Primarily operates before email delivery.
- Uses MX record routing to direct email through the gateway.
- Can be deployed as a cloud service or hosted solution.
- May provide additional post-delivery and click-time protections.

### API-Based Email Security (ICES)

API-based email security solutions operate differently from traditional gateways.

Rather than inspecting messages before delivery, these solutions generally allow email to arrive in the user's mailbox first. The security platform then uses mailbox APIs to interact with messages and take action when threats are identified.

**Key characteristics:**

- Primarily operates after email delivery.
- Connects to cloud email environments through mailbox APIs.
- Can identify and remediate malicious messages already delivered to inboxes.
- Generally offers a less complex deployment approach than traditional gateway architectures.

## 4. Choosing the Right Email Security Architecture

Selecting an email security platform requires evaluating an organization's existing infrastructure, operational requirements, and deployment considerations.

Several factors should influence the decision:

**Time to value:** Organizations should consider how quickly a platform can be deployed and begin providing security benefits.

**Microsoft orientation:** The organization's reliance on Microsoft 365 and its existing email environment may influence which architecture is most appropriate.

**Email infrastructure complexity:** Organizations with more complex email environments may benefit from the flexibility of a Secure Email Gateway architecture.

SEGs remain an established industry-standard approach, while API-based solutions represent a newer and generally less complex deployment model.

Neither architecture should be considered universally superior. The appropriate solution depends on the organization's infrastructure and security requirements.

## 5. AI-Powered Email Threats

Artificial intelligence is changing how threat actors create and deliver fraudulent communications. Two areas highlighted in the source material are QR-code scams and invoice scams.

**QR-code scams:** Fraudulent QR codes can be incorporated into email communications to direct recipients toward malicious destinations.

**Invoice scams:** Attackers can use convincing invoice-related communications to impersonate legitimate business transactions and encourage recipients to take fraudulent actions.

The increasing accessibility of AI tools also introduces concerns surrounding the development and use of distilled AI models, particularly as these models may influence the accessibility and capabilities of AI-assisted threat activity.

## 6. Key Considerations for Security Teams

The evolving email threat landscape requires organizations to evaluate more than their ability to block phishing messages. Security teams must also consider the operational burden of email-related disruptions, the growing sophistication of impersonation campaigns, and the architectural requirements of their email security platforms.

When evaluating solutions, organizations should consider:

- Whether their current architecture provides sufficient pre-delivery and post-delivery protection.
- How effectively their platform identifies targeted phishing and BEC attempts.
- Whether their security tools can address AI-assisted impersonation.
- How email security solutions integrate with their existing infrastructure.
- Whether the platform reduces the operational burden associated with reported email investigations and inbox disruptions.

Email security remains an important component of an organization's broader cybersecurity strategy. As threat actors continue to adapt their techniques, organizations must regularly assess whether their existing security architecture is equipped to address the changing threat environment.
