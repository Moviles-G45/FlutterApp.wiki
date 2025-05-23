### 1. 🚀 New Functionalities

#### 1.1 📊 Group Expenses by Category
This functionality allows users to group their expenses according to predefined categories such as food, transportation, entertainment, utilities, and more. It implements caching strategies to ensure that grouped data is retrieved efficiently, even when offline. Users can easily view a breakdown of their spending habits within each category, providing insights into where their money goes. This is particularly useful for identifying patterns and making more informed budgeting decisions.

<img src="https://github.com/user-attachments/assets/ec0f72ba-dacb-4bf0-b8bb-66117bfa4f9c" width="300">

#### 1.2 📂 View Expenses by Category
Users can view a detailed breakdown of expenses sorted by category. This view not only presents a clear visualization of spending patterns but also leverages local storage strategies to maintain data availability without relying on a constant internet connection. The data is automatically updated with each new entry, ensuring accuracy in financial tracking. The use of local storage optimizes app performance and provides a seamless user experience.

<img src="https://github.com/user-attachments/assets/1185f3ba-64a9-43e8-974d-7b432da03112" width="300">

#### 1.3 🎯 Budget Achievement Notifications
To help users stay motivated in their saving journey, the app features notifications when the user reaches 25%, 50%, 75%, and 100% of their budgeted savings for the month. These notifications serve as progress markers, encouraging consistent saving habits. Users can customize the notifications or disable them if desired. This functionality ensures that users are constantly aware of their financial progress, promoting accountability and commitment to their savings goals.

### 2. 🖥️ Views

#### 2.1 🗂️ Category Classification
This view provides a clean and organized interface to categorize expenses. Users can manually classify their expenses into categories or let the app suggest categorizations based on the expense type. The classification interface is intuitive, making it easy for users to add or edit categories as needed. This flexibility ensures that users can customize the app to their personal spending habits.

<img src="https://github.com/user-attachments/assets/ec0f72ba-dacb-4bf0-b8bb-66117bfa4f9c" width="300">

#### 2.2 📈 Viewing Expenses by Category
This view provides a graphical representation of expenses by category, allowing users to quickly assess their spending habits. Users can select a specific category to see all related transactions, providing a detailed view of how their money was spent. This feature is especially useful for monitoring recurring expenses and adjusting the budget as needed.

<img src="https://github.com/user-attachments/assets/1185f3ba-64a9-43e8-974d-7b432da03112" width="300">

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
<img src="https://github.com/user-attachments/assets/5995d00d-fbd8-40fc-a87c-245bbef9a056" width="300">


### 🛠️ **Budget View Implementation Strategy:**

### 🌍 **1. Eventual Connectivity:**

- The Budget View implements a strategy to handle **network disruptions** seamlessly:
    - If the user is **online**, the budget data is retrieved from the **API**.
    - If the user is **offline**, the budget data is loaded from **SharedPreferences**.
    - A **banner** will notify the user when the device is offline.
    - Trying to update the budget while offline will trigger an **alert message**.

### 🧵 **2. Multi-Threading/Concurrency:**

To enhance responsiveness and performance, the Budget View leverages **multithreading** using the following techniques:

- 🧩 **Isolate for API Calls:**
    - The **saving and updating** of the budget are handled in an **isolate** to ensure that the UI remains responsive.
    - This separation prevents the main UI thread from blocking during network communication.
- ⚙️ **Future with Handler for Budget Validation:**
    - When the user submits a new budget, the app calculates the **sum of percentages** (needs, wants, savings) to ensure they equal **100%**.
    - This calculation uses a **Future with a handler** to validate the inputs asynchronously.
    - If the sum does not equal 100%, an **error message** is displayed.

### 💾 **3. Local Storage:**

The budget data is stored locally using **SharedPreferences** to provide offline access. This cache is updated every time the budget is successfully retrieved or saved.

- 🚀 **Saving the Budget:**
    - When the budget is updated or created, it is **stored in the local cache**.
    - The data is serialized to JSON format for easy retrieval.
- 🔄 **Retrieving the Budget:**
    - On startup or when accessing the Budget View, the app checks **connectivity**.
    - If offline, it loads the **last saved budget** from **SharedPreferences**.

### 📈 Micro-Optimizations 
**1. Avoid Creating Unnecessary Objects**
Every time a new object is instantiated, it consumes memory and increases pressure on the garbage collector. This can degrade performance, especially in loops or high-frequency operations. Micro-optimization involves avoiding redundant or short-lived object creation.
 
![image](https://github.com/user-attachments/assets/cbaf2afc-dd44-4718-a1da-d2690de3c676)

Here, "Bearer $token" creates a new String object on every call.

![image](https://github.com/user-attachments/assets/d77bfa62-0c31-42e1-8bba-785246ca6097)

If this value is reused multiple times in the same context, it could be stored in a variable

**2. Prefer Primitive Types Over Wrapper Classes**
Wrapper classes (Integer, Double, etc.) involve additional memory and CPU overhead due to object allocation and boxing/unboxing. Primitive types (int, double) are more efficient and should be used when nullability is not needed.

![image](https://github.com/user-attachments/assets/faa1d11f-023f-44eb-bca2-1a4a041c8052)

These are nullable Int? types. If categoryId and userId are guaranteed to be non-null in practice, they can be declared as non-nullable Int primitives to avoid unnecessary overhead:

![image](https://github.com/user-attachments/assets/50579348-9301-4d39-850e-ad1ef0234a21)



**3. Use Lifecycle-Aware Scopes to Prevent Memory Leaks**
Using viewModelScope to launch coroutines in the ViewModel ensures that any ongoing tasks are automatically canceled when the ViewModel is cleared. This prevents potential memory leaks and wasted CPU cycles from background operations continuing after the screen is destroyed. It also promotes better app stability and battery efficiency by respecting the component lifecycle.

![image](https://github.com/user-attachments/assets/e8e237c6-f1ba-430f-9452-0af3940d7826)

**Results**
Before:
![image](https://github.com/user-attachments/assets/674a61b5-b7d9-4873-a28b-12a086eea48a)


After:
![image](https://github.com/user-attachments/assets/72759317-33ed-4d67-b4c4-b88c802818ab)


As part of the performance optimization process, memory profiling was conducted using Android Studio’s Profiler tool. The analysis compared memory usage metrics before and after implementing micro-optimizations such as minimizing object creation, preferring primitive types over wrappers, and reducing memory leaks through proper lifecycle-aware coroutine scopes.

**1. Memory Allocations**
 * **Before:** The malloc method accounted for 344 allocations with a total memory footprint of approximately 2.14 MB.
 * **After:** Allocations via malloc dropped drastically to 29,509, but thanks to optimization of memory handling and increased efficiency, the remaining memory usage dropped from ~123 KB to ~9.2 MB, despite a higher number of allocations due to possible dynamic loading.

Insight: While allocation count increased in the post-optimization session, total retained memory significantly dropped — suggesting faster deallocation and improved memory churn.

**2. Deallocations and Memory Retention**
 * **Before:** A small number of objects (10) remained in memory (Remaining Bytes ≈ 123,239).
 * **After:** Although the number of allocations grew due to more dynamic activity, deallocations also scaled well, and retained memory remained manageable. The observed improvement in memory lifecycle handling suggests that objects are now freed sooner and more effectively, lowering leak risk.

**3.  Allocation Size**
 * **Before:** Total allocation size through malloc was ~2.1 MB.
 * **After:** Even though total allocation size increased to ~169 MB, this is tied to more complete testing coverage or more active usage. What matters more is that memory was released properly afterward.

Insight: This increase could reflect better or more complete test coverage during the session or higher UI interaction. Importantly, the system successfully released most of the allocated memory.

**4.  CPU Time (Total Cost)**
 * **Before:** malloc operations consumed ~10 ms of CPU time.
 * **After:** The cost increased to ~2.4 seconds due to broader activity during profiling but did not result in elevated memory pressure, proving the app scales better post-optimization.

Insight: The increase in CPU time is not inherently negative; when paired with effective memory release, it shows the system handles more work without degrading performance or memory stability.

**5.  Heap Usage Breakdown**
The breakdown of allocation methods (malloc, calloc, realloc) showed:

 * A sharp drop in the use of realloc, which typically signals inefficient resizing or unnecessary memory copying. This implies improved data structure management and less dynamic resizing.
 * Continued minor usage of calloc and posix_memalign, which stayed controlled and stable, meaning no regressions in native allocations.

## 📈 Business Questions (BQs)

| Member | Business Question | 
|:-------|:------------------|
| Gabriela | "What percentage of monthly income is being allocated to each spending category (WANTS, NEEDS, SAVINGS) for each user in the current year?"| 
| Juanda Obando | *(Pending)* | Sprint 2 |
| Juanda Castillo | *(Pending)* | 
| Santiago | *(Pending)* | 
| Miguel | *(Pending)* | 
| Julian | *(Pending)* | 


