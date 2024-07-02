# User Story 1

As a case manager, I want to easily submit client-intake information and quickly receive the RTW results of a client in a user-friendly form, so I can easily weigh the recommendations of the web application against my intuitive recommendations. I can also check the existing client cases for references.

Acceptance Criteria:

1. Navigation Bar:
   1. The home page should have a navigation bar that includes links to both the prediction form and the search page.
   1. The navigation bar should be easy to access and clearly labeled.
   1. The navigation bar should be responsive and optimized for different screen sizes and devices.


1. A form containing all the required client information (e.g. name, address, age, etc) that can easily be filled out by typing.
   1. The form should have clear labels and instructions for each field. 
   1. Validation should be implemented to ensure the entered data is in the correct format. Provide guidance on how to resolve common errors.
   1. The form should be responsive and optimized for different screen sizes and devices.

1. A results page showing the Return-to-work probability and intervention recommendations.
   1. Shows the baseline RTW probability based on the ML model.
   1. Shows the RTW percentage given a set of interventions.
   1. Display the top five combinations of interventions that give the best RTW probability, ranked in descending order.
   1. Display a graph(or other visualization form) to show the differences in RTW probability before and after each intervention.
   1. Include a clear way to navigate back to the form from the results page.
   1. Implement a "Reset" or "New Case" button to clear the form and start over

1. Loading animation in case the prediction algorithm takes time:
   1. Display a loading animation while the form is being submitted and the AI model is processing the data.
   1. The loading animation should be visually appealing and consistent with the overall design of the application.
   1. The loading page should provide a cancel or async button in the case of the longtime running of the AI model

1. A search page to access client data:
   1. a series of selections that filter the search range.
   1. a button to implement search action and enter the client information page (database)

