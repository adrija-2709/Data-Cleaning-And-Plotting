# 🧹📈 Data Cleaning and Plotting with Pandas & Matplotlib

A beginner-friendly project that demonstrates how to **clean raw CSV data using Pandas** and **visualize it using Matplotlib**. The repository includes a cleaned Netflix dataset along with Jupyter notebooks for data cleaning, line graphs, and bar charts.

![Python](https://img.shields.io/badge/Python-3.8%2B-blue)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Cleaning-150458)
![Matplotlib](https://img.shields.io/badge/Matplotlib-Visualization-11557c)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626)

---

## 📌 Table of Contents

- [About the Project](#-about-the-project)
- [Repository Structure](#-repository-structure)
- [Datasets](#-datasets)
- [Getting Started](#-getting-started)
- [Notebooks Overview](#-notebooks-overview)
- [Sample Visualizations](#-sample-visualizations)
- [Technologies Used](#-technologies-used)
- [Future Improvements](#-future-improvements)
- [Contributing](#-contributing)
- [Author](#-author)

---

## 📖 About the Project

Real-world data is rarely clean. This project walks through a basic data pre-processing and visualization workflow:

1. **Load** raw CSV files into Pandas DataFrames
2. **Clean** the data (handle missing values, duplicates, data types, etc.)
3. **Export** the cleaned data to CSV and Excel
4. **Plot** the data using Matplotlib (line graphs and bar charts)

## 📂 Repository Structure

```
Data-Cleaning-And-Plotting/
│
├── NetflixClean.ipynb               # Cleans the Netflix dataset using Pandas
├── Plotting_basic_LineGraphs.ipynb  # Basic line graph plotting with Matplotlib
├── Plotting_BarCharts.ipynb         # Bar chart plotting with Matplotlib
├── Untitled.ipynb                   # Practice / experimental notebook
├── Untitled1.ipynb                  # Practice / experimental notebook
│
├── netflix1.csv                     # Raw Netflix dataset
├── Cleaned_Data_CSV_Netflix.csv     # Cleaned Netflix dataset (CSV)
├── Cleaned_Data_Excel.xlsx          # Cleaned dataset (Excel format)
├── Sample_Record1.csv               # Sample dataset
├── Sample_Record_idxF.csv           # Sample dataset (with custom index)
├── Speed_Index.csv                  # Dataset used for plotting
│
├── LineGraph1.png                   # Output: line graph
└── LineGraph2.png                   # Output: line graph
```

## 📊 Datasets

| File | Description |
|------|-------------|
| `netflix1.csv` | Raw Netflix titles dataset used for the cleaning exercise |
| `Cleaned_Data_CSV_Netflix.csv` | Cleaned version of the Netflix dataset |
| `Cleaned_Data_Excel.xlsx` | Cleaned data exported to Excel |
| `Sample_Record1.csv` | Sample records used for practice |
| `Sample_Record_idxF.csv` | Sample records with a custom index |
| `Speed_Index.csv` | Data used for plotting graphs |

## 🚀 Getting Started

### Prerequisites

- Python 3.8 or higher
- pip

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/adrija-2709/Data-Cleaning-And-Plotting.git
   cd Data-Cleaning-And-Plotting
   ```

2. **(Optional) Create a virtual environment**
   ```bash
   python -m venv venv
   source venv/bin/activate        # On Windows: venv\Scripts\activate
   ```

3. **Install the dependencies**
   ```bash
   pip install pandas matplotlib openpyxl jupyter
   ```
   > `openpyxl` is needed to read/write the `.xlsx` file.

4. **Launch Jupyter Notebook**
   ```bash
   jupyter notebook
   ```
   Then open any `.ipynb` file and run the cells in order.

## 📓 Notebooks Overview

| Notebook | What it does |
|----------|--------------|
| **NetflixClean.ipynb** | Loads `netflix1.csv`, cleans it with Pandas, and saves the cleaned output as CSV and Excel |
| **Plotting_basic_LineGraphs.ipynb** | Creates basic line graphs using Matplotlib |
| **Plotting_BarCharts.ipynb** | Creates bar charts using Matplotlib |
| **Untitled.ipynb / Untitled1.ipynb** | Practice notebooks for experimenting with Pandas and Matplotlib |

### Typical cleaning operations used with Pandas

- Inspecting data with `head()`, `info()`, `describe()`
- Checking and handling missing values (`isnull()`, `dropna()`, `fillna()`)
- Removing duplicate rows (`drop_duplicates()`)
- Fixing data types (`astype()`, `pd.to_datetime()`)
- Exporting results with `to_csv()` and `to_excel()`

## 🖼️ Sample Visualizations

### Line Graph 1
![Line Graph 1](LineGraph1.png)

### Line Graph 2
![Line Graph 2](LineGraph2.png)

## 🛠️ Technologies Used

- **Python**
- **Pandas** – data cleaning and manipulation
- **Matplotlib** – data visualization
- **Jupyter Notebook** – interactive development
- **OpenPyXL** – Excel file support

## 🔮 Future Improvements

- Rename the `Untitled` notebooks to meaningful names
- Add more chart types (pie, histogram, scatter)
- Add Seaborn / Plotly for richer visuals
- Add a `requirements.txt` file
- Perform deeper exploratory data analysis (EDA) on the Netflix dataset

## 🤝 Contributing

Contributions, issues, and feature requests are welcome!

1. Fork the repository
2. Create a branch (`git checkout -b feature/your-feature`)
3. Commit your changes (`git commit -m "Add your feature"`)
4. Push to the branch (`git push origin feature/your-feature`)
5. Open a Pull Request

## 👩‍💻 Author

**Adrija**
- GitHub: [@adrija-2709](https://github.com/adrija-2709)

---

⭐ If you found this helpful, consider giving the repo a star!
