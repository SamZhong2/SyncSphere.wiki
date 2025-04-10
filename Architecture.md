<html>
<body>
<!--StartFragment--><html><head></head><body><h1>SyncSphere Architecture</h1>
<h2>Purpose: Detail the structure and components of the app, both frontend and backend.</h2>
<p>SyncSphere is built with a modern architecture that combines powerful frontend capabilities with a scalable cloud backend. Our system architecture is designed to efficiently synchronize tasks and events across multiple platforms, providing users with a seamless experience for managing their schedules.</p>
<p>The application leverages Google's API for account integration, Firebase for backend services, and FlutterFlow for frontend development. This combination allows for rapid development, cross-platform compatibility, and reliable data synchronization. The architecture emphasizes security, performance, and extensibility to ensure the application can evolve with user needs.</p>
<h2>Architecture Diagram</h2>
<p align="center">
  <img src="https://raw.githubusercontent.com/SamZhong2/SyncSphere/main/docs/images/arch.png" alt="architecture diagram" width="700">
</p>
<h2>Frontend Architecture</h2>
<h3>FlutterFlow Development Framework</h3>
<p>SyncSphere's frontend is built using FlutterFlow, a visual development platform that accelerates the creation of high-quality, responsive user interfaces. FlutterFlow enables us to design and implement complex UI components with minimal manual coding while maintaining full customization capabilities when needed.</p>
<p>Key aspects of our FlutterFlow implementation include:</p>
<ul>
<li><strong>Widget-Based UI</strong>: The interface is constructed using reusable Flutter widgets that maintain consistent design language across the application</li>
<li><strong>Responsive Design</strong>: The UI automatically adapts to different screen sizes and orientations</li>
<li><strong>State Management</strong>: Efficient state management for handling user interactions and dynamic content</li>
</ul>
<h3>Custom Functions</h3>
<p>We extend FlutterFlow's capabilities with custom Dart functions to implement specialized business logic:</p>
<ul>
<li><strong>Calendar Synchronization</strong>: Custom logic for merging and de-duplicating events from multiple sources</li>
<li><strong>Data Transformation</strong>: Functions that convert between different calendar and task formats</li>
<li><strong>Notification Handling</strong>: Custom implementation for managing and displaying user notifications</li>
</ul>
<h3>Key Frontend Components</h3>
<p>The frontend architecture consists of several major components:</p>
<ol>
<li>
<p><strong>Authentication Module</strong></p>
<ul>
<li>Login/signup screens</li>
<li>Google account integration interface</li>
<li>Email-based account creation</li>
</ul>
</li>
<li>
<p><strong>Home Dashboard</strong></p>
<ul>
<li>Consolidated task and event list</li>
<li>Quick-action buttons for adding/removing tasks</li>
<li>Navigation to detailed views</li>
</ul>
</li>
<li>
<p><strong>Calendar Interface</strong></p>
<ul>
<li>Monthly/weekly/daily view options</li>
<li>Interactive calendar navigation</li>
<li>Synchronized event display</li>
</ul>
</li>
<li>
<p><strong>Event Management</strong></p>
<ul>
<li>Event creation form</li>
<li>Event details expansion view</li>
<li>Event editing capabilities</li>
</ul>
</li>
</ol>
<h3>User Interface Design</h3>
<p>The UI design follows modern mobile application principles:</p>
<ul>
<li><strong>Material Design</strong>: Implementation of Google's Material Design guidelines for intuitive interaction</li>
<li><strong>Cross-Platform Consistency</strong>: Maintaining visual and functional consistency across iOS and Android platforms</li>
<li><strong>Performance Optimization</strong>: Efficient rendering and state management to ensure smooth user experience</li>
</ul>
<h2>Backend Architecture</h2>
<h3>Firebase Platform</h3>
<p>SyncSphere's backend is built on Google Firebase, providing a comprehensive suite of cloud services that power our application:</p>
<h4>Authentication Services</h4>
<ul>
<li><strong>Firebase Authentication</strong>: Handles user registration, login, and session management</li>
<li><strong>OAuth Integration</strong>: Supports Google account authentication</li>
<li><strong>Security Rules</strong>: Custom security rules to protect user data and application resources</li>
</ul>
<h4>Database Architecture</h4>
<p>SyncSphere uses Firebase Firestore as its primary database solution:</p>
<h5>Collections and Documents</h5>
<h6>Users Collection</h6>

Field Name | Data Type | Description
-- | -- | --
email | String | User's email address used for authentication
display_name | String | User's chosen display name for the application
photo_url | Image Path | Reference to the user's profile picture
uid | String | Unique identifier assigned during account creation
created_time | DateTime | Timestamp of account creation
phone_number | String | User's contact phone number


<p>Additional collection structures (not visible in the provided schema):</p>
<ul>
<li>Events/Tasks collections with relationships to user accounts</li>
<li>Synchronization metadata for tracking external calendar sources</li>
</ul>
<h4>Cloud Functions</h4>
<p>Firebase Cloud Functions provide serverless backend logic for:</p>
<ul>
<li><strong>API Integration</strong>: Functions that connect with external calendar APIs</li>
<li><strong>Data Synchronization</strong>: Background processes that keep calendars in sync</li>
<li><strong>Notification Management</strong>: Generation and delivery of user notifications</li>
</ul>
<h4>Analytics and Monitoring</h4>
<ul>
<li><strong>Firebase Analytics</strong>: User behavior tracking for application improvement</li>
<li><strong>A/B Testing</strong>: Framework for testing different features and UI variations</li>
<li><strong>Performance Monitoring</strong>: Tools to ensure optimal application performance</li>
</ul>
<h3>Third-Party Integrations</h3>
<h4>Google Calendar API</h4>
<ul>
<li><strong>OAuth Authentication</strong>: Secure authentication flow for accessing Google services</li>
<li><strong>Calendar Data Access</strong>: Read/write operations for Google Calendar events</li>
<li><strong>Change Notifications</strong>: Push notifications for real-time updates</li>
</ul>
<h4>Future Integration Points</h4>
<p>The backend architecture includes extension points for additional calendar and task management services:</p>
<ul>
<li>Standardized API interfaces for new service connections</li>
<li>Modular design to accommodate various data formats</li>
<li>Scalable processing pipeline for handling increased synchronization load</li>
</ul>
<h3>Data Flow Architecture</h3>
<ol>
<li><strong>User Authentication</strong>: Initial authentication through Firebase Authentication</li>
<li><strong>Service Connection</strong>: OAuth connection to external calendar services</li>
<li><strong>Data Synchronization</strong>: Periodic and event-driven synchronization of calendar data</li>
<li><strong>Local Storage</strong>: Caching of relevant data for offline access</li>
<li><strong>Real-Time Updates</strong>: Push notifications for changes from any connected service</li>
</ol></body></html><!--EndFragment-->
</body>
</html>