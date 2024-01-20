Builder WebAPI Unit Test 
Source Code Structure
This will cover the unit test for the Builder Web APIs.
Location – /Unit Tests/API/APITests
BaseClass – Instantiates the ApiConfiguration, ApiClient and DataManagementService objects.
	Properties
•	ApiConfiguration – loads the configuration to be used when executing the unit tests. Make sure the desired configuration is selected via “Environment” resource variable.
•	ApiClient – initializes the EasyAPIClient object from the SST.Networking.API DLL. This will be used in making the API requests.
•	DataManagementService – setups the database to be used in the test execution. It will first send a “Delete” request that will remove the clone of the test database followed by a “Put” request which will restore a fresh version of the test database.

Test Class
The test class will inherit the BaseClass and will implement the IAPITest interface. Each API Controller will have one corresponding test class. 
Test Methods
Each API endpoint must have a corresponding test method.
•	GET – call the Get endpoint using the Invoke method passing URL.
Asserts to be done:
o	If the request is successful – IrestResponse.IsSuccessful
o	If the desserialized content (JArrray) is NOT null
o	If the content’s (JArrray) counts are more than zero.
For GET endpoints with code/name parameters, do the basic steps above up to the last assert. Depending on the parameter, get the code/number/name from the desserialized content. Call the Get endpoint with parameters and desserialize the result’s content using the expected object type. Perform the basic asserts above and assert any of the object’s properties like name, description, etc.
•	POST
Initialize variables like code, name or number with random strings depending on the API tested. Instantiate an object with the type required for the POST request. Set the object’s properties with the appropriate test data. Call the POST endpoint using the Invoke method passing the URL, POST http verb, and the instantiated object as the request body. Assert if the request is successful. Using any of the initialized variables, perform a GET request with parameters and do the asserts necessary for GET requests.

•	PUT
Do all the steps executed in the POST request. After all the asserts of the GET request, update any property of the desserialized object. Call the PUT endpoint using the Invoke method passing the URL, PUT http verb, and updated object as the request body. Assert if the request is successful. Using the updated properties, perform another GET request with parameters and assert if the properties were updated as expected.

•	DELETE
Do all the steps executed in the POST request. After all the asserts of the GET request, call the DELETE endpoint using the Invoke method passing the URL with required query parameter and Delete http verb. Assert if the request is successful.


Executing the Unit Tests
1.	Make sure the Environment variable in the APITest’s Project Properties (Resources) is set to “Development”. This will make sure that when test is executed it will run against the Development API.
Configuration Details (Development.json)
WebApiUrl: http://10.193.34.113:33050/
Customer: apiitest1
Tenant: 01
The customer/tenant combination above is currently mapped to the Server and Database below:
Server: 293-sql-dev-01.database.windows.net
Database: 293-SQL-DEV-PIPELINE-APITEST and 293-SQL-DEV-PIPELINE-APITEST-RUNNING
 
2.	In the Test Explorer, locate the APITests collection.
 
3.	Run all tests or select the test class to be executed.
Important reminder:
You will notice that you already got the pass/fail results of the tests but the test explorer status is still executing and the “run” button still disabled and the cancel button is enabled. 
 
This is due to the background process that resets the DB to its original state. DO NOT interrupt the background process or click the red “Cancel” button because it will corrupt the test DB and will result to failures in the succeeding tests executions.
Wait for the “Run” button to be enabled (turn to color green).