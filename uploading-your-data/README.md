---
description: >-
  Learn about the three types of data you'll receive from the CAB Lab when
  you're ready to analyze your results.
---

# Getting Your Data

#### Qualtrics Survey Data

As respondents complete your study in the CAB Lab, Qualtrics will store their responses, along with any metadata you specified when you designed the survey.

When you request your data from the CAB Lab at the end of your study, we will send you an Excel (.xlsx) spreadsheet and a CSV file containing survey responses. **These files do not contain any sensor data.**

**Optional**

As the creator of the Qualtrics survey, you will also have access to its response data. Should you decide to obtain your response data before you're done running your study, you can follow these steps:

1. In the Qualtrics survey, navigate to the 'Data & Analysis' tab.
2. From here, click 'Export & Import' > 'Export Data...'
3. You can choose to export a file (CSV, TSV, XLSX, etc.) containing Values or Labels. Be sure to download all fields and select what you'd like to export.
   1. The CAB Lab will always send you one Excel file and one CSV file (with Labels). If you're exporting your data ahead of time and you plan to use the CBACABLab library to analyze it, you should export these same file types.
   2. When exporting a CSV file, make sure you have the 'Use internal IDs in header' box checked (you can find this under 'More Options').

#### Sensor Data

In addition to Qualtrics survey data, the CAB Lab collects sensor data as respondents take your study. Depending on the sensors you're using for your study, these files will contain various readings.

Note: Qualtrics response data exports as _one combined file_, while sensor data exports as _individual CSV files_ for every respondent.&#x20;

**These CSV files do not contain any survey responses.** By granting the CAB Lab collaborator access to your Qualtrics survey, we can automatically pair these results with individual survey responses.&#x20;

#### Analysis Notebook

Along with your data files, the CAB Lab will include an analysis notebook in your folder. This notebook uses the CBACABLab library to read your data files, generate common tables, and produce visualizations.&#x20;

**You are not required to clean your data before using this notebook.** In fact, your only job is to modify the analysis notebook to match your column names— CBACABLab will take it from there.&#x20;

The first code chunk in your analysis notebook will look like this:

{% code expandable="true" %}
```python
import CBACABLab

# The settings for the database, survey, sensor folder should not have to be changed if you kept the folder structure
# sent to you by the lab.  If you changed the folder structure, you will need to change these settings to match your study.

DATABASE = "data.db"          # file created to store your data
SURVEY_FILE = "Survey.xlsx"   # the Excel version of the survey from Qualtrics
SURVEY_CSV_FILE = "Survey.csv" # the CSV version of the survey from Qualtrics; check the 'Use internal IDs in header' option when exporting
SENSOR_FOLDER = "./sensorData/" # Where iMotions sensor data is stored.

# Autodetects and matches survey question ids (QIDs) to the question names. 
question_mapping = CBACABLab.AutoDetermineQuestionIdtoQuestionNameMapping(surveyName=SURVEY_FILE, surveyCSVName=SURVEY_CSV_FILE)

# Questions at the respondent level (e.g. demographics, fact based, etc.) that should not be connected
# to instument/sensor data.
RESPONDENT_QUESTIONS = ["Q4_4", "Q5_4", "Q6", "Q7"]

# Example of Likert questions (e.g. Strongly disagree ... Strongly agree) and the number each answer maps to. 
# We also have built-in support for certain Likert scales.  We will show this later in the notebook. 
# For now, you can define your own scales as shown below.

AGREEMENT_SCALE = {
    "Strongly disagree": 0,
    "Somewhat disagree": 1,
    "Neither agree nor disagree": 2,
    "Somewhat agree": 3,
    "Strongly agree": 4,
}

LIKERT_SCALES = {question: AGREEMENT_SCALE for question in ["Q1", "Q2", "Q3"]}

# Screen regions (tags) shown to participants, and the sensor measures to include.  Note that these are not necessary
# but might be useful for your analysis if you want to look at how people interact with specific areas of the screen. 
# You can ignore tags entirely if you don't need them.

TAGS = ["left", "right", "std"]

# These are the instrument measures beyond pupil and gaze duration that you want to include in your analysis. The choice of
# Attention and Joy is arbitrary.  The example dataset has 47 different instrument properties.  You can include as many 
# or as few as you want.  

INSTRUMENT_PROPERTIES = ["Attention", "Joy"]
```
{% endcode %}

**Tip:** Any code following a '#' symbol is a comment. Programmers write comments in plain English to help users understand functions, provide instructions, and increase readability. Use them to your advantage as you navigate your analysis notebook.

Once you've decided which elements to use and adjusted the analysis notebook column names accordingly, you can load in your data and start building visualizations.&#x20;

If you're curious, feel free to view the rest of the analysis notebook source code in our [<mark style="color:$primary;">GitHub repository</mark>](https://github.com/UNO-CAB-Lab/python-parsing/blob/main/Analysis.ipynb).&#x20;



