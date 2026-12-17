# Alert Triage False-Positive Analysis (SOC Lab)
Alert fatigue is one of the primary challenges facing modern Security Operations Centers. This lab focuses on systematically monitoring and triaging incoming security alerts in **Splunk** and **Microsoft Defender** to accurately separate benign operational noise from true-positive security threats.

## Environment & Tooling
* **SIEM:** Splunk
* **EDR / XDR:** Microsoft Defender
* **Primary Focus:** Detection validation, false-positive reduction, and rule tuning.

## Investigative Methodology
1. **Alert Ingestion & Review:** Continuously monitored incoming alert queues in Splunk and Microsoft Defender.
2. **Baseline Verification:** Evaluated flagged user behavior, process execution trees, and network connections against expected baseline activity to determine legitimacy.
3. **True vs. False Positive Classification:** Isolated true-positive threats requiring immediate containment while documenting the root triggers of false-positive alerts.
4. **Tuning Recommendations:** Identified overly broad detection logic, noisy service accounts, and benign administrative scripts driving unnecessary alerts.

## Key Deliverables
* **Documented Alert Triage Write-Ups:** Detailed breakdowns of individual alerts, including evidence reviewed, decision logic, and final disposition.
* **False-Positive Tuning Notes:** Actionable recommendations (e.g., exclusion criteria, threshold adjustments) designed to increase signal-to-noise ratio in Splunk and Defender.
* **Escalation Criteria:** Defined conditions under which ambiguous or high-risk alerts must be elevated to Tier-2 or Incident Response teams.

## Key Takeaways & Competencies
* **Signal-to-Noise Optimization:** Improved detection efficiency by addressing the root causes of false positives rather than blindly closing alerts.
* **Platform Proficiency:** Gained hands-on experience navigating alert workflows across both enterprise SIEM (Splunk) and EDR (Microsoft Defender) platforms.
