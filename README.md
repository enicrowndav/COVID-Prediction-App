# COVID-19 Prediction Shiny App

This project provides a **Shiny web application** to predict the likelihood of COVID-19 infection based on patient symptoms and demographics.  
It uses a **Logistic Regression (GLM) model** trained on symptom data.

---

## 📂 Project Files
- `App.R` → Main Shiny application file  
- `best_glm_model.RData` → Saved logistic regression model  
- `install_packages.R` → Installs all required packages  
- `README.md` → Instructions to install, run, and deploy  

---

## ⚙️ Setup & Installation

### 1. Clone or Download the Repository
`
Open R or RStudio and Set Working Directory
setwd("C:/Users/YourName/Path/covid19-shiny-app")



 Install Required Packages
source("install_packages.R")


This script automatically installs all dependencies:

shiny

tidymodels

plumber (for optional API)

dplyr

readxl

ggplot2

janitor

stringr


===============================

▶️ Running the Application
Run Locally
shiny::runApp("App.R")

or
Or 
Click on the file "App.R" and click Run App in the RStudio.


🧑‍💻 How to Use

Fill in the form with:

Sex (Male/Female)

Age

Symptoms (cough, diarrhea, fever, fatigue, etc.)

Click Predict.

The app returns the probability of COVID-19 positivity.
