### **Presentation Layer**
* The Presentation Layer of the budget tracker project is responsible for the user interface and user interactions. It includes React.js, HTML, CSS, and Tailwind CSS, all hosted on Firebase Hosting. This layer enables users to interact with the application through a browser, sending data and requests to the back end using secure REST APIs. 

### **Application Layer**
* The Application Layer leverages Spring Boot to manage business logic and expose RESTful APIs to the front end. It integrates Spring Security to handle user authentication via OAuth 2.0 or JWT, ensuring secure access. This layer is deployed on Google Cloud Run or Google App Engine, offering scalability and efficient resource management. 

### **Data Layer**
* The Data Layer employs Firebase Firestore for storing and managing user data in real-time, allowing for efficient data synchronization between clients. Firebase Authentication is also part of the Data Layer, ensuring secure and seamless user logins across all devices.