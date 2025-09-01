# Reflection – Titanic Preprocessing Lab

## Questions & My Thoughts

**1. When is deletion better than imputation?**  
If only a small number of rows have missing values, deletion is fine because it won’t affect the dataset much.  
But if a lot of rows are missing, deletion throws away too much data, so imputation is usually better.

**2. What should we do with Cabin (77% missing)?**  
Cabin is missing for most people, so it’s not practical to fill in.  
A better idea is to just make a simple flag like `CabinAvailable = Yes/No` instead of trying to guess the exact cabin.

**3. How do missingness strategies impact generalization?**  
The way we fill missing data affects how the model learns.  
For example, if we fill all missing ages with the mean, many people will look the same, which may confuse the model.  
Smarter imputations (like median or mode) usually help the model generalize better.

**4. Should we cap billionaire fares or let the model learn from extremes?**  
Huge fare values are outliers and can mess up scaling.  
It’s usually better to log-transform or cap them so the model isn’t biased by a few extreme values.  
But in some cases, the extremes might matter, so it depends on the task.

---

## Why Reproducibility Matters
Reproducibility makes sure that if I (or anyone else) re-run this project later, we’ll get the same results.  
That’s why we save preprocessing steps, random seeds, and pipelines – so nothing is left to guesswork.

## https://github.com/Jagrit-09/ML-Lab-Exp-3
