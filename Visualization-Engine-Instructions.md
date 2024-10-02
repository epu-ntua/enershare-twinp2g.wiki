# Visualization Engine 

## Accessing the Visualization Engine

The **EnerShare Visualization Engine** provides a detailed view to help users analyze data from **TwinP2G**.\
Once simulation has run, users will see the prompt:
**"Your results are ready, visit the EnerShare Visualization Engine to analyze them."**
Clicking this button will redirect them to the Visualization Engine.

## Logging into the Visualization Engine

To start, users need to log into the EnerShare Visualization Engine using their valid credentials and explore the data through its comprehensive interface.
![image](https://github.com/user-attachments/assets/06944f67-6071-4f51-9d32-9885a5356cfc)

## Creating Dashboards
In the main menu, users can view existing dashboards or create new ones to organize and analyze their data effectively.
![image](https://github.com/user-attachments/assets/84278177-8388-4544-8087-6a4b120234d9)

## Adding Datasets for Analysis
Before visualizing data, users must import datasets. Once imported, users can select these datasets to create charts.
### Steps to Add Datasets
In the Datasets tab:
- **Select Dataset**: Choose a dataset to use for chart creation.
- Press **+ DATASET** to add a new dataset.
![image](https://github.com/user-attachments/assets/627414a4-0532-4639-86e3-2b8c28cd4e69)
### Importing from the Database
- Select **DATABASE**: Choose PostgreSQL_Alex
- Select **SCHEMA**: Choose twinp2g_results
- Select **TABLE**: Find the desired dataset by scrolling to locate a table in this format:
    - {use case name}_ {timestamp}_ {statistics or output_series or inputs}

After selecting the dataset, click **'CREATE DATASET AND CREATE CHART'**
![image](https://github.com/user-attachments/assets/ff31b93a-8734-4cde-87d0-8c6214e36877)

## Creating Charts
Once the dataset is imported, users can visualize the data by creating charts.
### Steps to Create a Chart

- **Choose Dataset**: Select the dataset to create a chart.
- **Choose chart type**: Select the type of chart you want to generate.
- **Press 'CREATE NEW CHART'**
![image](https://github.com/user-attachments/assets/94a560e6-45ea-4b7f-860d-6b738d8fecf8)
### Filling in Chart Data
- Fill in the required fields with appropriate values (e.g., X-axis labels, metrics)
- Click **'CREATE CHART'** to generate the visualization.
![image](https://github.com/user-attachments/assets/a560e06c-e2aa-4b05-89ec-4508fbe731d0)
### Saving the Chart
- After generating the chart, press the **SAVE** button.
- Provide a name for the chart.
- Add the chart to the **TwinP2G Dashboard** or create a new dashboard.\
![image](https://github.com/user-attachments/assets/a1adefdf-9c4c-42d0-b858-d58373d9e3d1)
## Managing Dashboards
Once charts are saved, they will automatically appear on the selected dashboard, where users can view, manage, and analyze.
![image](https://github.com/user-attachments/assets/c83cf3dc-dfcb-46fc-81b0-4aa23716f243)