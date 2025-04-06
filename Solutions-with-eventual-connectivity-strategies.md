

### 1. Authentication or Recovery Without Internet

- When the user **signs up** or **logs in** for the first time **without an internet connection**, an error banner will be displayed.
- This also applies when the user tries to **restore their password** but loses connection during the process.
- The same behavior is applied to **any part of the authentication or recovery flow**.
- The banner shown **depends on the OS**.

<img width="224" alt="Offline Authentication Error" src="https://github.com/user-attachments/assets/411f1d59-9add-47b5-bc3e-862606174aa7" />

---

### 2. Main Screen Without Internet

- If the user is on the **main screen** and has **no internet connection**, the data shown (such as cards and the last transaction) will be retrieved from **local cache**.
- If the user attempts to **scroll down**, a **loading icon** will appear to indicate that more data cannot be loaded without a connection with a message notifying the wifi error.
- The **balance** will automatically update **as soon as the user regains internet access**.

<img width="433" alt="Offline Main Screen" src="https://github.com/user-attachments/assets/3074418d-0422-48cb-a538-130b4ce10a6d" />


---

### 3. Making a Transaction Without Internet

- If the user attempts to make a **transaction without an internet connection**, the transaction will be **saved locally** in cache.
- It will be **automatically uploaded** when the device **reconnects to the internet**.

<img width="277" alt="Offline Transaction Cache" src="https://github.com/user-attachments/assets/ed8ea298-b990-4459-9d70-590c7f72cc4d" />

---

### 4. Map Not Available Without Internet

- The **map feature is unavailable** when there is **no internet connection**.
- A message will be displayed to inform the user.

<img width="338" alt="Map Offline" src="https://github.com/user-attachments/assets/e3cf16d7-7c6b-4f88-9d61-06cb2c29b59e" />

