Welcome to the LSB-processcentric wiki!

# Process Centric Service

This service serves all requests coming directly from a user (from application interface). This is the gateway to all other modules/services in an application context. This layer is doing nothing but redirecting a request (newMeasure and newGoal) to a proper underlying service or a set of services.

## Endpoints

### **POST/pcentric/newMeasure/{personId}**

https://evening-plateau-90939.herokuapp.com/introsde/pcentric/newMeasure/2

**Description**

This method give the possibility to create a new measure. The response will be a simple line.

**Content type**

APPLICATION_JSON

**Body example**

`{`
	`"type":"wtime",`
	`"value":"6000",`
	`"valueType":"double"`
`}`

**Response example**

`{`
  `"result": "New measure correctly inserted!"`
`}`

### **POST/pcentric/newGoal/{personId}**

https://evening-plateau-90939.herokuapp.com/introsde/pcentric/newGoal/2

**Description**

This method give the possibility to create a new goal. The response will be a simple line.

**Content type**

APPLICATION_JSON

**Body example**

`{`
	`"type":"steps",`
	`"value":"6000",`
	`"valueType":"double"`
`}`

**Response example**

`{`
  `"result": "New goal correctly inserted!"`
`}`

### **POST/pcentric/createPerson**

https://evening-plateau-90939.herokuapp.com/introsde/pcentric/createPerson

**Description**

This method give the possibility to create a person. The service is ready to be used but the client in this case is not using it.
