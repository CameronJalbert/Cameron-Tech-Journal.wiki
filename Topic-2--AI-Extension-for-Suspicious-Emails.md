# PhishSleuth: AI-Powered Phishing Detection and Explanation Tool

## Problem Statement
Phishing remains one of the most common and effective attack vectors in cybersecurity, with attackers exploiting human error more than technical vulnerabilities. While technical filters (e.g., spam filters, email gateways) can catch many phishing attempts, **end users still receive and fall victim to convincing phishing emails and messages**. Existing tools often detect threats but fail to **explain why** a message is suspicious in a way that helps users learn and avoid future attacks.  
**The problem is that current phishing detection tools identify malicious messages but lack accessible, educational explanations for both technical and non-technical users.**

## Proposed Solution
I will develop **PhishSleuth**, an AI-powered phishing detection and explanation tool. This tool will:  
- Accept emails, chat messages, or text inputs for analysis.  
- Use a Large Language Model (LLM) to detect **red flags** such as spoofed domains, suspicious links, odd sender behavior, or social engineering tactics.  
- Provide **two output modes**:  
  - A **technical breakdown** (headers, anomalies, MITRE ATT&CK mapping).  
  - A **layman-friendly explanation** that describes in plain English why the message is dangerous.  
- Generate a confidence score (e.g., Likely Phish, Suspicious, Safe) so users have a clear result.  

This dual-layer approach makes it useful for both **security analysts** and **regular users**.

## Scope
- Build a prototype tool that accepts email text or .eml files for analysis.  
- Extract and analyze features such as headers, URLs, and sender patterns.  
- Integrate an LLM to explain red flags in **clear, contextual language**.  
- Output results in two tiers: technical and non-technical.  
- Limit initial scope to **email phishing** (chat message/social media phishing can be future work).  

### Out of Scope
- Real-time enterprise email filtering.  
- Browser plugin or mobile app deployment (initial project will be a standalone prototype).  
- Automated takedown/reporting to authorities — focus is on analysis and explanation.  

## References
- [MITRE ATT&CK: Initial Access - Phishing](https://attack.mitre.org/techniques/T1566/)  
- [NIST Phishing Awareness Materials](https://www.nist.gov/itl/smallbusinesscyber/phishing)  
- [OpenAI API Documentation](https://platform.openai.com/docs/) (for LLM integration)  
- Symantec, Proofpoint, and Cofense reports on phishing trends  
