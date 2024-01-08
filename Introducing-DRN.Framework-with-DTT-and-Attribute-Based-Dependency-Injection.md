[![wiki](https://img.shields.io/badge/Doc-Roadmap-yellowgreen)](https://github.com/duranserkan/DRN-Project/blob/master/ROADMAP.md)
[![Nuget](https://img.shields.io/nuget/dt/DRN.Framework.Testing?logo=Nuget&label=DRN.Framework.Testing)](https://nuget.org/packages/DRN.Framework.Testing/) 
[![Nuget](https://img.shields.io/nuget/dt/DRN.Framework.Utils?logo=Nuget&label=DRN.Framework.Utils)](https://nuget.org/packages/DRN.Framework.Utils/)

As described in the README.md of DRN-Project, this project wants create good tools, processes and apps that are easy to use and solve actual problems without creating complexity.

> Distributed Reliable .Net project aims to provide somewhat opinionated design and out of the box solutions to enterprise application development. Expected result is spending less time on wiring while getting better maintainability and observability. The project benefits from the best practices, open source solutions and personal production experience. This project is about managing software complexity, architecting good solutions and a promise to deliver a good software.

To do so, this project promises to follow best practices, processes and solutions. As a proof of commitment, followings are already done and ready to use.

* Fast and effective Continuous Integration pipeline with SonarCloud support.
* Chiseled secure .net docker images with https support
* DRN.Framework 0.1.0 is released 
  * [DRN.Framework.Testing](https://www.nuget.org/packages/DRN.Framework.Testing/#readme-body-tab)
    * Comes with DTT(Duran's Testing Technique). With DTT, any developer can write clean and hassle-free unit and integration tests without complexity
  * [DRN.Framework.Utils](https://www.nuget.org/packages/DRN.Framework.Utils/#readme-body-tab)
    * Comes with attribute based dependency injection and validation support
  * [DRN.Framework.SharedKernel](https://www.nuget.org/packages/DRN.Framework.SharedKernel/) 

With version 1.0.0, DRN-Project promises to deliver full `DRN.Framework` and `DRN.Nexus` service features that described in roadmap.

## DRN.Framework 
Example usages are shown as below. More detailed information can be found in well documented nuget README.md files of each package.

### DTT
DTT(Duran's Testing Technique) is developed upon following 2 idea:
* Writing a unit or integration test, providing settings and data to it should be easy, effective and encouraging as much as possible
* A test should test actual usage as much as possible.

```csharp
    [Theory]
    [DataInline]
    public void DataInlineContextDemonstration(TestContext context, IMockable autoInlinedDependency)
    {
        context.ServiceCollection.AddApplicationServices();
        //Context wraps service provider and automagically replaces actual dependencies with auto inlined dependencies
        var dependentService = context.GetRequiredService<DependentService>();
        
        autoInlinedDependency.Max.Returns(int.MaxValue); //dependency is already mocked by NSubstitute
        dependentService.Max.Should().Be(int.MaxValue); //That is all. It is clean and effective 
    }
```
```csharp
    [Theory]
    [DataInline("data.txt", "Atatürk")]
    [DataInline("alternateData.txt", "Father of Turks")]
    public void TestContext_Should_Return_Test_Specific_Data(TestContext context, string dataPath, string data)
    {
        //data file can be found in the same folder with test file, in the global Data folder or Data folder that stays in the same folder with test file
        context.GetData(dataPath).Should().Be(data);
    }
```

DTT with **TestContext** makes these ideas possible by
* effortlessly providing test data and settings
* effortlessly providing service collection
* effortlessly providing service provider
* effortlessly validating service provider
* being aware of test data and location

With the help of test context, integration tests can be written easily with following styles.
1. A data context attribute can provide NSubstituted interfaces and test context automatically replaces actual implementations with mocked interfaces and provides test data.
2. Test containers can be used as actual dependencies instead of mocking them.
3. With FactDebuggerOnly and TheoryDebuggerOnly attributes, cautiously written tests can use real databases and dependencies to debug production usage.

> [!NOTE]  
> Data context and auto attributes unified into:
>  * DataInlineAttribute
>  * DataMemberAttribute
>  * DataSelfAttribute 
> 
> Following old data attributes removed with v0.2.0:
>  * DataInlineAutoAttribute
>  * DataInlineContextAttribute
>  * DataMemberAutoAttribute
>  * DataMemberContextAttribute
>  * DataSelfAutoAttribute
>  * DataSelfContextAttribute

### Attribute based dependency injection

Example attribute usage:
```csharp
[Transient<IIndependent>]
public class Independent : IIndependent
{
}
```

Even .net 8's keyed dependency injection is supported.

```csharp
[ScopedWithKey<IKeyed>(Keyed.First)]
public class KeyedFirst : IKeyed;
```

Each module should be created in the assembly that will be scanned.
```csharp
public static class InfraModule
{
    public static IServiceCollection AddSampleInfraServices(this IServiceCollection sc)
    {
        sc.AddServicesWithAttributes();

        return sc;
    }
}
```

Service resolution for attribute based services can be validated with single line to fail fast if there is any resolution problem.
```csharp
serviceProvider.ValidateServicesAddedByAttributes();
```

Writing a service resolution test against your dependencies is very easy with DTT and attribute based injection:
```csharp
    [Theory]
    [DataInline]
    public void Validate_Nexus_Dependencies(TestContext context)
    {
        context.ServiceCollection.AddNexusApplicationServices();
        context.ServiceCollection.AddNexusInfraServices();
        context.ValidateServices();
    }
```

To inject a dependency following attributes can be used:

```csharp
public class ScopedAttribute<TService>(bool tryAdd = true) : LifetimeAttribute<TService>(ServiceLifetime.Scoped, tryAdd);

public class ScopedWithKeyAttribute<TService>(object key, bool tryAdd = true) : LifetimeWithKeyAttribute<TService>(ServiceLifetime.Scoped, key, tryAdd);

public class TransientAttribute<TService>(bool tryAdd = true) : LifetimeAttribute<TService>(ServiceLifetime.Transient, tryAdd);

public class TransientWithKeyAttribute<TService>(object key, bool tryAdd = true) : LifetimeWithKeyAttribute<TService>(ServiceLifetime.Transient, key, tryAdd);

public class SingletonAttribute<TService>(bool tryAdd = true) : LifetimeAttribute<TService>(ServiceLifetime.Singleton, tryAdd);

public class SingletonWithKeyAttribute<TService>(object key, bool tryAdd = true) : LifetimeWithKeyAttribute<TService>(ServiceLifetime.Singleton, key, tryAdd);
```