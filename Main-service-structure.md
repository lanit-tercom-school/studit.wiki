## Main-service structure
* conf
* docker-conf
* handler
  * handler.go - Custom HTTP Handler for parsing graphql request and variables.
* helpers
* mutations
* objects
* queries
* root
* main.go - standard entry point of the golang app. Here we launch our custom HTTP Handler (handler.go)