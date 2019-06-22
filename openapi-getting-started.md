# Getting started with openapi and solid proxy
The goal for this tutorial is to setup four projects in a Visual Studio environment where

Project 1: Configures the interfaces from a swagger file.

Project 2: Implements the interfaces

Project 3: Tests the interfaces an implementations

Project 4: Runs the implementations in an AspNet Core environment.

## Project 1
Start VisualStudio and create a new .NetCore project.
![openapi-getting-started-project-1-1.png](openapi-getting-started-project-1-1.png)
![openapi-getting-started-project-1-2.png](openapi-getting-started-project-1-2.png)

We do not need the "Class1.cs" file so we can delete it.

Right click on the project and edit the .csproj file.

![openapi-getting-started-project-1-3.png](openapi-getting-started-project-1-3.png)

Add the following code snippet to the xml file

    <ItemGroup>
      <DotNetCliToolReference Include="SolidRpc.OpenApi.DotNetTool" Version="1.0.0-build013" />
    </ItemGroup>

    <Target Name="OpenApiGenerator" BeforeTargets="Compile">
      <Exec Command="dotnet solidrpc-openapigen -openapi2code petstore.json" WorkingDirectory="$(ProjectDir)" />
    </Target>

Save the project and rebuild it. You should now get an error. Checking the output you might have to do a manual restore of the project to get the plugin to work:

![openapi-getting-started-project-1-4.png](openapi-getting-started-project-1-4.png)

From the output we can see that the tool cannot be found.

Open up the Nuget command tool and type "nuget restore" 

![openapi-getting-started-project-1-5.png](openapi-getting-started-project-1-5.png)
![openapi-getting-started-project-1-6.png](openapi-getting-started-project-1-6.png)

After the tool has been successfully installed you should get a message about the missing json file.

![openapi-getting-started-project-1-7.png](openapi-getting-started-project-1-7.png)

Lets create the missing file and populate it with some data

![openapi-getting-started-project-1-8.png](openapi-getting-started-project-1-8.png)
![openapi-getting-started-project-1-9.png](openapi-getting-started-project-1-9.png)

Download the content from [swagger](https://editor.swagger.io) or [here](openapi-getting-started-project-petstore.json). If you choose the swagger editor - click "File"->"Convert and save as json".

Once the file has been saved and the project rebuilt there should be some .cs files created for you.

![openapi-getting-started-project-1-10.png](openapi-getting-started-project-1-1o.png)


