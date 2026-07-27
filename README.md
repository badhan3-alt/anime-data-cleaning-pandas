# Anime Data Cleaning with Pandas

This project demonstrates basic data cleaning and text extraction using **Python**, **Pandas**, and **NumPy**.

The dataset contains anime information, where some useful details such as the number of episodes and duration are included inside the `Title` column. Custom Python functions are used to extract these values and create new columns.

## Technologies Used

* Python
* Pandas
* NumPy
* Jupyter Notebook / VS Code

## Dataset

The project uses the following dataset:

```text
anime.csv
```

The dataset is loaded using Pandas:

```python
import pandas as pd
import numpy as np

df = pd.read_csv("anime.csv")
df.head()
```

> For better portability, it is recommended to keep `anime.csv` inside the project folder instead of using an absolute path such as `C:/Users/...`.

## Episode Extraction

The `Title` column contains episode information inside parentheses.

For example:

```text
Anime Title (12 eps)
```

A custom function is used to extract the text inside the parentheses:

```python
def extract_episodes(txt):
    check = False
    data = ""

    for i in txt:
        if i == ")":
            return data

        if check:
            data += i

        if i == "(":
            check = True
```

The function is applied to every row:

```python
df["Episodes"] = df["Title"].apply(extract_episodes)
```

The word `eps` can then be removed:

```python
df["Episodes"] = df["Episodes"].str.replace("eps", "", regex=False).str.strip()
```

## Time Extraction

Another custom function extracts the duration information that appears after the closing parenthesis in the title.

```python
def extraction_time(txt):
    data = ""

    for i in range(len(txt)):
        if txt[i] == ")":
            for j in range(i + 1, min(i + 18, len(txt))):
                data += txt[j]

            return data.strip()
```

The extracted duration is stored in a new column:

```python
df["Total Time"] = df["Title"].apply(extraction_time)
```

## Final DataFrame

After processing, the dataset contains additional columns such as:

```text
Title
Episodes
Total Time
```

Example:

```python
df.head()
```

## Project Workflow

```text
anime.csv
    |
    v
Load Dataset
    |
    v
Inspect Title Column
    |
    v
Extract Episode Information
    |
    v
Clean Episode Values
    |
    v
Extract Duration
    |
    v
Create New Columns
    |
    v
Cleaned Anime Dataset
```

## What I Learned

Through this project, I practiced:

* Reading CSV files with Pandas
* Inspecting DataFrame rows and columns
* Using `.loc[]`
* Creating custom Python functions
* Looping through strings
* Extracting information from text
* Using `.apply()` with Pandas
* Creating new DataFrame columns
* Cleaning strings with `.str.replace()`

## Future Improvements

Possible improvements include:

* Convert `Episodes` into an integer column
* Extract duration using regular expressions
* Handle missing or unusual title formats
* Calculate total anime runtime
* Perform exploratory data analysis
* Visualize episode counts and anime durations

## Author

Created as part of my Python and Machine Learning learning journey.
