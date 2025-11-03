# California Housing Analysis & Search Portal

**[→ View Project Page](https://www.google.com/search?q=https://ericfidalgo.github.io/portfolio/projects/CaliforniaHousingSearch)**

## Project Description

This project is a full-stack data application that analyzes California housing data and presents it through a dynamic, searchable web interface.

The project is divided into two main components:

1.  **Data Analysis & Feature Engineering (Python):** The initial raw dataset (`housing.csv`) is cleaned, analyzed, and enriched using Python and Jupyter Notebooks. This process involves handling missing values, removing outliers, and engineering new predictive features like `rooms_per_house`, `pop_per_house`, and `bedrooms_per_room`. Most importantly, it performs geospatial analysis to assign each property to a specific California region (e.g., "Bay Area", "Southern California"), exporting the final enriched data to `housing_regions.csv`.
2.  **Database & Web Application (PHP/MySQL):** The enriched `housing_regions.csv` file is imported into a MySQL database. A PHP-based web application provides a user-friendly interface to query this database. Users can filter housing data by region, proximity to the ocean, and price range. The application dynamically populates search filters from the database and displays the results in a clean, sortable table.

## Technologies Used

  * **Language:** Python, PHP, SQL
  * **Core Libraries:** Pandas, NumPy, Matplotlib, Scikit-learn
  * **Database:** MySQL
  * **Web Stack:** XAMPP (Apache, PHP, MySQL)
  * **Tools:** Jupyter Notebook, VS Code, Git

## How to Run

Follow these steps to get the project running locally. The process is in two parts: first, preparing the data with Python, and second, setting up the web application and database.

### Part 1: Data Preparation (Python)

1.  **Prerequisites**

      * Python 3.x
      * Jupyter Notebook (or VS Code with the Python/Jupyter extensions)
      * The Python packages listed in `requirements.txt`.

2.  **Installation**

      * Navigate to the `training_model` directory.
      * Install the required Python packages:
        ```bash
        pip install -r requirements.txt
        ```

3.  **Execution**

      * You can run the notebook in two main ways:

      * **Option A: Jupyter Notebook (in browser)**

          * Start the Jupyter Notebook server from the `training_model` (or `database/export_files`) directory:
            ```bash
            jupyter notebook
            ```
          * In your browser, open and run all cells in the **`housing_regions_output.ipynb`** notebook.

      * **Option B: VS Code**

          * Ensure you have the **Python** and **Jupyter** extensions installed in VS Code.
          * Open the `housing_regions_output.ipynb` file directly in VS Code.
          * Click the **"Run All"** button (often a "\>\>" icon) at the top of the notebook editor.

      * Either option will execute the data cleaning and feature engineering pipeline and generate the final **`housing_regions.csv`** file, which is required for the next part.

### Part 2: Database & Web Application (PHP)

1.  **Prerequisites**

      * A local web server stack like **XAMPP** or **WAMP**. These instructions assume XAMPP.

2.  **Database Setup**

      * Start the **Apache** and **MySQL** services from the XAMPP control panel.
      * Navigate to phpMyAdmin in your browser (usually `http://localhost/phpmyadmin`).
      * Create a new database by running the `tables.sql` script in the SQL tab. This will create the `housing_db` and the `housing_regions` table.
      * Select the `housing_regions` table and click the **"Import"** tab.
      * Upload the `housing_regions.csv` file generated in Part 1. Ensure the format is set to "CSV" and click "Go".

3.  **Application Setup**

      * Move the `database/xaamp` folder contents (specifically `housing_search.php` and any `.png` files) into your XAMPP web root directory.
      * The default web root is typically `C:/xampp/htdocs/`.
      * You can place the files in a subfolder, (e.g., `C:/xampp/htdocs/housing/`).

4.  **Execution**

      * Open your web browser and navigate to the application's URL.
      * If you placed it in the root `htdocs` folder: `http://localhost/housing_search.php`
      * If you placed it in a subfolder named `housing`: `http://localhost/housing/housing_search.php`

## Project Output

The final output is a searchable web page. Users can select a region and ocean proximity from dropdowns (which are dynamically populated from the database) and set a price range. The matching results are displayed in a table and can be sorted by price.
