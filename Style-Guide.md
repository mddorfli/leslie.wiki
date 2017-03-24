## Front-End
- Localize all texts immediately, using `TEXTS.get("XYZ")`. Open `Texts.nls` to open the editor, and keep the tab open somewhere. The important thing is there should be no hard-coded strings.
- Menus items which open dialogs must be labelled with trailing dots at the end (e.g. "Edit..."). The localization key for such items end with an underscore (e.g. `TEXTS.get("Edit_")`).
- UI labels should be capitalised consistently; the first letter is upper case, and everything else lower case. E.g. "Edit category...".

### Forms
- When creating a new form, always create a GroupBox (called "GroupBox") directly beneath the MainBox, and nest the rest of the UI elements within it. 

## Back-End
- All services must have permission checks implemented.

### Data Transfer
- Never pass JPA entities through to the front-end. (Probably this won't be possible anyway as entities aren't Serializable, but i'm just saying - don't even try.)
    - This is because managed entities will become detached, and lazily-loaded data will not be available.
    - Even worse, if entities are modified on the front-end and then re-merged, the changes will be automatically persisted. (!!)
    - Instead, use the `PageData` and `FormData` DTOs (data-transfer objects) provided, and the `MappingUtility`.

## Database

### Naming conventions
- Use singular table names. E.g. `skill`, or `role`.
- All lowercase, with underscored instead of spaces.
- Join tables are named like `tablea_x_tableb`.

### Portability
- Avoid database-specific types (e.g. VARCHAR) in liquibase updates. Using fully-qualified type names from `java.sql.Types` are both valid and portable. 
- Avoid writing SQL statements in liquibase updates. Most of the required operations are provided by liquibase XML statements.
- Avoid `createNativeQuery` instructions in JPA. Try to use JPQL queries and entities as much as possible.

### JPA
- Define all JPQL queries as `NamedQueries` on the relevant entity. This ensures that they are validated on startup. 
- Write dynamic queries using the JPA query API. It's ugly and less readable, but it's more efficient (saves parsing JPQL).
- Use parameters rather than inserting literals (e.g. `WHERE u.name = :username`).
- Avoid bulk update and bulk delete statements (e.g. `UPDATE User SET lastModified = CURRENT_TIMESTAMP`). 
    - They don't update entities in the JPA cache, so you can have your changes overridden.
    - If you have to, make sure it's the first statement in the transaction, and test it well for dirty cache issues.
- When creating JPA entity classes, give package visibility to setters of primary key fields. 
    - This protects them from modification, but still allows them to be tested from a package of the same name.

## Testing
- Writing integration tests is quite easy to do, so try to write at least one test case for each service method you create. Mockito is integrated into the project, and test skeleton classes are created automatically. There are a few examples.
