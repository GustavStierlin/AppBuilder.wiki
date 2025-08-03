```mermaid
classDiagram
    class AppManager {
        +Task<AppModel> LoadAppBySlug(string slug)
        +Task<AppSettings> GetAppSettings(Guid appId)
        +Task<string> GetConnectionString(Guid appId)
    }

    class AppRepository {
        +Task<AppModel> GetBySlug(string slug)
    }

    AppManager --> AppRepository : uses
```