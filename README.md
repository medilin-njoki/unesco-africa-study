# Global Education Statistics: Focus on Africa

**Data Engineering & Visualization Project**

## Description

This project provides a comprehensive analysis of global education statistics, with a deep focus on the African continent. It utilizes international datasets—primarily from UNESCO Institute for Statistics—encompassing over 1.2 million data points from more than 250 countries, covering around 30 years of educational indicators.

## Technical Implementation

**Data Sources:**
- UNESCO Institute for Statistics (UIS) SDG 4 dataset (February 2025 release)
- Over 1.2 million data points covering 250+ countries
- 30+ years of educational indicators (1970-2024)
- Additional country-continent mapping data

**Technology Stack:**
- **Python**: Data processing and analysis
- **Pandas**: Data manipulation and cleaning
- **Matplotlib/Seaborn**: Statistical visualizations
- **DuckDB**: High-performance data querying
- **Colorcet**: Advanced color palettes for visualizations
- **Tableau**: Interactive dashboard creation
- **Jupyter Notebook**: Analysis workflow documentation

**Key Data Processing:**
- Filtered 2,647 education indicators to focus on 13 key metrics
- Extracted and categorized demographic dimensions (age, gender, location, wealth quintiles)
- Regional classification of African countries (North, West, East, Central, South)
- Time series analysis spanning 2000-2023
- Gender Parity Index calculations and trend analysis

**Project Structure:**
```
final_project/
├── source/                    # Raw UNESCO data files
├── education_DE.ipynb        # Main analysis notebook
├── AfricaFinal.twb          # Tableau workbook
├── requirements.txt         # Python dependencies
└── README.md               # Project documentation
```

## Content Breakdown

- **Data Overview:** Introduction to sources, dataset size, geographic, and temporal coverage.
- **Data Wrangling:** Steps taken for cleaning, merging, and validating the data to focus on relevant education indicators and regional breakdowns.
- **Primary Attainment Rates:** Analysis of Africa's primary education completion rates in comparison to global averages, highlighting historical improvement but ongoing lagging behind other continents.
- **Gender Parity Index:** Explanation of the index, how it's calculated, and its implications for gender equality in education.
- **Gender and Attainment Trends:** Insight into regions where female primary attainment exceeds male and regions with significant attainment growth (e.g., Northern Africa's leap from 48% to 78% between 2000 and 2020).
- **Dashboard Deep Dive:** Reference to an interactive Tableau dashboard for in-depth data exploration.
- **Conclusions:** Key findings about doubling in attainment since 1970, persistent regional disparities, links between education funding and success, and ongoing gender and wealth gaps.
- **Recommendations:** Actionable policy recommendations for governments and organizations—increasing funding, prioritizing lagging regions, investing in rural networks, and bolstering data systems for ongoing monitoring and adaptation.

## Key Findings

- Primary completion rates doubled from ~35% (1970) to ~70% (2020)
- Northern Africa showed dramatic improvement: 48% to 78% (2000-2020)
- Gender parity achieved in several regions, with females exceeding males in some areas
- Persistent rural-urban and wealth-based disparities identified

## Target Audience

This analysis is particularly suited for policymakers, educators, researchers, and NGOs interested in international education development with a focus on evidence-based interventions and policy adaptation for Africa.

## Links

[Interactive Presentation](https://www.canva.com/design/DAGzDqbbPtw/gMZ8e44TXZvWGirKRM1eDw/view?utm_content=DAGzDqbbPtw&utm_campaign=designshare&utm_medium=link2&utm_source=uniquelinks&utlId=h1ff41fdb48)