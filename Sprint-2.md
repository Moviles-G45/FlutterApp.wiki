## 6. ❓ Business Questions
| Type | Question                                                   |
|------|------------------------------------------------------------|
| 1    | What are the main challenges students face when managing their money independently?                                     |
| **1°**    | How long does it take to open the application?                                  |
| **2°**    | How many days have passed since the last record of expenses of a user?                                 |
| **2°**    | Which expense categories has the user exceeded their allocated budget for this month, and by what percentage?       |
| **2°**    | ⁠How many consecutive days has the user successfully stayed within their daily spending limit?                                |
| 2    | Which debt has the user not paid this month?  |
| 2    | How much has the user contributed to a saving goal this month?                                    |
| 3    | What new tools can make it faster and easier for students to track their daily expenses?                                  |
| 3    | What app features can encourage to save money more effectively                                     |
| 3    | What system performance or usability issues contribute to users abandoning financial management apps?                                  |
| **4°**    | What are the common financial spending patterns in the youth?                                |
| 4    | How does seasonal spending behavior vary among students?                                     |
| **5°**    | What percentage of reported bugs directly affect core business functionality?                                     |
| 5    | How does app performance impact user retention over time?                                     |

---
All type 2 questions were changed. 
The ones in bold and with ° are the ones implemented.

### **4. List of Implemented Features (IF)**  

#### **a. Functionality Using a Phone Sensor:**  
📍 **ATM Locator with Integrated GPS**  
- The app **accesses the phone’s GPS sensor** to display a **real-time interactive map** showing the **nearest Servibanca ATMs** based on the user’s location. This ensures users can quickly find the closest ATM without manually searching.  

#### **b. Functionality Answering a Type 2 Question:**  
📊 **Budget Exceeding Alerts & Dynamic Banner Notification**  
- When the user **exceeds their allocated budget in any expense category**, the app **analyzes spending trends and calculates the percentage of excess**. A **banner notification** appears on the dashboard, highlighting the category and suggesting budget adjustments to **prevent further overspending**.  

#### **c. Context-Aware Functionality:**  
🌙 **Weekend Night Spending Control Reminder**  
- The app **detects weekend nights (Friday-Saturday after 8 PM)** and **proactively reminds users to manage their entertainment expenses**. This context-aware notification **prevents impulsive weekend overspending**, helping users stay within their financial goals.  

#### **d. Smart Feature:**  
🤖 **AI-Powered Automatic Expense Categorization**  
- When users **manually log an expense**, the app’s **AI assistant analyzes the description, merchant, and transaction history** to **predict and categorize the expense automatically**. This reduces manual effort and enhances budgeting accuracy.  

#### **e. User Authentication Feature:**  
🔐 **Secure Login System with Multi-Factor Authentication (MFA)**  
- Users can log in using **email/password, Google, or Apple ID authentication**, with an optional **biometric login (fingerprint or Face ID)** for enhanced security.  

#### **f. Functionality Using External Services (Backend Connection):**  
📩 **Automated Monthly Expense Report with Graphs**  
- At the end of each month, the app **generates a detailed financial report**, including **spending trends, budget performance, and category-wise breakdowns**. This report is **automatically sent to the user via email** using **external cloud services and backend integration**.  


---

### **1. Log In & Sign Up**  
📌 **Functionality:**  
- Allows users to securely authenticate within the app.  
- Supports **Google/Apple Sign-In, biometric authentication (Face ID, fingerprint), and password recovery**.  

📷 **Reference:**  
<img width="827" alt="Login & Sign Up" src="https://github.com/user-attachments/assets/615d3824-1e36-47f9-9fee-08f9e411b989" />  


---

### **2. Interactive Map (ATM Locator)**  
📌 **Functionality:**  
- Displays a **real-time interactive map** that helps users locate the **nearest Servibanca ATMs**.  
- Uses the **device’s GPS sensor** to provide accurate locations and directions.  

📷 **Reference:** 
<img width="412" alt="image" src="https://github.com/user-attachments/assets/8f8feb9e-3c0d-4edb-94f9-bc0c078aa4d9" />


---

### **3. Home Dashboard**  
📌 **Functionality:**  
- Provides an **overview of the user’s financial health**, including:  
  - **Current balance**  
  - **Spending vs. budget**  
  - **Upcoming bill reminders**  
- Displays a **smart notification banner** when a user **exceeds their budget**.  

📷 **Reference:**  
<img width="182" alt="Expense Tracking" src="https://github.com/user-attachments/assets/550158c9-0546-499a-9a5f-f5c27239215d" /> 
--


### **4. Expense Tracking**  
📌 **Functionality:**  
- Allows users to **manually log expenses** while the **AI assistant auto-categorizes them**.  
- Provides a **visual breakdown of spending trends per category**.  

📷 **Reference:**  
<img width="182" alt="Expense Tracking" src="https://github.com/user-attachments/assets/ddd89575-6e22-4b39-9250-5ec17e1a137e" />  
--
### **Describe the architecture of your solution by using the necessary 
diagrams, patterns, and tactics**
- Patterns:
1. MVVC
2. Singleton
3. Facade
4. DAO
5. DTO
6. Observer
