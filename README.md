supplier-payment-optimization-project/
│
├── README.md
│
├── documents/
│   └── Project_Charter_Phase0.md
│
├── data/
│   └── (to be added in Phase 4)
│
├── sql/
│   └── (to be added in Phase 5 & 6)
│
├── dashboard/
│   └── (to be added in Phase 8)
│
└── reports/
    └── (insights + final summary later)
**| Item             | Final Choice                                       |**

**| ---------------- | -------------------------------------------------- |**

**| Company Name     | PrimeAuto Components Ltd.                          |**

**| Project Name     | Supplier Payment Optimization \& Cash Flow Insights |**

**| Role             | \*\*Business Analyst\*\*                               |**

**| Industry Context | Automotive Supplier + Accounts Payable             |**

**| Style            | Formal Corporate Project Charter                   |**





**Step 1 — Problem Statement (Locked)**

**Problem Statement**

An automotive parts manufacturer is experiencing rising late payment fees and low early-payment discount capture due to fragmented Accounts Payable (AP) workflows across regions. Missing invoice approval SLAs, manual processing delays, and lack of visibility into supplier payment terms are driving cash leakage and poor cash-outflow predictability. The finance team lacks a unified KPI dashboard to monitor AP performance and optimize supplier payment strategies.



**Step 2 — Business Objectives**



These describe what the business wants to achieve. Keep them a**ction-focused and measurable.**

Here are 4 strong objectives that align with your domain:

**Improve cash flow efficiency** by optimizing supplier payments and reducing unnecessary working capital usage.

**Reduce financial leakage** by minimizing late payment penalties and increasing early-payment discount utilization.

**Increase AP process transparency** by enabling KPI-based monitoring across global regions and suppliers.

**Standardize supplier payment performance** using data-driven insights and SLA-based process improvements.



S**tep 3 — Define KPIs (Success Metrics)**



We now define **how we will measure success**. These KPIs will later become SQL queries and dashboard metrics — so they must be **clear and measurable**.



&nbsp;# KPI Name                                Definition                                               Why It Matters               

&nbsp;1 | \*\*On-Time Payment %\*\*              | % of invoices paid on or before due date             | Reflects AP discipline       |

&nbsp;2 | \*\*Discount Capture %\*\*             | % of eligible early-payment discounts actually taken | Shows cost savings           |

&nbsp;3 | \*\*Avg Invoice Cycle Time\*\*         | Avg time from invoice received → payment issued      | Efficiency metric            |

&nbsp;4 | \*\*Late Fee Incidence %\*\*           | % of invoices that incurred a late fee               | Indicates financial leakage  |

&nbsp;5 | \*\*AP Exception Rate\*\*              | Exceptions per 1,000 invoices                        | Measures process accuracy    |

&nbsp;6 | \*\*Forecast Accuracy (MAPE)\*\*       | Weekly cash-out forecast error rate                  | Predictability of cash needs |

&nbsp;7 | \*\*DPO (Days Payable Outstanding)\*\* | Average time company takes to pay suppliers          | Working capital health       |



**Step 4 — Define Scope**



This step limits what is **included** and **excluded** from your project. It’s very important—otherwise the project becomes unrealistic.



**Scope IN (we will include)**



Supplier payment performance analysis

AP workflow simulation (Invoice → Approval → Payment)

Payment terms analysis (NET30, NET45, 2/10 NET30, etc.)

KPI dashboard with filters \& drill-down

SQL-based KPI calculation

Business documentation (BRD/FRD, User Stories, UAT)

Data quality validation



**Scope OUT (not included)**



Real ERP system integration (SAP/Oracle)

Bank statement integration

Automated payment scheduling

Production deployment

Machine learning automation



**Step 5 — Assumptions \& Risks**



These make your project realistic and professional. Every real BA project includes them in Phase 0 or BRD.

Here are **final candidate Assumptions and Risks** for your project:



**Proposed Assumptions**



These are conditions we assume to be true for project success.

| # | Assumption                                                  |

| - | ----------------------------------------------------------- |

| 1 | Historical AP data is available and sufficient for analysis |

| 2 | Supplier master data (payment terms, regions) is accurate   |

| 3 | Invoice and payment timestamps are recorded properly        |

| 4 | Stakeholders will be available for reviews and approvals    |

| 5 | KPIs can be calculated from existing available fields       |



**Proposed Risks**



These are things that may negatively impact the project.

| # | Risk                            | Mitigation                      |

| - | ------------------------------- | ------------------------------- |

| 1 | Missing or inconsistent AP data | Add data validation rules       |

| 2 | Incomplete payment term logic   | Confirm rules with SME early    |

| 3 | KPI definitions misunderstood   | Share glossary + examples       |

| 4 | Scope creep from stakeholders   | Document change requests        |

| 5 | Tight project timeline          | Use phased delivery (MVP first) |



**Step 6 — Acceptance Criteria**



This defines the **Definition of Done** for Phase 0 and sets expectations for stakeholders before execution begins.



Here are **proposed Acceptance Criteria** for your project:



Phase 0 – Project setup is complete when:

1. Problem statement is clearly defined and approved
2. Project goals align with business objectives
3. KPI definitions are finalized and measurable
4. Project scope is clearly defined (In/Out)
5. Assumptions and risks are documented
6. Project charter is ready and approved to proceed
7. GitHub project folder structure is created
8. Timeline and next steps are agreed













