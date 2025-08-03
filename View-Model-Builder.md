```mermaid
classDiagram
    class ViewModelBuilder {
        +ListViewModel BuildListViewModel(EntitySchema schema, List<DynamicEntityModel> data)
        +FormViewModel BuildFormViewModel(EntitySchema schema, DynamicEntityModel entity)
    }

    class ListViewModel {
        -List<FieldSchema> Fields
        -List<DynamicEntityModel> Records
    }

    class FormViewModel {
        -FieldSchema[] Fields
        -Dictionary<string, object> Values
    }

```