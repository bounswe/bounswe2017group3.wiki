# API Requirements

## 1. Functional Requirements

### 1.1 User Requirements

#### 1.1.1 Profile
- **1.1.1.1** Users shall have a profile that includes their information, interests etc.
- **1.1.1.2** Users should be able to edit their profiles.

#### 1.1.2 Contribution

- **1.1.2.1** Users shall be able to create events with POST request.
- **1.1.2.2** Users shall be able to retrieve all events with GET request.
- **1.1.2.3** Users shall be able to delete their event with DELETE request.
- **1.1.2.4** Users shall be able to update their event with PUT request.

### 1.2 System Requirements

- **1.2.1** The system shall the system should always give outputs in JSON format.
- **1.2.2** The system shall respond to GET, POST, PUT, DELETE requests only.
- **1.2.3** The system should be consistent with HTTP/1.1 standards in terms of HTTP response codes.

## 2. Nonfunctional Requirements

### 2.1 Performance
- **2.1.1** The system should be able to handle 1000 active connections at a time. 

### 2.2 Database
- **2.2.1** The system should use a SQL database to store the events.