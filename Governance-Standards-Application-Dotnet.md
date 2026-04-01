# Dotnet

Standards for generated .NET/C# application code, including project structure, dependency management, Azure SDK patterns, and Azure Functions isolated worker model requirements.

**5 principles**

---

| ID | Principle | Rationale |
|-----|-----------|-----------|
| STAN-CS-001 | Use Azure SDK with DefaultAzureCredential | Always use DefaultAzureCredential from Azure.Identity for authenticating to Azure services.  This wo |
| STAN-CS-002 | Complete Project Structure | Every generated .NET app must include a .csproj file with all NuGet PackageReferences, a Program.cs  |
| STAN-CS-003 | Azure Functions Isolated Worker Model | All C# Azure Functions must target the .NET isolated worker model using Microsoft.Azure.Functions.Wo |
| STAN-CS-004 | Configuration via appsettings.json | Use IConfiguration with appsettings.json for all configuration. Never hardcode endpoints, connection |
| STAN-CS-005 | Dependency Injection | Use IServiceCollection for DI registration.  All services, repositories, and Azure SDK clients must  |

### STAN-CS-001: Use Azure SDK with DefaultAzureCredential

Always use DefaultAzureCredential from Azure.Identity for authenticating to Azure services.  This works with managed identity in Azure and developer credentials locally.

**Applies to**: `app-developer`

**Examples**:

- using Azure.Identity;
- var credential = new DefaultAzureCredential();
- Never pass connection strings when managed identity is available

---

### STAN-CS-002: Complete Project Structure

Every generated .NET app must include a .csproj file with all NuGet PackageReferences, a Program.cs entry point, and all model/DTO classes referenced by services.  No file may reference a type that is not defined in the generated output.

**Applies to**: `app-developer`

**Examples**:

- MyApp.csproj — project file with all PackageReferences
- Program.cs — entry point with DI registration
- Models/Project.cs — every referenced model class must exist
- If a service references 'ProjectDto', that class must be generated

---

### STAN-CS-003: Azure Functions Isolated Worker Model

All C# Azure Functions must target the .NET isolated worker model using Microsoft.Azure.Functions.Worker (not the in-process model). Must include host.json (version 2.0) and local.settings.json with all required app settings.

**Applies to**: `app-developer`

**Examples**:

- Target net8.0 with Microsoft.Azure.Functions.Worker packages
- host.json with version 2.0 extensionBundle
- local.settings.json with FUNCTIONS_WORKER_RUNTIME = dotnet-isolated
- Program.cs with HostBuilder configuration

---

### STAN-CS-004: Configuration via appsettings.json

Use IConfiguration with appsettings.json for all configuration. Never hardcode endpoints, connection strings, or secrets.  Use the Options pattern for strongly-typed settings.

**Applies to**: `app-developer`

**Examples**:

- builder.Configuration.AddJsonFile("appsettings.json")
- services.Configure<MyOptions>(config.GetSection("MyOptions"))
- Never hardcode URLs, ports, or service endpoints

---

### STAN-CS-005: Dependency Injection

Use IServiceCollection for DI registration.  All services, repositories, and Azure SDK clients must be registered in Program.cs.  Use interface-based abstractions for testability.

**Applies to**: `app-developer`

**Examples**:

- builder.Services.AddSingleton<IMyService, MyService>();
- builder.Services.AddAzureClients(b => b.AddBlobServiceClient(...));
- Register all services used by controllers/functions in Program.cs

---
