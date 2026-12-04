# Online Retail Data Analysis

## About the Project

This project is part of my Data Visualisation and Communication assessment. I used the Online Retail dataset to explore the sales information of an online retailer and understand some of the main patterns in its transactions.

My aim was to find out which products generate the most revenue, how sales change over time, which countries contribute most to the business, and what the customer purchasing behaviour looks like.

I also created an interactive dashboard so the data can be explored using different filters instead of looking only at static charts.

## Dataset

The project uses the Online Retail dataset. It includes information such as:

- Invoice number
- Product code and description
- Quantity
- Unit price
- Invoice date
- Customer ID
- Country

The dataset covers transactions from December 2010 to December 2011.

The dataset is kept in the `data` folder and is not included in the Moodle notebook submission. If you clone this repository, make sure the dataset is available in the expected location before running the notebook.

## What I Did

The work is organised into three main parts:

### 1. Data Understanding and Cleaning

I started by checking the dataset structure and data quality. I looked for missing values, duplicate records, cancelled transactions, negative quantities and unusual values. I then prepared the data for the analysis and created a total sales value variable.

### 2. Exploratory Data Analysis

After preparing the data, I explored sales from different perspectives, including:

- Sales trends over time
- Products with the highest revenue
- Product quantities and revenue
- Sales distribution
- Revenue by country
- Customer purchasing behaviour

I used different chart types depending on the question I wanted each visualisation to answer.

### 3. Interactive Dashboard

I also built an interactive dashboard to make it easier to explore the sales data. It includes key performance indicators, charts and filters such as the date period, country and minimum order value.

The dashboard is intended to help a user explore the results and compare different parts of the business.

## Tools and Libraries

The project was developed using:

- **Python** – programming language
- **Jupyter Notebook** – development environment
- **Pandas** – data cleaning and analysis
- **NumPy** – numerical operations
- **Matplotlib and Seaborn** – static data visualisations
- **Plotly** – interactive charts
- **ipywidgets** – interactive dashboard controls

## Repository Structure

```text
online-retail-data-analysis/
│
├── data/
│   └── Online Retail dataset (not included in the repository)
│
├── notebooks/
│   └── Jupyter Notebook
│
├── .gitignore
├── Assessment Cover Page Visualisation.docx
└── README.md
```

## How to Run the Notebook

1. Clone or download this repository.
2. Place the Online Retail dataset inside the `data` folder.
3. Open the notebook from the `notebooks` folder using Jupyter Notebook or JupyterLab.
4. Install the libraries listed in the Tools and Libraries section if they are not already installed.
5. Run the notebook cells in order.

Please check the dataset file path in the first data-loading section of the notebook. If your local folder or dataset filename is different, update the path before running the notebook.

## Limitations

The analysis is based on the information available in the dataset. Some transactions do not contain customer information, and the dataset covers a limited period. The results should be understood within these limitations. Also, the analysis focuses on sales revenue; it does not calculate profit because product costs are not provided in the dataset.

---

**Author:** Fernanda Faria  
**Module:** Data Visualisation and Communication  
**Assessment:** CA2
