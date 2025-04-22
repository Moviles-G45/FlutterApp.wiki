# 🧩 Sprint 3 - Deliverables

---

## 1. Changes Made Since the Previous Sprint

- [ ] Brief summary of the changes implemented since Sprint 2.  
- [ ] Link to the changelog or documentation showing the changes.  
- [ ] Applied feedback and observations.  

---

## 9. Functionalities and Design Details

### a. Features Delivered

- List all the features that you will deliver in this sprint (including those that you already had in Sprint 2).<h4>g. Functionality Name: Nearby Shopping Notification</h4>

Description:

This feature automatically detects when a user is near a shopping mall or commercial center and sends a personalized push notification reminding them to log any recent purchases. The notification acts as a real-time prompt, helping users maintain accurate expense tracking and stay within their budget goals.

Example Notification:

🛍️ "You're near Parque La Colina Mall — Did you spend on food or shopping? Log your transaction now to stay on budget!"

Context Awareness:

The app uses geolocation services to determine proximity (within ~150 meters) to a curated list of over 20 major shopping malls in Bogotá.

If a user is detected near one of these places, a notification is triggered with relevant context.

### b. Sprint BQs (Business Questions)

- Specify your BQs for this sprint.

### c. Eventual Connectivity Strategies

-[Solutions with eventual connectivity strategies](https://github.com/Moviles-G45/FlutterApp/wiki/Solutions-with-eventual-connectivity-strategies)](https://github.com/Moviles-G45/FlutterApp/wiki/Solutions-with-eventual-connectivity-strategies)


### d. Local Storage

- **Authentication and Recovery Without Internet:**
  - **Tokens and Credentials:** Securely store user tokens and credentials in iOS Keychain after a successful authentication.
  - **Localized Messages:** Preload and store OS-specific error messages in local resources (e.g., string files) to ensure they're available offline.

- **Main Screen Without Internet:**
  - For the main app, we use SharedPreferences, which allows key-value data to be saved directly to the user's device. This strategy is part of our eventual connectivity approach and ensures a seamless experience when there's no connection. For example, we cache the monthly balance and expenses to display them immediately even if the user is offline. Additionally, we use this technique as part of our offline-first strategy, ensuring the app can continue to function with reliable data while the connection is reestablished. This solution is lightweight, persistent, and suitable for storing temporary data without requiring a complex local database.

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
  - The app implements a lightweight caching strategy using the `shared_preferences` package to ensure data availability and a smooth user experience, even without internet access. When the user is online, essential data such as balance and expenses are fetched from the backend and stored locally as key-value pairs. If the user loses connectivity, the app automatically retrieves this cached data to display on the main screen, allowing the user to continue accessing financial information without disruption. Once the connection is restored, the app refreshes the data from the backend and updates the cache accordingly, maintaining consistency between online and offline states.

