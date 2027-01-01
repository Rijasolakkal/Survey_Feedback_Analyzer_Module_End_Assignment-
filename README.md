# Survey_Feedback_Analyzer_Module_End_Assignment-
Module End Assignment 4
# Survey Feedback Analyzer – Python Fundamentals

## Project Overview

The **Survey Feedback Analyzer** is a beginner-level Python project that analyzes customer feedback and extracts useful information from survey responses.

The project uses Python data structures, loops, conditional statements, string operations, and user-defined functions to clean feedback data and generate meaningful insights.

## Objectives

- Store customer survey responses using a dictionary of lists.
- Collect additional feedback from users.
- Clean text by removing punctuation, extra spaces, and inconsistent capitalization.
- Count feedback entries containing specific keywords.
- Calculate the average customer rating.
- Identify the longest customer feedback.
- Extract unique words from all feedback entries.

## Project Implementation

### 1. Preloaded Feedback Data
Created a dictionary named `feedback_data` containing customer serial numbers, names, feedback comments, and ratings.

### 2. Adding More Feedback
Used `input()` and a `for` loop to collect additional customer names, written feedback, and ratings. New records were appended to the existing dictionary.

### 3. Text Cleaning
Cleaned customer feedback using:
- `replace()` to remove punctuation.
- `split()` and `' '.join()` to remove unnecessary spaces.
- `lower()` to convert text to lowercase.

### 4. Word Count Insights
Created a reusable function:

`count_word_in_feedbacks(word)`

The function counts how many feedback entries contain a given word.

**Results:**

| Keyword | Feedback entries |
|---|---:|
| good | 4 |
| poor | 2 |
| excellent | 1 |

### 5. Final Summary and Insights

The project generated the following results:

| Analysis | Result |
|---|---:|
| Total feedback entries | 11 |
| Average rating | 3.45 / 5 |
| Longest feedback | 7 words |
| Customer with longest feedback | Kiran |
| Total unique words | 30 |

**Longest feedback:**

> poor response and poor handling of issue

## Python Concepts Practised

- Dictionaries and lists
- `for` loops
- User input using `input()`
- String methods: `replace()`, `split()`, `join()`, `lower()`
- Sets and unique values
- User-defined functions
- `sum()`, `len()`, `max()`, and `sorted()`
- List comprehensions
- Indexing and list operations
