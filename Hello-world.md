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
            Task<string> WriteHello(CancellationToken cancellationToken);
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
      </PropertyGroup>

      <ItemGroup>
        <PackageReference Include="SolidRpc.Abstractions" Version="1.0.0-build013" />
      </ItemGroup>

    </Project>

Since the SolidRpc.Abstractions package references the Microsoft Dependency Injection abstractions we can add some support functions for adding our services:

    using Microsoft.Extensions.DependencyInjection;

    namespace HelloWorld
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
