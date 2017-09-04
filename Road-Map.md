This page describes the project road map. The road map is organized in sections of planned releases. Each section has a checklist of all the things required to release.
## Future Release Features
- Allow jobs from other modules
- Create a HTTP server to allow interactions from other non-Hive clients
- Use the HTTP server to allow Amazon Alexa to interact with the Hive devices
- Create a web server to display a graphical interface for interacting with devices
- Create a mobile app to interact with devices and to present itself as a Hive device
## Release 0.1-alpha.3
###### ALPHA
#### Features
- [ ] Create a GenServer as the RabbitMQ client/server
- [ ] Create a Registry of connected peers
#### Actions
- [ ] Provide tests for feature
- [ ] Provide developer documentation
- [ ] Test a proper deployment on multiple devices

## Release 0.1-alpha.2
###### ALPHA
#### Features
- [ ] Create a supervisor for `Hive.JobServer`
- [ ] Create a separate supervisor for running jobs (`Task.Supervisor`)
- [ ] Include the supervisors in the supervision tree 
- [ ] Add some generic jobs in `Hive.JobList`
#### Actions
- [ ] Provide tests for features
- [ ] Provide developer documentation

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