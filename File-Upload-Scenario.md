```mermaid
sequenceDiagram
    participant Supplier
    participant ObjectStore as Object Store
    participant Topic1 as Topic 1
    participant Airbyte
    participant Raw as Raw Object Store
    participant Topic2 as Topic 2
    participant Spark
    participant Iceberg

    Supplier ->> ObjectStore: Upload file
    ObjectStore ->> Topic1: Send notification
    Topic1 ->> Airbyte: Notification received
    Airbyte ->> Raw: Copy file from Object Store
    Raw ->> Topic2: Send message
    Topic2 ->> Spark: Notification received
    Spark ->> Raw: Process data
    Spark ->> Iceberg: Transform and write data
```
