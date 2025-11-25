Texas Water Board (TWDB) County Data ETL Script
This script provides a robust and standardized Extract, Transform, Load (ETL) pipeline for combining individual county-level groundwater well measurement data downloaded from the Texas Water Development Board (TWDB).

The primary goal is to merge all historical measurement data for all wells and aquifers across multiple counties into a single, clean, standardized CSV file for analysis and visualization.

Key Features & Methodology
1. 📁 Local File Consolidation
Input Source: The script is designed to process multiple CSV files stored locally in a single directory (~/Desktop/water levels/).

Dynamic Discovery: It uses the glob library to automatically detect and list all files ending with .csv in the specified directory, ensuring all available county data is included.

Assumption: It assumes that the individual CSV files are named after the County ID they contain (e.g., BEEF.csv contains data for BEEF County).

2. ✨ Data Cleaning and Standardization (ETL)
The script uses Pandas to perform necessary cleaning steps, ensuring data integrity before concatenation:

Junk Row Removal: Files downloaded from the TWDB often contain metadata or header junk in the first few lines. The script uses skiprows=3 to bypass these non-data rows.

Header Correction: It uses header=None and an explicit names=FILE_COLUMN_NAMES list to apply a consistent, internal set of column names, mitigating issues caused by irregular headers in the source files.

Schema Standardization: It employs a STANDARD_RENAMING_MAP to translate the actual column names from the file into a clean, standardized schema (e.g., LatitudeDD becomes Latitude), crucial for consistent data merging.

County Tagging: Critically, it extracts the County Name from the filename (e.g., BEEF) and adds it as a new, consistent column (County) to every row in the respective DataFrame.

Column Filtering: The script strictly filters the final output to only contain the columns defined in COLUMNS_TO_KEEP, dropping temporary or superfluous columns (like the original county column if present) to ensure a clean final dataset.

3. 🛡️ Robust Error Handling
The processing logic is wrapped in a try...except block to prevent a single corrupted or malformed file from crashing the entire batch process.

It specifically catches common issues like ParserError (for corrupted file structure) and KeyError (for unexpected or missing columns), logging the error and skipping the problematic file while continuing to process the rest.

4. 🔗 Final Output
All individual, cleaned DataFrames are concatenated into a single master DataFrame (final_df).

The consolidated data is saved locally to a single CSV file (~/Desktop/Combined_Water_Levels.csv), ready for external analysis, visualization, or import into a database.
