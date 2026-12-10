# Hermann Phua
**Applied Computing Fintech Undergraduate**  
Singapore | hermannphuakiawen@gmail.com | 91195464 | **Language:** English, Mandarin

---

## Education

### Singapore Institute of Technology
**Bachelor Degree in Applied Computing (Specialisation in Fintech)**  
*September 2025 – Present (Expected graduation in Sep 2028)*

### Temasek Polytechnic
**Diploma in Financial Business Informatics**  
*2020 – 2023*

---

## Skills

* **AI & Data:** LLM evaluation (LLM-as-a-Judge), Azure OpenAI, prompt engineering, Pandas, SQLAlchemy
* **Languages:** Python, C, R, Java, JavaScript, HTML, SQL
* **Backend & Databases:** FastAPI, PostgreSQL, MySQL, MongoDB, REST APIs
* **Cloud & DevOps:** AWS (S3, ECS, RDS), GCP, Docker, GitHub Actions (CI/CD), Git, Terraform (basic)
* **Visualization:** KNIME, Power BI, Tableau
* **Testing & Automation:** UAT, UiPath, Excel VBA

---

## Experience

### Toyota Tsusho Asia Pacific Pte Ltd
**Data Analytics & Engineering Intern** | *May 2026 – August 2026*
* Engineered a Python (Pandas, PyYAML) pipeline that parsed structured Excel workbooks into executable YAML test definitions, generating **200+ test scenarios** for an LLM evaluation system.
* Built an automated evaluation pipeline in Python that ran each test through a runner (sending questions and evidence files to the AI agent, with retry handling) and then an LLM-as-a-Judge verifier, checking data accuracy, cross-question consistency, and intent handling against golden references to produce `PASS`/`FAIL`/`INCONCLUSIVE` verdicts.
* Developed FastAPI services and a background scheduler to trigger test batches on demand from a web UI or on daily, weekly, and one-time schedules, with run history and status tracking.
* Architected a decoupled data model with PostgreSQL for run ledgers and AWS S3 for test artifacts, cutting verification dashboard query latency by **40%**.

### Monetary Authority of Singapore
**Associate Data Engineer (Contract)** | *May 2023 – July 2023*
* Built modular Python data pipelines to parse and extract complex datasets across multiple source workbooks, consolidating them into a single standardized master report.
* Automated data cleansing and verification checks during extraction to resolve structural discrepancies, eliminating manual data handling and cutting processing time by **30%**.
* Authored comprehensive technical documentation and clean code, facilitating smooth handover and long-term maintainability for non-technical stakeholders.

### RHB Bank
**Payment Operations Intern** | *July 2022 – November 2022*
* Monitored and reconciled high-volume SWIFT payment transaction feeds, verifying record integrity against strict audit standards.
* Analyzed payment discrepancies alongside compliance teams to identify patterns associated with Anti-Money Laundering (AML) flags.
* Executed structured User Acceptance Testing (UAT) test cases, verifying transaction data flow across staging and production databases.

---

## Projects

### FinVault – Full-Stack Digital Banking App *(SIT, 5 members)*
* Built a full-stack digital banking application using PHP, JavaScript, Bootstrap, and MySQL, hosted on an Apache server.
* Developed core financial features (multi-currency wallets, fund transfers, and trading analytics) while securing user data with session-based authentication and CSRF protection.
* Automated CI/CD pipelines using GitHub Actions for continuous deployment to Google Cloud Platform (GCP).

### AI Incident Analyser – PSA CodeSprint 2025 *(Team of 4)*
* Co-developed a prototype LLM assistant in Python and FastAPI for PORTNET® L2 duty officers that analyses incident reports and system logs, suggests root causes and resolution steps, and generates escalation summaries.
* Integrated Azure OpenAI with an input-validation step that filters out invalid prompts, and grounded its answers in a knowledge base and past resolved incidents (SQLAlchemy), ranked by keyword relevance and user feedback.
* Built log analysis that groups repeated errors, links errors that follow each other closely in time, and builds an event timeline to help find an incident's root cause.

### 42Factors – Cloud E-commerce & Analytics Platform *(SIT team project, 5 members)*
* Owned application testing for a Django/PostgreSQL shop deployed on AWS (ECS Fargate, ALB, RDS, WAF, CloudWatch) via Terraform. Reviewed the functional and security test evidence and kept raw outputs so others could audit them.
* Ran an independent reproduction of the full submission and found an undocumented DNS/certificate dependency that blocked deployment from other AWS accounts. This led to a build-script guard and a documented prerequisite.
* Diagnosed an intermittent server error (likely caused by the Gunicorn idle-connection timeout) and documented it as a known limitation.

### Automation And Improvement – Final Year Project *(Tampines Town Council, 4 members)*
* Engineered UiPath workflows for invoice and GIRO data entry, boosting processing throughput by **50%** and eliminating manual errors.
* Optimized Excel VBA scripts and custom macros to automate complex calculations, streamlining monthly financial reporting.

---

## Awards

* **1st Place**, Citi Foundation-SMU FinLit Challenge
* **6th Place**, MSI Global Hackathon
  * Developed a functional cross-border transport booking prototype for Malaysia, managing the full development lifecycle from feature design to stakeholder presentation under tight deadlines.
* **EDUSAVE Merit Bursary** (2022 & 2023)
