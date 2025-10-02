## AI Extension for Suspicious Emails — Design & Proposal

### Problem Statement / High-Level Goal  
Phishing emails remain a major vector for credential theft, financial fraud, and identity attacks. Existing email providers and spam filters often miss sophisticated or AI-generated phishing messages, leaving users exposed. Meanwhile, when a phishing message is flagged, users are rarely given understandable explanations to help them learn or trust the detection.  

We propose a tool that helps users (and junior security analysts) **detect and understand** phishing emails. The user-facing system will ingest Gmail messages (via a Chrome extension or demo tool), analyze them using a combination of heuristics and LLM methods, and show both a technical breakdown (flags, evidence) and a layman explanation, together with a confidence score and conservative mitigation suggestions.  

*In short: we want a system that bridges detection + explanation for phishing in Gmail.*

---

### Scope (What We Will / Will Not Do)  

**In scope (prototype):**  
- Gmail (web) interface only (desktop) or Gmail API for demo modes.  
- Chrome Extension (Manifest V3) plus fallback `.eml` upload mechanism.  
- Email ingestion from a currently opened Gmail thread or via consented Gmail API.  
- Pipeline: extraction → heuristics / lightweight classifier → LLM-based reasoning / explanation.  
- Output: technical flags, layman explanation, confidence level, conservative recommended actions.  
- Basic feedback from user (e.g. flag / annotate false positives).  
- Evaluation on held-out datasets + small user testing for UI.

**Out of scope (for prototype):**  
- Real-time enterprise gateway integration (e.g. mail server level).  
- Support for Outlook, mobile Gmail, Thunderbird, or non-Gmail clients.  
- Deep attachment inspection (macro scanning, sandboxing).  
- Encrypted / PGP / S/MIME email content analysis.  
- Automated takedown, law enforcement integration, or mass reporting.  
- Large-scale deployment / scaling to many users (this is a PoC).  
- Full hardened backend (we’ll note security improvements as future work).

---

### Research Questions & Design Challenges  

1. **Data & Access**  
   - How to securely access Gmail content via Chrome extension vs Gmail API (OAuth scopes)?  
   - What legal / privacy constraints exist in reading, processing, or storing email data (GDPR, policies)?  
   - How to obtain up-to-date phishing / benign email corpora and label them reliably?  
   - Can synthetic / LLM-augmented phishing email generation improve coverage of unseen attacks?

2. **Detection & Modeling**  
   - Which features are most predictive (e.g. headers, DKIM/SPF/DMARC, URL mismatch, linguistic cues)?  
   - What is better: a full LLM classification or a hybrid model (light classifier + LLM for reasoning)?  
   - How to defend against prompt injection or adversarially crafted emails intended to mislead the LLM?  
   - How robust is the model against *rephrased phishing* by LLMs (i.e. paraphrasing to evade detection)? :contentReference[oaicite:15]{index=15}  
   - Can we link flagged indicators to MITRE ATT&CK or phishing taxonomy for structured reasoning?

3. **Privacy, Minimization & Inference Strategy**  
   - Should inference be local (on-device) or server-side? What are the tradeoffs (latency, compute, privacy)?  
   - How to redact or anonymize PII without losing essential detection signals?  
   - What minimal metadata / features suffice to detect phishing vs needing full email context?

4. **Human Factors & UX**  
   - What style of explanations best helps non-technical users trust and act on alerts?  
   - At what false-positive rate will users disable / ignore the tool?  
   - Does exposing deeper technical evidence for analysts increase trust?  
   - Does exposure to explanations help users better detect phishing independently over time?

5. **Evaluation Metrics & Robustness**  
   - Key metrics: precision, recall, F1, false-positive rate, false-negative rate, AUC, latency.  
   - Robustness: test on novel phishing (LLM-rephrased, adversarial).  
   - Performance: runtime latency, resource consumption, stability.  
   - Usability metrics: override rate, user trust scores, comprehension tests.

---

### Data Acquisition Strategy  

- Use public phishing datasets (e.g. PhishTank, APWG, Nazario dataset) + benign corpora (e.g. Enron).  
- Augment via LLM rephrasing or adversarial generation to simulate unseen phishing. :contentReference[oaicite:16]{index=16}  
- Build opt-in user data collection (for demo users) with explicit consent UI.  
- Anonymize / redact PII, only store features or snippets when needed.  
- Consider differential privacy or pseudonymization for usage logs.

---

### Feature Extraction & LLM Integration  

1. **Extraction**  
   - Parse relevant headers (`From`, `Reply-To`, `Received` chains, `Date`)  
   - Check SPF / DKIM / DMARC results when present  
   - Extract all links / anchor text, expand shortened URLs  
   - Detect mismatches (anchor vs link domain), top-level domain, country codes  
   - Collect body text (plain), and optionally HTML snippet for context  
   - Attachments: at least note filename and extension (no deep scan)

2. **Feature / Flag Heuristics**  
   - Domain mismatch, missing SPF / DKIM, suspicious TLD, anchor-link mismatch  
   - Urgency keywords (e.g. “immediate”, “urgent”, “account suspended”)  
   - Personalization or spoofed display name vs domain  
   - Suspicious formatting / excessive punctuation / mixed-case random capitalization  
   - Frequency or length anomalies  

3. **Prompt Engineering & Input Packaging**  
   - Prepend robust “system instruction” to prevent prompt injection  
   - Include extracted metadata and heuristic flags as structured input  
   - Use few-shot examples (phishing / legitimate) to guide output format  
   - Limit token length (summaries if email too long)  

4. **Hybrid / Ensemble Strategy**  
   - Use heuristics / lightweight classifier to prefilter or score email  
   - Only invoke LLM on uncertain or borderline cases  
   - Use cross-check: validate LLM “claims” against deterministic checks

---

### Output / Presentation to User  

- Classified verdict (e.g. Safe / Suspicious / Likely Phish) with confidence  
- Two panes:  
  1. **Technical Findings**: bullet list of flags / evidence (e.g. “From domain fails SPF”, “Link domain differs from anchor”, “Urgency keyword: ‘immediately’”)  
  2. **Layman Explanation**: simplified text explaining risk and what to do  
- Recommended mitigation steps (e.g. “Do not click the link; verify sender via alternate channel”)  
- “Why this is suspicious” links that point back to technical evidence  
- Option for users to mark as false positive / false negative and provide feedback  
- (Optional) interactive follow-up: user can ask “Why flagged this link?” or “Which part is suspicious?”

---

### Prototype Build Plan (14 weeks)  

| Time | Milestone / Focus |
|---|---|
| Weeks 1–2 | Research, finalize data sources, choose model approach, design privacy policy |
| Weeks 3–4 | Build extension skeleton; content script to extract Gmail DOM; `.eml` uploader |
| Weeks 5–6 | Feature extraction + heuristics module; build simple classifier baseline |
| Weeks 7–8 | Integrate LLM (via API or local) with prompt templates; test on sample emails |
| Weeks 9–10 | UI design & popup, integrate full output display (dual pane) |
| Weeks 11–12 | Evaluate on test sets, tune thresholds, collect small user feedback |
| Weeks 13–14 | Finalize, polish demo, write documentation, prepare slides / video |

---

### Evaluation & Success Criteria  

- **Accuracy & robustness**: Precision, recall, F1 on held-out test set + LLM-augmented adversarial samples  
- **False positives**: maintain false-positive rate below a threshold (e.g. < 5% or lower)  
- **Latency**: average detection time under ~3–5 seconds per email  
- **Usability / trust**: user override rate low, users rate tool as helpful/trustworthy  
- **Comprehension**: in user tests, users who see explanations perform better at phishing detection  


---

### Risks & Mitigations  

- **Gmail integration & permissions issues**: Use `.eml` fallback for demo; only request minimal scopes.  
- **LLM hallucination / incorrect claims**: Cross-check LLM output with deterministic heuristics; flag uncertain claims.  
- **Privacy leak / PII exposure**: Anonymize / redact, use encryption, limit retention, local inference where possible.  
- **Prompt injection / adversarial emails**: Prepend safe instruction, sanitize inputs, robust input validation.  
- **Latency / resource constraints**: Use hybrid approach (filter obvious cases), cache frequent checks, optimize prompt length.

---

### References & Reading

- Koide, T., Fukushi, N., Nakano, H., & Chiba, D. (2024). *ChatSpamDetector: Leveraging large language models for effective phishing email detection*. arXiv. https://doi.org/10.48550/arXiv.2402.18093 

- Xue, Y., Spero, E., Koh, Y. S., & Russello, G. (2025). *MultiPhishGuard: An LLM-based multi-agent system for phishing email detection*. arXiv. https://doi.org/10.48550/arXiv.2505.23803 

- Nguyen, N. T. V., Childress, F. D., & Yin, Y. (2025). *Debate-Driven multi-agent LLMs for phishing email detection*. arXiv. https://doi.org/10.48550/arXiv.2503.22038  

- Huang, W., Chu, D.-T., Bai, L.-Y., Kang, W., Zhang, H.-T., Li, B., Han, Z.-M., Ge, J., & Lin, H.-F. (2025). *EvoMail: Self-evolving cognitive agents for adaptive spam and phishing email defense*. arXiv. https://doi.org/10.48550/arXiv.2509.21129  

- Hua, J., Wang, P., & Lutchkus, P. (2024). How effective are large language models in detecting phishing emails? *Issues in Information Systems, 25*(3), 327–341. https://doi.org/10.48009/3_iis_2024_125  

- Afane, K., Wei, W., Mao, Y., Farooq, J., & Chen, J. (2024). *Next-Generation Phishing: How LLM agents empower cyber attackers*. arXiv. https://arxiv.org/abs/2411.13874 

- Chen, H., & Hossain, M. (2021). Developing a Google Chrome extension for detecting phishing emails. *EPiC Series in Computing, 77*, 13–22. https://easychair.org/publications/paper/RJLM 

- Thaqi, L., Halili, A., Vishi, K., & Rexha, B. (2024). *NoPhish: Efficient Chrome extension for phishing detection using machine learning techniques*. arXiv. https://doi.org/10.48550/arXiv.2409.10547  

- Thakur, K., Ali, M. L., Obaidat, M. A., & Kamruzzaman, A. (2023). A systematic review on deep-learning-based phishing email detection. *Electronics, 12*(21), 4545. https://doi.org/10.3390/electronics12214545  



