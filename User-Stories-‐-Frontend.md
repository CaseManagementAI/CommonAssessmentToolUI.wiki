# User Story 1

As a case manager, I want to easily submit client-intake information and quickly receive the RTW results of a client in a user-friendly form, so I can easily weigh the recommendations of the web application against my intuitive recommendations. 

Acceptance Criteria:

1. A form containing all the required client information (e.g. name, address, age, etc) that can easily be filled out by typing.
   1. The form should have clear labels and instructions for each field. 
   1. Validation should be implemented to ensure that the entered data is in the correct format and that required fields are not left empty.
   1. The form should be responsive and optimized for different screen sizes and devices.

1. A results page showing the Return-to-work probability and intervention recommendations.
   1. Shows the baseline RTW probability based on the ML model.
   1. Shows the RTW percentage given a set of interventions.
   1. Display the top five combinations of interventions that give the best RTW probability, ranked in descending order.
   1. Display a graph(or other visualization form) to show the differences in RTW probability before and after each intervention.
   1. A button to save the current RTW and recommendation results as a comprehensive report in a specific format(ex. CSV, PNG).

## non-functional
1. An alternative to the form would be to upload a file formatted in a specific structure and format(ex. CSV, JSON).
   1. Implement file validation to ensure the uploaded file is in the correct format and contains the necessary data.
   1. Display appropriate error messages if the file is invalid or cannot be processed.
