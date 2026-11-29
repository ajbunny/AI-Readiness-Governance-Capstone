
# Business Questions

## Project Objective

The objective of this project is to evaluate digital infrastructure and
connectivity gaps across countries and develop an evidence-based framework
to support country-specific digital infrastructure investment decisions.

The project aims to help developing nations identify potential barriers
to digital connectivity and areas requiring further investigation as
foundations for broader AI readiness.

## Stakeholder Problem

Jupiter's Justice, an international development organization, has limited
resources for digital development. The organization must determine where
investments should be considered and which infrastructure or adoption
barriers require further investigation.

### Central Business Question

Where are the greatest digital infrastructure and connectivity needs,
and what types of infrastructure or adoption barriers appear to be
contributing to those gaps?

## Analytical Focal Points

- Foundational infrastructure: Whether populations have access to electricity.
- Infrastructure availability: Whether broadband network infrastructure exists.
- Access: Whether households have access to the Internet.
- Adoption: Whether available connectivity is actually being used.

These focal points help distinguish between limited infrastructure
availability and low adoption of existing infrastructure.

## Research Scope

The project focuses on digital infrastructure and Internet adoption using
data from the International Telecommunication Union (ITU) and the World Bank.

Broader dimensions of AI readiness, including governance, human capital,
and socioeconomic conditions, remain areas for future development.
Affordability and other household adoption barriers are examined on an
exploratory basis where data are available.

The analysis does not classify countries as AI-ready or not AI-ready.

## Core Indicators

- Access to electricity (% of population)
- LTE population coverage
- Households with Internet access at home
- Individuals using the Internet
- Active mobile-broadband subscriptions
- Fixed-broadband subscriptions

Supporting variables include total population, country income classification,
and year.

## Initial Business Questions

| Business Question | Relevant Indicators |
|---|---|
| Which countries demonstrate the largest connectivity gaps? | Internet usage, household Internet access, broadband subscriptions |
| Where does infrastructure exist but adoption remains low? | LTE coverage and Internet usage |
| Do connectivity gaps appear more closely associated with infrastructure availability or adoption? | Network coverage and Internet usage |
| Which countries rely more heavily on mobile broadband compared with fixed broadband? | Mobile and fixed-broadband subscriptions |
| How does foundational infrastructure relate to digital connectivity? | Electricity access and Internet usage |

---

## Experiment A — Predictive Modeling

### Research Question

How accurately can selected digital infrastructure indicators predict
Internet adoption across countries?

### Supporting Questions

1. Which regression model demonstrates the strongest predictive performance?
2. Which infrastructure indicators contribute most to model predictions?
3. How does predictive performance vary across countries and income groups?
4. What limitations affect the reliability and generalizability of the model?

### Analytical Approach

- Analyze 25 countries between 2018 and 2024.
- Integrate ITU telecommunications indicators with World Bank data.
- Compare Multiple Linear Regression, Ridge Regression, and Random Forest
  Regression against a baseline model.
- Evaluate predictive performance using MAE, RMSE, and R².
- Examine permutation feature importance and country-level prediction errors.

---

## Experiment B — Infrastructure Availability and Internet Adoption

Following Experiment A, the research focus shifted toward understanding
the relationship between digital infrastructure availability and actual
Internet adoption to better address the stakeholder's investment objectives.

### Primary Research Question

How does the availability of digital infrastructure compare with actual
Internet adoption across countries, and where are the largest gaps between
network coverage and use?

### Supporting Research Questions

1. Which countries have high LTE coverage but comparatively low Internet
   adoption?
2. How do coverage-use gaps differ across countries and areas?
3. How do electricity access and broadband subscriptions relate to Internet
   adoption?
4. What potential adoption barriers require further investigation?
5. How can countries be grouped into investment profiles based on
   infrastructure availability and Internet adoption?

### Analytical Approach

- Expand the analysis beyond the original 25-country sample.
- Examine 185 countries and areas using 2024 as the primary analytical year.
- Calculate coverage-use gaps as LTE population coverage minus Internet
  adoption, measured in percentage points.
- Examine relationships between infrastructure indicators using Spearman
  correlation.
- Develop four rule-based investment profiles.
- Explore reported household Internet access barriers where data are available.

## Organizational Application

The findings from both experiments support the development of the Digital
Infrastructure Investment Priority Framework.

The framework is intended to help Jupiter's Justice:

- Identify countries and areas requiring further investigation.
- Distinguish between infrastructure availability and adoption challenges.
- Develop country-specific investment assessments.
- Support evidence-based discussions with local stakeholders.
- Identify additional data needed before making investment decisions.

The framework serves as an initial screening and decision-support tool,
rather than an automated investment allocation system.

Statistical associations and predictive importance do not establish
causation or guarantee investment effectiveness.