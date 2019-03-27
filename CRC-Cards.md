**CRC Cards**

**Iteration 1:**

| **Class User**    | |
| ---------- | ---------- |
| **Description** | The user class manipulates all the information related to User |
|     |    |
| **Responsibility** | **Collaborator** |
|  Add, modify User attributes | User Type |
|  Validate Email for unique constraint | |
|  Register New Student Type User | |
|  Validate Login  | |
  


**Iteration 2:**

| **Class Course**    ||
| ---------- | ---------- |
| **Description** | The course class manipulates all the information related to Course|
|     |    |
| **Responsibility** | **Collaborator** |
|  Add, modify, delete and read Course attributes | Event |
|  Ensure a course is attached to a User | |

| **Class Event**     ||
| ---------- | ---------- |
| **Description** | The event class manipulates all the information related to Event|
|     |    |
| **Responsibility** | **Collaborator** |
|  Add, modify, delete and read Event attributes | EventType and Course |
|  Ensure an Event is attached to a Course, and thus, a User | |

| **Class Notification**     ||
| ---------- | ---------- |
| **Description** | The notification class manipulates all the information related to notifying an event for the user|
|     |    |
| **Responsibility** | **Collaborator** |
|  Add, modify, delete and read notification attributes  | Event |
|  Ensure a notification is attached to an event of a course, and thus, a User | |
  