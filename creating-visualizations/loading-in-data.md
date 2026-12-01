---
description: Learn about the functions involved with loading in your data.
---

# Loading in Data

After you've defined your analysis notebook settings, you'll need to load in your data files.&#x20;

To learn more about Python syntax, we recommend consulting Python's official [<mark style="color:$primary;">Beginner's Guide</mark>](https://wiki.python.org/python/getting-started/BeginnersGuide/NonProgrammers.html).

#### Load Survey Data

{% code expandable="true" %}
```py
CBACABLAB.LoadSurveyData(databaseName = "data.db", surveyName = "Survey.xlsx")
```
{% endcode %}

As the name suggests, LoadSurveyData() loads the Qualtrics data you receive from the CAB Lab. Specifically, it inserts survey responses from your Excel file into a SQLite database. You only need to run this function once; your analysis notebook will keep it stored.&#x20;

**Arguments:**

<mark style="color:$secondary;">**databaseName**</mark> (str; optional) : the name of the SQLite database file. This is automatically set to the database object created in your analysis notebook settings.

<mark style="color:$secondary;">**surveyName**</mark> (str; optional) : the path to the Qualtrics Excel file. This is automatically set to the survey file object created in your analysis notebook settings.

**Returns:**

None

**Raises:**

**ValueError:** If the UserLanguage column cannot be found.

**Example**

{% code expandable="true" %}
```python
CBACABLab.LoadSurveyData(databaseName=DATABASE, surveyName=SURVEY_FILE)
```
{% endcode %}

This assumes you're using the objects created in your analysis notebook settings. You can customize your database and survey names, but it isn't necessary.

#### Load Sensor Data

{% code expandable="true" %}
```py
CBACABLab.LoadSensorData(databaseName = "data.db", sensorFolder = "./sensorData/", boundedboxes = None, tag = "default", rebuild = False, low_memory = False, questionIdtoQuestionName = None, agg = "mean")
```
{% endcode %}

LoadSensorData() loads the sensor data collected in the CAB Lab. Depending on your AOI goals and the sensors you're using, you may want to run this function more than once in your analysis notebook.&#x20;

**Arguments:**

<mark style="color:$secondary;">**databaseName**</mark> (str; optional) : The name of the SQLite database file. This is automatically set to the database object you created in your analysis notebook settings.

<mark style="color:$secondary;">**sensorFolder**</mark> (str; optional) : The path to the folder containing the sensor data. This is automatically set to the path object you created in your analysis notebook settings.

<mark style="color:$secondary;">**boundedboxes**</mark> (list; optional) : A list of bounded boxes\* to filter the data. If not given, uses `None`.

<mark style="color:$secondary;">**tag**</mark> (str; optional) : A tag to associate with the data. If not given, uses `"default"`.

<mark style="color:$secondary;">**rebuild**</mark> (bool; optional) : Whether to rebuild the database. If not given, uses `False`.

<mark style="color:$secondary;">**low\_memory**</mark> (bool; optional) : Whether to use low memory when reading the CSV files. If not given, uses `False`.&#x20;

<mark style="color:$secondary;">**questionIdtoQuestionName**</mark> (dict; optional) : A mapping from question IDs to question names/labels. This is automatically set to the question mapping object you created in your analysis notebook settings.&#x20;

<mark style="color:$secondary;">**agg**</mark> (str; optional) : The aggregation function to use when calculating feature values. Options include "mean", "median", "sum", "min", "max", "std", and "var". If not given, uses `"mean"`.

**Returns:**

None

**Notes (**\***):**

All CAB Lab monitor screens have a 1920x1080 resolution. If you set bounded boxes, keep these coordinates in mind.

**Examples**

{% code expandable="true" %}
```py
CBACABLab.LoadSensorData(
   databaseName=DATABASE,
    sensorFolder=SENSOR_FOLDER,
    boundedboxes=[(0, 960, 0, 1080)],
    tag="left",
    rebuild=True,
    questionIdtoQuestionName=question_mapping,
)
```
{% endcode %}

Sets bounded box coordinates for the left half of a 1920x1080 screen...

{% code expandable="true" %}
```py
CBACABLab.LoadSensorData(
    databaseName=DATABASE,
    sensorFolder=SENSOR_FOLDER,
    boundedboxes=[(960, 1920, 0, 1080)],
    tag="right",
    questionIdtoQuestionName=question_mapping,
)
```
{% endcode %}

...and for the right half.

{% code expandable="true" %}
```py
CBACABLab.LoadSensorData(
    databaseName=DATABASE,
    sensorFolder=SENSOR_FOLDER,
    tag="std",
    questionIdtoQuestionName=question_mapping,
    agg="std"
)
```
{% endcode %}

Aggregates the sensor data per-person, per-question and calculates the standard deviation instead of the mean. This option is best if you are **not using eye tracking sensors in your research**, although it can still be used if you are.&#x20;

#### List Questions

{% code expandable="true" %}
```py
CBACABLab.ListQuestions(databaseName = "data.db")
```
{% endcode %}

To check if your Qualtrics survey questions are appearing correctly in your database, you can run ListQuestions().

**Arguments:**

<mark style="color:$secondary;">**databaseName**</mark> (str or sqlite3.Connection; optional) : The name of the SQLite database file or an open connection. This is automatically set to the database object you created in your analysis notebook settings.

**Returns:**

**List**

Returns a list of questions, sorted alphabetically.

**Examples**

```py
#this is using CBACABLab test data files; your output will contain your column names instead
In: CBACABLab.ListQuestions(DATABASE)

Out: ['Last Seen Flow Element ID',
      'Q1',
      'Q2',
      'Q3',
      'Q4_4',
      'Q5_4',
      'Q6',
      'Q7',
      'iMotionsRespondent',
      'iMotionsStudy']
```
