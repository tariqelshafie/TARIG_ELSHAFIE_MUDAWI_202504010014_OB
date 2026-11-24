# Group presentation

**Title:** Cybersecurity risk assessment and mitigation for Northbridge Advisory Services  
**Length:** 14–16 minutes, plus questions  
**Audience:** Management of the firm, played by the assessor  
**Source:** The written report in this folder. Numbers in these slides match that report. If the group changes a score, change it in both files.

Add the presenters’ names on the title slide. The speaking plan at the end assumes five people. For a group of three or four, merge the neighbouring parts. Do not read the slides aloud. The slide is the evidence. The speaker supplies the reason.

---

## Slide 1 — Title

**On the slide**

- Cybersecurity risk assessment and mitigation
- Northbridge Advisory Services
- A small professional firm: bookkeeping, payroll, and tax support
- Group members: [names]
- 24 November 2026

**Say (30 seconds)**  
We were appointed as the firm’s cybersecurity managers. The firm has a normal small-office network and very limited security. We identified the risks, scored them, and set out a plan the partners could actually carry out. The firm in this briefing is the scenario for the assignment.

**Speaker:** Person A

---

## Slide 2 — What we were asked to do

**On the slide**

- Find the assets, the threats, and the harm
- Score each risk: likelihood, impact, level
- Show a matrix and name the risks to treat first
- Propose controls: prevent, detect, correct
- Include the network, the staff, the order of work, and the result

**Say (30 seconds)**  
The briefing has three parts, and the presentation follows them in that order. We will spend the most time on the four risks that can stop the firm, and on the first month of the plan, because that is where the partners’ decisions matter.

**Speaker:** Person A

---

## Slide 3 — The firm and the network

**On the slide**

- About 25 staff, one office
- Client identity documents, bank details, payroll, tax papers
- One file server, staff computers, printers, wireless, internet
- A few people work from home on personal laptops and USB drives

```text
Internet — ISP router — one flat network
              |-- staff computers
              |-- file server
              |-- printers
              |-- wireless for staff and visitors
```

**Say (60 seconds)**  
Northbridge lives on trust. Clients hand over identity documents and payroll. All of that sits on one file server, and the network in front of it is flat. Staff computers, printers, and visitors end up in the same place. Home working is informal. There is no separate guest network and no managed firewall, only the router from the internet provider.

**Speaker:** Person A

---

## Slide 4 — The assets that matter

**On the slide**

| Asset | If it is lost or leaked |
| --- | --- |
| Client personal and financial files | Privacy breach, clients leave |
| Mailboxes | Fraud and impersonation |
| Passwords and the wireless key | Everything else becomes reachable |
| The weekly backup disk | The firm cannot recover |
| Paper on desks and the printer | The same data, with no technical control |

**Say (45 seconds)**  
We classified client data, credentials, and backups as restricted. The hardware matters only because of what it stores. A printer is on the list because it keeps copies of what people print. The backup disk is on the list because it is a second complete copy of the client files, currently sitting in the same room as the server.

**Speaker:** Person B

---

## Slide 5 — What is missing today

**On the slide**

- No multi-factor authentication
- Shared passwords and file shares open to all staff
- Antivirus present, but nobody is watching it
- No owner for security updates
- One wireless password, including for visitors
- Backup copied weekly, stored in the office, never restored as a test
- No logs, no training, no incident plan
- Server under a desk

**Say (60 seconds)**  
These are ordinary gaps, which is the point. Nobody has to invent an advanced attack. A shared password, a folder everyone can open, and a backup that has never been tested are enough. We also noted that there is no record of who still has access after they leave.

**Speaker:** Person B

---

## Slide 6 — What could actually happen

**On the slide**

- A fake invoice email encrypts the file server, and the backup with it
- A mailbox is misused to change bank details
- Client files are copied, and nobody notices
- A laptop is stolen from a car, with no disk encryption
- A visitor uses the wireless password from reception
- The server disk dies, and the weekly copy will not restore

**Say (70 seconds)**  
Walk through two stories only. First, ransomware in a payroll week: one clicked attachment, a user who is an administrator of their own PC, a flat network, and a backup disk that was left plugged in. Second, a payment-change email that looks like a client or a supplier. In this firm those messages are normal, which is why they work. Mention the stolen laptop and the failed disk in one sentence each, as different routes to the same harm. Do not describe how an attack is carried out. The point is the business consequence.

**Speaker:** Person B

---

## Slide 7 — How we scored the risks

**On the slide**

- Likelihood 1 to 5, from Rare to Almost certain, over the next year
- Impact 1 to 5, from a few hours’ nuisance to a threat to the firm
- Score = likelihood × impact
- 15–25 High, 7–14 Medium, 1–6 Low

**Say (40 seconds)**  
This is a qualitative assessment. We did not scan a live network. Another marker might move a score by one point. The top of the list does not move, because each top risk pairs a common threat with a wide-open weakness. Invite questions on the scale at the end rather than debating it now.

**Speaker:** Person C

---

## Slide 8 — The risk matrix

**On the slide**

Show this grid. Highlight the two cells that hold the score-20 risks.

|  | Minor | Moderate | Major | Severe |
| --- | --- | --- | --- | --- |
| Almost certain |  |  | **R2 (20)** |  |
| Likely |  |  | **R5 R6 R7 R8 (16)** | **R1 R3 R4 (20)** |
| Possible |  | R12 R13 R15 (9) | R9 R10 R11 (12) |  |
| Unlikely | R16 (4) |  | R14 (8) |  |

**Say (70 seconds)**  
Eight risks are High, seven are Medium, one is Low. The top-right cell is ransomware, open access to every client file, and a backup that may not restore. Phishing sits beside them because the emails are already arriving and there is no second factor. Point at R16 and say why a brochure website is not in the same conversation, as long as its password is not the office password.

**Speaker:** Person C

---

## Slide 9 — The four risks to treat first

**On the slide**

| ID | Risk | Score | Why it is first |
| --- | --- | --- | --- |
| R1 | Ransomware | 20 | Stops the firm |
| R2 | Phishing and payment fraud | 20 | Already a daily threat |
| R3 | Unauthorised access to files | 20 | Every staff login can see too much |
| R4 | Backup will not restore | 20 | Turns a bad day into a permanent loss |

Next, still High, score 16: patches, malware, no monitoring, home computers.

**Say (70 seconds)**  
Treat these four as one problem. Phishing is the front door. Open shares decide how much is stolen. The flat network decides how far ransomware spreads. The backup decides whether Monday is recoverable. The score-16 items are how an attacker gets in and why the firm would find out late. Say explicitly that wireless is Medium, score 12, and that you will raise it to High if the file shares do not even ask for a password. That shows the group understands its own scoring.

**Speaker:** Person C

---

## Slide 10 — The shape of the plan

**On the slide**

- Treat the High risks. Do not accept them.
- Transfer only what insurance can truly cover, after the basics exist.
- Tolerate the public-website risk, and the Medium risks that remain once controls are real.
- Stop the worst habits: shared logins, client files on personal USB drives.

Three kinds of control:

- Prevent — multi-factor authentication, permissions, firewall, training
- Detect — alerts, logs, a weekly look, staff reports
- Correct — isolate the machine, reset passwords, restore, tell clients

**Say (50 seconds)**  
A backup does not stop ransomware, and multi-factor authentication does not restore a file. The firm needs both. Insurance is last, not first. An insurer will ask whether these controls exist.

**Speaker:** Person D

---

## Slide 11 — The network we recommend

**On the slide**

```text
Internet
   |
Business firewall
   |-- Guest wireless: internet only
   |-- Staff computers
   |-- File server, reached only from staff computers
   |-- Printers, which cannot connect back to the server
   |
Offline backup, which the server cannot encrypt
```

- Close inbound access from the internet
- Separate guests now; separate servers and printers next
- Company remote access with multi-factor authentication
- No remote desktop open to the world
- Unique administrator passwords, factory passwords changed

**Say (70 seconds)**  
Describe the picture from the top. Today everyone is on one network. After the change, a visitor can reach the internet and cannot reach the file server. A printer can receive print jobs and cannot start a connection of its own. Home workers use a company method, not a personal laptop full of client files. Mention that hiding the wireless name is not a control, in case the question comes.

**Speaker:** Person D

---

## Slide 12 — People

**On the slide**

- 90 minutes in the first month, partners included
- One rule to remember: bank-detail changes are confirmed by phoning a known number
- How to report a suspicious email without being blamed
- Ten minutes a month, two phishing exercises a year
- New staff hear this in week one
- Attendance is written down

**Say (50 seconds)**  
In a 25-person firm the person is the control that fails most often and the alarm that works most often. The training is short on purpose. The behaviour we want is the phone call before a payment detail changes. Publicly shaming someone who clicks a test email will stop people reporting real ones.

**Speaker:** Person E

---

## Slide 13 — Order of work

**On the slide**

**First month**

1. Multi-factor authentication on every mailbox
2. Unique accounts and tighter file permissions
3. A backup that has been restored once, with one copy offline
4. Endpoint protection that emails two people
5. The staff briefing and a one-page incident plan

**Rest of the first quarter**

- Business firewall and a separate guest network
- Monthly updates, no everyday administrator rights, disk encryption
- Printer passwords, a locked cabinet, a shredder

**Following quarter**

- Separate segments for servers and printers
- A weekly log review
- Proper remote access
- Supplier and insurance check

**Say (70 seconds)**  
The sequence is the recommendation. Buying the firewall before fixing passwords and backups would spend money and leave the score-20 risks in place. Each line has an owner in the report: a partner for the risk, and one operational person for backups, updates, and the weekly check. Offer to show the residual-risk table if asked how we know the order is right.

**Speaker:** Person E

---

## Slide 14 — What changes if the plan is done

**On the slide**

| Before | After the plan is actually in place |
| --- | --- |
| 8 High, 7 Medium, 1 Low | 0 High, 4 Medium, 12 Low |
| A stolen password opens the mailbox | The sign-in also needs a second factor |
| Everyone can open every client | Access follows the client list |
| The backup is a hope | A quarterly restore is written down |
| A guest is inside the network | A guest can only reach the internet |

Medium risks that remain, on purpose: ransomware (R1), phishing (R2), a privileged or insider misuse (R3), and limited monitoring (R7).

**Say (50 seconds)**  
Do not claim the firm becomes safe. Claim that a bad week is survivable and that client data is no longer open to every login. The four remaining Medium risks are accepted only while the controls stay in use. If the backup test stops happening, the original High score returns. That is the sentence to leave with the partners.

**Speaker:** Person E, then Person A closes

**Close (20 seconds, Person A)**  
We recommend the partners adopt a simple appetite: no High risk is accepted, Medium risks must have an owner, and the register is looked at twice a year. We can take questions on any score.

---

## Slide 15 — Backup slide, only if asked

**On the slide**

| Question we expect | Short answer |
| --- | --- |
| Why is phishing a 5 and ransomware a 4? | The emails are certain. A full encryption event still has to succeed. Both are High. |
| Why score the backup on its own? | Disks fail without an attacker. The backup is also the recovery control for ransomware. |
| Why is wireless not High? | Knowing the password gets someone onto the network. Reaching the files is a further step. If the shares need no password, we would raise it to High. |
| Why is residual ransomware still Medium? | Files can be copied before they are encrypted. We will not call that Low. |
| Do we need a security operations centre? | No. We need one person to look at alerts each week, and a partner who owns the register. |
| What about the Personal Data Protection Act? | The firm needs practical security and a plan for notifying the Commissioner and affected people. The timing should be confirmed with a qualified adviser. This presentation is not legal advice. |

**Say**  
Use this slide only in questions. Read the answer, then stop.

---

## Speaking plan

| Person | Slides | Time |
| --- | --- | --- |
| A. Context | 1, 2, 3, and the close | 3 minutes |
| B. Assets, gaps, incidents | 4, 5, 6 | 3 minutes |
| C. Scores, matrix, priorities | 7, 8, 9 | 3.5 minutes |
| D. Controls and the network | 10, 11 | 2.5 minutes |
| E. Training, sequence, outcome | 12, 13, 14 | 3.5 minutes |
| All | Questions, using slide 15 | As allowed |

For four people, Person A also presents slide 4. For three people, one person takes A+B, one takes C, one takes D+E.

## Room checklist

- Decide who will point at the matrix. Only one person should.
- Practise the ransomware story once, in under 40 seconds.
- Agree the wireless answer before the presentation, because it is the easiest score to challenge.
- Put the group’s names on slide 1.
- Have the written report available for the residual-risk table. Do not try to put all sixteen residual rows on a slide.
