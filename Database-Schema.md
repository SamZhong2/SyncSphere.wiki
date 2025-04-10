## Purpose: 
SyncSphere utilizes Firebase Firestore as its primary database solution to support the application's core functionality. The database structure is designed to efficiently store and manage user profiles and their associated calendar information. Our Firestore implementation follows a document-oriented NoSQL approach that provides the flexibility and scalability required for a cross-platform synchronization application.

The database architecture centers around a User collection that stores essential user profile data including authentication information, personal details, and preferences. This structure enables rapid user authentication, personalized experiences, and secure data management across the application. Each user document contains standardized fields such as email, display name, and unique identifiers that form the foundation of our data model.

The database schema is intentionally designed to support future expansion of the application's capabilities while maintaining efficient query performance. All user-related documents follow a strict schema validation process to ensure data integrity throughout the application lifecycle.
## Database Diagram
![Current database schema](https://github.com/SamZhong2/SyncSphere/blob/main/docs/images/database_scema1.png)
## Collections and Documents 
### Users
| Field Name    | Data Type  | Description |
|---------------|------------|-------------|
| email         | String     | - Users email|
| display_name  | String     | - Users desired display name on app | 
| photo_url     | Image Path | - Users profile picture that they upload | 
| uid           | String     | - Users id number that is assigned upon account creation
| created_time  | DateTime   | - Data/time upon account creation | 
| phone_number  | String     | - Phone number entered by user |
## Fields and Data Types 
### email
#### Our email field is stored as a string that is entered by the user on account creation. We also use this field for the user login after an account has been created.
### display_name
#### Display name, stored as a string is the name that a user will show up as on our app. This field is entered by the user upon account creation and is stored to be used for future reference on the app.
### photo_url
#### Photo URL is the users profile picture they would like to have displayed on the app. The image URL is stored as an image path in our database. 
### uid
#### This is the users ID that is stored upon account creation, this field is stored as a string from our users. 
### created_time
#### This is our created time field that will record when the account is created, this is stored in Date Time format.
### phone_number
#### This is the phone number field, this is recorded and inputted by the user upon account creation. This field is stored as a string since it may contain extensions or dashes. 

## JSON Schema. 305Soft standard JSON schema
```
{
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
```