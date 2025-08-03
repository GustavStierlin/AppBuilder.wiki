
```mermaid
classDiagram
    class DbContextManager {
        +Task<DbContext> ResolveDbContext(Guid appId)
        +Task<Assembly> LoadOrCompileAssembly(Guid appId)
        +Type GetDbContextType(Assembly compiledAssembly)
    }

    class ConnectionStore {
        +string GetConnectionString(Guid appId)
    }

    class CompiledAssemblyCache {
        +Assembly GetOrBuild(Guid appId)
    }

    DbContextManager --> ConnectionStore : fetches DB info
    DbContextManager --> CompiledAssemblyCache : loads/compiles EF context

```