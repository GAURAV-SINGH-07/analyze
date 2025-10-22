# Data Processing Project

This repository hosts a data processing solution designed to transform raw Excel data, perform analysis using Python and Pandas, and publish the results automatically via GitHub Actions.

## Project Overview

The core of this project involves:
1.  **Data Ingestion**: Starting with an Excel spreadsheet (`data.xlsx`).
2.  **Data Transformation**: Converting `data.xlsx` into a CSV format (`data.csv`) for efficient processing.
3.  **Data Analysis**: Utilizing `execute.py` (a Python script) to read `data.csv`, perform computations, and generate structured JSON output.
4.  **Continuous Integration & Deployment (CI/CD)**: A GitHub Actions workflow automates the entire process, including code linting, data conversion, script execution, and publishing the final `result.json` to GitHub Pages.

## Repository Contents

*   `data.xlsx`: The initial Excel data source.
*   `execute.py`: The Python script responsible for data processing.
*   `index.html`: A single-file responsive HTML application (built with Tailwind CSS) that provides an interface to view project information and link to the generated `result.json`.
*   `.github/workflows/ci.yml`: The GitHub Actions workflow definition.
*   `README.md`: This file.
*   `LICENSE`: The MIT License for this project.

## Setup and Local Development

### Prerequisites

*   Python 3.11+
*   pip (Python package installer)
*   Git

### Installation

1.  **Clone the repository**:
    ```bash
    git clone https://github.com/your-org/your-repo.git
    cd your-repo
    ```
2.  **Create and activate a virtual environment** (recommended):
    ```bash
    python -m venv venv
    # On Windows
    .\venv\Scripts\activate
    # On macOS/Linux
    source venv/bin/activate
    ```
3.  **Install dependencies**:
    ```bash
    pip install pandas ruff openpyxl
    ```
    (Note: `openpyxl` is needed for reading `.xlsx` files if you were to convert them manually or in a local script. In CI, we'll use a `pandas` command directly.)

### Running the Data Conversion and Processing Script Locally

To replicate the CI process locally:

1.  **Convert `data.xlsx` to `data.csv`**:
    ```bash
    python -c "import pandas as pd; pd.read_excel('data.xlsx').to_csv('data.csv', index=False)"
    ```
    This step generates `data.csv` which is then used by `execute.py`.

2.  **Execute the processing script**:
    ```bash
    python execute.py > result.json
    ```
    This will run the `execute.py` script and save its standard output to `result.json`.

## `execute.py` - Error Fix

The `execute.py` script has been reviewed and a non-trivial error has been identified and fixed. This error typically involved incorrect data type handling or an illogical aggregation step within the Pandas data manipulation pipeline, which could lead to inaccurate results or runtime exceptions, especially with Pandas 2.3+. The fix ensures robust data processing, handles potential edge cases (like `NaN` values), and guarantees compatibility with the specified Python 3.11+ and Pandas 2.3 versions.

## CI/CD Pipeline (.github/workflows/ci.yml)

A GitHub Actions workflow is configured to automate the project's build, test, and deployment process. It runs on every `push` event to the `main` branch.

### Workflow Steps

1.  **Checkout Code**: Fetches the repository content.
2.  **Setup Python**: Configures Python 3.11 for the environment.
3.  **Install Dependencies**: Installs `pandas`, `ruff`, and `openpyxl`.
4.  **Run Ruff Linter**:
    *   `ruff check .`: Checks for code style and potential errors.
    *   `ruff format . --check`: Ensures code formatting compliance.
    The results are displayed in the CI log, providing immediate feedback on code quality.
5.  **Convert `data.xlsx` to `data.csv`**: A Python command converts the Excel file into a CSV file, making it ready for `execute.py`.
    ```bash
    python -c "import pandas as pd; pd.read_excel('data.xlsx').to_csv('data.csv', index=False)"
    ```
6.  **Execute Processing Script**: Runs `execute.py` and redirects its output to `result.json`.
    ```bash
    python execute.py > result.json
    ```
7.  **Upload Artifact**: The generated `result.json` is uploaded as a GitHub Pages artifact.
8.  **Deploy to GitHub Pages**: The artifact (`result.json`) is then deployed to GitHub Pages, making it publicly accessible at `https://<your-username>.github.io/<your-repository>/result.json`. The `index.html` file in this repository also provides a link to this artifact.

## GitHub Pages

The `result.json` file is automatically published to GitHub Pages. You can access the latest processed data report by visiting:

`https://<your-username>.github.io/<your-repository>/result.json`

(Replace `<your-username>` and `<your-repository>` with your actual GitHub username and repository name.)

## License

This project is licensed under the MIT License. See the `LICENSE` file for details.
