```mermaid
classDiagram
    class SchemaManager {
        +Task<EntitySchema> LoadEntitySchema(Guid appId, string entityName)
        +Task SaveEntitySchema(Guid appId, EntitySchema schema)
        +Task<List<FieldSchema>> GetFields(Guid appId, string entityName)
    }

    class SchemaRepository {
        +Task<EntitySchema> GetEntity(Guid appId, string entity)
        +Task SaveSchema(Guid appId, EntitySchema schema)
    }

    SchemaManager --> SchemaRepository : delegates to

```