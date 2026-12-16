# Netflix Dataset Cleaning & Initial Exploration

A Jupyter Notebook workflow cleaning and preparing a Netflix catalog dataset (**7,787 rows** across **8 cleaned columns**) using `pandas`, `numpy`, `matplotlib`, and `seaborn`.

## Overview of Cleaning Steps

* **Column Selection:** Dropped `type`, `description`, `director`, `duration`, and `date_added`, retaining `show_id`, `title`, `cast`, `country`, `release_year`, `rating`, and `genres`.
* **Deduplication:** Checked for and removed duplicate rows (`df.drop_duplicates(inplace=True)`), keeping all 7,787 records.
* **Missing Value Imputation:**
  * `rating` (7 missing): Filled with the dataset mode.
  * `country` (507 missing): Filled with `'Unknown'`.
  * `cast` (718 missing): Filled with `'No_cast'`.
* **Country Consolidation:** Grouped countries appearing fewer than 50 times into `'others'` (with the United States at 2,555 and `'others'` at 1,424 among the top categories).
* **Feature Engineering:** Extracted the primary genre before the first comma in `genres` into a new `main_genre` column (led by *Dramas*, *Comedies*, and *Documentaries*).
* **Visualizations:** Generated count plots (`dark_background` style) for content `rating` and cleaned `country` distributions (both vertical and horizontal bar charts).

## Tech Stack

* **Python** (`pandas`, `numpy`)
* **Visualization** (`matplotlib`, `seaborn`)
* **Environment** Jupyter Notebook
