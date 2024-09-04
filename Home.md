# Home Page: Project Documentation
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

- Number of branches: Total number of branches in the vascular network.
- Average segment length: The average length of individual blood vessel segments.
- Total vessel length: Sum of the lengths of all vessel segments in a sample.
- Vessel volume (3D): The volume of blood vessels in 3D space.
- Vascular network projection area: The area occupied by the vascular network in a 2D plane.
- Vessel density: The vessel volume ratio to the entire sample's volume.
- Number of bifurcation points: The number of points where the vessels branch.
- Tortuosity: A measure of vessel curvature, allowing assessment of the complexity of blood flow paths.
- Average vessel thickness: The average diameter of vessel branches.
- Symmetry divergence angle: The angle of symmetry divergence at bifurcation points.


***

## 3. Algorithm Description

The data processing algorithm consists of the following steps:

1. Data loading: The data in pickle format is loaded into the Python environment.

- Libraries: pickle, pandas
- Code: data_loader.py

2. Data preprocessing: The data is preprocessed, including normalization and standardization.

- Libraries: pandas, scikit-learn
- Code: data_preprocessing.py

3. Clustering analysis: Clustering algorithms such as KMeans, GMM, and Hierarchical Clustering are used to group tree segments.

- Library: scikit-learn
- Code: clustering.py

4 .Dimensionality reduction: PCA is applied to reduce the number of dimensions and visualize the results.

- Library: scikit-learn
- Code: pca_analysis.py

5. Statistical analysis: ANOVA tests are conducted to examine differences between tree segments.

- Library: scipy
- Code: anova_analysis.py

## 4. Implementation Description
### Key Components:

Data Loading:

- The data in pickle format is loaded into a Pandas DataFrame.
- Code: data_loader.py

Data Preprocessing:

- Data is standardized, and its quality is checked (missing values, outliers).
- Code: data_preprocessing.py

Analysis:

- The analysis involves the use of clustering algorithms, dimensionality reduction (PCA), and variance analysis (ANOVA).
- Code: clustering.py, pca_analysis.py, anova_analysis.py

Visualization:

- Results are presented using various plots, including scatter plots, box plots, heatmaps, and dendrograms.
- Code: visualization.py

## 5. Project Setup Instructions

Step 1: Clone the Repository
Clone the repository to your local machine:

_git clone https://github.com/[repo]/analiza_nerki.git_

Step 2: Set Up the Environment
Run Anaconda and import the environment:

conda env create -f conda_env.yaml

Step 3: Run the Project
Open the project in your preferred IDE (DataSpell or PyCharm):

- In Jupyter Notebook, open the file example.ipynb and run the cells sequentially to perform a full data analysis.
- Alternatively, you can run the scripts from the terminal:

python src/main.py

Step 4: View the Results
Visualizations are generated in the form of plots and are displayed directly in the notebook or saved to the output folder.