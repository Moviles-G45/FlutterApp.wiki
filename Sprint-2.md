<h2>🧾 Sprint 2 – Deliverable Wiki</h2>
<h3>📌 1. Business Questions (BQs)</h3>

Type | Question | Implemented | Rationale
-- | -- | -- | --
1 | What are the main challenges students face when managing their money independently? | ❌ | User research insight
1° | How long does it take to open the application? | ✅ | Monitors app performance
2° | How many days have passed since the last record of expenses of a user? | ✅ | Tracks user engagement
2° | Which expense categories has the user exceeded their allocated budget for this month, and by what percentage? | ✅ | Enables proactive budgeting alerts
2° | How many consecutive months has the user successfully stayed within their monthly spending limit? | ✅ | Encourages positive financial habits
2 | Which debt has the user not paid this month? | ❌ | Useful for financial reminders
2 | How much has the user contributed to a saving goal this month? | ❌ | Tracks saving consistency
3 | What new tools can make it faster and easier for students to track their daily expenses? | ❌ | Helps define product improvements
3 | What app features can encourage users to save money more effectively? | ❌ | Supports feature prioritization
3 | What system performance or usability issues contribute to users abandoning financial management apps? | ❌ | Helps improve user retention
4° | What are the common financial spending patterns in the youth? | ✅ | Helps with user segmentation
4 | What are the months in which the users spend the most? | ❌ | Supports tailored recommendations
5° | What percentage of reported bugs directly affect core business functionality? | ✅ | Prioritizes critical bug fixes
5 | How does app performance impact user retention over time? | ❌ | Measures long-term technical impact


<blockquote>
<p><strong>Note</strong>: All type 2 questions were updated from Sprint 1. The bold ones with a ° are already implemented.</p>
</blockquote>
<hr>
<h3>✅ 2. List of Implemented Features (IF)</h3>
<h4>a. Functionality Using a Phone Sensor</h4>
<p>📍 <strong>ATM Locator with Integrated GPS</strong></p>
<ul>
<li>The app uses the <strong>device’s GPS sensor</strong> to display a <strong>real-time map of nearby Servibanca ATMs</strong>, helping users withdraw cash efficiently.</li>
</ul>

<img src="https://github.com/user-attachments/assets/d05e2ac9-ef2e-4a29-9b07-e69e561d2a9f" width="300">
<img src="https://github.com/user-attachments/assets/3931200b-6a6b-4d3d-934d-1a97ea95360a" width="300">

<h4>b. Functionality Answering a Type 2 Question</h4>
<p>📊 <strong>Budget Exceeding Alerts with Dynamic Notification Banner</strong></p>
<ul>
<li>Analyzes monthly expenses to <strong>detect overspending per category</strong>, displays a <strong>banner with the overspending percentage</strong>, and suggests budget adjustments.</li>
</ul>

<img src="https://github.com/user-attachments/assets/588a2572-1e2f-43fb-99a4-dd6f2f19e045" width="300">

<h4>c. Context-Aware Functionality</h4>
<p>🌙 <strong>Weekend Night Spending Reminder</strong></p>
<ul>
<li>Detects <strong>weekend nights (Friday–Saturday after 8 PM)</strong> and sends a <strong>proactive alert</strong> to help users <strong>control entertainment spending</strong>.</li>
</ul>

<img src="https://github.com/user-attachments/assets/9202a84d-1797-4147-9719-ffc7ccd65127" width="300">

<h4>d. Smart Feature</h4>
<p>🤖 <strong>AI-Powered Automatic Expense Categorization</strong></p>
<ul>
<li>The app uses an <strong>AI assistant</strong> to predict and <strong>automatically categorize expenses</strong> based on <strong>description, merchant, and user history</strong>.</li>
</ul>


<h4>e. User Authentication Feature</h4>
<p>🔐 <strong>Secure Login with Multi-Factor Authentication (MFA)</strong></p>
<ul>
<li>Users can log in via <strong>email/password</li>

<img src="https://github.com/user-attachments/assets/6257869f-efc2-47a6-85f4-c0be58f78a2b" width="300">

<img src="https://github.com/user-attachments/assets/fa4f268a-03c2-451f-919b-7ae8af4e869b" width="300">


</ul>
<h4>f. Functionality Using External Services</h4>
<p>📩 <strong>Automated Monthly Expense Report</strong></p>
<ul>
<li>Generates a <strong>detailed monthly financial report</strong> and <strong>sends it to the user via email</strong>, using a <strong>backend cloud service</strong>.</li>
<img src="https://github.com/user-attachments/assets/3bfd7b92-12a9-4cdb-bd6d-d2acd15f5fa8" width="300">
<h4>g. Functionality Name: Nearby Shopping Notification</h4>

Description:

This feature automatically detects when a user is near a shopping mall or commercial center and sends a personalized push notification reminding them to log any recent purchases. The notification acts as a real-time prompt, helping users maintain accurate expense tracking and stay within their budget goals.

Example Notification:

🛍️ "You're near Parque La Colina Mall — Did you spend on food or shopping? Log your transaction now to stay on budget!"

Context Awareness:

The app uses geolocation services to determine proximity (within ~150 meters) to a curated list of over 20 major shopping malls in Bogotá.

If a user is detected near one of these places, a notification is triggered with relevant context.


</ul>


<hr>
<h3>📊 3. Analytics Pipeline (AP)</h3>
<p>📌 <strong>Analytics Stack Pipeline Diagram</strong><br>
<img src="https://github.com/user-attachments/assets/302d63c7-83b1-4702-b978-99612a5204ff" width="700">

<h4>Description of the Pipeline:</h4>
<ol>
<li><strong>Data Collection</strong> – User activity: expenses, logins, GPS location.</li>
<li><strong>Preprocessing (Backend)</strong> – Cleansing, transformation, enrichment.</li>
<li><strong>Storage</strong> – Cloud SQL, Firebase and Cloud Storage.</li>
<li><strong>Analytics Engine</strong> – Runs queries and aggregates data to answer BQs using BigQuery.</li>
<li><strong>Visualization</strong> – Answers are shown through banners, charts, and reports in Power BI.</li>
</ol>
<hr>
<h3>🏗️ 4. Architecture Design (AD)</h3>
<p>📌 <strong>Used Patterns:</strong></p>
<ul>
<li><strong>MVVM</strong> – Separation of View, ViewModel, and Model for better testability.</li>
<li><strong>Singleton</strong> – Manages session and global app state.</li>
<li><strong>Facade</strong> – Provides unified access to services (e.g., API, sensors).</li>
<li><strong>DAO (Data Access Object)</strong> – Encapsulates data access logic (local DB).</li>
<li><strong>DTO (Data Transfer Object)</strong> – Secure data exchange between layers.</li>
<li><strong>Observer</strong> – Updates UI in real-time based on data changes.</li>
</ul>
<p>📌 <strong>Architecture Diagrams:</strong><br>
<em>(Add component/class/data flow diagrams here)</em></p>
<p>📌 <strong>Design Rationale:</strong><br>
The <strong>MVVM pattern</strong> was chosen to promote clean separation of concerns and enhance code maintainability. <strong>Singleton</strong> ensures consistent state across the app. <strong>Facade</strong> simplifies interaction with APIs and hardware. <strong>DAO</strong> and <strong>DTO</strong> improve data modularity. <strong>Observer</strong> enables real-time UI updates.</p>
<img src="https://github.com/user-attachments/assets/c8c6192c-f7f0-4c23-8e54-ad371c55ef35">



<h3>🎥 5. Ethic Video</h3>
<p>📌 <strong>Ethical Considerations:</strong><br>
This video highlights the main ethical principles considered during the development of the project, such as data privacy, and the importance of financial inclusion for students.</p>

<p>📌 <strong>Watch the Video:</strong><br>
<a href="https://drive.google.com/file/d/1h0bXtr4x0F_YKONQKKptK2iDulE02dkf/view?usp=drive_link" target="_blank">👉 Click here to view the Ethic Video</a></p>

