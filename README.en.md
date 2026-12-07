<img src="assets/banner.webp" width="100%" alt="match_sync_lite banner"/>

<p align="center"><a href="README.md">Español</a> · <b>English</b></p>

# MatchSync Lite

**MatchSync Lite** is a lightweight solution for data reconciliation in the retail industry, designed to automate the comparison between the daily sales recorded in the point-of-sale system and the bank deposits received.  
Its main goal is to reduce manual work, minimize errors and speed up the reconciliation process in small-scale environments, such as an independent clothing store with several branches.

## 🚀 What does Match Sync Lite do?

- 🔍 Compares two data files (for example, two Excel files with inventory)
- 🧠 Builds composite keys from relevant fields
- 📊 Finds exact and inexact matches
- 🔁 Applies an iterative reconciliation logic
- 📁 Produces reports and separate files with the reconciled and unreconciled data
- 💻 Produces a configuration file with the reconciliation parameters
- 📦 Produces a results file with the data 

## Features

- **Sample Data Generation:**  
  Uses **Faker** to generate simulated sales and bank deposit data.

- **Dynamic Configuration:**  
  The field configuration is defined in an `estructura.xlsx` file, which makes it easy to adjust the reconciliation parameters.

- **Fuzzy Matching:**  
  Uses **RapidFuzz** to perform text comparisons and find matches based on the key field ("referencia").

- **Iterative Reconciliation:**  
  The process runs over several iterations, dynamically adjusting thresholds and weights to improve matching accuracy.

- **Report and Visualization Generation:**  
  Excel reports are generated with key indicators and charts showing the distribution of the matching score.

## Project Structure

The project structure follows the [cookiecutter-data-science](https://github.com/drivendata/cookiecutter-data-science) standard, organized as follows:

my_matchsync_project/ 
├── data/ 
│ ├── raw/ # Original data: estructura.xlsx, tabla1.xlsx, tabla2.xlsx 
│ └── processed/ # (Optional) Processed data 
├── notebooks/ # Notebooks for exploration and validation 
├── reports/ # Generated reports and visualizations 
├── scripts/ # Helper scripts: 
│ ├── genera_estructura.py # Generates the configuration structure file 
│ └── generate_data.py # Generates sales and deposit data with Faker 
├── src/ 
│ ├── data/ 
│ │    └── process_data.py # Processing and reconciliation module 
│ └── visualization/ 
│      └── plot_results.py # (Optional) Module to generate additional visualizations 
├── tests/ # Unit tests 
├── main.py # Entry script to run the whole pipeline 
├── README.md # Project documentation 
└── environment.yml # Working environment definition

## Installation

1. Clone the repository:

   git clone https://github.com/arielgiamportone/match_sync_lite.git
   cd match_sync_lite

2. Create and activate the virtual environment (for example, with venv):

    python -m venv MatchSync_Lite_env

    MatchSync_Lite_env\Scripts\activate

3. Install the dependencies:

    pip install -r requirements.txt


## Usage

From the project root, run the following command to generate the structure and the sample data and to run the reconciliation process:


    python main.py

This command will do the following:

- Generate the estructura.xlsx file in data/raw/.

- Generate the sales (tabla1.xlsx) and deposits (tabla2.xlsx) data in data/raw/ using Faker.

- Run the reconciliation process, generating reports in the reports/ folder.

- (Optional) Generate an additional visualization with the distribution of the matching score.

## Contributing
If you'd like to contribute to the project, please fork the repository, make your changes and submit a pull request.

## License
This project is licensed under the MIT License.

## Contact

🧑‍💻 Author
Engineer Ariel Luján Giamportone
🔗 [LinkedIn](https://www.linkedin.com/in/agiamportone/) · [GitHub](https://github.com/arielgiamportone)

For any questions or suggestions, open an issue in this repository or message me on LinkedIn.
