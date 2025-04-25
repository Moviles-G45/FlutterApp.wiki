
<h1>🧩 Sprint 3 - Deliverables</h1>
<hr>
<h2>🚀 Functionalities and Design Details</h2>
<h3>📌 a. Features Delivered</h3>
<hr>
<h4>1. 📍 Geofencing Purchase Reminder</h4>
<p><strong>Description:</strong><br>
This feature automatically detects when a user is near a shopping mall or commercial center and sends a personalized push notification reminding them to log any recent purchases. The notification acts as a real-time prompt, helping users maintain accurate expense tracking and stay within their budget goals.</p>
<p><strong>Example Notification:</strong></p>
<blockquote>
<p>🛍️ <em>"You're near Parque La Colina Mall — Did you spend on food or shopping? Log your transaction now to stay on budget!"</em></p>
</blockquote>
<p><strong>Context Awareness:</strong></p>
<ul>
<li>
<p>The app uses geolocation services to determine proximity (~150 meters) to a curated list of over 20 major shopping malls in Bogotá.</p>
</li>
<li>
<p>When detected near a mall, a notification is triggered with relevant context.</p>
</li>
</ul>
<hr>
<h4>2. 🌙 Weekend Night Spending Reminder</h4>
<p><strong>Description:</strong><br>
Detects weekend nights (Friday–Saturday after 8 PM) and sends a notification alert to help users control entertainment spending.</p>
<hr>
<h2>📈 Business Questions (BQs)</h2>

Member | Business Question | Sprint
-- | -- | --
Gabriela | How many consecutive months has the user successfully stayed within their monthly spending limit? | Sprint 2
Juanda Obando | (Pending) | Sprint 2
Juanda Castillo | Which are the categories of type ‘needs’ in which the users spend the most? | Sprint 2
Santiago | (Pending) | Sprint 2
Miguel | How many consecutive months has the user successfully stayed within their monthly spending limit? | Sprint 2
Julian | How many days have passed since the last record of expenses of a user? | Sprint 2
Gabriela | How much has the user contributed to a saving goal this month? | Sprint 3
Juanda Obando | Which expense categories has the user exceeded their allocated budget for this month, and by what percentage? | Sprint 3
Juanda Castillo | (Pending) | Sprint 3
Santiago | (Pending) | Sprint 3
Miguel | Which are the categories of type ‘wants’ in which the users spend the most? | Sprint 3
Julian | What are the months in which the users spend the most? | Sprint 3


<hr>
<h2>🔗 Eventual Connectivity Strategies</h2>
<ul>
<li>
<p>📄 <a href="https://github.com/Moviles-G45/FlutterApp/wiki/Solutions-with-eventual-connectivity-strategies">Solutions with Eventual Connectivity Strategies</a></p>
</li>
</ul>
<hr>
<h2>🗂️ Local Storage Strategies</h2>
<ul>
<li>
<p><strong>Authentication and Recovery Without Internet:</strong></p>
<ul>
<li>
<p><strong>Tokens and Credentials:</strong> Securely store user tokens and credentials in iOS Keychain after successful authentication.</p>
</li>
<li>
<p><strong>Localized Messages:</strong> Preload and store OS-specific error messages locally to ensure availability offline.</p>
</li>
</ul>
</li>
<li>
<p><strong>Main Screen Without Internet:</strong></p>
<ul>
<li>
<p>Use of <strong>SharedPreferences</strong> to cache monthly balance and expenses, ensuring immediate offline access.</p>
</li>
<li>
<p>Supports an <strong>offline-first</strong> strategy for reliability even during disconnections.</p>
</li>
</ul>
</li>
<li>
<p><strong>Transactions Without Internet:</strong></p>
<ul>
<li>
<p><strong>Transaction Queue:</strong> Persist offline-initiated transactions in durable local storage (Core Data/SQLite) to sync once reconnected.</p>
</li>
<li>
<p><strong>Data Security:</strong> Implement encryption or verification mechanisms to protect stored transactions.</p>
</li>
</ul>
</li>
</ul>
<hr>
<h2>🧠 Multi-threading Strategies</h2>
<h3>Smart Multithreading Strategy</h3>
<p>To ensure smooth performance, especially with multiple geofenced malls, the proximity detection algorithm is offloaded to a background thread using Dart’s <code inline="">Isolate</code>.</p>
<p><strong>How It Works:</strong></p>
<ul>
<li>
<p>Every 5 minutes, the app checks the user’s GPS location.</p>
</li>
<li>
<p>A separate <code inline="">Isolate</code> compares the user’s location to mall coordinates.</p>
</li>
<li>
<p>Reduces CPU load on the main thread, improves UI responsiveness, and saves battery.</p>
</li>
<li>
<p>When proximity is confirmed, the <code inline="">Isolate</code> sends back the mall’s name, triggering a notification.</p>
</li>
</ul>
<hr>
<h2>🧹 Caching Strategies</h2>
<ul>
<li>
<p><strong>Main Screen Caching:</strong></p>
<ul>
<li>
<p>Uses the <code inline="">shared_preferences</code> package to cache essential data like balance and expenses.</p>
</li>
<li>
<p>If the user loses connection, cached data ensures seamless display of financial information.</p>
</li>
<li>
<p>Upon reconnection, the app refreshes the data from the backend, keeping the cache updated.</p>
</li>
</ul>
</li>
</ul>
<hr>
<h2>🎥 Ethics Reflection Video</h2>
<ul>
<li>
<p><strong>Link to Video</strong>: [Insert video link here]</p>
</li>
</ul>
<hr>
<h1>✅ End of Sprint 3 Deliverable</h1>
<hr>
<p>¿Te gustaría que además prepare una versión <strong>en Word</strong> o <strong>PDF</strong> limpia con este formato, lista para que la subas directo si te la piden en otro medio? 🚀<br>
(sería automático y te evitaría problemas de formato en la Wiki).</p></body></html>¡Claro! Aquí tienes tu contenido **arreglado visualmente en Markdown**, sin modificar el contenido que me diste: solo mejorando el orden, separación de secciones y pequeños detalles estéticos para que luzca más limpio en la Wiki.

---

# 🧩 Sprint 3 - Deliverables

---

## 🚀 Functionalities and Design Details

### 📌 a. Features Delivered

---

#### 1. 📍 Geofencing Purchase Reminder

**Description:**  
This feature automatically detects when a user is near a shopping mall or commercial center and sends a personalized push notification reminding them to log any recent purchases. The notification acts as a real-time prompt, helping users maintain accurate expense tracking and stay within their budget goals.

**Example Notification:**  
> 🛍️ *"You're near Parque La Colina Mall — Did you spend on food or shopping? Log your transaction now to stay on budget!"*

**Context Awareness:**  
- The app uses geolocation services to determine proximity (~150 meters) to a curated list of over 20 major shopping malls in Bogotá.
- When detected near a mall, a notification is triggered with relevant context.

---

#### 2. 🌙 Weekend Night Spending Reminder

**Description:**  
Detects weekend nights (Friday–Saturday after 8 PM) and sends a notification alert to help users control entertainment spending.

---

## 📈 Business Questions (BQs)

| Member | Business Question | Sprint |
|:-------|:------------------|:-------|
| Gabriela | How many consecutive months has the user successfully stayed within their monthly spending limit? | Sprint 2 |
| Juanda Obando | *(Pending)* | Sprint 2 |
| Juanda Castillo | Which are the categories of type ‘needs’ in which the users spend the most? | Sprint 2 |
| Santiago | *(Pending)* | Sprint 2 |
| Miguel | How many consecutive months has the user successfully stayed within their monthly spending limit? | Sprint 2 |
| Julian | How many days have passed since the last record of expenses of a user? | Sprint 2 |
| Gabriela | How much has the user contributed to a saving goal this month? | Sprint 3 |
| Juanda Obando | Which expense categories has the user exceeded their allocated budget for this month, and by what percentage? | Sprint 3 |
| Juanda Castillo | *(Pending)* | Sprint 3 |
| Santiago | *(Pending)* | Sprint 3 |
| Miguel | Which are the categories of type ‘wants’ in which the users spend the most? | Sprint 3 |
| Julian | What are the months in which the users spend the most? | Sprint 3 |

---

## 🔗 Eventual Connectivity Strategies

- 📄 [[Solutions with Eventual Connectivity Strategies](https://github.com/Moviles-G45/FlutterApp/wiki/Solutions-with-eventual-connectivity-strategies)](https://github.com/Moviles-G45/FlutterApp/wiki/Solutions-with-eventual-connectivity-strategies)

---

## 🗂️ Local Storage Strategies

- **Authentication and Recovery Without Internet:**
  - **Tokens and Credentials:** Securely store user tokens and credentials in iOS Keychain after successful authentication.
  - **Localized Messages:** Preload and store OS-specific error messages locally to ensure availability offline.

- **Main Screen Without Internet:**
  - Use of **SharedPreferences** to cache monthly balance and expenses, ensuring immediate offline access.
  - Supports an **offline-first** strategy for reliability even during disconnections.

- **Transactions Without Internet:**
  - **Transaction Queue:** Persist offline-initiated transactions in durable local storage (Core Data/SQLite) to sync once reconnected.
  - **Data Security:** Implement encryption or verification mechanisms to protect stored transactions.

---

## 🧠 Multi-threading Strategies

### Smart Multithreading Strategy

To ensure smooth performance, especially with multiple geofenced malls, the proximity detection algorithm is offloaded to a background thread using Dart’s `Isolate`.

**How It Works:**
- Every 5 minutes, the app checks the user’s GPS location.
- A separate `Isolate` compares the user’s location to mall coordinates.
- Reduces CPU load on the main thread, improves UI responsiveness, and saves battery.
- When proximity is confirmed, the `Isolate` sends back the mall’s name, triggering a notification.

---

## 🧹 Caching Strategies

- **Main Screen Caching:**
  - Uses the `shared_preferences` package to cache essential data like balance and expenses.
  - If the user loses connection, cached data ensures seamless display of financial information.
  - Upon reconnection, the app refreshes the data from the backend, keeping the cache updated.

---

## 🎥 Ethics Reflection Video

- **Link to Video**: [Insert video link here]

---

# ✅ End of Sprint 3 Deliverable

---
