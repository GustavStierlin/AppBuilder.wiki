```mermaid
classDiagram
    class CrudManager {
        +IQueryable BuildQuery(EntitySchema schema, IQueryCollection filters)
        +Expression<Func<object, bool>> BuildFilterExpression(FieldSchema field, string value)
        +List<string> GetSortableFields(EntitySchema schema)
    }

    class ExpressionBuilder {
        +Expression<Func<object, bool>> BuildEquals(FieldSchema, value)
        +Expression<Func<object, bool>> BuildContains(FieldSchema, value)
    }

    CrudManager --> ExpressionBuilder : builds predicates with

```