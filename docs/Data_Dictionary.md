
# Data Dictionary

## Core Indicators

| Indicator | Analytical Role | Unit | Source | Description |
|---|---|---|---|---|
| Access to electricity | Foundational infrastructure | % of population | World Bank | Percentage of the population with access to electricity. |
| LTE population coverage | Digital infrastructure | % of population | ITU | Percentage of the population covered by an LTE mobile network. |
| Households with Internet access at home | Digital access | % of households | ITU | Percentage of households with Internet access at home. |
| Individuals using the Internet | Digital adoption / Target variable | % of population | ITU | Percentage of individuals using the Internet. |
| Active mobile-broadband subscriptions | Digital adoption | Subscriptions per 100 people | ITU | Measures active mobile-broadband subscriptions relative to population size. |
| Fixed-broadband subscriptions | Digital adoption | Subscriptions per 100 people | ITU | Measures fixed-broadband subscriptions relative to population size. |
| Total population | Supporting variable | People | ITU | Population denominator used to normalize subscription counts. |
| Income classification | Supporting variable | Categorical | World Bank | Classification of economies by income group. |
| Year | Temporal variable | Calendar year | ITU / World Bank | Reference year associated with each observation. |
| Household Internet access barriers | Adoption barriers | % of households without Internet access | ITU | Reported reasons households do not have Internet access at home. |

## Derived Variables

| Variable | Unit | Description |
|---|---|---|
| Coverage-use gap | Percentage points | LTE population coverage minus the percentage of individuals using the Internet. |
| Investment profile | Categorical | Rule-based classification of countries and areas according to LTE coverage and Internet adoption. |

## Investment Profile Classification

Experiment B uses an LTE coverage threshold of 90% and an Internet adoption threshold of 80%.

| Investment Profile | LTE Coverage | Internet Adoption |
|---|---|---|
| High Coverage / High Adoption | >= 90% | >= 80% |
| High Coverage / Low Adoption | >= 90% | < 80% |
| Low Coverage / High Adoption | < 90% | >= 80% |
| Low Coverage / Low Adoption | < 90% | < 80% |

These thresholds were selected for analytical purposes and do not represent established international standards.

## Data Interpretation Notes

- Broadband subscriptions do not necessarily represent unique individuals.
- Missing values should not be interpreted as zero.
- Coverage-use gaps represent aggregate differences rather than direct counts of disconnected individuals.
- Household barrier data have limited country coverage.
- Statistical associations do not establish causation.

## Data Sources

- International Telecommunication Union (ITU) DataHub
- World Bank World Development Indicators
- World Bank Country and Lending Groups
