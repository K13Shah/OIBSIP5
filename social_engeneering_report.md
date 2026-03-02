# RESEARCH REPORT: SOCIAL ENGINEERING ATTACKS

## 1. Introduction

Social engineering attacks exploit human psychology rather than technical vulnerabilities. Attackers manipulate individuals into revealing confidential information or performing actions that compromise security. These attacks are increasingly common because people remain the weakest link in cyber defense.


## 2. What is Social Engineering?

Social engineering is a tactic where attackers deceive individuals to gain unauthorized access to systems, data, or physical locations. Unlike traditional cyberattacks (e.g., malware or brute force), social engineering focuses on trust, fear, urgency, and curiosity.


## 3. Common Types of Social Engineering Attacks

 3.1. Phishing

 Definition:
Phishing uses fraudulent messages (usually email) that appear to come from legitimate sources to trick victims into sharing sensitive data (passwords, credit card numbers) or clicking malicious links.

How it works:

 Email spoofed to resemble a trusted sender (bank, company executive, vendor)
 Contains a malicious link or attachment
 Creates urgency (e.g. “Your account will be closed!”)

Case Study – Target Data Breach (2013):
Attackers sent a phishing email to HVAC vendor employees, compromising vendor login credentials.

 Result: Retailer Target lost data on 40+ million credit/debit cards and personal info of 70+ million customers.
 Impact: $162M in breach costs, reputational damage, executive turnover.

Organizational Impact:

 Financial loss
 Regulatory fines
 Loss of customer trust


 3.2. Pretexting

 Definition:
Pretexting involves attackers creating a fabricated scenario (pretext) to manipulate individuals into divulging information or performing actions.

Common Tactics:

 Caller identifies as IT support requesting credential verification
 Posing as executive requesting wire transfers

Case Study – Social Engineering at Snapchat (2016):
An employee was tricked into providing payroll information after a caller pretended to be from HR.

 Result: Partial data breach affecting employee SSNs.
 Method: Attacker created credible pretext as department admin.

Organizational Impact:

 Data exposure
 Internal policy failure
 Risk of insider exploitation


 3.3. Baiting

 Definition:
Baiting uses a physical or digital lure to entice victims into performing an action that installs malware or gives access.

Examples:

 Leaving infected USB drives in public
 Free download offers for popular software

Case Study – USB Drop Attack in Government Office:
Attackers left USB drives labeled “Confidential Salaries” in a public building.

 Curious users plugged them into company systems, installing spyware.

Organizational Impact:

 Malware infection
 Data exfiltration
 Endpoint compromise


## 4. Additional Social Engineering Techniques


|   Technique  |                      Description                        |
| ------------------------------------------------------------------------ 
| Tailgating   | Unauthorized person follows an employee into secure area|

| Quid pro quo | Attacker offers service in exchange for access          |
                 (e.g., free support)                                    |
                 
| Scareware    | Fake warnings push users to install malicious software  |


## 5. Impact on Organizations**

Social engineering can damage organizations in the following ways:
 
 5.1. Financial Loss

 Breach costs (remediation, legal)
 Loss of revenue due to downtime

 5.2. Reputational Damage

 Loss of customer trust
 Negative publicity

 5.3. Operational Disruption**

 Compromised systems
 Data loss
 Business continuity issues

 5.4. Legal and Compliance Issues**

 Fines for violating data protection laws (GDPR, HIPAA)
 Mandatory disclosure penalties


## 6. Preventive Measures & Controls

 6.1. Employee Awareness & Training

Continuous training helps employees identify and report threats.

Real-world Example:
After phishing awareness training, companies report 50–70% reduction in successful phish click-through rates.

Best Practices:

 Phishing simulation tests
 Training videos on attack types
 Reporting mechanisms for suspicious messages


 6.2. Multi-Factor Authentication (MFA)

Using MFA makes stolen passwords less dangerous.

Real-world Example:
Microsoft reported that **MFA blocks 99.9% of automated account attacks**.


 6.3. Email Filtering & Security Tools

Deploying anti-phishing tools that block malicious links and attachments.

 Controls:

 URL scanning
 Spam filtering
 Domain reputation analysis

 6.4. Data Access Policies**

Limit data access on a “need-to-know” basis.

 Implementation:

 Strong password policies
 Role-based access control
 Regular access audits


 6.5. Incident Response & Reporting

Quick reporting minimizes damage.

Steps:

1. Report to security team
2. Isolate affected systems
3. Investigate scope
4. Remediate vulnerabilities
5. Implement lessons learned


## 7. Preventing Specific Attack Types
 
| Attack Type |                     Specific Defenses                     |
| ----------- | ----------------------------------------------------------|
| Phishing    | Email filters, employee training, MFA, browser warnings   |

| Pretexting  | Identity verification policies (callbacks, approval lists)|

| Baiting     | Lockdown USB execution, device use policy, user awareness |


## 8. Conclusion

Social engineering attacks thrive on human trust and manipulation more than technical weaknesses. Effective defense requires:

 Employee awareness
 Robust technical controls
 Strong policies
 Proactive security culture

Organizations that invest in training, layered defenses, and vigilant reporting dramatically reduce risk and protect assets, reputation, and customer trust.


## 9. References & Suggested Frameworks

 NIST Special Publication 800-53 (Security and Privacy Controls)
 SANS Security Awareness Framework
 Verizon Data Breach Investigations Report
