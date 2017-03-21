1. Keep the database portable
    1. Avoid database-specific types (e.g. VARCHAR) in liquibase updates. Types provided by from `java.sql.Types.*` are portable. 
    1. Avoid writing SQL statements in liquibase updates. Most of the required operations are provided by liquibase XML statements.
    1. Avoid `createNativeSQL` instructions in JPA. Try to use entities as much as possible.

1. Do not pass JPA entities through to the front-end. Use the `PageData` and `FormData` dto (data-transfer objects) and `MappingUtility` provided.