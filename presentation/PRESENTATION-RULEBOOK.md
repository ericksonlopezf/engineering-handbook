# PRESENTATION RULEBOOK & MINIMAL APIS

> **Authority:** Presentation Layer & HTTP API Standards  
> **Status:** CANONICAL PRESENTATION SPECIFICATION  
> **Runtime:** ASP.NET Core Minimal APIs / Native AOT  

---

## 1. Minimal APIs Architecture

The presentation layer exposes HTTP contracts using ASP.NET Core Minimal APIs mapped to typed Mediator commands and queries.

```
Incoming HTTP Request
       │
       ▼
Security Middleware (Authentication, Tenant Extraction, SSRF)
       │
       ▼
Endpoint Route Handler (MapPost, MapGet)
       │ (Binds Request DTO to Command)
       ▼
EricksonLopez.Mediator Dispatch
       │
       ▼
Result<T> Outcome
       │
       ▼
Result.ToHttpResult() Extension
       │
       ▼
HTTP Response (200 / 201 / 400 / 404 / 409 / 422 / 500)
```

---

## 2. Presentation Rules

## EL-PRES-001 — Zero Domain Logic in Endpoints

### Rule
Endpoint handlers must perform ONLY: (1) HTTP request parameter binding, (2) Mediator dispatch, and (3) Result to HTTP response mapping. Zero business logic, validation logic, or persistence queries may exist in endpoints.

### Classification
MANDATORY

### Scope
All endpoint mappings (`*.Api`).

### Code Example
```csharp
app.MapPost("/api/v1/orders", async (
    [FromBody] CreateOrderRequest request,
    [FromServices] IMediator mediator,
    CancellationToken ct) =>
{
    var command = request.ToCommand();
    var result = await mediator.Send(command, ct);
    return result.Match(
        onSuccess: id => TypedResults.CreatedAtRoute(id, "GetOrderById", new { id }),
        onFailure: _ => result.ToProblemDetails());
});
```

### Why
Maintains the Clean Architecture boundary. Keeps the presentation layer purely as an HTTP transport adapter.

---

## EL-PRES-002 — Functional Result to HTTP Status Mapping

### Rule
API endpoints must map `Result.Error` to standard RFC 7807 `ProblemDetails` status codes via `EricksonLopez.Result.AspNetCore`. Manual `try/catch` blocks in endpoint delegates are prohibited.

### Classification
MANDATORY

### Status Code Mapping Table:
| Result Error Type | HTTP Status Code | RFC 7807 Meaning |
| :--- | :---: | :--- |
| `ErrorType.Validation` | **422** | Unprocessable Entity (Input semantics failed validation) |
| `ErrorType.NotFound` | **404** | Not Found (Resource does not exist) |
| `ErrorType.Conflict` | **409** | Conflict (State or concurrency collision) |
| `ErrorType.Unauthorized` | **401** | Unauthorized (Authentication required) |
| `ErrorType.Forbidden` | **403** | Forbidden (Insufficient permissions) |
| `ErrorType.Failure` | **400** | Bad Request (General domain failure) |
| `Unhandled Exception` | **500** | Internal Server Error (Infrastructure failure middleware) |
