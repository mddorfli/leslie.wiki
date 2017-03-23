# Database Portability
- Avoid database-specific types (e.g. VARCHAR) in liquibase updates. Using fully-qualified type names from `java.sql.Types` are both valid and portable. 
- Avoid writing SQL statements in liquibase updates. Most of the required operations are provided by liquibase XML statements.
- Avoid `createNativeQuery` instructions in JPA. Try to use JPQL queries and entities as much as possible.

# Data Transfer
- Never pass JPA entities through to the front-end. 
    - This is because managed entities will become detached, and lazily-loaded data will not be available.
    - Even worse, if entities are modified on the front-end and then re-merged, the changes will be automatically persisted. (!!)
    - Instead, use the `PageData` and `FormData` DTOs (data-transfer objects) provided, and the `MappingUtility`.
    - (Probably this won't be possible anyway as entities aren't Serializable, but i'm just saying - don't even try.)

# JPA
- Define all JPQL queries as `NamedQueries` on the relevant entity. This ensures that they are validated on startup. 