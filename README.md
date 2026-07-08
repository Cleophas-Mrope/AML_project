# \# 🛡️ Anti-Money Laundering (AML) Data Analytics Project

# 

# \## 📌 Project Overview

# 

# This project demonstrates an end-to-end Anti-Money Laundering (AML) data analytics workflow, from raw data cleaning using Python to interactive business intelligence dashboards in Power BI. The objective is to transform raw financial transaction and account data into meaningful insights that can assist financial institutions in monitoring suspicious activities, understanding customer and bank distributions, and improving data quality.

# 

# The project showcases skills in:

# 

# \- Data Cleaning with Python (Pandas)

# \- Data Transformation and Feature Engineering

# \- Exploratory Data Analysis (EDA)

# \- Data Modeling

# \- Power BI Dashboard Development

# \- Business Intelligence Reporting

# \- Version Control using Git and GitHub

# 

# \---

# 

# \# 🎯 Project Objectives

# 

# The main objectives of this project are:

# 

# \- Clean and preprocess raw AML datasets.

# \- Improve data quality through feature engineering.

# \- Prepare datasets for Business Intelligence reporting.

# \- Build an interactive Power BI dashboard.

# \- Demonstrate an end-to-end analytics workflow suitable for AML investigations.

# 

# \---

# 

# \# 📂 Project Structure

# 

# ```

# AML\_project/

# │

# ├── data/

# │   ├── README.md

# │

# ├── notebooks/

# │   ├── data\_cleaning.ipynb

# │

# ├── powerbi/

# │   ├── AML\_Dashboard.pbix

# │

# ├── screenshots/

# │

# ├── README.md

# ├── requirements.txt

# ├── .gitignore

# └── LICENSE

# ```

# 

# \---

# 

# \# 📊 Dataset Description

# 

# The project uses two datasets:

# 

# \## 1. Accounts Dataset

# 

# Contains customer account information including:

# 

# | Column | Description |

# |----------|-------------|

# | Bank Name | Name of the bank |

# | Bank ID | Unique bank identifier |

# | Account Number | Customer account number |

# | Entity ID | Unique entity identifier |

# | Entity Name | Customer or organization name |

# 

# \---

# 

# \## 2. Transactions Dataset

# 

# Contains financial transaction records including:

# 

# \- Transaction ID

# \- Timestamp

# \- Sender Account

# \- Receiver Account

# \- Transaction Amount

# \- Currency

# \- Payment Format

# \- Is Laundering (Removed during dashboard preparation)

# \- Other transaction-related information

# 

# \---

# 

# \# ⚙️ Data Cleaning Process

# 

# The datasets were cleaned using Python and Pandas.

# 

# Cleaning steps included:

# 

# \- Removing duplicate records

# \- Handling missing values

# \- Standardizing text formatting

# \- Removing unnecessary columns

# \- Cleaning bank names

# \- Correcting data types

# \- Removing trailing bank identification numbers

# \- Creating analytical features

# \- Exporting cleaned datasets to CSV

# 

# \---

# 

# \# 🔧 Feature Engineering

# 

# Additional columns were created to improve reporting and analysis.

# 

# Examples include:

# 

# \- Entity Type

# \- Country

# \- Bank Category

# \- Account Length

# \- Account Prefix

# \- Account Suffix

# \- Duplicate Account Flag

# \- Duplicate Entity Flag

# \- Duplicate Bank Flag

# 

# These engineered features improve filtering, grouping, and dashboard interactivity.

# 

# \---

# 

# \# 🛠️ Technologies Used

# 

# | Tool | Purpose |

# |--------|---------|

# | Python | Data Cleaning |

# | Pandas | Data Manipulation |

# | NumPy | Numerical Operations |

# | Jupyter Notebook | Development Environment |

# | Power BI | Dashboard Development |

# | Git | Version Control |

# | GitHub | Project Hosting |

# 

# \---

# 

# \# 📈 Power BI Dashboard

# 

# The dashboard consists of several analytical pages.

# 

# \## Executive Dashboard

# 

# Displays:

# 

# \- Total Accounts

# \- Total Banks

# \- Total Entities

# \- Countries

# \- Duplicate Accounts

# \- Duplicate Entities

# 

# \---

# 

# \## Bank Analysis

# 

# Visualizations include:

# 

# \- Accounts by Bank

# \- Accounts by Country

# \- Commercial vs National Banks

# \- Top Banks

# \- Bank Distribution

# 

# \---

# 

# \## Entity Analysis

# 

# Displays:

# 

# \- Entity Types

# \- Entity Distribution

# \- Corporation vs Partnership

# \- Entity Counts

# \- Duplicate Entities

# 

# \---

# 

# \## Data Quality Dashboard

# 

# Shows:

# 

# \- Missing Values

# \- Duplicate Records

# \- Duplicate Accounts

# \- Duplicate Banks

# \- Duplicate Entities

# 

# \---

# 

# \# 📊 Example Visualizations

# 

# The Power BI dashboard includes:

# 

# \- KPI Cards

# \- Clustered Column Charts

# \- Stacked Bar Charts

# \- Pie Charts

# \- Donut Charts

# \- Treemaps

# \- Maps (Country Analysis)

# \- Matrix Tables

# \- Slicers

# \- Drill-through Reports

# 

# \---

# 

# \# 📂 Data Preparation Workflow

# 

# ```

# Raw CSV Files

# &#x20;      │

# &#x20;      ▼

# Python Cleaning

# &#x20;      │

# &#x20;      ▼

# Feature Engineering

# &#x20;      │

# &#x20;      ▼

# Export Clean CSV Files

# &#x20;      │

# &#x20;      ▼

# Power BI Data Model

# &#x20;      │

# &#x20;      ▼

# Interactive Dashboard

# ```

# 

# \---

# 

# \# 🚀 How to Run the Project

# 

# \## 1 Clone the repository

# 

# ```bash

# git clone https://github.com/YourUsername/AML\_project.git

# ```

# 

# \---

# 

# \## 2 Navigate into the project

# 

# ```bash

# cd AML\_project

# ```

# 

# \---

# 

# \## 3 Install dependencies

# 

# ```bash

# pip install -r requirements.txt

# ```

# 

# \---

# 

# \## 4 Download the dataset

# 

# The original datasets are not included in this repository due to GitHub's file size limitations.

# 

# After downloading the datasets, place them inside:

# 

# ```

# data/

# ```

# 

# \---

# 

# \## 5 Run the notebook

# 

# Launch Jupyter Notebook:

# 

# ```bash

# jupyter notebook

# ```

# 

# Open:

# 

# ```

# notebooks/data\_cleaning.ipynb

# ```

# 

# \---

# 

# \## 6 Open the Power BI Dashboard

# 

# Open:

# 

# ```

# powerbi/AML\_Dashboard.pbix

# ```

# 

# Refresh the data source if necessary.

# 

# \---

# 

# \# 📁 Data Availability

# 

# The original datasets exceed GitHub's file size limits and therefore are \*\*not included\*\* in this repository.

# 

# To use this project:

# 

# 1\. Download the datasets from the original source.

# 2\. Copy the CSV files into the `data/` folder.

# 3\. Run the Python notebook to generate the cleaned datasets.

# 4\. Refresh the Power BI report.

# 

# \---

# 

# \# 📚 Skills Demonstrated

# 

# This project demonstrates proficiency in:

# 

# \- Data Cleaning

# \- Data Wrangling

# \- Feature Engineering

# \- Data Validation

# \- Business Intelligence

# \- Dashboard Design

# \- Data Modeling

# \- Git \& GitHub

# \- Python Programming

# \- Power BI Development

# \- Financial Data Analysis

# 

# \---

# 

# \# 🎯 Future Improvements

# 

# Potential enhancements include:

# 

# \- SQL database integration

# \- Microsoft Fabric implementation

# \- Azure Data Factory pipelines

# \- Automated ETL workflow

# \- Machine Learning for AML prediction

# \- Network graph analysis of suspicious transactions

# \- Real-time transaction monitoring

# \- Interactive investigation reports

# 

# \---

# 

# \# 👤 Author

# 

# \*\*Cleophas Charles Mrope\*\*

# 

# Business Analytics \& Data Science Student

# 

# Interested in:

# 

# \- Data Analytics

# \- Business Intelligence

# \- Data Engineering

# \- Microsoft Fabric

# \- Financial Analytics

# \- Anti-Money Laundering (AML)

# 

# GitHub: https://github.com/Cleophas-Mrope

# 

# LinkedIn: \*(Add your LinkedIn profile URL here)\*

# 

# \---

# 

# \# 📄 License

# 

# This project is licensed under the MIT License.

# 

# \---

# 

# \# ⭐ Acknowledgements

# 

# Special thanks to:

# 

# \- Microsoft Power BI

# \- Python Software Foundation

# \- Pandas Development Team

# \- Open-source data analytics community

# 

# \---

# 

# > \*\*Disclaimer:\*\* This project is intended for educational and portfolio purposes only. The datasets used are publicly available or intended solely for academic use. Any sensitive information has been handled in accordance with applicable data privacy and ethical guidelines.

