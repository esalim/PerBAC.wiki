Functioning
---------------
Based on our analysis of these different models in the previous section. We choose to build our model based mainly on ABAC as a standard global AC model that, on the one hand, uses the very advantageous concept of attributes, and on the other hand includes the benefits of several abstract concepts and other generic AC models such as RBAC. 

We have worked to enrich ABAC with not only additional features of OrBAC and its extensions, but also with our original security approach that meets the basic requirements of the IoT.


Perbac is based on 3 pillars :

`Policy Information Point`

`Policy Access Point`

`Policy Decision Point`

**Policy Information Point**

PIP (Policy Information Point) as its name indicates is related to the information, since it is the entity that is responsible for extracting additional information about the User in the database. the file **JSONattributs.json** contains the information about each User in the parking. the extraction of the additional information will allow a better control

**Policy Access Point**

Entity that allows the management of access policies to requested resources. Permissions are in the file **JSONPermission.json**.

**Policy Decision Point**

PDP (Policy Decision Point) plays the role of the maestro in an orchestra. It receives the data from the central node and sends a request to the PIP to extract additional information from the USER. PDP sends then a request to the PAP for permission verification. 
