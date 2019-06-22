# SolidRpc

The SolidRpc project uses the middleware infrastructure in the [SolidProxy](https://github.com/aarrgard/solidproxy/wiki) project to enable rpc calls from interfaces. It is becomming more and more popular to use the [openapi/swagger](https://swagger.io/resources/open-api/) to define the interfaces used in applications today. The solidrpc project has has support for binding the openapi spec on to interfaces at both client and server. Have a look at the [openapi getting started](../openapi-getting-started)
 
# Usecase 1
Lets say that you have a web service described in a swagger spec. We can then expose that service by defining the interfaces and types sent to and received from this service as POCOs. The generated dll does not need any external dependences. By placing the swagger spec and another file that maps the interface functions on to the correct swagger invocation we can create the bindings at runtime when the IoC container is configured.

# Usecase 2
Consider usecase 1 but remove the swagger and mapping file. If all the invocations are post:ed and the arguments are added as properties to the root json/xml element then we do not need to configure the mappings.

# Usecase 3
We have configured the interface methods and the types that they accept and produces. Now we can choose transport. Use a webservice, messagebus or why not gRPC. The interfaces does not have to change.

# Usecase 4
Configuring permissions can be a pain in the ass sometimes. By placing classes representing the permissions in the assebly where the methods are defined we can achive a better coupling between the permission names and what they allow. Configuring the permissions by using attributes on the interface methods we can then let a middleware do the authorization. Write your own or use one of the existing bindings.

