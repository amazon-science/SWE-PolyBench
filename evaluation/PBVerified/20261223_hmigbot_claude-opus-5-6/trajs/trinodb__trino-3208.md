# trinodb__trino-3208

Local evaluation result: resolved.

Submitted patch SHA-256: `7e5a44e79c783092b258016170b70245ee9004ed4b428b085cba7c8024196c36`

## Submitted run

Claude Code 2.1.355 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
cd /testbed; git log --oneline | head -3; git status --short | head; F=$(find . -name MemoryMetadata.java); echo $F; cat $F; find . -path '*memory/src/test*' -name '*.java'; git log --oneline -- $F | head -20
~~~

**Result 1**

~~~
exit code 0, 0.5s
b66262b87d Remove unused method
9b0bf150a6 Ensure kafka splits do not overlap
d3b5711fa8 Remove unused TEMPTO_EXTRA_CONFIG_FILE
./presto-memory/src/main/java/io/prestosql/plugin/memory/MemoryMetadata.java
/*
 * Licensed under the Apache License, Version 2.0 (the "License");
 * you may not use this file except in compliance with the License.
 * You may obtain a copy of the License at
 *
 *     http://www.apache.org/licenses/LICENSE-2.0
 *
 * Unless required by applicable law or agreed to in writing, software
 * distributed under the License is distributed on an "AS IS" BASIS,
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * See the License for the specific language governing permissions and
 * limitations under the License.
 */
package io.prestosql.plugin.memory;

import com.google.common.collect.ImmutableList;
import com.google.common.collect.ImmutableMap;
import com.google.common.collect.ImmutableSet;
import com.google.common.collect.Maps;
import io.airlift.slice.Slice;
import io.prestosql.spi.HostAddress;
import io.prestosql.spi.Node;
import io.prestosql.spi.NodeManager;
import io.prestosql.spi.PrestoException;
import io.prestosql.spi.connector.ColumnHandle;
import io.prestosql.spi.connector.ColumnMetadata;
import io.prestosql.spi.connector.ConnectorInsertTableHandle;
import io.prestosql.spi.connector.ConnectorMetadata;
import io.prestosql.spi.connector.ConnectorNewTableLayout;
import io.prestosql.spi.connector.ConnectorOutputMetadata;
import io.prestosql.spi.connector.ConnectorOutputTableHandle;
import io.prestosql.spi.connector.ConnectorSession;
import io.prestosql.spi.connector.ConnectorTableHandle;
import io.prestosql.spi.connector.ConnectorTableMetadata;
import io.prestosql.spi.connector.ConnectorTableProperties;
import io.prestosql.spi.connector.ConnectorViewDefinition;
import io.prestosql.spi.connector.LimitApplicationResult;
import io.prestosql.spi.connector.SampleType;
import io.prestosql.spi.connector.SchemaNotFoundException;
import io.prestosql.spi.connector.SchemaTableName;
import io.prestosql.spi.connector.SchemaTablePrefix;
import io.prestosql.spi.connector.ViewNotFoundException;
import io.prestosql.spi.statistics.ComputedStatistics;

import javax.annotation.concurrent.ThreadSafe;
import javax.inject.Inject;

import java.util.ArrayList;
import java.util.Collection;
import java.util.HashMap;
import java.util.List;
import java.util.Map;
import java.util.Optional;
import java.util.OptionalDouble;
import java.util.OptionalLong;
import java.util.Set;
import java.util.concurrent.atomic.AtomicLong;

import static com.google.common.base.Preconditions.checkState;
import static com.google.common.base.Verify.verify;
import static com.google.common.collect.ImmutableList.toImmutableList;
import static io.prestosql.spi.StandardErrorCode.ALREADY_EXISTS;
import static io.prestosql.spi.StandardErrorCode.NOT_FOUND;
import static io.prestosql.spi.StandardErrorCode.SCHEMA_NOT_EMPTY;
import static io.prestosql.spi.connector.SampleType.SYSTEM;
import static java.lang.String.format;
import static java.util.Objects.requireNonNull;
import static java.util.stream.Collectors.toList;
import static java.util.stream.Collectors.toMap;

@ThreadSafe
public class MemoryMetadata
        implements ConnectorMetadata
{
    public static final String SCHEMA_NAME = "default";

    private final NodeManager nodeManager;
    private final List<String> schemas = new ArrayList<>();
    private final AtomicLong nextTableId = new AtomicLong();
    private final Map<SchemaTableName, Long> tableIds = new HashMap<>();
    private final Map<Long, TableInfo> tables = new HashMap<>();
    private final Map<SchemaTableName, ConnectorViewDefinition> views = new HashMap<>();

    @Inject
    public MemoryMetadata(NodeManager nodeManager)
    {
        this.nodeManager = requireNonNull(nodeManager, "nodeManager is null");
        this.schemas.add(SCHEMA_NAME);
    }

    @Override
    public synchronized List<String> listSchemaNames(ConnectorSession session)
    {
        return ImmutableList.copyOf(schemas);
    }

    @Override
    public synchronized void createSchema(ConnectorSession session, String schemaName, Map<String, Object> properties)
    {
        if (schemas.contains(schemaName)) {
            throw new PrestoException(ALREADY_EXISTS, format("Schema [%s] already exists", schemaName));
        }
        schemas.add(schemaName);
    }

    @Override
    public synchronized void dropSchema(ConnectorSession session, String schemaName)
    {
        if (!schemas.contains(schemaName)) {
            throw new PrestoException(NOT_FOUND, format("Schema [%s] does not exist", schemaName));
        }

        boolean tablesExist = tables.values().stream()
                .anyMatch(table -> table.getSchemaName().equals(schemaName));

        if (tablesExist) {
            throw new PrestoException(SCHEMA_NOT_EMPTY, "Schema not empty: " + schemaName);
        }

        verify(schemas.remove(schemaName));
    }

    @Override
    public synchronized ConnectorTableHandle getTableHandle(ConnectorSession session, SchemaTableName schemaTableName)
    {
        Long id = tableIds.get(schemaTableName);
        if (id == null) {
            return null;
        }

        return new MemoryTableHandle(id);
    }

    @Override
    public synchronized ConnectorTableMetadata getTableMetadata(ConnectorSession session, ConnectorTableHandle tableHandle)
    {
        MemoryTableHandle handle = (MemoryTableHandle) tableHandle;
        return tables.get(handle.getId()).getMetadata();
    }

    @Override
    public synchronized List<SchemaTableName> listTables(ConnectorSession session, Optional<String> schemaName)
    {
        return tables.values().stream()
                .filter(table -> schemaName.map(table.getSchemaName()::equals).orElse(true))
                .map(TableInfo::getSchemaTableName)
                .collect(toList());
    }

    @Override
    public synchronized Map<String, ColumnHandle> getC
...[1483 characters omitted]...
nectorTableHandle tableHandle, SchemaTableName newTableName)
    {
        checkSchemaExists(newTableName.getSchemaName());
        checkTableNotExists(newTableName);

        MemoryTableHandle handle = (MemoryTableHandle) tableHandle;
        long tableId = handle.getId();

        TableInfo oldInfo = tables.get(tableId);
        tables.put(tableId, new TableInfo(tableId, newTableName.getSchemaName(), newTableName.getTableName(), oldInfo.getColumns(), oldInfo.getDataFragments()));

        tableIds.remove(oldInfo.getSchemaTableName());
        tableIds.put(newTableName, tableId);
    }

    @Override
    public synchronized void createTable(ConnectorSession session, ConnectorTableMetadata tableMetadata, boolean ignoreExisting)
    {
        ConnectorOutputTableHandle outputTableHandle = beginCreateTable(session, tableMetadata, Optional.empty());
        finishCreateTable(session, outputTableHandle, ImmutableList.of(), ImmutableList.of());
    }

    @Override
    public synchronized MemoryOutputTableHandle beginCreateTable(ConnectorSession session, ConnectorTableMetadata tableMetadata, Optional<ConnectorNewTableLayout> layout)
    {
        checkSchemaExists(tableMetadata.getTable().getSchemaName());
        checkTableNotExists(tableMetadata.getTable());
        long tableId = nextTableId.getAndIncrement();
        Set<Node> nodes = nodeManager.getRequiredWorkerNodes();
        checkState(!nodes.isEmpty(), "No Memory nodes available");

        ImmutableList.Builder<ColumnInfo> columns = ImmutableList.builder();
        for (int i = 0; i < tableMetadata.getColumns().size(); i++) {
            ColumnMetadata column = tableMetadata.getColumns().get(i);
            columns.add(new ColumnInfo(new MemoryColumnHandle(i), column.getName(), column.getType()));
        }

        tableIds.put(tableMetadata.getTable(), tableId);
        tables.put(tableId, new TableInfo(
                tableId,
                tableMetadata.getTable().getSchemaName(),
                tableMetadata.getTable().getTableName(),
                columns.build(),
                new HashMap<>()));

        return new MemoryOutputTableHandle(tableId, ImmutableSet.copyOf(tableIds.values()));
    }

    private void checkSchemaExists(String schemaName)
    {
        if (!schemas.contains(schemaName)) {
            throw new SchemaNotFoundException(schemaName);
        }
    }

    private void checkTableNotExists(SchemaTableName tableName)
    {
        if (tableIds.containsKey(tableName)) {
            throw new PrestoException(ALREADY_EXISTS, format("Table [%s] already exists", tableName.toString()));
        }
        if (views.containsKey(tableName)) {
            throw new PrestoException(ALREADY_EXISTS, format("View [%s] already exists", tableName.toString()));
        }
    }

    @Override
    public synchronized Optional<ConnectorOutputMetadata> finishCreateTable(ConnectorSession session, ConnectorOutputTableHandle tableHandle, Collection<Slice> fragments, Collection<ComputedStatistics> computedStatistics)
    {
        requireNonNull(tableHandle, "tableHandle is null");
        MemoryOutputTableHandle memoryOutputHandle = (MemoryOutputTableHandle) tableHandle;

        updateRowsOnHosts(memoryOutputHandle.getTable(), fragments);
        return Optional.empty();
    }

    @Override
    public synchronized MemoryInsertTableHandle beginInsert(ConnectorSession session, ConnectorTableHandle tableHandle, List<ColumnHandle> columns)
    {
        MemoryTableHandle memoryTableHandle = (MemoryTableHandle) tableHandle;
        return new MemoryInsertTableHandle(memoryTableHandle.getId(), ImmutableSet.copyOf(tableIds.values()));
    }

    @Override
    public synchronized Optional<ConnectorOutputMetadata> finishInsert(ConnectorSession session, ConnectorInsertTableHandle insertHandle, Collection<Slice> fragments, Collection<ComputedStatistics> computedStatistics)
    {
        requireNonNull(insertHandle, "insertHandle is null");
        MemoryInsertTableHandle memoryInsertHandle = (MemoryInsertTableHandle) insertHandle;

        updateRowsOnHosts(memoryInsertHandle.getTable(), fragments);
        return Optional.empty();
    }

    @Override
    public synchronized void createView(ConnectorSession session, SchemaTableName viewName, ConnectorViewDefinition definition, boolean replace)
    {
        checkSchemaExists(viewName.getSchemaName());
        if (tableIds.containsKey(viewName)) {
            throw new PrestoException(ALREADY_EXISTS, "Table already exists: " + viewName);
        }

        if (replace) {
            views.put(viewName, definition);
        }
        else if (views.putIfAbsent(viewName, definition) != null) {
            throw new PrestoException(ALREADY_EXISTS, "View already exists: " + viewName);
        }
    }

    @Override
    public synchronized void renameView(ConnectorSession session, SchemaTableName viewName, SchemaTableName newViewName)
    {
        checkSchemaExists(newViewName.getSchemaName());
        if (tableIds.containsKey(newViewName)) {
            throw new PrestoException(ALREADY_EXISTS, "Table already exists: " + newViewName);
        }

        if (views.containsKey(newViewName)) {
            throw new PrestoException(ALREADY_EXISTS, "View already exists: " + newViewName);
        }

        views.put(newViewName, views.remove(viewName));
    }

    @Override
    public synchronized void dropView(ConnectorSession session, SchemaTableName viewName)
    {
        if (views.remove(viewName) == null) {
            throw new ViewNotFoundException(viewName);
        }
    }

    @Override
    public synchronized List<SchemaTableName> listViews(ConnectorSession session, Optional<String> schemaName)
    {
        return views.keySet().stream()
                .filter(viewName -> schemaName.map(viewName.getSchemaName()::equals).orElse(true))
                .collect(toImmutableList());
    }

    @Override
    public synchronized Map<SchemaTableName, ConnectorViewDefinition> getViews(ConnectorSession session, Optional<String> schemaName)
    {
        SchemaTablePrefix prefix = schemaName.map(SchemaTablePrefix::new).orElseGet(SchemaTablePrefix::new);
        return ImmutableMap.copyOf(Maps.filterKeys(views, prefix::matches));
    }

    @Override
    public synchronized Optional<ConnectorViewDefinition> getView(ConnectorSession session, SchemaTableName viewName)
    {
        return Optional.ofNullable(views.get(viewName));
    }

    private void updateRowsOnHosts(long tableId, Collection<Slice> fragments)
    {
        TableInfo info = tables.get(tableId);
        checkState(
                info != null,
                "Uninitialized tableId [%s.%s]",
                info.getSchemaName(),
                info.getTableName());

        Map<HostAddress, MemoryDataFragment> dataFragments = new HashMap<>(info.getDataFragments());
        for (Slice fragment : fragments) {
            MemoryDataFragment memoryDataFragment = MemoryDataFragment.fromSlice(fragment);
            dataFragments.merge(memoryDataFragment.getHostAddress(), memoryDataFragment, MemoryDataFragment::merge);
        }

        tables.put(tableId, new TableInfo(tableId, info.getSchemaName(), info.getTableName(), info.getColumns(), dataFragments));
    }

    @Override
    public boolean usesLegacyTableLayouts()
    {
        return false;
    }

    @Override
    public ConnectorTableProperties getTableProperties(ConnectorSession session, ConnectorTableHandle table)
    {
        return new ConnectorTableProperties();
    }

    public List<MemoryDataFragment> getDataFragments(long tableId)
    {
        return ImmutableList.copyOf(tables.get(tableId).getDataFragments().values());
    }

    @Override
    public Optional<LimitApplicationResult<ConnectorTableHandle>> applyLimit(ConnectorSession session, ConnectorTableHandle handle, long limit)
    {
        MemoryTableHandle table = (MemoryTableHandle) handle;

        if (table.getLimit().isPresent() && table.getLimit().getAsLong() <= limit) {
            return Optional.empty();
        }

        return Optional.of(new LimitApplicationResult<>(
                new MemoryTableHandle(table.getId(), OptionalLong.of(limit), OptionalDouble.empty()),
                true));
    }

    @Override
    public Optional<ConnectorTableHandle> applySample(ConnectorSession session, ConnectorTableHandle handle, SampleType sampleType, double sampleRatio)
    {
        MemoryTableHandle table = (MemoryTableHandle) handle;

        if ((table.getSampleRatio().isPresent() && table.getSampleRatio().getAsDouble() == sampleRatio) || sampleType != SYSTEM || table.getLimit().isPresent()) {
            return Optional.empty();
        }

        return Optional.of(new MemoryTableHandle(table.getId(), table.getLimit(), OptionalDouble.of(table.getSampleRatio().orElse(1) * sampleRatio)));
    }
}
./presto-memory/src/test/java/io/prestosql/plugin/memory/MemoryQueryRunner.java
./presto-memory/src/test/java/io/prestosql/plugin/memory/TestMemoryWorkerCrash.java
./presto-memory/src/test/java/io/prestosql/plugin/memory/TestMemoryPagesStore.java
./presto-memory/src/test/java/io/prestosql/plugin/memory/TestMemorySmoke.java
./presto-memory/src/test/java/io/prestosql/plugin/memory/TestMemoryMetadata.java
c15d00e720 Refactor memory connector
f535009242 Enable renaming views for Memory connector
6efec400ca Expose view definitions to connectors
482bd1d167 Add getView method to ConnectorMetadata
f0cbe94fa6 Enable sample pushdown for memory connector
b3b016b85c Add session to applyLimit and applyFilter
f27fddb1fe Indicate progress only if limit is applied
ebfe216d47 Add limit pushdown to memory connector
16564fab8a Remove support for table layouts in memory connector
aa802e8b5c Clean up memory connector data structures
bec078025c Remove deprecated methods from ConnectorMetadata
c74b775e10 Repackage as io.prestosql (step 3 of 4)
6c0ff741af Repackage as io.prestosql (step 2 of 4)
53d140c56d Repackage as io.prestosql (step 1 of 4)

~~~

#### 2. bash

~~~
cd /testbed; cat $(find . -name TableJdbcTable.java); grep -n "listTables\|listViews\|getViews\|isView" -A28 $(find . -path '*main*' -name MetadataManager.java) | head -330; grep -n "listTables\|listViews\|getViews\|getTableMetadata" -B12 $(find . -name ConnectorMetadata.java)
~~~

**Result 2**

~~~
exit code 0, 0.3s
/*
 * Licensed under the Apache License, Version 2.0 (the "License");
 * you may not use this file except in compliance with the License.
 * You may obtain a copy of the License at
 *
 *     http://www.apache.org/licenses/LICENSE-2.0
 *
 * Unless required by applicable law or agreed to in writing, software
 * distributed under the License is distributed on an "AS IS" BASIS,
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * See the License for the specific language governing permissions and
 * limitations under the License.
 */
package io.prestosql.connector.system.jdbc;

import io.prestosql.FullConnectorSession;
import io.prestosql.Session;
import io.prestosql.metadata.Metadata;
import io.prestosql.metadata.QualifiedTablePrefix;
import io.prestosql.security.AccessControl;
import io.prestosql.spi.connector.ConnectorSession;
import io.prestosql.spi.connector.ConnectorTableMetadata;
import io.prestosql.spi.connector.ConnectorTransactionHandle;
import io.prestosql.spi.connector.InMemoryRecordSet;
import io.prestosql.spi.connector.InMemoryRecordSet.Builder;
import io.prestosql.spi.connector.RecordCursor;
import io.prestosql.spi.connector.SchemaTableName;
import io.prestosql.spi.predicate.TupleDomain;

import javax.inject.Inject;

import java.util.Optional;
import java.util.Set;

import static io.prestosql.connector.system.jdbc.FilterUtil.emptyOrEquals;
import static io.prestosql.connector.system.jdbc.FilterUtil.filter;
import static io.prestosql.connector.system.jdbc.FilterUtil.stringFilter;
import static io.prestosql.connector.system.jdbc.FilterUtil.tablePrefix;
import static io.prestosql.metadata.MetadataListing.listCatalogs;
import static io.prestosql.metadata.MetadataListing.listTables;
import static io.prestosql.metadata.MetadataListing.listViews;
import static io.prestosql.metadata.MetadataUtil.TableMetadataBuilder.tableMetadataBuilder;
import static io.prestosql.spi.type.VarcharType.createUnboundedVarcharType;
import static java.util.Objects.requireNonNull;

public class TableJdbcTable
        extends JdbcTable
{
    public static final SchemaTableName NAME = new SchemaTableName("jdbc", "tables");

    public static final ConnectorTableMetadata METADATA = tableMetadataBuilder(NAME)
            .column("table_cat", createUnboundedVarcharType())
            .column("table_schem", createUnboundedVarcharType())
            .column("table_name", createUnboundedVarcharType())
            .column("table_type", createUnboundedVarcharType())
            .column("remarks", createUnboundedVarcharType())
            .column("type_cat", createUnboundedVarcharType())
            .column("type_schem", createUnboundedVarcharType())
            .column("type_name", createUnboundedVarcharType())
            .column("self_referencing_col_name", createUnboundedVarcharType())
            .column("ref_generation", createUnboundedVarcharType())
            .build();

    private final Metadata metadata;
    private final AccessControl accessControl;

    @Inject
    public TableJdbcTable(Metadata metadata, AccessControl accessControl)
    {
        this.metadata = requireNonNull(metadata, "metadata is null");
        this.accessControl = requireNonNull(accessControl, "accessControl is null");
    }

    @Override
    public ConnectorTableMetadata getTableMetadata()
    {
        return METADATA;
    }

    @Override
    public RecordCursor cursor(ConnectorTransactionHandle transactionHandle, ConnectorSession connectorSession, TupleDomain<Integer> constraint)
    {
        Session session = ((FullConnectorSession) connectorSession).getSession();
        Optional<String> catalogFilter = stringFilter(constraint, 0);
        Optional<String> schemaFilter = stringFilter(constraint, 1);
        Optional<String> tableFilter = stringFilter(constraint, 2);
        Optional<String> typeFilter = stringFilter(constraint, 3);

        boolean includeTables = emptyOrEquals(typeFilter, "TABLE");
        boolean includeViews = emptyOrEquals(typeFilter, "VIEW");
        Builder table = InMemoryRecordSet.builder(METADATA);

        if (!includeTables && !includeViews) {
            return table.build().cursor();
        }

        for (String catalog : filter(listCatalogs(session, metadata, accessControl).keySet(), catalogFilter)) {
            QualifiedTablePrefix prefix = tablePrefix(catalog, schemaFilter, tableFilter);

            Set<SchemaTableName> views = listViews(session, metadata, accessControl, prefix);
            for (SchemaTableName name : listTables(session, metadata, accessControl, prefix)) {
                boolean isView = views.contains(name);
                if ((includeTables && !isView) || (includeViews && isView)) {
                    table.addRow(tableRow(catalog, name, isView ? "VIEW" : "TABLE"));
                }
            }
        }
        return table.build().cursor();
    }

    private static Object[] tableRow(String catalog, SchemaTableName name, String type)
    {
        return new Object[] {catalog, name.getSchemaName(), name.getTableName(), type,
                null, null, null, null, null, null};
    }
}
524:    public List<QualifiedObjectName> listTables(Session session, QualifiedTablePrefix prefix)
525-    {
526-        requireNonNull(prefix, "prefix is null");
527-
528-        Optional<QualifiedObjectName> objectName = prefix.asQualifiedObjectName();
529-        if (objectName.isPresent()) {
530-            return getTableHandle(session, objectName.get())
531-                    .map(handle -> ImmutableList.of(objectName.get()))
532-                    .orElseGet(ImmutableList::of);
533-        }
534-
535-        Optional<CatalogMetadata> catalog = getOptionalCatalogMetadata(session, prefix.getCatalogName());
536-        Set<QualifiedObjectName> tables = new LinkedHashSet<>();
537-        if (catalog.isPresent()) {
538-            CatalogMetadata catalogMetadata = catalog.get();
539-
540-            for (CatalogName catalogName : catalogMetadata.listConnectorIds()) {
541-                ConnectorMetadata metadata = catalogMetadata.getMetadataFor(catalogName);
542-                ConnectorSession connectorSession = session.toConnectorSession(catalogName);
543:                metadata.listTables(connectorSession, prefix.getSchemaName()).stream()
544-                        .map(convertFromSchemaTableName(prefix.getCatalogName()))
545-                        .filter(prefix::matches)
546-                        .forEach(tables::add);
547-            }
548-        }
549-        return ImmutableList.copyOf(tables);
550-    }
551-
552-    @Override
553-    public Map<QualifiedObjectName, List<ColumnMetadata>> listTableColumns(Session session, QualifiedTablePrefix prefix)
554-    {
555-        requireNonNull(prefix, "prefix is null");
556-
557-        Optional<CatalogMetadata> catalog = getOptionalCatalogMetadata(session, prefix.getCatalogName());
558-        Map<QualifiedObjectName, List<ColumnMetadata>> tableColumns = new HashMap<>();
559-        if (catalog.isPresent()) {
560-            CatalogMetadata catalogMetadata = catalog.get();
561-
562-            SchemaTablePrefix tablePrefix = prefix.asSchemaTablePrefix();
563-            for (CatalogName catalogName : catalogMetadata.listConnectorIds()) {
564-                ConnectorMetadata metadata = catalogMetadata.getMetadataFor(catalogName);
565-
566-                ConnectorSession connectorSession = session.toConnectorSession(catalogName);
567-                for (Entry<SchemaTableName, List<ColumnMetadata>> entry : metadata.listTableColumns(connectorSession, tablePrefix).entrySet()) {
568-                    QualifiedObjectName tableName = new QualifiedObjectName(
569-                            prefix.getCatalogName(),
570-                            entry.getKey().getSchemaName(),
571-                            entry.getKey().getTableName());
--
576:                for (Entry<QualifiedObjectName, ConnectorViewDefinition> entry : getViews(session, prefix).entrySet()) {
577-                    ImmutableList.Builder<ColumnMetadata> columns = ImmutableList.builder();
578-                    for (ViewColumn column : entry.getValue().getColumns()) {
579-                        try {
580-                            columns.add(new ColumnMetadata(column.getName(), getType(column.getType())));
581-                        }
582-                        catch (TypeNotFoundException e) {
583-                            throw new PrestoException(INVALID_VIEW, format("Unknown type '%s' for column '%s' in view: %s", column.getType(), column.getName(), entry.getKey()));
584-                        }
585-                    }
586-                    tableColumns.put(entry.getKey(), columns.build());
587-                }
588-            }
589-        }
590-        return ImmutableMap.copyOf(tableColumns);
591-    }
592-
593-    @Override
594-    public void createSchema(Session session, CatalogSchemaName schema, Map<String, Object> properties)
595-    {
596-        CatalogMetadata catalogMetadata = getCatalogMetadataForWrite(session, schema.getCatalogName());
597-        CatalogName catalogName = catalogMetadata.getCatalogName();
598-        ConnectorMetadata metadata = catalogMetadata.getMetadata();
599-        metadata.createSchema(session.toConnectorSession(catalogName), schema.getSchemaName(), properties);
600-    }
601-
602-    @Override
603-    public void dropSchema(Session session, CatalogSchemaName schema)
604-    {
--
896:    public List<QualifiedObjectName> listViews(Session session, QualifiedTablePrefix prefix)
897-    {
898-        requireNonNull(prefix, "prefix is null");
899-
900-        Optional<QualifiedObjectName> objectName = prefix.asQualifiedObjectName();
901-        if (objectName.isPresent()) {
902-            return getView(session, objectName.get())
903-                    .map(handle -> ImmutableList.of(objectName.get()))
904-                    .orElseGet(ImmutableList::of);
905-        }
906-
907-        Optional<CatalogMetadata> catalog = getOptionalCatalogMetadata(session, prefix.getCatalogName());
908-
909-        Set<QualifiedObjectName> views = new LinkedHashSet<>();
910-        if (catalog.isPresent()) {
911-            CatalogMetadata catalogMetadata = catalog.get();
912-
913-            for (CatalogName catalogName : catalogMetadata.listConnectorIds()) {
914-                ConnectorMetadata metadata = catalogMetadata.getMetadataFor(catalogName);
915-                ConnectorSession connectorSession = session.toConnectorSession(catalogName);
916:                metadata.listViews(connectorSession, prefix.getSchemaName()).stream()
917-                        .map(convertFromSchemaTableName(prefix.getCatalogName()))
918-                        .filter(prefix::matches)
919-                        .forEach(views::add);
920-            }
921-        }
922-        return ImmutableList.copyOf(views);
923-    }
924-
925-    @Override
926:    public Map<QualifiedObjectName, ConnectorViewDefinition> getViews(Session session, QualifiedTablePrefix prefix)
927-    {
928-        requireNonNull(prefix, "prefix is null");
929-
930-        Optional<CatalogMetadata> catalog = getOptionalCatalogMetadata(session, prefix.getCatalogName());
931-
932-        Map<QualifiedObjectName, ConnectorViewDefinition> views = new LinkedHashMap<>();
933-        if (catalog.isPresent()) {
934-            CatalogMetadata catalogMetadata = catalog.get();
935-
936-            SchemaTablePrefix tablePrefix = prefix.asSchemaTablePrefix();
937-            for (CatalogName catalogName : catalogMetadata.listConnectorIds()) {
938-                ConnectorMetadata metadata = catalogMetadata.getMetadataFor(catalogName);
939-                ConnectorSession connectorSession = session.toConnectorSession(catalogName);
940-
941-                Map<SchemaTableName, ConnectorViewDefinition> viewMap;
942-                if (tablePrefix.getTable().isPresent()) {
943-                    viewMap = metadata.getView(connectorSession, tablePrefix.toSchemaTableName())
944-                            .map(view -> ImmutableMap.of(tablePrefix.toSchemaTableName(), view))
945-                            .orElse(ImmutableMap.of());
946-                }
947-                else {
948:                    viewMap = metadata.getViews(connectorSession, tablePrefix.getSchema());
949-                }
950-
951-                for (Entry<SchemaTableName, ConnectorViewDefinition> entry : viewMap.entrySet()) {
952-                    QualifiedObjectName viewName = new QualifiedObjectName(
953-                            prefix.getCatalogName(),
954-                            entry.getKey().getSchemaName(),
955-                            entry.getKey().getTableName());
956-                    views.put(viewName, entry.getValue());
957-                }
958-            }
959-        }
960-        return ImmutableMap.copyOf(views);
961-    }
962-
963-    @Override
964-    public Optional<ConnectorViewDefinition> getView(Session session, QualifiedObjectName viewName)
965-    {
966-        Optional<CatalogMetadata> catalog = getOptionalCatalogMetadata(session, viewName.getCatalogName());
967-        if (catalog.isPresent()) {
968-            CatalogMetadata catalogMetadata = catalog.get();
969-            CatalogName catalogName = catalogMetadata.getConnectorId(session, viewName);
970-            ConnectorMetadata metadata = catalogMetadata.getMetadataFor(catalogName);
971-
972-            ConnectorSession connectorSession = session.toConnectorSession(catalogName);
973-            return metadata.getView(connectorSession, viewName.asSchemaTableName());
974-        }
975-        return Optional.empty();
976-    }
155-    {
156-        if (left.equals(right)) {
157-            return Optional.of(left);
158-        }
159-        return Optional.empty();
160-    }
161-
162-    /**
163-     * Return the metadata for the specified table handle.
164-     *
165-     * @throws RuntimeException if table handle is no longer valid
166-     */
167:    default ConnectorTableMetadata getTableMetadata(ConnectorSession session, ConnectorTableHandle table)
168-    {
169:        throw new PrestoException(GENERIC_INTERNAL_ERROR, "ConnectorMetadata getTableHandle() is implemented without getTableMetadata()");
--
179-    {
180-        return Optional.empty();
181-    }
182-
183-    default Optional<Object> getInfo(ConnectorTableHandle table)
184-    {
185-        return Optional.empty();
186-    }
187-
188-    /**
189-     * List table and view names, possibly filtered by schema. An empty list is returned if none match.
190-     */
191:    default List<SchemaTableName> listTables(ConnectorSession session, Optional<String> schemaName)
--
485-    {
486-        throw new PrestoException(NOT_SUPPORTED, "This connector does not support renaming views");
487-    }
488-
489-    /**
490-     * Drop the specified view.
491-     */
492-    default void dropView(ConnectorSession session, SchemaTableName viewName)
493-    {
494-        throw new PrestoException(NOT_SUPPORTED, "This connector does not support dropping views");
495-    }
496-
497:    default List<SchemaTableName> listViews(ConnectorSession session, Optional<String> schemaName)
498-    {
499-        return emptyList();
500-    }
501-
502-    /**
503-     * Gets the definitions of views, possibly filtered by schema.
504-     * This optional method may be implemented by connectors that can support fetching
505-     * view data in bulk. It is used to implement {@code information_schema.views}.
506-     */
507:    default Map<SchemaTableName, ConnectorViewDefinition> getViews(ConnectorSession session, Optional<String> schemaName)
508-    {
509-        Map<SchemaTableName, ConnectorViewDefinition> views = new HashMap<>();
510:        for (SchemaTableName name : listViews(session, schemaName)) {

~~~

#### 3. bash

~~~
cd /testbed; cat $(find . -name TestMemoryMetadata.java); grep -rln "listViews(" --include=*.java . ; grep -rn "system.jdbc.tables\|testView\b\|testViewMetadata\|testShowTables" --include=*.java . | head -40
~~~

**Result 3**

~~~
exit code 0, 1.1s
/*
 * Licensed under the Apache License, Version 2.0 (the "License");
 * you may not use this file except in compliance with the License.
 * You may obtain a copy of the License at
 *
 *     http://www.apache.org/licenses/LICENSE-2.0
 *
 * Unless required by applicable law or agreed to in writing, software
 * distributed under the License is distributed on an "AS IS" BASIS,
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * See the License for the specific language governing permissions and
 * limitations under the License.
 */
package io.prestosql.plugin.memory;

import com.google.common.collect.ImmutableList;
import com.google.common.collect.ImmutableMap;
import com.google.common.collect.ImmutableSet;
import io.prestosql.spi.PrestoException;
import io.prestosql.spi.connector.ConnectorOutputTableHandle;
import io.prestosql.spi.connector.ConnectorTableHandle;
import io.prestosql.spi.connector.ConnectorTableMetadata;
import io.prestosql.spi.connector.ConnectorViewDefinition;
import io.prestosql.spi.connector.ConnectorViewDefinition.ViewColumn;
import io.prestosql.spi.connector.SchemaNotFoundException;
import io.prestosql.spi.connector.SchemaTableName;
import io.prestosql.testing.TestingNodeManager;
import org.testng.annotations.BeforeMethod;
import org.testng.annotations.Test;

import java.util.List;
import java.util.Map;
import java.util.Optional;

import static io.prestosql.spi.StandardErrorCode.ALREADY_EXISTS;
import static io.prestosql.spi.StandardErrorCode.NOT_FOUND;
import static io.prestosql.spi.type.BigintType.BIGINT;
import static io.prestosql.testing.QueryAssertions.assertEqualsIgnoreOrder;
import static io.prestosql.testing.TestingConnectorSession.SESSION;
import static org.assertj.core.api.Assertions.assertThat;
import static org.testng.Assert.assertEquals;
import static org.testng.Assert.assertNotEquals;
import static org.testng.Assert.assertNull;
import static org.testng.Assert.assertTrue;
import static org.testng.Assert.expectThrows;
import static org.testng.Assert.fail;

@Test(singleThreaded = true)
public class TestMemoryMetadata
{
    private MemoryMetadata metadata;

    @BeforeMethod
    public void setUp()
    {
        metadata = new MemoryMetadata(new TestingNodeManager());
    }

    @Test
    public void tableIsCreatedAfterCommits()
    {
        assertNoTables();

        SchemaTableName schemaTableName = new SchemaTableName("default", "temp_table");

        ConnectorOutputTableHandle table = metadata.beginCreateTable(
                SESSION,
                new ConnectorTableMetadata(schemaTableName, ImmutableList.of(), ImmutableMap.of()),
                Optional.empty());

        metadata.finishCreateTable(SESSION, table, ImmutableList.of(), ImmutableList.of());

        List<SchemaTableName> tables = metadata.listTables(SESSION, Optional.empty());
        assertEquals(tables.size(), 1, "Expected only one table");
        assertEquals(tables.get(0).getTableName(), "temp_table", "Expected table with name 'temp_table'");
    }

    @Test
    public void tableAlreadyExists()
    {
        assertNoTables();

        SchemaTableName test1Table = new SchemaTableName("default", "test1");
        SchemaTableName test2Table = new SchemaTableName("default", "test2");
        metadata.createTable(SESSION, new ConnectorTableMetadata(test1Table, ImmutableList.of()), false);

        try {
            metadata.createTable(SESSION, new ConnectorTableMetadata(test1Table, ImmutableList.of()), false);
            fail("Should fail because table already exists");
        }
        catch (PrestoException ex) {
            assertEquals(ex.getErrorCode(), ALREADY_EXISTS.toErrorCode());
            assertEquals(ex.getMessage(), "Table [default.test1] already exists");
        }

        ConnectorTableHandle test1TableHandle = metadata.getTableHandle(SESSION, test1Table);
        metadata.createTable(SESSION, new ConnectorTableMetadata(test2Table, ImmutableList.of()), false);

        try {
            metadata.renameTable(SESSION, test1TableHandle, test2Table);
            fail("Should fail because table already exists");
        }
        catch (PrestoException ex) {
            assertEquals(ex.getErrorCode(), ALREADY_EXISTS.toErrorCode());
            assertEquals(ex.getMessage(), "Table [default.test2] already exists");
        }
    }

    @Test
    public void testActiveTableIds()
    {
        assertNoTables();

        SchemaTableName firstTableName = new SchemaTableName("default", "first_table");
        metadata.createTable(SESSION, new ConnectorTableMetadata(firstTableName, ImmutableList.of(), ImmutableMap.of()), false);

        MemoryTableHandle firstTableHandle = (MemoryTableHandle) metadata.getTableHandle(SESSION, firstTableName);
        long firstTableId = firstTableHandle.getId();

        assertTrue(metadata.beginInsert(SESSION, firstTableHandle, ImmutableList.of()).getActiveTableIds().contains(firstTableId));

        SchemaTableName secondTableName = new SchemaTableName("default", "second_table");
        metadata.createTable(SESSION, new ConnectorTableMetadata(secondTableName, ImmutableList.of(), ImmutableMap.of()), false);

        MemoryTableHandle secondTableHandle = (MemoryTableHandle) metadata.getTableHandle(SESSION, secondTableName);
        long secondTableId = secondTableHandle.getId();

        assertNotEquals(firstTableId, secondTableId);
        assertTrue(metadata.beginInsert(SESSION, secondTableHandle, ImmutableList.of()).getActiveTableIds().contains(firstTableId));
        assertTrue(metadata.beginInsert(SESSION, secondTableHandle, ImmutableList.of()).getActiveTableIds().contains(secondTableId));
    }

    @Test
    public void testReadTableBeforeCreationCompleted()
    {
        assertNoTables();

        SchemaTableName tableName = new SchemaTableName("default", "temp_table");

        ConnectorOutputTableHandle table = metadata.beginCreateTable(
                SESSION,
                new ConnectorTableMetadata(t
...[2528 characters omitted]...
ws()
    {
        SchemaTableName test1 = new SchemaTableName("test", "test_view1");
        SchemaTableName test2 = new SchemaTableName("test", "test_view2");
        SchemaTableName test3 = new SchemaTableName("test", "test_view3");

        // create schema
        metadata.createSchema(SESSION, "test", ImmutableMap.of());

        // create views
        metadata.createView(SESSION, test1, testingViewDefinition("test1"), false);
        metadata.createView(SESSION, test2, testingViewDefinition("test2"), false);

        // verify listing
        List<SchemaTableName> list = metadata.listViews(SESSION, Optional.of("test"));
        assertEqualsIgnoreOrder(list, ImmutableList.of(test1, test2));

        // verify getting data
        Map<SchemaTableName, ConnectorViewDefinition> views = metadata.getViews(SESSION, Optional.of("test"));
        assertEquals(views.keySet(), ImmutableSet.of(test1, test2));
        assertEquals(views.get(test1).getOriginalSql(), "test1");
        assertEquals(views.get(test2).getOriginalSql(), "test2");

        // all schemas
        assertThat(metadata.getViews(SESSION, Optional.empty()))
                .containsOnlyKeys(test1, test2);

        // exact match on one schema and table
        assertThat(metadata.getView(SESSION, new SchemaTableName("test", "test_view1")))
                .map(ConnectorViewDefinition::getOriginalSql)
                .contains("test1");

        // non-existent table
        assertThat(metadata.getView(SESSION, new SchemaTableName("test", "nonexistenttable")))
                .isEmpty();

        // non-existent schema
        assertThat(metadata.getViews(SESSION, Optional.of("nonexistentschema")))
                .isEmpty();

        // drop first view
        metadata.dropView(SESSION, test1);

        assertThat(metadata.getViews(SESSION, Optional.of("test")))
                .containsOnlyKeys(test2);

        // rename second view
        metadata.renameView(SESSION, test2, test3);

        assertThat(metadata.getViews(SESSION, Optional.of("test")))
                .containsOnlyKeys(test3);

        // drop second view
        metadata.dropView(SESSION, test3);

        assertThat(metadata.getViews(SESSION, Optional.of("test")))
                .isEmpty();

        // verify listing everything
        assertThat(metadata.getViews(SESSION, Optional.empty()))
                .isEmpty();
    }

    @Test
    public void testCreateTableAndViewInNotExistSchema()
    {
        assertEquals(metadata.listSchemaNames(SESSION), ImmutableList.of("default"));

        SchemaTableName table1 = new SchemaTableName("test1", "test_schema_table1");
        try {
            metadata.beginCreateTable(SESSION, new ConnectorTableMetadata(table1, ImmutableList.of(), ImmutableMap.of()), Optional.empty());
            fail("Should fail because schema does not exist");
        }
        catch (PrestoException ex) {
            assertEquals(ex.getErrorCode(), NOT_FOUND.toErrorCode());
            assertEquals(ex.getMessage(), "Schema test1 not found");
        }
        assertNull(metadata.getTableHandle(SESSION, table1));

        SchemaTableName view2 = new SchemaTableName("test2", "test_schema_view2");
        try {
            metadata.createView(SESSION, view2, testingViewDefinition("aaa"), false);
            fail("Should fail because schema does not exist");
        }
        catch (PrestoException ex) {
            assertEquals(ex.getErrorCode(), NOT_FOUND.toErrorCode());
            assertEquals(ex.getMessage(), "Schema test2 not found");
        }
        assertNull(metadata.getTableHandle(SESSION, view2));

        SchemaTableName view3 = new SchemaTableName("test3", "test_schema_view3");
        try {
            metadata.createView(SESSION, view3, testingViewDefinition("bbb"), true);
            fail("Should fail because schema does not exist");
        }
        catch (PrestoException ex) {
            assertEquals(ex.getErrorCode(), NOT_FOUND.toErrorCode());
            assertEquals(ex.getMessage(), "Schema test3 not found");
        }
        assertNull(metadata.getTableHandle(SESSION, view3));

        assertEquals(metadata.listSchemaNames(SESSION), ImmutableList.of("default"));
    }

    @Test
    public void testRenameTable()
    {
        SchemaTableName tableName = new SchemaTableName("test_schema", "test_table_to_be_renamed");
        metadata.createSchema(SESSION, "test_schema", ImmutableMap.of());
        ConnectorOutputTableHandle table = metadata.beginCreateTable(
                SESSION,
                new ConnectorTableMetadata(tableName, ImmutableList.of(), ImmutableMap.of()),
                Optional.empty());
        metadata.finishCreateTable(SESSION, table, ImmutableList.of(), ImmutableList.of());

        // rename table to schema which does not exist
        SchemaTableName invalidSchemaTableName = new SchemaTableName("test_schema_not_exist", "test_table_renamed");
        ConnectorTableHandle tableHandle = metadata.getTableHandle(SESSION, tableName);
        Throwable throwable = expectThrows(SchemaNotFoundException.class, () -> metadata.renameTable(SESSION, tableHandle, invalidSchemaTableName));
        assertEquals(throwable.getMessage(), "Schema test_schema_not_exist not found");

        // rename table to same schema
        SchemaTableName sameSchemaTableName = new SchemaTableName("test_schema", "test_renamed");
        metadata.renameTable(SESSION, metadata.getTableHandle(SESSION, tableName), sameSchemaTableName);
        assertEquals(metadata.listTables(SESSION, Optional.of("test_schema")), ImmutableList.of(sameSchemaTableName));

        // rename table to different schema
        metadata.createSchema(SESSION, "test_different_schema", ImmutableMap.of());
        SchemaTableName differentSchemaTableName = new SchemaTableName("test_different_schema", "test_renamed");
        metadata.renameTable(SESSION, metadata.getTableHandle(SESSION, sameSchemaTableName), differentSchemaTableName);
        assertEquals(metadata.listTables(SESSION, Optional.of("test_schema")), ImmutableList.of());
        assertEquals(metadata.listTables(SESSION, Optional.of("test_different_schema")), ImmutableList.of(differentSchemaTableName));
    }

    private void assertNoTables()
    {
        assertEquals(metadata.listTables(SESSION, Optional.empty()), ImmutableList.of(), "No table was expected");
    }

    private static ConnectorViewDefinition testingViewDefinition(String sql)
    {
        return new ConnectorViewDefinition(
                sql,
                Optional.empty(),
                Optional.empty(),
                ImmutableList.of(new ViewColumn("test", BIGINT.getTypeId())),
                Optional.empty(),
                Optional.empty(),
                true);
    }
}
./presto-main/src/main/java/io/prestosql/connector/system/jdbc/TableJdbcTable.java
./presto-main/src/main/java/io/prestosql/connector/informationschema/InformationSchemaPageSource.java
./presto-main/src/main/java/io/prestosql/connector/informationschema/InformationSchemaMetadata.java
./presto-main/src/main/java/io/prestosql/metadata/MetadataListing.java
./presto-main/src/main/java/io/prestosql/metadata/MetadataManager.java
./presto-main/src/main/java/io/prestosql/metadata/Metadata.java
./presto-main/src/main/java/io/prestosql/testing/TestingMetadata.java
./presto-main/src/test/java/io/prestosql/metadata/AbstractMockMetadata.java
./presto-spi/src/main/java/io/prestosql/spi/connector/ConnectorMetadata.java
./presto-plugin-toolkit/src/main/java/io/prestosql/plugin/base/classloader/ClassLoaderSafeConnectorMetadata.java
./presto-bigquery/src/main/java/io/prestosql/plugin/bigquery/BigQueryMetadata.java
./presto-accumulo/src/main/java/io/prestosql/plugin/accumulo/AccumuloMetadata.java
./presto-raptor-legacy/src/main/java/io/prestosql/plugin/raptor/legacy/RaptorMetadata.java
./presto-raptor-legacy/src/main/java/io/prestosql/plugin/raptor/legacy/metadata/MetadataDao.java
./presto-raptor-legacy/src/test/java/io/prestosql/plugin/raptor/legacy/metadata/TestRaptorMetadata.java
./presto-hive/src/main/java/io/prestosql/plugin/hive/HiveMetadata.java
./presto-hive/src/test/java/io/prestosql/plugin/hive/AbstractTestHive.java
./presto-memory/src/main/java/io/prestosql/plugin/memory/MemoryMetadata.java
./presto-memory/src/test/java/io/prestosql/plugin/memory/TestMemoryMetadata.java
./presto-iceberg/src/main/java/io/prestosql/plugin/iceberg/IcebergMetadata.java
./presto-parser/src/test/java/io/prestosql/sql/parser/TestSqlParser.java:783:    public void testShowTables()
./presto-tpcds/src/test/java/io/prestosql/plugin/tpcds/TestTpcds.java:80:    public void testShowTables()
./presto-tests/src/test/java/io/prestosql/tests/TestTpchDistributedQueries.java:143:    public void testShowTables()
./presto-sqlserver/src/test/java/io/prestosql/plugin/sqlserver/TestSqlServerIntegrationSmokeTest.java:68:    public void testView()
./presto-testing/src/main/java/io/prestosql/testing/AbstractTestIntegrationSmokeTest.java:113:    public void testShowTables()
./presto-testing/src/main/java/io/prestosql/testing/AbstractTestQueries.java:2514:    public void testShowTables()
./presto-testing/src/main/java/io/prestosql/testing/AbstractTestQueries.java:2525:    public void testShowTablesFrom()
./presto-testing/src/main/java/io/prestosql/testing/AbstractTestQueries.java:2545:    public void testShowTablesLike()
./presto-testing/src/main/java/io/prestosql/testing/AbstractTestQueries.java:2553:    public void testShowTablesLikeWithEscape()
./presto-testing/src/main/java/io/prestosql/testing/AbstractTestDistributedQueries.java:709:    public void testView()
./presto-testing/src/main/java/io/prestosql/testing/AbstractTestDistributedQueries.java:792:    public void testViewMetadata()
./presto-jmx/src/test/java/io/prestosql/plugin/jmx/TestJmxQueries.java:61:    public void testShowTables()
./presto-jdbc/src/main/java/io/prestosql/jdbc/PrestoDatabaseMetaData.java:917:                "FROM system.jdbc.tables");

~~~

#### 4. bash

~~~
cd /testbed; for f in presto-raptor-legacy/src/main/java/io/prestosql/plugin/raptor/legacy/RaptorMetadata.java presto-accumulo/src/main/java/io/prestosql/plugin/accumulo/AccumuloMetadata.java presto-bigquery/src/main/java/io/prestosql/plugin/bigquery/BigQueryMetadata.java presto-iceberg/src/main/java/io/prestosql/plugin/iceberg/IcebergMetadata.java presto-hive/src/main/java/io/prestosql/plugin/hive/HiveMetadata.java; do echo "=== $f"; grep -n "> listTables(\|> listViews(\|> listTableColumns(\|> getViews(" -A24 $f; done; sed -n 180,205p presto-spi/src/main/java/io/prestosql/spi/connector/ConnectorMetadata.java; sed -n 145,200p presto-memory/src/main/java/io/prestosql/plugin/memory/MemoryMetadata.java
~~~

**Result 4**

~~~
exit code 0, 0.2s
=== presto-raptor-legacy/src/main/java/io/prestosql/plugin/raptor/legacy/RaptorMetadata.java
251:    public List<SchemaTableName> listTables(ConnectorSession session, Optional<String> schemaName)
252-    {
253-        return dao.listTables(schemaName.orElse(null));
254-    }
255-
256-    @Override
257-    public Map<String, ColumnHandle> getColumnHandles(ConnectorSession session, ConnectorTableHandle tableHandle)
258-    {
259-        RaptorTableHandle raptorTableHandle = (RaptorTableHandle) tableHandle;
260-        ImmutableMap.Builder<String, ColumnHandle> builder = ImmutableMap.builder();
261-        for (TableColumn tableColumn : dao.listTableColumns(raptorTableHandle.getTableId())) {
262-            builder.put(tableColumn.getColumnName(), getRaptorColumnHandle(tableColumn));
263-        }
264-
265-        RaptorColumnHandle uuidColumn = shardUuidColumnHandle();
266-        builder.put(uuidColumn.getColumnName(), uuidColumn);
267-
268-        if (raptorTableHandle.isBucketed()) {
269-            RaptorColumnHandle bucketNumberColumn = bucketNumberColumnHandle();
270-            builder.put(bucketNumberColumn.getColumnName(), bucketNumberColumn);
271-        }
272-
273-        return builder.build();
274-    }
275-
--
289:    public Map<SchemaTableName, List<ColumnMetadata>> listTableColumns(ConnectorSession session, SchemaTablePrefix prefix)
290-    {
291-        requireNonNull(prefix, "prefix is null");
292-
293-        ImmutableListMultimap.Builder<SchemaTableName, ColumnMetadata> columns = ImmutableListMultimap.builder();
294-        for (TableColumn tableColumn : dao.listTableColumns(prefix.getSchema().orElse(null), prefix.getTable().orElse(null))) {
295-            ColumnMetadata columnMetadata = new ColumnMetadata(tableColumn.getColumnName(), tableColumn.getDataType());
296-            columns.put(tableColumn.getTable(), columnMetadata);
297-        }
298-        return Multimaps.asMap(columns.build());
299-    }
300-
301-    @Override
302-    public boolean usesLegacyTableLayouts()
303-    {
304-        return false;
305-    }
306-
307-    @Override
308-    public Optional<ConstraintApplicationResult<ConnectorTableHandle>> applyFilter(ConnectorSession session, ConnectorTableHandle handle, Constraint constraint)
309-    {
310-        RaptorTableHandle table = (RaptorTableHandle) handle;
311-        TupleDomain<RaptorColumnHandle> newDomain = constraint.getSummary().transform(RaptorColumnHandle.class::cast);
312-
313-        if (newDomain.equals(table.getConstraint())) {
--
885:    public List<SchemaTableName> listViews(ConnectorSession session, Optional<String> schemaName)
886-    {
887-        return dao.listViews(schemaName.orElse(null));
888-    }
889-
890-    @Override
891:    public Map<SchemaTableName, ConnectorViewDefinition> getViews(ConnectorSession session, Optional<String> schemaName)
892-    {
893-        ImmutableMap.Builder<SchemaTableName, ConnectorViewDefinition> map = ImmutableMap.builder();
894-        for (ViewResult view : dao.getViews(schemaName.orElse(null), null)) {
895-            map.put(view.getName(), VIEW_CODEC.fromJson(view.getData()));
896-        }
897-        return map.build();
898-    }
899-
900-    @Override
901-    public Optional<ConnectorViewDefinition> getView(ConnectorSession session, SchemaTableName viewName)
902-    {
903-        return dao.getViews(viewName.getSchemaName(), viewName.getTableName()).stream()
904-                .map(view -> VIEW_CODEC.fromJson(view.getData()))
905-                .collect(toOptional());
906-    }
907-
908-    private boolean viewExists(ConnectorSession session, SchemaTableName viewName)
909-    {
910-        return getView(session, viewName).isPresent();
911-    }
912-
913-    private RaptorColumnHandle getRaptorColumnHandle(TableColumn tableColumn)
914-    {
915-        return new RaptorColumnHandle(tableColumn.getColumnName(), tableColumn.getColumnId(), tableColumn.getDataType());
=== presto-accumulo/src/main/java/io/prestosql/plugin/accumulo/AccumuloMetadata.java
169:    public List<SchemaTableName> listViews(ConnectorSession session, Optional<String> schemaName)
170-    {
171-        return listViews(schemaName);
172-    }
173-
174-    /**
175-     * Gets all views in the given schema, or all schemas if null.
176-     *
177-     * @param filterSchema Schema to filter the views, or absent to list all schemas
178-     * @return List of views
179-     */
180:    private List<SchemaTableName> listViews(Optional<String> filterSchema)
181-    {
182-        ImmutableList.Builder<SchemaTableName> builder = ImmutableList.builder();
183-        if (filterSchema.isPresent()) {
184-            for (String view : client.getViewNames(filterSchema.get())) {
185-                builder.add(new SchemaTableName(filterSchema.get(), view));
186-            }
187-        }
188-        else {
189-            for (String schemaName : client.getSchemaNames()) {
190-                for (String view : client.getViewNames(schemaName)) {
191-                    builder.add(new SchemaTableName(schemaName, view));
192-                }
193-            }
194-        }
195-
196-        return builder.build();
197-    }
198-
199-    @Override
200-    public ConnectorInsertTableHandle beginInsert(ConnectorSession session, ConnectorTableHandle tableHandle)
201-    {
202-        checkNoRollback();
203-        AccumuloTableHandle handle = (AccumuloTableHandle) tableHandle;
204-        setRollback(() -> rollbackInsert(handle));
--
307:    public List<SchemaTableName> listTables(ConnectorSession session, Optional<String> filterSchema)
308-    {
309-        Set<String> schemaNames = filterSchema.<Set<String>>map(ImmutableSet::of)
310-                .orElseGet(client::getSchemaNames);
311-
312-        ImmutableList.Builder<SchemaTableName> builder = ImmutableList.builder();
313-        for (String schemaName : schemaNames) {
314-            for (String tableName : client.getTableNames(schemaName)) {
315-                builder.add(new Sc
...[6292 characters omitted]...
able.getSchemaTableName());
217-        return getColumns(icebergTable.schema(), typeManager).stream()
218-                .collect(toImmutableMap(IcebergColumnHandle::getName, identity()));
219-    }
220-
221-    @Override
222-    public ColumnMetadata getColumnMetadata(ConnectorSession session, ConnectorTableHandle tableHandle, ColumnHandle columnHandle)
223-    {
224-        IcebergColumnHandle column = (IcebergColumnHandle) columnHandle;
--
233:    public Map<SchemaTableName, List<ColumnMetadata>> listTableColumns(ConnectorSession session, SchemaTablePrefix prefix)
234-    {
235-        List<SchemaTableName> tables = prefix.getTable()
236-                .map(ignored -> singletonList(prefix.toSchemaTableName()))
237:                .orElseGet(() -> listTables(session, prefix.getSchema()));
238-
239-        ImmutableMap.Builder<SchemaTableName, List<ColumnMetadata>> columns = ImmutableMap.builder();
240-        for (SchemaTableName table : tables) {
241-            try {
242-                columns.put(table, getTableMetadata(session, table).getColumns());
243-            }
244-            catch (TableNotFoundException e) {
245-                // table disappeared during listing operation
246-            }
247-            catch (UnknownTableTypeException e) {
248-                // ignore table of unknown type
249-            }
250-        }
251-        return columns.build();
252-    }
253-
254-    @Override
255-    public void createSchema(ConnectorSession session, String schemaName, Map<String, Object> properties)
256-    {
257-        Optional<String> location = getLocation(properties).map(uri -> {
258-            try {
259-                hdfsEnvironment.getFileSystem(new HdfsContext(session, schemaName), new Path(uri));
260-            }
261-            catch (IOException | IllegalArgumentException e) {
=== presto-hive/src/main/java/io/prestosql/plugin/hive/HiveMetadata.java
641:    public List<SchemaTableName> listTables(ConnectorSession session, Optional<String> optionalSchemaName)
642-    {
643-        ImmutableList.Builder<SchemaTableName> tableNames = ImmutableList.builder();
644-        for (String schemaName : listSchemas(session, optionalSchemaName)) {
645-            for (String tableName : metastore.getAllTables(schemaName)) {
646-                tableNames.add(new SchemaTableName(schemaName, tableName));
647-            }
648-        }
649-        return tableNames.build();
650-    }
651-
652-    private List<String> listSchemas(ConnectorSession session, Optional<String> schemaName)
653-    {
654-        if (schemaName.isPresent()) {
655-            if (!filterSchema(schemaName.get())) {
656-                return ImmutableList.of();
657-            }
658-            return ImmutableList.of(schemaName.get());
659-        }
660-        return listSchemaNames(session);
661-    }
662-
663-    @Override
664-    public Map<String, ColumnHandle> getColumnHandles(ConnectorSession session, ConnectorTableHandle tableHandle)
665-    {
--
675:    public Map<SchemaTableName, List<ColumnMetadata>> listTableColumns(ConnectorSession session, SchemaTablePrefix prefix)
676-    {
677-        requireNonNull(prefix, "prefix is null");
678-        ImmutableMap.Builder<SchemaTableName, List<ColumnMetadata>> columns = ImmutableMap.builder();
679-        for (SchemaTableName tableName : listTables(session, prefix)) {
680-            try {
681-                columns.put(tableName, getTableMetadata(session, tableName).getColumns());
682-            }
683-            catch (HiveViewNotSupportedException e) {
684-                // view is not supported
685-            }
686-            catch (TableNotFoundException e) {
687-                // table disappeared during listing operation
688-            }
689-        }
690-        return columns.build();
691-    }
692-
693-    @Override
694-    public TableStatistics getTableStatistics(ConnectorSession session, ConnectorTableHandle tableHandle, Constraint constraint)
695-    {
696-        if (!isStatisticsEnabled(session)) {
697-            return TableStatistics.empty();
698-        }
699-        Map<String, ColumnHandle> columns = getColumnHandles(session, tableHandle)
--
710:    private List<SchemaTableName> listTables(ConnectorSession session, SchemaTablePrefix prefix)
711-    {
712-        if (!prefix.getTable().isPresent()) {
713-            return listTables(session, prefix.getSchema());
714-        }
715-        SchemaTableName tableName = prefix.toSchemaTableName();
716-        if (!filterSchema(tableName.getSchemaName())) {
717-            return ImmutableList.of();
718-        }
719-        try {
720-            if (!metastore.getTable(new HiveIdentity(session), tableName.getSchemaName(), tableName.getTableName()).isPresent()) {
721-                return ImmutableList.of();
722-            }
723-        }
724-        catch (HiveViewNotSupportedException e) {
725-            // exists, would be returned by listTables from schema
726-        }
727-        return ImmutableList.of(tableName);
728-    }
729-
730-    /**
731-     * NOTE: This method does not return column comment
732-     */
733-    @Override
734-    public ColumnMetadata getColumnMetadata(ConnectorSession session, ConnectorTableHandle tableHandle, ColumnHandle columnHandle)
--
1725:    public List<SchemaTableName> listViews(ConnectorSession session, Optional<String> optionalSchemaName)
1726-    {
1727-        ImmutableList.Builder<SchemaTableName> tableNames = ImmutableList.builder();
1728-        for (String schemaName : listSchemas(session, optionalSchemaName)) {
1729-            for (String tableName : metastore.getAllViews(schemaName)) {
1730-                tableNames.add(new SchemaTableName(schemaName, tableName));
1731-            }
1732-        }
1733-        return tableNames.build();
1734-    }
1735-
1736-    @Override
1737-    public Optional<ConnectorViewDefinition> getView(ConnectorSession session, SchemaTableName viewName)
1738-    {
1739-        if (!filterSchema(viewName.getSchemaName())) {
1740-            return Optional.empty();
1741-        }
1742-        return metastore.getTable(new HiveIdentity(session), viewName.getSchemaName(), viewName.getTableName())
1743-                .flatMap(view -> {
1744-                    if (isPrestoView(view)) {
1745-                        ConnectorViewDefinition definition = decodeViewData(view.getViewOriginalText()
1746-                                .orElseThrow(() -> new PrestoException(HIVE_INVALID_METADATA, "No view original text: " + viewName)));
1747-                        // use owner from table metadata if it exists
1748-                        if (view.getOwner() != null && !definition.isRunAsInvoker()) {
1749-                            definition = new ConnectorViewDefinition(
        return Optional.empty();
    }

    default Optional<Object> getInfo(ConnectorTableHandle table)
    {
        return Optional.empty();
    }

    /**
     * List table and view names, possibly filtered by schema. An empty list is returned if none match.
     */
    default List<SchemaTableName> listTables(ConnectorSession session, Optional<String> schemaName)
    {
        return emptyList();
    }

    /**
     * Gets all of the columns on the specified table, or an empty map if the columns cannot be enumerated.
     *
     * @throws RuntimeException if table handle is no longer valid
     */
    default Map<String, ColumnHandle> getColumnHandles(ConnectorSession session, ConnectorTableHandle tableHandle)
    {
        throw new PrestoException(GENERIC_INTERNAL_ERROR, "ConnectorMetadata getTableHandle() is implemented without getColumnHandles()");
    }

                .filter(table -> schemaName.map(table.getSchemaName()::equals).orElse(true))
                .map(TableInfo::getSchemaTableName)
                .collect(toList());
    }

    @Override
    public synchronized Map<String, ColumnHandle> getColumnHandles(ConnectorSession session, ConnectorTableHandle tableHandle)
    {
        MemoryTableHandle handle = (MemoryTableHandle) tableHandle;
        return tables.get(handle.getId())
                .getColumns().stream()
                .collect(toMap(ColumnInfo::getName, ColumnInfo::getHandle));
    }

    @Override
    public synchronized ColumnMetadata getColumnMetadata(ConnectorSession session, ConnectorTableHandle tableHandle, ColumnHandle columnHandle)
    {
        MemoryTableHandle handle = (MemoryTableHandle) tableHandle;
        return tables.get(handle.getId())
                .getColumn(columnHandle)
                .getMetadata();
    }

    @Override
    public synchronized Map<SchemaTableName, List<ColumnMetadata>> listTableColumns(ConnectorSession session, SchemaTablePrefix prefix)
    {
        return tables.values().stream()
                .filter(table -> prefix.matches(table.getSchemaTableName()))
                .collect(toMap(TableInfo::getSchemaTableName, handle -> handle.getMetadata().getColumns()));
    }

    @Override
    public synchronized void dropTable(ConnectorSession session, ConnectorTableHandle tableHandle)
    {
        MemoryTableHandle handle = (MemoryTableHandle) tableHandle;
        TableInfo info = tables.remove(handle.getId());
        if (info != null) {
            tableIds.remove(info.getSchemaTableName());
        }
    }

    @Override
    public synchronized void renameTable(ConnectorSession session, ConnectorTableHandle tableHandle, SchemaTableName newTableName)
    {
        checkSchemaExists(newTableName.getSchemaName());
        checkTableNotExists(newTableName);

        MemoryTableHandle handle = (MemoryTableHandle) tableHandle;
        long tableId = handle.getId();

        TableInfo oldInfo = tables.get(tableId);
        tables.put(tableId, new TableInfo(tableId, newTableName.getSchemaName(), newTableName.getTableName(), oldInfo.getColumns(), oldInfo.getDataFragments()));

        tableIds.remove(oldInfo.getSchemaTableName());
        tableIds.put(newTableName, tableId);
    }

~~~

#### 5. bash

~~~
cd /testbed; sed -n 60,200p presto-main/src/main/java/io/prestosql/metadata/MetadataListing.java; grep -n "listTables\|listViews\|getViews\|getView" -B6 -A14 presto-main/src/main/java/io/prestosql/connector/informationschema/InformationSchema{PageSource,Metadata}.java; grep -rn "[mM]etadata\.listTables(\| listTables(s" --include=*.java . | grep -v "/plugin/"
~~~

**Result 5**

~~~
exit code 0, 0.3s
    }

    public static Set<SchemaTableName> listTables(Session session, Metadata metadata, AccessControl accessControl, QualifiedTablePrefix prefix)
    {
        Set<SchemaTableName> tableNames = metadata.listTables(session, prefix).stream()
                .map(QualifiedObjectName::asSchemaTableName)
                .collect(toImmutableSet());
        return accessControl.filterTables(session.toSecurityContext(), prefix.getCatalogName(), tableNames);
    }

    public static Set<SchemaTableName> listViews(Session session, Metadata metadata, AccessControl accessControl, QualifiedTablePrefix prefix)
    {
        Set<SchemaTableName> tableNames = metadata.listViews(session, prefix).stream()
                .map(QualifiedObjectName::asSchemaTableName)
                .collect(toImmutableSet());
        return accessControl.filterTables(session.toSecurityContext(), prefix.getCatalogName(), tableNames);
    }

    public static Set<GrantInfo> listTablePrivileges(Session session, Metadata metadata, AccessControl accessControl, QualifiedTablePrefix prefix)
    {
        List<GrantInfo> grants = metadata.listTablePrivileges(session, prefix);
        Set<SchemaTableName> allowedTables = accessControl.filterTables(
                session.toSecurityContext(),
                prefix.getCatalogName(),
                grants.stream().map(GrantInfo::getSchemaTableName).collect(toImmutableSet()));

        return grants.stream()
                .filter(grantInfo -> allowedTables.contains(grantInfo.getSchemaTableName()))
                .collect(toImmutableSet());
    }

    public static Map<SchemaTableName, List<ColumnMetadata>> listTableColumns(Session session, Metadata metadata, AccessControl accessControl, QualifiedTablePrefix prefix)
    {
        Map<SchemaTableName, List<ColumnMetadata>> tableColumns = metadata.listTableColumns(session, prefix).entrySet().stream()
                .collect(toImmutableMap(entry -> entry.getKey().asSchemaTableName(), Entry::getValue));
        Set<SchemaTableName> allowedTables = accessControl.filterTables(
                session.toSecurityContext(),
                prefix.getCatalogName(),
                tableColumns.keySet());

        ImmutableMap.Builder<SchemaTableName, List<ColumnMetadata>> result = ImmutableMap.builder();
        for (Entry<SchemaTableName, List<ColumnMetadata>> entry : tableColumns.entrySet()) {
            if (allowedTables.contains(entry.getKey())) {
                result.put(entry.getKey(), accessControl.filterColumns(
                        session.toSecurityContext(),
                        new CatalogSchemaTableName(prefix.getCatalogName(), entry.getKey()),
                        entry.getValue()));
            }
        }
        return result.build();
    }
}
presto-main/src/main/java/io/prestosql/connector/informationschema/InformationSchemaPageSource.java-53-import static com.google.common.collect.Sets.union;
presto-main/src/main/java/io/prestosql/connector/informationschema/InformationSchemaPageSource.java-54-import static io.prestosql.connector.informationschema.InformationSchemaMetadata.defaultPrefixes;
presto-main/src/main/java/io/prestosql/connector/informationschema/InformationSchemaPageSource.java-55-import static io.prestosql.connector.informationschema.InformationSchemaMetadata.isTablesEnumeratingTable;
presto-main/src/main/java/io/prestosql/connector/informationschema/InformationSchemaPageSource.java-56-import static io.prestosql.metadata.MetadataListing.listSchemas;
presto-main/src/main/java/io/prestosql/connector/informationschema/InformationSchemaPageSource.java-57-import static io.prestosql.metadata.MetadataListing.listTableColumns;
presto-main/src/main/java/io/prestosql/connector/informationschema/InformationSchemaPageSource.java-58-import static io.prestosql.metadata.MetadataListing.listTablePrivileges;
presto-main/src/main/java/io/prestosql/connector/informationschema/InformationSchemaPageSource.java:59:import static io.prestosql.metadata.MetadataListing.listTables;
presto-main/src/main/java/io/prestosql/connector/informationschema/InformationSchemaPageSource.java:60:import static io.prestosql.metadata.MetadataListing.listViews;
presto-main/src/main/java/io/prestosql/connector/informationschema/InformationSchemaPageSource.java-61-import static io.prestosql.spi.security.PrincipalType.USER;
presto-main/src/main/java/io/prestosql/connector/informationschema/InformationSchemaPageSource.java-62-import static io.prestosql.spi.type.TypeUtils.writeNativeValue;
presto-main/src/main/java/io/prestosql/connector/informationschema/InformationSchemaPageSource.java-63-import static java.util.Objects.requireNonNull;
presto-main/src/main/java/io/prestosql/connector/informationschema/InformationSchemaPageSource.java-64-
presto-main/src/main/java/io/prestosql/connector/informationschema/InformationSchemaPageSource.java-65-public class InformationSchemaPageSource
presto-main/src/main/java/io/prestosql/connector/informationschema/InformationSchemaPageSource.java-66-        implements ConnectorPageSource
presto-main/src/main/java/io/prestosql/connector/informationschema/InformationSchemaPageSource.java-67-{
presto-main/src/main/java/io/prestosql/connector/informationschema/InformationSchemaPageSource.java-68-    private final Session session;
presto-main/src/main/java/io/prestosql/connector/informationschema/InformationSchemaPageSource.java-69-    private final Metadata metadata;
presto-main/src/main/java/io/prestosql/connector/informationschema/InformationSchemaPageSource.java-70-    private final AccessControl accessControl;
presto-main/src/main/java/io/prestosql/connector/informationschema/InformationSchemaPageSource.java-71-
presto-main/src/main/java/io/prestosql/connector/informationschema/InformationSchemaPageSource.java-72-    private final String catalogName;
presto-main/src/main/java/io/prestosql/connector/informationschema/InformationSchemaPageSource.java-73-    private final InformationSchemaTable table;
presto-mai
...[5805 characters omitted]...
listSchemas(session, metadata, accessControl, catalogName)) {
--
presto-main/src/main/java/io/prestosql/connector/informationschema/InformationSchemaMetadata.java-107-    {
presto-main/src/main/java/io/prestosql/connector/informationschema/InformationSchemaMetadata.java-108-        InformationSchemaTableHandle informationSchemaTableHandle = (InformationSchemaTableHandle) tableHandle;
presto-main/src/main/java/io/prestosql/connector/informationschema/InformationSchemaMetadata.java-109-        return informationSchemaTableHandle.getTable().getTableMetadata();
presto-main/src/main/java/io/prestosql/connector/informationschema/InformationSchemaMetadata.java-110-    }
presto-main/src/main/java/io/prestosql/connector/informationschema/InformationSchemaMetadata.java-111-
presto-main/src/main/java/io/prestosql/connector/informationschema/InformationSchemaMetadata.java-112-    @Override
presto-main/src/main/java/io/prestosql/connector/informationschema/InformationSchemaMetadata.java:113:    public List<SchemaTableName> listTables(ConnectorSession session, Optional<String> schemaName)
presto-main/src/main/java/io/prestosql/connector/informationschema/InformationSchemaMetadata.java-114-    {
presto-main/src/main/java/io/prestosql/connector/informationschema/InformationSchemaMetadata.java-115-        if (schemaName.isPresent() && !schemaName.get().equals(INFORMATION_SCHEMA)) {
presto-main/src/main/java/io/prestosql/connector/informationschema/InformationSchemaMetadata.java-116-            return ImmutableList.of();
presto-main/src/main/java/io/prestosql/connector/informationschema/InformationSchemaMetadata.java-117-        }
presto-main/src/main/java/io/prestosql/connector/informationschema/InformationSchemaMetadata.java-118-        return Arrays.stream(InformationSchemaTable.values())
presto-main/src/main/java/io/prestosql/connector/informationschema/InformationSchemaMetadata.java-119-                .map(InformationSchemaTable::getSchemaTableName)
presto-main/src/main/java/io/prestosql/connector/informationschema/InformationSchemaMetadata.java-120-                .collect(toImmutableList());
presto-main/src/main/java/io/prestosql/connector/informationschema/InformationSchemaMetadata.java-121-    }
presto-main/src/main/java/io/prestosql/connector/informationschema/InformationSchemaMetadata.java-122-
presto-main/src/main/java/io/prestosql/connector/informationschema/InformationSchemaMetadata.java-123-    @Override
presto-main/src/main/java/io/prestosql/connector/informationschema/InformationSchemaMetadata.java-124-    public ColumnMetadata getColumnMetadata(ConnectorSession session, ConnectorTableHandle tableHandle, ColumnHandle columnHandle)
presto-main/src/main/java/io/prestosql/connector/informationschema/InformationSchemaMetadata.java-125-    {
presto-main/src/main/java/io/prestosql/connector/informationschema/InformationSchemaMetadata.java-126-        InformationSchemaTableHandle informationSchemaTableHandle = (InformationSchemaTableHandle) tableHandle;
presto-main/src/main/java/io/prestosql/connector/informationschema/InformationSchemaMetadata.java-127-        ConnectorTableMetadata tableMetadata = informationSchemaTableHandle.getTable().getTableMetadata();
--
presto-main/src/main/java/io/prestosql/connector/informationschema/InformationSchemaMetadata.java-282-                    .flatMap(prefix -> prefix.getSchemaName()
presto-main/src/main/java/io/prestosql/connector/informationschema/InformationSchemaMetadata.java-283-                            .map(schemaName -> Stream.of(prefix))
presto-main/src/main/java/io/prestosql/connector/informationschema/InformationSchemaMetadata.java-284-                            .orElseGet(() -> listSchemaNames(session)))
presto-main/src/main/java/io/prestosql/connector/informationschema/InformationSchemaMetadata.java-285-                    .flatMap(prefix -> tables.get().stream()
presto-main/src/main/java/io/prestosql/connector/informationschema/InformationSchemaMetadata.java-286-                            .filter(this::isLowerCase)
presto-main/src/main/java/io/prestosql/connector/informationschema/InformationSchemaMetadata.java-287-                            .map(table -> new QualifiedObjectName(catalogName, prefix.getSchemaName().get(), table)))
presto-main/src/main/java/io/prestosql/connector/informationschema/InformationSchemaMetadata.java:288:                    .filter(objectName -> !isColumnsEnumeratingTable(informationSchemaTable) || metadata.getTableHandle(session, objectName).isPresent() || metadata.getView(session, objectName).isPresent())
presto-main/src/main/java/io/prestosql/connector/informationschema/InformationSchemaMetadata.java-289-                    .filter(objectName -> !predicate.isPresent() || predicate.get().test(asFixedValues(objectName)))
presto-main/src/main/java/io/prestosql/connector/informationschema/InformationSchemaMetadata.java-290-                    .map(QualifiedObjectName::asQualifiedTablePrefix)
presto-main/src/main/java/io/prestosql/connector/informationschema/InformationSchemaMetadata.java-291-                    .collect(toImmutableSet());
presto-main/src/main/java/io/prestosql/connector/informationschema/InformationSchemaMetadata.java-292-        }
presto-main/src/main/java/io/prestosql/connector/informationschema/InformationSchemaMetadata.java-293-
presto-main/src/main/java/io/prestosql/connector/informationschema/InformationSchemaMetadata.java-294-        if (!predicate.isPresent() || !isColumnsEnumeratingTable(informationSchemaTable)) {
presto-main/src/main/java/io/prestosql/connector/informationschema/InformationSchemaMetadata.java-295-            return prefixes;
presto-main/src/main/java/io/prestosql/connector/informationschema/InformationSchemaMetadata.java-296-        }
presto-main/src/main/java/io/prestosql/connector/informationschema/InformationSchemaMetadata.java-297-
presto-main/src/main/java/io/prestosql/connector/informationschema/InformationSchemaMetadata.java-298-        return prefixes.stream()
presto-main/src/main/java/io/prestosql/connector/informationschema/InformationSchemaMetadata.java-299-                .flatMap(prefix -> Stream.concat(
presto-main/src/main/java/io/prestosql/connector/informationschema/InformationSchemaMetadata.java:300:                        metadata.listTables(session, prefix).stream(),
presto-main/src/main/java/io/prestosql/connector/informationschema/InformationSchemaMetadata.java:301:                        metadata.listViews(session, prefix).stream()))
presto-main/src/main/java/io/prestosql/connector/informationschema/InformationSchemaMetadata.java-302-                .filter(objectName -> predicate.get().test(asFixedValues(objectName)))
presto-main/src/main/java/io/prestosql/connector/informationschema/InformationSchemaMetadata.java-303-                .map(QualifiedObjectName::asQualifiedTablePrefix)
presto-main/src/main/java/io/prestosql/connector/informationschema/InformationSchemaMetadata.java-304-                .collect(toImmutableSet());
presto-main/src/main/java/io/prestosql/connector/informationschema/InformationSchemaMetadata.java-305-    }
presto-main/src/main/java/io/prestosql/connector/informationschema/InformationSchemaMetadata.java-306-
presto-main/src/main/java/io/prestosql/connector/informationschema/InformationSchemaMetadata.java-307-    private boolean isColumnsEnumeratingTable(InformationSchemaTable table)
presto-main/src/main/java/io/prestosql/connector/informationschema/InformationSchemaMetadata.java-308-    {
presto-main/src/main/java/io/prestosql/connector/informationschema/InformationSchemaMetadata.java-309-        return COLUMNS == table;
presto-main/src/main/java/io/prestosql/connector/informationschema/InformationSchemaMetadata.java-310-    }
presto-main/src/main/java/io/prestosql/connector/informationschema/InformationSchemaMetadata.java-311-
presto-main/src/main/java/io/prestosql/connector/informationschema/InformationSchemaMetadata.java-312-    private Stream<QualifiedTablePrefix> listSchemaNames(Session session)
presto-main/src/main/java/io/prestosql/connector/informationschema/InformationSchemaMetadata.java-313-    {
presto-main/src/main/java/io/prestosql/connector/informationschema/InformationSchemaMetadata.java-314-        return metadata.listSchemaNames(session, catalogName).stream()
presto-main/src/main/java/io/prestosql/connector/informationschema/InformationSchemaMetadata.java-315-                .map(schema -> new QualifiedTablePrefix(catalogName, schema));
./presto-main/src/main/java/io/prestosql/connector/system/jdbc/TableJdbcTable.java:101:            for (SchemaTableName name : listTables(session, metadata, accessControl, prefix)) {
./presto-main/src/main/java/io/prestosql/connector/system/TableCommentSystemTable.java:101:                names = listTables(session, metadata, accessControl, prefix);
./presto-main/src/main/java/io/prestosql/connector/informationschema/InformationSchemaPageSource.java:271:        Set<SchemaTableName> tables = listTables(session, metadata, accessControl, prefix);
./presto-main/src/main/java/io/prestosql/connector/informationschema/InformationSchemaMetadata.java:300:                        metadata.listTables(session, prefix).stream(),
./presto-main/src/main/java/io/prestosql/metadata/MetadataListing.java:64:        Set<SchemaTableName> tableNames = metadata.listTables(session, prefix).stream()
./presto-main/src/main/java/io/prestosql/metadata/MetadataManager.java:543:                metadata.listTables(connectorSession, prefix.getSchemaName()).stream()
./presto-main/src/main/java/io/prestosql/testing/TestingMetadata.java:121:        for (SchemaTableName tableName : listTables(session, prefix.getSchema())) {
./presto-main/src/test/java/io/prestosql/connector/MockConnectorFactory.java:240:                return listTables(session, prefix.getSchema()).stream()
./presto-elasticsearch/src/main/java/io/prestosql/elasticsearch/ElasticsearchMetadata.java:292:        return listTables(session, prefix.getSchema()).stream()

~~~

#### 6. bash

~~~
cd /testbed; sed -n 700,900p presto-testing/src/main/java/io/prestosql/testing/AbstractTestDistributedQueries.java; sed -n 14,400p presto-memory/src/test/java/io/prestosql/plugin/memory/TestMemorySmoke.java; git log --oneline -8 -S'listViews' -- presto-raptor-legacy presto-accumulo presto-main/src/main/java/io/prestosql/metadata; grep -rln "extends AbstractTestDistributedQueries" --include=*.java .; grep -rn "system.jdbc" --include=*.java presto-*/src/test presto-testing | head -20; ls presto-memory/target ~/.m2/repository/io/prestosql 2>&1 | head -40
~~~

**Result 6**

~~~
exit code 0, 0.7s
    @Test
    public void testDropTableIfExists()
    {
        assertFalse(getQueryRunner().tableExists(getSession(), "test_drop_if_exists"));
        assertUpdate("DROP TABLE IF EXISTS test_drop_if_exists");
        assertFalse(getQueryRunner().tableExists(getSession(), "test_drop_if_exists"));
    }

    @Test
    public void testView()
    {
        skipTestUnless(supportsViews());

        @Language("SQL") String query = "SELECT orderkey, orderstatus, totalprice / 2 half FROM orders";

        assertUpdate("CREATE VIEW test_view AS SELECT 123 x");
        assertUpdate("CREATE OR REPLACE VIEW test_view AS " + query);

        assertUpdate("CREATE VIEW test_view_with_comment COMMENT 'orders' AS SELECT 123 x");
        assertUpdate("CREATE OR REPLACE VIEW test_view_with_comment COMMENT 'orders' AS " + query);

        MaterializedResult materializedRows = computeActual("SHOW CREATE VIEW test_view_with_comment");
        assertTrue(materializedRows.getMaterializedRows().get(0).getField(0).toString().contains("COMMENT 'orders'"));

        assertQuery("SELECT * FROM test_view", query);
        assertQuery("SELECT * FROM test_view_with_comment", query);

        assertQuery(
                "SELECT * FROM test_view a JOIN test_view b on a.orderkey = b.orderkey",
                format("SELECT * FROM (%s) a JOIN (%s) b ON a.orderkey = b.orderkey", query, query));

        assertQuery("WITH orders AS (SELECT * FROM orders LIMIT 0) SELECT * FROM test_view", query);

        String name = format("%s.%s.test_view", getSession().getCatalog().get(), getSession().getSchema().get());
        assertQuery("SELECT * FROM " + name, query);

        assertUpdate("DROP VIEW test_view");
        assertUpdate("DROP VIEW test_view_with_comment");
    }

    @Test
    public void testViewCaseSensitivity()
    {
        skipTestUnless(supportsViews());

        computeActual("CREATE VIEW test_view_uppercase AS SELECT X FROM (SELECT 123 X)");
        computeActual("CREATE VIEW test_view_mixedcase AS SELECT XyZ FROM (SELECT 456 XyZ)");
        assertQuery("SELECT * FROM test_view_uppercase", "SELECT X FROM (SELECT 123 X)");
        assertQuery("SELECT * FROM test_view_mixedcase", "SELECT XyZ FROM (SELECT 456 XyZ)");
    }

    @Test
    public void testCompatibleTypeChangeForView()
    {
        skipTestUnless(supportsViews());

        assertUpdate("CREATE TABLE test_table_1 AS SELECT 'abcdefg' a", 1);
        assertUpdate("CREATE VIEW test_view_1 AS SELECT a FROM test_table_1");

        assertQuery("SELECT * FROM test_view_1", "VALUES 'abcdefg'");

        // replace table with a version that's implicitly coercible to the previous one
        assertUpdate("DROP TABLE test_table_1");
        assertUpdate("CREATE TABLE test_table_1 AS SELECT 'abc' a", 1);

        assertQuery("SELECT * FROM test_view_1", "VALUES 'abc'");

        assertUpdate("DROP VIEW test_view_1");
        assertUpdate("DROP TABLE test_table_1");
    }

    @Test
    public void testCompatibleTypeChangeForView2()
    {
        skipTestUnless(supportsViews());

        assertUpdate("CREATE TABLE test_table_2 AS SELECT BIGINT '1' v", 1);
        assertUpdate("CREATE VIEW test_view_2 AS SELECT * FROM test_table_2");

        assertQuery("SELECT * FROM test_view_2", "VALUES 1");

        // replace table with a version that's implicitly coercible to the previous one
        assertUpdate("DROP TABLE test_table_2");
        assertUpdate("CREATE TABLE test_table_2 AS SELECT INTEGER '1' v", 1);

        assertQuery("SELECT * FROM test_view_2 WHERE v = 1", "VALUES 1");

        assertUpdate("DROP VIEW test_view_2");
        assertUpdate("DROP TABLE test_table_2");
    }

    @Test
    public void testViewMetadata()
    {
        skipTestUnless(supportsViews());

        @Language("SQL") String query = "SELECT BIGINT '123' x, 'foo' y";
        assertUpdate("CREATE VIEW meta_test_view AS " + query);

        // test INFORMATION_SCHEMA.TABLES
        MaterializedResult actual = computeActual(format(
                "SELECT table_name, table_type FROM information_schema.tables WHERE table_schema = '%s'",
                getSession().getSchema().get()));

        MaterializedResult expected = resultBuilder(getSession(), actual.getTypes())
                .row("customer", "BASE TABLE")
                .row("lineitem", "BASE TABLE")
                .row("meta_test_view", "VIEW")
                .row("nation", "BASE TABLE")
                .row("orders", "BASE TABLE")
                .row("part", "BASE TABLE")
                .row("partsupp", "BASE TABLE")
                .row("region", "BASE TABLE")
                .row("supplier", "BASE TABLE")
                .build();

        assertContains(actual, expected);

        // test SHOW TABLES
        actual = computeActual("SHOW TABLES");

        MaterializedResult.Builder builder = resultBuilder(getSession(), actual.getTypes());
        for (MaterializedRow row : expected.getMaterializedRows()) {
            builder.row(row.getField(0));
        }
        expected = builder.build();

        assertContains(actual, expected);

        // test INFORMATION_SCHEMA.VIEWS
        actual = computeActual(format(
                "SELECT table_name, view_definition FROM information_schema.views WHERE table_schema = '%s'",
                getSession().getSchema().get()));

        expected = resultBuilder(getSession(), actual.getTypes())
                .row("meta_test_view", formatSqlText(query))
                .build();

        assertContains(actual, expected);

        // test SHOW COLUMNS
        actual = computeActual("SHOW COLUMNS FROM meta_test_view");

        expected = resultBuilder(getSession(), VARCHAR, VARCHAR, VARCHAR, VARCHAR)
                .row("x", "bigint", "", "")
                .row("y", "varchar(3)", "", "")
                .build();

        assertEquals(actual, expected);

        // test SHOW CREATE VIEW
        String expectedSql = formatSqlText(format(
                "CREATE VIEW %s.
...[7079 characters omitted]...
           "ON lineitem.orderkey = orders.orderkey AND orders.comment = 'nstructions sleep furiously among '");
        assertEquals(result.getResult().getRowCount(), 6);

        // Probe-side is dynamically filtered:
        QueryStats stats = runner.getCoordinator().getQueryManager().getFullQueryInfo(result.getQueryId()).getQueryStats();
        Set<Long> rowsRead = stats.getOperatorSummaries()
                .stream()
                .filter(summary -> summary.getOperatorType().equals("ScanFilterAndProjectOperator"))
                .map(OperatorStats::getInputPositions)
                .collect(toImmutableSet());
        assertEquals(rowsRead, ImmutableSet.of(6L, buildSideRowsCount));
    }

    @Test
    public void testJoinDynamicFilteringMultiJoin()
    {
        assertUpdate("CREATE TABLE t0 (k0 integer, v0 real)");
        assertUpdate("CREATE TABLE t1 (k1 integer, v1 real)");
        assertUpdate("CREATE TABLE t2 (k2 integer, v2 real)");
        assertUpdate("INSERT INTO t0 VALUES (1, 1.0)", 1);
        assertUpdate("INSERT INTO t1 VALUES (1, 2.0)", 1);
        assertUpdate("INSERT INTO t2 VALUES (1, 3.0)", 1);

        String query = "SELECT k0, k1, k2 FROM t0, t1, t2 WHERE (k0 = k1) AND (k0 = k2) AND (v0 + v1 = v2)";
        Session session = Session.builder(getSession())
                                 .setSystemProperty(ENABLE_DYNAMIC_FILTERING, "true")
                                 .setSystemProperty(JOIN_DISTRIBUTION_TYPE, FeaturesConfig.JoinDistributionType.BROADCAST.name())
                                 .setSystemProperty(JOIN_REORDERING_STRATEGY, FeaturesConfig.JoinReorderingStrategy.NONE.name())
                                 .build();
        assertQuery(session, query, "SELECT 1, 1, 1");
    }

    @Test
    public void testCreateTableWithNoData()
    {
        assertUpdate("CREATE TABLE test_empty (a BIGINT)");
        assertQueryResult("SELECT count(*) FROM test_empty", 0L);
        assertQueryResult("INSERT INTO test_empty SELECT nationkey FROM tpch.tiny.nation", 25L);
        assertQueryResult("SELECT count(*) FROM test_empty", 25L);
    }

    @Test
    public void testCreateFilteredOutTable()
    {
        assertUpdate("CREATE TABLE filtered_out AS SELECT nationkey FROM tpch.tiny.nation WHERE nationkey < 0", "SELECT count(nationkey) FROM nation WHERE nationkey < 0");
        assertQueryResult("SELECT count(*) FROM filtered_out", 0L);
        assertQueryResult("INSERT INTO filtered_out SELECT nationkey FROM tpch.tiny.nation", 25L);
        assertQueryResult("SELECT count(*) FROM filtered_out", 25L);
    }

    @Test
    public void testSelectFromEmptyTable()
    {
        assertUpdate("CREATE TABLE test_select_empty AS SELECT * FROM tpch.tiny.nation WHERE nationkey > 1000", "SELECT count(*) FROM nation WHERE nationkey > 1000");

        assertQueryResult("SELECT count(*) FROM test_select_empty", 0L);
    }

    @Test
    public void testSelectSingleRow()
    {
        assertQuery("SELECT * FROM tpch.tiny.nation WHERE nationkey = 1", "SELECT * FROM nation WHERE nationkey = 1");
    }

    @Test
    public void testSelectColumnsSubset()
    {
        assertQuery("SELECT nationkey, regionkey FROM tpch.tiny.nation ORDER BY nationkey", "SELECT nationkey, regionkey FROM nation ORDER BY nationkey");
    }

    @Test
    public void testCreateSchema()
    {
        assertQueryFails("DROP SCHEMA schema1", "line 1:1: Schema 'memory.schema1' does not exist");
        assertUpdate("CREATE SCHEMA schema1");
        assertQueryFails("CREATE SCHEMA schema1", "line 1:1: Schema 'memory.schema1' already exists");
        assertUpdate("CREATE TABLE schema1.x(t int)");
        assertQueryFails("DROP SCHEMA schema1", "Schema not empty: schema1");
        assertUpdate("DROP TABLE schema1.x");
        assertUpdate("DROP SCHEMA schema1");
        assertQueryFails("DROP SCHEMA schema1", "line 1:1: Schema 'memory.schema1' does not exist");
        assertUpdate("DROP SCHEMA IF EXISTS schema1");
    }

    @Test
    public void testCreateTableInNonDefaultSchema()
    {
        assertUpdate("CREATE SCHEMA schema1");
        assertUpdate("CREATE SCHEMA schema2");

        assertQueryResult("SHOW SCHEMAS", "default", "information_schema", "schema1", "schema2");
        assertUpdate("CREATE TABLE schema1.nation AS SELECT * FROM tpch.tiny.nation WHERE nationkey % 2 = 0", "SELECT count(*) FROM nation WHERE MOD(nationkey, 2) = 0");
        assertUpdate("CREATE TABLE schema2.nation AS SELECT * FROM tpch.tiny.nation WHERE nationkey % 2 = 1", "SELECT count(*) FROM nation WHERE MOD(nationkey, 2) = 1");

        assertQueryResult("SELECT count(*) FROM schema1.nation", 13L);
        assertQueryResult("SELECT count(*) FROM schema2.nation", 12L);
    }

    @Test
    public void testCreateTableAndViewInNotExistSchema()
    {
        int tablesBeforeCreate = listMemoryTables().size();

        assertQueryFails("CREATE TABLE schema3.test_table3 (x date)", "Schema schema3 not found");
        assertQueryFails("CREATE VIEW schema4.test_view4 AS SELECT 123 x", "Schema schema4 not found");
        assertQueryFails("CREATE OR REPLACE VIEW schema5.test_view5 AS SELECT 123 x", "Schema schema5 not found");

        int tablesAfterCreate = listMemoryTables().size();
        assertEquals(tablesBeforeCreate, tablesAfterCreate);
    }

    @Test
    public void testRenameTable()
    {
        assertUpdate("CREATE TABLE test_table_to_be_renamed (a BIGINT)");
        assertQueryFails("ALTER TABLE test_table_to_be_renamed RENAME TO memory.test_schema_not_exist.test_table_renamed", "Schema test_schema_not_exist not found");
        assertUpdate("ALTER TABLE test_table_to_be_renamed RENAME TO test_table_renamed");
        assertQueryResult("SELECT count(*) FROM test_table_renamed", 0L);

        assertUpdate("CREATE SCHEMA test_different_schema");
        assertUpdate("ALTER TABLE test_table_renamed RENAME TO test_different_schema.test_table_renamed");
        assertQueryResult("SELECT count(*) FROM test_different_schema.test_table_renamed", 0L);

        assertUpdate("DROP TABLE test_different_schema.test_table_renamed");
        assertUpdate("DROP SCHEMA test_different_schema");
    }

    @Test
    public void testViews()
    {
        @Language("SQL") String query = "SELECT orderkey, orderstatus, totalprice / 2 half FROM orders";

        assertUpdate("CREATE VIEW test_view AS SELECT 123 x");
        assertUpdate("CREATE OR REPLACE VIEW test_view AS " + query);

        assertQueryFails("CREATE TABLE test_view (x date)", "View \\[default.test_view] already exists");
        assertQueryFails("CREATE VIEW test_view AS SELECT 123 x", "View already exists: default.test_view");

        assertQuery("SELECT * FROM test_view", query);

        assertTrue(computeActual("SHOW TABLES").getOnlyColumnAsSet().contains("test_view"));

        assertUpdate("DROP VIEW test_view");
        assertQueryFails("DROP VIEW test_view", "line 1:1: View 'memory.default.test_view' does not exist");
    }

    @Test
    public void testRenameView()
    {
        @Language("SQL") String query = "SELECT orderkey, orderstatus, totalprice / 2 half FROM orders";

        assertUpdate("CREATE VIEW test_view_to_be_renamed AS " + query);
        assertQueryFails("ALTER VIEW test_view_to_be_renamed RENAME TO memory.test_schema_not_exist.test_view_renamed", "Schema test_schema_not_exist not found");
        assertUpdate("ALTER VIEW test_view_to_be_renamed RENAME TO test_view_renamed");
        assertQuery("SELECT * FROM test_view_renamed", query);

        assertUpdate("CREATE SCHEMA test_different_schema");
        assertUpdate("ALTER VIEW test_view_renamed RENAME TO test_different_schema.test_view_renamed");
        assertQuery("SELECT * FROM test_different_schema.test_view_renamed", query);

        assertUpdate("DROP VIEW test_different_schema.test_view_renamed");
        assertUpdate("DROP SCHEMA test_different_schema");
    }

    private List<QualifiedObjectName> listMemoryTables()
    {
        return getQueryRunner().listTables(getSession(), "memory", "default");
    }

    private void assertQueryResult(@Language("SQL") String sql, Object... expected)
    {
        MaterializedResult rows = computeActual(sql);
        assertEquals(rows.getRowCount(), expected.length);

        for (int i = 0; i < expected.length; i++) {
            MaterializedRow materializedRow = rows.getMaterializedRows().get(i);
            int fieldCount = materializedRow.getFieldCount();
            assertEquals(fieldCount, 1, format("Expected only one column, but got '%d'", fieldCount));
            Object value = materializedRow.getField(0);
            assertEquals(value, expected[i]);
            assertEquals(materializedRow.getFieldCount(), 1);
        }
    }
}
482bd1d167 Add getView method to ConnectorMetadata
53d140c56d Repackage as io.prestosql (step 1 of 4)
47e12e761f Add Apache Accumulo connector and documentation
./presto-cassandra/src/test/java/io/prestosql/plugin/cassandra/TestCassandraDistributedQueries.java
./presto-mongodb/src/test/java/io/prestosql/plugin/mongodb/TestMongoDistributedQueries.java
./presto-accumulo/src/test/java/io/prestosql/plugin/accumulo/TestAccumuloDistributedQueries.java
./presto-raptor-legacy/src/test/java/io/prestosql/plugin/raptor/legacy/TestRaptorDistributedQueries.java
./presto-mysql/src/test/java/io/prestosql/plugin/mysql/TestMySqlDistributedQueries.java
./presto-phoenix/src/test/java/io/prestosql/plugin/phoenix/TestPhoenixDistributedQueries.java
./presto-postgresql/src/test/java/io/prestosql/plugin/postgresql/TestPostgreSqlDistributedQueries.java
./presto-hive/src/test/java/io/prestosql/plugin/hive/TestHiveDistributedQueries.java
./presto-sqlserver/src/test/java/io/prestosql/plugin/sqlserver/TestSqlServerDistributedQueries.java
./presto-iceberg/src/test/java/io/prestosql/plugin/iceberg/TestIcebergDistributed.java
ls: cannot access 'presto-memory/target': No such file or directory
/root/.m2/repository/io/prestosql:
presto-maven-plugin
tpch

~~~

#### 7. bash

~~~
cd /testbed; sed -n 225,345p presto-main/src/main/java/io/prestosql/connector/informationschema/InformationSchemaPageSource.java; sed -n 300,330p presto-accumulo/src/main/java/io/prestosql/plugin/accumulo/AccumuloMetadata.java; grep -n "listTables\|listViews" -B12 presto-raptor-legacy/src/main/java/io/prestosql/plugin/raptor/legacy/metadata/MetadataDao.java; grep -n "listTables" -A22 presto-bigquery/src/main/java/io/prestosql/plugin/bigquery/BigQueryMetadata.java presto-iceberg/src/main/java/io/prestosql/plugin/iceberg/IcebergMetadata.java | head -80
~~~

**Result 7**

~~~
exit code 0, 0.2s
                    addRolesRecords();
                    break;
                case APPLICABLE_ROLES:
                    addApplicableRolesRecords();
                    break;
                case ENABLED_ROLES:
                    addEnabledRolesRecords();
                    break;
            }
        }
        if (!prefixIterator.get().hasNext() || isLimitExhausted()) {
            flushPageBuilder();
        }
    }

    private void addColumnsRecords(QualifiedTablePrefix prefix)
    {
        for (Map.Entry<SchemaTableName, List<ColumnMetadata>> entry : listTableColumns(session, metadata, accessControl, prefix).entrySet()) {
            SchemaTableName tableName = entry.getKey();
            int ordinalPosition = 1;
            for (ColumnMetadata column : entry.getValue()) {
                if (column.isHidden()) {
                    continue;
                }
                addRecord(
                        prefix.getCatalogName(),
                        tableName.getSchemaName(),
                        tableName.getTableName(),
                        column.getName(),
                        ordinalPosition,
                        null,
                        "YES",
                        column.getType().getDisplayName(),
                        column.getComment(),
                        column.getExtraInfo(),
                        column.getComment());
                ordinalPosition++;
                if (isLimitExhausted()) {
                    return;
                }
            }
        }
    }

    private void addTablesRecords(QualifiedTablePrefix prefix)
    {
        Set<SchemaTableName> tables = listTables(session, metadata, accessControl, prefix);
        Set<SchemaTableName> views = listViews(session, metadata, accessControl, prefix);

        for (SchemaTableName name : union(tables, views)) {
            // if table and view names overlap, the view wins
            String type = views.contains(name) ? "VIEW" : "BASE TABLE";
            addRecord(
                    prefix.getCatalogName(),
                    name.getSchemaName(),
                    name.getTableName(),
                    type,
                    null);
            if (isLimitExhausted()) {
                return;
            }
        }
    }

    private void addViewsRecords(QualifiedTablePrefix prefix)
    {
        for (Map.Entry<QualifiedObjectName, ConnectorViewDefinition> entry : metadata.getViews(session, prefix).entrySet()) {
            addRecord(
                    entry.getKey().getCatalogName(),
                    entry.getKey().getSchemaName(),
                    entry.getKey().getObjectName(),
                    entry.getValue().getOriginalSql());
            if (isLimitExhausted()) {
                return;
            }
        }
    }

    private void addSchemataRecords()
    {
        for (String schema : listSchemas(session, metadata, accessControl, catalogName)) {
            addRecord(catalogName, schema);
            if (isLimitExhausted()) {
                return;
            }
        }
    }

    private void addTablePrivilegesRecords(QualifiedTablePrefix prefix)
    {
        List<GrantInfo> grants = ImmutableList.copyOf(listTablePrivileges(session, metadata, accessControl, prefix));
        for (GrantInfo grant : grants) {
            addRecord(
                    grant.getGrantor().map(PrestoPrincipal::getName).orElse(null),
                    grant.getGrantor().map(principal -> principal.getType().toString()).orElse(null),
                    grant.getGrantee().getName(),
                    grant.getGrantee().getType().toString(),
                    prefix.getCatalogName(),
                    grant.getSchemaTableName().getSchemaName(),
                    grant.getSchemaTableName().getTableName(),
                    grant.getPrivilegeInfo().getPrivilege().name(),
                    grant.getPrivilegeInfo().isGrantOption() ? "YES" : "NO",
                    grant.getWithHierarchy().map(withHierarchy -> withHierarchy ? "YES" : "NO").orElse(null));
            if (isLimitExhausted()) {
                return;
            }
        }
    }

    private void addRolesRecords()
    {
        try {
            accessControl.checkCanShowRoles(session.toSecurityContext(), catalogName);
        }
        catch (AccessDeniedException exception) {
            return;
        }

        for (String role : metadata.listRoles(session, catalogName)) {
            addRecord(role);
            if (isLimitExhausted()) {
    @Override
    public List<String> listSchemaNames(ConnectorSession session)
    {
        return ImmutableList.copyOf(client.getSchemaNames());
    }

    @Override
    public List<SchemaTableName> listTables(ConnectorSession session, Optional<String> filterSchema)
    {
        Set<String> schemaNames = filterSchema.<Set<String>>map(ImmutableSet::of)
                .orElseGet(client::getSchemaNames);

        ImmutableList.Builder<SchemaTableName> builder = ImmutableList.builder();
        for (String schemaName : schemaNames) {
            for (String tableName : client.getTableNames(schemaName)) {
                builder.add(new SchemaTableName(schemaName, tableName));
            }
        }
        return builder.build();
    }

    @Override
    public Map<SchemaTableName, List<ColumnMetadata>> listTableColumns(ConnectorSession session, SchemaTablePrefix prefix)
    {
        requireNonNull(prefix, "prefix is null");
        ImmutableMap.Builder<SchemaTableName, List<ColumnMetadata>> columns = ImmutableMap.builder();
        for (SchemaTableName tableName : listTables(session, prefix)) {
            ConnectorTableMetadata tableMetadata = getTableMetadata(tableName);
            // table can disappear during listing operation
            if (tableMetadata != null) {
                columns.put(tableName, tableMetadata.getColumns());
55-    @SqlQuery(TABLE_COLUMN_SELECT +
56-            "WHERE t.table_id = :tableId\n" +
5
...[930 characters omitted]...
\n" +
100-            "WHERE (schema_name = :schemaName OR :schemaName IS NULL)")
101-    @Mapper(SchemaTableNameMapper.class)
102:    List<SchemaTableName> listViews(
presto-bigquery/src/main/java/io/prestosql/plugin/bigquery/BigQueryMetadata.java:86:    public List<SchemaTableName> listTables(ConnectorSession session, Optional<String> schemaName)
presto-bigquery/src/main/java/io/prestosql/plugin/bigquery/BigQueryMetadata.java-87-    {
presto-bigquery/src/main/java/io/prestosql/plugin/bigquery/BigQueryMetadata.java:88:        log.debug("listTables(session=%s, schemaName=%s)", session, schemaName);
presto-bigquery/src/main/java/io/prestosql/plugin/bigquery/BigQueryMetadata.java:89:        return listTablesWithTypes(session, schemaName, TABLE);
presto-bigquery/src/main/java/io/prestosql/plugin/bigquery/BigQueryMetadata.java-90-    }
presto-bigquery/src/main/java/io/prestosql/plugin/bigquery/BigQueryMetadata.java-91-
presto-bigquery/src/main/java/io/prestosql/plugin/bigquery/BigQueryMetadata.java-92-    @Override
presto-bigquery/src/main/java/io/prestosql/plugin/bigquery/BigQueryMetadata.java-93-    public List<SchemaTableName> listViews(ConnectorSession session, Optional<String> schemaName)
presto-bigquery/src/main/java/io/prestosql/plugin/bigquery/BigQueryMetadata.java-94-    {
presto-bigquery/src/main/java/io/prestosql/plugin/bigquery/BigQueryMetadata.java-95-        log.debug("listViews(session=%s, schemaName=%s)", session, schemaName);
presto-bigquery/src/main/java/io/prestosql/plugin/bigquery/BigQueryMetadata.java:96:        return listTablesWithTypes(session, schemaName, VIEW);
presto-bigquery/src/main/java/io/prestosql/plugin/bigquery/BigQueryMetadata.java-97-    }
presto-bigquery/src/main/java/io/prestosql/plugin/bigquery/BigQueryMetadata.java-98-
presto-bigquery/src/main/java/io/prestosql/plugin/bigquery/BigQueryMetadata.java:99:    private List<SchemaTableName> listTablesWithTypes(ConnectorSession session, Optional<String> schemaName, TableDefinition.Type... types)
presto-bigquery/src/main/java/io/prestosql/plugin/bigquery/BigQueryMetadata.java-100-    {
presto-bigquery/src/main/java/io/prestosql/plugin/bigquery/BigQueryMetadata.java-101-        if (schemaName.isPresent() && schemaName.get().equalsIgnoreCase(INFORMATION_SCHEMA)) {
presto-bigquery/src/main/java/io/prestosql/plugin/bigquery/BigQueryMetadata.java-102-            return ImmutableList.of();
presto-bigquery/src/main/java/io/prestosql/plugin/bigquery/BigQueryMetadata.java-103-        }
presto-bigquery/src/main/java/io/prestosql/plugin/bigquery/BigQueryMetadata.java-104-        Set<String> schemaNames = schemaName.map(ImmutableSet::of)
presto-bigquery/src/main/java/io/prestosql/plugin/bigquery/BigQueryMetadata.java-105-                .orElseGet(() -> ImmutableSet.copyOf(listSchemaNames(session)));
presto-bigquery/src/main/java/io/prestosql/plugin/bigquery/BigQueryMetadata.java-106-
presto-bigquery/src/main/java/io/prestosql/plugin/bigquery/BigQueryMetadata.java-107-        ImmutableList.Builder<SchemaTableName> tableNames = ImmutableList.builder();
presto-bigquery/src/main/java/io/prestosql/plugin/bigquery/BigQueryMetadata.java-108-        for (String datasetId : schemaNames) {
presto-bigquery/src/main/java/io/prestosql/plugin/bigquery/BigQueryMetadata.java:109:            for (Table table : bigQueryClient.listTables(DatasetId.of(projectId, datasetId), types)) {
presto-bigquery/src/main/java/io/prestosql/plugin/bigquery/BigQueryMetadata.java-110-                tableNames.add(new SchemaTableName(datasetId, table.getTableId().getTable()));
presto-bigquery/src/main/java/io/prestosql/plugin/bigquery/BigQueryMetadata.java-111-            }
presto-bigquery/src/main/java/io/prestosql/plugin/bigquery/BigQueryMetadata.java-112-        }
presto-bigquery/src/main/java/io/prestosql/plugin/bigquery/BigQueryMetadata.java-113-        return tableNames.build();
presto-bigquery/src/main/java/io/prestosql/plugin/bigquery/BigQueryMetadata.java-114-    }
presto-bigquery/src/main/java/io/prestosql/plugin/bigquery/BigQueryMetadata.java-115-
presto-bigquery/src/main/java/io/prestosql/plugin/bigquery/BigQueryMetadata.java-116-    <T> ImmutableList<T> collectAll(Page<T> page)
presto-bigquery/src/main/java/io/prestosql/plugin/bigquery/BigQueryMetadata.java-117-    {
presto-bigquery/src/main/java/io/prestosql/plugin/bigquery/BigQueryMetadata.java-118-        return ImmutableList.copyOf(page.iterateAll());
presto-bigquery/src/main/java/io/prestosql/plugin/bigquery/BigQueryMetadata.java-119-    }
presto-bigquery/src/main/java/io/prestosql/plugin/bigquery/BigQueryMetadata.java-120-
presto-bigquery/src/main/java/io/prestosql/plugin/bigquery/BigQueryMetadata.java-121-    @Override
presto-bigquery/src/main/java/io/prestosql/plugin/bigquery/BigQueryMetadata.java-122-    public ConnectorTableHandle getTableHandle(ConnectorSession session, SchemaTableName tableName)
presto-bigquery/src/main/java/io/prestosql/plugin/bigquery/BigQueryMetadata.java-123-    {
presto-bigquery/src/main/java/io/prestosql/plugin/bigquery/BigQueryMetadata.java-124-        log.debug("getTableHandle(session=%s, tableName=%s)", session, tableName);
presto-bigquery/src/main/java/io/prestosql/plugin/bigquery/BigQueryMetadata.java-125-        TableInfo tableInfo = getBigQueryTable(tableName);
presto-bigquery/src/main/java/io/prestosql/plugin/bigquery/BigQueryMetadata.java-126-        if (tableInfo == null) {
presto-bigquery/src/main/java/io/prestosql/plugin/bigquery/BigQueryMetadata.java-127-            log.debug("Table [%s.%s] was not found", tableName.getSchemaName(), tableName.getTableName());
presto-bigquery/src/main/java/io/prestosql/plugin/bigquery/BigQueryMetadata.java-128-            return null;
presto-bigquery/src/main/java/io/prestosql/plugin/bigquery/BigQueryMetadata.java-129-        }
presto-bigquery/src/main/java/io/prestosql/plugin/bigquery/BigQueryMetadata.java-130-        return BigQueryTableHandle.from(tableInfo);
presto-bigquery/src/main/java/io/prestosql/plugin/bigquery/BigQueryMetadata.java-131-    }
--
presto-bigquery/src/main/java/io/prestosql/plugin/bigquery/BigQueryMetadata.java:190:        for (SchemaTableName tableName : listTables(session, prefix)) {
presto-bigquery/src/main/java/io/prestosql/plugin/bigquery/BigQueryMetadata.java-191-            try {
presto-bigquery/src/main/java/io/prestosql/plugin/bigquery/BigQueryMetadata.java-192-                columns.put(tableName, getTableMetadata(session, tableName).getColumns());
presto-bigquery/src/main/java/io/prestosql/plugin/bigquery/BigQueryMetadata.java-193-            }
presto-bigquery/src/main/java/io/prestosql/plugin/bigquery/BigQueryMetadata.java-194-            catch (NotFoundException e) {
presto-bigquery/src/main/java/io/prestosql/plugin/bigquery/BigQueryMetadata.java-195-                // table disappeared during listing operation
presto-bigquery/src/main/java/io/prestosql/plugin/bigquery/BigQueryMetadata.java-196-            }
presto-bigquery/src/main/java/io/prestosql/plugin/bigquery/BigQueryMetadata.java-197-        }
presto-bigquery/src/main/java/io/prestosql/plugin/bigquery/BigQueryMetadata.java-198-        return columns.build();
presto-bigquery/src/main/java/io/prestosql/plugin/bigquery/BigQueryMetadata.java-199-    }
presto-bigquery/src/main/java/io/prestosql/plugin/bigquery/BigQueryMetadata.java-200-
presto-bigquery/src/main/java/io/prestosql/plugin/bigquery/BigQueryMetadata.java:201:    private List<SchemaTableName> listTables(ConnectorSession session, SchemaTablePrefix prefix)
presto-bigquery/src/main/java/io/prestosql/plugin/bigquery/BigQueryMetadata.java-202-    {
presto-bigquery/src/main/java/io/prestosql/plugin/bigquery/BigQueryMetadata.java-203-        if (!prefix.getTable().isPresent()) {
presto-bigquery/src/main/java/io/prestosql/plugin/bigquery/BigQueryMetadata.java:204:            return listTables(session, prefix.getSchema());
presto-bigquery/src/main/java/io/prestosql/plugin/bigquery/BigQueryMetadata.java-205-        }
presto-bigquery/src/main/java/io/prestosql/plugin/bigquery/BigQueryMetadata.java-206-        SchemaTableName tableName = prefix.toSchemaTableName();
presto-bigquery/src/main/java/io/prestosql/plugin/bigquery/BigQueryMetadata.java-207-        TableInfo tableInfo = getBigQueryTable(tableName);
presto-bigquery/src/main/java/io/prestosql/plugin/bigquery/BigQueryMetadata.java-208-        return tableInfo == null ?
presto-bigquery/src/main/java/io/prestosql/plugin/bigquery/BigQueryMetadata.java-209-                ImmutableList.of() : // table does not exist
presto-bigquery/src/main/java/io/prestosql/plugin/bigquery/BigQueryMetadata.java-210-                ImmutableList.of(tableName);
presto-bigquery/src/main/java/io/prestosql/plugin/bigquery/BigQueryMetadata.java-211-    }
presto-bigquery/src/main/java/io/prestosql/plugin/bigquery/BigQueryMetadata.java-212-
presto-bigquery/src/main/java/io/prestosql/plugin/bigquery/BigQueryMetadata.java-213-    @Override
presto-bigquery/src/main/java/io/prestosql/plugin/bigquery/BigQueryMetadata.java-214-    public boolean usesLegacyTableLayouts()
presto-bigquery/src/main/java/io/prestosql/plugin/bigquery/BigQueryMetadata.java-215-    {
presto-bigquery/src/main/java/io/prestosql/plugin/bigquery/BigQueryMetadata.java-216-        return false;
presto-bigquery/src/main/java/io/prestosql/plugin/bigquery/BigQueryMetadata.java-217-    }
presto-bigquery/src/main/java/io/prestosql/plugin/bigquery/BigQueryMetadata.java-218-
presto-bigquery/src/main/java/io/prestosql/plugin/bigquery/BigQueryMetadata.java-219-    @Override
presto-bigquery/src/main/java/io/prestosql/plugin/bigquery/BigQueryMetadata.java-220-    public ConnectorTableProperties getTableProperties(ConnectorSession session, ConnectorTableHandle table)
presto-bigquery/src/main/java/io/prestosql/plugin/bigquery/BigQueryMetadata.java-221-    {
presto-bigquery/src/main/java/io/prestosql/plugin/bigquery/BigQueryMetadata.java-222-        log.debug("getTableProperties(session=%s, prefix=%s)", session, table);

~~~

#### 8. bash

~~~
cd /testbed; sed -n 65,135p presto-main/src/main/java/io/prestosql/connector/system/TableCommentSystemTable.java; sed -n 85,170p presto-main/src/main/java/io/prestosql/testing/TestingMetadata.java; sed -n 130,330p presto-main/src/test/java/io/prestosql/connector/MockConnectorFactory.java; cat presto-main/src/main/java/io/prestosql/connector/system/jdbc/FilterUtil.java | sed -n 30,100p; ls presto-main/src/test/java/io/prestosql/connector/system presto-main/src/test/java/io/prestosql/connector/informationschema; grep -n "getMetadata(\|listTables" -r presto-main/src/main/java/io/prestosql/testing/LocalQueryRunner.java presto-testing/src/main/java presto-tests/src/main/java presto-main/src/main/java/io/prestosql/metadata/Metadata.java| head -40; ls */target -d; grep -n "listTables" -B6 presto-main/src/main/java/io/prestosql/metadata/Metadata.java
~~~

**Result 8**

~~~
exit code 0, 0.3s
    private final AccessControl accessControl;

    @Inject
    public TableCommentSystemTable(Metadata metadata, AccessControl accessControl)
    {
        this.metadata = requireNonNull(metadata, "metadata is null");
        this.accessControl = requireNonNull(accessControl, "accessControl is null");
    }

    @Override
    public Distribution getDistribution()
    {
        return SINGLE_COORDINATOR;
    }

    @Override
    public ConnectorTableMetadata getTableMetadata()
    {
        return COMMENT_TABLE;
    }

    @Override
    public RecordCursor cursor(ConnectorTransactionHandle transactionHandle, ConnectorSession connectorSession, TupleDomain<Integer> constraint)
    {
        Optional<String> catalogFilter = stringFilter(constraint, 0);
        Optional<String> schemaFilter = stringFilter(constraint, 1);
        Optional<String> tableFilter = stringFilter(constraint, 2);

        Session session = ((FullConnectorSession) connectorSession).getSession();
        Builder table = InMemoryRecordSet.builder(COMMENT_TABLE);

        for (String catalog : filter(listCatalogs(session, metadata, accessControl).keySet(), catalogFilter)) {
            QualifiedTablePrefix prefix = tablePrefix(catalog, schemaFilter, tableFilter);

            Set<SchemaTableName> names = ImmutableSet.of();
            try {
                names = listTables(session, metadata, accessControl, prefix);
            }
            catch (PrestoException e) {
                // listTables throws an exception if cannot connect the database
                LOG.debug(e, "Failed to get tables for catalog: %s", catalog);
            }

            for (SchemaTableName name : names) {
                QualifiedObjectName tableName = new QualifiedObjectName(prefix.getCatalogName(), name.getSchemaName(), name.getTableName());
                Optional<String> comment = Optional.empty();
                try {
                    comment = metadata.getTableHandle(session, tableName)
                            .map(handle -> metadata.getTableMetadata(session, handle))
                            .map(metadata -> metadata.getMetadata().getComment())
                            .get();
                }
                catch (PrestoException e) {
                    // getTableHandle may throw an exception (e.g. Cassandra connector doesn't allow case insensitive column names)
                    LOG.debug(e, "Failed to get metadata for table: %s", name);
                }
                table.addRow(prefix.getCatalogName(), name.getSchemaName(), name.getTableName(), comment.orElse(null));
            }
        }

        return table.build().cursor();
    }
}
    }

    @Override
    public ConnectorTableHandle getTableHandleForStatisticsCollection(ConnectorSession session, SchemaTableName tableName, Map<String, Object> analyzeProperties)
    {
        return getTableHandle(session, tableName);
    }

    @Override
    public ConnectorTableMetadata getTableMetadata(ConnectorSession session, ConnectorTableHandle tableHandle)
    {
        requireNonNull(tableHandle, "tableHandle is null");
        SchemaTableName tableName = getTableName(tableHandle);
        ConnectorTableMetadata tableMetadata = tables.get(tableName);
        checkArgument(tableMetadata != null, "Table '%s' does not exist", tableName);
        return tableMetadata;
    }

    @Override
    public Map<String, ColumnHandle> getColumnHandles(ConnectorSession session, ConnectorTableHandle tableHandle)
    {
        ImmutableMap.Builder<String, ColumnHandle> builder = ImmutableMap.builder();
        int index = 0;
        for (ColumnMetadata columnMetadata : getTableMetadata(session, tableHandle).getColumns()) {
            builder.put(columnMetadata.getName(), new TestingColumnHandle(columnMetadata.getName(), index, columnMetadata.getType()));
            index++;
        }
        return builder.build();
    }

    @Override
    public Map<SchemaTableName, List<ColumnMetadata>> listTableColumns(ConnectorSession session, SchemaTablePrefix prefix)
    {
        requireNonNull(prefix, "prefix is null");

        ImmutableMap.Builder<SchemaTableName, List<ColumnMetadata>> tableColumns = ImmutableMap.builder();
        for (SchemaTableName tableName : listTables(session, prefix.getSchema())) {
            ImmutableList.Builder<ColumnMetadata> columns = ImmutableList.builder();
            for (ColumnMetadata column : tables.get(tableName).getColumns()) {
                columns.add(new ColumnMetadata(column.getName(), column.getType()));
            }
            tableColumns.put(tableName, columns.build());
        }
        return tableColumns.build();
    }

    @Override
    public ColumnMetadata getColumnMetadata(ConnectorSession session, ConnectorTableHandle tableHandle, ColumnHandle columnHandle)
    {
        SchemaTableName tableName = getTableName(tableHandle);
        int columnIndex = ((TestingColumnHandle) columnHandle).getOrdinalPosition();
        return tables.get(tableName).getColumns().get(columnIndex);
    }

    @Override
    public List<SchemaTableName> listTables(ConnectorSession session, Optional<String> schemaName)
    {
        ImmutableList.Builder<SchemaTableName> builder = ImmutableList.builder();
        for (SchemaTableName tableName : tables.keySet()) {
            if (schemaName.map(tableName.getSchemaName()::equals).orElse(true)) {
                builder.add(tableName);
            }
        }
        return builder.build();
    }

    @Override
    public void renameTable(ConnectorSession session, ConnectorTableHandle tableHandle, SchemaTableName newTableName)
    {
        // TODO: use locking to do this properly
        ConnectorTableMetadata table = getTableMetadata(session, tableHandle);
        if (tables.putIfAbsent(newTableName, table) != null) {
            throw new IllegalArgumentException("Target table already exists: " + newTableName);
        }
        tables.remove(table.getTable(), table);
    }

    @Override

...[6040 characters omitted]...
                 .filter(prefix::matches)
                        .collect(toImmutableMap(table -> table, getColumns));
            }

            @Override
            public Map<SchemaTableName, ConnectorViewDefinition> getViews(ConnectorSession session, Optional<String> schemaName)
            {
                return getViews.apply(session, schemaName.map(SchemaTablePrefix::new).orElseGet(SchemaTablePrefix::new));
            }

            @Override
            public Optional<ConnectorViewDefinition> getView(ConnectorSession session, SchemaTableName viewName)
            {
                return Optional.ofNullable(getViews.apply(session, viewName.toSchemaTablePrefix()).get(viewName));
            }

            @Override
            public ConnectorInsertTableHandle beginInsert(ConnectorSession session, ConnectorTableHandle tableHandle)
            {
                return new MockConnectorInsertTableHandle();
            }

            @Override
            public Optional<ConnectorNewTableLayout> getInsertLayout(ConnectorSession session, ConnectorTableHandle tableHandle)
            {
                MockConnectorTableHandle table = (MockConnectorTableHandle) tableHandle;
                return getInsertLayout.apply(session, table.getTableName());
            }

            @Override
            public ConnectorOutputTableHandle beginCreateTable(ConnectorSession session, ConnectorTableMetadata tableMetadata, Optional<ConnectorNewTableLayout> layout)
            {
                return new MockConnectorOutputTableHandle();
            }

            @Override
            public Optional<ConnectorNewTableLayout> getNewTableLayout(ConnectorSession session, ConnectorTableMetadata tableMetadata)
            {
                return getNewTableLayout.apply(session, tableMetadata);
            }

            @Override
            public boolean usesLegacyTableLayouts()
            {
                return false;
            }

            @Override
            public ConnectorTableProperties getTableProperties(ConnectorSession session, ConnectorTableHandle table)
            {
                return new ConnectorTableProperties();
            }
        }
    }

    public static class MockConnectorTableHandle
            implements ConnectorTableHandle
    {
        private final SchemaTableName tableName;

        @JsonCreator
        public MockConnectorTableHandle(@JsonProperty SchemaTableName tableName)
        {
            this.tableName = requireNonNull(tableName, "tableName is null");
        }

        @JsonProperty
        public SchemaTableName getTableName()
        {
            return tableName;
        }

        @Override
        public boolean equals(Object o)
        {
            if (this == o) {
                return true;
            }
            if (o == null || getClass() != o.getClass()) {
                return false;
            }
            MockConnectorTableHandle other = (MockConnectorTableHandle) o;
            return Objects.equals(tableName, other.tableName);
        }

        @Override
        public int hashCode()
        {
            return Objects.hash(tableName);
        }
    {
        if (constraint.isNone()) {
            return Optional.empty();
        }

        Domain domain = constraint.getDomains().get().get(index);
        if ((domain == null) || !domain.isSingleValue()) {
            return Optional.empty();
        }

        Object value = domain.getSingleValue();
        if (value instanceof Slice) {
            return Optional.of(((Slice) value).toStringUtf8());
        }
        return Optional.empty();
    }

    public static QualifiedTablePrefix tablePrefix(String catalog, Optional<String> schema, Optional<String> table)
    {
        QualifiedTablePrefix prefix = new QualifiedTablePrefix(catalog);
        if (schema.isPresent()) {
            prefix = new QualifiedTablePrefix(catalog, schema.get());
            if (table.isPresent()) {
                prefix = new QualifiedTablePrefix(catalog, schema.get(), table.get());
            }
        }
        return prefix;
    }

    public static <T> Iterable<T> filter(Iterable<T> items, Optional<T> filter)
    {
        if (!filter.isPresent()) {
            return items;
        }
        return Iterables.filter(items, Predicates.equalTo(filter.get()));
    }

    public static <T> boolean emptyOrEquals(Optional<T> value, T other)
    {
        return !value.isPresent() || value.get().equals(other);
    }
}
ls: cannot access 'presto-main/src/test/java/io/prestosql/connector/informationschema': No such file or directory
presto-main/src/test/java/io/prestosql/connector/system:
TestSystemSplit.java
presto-main/src/main/java/io/prestosql/testing/LocalQueryRunner.java:459:    public Metadata getMetadata()
presto-main/src/main/java/io/prestosql/testing/LocalQueryRunner.java:557:    public List<QualifiedObjectName> listTables(Session session, String catalog, String schema)
presto-main/src/main/java/io/prestosql/testing/LocalQueryRunner.java:564:                        return getMetadata().listTables(transactionSession, new QualifiedTablePrefix(catalog, schema));
presto-main/src/main/java/io/prestosql/testing/LocalQueryRunner.java:580:                        return MetadataUtil.tableExists(getMetadata(), transactionSession, table);
presto-testing/src/main/java/io/prestosql/testing/AbstractTestQueries.java:2752:                getQueryRunner().getMetadata().getSessionPropertyManager(),
presto-testing/src/main/java/io/prestosql/testing/DistributedQueryRunner.java:158:        defaultSession = defaultSession.toSessionRepresentation().toSession(coordinator.getMetadata().getSessionPropertyManager(), defaultSession.getIdentity().getExtraCredentials());
presto-testing/src/main/java/io/prestosql/testing/DistributedQueryRunner.java:165:            server.getMetadata().addFunctions(AbstractTestQueries.CUSTOM_FUNCTIONS);
presto-testing/src/main/java/io/prestosql/testing/DistributedQueryRunner.java:233:            server.getMetadata().addFunctions(AbstractTestQueries.CUSTOM_FUNCTIONS);
presto-testing/src/main/java/io/prestosql/testing/DistributedQueryRunner.java:257:        SessionPropertyManager sessionPropertyManager = server.getMetadata().getSessionPropertyManager();
presto-testing/src/main/java/io/prestosql/testing/DistributedQueryRunner.java:298:    public Metadata getMetadata()
presto-testing/src/main/java/io/prestosql/testing/DistributedQueryRunner.java:300:        return coordinator.getMetadata();
presto-testing/src/main/java/io/prestosql/testing/DistributedQueryRunner.java:356:        servers.forEach(server -> server.getMetadata().addFunctions(functions));
presto-testing/src/main/java/io/prestosql/testing/DistributedQueryRunner.java:403:    public List<QualifiedObjectName> listTables(Session session, String catalog, String schema)
presto-testing/src/main/java/io/prestosql/testing/DistributedQueryRunner.java:407:            return prestoClient.listTables(session, catalog, schema);
presto-testing/src/main/java/io/prestosql/testing/AbstractTestQueryFramework.java:344:        Metadata metadata = queryRunner.getMetadata();
presto-testing/src/main/java/io/prestosql/testing/tpch/IndexedTpchConnectorFactory.java:81:            public ConnectorMetadata getMetadata(ConnectorTransactionHandle transactionHandle)
presto-testing/src/main/java/io/prestosql/testing/PlanDeterminismChecker.java:68:                    localQueryRunner.getMetadata(),
presto-testing/src/main/java/io/prestosql/testing/StandaloneQueryRunner.java:65:        server.getMetadata().addFunctions(AbstractTestQueries.CUSTOM_FUNCTIONS);
presto-testing/src/main/java/io/prestosql/testing/StandaloneQueryRunner.java:67:        SessionPropertyManager sessionPropertyManager = server.getMetadata().getSessionPropertyManager();
presto-testing/src/main/java/io/prestosql/testing/StandaloneQueryRunner.java:122:    public Metadata getMetadata()
presto-testing/src/main/java/io/prestosql/testing/StandaloneQueryRunner.java:124:        return server.getMetadata();
presto-testing/src/main/java/io/prestosql/testing/StandaloneQueryRunner.java:205:        server.getMetadata().addFunctions(functions);
presto-testing/src/main/java/io/prestosql/testing/StandaloneQueryRunner.java:222:    public List<QualifiedObjectName> listTables(Session session, String catalog, String schema)
presto-testing/src/main/java/io/prestosql/testing/StandaloneQueryRunner.java:226:            return prestoClient.listTables(session, catalog, schema);
presto-testing/src/main/java/io/prestosql/testing/AbstractTestingPrestoClient.java:165:    public List<QualifiedObjectName> listTables(Session session, String catalog, String schema)
presto-testing/src/main/java/io/prestosql/testing/AbstractTestingPrestoClient.java:170:                    return prestoServer.getMetadata().listTables(transactionSession, new QualifiedTablePrefix(catalog, schema));
presto-testing/src/main/java/io/prestosql/testing/AbstractTestingPrestoClient.java:179:                    return MetadataUtil.tableExists(prestoServer.getMetadata(), transactionSession, table);
presto-testing/src/main/java/io/prestosql/testing/AbstractTestingPrestoClient.java:197:                .map(prestoServer.getMetadata()::fromSqlType)
presto-main/src/main/java/io/prestosql/metadata/Metadata.java:121:    List<QualifiedObjectName> listTables(Session session, QualifiedTablePrefix prefix);
presto-array/target
presto-client/target
presto-geospatial-toolkit/target
presto-main/target
presto-matching/target
presto-memory-context/target
presto-parser/target
presto-plugin-toolkit/target
presto-product-tests-launcher/target
presto-spi/target
presto-tpch/target
115-     */
116-    TableStatistics getTableStatistics(Session session, TableHandle tableHandle, Constraint constraint);
117-
118-    /**
119-     * Get the names that match the specified table prefix (never null).
120-     */
121:    List<QualifiedObjectName> listTables(Session session, QualifiedTablePrefix prefix);

~~~

#### 9. bash

~~~
cd /testbed; grep -n "TABLE_NAME\|getTables(\|VIEW" -B2 -A8 presto-jdbc/src/test/java/io/prestosql/jdbc/TestPrestoDatabaseMetaData.java 2>/dev/null | head -60; grep -n "getTables(\|getTableTypes" -A14 presto-jdbc/src/test/java/io/prestosql/jdbc/TestPrestoDriver.java | head -120; grep -n "createView\|create view\|blackhole" -ri presto-jdbc/src/test/java | head; ls /root/.m2/repository/io | head -50; ls /testbed | head -100 | tr '\n' ' '
~~~

**Result 9**

~~~
exit code 0, 0.2s
119-                statement.execute("CREATE SCHEMA default");
120-                statement.execute("CREATE TABLE default.test_table (a varchar)");
121:                statement.execute("CREATE VIEW default.test_view AS SELECT * FROM hive.default.test_table");
122-            }
123-        }
124-    }
125-
126-    @AfterClass(alwaysRun = true)
127-    public void tearDownServer()
128-            throws Exception
129-    {
--
351-    {
352-        try (Connection connection = createConnection()) {
353:            try (ResultSet rs = connection.getMetaData().getTables(null, null, null, null)) {
354-                assertTableMetadata(rs);
355-
356-                Set<List<Object>> rows = ImmutableSet.copyOf(readRows(rs));
357-                assertTrue(rows.contains(getTablesRow("information_schema", "tables")));
358-                assertTrue(rows.contains(getTablesRow("information_schema", "schemata")));
359-            }
360-        }
361-
362-        try (Connection connection = createConnection()) {
363:            try (ResultSet rs = connection.getMetaData().getTables(TEST_CATALOG, null, null, null)) {
364-                assertTableMetadata(rs);
365-
366-                Set<List<Object>> rows = ImmutableSet.copyOf(readRows(rs));
367-                assertTrue(rows.contains(getTablesRow("information_schema", "tables")));
368-                assertTrue(rows.contains(getTablesRow("information_schema", "schemata")));
369-            }
370-        }
371-
372-        // no tables have an empty catalog
373-        try (Connection connection = createConnection()) {
374:            try (ResultSet rs = connection.getMetaData().getTables("", null, null, null)) {
375-                assertTableMetadata(rs);
376-                assertEquals(readRows(rs).size(), 0);
377-            }
378-        }
379-
380-        try (Connection connection = createConnection()) {
381:            try (ResultSet rs = connection.getMetaData().getTables(TEST_CATALOG, "information_schema", null, null)) {
382-                assertTableMetadata(rs);
383-
384-                Set<List<Object>> rows = ImmutableSet.copyOf(readRows(rs));
385-                assertTrue(rows.contains(getTablesRow("information_schema", "tables")));
386-                assertTrue(rows.contains(getTablesRow("information_schema", "schemata")));
387-            }
388-        }
389-
390-        // no tables have an empty schema
391-        try (Connection connection = createConnection()) {
392:            try (ResultSet rs = connection.getMetaData().getTables(TEST_CATALOG, "", null, null)) {
393-                assertTableMetadata(rs);
394-                assertEquals(readRows(rs).size(), 0);
395-            }
396-        }
397-
398-        try (Connection connection = createConnection()) {
presto-jdbc/src/test/java/io/prestosql/jdbc/TestJdbcPreparedStatement.java:20:import io.prestosql.plugin.blackhole.BlackHolePlugin;
presto-jdbc/src/test/java/io/prestosql/jdbc/TestJdbcPreparedStatement.java:69:        server.installPlugin(new BlackHolePlugin());
presto-jdbc/src/test/java/io/prestosql/jdbc/TestJdbcPreparedStatement.java:70:        server.createCatalog("blackhole", "blackhole");
presto-jdbc/src/test/java/io/prestosql/jdbc/TestJdbcPreparedStatement.java:75:            statement.executeUpdate("CREATE SCHEMA blackhole.blackhole");
presto-jdbc/src/test/java/io/prestosql/jdbc/TestJdbcPreparedStatement.java:115:        try (Connection connection = createConnection("blackhole", "blackhole")) {
presto-jdbc/src/test/java/io/prestosql/jdbc/TestJdbcPreparedStatement.java:133:                    assertEquals(metadata.getCatalogName(i), "blackhole");
presto-jdbc/src/test/java/io/prestosql/jdbc/TestJdbcPreparedStatement.java:134:                    assertEquals(metadata.getSchemaName(i), "blackhole");
presto-jdbc/src/test/java/io/prestosql/jdbc/TestJdbcPreparedStatement.java:231:        try (Connection connection = createConnection("blackhole", "blackhole")) {
presto-jdbc/src/test/java/io/prestosql/jdbc/TestPrestoDriver.java:21:import io.prestosql.plugin.blackhole.BlackHolePlugin;
presto-jdbc/src/test/java/io/prestosql/jdbc/TestPrestoDriver.java:96:        server.installPlugin(new BlackHolePlugin());
airlift
grpc
jsonwebtoken
netty
prestosql
takari
CONTRIBUTING.md LICENSE README.md bin docker mvnw pom.xml presto-accumulo presto-array presto-atop presto-base-jdbc presto-benchmark presto-benchmark-driver presto-benchto-benchmarks presto-bigquery presto-blackhole presto-cassandra presto-cli presto-client presto-docs presto-elasticsearch presto-example-http presto-geospatial presto-geospatial-toolkit presto-google-sheets presto-hive presto-hive-hadoop2 presto-iceberg presto-jdbc presto-jmx presto-kafka presto-kinesis presto-kudu presto-local-file presto-main presto-matching presto-memory presto-memory-context presto-memsql presto-ml presto-mongodb presto-mysql presto-noop presto-orc presto-parquet presto-parser presto-password-authenticators presto-phoenix presto-plugin-toolkit presto-postgresql presto-product-tests presto-product-tests-launcher presto-proxy presto-raptor-legacy presto-rcfile presto-record-decoder presto-redis presto-redshift presto-resource-group-managers presto-server presto-server-rpm presto-session-property-managers presto-spi presto-sqlserver presto-teradata-functions presto-testing presto-testing-server-launcher presto-tests presto-thrift presto-thrift-api presto-thrift-testing-server presto-tpcds presto-tpch presto-verifier src
~~~

#### 10. bash

~~~
cd /testbed; sed -n 55,110p presto-raptor-legacy/src/main/java/io/prestosql/plugin/raptor/legacy/metadata/MetadataDao.java; grep -n "getTableNames\|getViewNames" -A18 presto-accumulo/src/main/java/io/prestosql/plugin/accumulo/{AccumuloClient,metadata/ZooKeeperMetadataManager}.java | grep -v import | head -90; grep -n "getComment" -B2 -A3 presto-spi/src/main/java/io/prestosql/spi/connector/ConnectorViewDefinition.java; grep -rln "table_comments\|TableCommentSystemTable" --include=*.java --include=*.sql --include=*.md --include=*.rst .; F=$(find . -name CountingMockConnector.java -o -name TestInformationSchemaConnector.java); echo $F; sed -n 50,400p $F
~~~

**Result 10**

~~~
exit code 0, 0.5s
    @SqlQuery(TABLE_COLUMN_SELECT +
            "WHERE t.table_id = :tableId\n" +
            "  AND c.column_id = :columnId\n" +
            "ORDER BY c.ordinal_position\n")
    TableColumn getTableColumn(
            @Bind("tableId") long tableId,
            @Bind("columnId") long columnId);

    @SqlQuery("SELECT schema_name, table_name\n" +
            "FROM tables\n" +
            "WHERE (schema_name = :schemaName OR :schemaName IS NULL)")
    @Mapper(SchemaTableNameMapper.class)
    List<SchemaTableName> listTables(
            @Bind("schemaName") String schemaName);

    @SqlQuery("SELECT DISTINCT schema_name FROM tables")
    List<String> listSchemaNames();

    @SqlQuery(TABLE_COLUMN_SELECT +
            "WHERE (schema_name = :schemaName OR :schemaName IS NULL)\n" +
            "  AND (table_name = :tableName OR :tableName IS NULL)\n" +
            "ORDER BY schema_name, table_name, ordinal_position")
    List<TableColumn> listTableColumns(
            @Bind("schemaName") String schemaName,
            @Bind("tableName") String tableName);

    @SqlQuery(TABLE_COLUMN_SELECT +
            "WHERE t.table_id = :tableId\n" +
            "ORDER BY c.ordinal_position")
    List<TableColumn> listTableColumns(@Bind("tableId") long tableId);

    @SqlQuery(TABLE_COLUMN_SELECT +
            "WHERE t.table_id = :tableId\n" +
            "  AND c.sort_ordinal_position IS NOT NULL\n" +
            "ORDER BY c.sort_ordinal_position")
    List<TableColumn> listSortColumns(@Bind("tableId") long tableId);

    @SqlQuery(TABLE_COLUMN_SELECT +
            "WHERE t.table_id = :tableId\n" +
            "  AND c.bucket_ordinal_position IS NOT NULL\n" +
            "ORDER BY c.bucket_ordinal_position")
    List<TableColumn> listBucketColumns(@Bind("tableId") long tableId);

    @SqlQuery("SELECT schema_name, table_name, data\n" +
            "FROM views\n" +
            "WHERE (schema_name = :schemaName OR :schemaName IS NULL)")
    @Mapper(SchemaTableNameMapper.class)
    List<SchemaTableName> listViews(
            @Bind("schemaName") String schemaName);

    @SqlQuery("SELECT schema_name, table_name, data\n" +
            "FROM views\n" +
            "WHERE (schema_name = :schemaName OR :schemaName IS NULL)\n" +
            "  AND (table_name = :tableName OR :tableName IS NULL)\n" +
            "ORDER BY schema_name, table_name\n")
    @Mapper(ViewResult.Mapper.class)
presto-accumulo/src/main/java/io/prestosql/plugin/accumulo/AccumuloClient.java:543:            if (getViewNames(viewName.getSchemaName()).contains(viewName.getTableName())) {
presto-accumulo/src/main/java/io/prestosql/plugin/accumulo/AccumuloClient.java-544-                throw new PrestoException(ALREADY_EXISTS, "View already exists");
presto-accumulo/src/main/java/io/prestosql/plugin/accumulo/AccumuloClient.java-545-            }
presto-accumulo/src/main/java/io/prestosql/plugin/accumulo/AccumuloClient.java-546-
presto-accumulo/src/main/java/io/prestosql/plugin/accumulo/AccumuloClient.java:547:            if (getTableNames(viewName.getSchemaName()).contains(viewName.getTableName())) {
presto-accumulo/src/main/java/io/prestosql/plugin/accumulo/AccumuloClient.java-548-                throw new PrestoException(ALREADY_EXISTS, "View already exists as data table");
presto-accumulo/src/main/java/io/prestosql/plugin/accumulo/AccumuloClient.java-549-            }
presto-accumulo/src/main/java/io/prestosql/plugin/accumulo/AccumuloClient.java-550-        }
presto-accumulo/src/main/java/io/prestosql/plugin/accumulo/AccumuloClient.java-551-
presto-accumulo/src/main/java/io/prestosql/plugin/accumulo/AccumuloClient.java-552-        metaManager.createViewMetadata(new AccumuloView(viewName.getSchemaName(), viewName.getTableName(), viewData));
presto-accumulo/src/main/java/io/prestosql/plugin/accumulo/AccumuloClient.java-553-    }
presto-accumulo/src/main/java/io/prestosql/plugin/accumulo/AccumuloClient.java-554-
presto-accumulo/src/main/java/io/prestosql/plugin/accumulo/AccumuloClient.java-555-    public void createOrReplaceView(SchemaTableName viewName, String viewData)
presto-accumulo/src/main/java/io/prestosql/plugin/accumulo/AccumuloClient.java-556-    {
presto-accumulo/src/main/java/io/prestosql/plugin/accumulo/AccumuloClient.java-557-        if (getView(viewName) != null) {
presto-accumulo/src/main/java/io/prestosql/plugin/accumulo/AccumuloClient.java-558-            metaManager.deleteViewMetadata(viewName);
presto-accumulo/src/main/java/io/prestosql/plugin/accumulo/AccumuloClient.java-559-        }
presto-accumulo/src/main/java/io/prestosql/plugin/accumulo/AccumuloClient.java-560-
presto-accumulo/src/main/java/io/prestosql/plugin/accumulo/AccumuloClient.java-561-        metaManager.createViewMetadata(new AccumuloView(viewName.getSchemaName(), viewName.getTableName(), viewData));
presto-accumulo/src/main/java/io/prestosql/plugin/accumulo/AccumuloClient.java-562-    }
presto-accumulo/src/main/java/io/prestosql/plugin/accumulo/AccumuloClient.java-563-
presto-accumulo/src/main/java/io/prestosql/plugin/accumulo/AccumuloClient.java-564-    public void dropView(SchemaTableName viewName)
presto-accumulo/src/main/java/io/prestosql/plugin/accumulo/AccumuloClient.java-565-    {
--
presto-accumulo/src/main/java/io/prestosql/plugin/accumulo/AccumuloClient.java:613:    public Set<String> getTableNames(String schema)
presto-accumulo/src/main/java/io/prestosql/plugin/accumulo/AccumuloClient.java-614-    {
presto-accumulo/src/main/java/io/prestosql/plugin/accumulo/AccumuloClient.java-615-        requireNonNull(schema, "schema is null");
presto-accumulo/src/main/java/io/prestosql/plugin/accumulo/AccumuloClient.java:616:        return metaManager.getTableNames(schema);
presto-accumulo/src/main/java/io/prestosql/plugin/accumulo/AccumuloClient.java-617-    }
presto-accumulo/src/main/java/io/prestosql/plugin/accumulo/AccumuloClient.java-618-
presto-accumulo/src/main/java/io/prestosql/plugin/accumulo/AccumuloClient.java-619-    public AccumuloTable getTable(Sche
...[14031 characters omitted]...
taCalls(
                "SELECT count(*) from test_catalog.information_schema.tables WHERE table_schema LIKE 'test_sch_ma1'",
                "VALUES 10000",
                new MetadataCallsCount()
                        .withListSchemasCount(1)
                        .withListTablesCount(1));
        assertMetadataCalls(
                "SELECT count(*) from test_catalog.information_schema.tables WHERE table_schema LIKE 'test_sch_ma1' AND table_schema IN ('test_schema1', 'test_schema2')",
                "VALUES 10000",
                new MetadataCallsCount()
                        .withListTablesCount(2));
        assertMetadataCalls(
                "SELECT count(*) from test_catalog.information_schema.tables WHERE table_name = 'test_table1'",
                "VALUES 2",
                new MetadataCallsCount()
                        .withListSchemasCount(3));
        assertMetadataCalls(
                "SELECT count(*) from test_catalog.information_schema.tables WHERE table_name LIKE 'test_t_ble1'",
                "VALUES 2",
                new MetadataCallsCount()
                        .withListSchemasCount(1)
                        .withListTablesCount(3));
        assertMetadataCalls(
                "SELECT count(*) from test_catalog.information_schema.tables WHERE table_name LIKE 'test_t_ble1' AND table_name IN ('test_table1', 'test_table2')",
                "VALUES 2",
                new MetadataCallsCount()
                        .withListSchemasCount(1));
        assertMetadataCalls(
                "SELECT count(*) from test_catalog.information_schema.columns WHERE table_schema = 'test_schema1' AND table_name = 'test_table1'",
                "VALUES 100",
                new MetadataCallsCount()
                        .withListTablesCount(1)
                        .withGetColumnsCount(1));
        assertNoMetadataCalls("SELECT count(*) from test_catalog.information_schema.columns WHERE table_catalog = 'wrong'", "VALUES 0");
        assertMetadataCalls(
                "SELECT count(*) from test_catalog.information_schema.columns WHERE table_catalog = 'test_catalog' AND table_schema = 'table_schema1' AND table_name = 'test_table1'",
                "VALUES 0",
                new MetadataCallsCount()
                        .withListTablesCount(1));
        assertMetadataCalls(
                "SELECT count(*) from test_catalog.information_schema.columns WHERE table_catalog IN ('wrong', 'test_catalog') AND table_schema = 'table_schema1' AND table_name = 'test_table1'",
                "VALUES 0",
                new MetadataCallsCount()
                        .withListTablesCount(1));
        assertMetadataCalls(
                "SELECT count(*) FROM (SELECT * from test_catalog.information_schema.columns LIMIT 1)",
                "VALUES 1",
                new MetadataCallsCount()
                        .withListSchemasCount(1)
                        .withListTablesCount(1)
                        .withGetColumnsCount(0));
        assertMetadataCalls(
                "SELECT count(*) FROM (SELECT * from test_catalog.information_schema.columns LIMIT 10000)",
                "VALUES 10000",
                new MetadataCallsCount()
                        .withListSchemasCount(1)
                        .withListTablesCount(2)
                        .withGetColumnsCount(10000));
        assertNoMetadataCalls("SELECT count(*) from test_catalog.information_schema.tables WHERE table_schema = ''", "VALUES 0");
    }

    @Test
    public void testInformationForEmptyNames()
    {
        assertNoTableScan("SELECT count(*) from test_catalog.information_schema.tables WHERE table_schema = ''");
        assertNoTableScan("SELECT count(*) from test_catalog.information_schema.tables WHERE table_name = ''");
    }

    @Override
    protected DistributedQueryRunner createQueryRunner()
            throws Exception
    {
        Session session = testSessionBuilder().build();
        DistributedQueryRunner queryRunner = DistributedQueryRunner.builder(session)
                .setNodeCount(1)
                .build();
        try {
            queryRunner.installPlugin(new TpchPlugin());
            queryRunner.createCatalog("tpch", "tpch");

            queryRunner.installPlugin(new Plugin()
            {
                @Override
                public Iterable<ConnectorFactory> getConnectorFactories()
                {
                    List<SchemaTableName> tablesTestSchema1 = IntStream.range(0, 10000)
                            .mapToObj(i -> new SchemaTableName("test_schema1", "test_table" + i))
                            .collect(toImmutableList());
                    List<SchemaTableName> tablesTestSchema2 = IntStream.range(0, 20000)
                            .mapToObj(i -> new SchemaTableName("test_schema2", "test_table" + i))
                            .collect(toImmutableList());
                    MockConnectorFactory mockConnectorFactory = MockConnectorFactory.builder()
                            .withListSchemaNames(connectorSession -> {
                                LIST_SCHEMAS_CALLS_COUNTER.incrementAndGet();
                                return ImmutableList.of("test_schema1", "test_schema2");
                            })
                            .withListTables((connectorSession, schemaName) -> {
                                LIST_TABLES_CALLS_COUNTER.incrementAndGet();
                                if (schemaName.equals("test_schema1")) {
                                    return tablesTestSchema1;
                                }
                                if (schemaName.equals("test_schema2")) {
                                    return tablesTestSchema2;
                                }
                                return ImmutableList.of();
                            })
                            .withGetColumns(schemaTableName -> {
                                GET_COLUMNS_CALLS_COUNTER.incrementAndGet();
                                return defaultGetColumns().apply(schemaTableName);
                            })
                            .build();
                    return ImmutableList.of(mockConnectorFactory);
                }
            });
            queryRunner.createCatalog("test_catalog", "mock", ImmutableMap.of());
            return queryRunner;
        }
        catch (Exception e) {
            queryRunner.close();
            throw e;
        }
    }

    private void assertNoMetadataCalls(String actualSql, String expectedSql)
    {
        assertMetadataCalls(actualSql, expectedSql, new MetadataCallsCount());
    }

    private void assertMetadataCalls(String actualSql, String expectedSql, MetadataCallsCount expectedMetadataCallsCount)
    {
        long listSchemasCallsCountBefore = LIST_SCHEMAS_CALLS_COUNTER.get();
        long listTablesCallsCountBefore = LIST_TABLES_CALLS_COUNTER.get();
        long getColumnsCallsCountBefore = GET_COLUMNS_CALLS_COUNTER.get();
        assertQuery(actualSql, expectedSql);
        MetadataCallsCount actualMetadataCallsCount = new MetadataCallsCount()
                .withListSchemasCount(LIST_SCHEMAS_CALLS_COUNTER.get() - listSchemasCallsCountBefore)
                .withListTablesCount(LIST_TABLES_CALLS_COUNTER.get() - listTablesCallsCountBefore)
                .withGetColumnsCount(GET_COLUMNS_CALLS_COUNTER.get() - getColumnsCallsCountBefore);

        assertEquals(actualMetadataCallsCount, expectedMetadataCallsCount);
    }

    private void assertNoTableScan(String query)
    {
        assertFalse(searchFrom(getQueryRunner().createPlan(getSession(), query, WarningCollector.NOOP).getRoot())
                        .where(TableScanNode.class::isInstance)
                        .findFirst()
                        .isPresent(),
                "TableScanNode was not expected");
    }

    private static class MetadataCallsCount
    {
        private final long listSchemasCount;
        private final long listTablesCount;
        private final long getColumnsCount;

        private MetadataCallsCount()
        {
            this(0, 0, 0);
        }

        private MetadataCallsCount(long listSchemasCount, long listTablesCount, long getColumnsCount)
        {
            this.listSchemasCount = listSchemasCount;
            this.listTablesCount = listTablesCount;
            this.getColumnsCount = getColumnsCount;
        }

        public MetadataCallsCount withListSchemasCount(long listSchemasCount)
        {
            return new MetadataCallsCount(listSchemasCount, listTablesCount, getColumnsCount);
        }

        public MetadataCallsCount withListTablesCount(long listTablesCount)
        {
            return new MetadataCallsCount(listSchemasCount, listTablesCount, getColumnsCount);
        }

        public MetadataCallsCount withGetColumnsCount(long getColumnsCount)
        {
            return new MetadataCallsCount(listSchemasCount, listTablesCount, getColumnsCount);
        }

        @Override
        public boolean equals(Object o)
        {
            if (this == o) {
                return true;
            }
            if (o == null || getClass() != o.getClass()) {
                return false;
            }
            MetadataCallsCount that = (MetadataCallsCount) o;
            return listSchemasCount == that.listSchemasCount &&
                    listTablesCount == that.listTablesCount &&
                    getColumnsCount == that.getColumnsCount;
        }

        @Override
        public int hashCode()
        {
            return Objects.hash(listSchemasCount, listTablesCount, getColumnsCount);
        }

        @Override
        public String toString()
        {
            return toStringHelper(this)
                    .add("listSchemasCount", listSchemasCount)
                    .add("listTablesCount", listTablesCount)
                    .add("getColumnsCount", getColumnsCount)
                    .toString();
        }
    }
}

~~~

#### 11. bash

~~~
{
 "command": "cd /testbed; ls presto-*/src/test/java/io/prestosql/connector/system presto-tests/src/test/java/io/prestosql/tests | head -80; ls ~/.m2/repository/org/testng ~/.m2/repository/org/assertj ~/.m2/repository/com/h2database ~/.m2/repository/org/apache/maven/plugins 2>&1; ls presto-main/target presto-spi/target; (time timeout 280 mvn -o -q -pl presto-memory -am test -DfailIfNoTests=false -Dtest=TestMemoryMetadata -Dair.check.skip-all) 2>&1 | tail -30",
 "timeout_s": 300
}
~~~

**Result 11**

~~~
exit code 0, 15.8s
presto-main/src/test/java/io/prestosql/connector/system:
TestSystemSplit.java

presto-tests/src/test/java/io/prestosql/connector/system:
TestKillQuery.java
TestSystemConnector.java

presto-tests/src/test/java/io/prestosql/tests:
AbstractTestEngineOnlyQueries.java
TestAggregations.java
TestDictionaryAggregation.java
TestDistributedEngineOnlyQueries.java
TestDistributedQueriesIndexed.java
TestDistributedQueriesNoHashGeneration.java
TestDistributedSpilledQueries.java
TestGracefulShutdown.java
TestInformationSchemaConnector.java
TestJoinQueries.java
TestLateMaterializationQueries.java
TestLocalEngineOnlyQueries.java
TestLocalQueries.java
TestLocalQueryRunner.java
TestMetadataManager.java
TestMinWorkerRequirement.java
TestNonIterativeDistributedQueries.java
TestOptimizeMixedDistinctAggregations.java
TestOrderByQueries.java
TestProcedureCall.java
TestProcedureCreation.java
TestQueryManager.java
TestQueryPlanDeterminism.java
TestQuerySpillLimits.java
TestSpilledAggregations.java
TestSpilledJoinQueries.java
TestSpilledOrderByQueries.java
TestSpilledWindowQueries.java
TestTpchDistributedQueries.java
TestTpchDistributedStats.java
TestTpchLocalStats.java
TestVerifyPrestoTestsTestSetup.java
TestWindowQueries.java
tpch
/root/.m2/repository/com/h2database:
h2

/root/.m2/repository/org/apache/maven/plugins:
maven-checkstyle-plugin
maven-compiler-plugin
maven-dependency-plugin
maven-enforcer-plugin
maven-plugins
maven-resources-plugin
maven-surefire-plugin

/root/.m2/repository/org/assertj:
assertj-core
assertj-parent-pom

/root/.m2/repository/org/testng:
testng
presto-main/target:
classes
generated-sources
generated-test-sources
maven-status
surefire-reports
test-classes

presto-spi/target:
classes
generated-sources
generated-test-sources
maven-status
test-classes
[ERROR] Failed to execute goal on project presto-testing: Could not resolve dependencies for project io.prestosql:presto-testing:jar:332-SNAPSHOT
[ERROR] dependency: org.jdbi:jdbi3-core:jar:3.4.0 (compile)
[ERROR] 	Cannot access central (https://repo.maven.apache.org/maven2) in offline mode and the artifact org.jdbi:jdbi3-core:jar:3.4.0 has not been downloaded from it before.
[ERROR]
[ERROR] -> [Help 1]
[ERROR]
[ERROR] To see the full stack trace of the errors, re-run Maven with the -e switch.
[ERROR] Re-run Maven using the -X switch to enable full debug logging.
[ERROR]
[ERROR] For more information about the errors and possible solutions, please read the following articles:
[ERROR] [Help 1] http://cwiki.apache.org/confluence/display/MAVEN/DependencyResolutionException
[ERROR]
[ERROR] After correcting the problems, you can resume the build with the command
[ERROR]   mvn <args> -rf :presto-testing

real	0m15.587s
user	0m25.833s
sys	0m2.677s

~~~

#### 12. bash

~~~
cd /testbed; grep -rln "org.jdbi" --include=*.java . | head; grep -n "jdbi" -B2 -A4 presto-testing/pom.xml presto-memory/pom.xml; grep -n "JdbcTable\|SystemTable" presto-main/src/main/java/io/prestosql/testing/LocalQueryRunner.java; sed -n 830,900p presto-testing/src/main/java/io/prestosql/testing/AbstractTestDistributedQueries.java; sed -n 14,75p presto-memory/src/test/java/io/prestosql/plugin/memory/TestMemorySmoke.java; sed -n 14,140p presto-tests/src/test/java/io/prestosql/connector/system/TestSystemConnector.java; grep -n "Comment" -r presto-spi/src/main/java/io/prestosql/spi/connector/ConnectorViewDefinition.java; sed -n 14,50p presto-main/src/main/java/io/prestosql/connector/system/TableCommentSystemTable.java
~~~

**Result 12**

~~~
exit code 0, 0.4s
./presto-verifier/src/main/java/io/prestosql/verifier/QueryPairMapper.java
./presto-verifier/src/main/java/io/prestosql/verifier/VerifierDao.java
./presto-verifier/src/main/java/io/prestosql/verifier/VerifyCommand.java
./presto-verifier/src/test/java/io/prestosql/verifier/TestShadowing.java
./presto-verifier/src/test/java/io/prestosql/verifier/TestVerifierRewriteQueries.java
./presto-session-property-managers/src/main/java/io/prestosql/plugin/session/db/SessionPropertiesDao.java
./presto-session-property-managers/src/main/java/io/prestosql/plugin/session/db/SessionPropertiesDaoProvider.java
./presto-session-property-managers/src/main/java/io/prestosql/plugin/session/SessionMatchSpec.java
./presto-session-property-managers/src/test/java/io/prestosql/plugin/session/db/TestDbSessionPropertyManagerIntegration.java
./presto-testing/src/main/java/io/prestosql/testing/H2QueryRunner.java
presto-testing/pom.xml-114-
presto-testing/pom.xml-115-        <dependency>
presto-testing/pom.xml:116:            <groupId>org.jdbi</groupId>
presto-testing/pom.xml:117:            <artifactId>jdbi3-core</artifactId>
presto-testing/pom.xml-118-        </dependency>
presto-testing/pom.xml-119-
presto-testing/pom.xml-120-        <dependency>
presto-testing/pom.xml-121-            <groupId>org.weakref</groupId>
28:import io.prestosql.connector.system.AnalyzePropertiesSystemTable;
29:import io.prestosql.connector.system.CatalogSystemTable;
30:import io.prestosql.connector.system.ColumnPropertiesSystemTable;
33:import io.prestosql.connector.system.NodeSystemTable;
34:import io.prestosql.connector.system.SchemaPropertiesSystemTable;
35:import io.prestosql.connector.system.TableCommentSystemTable;
36:import io.prestosql.connector.system.TablePropertiesSystemTable;
37:import io.prestosql.connector.system.TransactionsSystemTable;
351:                new NodeSystemTable(nodeManager),
352:                new CatalogSystemTable(metadata, accessControl),
353:                new TableCommentSystemTable(metadata, accessControl),
354:                new SchemaPropertiesSystemTable(transactionManager, metadata),
355:                new TablePropertiesSystemTable(transactionManager, metadata),
356:                new ColumnPropertiesSystemTable(transactionManager, metadata),
357:                new AnalyzePropertiesSystemTable(transactionManager, metadata),
358:                new TransactionsSystemTable(metadata, transactionManager)),
        actual = computeActual(format(
                "SELECT table_name, view_definition FROM information_schema.views WHERE table_schema = '%s'",
                getSession().getSchema().get()));

        expected = resultBuilder(getSession(), actual.getTypes())
                .row("meta_test_view", formatSqlText(query))
                .build();

        assertContains(actual, expected);

        // test SHOW COLUMNS
        actual = computeActual("SHOW COLUMNS FROM meta_test_view");

        expected = resultBuilder(getSession(), VARCHAR, VARCHAR, VARCHAR, VARCHAR)
                .row("x", "bigint", "", "")
                .row("y", "varchar(3)", "", "")
                .build();

        assertEquals(actual, expected);

        // test SHOW CREATE VIEW
        String expectedSql = formatSqlText(format(
                "CREATE VIEW %s.%s.%s AS %s",
                getSession().getCatalog().get(),
                getSession().getSchema().get(),
                "meta_test_view",
                query)).trim();

        actual = computeActual("SHOW CREATE VIEW meta_test_view");

        assertEquals(getOnlyElement(actual.getOnlyColumnAsSet()), expectedSql);

        actual = computeActual(format("SHOW CREATE VIEW %s.%s.meta_test_view", getSession().getCatalog().get(), getSession().getSchema().get()));

        assertEquals(getOnlyElement(actual.getOnlyColumnAsSet()), expectedSql);

        assertUpdate("DROP VIEW meta_test_view");
    }

    @Test
    public void testShowCreateView()
    {
        skipTestUnless(supportsViews());
        checkState(getSession().getCatalog().isPresent(), "catalog is not set");
        checkState(getSession().getSchema().isPresent(), "schema is not set");

        String viewName = "test_show_create_view";
        assertUpdate("DROP VIEW IF EXISTS " + viewName);
        String ddl = format(
                "CREATE VIEW %s.%s.%s AS\n" +
                        "SELECT *\n" +
                        "FROM\n" +
                        "  (\n" +
                        " VALUES \n" +
                        "     ROW (1, 'one')\n" +
                        "   , ROW (2, 't')\n" +
                        ")  t (col1, col2)",
                getSession().getCatalog().get(),
                getSession().getSchema().get(),
                viewName);
        assertUpdate(ddl);

        assertEquals(computeActual("SHOW CREATE VIEW " + viewName).getOnlyValue(), ddl);

        assertUpdate("DROP VIEW " + viewName);
    }

    @Test
    public void testQueryLoggingCount()
    {
        QueryManager queryManager = ((DistributedQueryRunner) getQueryRunner()).getCoordinator().getQueryManager();
package io.prestosql.plugin.memory;

import com.google.common.collect.ImmutableSet;
import io.prestosql.Session;
import io.prestosql.execution.QueryStats;
import io.prestosql.metadata.QualifiedObjectName;
import io.prestosql.operator.OperatorStats;
import io.prestosql.sql.analyzer.FeaturesConfig;
import io.prestosql.testing.AbstractTestQueryFramework;
import io.prestosql.testing.DistributedQueryRunner;
import io.prestosql.testing.MaterializedResult;
import io.prestosql.testing.MaterializedRow;
import io.prestosql.testing.QueryRunner;
import io.prestosql.testing.ResultWithQueryId;
import org.intellij.lang.annotations.Language;
import org.testng.annotations.Test;

import java.util.List;
import java.util.Set;

import static com.google.common.collect.ImmutableSet.toImmutableSet;
import static io.prestosql.SystemSessionProperties.ENABLE_DYNAMIC_FILTERING;
import static io.prestosql.SystemSessionProperties.JOIN_DISTRIBUTION_TYPE;
import static io.prestosql.SystemSessionProperties.JOIN_REORDERING_STRATEGY;
import static io.prestosql.testing.assertions.Assert.assertEquals;
import static java.lang.String.format;
import static org.testng.Assert.assertTrue;

@Test(singleThreaded = true)
public class TestMemorySmoke
        extends AbstractTestQueryFramework
{
    @Override
    protected QueryRunner createQueryRunner()
            throws Exception
    {
        return MemoryQueryRunner.createQueryRunner();
    }

    @Test
    public void testCreateAndDropTable()
    {
        int tablesBeforeCreate = listMemoryTables().size();
        assertUpdate("CREATE TABLE test AS SELECT * FROM tpch.tiny.nation", "SELECT count(*) FROM nation");
        assertEquals(listMemoryTables().size(), tablesBeforeCreate + 1);

        assertUpdate("DROP TABLE test");
        assertEquals(listMemoryTables().size(), tablesBeforeCreate);
    }

    // it has to be RuntimeException as FailureInfo$FailureException is private
    @Test(expectedExceptions = RuntimeException.class, expectedExceptionsMessageRegExp = "line 1:1: Destination table 'memory.default.nation' already exists")
    public void testCreateTableWhenTableIsAlreadyCreated()
    {
        @Language("SQL") String createTableSql = "CREATE TABLE nation AS SELECT * FROM tpch.tiny.nation";
        assertUpdate(createTableSql);
    }

    @Test
    public void testSelect()
    {
        assertUpdate("CREATE TABLE test_select AS SELECT * FROM tpch.tiny.nation", "SELECT count(*) FROM nation");
package io.prestosql.connector.system;

import com.google.common.collect.ImmutableList;
import com.google.common.collect.ImmutableMap;
import com.google.common.util.concurrent.SettableFuture;
import io.airlift.units.Duration;
import io.prestosql.Session;
import io.prestosql.connector.MockConnectorFactory;
import io.prestosql.spi.Plugin;
import io.prestosql.spi.connector.ColumnMetadata;
import io.prestosql.spi.connector.ConnectorFactory;
import io.prestosql.spi.connector.SchemaTableName;
import io.prestosql.testing.AbstractTestQueryFramework;
import io.prestosql.testing.DistributedQueryRunner;
import io.prestosql.testing.QueryRunner;
import org.testng.annotations.AfterClass;
import org.testng.annotations.BeforeMethod;
import org.testng.annotations.Test;

import java.util.List;
import java.util.Optional;
import java.util.concurrent.ExecutionException;
import java.util.concurrent.ExecutorService;
import java.util.concurrent.Executors;
import java.util.concurrent.Future;
import java.util.concurrent.atomic.AtomicLong;
import java.util.function.Function;

import static com.google.common.collect.MoreCollectors.toOptional;
import static io.airlift.concurrent.Threads.threadsNamed;
import static io.prestosql.spi.type.BigintType.BIGINT;
import static io.prestosql.spi.type.VarcharType.VARCHAR;
import static io.prestosql.testing.TestingSession.testSessionBuilder;
import static java.lang.String.format;
import static java.util.concurrent.TimeUnit.SECONDS;
import static org.testng.Assert.assertFalse;
import static org.testng.Assert.assertTrue;

@Test(singleThreaded = true)
public class TestSystemConnector
        extends AbstractTestQueryFramework
{
    private static final SchemaTableName SCHEMA_TABLE_NAME = new SchemaTableName("default", "test_table");
    private static final Function<SchemaTableName, List<ColumnMetadata>> DEFAULT_GET_COLUMNS = table -> ImmutableList.of(new ColumnMetadata("c", VARCHAR));
    private static final AtomicLong counter = new AtomicLong();

    private static Function<SchemaTableName, List<ColumnMetadata>> getColumns = DEFAULT_GET_COLUMNS;

    private final ExecutorService executor = Executors.newSingleThreadScheduledExecutor(threadsNamed(TestSystemConnector.class.getSimpleName()));

    @Override
    protected QueryRunner createQueryRunner()
            throws Exception
    {
        Session defaultSession = testSessionBuilder()
                .setCatalog("mock")
                .setSchema("default")
                .build();

        DistributedQueryRunner queryRunner = DistributedQueryRunner.builder(defaultSession).build();
        queryRunner.installPlugin(new Plugin()
        {
            @Override
            public Iterable<ConnectorFactory> getConnectorFactories()
            {
                MockConnectorFactory connectorFactory = MockConnectorFactory.builder()
                        .withGetViews((session, schemaTablePrefix) -> ImmutableMap.of())
                        .withListTables((session, s) -> ImmutableList.of(SCHEMA_TABLE_NAME))
                        .withGetColumns(tableName -> getColumns.apply(tableName))
                        .build();
                return ImmutableList.of(connectorFactory);
            }
        });
        queryRunner.createCatalog("mock", "mock", ImmutableMap.of());
        return queryRunner;
    }

    @BeforeMethod
    public void cleanup()
    {
        getColumns = DEFAULT_GET_COLUMNS;
    }

    @AfterClass(alwaysRun = true)
    public void tearDown()
    {
        executor.shutdownNow();
    }

    @Test
    public void testFinishedQueryIsCaptured()
    {
        String testQueryId = "test_query_id_" + counter.incrementAndGet();
        getQueryRunner().execute(format("EXPLAIN SELECT 1 AS %s FROM test_table", testQueryId));

        assertQuery(
                format("SELECT state FROM system.runtime.queries WHERE query LIKE '%%%s%%' AND query NOT LIKE '%%system.runtime.queries%%'", testQueryId),
                "VALUES 'FINISHED'");
    }

    @Test(timeOut = 60_000)
    public void testQueryDuringAnalysisIsCaptured()
    {
        SettableFuture<List<ColumnMetadata>> metadataFuture = SettableFuture.create();
        getColumns = schemaTableName -> {
            try {
                return metadataFuture.get();
            }
            catch (Exception e) {
                throw new RuntimeException(e);
            }
        };
        String testQueryId = "test_query_id_" + counter.incrementAndGet();
        Future<?> queryFuture = executor.submit(() -> {
            getQueryRunner().execute(format("EXPLAIN SELECT 1 AS %s FROM test_table", testQueryId));
        });

        assertQueryEventually(
                getSession(),
                format("SELECT state FROM system.runtime.queries WHERE query LIKE '%%%s%%' AND query NOT LIKE '%%system.runtime.queries%%'", testQueryId),
                "VALUES 'WAITING_FOR_RESOURCES'",
                new Duration(10, SECONDS));
        assertFalse(metadataFuture.isDone());
        assertFalse(queryFuture.isDone());

        metadataFuture.set(ImmutableList.of(new ColumnMetadata("a", BIGINT)));

91:    public Optional<String> getComment()
package io.prestosql.connector.system;

import com.google.common.collect.ImmutableSet;
import io.airlift.log.Logger;
import io.prestosql.FullConnectorSession;
import io.prestosql.Session;
import io.prestosql.metadata.Metadata;
import io.prestosql.metadata.QualifiedObjectName;
import io.prestosql.metadata.QualifiedTablePrefix;
import io.prestosql.security.AccessControl;
import io.prestosql.spi.PrestoException;
import io.prestosql.spi.connector.ConnectorSession;
import io.prestosql.spi.connector.ConnectorTableMetadata;
import io.prestosql.spi.connector.ConnectorTransactionHandle;
import io.prestosql.spi.connector.InMemoryRecordSet;
import io.prestosql.spi.connector.InMemoryRecordSet.Builder;
import io.prestosql.spi.connector.RecordCursor;
import io.prestosql.spi.connector.SchemaTableName;
import io.prestosql.spi.connector.SystemTable;
import io.prestosql.spi.predicate.TupleDomain;

import javax.inject.Inject;

import java.util.Optional;
import java.util.Set;

import static io.prestosql.connector.system.jdbc.FilterUtil.filter;
import static io.prestosql.connector.system.jdbc.FilterUtil.stringFilter;
import static io.prestosql.connector.system.jdbc.FilterUtil.tablePrefix;
import static io.prestosql.metadata.MetadataListing.listCatalogs;
import static io.prestosql.metadata.MetadataListing.listTables;
import static io.prestosql.metadata.MetadataUtil.TableMetadataBuilder.tableMetadataBuilder;
import static io.prestosql.spi.connector.SystemTable.Distribution.SINGLE_COORDINATOR;
import static io.prestosql.spi.type.VarcharType.createUnboundedVarcharType;
import static java.util.Objects.requireNonNull;

public class TableCommentSystemTable

~~~

#### 13. bash

~~~
cd /testbed; grep -n "getViews\|withGet\|withList" -A3 presto-main/src/test/java/io/prestosql/connector/MockConnectorFactory.java | sed -n 1,90p; grep -rln "MockConnectorFactory" --include=*.java presto-*/src | head -20; grep -n "supportsViews" -A4 -r --include=*.java . | grep -v "skipTest" | head -40; git status --short; for d in presto-testing presto-memory presto-tpch presto-client; do echo $d; ls $d/target 2>&1; done; ls ~/.m2/repository/com/facebook 2>&1; ls ~/.m2/repository/org/jdbi 2>&1
~~~

**Result 13**

~~~
exit code 2, 0.5s
66:    private final BiFunction<ConnectorSession, SchemaTablePrefix, Map<SchemaTableName, ConnectorViewDefinition>> getViews;
67-    private final BiFunction<ConnectorSession, SchemaTableName, ConnectorTableHandle> getTableHandle;
68-    private final Function<SchemaTableName, List<ColumnMetadata>> getColumns;
69-    private final ApplyProjection applyProjection;
--
76:            BiFunction<ConnectorSession, SchemaTablePrefix, Map<SchemaTableName, ConnectorViewDefinition>> getViews,
77-            BiFunction<ConnectorSession, SchemaTableName, ConnectorTableHandle> getTableHandle,
78-            Function<SchemaTableName, List<ColumnMetadata>> getColumns,
79-            ApplyProjection applyProjection,
--
85:        this.getViews = requireNonNull(getViews, "getViews is null");
86-        this.getTableHandle = requireNonNull(getTableHandle, "getTableHandle is null");
87-        this.getColumns = getColumns;
88-        this.applyProjection = applyProjection;
--
108:        return new MockConnector(context, listSchemaNames, listTables, getViews, getTableHandle, getColumns, applyProjection, getInsertLayout, getNewTableLayout);
109-    }
110-
111-    public static Builder builder()
--
128:        private final BiFunction<ConnectorSession, SchemaTablePrefix, Map<SchemaTableName, ConnectorViewDefinition>> getViews;
129-        private final BiFunction<ConnectorSession, SchemaTableName, ConnectorTableHandle> getTableHandle;
130-        private final Function<SchemaTableName, List<ColumnMetadata>> getColumns;
131-        private final ApplyProjection applyProjection;
--
139:                BiFunction<ConnectorSession, SchemaTablePrefix, Map<SchemaTableName, ConnectorViewDefinition>> getViews,
140-                BiFunction<ConnectorSession, SchemaTableName, ConnectorTableHandle> getTableHandle,
141-                Function<SchemaTableName, List<ColumnMetadata>> getColumns,
142-                ApplyProjection applyProjection,
--
149:            this.getViews = requireNonNull(getViews, "getViews is null");
150-            this.getTableHandle = requireNonNull(getTableHandle, "getTableHandle is null");
151-            this.getColumns = requireNonNull(getColumns, "getColumns is null");
152-            this.applyProjection = requireNonNull(applyProjection, "applyProjection is null");
--
246:            public Map<SchemaTableName, ConnectorViewDefinition> getViews(ConnectorSession session, Optional<String> schemaName)
247-            {
248:                return getViews.apply(session, schemaName.map(SchemaTablePrefix::new).orElseGet(SchemaTablePrefix::new));
249-            }
250-
251-            @Override
--
254:                return Optional.ofNullable(getViews.apply(session, viewName.toSchemaTablePrefix()).get(viewName));
255-            }
256-
257-            @Override
--
347:        private BiFunction<ConnectorSession, SchemaTablePrefix, Map<SchemaTableName, ConnectorViewDefinition>> getViews = defaultGetViews();
348-        private BiFunction<ConnectorSession, SchemaTableName, ConnectorTableHandle> getTableHandle = defaultGetTableHandle();
349-        private Function<SchemaTableName, List<ColumnMetadata>> getColumns = defaultGetColumns();
350-        private ApplyProjection applyProjection = (session, handle, projections, assignments) -> Optional.empty();
--
354:        public Builder withListSchemaNames(Function<ConnectorSession, List<String>> listSchemaNames)
355-        {
356-            this.listSchemaNames = requireNonNull(listSchemaNames, "listSchemaNames is null");
357-            return this;
--
360:        public Builder withListTables(BiFunction<ConnectorSession, String, List<SchemaTableName>> listTables)
361-        {
362-            this.listTables = requireNonNull(listTables, "listTables is null");
363-            return this;
--
366:        public Builder withGetViews(BiFunction<ConnectorSession, SchemaTablePrefix, Map<SchemaTableName, ConnectorViewDefinition>> getViews)
367-        {
368:            this.getViews = requireNonNull(getViews, "getViews is null");
369-            return this;
370-        }
371-
372:        public Builder withGetTableHandle(BiFunction<ConnectorSession, SchemaTableName, ConnectorTableHandle> getTableHandle)
373-        {
374-            this.getTableHandle = requireNonNull(getTableHandle, "getTableHandle is null");
375-            return this;
--
378:        public Builder withGetColumns(Function<SchemaTableName, List<ColumnMetadata>> getColumns)
379-        {
380-            this.getColumns = requireNonNull(getColumns, "getColumns is null");
381-            return this;
--
390:        public Builder withGetInsertLayout(BiFunction<ConnectorSession, SchemaTableName, Optional<ConnectorNewTableLayout>> getInsertLayout)
391-        {
392-            this.getInsertLayout = requireNonNull(getInsertLayout, "getInsertLayout is null");
393-            return this;
--
396:        public Builder withGetNewTableLayout(BiFunction<ConnectorSession, ConnectorTableMetadata, Optional<ConnectorNewTableLayout>> getNewTableLayout)
397-        {
398-            this.getNewTableLayout = requireNonNull(getNewTableLayout, "getNewTableLayout is null");
399-            return this;
--
404:            return new MockConnectorFactory(listSchemaNames, listTables, getViews, getTableHandle, getColumns, applyProjection, getInsertLayout, getNewTableLayout);
405-        }
presto-main/src/test/java/io/prestosql/connector/MockConnectorFactory.java
presto-main/src/test/java/io/prestosql/metadata/TestInformationSchemaMetadata.java
presto-main/src/test/java/io/prestosql/sql/planner/TestInsert.java
presto-main/src/test/java/io/prestosql/sql/planner/iterative/rule/TestPushProjectionIntoTableScan.java
presto-tests/src/test/java/io/prestosql/connector/system/TestSystemConnector.java
presto-tests/src/test/java/io/prestosql/connector/informationschema/BenchmarkInformationSchema.java
presto-tests/src/test/java/io/prestosql/tests/TestInformationSchemaConnector.java
presto-tests/src/test/java/io/prestosql/tests/TestMetadataManager.java
presto-tests/src/test/java/io/prestosql/execution/TestEventListener.java
./presto-cassandra/src/test/java/io/prestosql/plugin/cassandra/TestCassandraDistributedQueries.java:49:    protected boolean supportsViews()
./presto-cassandra/src/test/java/io/prestosql/plugin/cassandra/TestCassandraDistributedQueries.java-50-    {
./presto-cassandra/src/test/java/io/prestosql/plugin/cassandra/TestCassandraDistributedQueries.java-51-        return false;
./presto-cassandra/src/test/java/io/prestosql/plugin/cassandra/TestCassandraDistributedQueries.java-52-    }
./presto-cassandra/src/test/java/io/prestosql/plugin/cassandra/TestCassandraDistributedQueries.java-53-
--
./presto-mongodb/src/test/java/io/prestosql/plugin/mongodb/TestMongoDistributedQueries.java:50:    protected boolean supportsViews()
./presto-mongodb/src/test/java/io/prestosql/plugin/mongodb/TestMongoDistributedQueries.java-51-    {
./presto-mongodb/src/test/java/io/prestosql/plugin/mongodb/TestMongoDistributedQueries.java-52-        return false;
./presto-mongodb/src/test/java/io/prestosql/plugin/mongodb/TestMongoDistributedQueries.java-53-    }
./presto-mongodb/src/test/java/io/prestosql/plugin/mongodb/TestMongoDistributedQueries.java-54-
--
./presto-mysql/src/test/java/io/prestosql/plugin/mysql/TestMySqlDistributedQueries.java:59:    protected boolean supportsViews()
./presto-mysql/src/test/java/io/prestosql/plugin/mysql/TestMySqlDistributedQueries.java-60-    {
./presto-mysql/src/test/java/io/prestosql/plugin/mysql/TestMySqlDistributedQueries.java-61-        return false;
./presto-mysql/src/test/java/io/prestosql/plugin/mysql/TestMySqlDistributedQueries.java-62-    }
./presto-mysql/src/test/java/io/prestosql/plugin/mysql/TestMySqlDistributedQueries.java-63-
--
./presto-phoenix/src/test/java/io/prestosql/plugin/phoenix/TestPhoenixDistributedQueries.java:41:    protected boolean supportsViews()
./presto-phoenix/src/test/java/io/prestosql/plugin/phoenix/TestPhoenixDistributedQueries.java-42-    {
./presto-phoenix/src/test/java/io/prestosql/plugin/phoenix/TestPhoenixDistributedQueries.java-43-        return false;
./presto-phoenix/src/test/java/io/prestosql/plugin/phoenix/TestPhoenixDistributedQueries.java-44-    }
./presto-phoenix/src/test/java/io/prestosql/plugin/phoenix/TestPhoenixDistributedQueries.java-45-
--
./presto-postgresql/src/test/java/io/prestosql/plugin/postgresql/TestPostgreSqlDistributedQueries.java:55:    protected boolean supportsViews()
./presto-postgresql/src/test/java/io/prestosql/plugin/postgresql/TestPostgreSqlDistributedQueries.java-56-    {
./presto-postgresql/src/test/java/io/prestosql/plugin/postgresql/TestPostgreSqlDistributedQueries.java-57-        return false;
./presto-postgresql/src/test/java/io/prestosql/plugin/postgresql/TestPostgreSqlDistributedQueries.java-58-    }
./presto-postgresql/src/test/java/io/prestosql/plugin/postgresql/TestPostgreSqlDistributedQueries.java-59-
--
./presto-sqlserver/src/test/java/io/prestosql/plugin/sqlserver/TestSqlServerDistributedQueries.java:58:    protected boolean supportsViews()
./presto-sqlserver/src/test/java/io/prestosql/plugin/sqlserver/TestSqlServerDistributedQueries.java-59-    {
./presto-sqlserver/src/test/java/io/prestosql/plugin/sqlserver/TestSqlServerDistributedQueries.java-60-        return false;
./presto-sqlserver/src/test/java/io/prestosql/plugin/sqlserver/TestSqlServerDistributedQueries.java-61-    }
./presto-sqlserver/src/test/java/io/prestosql/plugin/sqlserver/TestSqlServerDistributedQueries.java-62-
--
./presto-testing/src/main/java/io/prestosql/testing/AbstractTestDistributedQueries.java:87:    protected boolean supportsViews()
./presto-testing/src/main/java/io/prestosql/testing/AbstractTestDistributedQueries.java-88-    {
./presto-testing/src/main/java/io/prestosql/testing/AbstractTestDistributedQueries.java-89-        return true;
./presto-testing/src/main/java/io/prestosql/testing/AbstractTestDistributedQueries.java-90-    }
presto-testing
ls: cannot access 'presto-testing/target': No such file or directory
presto-memory
ls: cannot access 'presto-memory/target': No such file or directory
presto-tpch
classes
generated-sources
generated-test-sources
maven-status
presto-tpch-332-SNAPSHOT-services.jar
test-classes
presto-client
classes
generated-sources
generated-test-sources
maven-status
test-classes
ls: cannot access '/root/.m2/repository/com/facebook': No such file or directory
ls: cannot access '/root/.m2/repository/org/jdbi': No such file or directory

~~~

#### 14. bash

~~~
cd /testbed; grep -n "testCreateView\|public void test.*View" -A8 presto-memory/src/test/java/io/prestosql/plugin/memory/TestMemoryMetadata.java; sed -n 45,85p presto-memory/src/test/java/io/prestosql/plugin/memory/MemoryQueryRunner.java; sed -n 14,150p presto-testing/src/main/java/io/prestosql/testing/H2QueryRunner.java; mkdir -p /tmp/b; grep -rn "airlift.*junit\|<artifactId>" presto-testing/pom.xml | sed 's/<[^>]*>//g' | tr -s ' ' | cut -d: -f2 | tr '\n' ' '; ls ~/.m2/repository/org/openjdk ~/.m2/repository/org/weakref 2>&1; java -version 2>&1
~~~

**Result 14**

~~~
exit code 0, 0.5s
174:    public void testCreateViewWithoutReplace()
175-    {
176-        SchemaTableName test = new SchemaTableName("test", "test_view");
177-        metadata.createSchema(SESSION, "test", ImmutableMap.of());
178-        try {
179-            metadata.createView(SESSION, test, testingViewDefinition("test"), false);
180-        }
181-        catch (Exception e) {
182-            fail("should have succeeded");
--
188:    public void testCreateViewWithReplace()
189-    {
190-        SchemaTableName test = new SchemaTableName("test", "test_view");
191-
192-        metadata.createSchema(SESSION, "test", ImmutableMap.of());
193-        metadata.createView(SESSION, test, testingViewDefinition("aaa"), true);
194-        metadata.createView(SESSION, test, testingViewDefinition("bbb"), true);
195-
196-        assertThat(metadata.getView(SESSION, test))
--
202:    public void testViews()
203-    {
204-        SchemaTableName test1 = new SchemaTableName("test", "test_view1");
205-        SchemaTableName test2 = new SchemaTableName("test", "test_view2");
206-        SchemaTableName test3 = new SchemaTableName("test", "test_view3");
207-
208-        // create schema
209-        metadata.createSchema(SESSION, "test", ImmutableMap.of());
210-
--
266:    public void testCreateTableAndViewInNotExistSchema()
267-    {
268-        assertEquals(metadata.listSchemaNames(SESSION), ImmutableList.of("default"));
269-
270-        SchemaTableName table1 = new SchemaTableName("test1", "test_schema_table1");
271-        try {
272-            metadata.beginCreateTable(SESSION, new ConnectorTableMetadata(table1, ImmutableList.of(), ImmutableMap.of()), Optional.empty());
273-            fail("Should fail because schema does not exist");
274-        }
    {
        Session session = testSessionBuilder()
                .setCatalog(CATALOG)
                .setSchema("default")
                .build();

        DistributedQueryRunner queryRunner = DistributedQueryRunner.builder(session)
                .setNodeCount(4)
                .setExtraProperties(extraProperties)
                .build();

        try {
            queryRunner.installPlugin(new MemoryPlugin());
            queryRunner.createCatalog(CATALOG, "memory", ImmutableMap.of());

            queryRunner.installPlugin(new TpchPlugin());
            queryRunner.createCatalog("tpch", "tpch", ImmutableMap.of());

            copyTpchTables(queryRunner, "tpch", TINY_SCHEMA_NAME, session, TpchTable.getTables());

            return queryRunner;
        }
        catch (Exception e) {
            closeAllSuppress(e, queryRunner);
            throw e;
        }
    }

    public static void main(String[] args)
            throws Exception
    {
        Logging.initialize();
        DistributedQueryRunner queryRunner = createQueryRunner(ImmutableMap.of("http-server.http.port", "8080"));
        Thread.sleep(10);
        Logger log = Logger.get(MemoryQueryRunner.class);
        log.info("======== SERVER STARTED ========");
        log.info("\n====\n%s\n====", queryRunner.getCoordinator().getBaseUrl());
    }
}
package io.prestosql.testing;

import com.google.common.base.Joiner;
import io.prestosql.Session;
import io.prestosql.plugin.tpch.TpchMetadata;
import io.prestosql.plugin.tpch.TpchTableHandle;
import io.prestosql.spi.connector.ColumnMetadata;
import io.prestosql.spi.connector.ConnectorTableMetadata;
import io.prestosql.spi.connector.RecordCursor;
import io.prestosql.spi.connector.RecordSet;
import io.prestosql.spi.connector.SchemaTableName;
import io.prestosql.spi.type.ArrayType;
import io.prestosql.spi.type.CharType;
import io.prestosql.spi.type.DecimalType;
import io.prestosql.spi.type.Type;
import io.prestosql.spi.type.VarcharType;
import io.prestosql.tpch.TpchTable;
import org.intellij.lang.annotations.Language;
import org.jdbi.v3.core.Handle;
import org.jdbi.v3.core.Jdbi;
import org.jdbi.v3.core.mapper.RowMapper;
import org.jdbi.v3.core.statement.ParsedSql;
import org.jdbi.v3.core.statement.PreparedBatch;
import org.jdbi.v3.core.statement.SqlParser;
import org.jdbi.v3.core.statement.StatementContext;
import org.joda.time.DateTimeZone;

import java.io.Closeable;
import java.math.BigDecimal;
import java.math.MathContext;
import java.sql.Array;
import java.sql.Date;
import java.sql.ResultSet;
import java.sql.SQLException;
import java.time.LocalDate;
import java.time.LocalDateTime;
import java.time.LocalTime;
import java.util.ArrayList;
import java.util.List;
import java.util.Optional;
import java.util.concurrent.ThreadLocalRandom;
import java.util.concurrent.TimeUnit;

import static com.google.common.base.Preconditions.checkArgument;
import static com.google.common.base.Preconditions.checkState;
import static com.google.common.collect.ImmutableList.toImmutableList;
import static com.google.common.collect.Lists.newArrayList;
import static io.airlift.slice.Slices.utf8Slice;
import static io.prestosql.operator.scalar.JsonFunctions.jsonParse;
import static io.prestosql.plugin.tpch.TpchMetadata.TINY_SCHEMA_NAME;
import static io.prestosql.plugin.tpch.TpchRecordSet.createTpchRecordSet;
import static io.prestosql.spi.type.BigintType.BIGINT;
import static io.prestosql.spi.type.BooleanType.BOOLEAN;
import static io.prestosql.spi.type.Chars.isCharType;
import static io.prestosql.spi.type.Chars.padSpaces;
import static io.prestosql.spi.type.DateType.DATE;
import static io.prestosql.spi.type.DoubleType.DOUBLE;
import static io.prestosql.spi.type.IntegerType.INTEGER;
import static io.prestosql.spi.type.RealType.REAL;
import static io.prestosql.spi.type.SmallintType.SMALLINT;
import static io.prestosql.spi.type.TimeType.TIME;
import static io.prestosql.spi.type.TimeWithTimeZoneType.TIME_WITH_TIME_ZONE;
import static io.prestosql.spi.type.TimestampType.TIMESTAMP;
import static io.prestosql.spi.type.TimestampWithTimeZoneType.TIMESTAMP_WITH_TIME_ZONE;
import static io.prestosql.spi.type.TinyintType.TINYINT;
import static io.prestosql.spi.type.VarbinaryType.VARBINARY;
import static io.prestosql.spi.type.Varchars.isVarcharType;
import static io.prestosql.tpch.TpchTable.LINE_ITEM;
import static io.prestosql.tpch.TpchTable.NATION;
import static io.prestosql.tpch.TpchTable.ORDERS;
import static io.prestosql.tpch.TpchTable.PART;
import static io.prestosql.tpch.TpchTable.REGION;
import static io.prestosql.type.JsonType.JSON;
import static io.prestosql.type.UnknownType.UNKNOWN;
import static java.lang.Math.toIntExact;
import static java.lang.String.format;
import static java.util.Collections.nCopies;

public class H2QueryRunner
        implements Closeable
{
    private final Handle handle;

    public H2QueryRunner()
    {
        handle = Jdbi.open("jdbc:h2:mem:test" + System.nanoTime() + ThreadLocalRandom.current().nextLong());
        TpchMetadata tpchMetadata = new TpchMetadata();

        handle.execute("CREATE TABLE orders (\n" +
                "  orderkey BIGINT PRIMARY KEY,\n" +
                "  custkey BIGINT NOT NULL,\n" +
                "  orderstatus CHAR(1) NOT NULL,\n" +
                "  totalprice DOUBLE NOT NULL,\n" +
                "  orderdate DATE NOT NULL,\n" +
                "  orderpriority CHAR(15) NOT NULL,\n" +
                "  clerk CHAR(15) NOT NULL,\n" +
                "  shippriority INTEGER NOT NULL,\n" +
                "  comment VARCHAR(79) NOT NULL\n" +
                ")");
        handle.execute("CREATE INDEX custkey_index ON orders (custkey)");
        insertRows(tpchMetadata, ORDERS);

        handle.execute("CREATE TABLE lineitem (\n" +
                "  orderkey BIGINT,\n" +
                "  partkey BIGINT NOT NULL,\n" +
                "  suppkey BIGINT NOT NULL,\n" +
                "  linenumber INTEGER,\n" +
                "  quantity DOUBLE NOT NULL,\n" +
                "  extendedprice DOUBLE NOT NULL,\n" +
                "  discount DOUBLE NOT NULL,\n" +
                "  tax DOUBLE NOT NULL,\n" +
                "  returnflag CHAR(1) NOT NULL,\n" +
                "  linestatus CHAR(1) NOT NULL,\n" +
                "  shipdate DATE NOT NULL,\n" +
                "  commitdate DATE NOT NULL,\n" +
                "  receiptdate DATE NOT NULL,\n" +
                "  shipinstruct VARCHAR(25) NOT NULL,\n" +
                "  shipmode VARCHAR(10) NOT NULL,\n" +
                "  comment VARCHAR(44) NOT NULL,\n" +
                "  PRIMARY KEY (orderkey, linenumber)" +
                ")");
        insertRows(tpchMetadata, LINE_ITEM);

        handle.execute("CREATE TABLE nation (\n" +
                "  nationkey BIGINT PRIMARY KEY,\n" +
                "  name VARCHAR(25) NOT NULL,\n" +
                "  regionkey BIGINT NOT NULL,\n" +
                "  comment VARCHAR(114) NOT NULL\n" +
                ")");
        insertRows(tpchMetadata, NATION);

        handle.execute("CREATE TABLE region(\n" +
                "  regionkey BIGINT PRIMARY KEY,\n" +
                "  name VARCHAR(25) NOT NULL,\n" +
                "  comment VARCHAR(115) NOT NULL\n" +
                ")");
        insertRows(tpchMetadata, REGION);
 presto-root  presto-testing  presto-client  presto-parser  presto-main  presto-main  presto-spi  presto-tpch  presto-plugin-toolkit  discovery-server  log  slice  stats  tpch  units  testing  okhttp  jackson-annotations  guava  guice  joda-time  jdbi3-core  jmxutils  commons-math3  annotations  testng  assertj-core  h2  log-manager  jmh-core  jmh-generator-annprocess /root/.m2/repository/org/openjdk:
jmh
jol

/root/.m2/repository/org/weakref:
jmxutils
openjdk version "11.0.28" 2025-07-15 LTS
OpenJDK Runtime Environment Corretto-11.0.28.6.1 (build 11.0.28+6-LTS)
OpenJDK 64-Bit Server VM Corretto-11.0.28.6.1 (build 11.0.28+6-LTS, mixed mode)

~~~

#### 15. edit

~~~
{
 "path": "/testbed/presto-memory/src/test/java/io/prestosql/plugin/memory/TestMemoryMetadata.java",
 "old": "    @Test\n    public void testCreateTableAndViewInNotExistSchema()",
 "new": "    @Test\n    public void testListTablesIncludesViews()\n    {\n        SchemaTableName table = new SchemaTableName(\"default\", \"test_table\");\n        SchemaTableName view = new SchemaTableName(\"default\", \"test_view\");\n        SchemaTableName otherView = new SchemaTableName(\"test\", \"test_view\");\n\n        metadata.createSchema(SESSION, \"test\", ImmutableMap.of());\n        metadata.createTable(SESSION, new ConnectorTableMetadata(table, ImmutableList.of()), false);\n        metadata.createView(SESSION, view, testingViewDefinition(\"sql\"), false);\n        metadata.createView(SESSION, otherView, testingViewDefinition(\"sql\"), false);\n\n        assertEqualsIgnoreOrder(metadata.listTables(SESSION, Optional.empty()), ImmutableList.of(table, view, otherView));\n        assertEqualsIgnoreOrder(metadata.listTables(SESSION, Optional.of(\"default\")), ImmutableList.of(table, view));\n        assertEquals(metadata.listTables(SESSION, Optional.of(\"test\")), ImmutableList.of(otherView));\n        assertEquals(metadata.listTables(SESSION, Optional.of(\"nonexistentschema\")), ImmutableList.of());\n\n        // tables are not listed as views\n        assertEqualsIgnoreOrder(metadata.listViews(SESSION, Optional.empty()), ImmutableList.of(view, otherView));\n\n        // renamed and dropped views\n        SchemaTableName renamedView = new SchemaTableName(\"default\", \"test_view_renamed\");\n        metadata.renameView(SESSION, otherView, renamedView);\n        assertEquals(metadata.listTables(SESSION, Optional.of(\"test\")), ImmutableList.of());\n        assertEqualsIgnoreOrder(metadata.listTables(SESSION, Optional.of(\"default\")), ImmutableList.of(table, view, renamedView));\n\n        metadata.dropView(SESSION, view);\n        metadata.dropView(SESSION, renamedView);\n        assertEquals(metadata.listTables(SESSION, Optional.empty()), ImmutableList.of(table));\n    }\n\n    @Test\n    public void testCreateTableAndViewInNotExistSchema()"
}
~~~

**Result 15**

~~~
Edited /testbed/presto-memory/src/test/java/io/prestosql/plugin/memory/TestMemoryMetadata.java (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 16. edit

~~~
{
 "path": "/testbed/presto-memory/src/test/java/io/prestosql/plugin/memory/TestMemorySmoke.java",
 "old": "    @Test\n    public void testRenameView()",
 "new": "    @Test\n    public void testViewInJdbcTables()\n    {\n        assertUpdate(\"CREATE SCHEMA test_jdbc_views\");\n        assertUpdate(\"CREATE TABLE test_jdbc_views.table1 (x bigint)\");\n        assertUpdate(\"CREATE VIEW test_jdbc_views.view1 COMMENT 'view comment' AS SELECT 1 AS c1\");\n\n        String jdbcTables = \"SELECT table_name || ':' || table_type FROM system.jdbc.tables WHERE table_cat = 'memory' AND table_schem = 'test_jdbc_views'\";\n        assertQueryResult(jdbcTables + \" ORDER BY 1\", \"table1:TABLE\", \"view1:VIEW\");\n        assertQueryResult(jdbcTables + \" AND table_name = 'view1'\", \"view1:VIEW\");\n        assertQueryResult(jdbcTables + \" AND table_name = 'table1'\", \"table1:TABLE\");\n        assertQueryResult(jdbcTables + \" AND table_name = 'nonexistent'\");\n        assertQueryResult(jdbcTables + \" AND table_type = 'VIEW'\", \"view1:VIEW\");\n        assertQueryResult(jdbcTables + \" AND table_type = 'TABLE'\", \"table1:TABLE\");\n\n        String tableComments = \"SELECT table_name || ':' || coalesce(comment, 'none') FROM system.metadata.table_comments WHERE catalog_name = 'memory' AND schema_name = 'test_jdbc_views'\";\n        assertQueryResult(tableComments + \" ORDER BY 1\", \"table1:none\", \"view1:view comment\");\n        assertQueryResult(tableComments + \" AND table_name = 'view1'\", \"view1:view comment\");\n\n        assertUpdate(\"DROP VIEW test_jdbc_views.view1\");\n        assertQueryResult(jdbcTables, \"table1:TABLE\");\n        assertUpdate(\"DROP TABLE test_jdbc_views.table1\");\n        assertUpdate(\"DROP SCHEMA test_jdbc_views\");\n    }\n\n    @Test\n    public void testRenameView()"
}
~~~

**Result 16**

~~~
Edited /testbed/presto-memory/src/test/java/io/prestosql/plugin/memory/TestMemorySmoke.java (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 17. edit

~~~
{
 "path": "/testbed/presto-testing/src/main/java/io/prestosql/testing/AbstractTestDistributedQueries.java",
 "old": "        // test SHOW COLUMNS\n        actual = computeActual(\"SHOW COLUMNS FROM meta_test_view\");",
 "new": "        // test SYSTEM.JDBC.TABLES\n        String jdbcTablesSql = format(\n                \"SELECT table_name, table_type FROM system.jdbc.tables WHERE table_cat = '%s' AND table_schem = '%s'\",\n                getSession().getCatalog().get(),\n                getSession().getSchema().get());\n        actual = computeActual(jdbcTablesSql);\n\n        expected = resultBuilder(getSession(), actual.getTypes())\n                .row(\"meta_test_view\", \"VIEW\")\n                .row(\"orders\", \"TABLE\")\n                .build();\n\n        assertContains(actual, expected);\n\n        actual = computeActual(jdbcTablesSql + \" AND table_name = 'meta_test_view'\");\n\n        expected = resultBuilder(getSession(), actual.getTypes())\n                .row(\"meta_test_view\", \"VIEW\")\n                .build();\n\n        assertEquals(actual, expected);\n\n        // test SHOW COLUMNS\n        actual = computeActual(\"SHOW COLUMNS FROM meta_test_view\");"
}
~~~

**Result 17**

~~~
Edited /testbed/presto-testing/src/main/java/io/prestosql/testing/AbstractTestDistributedQueries.java (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 18. edit

~~~
{
 "path": "/testbed/presto-memory/src/test/java/io/prestosql/plugin/memory/TestMemorySmoke.java",
 "old": "        assertUpdate(\"CREATE SCHEMA test_jdbc_views\");",
 "new": "        assertUpdate(\"CREATE VIEW memory.default.view1 AS SELECT 1 AS c1\");\n        MaterializedResult defaultSchema = computeActual(\"SELECT * FROM system.jdbc.tables WHERE table_cat = 'memory' AND table_schem = 'default'\");\n        assertTrue(defaultSchema.getMaterializedRows().stream()\n                .anyMatch(row -> row.getField(2).equals(\"view1\") && row.getField(3).equals(\"VIEW\")));\n        assertUpdate(\"DROP VIEW memory.default.view1\");\n\n        assertUpdate(\"CREATE SCHEMA test_jdbc_views\");"
}
~~~

**Result 18**

~~~
Edited /testbed/presto-memory/src/test/java/io/prestosql/plugin/memory/TestMemorySmoke.java (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 19. bash

~~~
cd /testbed; grep -n "public " presto-testing/src/main/java/io/prestosql/testing/H2QueryRunner.java; grep -rn "h2QueryRunner\|H2QueryRunner" --include=*.java presto-testing/src presto-tests/src | grep -v "^presto-testing/src/main/java/io/prestosql/testing/H2Q" | head -20; find ~/.m2 -name "discovery-server*.jar" -o -name "h2*.jar" -o -name "jmh*.jar" -o -name "tpch-*.jar" -o -name "testng*.jar"; ls presto-main/target/classes presto-main/target/test-classes | head -30; ls presto-main/target/surefire-reports | head; find presto-main/target/classes -name 'MetadataManager.class' -newer presto-main/pom.xml
~~~

**Result 19**

~~~
exit code 0, 0.3s
92:public class H2QueryRunner
97:    public H2QueryRunner()
173:    public void close()
178:    public MaterializedResult execute(Session session, @Language("SQL") String sql, List<? extends Type> resultTypes)
196:            public MaterializedRow map(ResultSet resultSet, StatementContext context)
450:        public ParsedSql parse(String sql, StatementContext ctx)
456:        public String nameParameter(String rawName, StatementContext ctx)
presto-testing/src/main/java/io/prestosql/testing/AbstractTestQueryFramework.java:69:    private H2QueryRunner h2QueryRunner;
presto-testing/src/main/java/io/prestosql/testing/AbstractTestQueryFramework.java:77:        h2QueryRunner = new H2QueryRunner();
presto-testing/src/main/java/io/prestosql/testing/AbstractTestQueryFramework.java:87:        closeAllRuntimeException(queryRunner, h2QueryRunner);
presto-testing/src/main/java/io/prestosql/testing/AbstractTestQueryFramework.java:89:        h2QueryRunner = null;
presto-testing/src/main/java/io/prestosql/testing/AbstractTestQueryFramework.java:125:        QueryAssertions.assertQuery(queryRunner, session, sql, h2QueryRunner, sql, false, false);
presto-testing/src/main/java/io/prestosql/testing/AbstractTestQueryFramework.java:130:        QueryAssertions.assertQuery(queryRunner, getSession(), actual, h2QueryRunner, expected, false, false);
presto-testing/src/main/java/io/prestosql/testing/AbstractTestQueryFramework.java:135:        QueryAssertions.assertQuery(queryRunner, session, actual, h2QueryRunner, expected, false, false);
presto-testing/src/main/java/io/prestosql/testing/AbstractTestQueryFramework.java:141:        QueryAssertions.assertQuery(queryRunner, session, actual, h2QueryRunner, expected, false, false, planAssertion);
presto-testing/src/main/java/io/prestosql/testing/AbstractTestQueryFramework.java:146:        QueryAssertions.assertQueryEventually(queryRunner, session, actual, h2QueryRunner, expected, false, false, Optional.empty(), timeout);
presto-testing/src/main/java/io/prestosql/testing/AbstractTestQueryFramework.java:166:        QueryAssertions.assertQuery(queryRunner, session, actual, h2QueryRunner, expected, true, false);
presto-testing/src/main/java/io/prestosql/testing/AbstractTestQueryFramework.java:176:        QueryAssertions.assertQuery(queryRunner, session, actual, h2QueryRunner, expected, false, true);
presto-testing/src/main/java/io/prestosql/testing/AbstractTestQueryFramework.java:302:        return h2QueryRunner.execute(getSession(), sql, resultTypes);
presto-testing/src/main/java/io/prestosql/testing/QueryAssertions.java:97:            H2QueryRunner h2QueryRunner,
presto-testing/src/main/java/io/prestosql/testing/QueryAssertions.java:102:        assertQuery(actualQueryRunner, session, actual, h2QueryRunner, expected, ensureOrdering, compareUpdate, Optional.empty());
presto-testing/src/main/java/io/prestosql/testing/QueryAssertions.java:109:            H2QueryRunner h2QueryRunner,
presto-testing/src/main/java/io/prestosql/testing/QueryAssertions.java:115:        assertQuery(actualQueryRunner, session, actual, h2QueryRunner, expected, ensureOrdering, compareUpdate, Optional.of(planAssertion));
presto-testing/src/main/java/io/prestosql/testing/QueryAssertions.java:122:            H2QueryRunner h2QueryRunner,
presto-testing/src/main/java/io/prestosql/testing/QueryAssertions.java:157:            expectedResults = h2QueryRunner.execute(session, expected, actualResults.getTypes());
presto-testing/src/main/java/io/prestosql/testing/QueryAssertions.java:207:            H2QueryRunner h2QueryRunner,
presto-testing/src/main/java/io/prestosql/testing/QueryAssertions.java:214:        assertEventually(timeout, () -> assertQuery(actualQueryRunner, session, actual, h2QueryRunner, expected, ensureOrdering, compareUpdate, planAssertion));
/root/.m2/repository/io/prestosql/tpch/tpch/1.0/tpch-1.0.jar
/root/.m2/repository/io/airlift/discovery/discovery-server/1.29/discovery-server-1.29.jar
/root/.m2/repository/com/h2database/h2/1.4.200/h2-1.4.200.jar
/root/.m2/repository/org/testng/testng/6.10/testng-6.10.jar
/root/.m2/repository/org/openjdk/jmh/jmh-core/1.20/jmh-core-1.20.jar
/root/.m2/repository/org/openjdk/jmh/jmh-generator-annprocess/1.20/jmh-generator-annprocess-1.20.jar
presto-main/target/classes:
io
webapp

presto-main/target/test-classes:
META-INF
catalog.json
catalog_allow_unset.json
catalog_impersonation.json
catalog_invalid_allow_value.json
catalog_principal.json
catalog_read_only.json
cert
io
queue_config.json
queue_config_bad_cycle.json
queue_config_bad_out_degree.json
queue_config_bad_selfcycle.json
security-config-file-with-unknown-rules.json
user-mapping.json
Surefire suite
TEST-io.prestosql.tests.TestVerifyPrestoMainTestSetup.xml
bullet_point.png
collapseall.gif
emailable-report.html
failed.png
index.html
io.prestosql.tests.TestVerifyPrestoMainTestSetup.txt
jquery-1.7.1.min.js
junitreports
presto-main/target/classes/io/prestosql/metadata/MetadataManager.class

~~~

#### 20. create

~~~
{
 "path": "/tmp/h2/io/prestosql/testing/H2QueryRunner.java",
 "content": "package io.prestosql.testing;\n\nimport io.prestosql.Session;\nimport io.prestosql.spi.type.Type;\n\nimport java.io.Closeable;\nimport java.util.List;\n\npublic class H2QueryRunner\n        implements Closeable\n{\n    @Override\n    public void close() {}\n\n    public MaterializedResult execute(Session session, String sql, List<? extends Type> resultTypes)\n    {\n        throw new UnsupportedOperationException(\"no H2 in scratch build\");\n    }\n}\n"
}
~~~

**Result 20**

~~~
Created /tmp/h2/io/prestosql/testing/H2QueryRunner.java. (A test file: usable by your checks, left out of the patch.)
~~~

#### 21. create

~~~
{
 "path": "/tmp/scratch/build.sh",
 "content": "#!/bin/bash\n# usage: build.sh ; compiles presto-testing (H2 stubbed) and presto-memory against target/classes, runs memory tests\ncd /testbed\nrm -rf /tmp/out; mkdir -p /tmp/out/testing /tmp/out/memory\nJARS=$(find ~/.m2 -name '*.jar' | grep -v -e 'org/apache/maven' -e plexus -e surefire -e 'slf4j-simple' -e checkstyle -e takari | tr '\\n' ':')\nMOD=\"\"\nfor m in main spi parser client tpch plugin-toolkit array matching memory-context geospatial-toolkit; do MOD=$MOD:/testbed/presto-$m/target/classes; done\nMOD=$MOD:/testbed/presto-main/target/test-classes\nCP=/tmp/out/memory:/tmp/out/testing:$MOD:$(cat /tmp/scratch/cp.txt):$JARS\njavac -nowarn -proc:none -parameters -d /tmp/out/testing -cp \"$CP\" \\\n  $(find presto-testing/src/main/java -name '*.java' | grep -v H2QueryRunner) /tmp/h2/io/prestosql/testing/H2QueryRunner.java 2>&1 | grep -v '^Note' | tail -30\njavac -nowarn -proc:none -parameters -d /tmp/out/memory -cp \"$CP\" \\\n  $(find presto-memory/src -name '*.java') $(ls /tmp/scratch/*.java 2>/dev/null) 2>&1 | grep -v '^Note' | tail -30\necho \"$CP\" > /tmp/scratch/fullcp.txt\n"
}
~~~

**Result 21**

~~~
Created /tmp/scratch/build.sh.
~~~

#### 22. create

~~~
{
 "path": "/tmp/scratch/ScratchViewMetadata.java",
 "content": "package io.prestosql.plugin.memory;\n\nimport io.prestosql.testing.AbstractTestDistributedQueries;\nimport io.prestosql.testing.QueryRunner;\nimport io.prestosql.testing.sql.TestTable;\nimport org.testng.annotations.Test;\n\n@Test(singleThreaded = true)\npublic class ScratchViewMetadata\n        extends AbstractTestDistributedQueries\n{\n    @Override\n    protected QueryRunner createQueryRunner()\n            throws Exception\n    {\n        return MemoryQueryRunner.createQueryRunner();\n    }\n\n    @Override\n    protected TestTable createTableWithDefaultColumns()\n    {\n        throw new UnsupportedOperationException();\n    }\n}\n"
}
~~~

**Result 22**

~~~
Created /tmp/scratch/ScratchViewMetadata.java.
~~~

#### 23. create

~~~
{
 "path": "/tmp/scratch/run.sh",
 "content": "#!/bin/bash\ncd /tmp/out\njava -Xmx3g -cp \"$(cat /tmp/scratch/fullcp.txt)\" org.testng.TestNG -verbose 2 -d /tmp/out/report -methods \"$1\" 2>&1 | grep -v -e INFO -e DEBUG -e WARN | cut -c1-400 | head -${2:-80}\n"
}
~~~

**Result 23**

~~~
Created /tmp/scratch/run.sh.
~~~

#### 24. bash

~~~
{
 "command": "cd /testbed; git diff --stat; mvn -o -q -pl presto-main -am process-test-classes org.apache.maven.plugins:maven-dependency-plugin:build-classpath -Dmdep.outputFile=/tmp/scratch/cp.txt -Dair.check.skip-all 2>&1 | tail; wc -c /tmp/scratch/cp.txt; grep -n \"abstract\" presto-testing/src/main/java/io/prestosql/testing/AbstractTestDistributedQueries.java; bash /tmp/scratch/build.sh",
 "timeout_s": 600
}
~~~

**Result 24**

~~~
exit code 0, 19.5s
 .../plugin/memory/TestMemoryMetadata.java          | 31 ++++++++++++++++++++++
 .../prestosql/plugin/memory/TestMemorySmoke.java   | 31 ++++++++++++++++++++++
 .../testing/AbstractTestDistributedQueries.java    | 22 +++++++++++++++
 3 files changed, 84 insertions(+)
wc: /tmp/scratch/cp.txt: No such file or directory
84:public abstract class AbstractTestDistributedQueries
1251:    protected abstract TestTable createTableWithDefaultColumns();
cat: /tmp/scratch/cp.txt: No such file or directory
                .add(new DataMappingTestSetup("varchar", "'????ka for the win'", "'????????????????????'"))
                                                                                             ^
presto-testing/src/main/java/io/prestosql/testing/AbstractTestDistributedQueries.java:1324: error: unmappable character (0xBB) for encoding US-ASCII
                .add(new DataMappingTestSetup("varchar", "'????ka for the win'", "'????????????????????'"))
                                                                                              ^
presto-testing/src/main/java/io/prestosql/testing/AbstractTestDistributedQueries.java:1324: error: unmappable character (0xC5) for encoding US-ASCII
                .add(new DataMappingTestSetup("varchar", "'????ka for the win'", "'????????????????????'"))
                                                                                               ^
presto-testing/src/main/java/io/prestosql/testing/AbstractTestDistributedQueries.java:1324: error: unmappable character (0xBB) for encoding US-ASCII
                .add(new DataMappingTestSetup("varchar", "'????ka for the win'", "'????????????????????'"))
                                                                                                ^
presto-testing/src/main/java/io/prestosql/testing/AbstractTestDistributedQueries.java:1324: error: unmappable character (0xC5) for encoding US-ASCII
                .add(new DataMappingTestSetup("varchar", "'????ka for the win'", "'????????????????????'"))
                                                                                                 ^
presto-testing/src/main/java/io/prestosql/testing/AbstractTestDistributedQueries.java:1324: error: unmappable character (0xBB) for encoding US-ASCII
                .add(new DataMappingTestSetup("varchar", "'????ka for the win'", "'????????????????????'"))
                                                                                                  ^
presto-testing/src/main/java/io/prestosql/testing/AbstractTestDistributedQueries.java:1324: error: unmappable character (0xC5) for encoding US-ASCII
                .add(new DataMappingTestSetup("varchar", "'????ka for the win'", "'????????????????????'"))
                                                                                                   ^
presto-testing/src/main/java/io/prestosql/testing/AbstractTestDistributedQueries.java:1324: error: unmappable character (0xBB) for encoding US-ASCII
                .add(new DataMappingTestSetup("varchar", "'????ka for the win'", "'????????????????????'"))
                                                                                                    ^
presto-testing/src/main/java/io/prestosql/testing/AbstractTestDistributedQueries.java:1324: error: unmappable character (0xC5) for encoding US-ASCII
                .add(new DataMappingTestSetup("varchar", "'????ka for the win'", "'????????????????????'"))
                                                                                                     ^
presto-testing/src/main/java/io/prestosql/testing/AbstractTestDistributedQueries.java:1324: error: unmappable character (0xBB) for encoding US-ASCII
                .add(new DataMappingTestSetup("varchar", "'????ka for the win'", "'????????????????????'"))
                                                                                                      ^
52 errors
        ^
  symbol:   method assertQueryFails(String,String)
  location: class TestMemorySmoke
presto-memory/src/test/java/io/prestosql/plugin/memory/TestMemorySmoke.java:242: error: cannot find symbol
        assertUpdate("CREATE TABLE test_table_to_be_renamed (a BIGINT)");
        ^
  symbol:   method assertUpdate(String)
  location: class TestMemorySmoke
presto-memory/src/test/java/io/prestosql/plugin/memory/TestMemorySmoke.java:243: error: cannot find symbol
        assertQueryFails("ALTER TABLE test_table_to_be_renamed RENAME TO memory.test_schema_not_exist.test_table_renamed", "Schema test_schema_not_exist not found");
        ^
  symbol:   method assertQueryFails(String,String)
  location: class TestMemorySmoke
presto-memory/src/test/java/io/prestosql/plugin/memory/TestMemorySmoke.java:244: error: cannot find symbol
        assertUpdate("ALTER TABLE test_table_to_be_renamed RENAME TO test_table_renamed");
        ^
  symbol:   method assertUpdate(String)
  location: class TestMemorySmoke
presto-memory/src/test/java/io/prestosql/plugin/memory/TestMemorySmoke.java:247: error: cannot find symbol
        assertUpdate("CREATE SCHEMA test_different_schema");
        ^
  symbol:   method assertUpdate(String)
  location: class TestMemorySmoke
presto-memory/src/test/java/io/prestosql/plugin/memory/TestMemorySmoke.java:248: error: cannot find symbol
        assertUpdate("ALTER TABLE test_table_renamed RENAME TO test_different_schema.test_table_renamed");
        ^
  symbol:   method assertUpdate(String)
  location: class TestMemorySmoke
100 errors
only showing the first 100 errors, of 138 total; use -Xmaxerrs if you would like to see more

~~~

**Assistant**

~~~
Encoding only; the all-jars classpath will do for the rest.
~~~

#### 25. edit

~~~
{
 "path": "/tmp/scratch/build.sh",
 "old": "javac -nowarn",
 "new": "javac -encoding UTF-8 -nowarn",
 "replace_all": true
}
~~~

**Result 25**

~~~
Edited /tmp/scratch/build.sh (2 replacement(s)).
~~~

#### 26. bash

~~~
{
 "command": "touch /tmp/scratch/cp.txt; bash /tmp/scratch/build.sh; P=io.prestosql.plugin.memory; timeout 500 bash /tmp/scratch/run.sh $P.TestMemoryMetadata.testListTablesIncludesViews,$P.TestMemorySmoke.testViewInJdbcTables,$P.ScratchViewMetadata.testViewMetadata",
 "timeout_s": 600
}
~~~

**Result 26**

~~~
exit code 0, 10.8s
            checkPositionIndex(field, delegateFieldCount + appendedTypes.size());
            ^
  symbol:   method checkPositionIndex(int,int)
  location: class AppendingRecordCursor
presto-testing/src/main/java/io/prestosql/testing/tpch/AppendingRecordSet.java:129: error: cannot find symbol
            checkPositionIndex(field, delegateFieldCount + appendedTypes.size());
            ^
  symbol:   method checkPositionIndex(int,int)
  location: class AppendingRecordCursor
presto-testing/src/main/java/io/prestosql/testing/tpch/AppendingRecordSet.java:141: error: cannot find symbol
            checkPositionIndex(field, delegateFieldCount + appendedTypes.size());
            ^
  symbol:   method checkPositionIndex(int,int)
  location: class AppendingRecordCursor
presto-testing/src/main/java/io/prestosql/testing/tpch/AppendingRecordSet.java:153: error: cannot find symbol
            checkPositionIndex(field, delegateFieldCount + appendedTypes.size());
            ^
  symbol:   method checkPositionIndex(int,int)
  location: class AppendingRecordCursor
presto-testing/src/main/java/io/prestosql/testing/tpch/AppendingRecordSet.java:171: error: cannot find symbol
            checkPositionIndex(field, delegateFieldCount + appendedTypes.size());
            ^
  symbol:   method checkPositionIndex(int,int)
  location: class AppendingRecordCursor
presto-testing/src/main/java/io/prestosql/testing/AbstractTestDistributedQueries.java:1309: error: cannot find symbol
        return ImmutableList.<DataMappingTestSetup>builder()
                            ^
  symbol:   method <DataMappingTestSetup>builder()
  location: class ImmutableList
86 errors
        ^
  symbol:   method assertQueryFails(String,String)
  location: class TestMemorySmoke
presto-memory/src/test/java/io/prestosql/plugin/memory/TestMemorySmoke.java:242: error: cannot find symbol
        assertUpdate("CREATE TABLE test_table_to_be_renamed (a BIGINT)");
        ^
  symbol:   method assertUpdate(String)
  location: class TestMemorySmoke
presto-memory/src/test/java/io/prestosql/plugin/memory/TestMemorySmoke.java:243: error: cannot find symbol
        assertQueryFails("ALTER TABLE test_table_to_be_renamed RENAME TO memory.test_schema_not_exist.test_table_renamed", "Schema test_schema_not_exist not found");
        ^
  symbol:   method assertQueryFails(String,String)
  location: class TestMemorySmoke
presto-memory/src/test/java/io/prestosql/plugin/memory/TestMemorySmoke.java:244: error: cannot find symbol
        assertUpdate("ALTER TABLE test_table_to_be_renamed RENAME TO test_table_renamed");
        ^
  symbol:   method assertUpdate(String)
  location: class TestMemorySmoke
presto-memory/src/test/java/io/prestosql/plugin/memory/TestMemorySmoke.java:247: error: cannot find symbol
        assertUpdate("CREATE SCHEMA test_different_schema");
        ^
  symbol:   method assertUpdate(String)
  location: class TestMemorySmoke
presto-memory/src/test/java/io/prestosql/plugin/memory/TestMemorySmoke.java:248: error: cannot find symbol
        assertUpdate("ALTER TABLE test_table_renamed RENAME TO test_different_schema.test_table_renamed");
        ^
  symbol:   method assertUpdate(String)
  location: class TestMemorySmoke
100 errors
only showing the first 100 errors, of 138 total; use -Xmaxerrs if you would like to see more
[TestNG] [ERROR] No test suite found. Nothing to run
Usage: <main class> [options] The XML suite files to run
  Options:
    -configfailurepolicy
       Configuration failure policy (skip or continue)
    -d
       Output directory
    -dataproviderthreadcount
       Number of threads to use when running data providers
    -excludegroups
       Comma-separated list of group names to  exclude
    -groups
       Comma-separated list of group names to be run
    -junit
       JUnit mode
       Default: false
    -listener
       List of .class files or list of class names implementing ITestListener or
       ISuiteListener
    -methods
       Comma separated of test methods
       Default: []
    -methodselectors
       List of .class files or list of class names implementing IMethodSelector
    -mixed
       Mixed mode - autodetect the type of current test and run it with
       appropriate runner
       Default: false
    -objectfactory
       List of .class files or list of class names implementing
       ITestRunnerFactory
    -parallel
       Parallel mode (methods, tests or classes)
       Possible Values: [tests, methods, classes, instances, none, true, false]
    -port
       The port
    -reporter
       Extended configuration for custom report listener
    -suitename
       Default name of test suite, if not specified in suite definition file or
       source code
    -suitethreadpoolsize
       Size of the thread pool to use to run suites
       Default: 1
    -testclass
       The list of test classes
    -testjar
       A jar file containing the tests
    -testname
       Default name of test, if not specified in suitedefinition file or source
       code
    -testnames
       The list of test names to run
    -testrunfactory, -testRunFactory
       The factory used to create tests
    -threadcount
       Number of threads to use when running tests in parallel
    -usedefaultlisteners
       Whether to use the default listeners
       Default: true
    -log, -verbose
       Level of verbosity
    -xmlpathinjar
       The full path to the xml file inside the jar file (only valid if -testjar
       was specified)
       Default: testng.xml

java.io.FileNotFoundException: /tmp/out/report/testng.css (No such file or directory)
	at java.base/java.io.FileOutputStream.open0(Native Method)
	at java.base/java.io.FileOutputStream.open(FileOutputStream.java:298)
	at java.base/java.io.FileOutputStream.<init>(FileOutputStream.java:237)
	at java.base/java.io.FileOutputStream.<init>(FileOutputStream.java:187)
	at org.testng.internal.Utils.writeResourceToFile(Utils.java:460)
	at org.testng.reporters.HtmlHelper.generateStylesheet(HtmlHelper.java:25)
	at org.testng.reporters.SuiteHTMLReporter.generateReport(SuiteHTMLReporter.java:53)
	at org.testng.TestNG.generateReports(TestNG.java:1184)
	at org.testng.TestNG.run(TestNG.java:1109)
	at org.testng.TestNG.privateMain(TestNG.java:1434)
	at org.testng.TestNG.main(TestNG.java:1403)

~~~

#### 27. bash

~~~
{
 "command": "cd /testbed; mvn -o -X -pl presto-main -am test -DfailIfNoTests=false -Dtest=TestVerifyPrestoMainTestSetup -Dair.check.skip-all > /tmp/scratch/mvn.log 2>&1; grep -n -i \"test classpath\\|test(compact) classpath\" /tmp/scratch/mvn.log | cut -c1-200; tac /tmp/scratch/mvn.log | grep -i -m1 \"test classpath\" | cut -c1-1500; grep -c . /tmp/scratch/mvn.log; find ~/.m2 -name 'guava-*.jar'",
 "timeout_s": 600
}
~~~

**Result 27**

~~~
exit code 0, 17.8s
14048:[DEBUG] Adding to surefire booter test classpath: /root/.m2/repository/org/apache/maven/surefire/surefire-booter/2.22.0/surefire-booter-2.22.0.jar Scope: compile
14049:[DEBUG] Adding to surefire booter test classpath: /root/.m2/repository/org/apache/maven/surefire/surefire-api/2.22.0/surefire-api-2.22.0.jar Scope: compile
14050:[DEBUG] Adding to surefire booter test classpath: /root/.m2/repository/org/apache/maven/surefire/surefire-logger-api/2.22.0/surefire-logger-api-2.22.0.jar Scope: compile
14061:[DEBUG] Adding to surefire test classpath: /root/.m2/repository/org/apache/maven/surefire/surefire-testng/2.22.0/surefire-testng-2.22.0.jar Scope: test
14062:[DEBUG] Adding to surefire test classpath: /root/.m2/repository/org/apache/maven/surefire/common-java5/2.22.0/common-java5-2.22.0.jar Scope: test
14063:[DEBUG] Adding to surefire test classpath: /root/.m2/repository/org/apache/maven/surefire/surefire-api/2.22.0/surefire-api-2.22.0.jar Scope: test
14064:[DEBUG] Adding to surefire test classpath: /root/.m2/repository/org/apache/maven/surefire/surefire-logger-api/2.22.0/surefire-logger-api-2.22.0.jar Scope: test
14065:[DEBUG] Adding to surefire test classpath: /root/.m2/repository/org/apache/maven/surefire/surefire-testng-utils/2.22.0/surefire-testng-utils-2.22.0.jar Scope: test
14066:[DEBUG] Adding to surefire test classpath: /root/.m2/repository/org/apache/maven/surefire/surefire-grouper/2.22.0/surefire-grouper-2.22.0.jar Scope: test
14067:[DEBUG] test classpath:  /testbed/presto-main/target/test-classes  /testbed/presto-main/target/classes  /root/.m2/repository/org/locationtech/jts/jts-core/1.16.1/jts-core-1.16.1.jar  /root/.m2/r
14069:[DEBUG] test(compact) classpath:  test-classes  classes  jts-core-1.16.1.jar  esri-geometry-api-2.2.2.jar  classes  fastutil-8.3.0.jar  commons-math3-3.6.1.jar  classes  classes  classes  classe
[DEBUG] test classpath:  /testbed/presto-main/target/test-classes  /testbed/presto-main/target/classes  /root/.m2/repository/org/locationtech/jts/jts-core/1.16.1/jts-core-1.16.1.jar  /root/.m2/repository/com/esri/geometry/esri-geometry-api/2.2.2/esri-geometry-api-2.2.2.jar  /testbed/presto-geospatial-toolkit/target/classes  /root/.m2/repository/it/unimi/dsi/fastutil/8.3.0/fastutil-8.3.0.jar  /root/.m2/repository/org/apache/commons/commons-math3/3.6.1/commons-math3-3.6.1.jar  /testbed/presto-spi/target/classes  /testbed/presto-array/target/classes  /testbed/presto-client/target/classes  /testbed/presto-parser/target/classes  /root/.m2/repository/org/antlr/antlr4-runtime/4.7.1/antlr4-runtime-4.7.1.jar  /testbed/presto-matching/target/classes  /testbed/presto-memory-context/target/classes  /testbed/presto-plugin-toolkit/target/classes  /root/.m2/repository/io/airlift/parameternames/1.4/parameternames-1.4.jar  /root/.m2/repository/com/google/code/findbugs/jsr305/3.0.2/jsr305-3.0.2.jar  /root/.m2/repository/io/airlift/bootstrap/0.193/bootstrap-0.193.jar  /root/.m2/repository/io/airlift/aircompressor/0.15/aircompressor-0.15.jar  /root/.m2/repository/io/airlift/slice/0.38/slice-0.38.jar  /root/.m2/repository/io/airlift/concurrent/0.193/concurrent-0.193.jar  /root/.m2/repository/io/airlift/node/0.193/node-0.193.jar  /root/.m2/repository/io/airlift/json/0.193/json-0.193.jar  /root/.m2/repository/com/fasterxml/jackson/datatype/jackson-datatype-jdk8/2.10.0/jackson-datatype-jdk8-2.10.0.j
14088
/root/.m2/repository/com/google/guava/guava/26.0-jre/guava-26.0-jre.jar
/root/.m2/repository/com/google/guava/guava/18.0/guava-18.0.jar
/root/.m2/repository/com/google/guava/guava/10.0.1/guava-10.0.1.jar
/root/.m2/repository/com/google/guava/guava/28.1-jre/guava-28.1-jre.jar
/root/.m2/repository/com/google/guava/guava/28.0-jre/guava-28.0-jre.jar

~~~

#### 28. bash

~~~
{
 "command": "cd /testbed; grep -m1 \"\\] test classpath:\" /tmp/scratch/mvn.log | sed 's/.*test classpath: *//; s/  */:/g' > /tmp/scratch/cp.txt; sed -i 's/^JARS=.*/JARS=/' /tmp/scratch/build.sh; bash /tmp/scratch/build.sh; P=io.prestosql.plugin.memory; timeout 500 bash /tmp/scratch/run.sh $P.TestMemoryMetadata.testListTablesIncludesViews,$P.TestMemorySmoke.testViewInJdbcTables,$P.ScratchViewMetadata.testViewMetadata",
 "timeout_s": 600
}
~~~

**Result 28**

~~~
exit code 0, 12.2s
Exception in thread "main" java.lang.UnsupportedClassVersionError: io/prestosql/plugin/memory/TestMemoryMetadata has been compiled by a more recent version of the Java Runtime (class file version 61.0), this version of the Java Runtime only recognizes class file versions up to 55.0
	at java.base/java.lang.ClassLoader.defineClass1(Native Method)
	at java.base/java.lang.ClassLoader.defineClass(ClassLoader.java:1022)
	at java.base/java.security.SecureClassLoader.defineClass(SecureClassLoader.java:174)
	at java.base/jdk.internal.loader.BuiltinClassLoader.defineClass(BuiltinClassLoader.java:800)
	at java.base/jdk.internal.loader.BuiltinClassLoader.findClassOnClassPathOrNull(BuiltinClassLoader.java:698)
	at java.base/jdk.internal.loader.BuiltinClassLoader.loadClassOrNull(BuiltinClassLoader.java:621)
	at java.base/jdk.internal.loader.BuiltinClassLoader.loadClass(BuiltinClassLoader.java:579)
	at java.base/jdk.internal.loader.ClassLoaders$AppClassLoader.loadClass(ClassLoaders.java:178)
	at java.base/java.lang.ClassLoader.loadClass(ClassLoader.java:527)
	at org.testng.internal.ClassHelper.forName(ClassHelper.java:99)
	at org.testng.TestNG.createCommandLineSuitesForMethods(TestNG.java:532)
	at org.testng.TestNG.initializeCommandLineSuites(TestNG.java:877)
	at org.testng.TestNG.run(TestNG.java:1091)
	at org.testng.TestNG.privateMain(TestNG.java:1434)
	at org.testng.TestNG.main(TestNG.java:1403)

~~~

#### 29. bash

~~~
{
 "command": "cd /testbed; sed -i 's/javac -encoding/javac --release 8 -encoding/' /tmp/scratch/build.sh; bash /tmp/scratch/build.sh; P=io.prestosql.plugin.memory; timeout 500 bash /tmp/scratch/run.sh $P.TestMemoryMetadata.testListTablesIncludesViews,$P.TestMemorySmoke.testViewInJdbcTables,$P.ScratchViewMetadata.testViewMetadata",
 "timeout_s": 600
}
~~~

**Result 29**

~~~
exit code 0, 154.6s
[TestNG] Running:
  Command line suite

Dec 22, 2026 4:32:31 PM org.eclipse.jetty.server.Server doStart
Dec 22, 2026 4:32:32 PM org.glassfish.jersey.internal.inject.Providers checkProviderRuntime
Dec 22, 2026 4:32:32 PM org.glassfish.jersey.internal.inject.Providers checkProviderRuntime
Dec 22, 2026 4:32:32 PM org.glassfish.jersey.internal.inject.Providers checkProviderRuntime
Dec 22, 2026 4:32:32 PM org.eclipse.jetty.server.handler.ContextHandler doStart
Dec 22, 2026 4:32:32 PM org.eclipse.jetty.server.AbstractConnector doStart
Dec 22, 2026 4:32:32 PM org.eclipse.jetty.server.Server doStart
Dec 22, 2026 4:32:32 PM io.airlift.log.Logger info
Dec 22, 2026 4:32:32 PM io.airlift.log.Logger info
Dec 22, 2026 4:32:32 PM io.airlift.log.Logger info
Dec 22, 2026 4:32:35 PM org.eclipse.jetty.server.Server doStart
Dec 22, 2026 4:32:35 PM org.glassfish.jersey.internal.inject.Providers checkProviderRuntime
Dec 22, 2026 4:32:35 PM org.glassfish.jersey.internal.inject.Providers checkProviderRuntime
Dec 22, 2026 4:32:35 PM org.glassfish.jersey.internal.inject.Providers checkProviderRuntime
Dec 22, 2026 4:32:35 PM org.glassfish.jersey.internal.inject.Providers checkProviderRuntime
Dec 22, 2026 4:32:35 PM org.glassfish.jersey.internal.inject.Providers checkProviderRuntime
Dec 22, 2026 4:32:35 PM org.glassfish.jersey.internal.inject.Providers checkProviderRuntime
Dec 22, 2026 4:32:35 PM org.eclipse.jetty.server.handler.ContextHandler doStart
Dec 22, 2026 4:32:35 PM org.eclipse.jetty.server.AbstractConnector doStart
Dec 22, 2026 4:32:35 PM org.eclipse.jetty.server.Server doStart
Dec 22, 2026 4:32:35 PM io.airlift.log.Logger info
Dec 22, 2026 4:32:35 PM io.airlift.log.Logger info
Dec 22, 2026 4:32:35 PM io.airlift.log.Logger info
Dec 22, 2026 4:32:36 PM org.eclipse.jetty.server.Server doStart
Dec 22, 2026 4:32:36 PM org.glassfish.jersey.internal.inject.Providers checkProviderRuntime
Dec 22, 2026 4:32:36 PM org.glassfish.jersey.internal.inject.Providers checkProviderRuntime
Dec 22, 2026 4:32:36 PM org.glassfish.jersey.internal.inject.Providers checkProviderRuntime
Dec 22, 2026 4:32:36 PM org.glassfish.jersey.internal.inject.Providers checkProviderRuntime
Dec 22, 2026 4:32:36 PM org.glassfish.jersey.internal.inject.Providers checkProviderRuntime
Dec 22, 2026 4:32:36 PM org.glassfish.jersey.internal.inject.Providers checkProviderRuntime
Dec 22, 2026 4:32:36 PM org.eclipse.jetty.server.handler.ContextHandler doStart
Dec 22, 2026 4:32:36 PM org.eclipse.jetty.server.AbstractConnector doStart
Dec 22, 2026 4:32:36 PM org.eclipse.jetty.server.Server doStart
Dec 22, 2026 4:32:36 PM io.airlift.log.Logger info
Dec 22, 2026 4:32:36 PM io.airlift.log.Logger info
Dec 22, 2026 4:32:36 PM io.airlift.log.Logger info
Dec 22, 2026 4:32:37 PM org.eclipse.jetty.server.Server doStart
Dec 22, 2026 4:32:37 PM org.glassfish.jersey.internal.inject.Providers checkProviderRuntime
Dec 22, 2026 4:32:37 PM org.glassfish.jersey.internal.inject.Providers checkProviderRuntime
Dec 22, 2026 4:32:37 PM org.glassfish.jersey.internal.inject.Providers checkProviderRuntime
Dec 22, 2026 4:32:37 PM org.glassfish.jersey.internal.inject.Providers checkProviderRuntime
Dec 22, 2026 4:32:37 PM org.glassfish.jersey.internal.inject.Providers checkProviderRuntime
Dec 22, 2026 4:32:37 PM org.glassfish.jersey.internal.inject.Providers checkProviderRuntime
Dec 22, 2026 4:32:37 PM org.eclipse.jetty.server.handler.ContextHandler doStart
Dec 22, 2026 4:32:37 PM org.eclipse.jetty.server.AbstractConnector doStart
Dec 22, 2026 4:32:37 PM org.eclipse.jetty.server.Server doStart
Dec 22, 2026 4:32:37 PM io.airlift.log.Logger info
Dec 22, 2026 4:32:37 PM io.airlift.log.Logger info
Dec 22, 2026 4:32:37 PM io.airlift.log.Logger info
Dec 22, 2026 4:32:38 PM org.eclipse.jetty.server.Server doStart
Dec 22, 2026 4:32:38 PM org.glassfish.jersey.internal.inject.Providers checkProviderRuntime
Dec 22, 2026 4:32:38 PM org.glassfish.jersey.internal.inject.Providers checkProviderRuntime
Dec 22, 2026 4:32:38 PM org.glassfish.jersey.internal.inject.Providers checkProviderRuntime
Dec 22, 2026 4:32:38 PM org.glassfish.jersey.internal.inject.Providers checkProviderRuntime
Dec 22, 2026 4:32:38 PM org.glassfish.jersey.internal.inject.Providers checkProviderRuntime
Dec 22, 2026 4:32:38 PM org.glassfish.jersey.internal.inject.Providers checkProviderRuntime
Dec 22, 2026 4:32:38 PM org.glassfish.jersey.internal.inject.Providers checkProviderRuntime
Dec 22, 2026 4:32:38 PM org.glassfish.jersey.internal.inject.Providers checkProviderRuntime
Dec 22, 2026 4:32:38 PM org.glassfish.jersey.internal.inject.Providers checkProviderRuntime
Dec 22, 2026 4:32:38 PM org.glassfish.jersey.internal.inject.Providers checkProviderRuntime
Dec 22, 2026 4:32:38 PM org.glassfish.jersey.internal.inject.Providers checkProviderRuntime
Dec 22, 2026 4:32:38 PM org.glassfish.jersey.internal.inject.Providers checkProviderRuntime
Dec 22, 2026 4:32:38 PM org.glassfish.jersey.internal.inject.Providers checkProviderRuntime
Dec 22, 2026 4:32:38 PM org.glassfish.jersey.internal.inject.Providers checkProviderRuntime
Dec 22, 2026 4:32:38 PM org.glassfish.jersey.internal.inject.Providers checkProviderRuntime
Dec 22, 2026 4:32:38 PM org.glassfish.jersey.internal.inject.Providers checkProviderRuntime
Dec 22, 2026 4:32:38 PM org.glassfish.jersey.internal.Errors logErrors

Dec 22, 2026 4:32:38 PM org.eclipse.jetty.server.handler.ContextHandler doStart
Dec 22, 2026 4:32:38 PM org.eclipse.jetty.server.AbstractConnector doStart
Dec 22, 2026 4:32:38 PM org.eclipse.jetty.server.Server doStart
Dec 22, 2026 4:32:38 PM io.airlift.log.Logger info
Dec 22, 2026 4:32:38 PM io.airlift.log.Logger info
Dec 22, 2026 4:32:38 PM io.airlift.log.Logger info
Dec 22, 2026 4:32:38 PM io.airlift.log.Logger info
Dec 22, 2026 4:32:38 PM io.airlift.log.Logger info
Dec 22, 2026 4:32:38 PM io.airlift.log.Logger info

~~~

**Assistant**

~~~
The harness runs. I'll filter its noise and show the baseline results.
~~~

#### 30. bash

~~~
{
 "command": "sed -i 's/ -e WARN |.*/ -e WARN -e \"^[A-Z][a-z][a-z] [0-9]*, 20\" | grep -A6 -e PASSED -e FAILED -e SKIPPED -e \"Total tests\" | grep -v \"at org.testng\\\\|java.base\" | cut -c1-300/' /tmp/scratch/run.sh; tail -1 /tmp/scratch/run.sh; P=io.prestosql.plugin.memory; timeout 500 bash /tmp/scratch/run.sh $P.TestMemoryMetadata.testListTablesIncludesViews,$P.TestMemorySmoke.testViewInJdbcTables,$P.ScratchViewMetadata.testViewMetadata",
 "timeout_s": 600
}
~~~

**Result 30**

~~~
exit code 0, 156.9s
java -Xmx3g -cp "$(cat /tmp/scratch/fullcp.txt)" org.testng.TestNG -verbose 2 -d /tmp/out/report -methods "$1" 2>&1 | grep -v -e INFO -e DEBUG -e WARN -e "^[A-Z][a-z][a-z] [0-9]*, 20" | grep -A6 -e PASSED -e FAILED -e SKIPPED -e "Total tests" | grep -v "at org.testng\|java.base" | cut -c1-300
FAILED: testListTablesIncludesViews
java.lang.AssertionError: not equal
Actual rows (up to 100 of 0 extra rows shown, 1 rows in total):

Expected rows (up to 100 of 2 missing rows shown, 3 rows in total):
    default.test_view
    test.test_view
--
FAILED: testViewInJdbcTables
java.lang.AssertionError: expected [true] but found [false]
	at io.prestosql.plugin.memory.TestMemorySmoke.testViewInJdbcTables(TestMemorySmoke.java:279)
--
FAILED: testViewMetadata
java.lang.AssertionError: expected row missing: [meta_test_view, VIEW]
All 8 rows:
    [customer, TABLE]
    [orders, TABLE]
    [lineitem, TABLE]
    [part, TABLE]
--
Total tests run: 3, Failures: 3, Skips: 0
===============================================

[TestNG] Time taken by [FailedReporter passed=0 failed=0 skipped=0]: 15 ms
[TestNG] Time taken by org.testng.reporters.XMLReporter@a15e4fd: 9 ms
[TestNG] Time taken by org.testng.reporters.SuiteHTMLReporter@4988c303: 8 ms
[TestNG] Time taken by org.testng.reporters.jq.Main@7ab5b01a: 32 ms

~~~

**Assistant**

~~~
All three fail for the reason in the issue. Now the fix.
~~~

#### 31. edit

~~~
{
 "path": "/testbed/presto-memory/src/main/java/io/prestosql/plugin/memory/MemoryMetadata.java",
 "old": "        return tables.values().stream()\n                .filter(table -> schemaName.map(table.getSchemaName()::equals).orElse(true))\n                .map(TableInfo::getSchemaTableName)\n                .collect(toList());\n    }",
 "new": "        return Stream.concat(tableIds.keySet().stream(), views.keySet().stream())\n                .filter(name -> schemaName.map(name.getSchemaName()::equals).orElse(true))\n                .collect(toImmutableList());\n    }"
}
~~~

**Result 31**

~~~
Edited /testbed/presto-memory/src/main/java/io/prestosql/plugin/memory/MemoryMetadata.java (1 replacement(s)).
~~~

#### 32. edit

~~~
{
 "path": "/testbed/presto-memory/src/main/java/io/prestosql/plugin/memory/MemoryMetadata.java",
 "old": "import static java.util.stream.Collectors.toList;\n",
 "new": ""
}
~~~

**Result 32**

~~~
Edited /testbed/presto-memory/src/main/java/io/prestosql/plugin/memory/MemoryMetadata.java (1 replacement(s)).
~~~

#### 33. edit

~~~
{
 "path": "/testbed/presto-memory/src/main/java/io/prestosql/plugin/memory/MemoryMetadata.java",
 "old": "import java.util.concurrent.atomic.AtomicLong;\n",
 "new": "import java.util.concurrent.atomic.AtomicLong;\nimport java.util.stream.Stream;\n"
}
~~~

**Result 33**

~~~
Edited /testbed/presto-memory/src/main/java/io/prestosql/plugin/memory/MemoryMetadata.java (1 replacement(s)).
~~~

#### 34. edit

~~~
{
 "path": "/testbed/presto-main/src/main/java/io/prestosql/metadata/MetadataManager.java",
 "old": "            return getTableHandle(session, objectName.get())\n                    .map(handle -> ImmutableList.of(objectName.get()))\n                    .orElseGet(ImmutableList::of);\n        }",
 "new": "            // the listing includes views, for which a connector might not provide a table handle\n            if (getTableHandle(session, objectName.get()).isPresent() || getView(session, objectName.get()).isPresent()) {\n                return ImmutableList.of(objectName.get());\n            }\n            return ImmutableList.of();\n        }"
}
~~~

**Result 34**

~~~
Edited /testbed/presto-main/src/main/java/io/prestosql/metadata/MetadataManager.java (1 replacement(s)).
~~~

#### 35. edit

~~~
{
 "path": "/testbed/presto-main/src/main/java/io/prestosql/metadata/Metadata.java",
 "old": "     * Get the names that match the specified table prefix (never null).\n     */\n    List<QualifiedObjectName> listTables(",
 "new": "     * Get the table and view names that match the specified table prefix (never null).\n     */\n    List<QualifiedObjectName> listTables("
}
~~~

**Result 35**

~~~
Edited /testbed/presto-main/src/main/java/io/prestosql/metadata/Metadata.java (1 replacement(s)).
~~~

#### 36. edit

~~~
{
 "path": "/testbed/presto-main/src/main/java/io/prestosql/connector/system/jdbc/TableJdbcTable.java",
 "old": "            Set<SchemaTableName> views = listViews(session, metadata, accessControl, prefix);\n            for (SchemaTableName name : listTables(session, metadata, accessControl, prefix)) {",
 "new": "            Set<SchemaTableName> tables = listTables(session, metadata, accessControl, prefix);\n            Set<SchemaTableName> views = listViews(session, metadata, accessControl, prefix);\n            // some connectors do not include views in the table listing\n            for (SchemaTableName name : union(tables, views)) {"
}
~~~

**Result 36**

~~~
Edited /testbed/presto-main/src/main/java/io/prestosql/connector/system/jdbc/TableJdbcTable.java (1 replacement(s)).
~~~

#### 37. edit

~~~
{
 "path": "/testbed/presto-main/src/main/java/io/prestosql/connector/system/jdbc/TableJdbcTable.java",
 "old": "import static io.prestosql.connector.system.jdbc.FilterUtil.emptyOrEquals;",
 "new": "import static com.google.common.collect.Sets.union;\nimport static io.prestosql.connector.system.jdbc.FilterUtil.emptyOrEquals;"
}
~~~

**Result 37**

~~~
Edited /testbed/presto-main/src/main/java/io/prestosql/connector/system/jdbc/TableJdbcTable.java (1 replacement(s)).
~~~

#### 38. edit

~~~
{
 "path": "/testbed/presto-main/src/main/java/io/prestosql/connector/system/TableCommentSystemTable.java",
 "old": "                    comment = metadata.getTableHandle(session, tableName)\n                            .map(handle -> metadata.getTableMetadata(session, handle))\n                            .map(metadata -> metadata.getMetadata().getComment())\n                            .get();",
 "new": "                    Optional<TableHandle> tableHandle = metadata.getTableHandle(session, tableName);\n                    if (tableHandle.isPresent()) {\n                        comment = metadata.getTableMetadata(session, tableHandle.get()).getMetadata().getComment();\n                    }\n                    else {\n                        // connector might not provide a table handle for a view\n                        comment = metadata.getView(session, tableName).flatMap(ConnectorViewDefinition::getComment);\n                    }"
}
~~~

**Result 38**

~~~
Edited /testbed/presto-main/src/main/java/io/prestosql/connector/system/TableCommentSystemTable.java (1 replacement(s)).
~~~

#### 39. edit

~~~
{
 "path": "/testbed/presto-main/src/main/java/io/prestosql/connector/system/TableCommentSystemTable.java",
 "old": "import io.prestosql.metadata.QualifiedTablePrefix;\n",
 "new": "import io.prestosql.metadata.QualifiedTablePrefix;\nimport io.prestosql.metadata.TableHandle;\n"
}
~~~

**Result 39**

~~~
Edited /testbed/presto-main/src/main/java/io/prestosql/connector/system/TableCommentSystemTable.java (1 replacement(s)).
~~~

#### 40. edit

~~~
{
 "path": "/testbed/presto-main/src/main/java/io/prestosql/connector/system/TableCommentSystemTable.java",
 "old": "import io.prestosql.spi.connector.ConnectorTransactionHandle;\n",
 "new": "import io.prestosql.spi.connector.ConnectorTransactionHandle;\nimport io.prestosql.spi.connector.ConnectorViewDefinition;\n"
}
~~~

**Result 40**

~~~
Edited /testbed/presto-main/src/main/java/io/prestosql/connector/system/TableCommentSystemTable.java (1 replacement(s)).
~~~

#### 41. bash

~~~
{
 "command": "cd /testbed; (mvn -o -q -pl presto-main -am test -DfailIfNoTests=false -Dtest='TestInformationSchemaMetadata,TestMetadataManager,TestVerifyPrestoMainTestSetup' -Dair.check.skip-all 2>&1 | grep -e ERROR -e \"Tests run\" | head -20); sed -i 's#$(find presto-memory/src#$(ls presto-tests/src/test/java/io/prestosql/tests/{TestInformationSchemaConnector,TestMetadataManager}.java) $(find presto-memory/src#' /tmp/scratch/build.sh; bash /tmp/scratch/build.sh; P=io.prestosql.plugin.memory; for t in $(grep -h -A3 \"@Test\" presto-memory/src/test/java/io/prestosql/plugin/memory/TestMemoryMetadata.java | grep -o \"void [a-zA-Z]*\" | cut -c6- | grep -v setUp); do M=$M,$P.TestMemoryMetadata.$t; done; M=${M#,}; for t in testViewInJdbcTables testCreateTableAndViewInNotExistSchema testCreateSchema; do M=$M,$P.TestMemorySmoke.$t; done; M=$M,$P.ScratchViewMetadata.testViewMetadata,$P.ScratchViewMetadata.testShowCreateView; timeout 550 bash /tmp/scratch/run.sh $M; git status --short",
 "timeout_s": 900
}
~~~

**Result 41**

~~~
exit code 0, 63.8s
presto-tests/src/test/java/io/prestosql/tests/TestMetadataManager.java:20: error: cannot find symbol
import io.prestosql.execution.TestingSessionContext;
                             ^
  symbol:   class TestingSessionContext
  location: package io.prestosql.execution
presto-tests/src/test/java/io/prestosql/tests/TestMetadataManager.java:28: error: package io.prestosql.tests.tpch does not exist
import io.prestosql.tests.tpch.TpchQueryRunnerBuilder;
                              ^
presto-tests/src/test/java/io/prestosql/tests/TestMetadataManager.java:59: error: cannot find symbol
        queryRunner = TpchQueryRunnerBuilder.builder().build();
                      ^
  symbol:   variable TpchQueryRunnerBuilder
  location: class TestMetadataManager
presto-tests/src/test/java/io/prestosql/tests/TestMetadataManager.java:120: error: cannot find symbol
                new TestingSessionContext(TEST_SESSION),
                    ^
  symbol:   class TestingSessionContext
  location: class TestMetadataManager
4 errors
 M presto-main/src/main/java/io/prestosql/connector/system/TableCommentSystemTable.java
 M presto-main/src/main/java/io/prestosql/connector/system/jdbc/TableJdbcTable.java
 M presto-main/src/main/java/io/prestosql/metadata/Metadata.java
 M presto-main/src/main/java/io/prestosql/metadata/MetadataManager.java
 M presto-memory/src/main/java/io/prestosql/plugin/memory/MemoryMetadata.java
 M presto-memory/src/test/java/io/prestosql/plugin/memory/TestMemoryMetadata.java
 M presto-memory/src/test/java/io/prestosql/plugin/memory/TestMemorySmoke.java
 M presto-testing/src/main/java/io/prestosql/testing/AbstractTestDistributedQueries.java

~~~

#### 42. create

~~~
{
 "path": "/tmp/h2/io/prestosql/testing/H2QueryRunner.java",
 "content": "package io.prestosql.testing;\n\nimport io.prestosql.Session;\nimport io.prestosql.spi.type.Type;\n\nimport java.io.Closeable;\nimport java.util.Collections;\nimport java.util.List;\n\n// scratch stand-in: only understands a single bigint \"VALUES n\"\npublic class H2QueryRunner\n        implements Closeable\n{\n    @Override\n    public void close() {}\n\n    public MaterializedResult execute(Session session, String sql, List<? extends Type> resultTypes)\n    {\n        long value = Long.parseLong(sql.replace(\"VALUES\", \"\").trim());\n        return new MaterializedResult(Collections.singletonList(new MaterializedRow(MaterializedResult.DEFAULT_PRECISION, value)), resultTypes);\n    }\n}\n"
}
~~~

**Result 42**

~~~
/tmp/h2/io/prestosql/testing/H2QueryRunner.java already exists. Use edit.
~~~

#### 43. bash

~~~
{
 "command": "cd /testbed; sed -i 's#{TestInformationSchemaConnector,TestMetadataManager}#TestInformationSchemaConnector#' /tmp/scratch/build.sh; bash /tmp/scratch/build.sh; P=io.prestosql.plugin.memory; for t in $(grep -h -A3 \"@Test\" presto-memory/src/test/java/io/prestosql/plugin/memory/TestMemoryMetadata.java | grep -o \"void [a-zA-Z]*\" | cut -c6- | grep -v setUp); do M=$M,$P.TestMemoryMetadata.$t; done; M=${M#,}; for t in testViewInJdbcTables testCreateTableAndViewInNotExistSchema testCreateSchema; do M=$M,$P.TestMemorySmoke.$t; done; M=$M,$P.ScratchViewMetadata.testViewMetadata,$P.ScratchViewMetadata.testShowCreateView,io.prestosql.tests.TestInformationSchemaConnector.testMetadataCalls; timeout 550 bash /tmp/scratch/run.sh $M; ls presto-main/target/surefire-reports/*.txt; tail -n3 presto-main/target/surefire-reports/*.txt",
 "timeout_s": 900
}
~~~

#### 44. bash

~~~
{
 "command": "cd /testbed; git diff -- '*/src/main/*' ':!presto-testing'; (mvn -o -pl presto-main,presto-memory checkstyle:check 2>&1 | tail -8); grep -n \"unused\\|^import\" presto-memory/src/main/java/io/prestosql/plugin/memory/MemoryMetadata.java | tail -14",
 "timeout_s": 200
}
~~~

**Result 43**

~~~
exit code 0, 282.2s
PASSED: tableAlreadyExists
PASSED: tableIsCreatedAfterCommits
PASSED: testActiveTableIds
PASSED: testCreateSchema
PASSED: testCreateTableAndViewInNotExistSchema
PASSED: testCreateViewWithReplace
PASSED: testCreateViewWithoutReplace
PASSED: testListTablesIncludesViews
PASSED: testReadTableBeforeCreationCompleted
PASSED: testRenameTable
PASSED: testViews
PASSED: testCreateSchema
PASSED: testCreateTableAndViewInNotExistSchema
PASSED: testViewInJdbcTables
PASSED: testShowCreateView
PASSED: testViewMetadata
FAILED: testMetadataCalls
java.lang.AssertionError: Execution of 'expected' query failed: VALUES 1
	at io.prestosql.testing.QueryAssertions.assertQuery(QueryAssertions.java:160)
	at io.prestosql.testing.QueryAssertions.assertQuery(QueryAssertions.java:102)
	at io.prestosql.testing.AbstractTestQueryFramework.assertQuery(AbstractTestQueryFramework.java:130)
	at io.prestosql.tests.TestInformationSchemaConnector.assertMetadataCalls(TestInformationSchemaConnector.java:274)
--
Total tests run: 17, Failures: 1, Skips: 0
===============================================

[TestNG] Time taken by [FailedReporter passed=0 failed=0 skipped=0]: 20 ms
[TestNG] Time taken by org.testng.reporters.XMLReporter@4a1bb556: 17 ms
[TestNG] Time taken by org.testng.reporters.SuiteHTMLReporter@1ab64f66: 34 ms
[TestNG] Time taken by org.testng.reporters.jq.Main@44e69674: 66 ms
presto-main/target/surefire-reports/TestSuite.txt
presto-main/target/surefire-reports/io.prestosql.tests.TestVerifyPrestoMainTestSetup.txt
==> presto-main/target/surefire-reports/TestSuite.txt <==
Test set: TestSuite
-------------------------------------------------------------------------------
Tests run: 8, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 3.369 s - in TestSuite

==> presto-main/target/surefire-reports/io.prestosql.tests.TestVerifyPrestoMainTestSetup.txt <==
Test set: io.prestosql.tests.TestVerifyPrestoMainTestSetup
-------------------------------------------------------------------------------
Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.486 s - in io.prestosql.tests.TestVerifyPrestoMainTestSetup

~~~

**Result 44**

~~~
exit code 0, 30.4s
diff --git a/presto-main/src/main/java/io/prestosql/connector/system/TableCommentSystemTable.java b/presto-main/src/main/java/io/prestosql/connector/system/TableCommentSystemTable.java
index b11a2c7513..1f6a74f56f 100644
--- a/presto-main/src/main/java/io/prestosql/connector/system/TableCommentSystemTable.java
+++ b/presto-main/src/main/java/io/prestosql/connector/system/TableCommentSystemTable.java
@@ -20,11 +20,13 @@ import io.prestosql.Session;
 import io.prestosql.metadata.Metadata;
 import io.prestosql.metadata.QualifiedObjectName;
 import io.prestosql.metadata.QualifiedTablePrefix;
+import io.prestosql.metadata.TableHandle;
 import io.prestosql.security.AccessControl;
 import io.prestosql.spi.PrestoException;
 import io.prestosql.spi.connector.ConnectorSession;
 import io.prestosql.spi.connector.ConnectorTableMetadata;
 import io.prestosql.spi.connector.ConnectorTransactionHandle;
+import io.prestosql.spi.connector.ConnectorViewDefinition;
 import io.prestosql.spi.connector.InMemoryRecordSet;
 import io.prestosql.spi.connector.InMemoryRecordSet.Builder;
 import io.prestosql.spi.connector.RecordCursor;
@@ -109,10 +111,14 @@ public class TableCommentSystemTable
                 QualifiedObjectName tableName = new QualifiedObjectName(prefix.getCatalogName(), name.getSchemaName(), name.getTableName());
                 Optional<String> comment = Optional.empty();
                 try {
-                    comment = metadata.getTableHandle(session, tableName)
-                            .map(handle -> metadata.getTableMetadata(session, handle))
-                            .map(metadata -> metadata.getMetadata().getComment())
-                            .get();
+                    Optional<TableHandle> tableHandle = metadata.getTableHandle(session, tableName);
+                    if (tableHandle.isPresent()) {
+                        comment = metadata.getTableMetadata(session, tableHandle.get()).getMetadata().getComment();
+                    }
+                    else {
+                        // connector might not provide a table handle for a view
+                        comment = metadata.getView(session, tableName).flatMap(ConnectorViewDefinition::getComment);
+                    }
                 }
                 catch (PrestoException e) {
                     // getTableHandle may throw an exception (e.g. Cassandra connector doesn't allow case insensitive column names)
diff --git a/presto-main/src/main/java/io/prestosql/connector/system/jdbc/TableJdbcTable.java b/presto-main/src/main/java/io/prestosql/connector/system/jdbc/TableJdbcTable.java
index 7e85dd22a7..1e3ed208ea 100644
--- a/presto-main/src/main/java/io/prestosql/connector/system/jdbc/TableJdbcTable.java
+++ b/presto-main/src/main/java/io/prestosql/connector/system/jdbc/TableJdbcTable.java
@@ -32,6 +32,7 @@ import javax.inject.Inject;
 import java.util.Optional;
 import java.util.Set;

+import static com.google.common.collect.Sets.union;
 import static io.prestosql.connector.system.jdbc.FilterUtil.emptyOrEquals;
 import static io.prestosql.connector.system.jdbc.FilterUtil.filter;
 import static io.prestosql.connector.system.jdbc.FilterUtil.stringFilter;
@@ -97,8 +98,10 @@ public class TableJdbcTable
         for (String catalog : filter(listCatalogs(session, metadata, accessControl).keySet(), catalogFilter)) {
             QualifiedTablePrefix prefix = tablePrefix(catalog, schemaFilter, tableFilter);

+            Set<SchemaTableName> tables = listTables(session, metadata, accessControl, prefix);
             Set<SchemaTableName> views = listViews(session, metadata, accessControl, prefix);
-            for (SchemaTableName name : listTables(session, metadata, accessControl, prefix)) {
+            // some connectors do not include views in the table listing
+            for (SchemaTableName name : union(tables, views)) {
                 boolean isView = views.contains(name);
                 if ((includeTables && !isView) || (includeViews && isView)) {
                     table.addRow(tableRow(catalog, name, isView ? "VIEW" : "TABLE"));
diff --git a/presto-main/src/main/java/io/prestosql/metadata/Metadata.java b/presto-main/src/main/java/io/prestosql/metadata/Metadata.java
index b5baf37de6..023944b750 100644
--- a/presto-main/src/main/java/io/prestosql/metadata/Metadata.java
+++ b/presto-main/src/main/java/io/prestosql/metadata/Metadata.java
@@ -116,7 +116,7 @@ public interface Metadata
     TableStatistics getTableStatistics(Session session, TableHandle tableHandle, Constraint constraint);

     /**
-     * Get the names that match the specified table prefix (never null).
+     * Get the table and view names that match the specified table prefix (never null).
      */
     List<QualifiedObjectName> listTables(Session session, QualifiedTablePrefix prefix);

diff --git a/presto-main/src/main/java/io/prestosql/metadata/MetadataManager.java b/presto-main/src/main/java/io/prestosql/metadata/MetadataManager.java
index db569525af..624d0454ac 100644
--- a/presto-main/src/main/java/io/prestosql/metadata/MetadataManager.java
+++ b/presto-main/src/main/java/io/prestosql/metadata/MetadataManager.java
@@ -527,9 +527,11 @@ public final class MetadataManager

         Optional<QualifiedObjectName> objectName = prefix.asQualifiedObjectName();
         if (objectName.isPresent()) {
-            return getTableHandle(session, objectName.get())
-                    .map(handle -> ImmutableList.of(objectName.get()))
-                    .orElseGet(ImmutableList::of);
+            // the listing includes views, for which a connector might not provide a table handle
+            if (getTableHandle(session, objectName.get()).isPresent() || getView(session, objectName.get()).isPresent()) {
+                return ImmutableList.of(objectName.get());
+            }
+            return ImmutableList.of();
         }

         Optional<CatalogMetadata> catalog = getOptionalCatalogMetadata(session, prefix.getCatalogName());
diff --git a/presto-memory/src/main/java/io/prestosql/plugin/memory/MemoryMetadata.java b/presto-memory/src/main/java/io/prestosql/plugin/memory/MemoryMetadata.java
index fc8bf1517c..6a49d02c34 100644
--- a/presto-memory/src/main/java/io/prestosql/plugin/memory/MemoryMetadata.java
+++ b/presto-memory/src/main/java/io/prestosql/plugin/memory/MemoryMetadata.java
@@ -55,6 +55,7 @@ import java.util.OptionalDouble;
 import java.util.OptionalLong;
 import java.util.Set;
 import java.util.concurrent.atomic.AtomicLong;
+import java.util.stream.Stream;

 import static com.google.common.base.Preconditions.checkState;
 import static com.google.common.base.Verify.verify;
@@ -65,7 +66,6 @@ import static io.prestosql.spi.StandardErrorCode.SCHEMA_NOT_EMPTY;
 import static io.prestosql.spi.connector.SampleType.SYSTEM;
 import static java.lang.String.format;
 import static java.util.Objects.requireNonNull;
-import static java.util.stream.Collectors.toList;
 import static java.util.stream.Collectors.toMap;

 @ThreadSafe
@@ -141,10 +141,9 @@ public class MemoryMetadata
     @Override
     public synchronized List<SchemaTableName> listTables(ConnectorSession session, Optional<String> schemaName)
     {
-        return tables.values().stream()
-                .filter(table -> schemaName.map(table.getSchemaName()::equals).orElse(true))
-                .map(TableInfo::getSchemaTableName)
-                .collect(toList());
+        return Stream.concat(tableIds.keySet().stream(), views.keySet().stream())
+                .filter(name -> schemaName.map(name.getSchemaName()::equals).orElse(true))
+                .collect(toImmutableList());
     }

     @Override
[INFO] ------------------------------------------------------------------------
[ERROR] Failed to execute goal org.apache.maven.plugins:maven-checkstyle-plugin:3.1.0:check (default-cli) on project presto-main: You have 100980 Checkstyle violations. -> [Help 1]
[ERROR]
[ERROR] To see the full stack trace of the errors, re-run Maven with the -e switch.
[ERROR] Re-run Maven using the -X switch to enable full debug logging.
[ERROR]
[ERROR] For more information about the errors and possible solutions, please read the following articles:
[ERROR] [Help 1] http://cwiki.apache.org/confluence/display/MAVEN/MojoFailureException
55:import java.util.OptionalLong;
56:import java.util.Set;
57:import java.util.concurrent.atomic.AtomicLong;
58:import java.util.stream.Stream;
60:import static com.google.common.base.Preconditions.checkState;
61:import static com.google.common.base.Verify.verify;
62:import static com.google.common.collect.ImmutableList.toImmutableList;
63:import static io.prestosql.spi.StandardErrorCode.ALREADY_EXISTS;
64:import static io.prestosql.spi.StandardErrorCode.NOT_FOUND;
65:import static io.prestosql.spi.StandardErrorCode.SCHEMA_NOT_EMPTY;
66:import static io.prestosql.spi.connector.SampleType.SYSTEM;
67:import static java.lang.String.format;
68:import static java.util.Objects.requireNonNull;
69:import static java.util.stream.Collectors.toMap;

~~~

**Assistant**

~~~
The metadata-call-count test failed only because my scratch H2 stub wasn't replaced. I'll fix the stub and rerun it. I'll also keep the tables in their previous creation order in the listing.
~~~

#### 45. edit

~~~
{
 "path": "/testbed/presto-memory/src/main/java/io/prestosql/plugin/memory/MemoryMetadata.java",
 "old": "        return Stream.concat(tableIds.keySet().stream(), views.keySet().stream())",
 "new": "        return Stream.concat(tables.values().stream().map(TableInfo::getSchemaTableName), views.keySet().stream())"
}
~~~

**Result 45**

~~~
Edited /testbed/presto-memory/src/main/java/io/prestosql/plugin/memory/MemoryMetadata.java (1 replacement(s)).
~~~

#### 46. edit

~~~
{
 "path": "/tmp/h2/io/prestosql/testing/H2QueryRunner.java",
 "old": "        throw new UnsupportedOperationException(\"no H2 in scratch build\");",
 "new": "        long value = Long.parseLong(sql.replace(\"VALUES\", \"\").trim());\n        return new MaterializedResult(java.util.Collections.singletonList(new MaterializedRow(MaterializedResult.DEFAULT_PRECISION, value)), resultTypes);"
}
~~~

**Result 46**

~~~
Edited /tmp/h2/io/prestosql/testing/H2QueryRunner.java (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 47. bash

~~~
{
 "command": "cd /testbed; bash /tmp/scratch/build.sh; P=io.prestosql.plugin.memory; timeout 800 bash /tmp/scratch/run.sh $P.TestMemoryMetadata.testListTablesIncludesViews,$P.TestMemoryMetadata.testRenameTable,$P.TestMemoryMetadata.tableIsCreatedAfterCommits,$P.TestMemorySmoke.testViewInJdbcTables,$P.TestMemorySmoke.testRenameTable,$P.ScratchViewMetadata.testViewMetadata,io.prestosql.tests.TestInformationSchemaConnector.testMetadataCalls; git status --short",
 "timeout_s": 900
}
~~~

**Result 47**

~~~
exit code 0, 350.7s
PASSED: tableIsCreatedAfterCommits
PASSED: testListTablesIncludesViews
PASSED: testRenameTable
PASSED: testRenameTable
PASSED: testViewInJdbcTables
PASSED: testMetadataCalls
PASSED: testViewMetadata

===============================================
    Command line test
    Tests run: 7, Failures: 0, Skips: 0
===============================================

--
Total tests run: 7, Failures: 0, Skips: 0
===============================================

[TestNG] Time taken by [FailedReporter passed=0 failed=0 skipped=0]: 2 ms
[TestNG] Time taken by org.testng.reporters.XMLReporter@3c9163df: 21 ms
[TestNG] Time taken by org.testng.reporters.SuiteHTMLReporter@d9e61f2: 41 ms
[TestNG] Time taken by org.testng.reporters.jq.Main@1bff70a6: 64 ms
 M presto-main/src/main/java/io/prestosql/connector/system/TableCommentSystemTable.java
 M presto-main/src/main/java/io/prestosql/connector/system/jdbc/TableJdbcTable.java
 M presto-main/src/main/java/io/prestosql/metadata/Metadata.java
 M presto-main/src/main/java/io/prestosql/metadata/MetadataManager.java
 M presto-memory/src/main/java/io/prestosql/plugin/memory/MemoryMetadata.java
 M presto-memory/src/test/java/io/prestosql/plugin/memory/TestMemoryMetadata.java
 M presto-memory/src/test/java/io/prestosql/plugin/memory/TestMemorySmoke.java
 M presto-testing/src/main/java/io/prestosql/testing/AbstractTestDistributedQueries.java

~~~

**Assistant**

~~~
Views in the memory connector now show up in `system.jdbc.tables` with type `VIEW`, both when you list a schema and when you filter by `table_name` or `table_type`.

**Cause:** the connector's `listTables` is supposed to return both tables and views, but the memory connector returned only tables. `system.jdbc.tables` relied on that list alone.

**Changes**
- **`MemoryMetadata.listTables`** now returns tables and views.
- **`TableJdbcTable`** combines the table and view lists, as `information_schema.tables` already does. This should also fix the same gap in Raptor, Accumulo and BigQuery, which leave views out of `listTables`; I didn't run those connectors.
- **`MetadataManager.listTables`** now finds views when asked for one exact name. Before, it only looked for a table.
- **`TableCommentSystemTable`** would have thrown an error on any listed view that has no table handle. It now shows the view's own comment instead, so memory views also appear in `system.metadata.table_comments`.

**Tests:** I added cases to `TestMemoryMetadata`, `TestMemorySmoke` and the shared `AbstractTestDistributedQueries.testViewMetadata`. They cover the issue's example, the name and type filters, renamed and dropped views, and table comments. They failed before the fix and pass now.

**Not fully run:** Maven can't build `presto-testing` or `presto-memory` offline because the `jdbi3-core` dependency is missing. I compiled them with `javac` and a stand-in for the H2 comparison database.
- **Passed:** the new tests, the existing `TestMemoryMetadata` tests, a few `TestMemorySmoke` tests that don't need H2, and the `information_schema` test that counts metadata calls. `TestInformationSchemaMetadata` also passed under Maven.
- **Still to run in CI:** the rest of the smoke tests, the other connectors' suites and the project's code style check.

**Separate problem, not changed:** in the memory connector, `DROP SCHEMA` only checks for tables, so a schema that still contains views can be dropped and its views are left behind.
~~~

Session completed.
