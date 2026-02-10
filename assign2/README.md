# DA5401: Assignment 2
**Dimensionality Reduction, Visualization, and Classification Performance_**

<hr></hr>

### Name: Harshit Shukla
### Roll No: DA25S003


### Documentation of the code:
This notebook completes **Assignment 2** using the Mushroom dataset (edible vs poisonous). The notebook is divided into the following sections:

1. **Data Loading and Preprocessing**: 
    * Load the Mushroom dataset, 
    * Handle missing values, `?`, 
    * Drop `single category` column, 
    * Encode categorical features using one-hot encoding.
    * Standardization of Data
2. **Dimensionality Reduction**: 
    * Apply PCA and analyse (scree plot, explained variance, selecting components).
3. **Visualization**:
    * Create scatter plots to visualize the results of PCA, coloring points based on their class labels (edible vs poisonous).
    * Pair plot visulization for more than 2 components to observe separability lackness. 
4. **Classification & Performance evaluation**: 
    * Train using Logistic Regression classifier and PCA transformed model.
5. **Comparison & Analysis**: 
    * Comparision of classification performance before and after PCA transformation.
    * Key Insights on trade-off on Dimensionality Reduction vs Information Loss and feature decorrelation.

<hr></hr>

### Folder Structure
📂 Assignment-2-harshit-8118
- 📄 mushrooms.csv - // _datset_
- 📓 da25s003_mushrooms_A2.ipynb - // _code file_
- 🖼️ model_comparision_summary.csv - // _comparison summary file_

📂 Plots
- 🖼️ top_2_components.png   - // _First 2 PCs scatter plot_
- 🖼️ top_5_components.png     - // _Pairplot of projected data on top 5 PCs_
- 🖼️ unique_categories_per_feature.png  - // _category distribution count plot_
- 🖼️ explained_variance_scree_plot.png  - // _Scree plot (variance explained by PCs)_
- 🖼️ scree_and_cumulative_variance_plots.png - // _Scree plot (individual and cumulative explained variance )_
