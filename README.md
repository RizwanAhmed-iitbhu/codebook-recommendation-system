# codebook-recommendation-system
Pure Python-based social network analysis and recommendation system (People You May Know &amp; Pages You Might Like)

# CodeBook Data Analysis & Recommendation System

## Overview
This project simulates a social media platform (*CodeBook – The Social Media for Coders*) and implements an end-to-end data pipeline using **pure Python (no external libraries)**.

It covers:
- Data loading and exploration
- Data cleaning and preprocessing
- Social network analysis
- Recommendation system development

---

## Features

### 1. Data Loading & Exploration
- Loaded JSON-based dataset containing users, friendships, and liked pages  
- Structured and displayed user relationships and page data  

---

### 2. Data Cleaning & Preprocessing
- Removed users with missing or invalid names  
- Eliminated duplicate friend entries  
- Filtered inactive users (no friends and no liked pages)  
- Deduplicated pages based on unique IDs  
- Generated a cleaned dataset for further analysis  

📂 Implemented in: `Clean_data_formula.ipynb`

---

### 3. People You May Know (Friend Recommendation)
- Built a recommendation system based on **mutual friends**  
- Created mappings of users to their friend networks  
- Ranked recommendations based on number of shared connections  

---

### 4. Pages You Might Like (Content Recommendation)
- Implemented **collaborative filtering logic**  
- Suggested pages based on shared user interests  
- Ranked recommendations using similarity scores  

---

### 5. Custom Data Processing Logic
- Developed helper functions for:
  - Data normalization  
  - Dictionary transformation  
  - Structured tuple processing  
- Used **set operations and manual iteration** for efficient computation  

---

## Concepts Used
- JSON data handling  
- Data cleaning and preprocessing  
- Graph-based analysis (social networks)  
- Recommendation systems:
  - Mutual friend logic  
  - Collaborative filtering  
- Set operations and dictionary manipulation  

---

## Tech Stack
- Python (Core only)  
- JSON  

> Constraint: No external libraries like pandas, NumPy, or sklearn were used

---

## Project Structure

  ├── massive_data.json              # Raw dataset
  ├── cleaned_codebook_data.json     # Cleaned dataset
  ├── Clean_data_formula.ipynb       # Data cleaning implementation
  ├── Github-output.ipynb            # Recommendation system implementation
  ├── README.md                      # Documentation

---

## ▶️ How to Run

1. Clone the repository

2.	Open Jupyter Notebook

3.	Run:

	•	Clean_data_formula.ipynb → for data cleaning
	•	Github-output.ipynb → for recommendations
