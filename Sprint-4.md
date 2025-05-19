### 1. 🚀 New Functionalities

#### 1.1 📊 Group Expenses by Category
This functionality allows users to group their expenses according to predefined categories such as food, transportation, entertainment, utilities, and more. It implements caching strategies to ensure that grouped data is retrieved efficiently, even when offline. Users can easily view a breakdown of their spending habits within each category, providing insights into where their money goes. This is particularly useful for identifying patterns and making more informed budgeting decisions.

![Group Expenses by Category](https://github.com/user-attachments/assets/ec0f72ba-dacb-4bf0-b8bb-66117bfa4f9c)

#### 1.2 📂 View Expenses by Category
Users can view a detailed breakdown of expenses sorted by category. This view not only presents a clear visualization of spending patterns but also leverages local storage strategies to maintain data availability without relying on a constant internet connection. The data is automatically updated with each new entry, ensuring accuracy in financial tracking. The use of local storage optimizes app performance and provides a seamless user experience.

![View Expenses by Category](https://github.com/user-attachments/assets/1185f3ba-64a9-43e8-974d-7b432da03112)

#### 1.3 🎯 Budget Achievement Notifications
To help users stay motivated in their saving journey, the app features notifications when the user reaches 25%, 50%, 75%, and 100% of their budgeted savings for the month. These notifications serve as progress markers, encouraging consistent saving habits. Users can customize the notifications or disable them if desired. This functionality ensures that users are constantly aware of their financial progress, promoting accountability and commitment to their savings goals.

### 2. 🖥️ Views

#### 2.1 🗂️ Category Classification
This view provides a clean and organized interface to categorize expenses. Users can manually classify their expenses into categories or let the app suggest categorizations based on the expense type. The classification interface is intuitive, making it easy for users to add or edit categories as needed. This flexibility ensures that users can customize the app to their personal spending habits.

![Category Classification](https://github.com/user-attachments/assets/ec0f72ba-dacb-4bf0-b8bb-66117bfa4f9c)

#### 2.2 📈 Viewing Expenses by Category
This view provides a graphical representation of expenses by category, allowing users to quickly assess their spending habits. Users can select a specific category to see all related transactions, providing a detailed view of how their money was spent. This feature is especially useful for monitoring recurring expenses and adjusting the budget as needed.

![Viewing Expenses by Category](https://github.com/user-attachments/assets/1185f3ba-64a9-43e8-974d-7b432da03112)

#### 2.3 💰 Monthly Budget Creation
The budget creation view allows users to set a personalized budget for each category, as well as an overall monthly budget. The user can input their desired savings goal and allocate amounts to each category. 

### 💡 **Budget View Features:**

- 📅 **Displays Current Month's Budget:**
    - If a budget exists for the current month, it shows a message:
        
        > "Your actual budget for this month is: [amount]"
        > 
    - If no budget exists, it displays:
        
        > "No budget for this month."
        > 
- 🌐 **Offline Support:**
    - If the user is offline, a banner appears to notify them.
    - When attempting to update or save the budget while offline, an alert will indicate the lack of connectivity.
    - Offline data is retrieved from local cache (using SharedPreferences).
![Monthly Budget Creation](https://github.com/user-attachments/assets/5995d00d-fbd8-40fc-a87c-245bbef9a056)
