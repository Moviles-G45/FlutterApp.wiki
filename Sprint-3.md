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

## 🧠 Smart Multithreading Strategy

To ensure smooth performance, especially as the list of monitored malls grows, the proximity detection algorithm is offloaded to a background thread using Dart’s `Isolate`. Is important because geolocation + bulk distance checking can be performance-intensive. Also because running this in a background thread avoids UI lag and improves battery efficiency. And finallt, this is especially scalable if the app expands to support hundreds of geofenced locations.

**How It Works:**

- The app continuously runs a timer (every 5 minutes) to check the user's current GPS location.
- A separate `Isolate` is spawned to compare this location against the list of mall coordinates.
- This offloads CPU work (such as multiple distance calculations) away from the main UI thread, ensuring that the app remains responsive.
- If the user is close to a mall, the `Isolate` sends back the mall’s name, and a local notification is displayed and recorded.

---


### f. Caching

- **Main Screen Without Internet:**
  - **Images and Visual Assets:** Use an in-memory caching system (e.g., `NSCache`) to store images and other UI resources, allowing quick rendering of the interface.
  - **Loading Indicators:** Show a spinner or loading icon to indicate that more data can’t be fetched, while using cached content to maintain responsiveness.

- **Transactions Without Internet:**
  - **Optimistic UI Updates:** Use in-memory caching to instantly reflect a "pending" transaction status in the UI, giving the user immediate feedback while waiting for sync.

- **Map Without Internet (Optional):**
  - **Map Tile Caching (Future Option):** Although maps are disabled offline, if limited offline map functionality is added later, you could cache selected map tiles to disk for specific regions—just be mindful of storage size.

