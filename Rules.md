1. Keep the database portable
    1. Avoid database-specific types (e.g. VARCHAR) in liquibase updates. Using fully-qualified type names from `java.sql.Types` are both valid and portable. 
    1. Avoid writing SQL statements in liquibase updates. Most of the required operations are provided by liquibase XML statements.
    1. Avoid `createNativeQuery` instructions in JPA. Try to use JPQL queries and entities as much as possible.

1. DTO
    1. Do not pass JPA entities through to the front-end. (This is because entities will become detached, and lazily-loaded data will not be available.) Use the `PageData` and `FormData` dto (data-transfer objects) and `MappingUtility` provided.

1. JPA
    1. Define all JPQL queries as `NamedQueries` on the relevant entity. This ensures that they are validated on startup. 