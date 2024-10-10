# Week 4: Risk Management

## Warm-Up - Risk

Personal views on risk vary. Which of the following 3 quotes comes closest to your view of risk?

https://tinyurl.com/mod4sec345

“Risk comes from not knowing what you are doing.”
--Warren Buffet

“The trouble is, if you don't risk anything, you risk even more.”
--Erica Jong

“Take calculated risks. That is quite different from being rash.”
--George S. Patton


## What Do We Know About Risk?

Our views on risk vary, often depending upon the context, the likelihood, and the consequences…

*  Risks in cyberspace – deal with the likelihood that a threat source will exploit a vulnerability, and the resulting damage if the attack is successful. 

*  *  Risk = Likelihood × Consequences

* Risks can target organizational operations such as the mission, functions, image, or reputation, as well as risks to data, hardware and software.


## Risk Management Processes

The process of managing risks to organizational operations, assets, or individuals resulting from the operation of an information system includes: 

* Conducting a risk assessment / analysis
* Implementing of a risk mitigation strategy
* Employing techniques and procedures for the continuous monitoring of the security state of the information system

**Risk Mitigation:** prioritizing, evaluating, and implementing the appropriate risk-reducing controls/countermeasures recommended from the risk management process.


## NIST Risk Management Framework (RMF)

![image](https://github.com/user-attachments/assets/97c82de1-0123-4010-a8f5-f892f8d4cd89)

The Risk Management Framework (RMF) is a United States federal government standard for risk management to help secure information systems (computers and networks)

* Developed by National Institute of Standards and Technology

* Published as NIST-800-37

## 7 Steps of NIST Risk Management Framework (RMF)

1. **Prepare:** establishing a context and priorities for managing security and privacy risk at organizational and system levels.

2. **Categorize** the information system and the information processed, stored, and transmitted by that system based on an impact analysis.

3. **Select** an initial set of baseline security controls for the information system
 
4. **Implement** the security controls identified in step 3

5. **Assess:** a third party assesses the controls and verifies that the controls are properly applied to the system.

6. **Authorize:** the information system is granted or denied an Authorization to Operate (ATO)

7. **Monitor** the security controls in the information system continuously

## Risk Management Hierarchy

**Risk assessments** support risk response decisions at the **different tiers of the risk management hierarchy.**

**Tier 1 Organization:**
* Organization-wide information security programs, policies, procedures
* Organization risk responses/appetite (i.e., risk acceptance, avoidance, mitigation, sharing, or transfer)
* Organization investment in Risk Mitigation

**Tier 2 Business Process:**
* Enterprise security architecture
* Selection of common security controls

**Tier 3 Information Systems:**
* Design, implementation, and operational decisions

![image](https://github.com/user-attachments/assets/fb21ca6b-220c-4d2c-9fd2-e517dae3340b)

***

# Intro to Risk Assessment

## Risk Assessment

* A key step in the RM process!

* **NIST-800-30 Guide for Conducting Risk Assessments**

* NIST has another 800-series guideline to help organizations with security  control assessments

## Purpose of Risk Assessment

The purpose of risk assessments is to inform decision makers by identifying: 

* **Relevant threats** to organizations or threats directed through organizations against other organizations; 

* **Vulnerabilities** both internal and external to organizations;

* **Impact** (i.e., harm) to organizations that may occur given the potential for threats exploiting vulnerabilities; 

* And **likelihood** that harm will occur. The end result is a determination of risk (i.e., typically a function of the degree of harm and likelihood of harm occurring).

## Risk Assessment Process

![image](https://github.com/user-attachments/assets/2b7ef0e0-fd26-42a3-814a-fbee31c2f7c2)

## Risk Analysis - Inherent Risk

**Inherent risk:**
The level of natural or default risk that exists in an environment, or system prior to any risk management efforts being performed. 

* Inherent risk can exist due to the supply chain, developer operations, design and architecture or a system, or the knowledge and skill base of an organization. 

* Inherent risk is also known as initial risk or starting risk .

![image](https://github.com/user-attachments/assets/265468da-ab00-4978-93e9-ef91cde6aff9)

**Residual Risk:**
The risk that remains once countermeasures are implemented

* Residual risk consists of any threats to specific assets against which upper management chooses not to implement a safeguard. 

* In other words, residual risk is the risk that management has chosen to accept rather than mitigate.

![image](https://github.com/user-attachments/assets/05dfb431-e8ed-46a4-b58f-3794a9b1bd09)

**Total risk** is the amount of risk an organization would face if **no safeguards were implemented.** 

A conception of total risk is:
**threats + vulnerabilities + asset value = total risk .**
 
The difference between total risk and residual risk is known as the:
* **Controls gap:** the amount of risk that is reduced by implementing safeguards. 

A formula for residual risk is **total risk – controls gap = residual risk.**

**Control Risk**
Risk that is introduced with the introduction of the countermeasure to an environment. 

* Most controls are  some sort of technology. 

* No technology is perfect, and no security is perfect, so some vulnerability exists in regard to the control itself. 

* While a control may reduce the risk of a threat to an asset, it may also introduce a new risk of a threat that can compromise the control itself.

## What is the Likelihood? What Would be the Harm or Damage?

Your own risk management and analysis:
* What is the likelihood of each threat listed below? 
* What safeguards can you take? 

* * Identity theft
* * Phishing email
* * Ransomware
* * Losing your phone
* * Denial of Service attack
* * Virus
* * Malware

*** 

# Risk Assessment Types

## Risk Assessment Types

here are two primary risk assessment types: **qualitative and quantitative.**

* **Qualitative risk analysis:** is situation and scenario-based than it is calculator based. Rather than assign exact dollar figures to possible losses, threats are ranked on a scale to evaluate their risks, costs, and effects.

* **Quantitative risk analysis:** assigns real dollar figures to the loss of an asset. The quantitative method results in concrete probability percentages

## Qualitative Risk Assessment Techniques

Brainstorming— 
> Collecting spontaneous ideas from a group or individual 

Delphi technique— 
> A means by which a group reaches anonymous consensus through the use of blind votes 

Storyboarding— 
> Drawing pictures to represent concepts and timelines 

Focus groups— 
> Using study, research, or discussion groups centered around a single topic

Surveys— 
> A broad-range data-gathering technique that seeks to pull relevant information from any source 

Questionnaires— 
> Asking a series of questions 

One-on-one meeting— 
> A meeting between peers to discuss a topic

Interview— 
> A face-to-face interaction with subject matter experts or those with direct experience of an event or situation

Checklists— 
> An inventory list that must be assessed against a process, task, or storage

## Qualitative Risk Assessment - Risk Matrix

A risk matrix or risk heat map is a form of risk assessment that is performed on a basic graph or chart.

![image](https://github.com/user-attachments/assets/fe1e6241-14ed-4232-bfc2-f8daea037dfe)

## Quantitative Risk Assessment Steps

1. **Inventory** assets and assign an **asset value** (AV). 

1. Research each asset and produce a **list of all possible threats** to each individual asset. For each listed threat, **calculate the EF and SLE.**
* * _Exposure Factor_: What percentage of asset will be lost
* * _Single Loss Expectancy_: How much $ for a single loss

1. Perform a threat analysis to calculate the likelihood of each threat being realized within a single year— **Annualized rate of occurrence** (ARO).

1. Derive the overall loss potential per threat by calculating **Annualized loss expectancy** (ALE).

1. **Research countermeasures** for each threat, and then **calculate the changes to ARO and ALE** based on an applied countermeasure. 

1. Perform a **cost-benefit analysis** of each countermeasure for each threat for each asset. Select the **most appropriate response** to each threat.

## How much should you pay for phone protection?

**Specific Risk:**  Dropping phone/breaking screen

**Cost of phone (aka Asset Value - AV)**: $390

**How much of phone is damaged (%) (EF)**: 24%

**Cost to repair/replace (SLE = EF x AV)**: $93.6

**Likelihood of occurrence in a year (ARO)**: 13%

**Expected loss in a given year (ALE = SLE x ARO)**: $12.17

* So spending up to the ALE a year would be a cost-effective countermeasure

* Are there other factors that you would consider beyond repair costs?

## Quantitative Risk Assessment

You may see formal cybersecurity Quantitative Risk Assessment in some large organizations - but:

* Typically see informal cost-benefit that uses this type of analysis
* Why?
* * “Likelihood” is really hard to quantify in cyber!
* * Calculating loss is hard too as there are so many intangibles

![image](https://github.com/user-attachments/assets/2e7d7c6c-5132-4268-9b43-c1776f7df2e5)

*** 

# Risk Treatment

## Risk Register

**Risk Register:**
A document that inventories all of the identified risks to an organization or system 
Used to record and track the following: 

* Identify risks. 

* Evaluate the severity and prioritize those risks. 

* Prescribe responses to reduce or eliminate the risks. 

* Track the progress of risk mitigation.

![image](https://github.com/user-attachments/assets/3d5262fe-f940-4230-b426-34a335c69852)

## Risk Treatment Strategies

A major part of Risk Management is determining what to do about risks!
Strategies include:
* Acceptance or tolerance 

* Avoidance 

* Assignment or transference 

* Reduction or mitigation 

* Rejecting or ignore

![image](https://github.com/user-attachments/assets/09afc11c-d254-40f3-b6d2-d8e9afdd2958)

## Risk Acceptance

**Acceptance** of risk or **tolerating** risk:
* The decision made by management of the cost-benefit analysis of possible safeguards 

* And the determination that the **cost of the countermeasure** greatly **outweighs the possible cost of loss due to a risk**. 

* It means management has agreed to accept the consequences and the loss if the risk is realized.

The decision is based on the organization’s **Risk Appetite**

![image](https://github.com/user-attachments/assets/8634b4c2-d336-40fd-9bee-c6055e055cbc)

## Examples of Risk Acceptance

**Scenario:**
* The security team has brought 10 newly identified risks to management.
* One of the identified risks brought is phishing of employees. This is a medium risk.
* The countermeasures brought forward are as follows include a new anti-spam tool (2,000 per year) or phishing training for all employees (,000 per year)

**Considerations:**
* The organization already has an Endpoint Detection and Response (EDR) tool.
* They utilize native anti spam features in Microsoft Outlook already.
* They conduct phishing tests annually with less than 5% compromise rate and 89% reporting. The employees failing have no access to sensitive data or systems. The 5% who are compromised are required to meet with the security team to review tips for identifying a phishing email.

**Decision:**
Management and the security team agree that the risk should be lower due to all of the countermeasures and already in place. Because this is now a low risk and the cost of the countermeasures are out of budget, management decides to accept the risk. 

## Risk Avoidance

Process of selecting **alternate options or activities** that have less associated risk than the default, common, expedient, or cheap option.

Risk **deterrence** is a variation of avoidance. 
* The process of implementing deterrents to would-be violators of security and policy to encourage them to not attempt a violating activity. 

* Some examples include implementation of auditing, security cameras, security guards,

## Example of Risk Avoidance

**Scenario:**
* The security team has brought 10 newly identified risks to management.
* One of the risks identified is the lack of a backup data center. It is a medium risk.
* The security team has determined that the cost of a backup data center will be 00 million.

**Considerations:**
* The systems and data are not sensitive and will not cause a significant loss if down time occurs.
* The organization is in the process of moving all servers out of the current data center into the cloud, which is already taking a significant amount of money and resources. 

**Decision:**
The organization decides to not do anything and revert to the old paper process if there is significant downtime or complete loss of these systems and data due to the lack of a backup data center. 

## Risk Transference

**Assigning** risk, or **transference** of risk is:

* Placing the cost of loss that a risk represents onto another entity or organization. 

* Purchasing **insurance** and **outsourcing** are common forms of assigning or transferring risk.

## Example of Risk Transference

**Scenario:**
* The security team has brought 10 newly identified risks to management.
* One of the risks identified is processing payment cards on a network out of compliance with PCI. 
* The security team says that the cost of PCI compliance will be 0,000 per year.

**Considerations:**
* Processing credit cards is only crucial for two of ten teams of the organization.
* Outsourcing to a vendor would cost .70 per invoice. Between the two teams there are a total of 2,000 invoices per year. THis makes the cost of outsourcing ,400 per year.

**Decision:**
The management team and the security team agree that outsourcing seems like the better option, therefore transferring the risk of PCI compliance to the third-party vendor.

## Risk Mitigation

**Reducing** risk, or risk **mitigation** is:
* The implementation of safeguards, **controls**, and countermeasures to reduce and/or eliminate vulnerabilities or block threats. 

* Picking the most **cost-effective** or **beneficial** countermeasure is part of efficient risk management.

## Example of Risk Mitigation

**Scenario:**
The security team has brought 10 newly identified risks to management.
One of the risks identified is that the organization does not conduct vulnerability scans on the network devices.
The security team says that setting up automated vulnerability scans of network devices will require one security analyst for two weeks.  
This makes the cost $4,000($50 an hour x 80 hours).

**Considerations:**
The cost of a data breach is $9.48 million dollars in the U.S.
Recently published research shows that unpatched vulnerabilities are directly responsible for up to 60 percent of all data breaches.

**Decision:**
The management team and security team come to the conclusion that the risk far outweighs the cost of the countermeasure and choose to begin the project ASAP.

## Ignoring Risk

A possible (but unacceptable) response to risk is to reject risk or ignore risk . 

* Denying that a risk exists or hoping that it will never be realized is not a valid, prudent, due-care response to risk.

* Risk analysis should be conducted - and lead to a decision on one of the other strategies should be made.

![image](https://github.com/user-attachments/assets/1adf4186-96d4-4b50-9d3c-83a2d4edd75d)


## Risk Treatment Considerations

The cost of the countermeasure should be less than the asset value.

The cost of the countermeasure should be less than the benefit it provides. 

The result of the applied countermeasure should make the cost of an attack greater for the perpetrator than the derived benefit from an attack. 

The countermeasure should provide a solution to a real and identified problem.

The benefit of the countermeasure should be testable and verifiable.  

The countermeasure should be tamper-proof. 

The countermeasure should provide consistent and uniform protection across all users, systems, protocols, and so on. 

The countermeasure should have few or no dependencies to reduce cascade failures. 

The countermeasure should require minimal human intervention after initial deployment and configuration. 

The countermeasure should have overrides accessible to privileged operators only. 

The countermeasure should provide fail-safe and/or fail-secure options.

***

# Continuous Monitoring

## What is Continuous Monitoring?

NIST SP 800-137 defines continuous monitoring as **ongoing awareness** of information security, vulnerabilities, and threats to f**acilitate risk-based decision making**. Continuous monitoring:

* Involves **ongoing assessment** and analysis of the effectiveness of **all security controls**.

* Provides **ongoing reporting** on the **security posture** of information systems.

* Supports **risk management decisions** to help maintain organizational risk tolerance at acceptable levels.

![image](https://github.com/user-attachments/assets/a2abbb6b-8c6c-4e07-9447-d1e44745135f)

## Why is it important?

Vulnerabilities can emerge anytime, consistent monitoring of the entire network enables organizations to detect them promptly.

The quicker an organization is aware of a risk, the more promptly they can respond, hopefully avoiding realization of the risk. 

It also gives security team members the capability to stay ahead of cyber criminals.

## Continuous Monitoring Assessments

Risk and security assessments don’t just happen once- it’s meant to be an ongoing process. 

* Assessments must be prioritized based on the identified risk level of the system, process, or security control. 

* Assessments should be automated wherever possible for high risk systems, processes, or security controls due to the higher frequency of assessments.

* Assessments have to be supported by all stakeholders for success and expediency.

* Assessments should inform the risk profile of the item being as the overall risk level may increase or decrease based on the changes identified.

## Continuous Monitoring Reporting

Management should receive all reports produced as a report of continuous monitoring in some form or another. This may include things like:

* Vulnerability scan reports

* Reports and metrics from various sources such anti-virus, SIEM, and GRC tools 

* Incident reports

* Risk register

* Etc.

* * **In my experience, these items are usually put into a presentation that is given to management quarterly**

## Authorization

Once an assessment occurs, it is critical that management (or risk board) authorize the the system or process is still allowed to operate.

This is important because if the risk increases it may be too high. If it is too high they may choose to mitigate previously accepted risks.

Formal written authorization is usually best, and should include the system or process owner.







