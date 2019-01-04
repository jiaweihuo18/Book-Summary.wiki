Service Fabric Set-Ups 

1. Set  up Cli
Python and Pip are required to install service fabric cli on windows machine.
Tutorial could be found here: [https://docs.microsoft.com/en-us/azure/service-fabric/service-fabric-cli](https://docs.microsoft.com/en-us/azure/service-fabric/service-fabric-cli)
Please note even they say python 3.7 is supported by the time this document is written but it is not. If the install fails, please downgrade your python version.
You could <code>pip install -v sfctl</code> to see the detailed error.

2. Service Remoting 
You need to install service remoting for both of the stateful service and the stateless service and make sure service fabric sdk version is compatible with service remoting framework 

3. Azure Service Fabric reliable actors vs reliable services

    - **State analogy**  : Actors work on a single instance of an object graph. Services usually have state for multiple callers.
    - **Scope**  : Actors can’t work alone, because of their size (more like objects).
    -   **Life-cycle**  : Actors are only active when used, so more will fit on your available server resources
    -   **Concurrency**  : Actors enforce single threaded access
    -   **State**  : Actors just modify the aggregate, services work on sets so often use transactions on sets for ACID behavior.
    -   **Communication**  : Actors communicate through channels provided by the platform. Services may choose otherwise.
    -   **Access**  : Actors in the cluster can’t be reached from the outside by default. You’ll probably need a Service that provides access.

     Samples when to use an actor:

    -   For every user of your mobile app you could have one actor.
    -   For every thermostat that sends information to your application you could have one actor.
    -   For every customer of your e-commerce site, you could have one shopping-basket actor.

        https://stackoverflow.com/questions/36443538/azure-service-fabric-reliable-actors-vs-reliable-services
https://docs.microsoft.com/en-us/azure/service-fabric/service-fabric-reliable-actors-platform

4. Microservice Dependency Injection 
https://blog.abatishchev.ru/2018/06/02/service-fabric-and-dependency-injection-part-1-stateful-service/
https://blog.abatishchev.ru/2018/06/02/service-fabric-and-dependency-injection-part-2-stateless-service/

5. Service Fabric Manifest
Under service fabric appliation, you will find application manifest. Sometimes, it will not be updated automatically and you will need to manully update it when you want to add or remove a service.

    Reset: remove all the services -> cleand the project -> remove local cluster -> reset your manifest file in git -> add services back in and rebuild it 

    https://docs.microsoft.com/en-gb/azure/service-fabric/service-fabric-application-model#package-an-application
https://docs.microsoft.com/en-gb/azure/service-fabric/service-fabric-application-and-service-manifests

6. Connect to Service Cluster Instance
To obtain an exhaustive health report for cluster, node, partition, service or replica, you will need to run the command line tool.
https://docs.microsoft.com/en-us/powershell/module/servicefabric/connect-servicefabriccluster?view=azureservicefabricps

7. Node
Each node type can then be scaled up or down independently, have different sets of ports open, and can have different capacity metrics.
https://docs.microsoft.com/en-gb/azure/service-fabric/service-fabric-cluster-capacity

   A Service Fabric cluster can consist of more than one node type. In that event, the cluster consists of one primary node type and one or more non-primary node types.

   A single node type cannot reliably scale beyond 100 nodes per virtual machine scale set for SF applications; achieving greater than 100 nodes reliably, will require you to add additional virtual machine scale sets.
   
   The **minimum number of VMs** for the primary node type is determined by the **reliability tier** you choose. See [The durability characteristics of the cluster](https://docs.microsoft.com/azure/service-fabric/service-fabric-cluster-capacity#the-durability-characteristics-of-the-cluster) for more details.
   The default reliability tier is Silver. See [The reliability characteristics of the cluster](https://docs.microsoft.com/azure/service-fabric/service-fabric-cluster-capacity#the-reliability-characteristics-of-the-cluster) for more details.

8. Deployment 
You could either publish it from visual studio or you could publish it from the terminal. You will need to set up your certificate to establish a sercure connection.

    https://docs.microsoft.com/en-us/azure/service-fabric/service-fabric-connect-to-secure-cluster#connectsecureclustersetupclientcert

Set Up Service Fabric CLI:
https://docs.microsoft.com/en-us/azure/service-fabric/service-fabric-cli
Use Python < 3.7 even it is said it supports it as it is actually not supporting it
you could
pip install -v sfctl you will see the error message

**WCF**
remote servicing – fast
rest mainly for external

you need to install service remoting for both of the stateful service and the stateless service
make sure service fabric sdk is compatible with service remoting you created

https://app.pluralsight.com/player?course=azure-service-fabric-programming-models&author=ivan-gavryliuk&name=azure-service-fabric-programming-models-m3&clip=6&mode=live
https://docs.microsoft.com/en-us/azure/service-fabric/service-fabric-reliable-services-communication-remoting

**Reliable Service**
host the code
remote service
reliable service

<![endif]-->

**State analogy** : Actors work on a single instance of an object graph. Services usually have state for multiple callers.
**Scope** : Actors can’t work alone, because of their size (more like objects).
**Life-cycle** : Actors are only active when used, so more will fit on your available server resources
**Concurrency** : Actors enforce single threaded access
**State** : Actors just modify the aggregate, services work on sets so often use transactions on sets for ACID behavior.
**Communication** : Actors communicate through channels provided by the platform. Services may choose otherwise.
**Access** : Actors in the cluster can’t be reached from the outside by default. You’ll probably need a Service that provides access.

https://stackoverflow.com/questions/36443538/azure-service-fabric-reliable-actors-vs-reliable-services
https://docs.microsoft.com/en-us/azure/service-fabric/service-fabric-reliable-actors-platform

**Dependency Injection**
https://blog.abatishchev.ru/2018/06/02/service-fabric-and-dependency-injection-part-1-stateful-service/
https://blog.abatishchev.ru/2018/06/02/service-fabric-and-dependency-injection-part-2-stateless-service/
you need to install static files to use these

**Service Fabric Manifest**
Sometime you will need to manually update it so be careful if you want to remove a service and add a service back in 
https://docs.microsoft.com/en-gb/azure/service-fabric/service-fabric-application-model#package-an-application
https://docs.microsoft.com/en-gb/azure/service-fabric/service-fabric-application-and-service-manifests
If the there is a failure in resovling: you could try to manually add it in or just reset you manifest file in git...

**Connect to Service Cluster Instance**
https://docs.microsoft.com/en-us/powershell/module/servicefabric/connect-servicefabriccluster?view=azureservicefabricps
```Connect-ServiceFabricCluster```

**Service Remoting Set Up** 
```
using Microsoft.ServiceFabric.Services.Remoting.Runtime;
return  this.CreateServiceRemotingReplicaListeners();
```

Each node type can then be scaled up or down independently, have different sets of ports open, and can have different capacity metrics.
https://docs.microsoft.com/en-gb/azure/service-fabric/service-fabric-cluster-capacity

Each node type is a distinct scale set and can be scaled up or down independently, have different sets of ports open, and have different capacity metrics.

A Service Fabric cluster can consist of more than one node type. In that event, the cluster consists of one primary node type and one or more non-primary node types.

A single node type cannot reliably scale beyond 100 nodes per virtual machine scale set for SF applications; achieving greater than 100 nodes reliably, will require you to add additional virtual machine scale sets.

The **minimum size of VMs** for the primary node type is determined by the **durability tier** you choose. The default durability tier is Bronze. See [The durability characteristics of the cluster](https://docs.microsoft.com/azure/service-fabric/service-fabric-cluster-capacity#the-durability-characteristics-of-the-cluster) for more details.

The **minimum number of VMs** for the primary node type is determined by the **reliability tier** you choose. The default reliability tier is Silver. See [The reliability characteristics of the cluster](https://docs.microsoft.com/azure/service-fabric/service-fabric-cluster-capacity#the-reliability-characteristics-of-the-cluster) for more details.

**Set Up Certificate**
https://docs.microsoft.com/en-us/azure/service-fabric/service-fabric-connect-to-secure-cluster#connectsecureclustersetupclientcert
