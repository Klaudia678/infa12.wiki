# Project Documentation
Welcome to the project documentation: Morphometric and Topological Analysis of Renal Vascular Tree. This project utilizes micro-CT scan data of corrosion casts to analyze the morphometry and topology of the renal vascular tree segments.

## 1. Functional Requirements
General requirements:
1. The project should enable:
- Loading renal vascular tree micro-CT data in pickle format.
- Calculating key morphometric and topological parameters for each segment of the tree.
- Performing advanced statistical analysis (clustering, PCA, ANOVA).
- Visualizing the results with charts (scatter plot, box plot, heatmap, dendrograms).

2. User interaction:
- Loading data for analysis directly in Jupyter Notebook.

3. Environment:
- The project runs in a Python environment.
- Recommended IDE: DataSpell or PyCharm Community.
- Managing the environment using Anaconda.


***

## 2. Theoretical Problem Description

The renal vascular tree is a branching structure whose morphology and topology are critical to the proper function of the organ. The dataset used in the analysis consists of 30 micro-CT data sets obtained from corrosion casts of kidneys. Each dataset was acquired using micro-CT, which allows for 3D reconstruction of the renal vascular structure at high resolution.

The project focuses on the analysis of parameters such as:

- **Number of branches:** Total number of branches in the vascular network.
- **Average segment length:** The average length of individual blood vessel segments.
- **Total vessel length:** Sum of the lengths of all vessel segments in a sample.
- **Vessel volume (3D):** The volume of blood vessels in 3D space.
- **Vascular network projection area:** The area occupied by the vascular network in a 2D plane.
- **Vessel density:** The vessel volume ratio to the entire sample's volume.
- **Number of bifurcation points:** The number of points where the vessels branch.
- **Tortuosity:** A measure of vessel curvature, allowing assessment of the complexity of blood flow paths.
- **Average vessel thickness:** The average diameter of vessel branches.
- **Symmetry divergence angle:** The angle of symmetry divergence at bifurcation points.


***

## 3. Algorithm Description
The data processing algorithm consists of the following steps:

1. Data Loading
The data in pickle format is loaded into the Python environment for further processing.

- Libraries: _pickle, pandas_
- Code: _data_loader.py_

2. Data Preprocessing
The data is preprocessed to prepare it for analysis. This includes normalization, standardization, handling missing values, and outlier detection. Preprocessing ensures the data is in the right format and scale for subsequent analysis.

- Libraries: _pandas, scikit-learn_
- Code: _data_preprocessing.py_

3. Clustering Analysis
Clustering algorithms such as KMeans, Gaussian Mixture Models (GMM), and Hierarchical Clustering are used to group tree segments based on their morphometric and topological features. This helps in identifying patterns and grouping similar structures.

- Library: _scikit-learn_
- Code: _clustering.py_

4. Dimensionality Reduction
Principal Component Analysis (PCA) is applied to reduce the number of dimensions in the dataset, allowing for easier visualization and interpretation of results. PCA helps in identifying the most important variables that explain the variance in the data.

- Library: _scikit-learn_
- Code: _pca_analysis.py_

5. Statistical Analysis
ANOVA tests are conducted to examine statistical differences between tree segments across different clusters or generations. This helps in determining which features contribute most to the variation in the dataset.

- Library: _scipy_
- Code: _anova_analysis.py_

6. Correlation Analysis
Correlation analysis is used to explore relationships between different morphometric and topological features of the vascular tree. This can provide insights into how different features interact or are associated with each other.

- Library: _pandas, seaborn_
- Code: _correlation_analysis.py_

7. Model Training and Prediction (Optional)
A predictive model such as XGBoost or Linear Regression can be trained on the dataset to predict specific parameters or features of the vascular tree. This could be useful for making clinical predictions based on the morphometric and topological data.

- Libraries: _xgboost, scikit-learn_
- Code: _model_training.py_

8. Visualization
Results from clustering, dimensionality reduction, and statistical tests are visualized using plots such as scatter plots, heatmaps, dendrograms, and box plots. Visualizations help in interpreting the structure and differences within the dataset.

- Libraries: _matplotlib, seaborn_
- Code: _visualization.py_

## 4. Implementation Description
### Key Components:

**Data Loading:**

- The data in pickle format is loaded into a Pandas DataFrame.
- Code: data_loader.py

**Data Preprocessing:**

- Data is standardized, and its quality is checked (missing values, outliers).
- Code: data_preprocessing.py

**Analysis:**

- The analysis involves the use of clustering algorithms, dimensionality reduction (PCA), and variance analysis (ANOVA).
- Code: clustering.py, pca_analysis.py, anova_analysis.py

**Visualization:**

- Results are presented using various plots, including scatter plots, box plots, heatmaps, and dendrograms.
- Code: visualization.py

## 5. Project Setup Instructions

**Step 1: Clone the Repository**
Clone the repository to your local machine:

_git clone https://github.com/[repo]/analiza_nerki.git_

**Step 2: Set Up the Environment**
Run Anaconda and import the environment:

_conda env create -f conda_env.yaml_

**Step 3: Run the Project**
Open the project in your preferred IDE (DataSpell or PyCharm):

- In Jupyter Notebook, open the file example.ipynb and run the cells sequentially to perform a full data analysis.
- Alternatively, you can run the scripts from the terminal:

_python src/main.py_

**Step 4: View the Results**
Visualizations are generated in the form of plots and are displayed directly in the notebook or saved to the output folder.


# 6. Algorithm Flowchart
Below is the flowchart describing the main steps of the algorithm:

graph TD;
    A[Wczytanie danych] --> B[Przygotowanie danych]
    B --> C[Analiza klastrów: K-means, GMM, Hierarchical]
    C --> D[PCA - Redukcja wymiarów]
    D --> E[Analiza statystyczna ANOVA]
    E --> F[Analiza zależności wewnątrz preparatów]
    F --> G[Wizualizacja wyników]
