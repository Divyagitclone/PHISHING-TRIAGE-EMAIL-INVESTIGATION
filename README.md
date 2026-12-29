# PHISHING-TRIAGE-EMAIL-INVESTIGATION
I chose this project because phishing is a common way attackers try to trick people. They send fake emails asking users to click a link, open an attachment, share a password, or make a payment. , I wanted to practise how an analyst reviews these alerts in a real-world-style training environment.

**Objective**-

Understanding a phishing-related alert and when it should be escalated

**What I Did-**

Let'sDefend gave me a place to practice the investigation process using security cases, I read the alert description to understand why it had been raised and what information was there.
<img width="975" height="440" alt="image" src="https://github.com/user-attachments/assets/ed9c913e-09b2-4703-b88e-d0a9e36a5297" />

I looked at the email details provided in the case, such as the sender name, sender email address, subject, recipient, and message content. I tried to understand who appeared to have sent the email and what it was asking the recipient to do also I compared the sender's display name with the actual email address. I looked for unusual spelling, unexpected domains, or an address. 
<img width="975" height="372" alt="image" src="https://github.com/user-attachments/assets/2a43f485-6c5a-4fc1-b50c-15a868c5eb7e" />

I have checked relevant logs by source IP. Nothing was confirmed till yet. 
<img width="975" height="529" alt="image" src="https://github.com/user-attachments/assets/194c764e-07c1-4a63-a8b3-643227b62c5e" />

I have found attachments there which I reviewed carefully on sandbox and checks the hash value at virusTotal. Checked C2 indicators listed on VirusTotal to match any process creation or lateral movement. 
<img width="975" height="435" alt="image" src="https://github.com/user-attachments/assets/632951f7-a29c-4c7d-9d71-f2c041465c53" />

While checking few contacted IP’s from virustotal list, successfully found a Host connected to it, Checked suspicious host IP at log management and Confirmed parent process activity
<img width="975" height="432" alt="image" src="https://github.com/user-attachments/assets/dac41088-d675-49c2-a236-0eb40807c974" />

<img width="975" height="509" alt="image" src="https://github.com/user-attachments/assets/0f8d4a97-f1a9-47e4-b734-6cca5c2d07e9" />
<img width="975" height="379" alt="image" src="https://github.com/user-attachments/assets/9661db1f-5f64-4c4c-9419-750c66b6c4a7" />
<img width="975" height="484" alt="image" src="https://github.com/user-attachments/assets/43aaf70a-39e9-4d24-9f0d-0d2c70ec9cb3" />

After confirming host activity with listed Domains I have contained Host from endpoint to prevent further lateral movement.  
<img width="975" height="383" alt="image" src="https://github.com/user-attachments/assets/572c11ef-7301-4b63-a440-97166c18392b" />

Therefore, based on the actual outcome shown in my exercise. I raised ticket and recorded it as True positive. 
<img width="975" height="489" alt="image" src="https://github.com/user-attachments/assets/b17816ec-492e-4298-b8d7-ec3cee00ce68" />
<img width="975" height="596" alt="image" src="https://github.com/user-attachments/assets/469d233a-7cb0-4f65-bad9-da2df7aebbc1" />
<img width="975" height="514" alt="image" src="https://github.com/user-attachments/assets/e656b35e-574d-4896-9ccf-15f5dc8a484b" />
<img width="975" height="406" alt="image" src="https://github.com/user-attachments/assets/c3eb0759-ef67-4e52-8b4c-9ee82fa1a76a" />
<img width="975" height="564" alt="image" src="https://github.com/user-attachments/assets/422ae8e9-813b-4877-b8d1-e6abe417bff6" />
<img width="975" height="541" alt="image" src="https://github.com/user-attachments/assets/dd462bf6-0acf-4852-ad8a-23da5b251d77" />
<img width="975" height="488" alt="image" src="https://github.com/user-attachments/assets/bb88c1aa-3706-4bf3-a4ba-ac4ad1a0fb7b" />
<img width="922" height="701" alt="image" src="https://github.com/user-attachments/assets/c4601b28-8148-41a3-90d4-58604d768689" />

I summarised the main warning signs and the reason for the decision, and escalated. 

What I Checked During the Email Investigation

Sender,
Subject,
Message content,
Links,
Attachments,
Email headers,
Alert details,
Final evidence

**What I Learned-**

•	Phishing emails try to make people trust a fake message or act without thinking carefully.

•	I learned to check the actual sender address instead of trusting only the sender's display name.

•	The subject and message content matter when investigating an email.

•	Links and attachments need to be checked carefully and safely.

•	Email headers can provide extra information about where an email came from and how it was handled.

•	I learned to check Attachments and URLs in Threat intel tools without Opening it. 

•	I have learned to correlate events to conclude it legitimate or suspicious. 

•	Alerts that are unclear or show possible user impact may need to be escalated.  

Final Reflection

These projects was part of my learning journey in cybersecurity. I am still building my technical knowledge and understanding step by step and practicing how to observe, investigate, record, and explain security-related activity.
