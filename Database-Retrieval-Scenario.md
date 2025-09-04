```mermaidjs
sequenceDiagram
    participant SupplierDB as Supplier Database
    participant Airbyte
    participant Raw as Raw Object Store
    participant Topic2 as Topic 2
    participant Spark
    participant Iceberg

    Airbyte ->> SupplierDB: Retrieve data
    Airbyte ->> Raw: Drop data as file
    Raw ->> Topic2: Send message
    Topic2 ->> Spark: Notification received
    Spark ->> Raw: Read data
    Spark ->> Iceberg: Transform and load data
```
