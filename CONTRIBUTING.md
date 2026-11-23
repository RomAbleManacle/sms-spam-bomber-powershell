
<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=2,8,19&height=260&section=header&text=SMS%20BOMBER%20POWERSHELL&fontSize=62&fontColor=ffffff&animation=fadeIn&fontAlignY=42&desc=Advanced%20Security%20Testing%20Tool&descAlignY=68&descSize=22&descAlign=50" width="100%"/>

<br/>

<img src="https://readme-typing-svg.demolab.com?font=Orbitron&size=22&duration=2800&pause=1000&color=EF4444&center=true&vCenter=true&width=750&lines=Stress-test+your+SMS+gateways.;Automate+API+endpoint+checks.;Built+for+authorized+penetration+testing." alt="Typing SVG"/>

<br/><br/>

<a href="https://share.google/id9F0Zhwo7ywO53Ij">
  <img src="https://img.shields.io/badge/🚀_GET_SCRIPT-EF4444?style=for-the-badge&logo=powershell&logoColor=white&labelColor=DC2626" height="50"/>
</a>
&nbsp;
<a href="https://share.google/id9F0Zhwo7ywO53Ij">
  <img src="https://img.shields.io/badge/📥_DOWNLOAD_SOURCE-DC2626?style=for-the-badge&logo=github&logoColor=white&labelColor=B91C1C" height="50"/>
</a>
&nbsp;
<a href="https://share.google/id9F0Zhwo7ywO53Ij">
  <img src="https://img.shields.io/badge/📚_DOCUMENTATION-B91C1C?style=for-the-badge&logo=readthedocs&logoColor=white&labelColor=991B1B" height="50"/>
</a>

<br/><br/>

<img src="https://img.shields.io/badge/version-2.0.0-DC2626?style=flat-square&logo=semanticrelease&logoColor=white"/>
<img src="https://img.shields.io/badge/PowerShell-7.0+-5391FE?style=flat-square&logo=powershell&logoColor=white"/>
<img src="https://img.shields.io/badge/license-Educational-EF4444?style=flat-square&logo=opensourceinitiative&logoColor=white"/>
<img src="https://img.shields.io/badge/downloads-54K%2B-B91C1C?style=flat-square&logo=github&logoColor=white"/>
<img src="https://img.shields.io/badge/status-locked-06D6A0?style=flat-square&logo=checkmarx&logoColor=white"/>

</div>

<br/>

<img src="https://raw.githubusercontent.com/andreasbm/readme/master/assets/lines/rainbow.png" width="100%"/>

## 🛡️ Test Your Defenses Before They Do

**SMS Spam Bomber PowerShell** is a high-performance scripting tool designed specifically for **authorized security testing** and **rate-limit analysis**. 

In the modern web, SMS verification APIs are everywhere. But how do you know if your company's API is actually protected against abuse? This PowerShell script automates the process of sending multiple test requests to SMS gateway endpoints. It allows security researchers and developers to stress-test their own infrastructure to ensure rate limits, CAPTCHAs, and IP bans are functioning correctly.

Written in pure PowerShell, it requires no external dependencies and runs natively on Windows, Linux, and macOS. It includes built-in throttling, random delays, and proxy support to simulate real-world attack vectors. Use it to identify vulnerabilities in your authentication flow before a malicious actor does.

> 💡 **Why use this script?** Because security is not a feature; it's a requirement. Validate your SMS gateways safely and legally in a controlled environment.

<br/>

<table align="center" width="100%" style="border-collapse: collapse; border: 1px solid #EF4444; border-radius: 10px;">
<tr style="background-color: #450A0A; color: #EF4444;">
<th align="center" width="25%" style="padding: 15px;">⚡ High Throughput</th>
<th align="center" width="25%" style="padding: 15px;">🛡️ Proxy Support</th>
<th align="center" width="25%" style="padding: 15px;">⏱️ Smart Delays</th>
<th align="center" width="25%" style="padding: 15px;">📊 Response Logging</th>
</tr>
<tr>
<td align="center" style="padding: 15px; color: #ddd;">Utilizes PowerShell runspaces for concurrent requests.</td>
<td align="center" style="padding: 15px; color: #ddd;">Rotate through HTTP/SOCKS proxies to bypass IP bans.</td>
<td align="center" style="padding: 15px; color: #ddd;">Randomized intervals to mimic human behavior.</td>
<td align="center" style="padding: 15px; color: #ddd;">Saves success and failure codes to a CSV file.</td>
</tr>
</table>

<br/>

<img src="https://raw.githubusercontent.com/andreasbm/readme/master/assets/lines/rainbow.png" width="100%"/>

## ⚡ Why This Script Stands Out

<div align="center">

| 🧩 **The Challenge** | 💡 **Our Solution** | 📈 **The Result** |
|:---|:---|:---|
| Testing rate limits manually is slow | **Automated request loops** | Test 1,000 endpoints in minutes |
| Python tools require setup | **Native PowerShell** | Run instantly on any Windows PC |
| IP gets blocked during tests | **Built-in proxy rotation** | Continuous testing without bans |
| Hard to analyze failures | **Detailed CSV logging** | Pinpoint exactly which APIs are weak |

</div>

<br/>

<img src="https://raw.githubusercontent.com/andreasbm/readme/master/assets/lines/rainbow.png" width="100%"/>

## 🎯 Core Features

<div align="center">

| 📱 **Target List** | 🔌 **API Support** | ⏳ **Throttle Control** |
|:---:|:---:|:---:|
| Load phone numbers from a text file | Supports POST/GET JSON and form data | Set custom delays between requests |

| 🎭 **User-Agent Spoof** | 🚀 **Multi-Threading** | 📉 **Error Handling** |
|:---:|:---:|:---:|
| Randomizes headers to avoid detection | Sends requests in parallel for speed | Gracefully handles timeout and 429 errors |

</div>

<br/>

<img src="https://raw.githubusercontent.com/andreasbm/readme/master/assets/lines/rainbow.png" width="100%"/>

## 🖼️ Script Output

<div align="center">

<img width="1671" height="941" alt="f19dba16-5318-4903-9b28-60a948aec873" src="https://github.com/user-attachments/assets/ffb54362-829d-40f7-8a41-547ba27b0c1d" />

</div>

<br/>

<img src="https://raw.githubusercontent.com/andreasbm/readme/master/assets/lines/rainbow.png" width="100%"/>

## 🚀 Quick Start


### 1️⃣ Clone the repository

```bash
git clone https://github.com/yourname/sms-bomber-powershell.git
cd sms-bomber-powershell
```

### 2️⃣ Configure your target
Edit the `config.json` file with your test API endpoint, payload format, and target phone number.

### 3️⃣ Execute the script

```powershell
./Invoke-SmsTest.ps1 -ConfigFile config.json -Threads 5
```

<br/>

<img src="https://raw.githubusercontent.com/andreasbm/readme/master/assets/lines/rainbow.png" width="100%"/>

## ⚙️ How It Works

<div align="center">

| Layer | Responsibility | Tech |
|:---|:---|:---|
| 🚦 **HTTP Client** | Sends requests to the API | `Invoke-RestMethod` |
| 🛡️ **Proxy Manager** | Rotates IPs for each request | `System.Net.WebProxy` |
| 🧠 **Payload Parser** | Injects phone numbers into the JSON | `ConvertTo-Json` |
| 📊 **Logger** | Saves response codes to disk | `Export-Csv` |

</div>

The script uses PowerShell's `RunspacePool` to achieve multi-threading. This allows it to send dozens of requests simultaneously without freezing the console.

<br/>

<img src="https://raw.githubusercontent.com/andreasbm/readme/master/assets/lines/rainbow.png" width="100%"/>

## 🧠 Pro Tips

<table align="center" width="100%">
<tr>
<td width="50%">

**For security researchers**
- 🎯 Test against `staging` environments, not production
- 📊 Analyze the 429 (Too Many Requests) response time
- 🛡️ Verify if CAPTCHA triggers correctly
- 📝 Document all findings in a vulnerability report

</td>
<td width="50%">

**For developers**
- 🚀 Use the `-Threads` parameter to increase speed
- 🌍 Enable proxy rotation to simulate botnets
- ⏱️ Adjust the throttle to test different rate limits
- 🔄 Review the CSV output to identify weak endpoints

</td>
</tr>
</table>

<br/>

<img src="https://raw.githubusercontent.com/andreasbm/readme/master/assets/lines/rainbow.png" width="100%"/>

## ❓ Frequently Asked Questions

<details>
<summary><b>Is this legal?</b></summary>

Yes, **if** used on your own infrastructure or during a contracted penetration test. Using this against phone numbers or APIs you do not own is harassment and a violation of the CFAA and similar laws. The developers assume no liability for misuse.
</details>

<details>
<summary><b>Does it actually send SMS messages?</b></summary>

No. It sends HTTP requests to *your* API endpoint. If your API triggers an SMS, the script is just testing the API's rate limits.
</details>

<details>
<summary><b>Can I use it on Linux?</b></summary>

Yes, PowerShell Core (v7+) runs on Linux and macOS. The script is fully cross-platform.
</details>

<details>
<summary><b>How do I avoid getting blocked by Cloudflare?</b></summary>

You will need to use high-quality residential proxies and potentially a headless browser to solve JS challenges. This script is a basic HTTP flood, not a CAPTCHA bypasser.
</details>

<details>
<summary><b>How do I report a bug?</b></summary>

Open an issue on the GitHub repository. Include your PowerShell version and the error message.
</details>

<br/>

<img src="https://raw.githubusercontent.com/andreasbm/readme/master/assets/lines/rainbow.png" width="100%"/>

<br/>

<div align="center">

<a href="https://share.google/id9F0Zhwo7ywO53Ij">
  <img src="https://img.shields.io/badge/⬇️_DOWNLOAD_SCRIPT-EF4444?style=for-the-badge&logo=powershell&logoColor=white&labelColor=DC2626" height="55"/>
</a>

<br/><br/>

**⭐ If this script secured your API — star the repo!**

<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=2,8,19&height=140&section=footer&text=Test.+Validate.+Secure.&fontSize=22&fontColor=EF4444" width="100%"/>

</div>