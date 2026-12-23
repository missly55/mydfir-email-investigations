# Security Investigations

**Investigation Date:** December 7, 2026

 # Email #13: Shure Media YouTube Collaboration

*Email investigation completed as part of my cybersecurity learning through MyDFIR Forge.*

Reviewed the sender information, email headers, URLs, and domain reputation. Investigated inconsistencies between the displayed sender name and the actual email address, along with the link provided in the collaboration message.

**Findings (What did you find)** 

**Original Message:**

- **Subject:** Collab for Your YT Channel dpuxb437
- **From Address:** `a01072207072[@]gmail[.]com`
- **Sender's Name:** Shure Media
- **Claimed sender name:** Andrew
- **Date:** Mon, 25 May 2026 20:23:46 UTC
- **Recipient:** `inquiry[@]mydfir[.]com`
- **Return-Path:** `a01072207072[@]gmail[.]com`
- **Sending Mail Server IP:** `74[.]125[.]82[.]176`
- **Sending Mail Server:** `mail-dy1-f176[.]google[.]com`


**Follow - up Message:**

- **Subject:** RE: Collab for Your YT Channel dpuxb437
- **From:** `a01072207072[@]gmail[.]com`
- **Claimed sender name:** Anna Roberts
- **Date:** Tue, 26 May 2026 20:23:39 +0300
- **To:** `inquiry[@]mydfir[.]com`
- **Recipient:** inquiry[@]mydfir[.]com
- **URL 1:** `hxxps://shor[.]by/shure`
- **URL 2:** `hxxps://www[.]shure[.]com`
- **Sending Mail Server IP:** `74[.]125[.]82[.]171`
- **Sending Mail Server:** `mail-dy1-f171[.]google[.]com`

**Investigation Summary (What happened)** 

On Mon, 25 May 2026, an email was received, about a YouTube collaboration opportunity. Shure Media wants to advertise their products in one of the recipients videos. The sender claims to be representing Shure Media and identifies himselve as Andrew but uses a Gmail address. The Gmail address also contains an unusual combination of letters and numbers, which raises questions about the sender's identity and whether the collaboration request is legitimate.

On May 26, 2026, a follow up email was received from Shure Media about a YouTube Collaboration offer. The email uses the same Gmail address as the first message, but the sender now identifies herself as Anna Roberts. In the previous message the sender identified himself as Andrew.

The email thanks the recipient for responding and provides information about a Creator Dashboard using a shortened link to access the Dashboard and web address to access the Shure website. It offers equipment and payment in exchange for promoting Shure products.

**Who, What, When, Where, Why, How (Answer as much as possible)**

  *  Who - Both emails were sent from the same gmail account `a01072207072[@]gmail[.]com`  and mentions Shure Media as the company the sender claims to represent. However, the emails contain different senders. In the first email the salutation is addressed Andrew and in the reply email Anna Roberts.

  * What - The senders wants to discuss a collaboration opportunity on Youtube.

  * When - The original email  was received on Mon, 25 May 2026 at 20:23:46 UTC.The follow up email was received on May 26, 2026, at 20:23:39 +0300.

  * Where - Both mails were sent to `inquiry[@]mydfir[.]com` mailbox and received by the mail server `srv7[.]swhc[.]ca`.

  * Why - In both emails the senders claimed to have an interest in collaborating with the recipient `inquiry[@]mydfir[.]com` and using video content to advertise their products. 

  * How - The sender contacted the recipient through email, the original message requested a reply if interested. However, the follow-up email included a shortened URL and a link to Shure's official website.

**Recommendations:**  (What steps should be taken to reduce risk or stop the activity?)

- Verify whether the person and company they claim to represent are legitimate before responding. You can do this by searching for Shure Media and locating its official website.

- Contact someone through the official website to verify Andrew's identity and whether he works for Shure Media. If the company confirms that he is not associated with them, consider blocking the sender's email address.

- Verify the identity of the sender, Anna Roberts, and whether she is an employee of Shure Media. This can be done by visiting Shure's official website and obtaining its contact information.

- Investigate the two URLs, `hxxps://shor[.]by/shure` and `hxxps://www[.]shure[.]com`, to identify whether they contain any malicious content.
- Avoid opening the shortened link on your regular computer. If further investigation is needed, examine it in an isolated environment in case it leads to a malicious website.

**Additional Analysis**

**Tools Used:** URLScan.io and Browser.lol

**Indicator Examined:** `hxxps://shor[.]by/shure`

1 - URLScan Results for the Shortened URL:
![Screenshot 1 – URLScan Results for the Shortened URL](screenshots/01-urlscan-shortened-url.png)


2 - Browserlol Results for the Shortened URL:
![Browserlol results for shortened URL](screenshots/02-browserlol-shortened-url.png)


**Indicator Examined:** `hxxps://www[.]shure[.]com`

3 – URLScan Results for the Official Shure Website:
![URLScan results for Shure Official URL](screenshots/03-urlscan-shure-website.png)


4 – Browserlol Results for the Official Shure Website:
![Browserlol results for Shure Official URL](screenshots/04-browserlol-shure-website.png)


**Results:**
- From the analysis, both emails were sent from a personal Gmail address rather than an  official Shure Media company account. The two emails also identified different senders, Andrew and Anna Roberts, even though they came from the same Gmail address.
- While examining the shortened URL, hxxps://shor[.]by/shure, I found that it did not lead to the Creator Dashboard mentioned in the email. When I tested the link using Browser.lol, the page returned the message: "Oops! We can't seem to find the page you're looking for."
- The URL investigation did not establish that the links were malicious. However, the use of a personal Gmail address, the different sender names, and the shortened URL that did not lead to the advertised Creator Dashboard raise questions about the legitimacy of the collaboration offer.
- Based on these findings, the emails appear suspicious and may be an attempt to impersonate Shure Media. Further verification would be needed to determine whether Andrew and Anna Roberts are associated with the company.


**Verdict:** Suspicious – Potential Phishing / Impersonation




  






