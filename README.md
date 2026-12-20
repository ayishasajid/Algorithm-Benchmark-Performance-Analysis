# Algorithm Benchmark Performance Analysis

## 1. Project Overview

This project analyzes a public algorithm benchmark dataset to compare the performance of different algorithms across multiple categories.

The analysis focuses on execution time, feasibility rates, algorithm categories, and computational efficiency.

The primary objective is to identify performance differences between algorithms, highlight important patterns, and provide recommendations that may help researchers improve algorithm efficiency.

## 2. Dataset Description

**Dataset:** public_algorithms_benchmark_dataset.csv

- **Total records:** 84
- **Total columns:** 18
- **Data types:** Numerical and categorical

### Important Columns

| Column | Description |
|---|---|
| algorithm_name | Name of the algorithm being evaluated |
| algorithm_category | Category to which the algorithm belongs |
| puzzle_family | Type or family of puzzles used for evaluation |
| mean_runtime_ms | Average execution time in milliseconds |
| mean_instructions | Average number of instructions required |
| feasibility_rate_pct | Percentage of evaluated problems for which a feasible solution was produced |

The dataset contains additional measurements related to computational efficiency, hardware configurations, and algorithm performance.

## 3. Tools and Technologies

The following tools were used:

- **Python:** For data analysis and processing.
- **Pandas:** For dataset inspection, sorting, grouping, aggregation, and pivot-table analysis.
- **Matplotlib:** For visualizing algorithm performance and category distributions.

## 4. Data Inspection and Quality

The dataset was inspected to identify potential data-quality issues before analysis.

### Inspection Results

- **Records:** 84
- **Columns:** 18
- **Missing values:** 0
- **Exact duplicate records:** 0
- **Data types:** Strings, integers, and floating-point numbers

### Data Quality Assessment

The initial inspection did not identify missing values or duplicate records.

Because no major issues were found in these checks, the dataset did not require extensive cleaning before analysis.

However, further validation would be necessary to confirm consistency across all benchmark measurements and hardware environments.

## 5. Exploratory Data Analysis

### Q1. Which algorithm recorded the lowest average runtime?

**Finding:**

Public Kernel Frontier (Top Voted Live SA), belonging to the Community Reference category, recorded a reported average runtime of 0.00 milliseconds.

**Interpretation:**

This was the lowest reported average runtime in the analysis. However, a reported value of zero should be investigated before concluding that execution was instantaneous.

### Q2. Which algorithm recorded the highest average runtime?

**Finding:**

Standard LNS (Destroy-Repair), belonging to the Metaheuristic category, recorded the highest reported average runtime of 149.862 milliseconds.

**Interpretation:**

This algorithm required more execution time than the other recorded entries. However, longer runtime alone does not establish that an algorithm performs worse overall.

### Q3. Which algorithm categories appeared most frequently?

**Finding:**

Constructive and Metaheuristic were the most frequently represented algorithm categories, with 20 records each.

**Interpretation:**

These categories were more heavily represented in the dataset than the other algorithm categories.

### Q4. What did the feasibility-rate analysis reveal?

**Finding:**

The analysis indicated that the evaluated algorithms reported feasibility rates of 100%.

**Interpretation:**

A high feasibility rate indicates that an algorithm successfully met the benchmark's feasibility requirements. However, feasibility alone is insufficient to determine overall efficiency.

Additional measurements, such as execution time and instruction count, should also be evaluated.

### Q5. What additional insight was discovered?

**Finding:**

The analysis identified differences in the representation of puzzle families.

The `all` puzzle family appeared 44 times, while the other puzzle-family categories appeared less frequently.

**Interpretation:**

This indicates that the benchmark dataset is not evenly distributed across puzzle families.

Such differences should be considered when interpreting results and comparing algorithm performance.

## 6. Data Visualizations

### Chart 1: Algorithm Category Distribution

**Purpose:**

A bar chart was created to compare the number of records belonging to each algorithm category.

**Key Findings:**

- Constructive and Metaheuristic were the most frequently represented categories.
- Both categories contained 20 records.
- Community Reference was among the less frequently represented categories.

**Visualization Decision:**

A bar chart was selected because it allows viewers to compare categorical frequencies easily.

The figure size was increased to improve the readability of the category labels.

### Chart 2: Average Runtime by Algorithm Category

**Purpose:**

This visualization compares average execution times across algorithm categories.

**Key Findings:**

Metaheuristic and Tree/Beam Search showed relatively high average runtimes compared with several other algorithm categories.

Number-Theoretic and Bidirectional/Overshoot categories showed comparatively lower average runtimes.

**Interpretation:**

The differences suggest that algorithm categories have varying computational requirements.

Higher average runtime indicates longer execution time under the recorded benchmark conditions. However, runtime should be considered alongside feasibility, instruction count, and other relevant performance measures.

## 7. Pivot Table Analysis

### Average Runtime by Algorithm Category and Algorithm Name

A pivot table was created to compare average execution times for individual algorithms within their respective categories.

**Purpose:**

The pivot table organizes algorithm performance measurements into a format that makes comparisons easier.

It allows researchers to examine algorithm-level runtime differences while retaining information about algorithm categories.

### Key Observation

Some category-algorithm combinations contained empty cells.

### Explanation of Missing Combinations

These empty cells do not necessarily indicate missing values in the original dataset.

They occur when an algorithm has no recorded observations within a particular category.

Therefore, those combinations cannot have a calculated average runtime.

## 8. Key Findings

### Finding 1: Runtime Performance Varies Across Algorithms

The reported average runtimes ranged from 0.00 milliseconds for Public Kernel Frontier (Top Voted Live SA) to 149.862 milliseconds for Standard LNS (Destroy-Repair).

This demonstrates substantial differences in recorded execution times.

### Finding 2: Constructive and Metaheuristic Categories Are Highly Represented

Constructive and Metaheuristic were the most common algorithm categories, with 20 records each.

This shows that both categories have substantial representation within the benchmark dataset.

### Finding 3: Feasibility Alone Does Not Determine Efficiency

The feasibility-rate analysis indicated that algorithms achieved a reported feasibility rate of 100%.

Despite this, runtime performance varied across the dataset.

This highlights the importance of evaluating additional performance measurements when comparing algorithms.

## 9. Recommendations

### Recommendation 1: Investigate High-Runtime Algorithm Categories

**Observation:**

Metaheuristic algorithms showed relatively high average execution times.

**Recommendation:**

The research team should investigate the factors contributing to these longer runtimes.

**Reason:**

Understanding the causes of longer execution times could help researchers identify opportunities for optimization and improved computational efficiency.

### Recommendation 2: Evaluate Multiple Performance Measures

**Observation:**

Many algorithms achieved a feasibility rate of 100%, while their execution times differed.

**Recommendation:**

The research team should compare algorithms using additional measurements, including execution time, instruction count, and computational resource requirements.

**Reason:**

A 100% feasibility rate does not automatically mean an algorithm is the most efficient.

Considering multiple performance measures would support more informed comparisons.

## 10. Project Limitations

This analysis primarily examined runtime performance, algorithm categories, feasibility rates, and selected benchmark measurements.

Differences in hardware environments, puzzle characteristics, and computational requirements may influence the recorded results.

Therefore, the findings should not be used to declare one algorithm universally superior without further controlled comparisons.

## 11. Project Conclusion

This project examined the performance of different algorithms using a public benchmark dataset containing 84 records.

The analysis identified differences in execution time, algorithm-category representation, and feasibility rates.

Visualizations and pivot tables were used to present these findings in a more understandable format.

The results demonstrate why multiple performance measures should be considered when evaluating algorithms.

The project provides a foundation for further research into algorithm efficiency and optimization.

## 12. Future Improvements

Potential improvements include:

- Investigating the relationship between runtime and instruction count.
- Comparing performance across different hardware profiles.
- Creating additional visualizations for computational efficiency.
- Exploring performance differences between puzzle families.
- Investigating algorithms with unusually low or high recorded runtimes.
- Performing more detailed statistical analysis.

## 13. Author

**Ayisha Sajid**

BS Physics Student | Aspiring Data Analyst

Interested in data analysis, scientific computing, and astrophysics.

Currently building practical projects involving Python, Pandas, Matplotlib, and real-world datasets.

