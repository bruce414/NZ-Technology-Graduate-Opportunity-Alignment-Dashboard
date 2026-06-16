# NZ Technology Graduate Opportunity Alignment Dashboard

> A portfolio data project analysing how well New Zealand's graduate technology supply aligns with entry-level labour-market demand, employment outcomes, earnings, required skills, and adjacent career pathways.

## Project Status

**Current phase:** Project definition and data-source validation

**Initial release:** Minimum Viable Product focused on New Zealand technology graduates, particularly graduates from fields such as:

- Computer Science
- Data Science
- Software Engineering
- Information Technology and related computing disciplines

The project is intentionally starting with a narrow population and a clearly defined analytical problem. It is not intended to become a generic job board, CV platform, or full career-management application.

---

## 1. Project Overview

New Zealand produces technology graduates each year, but the number and type of graduate opportunities available may not align neatly with graduate supply.

A degree can prepare students for several possible occupations, while employers may advertise entry-level roles under inconsistent titles, request experience for supposedly junior positions, or prioritise skills that are not obvious from degree names alone. Headline claims such as “technology skills are in demand” therefore do not necessarily describe the actual entry-level market experienced by recent graduates.

The **NZ Technology Graduate Opportunity Alignment Dashboard** will combine education, labour-market, employment-outcome, earnings, skills, and occupation-pathway data to answer a more useful question:

> How well do New Zealand technology graduate pathways align with the opportunities that are realistically available to new graduates?

The longer-term product direction may be described as the **NZ Technology Graduate Opportunity Gap and Career Pathway Navigator**. The first release, however, will remain an evidence-led analytics dashboard and reproducible data pipeline.

---

## 2. Problem Statement

Technology graduates often make career decisions using fragmented information:

- universities report enrolments and qualifications;
- job platforms report vacancies;
- government sources publish occupation and labour-market statistics;
- employment-outcome data is usually reported separately;
- salary information may use different occupation definitions;
- job titles do not consistently map to fields of study;
- adjacent career pathways are rarely presented alongside direct graduate roles.

Because these sources use different definitions, time periods, formats, and levels of detail, it is difficult to compare graduate supply with entry-level demand in a defensible way.

This project will create a transparent analytical model that integrates those sources, documents the assumptions used to align them, and presents the results through an accessible dashboard.

---

## 3. Target Users

The initial MVP is designed for:

### Primary users

- New Zealand technology students approaching graduation
- Recent New Zealand technology graduates
- Career changers with comparable entry-level technical skills

### Secondary users

- University career services
- Technology educators and programme leaders
- Graduate employers and recruiters
- Workforce-planning and labour-market researchers
- Government or industry organisations interested in graduate outcomes

The MVP will analyse groups and pathways. It will not attempt to predict whether a specific person will obtain a job.

---

## 4. Core Research Questions

The project will investigate the following questions:

1. **Graduate supply**
   - How many technology-related qualifications are completed in New Zealand?
   - How has graduate supply changed over time?
   - Which fields, qualification levels, institutions, and regions contribute most to supply?

2. **Entry-level demand**
   - How many relevant entry-level or graduate technology opportunities are advertised?
   - Which occupations, employers, industries, and regions generate the most demand?
   - How frequently do “entry-level” roles request previous experience?

3. **Supply-demand alignment**
   - Which graduate fields appear to face the strongest or weakest opportunity pressure?
   - How does estimated entry-level demand compare with graduate supply?
   - Where are the largest geographic or occupational mismatches?

4. **Skills alignment**
   - Which technical, analytical, business, and communication skills appear most frequently in relevant job advertisements?
   - Which skills occur across several occupation families?
   - Which tools or capabilities may improve access to adjacent pathways?

5. **Employment outcomes**
   - What employment and earnings outcomes are publicly available for relevant fields of study or occupation groups?
   - How do outcomes change in the years following graduation?
   - Where do strong education volumes fail to correspond with strong early-career outcomes?

6. **Adjacent pathways**
   - When direct entry into a preferred occupation is limited, which related occupations offer realistic alternative entry routes?
   - Which skills connect software, data, business, risk, operations, and other technology-enabled roles?
   - Which pathways preserve future mobility rather than creating an unrelated career detour?

---

## 5. MVP Scope

The first release will focus on producing a credible analytical foundation.

### Included in the MVP

- New Zealand technology-related graduates
- Selected computing and data-related fields of study
- Publicly available graduate-supply data
- Publicly available labour-market and occupation data
- A defined sample or approved source of job-advertisement data
- Entry-level role classification
- Standardised occupation and field-of-study mappings
- Skill extraction and grouping
- Graduate employment and earnings indicators where available
- Regional comparison
- Direct and adjacent career-pathway analysis
- Reproducible data ingestion and transformation
- Data-quality tests and documented assumptions
- An interactive Power BI dashboard
- A project report explaining findings, limitations, and recommendations

### Explicitly outside the MVP

- A full job-search platform
- User accounts or authentication
- CV generation or application tracking
- Real-time vacancy alerts
- Individual job-success prediction
- Personality-based career recommendations
- Coverage of every New Zealand qualification
- Coverage of the entire labour market
- Automated scraping that breaches a website's terms of service
- Claims that a calculated score represents an individual's probability of employment

These boundaries are deliberate. The project's value should come from the quality of its data model and analysis, not from accumulating decorative software features.

---

## 6. Planned Analytical Outputs

### Dashboard pages

1. **Executive Overview**
   - Graduate supply
   - Estimated entry-level demand
   - Demand-to-supply indicators
   - Employment and earnings indicators
   - Highest-opportunity occupations and regions
   - Key limitations and interpretation notes

2. **Graduate Supply**
   - Completions over time
   - Field of study
   - Qualification level
   - Institution
   - Region
   - Demographic breakdowns where public data permits responsible use

3. **Entry-Level Demand**
   - Advertised roles over time
   - Occupation family
   - Region
   - Industry
   - Employer type
   - Experience requirements
   - Graduate, junior, internship, and entry-level terminology

4. **Skills Alignment**
   - Most requested technical skills
   - Most requested business and communication skills
   - Skills shared across occupation families
   - Skill combinations associated with broader pathway access

5. **Employment and Earnings Outcomes**
   - Employment indicators
   - Earnings indicators
   - Outcome trends after graduation
   - Comparisons across relevant fields or occupation groups

6. **Career Pathways**
   - Direct target occupations
   - Adjacent entry occupations
   - Shared skills
   - Potential progression routes
   - Evidence supporting each pathway relationship

7. **Methodology and Data Quality**
   - Source coverage
   - Refresh dates
   - Missing-data rates
   - Mapping confidence
   - Classification rules
   - Known limitations

### Supporting deliverables

- Clean analytical datasets
- Data dictionary
- Source-to-target mapping documentation
- Data-quality report
- Methodology report
- Reproducible pipeline
- SQL transformation models
- Power BI semantic model
- Written insight summary
- Architecture diagram
- Portfolio case study

---

## 7. Key Metrics

Final definitions will be documented before implementation. Candidate metrics include:

| Metric | Purpose |
|---|---|
| Graduate completions | Estimates annual education supply for selected fields |
| Relevant entry-level postings | Measures observed advertised demand within the selected data source and period |
| Entry-level share | Measures the proportion of relevant postings classified as accessible to graduates |
| Experience barrier rate | Measures how often entry-level-labelled roles request prior experience |
| Demand-to-supply ratio | Compares observed entry-level demand with annual graduate completions |
| Regional opportunity concentration | Measures how strongly opportunities are concentrated in particular regions |
| Skill demand frequency | Measures how often a standardised skill appears in relevant advertisements |
| Cross-pathway skill value | Measures how many occupation families request a particular skill |
| Employment outcome | Reports available employment indicators for relevant study or occupation groups |
| Earnings outcome | Reports available earnings indicators at defined points after study |
| Pathway breadth | Measures the number and diversity of evidence-supported adjacent occupations |

### Important interpretation rule

The **demand-to-supply ratio** will not be presented as a placement rate or probability of employment.

Job advertisements may contain duplicates, one advertisement may represent multiple vacancies, some roles are filled without public advertising, and graduates may compete with experienced candidates, migrants, career changers, and graduates from other disciplines. The metric is therefore an indicator of market pressure, not a promise delivered by arithmetic.

---

## 8. Opportunity Alignment Framework

A transparent alignment framework may be developed after the underlying measures are validated.

Possible components include:

- **Demand pressure:** observed entry-level opportunities relative to graduate supply
- **Accessibility:** prevalence of genuinely entry-level requirements
- **Outcome strength:** available employment and earnings indicators
- **Skill transferability:** overlap with multiple occupation families
- **Geographic reach:** distribution of opportunities across New Zealand
- **Pathway resilience:** availability of credible adjacent entry routes

Any composite score will:

1. expose its component measures;
2. publish its weighting method;
3. include sensitivity testing;
4. avoid false precision;
5. remain secondary to the underlying metrics;
6. be version-controlled when definitions change.

The dashboard should help users understand evidence, not conceal judgement behind a mysterious score.

---

## 9. Data Sources

The final source list will be confirmed during the data-discovery phase. Candidate source categories include:

### Education supply

- New Zealand government education datasets
- Tertiary qualification completion statistics
- Field-of-study and qualification-level data
- Institution and regional breakdowns where available

### Labour-market demand

- Public labour-market vacancy statistics
- Government occupation-demand datasets
- Approved job-advertisement datasets or APIs
- Employer graduate-programme information where collection is permitted

### Employment and earnings outcomes

- Public graduate-outcome datasets
- Public employment and earnings statistics
- Field-of-study or occupation-level outcome reports

### Occupations and pathways

- New Zealand occupation classifications
- Australian and New Zealand Standard Classification of Occupations mappings
- Careers and occupation-information sources
- Skills and task taxonomies

### Supporting context

- Regional population and labour-force data
- Industry employment data
- Salary guides or reports with clearly documented methodology and usage rights

Every dataset will be recorded in a source register containing:

- publisher;
- source URL;
- licence or terms of use;
- extraction method;
- geographic coverage;
- time coverage;
- update frequency;
- original definitions;
- known limitations;
- latest pipeline refresh date.

No source will be treated as interchangeable merely because two columns both contain the word “occupation.” Humanity has suffered enough from careless joins.

---

## 10. Proposed Data Architecture

```text
Source datasets
      |
      v
[Raw / Bronze Layer]
Original files, API responses, extraction metadata
      |
      v
[Validated / Silver Layer]
Cleaned types, standardised labels, deduplication,
occupation mappings, field mappings, skill extraction
      |
      v
[Analytical / Gold Layer]
Fact tables, dimensions, KPI models, pathway models
      |
      +----------------------+
      |                      |
      v                      v
Power BI semantic model   Analysis outputs
and dashboard             reports / notebooks
```

### Core data entities

Potential dimensions:

- `dim_date`
- `dim_region`
- `dim_institution`
- `dim_field_of_study`
- `dim_qualification`
- `dim_occupation`
- `dim_industry`
- `dim_employer`
- `dim_skill`
- `dim_source`

Potential fact tables:

- `fact_graduate_completions`
- `fact_job_postings`
- `fact_posting_skills`
- `fact_employment_outcomes`
- `fact_earnings_outcomes`
- `fact_occupation_pathways`
- `fact_data_quality_results`

The final schema will be driven by source granularity and analytical requirements rather than by forcing every dataset into an impressive-looking diagram.

---

## 11. Proposed Technology Stack

The stack is designed to demonstrate both data-analysis and data-engineering capability without turning the MVP into an infrastructure exhibition.

| Layer | Proposed tools |
|---|---|
| Data ingestion | Python |
| Data validation and cleaning | Python, SQL |
| Local analytical development | DuckDB and/or PostgreSQL |
| Transformation modelling | SQL, potentially dbt |
| Exploratory analysis | Python, Jupyter |
| Validation and reconciliation | SQL, Python, Excel where useful |
| Dashboard and semantic model | Power BI |
| Version control | Git and GitHub |
| Testing | Python tests and SQL data-quality tests |
| Automation | GitHub Actions and scheduled pipeline execution |
| Documentation | Markdown, data dictionary, architecture diagrams |

### Possible later extensions

- Cloud object storage
- Databricks
- Snowflake
- Orchestrated workflows
- Incremental data loading
- Public dashboard hosting
- A lightweight data API

Later extensions will only be added when they improve reproducibility, scale, or delivery. Adding cloud logos for ceremonial purposes is not an engineering outcome.

---

## 12. Data Engineering Scope

The engineering component will focus on reliable analytical data delivery.

### Planned engineering work

- Build repeatable ingestion processes
- Preserve raw source data and extraction metadata
- Standardise dates, regions, fields of study, occupations, and skills
- Create mapping tables between incompatible classifications
- Deduplicate job advertisements using documented rules
- Classify graduate and entry-level roles
- Track source and pipeline refresh dates
- Implement schema and data-quality tests
- Support incremental loads where the source permits
- Build dimensional analytical models
- Maintain lineage from dashboard metrics to original sources
- Automate recurring pipeline execution
- Document failures, rejected records, and unresolved mappings

### Engineering evidence

The completed repository should demonstrate:

- modular pipeline design;
- idempotent or safely repeatable processing;
- clear separation of raw, transformed, and analytical data;
- tested transformations;
- configuration management;
- logging and error handling;
- source lineage;
- reproducible environments;
- maintainable SQL;
- documented trade-offs.

---

## 13. Data Analysis Scope

The analytical component will focus on turning the engineered data into defensible labour-market insight.

### Planned analytical work

- Define the population and comparison groups
- Develop and test entry-level classification rules
- Profile graduate supply and demand over time
- Compare fields, occupations, industries, and regions
- Analyse skill frequency and co-occurrence
- Identify experience barriers in junior-role advertisements
- Evaluate employment and earnings indicators
- Build adjacent-pathway logic using shared skills and occupation evidence
- Test alternative metric definitions
- Investigate outliers and structural breaks
- Distinguish observations from interpretations
- Translate findings into practical recommendations

### Analyst evidence

The completed project should demonstrate:

- requirement definition;
- metric design;
- data profiling;
- exploratory analysis;
- statistical and business reasoning;
- dashboard design;
- stakeholder-oriented communication;
- limitation awareness;
- recommendation development;
- clear written storytelling.

---

## 14. Data Quality Strategy

Data quality will be treated as part of the product rather than as an apology placed at the bottom of the dashboard.

Planned checks include:

- schema validation;
- required-field completeness;
- duplicate detection;
- valid date ranges;
- valid geographic codes;
- accepted field-of-study values;
- accepted occupation mappings;
- salary and earnings range checks;
- posting-date consistency;
- source freshness;
- referential integrity;
- mapping coverage;
- unmapped-category reporting;
- row-count reconciliation between pipeline stages;
- metric reconciliation between SQL outputs and Power BI.

A visible methodology page will communicate where the data is strong, partial, estimated, or unavailable.

---

## 15. Repository Structure

The initial repository is expected to follow a structure similar to:

```text
nz-tech-graduate-opportunity-dashboard/
├── README.md
├── LICENSE
├── requirements.txt
├── .env.example
├── .gitignore
├── config/
│   ├── sources.yml
│   └── mappings.yml
├── data/
│   ├── raw/
│   ├── interim/
│   ├── processed/
│   └── reference/
├── docs/
│   ├── architecture.md
│   ├── data-dictionary.md
│   ├── methodology.md
│   ├── source-register.md
│   └── decisions/
├── notebooks/
│   ├── exploration/
│   └── validation/
├── src/
│   ├── ingestion/
│   ├── cleaning/
│   ├── transformation/
│   ├── quality/
│   ├── analysis/
│   └── utils/
├── sql/
│   ├── staging/
│   ├── intermediate/
│   └── marts/
├── tests/
├── reports/
│   ├── figures/
│   └── findings/
├── power-bi/
└── .github/
    └── workflows/
```

Raw or licensed datasets may be excluded from version control. Reproduction instructions and source references will be provided instead.

---

## 16. Development Roadmap

### Phase 0: Definition

- Finalise project name and audience
- Confirm MVP fields of study
- Define research questions
- Create source register
- Validate data access and licences
- Draft metric definitions
- Document scope exclusions

### Phase 1: Graduate Supply Foundation

- Ingest qualification-completion data
- Standardise fields, qualifications, institutions, dates, and regions
- Build graduate-supply fact table
- Complete initial profiling and quality report

### Phase 2: Labour-Market Demand

- Acquire an approved vacancy dataset
- Create job-posting ingestion process
- Deduplicate postings
- Map titles to occupation families
- Classify entry-level accessibility
- Extract and standardise skills

### Phase 3: Outcomes and Pathways

- Integrate employment and earnings indicators
- Build occupation and skill mappings
- Define direct and adjacent pathways
- Validate pathway relationships
- Create alignment measures

### Phase 4: Dashboard and Insight Delivery

- Build Power BI semantic model
- Create dashboard pages
- Add methodology and quality views
- Write executive findings
- Conduct metric reconciliation
- Perform usability review

### Phase 5: Automation and Portfolio Packaging

- Automate repeatable pipeline steps
- Add tests and CI checks
- Complete technical documentation
- Produce architecture diagram
- Create project case study
- Record a concise dashboard demonstration

---

## 17. MVP Success Criteria

The MVP will be considered successful when it can:

1. reproduce the analytical datasets from documented sources;
2. trace every headline metric back to its source and transformation logic;
3. compare graduate supply, observed entry-level demand, skills, and outcomes;
4. identify evidence-supported direct and adjacent pathways;
5. explain uncertainty without hiding it;
6. provide useful insights for New Zealand technology graduates;
7. demonstrate credible junior Data Analyst capability;
8. demonstrate credible junior Data Engineer capability;
9. be understood by a recruiter or stakeholder without requiring a tour of the codebase;
10. remain focused enough to complete.

---

## 18. Risks and Limitations

Expected limitations include:

- job advertisements do not represent all vacancies;
- job-posting datasets may contain duplicates;
- one advertisement may represent more than one position;
- advertised requirements may differ from actual hiring decisions;
- graduate supply and job-demand periods may not align perfectly;
- fields of study do not map one-to-one to occupations;
- occupation classifications may be broader than modern technology job titles;
- public employment and earnings data may be aggregated or lagged;
- salary sources may use inconsistent definitions;
- adjacent-pathway relationships require judgement;
- regional comparisons may be distorted by remote or hybrid roles;
- small samples may create unstable results;
- job-board access and licensing may constrain refresh frequency.

These limitations will be documented beside the relevant measures rather than buried in a final paragraph where inconvenient facts traditionally go to disappear.

---

## 19. Ethics and Responsible Use

This project will:

- use public, licensed, approved, or permissioned data;
- avoid collecting unnecessary personal information;
- avoid publishing identifiable applicant information;
- respect website terms and data licences;
- document classification assumptions;
- avoid presenting correlation as causation;
- avoid claiming that education alone determines employment;
- avoid ranking people or institutions using unsupported measures;
- consider how aggregated results may affect different graduate groups;
- make uncertainty visible;
- preserve source attribution.

The dashboard is intended to support judgement, not replace it.

---

## 20. Project Naming

### Current repository and MVP name

**NZ Technology Graduate Opportunity Alignment Dashboard**

This name accurately describes the initial deliverable: an analytical dashboard measuring alignment between education supply, labour-market demand, skills, outcomes, and pathways.

### Longer-term product direction

**NZ Technology Graduate Opportunity Gap and Career Pathway Navigator**

This broader name may be adopted if the project later expands beyond descriptive and diagnostic analytics into more interactive pathway exploration.

The MVP will not be delayed by branding debates. A functioning pipeline remains more employable than a magnificent logo.

---

## 21. Author

**Bruce Zhang**  
Computer Science graduate, University of Auckland

This project is being developed as a serious portfolio case study for Data Analyst and Data Engineer opportunities in New Zealand, while building deeper understanding of labour-market and career-pathway analysis.

---

## 22. Licence

The code licence and data-usage terms will be confirmed after the source-validation phase.

Individual datasets will remain subject to their original publishers' licences and terms of use.
