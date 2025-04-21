<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Database Documentation</h1>
<h2>Purpose:</h2>
<p>SyncSphere utilizes Firebase Firestore as its primary database solution to support the application's core functionality. The database structure is designed to efficiently store and manage user profiles and their associated calendar information. Our Firestore implementation follows a document-oriented NoSQL approach that provides the flexibility and scalability required for a cross-platform synchronization application.</p>
<p>The database architecture centers around a User collection that stores essential user profile data including authentication information, personal details, and preferences. This structure enables rapid user authentication, personalized experiences, and secure data management across the application. Each user document contains standardized fields such as email, display name, and unique identifiers that form the foundation of our data model.</p>
<p>The database schema now includes calendar functionality through a dedicated Calendar collection that relates to users via their Google ID (uid). This relationship allows for efficient synchronization of calendar events across devices while maintaining data integrity.</p>
<p>The database schema is intentionally designed to support future expansion of the application's capabilities while maintaining efficient query performance. All user-related and calendar-related documents follow a strict schema validation process to ensure data integrity throughout the application lifecycle.</p>
<h2>Database Diagram</h2>
<p><img src="https://github.com/SamZhong2/SyncSphere/blob/main/docs/images/schema.png" alt="Database schema"></p>
<h2>Collections and Documents</h2>
<h3>Users</h3>

Field Name | Data Type | Description
-- | -- | --
email | String | - Users email
display_name | String | - Users desired display name on app
photo_url | Image Path | - Users profile picture that they upload
uid | String | - Users id number that is assigned upon account creation
created_time | DateTime | - Data/time upon account creation
phone_number | String | - Phone number entered by user


<h2>Fields and Data Types</h2>
<h3>User Fields</h3>
<h4>email</h4>
<p>Our email field is stored as a string that is entered by the user on account creation. We also use this field for the user login after an account has been created.</p>
<h4>display_name</h4>
<p>Display name, stored as a string is the name that a user will show up as on our app. This field is entered by the user upon account creation and is stored to be used for future reference on the app.</p>
<h4>photo_url</h4>
<p>Photo URL is the users profile picture they would like to have displayed on the app. The image URL is stored as an image path in our database.</p>
<h4>uid</h4>
<p>This is the users ID that is stored upon account creation, this field is stored as a string from our users. This unique identifier serves as a link between the Users collection and the Calendar collection.</p>
<h4>created_time</h4>
<p>This is our created time field that will record when the account is created, this is stored in Date Time format.</p>
<h4>phone_number</h4>
<p>This is the phone number field, this is recorded and inputted by the user upon account creation. This field is stored as a string since it may contain extensions or dashes.</p>
<h3>Calendar Fields</h3>
<h4>calendar_name</h4>
<p>The calendar_name field stores the name of the calendar as a string. This provides a human-readable identifier for the calendar within the application interface.</p>
<h4>calendar_description</h4>
<p>The calendar_description field contains a JSON object with descriptive information about the calendar. This structured format allows for flexible and extensible metadata storage.</p>
<h4>calendar_json</h4>
<p>The calendar_json field stores the complete calendar data in JSON format, enabling efficient serialization and deserialization of calendar information during synchronization operations.</p>
<h4>uid</h4>
<p>The uid field stores a string value that corresponds to the Google ID of the user who owns the calendar. This field serves as a foreign key that links the calendar to a specific user account in the Users collection.</p>
<h4>event_titles</h4>
<p>The event_titles field contains an array of strings representing the titles of events in the calendar. This array provides quick access to event names without requiring full event object retrieval.</p>
<h4>events</h4>
<p>The events field contains an array of event objects, each representing a scheduled event in the calendar. Each event object includes the event name, description, and a JSON representation of the complete event data.</p>
<h3>Event Fields</h3>
<h4>event_name</h4>
<p>The event_name field stores the name of the event as a string value, providing a concise identifier for the event within the calendar.</p>
<h4>event_description</h4>
<p>The event_description field contains a string description of the event, offering additional context and details about the scheduled activity.</p>
<h4>event_json</h4>
<p>The event_json field stores the complete event data in JSON format, enabling comprehensive storage of event properties, including dates, times, locations, and other relevant information.</p>
<h2>JSON Schema. 305Soft standard JSON schema</h2>
<h3>Users Schema</h3>
<pre><code class="language-json">{
  "type": "object",
  "title": "users",
  "required": ["email"],
  "properties": {
    "email": {
      "type": "string"
    },
    "display_name": {
      "type": "string"
    },
    "photo_url": {
      "type": "string",
      "format": "uri-reference"
    },
    "uid": {
      "type": "string"
    },
    "created_time": {
      "type": "string",
      "format": "date-time"
    },
    "phone_number": {
      "type": "string"
    }
  }
}
</code></pre>
<h3>Calendar Schema</h3>
<pre><code class="language-json">{
  "type": "object",
  "title": "calendar",
  "required": ["calendar_name", "uid"],
  "properties": {
    "calendar_name": {
      "type": "string"
    },
    "calendar_description": {
      "type": "object"
    },
    "calendar_json": {
      "type": "object"
    },
    "uid": {
      "type": "string"
    },
    "event_titles": {
      "type": "array",
      "items": {
        "type": "string"
      }
    },
    "events": {
      "type": "array",
      "items": {
        "type": "object",
        "properties": {
          "event_name": {
            "type": "string"
          },
          "event_description": {
            "type": "string"
          },
          "event_json": {
            "type": "object"
          }
        }
      }
    }
  }
}
</code></pre></body></html><!--EndFragment-->
</body>
</html>