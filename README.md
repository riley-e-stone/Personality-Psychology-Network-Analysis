
# Personality Network Analysis
<img width="1752" height="1122" alt="image" src="https://github.com/user-attachments/assets/3a7dc1a1-2689-41c6-948c-05570eb76920" />

## Overview and Project File

This project explores whether network analysis can provide a complementary perspective on the established Big Five personality model. While traditional factor analysis examines how individual questionnaire items relate to broader personality dimensions, network analysis allows relationships between individual items to be examined directly.

Using responses to a 50-item personality questionnaire, I constructed a correlation network to investigate how individual items connect and whether groups of closely related items correspond to the five established personality dimensions. I also explored how changing the assumptions used to construct the network affected the resulting patterns.

[View Project Here](PersonalityNetwork.ipynb)

## Research Question

To what extent does a correlation network of Big Five personality questionnaire items reflect the established personality dimensions, and what patterns of connectivity emerge among individual items?

## Dataset

The analysis uses the Big Five personality questionnaire dataset from [Open Psychometrics](https://openpsychometrics.org/_rawdata/).

- **Original dataset:** 1,015,342 responses collected between 2016 and 2018
- **Sample:** 100,000 randomly selected responses
- **Questionnaire:** 50 items measuring five personality dimensions
- **Response scale:** 1–5

The five dimensions examined are:

- Extraversion
- Emotional Stability
- Agreeableness
- Conscientiousness
- Openness to Experience

Questionnaire statements and their corresponding personality dimensions are available through the [International Personality Item Pool](https://ipip.ori.org/newBigFive5broadKey.htm).

## Methodology

1. **Data Preparation:** Cleaned the questionnaire responses, handled missing values, and reverse-scored negatively worded items.
2. **Correlation Analysis:** Calculated Pearson correlation coefficients between all 50 questionnaire items.
3. **Network Construction:** Represented each questionnaire item as a node and added edges between items with absolute correlations of at least 0.24.
4. **Community Detection:** Applied the greedy modularity community detection algorithm to identify groups of closely connected items.
5. **Sensitivity Analysis:** Repeated the analysis using different correlation thresholds to examine how changes in network construction affected the identified communities.

## Key Findings
<img width="1796" height="1178" alt="Screenshot 2026-12-04 203448" src="https://github.com/user-attachments/assets/fabecfe0-0384-4d62-814c-550fdd16f042" />

### Correspondence with the Big Five Dimensions

At a correlation threshold of 0.24, the resulting network contained 50 nodes and 224 edges. Community detection identified five distinct communities, each corresponding exactly to one of the established Big Five personality dimensions.

This suggests that the relationships between individual questionnaire items can produce a network structure that reflects the broader personality dimensions.

### Relationships Between Individual Items

Some questionnaire items showed connections across established personality dimensions. For example, the Agreeableness item *"I make people feel at ease"* was more strongly correlated with certain Extraversion items than with any individual Agreeableness item.

This illustrates how relationships between individual items can reveal patterns that may be less apparent when examining only the broader personality dimensions.

### Sensitivity to Correlation Thresholds

Changing the correlation threshold affected the network's structure and the communities identified.

- Lower thresholds resulted in some personality dimensions, particularly Extraversion and Agreeableness, merging into larger communities.
- Higher thresholds produced more isolated nodes and fragmented communities.
- At higher thresholds, Openness to Experience items separated into smaller groups, potentially reflecting different aspects of the dimension.

These results highlight the importance of analytical assumptions when interpreting network structures.

## Limitations and Future Directions

The results depend on the selected correlation threshold and community detection method. The identified communities represent patterns of statistical connectivity rather than independently validated psychological constructs.

Additionally, the analysis relies on self-reported questionnaire responses and a single personality questionnaire. Further work could examine whether the identified patterns remain consistent across different thresholds, independent samples, and alternative network construction methods.

## Tools and Technologies

- Python
- pandas
- NumPy
- NetworkX
- Matplotlib
- Jupyter Notebook


