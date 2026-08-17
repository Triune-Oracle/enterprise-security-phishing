# Enterprise Security Phishing Detection & Simulation API

**Purpose:**  
A high-performance enterprise security API and simulation toolkit designed to detect spear-phishing vectors, analyze email header anomalies using heuristic heuristics, and automate employee resilience training.

---

## 🚀 Key Features

- **Real-Time Heuristic Analysis:** Sub-millisecond inspection of incoming mail payloads for domain spoofing, typosquatting, and malicious link structures.
- **API-First Architecture:** Seamless integration with existing SIEM, SOAR, and email gateway solutions (Exchange, Google Workspace, Postfix).
- **Automated Simulation Campaigns:** Built-in templates for safe, measurable internal phishing tests to evaluate human firewall resilience.
- **Comprehensive Reporting:** Exportable JSON/CSV telemetry data for compliance auditing (SOC 2, ISO 27001, HIPAA).

---

## 📦 Quick Start

### Installation

```bash
git clone https://github.com/Triune-Oracle/enterprise-security-phishing.git
cd enterprise-security-phishing
go mod download
```

### Running the API Server

```bash
export PORT=8080
export API_KEY="your_secure_api_key"
go run main.go
```

### Example API Request

```bash
curl -X POST "http://localhost:8080/api/v1/analyze" \
  -H "Authorization: Bearer your_secure_api_key" \
  -H "Content-Type: application/json" \
  -d '{"sender": "support@paypa1.com", "subject": "Urgent Account Verification", "body": "Click here immediately."}'
```

---

## 📈 Pricing & Commercial Tiers

- **Starter Plan:** $49/month (Up to 5,000 scans/mo)
- **Professional Plan:** $199/month (Up to 50,000 scans/mo + Simulation Engine)
- **Enterprise Plan:** Custom (Unlimited scans, dedicated SLA, custom heuristic rules)

---

## 📄 License & Compliance
Proprietary / Commercial. See LICENSE for details.
