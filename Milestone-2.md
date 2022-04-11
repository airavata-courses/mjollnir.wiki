# Goal
In this milestone, along with our major goal which is to autoscale the application, we also found and tried to fix the limitations of our application created as part of milestone-1.


# Checklist

* Setting up Kubernetes for all the microservices
* Load testing all the microservices
* To fix bugs in Milestone 1
* Clearly document the results

# Load testing
We did load testing using Jmeter. We tested the maximum throughput of different ramp-up times for each service with 1,3,5 replicas.

# Jmeter
The different components of JMeter are called Elements. Each Element is designed for a specific purpose. The four major elements of Jmeter are: Thread Group, Samplers, Listeners, Configuration

* Thread Groups:
Thread Groups is a collection of Threads. Each thread represents one user using the application under test. Basically, each Thread simulates one real user request to the server.

* Samplers:
Samplers in JMeter allows JMeter to send different types of requests to a server. Samplers are the actual requests, JMeter sends to the web server under test. Each sampler (except Test Action) generates one or more sample results. 

* Listeners:
They show the results of the test execution. They can show results in a different format such as a tree, table, graph or log file.

* Configuration:
They set up defaults and variables for later use by samplers.

# Contribution

Every single member of the team contributed equally in completing  this milestone. 

Sri Satya Sai Pavan Nidadavolu - Kubernetes Setup, Performance testing, Fixing bug issues in Front End

Krishna Vamsi Guntupalli - Kubernetes Setup, Load Testing, fixing bug issues in User Authentication Service

Venkata Kartheek Janapati - Kubernetes Setup, Fixing bug issues in Data Retrieval Service and API Gateway, documentation.