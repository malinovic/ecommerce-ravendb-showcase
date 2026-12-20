# ecommerce-ravendb
E-Commerce RavenDB demo

### Prerequisites

Make sure that you have the following installed:

- .NET 10
- PNPM v12
- Docker v4

### Quick Start

To run and test the application quickly, ensure that docker is up and running.
Then run following command:

```bash
docker-compose up
```

### DEV Guide

#### FE

Move to the frontend project `ERS.Web` and run:

```bash 
pnpm install
# ensure that the install works without errors
pnpm start
```

The FE app will open in [localhost:4200](http://localhost:4200)

#### BE

If you need RavenDB running locally, start it from the repository root with:

```bash
docker-compose up ravendb
```

RavenDB Studio will be available at [localhost:8080](http://localhost:8080).

Move to the backend project `ERS.Api` and run:

```bash
dotnet restore
dotnet run --launch-profile https
```

The API will run on:

- HTTPS: [localhost:7227](https://localhost:7227) (default target for the FE dev proxy)
- HTTP: [localhost:5198](http://localhost:5198)

> **Note:** To run HTTP-only, use `dotnet run`. For automatic reload on file changes, use `dotnet watch --launch-profile https`.

In `Development` mode, the OpenAPI specification is available at [localhost:7227/openapi/v1.json](https://localhost:7227/openapi/v1.json), and you can verify the API with `GET` [localhost:7227/api/products](https://localhost:7227/api/products).

