# EBS YouTube Channel Exploratory Data Analysis

[![Python](https://img.shields.io/badge/python-3.x-blue?logo=python)](https://www.python.org/)
[![API](https://img.shields.io/badge/API-YouTube%20Data%20API-red?logo=youtube)](https://developers.google.com/youtube/v3)
[![Status](https://img.shields.io/badge/status-complete-success)]()

This project performs **Exploratory Data Analysis (EDA)** on the YouTube channel of **:contentReference[oaicite:0]{index=0}** using data collected from the **:contentReference[oaicite:1]{index=1} Data API**.  
The goal is to analyze video performance, audience engagement, and publishing patterns using Python.

---

## Project Overview

The project fetches real-time YouTube data and analyzes it to uncover insights about:
- Video views and engagement
- Publishing behavior
- Audience interaction trends

The analysis focuses on **data cleaning, visualization, and feature engineering**, making it suitable for data analysis and IT-related portfolios.

---

## Data Source

- **YouTube Data API v3**
- Channel-level and video-level metadata:
  - Video title
  - Publish date
  - View count
  - Like count
  - Comment count

---

## Workflow

### 1. Data Collection
- Connected to the YouTube Data API using an API key
- Retrieved recent videos from the EBS channel
- Extracted video statistics and metadata

### 2. Data Cleaning
- Converted timestamps to datetime format
- Handled missing values
- Ensured numerical consistency

### 3. Feature Engineering
- Created an **engagement metric**:
