```mermaid
classDiagram
    class FormManager {
        +ValidationResult ValidateInput(EntitySchema schema, Dictionary<string, object> formData)
        +object ConvertValue(FieldSchema field, object raw)
    }

    class ValidationResult {
        +bool IsValid
        +List<ValidationError> Errors
    }

    class ValidationError {
        -string FieldName
        -string Message
    }

```