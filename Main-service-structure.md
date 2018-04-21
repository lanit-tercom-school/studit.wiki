## Introduction
Main-service in StudIT project is the facade for few microservices. It was for making improving backend flexibility.
We used [Golang GraphQL library](https://github.com/graphql-go/graphql) as an implementation of [GraphQL technology](https://graphql.org/learn/). Fronted **must ** communicate only with main-service!

## Sructure
* conf
  * conf.json - Config file in JSON format. There are URLs of other microservices, HTTP port, JWT secret for token parsing. 
  * configuration.go - Golang file for parsing config.json
* docker-conf - There are the same to conf, but these configs are used on the production server.
* handler
  * handler.go - Custom HTTP Handler for parsing graphql request and variables.
* helpers
  * helpers.go - Some utils for logging and making requests to other microservices.
* mutations - There are GraphQL [Mutations](https://graphql.org/learn/queries/#mutations)
* objects - There are models and GraphQL [Object types](https://graphql.org/learn/schema/#object-types-and-fields)
* queries - There are GraphQL [Queries](https://graphql.org/learn/queries/)
* root
  * mutations.go - Here we defined all our GraphQL mutations (Like routers in Beego)
  * queries.go - Here we defined all our GraphQL queries (Like routers in Beego)
* main.go - Standard entry point of the golang app. Here we launch our custom HTTP Handler (handler.go).