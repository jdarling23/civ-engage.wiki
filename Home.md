# CivEngage

## Project Road Map
This project will consist of two portions: the front-end React Native app and the back-end .Net Core API that provides data to the React app.

### Phase 1
The MVP for the API will have the following features
* Accept GET requests containing a provided address
* Make a REST call to the Google Civic API using the provided address
* Process the results and package the results into a model containing the information about the US Senators, US House Representative, State Senator, and State Representative
* Return the model containing the representatives' information

The MVP for the front-end will have the following features
* Contain a form to accept an address
* Submit the address to the API
* Accept and display the results from the API