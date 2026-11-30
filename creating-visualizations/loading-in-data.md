---
description: Learn about the functions involved in loading in your data.
---

# Loading in Data

After you've defined your analysis notebook settings, you'll need to load in your data files.&#x20;

{% code expandable="true" %}
```python
# Loads the Qualtrics survey data into the database.  This is a one-time operation.  
# If you have already loaded the survey data, you can skip this step.
CBACABLab.LoadSurveyData(databaseName=DATABASE, surveyName=SURVEY_FILE)

# Left half of a 1920x1080 screen. rebuild=True clears old sensor data first.
CBACABLab.LoadSensorData(
   databaseName=DATABASE,
    sensorFolder=SENSOR_FOLDER,
    boundedboxes=[(0, 960, 0, 1080)],
    tag="left",
    rebuild=True,
    questionIdtoQuestionName=question_mapping,
)

# This loads the right half of the screen.  This is how multiple tags can be created.
CBACABLab.LoadSensorData(
    databaseName=DATABASE,
    sensorFolder=SENSOR_FOLDER,
    boundedboxes=[(960, 1920, 0, 1080)],
    tag="right",
    questionIdtoQuestionName=question_mapping,
)

# This aggregates the sensor per person and question calculating the standard deviation instead of the mean.
# The available aggregation methods are: mean, median, sum, min, max, std, and var.  The default is mean.

CBACABLab.LoadSensorData(
    databaseName=DATABASE,
    sensorFolder=SENSOR_FOLDER,
    tag="std",
    questionIdtoQuestionName=question_mapping,
    agg="std"
)

# See which survey questions are available
CBACABLab.ListQuestions(DATABASE)
```
{% endcode %}

To learn more about Python syntax, we recommend that you consult Python's [<mark style="color:$primary;">Beginner's Guide</mark>](https://wiki.python.org/python/getting-started/BeginnersGuide/NonProgrammers.html).

#### Load Survey Data

{% code expandable="true" %}
```py
LoadSurveyData(databaseName=DATABASE, surveyName=SURVEY_FILE)
```
{% endcode %}

As the name suggests, LoadSurveyData loads the Qualtrics data you receive from the CAB Lab. Specifically, it inserts survey responses from your Excel file into a SQLite database.&#x20;

**Arguments**

&#x20;databaseName:&#x20;

surveyName:

#### Load Sensor Data

#### List Questions



