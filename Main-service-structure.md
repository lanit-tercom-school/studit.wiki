## Main-service structure
* conf
  * conf.json - Config file in JSON format. There are URLs of other microservices, HTTP port, JWT secret for token parsing. 
  * configuration.go - Golang file for parsing config.json
* docker-conf - There are the same to conf, but these configs are used on the production server.
* handler
  * handler.go - Custom HTTP Handler for parsing graphql request and variables.
* helpers
  * helpers.go - Some utils for logging and making requests to other microservices.
* mutations
* objects
* queries
* root
* main.go - Standard entry point of the golang app. Here we launch our custom HTTP Handler (handler.go).