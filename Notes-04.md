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

1. Inventory assets and assign an asset value (AV). 

1. Research each asset and produce a list of all possible threats to each individual asset. For each listed threat, calculate the EF and SLE.
1. Exposure Factor: What percentage of asset will be lost
1. Single Loss Expectancy: How much $ for a single loss

1. Perform a threat analysis to calculate the likelihood of each threat being realized within a single year— Annualized rate of occurrence (ARO).

1. Derive the overall loss potential per threat by calculating Annualized loss expectancy (ALE).

1. Research countermeasures for each threat, and then calculate the changes to ARO and ALE based on an applied countermeasure. 

1. Perform a cost-benefit analysis of each countermeasure for each threat for each asset. Select the most appropriate response to each threat.




