# API Security Risk Analysis (FUTURE_CS_03)

## 📌 Project Overview
This project is part of my Cyber Security internship at **Future Interns**. The objective of **Task 3** is to perform a technical security audit on REST API endpoints to identify vulnerabilities based on the **OWASP API Security Top 10** and provide professional remediation strategies.

## 🛠️ Tools Used
* **Operating System:** Kali Linux
* **Testing Tool:** Postman (v10.x)
* **Target API:** JSONPlaceholder (Public REST API for testing)
* **Documentation:** Canva 

## 🔍 Technical Analysis & Findings
Using **Postman**, I conducted several security tests to evaluate the robustness of the API. Below are the key findings:

### 1. Excessive Data Exposure (PII Leak)
* **Endpoint:** `GET /users`
* **Finding:** The API returns sensitive Personal Identifiable Information (PII) such as full names, private emails, and precise GPS coordinates.
* **Risk:** High risk of data privacy breach and non-compliance with regulations (GDPR).

### 2. Broken Authentication
* **Endpoint:** `POST /posts`
* **Finding:** Unauthorized requests were accepted without any Bearer Token or API Key. The server returned a `201 Created` status.
* **Risk:** Critical. Allows unauthorized data manipulation and loss of data integrity.

### 3. Lack of Resources & Rate Limiting
* **Test:** High-frequency request bursts.
* **Finding:** The server does not trigger a `429 Too Many Requests` response, indicating a lack of rate-limiting protections.
* **Risk:** Vulnerability to Denial of Service (DoS) and brute-force attacks.

## 📄 Deliverables
The repository includes:
* **report_task3.png(./API_Security_Risk_Analysis_Report.pdf):** A professional report detailing the audit process, impact analysis, and technical recommendations.
* **Screenshots:** Visual evidence of the Postman test results (Status codes, JSON responses).

## 💡 Remediation Recommendations
To secure the infrastructure, I recommended:
* Implementing **JWT (JSON Web Tokens)** for all write operations.
* Applying **Rate Limiting** to prevent automated abuse.
* Implementing **Data Filtering** to ensure the API only returns necessary fields.

---
**Intern:** Mbairessem Djegolne Caiphe  
**Domain:** Cyber Security  
**Organization:** Future Interns
