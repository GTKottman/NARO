# 1 Executive Summary
This report aims to present the entirety of the results from a cybersecurity assessment conducted for and on the behalf of NARO, Inc. The assessment is evaluating NARO's administrative, technical, and physical security controls across its facilities, information systems, and all of its operational processes. The assessment was initiated after there were growing concerns about a ransomware attack and some data breaches that have affected organizations horizontal and of similar size and industry to NARO.

The assessment team has reviewed the policies of the organizations as well as their procedures. They also have conducted in-person interviews with key NARO personnel, along with performing facility walkthroughs and validating technical controls where access was available. The team, unfortunately, identified several weaknesses that could be exploited by an adversary. They also have made some observations where evidence was insufficient to make a true determination. The team also identified strengths, that NARO should continue to maintain and build upon.

Of the nine weaknesses that were identified, only four were rated high severity. These four being the absence of multi-factor authentication across all systems and remote access methods, unencrypted backup media that's on-site, a flat network architecture with minimal segmentation, and the password policy that does not currently meet the industry standards. 

The assessment team recommends that NARO prioritizes the remediation of these high-security findings, especially the ones related to authentication and backup encryption, as those are directly related to the growing concerns about ransomware and data breaches that have affected the organizations adjacent to NARO. 

Lastly, the team would like to thank William Donaldson III, the CEO, Karen, the office manager, and James, the external IT consultant, for their cooperation, assistance, and time throughout this engagement. Their extreme willingness to share information and facilitate access was unparalleled and essential to the success of this assessment.



# 2.1 Background
In Q1 of 2026, AOTIR Inc., (Another Organization That Isn't Real) which is a pretty small business providing similar services to those offered by our client NARO, suffered a severe ransomware attack that took their operations offline for approximately two months while they feverishly worked to recover. The incident resulted in not only the five nines being destroyed, but significantly affected financial gain and caused many financial losses, as well as reputational damage and disruption to their customers and business partners. The unfortunate news of this event has raised serious concerns among companies like NARO and their leadership about the organization's own exposure to these exact threats.

NARO is a small business that operates out of an office space in the Cyber Tower building where it is a tenant. They maintain administrative offices as well as a dedicated labs area, supported by a small workforce. The organization does process sensitive customer information, including credit card data, as part of its routine business operations. IT operations are outsourced and managed with the assistance of an external IT consultant rather than a full-time internal department. Prior to this engagement between us and NARO, NARO has not undergone any formal cybersecurity assessments.

Although they have not experienced a known security breach or any significant cyber incidences, the AOTIR event and the broader increase in attacks, especially due to more sophisticated attacks being done with AI, small businesses like NARO have decided to take a proactive approach to managing this risk. They have engaged Death Star Consulting to conduct an independent assessment with the goal of evaluating the existing security across its people, processes, technology, facilities, and any other place that we can help. The goal is to identify weaknesses that could be exploited by an adversary and provide an actionable recommendation that will strengthen the organization's security posture. We are also going to be paying close attention to ransomware resilience, data protection, and management of access.




# 2.2  Scope
The scope of the ongoing assessment includes the people, processes, and the technology assets, as well as the facilities associated with the NAR operations. The assessment is covering the following areas. 

1. Evaluations of existing policies and procedures that are related to identity and access management, like users, passwords, permissions, or anything else. 
2. Assessment of the network security and the communications, including remote access, work from home, and personal devices for work at work. 
3. The evaluation of the training and awareness programs for cybersecurity. 
4. An analysis of the storage location, data collection, retention, and the destruction policies and procedures. 
5. Physical security of systems and information. 
6. Continuity plans of operations, disaster recovery, and an analysis of data backups. 
7. Identification of technical vulnerabilities.

Out of scope: The following items are not part of this assessment and are outside of our boundaries.

1. Internal security controls over the building that you are a tenant in. These areas are managed by the landlord. Things like the building perimeter, lobby, stairwells, elevators, and shared common areas are not part of our scope. 
2. The external IT consultants' internal infrastructure and their policies, along with their staffing. The consultant services to NARO are evaluated, but the internal security posture cannot be assessed. 
3. Internal security controls of third-party cloud and software-as-a-service providers used by NARO. Email, file storage, these things like Dropbox, Google Drive, these services were evaluated only at the configuration and access management level, and the provider's internal environments cannot be assessed. 
4. Active penetration testing and vulnerability scanning or exploitation of production systems. This is a non-destructive assessment where we are trying to harden your defenses and not poke and prod and find zero days. We are conducting this through documentation, review, interviews, facility walk-throughs, and technical validation of configurations.

Limitations: Constraints applied to this assessment: 
1. This is NARO's first formal cybersecurity assessment, and there are no historical baselines that exist against which to measure improvement or trends. 
2. Certain systems of production could not be taken offline or directly tested in order to avoid disrupting the ongoing operations of the business. 
3. Some information provided by NARO personnel was contradictory or was incomplete. In particular, conflicting statements regarding password expiration policies were not resolved before the submission of this report. Where the information could not be verified, the report notes the discrepancy. 
4. Not all policies for the organization and procedures were available in written or formalized form at the time of the assessment, which limited our team's ability to accurately and fully evaluate certain controls within the administration.
5. The assessment was conducted within a fixed timeline, which limited the depth and the number of follow-up inquiries that could be completed.

# 2.3 Report Organization
The remaining content within this report is organized as follows: Section 3 provides a general overview of NARO facilities, their systems, and their processes. Section 4 describes methodology that is used by the assessment team. Section 5 describes the activities that our team conducted. The assessment results can be found in Section 6, with our conclusions and our recommendations for follow-on activities in Section 7. Appendices include additional supporting information related to the assessment.

# 3 System Overview

The company NARO is operating from one facility, which is a leased suite from the Cyber Tower commercial office building that supports administrative functions, customer pacing services, and data processing operations. In this section, the aim is to describe the physical environment with key information systems and technological infrastructure. All findings in Section 6 trace back to the system descriptions in this section.

# 3.1. Administrative Building. 
NARO occupies two floors across both CyberTowers in downtown San Antonio, where they are a tenant. On the 13th floor of CyberTower One, there are administrative offices, a conference room. Additionally, there is a break room, server closet, storage closet, and restrooms that are shared with the other tenant on the floor, Quietrevolution. 

NARO's labs are located on the 19th floor of CyberTower Two across the street, with equipment to fabricate parts. The business functions are always conducted on-site, and they also include day-to-day administrative operations, customer-facing services, and data processing activities that often involve sensitive customer information, including credit card data. The IT infrastructure is maintained with the assistance of an external IT consultant. Building-level access controls to the lobby, elevators, stairwells, and common areas are managed by the Cyber Tower landlord and were not able to be assessed as part of this arrangement. See section 2.2.

Building access controls: The CyberTower building manages lobby and elevator access for all of the tenants. Any entry to the NARO suite is controlled by a proximity card reader using a popular and recognized access control standard. The lab's area within the suite is secured by a pin-only keypad. Policies for employee and visitor identification are maintained by NARO, and visitors are required to be escorted everywhere while on site. 

Office layout: The CyberTower suite includes a pretty small reception area towards the entrance with an open workspace for the general staff and private offices for the CEO and his key personnel, as well as a conference room and a break room. The lab's area is in a separate enclosed space within the suite, again, accessible only through a pin-controlled door. 

Equipment areas:. A dedicated server closet is on the premises, which houses the server, the network switching and routing equipment, the rack, and some on-site backup media. A shared network printer and copier is located in the open workspace area.

After-hour security: Any access to the suite outside of business hours is strictly restricted by the proximity card system at the suite entrance. The labs area remains pin-protected at all times. Building-level after-hours control, like lobby lockup, exterior lighting, are managed by the Cyber Tower landlord. No independent alarm system or surveillance camera system was identified on NARO's suite during the assessment.


# 3.2 Server and Network Infrastructure
NARO's on-premises IT infrastructure is within the server closet described in section 3.1 and is managed by the external IT consultant. When our team assessed the environment, it consisted of one on-premises file and application server. It had approximately 10 user workstations, which were a mix of desktops and laptops, a primitive firewall router, a managed network switch, and they had at least one wireless access point that broadcasts both a corporate SSID and a visitor slash guest SSID. The Ethernet and wired network is configured as a flat network, and there doesn't appear to be any segmentation between the general workstations, servers, and lab equipment. The only exception is a dedicated VLAN for the accounting department. NARO has centralized logging and intrusion detection tools that are deployed to monitor the activity within the network. The IT consultant has a remote monitoring and wipe capability for all company laptops. No formal inventory for software is maintained, and no formal hardware register was provided to our team. The quantities listed below are based on all of the information that we gathered during our interviews and the facility walkthrough.


Network segmentation: The wired network appears to be configured as a flat network, without any segmentation between the general workstations, the servers, and lab equipment. The only exception is the dedicated VLAN for the accounting department. A guest wireless SSID is broadcast, but it also requires no password. It was not confirmed during the assessment whether guest traffic is currently isolated from the internal business network. (see [W-NET-001], [O-NET-001]).

Firewall: A perimeter firewall and/or router is actually deployed on the network edge. The specific make, model, and the ruleset configuration were not identified or confirmed in person during the assessment. This particular device is managed by the external IT consultant.

Antivirus and anti-malware: Software that performs antivirus functions is installed on all user workstations and on-premises server. The specific name of the product was not confirmed, and automatic updates appear to be enabled, though update compliance across all endpoints was not independently verified by our team.

Patch management: There was no formal patch management process or schedule that we observed. Patching appears to be performed on an ad hoc, random basis by the external IT consultant. No patch log or even tracking mechanisms were identified during the assessment. (see [W-PAT-010]).


# 3.3  Remote Access and Cloud Services
In addition to all of the on-premises infrastructure that was described in section 3.2, NARO employees access resources within the organization remotely, and the organization relies on cloud-based resources for some of its core business functions, including, but not limited to, email, file storage, and payment processing. Remote access is facilitated through cloud service portals and remote management tools maintained by the external IT consultant. The specifics about the remote access technologies and the specifics about the cloud service providers in use were not fully confirmed during our assessment. The information below is based on interviews and the documentation available at the time of our team's engagement.

Remote access method: NARO employees are allowed to work remotely, and they are also allowed to access organizational resources from outside the office. The specifics about the remote access mechanism, whether it's a dedicated VPN client, or a remote desktop protocol, or a direct cloud portal login, was not actually confirmed during the assessment. The external IT consultant maintains remote monitoring and management capabilities for company-owned laptops, including the ability to remotely wipe devices if lost or compromised. (see [S-RMT-004]).

Cloud or software-as-a-service applications: NARO uses many third-party cloud and software-as-a-service providers for email and cloud storage. The organization processes sensitive customer information as well, including credit card data, as part of their routine business operations, indicating there is a use of a payment or accounting application. Again, the specific vendors, service tiers, and configurations for these cloud services were not confirmed by our team. The internal security controls of all of the third-party providers were all outside the scope of this assignment. Only NARO’s configuration and access management practices were evaluated (see section 2.2).

Multi-factor authentication status, at the time of this assessment, there was no indication that NARO requires their employees to use multi-factor authentication for any system, neither for remote access or even the organizational resources, nor for the authentication to cloud services or internal applications. From what we saw, all access appears to rely solely on username and password credentials.

BYOD policy: The assignment scope included personal devices for work and the use of them. Indications suggest that employees may use personal mobile devices to access work-related systems, such as the calendar or their email. No formal BYOD bring-your-own-device policy was provided to the assessment team, and there were no device management solutions for the mobile phones, MDM, that were confirmed. The IT consultants' remote wipe capability applies to the company-owned laptops, (see [S-RMT-004]) but it was not confirmed whether this extends to personal devices.

Third-party IT support, NARO's operations and their IT team are managed with the assistance of an external IT consultant rather than a full-time department that manages internal infrastructure. The consultant has administrative access to the server that's on-premises, the network equipment, the user workstations, and the cloud service accounts. The consultant also has the power to remote monitor and has management capabilities, including the ability to deploy patches, monitor the endpoints, and remotely wipe any company laptops. The consultant's own internal infrastructure policies and staffing are outside the scope of this assignment. See Section 2.2 for more information.

# 3.4  Critical Views
This section of the assessment is going to contain visual artifacts that depict how NARO's systems support critical operations, where any boundaries of trust exist, and where potential attack paths may be present. Each diagram is going to be cross-referenced to findings within section 6. The diagrams constructed from information gathered during interviews, documentation reviews, and facility walkthroughs. Elements marked not confirmed reflect gaps in available evidence.

Figure 3-1: High-Level Network Architecture
In this diagram, we see a depiction of NARO's network topology from the internet's edge and all the way through the perimeter firewall into the internal endpoints, cloud services, and the IT consultant's remote management path. Trust boundaries and segmentation gaps are also annotated.

Figure 3-2: User Access Flow and Authentication Paths
In this diagram, we see the traces of the authentication path for every type of employee or user that has access to NARO resources. This helps highlight where multifactor authentication is absent and where password-only controls are in effect.

Figure 3-3: Sensitive Data Flow
This diagram traces how sensitive data, particularly the credit card information, enters and moves through NARO's environment, as well as how it's stored. Trust boundaries and encryption gaps are also annotated.

Figure 3-4: Physical Security Zones and Access Control Points
In this diagram, we see the nested physical security zones from within the Cyber Tower building and its perimeter down to the most restricted areas within the NARO suite. With this, we also see access control mechanisms at each boundary.


# 5  Assessment Activities
This section is going to cover the high-level activities that are performed by the assessment team. The observations and the findings made during these activities are discussed in Section 6.

At the beginning of the engagement, our team requested all available security-related documentation from NARO Inc., including their policies, their procedures, their network diagrams, their asset inventories, and incident response plans. NARO provided the documents listed above. Several of the documents lacked version numbers, revision dates, or they also lacked formal approval signatures, making it difficult to determine whether they actually reflected the current organizational practices. Not only that, but not all policies and procedures referenced during the interviews were available in written or formalized form at the time of the assessment. 

The documentation review revealed that there were several gaps. The information security policy covered general security expectations, but did not cover a comprehensive plan that had been consolidated into a single, organized reference.  (see [O-DOC-006]). The employee handbook did include password requirements specifying an eight-character minimum and annual rotation, but the actual statements made during interviews conflicted with the documented policy regarding the expiration date of their passwords. And this discrepancy was not resolved before the submission of this report. On top of this, no formal hardware asset register or software inventory was provided. The business continuity and backup procedures document remained in draft status with no evidence of formal review or approval. Taking all this together, these gaps seem to indicate that NARO's security documentation would benefit from a very well, highly structured review and update cycle. (see [O-POL-001]). A detailed documentation log is included in Appendix A.7.

<div style="page-break-before: always;"></div>

**Table 5-1: Interview and Meeting Log**

| DATE | PARTICIPANT(S) | ROLE | TOPICS DISCUSSED |
|------------|-----------------|------------------------|------------------|
| 3/10/2026 | William Donaldson III | CEO | Business context and assessment motivation; organizational structure and staffing; employee access and permissions; password policies; security awareness training; prior incidents; business continuity priorities |
| 3/10/2026 | Karen | Office Manager | Day-to-day office operations; visitor sign-in and escort procedures; physical access controls (proximity cards, PIN keypad); suite layout and equipment areas; after-hours access; labs area usage |
| 3/12/2026 | James | External IT Consultant | Network architecture and segmentation; server and workstation management; backup procedures (local and off-site); patch management; antivirus and endpoint protection; remote access and cloud services; MFA status; remote monitoring and wipe capabilities |

On the day of March 10th, in 2026, the team conducted some on-site interviews at the NARO suite within their building with the NARO CEO and the office manager. A follow-up interview was also done with NARO's external IT consultant, which was conducted on the day of March 12th, 2026. Each session lasted approximately 45 to 60 minutes and followed a pretty semi-structured format, allowing the team to ask important targeted questions while giving participants the opportunity to raise red alert or important topics they considered relevant. All interviews were conducted in the NARO conference room. However, the IT consultant interview was conducted remotely via video call. The CEO provided some context on the business motivation for the assessment, the organizational structure, the employee access practices, and the security training efforts. The CEO stated that his password never expires, which conflicted with information later provided by the IT consultant indicating that passwords are set up to expire annually and automatically. This discrepancy was not resolved before the submission of this report. On top of this, the office manager addressed day-to-day operations, visitor sign-in procedures, physical access controls, and the lab area pin policy. The IT consultant described the network architecture, server and backup environment, patching approach, antivirus deployment, and remote access capabilities, along with cloud service configurations. But notably, the IT consultant was unable to confirm the specific make and model of the firewall or the exact remote access technology in use during the interview. The assessment team found all three participants cooperative and forthcoming, though some of their responses were incomplete or unknowledgeable. They also sometimes required a follow-up that could not be completed within the engagement time frame.

