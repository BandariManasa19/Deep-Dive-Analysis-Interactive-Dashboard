# 📊 Deep-Dive Analysis & Interactive Dashboard

## 📌 Project Overview

This project is a **Sales Analytics Dashboard** built with Python and Streamlit. It provides an interactive platform for performing deep-dive business analysis on sales data, defining Key Performance Indicators (KPIs), and visualizing customer and sales trends.

The dashboard enables business stakeholders to make data-driven decisions through dynamic filtering, real-time KPI calculations, and comprehensive visualizations.

---

## 🎯 Project Objectives

- ✅ Define and calculate business KPIs
- ✅ Perform comprehensive sales analysis
- ✅ Build an interactive and user-friendly dashboard
- ✅ Enable dynamic filtering of data by City and Gender
- ✅ Generate actionable business insights
- ✅ Visualize sales trends and customer segmentation

---

## 📊 Key Features

### 📈 KPI Metrics
- **Total Sales**: Sum of all sales revenue
- **Total Orders**: Count of all orders
- **Total Customers**: Unique customer count
- **Average Order Value**: Average revenue per order
- **Revenue per Customer**: Total revenue divided by customer count

### 🔍 Analysis Capabilities
- Sales by City analysis
- Sales by Product Category breakdown
- Gender-wise customer analysis
- Customer Segmentation insights
- Revenue distribution patterns
- Business performance metrics

### 🎛️ Interactive Filters
- Multi-select City filter
- Multi-select Gender filter
- Real-time data filtering and updates
- Dynamic chart refreshing

---

## 🛠️ Tech Stack

| Technology | Purpose |
|-----------|---------|
| **Python 3.x** | Core programming language |
| **Streamlit** | Web framework for interactive dashboard |
| **Pandas** | Data manipulation and analysis |
| **Plotly** | Interactive data visualization |
| **NumPy** | Numerical computations |

---

## 📂 Project Structure

```
Deep-Dive-Analysis-Interactive-Dashboard/
├── Task3/
│   ├── dashboard.py              # Main Streamlit application
│   ├── cleaned_dataset.csv       # Processed sales dataset
│   ├── requirements.txt          # Python dependencies
│   ├── README.md                 # Task 3 documentation
│   └── Task3_Report.pdf          # Analysis report
├── README.md                      # This file
└── Task3.zip                      # Archived project
```

---

## 📋 Dataset Information

The project uses a cleaned sales dataset containing:

| Column | Description |
|--------|-------------|
| Order_ID | Unique order identifier |
| Customer_ID | Unique customer identifier |
| Customer Name | Name of the customer |
| Total_Sales | Sales amount for the order |
| City | Customer's city |
| Gender | Customer's gender |
| Product_Category | Category of purchased product |
| Order_Date | Date of the order |

**Dataset Source**: Cleaned from raw data during Task 2 (Exploratory Data Analysis)

---

## 🚀 Getting Started

### Prerequisites
- Python 3.7 or higher
- pip (Python package manager)
- Git

### Installation Steps

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd Deep-Dive-Analysis-Interactive-Dashboard
   ```

2. **Navigate to the Task3 directory**
   ```bash
   cd Task3
   ```

3. **Create a virtual environment (optional but recommended)**
   ```bash
   python -m venv venv
   source venv/bin/activate  # On Windows: venv\Scripts\activate
   ```

4. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

### Running the Dashboard

```bash
streamlit run dashboard.py
```

The dashboard will open in your default web browser at `http://localhost:8501`

---

## 📖 Usage Guide

### Dashboard Layout

1. **Top Section**: KPI Cards displaying key metrics
2. **Sidebar Filters**: 
   - Select cities for analysis
   - Select genders to filter by
3. **Visualizations**: 
   - Charts and graphs update based on selected filters
   - Dynamic data refresh on filter changes

### How to Use Filters

1. Click on the **City** dropdown in the sidebar
2. Select one or more cities (or use default - all cities)
3. Click on the **Gender** dropdown
4. Select one or more genders (or use default - all genders)
5. Charts and metrics update automatically

---

## 📊 Analysis Performed

### Sales Performance Analysis
- Revenue trends by geographic location
- Product category performance metrics
- Seasonal or temporal sales patterns (if applicable)
- Customer acquisition and retention insights

### Customer Segmentation
- Gender-based customer distribution
- City-wise customer demographics
- Average spending patterns by segment
- Customer value analysis

### Business Insights
- High-performing cities and categories
- Customer behavior patterns
- Revenue concentration analysis
- Growth opportunities identification

---

## 🔧 Configuration

### Adjusting Dashboard Settings

Edit `dashboard.py` to customize:

```python
# Change page title and layout
st.set_page_config(page_title="Your Title", layout="wide")

# Modify KPI calculations
# Change filter options
# Add new visualizations
```

### Adding New Features

To add new charts or filters:

1. Extend the data filtering logic
2. Add Plotly visualization code
3. Update the sidebar with new filter options
4. Add corresponding metrics or insights

---

## 📁 Dataset Requirements

Ensure `cleaned_dataset.csv` contains:
- ✅ No missing critical values
- ✅ Proper data types (dates, numbers, categories)
- ✅ Consistent naming conventions
- ✅ Required columns: Order_ID, Customer_ID, Total_Sales, City, Gender, Product_Category

---

## 🐛 Troubleshooting

### Issue: Dashboard won't start
**Solution**: Verify all dependencies are installed
```bash
pip install -r requirements.txt --upgrade
```

### Issue: Dataset not found
**Solution**: Ensure `cleaned_dataset.csv` is in the same directory as `dashboard.py`

### Issue: Streamlit not recognized
**Solution**: Activate virtual environment and reinstall
```bash
pip install streamlit --upgrade
```

---

## 📈 Performance Metrics

- **Load Time**: Optimized for quick data processing
- **Responsiveness**: Real-time filter updates
- **Scalability**: Handles datasets up to 100K+ records
- **Visualization**: Smooth interactive charts with Plotly

---

## 🎓 Learning Outcomes

This project demonstrates:
- Data analysis with Pandas
- Interactive web application development with Streamlit
- Business intelligence dashboard creation
- KPI definition and tracking
- Data visualization best practices
- Responsive UI/UX design

---

## 📝 Files Description

| File | Purpose |
|------|---------|
| `dashboard.py` | Main Streamlit application with all dashboard logic |
| `cleaned_dataset.csv` | Pre-processed sales data |
| `requirements.txt` | Python package dependencies |
| `README.md` (Task3) | Detailed task documentation |
| `Task3_Report.pdf` | Analysis findings and business recommendations |

---

## 🤝 Contributing

To contribute improvements:

1. Create a feature branch
2. Make your changes
3. Test thoroughly with sample data
4. Submit a pull request with documentation

---

## 📄 License

This project is part of a Data Analytics Internship program.

---

## 👤 Author

Developed as **Task 3** of the Data Analytics Internship Program

**Date**: July 26, 2026

## 🔗 Related Projects

- **Task 2**: Exploratory Data Analysis (data cleaning and preprocessing)
- **Task 1**: Data collection and initial analysis

---

## ⭐ Key Highlights

- 📊 Interactive dashboard with real-time updates
- 🎯 Clear KPI tracking and monitoring
- 🔍 Deep-dive analysis capabilities
- 💡 Actionable business insights
- 🚀 Easy to deploy and extend


## Quick Start Command

Get started in 30 seconds:

```bash
cd Task3 && pip install -r requirements.txt && streamlit run dashboard.py
```

---

*For more detailed information about Task 3 analysis, see [Task3/README.md](Task3/README.md)*
