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

Save the project and open up the nuget command tool

![openapi-getting-started-project-1-4.png](openapi-getting-started-project-1-4.png)

Type "nuget restore" 

![openapi-getting-started-project-1-5.png](openapi-getting-started-project-1-5.png)
