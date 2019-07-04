# Getting started with openapi and solid proxy
The goal for this tutorial is to setup four projects in a Visual Studio environment where

Project 1: Configures the interfaces from a swagger file.

Project 2: Implements the interfaces

Project 3: Tests the interfaces and implementations

Project 4: Runs the implementations in an AspNet Core environment.

## Project 1
Start VisualStudio and create a new .NetCore project.
![openapi-getting-started-project-1-1.png](openapi-getting-started-project-1-1.png)
![openapi-getting-started-project-1-2.png](openapi-getting-started-project-1-2.png)

We do not need the "Class1.cs" file so we can delete it.

Before we modify the csproj file we need to create the json file that the tool will use.

![openapi-getting-started-project-1-8.png](openapi-getting-started-project-1-8.png)
![openapi-getting-started-project-1-9.png](openapi-getting-started-project-1-9.png)

Add the new "Petstore.Contracts.json" file to the project

Right click on the project and edit the .csproj file.

![openapi-getting-started-project-1-3.png](openapi-getting-started-project-1-3.png)

Add the following code snippet to the xml file

    <PropertyGroup>
      <DocumentationFile>$(AssemblyName).xml</DocumentationFile>
    </PropertyGroup>

    <ItemGroup>
      <EmbeddedResource Include="$(AssemblyName).json" />
      <EmbeddedResource Include="$(AssemblyName).xml" />
    </ItemGroup>

    <ItemGroup>
      <DotNetCliToolReference Include="SolidRpc.OpenApi.DotNetTool" Version="1.0.0-build014" />
    </ItemGroup>

    <Target Name="OpenApiGenerator" BeforeTargets="Compile">
      <Exec Command="dotnet solidrpc-openapigen -openapi2code $(AssemblyName).json" WorkingDirectory="$(ProjectDir)" />
    </Target>

Save the project and rebuild it. You should now get an error. Checking the output you might have to do a manual restore of the project to get the plugin to work:

![openapi-getting-started-project-1-4.png](openapi-getting-started-project-1-4.png)

From the output we can see that the tool cannot be found.

Open up the Nuget command tool and type "nuget restore" 

![openapi-getting-started-project-1-5.png](openapi-getting-started-project-1-5.png)
![openapi-getting-started-project-1-6.png](openapi-getting-started-project-1-6.png)

After the tool has been successfully installed you should get a message about the missing(empty) json file.

![openapi-getting-started-project-1-7.png](openapi-getting-started-project-1-7.png)

Download the content from [swagger](https://editor.swagger.io) or [here](openapi-getting-started-project-petstore.json). If you choose the swagger editor - click "File"->"Convert and save as json".

Once the file has been saved and the project rebuilt there should be some .cs files created for you.

![openapi-getting-started-project-1-10.png](openapi-getting-started-project-1-10.png)

## Project 2
Now that we have a projecte that defines the contract we want to implement some logic behind it. We do this in a new project. Why? As you probably have noticed the contract project does not have any other dependencies except the selected runtime (.Net Standard). The logic will problably want to communicate with other contracts which creates a chain of dependencies that might become hard to maintain. If you want to use the types from the contract in lets say powershell, all you have to do is load the contract dll and you are up and runnning. No need to consider external dependencies since there are none.

Now create the implementation project:

![openapi-getting-started-project-2-1.png](openapi-getting-started-project-2-1.png)

Remove the Class1.cs file since we do not need it

Create a new folder named "Services" and put three classes there.

 * PetImpl.cs
 * StoreImpl.cs
 * UserImpl.cs

![openapi-getting-started-project-2-2.png](openapi-getting-started-project-2-2.png)

Add a reference to the Petstore.Contracts project

![openapi-getting-started-project-2-3.png](openapi-getting-started-project-2-3.png)
![openapi-getting-started-project-2-4.png](openapi-getting-started-project-2-4.png)

Let each of the classes PetImpl, StoreImpl and UserImpl implement theire respective contracts

    using Petstore.Contracts.Services;
    
    namespace Petstore.Implementation.Services
    {
        public class Petimpl : IPet
        {
        }
    }

Use the quick tool to implement all the missing methods.

In this tutorial we will only be implementing the _GetPetById_ method. Locate it in the _Pet_ class and add the following code:

    public Task<Contracts.Types.Pet> GetPetById(long petId, CancellationToken cancellationToken = default(CancellationToken))
    {
        if (petId < 0 || petId > 10000) throw new Petstore.Contracts.Types.Services.Pet.GetPetById.InvalidIDSuppliedException();
        if (petId != 4711) throw new Petstore.Contracts.Types.Services.Pet.GetPetById.PetNotFoundException();
        return Task.FromResult(new Contracts.Types.Pet()
        {
            Id = petId,
            Name = "George",
            Tags = new Contracts.Types.Tag[] 
            {
                new Contracts.Types.Tag()
                {
                    Id = 1,
                    Name = "Dog"
                }
            },
            Category = new Contracts.Types.Category()
            {
                Id = 2,
                Name = "Dog"
            },
            PhotoUrls = new string[] 
            { 
                "https://images.pexels.com/photos/356378/pexels-photo-356378.jpeg?auto=format%2Ccompress&cs=tinysrgb&dpr=2&h=750&w=1260" 
            },
            Status = "available"
        });
    }

## Project 3
In this tutorial we will test the the implementation by starting a kestrel server and accessing the implementation from a the test.

Create a new test project
![openapi-getting-started-project-3-1.png](openapi-getting-started-project-3-1.png)

Add references to the contracts and implementation
![openapi-getting-started-project-3-2.png](openapi-getting-started-project-3-2.png)

Add reference to the following nuget packages:
 * Microsoft.AspNetCore.Server.Kestrel - (2.2.0)
 * SolidRpc.OpenApi.AspNetCore - (1.0.0-rc1)
 * SolidRpc.OpenApi.Proxy - (1.0.0-rc1)
 * SolidProxy.MicrosoftDI - (1.0.0-rc1)
 * SolidProxy.GeneratorCastle - (1.0.0-rc1)
