# Awesome-Wage-Garnishment-Administration

# Top Wage Garnishment Administration Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Order Processing, Deduction Administration & Agency Remittance*  
**Last updated: March 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Wage Garnishment Administration**. These tools help employers receive garnishment orders, calculate disposable earnings and withholding limits, apply deductions across pay runs, remit funds to agencies, and maintain records—while staying compliant with federal and state regulations.

**Examples** include Gusto, Greenshades, Symmetry Software, ADP SmartCompliance, Paycom, Paychex, Paylocity, Dayforce, UKG, Workday, and their open-source equivalents (the category leaders and notable projects).

**Open-source emphasis**: This category remains the weakest for genuine open-source alternatives across the series, and the search results reinforce that conclusion. No dedicated, production-grade open-source garnishment administration platform surfaced. The open-source options that exist are **payroll systems with generic deduction fields**—they do not provide agency correspondence automation, jurisdiction rule engines, payment remittance to creditors, or compliance liability. Organizations with meaningful garnishment volume require a SaaS provider that assumes regulatory responsibility.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saas-hosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Gusto](https://docs.gusto.com/embedded-payroll/v2026-02-01/reference/post-v1-employees-employee_id-garnishments)**  
  Embedded payroll API with garnishment administration through deduction objects supporting percentage or fixed-dollar amounts, court-ordered flag, recurring or count-based application, annual and per-pay-period maximums, lifetime total caps, and seven garnishment types including child support, tax liens, student loans, and creditor garnishments. Child support details capture state, payment period, FIPS code, and case number .

- **[Greenshades](https://www.greenshades.com/)**  
  Wizard-driven garnishment administration integrated with Dynamics GP, covering disposable earnings calculation, maximum allowable deductions, proration of conflicting orders, and payables batch creation for remittance. Supports tiered wage and percentage rules, monthly tiers, annual maximum tiers, head-of-household caps, dependent exemptions, and minimum wage protections with state-specific configurations .

- **[Symmetry Software](https://www.symmetry.com/)**  
  Payroll tax engine serving 64M+ employees across 7,000+ jurisdictions; Fall 2026 release introduced a **garnishment calculations module** within the Symmetry Tax Engine, allowing platforms to calculate compliant garnishment withholdings alongside paycheck taxes without building and maintaining rules internally .

- **[ADP SmartCompliance for Wage Garnishments](https://www.adp.com/what-we-offer/products/adp-smartcompliance/wage-garnishment)**  
  Full-service garnishment administration where ADP acts as the general go-between for employees and agencies; Comcast case study reports reduced defaults, timely payments, and elimination of internal compliance burden after transitioning from in-house processing. February 2026 updates added real-time Order Status visibility, dedicated UTL tracking, self-service Flash Signature management, and online lien change requests .

- **[Paycom](https://www.paycom.com/)**  
  Garnishment Administration tool runs in the same payroll record as tax filing and HR compliance reporting; automates withholding based on garnishment type, federal and state limits, and employee earnings; monitors remaining balances in real time; supports child support, tax levies, federal student loans (up to 15% of disposable earnings), and creditor garnishments capped at the lesser of 25% of disposable earnings or the amount above 30× federal minimum wage ($217.50/week) .

- **[Paychex](https://www.paychex.com/)**  
  Garnishment Payment Service provides calculation, deduction, and remittance of employee garnishments to the appropriate agency, ensuring processing within legal requirements .

- **[Paylocity](https://www.paylocity.com/)**  
  Garnishment Managed Services provides a dedicated team of experts to handle every step of the garnishment process on the employer's behalf, aimed at preventing costly mistakes from mishandled orders .

- **[Dayforce (Ceridian)](https://www.dayforce.com/)**  
  Managed Garnishments service where Dayforce specialists handle the entire process from entering orders into the system to receiving calls from garnished employees, addressing expertise gaps and reducing penalty risk .

- **[UKG](https://www.ukg.com/)**  
  UKG Pro Managed Services – Garnishments interprets and sets up withholdings for child support, bankruptcy, federal administrative garnishments, tax levies, student loans, and creditor garnishments; adheres to CCPA limitations, provides earning statements and termination notices to agencies, handles verifications, maintains searchable historical data, and offers electronic signature services. Client obligation: forward documents within two business days .

- **[Workday](https://www.workday.com/)**  
  Payroll supports withholding order types with statutory priority rules, disposable income calculation, maximum withholding limit enforcement, and priority override capabilities. Example documentation covers French alimony pension, administrative seizure, and debt priorities, with same-priority orders resolved by order date and remaining balance distribution .

## Open-Source GitHub Projects

- **[Horilla HRMS](https://deepwiki.com/horilla-opensource/horilla/5.1-payroll-system)**  
  Open-source HRMS with a payroll module that supports post-tax deductions including garnishments within its calculation flow (base salary → leave adjustments → allowances → gross pay → pre-tax deductions → taxes → post-tax deductions → net pay). Garnishments are configured as deduction types without jurisdiction-specific limits, priority rules, or agency remittance automation; all compliance logic must be managed manually .

### Additional Strong Open-Source Options

- **None identified.** The search results contain no dedicated open-source garnishment administration platform beyond generic payroll deduction fields. Odoo and ERPNext (from prior research) can represent garnishments as salary deductions but do not enforce CCPA limits, state-specific caps, or statutory priority rules.

**Frameworks for building custom systems**: If self-hosting is mandatory, **Horilla HRMS** or **Odoo Payroll** can serve as the payroll foundation, with garnishments configured as post-tax deduction rules. You would need to build and maintain: disposable earnings calculations, federal and state withholding limits, multi-order priority logic, agency response templates, and payment disbursement workflows manually. This is only viable for organizations with low volume, single-jurisdiction operations, and in-house payroll expertise. For any organization with multi-state exposure or meaningful garnishment volume, SaaS providers offer compliance liability that open-source tools cannot match.

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- **Critical scope note**: No production-grade open-source wage garnishment administration platform exists. Open-source payroll systems (Horilla, Odoo, ERPNext) provide deduction fields but do **not** enforce CCPA withholding limits, state-specific caps, statutory priority rules, or agency remittance workflows—these must be built and maintained manually.
- Garnishment administration is legally high-stakes: the CCPA caps ordinary garnishments at the lesser of 25% of disposable earnings or the amount above 30× the federal minimum wage ($217.50/week); child support limits range from 50% to 65%. State rules may be stricter .
- SaaS providers assume varying degrees of compliance liability; verify contractual terms and jurisdictional coverage before relying on any provider.
- This list does not constitute legal advice; consult qualified payroll counsel for your specific obligations.

---

**Made for payroll administrators, HR operations leaders, and finance teams evaluating garnishment administration options.**  
Let's be honest about the limits of open-source in regulated, high-liability payroll functions.
