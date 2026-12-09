# Cat Castle Resort Management System (CCRSMS) — Automated QA & NFR Test Suite

End-to-end Software Quality Assurance (SQA) implementation and automated test suite for the **Cat Castle Resort Management System**, developed for the Software Quality Assurance course at **Bahria University Islamabad** (Instructor: **Bibi Amna**).

The system manages pet boarding and grooming operations—including customer registration, cat profile management, vaccination verification, room allocation, slot scheduling, cash billing, care schedules, and Role-Based Access Control (RBAC) across **Admin**, **Staff**, and **Veterinarian** roles.

---

## Tech Stack & Testing Tools

* **Application Under Test (AUT):** Node.js, Express (`server.js`), REST API (`http://localhost:3000`)
* **UI & RBAC Automation:** [Playwright](https://playwright.dev/) (`tests/ccrsms.spec.js`)
* **API & Business-Rule Automation:** [Postman](https://www.postman.com/) (`ccrsms_postman_collection.json`)
* **Load & Concurrency Testing:** [Apache JMeter 5.6.3](https://jmeter.apache.org/) (`ccrsms_nfr_load.jmx`)

---

## Project Structure

```text
cat-castle-rms/
├── server.js                          # Express backend & REST API
├── db.js                              # In-memory / local data store & reset handler
├── public/                            # Frontend UI views
├── tests/
│   └── ccrsms.spec.js                 # Playwright E2E UI & RBAC test suite
├── ccrsms_postman_collection.json     # Postman API, RBAC & response-time assertions
├── ccrsms_nfr_load.jmx                # Apache JMeter 100-user load & latency test plan
└── package.json
