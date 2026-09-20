# Components

The app consists of 3 integral services: GitHub, Streamlit, and Google Sites
## 1. GitHub Repository

* **Function:** Provides source code/data.
* **Contents:**
  * **Python Files (`.py`):** Define the app logic, algorithms, and interface layouts.
  * **Data Files:** Source datasets from Trackman/TruMedia.

## 2. Streamlit (App Engine & UI)

* **Function:** Fetches the code and data directly from the GitHub repository to execute the script(s) and dynamically build the web interface.

## 3. Google Sites (Final Portal/Site)

* **Function:** Hosts the end-user website, embedding the live Streamlit UI into site pages for interaction.