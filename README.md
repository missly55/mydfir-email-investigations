# MyDFIR Security Investigations

Hands-on security investigation exercises completed through MyDFIR training.

**Investigation Date:** December 7, 2026
## Part 1 – Original Email

Email # 13: Email Security Investigation – YouTube Collaboration Email

Report Template:

**Findings (What did you find)** 

- **Subject:** Collab for Your YT Channel dpuxb437
- **From Address:** `a01072207072[@]gmail[.]com`
- **Sender's Name:** Shure Media
- **Date:** Mon, 25 May 2026 20:23:46 UTC
- **Recipient:** `inquiry[@]mydfir[.]com`
- **Return-Path:** `a01072207072[@]gmail[.]com`
- **Sending Mail Server IP:** `74[.]125[.]82[.]176`
- **Sending Mail Server:** `mail-dy1-f176[.]google[.]com`
- **Claimed sender name:** Andrew


**Investigation Summary (What happened)** 

On Mon, 25 May 2026, an email was received it contains an offer about advertising a product in one of the recipients videos. The sender claims to be representing Shure Media and identifies themselves as Andrew but uses a Gmail address. The Gmail address also contains an unusual combination of letters and numbers, which raises questions about the sender's identity and whether the collaboration request is legitimate.

**Who, What, When, Where, Why, How (Answer as much as possible)**

  *  Who - The message was sent from `a01072207072[@]gmail[.]com` and mentions Shure Media as the company the sender claims to represent. The recipient's email address is `inquiry[@]mydfir[.]com`.

  * What - The sender wants to discuss a collaboration opportunity on Youtube.

  * When - This email was received on Mon, 25 May 2026 at  20:23:46 UTC.

  * Where - The email was sent to the `inquiry[@]mydfir[.]com` mailbox and received by the mail server `srv7[.]swhc[.]ca`.

  * Why - The sender claimed to have an interest in collaborating with `inquiry[@]mydfir[.]com` in adding their product for advertising within their video presentation.

  * How - The sender contacted the recipient through email and requested a reply if interested. 

**Recommendations:**  (What steps should be taken to reduce risk or stop the activity?)

- Verify whether the person and company they claim to represent are legitimate before responding. You can do this by searching the company “Shure Media” locate their official website. 

- Contact someone through the official website to verify Andrew's identity and whether he works for Shure Media. If the company confirms that he is not associated with them, consider blocking the sender's email address.


**Investigation Assessment:** 

Based on the available evidence, I could not establish whether the Collaboration email was legitimate or malicious.


## Part 2 – Follow-up Email

Report Template

**Findings (What did you find)**
- Subject: RE: Collab for Your YT Channel dpuxb437
- From: `a01072207072[@]gmail[.]com`
- Date: Tue, 26 May 2026 20:23:39 +0300 UTC
- To: `inquiry[@]mydfir[.]com`
- Claimed sender name: Anna Roberts
- URL 1: `hxxps://shor[.]by/shure`
- URL 2: `hxxps://www[.]shure[.]com`

**Investigation Summary (What happened)**

On May 26, 2026, a follow up email was received from Shure Media about a YouTube Collaboration offer. The email uses the same Gmail address as the first message, but the sender now identifies herself as Anna Roberts. In the previous message the sender identified himself as Andrew.

The email thanks the recipient for responding and provides information about a Creator Dashboard using a shortened link to access the Dashboard and Shure website. It offers equipment and payment in exchange for promoting Shure products.

**Who, What, When, Where, Why, How (Answer as much as possible)**

  * Who - The message was received from `a01072207072[@]gmail[.]com`. The sender claims to be Anna Roberts, representing Shure Media.
    
  * What - They are interested in a Youtube Collaboration between the recipient and Shure Media.
    
  * When - The message was received on Tue, 26 May 2026 20:23:39 +0300.
    
  * Where - The email was sent to the `inquiry[@]mydfir[.]com` mailbox and received by the mail server `srv7[.]swhc[.]ca`.
    
  * Why - A message was received from Anna Roberts, representing Shure, about a Youtube Collaboration. The email content contained a two URLs for the recipient to visit the Shure website and obtain more information about the collaboration. They offered equipment,  such as a microphone of the recipient's choice and payment in exchange for promoting Shure products.
    
  * How - The sender contacted the recipient through email.
    
**Recommendations:(What steps should be taken to reduce risk or stop the activity?)**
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
- From the analysis, the URL does appear to be Shure's Official webite site. However, the shortened URL did not appear to lead to the Creator Dashboard as the email stated.
- The results did not identify any malicious indicators for the official Shure website or the shortened URL. However, this does not mean that the email is legimate. Further investigation is needed to verify the sender's identity and whether Anna Roberts is an employee of Shure.

