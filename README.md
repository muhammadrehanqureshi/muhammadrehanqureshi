# Muhammad Rehan Qureshi

Information security lead. CISM, CISSP.

I work in security operations: threat detection and response, penetration testing, cloud security and compliance. Outside work I build trading tools for the Pakistan Stock Exchange.

---

## Quant of Rehan: a PSX order-flow desk

[Quant of Rehan](https://github.com/muhammadrehanqureshi/quant-of-rehan) is a Windows application I wrote for my own trading. It reads the Pakistan Stock Exchange in real time and shows where the volume goes.

**What it does**

- Reads a broker market feed and splits each scrip's volume into buying, selling and unclear shares, using the bid and ask on every print.
- Builds minute bars and keeps the day's tape, so the page can show the day as it happened and not only the last tick.
- Covers only the 297 companies of the KMIALLSHR sharia-compliant index. This is my own rule: no other scrip enters the build.
- Scans the 1, 3, 5 and 15 minute bars with a Kalman trend filter and an EMA 9/21 cross. It sends a signal when all four timeframes agree. The rule is long only, with a +1.6% take profit and a -0.8% stop loss.
- Sends signals only. It never places an order.

**How it is built**

| Part | What it is |
| --- | --- |
| Desktop | Go, one executable, no runtime to install |
| Relay | A Cloudflare Worker with a Durable Object that keeps quotes, bars and the flow state, inside the free-tier limits |
| Recorder | Python on GitHub Actions, one job per market window, with the cloud spend measured every day |

The desk shows the buying, selling and unclear volume separately. Unclear volume is the part of the day's tape the feed could not side, and it is never added to either side.

---

## Security work

- **SIEM and detection:** Splunk, Microsoft Sentinel, QRadar, ArcSight
- **Vulnerability management:** Nessus, Burp Suite, Nmap, Metasploit
- **Cloud security:** AWS, Azure, Google Cloud
- **Endpoint protection:** CrowdStrike
- **Compliance:** ISO 27001, NIST, GDPR, HIPAA

## Languages and tools

Python, Go, Bash, Java, JavaScript, SQL. Git, Linux, Wireshark.

---

## Contact

- LinkedIn: [mr-muhammad-rehan-qureshi](https://linkedin.com/in/mr-muhammad-rehan-qureshi)
- Email: [mrmrehanqureshi@gmail.com](mailto:mrmrehanqureshi@gmail.com)
