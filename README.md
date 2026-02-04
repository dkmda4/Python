# 🐍 Python Data Analysis Foundations

Python Data Analysis Portfolio



## 📌 Project Overview

This project showcases foundational Python and Pandas skills used for real-world data analysis tasks.
The focus is on understanding dataset structure, extracting relevant information, creating new features, and transforming data into more useful analytical formats.

The work is based on practical training exercises and reflects the typical workflow of a junior data analyst or data technician working with tabular data.

Rather than building complex models, the emphasis is on data handling, logic, and manipulation — the core building blocks of all analytical work.



## 🗂 Data Source

The primary dataset used is a student performance dataset, containing:

	•	Student ID
	•	Name
	•	Class
	•	Mark
	•	Gender

This dataset is used to simulate common business-style analysis tasks such as filtering records, creating pass/fail indicators, and restructuring tables.



## 🧩 Tools Used

	•	Python
	•	Pandas
	•	Jupyter Notebook
	•	GitHub (version control and documentation)



## 🔍 Key Analytical Questions

This project explores questions such as:

	•	How do we load and inspect new datasets efficiently?
	•	How can we extract specific columns or rows?
	•	How do we filter data based on conditions?
	•	How can we create new features from existing data?
	•	How do we clean and restructure datasets for analysis?



## 📊 Analysis Walkthrough

### 1️⃣ Basic Python Logic (Control Flow)

This section demonstrates fundamental Python logic using loops and conditions.

Example task:

	•	Loop through numbers 1–100 and print different outputs based on conditions.

<img width="325" height="681" alt="Screenshot 2026-02-04 at 15 25 24" src="https://github.com/user-attachments/assets/0faaf56f-012c-41a3-b514-e900261e3368" />

  
This shows:

	•	While loops
	•	Modulo operations
	•	Conditional logic (if, elif, else)

This builds the logical foundation needed for later analytical work.

### 2️⃣ Loading and Inspecting Data

The dataset is loaded using Pandas:

	•	Reading a CSV file into a DataFrame
	•	Inspecting the structure using .head()
	•	Understanding column names and data types

<img width="428" height="40" alt="Screenshot 2026-02-04 at 15 26 43" src="https://github.com/user-attachments/assets/48e27500-3da4-4554-a293-c5efc721d987"/> <br/>

<img width="376" height="198" alt="Screenshot 2026-02-04 at 15 27 12" src="https://github.com/user-attachments/assets/59c0d0c6-eb97-4675-a725-97b41ee4f9ec"/> <br/>

<img width="326" height="277" alt="Screenshot 2026-02-04 at 15 27 24" src="https://github.com/user-attachments/assets/2cc9ab7c-4a15-4136-a036-13e614455af8"/> <br/>

This step mirrors how analysts first explore unfamiliar datasets.



### 3️⃣ Indexing and Column Selection

This section focuses on extracting specific parts of the dataset.

Examples include:

	•	Selecting a single column (student_data['name'])
	•	Selecting multiple columns (student_data[['name', 'mark']])

<img width="440" height="446" alt="Screenshot 2026-02-04 at 16 00 36" src="https://github.com/user-attachments/assets/4ff1cc6c-ed76-490f-93f0-f595b204ac64" /> <br/>

<img width="372" height="544" alt="Screenshot 2026-02-04 at 15 30 33" src="https://github.com/user-attachments/assets/4bb0cbbb-e98c-46f5-949a-7037b6302fe5" /> <br/>

This demonstrates indexing and slicing, which are essential for targeted analysis.



### 4️⃣ Conditional Filtering (Slicing Rows)

Here the dataset is filtered based on conditions.

Example:

	•	Selecting only students in a specific class (class == 'Four')

  <img width="375" height="265" alt="Screenshot 2026-02-04 at 15 30 39" src="https://github.com/user-attachments/assets/cf36e820-4cc2-4ee7-b7e8-9a6c96b835d5" />


This demonstrates:

	•	Boolean indexing
	•	Row-level filtering
	•	Subsetting datasets for focused analysis

This is one of the most common tasks in real data roles.



### 5️⃣ Feature Engineering (Creating New Columns)

A new column is created to classify students:

	•	Passed = mark >= 60

<img width="448" height="406" alt="Screenshot 2026-02-04 at 15 31 00" src="https://github.com/user-attachments/assets/70dd047f-c220-4dc5-b9b7-7c909d3a6f5a" />


This introduces:

	•	Boolean logic
	•	Feature engineering
	•	Creating derived variables

This mirrors how analysts create business logic inside datasets.



### 6️⃣ Data Transformation

The dataset is then modified structurally:

	•	Renaming columns
	•	Dropping unnecessary columns

<img width="438" height="447" alt="Screenshot 2026-02-04 at 15 31 14" src="https://github.com/user-attachments/assets/8d73f789-e406-4361-9b77-817504f7f5b4" /> <br/>

<img width="428" height="402" alt="Screenshot 2026-02-04 at 15 31 37" src="https://github.com/user-attachments/assets/e7f86f43-fe5d-4cca-8c69-cdb34f53abc4" /> <br/>

This shows:

	•	Cleaning workflows
	•	Restructuring datasets
	•	Preparing data for reporting or modelling



## 🧠 Skills Demonstrated
	•	Python programming fundamentals
	•	Pandas data manipulation
	•	Indexing and slicing
	•	Conditional filtering
	•	Feature engineering
	•	Data cleaning and transformation
	•	Analytical thinking and workflow design



## 🧠 Key Takeaways
	•	Most real-world data work is about understanding and reshaping data, not advanced algorithms.
	•	Being able to filter, transform, and engineer features is more valuable than complex models at junior level.
	•	Pandas provides powerful tools for quickly exploring and preparing datasets for further analysis.



## ⚠ Limitations
	•	The dataset is small and synthetic
	•	The analysis is descriptive, not predictive
	•	No statistical modelling is performed

This project is intentionally focused on foundational skills rather than advanced analytics.



## 🧾 Conclusion

This project demonstrates practical Python skills required for entry-level data roles.
It highlights how raw data can be transformed into structured, meaningful information using simple but powerful techniques.

The workflow mirrors how analysts typically operate:

	•	Load data
	•	Inspect structure
	•	Filter and extract
	•	Engineer features
	•	Clean and reshape

These skills form the backbone of all future work in data analytics, business intelligence, and data science.



## 📬 Contact

If you’d like to discuss this project or provide feedback, feel free to connect via GitHub or LinkedIn.
