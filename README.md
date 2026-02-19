# Disaster Affected Region Tracker

## Project Overview

The Disaster Affected Region Tracker is an end-to-end ETL (Extract, Transform, Load) pipeline that integrates multi-source disaster datasets, performs comprehensive data cleaning using business rules, and generates analytical dashboards to identify high-risk regions and support disaster management planning.

## Problem Statement

Natural disasters cause significant human and economic losses globally. This project addresses the critical need for:
- **Data Integration**: Combining disparate disaster datasets from multiple sources
- **Data Quality**: Handling missing values, duplicates, and inconsistent data formats
- **Analytical Insights**: Identifying patterns, trends, and high-risk regions
- **Decision Support**: Providing actionable intelligence for disaster management

## Objective

To build an ETL pipeline that:
1. Extracts disaster data from multiple CSV sources
2. Transforms and cleans data using business rules
3. Loads processed data into a MySQL database
4. Generates analytical dashboards for disaster impact assessment
5. Identifies high-risk regions requiring priority intervention

## Data Sources

The project utilizes three primary datasets:

### 1. disaster_events.csv
- **Structure**: 1,050 records, 5 columns
- **Columns**:
  - `event_id`: Unique identifier for disaster events
  - `disaster_type`: Type of disaster (Cyclone, Flood, Earthquake, Drought, Landslide)
  - `region`: Affected Indian state/region
  - `event_date`: Date of disaster occurrence
  - `severity`: Impact severity level (Low, Medium, High)

### 2. impact_assessment.csv
- **Structure**: 1,060 records, 4 columns
- **Columns**:
  - `impact_id`: Unique impact assessment identifier
  - `event_id`: Foreign key linking to disaster events
  - `affected_people`: Number of people affected
  - `economic_loss_musd`: Economic loss in million USD

### 3. regions.csv
- **Structure**: 1,040 records, 4 columns
- **Columns**:
  - `region_id`: Unique region identifier
  - `region`: State/region name
  - `population`: Population count
  - `area_sq_km`: Geographical area in square kilometers

## ETL Pipeline Architecture

### 1. Extraction Phase
- Loads raw CSV files into Pandas DataFrames
- Performs initial data inspection and validation
- Identifies data quality issues and missing values

### 2. Transformation Phase
#### Data Cleaning Operations:
- **Duplicate Removal**: Eliminates duplicate records across all datasets
- **Missing Value Handling**:
  - `disaster_type`: Filled with "Unknown" category
  - `affected_people`: Filled with 0 (no people affected)
  - `economic_loss_musd`: Filled with 0 (no economic loss)
  - `population`: Filled with median population value
- **Data Type Conversion**:
  - `event_date`: Converted to datetime format
  - Numeric fields standardized

#### Feature Engineering:
- **Temporal Features**:
  - `year`: Extracted from event_date
  - `month`: Month name extracted from event_date
- **Data Integration**:
  - Merges events, impact, and regional data
  - Creates comprehensive master dataset

### 3. Loading Phase
- **Database Connection**: Uses SQLAlchemy with PyMySQL
- **Target Database**: MySQL database named `disaster_tracker`
- **Table Structure**: Cleaned data loaded into `disaster_clean` table
- **Data Validation**: Ensures data integrity and referential integrity

## Analytical Capabilities

The project includes comprehensive analytical dashboards:

### 1. Region-wise Impact Analysis
- Identifies top 5 regions by affected population
- Visualizes regional disaster impact distribution
- Supports prioritization of disaster response resources

### 2. Disaster Frequency Analysis
- Analyzes distribution of disaster types
- Identifies most common disaster categories
- Supports disaster preparedness planning

### 3. Temporal Trend Analysis
- Examines monthly disaster occurrence patterns
- Identifies seasonal disaster trends
- Supports predictive modeling

### 4. Impact Correlation Analysis
- Scatter plot analysis of economic loss vs affected population
- Identifies relationships between human and economic impact
- Supports resource allocation decisions

## Technical Implementation

### Dependencies
```python
# Core Libraries
pandas >= 1.5.3
numpy >= 1.24.3
matplotlib >= 3.7.1

# Database Connectivity
pymysql >= 1.1.2
sqlalchemy >= 1.4.39

# Additional Dependencies
python-dateutil >= 2.8.1
pytz >= 2020.1
```

### Database Configuration
```python
# MySQL Connection String
engine = create_engine("mysql+pymysql://root:password@127.0.0.1:3306/disaster_tracker")
```

### Key Functions
1. **Data Loading**: `pd.read_csv()` for CSV extraction
2. **Data Cleaning**: `fillna()`, `drop_duplicates()`, `to_datetime()`
3. **Feature Engineering**: `dt.year`, `dt.month_name()`
4. **Database Operations**: `to_sql()` for data loading
5. **Analytical Queries**: SQL queries with Pandas integration

## Business Rules Applied

1. **Missing Data Handling**:
   - Categorical missing values replaced with "Unknown"
   - Numeric missing values replaced with 0 or median values
   - Temporal data validated and converted

2. **Data Quality Standards**:
   - Remove duplicate records to ensure data uniqueness
   - Standardize data formats across all sources
   - Maintain referential integrity between datasets

3. **Analytical Consistency**:
   - All analysis performed on database-stored clean data
   - SQL-first approach for scalable analytics
   - Consistent visualization standards

## Usage Instructions

### 1. Environment Setup
```bash
# Install required dependencies
pip install pandas numpy matplotlib pymysql sqlalchemy

# Set up MySQL database
CREATE DATABASE disaster_tracker;
```

### 2. Data Preparation
- Place CSV files in `data/` directory
- Ensure proper file naming convention
- Verify data integrity before processing

### 3. Pipeline Execution
- Run the Jupyter notebook `Distaster_ETL_Project.ipynb`
- Monitor data processing steps
- Verify database loading completion

### 4. Analytical Access
- Connect to MySQL database for SQL queries
- Use provided analytical dashboards
- Customize visualizations as needed

## Project Structure
```
Disaster_Etl_Project/
├── data/
│   ├── disaster_events.csv      # Raw disaster event data
│   ├── impact_assessment.csv    # Impact assessment data
│   └── regions.csv              # Regional demographic data
├── Distaster_ETL_Project.ipynb  # Main ETL pipeline notebook
├── README.md                    # Project documentation
└── .ipynb_checkpoints/
    └── Distaster_ETL_Project-checkpoint.ipynb
```

## Key Findings & Insights

### Data Quality Issues Identified:
- **Missing Values**: Significant missing data in disaster_type (17.6%), event_date (4.6%)
- **Population Data**: 49.7% missing values in regions dataset
- **Economic Impact**: 51.8% missing economic loss data

### Analytical Insights:
1. **Regional Hotspots**: Certain regions show consistently high disaster impact
2. **Disaster Patterns**: Seasonal trends in disaster occurrences
3. **Impact Correlation**: Strong correlation between human and economic impact
4. **Risk Assessment**: Identified high-risk regions for targeted intervention

## Scalability & Extensibility

### Future Enhancements:
1. **Real-time Data Integration**: API-based data ingestion
2. **Advanced Analytics**: Machine learning for predictive modeling
3. **Geospatial Visualization**: Interactive maps for regional analysis
4. **Automated Reporting**: Scheduled report generation
5. **Multi-source Integration**: Additional data source incorporation

### Performance Considerations:
- **Database Optimization**: Indexing for large datasets
- **Memory Management**: Chunk processing for big data
- **Parallel Processing**: Multi-threaded data transformation

## Contributing Guidelines

1. Follow consistent coding standards
2. Maintain comprehensive documentation
3. Test data quality and transformation logic
4. Validate analytical results
5. Ensure database compatibility

## License & Attribution

This project is developed for educational and research purposes. Data sources should be properly attributed based on their original licensing terms.

## Support & Contact

For technical support or project inquiries, please refer to the project documentation or contact the development team.

---

**Note**: This project demonstrates end-to-end ETL pipeline implementation with focus on data quality, analytical insights, and disaster management applications.