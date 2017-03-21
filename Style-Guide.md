# Keep the database portable

- Avoid database-specific types (e.g. VARCHAR) in liquibase updates. Using fully-qualified type names from `java.sql.Types` are both valid and portable. 
- Avoid writing SQL statements in liquibase updates. Most of the required operations are provided by liquibase XML statements.
- Avoid `createNativeQuery` instructions in JPA. Try to use JPQL queries and entities as much as possible.

# Data transfer
- Do not pass JPA entities through to the front-end. (This is because entities will become detached, and lazily-loaded data will not be available.) Use the `PageData` and `FormData` dto (data-transfer objects) and `MappingUtility` provided.

# JPA
- Define all JPQL queries as `NamedQueries` on the relevant entity. This ensures that they are validated on startup. 