This page describes the project road map. The road map is organized in sections of planned releases. Each section has a checklist of all the things required to release.
## Future Release Features
- Allow jobs from other modules
- Create a HTTP server to allow interactions from other non-Hive clients (separate project)
- Use the HTTP server to allow Amazon Alexa to interact with the Hive devices (separate project)
- Create a web server to display a graphical interface for interacting with devices (separate project)
- Create a mobile app to interact with devices and to present itself as a Hive device (separate project)
## Release 0.1.1
#### Features
- [x] Add a generic TCP client
- [x] Use an agent to keep track of active TCP clients
- [x] Add jobs to interact with TCP connections
#### Actions
- [x] Provide tests for feature
- [ ] Provide developer documentation

## Release 0.1.0
#### Actions
- [x] Fix issues in previous release
- [x] Update the test cases

## Release 0.1-alpha.3
###### ALPHA
#### Features
- [x] Create a GenServer as the RabbitMQ server
- [ ] ~Create a GenServer as the RabbitMQ client~
- [x] Provide supervisors for the new GenServers and add them to the supervision tree
- [x] Provide a module to handle messages
- [x] Create a Registry of connected peers
#### Actions
- [x] Provide a message specification
- [x] Provide tests for feature
- [x] Provide developer documentation
- [x] Test a proper deployment on multiple devices

## Release 0.1-alpha.2
###### ALPHA
#### Features
- [x] Create a supervisor for `Hive.JobServer`
- [x] Create a separate supervisor for running jobs (`Task.Supervisor`)
- [x] Include the supervisors in the supervision tree 
- [x] Add some generic jobs in `Hive.JobList`
#### Actions
- [x] Provide tests for features
- [x] Provide developer documentation

## Release 0.1-alpha.1
###### ALPHA
#### Features
- [x] Create a Job module that is capable of encoding and decoding functions in JSON
- [x] Make a JobList module that contains a list of all currently possible jobs as actual functions
- [x] Use GenServer to dispatch tasks
- [x] Provide a client API for interacting with the GenServer
#### Actions
- [x] Provide tests for features
- [x] Provide developer documentation