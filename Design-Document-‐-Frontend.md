# Case Management AI 🤖 - Frontend Design Document

## 1. Introduction
This design document outlines the design and architecture of the front-end application for the Case Management AI project.

## 2. Application Overview
The Case Management AI project is a cloud-based web application designed to assist caseworkers in managing client cases and providing personalized interventions and support services. The frontend application serves as the primary user interface for caseworkers to interact with the system.

## 3. Technology Stack
- **React**: A JavaScript library/frame for building user interfaces.
  * Pros: rich ecosystem, reusable components, works well with VScode IDE, the team is familiar with this framework.
  * Cons: lack of structure, and frequent updates.
  * Alternatives considered: Angular (more structured, but steeper learning curve), Vue.js (smaller footprint, but fewer resources).
- **TypeScript/JavaScript**: The primary programming language used for the frontend application. TypeScript is a superset of JavaScript
  * Pros: Static type-checking which can lead to more robust and reliable code. The team is willing to learn this language with strong JavaScript foundation.
  * Cons: Additional learning curve.
  * Alternatives: Pure JavaScript (more widely adopted, no type-checking).
- **HTML5/CSS**: A markup language for webpages and stylesheet for user interfaces.

## 4. Application Structure
The application follows a modular structure, with components organized into separate folders based on functionality. 

- `components`: Reusable UI components (e.g., forms, tables, charts).
- `pages`: Representing different pages/views of the application (e.g., home, case management, prediction system).
- `services`: Utility functions and services for making API calls, data transformations, etc.
- `store`: store configuration and state management.
- `styles`: Global styles and theme definitions.
- `utils`: Shared utility functions.

**- Software Architecture Diagram**

<img src="https://github.com/CaseManagementAI/CommonAssessmentToolUI/assets/103229094/7d36e437-4f49-41a9-a707-7e96a056ce4a" width="500">

* [Lucid Chart](https://lucid.app/documents#/documents?folder_id=recent)

## 5. Design Patterns and Best Practices
- **Component-Based Architecture**: The application is built by React's component-based architecture, promoting code reusability and modularity.
- **Single Responsibility**: Components are designed to have a single responsibility, separating presentational and container components.
- **Responsive Design**: The application is designed to be responsive and accessible on different devices and screen sizes.
- **Linting and Formatting**: Consistent code style is enforced using ESLint and Prettier.

## 6. User Interface and Experience
**Example Interface**: [_clearviction_](https://clearviction.org/) ([GitHub](https://github.com/clearviction-devs/clearviction-wa?tab=readme-ov-file))
- **Intuitive and User-Friendly Interface**: The user interface is designed to be intuitive and easy to use, with clear navigation and well-organized components.
- **Responsive Design**: The application is optimized for various devices and screen sizes, providing a consistent user experience across different platforms.
- **Error Handling and Validation**: error handling and validation mechanisms are implemented to provide a smooth user experience and prevent data entry errors.

## 7. Security and Privacy
- **Encryption**: Sensitive client data is encrypted at rest and in transit using industry-standard encryption protocols.
- **Authentication and Authorization**: The application implements a secure authentication and authorization system, with role-based access control for caseworkers and administrative users.
- **Data Privacy**: The application adheres to relevant data privacy regulations and best practices, ensuring the protection of client information.

## 8. Deployment and Hosting
- There will be two versions of the application: one for testing and one for actual use.
- The frontend application will be deployed and hosted on a cloud platform, preferably via Amazon Web Services(AWS).

(❗️ p.s. This front-end design document should be updated as the project evolves or new requirements emerge.)