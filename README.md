# 🧹📈 Data Cleaning and Plotting with Pandas & Matplotlib

A beginner-friendly project that demonstrates how to **clean raw CSV data using Pandas** and **visualize it using Matplotlib**. The repository includes a cleaned Netflix dataset along with Jupyter notebooks for data cleaning, line graphs, and bar charts.

![Python](https://img.shields.io/badge/Python-3.8%2B-blue)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Cleaning-150458)
![Matplotlib](https://img.shields.io/badge/Matplotlib-Visualization-11557c)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626)

---

## 📌 Table of Contents

- [About the Work](#-about-the-project)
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

## 📖 About the Work

Real-world data is rarely clean. This project walks through a basic data pre-processing and visualization workflow:

1. **Load** raw CSV files into Pandas DataFrames
2. **Clean** the data (handle missing values, duplicates, data types, etc.)
3. **Export** the cleaned data to CSV and Excel
4. **Plot** the data using Matplotlib (line graphs and bar charts)

## 📂 Repository Structure

## Repository structure

```
Data-Cleaning-And-Plotting/
├── NetflixClean.ipynb               # Netflix cleaning
├── Plotting_BarCharts.ipynb         # FIFA bar charts
├── Plotting_basic_LineGraphs.ipynb  # Gas price line graphs
├── netflix1.csv                     # Raw Netflix data
├── Cleaned_Data_CSV_Netflix.csv     # Cleaned Netflix data (CSV)
├── Cleaned_Data_Excel.xlsx          # Cleaned Netflix data (Excel)
├── Sample_Record1.csv               # Sample data
├── Sample_Record_idxF.csv           # Sample data
├── Speed_Index.csv                  # Sample data
├── LineGraph1.png                   # Exported plot
├── LineGraph2.png                   # Exported plot

```

## What's inside

| File | What it is |
|------|------------|
| `NetflixClean.ipynb` | Cleans the raw Netflix dataset (missing values, duplicates, data types, etc.) |
| `Plotting_basic_LineGraphs.ipynb` | Line graph examples using the sample datasets |
| `Plotting_BarCharts.ipynb` | Bar chart examples |
| `netflix1.csv` | Raw Netflix dataset (input) |
| `Cleaned_Data_CSV_Netflix.csv` | Cleaned dataset, saved as CSV (output) |
| `Cleaned_Data_Excel.xlsx` | Cleaned dataset, saved as Excel (output) |
| `Sample_Record1.csv`, `Sample_Record_idxF.csv`, `Speed_Index.csv` | Small sample datasets used for plotting practice |
| `LineGraph1.png`, `LineGraph2.png` | Exported line graphs |
| `Untitled.ipynb`, `Untitled1.ipynb` | Scratch notebooks for experiments |

<!-- Add or remove rows if your notebooks differ from this. -->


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

### Typical plotting operations used with Matplotlib

- Importing the library with `import matplotlib.pyplot as plt`
- Creating line graphs with `plt.plot()` and bar charts with `plt.bar()` / `plt.barh()`
- Setting the figure size and resolution with `plt.figure(figsize=(...), dpi=...)`
- Adding titles and axis labels with `plt.title()`, `plt.xlabel()`, `plt.ylabel()`
- Styling lines and bars (`color`, `linestyle`, `marker`, `linewidth`, `alpha`)
- Plotting multiple series on one graph and labelling them with `label=` and `plt.legend()`
- Customising ticks with `plt.xticks()` / `plt.yticks()` (e.g. `rotation=45`)
- Setting axis limits with `plt.xlim()` / `plt.ylim()`
- Adding a background grid with `plt.grid()`
- Choosing a built-in look with `plt.style.use()`
- Fixing overlapping labels with `plt.tight_layout()`
- Saving plots with `plt.savefig()` and displaying them with `plt.show()`

| Project | Plot type | Key Matplotlib functions |
|---------|-----------|--------------------------|
| Gas Prices | Line graph | `plt.plot()`, `plt.legend()`, `plt.savefig()` |
| FIFA | Bar chart | `plt.bar()`, `plt.xticks()`, `plt.tight_layout()` |
| Netflix | Plots from cleaned data | `plt.hist()`, `plt.bar()`, `plt.title()` |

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

## Sample output

![Line Graph 1](LineGraph1.png)
![Line Graph 2](LineGraph2.png)

## What I learned

- How to inspect and clean messy data with Pandas
- Why consistent data types and handling of missing values matter
- How to turn cleaned data into clear charts

## 🔮 Future Improvements

- Rename the `Untitled` notebooks to meaningful names
- Add more chart types (pie, histogram, scatter)
- Add Seaborn / Plotly for richer visuals
- Add a `requirements.txt` file
- Perform deeper exploratory data analysis (EDA) on the Netflix, FIFA and Gas Prices dataset




## 👩‍💻 Author

**Adrija**
- GitHub: [@adrija-2709](https://github.com/adrija-2709)

---

