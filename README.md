<div align="center">

<a href="https://shakil-sarder-odoo.pages.dev/"><img src="header.svg" alt="Md. Shakil Sarder, Odoo ERP Consultant" width="100%"></a>

<img src="status.svg" alt="Currently Executive, Odoo Implementation at Cityscape International Ltd." width="100%">

<br>

<a href="https://shakil-sarder-odoo.pages.dev/"><img src="https://img.shields.io/badge/Live%20Portfolio-Open-c9a24f?style=for-the-badge&logo=googlechrome&logoColor=0d0b08&labelColor=0d0b08" alt="Live portfolio"></a>
<a href="https://www.linkedin.com/in/shakilsrd-dev/"><img src="https://img.shields.io/badge/LinkedIn-Connect-c9a24f?style=for-the-badge&logo=linkedin&logoColor=c9a24f&labelColor=0d0b08" alt="LinkedIn"></a>
<a href="mailto:ariyanshakil0007@gmail.com"><img src="https://img.shields.io/badge/Email-Say%20hello-c9a24f?style=for-the-badge&logo=gmail&logoColor=c9a24f&labelColor=0d0b08" alt="Email"></a>
<a href="#-how-a-project-flows"><img src="https://img.shields.io/badge/Jump%20to-Workflow-c9a24f?style=for-the-badge&labelColor=0d0b08" alt="Jump to workflow"></a>
<a href="#-toolbox"><img src="https://img.shields.io/badge/Jump%20to-Toolbox-c9a24f?style=for-the-badge&labelColor=0d0b08" alt="Jump to toolbox"></a>

<br><br>

**One connected system for every business process, built to scale and easy to trust.**

<sub>Click any card below to open the full interactive portfolio.</sub>

</div>

<img src="divider.svg" width="100%" alt="">

## 👋 About

I am an **Odoo ERP Consultant** based in Dhaka. I align system capabilities with business goals, then build what the standard product does not cover: **custom modules, automations, reports and integrations**. I translate complex requirements into scalable, user-centric systems that keep data trustworthy and operations efficient.

## 🧭 What I do

<div align="center">
<table>
<tr>
<td><a href="https://shakil-sarder-odoo.pages.dev/"><img src="card1.svg" alt="Consulting and implementation" width="440"></a></td>
<td><a href="https://shakil-sarder-odoo.pages.dev/"><img src="card2.svg" alt="Custom module development" width="440"></a></td>
</tr>
<tr>
<td><a href="https://shakil-sarder-odoo.pages.dev/"><img src="card3.svg" alt="Automation and reporting" width="440"></a></td>
<td><a href="https://shakil-sarder-odoo.pages.dev/"><img src="card4.svg" alt="Accounting, HR and audits" width="440"></a></td>
</tr>
</table>
</div>

<img src="divider.svg" width="100%" alt="">

## 🔄 How a project flows

<div align="center">
<img src="workflow.svg" alt="Requirements, Sales, Inventory, Point of Sale, Accounting, HR and Payroll" width="100%">
</div>

```mermaid
flowchart LR
    R([Requirements]) --> S[Sales] --> I[Inventory] --> P[Point of Sale] --> A[Accounting] --> H[HR & Payroll]
    subgraph B[Build layer that extends the core]
        direction LR
        M[Custom Modules]
        ST[Odoo Studio]
        Q[QWeb Reports]
    end
    M -.-> S
    ST -.-> I
    Q -.-> A
    classDef core fill:#14110b,stroke:#c9a24f,color:#f1e7d0,stroke-width:1.5px;
    classDef build fill:#c9a24f,stroke:#14110b,color:#0d0b08,stroke-width:1px;
    class R,S,I,P,A,H core;
    class M,ST,Q build;
```

<img src="divider.svg" width="100%" alt="">

## 🧰 Toolbox

<div align="center">
<img src="skills.svg" alt="Odoo ERP, Custom Modules, Odoo Studio, QWeb, Python, PostgreSQL, XML, JavaScript, Sales, Inventory, Point of Sale, Accounting, HR, Payroll" width="100%">
<br>
<img src="https://skillicons.dev/icons?i=python,postgres,js,react,ts,html,css,git,linux,ubuntu&theme=dark" alt="Python, PostgreSQL, JavaScript, React, TypeScript, HTML, CSS, Git, Linux, Ubuntu">
</div>

## 📂 Explore (click to expand)

<details>
<summary><b>Experience</b> &nbsp;·&nbsp; Executive, Odoo Implementation &nbsp;·&nbsp; Oct 2025 – Present</summary>
<br>

**Cityscape International Ltd.**, Gulshan Avenue, Dhaka

- Manage end-to-end Odoo implementations, aligning system configurations with organizational workflows.
- Translate complex business requirements into clear functional specifications for the technical team.
- Integrate Odoo with the WhatsApp Meta API to automate bulk messaging campaigns and streamline client communications.
- Conduct system audits to ensure data integrity and optimize ERP reporting structures.
- Administer the Pi HR system to manage enterprise payroll operations and employee data.
- Provide functional support and targeted user training to maximize adoption.
- Develop custom Odoo modules and Python scripts for ongoing enhancements.
- Build Odoo Studio automations and server actions, KPI and QWeb Gantt reports, and payment QR automation.
- Configure Odoo Accounting across multiple companies: invoicing, payments, journal entries and reporting.

</details>

<details>
<summary><b>Highlights</b> &nbsp;·&nbsp; things I have built and run</summary>
<br>

| Area | What I did |
|---|---|
| **Custom Odoo modules** | Developed modules end to end (models, views, security and logic) plus Python scripts that extend the system when standard features are not enough. |
| **Studio automations** | Automated workflows and server actions with Odoo Studio and Python, without touching core backend code. |
| **Multi-company accounting** | Invoicing, payments, journal entries and reporting across several companies. |
| **KPI reports (QWeb)** | A departmental KPI evaluation framework with custom QWeb templates producing dynamic Executive Gantt timeline reports. |
| **Payment QR automation** | Rules that map payment journal entries and generate secure, dynamic QR codes. |
| **Requirements and training** | Business needs turned into functional specifications, followed by user training. |
| **Payroll and HR** | Pi HR administration for enterprise payroll operations and employee data. |
| **ERP audits** | Regular audits that keep data clean and reporting useful for decision-makers. |
| **WhatsApp integration** | Odoo connected to the WhatsApp Meta API for bulk messaging campaigns. |

</details>

<details>
<summary><b>A taste of the code</b> &nbsp;·&nbsp; a minimal custom module manifest</summary>

```python
# __manifest__.py
{
    "name": "Custom Business Module",
    "depends": ["account", "point_of_sale"],
    "data": ["views/custom_views.xml"],
    "installable": True,
}
```

</details>

<details>
<summary><b>Quick facts</b></summary>
<br>

- Based in **Dhaka, Bangladesh**
- Focus: Odoo implementation, custom development, automation and reporting
- Open to Odoo consulting, development and automation projects
- Full interactive portfolio: [shakil-sarder-odoo.pages.dev](https://shakil-sarder-odoo.pages.dev/)

</details>

<img src="divider.svg" width="100%" alt="">

<div align="center">

<a href="mailto:ariyanshakil0007@gmail.com"><img src="cta.svg" alt="Let's build something together, email ariyanshakil0007@gmail.com" width="100%"></a>

<img src="footer.svg" alt="" width="100%">

</div>
