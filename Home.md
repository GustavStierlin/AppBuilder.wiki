
# Basic Overview of the idea
```mermaid
flowchart TD

%% --- GET Request and Controller Flow ---
A1[HTTP GET /apps/slug/entity/list] --> A2[DynamicAppController GetListView]
A2 --> B1[AppManager LoadAppBySlug]
A2 --> B2[SchemaManager LoadEntitySchema]
A2 --> B3[DbContextManager ResolveDbContext]
A2 --> C1[CrudManager BuildQuery]
C1 --> C2[AppEntityDataSource ExecuteQuery]
C2 --> C3[Returns List of DynamicEntityModel]
A2 --> D1[ViewModelBuilder BuildListViewModel]
D1 --> D2[Returns ListViewModel with schema and data]
D2 --> E1[Blazor renders DynamicListComponent]
E1 --> E2[FieldRenderer loops over schema fields]

%% --- POST Request Flow ---
F1[POST /apps/slug/entity/edit] --> G1[DynamicAppController SubmitForm]
G1 --> G2[SchemaManager LoadEntitySchema]
G1 --> G3[FormManager ValidateInput]
G1 --> G4[AppEntityDataSource SaveEntity]
G4 --> G5[DbContextManager ResolveDbContext]
G5 --> G6[DbContext Set Add and SaveChanges]

%% --- Schema and Migration Flow ---
H1[User creates schema in UI] --> H2[SchemaManager SaveEntitySchema]
H2 --> H3[EFMigrationService GenerateModelCode]
H3 --> H4[EFMigrationService GenerateDbContext]
H4 --> H5[EFMigrationService CompileAppAssembly]
H5 --> H6[EFMigrationService ApplyMigrations]
H6 --> H7[New DB or table created per app]

```


# Sequence Diagram
```mermaid
sequenceDiagram
    participant User
    participant PageBuilderUI
    participant SchemaManager
    participant EFMigrationService
    participant CodeGenerator
    participant DbContextManager
    participant MigrationRunner
    participant AppDatabase

    User->>PageBuilderUI: Define new Page (e.g., "Products")
    PageBuilderUI->>SchemaManager: SaveEntitySchema(appId, entitySchema)
    SchemaManager-->>PageBuilderUI: Confirm schema saved

    PageBuilderUI->>EFMigrationService: StartMigrationPipeline(appId)

    EFMigrationService->>CodeGenerator: GenerateModelCode(entitySchema)
    CodeGenerator-->>EFMigrationService: Return Product.cs

    EFMigrationService->>CodeGenerator: GenerateDbContext(entitySchema)
    CodeGenerator-->>EFMigrationService: Return AppDbContext.cs

    EFMigrationService->>CodeGenerator: CompileAppAssembly(appId)
    CodeGenerator-->>EFMigrationService: Return CompiledAssembly.dll

    EFMigrationService->>MigrationRunner: ApplyMigrations(appId)

    MigrationRunner->>DbContextManager: GetDbContext(appId)
    DbContextManager-->>MigrationRunner: Return scoped DbContext

    MigrationRunner->>AppDatabase: Run EF Migrations
    AppDatabase-->>MigrationRunner: DB Tables Created

    MigrationRunner-->>EFMigrationService: Migration success
    EFMigrationService-->>PageBuilderUI: Migration complete
    PageBuilderUI-->>User: Page created and ready to use

```

