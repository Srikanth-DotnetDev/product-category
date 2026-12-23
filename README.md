# Product Category Service

A product catalog built with ASP.NET Core on .NET 10. It has Razor Pages for people, a REST API for other systems, and Bicep templates that set up its Azure environment.

![CI](https://github.com/Srikanth-DotnetDev/product-category/actions/workflows/ci.yml/badge.svg)

## What's inside

- **Web:** create, edit and delete products and categories
- **REST API:** the same data at `/api/products` and `/api/categories`, with an OpenAPI document in development
- **Layers:** `Domain`, `Application`, `Infrastructure` and `Web`
- **Infrastructure as code:** App Service with a staging slot, Key Vault, Azure SQL, Application Insights and Log Analytics
- **Secrets:** read from Key Vault through a managed identity, so none are stored in the code

## Run it

You need the .NET 10 SDK.

```bash
dotnet run --project Web
```

Data is held in memory and resets on each start. Sample requests are in [`Web/product-category.http`](Web/product-category.http).

## Deploy to Azure

[`deployment/QUICKSTART.md`](deployment/QUICKSTART.md) covers the setup. The deploy workflow is started by hand from the Actions tab.

## Current limits

- The Bicep template creates an Azure SQL database, but the app does not use it yet.
- There are no automated tests yet.
- The API has no authentication.
