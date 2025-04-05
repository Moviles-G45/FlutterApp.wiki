# 🧩 Sprint 3 - Deliverables

---

## 1. Changes Made Since the Previous Sprint

- [ ] Brief summary of the changes implemented since Sprint 2.  
- [ ] Link to the changelog or documentation showing the changes.  
- [ ] Applied feedback and observations.  

---

## 9. Functionalities and Design Details

### a. Features Delivered

- List all the features that you will deliver in this sprint (including those that you already had in Sprint 2).

### b. Sprint BQs (Business Questions)

- Specify your BQs for this sprint.

### c. Eventual Connectivity Strategies

-[Solutions with eventual connectivity strategies](https://github.com/Moviles-G45/FlutterApp/wiki/Solutions-with-eventual-connectivity-strategies)](https://github.com/Moviles-G45/FlutterApp/wiki/Solutions-with-eventual-connectivity-strategies)


### d. Local Storage

- **Authentication and Recovery Without Internet:**
  - **Tokens and Credentials:** Securely store user tokens and credentials in iOS Keychain after a successful authentication.
  - **Localized Messages:** Preload and store OS-specific error messages in local resources (e.g., string files) to ensure they're available offline.

- **Main Screen Without Internet:**
  - **Essential Data:** Save key information like cards and recent transactions in a local database (using Core Data or SQLite), so the app can display them when offline.

- **Transactions Without Internet:**
  - **Transaction Queue:** Persist transactions initiated without internet in durable local storage (Core Data/SQLite) to be synced automatically once the device reconnects.
  - **Data Security:** Implement encryption or verification mechanisms to ensure the integrity and confidentiality of stored transactions.

### e. Multi-threading Strategies

- Specify what is your multi-threading strategy.

### f. Caching

- **Main Screen Without Internet:**
  - **Images and Visual Assets:** Use an in-memory caching system (e.g., `NSCache`) to store images and other UI resources, allowing quick rendering of the interface.
  - **Loading Indicators:** Show a spinner or loading icon to indicate that more data can’t be fetched, while using cached content to maintain responsiveness.

- **Transactions Without Internet:**
  - **Optimistic UI Updates:** Use in-memory caching to instantly reflect a "pending" transaction status in the UI, giving the user immediate feedback while waiting for sync.

- **Map Without Internet (Optional):**
  - **Map Tile Caching (Future Option):** Although maps are disabled offline, if limited offline map functionality is added later, you could cache selected map tiles to disk for specific regions—just be mindful of storage size.

