
```mermaid
classDiagram
    class EFMigrationService {
        +Task ApplyMigrations(Guid appId)
        +string GenerateModelCode(EntitySchema schema)
        +string GenerateDbContextCode(AppSchema fullSchema)
        +Assembly CompileAppAssembly(Guid appId)
    }

    class CodeGenerator {
        +string GenerateEntityClass(EntitySchema schema)
        +string GenerateDbContextClass(AppSchema schema)
    }

    class MigrationRunner {
        +Task ApplyMigration(Assembly compiledAssembly, string connStr)
    }

    EFMigrationService --> CodeGenerator
    EFMigrationService --> MigrationRunner

```