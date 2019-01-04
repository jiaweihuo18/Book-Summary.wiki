Service Fabric Resource Links:

1. Service Remoting 
In a stateless service, the override returns a collection of ***ServiceInstanceListeners***. A ServiceInstanceListener contains a function to create an ***ICommunicationListener(C#)*** / ***CommunicationListener(Java)*** and gives it a name. For stateful services, the override returns a collection of ***ServiceReplicaListeners***. This is slightly different from its stateless counterpart, because a ServiceReplicaListener has an option to open an ***ICommunicationListener*** on secondary replicas. Not only can you use multiple communication listeners in a service, but you can also specify which listeners accept requests on secondary replicas and which ones listen only on primary replicas.
https://docs.microsoft.com/en-us/azure/service-fabric/service-fabric-reliable-services-communication

   Service remoting will be sharing common interface and when should be used:
https://www.slideshare.net/GlobalLogicUkraine/implementation-of-systems-based-on-microservices-architecture-of-microsoft-service-fabric
https://www.reddit.com/r/AZURE/comments/6p78im/service_fabric_best_practice_for_communication/

2. Traditional Application VS Microservices
https://mva.microsoft.com/en-us/training-courses/azure-service-fabric-patterns-and-practices-16925?l=mudwqISGD_6005167344

3. Implement REST for Internal Communication
https://dzimchuk.net/implementing-a-rest-client-for-internal-communication-in-service-fabric/

4. Service Fabric Service Types
https://www.jamessturtevant.com/posts/Service-Fabric-Service-Types/

5. API Management Service 

   Microsoft Implementation of API gateway together with Service Fabric
https://channel9.msdn.com/Events/Ignite/Australia-2017/ARC231
Service Fabric with Azure API Management Overview
https://docs.microsoft.com/en-us/azure/service-fabric/service-fabric-api-management-overview
Sample Code Github
https://github.com/Azure-Samples/service-fabric-dotnet-getting-started
Service Fabric + Azure API Management
https://github.com/Azure-Samples/service-fabric-api-management
