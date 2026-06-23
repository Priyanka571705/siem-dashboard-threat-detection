# SIEM Dashboard Threat Detection

A Python and Flask based SOC simulation project that demonstrates how a simplified SIEM dashboard can process uploaded log files, detect suspicious activity, classify alerts, and visualize threat patterns for analyst review.

## Project Focus

- Security log analysis
- SOC dashboard workflow
- Rule-based threat detection
- Brute-force attempt detection
- Suspicious IP and foreign login analysis
- Alert severity classification
- Visual reporting with graphs

## Tools & Technologies

`Python` `Flask` `Matplotlib` `HTML` `CSS` `CSV Logs` `SOC Simulation`

## Detection Logic Covered

- Multiple failed login attempts from the same source
- Suspicious IP behavior
- Unauthorized or unusual foreign login events
- Severity levels such as Medium, High, and Critical
- Dashboard-style visualization for analyst review

## Report

- [SIEM Dashboard Threat Detection Report](./reports/siem-dashboard-threat-detection-report.pdf)

## Key Learning

SIEM tools collect logs, detect suspicious patterns, classify alerts, and help SOC analysts prioritize incidents. This project simulates the same core workflow using Python, Flask, CSV logs, and rule-based detection logic.

## Next Improvements

- Add source code for the Flask dashboard
- Add sample sanitized log files
- Add screenshots of dashboard pages
- Add detection rules in separate Python modules
- Add test cases for alert classification

## Ethics Notice

This project is for SOC learning and defensive log analysis practice only.