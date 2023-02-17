# API

Wikipedia definiton: 

> An application programming interface (API) is a way for two or more computer programs to communicate with each other. It is a type of software interface, offering a service to other pieces of.

In order to interact with the API, a person/developer will make a request to an endpoint. Endpoints will be defined through an API Specification. This project will use [Swagger](https://swagger.io/resources/open-api/) to document any endpoints that are used throughout the project.

The project will be developing a RESTful API. In order for the frontend application to use and transform data for users in their browsers, the WebApp will interact with the API through endpoints using verbs. These verbs are:

- GET -> Read (cRud)
- POST -> Create (Crud)
- PUT -> Update (crUd)
- DELETE -> Delete (cruD)

<img src="https://user-images.githubusercontent.com/29988052/219727663-cace23a8-90ad-481b-8c5f-640db4638828.png"  width="60%" height="30%">

### Terms to Know

| Term | Definition |
| --- | ----------- |
| **Endpoint** | A URL which serves data that is meant to be consumed by a computer, instead of a person. Often used interchangeably with "route"  Example: https://api.agify.io/?name=dylan |
|**Express** | A JavaScript library which allows the user to build a REST API |
|**Middleware** | In the API context, middleware are functions that run when a user has made a request to an endpoint, but before the response is sent. An example of middleware in IMB Campus is the "protect" middleware, this middleware will stop the api from sending data, if the user is not logged in. |

### Example Express API Endpoint
``` js

app.get("/animals", (req, res) => {
   res.send(200).json(["Cat", "Dog", "Monkey"])
})

```

# Frontend

The IMB Campus application is using the [React JS](https://reactjs.org/) library to develop the frontend pages and components used to produce functionality for users.

The current design pattern used is a [Component based architecture](https://www.mendix.com/blog/what-is-component-based-architecture/).

This design pattern enforces the following development features:

1. **Reusability** - Components are designed to plug into a variety of applications without the need for modification or special accommodations.

2. **Extensibility** - A component can be combined with others to create new behaviours.

3. **Replaceability** - Components with similar functionality can be swapped.

4. **Encapsulation** - Components are self-contained and expose functionality through interfaces while hiding the details of internal processes.

5. **Independence** - Components have minimal dependencies on other components and can operate in different environments and contexts.

### Terms to Know

| Term | Definition |
| --- | ----------- |
| **Component** | A function which returns JSX |
| **JSX** | A programming language which mixes JavaScript and HTML |
| **Hook** | A function prefixed with the word "use". Allows the user to use React features in custom ways.  |
 
### Example React Component

``` js

const Example = (props) => {
   return <div>Hello!</div>;
}

```

# Postgres Database

The API and Frontend utilize a [Postgres](https://www.postgresql.org/about/) container to store data related to the IMB Campus application. 

The version of Postgres used for developer workstations is the 14.5 implementation.

The version Postgres used in Openshift is 10.23. The team is working on making the versions match!

# Cloud Architecture Diagram

The current architecture of the IMB Campus application is straight forward.

![image](https://user-images.githubusercontent.com/29988052/219780373-9ec862b6-2fae-497d-adfd-551ffd81ae65.png)

All application components/containers live within the ec1236 dev namespace in the [Openshift Silver Cluster](console.apps.silver.devops.gov.bc.ca). If you would like to gain access to this namespace, please contact adam.kroon@gov.bc.ca .

There are currently no external service integrations required for this application.

