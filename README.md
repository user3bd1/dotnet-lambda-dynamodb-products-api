# Products API — ASP.NET Core on AWS Lambda

A serverless **products API** built with **ASP.NET Core** and hosted on **AWS Lambda** (REST API). The API invokes a Lambda function (`MyApi`) that returns product data, and supports limiting how many products are returned.

## Architecture

```text
Client ──HTTPS──> API Gateway / Lambda hosting (ASP.NET Core)
                        │
                        └── Invoke ──> Lambda function "MyApi" ──> Product data (DynamoDB)
```

- ASP.NET Core controllers expose the HTTP endpoints.
- `IAmazonLambda` invokes the backing Lambda function with a JSON payload.
- Responses are deserialised into typed `Products` models (with `Dimensions`, `Meta` and `Review`).

## Endpoints

| Method | Route | Description |
| --- | --- | --- |
| `GET` | `/products` | List products. Optional `?limit=<n>` limits the number returned. |
| `GET` | `/products/{id}` | Get a single product by id. Returns `404` when not found. |

Example:

```http
GET /products?limit=5
Accept: application/json
```

See [`productsApi.http`](productsApi.http) for ready-to-run requests.

## Tech stack

- C# · ASP.NET Core (controllers, OpenAPI in development)
- AWS Lambda hosting (`AddAWSLambdaHosting`, REST API event source)
- Amazon Lambda SDK (`IAmazonLambda`)
- DynamoDB-backed product data via the invoked Lambda function

## Run locally

### Prerequisites

- .NET SDK (version matching `productsApi.csproj`)
- AWS credentials/profile with permission to invoke the `MyApi` Lambda function, if you want live data locally

```bash
dotnet restore
dotnet run
```

The API starts on the local address shown in the console (the `.http` file uses `http://localhost:5150`). In development, OpenAPI is mapped for exploring endpoints.

## Configuration

AWS options are loaded from configuration (`GetAWSOptions()`), so region/profile can be set via `appsettings.json`, environment variables, or your local AWS profile. Do not commit real credentials.

## Deployment notes

The ASP.NET Core app is configured for Lambda hosting with the REST API event source (`AddAWSLambdaHosting(LambdaEventSource.RestApi)`), so it can be published as an AWS Lambda function behind API Gateway. The backing function name is `MyApi` (see `productsController`), which reads the product data. Configure the AWS region/profile through standard AWS configuration; do not commit credentials.

## Project structure

```text
Controllers/   productsController (GET /products, GET /products/{id})
Models/        Products, Dimensions, Meta, Review
Program.cs     Lambda hosting, AWS services, CORS, OpenAPI
```

## Notes & future work

- Restrict the current allow-any-origin CORS policy to known front-end origins for production use.
- Add integration tests with a mocked `IAmazonLambda`.
- Add pagination metadata alongside `limit`.
