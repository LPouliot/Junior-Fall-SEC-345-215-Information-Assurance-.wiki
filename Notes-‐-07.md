# Mod 7: Cybersecurity Assessment Strategy

## Goals

Challenge:  
* How do small and medium-sized organizations deal with the growing risks of cyber-security?

Goals:
* Provide strategies that are:
* * **Realistic**
* * Efficient
* * Effective

***

## Categorizing the Primary Concerns

Data Security

Protection Against Fraud

Organizational Reputation

***

## Bottom-Up Approach

So what can organizations do:
* Best Practices state that organizations should develop data security policies and procedures first
* True for large organizations
* **But:**
* * Requires expert knowledge and dedicated resources
* * Assumes complex IT and Info System infrastructure

**For Smaller Organizations:** 
* a **Bottom-Up Approach** can be more realistic, efficient, and effective!

## Cyber-security Assessment Strategy

1. Assign Resources: **Identify Key Personnel** to ”take the lead”

1. Know your Data Assets:  **Sensitive Data Inventory**

1. Assess your Security: **Security Controls Assessment**

1. Address Concerns: **Data Security Action Plan**

1. Prepare for a Problem: **Incident Response Plan**

## Step 1: Identify Key Personnel

Need to identify who in the organization will “Take the Lead”

Typically folks who:
* Knows a fair amount about data processing in the organization
* Knows what type of data there is – and generally who has access
* “Go to” person for technical issues
* * e.g. Who manages user accounts, sets access to new web applications…

**“Data security” should be added as a job responsibility!**

## Step 2: Sensitive Data Inventory

A key first step in Data Security – is knowing what to secure!

Create a “Sensitive Data Inventory” that:
* Identifies the Data Objects that need protection
* Specifies the Data Owner
* Specifies the Users that Access the Data
* How and where it is stored 
* * On-Premise or in Cloud
* * Server, workstations, laptops, mobile devices…

## Example of a Data Inventory

![image](https://github.com/user-attachments/assets/2d909da4-db30-4476-8081-da09e97509a7)

## How to Build a Data Inventory

Spreadsheet works well:
* By Department for larger organizations
* Just one spreadsheet for smaller organizations is fine

Can send as questionnaire 

**OR**

Often more efficient to have a few quick meetings to fill it out with appropriate personnel

You probably can’t get everything – but as much as you can helps!

## What is a “Sensitive Data”

Different organizations can come up with their own classifications – but generally data that:

* **Is required by law** to be protected by specific technical security controls

* The organization desires to keep private, due to **contract obligations or,**

* **Unauthorized disclosur**e may have adverse effects on the organization's reputation, resources, services, or individuals. 

## Value of a Data Inventory

You now have:
* Where data is stored, what type of data, who has access, level of access, understanding of data flow…

* This is very valuable in focusing security efforts

* **And**

* Useful to have a clearer picture if something goes wrong!

## Step 3: Security Controls Assessment

With a Sensitive Data Inventory complete, it is now possible to assess whether the data is adequately protected

This can seem intimidating for smaller organizations – but:
* Focus on a few key controls
* Target “low-hanging fruit” and
* most critical risks first

# Step 3: Security Controls Assessment Pt2

Group Activity:
* In your group, review the NIST-800-171 Controls (Linked in Canvas)
* With a focus on the controls (Section 3 in Doc) - consider the following:
* * What are the benefits of 800-171 for small/medium organizations?
* * What would be some drawbacks/challenges?
* * How would you go about using NIST-800-171 as part of an assessment?

## Guidance on Controls: NIST 800-171

There are a number of “frameworks” that provide data security controls – but our recommendation:

**NIST-800-171:** “Protecting Controlled Unclassified Information in Nonfederal Systems and Organizations”:
* Released in 2017 and gaining popularity as a controls framework
* 14 Control “Families” and 110 total controls
* Practical blueprint for smaller organizations

## NIST 800-171 Control Families

Each Family has a set of specific controls

Some are more relevant to small organizations than others

Should review and highlight the families and controls you want to implement

![image](https://github.com/user-attachments/assets/c6eb4215-5d80-40de-92f5-9188615b134e)

## Recommended Focus Areas

All have important controls – but to reduce the greatest risks:
* Authentication and Identification
* Access Control
* System Integrity
* Audit and Accountability

## Controls Assessment: Authentication
What is the most common “foothold” for breaches?
* Compromised username and password!

Use **Multi-Factor Authentication (MFA)** for access to sensitive data!
* Also known as 2-Step Verification
* Usually requires a username/password 
* **plus**
* A one-time PIN sent to or displayed on mobile device

## Multi-Factor Authentication

Google Authenticator:
* Free and used by many apps and platforms

Microsoft Azure MFA:
* Works well with MS on-prem and Cloud services

Duo Security:
* Affordable and flexible commercial MFA platform
* ”No Smartphone” options

## Password Controls

When MFA is not an option:
* Require some complexity 
* * **more than **8 characters
* * Special characters, alpha-numeric, mix-case…

Don’t use the same passwords for work, and personal use
* **Recommend at least 3 passwords**
* * Work
* * Personal – Secure (for banking etc)
* * Personal – General (regular website use)

## Dealing with Shared Passwords

Password Managers:
* Can help keep track of personal as well as shared/departmental passwords

Encryptr by SpiderOak is free, simple, and proven security

LastPass and other well known commercial platforms are pretty inexpensive and are a worthwhile investment

## Access Control

The Data Inventory really helps here!
* Make sure sensitive data access is only to those folks who need it

* Make sure folks only have the minimal amount of permissions they need – AKA **“Least Privilege”**

* **Review Access**- Run a monthly report to check access as job roles and personnel change

* Don’t store data you don’t need!
* * Securely delete data when no longer required
* * If last 4 digits of SSN are what is required – don’t store the whole number!

## Auditing and Accountability

Turn on Logging!:
* Check settings in applications and services

Accountability - per NIST 800-171:
* **“Actions of individual users can be traced to those users so they can be held accountable for their actions.**

## System Integrity

Fancy description for “Basic System Hygiene”:

Use anti-malware tools and firewalls on laptops and workstations

Encrypt devices storing or accessing sensitive data:
* Bitlocker for Windows and FileVault for MACs are included in OS
* Set Passcodes/Touch ID on any mobile device (and select ”encrypt” if required)

Apply patches and updates

## Additional ”Priority” Controls

Restrict access and storage of **highly sensitive** data to specific systems.

**Do not use e-mail to send sensitive data**
* This is a tough one!
* Secure file transfer and/or encrypted files are alternatives

**Secure disposal of digital media**
* Disk drives should be “wiped” and not just formatted (1 pass is fine)
* Drives and other media can also be shredded.  Most paper shredding services also offer drive shredding.

## Controls Assessment: Documentation

Again, Spreadsheets are very helpful

NITS-800-171 xlsx files are downloadable.

Easy to select the controls you want to document and make your own spreadsheet


## Controls Assessment: Spreadsheet Example

![image](https://github.com/user-attachments/assets/fd438469-a783-4693-8e02-b8b18e995e03)

## Step 4: Data Security Action Plan

Following the “Controls Assessment”, you should now:

* Feel a bit nervous about the missing controls ☺!
* * But, it is better to know your current state – so you are on the right track to make things better!

* Have identified some gaps in compliance and/or areas you want to address

* Start to figure out how to improve security…

## Security Action Plan

Your initial plan can be thought of as a project or set of initiatives

Goals:
* Be realistic in what you can achieve with the resources at hand
* Focus on the greatest risks – and
* Those changes which are relatively easy to implement
* Just pick a few things to start with – you can then have phase 2, 3 and so on
* Make User Awareness part of your Plan

## Use Awareness/Training

Recommendations:
* Instead of comprehensive training, focus on the most critical items

* Start with no more than 5 things – (3 may be even better)

* Be clear and concise on what you want * users to do!

* Simple messaging can be effective:
* * Small one-sheet by coffee-maker for example

## One Sheet Example

![image](https://github.com/user-attachments/assets/23817cfe-24e8-4a5e-b6b0-25567c426dd0)


## Step 5: Incident Response

Not all incidents can be stopped – goal is to survive!: 

* For small organizations, recommend creating Incident Response plans “from the ground up”

* Preparedness Workshop is a great way to start…

## Incident Preparedness Workshop

Schedule key personnel for a 1-hour meeting/”Table-Top” exercise

Pick a cyber-security scenario such as:
* Sensitive files breached on a web server
* Stolen laptop with sensitive data
* Ransomware on a file server

Talk through (and record) how you would respond to that situation – with attention to:
* Who should be responsible for which steps
* How you would handle technical issues **and** communication
* Who would you contact for help?

## Incident Preparedness Workshop…

* First-time through is likely messy!
* But, can show you how the organization should respond – and that becomes the foundation of your incident response process
* Secondary goals of activity:
* * Highlights exposure for particular scenarios
* * Develop a good communication plan
* * Identify key external resources

## Cyber-security Assessment – Review of Steps

1. Assign Resources: **Identify Key Personnel** to ”take the lead”

1. Know your Data Assets:  **Sensitive Data Inventory**

1. Assess your Security: **Security Controls Assessment**

1. Address Concerns: **Data Security Action Plan**

1. Prepare for a Problem: **Incident Response Plan**









