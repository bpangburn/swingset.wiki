# Migration to SwingSet 4.x

This page describes migration from SwingSet 3.x, and where relevant older 2.x code, to SwingSet 4.0.x.

SwingSet 4.0.x was a major cleanup and modernization release. It preserved much of the public component model, but changed several APIs, deprecated older SwingSet-specific data source classes, and clarified combo-box terminology.

This page is intentionally scoped to the 3.x/older-to-4.0.x migration path. Later API changes for 4.1.x or a future 5.x release should be documented separately.

## Background

The major change from SwingSet 2.x to SwingSet 3.0.0 was that the package name changed to all lowercase to comply with standard Java naming conventions.

Code using SwingSet 2.x imports such as:

```java
import com.nqadmin.swingSet.X;
```

should use the lowercase package name:

```java
import com.nqadmin.swingset.X;
```

One unintended benefit of the package-name change is that SwingSet 3.x and later JAR files can coexist with older SwingSet 2.x JAR files. This may allow application screens to be converted in phases.

## Major 4.0.x changes

SwingSet 4.0.x introduced several important changes:

- Moved recurring data members and shared component logic to `SSCommon`.
- Added `SSComponentInterface` for shared SwingSet component behavior.
- Reduced redundant bound `JTextField` / document listener logic for components that are not based on `JTextComponent`.
- Added support for null/blank combo-box items.
- Updated `SSComboBox` and `SSDBComboBox` to use GlazedLists filtering by default.
- Added Java 11+ compatible rowset support using [`jdbcrowsetimpl`](https://github.com/bpangburn/jdbcrowsetimpl).
- Deprecated `SSConnection`, `SSRowSet`, and `SSJdbcRowSetImpl`.
- Shifted data-source code toward standard `java.sql.Connection`, `javax.sql.RowSet`, `com.nqadmin.rowset.JdbcRowSetImpl`, and `com.nqadmin.swingset.datasources.RowSetOps`.
- Added `SSFormViewScreenHelper` and `SSDataGridScreenHelper` in the `com.nqadmin.swingset.utils` package to help standardize screen construction.

For additional release detail, see the changelog files in the repository, especially the module changelog for the version you are targeting.

## Recommended migration order

A practical migration order is:

1. Update package imports.
2. Replace deprecated SwingSet rowset and connection classes.
3. Fix combo-box API changes.
4. Compile.
5. Resolve remaining deprecations and behavioral changes screen-by-screen.
6. Test insert, update, delete, rollback, commit, and navigation flows.
7. Pay special attention to screens using `SSDataGrid`, `SSComboBox`, `SSDBComboBox`, or `SSFormViewScreenHelper`.

## Search and replace notes

The original migration work was performed in Eclipse using:

```text
Search -> File...
```

Recommended Eclipse search settings:

- Enable **Case sensitive**.
- Scope searches to the selected project or selected source folder when possible.
- Avoid overly broad global replacement unless the result has been reviewed.

For some replacements, such as `SSConnection` to `Connection`, you may intentionally avoid **Whole word** matching so method names such as `getSSConnection()` can be found and reviewed. Do not blindly replace every match without compiling and reviewing the affected code.

## Fix imports

### From SwingSet 2.x to 3.x/4.x

When converting from SwingSet versions prior to 3.0.0:

```text
com.nqadmin.swingSet
```

replace with:

```text
com.nqadmin.swingset
```

### RowSet imports

Replace imports of the old SwingSet rowset implementation:

```java
import com.nqadmin.swingset.datasources.SSJdbcRowSetImpl;
```

with standard `RowSet` usage:

```java
import javax.sql.RowSet;
import com.nqadmin.rowset.JdbcRowSetImpl;
```

## Update RowSet variables and constructors

Replace old SwingSet rowset implementations with the Java-compatible `JdbcRowSetImpl` implementation.

Common replacements:

```text
new SSJdbcRowSetImpl(
```

to:

```text
new JdbcRowSetImpl(
```

Replace variable declarations:

```java
SSJdbcRowSetImpl rowSet;
```

or:

```java
SSRowSet rowSet;
```

with:

```java
RowSet rowSet;
```

## Replace deprecated connection and navigation classes

Replace `SSConnection` with `Connection`.

Examples:

```java
SSConnection conn;
```

becomes:

```java
Connection conn;
```

A method such as:

```java
getSSConnection()
```

may become:

```java
getConnection()
```

Review these replacements manually because method names and application-specific wrapper classes may vary.

Replace:

```java
SSDBNavImp
```

with:

```java
SSDBNavImpl
```

`SSDBNavImp` remains as a deprecated compatibility wrapper, but new or migrated code should use `SSDBNavImpl`.

## Combo-box migration

SwingSet 4.0.x clarified combo-box terminology and deprecated several older method names.

### Terminology

In current SwingSet combo-box APIs:

- **Options** are the items displayed to the user.
- **Mappings** are the corresponding values stored in or bound to the database.

For example:

```java
SSComboBox combo = new SSComboBox();

combo.setOptions(
    new String[] {"Red", "Green", "Blue"},
    new int[] {10, 5, 27}
);
```

In this example:

| Displayed option | Mapping |
| --- | ---: |
| `Red` | `10` |
| `Green` | `5` |
| `Blue` | `27` |

If the user selects `Blue`, `getSelectedMapping()` returns `27`.

If mappings are not supplied, SwingSet assigns mapping values sequentially starting at `0`.

### Avoid index-based methods

`getSelectedIndex()` and `setSelectedIndex()` are deprecated and should generally be avoided.

Do not mechanically replace every `getSelectedIndex()` or `setSelectedIndex()` call without checking intent. Prefer:

- `getSelectedMapping()` / `setSelectedMapping()` when code is working with database values.
- `getSelectedEnum()` / `setSelectedEnum()` when code is working with enum values.
- `getSelectedOption()` / `setSelectedOption()` when code is working with displayed options.

Only treat index and mapping as equivalent when mappings are auto-generated sequential values starting at zero and no null/blank item behavior changes the effective list index.

This is especially important because `SSComboBox` and `SSDBComboBox` may use GlazedLists and may include a null/blank first item, which can change list indexes.

### Method replacements

Common combo-box replacements:

| Old API | New/preferred API |
| --- | --- |
| `getSelectedValue()` | `getSelectedMapping()` |
| `setSelectedValue(...)` | `setSelectedMapping(...)` or `setSelectedEnum(...)` for enum values |
| `getSelectedIndex()` | Review intent; usually `getSelectedMapping()` |
| `setSelectedIndex(...)` | Review intent; usually `setSelectedMapping(...)` |
| `setSelectedIndex(-1)` | `setSelectedMapping(null)` |
| `setSelectedStringValue(...)` | `setSelectedOption(...)` |
| `addItem(...)` | `addOption(...)` |
| `updateItem(...)` | `updateOption(...)` |

### Predefined options are now enums

Older predefined options were integer constants such as:

- `SSComboBox.YES_NO_OPTION`
- `SSComboBox.INCLUDE_EXCLUDE_OPTION`
- `SSComboBox.SEX_OPTION`

These have been replaced with Java enums in the `com.nqadmin.swingset.enums` package:

| Old constant | New enum |
| --- | --- |
| `SSComboBox.YES_NO_OPTION` | `YesNo.class` |
| `SSComboBox.INCLUDE_EXCLUDE_OPTION` | `IncludeExclude.class` |
| `SSComboBox.SEX_OPTION` | `Gender3.class` |

Use `setOptions(...)` with the enum class:

```java
import com.nqadmin.swingset.enums.YesNo;
import com.nqadmin.swingset.enums.IncludeExclude;
import com.nqadmin.swingset.enums.Gender3;

SSComboBox yesNoCombo = new SSComboBox();
yesNoCombo.setOptions(YesNo.class);

SSComboBox includeExcludeCombo = new SSComboBox();
includeExcludeCombo.setOptions(IncludeExclude.class);

SSComboBox genderCombo = new SSComboBox();
genderCombo.setOptions(Gender3.class);
```

Developers may also use their own custom enum classes.

### Enum examples

Enum-based combo boxes can be read or set using enum methods:

```java
myIECombo.setSelectedEnum(IncludeExclude.EXCLUDE);
```

```java
if (myYNCombo.getSelectedEnum() == YesNo.YES) {
    // yes selected
}
```

`setSelectedMapping(...)` may also be used with enum-backed combo boxes when the mapping is known:

```java
myYNCombo.setSelectedMapping(1);
```

For the built-in `YesNo` enum, mapping `1` currently corresponds to `YES`.

Prefer `setSelectedEnum(YesNo.YES)` when possible because it is clearer and less dependent on ordinal/mapping assumptions.

### Suggested search replacements for predefined options

Replace:

```java
setPredefinedOptions(SSComboBox.YES_NO_OPTION)
```

with:

```java
setOptions(YesNo.class)
```

and add:

```java
import com.nqadmin.swingset.enums.YesNo;
```

Replace:

```java
setPredefinedOptions(SSComboBox.INCLUDE_EXCLUDE_OPTION)
```

with:

```java
setOptions(IncludeExclude.class)
```

and add:

```java
import com.nqadmin.swingset.enums.IncludeExclude;
```

Replace:

```java
setPredefinedOptions(SSComboBox.SEX_OPTION)
```

with:

```java
setOptions(Gender3.class)
```

and add:

```java
import com.nqadmin.swingset.enums.Gender3;
```

## `SSDBComboBox` constructor guidance

Avoid using the empty `SSDBComboBox()` constructor unless you are intentionally configuring the combo box later.

In typical form-helper screens, use a parameterized constructor to provide the connection, query, primary-key column, and display column.

If the query will be assigned later in `updateSSDBComboBoxes()`, pass `null` for the query constructor parameter.

Example pattern:

```java
SSDBComboBox combo = new SSDBComboBox(
    connection,
    null,
    "part_id",
    "part_name"
);
```

Then update the query later in the helper flow.

## `SSFormViewScreenHelper` notes

When using `SSFormViewScreenHelper`, you generally do not need to create or maintain a separate `SSTextField` for the primary-key column.

The helper maintains a primary-key field that can be accessed by subclasses through:

```java
getTxtPrimaryKey()
```

If you need to refresh database-backed combo boxes in a form-helper screen, use the correctly spelled helper method:

```java
updateSSDBComboBoxes()
```

## `SSDataGrid` notes

When configuring an `SSDataGrid`, the safest general order is:

1. Create the `SSDataGrid`.
2. Set headers, if any.
3. Set the `RowSet`.
4. Apply name-based column configuration, such as hidden columns, uneditable columns, renderers, default values, and primary-column settings.

Example:

```java
SSDataGrid dataGrid = new SSDataGrid();

dataGrid.setHeaders(new String[] {"Part Name", "Color Code", "Weight", "City"});
dataGrid.setRowSet(rowSet);

dataGrid.setHiddenColumns(new String[] {"part_id"});
dataGrid.setUneditableColumns(new String[] {"part_id"});
dataGrid.setComboRenderer(
    "color_code",
    new String[] {"Red", "Green", "Blue"},
    new Integer[] {Integer.valueOf(0), Integer.valueOf(1), Integer.valueOf(2)}
);
dataGrid.setDefaultValues(
    new int[] {1, 2, 3},
    new Object[] {Integer.valueOf(0), Integer.valueOf(20), "New Orleans"}
);
dataGrid.setPrimaryColumn("part_id");
```

Headers should be set before assigning the `RowSet`.

If you use column names rather than column numbers, call those methods after setting the `RowSet`. `SSDataGrid` uses the `RowSet` to convert column names to column numbers.

If you change the underlying query and the query returns the same columns in a different order, review and reapply column-specific settings such as hidden columns, uneditable columns, renderers, default values, and primary-column configuration.

## Swing Event Dispatch Thread

Application user interfaces should be created on the Swing Event Dispatch Thread.

Example:

```java
SwingUtilities.invokeLater(() -> new MyTopLevelScreen());
```

If screen construction needs exception handling or logging, wrap the constructor call appropriately:

```java
SwingUtilities.invokeLater(() -> {
    try {
        new MyTopLevelScreen();
    } catch (Exception ex) {
        logger.error("Unable to open screen.", ex);
    }
});
```

## Testing after migration

After compiling, test the following areas carefully:

- Screen open/close behavior.
- Record navigation.
- Insert/new-record behavior.
- Delete behavior.
- Commit and rollback behavior.
- Combo-box display values and stored mappings.
- Null/blank combo-box behavior.
- `SSDBComboBox` lookup queries.
- `SSDataGrid` hidden columns, uneditable columns, renderers, default values, and primary-key handling.
- Any screens migrated in phases while older SwingSet JAR files remain present.

## Related documentation

- [`README.md`](../README.md)
- [`FAQ.md`](FAQ.md)
- [`CHANGELOG.md`](CHANGELOG.md)
- [`CHANGELOG-AI.md`](../CHANGELOG-AI.md), if present in the repository