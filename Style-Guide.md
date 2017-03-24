# Front-End
- Localize all texts immediately, using `TEXTS.get("XYZ")`. Open `Texts.nls` to open the editor, and keep the tab open somewhere. The important thing is there should be no hard-coded strings.
- Menus items which open dialogs must be labelled with trailing dots at the end (e.g. "Edit..."). The localization key for such items end with an underscore (e.g. `TEXTS.get("Edit_")`).
- UI labels should be capitalised consistently; the first letter is upper case, and everything else lower case. E.g. "Edit category...".

### Forms
- When creating a new form, always create a GroupBox (called "GroupBox") directly beneath the MainBox, and nest the rest of the UI elements within it. 


# Back-End
- All services must have permission checks implemented.

## Database

### Portability
- Avoid database-specific types (e.g. VARCHAR) in liquibase updates. Using fully-qualified type names from `java.sql.Types` are both valid and portable. 
- Avoid writing SQL statements in liquibase updates. Most of the required operations are provided by liquibase XML statements.
- Avoid `createNativeQuery` instructions in JPA. Try to use JPQL queries and entities as much as possible.

### JPA
- Define all JPQL queries as `NamedQueries` on the relevant entity. This ensures that they are validated on startup. 

### Data Transfer
- Never pass JPA entities through to the front-end. 
    - This is because managed entities will become detached, and lazily-loaded data will not be available.
    - Even worse, if entities are modified on the front-end and then re-merged, the changes will be automatically persisted. (!!)
    - Instead, use the `PageData` and `FormData` DTOs (data-transfer objects) provided, and the `MappingUtility`.
    - (Probably this won't be possible anyway as entities aren't Serializable, but i'm just saying - don't even try.)

## Tests
- It's quite easy to do, so try to write at least one test case for each service method you create. Mockito is integrated into the project, and test skeleton classes are created automatically. There are a few examples.