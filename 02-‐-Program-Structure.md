# Program Structure

![Untitled](https://github.com/user-attachments/assets/bcd27dff-6f76-4e21-bd9c-c0811ce50f5a)

Our system has two main components, each in the frontend and backend:

- Frontend
  - Views: These are the visual components/forms that the user interacts with (e.g., Login Page, Forms, Dashboards).
  - Tools: These are the "sub-forms" that are embedded inside views.
- Backend
  - Handlers: These modules handle incoming requests from the frontend, processing them and interacting with the database as needed.
  - Models: These represent the data structures used in the application. They define the properties and relationships between different entities (e.g., User, Student, Quick Student).