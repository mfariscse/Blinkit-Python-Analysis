# Blinkit Sales Data Analysis

This repository contains an end-to-end sales data analysis for Blinkit retail outlets. The goal is to derive actionable insights into product, category, and outlet performance, guiding business decisions through thorough exploratory data analysis (EDA), data wrangling, and rich visualizations.

## Table of Contents
- [Project Description](#project-description)
- [Dataset](#dataset)
- [Analysis Process](#analysis-process)
- [Key Findings](#key-findings)
- [Installation](#installation)
- [Usage](#usage)
- [Contributing](#contributing)
- [License](#license)

## Project Description

The project aims to investigate Blinkit's product sales data to uncover patterns and business opportunities. It addresses questions like which items and outlet types perform best, how factors like item fat content and outlet size affect sales, and what operational improvements can be implemented based on EDA[web:2].

## Dataset

- **File:** `blinkit_data.csv`
- **Features:** Includes item identifiers, product details, outlet types, sales figures, location and establishment data.
- **Size:** Over 800K characters.
- **Format:** CSV, clean and ready for data analysis.

## Analysis Process

- Data cleaning (handling missing values & standardization)
- Exploratory data analysis and statistics
- Visualization with bar charts, correlation plots, and more
- Identification of key sales drivers by category, location, and outlet type

**Primary Notebook:**  
- `Analysis.ipynb` — contains all code, outputs, and visualizations for reproducibility.

## Key Findings

- Top sales categories: Fruits & Vegetables, Snack Foods, Household Items.
- Regular-fat items dominate sales over low-fat alternatives.
- Tier-3 outlets outperform other locations in total sales.
- Medium-sized stores offer optimal sales-to-cost ratio.
- Older outlets tend to achieve higher sales due to established customer bases.

All insights visualized and summarized in:  
- `Blinkit-Analysis.pptx` (presentation slides)

## Installation

1. Clone this repository
2. Install Python dependencies using pip:
3. Open `Analysis.ipynb` using Jupyter Notebook or VS Code

## Usage

Update the `blinkit_data.csv` if new data is available.  
Run all notebook cells sequentially for EDA and report generation.

## Contributing

Pull requests and feedback are welcome for improvements, additional datasets, or advanced analytics (e.g., predictive modeling).

## License

Distributed under the MIT License. See `LICENSE` for more information.
