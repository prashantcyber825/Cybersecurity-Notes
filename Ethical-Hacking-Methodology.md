# Ethical Hacking Methodology (6 Phases)

प्रोफेशनल सुरक्षा जांच (Security Testing) की 6-स्टेप प्रक्रिया:

---

## 1. Reconnaissance (Information Gathering)
- उद्देश्य: टारगेट सिस्टम से सीधे जुड़े बिना सार्वजनिक जानकारी (IP, डोमेन मालिक, सब-डोमेन, ईमेल, टेक स्टैक) इकट्ठा करना।
- प्रैक्टिकल टूल्स:
  - `Google Dorking` — खास सर्च ऑपरेटर्स से छुपी जानकारी और कमजोरियां ढूंढना
  - `who.is` — डोमेन रजिस्ट्रेशन, DNS और मालिक की जानकारी निकालना
  - `Sublist3r` — टारगेट के सब-डोमेन (Subdomains) की लिस्ट निकालना
  - `Hunter.io` — कंपनी के ईमेल एड्रेस ढूंढना
  - `BuiltWith / Wappalyzer` — वेबसाइट किस तकनीक पर बनी है, यह पहचानना

---

## 2. Scanning & Enumeration
- उद्देश्य: टारगेट से सीधे जुड़कर उसका Attack Surface (Open Ports, OS, Service Versions, Hidden Directories) पता करना।
- प्रैक्टिकल टूल्स:
  - `Nmap` — खुले पोर्ट्स, ऑपरेटिंग सिस्टम और सर्विस वर्जन की जांच करना
  - `Dirb / Dirbuster / Gobuster` — वेबसाइट के छिपे हुए पेज और फोल्डर ढूंढना
  - `Enum4linux` — Linux और SMB सिस्टम से कमजोरियां व जानकारी निकालना
  - `Burp Suite` — वेब ट्रैफिक को रोकना (Intercept) और सब-डायरेक्टरी स्कैन करना

---

## 3. Exploitation (Gaining Access)
- उद्देश्य: पिछले चरणों में मिली कमजोरी (Vulnerability) का फायदा उठाकर सिस्टम में शुरुआती एक्सेस (Initial Shell) हासिल करना।
- प्रैक्टिकल टूल्स:
  - `Metasploit` (Rapid7) — बने-बनाए एक्सप्लॉइट्स चलाने का मुख्य फ्रेमवर्क
  - `SQLMap` — डेटाबेस और SQL Injection अटैक के लिए
  - `Burp Suite` (PortSwigger) — वेब एप्लिकेशन की कमजोरियों को एक्सप्लॉइट करने के लिए
  - `msfvenom` — कस्टम पेलोड तैयार करने के लिए
  - `BeEF` — ब्राउज़र-आधारित एक्सप्लॉइटेशन के लिए

---

## 4. Privilege Escalation
- उद्देश्य: सामान्य यूज़र से पूरे सिस्टम के सबसे बड़े अकाउंट का कंट्रोल लेना (Windows में `Administrator` या `System`, और Linux में `root`)।
- प्रमुख तरीके:
  - टारगेट पर मिले पासवर्ड हैश (Hashes) क्रैक करना या डिफ़ॉल्ट पासवर्ड आज़माना।
  - सिस्टम में सेव `SSH Keys` ढूंढना ताकि बिना पासवर्ड दूसरी मशीन में प्रवेश (Pivoting) किया जा सके।
  - नेटवर्क सेटिंग्स (`ifconfig`) और कमजोर सर्विस वर्जन की जांच करना।
  - Linux में root अधिकार वाली SUID फाइल्स ढूंढने की कमांड:
    ```bash
    find / -perm -4000 -type f 2>/dev/null
    ```

---

## 5. Covering Tracks (Ethical Rule)
- एथिकल हैकर्स कभी भी सिस्टम के लॉग्स या अपने निशान नहीं मिटाते क्योंकि टेस्टिंग लिखित अनुमति (Rules of Engagement) के तहत होती है।
- `root` या `Administrator` एक्सेस मिलते ही टेस्टिंग तुरंत रोक दी जाती है और हर कदम का पूरा रिकॉर्ड रखा जाता है ताकि IT टीम को सिस्टम Cleanup करने में मदद मिल सके।

---

## 6. Reporting
क्लाइंट को दी जाने वाली औपचारिक रिपोर्ट (Full Formal Report) के 4 मुख्य हिस्से:
1. Finding — क्या कमजोरी (Vulnerability) मिली?
2. Criticality — खतरा कितना गंभीर है (Critical / High / Medium / Low)?
3. Description — कमजोरी कैसे मिली और उसे कैसे एक्सप्लॉइट किया गया?
4. Remediation — इस कमजोरी को ठीक (Fix) करने का सुरक्षा उपाय क्या है?

---

## Lab Completion Proof (TryHackMe)
- Completed Room: [The Hacker Methodology — Verified Share Link](https://tryhackme.com/room/hackermethodology?utm_campaign=social_share&utm_medium=social&utm_content=share-completed-room&utm_source=copy&share_date=2026-12-30&shareCode=1448163292c7)










