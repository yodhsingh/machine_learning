# System Threat Forecaster

## Overview

This project explores a simple but important question:

**Can we predict whether a computer system is likely to get infected by malware?**

The dataset contains detailed information about systems (like hardware, OS settings, and security configurations). The goal was to study this data carefully and build a model that can make reliable predictions.

---

## Why This Project Matters

Instead of jumping straight into modeling, I focused on **understanding the data deeply**, especially because:

- The dataset had **many columns (features)**  
- A lot of the data was **messy and incomplete**  
- Patterns were not obvious at first glance  

This project is more about **thinking and analysis** than just applying algorithms.

---

## What I Explored

### 1. Understanding a Large Dataset

Working with **70+ features** forced me to ask:

- Which columns are actually useful?
- Which ones are redundant or constant?
- Do all features really contribute to prediction?

I learned that:

> More data does not always mean better results — understanding it matters more.

---

### 2. Looking for Patterns

I explored the data visually to answer questions like:

- Are infected and non-infected systems very different?
- Do certain system configurations appear more risky?
- Are there unusual or extreme values?

Some key observations:

- The data was fairly **balanced** (both classes present)  
- Many numeric features were **skewed** (not normally distributed)  
- Some values were clearly **unrealistic outliers**  

---

### 3. Handling Real-World Data Issues

The dataset was not clean, so I had to deal with:

- Missing values  
- Irregular distributions  
- Too many categories in some columns  

Instead of using one fixed method, I adapted based on the situation:

- Used averages or medians depending on the data shape  
- Simplified or removed columns that didn’t add value  
- Converted text data into usable numerical form  

---

### 4. Reducing Complexity

With so many columns, an important step was:

> Simplifying the dataset without losing important information

I did this by:

- Removing constant or duplicate columns  
- Grouping or encoding categorical values  
- Making sure training and testing data matched  

---

## Model Building

After understanding the data, I tested different approaches.

- A simple baseline model gave about **50% accuracy**  
- Tree-based models performed much better  
- The final model reached around **62.5% accuracy**

This showed that:

> Careful data preparation had a bigger impact than just choosing a complex model.

---

## Key Learnings

- Real-world data is often **messy and imperfect**
- Handling many features requires **curiosity and patience**
- Visual exploration helps uncover patterns that numbers alone don’t show
- Simpler models can perform well if the data is prepared properly
- Understanding the data is more important than rushing to modeling

---

## What This Project Shows

This project reflects my ability to:

- Work with **large and complex datasets**
- Break down problems step by step
- Think critically about data instead of blindly applying methods
- Focus on **why something works**, not just how

---

## Future Improvements

- Explore better ways to understand feature importance  
- Try combining multiple models  
- Improve interpretation of results for real-world use  
