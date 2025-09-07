# Hybrid Cars Unsupervised Learning Project

## Project Context

This data science project analyzes and segments Colombian departments based on their level of adoption of electric and hybrid vehicles to guide strategic decisions for sustainable mobility initiatives.

**Dataset**: [Official dataset of electric and hybrid vehicles in Colombia](https://www.datos.gov.co/Transporte/Parque-Automotor-El-ctrico-e-H-brido/iqhx-gims/about_data)

**Purpose**: Segment Colombian departments by adoption level to optimize charging infrastructure deployment and support sustainable mobility strategies.

## General Objective

Develop a segmentation model to group Colombian departments according to their adoption of electric and hybrid vehicles, enabling data-driven prioritization of charging infrastructure and strategic sustainable mobility initiatives.

## Specific Objectives

- **Data Quality**: Clean and preprocess the official dataset to ensure data quality and consistency
- **Pattern Discovery**: Identify clusters of departments with similar adoption behaviors and characteristics
- **Infrastructure Planning**: Provide actionable recommendations for optimal charging infrastructure placement
- **Model Development**: Train and evaluate unsupervised learning models (K-Means, Gaussian Mixture Models) for department segmentation

## Modeling & Training

### Clustering Approach
- **Cluster Range**: Tested k values from 2 to 7 clusters
- **Evaluation Methods**: 
  - Elbow Method for optimal k selection
  - Silhouette Score for cluster quality assessment
- **Performance Metrics**: 
  - Inertia (within-cluster sum of squares)
  - Silhouette coefficient for cluster separation

### Final Model Selection
**Selected Model**: K-Means with 4 clusters
- **Rationale**: Best balance between model performance and interpretability
- **Optimization**: Enhanced by RDT preprocessing for improved data consistency

## Technologies & Libraries

### Core Environment
- **Python**: 3.12

### Data Processing & Analysis
- **pandas**: Data manipulation and analysis
- **numpy**: Numerical computing
- **re**: Regular expressions for text processing

### Visualization
- **matplotlib**: Static plotting
- **seaborn**: Statistical data visualization
- **plotly**: Interactive visualizations

### Machine Learning
- **scikit-learn**: 
  - KMeans, GaussianMixture (clustering algorithms)
  - silhouette_score (evaluation metrics)
  - StandardScaler, OneHotEncoder (preprocessing)
  - Pipeline, ColumnTransformer (workflow management)
- **scipy**: Scientific computing utilities
- **RDT (Synthetic Data Transformers)**: Advanced preprocessing, scaling, and normalization for tabular data

## Results

### Key Findings
- **4 distinct clusters** identified representing different adoption levels across Colombian departments
- **K-Means selected** as the primary model due to superior interpretability and performance
- **RDT preprocessing** significantly improved data consistency and overall model performance
- Clear segmentation patterns emerged, enabling targeted infrastructure recommendations

### Model Performance
- Optimal cluster number determined through comprehensive evaluation
- High silhouette scores indicating well-separated clusters
- Actionable insights for sustainable mobility strategy implementation

### Key Conclusions of the Analysis

The segmentation model identified four clusters with different patterns in the adoption of electric and hybrid vehicles in Colombia:

#### **Cluster 3: Consolidated Market Leaders**
- **Departments**: Bogotá, Antioquia, Valle del Cauca, Cundinamarca, Risaralda, and Norte de Santander
- **Characteristics**: Greatest diversity of brands (Toyota, Mazda, Mercedes-Benz, Audi, BMW, Volvo) and medium-high engine sizes (1798, 1984, 1991, 1995, 1998)
- **Market Status**: Consolidated and rapidly growing market

#### **Cluster 0: Emerging Market Potential**
- **Departments**: Cesar, San Andrés, and Amazonas
- **Characteristics**: Incipient adoption with predominance of mass brands (KIA, Suzuki) and low engine sizes (1242)
- **Market Status**: Massive potential market in early stages

#### **Cluster 1: Mixed Utility Market**
- **Departments**: Amazonas, San Andrés, Córdoba, and Tolima
- **Characteristics**: Medium and high engine sizes (2487–2999) with brands such as Ford, Mercedes, and Toyota
- **Market Status**: Mixed market of utility and aspiration

#### **Cluster 2: Niche Specialized Market**
- **Departments**: Arauca
- **Characteristics**: Predominance of Volvo brand and high displacement (4764)
- **Market Status**: Small and highly concentrated market

#### **Strategic Insights**
- **Urban Concentration**: Only Cluster 3 contains the main urban centers (Bogotá and Antioquia), confirming that adoption is highly concentrated in the country's large urban and economic centers
- **Geographic Logic**: The segmentation shows that adoption follows a geographical and socioeconomic pattern, with demand concentrated in major cities
- **Market Opportunity**: Peripheral regions show incipient but significant potential for sustainable mobility expansion

## How to Run the Project

### Prerequisites
```bash
# Ensure Python 3.12 is installed
python --version
```

### Environment Setup
1. **Clone or download** the project to your local machine
2. **Navigate** to the project directory:
   ```bash
   cd "HYBRID CARS UNSUPERVISED"
   ```

3. **Install required dependencies**:
   ```bash
   pip install pandas numpy matplotlib seaborn plotly scikit-learn scipy rdt
   ```

### Execution
1. **Launch Jupyter Notebook**:
   ```bash
   jupyter notebook
   ```

2. **Open the main notebook**:
   - Navigate to `K-Means Hybrid Cars.ipynb`
   - Run all cells sequentially for complete analysis

3. **Expected Output**:
   - Data preprocessing and cleaning results
   - Cluster analysis visualizations
   - Model evaluation metrics
   - Department segmentation results and recommendations

### Project Structure
```
HYBRID CARS UNSUPERVISED/
├── README.md
└── K-Means Hybrid Cars.ipynb
```

---

**Note**: This project contributes to Colombia's sustainable mobility goals by providing data-driven insights for electric and hybrid vehicle infrastructure planning.