 AutomationExercise API Testing (Postman Collection)

This project contains a complete API testing suite for the AutomationExercise practice API, created with Postman.

It includes:

✔ Positive test scenarios
✔ Negative test scenarios
✔ Environment variables
✔ Automated Postman tests
✔ Collection Runner execution
✔ Detection of a real API bug

 Covered Endpoints
1️⃣ GET /productsList

Retrieve all products.

Validate response

Validate JSON structure

Ensure product list is not empty

2️⃣ POST /productsList (Negative)

Method not supported for this endpoint.

Expect responseCode: 405

Validate error message

3️⃣ GET /brandsList

Retrieve all brands.

Validate response

Ensure brand list is not empty

4️⃣ PUT /brandsList (Negative)

Method not supported.

Expect responseCode: 405

5️⃣ POST /searchProduct

Search for products by keyword.
Automated tests include:

HTTP status 200

responseCode: 200

At least one product returned

Product names must contain the search term (bug detected – API returns unrelated results)

6️⃣ POST /searchProduct (missing parameter)

Negative test.

responseCode: 400

Correct error message

 Included Files

Postman Collection
API Test Automationexercise.postman_collection.json

Postman Environment
AutomationExerciseENV.postman_environment.json

▶ How To Run The Tests

Import both files into Postman

Select the provided environment

Use Collection Runner

Run all requests and review pass/fail results

 Notes

The /searchProduct endpoint contains an API bug where unrelated products are returned.
This is intentionally kept to demonstrate real defect detection.

 Author

Mario Mladenov
QA Manual & Automation Student
