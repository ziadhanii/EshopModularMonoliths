# EshopModularMonoliths

A starting point for building an e-shop as a modular monolith in .NET 10: one deployable API host, with each business area kept in its own module project.

## Structure

```
src/
  Bootstrapper/API/      single ASP.NET Core host (net10.0)
  Modules/
    Basket/Basket/       basket module (class library)
    Catalog/Catalog/     catalog module (class library)
    Ordering/Ordering/   ordering module (class library)
  Shared/Shared/         code shared between modules
```

Each module references only `Shared`, and the API project references the three modules, so modules can depend on shared abstractions instead of reaching into each other.

## Status

Early scaffold: the solution structure, project references and .NET 10 setup are in place. `Program.cs` only builds and runs the host, and the modules do not have features yet.

## Stack

- .NET 10 / ASP.NET Core
- .NET solution file at `src/eshop-Modular-Monoliths.slnx`

## Run it

```bash
dotnet run --project src/Bootstrapper/API
```

Requires the .NET 10 SDK.
