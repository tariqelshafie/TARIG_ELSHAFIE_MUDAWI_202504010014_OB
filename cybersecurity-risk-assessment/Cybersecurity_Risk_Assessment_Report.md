# Cybersecurity Risk Assessment and Mitigation Report

**Scenario organisation:** Northbridge Advisory Services  
**Document type:** Group written report  
**Assessment date:** 24 November 2026  
**Prepared by:** [Add the names and student IDs of the 3–5 group members]  
**Classification of this document:** Coursework. The firm below is a scenario created for this assignment.

---

## How to use this submission

This folder contains the two required products:

| File | Purpose |
| --- | --- |
| `Cybersecurity_Risk_Assessment_Report.md` | Written report covering all three assignment tasks |
| `Group_Presentation.md` | Slide-by-slide group presentation, with speaker notes and a suggested split of speaking roles |

Add your names on the cover before submission. The ratings are reasoned judgements about this scenario, not the result of a live scan. Every member should be able to explain the likelihood and impact scores, because those judgements are the part a marker is most likely to question.

This report recommends defensive security measures for a small business. It does not describe how to attack a network.

---

## Executive summary

Northbridge Advisory Services is a single-office professional firm of about 25 people. Staff use a shared computer network to work with client personal data, payroll, tax papers, and the firm’s own financial records. The network joins staff computers, a file server, printers, wireless access points, and the internet. Cybersecurity is limited: there is no managed firewall, no multi-factor authentication, file shares are open to every staff member, wireless guests sit on the same network as the file server, and the only backup is a weekly copy kept in the same office and never tested.

Sixteen risks were assessed with a qualitative method. Likelihood and impact were each scored from 1 to 5. The risk score is likelihood multiplied by impact. Scores of 15 to 25 are High, 7 to 14 are Medium, and 1 to 6 are Low.

Eight risks are High. The four that should be treated first, each scoring 20, are:

1. Ransomware spreading across the flat network and encrypting the file server.
2. Phishing and business email compromise.
3. Unauthorised access to client and financial files because access control is weak.
4. Inability to restore data, because backups are incomplete, on-site, and untested.

Four further High risks (score 16) are missing security updates, malware from email, the web, or USB drives, the lack of any monitoring, and staff using personal computers from home.

The mitigation plan is sized for a small business. It does not require a security operations centre. The first month should be spent on multi-factor authentication, tighter file permissions, a tested offline backup, standard endpoint protection, and a short staff briefing. The following quarter should add a business firewall, separate wireless networks, a patching routine, disk encryption, and a one-page incident plan. Later work covers network segmentation, basic logging, and a proper remote-access arrangement.

If that plan is carried through, the assessment judges that none of the sixteen risks would remain High. Four would remain Medium and need active management: ransomware, phishing, misuse of access, and limited monitoring. The rest would fall to Low. The largest expected outcomes are fewer successful account takeovers, a network that contains an incident instead of losing every file at once, and a tested way to restore the business.

The firm processes personal data. Under Malaysia’s Personal Data Protection Act 2010, and the stronger duties introduced by the Personal Data Protection (Amendment) Act 2024, a business in this position needs practical security steps and a breach-notification procedure. This report is a coursework assessment, not legal advice. Management should confirm current duties with a qualified adviser.

---

## 1. Introduction

### 1.1 Purpose

The group was appointed as cybersecurity managers for a small business whose management is worried about security threats, unauthorised access, data breaches, and network attacks. This report does three things the brief requires:

1. Identify the information assets, network resources, threats, vulnerabilities, possible incidents, and business impacts.
2. Assess each risk for likelihood, impact, and risk level, and present the result in a register and a matrix.
3. Propose a mitigation plan covering controls, preventive, detective, and corrective measures, network security, staff awareness, priorities, and expected outcomes.

### 1.2 The scenario organisation

Northbridge Advisory Services is a bookkeeping, payroll, and tax-support firm. It has one office, about 25 employees, and a client list of other small businesses. The firm was chosen because it matches the brief exactly, and because the data it holds is more sensitive than a typical retail shop: identity documents, bank details, salaries, and tax workings.

A normal day depends on the network. Staff open client files from a shared file server, exchange work by email, print engagement letters, and reach cloud accounting software and the internet. A few staff also work from home, usually on a personal laptop, and move files by email or USB drive.

The current network is simple and flat. An internet router from the service provider provides network address translation and a basic wireless function. Two consumer wireless access points extend that network. Staff computers, the file server, printers, and visitors all end up on the same local network. There is no separate server zone and no separate guest network.

### 1.3 Scope

In scope:

- The office local network, including computers, the file server, printers, wireless access points, and the internet connection.
- The information stored or sent on that network, including email and the firm’s cloud accounting service, because loss of those channels would expose the same client data.
- People, because most incidents in a firm of this size start with a person rather than a broken firewall rule.
- Paper records and the physical office, where they create a direct path to the same information.

Out of scope:

- A penetration test, vulnerability scan, or configuration review of a real network. The findings follow from the scenario.
- A full legal compliance audit.
- National critical-infrastructure duties. A firm of this size and role is assessed here as an ordinary small business.

### 1.4 Assumptions

- About 25 staff use roughly 22 Windows computers and one Windows file server.
- Email is a cloud mailbox service. The firm also uses a cloud accounting product for some clients.
- Antivirus is present on most computers but is not centrally managed. Several people are local administrators of their own PCs.
- There is no multi-factor authentication on email or the file server.
- Some passwords are shared, including the wireless password. The wireless password has not been changed for a long time.
- File shares for clients and finance grant broad access to all staff.
- Once a week, one person copies files to an external disk. The disk stays in the office. Nobody has tried a full restore.
- There is no written security policy, no asset list, no joiner-mover-leaver process, and no incident plan.
- Management will fund modest controls if the risk is explained in business language. It will not fund a 24-hour security team.

### 1.5 Method

The assessment follows the shape of ISO 31000 and NIST Special Publication 800-30, scaled to a coursework qualitative review:

1. Identify assets and the harm that would matter to the business.
2. Identify threats and the vulnerabilities that let those threats succeed.
3. Estimate likelihood and impact with the scales in Section 3.
4. Rank the risks and treat the highest first.
5. Recommend controls, then re-score the residual risk those controls should leave.

A threat is something that can cause harm. A vulnerability is a weakness that the threat can use. A risk is the combination of the two, judged by how likely it is and how bad it would be. A control is a measure that reduces likelihood, impact, or both.

Confidentiality, integrity, and availability are used throughout. Client data must stay confidential. Financial figures must stay accurate. The firm must be able to open its files on a working day.

---

## 2. Identification of potential security risks

### 2.1 Information assets

An asset is anything the firm needs to protect. The important assets are the information, not the hardware. The hardware matters because it is where that information sits.

| Asset | Examples | Classification | Why it matters | Main security need |
| --- | --- | --- | --- | --- |
| Client personal data | Names, identity numbers, addresses, phone numbers, bank account numbers | Restricted | Privacy duties and client trust. A breach affects every client whose file is stored. | Confidentiality |
| Client financial and tax records | Ledgers, payroll calculations, tax workings, source documents | Restricted | Errors or leaks cause client loss, penalties, and claims against the firm. | Confidentiality and integrity |
| The firm’s own financial records | Invoices, bank details, management accounts | Confidential | Fraud and business-email compromise target these records. | Integrity and confidentiality |
| Staff payroll and HR records | Salaries, identity documents, emergency contacts | Restricted | The firm is also a data user in respect of its own people. | Confidentiality |
| Mailboxes and contact lists | Email, client instructions, payment requests | Confidential | A mailbox is both a data store and a way to impersonate the firm. | Confidentiality and integrity |
| Credentials | Passwords, wireless key, administrator passwords, cloud admin accounts | Restricted | One stolen administrator password can expose every asset above. | Confidentiality |
| Backups | The weekly external disk and any cloud copies | Restricted | A backup is a second copy of the crown jewels. It is also the only recovery path. | Availability, confidentiality, integrity |
| Paper files and printouts | Signed letters, identity copies left on desks and in the printer tray | Confidential | Paper bypasses every network control. | Confidentiality |

Classification used in this report:

- **Restricted** — client personal data, financial records, and credentials. Access only for the staff who need that file for current work.
- **Confidential** — other business records. Access for staff, not for visitors.
- **Internal** — ordinary working material that would be awkward but not damaging if disclosed.
- **Public** — marketing material the firm is happy to show on its website.

### 2.2 Network resources

| Resource | Role | What goes wrong if it is lost or misused |
| --- | --- | --- |
| File server | Holds client files and the firm’s shared records | The single largest data store. Encryption, theft, or disk failure stops the firm and may disclose every client. |
| Staff computers | Day-to-day work, email, browsers, USB | The usual starting point for phishing and malware. A local administrator account makes the damage worse. |
| Internet gateway | The office’s path to email, cloud software, and clients | Currently a consumer router. It is not a managed firewall. If it fails, the office stops. If it is loose, the office is exposed. |
| Wired network | Connects the server, computers, and printers with no separation | Any device on the network can try to reach the server. |
| Wireless access points | Staff and visitor connectivity | A shared password, and visitors on the same network as the server, removes the building wall as a security boundary. |
| Printers and the copier | Printing, scanning, stored jobs, address books | Often ignored. They can store copies of tax documents and, if left on default passwords, become a foothold on the flat network. |
| Cloud email and accounting services | Mail and some live client books | Mis-shared links, a stolen mailbox, or a weak supplier account expose data without touching the file server. |
| Backup disk | The only recovery copy | Kept in the same room as the server, so fire, theft, and ransomware can take both. |
| Home computers and USB drives | Informal remote work | Unmanaged, often unencrypted, and easy to lose. |

There is no inventory today. The first practical task in the mitigation plan is to write one. An asset that nobody has listed will be missed by backups, patching, and account removal.

### 2.3 How the pieces fit together

```text
                         Internet
                            |
                  ISP router (NAT only)
                            |
              Unmanaged switch / flat LAN
             /      |        |        \
      Staff PCs   File     Printers   Wireless
                  server              /      \
                                 Staff phones  Visitors
                                 Home PCs via email and USB
```

Two facts drive most of the risks. First, the valuable data is concentrated on one file server and in email. Second, almost every device can reach that server, and almost every person can open the shares. An incident does not stay small.

### 2.4 Current weaknesses

The brief says the business has limited cybersecurity measures. The weaknesses below are the ones that make the threats realistic. They are ordinary small-office gaps, not exotic flaws.

| Area | What exists | Weakness |
| --- | --- | --- |
| Perimeter | ISP router with network address translation | No documented firewall policy, no blocking of unwanted outbound traffic, no separation of guests. |
| Identity | Local and cloud logins; some shared accounts | No multi-factor authentication. Passwords are reused. Shared logins mean there is no way to say who did what. |
| Access to files | Shared folders for clients and finance | Broad rights. A receptionist can open a payroll file that only two accountants need. |
| Endpoints | Antivirus on most PCs | Not monitored. Users can often install software. Disks are not encrypted. |
| Patching | Updates happen when someone remembers | No owner, no deadline, no check that the server was actually updated. |
| Wireless | One password for a long time | The password is known to former staff and regular visitors. Guests share the staff network. |
| Backup | Weekly copy to a disk in the office | Not offline from the server’s point of view if the copy is left attached. Never restored in a test. No list of what is included. |
| Monitoring | None | No one would know about a strange login at midnight unless a client complained. |
| People | Helpful staff, no training | Payment-change emails and fake invoices are believable in this line of work. |
| Remote work | Personal laptops, email, USB | No company remote-access method. |
| Physical | Open office; server under a desk | Anyone who can walk to the desk can reach the server, the backup disk, or a printed identity document. |
| Paper | Printing is constant | Output trays and unlocked cabinets. |
| Suppliers | Cloud email and accounting | No one has checked multi-factor authentication, sharing defaults, or what the supplier does if it is breached. |
| Response | Nothing written | The first hour of an incident would be spent deciding who is in charge. |

### 2.5 Threats

Threats are grouped by where they come from. Any of them can use the weaknesses above.

**External criminals.** Ransomware groups and opportunistic attackers target small firms because the defences are thin and the data is still valuable to the victim. They do not need a reason to pick Northbridge in particular. They send large volumes of malicious email and reuse stolen passwords.

**Fraudsters.** Business email compromise is a direct fit for a firm that tells clients to pay invoices. A message that looks like a supplier, or like the managing partner, asks for a change of bank account.

**Malicious insiders.** A member of staff, or a recently departed member of staff whose account still works, copies client files. This is less common than error, but the open shares make it easy.

**Negligent insiders.** The more likely human threat. Someone sends a payroll file to the wrong client, plugs in a found USB stick, or posts a password on a note beside the reception phone.

**Lost equipment and physical intruders.** A laptop left in a car. A visitor left alone near the server. A printout taken from the tray.

**Service failures and suppliers.** Disk failure, a router dying on a filing deadline, or a cloud supplier having its own breach. These are not always “hacking”, but they are security incidents because availability and confidentiality still fail.

**Automated noise.** Password guessing against any exposed login, and defacement of a small public website. These matter less than the items above and are scored accordingly.

### 2.6 Vulnerabilities that the threats can use

The vulnerabilities are not separate from the threats. They are the open doors.

- No multi-factor authentication, so a stolen password is enough.
- Excessive file permissions and shared accounts.
- A flat network, so a compromised laptop can reach the file server and the backup disk.
- Wireless sharing a password, with visitors on the inside network.
- Inconsistent patching and unmonitored antivirus.
- Local administrator rights on staff computers.
- Unencrypted disks and USB drives.
- Backups that are untested and stored with the original.
- No logs, so a quiet theft of files looks like a normal day.
- No training, so phishing works.
- Default or unchanged passwords on printers.
- Informal home working on personal computers.
- Physical access to the server, backup disk, and paper files.
- No process to remove access when someone leaves.

### 2.7 Possible incidents

The incidents below are plausible stories for this office. They are written so the group can discuss impact. They are not instructions.

**Incident A — Ransomware on a filing week.** An accountant receives an email that looks like a client sending a scanned invoice. Opening it runs malware on that PC. The person is a local administrator, and the PC can see the file server and the backup disk, which was left plugged in. Files on the server are encrypted. The office cannot prepare payroll. The note on the screen demands payment. Paying does not guarantee the files return, and it may not be lawful to pay. Without a clean backup, the firm rebuilds client files from paper and from whatever clients can resend.

**Incident B — Changed bank details.** A fraudster has already stolen a mailbox password from a previous phishing email, or has spoofed an address that staff do not look at closely. The message tells a client that Northbridge has a new bank account, or tells a Northbridge manager that a supplier has one. Money moves. The breach of confidence is as damaging as the cash.

**Incident C — Quiet copying of client files.** Someone uses a valid password, either a shared one or a phished one, and copies folders over several nights. Nothing is encrypted, so nobody notices. Months later a client asks why their identity details appeared somewhere else. There are no logs to show what was taken.

**Incident D — Laptop stolen from a car.** The laptop has no disk encryption and contains a local copy of working papers, plus a saved email password. The thief, or whoever buys the laptop, has the files without joining the office network at all.

**Incident E — Visitor on the wireless network.** The wireless password is on a card at reception. A visitor connects and is on the same network as the file server. Even without a sophisticated attack, they can see shared folders that do not ask for a further password, or reach a printer administration page that still uses the factory password.

**Incident F — The backup that was never real.** A disk fails on the file server. There is no attacker. The weekly disk is incomplete, or the copy has been failing silently, or the files restore but cannot be opened. The effect on Monday morning is similar to Incident A.

**Incident G — The staff member who left.** An employee resigns and the shared wireless password and a generic “accounts” login are unchanged. They can still read client files from home.

**Incident H — The cloud link.** A staff member shares a folder of source documents with a client using a link that anyone can open. The link is forwarded. The firm does not know.

### 2.8 Potential impact on the business

Impact is wider than a repair bill.

| Impact | What it looks like at Northbridge |
| --- | --- |
| Clients cannot be served | Payroll and tax deadlines are missed while files are unavailable. |
| Money lost directly | A fraudulent transfer, a ransom paid, overtime, new hardware, outside help to rebuild. |
| Money lost indirectly | Clients leave. Professional indemnity insurance may not cover a weak control environment, or the excess and the premium both rise. |
| Privacy harm | Individuals whose identity or bank details were exposed face fraud risk. The firm may have to notify the Personal Data Protection Commissioner and the affected people under the amended Personal Data Protection Act. |
| Integrity harm | If figures are changed rather than stolen, the firm might file wrong numbers and not know. |
| Reputation | The firm’s product is trust. A bookkeeper that loses client data loses the reason clients appointed it. |
| Management time | A small partnership has no spare team. The people who should be serving clients spend weeks on the incident. |
| Legal and contractual | Clients may have signed letters of engagement that promise confidentiality. A breach is also a broken promise. |

The severe end of this scale is not a fine on its own. It is the firm being unable to operate, and unable to show clients that their data was safe, in the same month.

---

## 3. Risk assessment

### 3.1 Scales

Likelihood is the chance that the incident occurs within the next year, given the controls that exist today.

| Score | Likelihood | Meaning in this assessment |
| --- | --- | --- |
| 1 | Rare | Would be surprising even over several years. |
| 2 | Unlikely | Could happen, but not expected this year. |
| 3 | Possible | A reasonable chance within the year. |
| 4 | Likely | Expected within the year if nothing changes. More than one attempt is already normal. |
| 5 | Almost certain | Happens repeatedly, or success is only a matter of time with the current gaps. |

Impact is the plausible business harm if the incident occurs, before any heroic recovery.

| Score | Impact | Meaning in this assessment |
| --- | --- | --- |
| 1 | Insignificant | Absorbed in a few hours. No client data involved. |
| 2 | Minor | Short disruption or a small cash loss. No restricted data disclosed. |
| 3 | Moderate | A few days of disruption, a limited set of records, or a client that has to be told. |
| 4 | Major | A large set of client or financial records, a missed filing season, regulatory notification, or a fraud large enough to hurt. |
| 5 | Severe | The office cannot operate, recovery is in doubt, and the firm’s survival or licence to be trusted is in question. |

**Risk score = likelihood × impact.**

| Score | Risk level | What management should do |
| --- | --- | --- |
| 15–25 | High | Treat before other work. These can stop the firm or expose client data. |
| 7–14 | Medium | Plan and fund in the same programme. Do not ignore them because they are not red. |
| 1–6 | Low | Accept for now, or fold a cheap fix into other work. Review if the business changes. |

The boundaries are deliberate. A score of 6 (3 × 2) is Low. A score of 8 (4 × 2 or 2 × 4) is Medium. A score of 15 and above is High. This keeps a “likely but minor” event from being painted with the same colour as ransomware.

Scores are judgements. Another reasonable assessor might move a single risk by one likelihood point. The top of the list is stable: anything that combines open access to all client files with no tested backup will rate High.

### 3.2 Risk register

Each entry states the risk, why the likelihood is what it is, why the impact is what it is, and the level.

#### R1 — Ransomware encrypts the file server and staff computers

**Description.** Malware, usually delivered by email or a malicious download, encrypts the shared client files and spreads across the flat network. The on-site backup is encrypted or is useless as well.

**Likelihood: Likely (4).** Small professional firms are a routine target. The office has the conditions ransomware needs: email without strong filtering, users who can install software, a flat network, and a backup that is not kept out of reach. It is not scored Almost certain, because not every phishing email succeeds.

**Impact: Severe (5).** Client work stops. Payroll dates are missed. If the backup fails, recovery means rebuilding files by hand. A ransom payment is a poor recovery plan and may not return the data. Confidential files may also have been copied before encryption.

**Level: High (4 × 5 = 20).**

#### R2 — Phishing and business email compromise

**Description.** A staff member acts on a fraudulent email, or a mailbox is taken over. Criminals then watch the firm’s conversations and send payment-change instructions to the firm or to its clients.

**Likelihood: Almost certain (5).** Phishing attempts are already a normal feature of business email. In a finance firm they are well written, because invoices and bank details are everyday messages. There is no multi-factor authentication and no training, so a single tired click is enough.

**Impact: Major (4).** One successful payment fraud is a direct loss and a client incident. A stolen mailbox also exposes every attachment in that mailbox. It is not scored Severe on its own, because the firm might still have its file server. It becomes Severe if it is the doorway to R1.

**Level: High (5 × 4 = 20).**

#### R3 — Unauthorised access to client and financial files

**Description.** Someone reads or copies restricted files without a business need. The route may be an excessive share permission, a shared password, a former employee’s account, or a stolen password used against a service that has no second factor.

**Likelihood: Likely (4).** The permissions already allow every staff member to open folders they do not need. Shared accounts and unchanged wireless passwords extend that to people who should have no access at all. Whether anyone has already copied files is unknown, because there are no logs. The condition for the incident is present every day.

**Impact: Severe (5).** The files are the most sensitive asset the firm holds. A broad exposure of identity and bank details harms clients, triggers notification duties, and destroys the firm’s reputation. Integrity is also at risk if figures are changed.

**Level: High (4 × 5 = 20).**

#### R4 — Backups fail when they are needed

**Description.** The firm cannot restore client files after ransomware, disk failure, fire, or theft. The weekly copy is incomplete, corrupted, still attached to the infected network, or has never been proven to restore.

**Likelihood: Likely (4).** Untested backups fail often. A process that depends on one busy person, with no log of success or failure, will eventually skip a week or copy the wrong folders. The disk sits in the same office, so one physical event takes the original and the copy.

**Impact: Severe (5).** This is the difference between a bad week and a business that cannot reconstruct its clients’ affairs. The impact is scored on the day the backup is needed, not on a normal Tuesday.

**Level: High (4 × 5 = 20).**

#### R5 — Unpatched systems are compromised

**Description.** The file server or a staff computer is missing a known security update, and an attacker or a malware kit uses that weakness.

**Likelihood: Likely (4).** There is no owner for updates and no report that shows which machines are behind. Over a year, at least one important machine will be missing a fix for a weakness that is already being used widely.

**Impact: Major (4).** A weakness on the file server can expose every share. A weakness on a PC is often the first step into ransomware. It is Major rather than Severe because the harm still depends on what the attacker does next, which is scored under R1 and R3.

**Level: High (4 × 4 = 16).**

#### R6 — Malware from email, websites, or removable media

**Description.** A malicious attachment, a fake browser update, or a USB drive infects a workstation. Even when it is not full ransomware, it can steal passwords or sit quietly and copy files.

**Likelihood: Likely (4).** Staff exchange spreadsheets and scanned documents all day, and USB drives are an approved habit. Antivirus that nobody watches will miss some of this, and a local administrator can disable it.

**Impact: Major (4).** Password theft plus open file shares is enough for a serious breach. The score stays at Major because some infections are caught by basic antivirus before they spread.

**Level: High (4 × 4 = 16).**

#### R7 — An intrusion goes unnoticed

**Description.** The firm has no central logs, no alerting, and no one assigned to look. A stolen mailbox or a slow copy of client files continues until a client, a bank, or a ransom note reveals it.

**Likelihood: Likely (4).** The absence of monitoring is certain. Given R2 and R3, an event worth detecting is likely this year. The risk scored here is the late discovery, which makes every other incident worse.

**Impact: Major (4).** Late discovery means more files taken, more fraudulent payments, and a notification that has to say the firm does not know what was accessed. That uncertainty is itself damaging.

**Level: High (4 × 4 = 16).**

#### R8 — Insecure home working and personal devices

**Description.** Client files are handled on a personal laptop, sent to a personal mailbox, or carried on a USB drive, with no encryption and no company control over that device.

**Likelihood: Likely (4).** The scenario already includes this practice. It will continue whenever someone works from home, because there is no approved alternative.

**Impact: Major (4).** A lost laptop or an infected home computer discloses restricted files and stored passwords. One device is not the whole server, so the impact is Major rather than Severe.

**Level: High (4 × 4 = 16).**

#### R9 — Unauthorised use of the wireless network

**Description.** A visitor, a neighbour, a former employee, or anyone who has seen the shared password joins the staff network. From there they can attempt to reach the file server and printers.

**Likelihood: Possible (3).** The password is widely known, which makes the attempt easy. It is not scored Likely, because a casual visitor often only wants the internet, and reaching the files still takes a further step if the shares ask for a password. The risk becomes worse if some shares do not.

**Impact: Major (4).** A successful connection places an unknown device inside the trust boundary. Combined with open shares or a default printer password, client data is exposed.

**Level: Medium (3 × 4 = 12).**

#### R10 — Loss or theft of an unencrypted computer

**Description.** A laptop or the backup disk is lost or stolen, and the data on it can be read by whoever holds it.

**Likelihood: Possible (3).** Laptops leave the office, and the backup disk is portable. Loss is a normal business event over a few years. It is not scored higher because not every staff member takes a laptop home.

**Impact: Major (4).** Unencrypted working papers and saved passwords are restricted data. The set of records on one laptop is usually smaller than the whole server, so this stays Major.

**Level: Medium (3 × 4 = 12).**

#### R11 — Insider mistake or misuse

**Description.** A staff member sends the wrong client’s file to another client, copies a folder to take to a new job, or changes records. The person may already be authorised at a technical level because permissions are so wide.

**Likelihood: Possible (3).** Mis-addressed email is common in every office. Deliberate theft is less common. Possible reflects the mix: error is realistic this year; mass theft is not assumed.

**Impact: Major (4).** One payroll file sent to the wrong company is already a privacy incident. A departing employee who takes the client list harms the firm commercially and legally.

**Level: Medium (3 × 4 = 12).**

#### R12 — A printer or other unmanaged device is misused

**Description.** A printer, copier, or similar device still has a default password, stores scanned tax documents, and sits on the same network as the file server.

**Likelihood: Possible (3).** These devices are often overlooked, and the scenario gives them no special protection. A random scan of the whole internet is less relevant, because they are behind the router. The realistic paths are a person on the wireless network, or malware already on a PC.

**Impact: Moderate (3).** Stored print jobs can contain identity documents. As a foothold, the printer is a stepping stone rather than the data store itself. The severe outcomes are scored under R1 and R3.

**Level: Medium (3 × 3 = 9).**

#### R13 — Loss of internet or of a single network device

**Description.** The consumer router fails, the service provider has an outage, or a simple denial-of-service condition cuts the office off from email and cloud software.

**Likelihood: Possible (3).** Single connections fail. A small firm is not a likely target for a sustained, tailored denial-of-service attack, so this is not scored higher. Ordinary outages and a router with no spare are enough.

**Impact: Moderate (3).** A day without email during a filing period is painful and may miss a deadline. Client files on the local server may still be usable. A multi-day outage would be worse; Moderate is the likely case.

**Level: Medium (3 × 3 = 9).**

#### R14 — Physical access to the server, backup disk, or paper files

**Description.** Someone in the office, a contractor, or an intruder takes the backup disk, reads papers on a desk, or connects a device directly to the server under the desk.

**Likelihood: Unlikely (2).** The office is a normal workplace with staff present. A break-in aimed at a small firm’s server is not the most likely event this year. Carelessness with printouts is more likely than a break-in, and that carelessness is also reflected in R11.

**Impact: Major (4).** The server and the only backup are in the same place. Physical theft of both is a Severe-shaped event, but a more plausible physical incident is a stolen disk or a folder of papers, which is Major.

**Level: Medium (2 × 4 = 8).**

#### R15 — Cloud service misconfiguration or a supplier incident

**Description.** A sharing link is too open, an administrator account for email or the accounting service has no second factor, or the supplier suffers a breach that includes Northbridge data.

**Likelihood: Possible (3).** Open sharing links are a common mistake. A full breach of a major supplier is less common but is outside the firm’s control and has happened to widely used services.

**Impact: Moderate (3).** The harm depends on which library was shared. A single open folder is serious for that client. It is not automatically the whole file server. A major supplier breach affecting many clients would be re-scored to Major at the time.

**Level: Medium (3 × 3 = 9).**

#### R16 — Defacement or nuisance abuse of the public website

**Description.** The firm’s public brochure website is changed by an attacker, or its contact form is used only to send junk. The site is separate from the office network.

**Likelihood: Unlikely (2).** Simple brochure sites are defaced, but a site with no client data and no connection to the file server is a low-value target compared with the office itself.

**Impact: Minor (2).** Embarrassment and a short period of looking unprofessional. No restricted data, provided the website really is separate and does not reuse the office administrator password. If it does reuse that password, the incident stops being R16 and becomes a credential issue under R2 and R3.

**Level: Low (2 × 2 = 4).**

### 3.3 Risk summary

| ID | Risk | L | I | Score | Level |
| --- | --- | --- | --- | --- | --- |
| R1 | Ransomware across the flat network | 4 | 5 | 20 | High |
| R2 | Phishing and business email compromise | 5 | 4 | 20 | High |
| R3 | Unauthorised access to restricted files | 4 | 5 | 20 | High |
| R4 | Backup cannot be restored | 4 | 5 | 20 | High |
| R5 | Missing security updates | 4 | 4 | 16 | High |
| R6 | Malware from email, web, or USB | 4 | 4 | 16 | High |
| R7 | Intrusion goes unnoticed | 4 | 4 | 16 | High |
| R8 | Personal devices and informal remote work | 4 | 4 | 16 | High |
| R9 | Weak, shared wireless network | 3 | 4 | 12 | Medium |
| R10 | Lost or stolen unencrypted device | 3 | 4 | 12 | Medium |
| R11 | Insider mistake or misuse | 3 | 4 | 12 | Medium |
| R12 | Printer or unmanaged device | 3 | 3 | 9 | Medium |
| R13 | Internet or gateway outage | 3 | 3 | 9 | Medium |
| R15 | Cloud misconfiguration or supplier incident | 3 | 3 | 9 | Medium |
| R14 | Physical access to systems or paper | 2 | 4 | 8 | Medium |
| R16 | Public website defacement | 2 | 2 | 4 | Low |

Eight High, seven Medium, one Low. No High risk depends on a novel attack. Each one is a normal threat meeting an open weakness.

### 3.4 Risk matrix

Read likelihood down the rows and impact across the columns. The number in each occupied cell is the score. Empty cells are score bands with no current risk, shown so the scale is visible.

| Likelihood \ Impact | 1 Insignificant | 2 Minor | 3 Moderate | 4 Major | 5 Severe |
| --- | --- | --- | --- | --- | --- |
| 5 Almost certain | Low (5) | Medium (10) | High (15) | **High (20): R2** | High (25) |
| 4 Likely | Low (4) | Medium (8) | Medium (12) | **High (16): R5, R6, R7, R8** | **High (20): R1, R3, R4** |
| 3 Possible | Low (3) | Low (6) | **Medium (9): R12, R13, R15** | **Medium (12): R9, R10, R11** | High (15) |
| 2 Unlikely | Low (2) | **Low (4): R16** | Low (6) | **Medium (8): R14** | Medium (10) |
| 1 Rare | Low (1) | Low (2) | Low (3) | Low (4) | Low (5) |

The dangerous corner is the top right. R1, R2, R3, and R4 sit there. R16 sits alone in the low band. The matrix is a communication tool. The register, not the colour, is what the mitigation plan follows.

### 3.5 Prioritisation

Priority is the risk level, with ties broken by a simple question: if this goes wrong, can the firm still open on Monday and still tell the truth to clients?

| Priority | Risks | Why this group comes first |
| --- | --- | --- |
| 1 — Treat immediately | R1, R2, R3, R4 | Each scores 20. Together they describe the worst week: a fraudulent email, broad access to every file, encryption of the server, and no restore. |
| 2 — Treat in the same programme | R5, R6, R7, R8 | Each scores 16. They are the routes into Priority 1 and the reason an incident would be discovered late. |
| 3 — Planned reduction | R9, R10, R11 | Score 12. Real client-data risks, but each affects a smaller path than an open share on the server. |
| 4 — Schedule with other work | R12, R13, R14, R15 | Scores 8 or 9. Worth fixing, especially where the fix is cheap, such as printer passwords and a locked cabinet. |
| 5 — Accept and watch | R16 | Score 4. Keep the website separate and do not reuse office passwords. Revisit if the site starts collecting client data. |

Priority 1 is not four separate projects. Multi-factor authentication reduces R2 and R3. A tested offline backup reduces R1 and R4. Removing local administrator rights reduces R1, R5, and R6. The plan in Section 4 is ordered by these shared fixes, not by buying a product for every row.

### 3.6 Risk appetite

A small firm cannot reduce every score to zero, and it should not pretend to. The appetite recommended here is:

- **No High risk is accepted.** A High risk means a realistic chance of losing client data or the ability to operate.
- **Medium risks may remain for a time** if a control is scheduled, an owner is named, and the residual score is written down.
- **Low risks may be accepted** where further spending would not change client outcomes.

This appetite should be agreed by the partners. If they accept a High risk, that decision needs to be written down, with the name of the person who accepted it. Silence is not acceptance. It is an unowned risk.

---

## 4. Risk mitigation plan

### 4.1 Approach

Four responses exist. The plan uses them honestly.

| Response | Where it is used |
| --- | --- |
| Treat | Almost every risk. Reduce likelihood, impact, or both with a control the firm can actually run. |
| Transfer | Cyber insurance and the contracts with cloud suppliers, after the basic controls exist. Insurance does not patch a server or restore a file that was never backed up. |
| Tolerate | R16, and the residual Medium risks that remain after the funded controls, provided they are reviewed. |
| Terminate | Stop the dangerous practice rather than add technology. In particular, stop moving client files on personal USB drives, and stop using shared logins. |

Controls are also typed the way the brief asks:

- **Preventive** controls stop the incident or make it much harder.
- **Detective** controls show that something is happening.
- **Corrective** controls limit the damage and restore the business after it has happened.

A backup is corrective. It does not stop ransomware. Multi-factor authentication is preventive. It does not restore a file. The firm needs both, which is why R1 and R4 are separate risks and are both Priority 1.

The plan is aligned to the NIST Cybersecurity Framework 2.0 functions, in language the office can use: know what you have (Identify), decide who is responsible (Govern), reduce the easy wins (Protect), notice trouble (Detect), deal with it (Respond), and get files back (Recover). ISO/IEC 27001 Annex A is a useful checklist later. It is not a demand that this firm become certified.

### 4.2 Controls mapped to the risks

| Control | Type | Risks reduced | Priority |
| --- | --- | --- | --- |
| Multi-factor authentication on email, cloud accounting, remote access, and administrator accounts | Preventive | R2, R3, R8, R15 | 1 |
| Unique accounts for every person; remove shared logins; remove access on the day someone leaves | Preventive | R3, R11, R9 | 1 |
| Restrict file shares to the people who need each client or payroll folder | Preventive | R3, R11 | 1 |
| Offline or immutable backup, with a written list of what is backed up and a quarterly restore test | Corrective | R1, R4, R13 | 1 |
| Managed antivirus or endpoint detection on every computer, including the server, with someone to read the alerts | Preventive and detective | R1, R6, R7 | 1 |
| Staff briefing now, then short refresher training and a phishing exercise | Preventive | R2, R6, R11 | 1 |
| One-page incident plan: who to call, how to unplug a suspect PC, who speaks to clients | Corrective | R1, R2, R7 | 1 |
| Business firewall to replace “the ISP box is the firewall” | Preventive | R1, R5, R9, R13 | 2 |
| Security updates owned by a named person, applied at least monthly, sooner when the update is critical | Preventive | R5, R6, R12 | 2 |
| Remove everyday local administrator rights | Preventive | R1, R5, R6 | 2 |
| Disk encryption on every laptop and on the backup disk | Preventive | R8, R10, R14 | 2 |
| Separate staff and guest wireless; change the staff password; turn off the password card at reception | Preventive | R9, R14 | 2 |
| Change printer passwords; update printer firmware; stop printers from storing jobs longer than needed | Preventive | R12 | 2 |
| Email settings: mark external mail, block obvious executable attachments, turn off legacy sign-in that bypasses multi-factor authentication | Preventive | R2, R6 | 2 |
| Written rule that client files stay in the firm’s systems, not on personal email or random USB drives | Preventive | R8, R10, R11 | 2 |
| Network segmentation: staff, servers, printers, guests, and administration on separate segments | Preventive | R1, R9, R12 | 3 |
| Keep security logs from the firewall, the file server, and email, and look at them weekly | Detective | R3, R7, R11 | 3 |
| Company remote access, so home working does not mean a personal laptop full of client files | Preventive | R8, R10 | 3 |
| Lock the server and the backup process in a cabinet; clear-desk rule; shred paper | Preventive | R14, R11 | 3 |
| Check the cloud services: multi-factor authentication for admins, sharing links that expire, and a note of what data sits there | Preventive and detective | R15, R3 | 3 |
| A spare way to reach the internet for deadline days, even if it is a modest mobile link | Corrective | R13 | 4 |
| Keep the public website on its own hosting account with its own password | Preventive | R16 | 5 |

### 4.3 Preventive measures

These are the measures that stop an incident before client data leaves or files are encrypted.

**Identity.** Every person has their own login. No “accounts” password on a sticky note. Multi-factor authentication is required for email, the accounting service, and any administrator. Administrator work uses a separate administrator account, not the account that reads email. When someone joins, they receive only the folders they need. When they leave, access ends the same day, and the wireless password changes if they knew it.

**Files.** The client share is split so that a given client’s folder is available to the team working on that client. Payroll is available to the payroll team. The old “everyone can open everything” permission is removed. This single change reduces the harm of a stolen ordinary password.

**Devices.** Standard staff cannot install software. Security updates are applied on a schedule. Disk encryption is turned on before a laptop is allowed to hold client files. USB storage is blocked except for a small set of encrypted drives that the firm owns, if the business still truly needs them. In most cases email to a client, sent from the company mailbox, replaces the USB stick.

**Network.** A business firewall is the edge of the network. Inbound access from the internet is closed unless there is a documented reason. Guest wireless can reach the internet and nothing else. Staff wireless is a different name and a different password. Printers cannot start connections to the file server. The file server accepts file-sharing connections from staff computers only.

**Email.** External messages are marked as external. Staff are told that a bank-detail change always requires a second check by a phone call to a known number, not to a number in the email. This rule prevents more fraud in a firm like this than any expensive product.

**People and paper.** A clear desk at the end of the day. The printer tray is emptied. Identity copies go into a shredder, not the recycling bin. The server moves into a locked cabinet. The backup disk is not left on top of it.

### 4.4 Detective measures

Prevention will fail sometimes. Detection is how the firm finds out in days rather than months.

- Turn on audit logs for the file server (failed and successful access to sensitive folders) and for email (sign-ins, forwarding rules, mass downloads).
- Send firewall and server logs to one place, even if that place is a single secured workstation or a modest cloud log service. A small firm does not need a large security-information product to make a start.
- Assign a person to look once a week for: sign-ins from an unexpected country, a mailbox that suddenly forwards mail externally, a user reading far more folders than usual, and antivirus detections.
- Ask the endpoint-protection product to email alerts to two people, not to an inbox nobody opens.
- Tell staff how to report a suspicious email in one step, and thank them when they do. Detection by a person is still the most common alarm in a 25-person firm.
- Once a month, check that the backup job succeeded. Once a quarter, restore a set of files and open them. A backup that is not restored is a rumour.
- Review cloud sharing links quarterly. Remove links that do not expire.

The aim is a shorter time between the incident starting and a person knowing. R7 is High today because that time is “until a client notices”.

### 4.5 Corrective measures

Corrective measures assume the incident has already started.

**One-page plan, agreed before anything happens.**

1. The person who notices tells a named partner and a named deputy. They do not spend the first hour debating whether it is serious.
2. If a computer is encrypting files, it is disconnected from the network immediately. The file server is disconnected if encryption is spreading. This is a business decision that should be pre-agreed so a staff member is not afraid to act.
3. Passwords that may be stolen are reset, starting with email and administrator accounts. Sessions are signed out.
4. The firm restores from the offline backup after a competent person is sure the backup is clean. Restoring too early, onto a network that is still infected, encrypts the backup as well.
5. A simple log is kept: what happened, when, who was told, what was restored.
6. Clients and individuals are told what the firm actually knows, not what it hopes. Notification to the Personal Data Protection Commissioner is considered as soon as personal data may have been exposed. The timing and the content should follow the amended Act and the firm’s adviser’s instruction, which ought to be written into this page before an incident, not during one.
7. Within two weeks the partners record what failed and which control would have stopped it. The register is updated.

**Backups, specified so they can actually be used.** Follow a 3-2-1 pattern in plain terms: three copies, on two kinds of storage, with one copy offline or immutable so that ransomware on the server cannot encrypt it. For this firm the three copies are the live server, a local backup, and an off-site or cloud backup that the server cannot overwrite. Test a restore every quarter and record the time it took. That time is the real recovery-time figure, and it belongs in the incident plan.

**Insurance.** After the controls above exist, the firm should ask its broker what cyber insurance requires and what it will not pay. Insurers commonly ask about multi-factor authentication and backups. Buying a policy instead of those controls often means the policy will not respond.

### 4.6 Network security recommendations

The target is still a small-office network. It is the same business, with boundaries added.

```text
                              Internet
                                 |
                      Business firewall
                      (rules written down)
            _____________|________________
           |        |         |           |
        Guest     Staff     Server      Printers
        wireless  computers  segment     segment
        (internet  |         |
         only)     |         +-- file server
                   |         +-- backup job to an
                   |             offline / immutable copy
                   +-- company laptops only
```

**Firewall.** Replace the assumption that a consumer router is a security boundary. The firewall should:

- Block unsolicited inbound connections.
- Allow staff computers to reach the file server only on the file-sharing ports that are actually used.
- Allow printers to be printed to, and block printers from opening connections back to computers and the server.
- Allow the guest network to reach the internet only.
- Block remote-administration of the firewall from the internet. Administrators manage it from inside the office or through a secured remote method.
- Use DNS filtering or a similar reputable block list to stop computers reaching known malicious sites. This is a reasonable, low-effort control. It is not a promise that every phishing site will be caught.

**Segmentation.** Separate network segments, even on one small managed switch, stop a guest or a printer from being “inside”. This is the structural fix for the flat network that makes R1 so severe. If budget forces a sequence, separate the guest network in the first month, and separate servers and printers in the following quarter.

**Wireless.** Two network names. Guests do not share a password with staff. The staff password is long, stored in a password manager, and changed when someone who knew it leaves. WPA3 is preferred where the access points support it; WPA2-AES is the minimum. The old WEP and WPA options should be off. Enterprise authentication with individual logins is better still, and can wait until accounts are unique and multi-factor authentication is in place. Hiding the network name is not a security control.

**Endpoint protection.** Every computer, including the server, runs protection that the firm can see from one console. Detections create an alert. The product is set by policy, not left for each person to configure. Where the firm already pays for a business mail platform, a business tier that includes device management and endpoint protection is often better value than three separate tools.

**Access control.** This is network security as much as the firewall is. A firewall cannot save a file share that everyone can read. Unique accounts, least privilege, multi-factor authentication, and removal of local administrator rights are part of the network recommendation, not a separate “IT policy” topic.

**Remote access.** Home users connect by a company method: a managed laptop on a virtual private network, or a cloud desktop, or a tightly controlled remote application. They do not copy the client folder onto a personal computer. The virtual private network requires multi-factor authentication. The file server is not exposed directly to the internet to “make home working easy”.

**Administration.** The firewall, wireless access points, server, and printers have unique administrator passwords stored in a password manager. Factory passwords are changed before a device is used. Firmware is updated.

**What this plan does not recommend.** It does not recommend an open remote-desktop port on the internet, a shared administrator password “for convenience”, or turning off security software because it slows a PC. Those choices recreate the current risks.

### 4.7 Employee awareness and training

Technology will not stop a staff member who believes a client has changed bank details. Training is a control, and it needs an owner, a slot in the calendar, and a record of who attended. It is not a poster.

**Who.** Every person who uses email or client files, including the partners. Partners who skip training teach the office that the rules are optional. New starters receive the briefing in their first week, before they are given a full set of folders.

**What the first session covers, in about 90 minutes.**

- Which information is restricted, and why a client’s identity document is not an ordinary attachment.
- How to spot a suspicious email without being asked to become an expert. Unexpected invoice, urgency, secrecy, a changed bank account, a link that does not match the firm’s usual way of working.
- The rule for payment changes: phone a known number. Never use the number in the email that asked for the change.
- How to report a suspicious message, and that reporting a near-miss is a success.
- Passwords and multi-factor authentication. Why the wireless password is not written at reception.
- What not to do at home: no client files on a personal laptop or a personal mailbox.
- The desk and the printer: papers away, shredder used.
- What to do if they think they clicked. Early reporting limits harm. Blame does the opposite.

**How to keep it alive.**

- Ten minutes in a monthly team meeting, using one real example with the names removed.
- Two short phishing exercises a year, run by the firm or a reputable service. The result is used to coach people, not to shame them in public. Anyone who clicks receives a five-minute follow-up, not a punishment.
- A one-page acceptable-use note: what the network is for, that accounts are personal, that client data stays in firm systems, and how to report an incident.
- A record of attendance. If a privacy incident later occurs, the firm should be able to show that staff were told.

**What success looks like.** Staff report suspicious emails most weeks. At least one report turns out to be a real attempt. Bank-detail changes are verified by phone without a manager having to insist each time. Nobody is surprised by the incident plan, because they have heard it once.

### 4.8 Implementation priorities

Times below are sequence, not a promise about a particular calendar. Owner means a role at Northbridge. The group can map roles onto job titles when they present.

| Order | Action | Owner | Effort for this firm | Depends on | Expected outcome |
| --- | --- | --- | --- | --- | --- |
| 1 | Turn on multi-factor authentication for email and cloud services. Turn off sign-in methods that skip it. | Partner plus the person who administers email | Low. Usually included in a business mail plan. A few hours to enrol everyone. | A list of users | Stolen passwords no longer open the mailbox by themselves. R2 and R3 fall sharply. |
| 2 | Give every person a unique login. Remove shared accounts. Restrict the client and payroll shares. | The person who administers the server | Low cash, a few days of careful work. Do it folder by folder so the office is not locked out. | Knowing who works on which clients | A stolen ordinary account no longer reads every client. Former staff can be removed. |
| 3 | Write down what must be backed up. Keep one copy offline or immutable. Restore a sample and record the result. | Named backup owner, reviewed by a partner | Modest. An external disk rotated off-site is the minimum. A proper cloud backup is better. | The file share must be understood first | R4 stops being an act of hope. R1 remains serious but is no longer fatal. |
| 4 | Put the same endpoint protection on every computer. Send alerts to two people. | Whoever looks after the PCs | Modest yearly cost, lower if it is part of a business licence the firm upgrades to. | A list of computers | Malware is blocked more often and, when it is not, someone is told. |
| 5 | 90-minute staff briefing and the one-page incident plan. | A partner, so the room takes it seriously | Low cash, one afternoon. | Steps 1 to 3, so the briefing matches real rules | People know the payment-change rule and who to call. |
| 6 | Business firewall. Split guest wireless off the staff network. Change the staff wireless password. | Installer or a competent contractor, then an internal owner | Modest hardware and a day of setup. | Step 2 helps, because rules can use real users later | Visitors are no longer inside the office network. |
| 7 | Monthly updates. Remove everyday administrator rights. Turn on disk encryption. | Internal owner | Low cash if the Windows edition already includes encryption. Some disruption, so warn staff. | Endpoint protection in place first | Known weaknesses close. A lost laptop is no longer an open folder. |
| 8 | Printer passwords, firmware, and job storage. Locked cabinet for the server. Shredding and a clear-desk rule. | Office manager | Low. | None | Cheap reduction of R12 and R14. |
| 9 | Separate network segments for staff, servers, and printers. Start weekly log review. | Contractor for the design, internal owner for the weekly look | Modest. | Firewall from step 6 | A single infected PC is less able to encrypt the server. Strange sign-ins have a chance of being seen. |
| 10 | Company remote access. Personal computers no longer hold client files. | Partner decision, then the same owner as the firewall | Modest. | Multi-factor authentication and the firewall | R8 is closed by removing the practice, not by writing a policy nobody follows. |
| 11 | Review cloud sharing and supplier accounts. Ask the insurer what is now in place. | Partner | Low. | Steps 1 and 3 | R15 is visible. Insurance is bought against a risk that has been reduced, not against a risk that has been ignored. |
| 12 | Accept R16. Confirm the website password is unique. | Whoever edits the website | Low. | None | A defaced brochure site cannot unlock the file server. |

Steps 1 to 5 are the first month. They cut the four score-20 risks more than any later purchase. Steps 6 to 8 are the rest of the first quarter. Steps 9 to 11 are the following quarter. Doing step 9 before step 1 would be a common and expensive mistake: a segmented network with shared passwords and no backup is still one bad email away from a crisis.

### 4.9 Expected outcomes and residual risk

Residual scores assume the plan has been implemented, not merely written. Likelihood falls where an attack becomes harder. Impact falls where the blast radius is smaller or recovery is real. Impact does not fall to zero for client data. A file that has left the building is still a breach.

| ID | Inherent | Residual likelihood | Residual impact | Residual score | Residual level | What changed |
| --- | --- | --- | --- | --- | --- | --- |
| R1 | High 20 | Unlikely (2) | Major (4) | 8 | Medium | Segmentation, fewer administrator rights, and endpoint protection make wholesale encryption much harder. Offline backups mean the firm can restore. Impact stays Major because files may still be copied, and recovery still costs days. |
| R2 | High 20 | Possible (3) | Moderate (3) | 9 | Medium | Attempts continue, so likelihood cannot honestly drop to Rare. Multi-factor authentication and the phone-back rule stop most takeovers and most payment fraud. |
| R3 | High 20 | Unlikely (2) | Major (4) | 8 | Medium | Least privilege and unique accounts remove the open door. A determined insider or a compromised privileged account can still reach a client folder, so impact stays Major. |
| R4 | High 20 | Unlikely (2) | Moderate (3) | 6 | Low | Quarterly restore tests turn the backup into a demonstrated control. Impact stays Moderate because a restore still interrupts work. |
| R5 | High 16 | Unlikely (2) | Moderate (3) | 6 | Low | A monthly cycle with an owner. A brand-new weakness can still exist for a short time. |
| R6 | High 16 | Unlikely (2) | Moderate (3) | 6 | Low | Standard endpoint protection, less use of USB, and fewer administrator rights. |
| R7 | High 16 | Possible (3) | Moderate (3) | 9 | Medium | Weekly review will catch the obvious cases. A 25-person firm will still not detect a very quiet intrusion as fast as a large security team would. This residual risk is accepted only while the weekly review actually happens. |
| R8 | High 16 | Unlikely (2) | Moderate (3) | 6 | Low | Company remote access and encryption. A policy with no alternative method of working would not earn this score. |
| R9 | Medium 12 | Unlikely (2) | Moderate (3) | 6 | Low | Guests are no longer on the staff network. |
| R10 | Medium 12 | Unlikely (2) | Moderate (3) | 6 | Low | Encryption means a lost laptop is a hardware loss, provided passwords were not written on paper inside the bag. |
| R11 | Medium 12 | Unlikely (2) | Moderate (3) | 6 | Low | Training and narrower permissions. Human error does not disappear. |
| R12 | Medium 9 | Unlikely (2) | Minor (2) | 4 | Low | New passwords, updates, and a separate printer segment. |
| R13 | Medium 9 | Possible (3) | Minor (2) | 6 | Low | Outages still happen. A modest second connection and the ability to keep working locally reduce the harm. |
| R14 | Medium 8 | Rare (1) | Moderate (3) | 3 | Low | Cabinet, shredding, and a clear desk. |
| R15 | Medium 9 | Unlikely (2) | Moderate (3) | 6 | Low | Admin multi-factor authentication and expiring share links. A supplier’s own breach remains partly outside the firm’s control. |
| R16 | Low 4 | Unlikely (2) | Minor (2) | 4 | Low | Accepted. Unique website password so it stays a low risk. |

After the plan, the register shows **no High risks, four Medium risks (R1, R2, R3, R7), and twelve Low risks.** That is the outcome the partners should hold the programme to. If, six months later, backups are still untested or multi-factor authentication covers only half the staff, the residual scores above are not valid and the inherent scores still apply.

Expected business results, stated so they can be checked:

| Outcome | How the firm will know |
| --- | --- |
| A stolen password does not hand over a mailbox | Multi-factor authentication is on for every user, and a test sign-in without the second factor fails. |
| A staff member cannot open every client | A sample of accounts is checked against the client list. A leaver’s account is disabled in a test of the process. |
| The firm can restore | A quarterly restore record shows the date, the files opened, and the hours taken. |
| Guests are outside | A phone on the guest network cannot open a file share or a printer administration page. |
| Someone is watching | A named person can show last week’s log check, even if the check found nothing. |
| People know the fraud rule | In a surprise question, staff say they would phone a known number before changing bank details. |
| A bad Monday has a script | The one-page plan names two people and has been walked through once as a tabletop conversation. |

### 4.10 Governance that keeps the plan alive

A report that is filed and forgotten recreates the current state within a year. Three light governance habits are enough for this firm.

- One partner owns the risk register and reviews it twice a year, or after any incident.
- One operational owner looks after backups, updates, and the weekly log check. This can be a staff member with a few hours a month, or a contracted support firm. The partner still owns the risk. Contractors do not accept risk for the business.
- New systems are not added on the flat network by default. A new copier, camera, or home-working tool is asked three questions: what data does it hold, who can sign in, and can it reach the file server?

---

## 5. Conclusion

Northbridge Advisory Services does not have an exotic security problem. It has a normal small-office network, holding data that would be painful to lose, with almost none of the basic controls that make a normal threat survivable.

The important assets are client personal and financial records, the firm’s own finances, mailboxes, credentials, and the backups of all of those. They sit on one file server, on staff computers, in email, in a cloud accounting service, on paper, and on a single backup disk in the same room. The network resources that carry them — the gateway, the wireless network, the printers, and the home devices — are not separated.

The threats that matter are ransomware, phishing and payment fraud, unauthorised access through weak permissions, and a backup that fails on the day it is needed. Missing patches, malware, absent monitoring, and informal home working are the High-risk paths into those events. Wireless sharing, lost laptops, insider error, printers, outages, physical access, and cloud mistakes are real Medium risks. A defaced public website is Low, as long as it stays separate from the office.

The mitigation plan treats the score-20 risks first, with controls a 25-person firm can run: multi-factor authentication, unique accounts, least privilege, a tested offline backup, endpoint protection, and a staff briefing with a one-page incident plan. Firewall, patching, encryption, guest wireless, and printer hardening follow immediately. Segmentation, logging, and proper remote access complete the programme. Training is specified as a repeated practice, not a single slide.

The expected result is a register with no High risks left, four Medium risks under active management, and a business that can restore files and explain itself to clients. That is the standard the group recommends the partners adopt.

---

## References

Australian Cyber Security Centre. (2023). *Essential Eight*. Australian Signals Directorate. https://www.cyber.gov.au/resources-business-and-government/essential-cyber-security/essential-eight

Center for Internet Security. (2021). *CIS Critical Security Controls* (Version 8). https://www.cisecurity.org/controls

Cyber Security Act 2024 (Act 854) (Malaysia).

International Organization for Standardization. (2018). *ISO 31000:2018 Risk management — Guidelines*.

International Organization for Standardization. (2022). *ISO/IEC 27001:2022 Information security, cybersecurity and privacy protection — Information security management systems — Requirements*.

National Institute of Standards and Technology. (2012). *Guide for conducting risk assessments* (NIST Special Publication 800-30, Revision 1). https://doi.org/10.6028/NIST.SP.800-30r1

National Institute of Standards and Technology. (2024). *The NIST Cybersecurity Framework (CSF) 2.0* (NIST Cybersecurity White Paper 29). https://doi.org/10.6028/NIST.CSWP.29

Personal Data Protection Act 2010 (Act 709) (Malaysia), as amended by the Personal Data Protection (Amendment) Act 2024.

U.S. Cybersecurity and Infrastructure Security Agency. (n.d.). *Ransomware guide*. https://www.cisa.gov/stopransomware

U.S. Cybersecurity and Infrastructure Security Agency. (n.d.). *Resources for small and midsize businesses*. https://www.cisa.gov/topics/cybersecurity-best-practices

---

## Appendix A. Asset and owner skeleton

The firm should complete the owner column in the first week. Blank owners are findings, not formatting.

| Asset or resource | Classification | Suggested owner | Backed up? | Encrypted? |
| --- | --- | --- | --- | --- |
| Client personal data on the file server | Restricted | Client-service partner | Unknown — must be tested | Unknown |
| Client financial and tax files | Restricted | Client-service partner | Unknown — must be tested | Unknown |
| Firm bank and invoice records | Confidential | Finance partner | Unknown | Unknown |
| Staff HR and payroll | Restricted | Office manager | Unknown | Unknown |
| Email service | Confidential | Email administrator | Held by the supplier — confirm | In transit and at rest — confirm with supplier |
| Cloud accounting service | Restricted | Client-service partner | Held by the supplier — confirm export | Confirm |
| File server | Restricted (because of what it stores) | Server administrator | This is the source, not the backup | Confirm disk encryption |
| Staff computers | Confidential to Restricted | Whoever looks after the PCs | Not a backup of the server | Not today |
| Wireless and firewall | Internal | Network owner | Configuration should be saved | Passwords in a password manager |
| Printers | Confidential when jobs are stored | Office manager | Not applicable | Not applicable |
| Backup copies | Restricted | Backup owner | This is the backup | Must be encrypted |
| Paper client files | Restricted | Office manager | Not applicable | Locked cabinet |
| Public website | Public | Marketing or office manager | Supplier | Separate password |

## Appendix B. Where the plan sits in the NIST Cybersecurity Framework 2.0

| Function | What Northbridge does after the plan |
| --- | --- |
| Govern | A partner owns the register. Risk appetite is written. Leavers are processed. Suppliers are asked basic questions. |
| Identify | Asset list in Appendix A is completed. Restricted data is named. |
| Protect | Multi-factor authentication, least privilege, firewall, segmentation, encryption, patching, training. |
| Detect | Endpoint alerts, email and file logs, a weekly look, staff reporting. |
| Respond | One-page plan, isolated machines, password resets, advice on notification. |
| Recover | 3-2-1 backup and a quarterly restore that has actually been done. |

## Appendix C. Items the group should be ready to defend

Markers often ask why a score is not one point higher or lower. The short answers:

- **Why is phishing Almost certain, but ransomware only Likely?** The emails arrive constantly. Ransomware still needs a payload to run and spread. Both are High.
- **Why is backup a separate risk from ransomware?** A disk can die with no attacker. And a backup is the corrective control for ransomware. Mixing them hides the control the firm most needs.
- **Why is wireless Medium, not High?** Joining the wireless network is likely in the sense that the password is known, but turning that into a data breach takes a further step. The score of 12 reflects a possible event with major harm. If the assessors believe the file shares require no password at all, raise likelihood to 4 and the risk becomes High (16). That is a fair challenge, and the group should say so.
- **Why does impact for ransomware stay Major after treatment?** Because encryption is no longer the worst part if a clean backup exists. Theft of the files before encryption can still be Major. Claiming Low would overstate what a small firm has achieved.
- **Why is the website Low?** It does not hold client files and is not connected to the office, provided passwords are not reused. The moment it collects client documents, reassess it.
