# Pharma Analytics Assignment – Senior Data Analyst (1401–1402)
Data analytics assignment for senior BI / data analyst candidates — based on public Iranian pharmaceutical datasets (1401–1402).

## 🧠 Data Analytics Assignment — Public Pharma Data (Iran 1401–1402)

### Context

The Ministry of Health in Iran publicly releases annual *Pharma Statistics (آمارنامه دارویی)* — Excel files containing product-level sales, suppliers, distributors, ATC classification data, OTC and etc.
Your task is to use the **public datasets for 1401 and 1402** to design and implement a compact analytics workflow that answers key business questions — and visualize your findings.

---

### The Challenge

1. **Find and download** the official *Pharma Statistics Excel files* for the years **1401** and **1402**.
2. **Design your own data model and structure in PostgreSQL**. You decide how to store, clean, and relate data.
3. Build the necessary transformations and queries to answer the questions below.
4. Use charts or dashboards (your preferred BI tool, notebook, or visualization library) to communicate your findings clearly.

---

### 💡 Analytical Questions (Core Queries)

You are expected to write SQL (or equivalent) for each of the following and visualize the results:

1. **Sales Volume / Sales Value per Year**
   Compare overall sales volume and sales value for 1401 and 1402.

2. **Sales Value Growth Rate (GR) 1401 → 1402**
   Calculate the year-over-year growth rate of sales value.

3. **Sales Volume Growth Rate (GR) 1401 → 1402**
   Calculate the year-over-year growth rate of sales volume.

4. **Sales Value per Supplier (Top 10, Year 1402)**
   Identify the **top 10 suppliers by sales value** in 1402.
   Show their **sales value change** compared to 1401.
   If a supplier existed only in 1402 and not in 1401, treat its 1401 value as zero.

5. **Sales Volume per Supplier (Top 10, same order as Question 4)**
   For the same top 10 suppliers from Q4 (ranked by value), show their **sales volume** and **volume change** from 1401 to 1402.
   Keep the supplier order identical to Q4.

6. **Sales Volume per Distributor (Top 10)**
   Identify the **top 10 distributors by sales volume** in 1402, and show volume change compared to 1401.

7. **Sales Value per Distributor (Top 10 by Volume from Q6)**
   Using the same distributors from Q6 (ranked by volume), report their **sales value** and **value change** from 1401 to 1402.

8. **Sales Value / Volume per Category (ATC Level 1)**
   Aggregate total sales value and volume per ATC L1 category for 1401 and 1402.
   (ATC example: `B05XA03` → L1 = `B` = *Blood & Blood Forming Organs*)

9. **Percent Stack Sales Value / Volume by ATC Category**
   Display a stacked percentage view showing the contribution of each ATC L1 category to total sales value and volume for both years.

10. **Sales Value / Volume per OTC Status**
    If the dataset contains an `OTC` flag, analyze total sales for OTC vs. Rx (prescription) products.
    If not available, explain how you would identify or approximate OTC products.

---

### 📊 Visualization Requirement

For each of the above analytical questions, you should provide a **chart or visualization** that best communicates the insight.
---

### Deliverables

* A **GitHub repository** containing:
  
  * A PostgreSQL database dump (.sql) containing all created tables and loaded data.
  * SQL queries or notebooks used to produce the above results
  * Visual outputs or screenshots for each analytical question
  * A short **README** explaining your approach, assumptions, and tools used.

---

### Evaluation Criteria

* **Analytical thinking** — how well you structure and interpret the problem.
* **SQL & modeling skills** — efficient, readable, logical design.
* **Visualization quality** — clarity, labeling, and storytelling.
* **Documentation** — clean, concise explanation of choices and findings.

---

> Use your creativity — the goal isn’t just to answer questions, but to demonstrate how you reason about messy real-world data, design structure, and communicate insights effectively.

