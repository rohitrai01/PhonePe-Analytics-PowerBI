# PhonePe Transaction Analytics Dashboard – Readme

## 📌 Project Overview  
This repository contains a **Power BI dashboard project** analyzing PhonePe’s transaction data for the year 2024 (January 1 to December 30). The dashboard provides insights into transaction performance across different services, failure reasons, and monthly trends.

---

## 📊 Dashboard Pages & Key Insights  

### **Page 1 – Overview & Service Performance**
- **Date Range:** 1/1/2024 – 12/30/2024  
- **Amount by Service:**  
  - Loans: 2.0bn – 1.5bn  
  - Insurance: 1.0bn – 0.5bn  
  - Money Transfer: Noted but values pending  
- **Failure Reasons:**  
  - Server error, Wrong PIN, Insufficient funds, Wrong Info, Bank Denial  
  - Top failure rate: **33.76%** (Wrong PIN)  
- **Cost of Transaction_ID by Month:** ~24,000 – 24,500  
- **Count of Transaction_ID:** ~0.05bn – 0.00bn  

---

### **Page 2 – Loan Analysis**
- **Total Loan Amount:** 2,431M  
- **Failure Reasons:**  
  - Wrong Info (34.53%)  
  - Server error (34.14%)  
  - Bank Denial (31.33%)  
- **Transaction Status:**  
  - Successful: 95.95% (47.97K)  
  - Failed: 4.05% (2.03K)  
- **Loan Types Breakdown:**  
  - Auto loan, Mutual Fund, Credit Score, Gold loan  

---

### **Page 3 – Insurance Analysis**
- **Total Premium:** 491M  
- **Failure Reasons:**  
  - Wrong PIN (33.76%)  
  - Server error (33.66%)  
  - Insufficient funds (32.58%)  
- **Insurance Types:**  
  - Car, Term Life, Bike, Health  

---

### **Page 4 – Money Transfer Analysis**
- **Transaction by Service:** ~36.5K – 36.7K  
- **Transfer Types:**  
  - To UPI ID, Self Account, Mobile Number, QR Code  
- **Failure Reasons:**  
  - Insufficient funds (32.34%)  
  - Server error (34.52%)  
- **Monthly Transaction Count by Transfer Type**

---

### **Page 5 – Recharge & Bill Payments**
- **Total Amount:** 49M  
- **Failure Reasons:**  
  - Server error (34.41%)  
  - Wrong PIN (33.42%)  
  - Insufficient funds (32.17%)  
- **Recharge Types:**  
  - Cable TV, DTH, Electricity Bill, Mobile Recharge  
- **Monthly Sum of Amount:** ~4.0M – 4.2M  

---

## 📈 Key Metrics Tracked
1. **Transaction Volume & Value** by service (Loan, Insurance, Money Transfer, Recharge & Bill)  
2. **Failure Analysis** with top reasons and percentages  
3. **Monthly Trends** for Transaction_ID count and amount  
4. **Payment Success Rate** (~96% successful, ~4% failed)  
5. **Breakdown by Sub-categories** (e.g., Loan types, Insurance products, Transfer methods)

---

## 🛠️ Tools & Technologies
- **Power BI Desktop** for visualization and reporting  
- Time range: **Jan 1, 2024 – Dec 30, 2024**

---

## 📁 File Structure
```
PhonePe_Dashboard/
│
├── Phone_pay project.pdf           # Exported Power BI report (multi-page)
├── README.md                       # This file
└── Phonepe-final-dataset           # Sample datasets 
```

---

## 🎯 Business Impact
- Identifies **top failure reasons** to improve transaction success rates  
- Tracks **service-wise performance** for strategic focus  
- Provides **monthly trends** for forecasting and capacity planning  
- Supports **product teams** in enhancing user experience and reducing drop-offs

---
