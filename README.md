# OSK.Petra.Modules

Splits a game into modules, such as levels, scenes or buildings, that can be added and removed while the game runs. Each module can have its own
services through dependency injection, and can share the services of a parent module, such as one that lasts for the whole game.

## Packages

| Package | What it contains |
|---|---|
| `OSK.Petra.Modules` | The engine-agnostic definition of a module |
| `OSK.Petra.Modules.Services` | Modules with their own services, and the builder that creates them |
| `OSK.Petra.Modules.Services.Configuration.Json` | Configuration for a module from a JSON file |
| `OSK.Petra.Godot.Modules` | A module as a node in Godot |
| `OSK.Petra.Godot.Modules.Services` | A module with its own services in Godot. Most Godot games only need this one |

## Concepts

- `IModule`: A part of the game with a name. In Godot, extend the `GameModule` node.
- `IServiceModule`: A module with its own services. In Godot, extend the `GameServiceModule` node.
- `IModuleServiceBuilder`: Collects the services and configuration of a module, and builds its service provider.
- `IModuleConfigurationProvider`: Provides the configuration of a module. It's optional.
- `GameModuleBootstrapper`: The entry point in Godot. It builds the services of a module and initializes it.
- `IGameServiceConfigurator`: Registers services in Godot. A module can implement it, or it can be a class that several modules share.

## Getting started in Godot

Make the module the root node of its scene, register its services, and initialize it when it enters the scene tree:

```csharp
public partial class LevelModule : GameServiceModule, IGameServiceConfigurator
{
    public override ModuleName ModuleName => "Level01";

    public void Configure(IGameModuleServiceBuilder serviceBuilder)
    {
        serviceBuilder.Services.AddSingleton<IScoreService, ScoreService>();
        serviceBuilder.AddNode<EnemySpawner>();
    }

    public override void _EnterTree() => GameModuleBootstrapper.Initialize(this);
}
```

The module then fills every property and field marked with `[Inject]`, on itself and on all the nodes below it:

```csharp
public partial class Hud : Control
{
    [Inject]
    private IScoreService Score { get; set; }

    public override void _Ready() => Score.AddPoints(10);
}
```

- Initialize in `_EnterTree`, so the nodes below the module can use their services in `_Ready`. Godot calls `_Ready` on child nodes before
  their parent, so initializing in the module's `_Ready` is too late for them.
- `AddNode` registers a node that's already in the scene, so other nodes can have it injected. It throws an `InvalidOperationException` if there's
  none. To register it as an interface, use `AddNode<TInterface, TNode>()`.
- A service that isn't registered throws an `InvalidOperationException`. Use `[Inject(NotRequired = true)]` to get null instead.

Nodes that are added later aren't injected automatically. Do it yourself, before adding them to the scene tree:

```csharp
DependencyInjector.InjectDependencies(levelModule.Services, enemy);
```

## Sharing services with a parent module

Set a parent to use its services as well, such as those of a global module that's an autoload:

```csharp
GameModuleBootstrapper.Initialize(this, options => options.WithParent(globalModule));
```

- The module's own services are used first, then those of its parent, the parent's parent, and so on.
- Initialize the parent first. Its services are read when the module is initialized, so later changes aren't picked up.
- A singleton of the parent is the same object in both modules. The exception is an open generic service, such as `typeof(Repository<>)`, which each
  module creates for itself.
- If the parent registered several services of the same type, the module only gets the last one.

To reverse that order, make the parent the primary one. Its services are then used first, and the module's own only for what the parent doesn't have:

```csharp
GameModuleBootstrapper.Initialize(this, options => options.WithParent(globalModule, useParentProviderAsPrimary: true));
```

## Sharing registrations between modules

To register the same services in several modules, put them in a class of their own:

```csharp
public class CombatServices : IGameServiceConfigurator
{
    public void Configure(IGameModuleServiceBuilder serviceBuilder)
        => serviceBuilder.Services.AddSingleton<IDamageService, DamageService>();
}
```

```csharp
GameModuleBootstrapper.Initialize(this, options => options.WithServiceConfigurators(new CombatServices()));
```

They run in the order they're given, before the module's own `Configure`. Each module still gets its own instances.

## Running code after a module is initialized

Add an action for anything that has to start once every node has its services:

```csharp
serviceBuilder.AddPostInitializationAction<EnemySpawner>(spawner => spawner.Start());
```

## Configuration

A module can read settings from an `IConfiguration`, which is available as `Configuration` on the service builder. To load it from a JSON file:

```csharp
GameModuleBootstrapper.Initialize(this, options => options.WithConfigurationProvider(new JsonConfigurationProvider("appsettings.json")));
```

- The file is read from the folder of the game's assemblies, unless you pass a base path. It throws a `FileNotFoundException` if the file doesn't exist.
- The configuration is only on the builder. To inject it, register it with `serviceBuilder.Services.AddSingleton(serviceBuilder.Configuration)`.
- Without a provider in the options, the module itself is used if it implements `IModuleConfigurationProvider`, then its parent. Otherwise
  the configuration is empty.

## Other engines

Extend `ModuleServiceBuilder` to add what the engine needs, and implement `IServiceModule` on the engine's own type of object:

```csharp
public class EngineServiceBuilder(IGameServiceProvider parentServices) : ModuleServiceBuilder(parentServices)
{
}
```

```csharp
var builder = new EngineServiceBuilder(globalModule.Services);
builder.Services.AddSingleton<IScoreService, ScoreService>();

var services = builder.BuildServiceProvider();
levelModule.Initialize(services);

foreach (var action in builder.PostInitializationActions)
{
    action(services);
}
```

In its `Initialize`, the module keeps the services and calls `DependencyInjector.InjectDependencies` for each of its objects.

# Documentation
A [Docs Page](https://opensourcekingdom.github.io/OSK.Petra.Modules/index.html) is available to help with code search

# Contributions and Issues
Any and all contributions are appreciated! Please be sure to follow the branch naming convention OSK-{issue number}-{deliminated}-{branch}-{name} as current workflows rely on it for automatic issue closure. Please submit issues for discussion and tracking using the github issue tracker.
