# Hello world

Lets create the mandatory _Hello world_ application.

## Create the Hello World project

Create a new .net standard library
![Hello-World-1-1.png](Hello-World-1-1.png)

Add an interface and class that defines the logic in the application.

IHelloWorld.cs

    using System.Threading;
    using System.Threading.Tasks;

    namespace HelloWorld
    {
        public interface IHelloWorld
        {
            Task<string> WriteHello(CancellationToken cancellationToken = default(CancellationToken));
        }
    }

HelloWorldImpl.cs

    using System.Threading;
    using System.Threading.Tasks;

    namespace HelloWorld
    {
        public class HelloWorldImpl : IHelloWorld
        {
            public Task<string> WriteHello(CancellationToken cancellationToken)
            {
                return Task.FromResult("Hello world!");
            }
        }
    }

Add a reference to the SolidRpc.Abstractions nuget package. Make sure that the project looks something like this:

    <Project Sdk="Microsoft.NET.Sdk">

      <PropertyGroup>
        <TargetFramework>netstandard2.0</TargetFramework>
        <DocumentationFile>$(AssemblyName).xml</DocumentationFile>
      </PropertyGroup>

      <ItemGroup>
        <EmbeddedResource Include="$(AssemblyName).xml" />
      </ItemGroup>

      <ItemGroup>
        <PackageReference Include="SolidRpc.Abstractions" Version="1.0.0-build013" />
      </ItemGroup>

    </Project>

Since the SolidRpc.Abstractions package references the Microsoft Dependency Injection abstractions we can add some support functions for adding our services:

    using HelloWorld;

    namespace Microsoft.Extensions.DependencyInjection
    {
        public static class IServiceCollectionExtensions
        {
            public static IServiceCollection AddHelloWorld(this IServiceCollection services)
            {
                // create an open api spec
                var openApiSpec = services.GetSolidRpcOpenApiParser().CreateSpecification(typeof(IHelloWorld));
                services.AddSolidRpcBindings(typeof(IHelloWorld).Assembly, typeof(HelloWorldImpl).Assembly);
                return services;
            }
        }
    }

Now you´re done. 

## Host the project in a ASP.NET Core Web Application

Create a new _ASP.NET Core Web Application_ project.

![Hello-World-2-1.png](Hello-World-2-1.png)
![Hello-World-2-2.png](Hello-World-2-2.png)

### Add references

* Add a reference to the "HelloWorld" project.
* Add a reference to the "SolidProxy.GeneratorCastle" nuget package.
* Add a reference to the "SolidRpc.OpenApi.AspNetCore" nuget package.
* Add a reference to the "SolidRpc.OpenApi.SwaggerUI" nuget package.

Now the project file should look something like this:

    <Project Sdk="Microsoft.NET.Sdk.Web">

      <PropertyGroup>
        <TargetFramework>netcoreapp2.2</TargetFramework>
        <AspNetCoreHostingModel>InProcess</AspNetCoreHostingModel>
      </PropertyGroup>

      <ItemGroup>
        <PackageReference Include="Microsoft.AspNetCore.App" />
        <PackageReference Include="Microsoft.AspNetCore.Razor.Design" Version="2.2.0" PrivateAssets="All" />
        <PackageReference Include="SolidProxy.GeneratorCastle" Version="1.0.0-build028" />
        <PackageReference Include="SolidRpc.OpenApi.AspNetCore" Version="1.0.0-build033" />
        <PackageReference Include="SolidRpc.OpenApi.SwaggerUI" Version="1.0.0-build013" />
      </ItemGroup>

      <ItemGroup>
        <ProjectReference Include="..\HelloWorld\HelloWorld.csproj" />
      </ItemGroup>

    </Project>

### Configure services and application

In the _Startup.cs_ file modify the _ConfigureServices_ method by adding the following code:

    services.GetSolidConfigurationBuilder().SetGenerator<SolidProxy.GeneratorCastle.SolidProxyCastleGenerator>();
    services.AddHelloWorld();
    services.AddSolidRpcSwaggerUI();

In the _Startup.cs_ file modify the _Configure_ method by adding the following code:

    app.UseSolidRpcProxies();

Place the code snippet above this code(or remove the code below):

    app.Run(async (context) =>
    {
        await context.Response.WriteAsync("Hello World!");
    });

Otherwise you will always see "Hello World"


### Start the webproject
Mark the HelloWorldWeb project as default. Then hit F5.

You should now see "Hello World" or 404 in your browser.

Navigate to "/SolidRpc/OpenApi/SwaggerUI/Services/ISwaggerUI/GetIndexHtml"

Execute the method by using the swagger UI.

