# Will Employees Stay or Leave?

📌 **Overview**  
This project analysis an **Employee dataset from Kaggle** to predict whether an employee will **leave or stay** using **Logistic Regression**.  
The aim is to help HR teams identify employees at risk of leaving, so they can take early action.

---

📂 **Dataset**

- **Source:** Kaggle (`https://www.kaggle.com/datasets/tawfikelmetwally/employee-dataset/`)  
- **Rows:** 4653 → 2764 after cleaning  
- **Features:** Education, Joining Year, City, Payment Tier, Age, Gender, Ever Benched, Experience in Current Domain  
- **Target:** `LeaveOrNot` (0 = Stay, 1 = Leave)  

---

⚙️ **Steps Performed**

**1. Data Cleaning**  
- Removed duplicates (1889 dropped)  
- Checked nulls → none found  
- Checked outliers → none significant  

**2. Preprocessing**  
- Converted categorical columns (`Education`, `Gender`, `City`, `EverBenched`) into numeric using Label Encoding  
- Filtered unrealistic joining years  

**3. Modeling**  
- Train-Test Split: 70% training, 30% testing  
- Model used: Logistic Regression  

**4. Evaluation**  
- **Accuracy Score:** 61%  
- **Confusion Matrix:** Showed many false negatives (employees who left but predicted as stay)  
- **Classification Report (key metrics):**  
  - Precision (Leave): 0.51  
  - Recall (Leave): 0.57  
  - F1-Score (Leave): 0.54  

---

📊 **Results**  

- The model predicts **stayers better than leavers**  
- Recall for leavers = **57%** → the model misses many employees who actually leave  
- **Business Insight:** For HR, missing real leavers is critical, so the model needs improvement  

---

🚀 **Future Improvements**  

- Try advanced models (Random Forest, XGBoost, etc.)  
- Handle class imbalance (SMOTE, class weights)  
- Hyperparameter tuning  

---

🛠️ **Tech Stack**  

- Python  
- Pandas, NumPy  
- Matplotlib, Seaborn  
- Scikit-learn  
- Google Colab  

---

✨ **Key Takeaway**  

1. Machine learning can help HR predict employee attrition, but **accuracy alone is not enough**  
2. Metrics like **recall for leavers** are more important because missing employees who are likely to leave can cost the company more
