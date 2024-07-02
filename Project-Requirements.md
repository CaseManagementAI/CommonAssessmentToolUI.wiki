# Project Overview

**The project's objective is to develop a cloud-based web application that provides data-driven support to employment service agency caseworkers in Ontario, Canada. The application should leverage AI tools to predict the likelihood of return-to-work (RTW) for each client's case and make intervention recommendations based on the predicted probability. It should include an intuitive interface that allows users to input client information manually or upload data files in various formats.**

### Example web application: [_clearviction_](https://clearviction.org/) ([GitHub](https://github.com/clearviction-devs/clearviction-wa?tab=readme-ov-file))

# Functional Requirements

### Case Management

1. Clients should be able to create new employment service cases and input client information (e.g., demographics, employment history, medical conditions).
1. Support for manual data entry through forms (include validation of input)
1. Case managers should have the ability to view and update existing case details for all their clients (get from the database).

### Prediction and Recommendation System

1. The application should use AI models to predict the baseline likelihood (probability) of each client's ability to return-to-work.
1. Based on the prediction and case details, the system should recommend appropriate interventions or support services.
1. The application should predict the client's ability to return to work after the suggested interventions are applied, demonstrating the impact of interventions on RTW probability.
1. The model should be continuously updated and improved using outcome data, enabling the system to learn from previous experiences.


# Non-Functional Requirements

### Security and Privacy

1. Encryption of sensitive client data at rest and in transit.
1. Login Authorization and access controls.

### Scalability and Performance

1. The application should be able to handle a large volume of cases and data.
1. Efficient data processing and model inference performance.
1. Support for uploading data files in various formats (e.g., CSV, Excel).

### Availability and Reliability

1. Cloud Platform deployment.
1. High uptime and availability, with minimal scheduled downtime.
1. Robust disaster recovery and backup mechanisms for data protection.

**Usability and User Experience**

1. Intuitive and user-friendly interface for caseworkers and clients.
1. Responsive design for various devices and screen sizes.
1. Comprehensive documentation and supporting files.


