# Synergy Solutions Inc. Employee Dataset

## Overview

This dataset contains employee information from the fictional company "Synergy Solutions Inc." - a satirical take on modern corporate culture. The dataset includes 200 employee records with metrics on coffee consumption, corporate jargon usage, meeting time, department assignments, and remote work status.

**Purpose:** Educational dataset for teaching data analysis, statistics, and R programming concepts with a humorous twist.

## Dataset Details

- **Observations:** 200
- **Variables:** 7
- **File Formats:** CSV, JSON
- **Missing Data:** None

## Data Dictionary

| Variable Name | Type | Description | Range/Values |
|--------------|------|-------------|--------------|
| `employee_id` | Character | Unique employee identifier | EMP001 - EMP200 |
| `daily_coffee_cups` | Numeric | Average cups of coffee consumed per day | 0.5 - 9.9 |
| `buzzwords_per_email` | Integer | Average number of corporate buzzwords per email (e.g., "synergy", "leverage", "disrupt") | 2 - 25 |
| `meeting_hours_weekly` | Numeric | Average hours spent in meetings per week | 2.5 - 26.9 |
| `department` | Factor | Employee department assignment | See categories below |
| `jargon_fluency` | Factor | Employee title designation level | See categories below |
| `remote_worker` | Binary | Whether employee works remotely | "Yes", "No" |

### Department Categories

- **Synergy Optimization** - Department focused on maximizing synergistic outcomes
- **Disruption Engineering** - Team dedicated to disrupting the disruption
- **Thought Leadership** - Division of strategic thought leaders
- **Strategic Pivoting** - Experts in pivoting strategies strategically
- **Blockchain Everything** - Applying blockchain to absolutely everything

### Jargon Fluency Levels

Employee title designations (in no particular order of seniority):
- **Guru**
- **Ninja**
- **Rockstar**
- **Wizard**
- **Unicorn**

## Summary Statistics

### Continuous Variables

| Variable | Mean | SD | Min | Max |
|----------|------|-----|-----|-----|
| daily_coffee_cups | 4.43 | 1.84 | 0.5 | 9.9 |
| buzzwords_per_email | 13.68 | 7.28 | 2 | 25 |
| meeting_hours_weekly | 15.15 | 5.11 | 2.5 | 26.9 |

### Categorical Variables

**Department Distribution:**
- Thought Leadership: 22%
- Synergy Optimization: 21.5%
- Blockchain Everything: 20%
- Strategic Pivoting: 19%
- Disruption Engineering: 17.5%

**Jargon Fluency Distribution:**
- Ninja: 21.5%
- Rockstar: 21%
- Guru: 20.5%
- Unicorn: 20%
- Wizard: 17%

**Remote Worker Distribution:**
- Yes: 62.5% (125 employees)
- No: 37.5% (75 employees)

## Usage Examples

### Loading in R

**From CSV:**
```r
# Using base R
df <- read.csv("synergy_solutions_employees.csv")

# Using readr (tidyverse)
library(readr)
df <- read_csv("synergy_solutions_employees.csv")
```

**From JSON:**
```r
library(jsonlite)
df <- fromJSON("synergy_solutions_employees.json")
```

### Quick Analysis Examples

```r
# Summary statistics
summary(df)

# Coffee consumption by department
library(dplyr)
df %>% 
  group_by(department) %>%
  summarise(avg_coffee = mean(daily_coffee_cups))

# Correlation between meetings and buzzwords
cor(df$meeting_hours_weekly, df$buzzwords_per_email)

# Remote vs. office worker comparison
library(ggplot2)
ggplot(df, aes(x = remote_worker, y = daily_coffee_cups)) +
  geom_boxplot() +
  labs(title = "Coffee Consumption: Remote vs. Office Workers")
```

## Data Generation

This dataset was randomly generated using a seed value of 42 for reproducibility. The distributions were chosen to create realistic-looking data while maintaining the humorous theme:

- Coffee consumption follows a normal distribution (μ=4.5, σ=2)
- Buzzwords per email follows a uniform distribution (2-25)
- Meeting hours follows a normal distribution (μ=15, σ=5)
- Remote worker status has a 65/35 split favoring remote work
- All categorical variables are uniformly distributed

## License

This dataset is released under the **CC0 1.0 Universal (Public Domain)** license. You are free to use, modify, and distribute this data for any purpose without restriction.

## Citation

If you use this dataset in educational materials or presentations, please cite as:

```
Synergy Solutions Inc. Employee Dataset (2026)
https://github.com/yourusername/synergy-solutions-data
```

## Acknowledgments

No actual employees were caffeinated, subjected to excessive meetings, or forced to use corporate jargon in the creation of this dataset.

---

**Created for:** Teaching R programming and data analysis  
**Last Updated:** January 2026  
**Contact:** [Your contact information]
