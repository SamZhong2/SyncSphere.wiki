## Purpose: 
#### Detail the structure of the Firestore database used in the app
## Database Diagram
![Current database schema](https://github.com/SamZhong2/SyncSphere/blob/main/docs/images/database_scema1.png)
#### Visual representation of the collections and documents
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
#### Details of the fields within each document, including data types and any relationships between collections.

## JSON Schema. 305Soft standard JSON schema