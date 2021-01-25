The big change from SwingSet 2.x to 3.0.0 was that the package name was changed to all lowercase to comply with standard Java naming conventions.

So to migrate from SwingSet 2.x to 3.0.0, developers only needed to update their imports from:
`import com.nqadmin.swingSet.X`
to:
`import com.nqadmin.swingset.X`

SwingSet 4 was a major rewrite of SwingSet:
* Moved recurring data members and logic to SSCommon
* Established SSComponentInterface interface to be implemented by all SwingSet components and eliminate redundant code.
* Elimination of bound JTextFields/Document Listeners for components NOT based on JTextComponent
* Support for null/blank item in combo boxes
* SSComboBox and SSDBComboBox use GlazedLists filtering by default
* Using custom jdbcrowsetimpl to support Java 11+ (see https://github.com/bpangburn/jdbcrowsetimpl)
* Deprecated SSConnection, SSRowSet, and SSJdbcRowSetImpl. Now using java.sql.Connection, javax.sql.RowSet (com.nqadmin.rowset.JdbcRowSetImpl), and com.nqadmin.swingset.datasources.RowSetOps, which is a utility class with RowSet convenience methods.
* Addition of SSFormViewScreenHelper and SSDataGridScreenHelper to SwingSet utils package to assist with standardized screen creation.
* See CHANGELOG.txt for additional details: https://github.com/bpangburn/swingset/blob/master/swingset/CHANGELOG.txt

One unintended benefit of changing the package name to all lowercase in SwingSet 3.0.0 is that 3+ jars can co-exist with older SwingSet jars. This allows UI screens to be converted in phases.

The rest of these instructions presume the developer is upgrading from SwingSet 2.x to SwingSet 4.

Any search/replace described herein was done in the Eclipse IDE using "Eclipse->Search->File..." and making sure "Case sensitive" is checked. Generally, the "Scope" was set to "Selected resource in 'Project Explorer'".

### Fix imports:

1. replace `com.nqadmin.swingSet` with `com.nqadmin.swingset` (when converting from SwingSet versions _prior_ to 3.0.0)
2. replace `com.nqadmin.swingset.datasources.SSJdbcRowSetImpl` with `javax.sql.RowSet`
3. add `import com.nqadmin.rowset.JdbcRowSetImpl;` to classes with `import javax.sql.RowSet;`

### Update RowSet variables:

1. replace `new SSJdbcRowSetImpl(` with `new JdbcRowSetImpl(`
2. replace `SSJdbcRowSetImpl` with `RowSet`
3. replace `SSRowSet` with `RowSet`

### Fix deprecations:

1. replace `SSConnection` with `Connection` (Do NOT limit to 'Whole word' in order to capture method calls. E.g., `getSSConnection()` to `getConnection()`)
2. replace `SSDBNavImp` with `SSDBNavImpl` (adding "l")
3. replace `setPredefinedOptions(SSComboBox.YES_NO_OPTION)` with `setOptions(YesNo.class)` and add `import com.nqadmin.swingset.enums.YesNo;`
4. replace `setPredefinedOptions(SSComboBox.INCLUDE_EXCLUDE_OPTION)` with `setOptions(IncludeExclude.class)` and add `import om.nqadmin.swingset.enums.IncludeExclude;`
5. replace `setPredefinedOptions(SSComboBox.SEX_OPTION)` with `setOptions(Gender3.class)` and add `import om.nqadmin.swingset.enums.Gender3;`
6. replace `setSelectedIndex(-1)` with `setSelectedMapping(null)`
7. replace `setSelectedIndex(` with `setSelectedMapping(` **CAUTION: Only safe if combo mappings are sequential starting from 0**
8. replace `getSelectedIndex(` with `getSelectedMapping(` **CAUTION: Only safe if combo mappings are sequential starting from 0**

### Other:

1. Make sure application user interface (UI) is instantiated on the Swing Event Dispatch Thread. E.g., `SwingUtilities.invokeLater(() -> new MyTopLevelScreen());`