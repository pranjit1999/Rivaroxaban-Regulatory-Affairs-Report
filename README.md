from pathlib import Path
import zipfile, textwrap, os

root = Path("/mnt/data/rivaroxaban-regulatory-landscape")
(root / "docs").mkdir(parents=True, exist_ok=True)
(root / "diagrams").mkdir(exist_ok=True)

files = {
"README.md": r"""# Regulatory Landscape Map: Rivaroxaban 10 mg Tablets
### UpStartInterns — Task 01 | India vs United States

**Product:** Generic rivaroxaban 10 mg immediate-release tablets  
**Reference product:** Xarelto (rivaroxaban)  
**Markets:** India and United States  
**Project type:** Educational regulatory comparison; not a regulatory submission or legal opinion.

## Assignment coverage

This repository addresses all required deliverables:

1. **Authority, approval route and timeline** for each market — [Approval pathways](docs/approval-pathways.md)
2. **Key regulatory differences** — [Market comparison](docs/market-comparison.md)
3. **Main regulatory documents required** — [Document checklist](docs/required-documents.md)
4. **Expected submission: comparison document with route diagram** — [Regulatory landscape report](docs/comparison-report.md) and [route diagram](diagrams/approval-route.mmd)

## Executive summary

- **India:** For a conventional generic product that is not treated as a “new drug” under the New Drugs and Clinical Trials Rules, 2019, the principal manufacturing licence is handled by the relevant **State Licensing Authority (SLA)** under the Drugs and Cosmetics Rules, 1945. A normal application for manufacture of a non-Schedule C/C(1)/X drug is generally made in **Form 24**, with the resulting licence in **Form 25**. If the product falls within the “new drug” definition or another central permission category, a prior CDSCO/Central Licensing Authority permission may be required before the state manufacturing licence.
- **United States:** The usual generic route is an **Abbreviated New Drug Application (ANDA) under section 505(j)**, reviewed by the **US Food and Drug Administration (FDA), Center for Drug Evaluation and Research (CDER), Office of Generic Drugs**. The application must establish pharmaceutical equivalence, bioequivalence, quality and appropriate labeling against the applicable Reference Listed Drug (RLD).
- **Timeline:** FDA's standard original ANDA review goal is generally **10 months** under GDUFA III; this is a review goal, not a guaranteed approval date. India does not have one universal public approval timeline for every routine state generic manufacturing-licence application. Actual timing depends on the state authority, dossier completeness, inspection and queries. If central permission under NDCT Rules is applicable, CDSCO's published FAQ gives **90 working days** for a complete Form CT-21 application to be considered for permission in Form CT-23/CT-22.

## Important scope and assumptions

This comparison assumes a manufacturer intends to develop and market a **generic rivaroxaban 10 mg tablet**, matching the relevant reference product in active ingredient, strength, dosage form, route and proposed conditions of use.

**Regulatory classification must be confirmed before filing.** In India, do not automatically assume that every generic is outside the New Drugs and Clinical Trials Rules, 2019. Check the current definition of “new drug”, prior Indian approval history, dosage form/strength/indication and any CDSCO-specific requirement for the proposed product. The pathway below shows the routine state-licensing route for a product confirmed not to require central new-drug permission, and separately flags the central-permission branch where applicable.

The project does not assert that a specific rivaroxaban 10 mg product has already received approval in either market. It is a model pathway for a proposed generic application. Patent/exclusivity status, Orange Book reference product selection, product-specific bioequivalence recommendations and any market-specific restrictions must be checked at the time of filing.

## Repository structure

```text
rivaroxaban-regulatory-landscape/
├── README.md
├── docs/
│   ├── approval-pathways.md
│   ├── market-comparison.md
│   ├── required-documents.md
│   └── comparison-report.md
├── diagrams/
│   └── approval-route.mmd
└── references/
    └── sources.md
```

## How to view the route diagram

Open `diagrams/approval-route.mmd` in a Mermaid-compatible Markdown viewer, or paste its contents into https://mermaid.live.

## Disclaimer

Prepared for training and educational purposes. Regulatory requirements can change and may vary with the exact formulation, applicant, manufacturing site, reference product and current authority guidance. Verify current requirements with CDSCO/the relevant State Licensing Authority and FDA before making a filing decision.
""",
"docs/approval-pathways.md": r"""# 1. Authority, approval route and timeline

## A. India

### Regulatory authorities

- **CDSCO (Central Drugs Standard Control Organization):** Central regulator. Its responsibilities include approval of new drugs and coordination with State Drug Control Authorities.
- **State Licensing Authority (SLA):** The relevant State Drugs Control Department generally grants the manufacturing licence for routine drugs under the Drugs and Cosmetics Rules, 1945, and conducts licensing/inspection functions.
- **Central Licensing Authority (CLA):** CDSCO authority responsible for central permissions under the New Drugs and Clinical Trials Rules, 2019, where those rules apply.

### Main route — routine generic, provided it is not a “new drug”

1. Confirm the product's Indian regulatory status and confirm that the proposed composition, strength, dosage form, indication and claims do not trigger a central new-drug permission requirement.
2. Select/qualify the manufacturing site and establish compliance with applicable **Schedule M GMP** requirements.
3. Prepare the product dossier and manufacturing-licence application.
4. Apply to the relevant **State Licensing Authority**. For manufacture of a drug outside Schedules C, C(1) and X, the Drugs Rules generally prescribe **Form 24** as the application form.
5. The SLA reviews the application, may inspect the premises and may raise deficiencies/queries.
6. If satisfied, the SLA grants the manufacturing licence generally in **Form 25**, subject to licence conditions.
7. Manufacture, test, release, label and market the product in accordance with the licence, approved particulars and applicable post-approval obligations.

### Central-permission branch — only if the product is classified as a “new drug” or otherwise requires it

1. Submit the applicable application to the Central Licensing Authority/CDSCO under the New Drugs and Clinical Trials Rules, 2019 (for example, Form CT-21 for the relevant manufacturing permission route).
2. Submit the required quality, non-clinical/clinical or bridging/BE information as applicable to the regulatory category.
3. CDSCO evaluates the application and may seek clarifications or expert review.
4. If approved, permission for manufacture of a new drug formulation for sale/distribution is issued in **Form CT-23** (Form CT-22 is for the relevant API permission).
5. The applicant then applies to the concerned SLA for the manufacturing licence under the Drugs and Cosmetics Rules, attaching the central permission.

### India timeline

| Stage | Timeline / planning note |
|---|---|
| Product classification and dossier preparation | Applicant-dependent; no universal statutory duration |
| Routine state manufacturing-licence review | Varies by State Licensing Authority, completeness and inspection; no single nationwide public review clock is stated here |
| Central new-drug permission, if applicable | CDSCO FAQ states 90 working days for disposal of a complete Form CT-21 application, subject to the Rules and application review |
| State licence after central permission | State-dependent; allow additional time for SLA review/inspection |

**Do not present 90 working days as the timeline for every generic.** It is the stated timeline for the specified central new-drug permission application, not a general timeline for routine state Form 24/25 licensing.

## B. United States

### Regulatory authority

- **US Food and Drug Administration (FDA)** — specifically the **Center for Drug Evaluation and Research (CDER), Office of Generic Drugs (OGD)** for most small-molecule generic drug ANDAs.

### ANDA route — section 505(j)

1. Identify the appropriate **Reference Listed Drug (RLD)** and reference standard in FDA's Orange Book. Confirm the proposed product can use the ANDA pathway and review patents/exclusivities.
2. Develop the generic product to meet the required sameness criteria: active ingredient, dosage form, route, strength, conditions of use and labeling, subject to permitted differences.
3. Develop the CMC package and demonstrate identity, strength, quality, purity and manufacturing control.
4. Conduct the required bioequivalence (BE) studies or provide another FDA-accepted scientific basis for BE, following the current product-specific guidance where available.
5. Prepare and submit the ANDA electronically in eCTD format, including required administrative, labeling, CMC, BE and patent certification information.
6. FDA performs a filing/receipt assessment and substantive review. FDA may issue information requests, discipline review letters or a Complete Response Letter (CRL) if deficiencies remain.
7. FDA may inspect relevant manufacturing facilities and assess cGMP compliance.
8. If all statutory and regulatory requirements are met, FDA grants approval. The applicant may then market the generic subject to applicable requirements.

### United States timeline

- FDA's **standard original ANDA review goal is 10 months** under GDUFA III.
- Certain qualifying priority submissions may have an **8-month** goal under applicable GDUFA III criteria.
- These are FDA review goals, not guaranteed end-to-end development or approval times. Product development, BE study, facility readiness, patent issues, deficiencies and resubmissions can extend the overall project.

## Route comparison at a glance

| Feature | India | United States |
|---|---|---|
| Main authority | CDSCO + relevant State Licensing Authority | US FDA / CDER / Office of Generic Drugs |
| Routine generic route | State manufacturing licence, generally Form 24 application / Form 25 licence, if not a new drug | ANDA under FD&C Act section 505(j) |
| Central new-drug branch | CDSCO/CLA permission under NDCT Rules, if applicable; CT-23 for formulation | Not the ordinary generic route; ANDA relies on RLD's prior safety/effectiveness finding |
| Bioequivalence | Requirements depend on applicable Indian rules/category and authority direction; establish whether BE is required for the specific product | BE is a core ANDA requirement; follow product-specific FDA guidance |
| Review timeline | State-dependent; CT-21 central permission has a 90-working-day stated disposal period where applicable | Standard original ANDA review goal: 10 months under GDUFA III |
"""
,
"docs/market-comparison.md": r"""# 2. Key regulatory differences: India vs United States

| Comparison point | India | United States |
|---|---|---|
| Regulatory structure | Shared central/state system. CDSCO handles central functions; State Licensing Authorities grant many routine manufacturing licences. | Federal system with FDA as the national regulator for ANDA review and approval. |
| Main generic approval mechanism | For a routine product not treated as a new drug, manufacturing permission/licence is generally handled by the SLA under the Drugs and Cosmetics Rules. A central permission branch applies if NDCT Rules classify the product as a new drug or otherwise require it. | ANDA under section 505(j), relying on an FDA-approved Reference Listed Drug. |
| Main application/licence | Form 24 application and Form 25 licence are generally relevant for manufacture of drugs outside Schedules C, C(1) and X. | ANDA submission; FDA approval letter is the key marketing authorisation outcome. |
| Role of central regulator | CDSCO approves new drugs and performs central regulatory functions; state authorities handle many routine licences. | FDA/CDER reviews the ANDA centrally. |
| Bioequivalence | Confirm the applicable Indian BE requirements for the product and its regulatory classification; do not assume one rule applies to all products. | Bioequivalence is a central requirement for an ANDA, with the method and study design guided by FDA requirements and product-specific guidance. |
| Reference product | Product/reference selection and any BE comparator requirements should be confirmed under applicable Indian requirements. | Must identify the applicable RLD and use the FDA-designated reference standard as required. |
| Dossier format | Application/licensing dossier follows Indian forms, rules and state/central requirements; supporting quality and technical data are expected. | ANDA uses the Common Technical Document structure and FDA eCTD electronic submission standards. |
| GMP and inspection | Schedule M GMP and SLA inspection/licensing oversight are important for manufacturing licence. | FDA evaluates cGMP compliance and may inspect facilities as part of application review and ongoing oversight. |
| Review timeline | No single nationwide generic Form 24/25 review time is stated here; state process varies. Central CT-21 new-drug permission has a 90-working-day stated disposal period. | GDUFA III standard original ANDA review goal is 10 months; priority goal may be 8 months if criteria are met. |
| Labeling | Must comply with Indian labeling and applicable licence/permission conditions. | ANDA labeling is generally required to be the same as the latest approved RLD labeling, subject to permitted differences. |
| Patent/exclusivity review | Check applicable Indian patent and other legal requirements separately; this is not a substitute for drug licensing. | Orange Book patent/exclusivity certifications and applicable statutory requirements form part of ANDA review. |

## Main takeaways

1. **India has a central/state split:** routine manufacturing licensing is commonly a State Licensing Authority function, while CDSCO central permission is relevant for new drugs and specified categories.
2. **The US generic pathway is a defined abbreviated application:** ANDA is a formal FDA application with specific sameness, BE, CMC, labeling and patent-related requirements.
3. **Bioequivalence is especially explicit in the US ANDA framework:** it is a core statutory/scientific element. In India, the exact BE requirement must be assessed against the current product category and applicable CDSCO/State requirements.
4. **Timelines are not directly equivalent:** the FDA publishes GDUFA review goals. India’s routine state licensing timing is state- and application-dependent; the 90-working-day central timeline applies only to the specified CT-21 new-drug permission process.
"""
,
"docs/required-documents.md": r"""# 3. Main regulatory documents required for each market

> This is an educational working checklist, not a definitive filing checklist. The final list depends on the applicant, manufacturing site, exact product classification, current forms and authority requirements.

## A. India — routine generic route (where central new-drug permission is not required)

### Applicant, site and licensing documents
- Completed **Form 24** application for manufacture for sale/distribution, where applicable.
- Site layout/plan and details of premises, plant and equipment.
- Details of competent technical staff, qualifications and experience for manufacturing and testing.
- Site Master File / site information and applicable GMP evidence.
- Applicable Schedule M compliance documents and inspection-readiness records.
- Details of quality-control laboratory, testing facilities and arrangements.
- Details of product categories and proposed product particulars.
- Applicable fee payment and declarations/undertakings required by the relevant SLA.

### Product quality / CMC documents
- Product composition and master formula.
- Manufacturing process and process flow.
- In-process controls and finished-product specifications.
- Analytical test methods and method validation/verification data, as applicable.
- API and excipient specifications, supplier/quality information and certificates of analysis.
- Finished-product batch analysis / representative batch data.
- Stability data and proposed shelf life/storage conditions.
- Packaging material specifications and container-closure information.
- Draft labels, carton and package insert/leaflet as applicable.
- Product development / pharmaceutical development information, where requested.
- BE study report or justification/waiver, if required by the applicable Indian regulatory pathway.

### If central permission under NDCT Rules is applicable
- Relevant **Form CT-21** application and prescribed fee.
- Quality/CMC dossier and supporting data.
- Required non-clinical, clinical, BA/BE or bridging data according to the product's regulatory status and applicable rules.
- Proposed labeling/carton/package insert and other information required by CDSCO.
- Central permission in **Form CT-23** for a formulation, where granted.
- Copy of central permission to accompany the subsequent state manufacturing-licence application.

### India licence outcome
- **Form 25** manufacturing licence is generally the relevant licence for manufacture for sale/distribution of a non-Schedule C/C(1)/X drug, following an eligible Form 24 application.
- Confirm the exact form and supporting documents with the relevant State Licensing Authority before filing.

## B. United States — ANDA route (section 505(j))

### Administrative / legal
- ANDA application form and administrative information in **eCTD** format.
- Applicant and manufacturing/testing site details.
- User-fee / GDUFA-related information, as applicable.
- Reference Listed Drug (RLD) identification and reference-standard details.
- Patent and exclusivity certifications/statements required under section 505(j).
- Environmental assessment or categorical exclusion documentation, as applicable.
- Debarment, financial disclosure and other applicable certifications.

### Quality / CMC
- Drug substance (API) information: identity, manufacture, controls, specifications and supporting data.
- Drug product composition, pharmaceutical development and manufacturing process.
- Batch formula, process controls and critical process parameters.
- Finished-product specifications, analytical procedures and validation.
- Batch analysis data.
- Stability data supporting proposed shelf life and storage conditions.
- Container-closure system details.
- Manufacturing/testing site information and applicable facility/establishment information.
- Drug Master File (DMF) reference/Letter of Authorization (LOA), if relying on an API DMF.

### Bioequivalence
- BE study protocol and report, where an in-vivo study is required.
- Bioanalytical method validation and study data.
- Statistical analysis and comparative results.
- Justification for any alternative BE approach or waiver, if permitted.
- Compliance with the current FDA product-specific guidance (PSG), where available.

### Labeling
- Proposed prescribing information, carton and container labels.
- Comparison with the latest approved RLD labeling and explanation of any permissible differences.

### United States application outcome
- FDA ANDA approval letter, after satisfactory review and resolution of relevant deficiencies.
- Approval does not remove ongoing obligations for cGMP, pharmacovigilance/safety reporting, labeling updates and post-approval changes.

## C. Quick comparison of the core dossier

| Document group | India | United States |
|---|---|---|
| Application | Form 24 (routine applicable route); CT-21 if central new-drug permission applies | ANDA in eCTD |
| Site/GMP | Site plan, staff, facilities, Schedule M/GMP evidence | Facility information and cGMP compliance |
| Quality/CMC | Formula, process, specifications, methods, batch data, stability | CTD quality sections, API and finished-product CMC, batch and stability data |
| Bioequivalence | As required for the specific Indian pathway/product | BE evidence or accepted alternative/waiver |
| Labeling | Indian labels/pack insert as applicable | RLD-aligned labeling, subject to permitted differences |
| Legal/reference | Product classification and applicable Indian declarations/permissions | RLD/reference standard and patent/exclusivity certifications |
| Approval evidence | State manufacturing licence (typically Form 25); CT-23 if central new-drug permission applies | FDA ANDA approval letter |
"""
,
"docs/comparison-report.md": r"""# Regulatory Landscape Map: Rivaroxaban 10 mg Tablets
## India vs United States

**UpStartInterns — Task 01**  
**Product:** Generic rivaroxaban 10 mg immediate-release tablets  
**Reference product:** Xarelto  
**Markets:** India and United States

---

## 1. Objective and scope

The objective is to compare the regulatory approval pathway for a proposed generic rivaroxaban 10 mg tablet in India and the United States. The comparison covers the regulatory authority, approval route, indicative review timeline, key regulatory differences and main documents required.

This report assumes a conventional generic tablet intended to match the relevant reference product. The exact Indian classification must be verified before filing because central permission under the New Drugs and Clinical Trials Rules, 2019 may apply if the product falls within the definition of a “new drug” or another category requiring central approval.

## 2. Market 1 — India

### Authority
The central authority is CDSCO. For many routine drug products, the relevant State Licensing Authority grants the manufacturing licence under the Drugs and Cosmetics Rules, 1945.

### Approval route
For a generic product confirmed not to require central new-drug permission, the manufacturer prepares the quality dossier, site and GMP documentation, and applies to the State Licensing Authority. For manufacture of a drug outside Schedules C, C(1) and X, the usual application form is Form 24 and the licence is generally Form 25. The SLA reviews the dossier and premises, may inspect the site or raise queries, and grants the licence if requirements are met.

If the proposed product is classified as a new drug under the NDCT Rules, 2019, the applicant may first need CDSCO/Central Licensing Authority permission. For a formulation, the central permission is generally Form CT-23 after the relevant Form CT-21 application; the applicant then approaches the SLA for the manufacturing licence.

### Timeline
There is no single nationwide public timeline stated here for all routine state Form 24/25 generic manufacturing-licence applications. Timing depends on the state, completeness, inspection and queries. Where central new-drug permission is applicable, CDSCO's FAQ states 90 working days for disposal of a complete Form CT-21 application, subject to regulatory review.

## 3. Market 2 — United States

### Authority
US FDA, primarily CDER's Office of Generic Drugs for a small-molecule generic ANDA.

### Approval route
The applicant identifies the Reference Listed Drug and reference standard, develops a product meeting the required sameness criteria, prepares CMC and labeling data, and demonstrates bioequivalence according to FDA requirements. The ANDA is submitted electronically in eCTD format under section 505(j). FDA reviews the application, may request additional information and may inspect manufacturing facilities. If the statutory and regulatory requirements are met, FDA issues an approval letter.

### Timeline
Under GDUFA III, FDA's standard original ANDA review goal is 10 months. Certain qualifying priority applications may have an 8-month goal. These are review goals and do not include all product-development, study, facility-readiness or resubmission time.

## 4. Key differences

India uses a central/state regulatory structure: CDSCO performs central functions, while State Licensing Authorities grant many routine manufacturing licences. The US route is a centralized FDA ANDA review. India's routine route is commonly expressed through the manufacturing-licence application and licence (Forms 24/25), subject to product classification. The US generic route is a formal ANDA under section 505(j), requiring comparison with an FDA-designated RLD/reference standard, BE evidence, CMC, labeling and patent/exclusivity information.

The timeline systems also differ. India has no single universal timeline for all routine state generic manufacturing licences. The FDA publishes GDUFA review goals for ANDAs, including a 10-month standard goal.

## 5. Main documents

### India
- Form 24 application, where applicable, and relevant fee/declarations.
- Site plan, premises/equipment details and technical staff qualifications.
- Schedule M/GMP compliance and quality-control arrangements.
- Product formula, manufacturing process and in-process controls.
- API/excipient and finished-product specifications, analytical methods and validation.
- Batch analysis and stability data.
- Packaging specifications, labels and package insert.
- BE report or scientific justification/waiver if required.
- If central new-drug permission applies: Form CT-21 dossier and, after approval, Form CT-23 permission before the state licence application.

### United States
- ANDA application in eCTD format.
- RLD/reference-standard details and patent/exclusivity certifications.
- API and finished-product CMC information.
- Manufacturing process, controls, specifications, analytical methods, validation, batch analysis and stability.
- Bioequivalence study report and supporting bioanalytical/statistical data, or accepted alternative/waiver where permitted.
- Proposed labeling and comparison with RLD labeling.
- Facility information, applicable certifications and DMF Letter of Authorization if a DMF is referenced.

## 6. Conclusion

Both markets require evidence that the generic product can be manufactured consistently and meets quality requirements. The US ANDA pathway has a clearly defined federal application and review framework centred on sameness to the RLD and bioequivalence. India relies on a central/state framework, with routine manufacturing licences commonly issued by State Licensing Authorities and a central CDSCO permission branch where the product is a “new drug” or otherwise requires it.

**Regulatory decision point:** Before preparing an India filing, confirm whether the exact proposed rivaroxaban product and its Indian approval history trigger any central permission or BE requirement. Before a US ANDA, confirm the current Orange Book RLD/reference standard, product-specific BE guidance, patent/exclusivity position and current FDA submission requirements.

---
*Educational project only. See [Sources](../references/sources.md) for official regulatory references.*
"""
,
"diagrams/approval-route.mmd": r"""flowchart TB
    A([Proposed generic rivaroxaban 10 mg tablet]) --> B{Market}

    B --> IN[India]
    B --> US[United States]

    IN --> I1[Confirm Indian product classification]
    I1 --> I2{Central new-drug permission required?}
    I2 -->|No: routine generic route| I3[Prepare quality dossier, site and Schedule M GMP package]
    I3 --> I4[Apply to State Licensing Authority<br/>Form 24, where applicable]
    I4 --> I5[SLA review and possible site inspection / queries]
    I5 --> I6[Manufacturing licence<br/>Form 25, where applicable]
    I2 -->|Yes| I7[Apply to CDSCO / Central Licensing Authority<br/>Form CT-21, as applicable]
    I7 --> I8[CDSCO assessment]
    I8 --> I9[Central permission for formulation<br/>Form CT-23]
    I9 --> I10[Apply to State Licensing Authority<br/>with central permission]
    I10 --> I5

    US --> U1[Identify FDA RLD and reference standard]
    U1 --> U2[Develop formulation, CMC, labeling and BE package]
    U2 --> U3[Submit ANDA under FD&C Act section 505(j)<br/>in eCTD format]
    U3 --> U4[FDA filing and substantive review]
    U4 --> U5[Queries / deficiency response and facility assessment, as applicable]
    U5 --> U6{Requirements met?}
    U6 -->|No| U7[Respond / amend / resubmit]
    U7 --> U4
    U6 -->|Yes| U8[FDA ANDA approval]

    I6 --> Z([Market-ready subject to ongoing compliance])
    U8 --> Z
"""
,
"references/sources.md": r"""# Official regulatory references

The links below are official government/regulator sources used to prepare this educational comparison. Always check the latest version before relying on a requirement or timeline.

## India

1. **CDSCO — New Drugs Division overview**  
   https://www.cdsco.gov.in/opencms/opencms/en/Drugs/New-Drugs/  
   Describes CDSCO New Drugs Division responsibilities and the NDCT Rules, 2019 framework.

2. **CDSCO — New Drugs and Clinical Trials Rules, 2019 (Gazette PDF)**  
   https://cdsco.gov.in/opencms/export/sites/CDSCO_WEB/Pdf-documents/NewDrugs_CTRules_2019.pdf  
   Includes the permission-to-manufacture framework and Form CT-23 route.

3. **CDSCO — FAQs on New Drugs and Clinical Trials Rules, 2019**  
   https://www.cdsco.gov.in/opencms/export/sites/CDSCO_WEB/Pdf-documents/New-Drugs/FAQs/faqonndandctRules24set25.pdf  
   FAQ 91 states the 90-working-day disposal timeline for a complete Form CT-21 application; FAQ 92 discusses the subsequent state manufacturing-licence application.

4. **CDSCO — Drugs Rules, 1945 (2024 consolidated PDF)**  
   https://cdsco.gov.in/opencms/resources/UploadCDSCOWeb/2022/drug_rules/Drugs%20Rules%201945_2024%2009.09.2024.pdf  
   Rule 69 addresses the state application route and Form 24 for relevant drugs outside specified schedules.

5. **CDSCO — Guidance document for grant of manufacturing licence**  
   https://www.cdsco.gov.in/opencms/resources/UploadCDSCOWeb/2018/UploadPublic_NoticesFiles/Guidance%20document%20on%20dossier%20based%20licensing%20of%20Drugs%20for%20uniform%20product%20licensing%20in%20the%20country.pdf  
   Discusses statutory documents, premises, plant/equipment, technical staff, Schedule M GMP and central permission where applicable.

6. **CDSCO — Online National Drugs Licensing System (ONDLS)**  
   https://statedrugs.gov.in/SFDA/about-us.html  
   Describes the online system for state/UT manufacturing and sales licence applications.

7. **CDSCO — Central licensing responsibilities**  
   https://cdscoonline.gov.in/CDSCO/homepage  
   Describes central responsibilities including approval of new drugs and coordination with state regulators.

## United States

8. **FDA — Abbreviated New Drug Application (ANDA)**  
   https://www.fda.gov/drugs/types-applications/abbreviated-new-drug-application-anda  
   Explains the ANDA route, generic sameness and bioequivalence.

9. **FDA — ANDA Submissions: Content and Format (June 2019 guidance)**  
   https://www.fda.gov/regulatory-information/search-fda-guidance-documents/anda-submissions-content-and-format-abbreviated-new-drug-applications  
   Describes expected ANDA information using the CTD structure.

10. **FDA — GDUFA III review goals (FY 2023–2027 commitment letter)**  
    https://www.fda.gov/media/153631/download  
    Source for standard and priority original ANDA review goals.

11. **FDA — eCTD**  
    https://www.fda.gov/drugs/electronic-regulatory-submission-and-review/electronic-common-technical-document-ectd  
    Describes eCTD as FDA's standard electronic submission format for applications and related submissions.

12. **FDA — Generic Drugs: Questions & Answers**  
    https://www.fda.gov/drugs/generic-drugs/generic-drugs-questions-answers  
    Summarizes the ANDA pathway and bioequivalence principle.

13. **FDA — Bioequivalence studies with pharmacokinetic endpoints (May 2026 guidance)**  
    https://www.fda.gov/regulatory-information/search-fda-guidance-documents/bioequivalence-studies-pharmacokinetic-endpoints-drugs-submitted-under-abbreviated-new-drug  
    Current general FDA guidance for BE studies submitted under ANDAs; product-specific guidance should also be checked.

14. **FDA — Generic Drugs Program FY 2026 Activities Report**  
    https://www.fda.gov/industry/generic-drug-user-fee-amendments/generic-drugs-program-fiscal-year-2026-activities-report  
    Reports current GDUFA III review performance metrics.

## Notes on interpretation

- The India Form 24/25 route is presented only for the routine category to which those forms apply. Confirm whether the specific product is covered by any central permission requirement and confirm the applicable licence form with the relevant SLA.
- The 90-working-day India figure is specific to the CDSCO Form CT-21 new-drug permission process; it is not a general timeline for all generic manufacturing licences.
- The FDA 10-month standard ANDA figure is a review goal under GDUFA III, not a guarantee of approval or total project duration.
- No product-specific conclusion is made here about current patent status, Orange Book RLD selection or the exact BE study design for rivaroxaban 10 mg. These must be verified at the time of filing.
"""
}

for rel, content in files.items():
    p = root / rel
    p.parent.mkdir(parents=True, exist_ok=True)
    p.write_text(content.strip() + "\n", encoding="utf-8")

zip_path = Path("/mnt/data/rivaroxaban-regulatory-landscape-repository.zip")
with zipfile.ZipFile(zip_path, "w", zipfile.ZIP_DEFLATED) as z:
    for p in root.rglob("*"):
        if p.is_file():
            z.write(p, p.relative_to(root.parent))

print("Created repository files:", len(files))
print("ZIP:", zip_path, "size:", zip_path.stat().st_size)
print("Files:")
for p in sorted(root.rglob("*")):
    if p.is_file():
        print("-", p.relative_to(root))
