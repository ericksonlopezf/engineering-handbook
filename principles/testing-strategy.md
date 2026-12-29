# Testing Strategy

## Philosophy

> "Tests should verify behavior, not implementation."

Each test type has a distinct scope and purpose. Mixing them creates fragile tests that break when implementation details change.

---

## Test Pyramid

```
                   ┌────────────────┐
                   │  E2E / Manual  │   ← Confidence, not coverage
                   └───────┬────────┘
               ┌───────────▼───────────┐
               │  Integration Tests    │   ← HTTP + real DB (Testcontainers)
               └───────────┬───────────┘
        ┌──────────────────▼──────────────────┐
        │           Unit Tests                │   ← Domain + Application (NSubstitute)
        └─────────────────────────────────────┘
```

---

## Unit Tests

**Scope:** Domain aggregates + Application handlers in `EnterpriseApi.Tests.Unit`

**What's mocked:** `IProductRepository`, `IUnitOfWork` (NSubstitute)

**What's not mocked:** Domain logic — `Product.Create()`, `Product.RemoveStock()`, etc.

**Framework:** xUnit + AwesomeAssertions + NSubstitute

### Domain tests

```csharp
// ProductTests.cs
[Fact]
public void Create_WithValidData_ShouldSucceed()
{
    var result = Product.Create("Widget Pro", "Description", 29.99m, 100);

    result.IsSuccess.Should().BeTrue();
    result.Value.Name.Should().Be("Widget Pro");
    result.Value.DomainEvents.Should().HaveCount(1);
}

[Theory]
[InlineData(0)]
[InlineData(-1)]
public void Create_WithNonPositivePrice_ShouldFail(decimal price)
{
    var result = Product.Create("Widget", "Desc", price, 0);

    result.IsFailure.Should().BeTrue();
    result.Error.Code.Should().Be("Product.InvalidPrice");
}
```

**Pattern:** Every domain method that can fail → test both success and all failure paths.

### Handler tests

```csharp
// ProductHandlerTests.cs
[Fact]
public async Task Handle_WithValidCommand_ShouldAddProductAndReturnId()
{
    var command = new CreateProductCommand("Widget", "Desc", 9.99m, 50);

    var result = await new CreateProductHandler(_repository, _unitOfWork)
        .Handle(command, CancellationToken.None);

    result.IsSuccess.Should().BeTrue();
    await _repository.Received(1).AddAsync(Arg.Any<Product>(), Arg.Any<CancellationToken>());
    await _unitOfWork.Received(1).SaveChangesAsync(Arg.Any<CancellationToken>());
}

[Fact]
public async Task Handle_WithNegativePrice_ShouldReturnFailure_WithoutCallingRepository()
{
    var result = await new CreateProductHandler(_repository, _unitOfWork)
        .Handle(new CreateProductCommand("Widget", "Desc", -1m, 0), CancellationToken.None);

    result.IsFailure.Should().BeTrue();
    await _repository.DidNotReceive().AddAsync(Arg.Any<Product>(), Arg.Any<CancellationToken>());
}
```

**Key pattern:** On domain failure, verify that I/O was NOT called. This confirms the Result check before the side effect.

---

## Integration Tests

**Scope:** Full HTTP request → database → HTTP response in `EnterpriseApi.Tests.Integration`

**Technology:** `WebApplicationFactory<Program>` + Testcontainers (PostgreSQL 17)

**Database:** Each test collection gets a fresh PostgreSQL container. Each test runs in a transaction that is rolled back after the test.

```csharp
// ProductsApiTests.cs
public class ProductsApiTests : IClassFixture<TestDatabaseFixture>
{
    private readonly HttpClient _client;

    [Fact]
    public async Task POST_products_ShouldReturn201_WhenCommandIsValid()
    {
        var response = await _client.PostAsJsonAsync("/api/products", new
        {
            name = "Integration Widget",
            description = "Test product",
            price = 49.99,
            initialStock = 100
        });

        response.StatusCode.Should().Be(HttpStatusCode.Created);
        response.Headers.Location.Should().NotBeNull();
    }

    [Fact]
    public async Task POST_products_ShouldReturn422_WhenPriceIsNegative()
    {
        var response = await _client.PostAsJsonAsync("/api/products", new
        {
            name = "Widget",
            description = "Desc",
            price = -1,
            initialStock = 0
        });

        response.StatusCode.Should().Be(HttpStatusCode.UnprocessableEntity);
    }
}
```

### Testcontainers setup

```csharp
public class TestDatabaseFixture : IAsyncLifetime
{
    private readonly PostgreSqlContainer _pgContainer = new PostgreSqlBuilder()
        .WithImage("postgres:17-alpine")
        .WithDatabase("enterprise_test")
        .WithUsername("test")
        .WithPassword("test")
        .Build();

    public async Task InitializeAsync()
    {
        await _pgContainer.StartAsync();
        // Run migrations
        await RunMigrationsAsync(_pgContainer.GetConnectionString());
    }

    public async Task DisposeAsync()
        => await _pgContainer.DisposeAsync();
}
```

---

## What NOT to test

| Scenario | Why |
|---|---|
| `EricksonLopez.Mediator` generated dispatch plumbing | Source-generated infrastructure — test handler and pipeline behavior |
| Dapper SQL parsing | Library code |
| FluentValidation attribute parsing | Library code |
| `Result<T>` internal state | Test behavior, not Result's implementation |
| Infrastructure implementations | Unit tests mock them; integration tests cover them end-to-end |

---

## Coverage Targets

| Layer | Target | Reason |
|---|---|---|
| Domain | 100% line coverage + Stryker >= 95% (`ADR-064`, `concurrency <= 2`) | All invariant paths must be covered |
| Application handlers | 90%+ line coverage + Stryker >= 95% (`ADR-064`, `concurrency <= 2`) | All success + failure paths |
| Infrastructure | 0% unit / covered by integration | Mocked in unit tests |
| API endpoints | Covered by integration | No unit tests for endpoints |

> **Note:** 100% coverage is not the goal. 100% behavior coverage for domain methods is.

---

## Running Tests

```bash
# Unit tests (fast, no Docker)
dotnet test tests/EnterpriseApi.Tests.Unit --verbosity minimal

# Integration tests (requires Docker running)
dotnet test tests/EnterpriseApi.Tests.Integration

# All with coverage report
dotnet test --collect:"XPlat Code Coverage"
dotnet tool run reportgenerator -reports:**/coverage.cobertura.xml -targetdir:coverage-report
```
