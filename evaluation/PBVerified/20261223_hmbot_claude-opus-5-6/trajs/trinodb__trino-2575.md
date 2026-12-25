# trinodb__trino-2575

Local evaluation result: unresolved.

Submitted patch SHA-256: `ebeb7a55feafbd51196e77b958d8dbea6c6946052cb22e12445a57203c4e8117`

## Submitted run

Claude Code 2.1.355 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
cd /testbed; git log --oneline | head -3; git status --short | head; F=$(find . -name 'InformationSchema*.java' -o -name 'TestInformationSchema*.java' | grep -v target); echo "$F"; cat $(echo "$F" | grep InformationSchemaMetadata.java); cat $(echo "$F" | grep 'InformationSchemaPageSource.java')
~~~

**Result 1**

~~~
exit code 0, 0.4s
d5cb276cd8 Remove extra file status calls in hive writer
77e7acc8ce Convert two-kerberos-hives environment to Launcher
d36b1053d7 Respect DEFAULT in JDBC connectors when inserting
./presto-main/src/main/java/io/prestosql/connector/informationschema/InformationSchemaTableHandle.java
./presto-main/src/main/java/io/prestosql/connector/informationschema/InformationSchemaSplitManager.java
./presto-main/src/main/java/io/prestosql/connector/informationschema/InformationSchemaPageSource.java
./presto-main/src/main/java/io/prestosql/connector/informationschema/InformationSchemaColumnHandle.java
./presto-main/src/main/java/io/prestosql/connector/informationschema/InformationSchemaHandleResolver.java
./presto-main/src/main/java/io/prestosql/connector/informationschema/InformationSchemaSplit.java
./presto-main/src/main/java/io/prestosql/connector/informationschema/InformationSchemaMetadata.java
./presto-main/src/main/java/io/prestosql/connector/informationschema/InformationSchemaPageSourceProvider.java
./presto-main/src/main/java/io/prestosql/connector/informationschema/InformationSchemaTable.java
./presto-main/src/main/java/io/prestosql/connector/informationschema/InformationSchemaTransactionHandle.java
./presto-main/src/main/java/io/prestosql/connector/informationschema/InformationSchemaConnector.java
./presto-main/src/test/java/io/prestosql/metadata/TestInformationSchemaTableHandle.java
./presto-main/src/test/java/io/prestosql/metadata/TestInformationSchemaMetadata.java
./presto-tests/src/test/java/io/prestosql/tests/TestInformationSchemaConnector.java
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
package io.prestosql.connector.informationschema;

import com.google.common.collect.ImmutableList;
import com.google.common.collect.ImmutableMap;
import com.google.common.collect.ImmutableSet;
import io.airlift.slice.Slice;
import io.prestosql.FullConnectorSession;
import io.prestosql.Session;
import io.prestosql.metadata.Metadata;
import io.prestosql.metadata.QualifiedObjectName;
import io.prestosql.metadata.QualifiedTablePrefix;
import io.prestosql.spi.connector.ColumnHandle;
import io.prestosql.spi.connector.ColumnMetadata;
import io.prestosql.spi.connector.ConnectorMetadata;
import io.prestosql.spi.connector.ConnectorSession;
import io.prestosql.spi.connector.ConnectorTableHandle;
import io.prestosql.spi.connector.ConnectorTableMetadata;
import io.prestosql.spi.connector.ConnectorTableProperties;
import io.prestosql.spi.connector.Constraint;
import io.prestosql.spi.connector.ConstraintApplicationResult;
import io.prestosql.spi.connector.LimitApplicationResult;
import io.prestosql.spi.connector.SchemaTableName;
import io.prestosql.spi.connector.SchemaTablePrefix;
import io.prestosql.spi.predicate.Domain;
import io.prestosql.spi.predicate.EquatableValueSet;
import io.prestosql.spi.predicate.NullableValue;
import io.prestosql.spi.predicate.Range;
import io.prestosql.spi.predicate.SortedRangeSet;
import io.prestosql.spi.predicate.TupleDomain;

import java.util.Arrays;
import java.util.Collection;
import java.util.List;
import java.util.Map;
import java.util.Optional;
import java.util.OptionalLong;
import java.util.Set;
import java.util.function.Predicate;
import java.util.stream.Stream;

import static com.google.common.base.Preconditions.checkArgument;
import static com.google.common.base.Preconditions.checkState;
import static com.google.common.base.Verify.verify;
import static com.google.common.collect.ImmutableList.toImmutableList;
import static com.google.common.collect.ImmutableMap.toImmutableMap;
import static com.google.common.collect.ImmutableSet.toImmutableSet;
import static io.airlift.slice.Slices.utf8Slice;
import static io.prestosql.connector.informationschema.InformationSchemaTable.COLUMNS;
import static io.prestosql.connector.informationschema.InformationSchemaTable.INFORMATION_SCHEMA;
import static io.prestosql.connector.informationschema.InformationSchemaTable.TABLES;
import static io.prestosql.connector.informationschema.InformationSchemaTable.TABLE_PRIVILEGES;
import static io.prestosql.connector.informationschema.InformationSchemaTable.VIEWS;
import static io.prestosql.metadata.MetadataUtil.findColumnMetadata;
import static io.prestosql.spi.type.VarcharType.createUnboundedVarcharType;
import static java.util.Locale.ENGLISH;
import static java.util.Objects.requireNonNull;
import static java.util.function.Function.identity;
import static java.util.stream.Collectors.toMap;

public class InformationSchemaMetadata
        implements ConnectorMetadata
{
    private static final InformationSchemaColumnHandle CATALOG_COLUMN_HANDLE = new InformationSchemaColumnHandle("table_catalog");
    private static final InformationSchemaColumnHandle SCHEMA_COLUMN_HANDLE = new InformationSchemaColumnHandle("table_schema");
    private static final InformationSchemaColumnHandle TABLE_NAME_COLUMN_HANDLE = new InformationSchemaColumnHandle("table_name");
    private static final int MAX_PREFIXES_COUNT = 100;

    private final String catalogName;
    private final Metadata metadata;

    public InformationSchemaMetadata(String catalogName, Metadata metadata)
    {
        this.catalogName = requireNonNull(catalogName, "catalogName is null");
        this.metadata = requireNonNull(metadata, "metadata is null");
    }

    @Override
    public List<String> listSchemaNames(ConnectorSession session)
    {
        return ImmutableList.of(INFORMATION_SCHEMA);
    }

    @Override
    public ConnectorTableHan
...[30221 characters omitted]...
moize(() -> {
            Set<QualifiedTablePrefix> prefixes = tableHandle.getPrefixes();
            if (!tableHandle.getLimit().isPresent()) {
                // no limit is used, therefore it doesn't make sense to split information schema query into smaller ones
                return prefixes.iterator();
            }

            if (isTablesEnumeratingTable(table)) {
                if (prefixes.equals(defaultPrefixes(catalogName))) {
                    prefixes = metadata.listSchemaNames(session, catalogName).stream()
                            .map(schema -> new QualifiedTablePrefix(catalogName, schema))
                            .collect(toImmutableSet());
                }
            }
            else {
                checkArgument(prefixes.equals(defaultPrefixes(catalogName)), "Catalog-wise tables have prefixes other than the default one");
            }
            return prefixes.iterator();
        });
        limit = tableHandle.getLimit();

        List<ColumnMetadata> columnMetadata = table.getTableMetadata().getColumns();

        types = columnMetadata.stream()
                .map(ColumnMetadata::getType)
                .collect(toImmutableList());

        pageBuilder = new PageBuilder(types);

        Map<String, Integer> columnNameToChannel = IntStream.range(0, columnMetadata.size())
                .boxed()
                .collect(toImmutableMap(i -> columnMetadata.get(i).getName(), Function.identity()));

        List<Integer> channels = columns.stream()
                .map(columnHandle -> (InformationSchemaColumnHandle) columnHandle)
                .map(columnHandle -> columnNameToChannel.get(columnHandle.getColumnName()))
                .collect(toImmutableList());

        projection = page -> {
            Block[] blocks = new Block[channels.size()];
            for (int i = 0; i < blocks.length; i++) {
                blocks[i] = page.getBlock(channels.get(i));
            }
            return new Page(page.getPositionCount(), blocks);
        };
    }

    @Override
    public long getCompletedBytes()
    {
        return completedBytes;
    }

    @Override
    public long getReadTimeNanos()
    {
        return 0;
    }

    @Override
    public boolean isFinished()
    {
        return closed ||
                (pages.isEmpty() && (!prefixIterator.get().hasNext() || isLimitExhausted()));
    }

    @Override
    public Page getNextPage()
    {
        if (isFinished()) {
            return null;
        }

        if (pages.isEmpty()) {
            buildPages();
        }

        Page page = pages.poll();

        if (page == null) {
            return null;
        }

        memoryUsageBytes -= page.getRetainedSizeInBytes();
        Page outputPage = projection.apply(page);
        completedBytes += outputPage.getSizeInBytes();
        return outputPage;
    }

    @Override
    public long getSystemMemoryUsage()
    {
        return memoryUsageBytes + pageBuilder.getRetainedSizeInBytes();
    }

    @Override
    public void close()
            throws IOException
    {
        closed = true;
    }

    private void buildPages()
    {
        while (pages.isEmpty() && prefixIterator.get().hasNext() && !closed && !isLimitExhausted()) {
            QualifiedTablePrefix prefix = prefixIterator.get().next();
            switch (table) {
                case COLUMNS:
                    addColumnsRecords(prefix);
                    break;
                case TABLES:
                    addTablesRecords(prefix);
                    break;
                case VIEWS:
                    addViewsRecords(prefix);
                    break;
                case SCHEMATA:
                    addSchemataRecords();
                    break;
                case TABLE_PRIVILEGES:
                    addTablePrivilegesRecords(prefix);
                    break;
                case ROLES:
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
                return;
            }
        }
    }

    private void addApplicableRolesRecords()
    {
        for (RoleGrant grant : metadata.listApplicableRoles(session, new PrestoPrincipal(USER, session.getUser()), catalogName)) {
            PrestoPrincipal grantee = grant.getGrantee();
            addRecord(
                    grantee.getName(),
                    grantee.getType().toString(),
                    grant.getRoleName(),
                    grant.isGrantable() ? "YES" : "NO");
            if (isLimitExhausted()) {
                return;
            }
        }
    }

    private void addEnabledRolesRecords()
    {
        for (String role : metadata.listEnabledRoles(session, catalogName)) {
            addRecord(role);
            if (isLimitExhausted()) {
                return;
            }
        }
    }

    private void addRecord(Object... values)
    {
        pageBuilder.declarePosition();
        for (int i = 0; i < types.size(); i++) {
            writeNativeValue(types.get(i), pageBuilder.getBlockBuilder(i), values[i]);
        }
        if (pageBuilder.isFull()) {
            flushPageBuilder();
        }
        recordCount++;
    }

    private void flushPageBuilder()
    {
        if (!pageBuilder.isEmpty()) {
            pages.add(pageBuilder.build());
            memoryUsageBytes += pageBuilder.getRetainedSizeInBytes();
            pageBuilder.reset();
        }
    }

    private boolean isLimitExhausted()
    {
        return limit.isPresent() && recordCount >= limit.getAsLong();
    }
}

~~~

#### 2. bash

~~~
cd /testbed; grep -rln 'information_schema' --include=*.java . | grep /test/; grep -rn "table_name = ''\|table_schema = ''\|table_name=''" --include=*.java . ; cat presto-spi/src/main/java/io/prestosql/spi/connector/SchemaUtil.java presto-spi/src/main/java/io/prestosql/spi/connector/SchemaTablePrefix.java presto-main/src/main/java/io/prestosql/metadata/QualifiedTablePrefix.java presto-main/src/main/java/io/prestosql/metadata/QualifiedObjectName.java presto-main/src/main/java/io/prestosql/metadata/MetadataListing.java | grep -v '^ \*\|^import'
~~~

**Result 2**

~~~
exit code 0, 2.3s
./presto-main/src/test/java/io/prestosql/metadata/TestInformationSchemaTableHandle.java
./presto-main/src/test/java/io/prestosql/metadata/TestInformationSchemaMetadata.java
./presto-parser/src/test/java/io/prestosql/sql/parser/TestStatementBuilder.java
./presto-google-sheets/src/test/java/io/prestosql/plugin/google/sheets/TestGoogleSheets.java
./presto-base-jdbc/src/test/java/io/prestosql/plugin/jdbc/TestJdbcIntegrationSmokeTest.java
./presto-mysql/src/test/java/io/prestosql/plugin/mysql/TestMySqlCaseInsensitiveMapping.java
./presto-mysql/src/test/java/io/prestosql/plugin/mysql/TestMySqlIntegrationSmokeTest.java
./presto-mysql/src/test/java/io/prestosql/plugin/mysql/TestMySqlTypeMapping.java
./presto-tests/src/test/java/io/prestosql/connector/informationschema/BenchmarkInformationSchema.java
./presto-tests/src/test/java/io/prestosql/tests/TestLocalQueries.java
./presto-tests/src/test/java/io/prestosql/tests/TestInformationSchemaConnector.java
./presto-tests/src/test/java/io/prestosql/tests/TestMetadataManager.java
./presto-postgresql/src/test/java/io/prestosql/plugin/postgresql/TestPostgreSqlTypeMapping.java
./presto-postgresql/src/test/java/io/prestosql/plugin/postgresql/TestPostgreSqlIntegrationSmokeTest.java
./presto-postgresql/src/test/java/io/prestosql/plugin/postgresql/TestPostgreSqlCaseInsensitiveMapping.java
./presto-hive/src/test/java/io/prestosql/plugin/hive/TestHiveIntegrationSmokeTest.java
./presto-hive/src/test/java/io/prestosql/plugin/hive/TestHiveRoles.java
./presto-sqlserver/src/test/java/io/prestosql/plugin/sqlserver/TestSqlServerIntegrationSmokeTest.java
./presto-jdbc/src/test/java/io/prestosql/jdbc/TestPrestoDriver.java
./presto-jdbc/src/test/java/io/prestosql/jdbc/TestPrestoDatabaseMetaData.java
./presto-memory/src/test/java/io/prestosql/plugin/memory/TestMemorySmoke.java
./presto-iceberg/src/test/java/io/prestosql/plugin/iceberg/TestIcebergMetadataListing.java
/*
package io.prestosql.spi.connector;

final class SchemaUtil
{
    private SchemaUtil()
    {
    }

    static String checkNotEmpty(String value, String name)
    {
        if (value == null) {
            throw new NullPointerException(name + " is null");
        }
        if (value.isEmpty()) {
            throw new IllegalArgumentException(name + " is empty");
        }
        return value;
    }
}
/*
package io.prestosql.spi.connector;



public class SchemaTablePrefix
{
    private final Optional<String> schemaName;
    private final Optional<String> tableName;

    public SchemaTablePrefix()
    {
        this.schemaName = Optional.empty();
        this.tableName = Optional.empty();
    }

    public SchemaTablePrefix(String schemaName)
    {
        this.schemaName = Optional.of(checkNotEmpty(schemaName, "schemaName"));
        this.tableName = Optional.empty();
    }

    public SchemaTablePrefix(String schemaName, String tableName)
    {
        this.schemaName = Optional.of(checkNotEmpty(schemaName, "schemaName"));
        this.tableName = Optional.of(checkNotEmpty(tableName, "tableName"));
    }

    public Optional<String> getSchema()
    {
        return schemaName;
    }

    public Optional<String> getTable()
    {
        return tableName;
    }

    public boolean matches(SchemaTableName schemaTableName)
    {
        // empty prefix matches everything
        if (isEmpty()) {
            return true;
        }

        if (!schemaName.get().equals(schemaTableName.getSchemaName())) {
            return false;
        }

        return !tableName.isPresent() || tableName.get().equals(schemaTableName.getTableName());
    }

    public boolean isEmpty()
    {
        return !schemaName.isPresent();
    }

    public SchemaTableName toSchemaTableName()
    {
        return toOptionalSchemaTableName()
                .orElseThrow(() -> new IllegalStateException("both schemaName and tableName must be set"));
    }

    public Optional<SchemaTableName> toOptionalSchemaTableName()
    {
        if (schemaName.isPresent() && tableName.isPresent()) {
            return Optional.of(new SchemaTableName(schemaName.get(), tableName.get()));
        }
        return Optional.empty();
    }

    @Override
    public int hashCode()
    {
        return Objects.hash(schemaName, tableName);
    }

    @Override
    public boolean equals(Object obj)
    {
        if (this == obj) {
            return true;
        }
        if (obj == null || getClass() != obj.getClass()) {
            return false;
        }
        final SchemaTablePrefix other = (SchemaTablePrefix) obj;
        return Objects.equals(this.schemaName, other.schemaName) &&
                Objects.equals(this.tableName, other.tableName);
    }

    @Override
    public String toString()
    {
        return schemaName.orElse("*") + '.' + tableName.orElse("*");
    }
}
/*
package io.prestosql.metadata;





@Immutable
public class QualifiedTablePrefix
{
    private final String catalogName;
    private final Optional<String> schemaName;
    private final Optional<String> tableName;

    public QualifiedTablePrefix(String catalogName)
    {
        this.catalogName = checkCatalogName(catalogName);
        this.schemaName = Optional.empty();
        this.tableName = Optional.empty();
    }

    public QualifiedTablePrefix(String catalogName, String schemaName)
    {
        this.catalogName = checkCatalogName(catalogName);
        this.schemaName = Optional.of(checkSchemaName(schemaName));
        this.tableName = Optional.empty();
    }

    public QualifiedTablePrefix(String catalogName, String schemaName, String tableName)
    {
        this.catalogName = checkCatalogName(catalogName);
        this.schemaName = Optional.of(checkSchemaName(schemaName));
        this.tableName = Optional.of(checkTableName(tableName));
    }

    @JsonCreator
    public QualifiedTablePrefix(
            @JsonProperty("catalogName") String catalogName,
            @JsonProperty("schemaName") Optional<String> schemaName,
            @JsonProperty("tableName") Optional<String> tableName)
    {
        checkTableName(catalogName, schemaName, tableName);
        this.catalogName = catalogName;
        this.schemaName = schemaName;
        this.tableName = tableName;
    }

    @JsonProperty
    public String getCatalogName()
    {
        return catalogName;
    }

    @JsonProperty
    public Optional<String> getSchemaName()
    {
        return schemaName;
    }

    @JsonProperty
    public Optional<String> getTableName()
    {
        return tableName;
    }

    public boolean hasSchemaName()
    {
        return schemaName.isPresent();
    }

    public boolean hasTableName()
    {
        return tableName.isPresent();
    }

    public SchemaTablePrefix asSchemaTablePrefix()
    {
        if (!schemaName.isPresent()) {
            return new SchemaTablePrefix();
        }
        else if (!tableName.isPresent()) {
            return new SchemaTablePrefix(schemaName.get());
        }
        else {
            return new SchemaTablePrefix(schemaName.get(), tableName.get());
        }
    }

    public Optional<QualifiedObjectName> asQualifiedObjectName()
    {
        if (tableName.isPresent()) {
            verify(schemaName.isPresent());
            return Optional.of(new QualifiedObjectName(catalogName, schemaName.get(), tableName.get()));
        }

        return Optional.empty();
    }

    public boolean matches(QualifiedObjectName objectName)
    {
        return Objects.equals(catalogName, objectName.getCatalogName())
                && schemaName.map(schema -> Objects.equals(schema, objectName.getSchemaName())).orElse(true)
                && tableName.map(table -> Objects.equals(table, objectName.getObjectName())).orElse(true);
    }

    @Override
    public boolean equals(Object obj)
    {
        if (obj == this) {
            return true;
        }
        if ((obj == null) || (getClass() != obj.getClass())) {
            return false;
        }
        QualifiedTablePrefix o = (QualifiedTablePrefix) obj;
        return Objects.equals(catalogName, o.catalogName) &&
                Objects.equals(schemaName, o.schemaName) &&
                Objects.equals(tableName, o.tableName);
    }

    @Override
    public int hashCode()
    {
        return Objects.hash(catalogName, schemaName, tableName);
    }

    @Override
    public String toString()
    {
        return catalogName + '.' + schemaName.orElse("*") + '.' + tableName.orElse("*");
    }
}
/*
package io.prestosql.metadata;





@Immutable
public class QualifiedObjectName
{
    @JsonCreator
    public static QualifiedObjectName valueOf(String name)
    {
        requireNonNull(name, "name is null");

        ImmutableList<String> ids = ImmutableList.copyOf(Splitter.on('.').split(name));
        checkArgument(ids.size() == 3, "Invalid name %s", name);

        return new QualifiedObjectName(ids.get(0), ids.get(1), ids.get(2));
    }

    private final String catalogName;
    private final String schemaName;
    private final String objectName;

    public QualifiedObjectName(String catalogName, String schemaName, String objectName)
    {
        checkObjectName(catalogName, schemaName, objectName);
        this.catalogName = catalogName;
        this.schemaName = schemaName;
        this.objectName = objectName;
    }

    public String getCatalogName()
    {
        return catalogName;
    }

    public String getSchemaName()
    {
        return schemaName;
    }

    public String getObjectName()
    {
        return objectName;
    }

    public SchemaTableName asSchemaTableName()
    {
        return new SchemaTableName(schemaName, objectName);
    }

    public CatalogSchemaTableName asCatalogSchemaTableName()
    {
        return new CatalogSchemaTableName(catalogName, schemaName, objectName);
    }

    public QualifiedTablePrefix asQualifiedTablePrefix()
    {
        return new QualifiedTablePrefix(catalogName, schemaName, objectName);
    }

    @Override
    public boolean equals(Object obj)
    {
        if (obj == this) {
            return true;
        }
        if ((obj == null) || (getClass() != obj.getClass())) {
            return false;
        }
        QualifiedObjectName o = (QualifiedObjectName) obj;
        return Objects.equals(catalogName, o.catalogName) &&
                Objects.equals(schemaName, o.schemaName) &&
                Objects.equals(objectName, o.objectName);
    }

    @Override
    public int hashCode()
    {
        return Objects.hash(catalogName, schemaName, objectName);
    }

    @JsonValue
    @Override
    public String toString()
    {
        return catalogName + '.' + schemaName + '.' + objectName;
    }

    public static Function<SchemaTableName, QualifiedObjectName> convertFromSchemaTableName(String catalogName)
    {
        return input -> new QualifiedObjectName(catalogName, input.getSchemaName(), input.getTableName());
    }
}
/*
package io.prestosql.metadata;




public final class MetadataListing
{
    private MetadataListing() {}

    public static SortedMap<String, CatalogName> listCatalogs(Session session, Metadata metadata, AccessControl accessControl)
    {
        Map<String, CatalogName> catalogNames = metadata.getCatalogNames(session);
        Set<String> allowedCatalogs = accessControl.filterCatalogs(session.getIdentity(), catalogNames.keySet());

        ImmutableSortedMap.Builder<String, CatalogName> result = ImmutableSortedMap.naturalOrder();
        for (Map.Entry<String, CatalogName> entry : catalogNames.entrySet()) {
            if (allowedCatalogs.contains(entry.getKey())) {
                result.put(entry);
            }
        }
        return result.build();
    }

    public static SortedSet<String> listSchemas(Session session, Metadata metadata, AccessControl accessControl, String catalogName)
    {
        Set<String> schemaNames = ImmutableSet.copyOf(metadata.listSchemaNames(session, catalogName));
        return ImmutableSortedSet.copyOf(accessControl.filterSchemas(session.toSecurityContext(), catalogName, schemaNames));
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

~~~

#### 3. view

~~~
{
 "path": "presto-main/src/main/java/io/prestosql/connector/informationschema/InformationSchemaMetadata.java",
 "start": 68
}
~~~

**Result 3**

~~~
presto-main/src/main/java/io/prestosql/connector/informationschema/InformationSchemaMetadata.java, lines 68-367 of 367
68	import static java.util.Locale.ENGLISH;
69	import static java.util.Objects.requireNonNull;
70	import static java.util.function.Function.identity;
71	import static java.util.stream.Collectors.toMap;
72
73	public class InformationSchemaMetadata
74	        implements ConnectorMetadata
75	{
76	    private static final InformationSchemaColumnHandle CATALOG_COLUMN_HANDLE = new InformationSchemaColumnHandle("table_catalog");
77	    private static final InformationSchemaColumnHandle SCHEMA_COLUMN_HANDLE = new InformationSchemaColumnHandle("table_schema");
78	    private static final InformationSchemaColumnHandle TABLE_NAME_COLUMN_HANDLE = new InformationSchemaColumnHandle("table_name");
79	    private static final int MAX_PREFIXES_COUNT = 100;
80
81	    private final String catalogName;
82	    private final Metadata metadata;
83
84	    public InformationSchemaMetadata(String catalogName, Metadata metadata)
85	    {
86	        this.catalogName = requireNonNull(catalogName, "catalogName is null");
87	        this.metadata = requireNonNull(metadata, "metadata is null");
88	    }
89
90	    @Override
91	    public List<String> listSchemaNames(ConnectorSession session)
92	    {
93	        return ImmutableList.of(INFORMATION_SCHEMA);
94	    }
95
96	    @Override
97	    public ConnectorTableHandle getTableHandle(ConnectorSession connectorSession, SchemaTableName tableName)
98	    {
99	        Optional<InformationSchemaTable> informationSchemaTable = InformationSchemaTable.of(tableName);
100	        if (informationSchemaTable.isPresent()) {
101	            return new InformationSchemaTableHandle(catalogName, informationSchemaTable.get(), defaultPrefixes(catalogName), OptionalLong.empty());
102	        }
103	        return null;
104	    }
105
106	    @Override
107	    public ConnectorTableMetadata getTableMetadata(ConnectorSession session, ConnectorTableHandle tableHandle)
108	    {
109	        InformationSchemaTableHandle informationSchemaTableHandle = (InformationSchemaTableHandle) tableHandle;
110	        return informationSchemaTableHandle.getTable().getTableMetadata();
111	    }
112
113	    @Override
114	    public List<SchemaTableName> listTables(ConnectorSession session, Optional<String> schemaName)
115	    {
116	        if (schemaName.isPresent() && !schemaName.get().equals(INFORMATION_SCHEMA)) {
117	            return ImmutableList.of();
118	        }
119	        return Arrays.stream(InformationSchemaTable.values())
120	                .map(InformationSchemaTable::getSchemaTableName)
121	                .collect(toImmutableList());
122	    }
123
124	    @Override
125	    public ColumnMetadata getColumnMetadata(ConnectorSession session, ConnectorTableHandle tableHandle, ColumnHandle columnHandle)
126	    {
127	        InformationSchemaTableHandle informationSchemaTableHandle = (InformationSchemaTableHandle) tableHandle;
128	        ConnectorTableMetadata tableMetadata = informationSchemaTableHandle.getTable().getTableMetadata();
129
130	        String columnName = ((InformationSchemaColumnHandle) columnHandle).getColumnName();
131
132	        ColumnMetadata columnMetadata = findColumnMetadata(tableMetadata, columnName);
133	        checkArgument(columnMetadata != null, "Column %s on table %s does not exist", columnName, tableMetadata.getTable());
134	        return columnMetadata;
135	    }
136
137	    @Override
138	    public Map<String, ColumnHandle> getColumnHandles(ConnectorSession session, ConnectorTableHandle tableHandle)
139	    {
140	        InformationSchemaTableHandle informationSchemaTableHandle = (InformationSchemaTableHandle) tableHandle;
141
142	        ConnectorTableMetadata tableMetadata = informationSchemaTableHandle.getTable().getTableMetadata();
143
144	        return tableMetadata.getColumns().stream()
145	                .map(ColumnMetadata::getName)
146	                .collect(toMap(identity(), InformationSchemaColumnHandle::new));
147	    }
148
149	    @Override
150	    public Map<SchemaTableName, List<ColumnMetadata>> listTableColumns(ConnectorSession session, SchemaTablePrefix prefix)
151	    {
152	        requireNonNull(prefix, "prefix is null");
153	        return Arrays.stream(InformationSchemaTable.values())
154	                .filter(table -> prefix.matches(table.getSchemaTableName()))
155	                .collect(toImmutableMap(InformationSchemaTable::getSchemaTableName, table -> table.getTableMetadata().getColumns()));
156	    }
157
158	    @Override
159	    public boolean usesLegacyTableLayouts()
160	    {
161	        return false;
162	    }
163
164	    @Override
165	    public ConnectorTableProperties getTableProperties(ConnectorSession session, ConnectorTableHandle table)
166	    {
167	        return new ConnectorTableProperties();
168	    }
169
170	    @Override
171	    public Optional<LimitApplicationResult<ConnectorTableHandle>> applyLimit(ConnectorSession session, ConnectorTableHandle handle, long limit)
172	    {
173	        InformationSchemaTableHandle table = (InformationSchemaTableHandle) handle;
174
175	        if (table.getLimit().isPresent() && table.getLimit().getAsLong() <= limit) {
176	            return Optional.empty();
177	        }
178
179	        return Optional.of(new LimitApplicationResult<>(
180	                new InformationSchemaTableHandle(table.getCatalogName(), table.getTable(), table.getPrefixes(), OptionalLong.of(limit)),
181	                true));
182	    }
183
184	    @Override
185	    public Optional<ConstraintApplicationResult<ConnectorTableHandle>> applyFilter(ConnectorSession session, ConnectorTableHandle handle, Constraint constraint)
186	    {
187	        InformationSchemaTableHandle table = (InformationSchemaTableHandle) handle;
188
189	        if (!isTablesEnumeratingTable(table.getTable()) || !table.getPrefixes().equals(defaultPrefixes(catalogName))) {
190	            return Optional.empty();
191	        }
192
193	        Set<QualifiedTablePrefix> prefixes = getPrefixes(session, table, constraint);
194
195	        if (prefixes.equals(table.getPrefixes())) {
196	            return Optional.empty();
197	        }
198
199	        table = new InformationSchemaTableHandle(table.getCatalogName(), table.getTable(), prefixes, table.getLimit());
200
201	        return Optional.of(new ConstraintApplicationResult<>(table, constraint.getSummary()));
202	    }
203
204	    public static Set<QualifiedTablePrefix> defaultPrefixes(String catalogName)
205	    {
206	        return ImmutableSet.of(new QualifiedTablePrefix(catalogName));
207	    }
208
209	    private Set<QualifiedTablePrefix> getPrefixes(ConnectorSession session, InformationSchemaTableHandle table, Constraint constraint)
210	    {
211	        if (constraint.getSummary().isNone()) {
212	            return ImmutableSet.of();
213	        }
214
215	        Optional<Set<String>> catalogs = filterString(constraint.getSummary(), CATALOG_COLUMN_HANDLE);
216	        if (catalogs.isPresent() && !catalogs.get().contains(table.getCatalogName())) {
217	            return ImmutableSet.of();
218	        }
219
220	        InformationSchemaTable informationSchemaTable = table.getTable();
221	        Set<QualifiedTablePrefix> prefixes = calculatePrefixesWithSchemaName(session, constraint.getSummary(), constraint.predicate());
222	        Set<QualifiedTablePrefix> tablePrefixes = calculatePrefixesWithTableName(informationSchemaTable, session, prefixes, constraint.getSummary(), constraint.predicate());
223	        // in case of high number of prefixes it is better to populate all data and then filter
224	        if (tablePrefixes.size() <= MAX_PREFIXES_COUNT) {
225	            prefixes = tablePrefixes;
226	        }
227	        if (prefixes.size() > MAX_PREFIXES_COUNT) {
228	            // in case of high number of prefixes it is better to populate all data and then filter
229	            prefixes = defaultPrefixes(catalogName);
230	        }
231
232	        return prefixes;
233	    }
234
235	    public static boolean isTablesEnumeratingTable(InformationSchemaTable table)
236	    {
237	        return ImmutableSet.of(COLUMNS, VIEWS, TABLES, TABLE_PRIVILEGES).contains(table);
238	    }
239
240	    private Set<QualifiedTablePrefix> calculatePrefixesWithSchemaName(
241	            ConnectorSession connectorSession,
242	            TupleDomain<ColumnHandle> constraint,
243	            Optional<Predicate<Map<ColumnHandle, NullableValue>>> predicate)
244	    {
245	        Optional<Set<String>> schemas = filterString(constraint, SCHEMA_COLUMN_HANDLE);
246	        if (schemas.isPresent()) {
247	            return schemas.get().stream()
248	                    .filter(this::isLowerCase)
249	                    .filter(schema -> !predicate.isPresent() || predicate.get().test(schemaAsFixedValues(schema)))
250	                    .map(schema -> new QualifiedTablePrefix(catalogName, schema))
251	                    .collect(toImmutableSet());
252	        }
253
254	        if (!predicate.isPresent()) {
255	            return ImmutableSet.of(new QualifiedTablePrefix(catalogName));
256	        }
257
258	        Session session = ((FullConnectorSession) connectorSession).getSession();
259	        return listSchemaNames(session)
260	                .filter(prefix -> predicate.get().test(schemaAsFixedValues(prefix.getSchemaName().get())))
261	                .collect(toImmutableSet());
262	    }
263
264	    private Set<QualifiedTablePrefix> calculatePrefixesWithTableName(
265	            InformationSchemaTable informationSchemaTable,
266	            ConnectorSession connectorSession,
267	            Set<QualifiedTablePrefix> prefixes,
268	            TupleDomain<ColumnHandle> constraint,
269	            Optional<Predicate<Map<ColumnHandle, NullableValue>>> predicate)
270	    {
271	        Session session = ((FullConnectorSession) connectorSession).getSession();
272
273	        Optional<Set<String>> tables = filterString(constraint, TABLE_NAME_COLUMN_HANDLE);
274	        if (tables.isPresent()) {
275	            return prefixes.stream()
276	                    .peek(prefix -> verify(!prefix.asQualifiedObjectName().isPresent()))
277	                    .flatMap(prefix -> prefix.getSchemaName()
278	                            .map(schemaName -> Stream.of(prefix))
279	                            .orElseGet(() -> listSchemaNames(session)))
280	                    .flatMap(prefix -> tables.get().stream()
281	                            .filter(this::isLowerCase)
282	                            .map(table -> new QualifiedObjectName(catalogName, prefix.getSchemaName().get(), table)))
283	                    .filter(objectName -> !isColumnsEnumeratingTable(informationSchemaTable) || metadata.getTableHandle(session, objectName).isPresent() || metadata.getView(session, objectName).isPresent())
284	                    .filter(objectName -> !predicate.isPresent() || predicate.get().test(asFixedValues(objectName)))
285	                    .map(QualifiedObjectName::asQualifiedTablePrefix)
286	                    .collect(toImmutableSet());
287	        }
288
289	        if (!predicate.isPresent() || !isColumnsEnumeratingTable(informationSchemaTable)) {
290	            return prefixes;
291	        }
292
293	        return prefixes.stream()
294	                .flatMap(prefix -> Stream.concat(
295	                        metadata.listTables(session, prefix).stream(),
296	                        metadata.listViews(session, prefix).stream()))
297	                .filter(objectName -> predicate.get().test(asFixedValues(objectName)))
298	                .map(QualifiedObjectName::asQualifiedTablePrefix)
299	                .collect(toImmutableSet());
300	    }
301
302	    private boolean isColumnsEnumeratingTable(InformationSchemaTable table)
303	    {
304	        return COLUMNS.equals(table);
305	    }
306
307	    private Stream<QualifiedTablePrefix> listSchemaNames(Session session)
308	    {
309	        return metadata.listSchemaNames(session, catalogName).stream()
310	                .map(schema -> new QualifiedTablePrefix(catalogName, schema));
311	    }
312
313	    private <T> Optional<Set<String>> filterString(TupleDomain<T> constraint, T column)
314	    {
315	        if (constraint.isNone()) {
316	            return Optional.of(ImmutableSet.of());
317	        }
318
319	        Domain domain = constraint.getDomains().get().get(column);
320	        if (domain == null) {
321	            return Optional.empty();
322	        }
323
324	        if (domain.isSingleValue()) {
325	            return Optional.of(ImmutableSet.of(((Slice) domain.getSingleValue()).toStringUtf8()));
326	        }
327	        if (domain.getValues() instanceof EquatableValueSet) {
328	            Collection<Object> values = ((EquatableValueSet) domain.getValues()).getValues();
329	            return Optional.of(values.stream()
330	                    .map(Slice.class::cast)
331	                    .map(Slice::toStringUtf8)
332	                    .collect(toImmutableSet()));
333	        }
334	        if (domain.getValues() instanceof SortedRangeSet) {
335	            ImmutableSet.Builder<String> result = ImmutableSet.builder();
336	            for (Range range : domain.getValues().getRanges().getOrderedRanges()) {
337	                checkState(!range.isAll()); // Already checked
338	                if (!range.isSingleValue()) {
339	                    return Optional.empty();
340	                }
341
342	                result.add(((Slice) range.getSingleValue()).toStringUtf8());
343	            }
344
345	            return Optional.of(result.build());
346	        }
347	        return Optional.empty();
348	    }
349
350	    private Map<ColumnHandle, NullableValue> schemaAsFixedValues(String schema)
351	    {
352	        return ImmutableMap.of(SCHEMA_COLUMN_HANDLE, new NullableValue(createUnboundedVarcharType(), utf8Slice(schema)));
353	    }
354
355	    private Map<ColumnHandle, NullableValue> asFixedValues(QualifiedObjectName objectName)
356	    {
357	        return ImmutableMap.of(
358	                CATALOG_COLUMN_HANDLE, new NullableValue(createUnboundedVarcharType(), utf8Slice(objectName.getCatalogName())),
359	                SCHEMA_COLUMN_HANDLE, new NullableValue(createUnboundedVarcharType(), utf8Slice(objectName.getSchemaName())),
360	                TABLE_NAME_COLUMN_HANDLE, new NullableValue(createUnboundedVarcharType(), utf8Slice(objectName.getObjectName())));
361	    }
362
363	    private boolean isLowerCase(String value)
364	    {
365	        return value.toLowerCase(ENGLISH).equals(value);
366	    }
367	}
~~~

#### 4. bash

~~~
cd /testbed; sed -n 40,400p presto-main/src/test/java/io/prestosql/metadata/TestInformationSchemaMetadata.java
~~~

**Result 4**

~~~
exit code 0, 0.1s
import io.prestosql.sql.analyzer.FeaturesConfig;
import io.prestosql.testing.TestingConnectorContext;
import io.prestosql.transaction.TransactionId;
import io.prestosql.transaction.TransactionManager;
import org.testng.annotations.Test;

import java.util.Map;
import java.util.Optional;

import static com.google.common.collect.ImmutableSet.toImmutableSet;
import static io.prestosql.connector.CatalogName.createInformationSchemaCatalogName;
import static io.prestosql.connector.CatalogName.createSystemTablesCatalogName;
import static io.prestosql.metadata.MetadataManager.createTestMetadataManager;
import static io.prestosql.spi.type.BigintType.BIGINT;
import static io.prestosql.spi.type.VarcharType.VARCHAR;
import static io.prestosql.testing.TestingSession.testSessionBuilder;
import static io.prestosql.transaction.InMemoryTransactionManager.createTestTransactionManager;
import static java.util.Arrays.stream;
import static org.testng.Assert.assertEquals;
import static org.testng.Assert.assertFalse;

public class TestInformationSchemaMetadata
{
    private final TransactionManager transactionManager;
    private final Metadata metadata;

    public TestInformationSchemaMetadata()
    {
        MockConnectorFactory.Builder builder = MockConnectorFactory.builder();
        MockConnectorFactory mockConnectorFactory = builder.withListSchemaNames(connectorSession -> ImmutableList.of("test_schema"))
                .withListTables((connectorSession, schemaNameOrNull) ->
                        ImmutableList.of(
                                new SchemaTableName("test_schema", "test_view"),
                                new SchemaTableName("test_schema", "another_table")))
                .withGetViews((connectorSession, prefix) -> {
                    ConnectorViewDefinition definition = new ConnectorViewDefinition(
                            "select 1",
                            Optional.of("test_catalog"),
                            Optional.of("test_schema"),
                            ImmutableList.of(new ViewColumn("test", BIGINT.getTypeId())),
                            Optional.empty(),
                            true);
                    SchemaTableName viewName = new SchemaTableName("test_schema", "test_view");
                    return ImmutableMap.of(viewName, definition);
                }).build();
        Connector testConnector = mockConnectorFactory.create("test", ImmutableMap.of(), new TestingConnectorContext());
        CatalogManager catalogManager = new CatalogManager();
        String catalogName = "test_catalog";
        CatalogName catalog = new CatalogName("test_catalog");
        catalogManager.registerCatalog(new Catalog(
                catalogName,
                catalog,
                testConnector,
                createInformationSchemaCatalogName(catalog),
                testConnector,
                createSystemTablesCatalogName(catalog),
                testConnector));
        transactionManager = createTestTransactionManager(catalogManager);
        metadata = createTestMetadataManager(transactionManager, new FeaturesConfig());
    }

    /**
     * Tests information schema predicate pushdown when both schema and table name are specified.
     */
    @Test
    public void testInformationSchemaPredicatePushdown()
    {
        TransactionId transactionId = transactionManager.beginTransaction(false);

        ImmutableMap.Builder<ColumnHandle, Domain> domains = new ImmutableMap.Builder<>();
        domains.put(new InformationSchemaColumnHandle("table_schema"), Domain.singleValue(VARCHAR, Slices.utf8Slice("test_schema")));
        domains.put(new InformationSchemaColumnHandle("table_name"), Domain.singleValue(VARCHAR, Slices.utf8Slice("test_view")));
        Constraint constraint = new Constraint(TupleDomain.withColumnDomains(domains.build()));

        ConnectorSession session = createNewSession(transactionId);
        ConnectorMetadata metadata = new InformationSchemaMetadata("test_catalog", this.metadata);
        InformationSchemaTableHandle tableHandle = (InformationSchemaTableHandle)
                metadata.getTableHandle(session, new SchemaTableName("information_schema", "views"));
        tableHandle = metadata.applyFilter(session, tableHandle, constraint)
                .map(ConstraintApplicationResult::getHandle)
                .map(InformationSchemaTableHandle.class::cast)
                .orElseThrow(AssertionError::new);
        assertEquals(tableHandle.getPrefixes(), ImmutableSet.of(new QualifiedTablePrefix("test_catalog", "test_schema", "test_view")));
    }

    @Test
    public void testInformationSchemaPredicatePushdownWithConstraintPredicate()
    {
        TransactionId transactionId = transactionManager.beginTransaction(false);
        Constraint constraint = new Constraint(TupleDomain.all(), TestInformationSchemaMetadata::testConstraint);

        ConnectorSession session = createNewSession(transactionId);
        ConnectorMetadata metadata = new InformationSchemaMetadata("test_catalog", this.metadata);
        InformationSchemaTableHandle tableHandle = (InformationSchemaTableHandle)
                metadata.getTableHandle(session, new SchemaTableName("information_schema", "columns"));
        tableHandle = metadata.applyFilter(session, tableHandle, constraint)
                .map(ConstraintApplicationResult::getHandle)
                .map(InformationSchemaTableHandle.class::cast)
                .orElseThrow(AssertionError::new);

        assertEquals(tableHandle.getPrefixes(), ImmutableSet.of(new QualifiedTablePrefix("test_catalog", "test_schema", "test_view")));
    }

    @Test
    public void testInformationSchemaPredicatePushdownWithoutSchemaPredicate()
    {
        TransactionId transactionId = transactionManager.beginTransaction(false);

        // predicate without schema predicates should cause schemas to be enumerated when table predicates are present
        ImmutableMap.Builder<ColumnHandle, Domain> domains = new ImmutableMap.Builder<>();
        domains.put(new InformationSchemaColumnHandle("table_name"), Domain.singleValue(VARCHAR, Slices.utf8Slice("test_view")));
        Constraint constraint = new Constraint(TupleDomain.withColumnDomains(domains.build()));

        ConnectorSession session = createNewSession(transactionId);
        ConnectorMetadata metadata = new InformationSchemaMetadata("test_catalog", this.metadata);
        InformationSchemaTableHandle tableHandle = (InformationSchemaTableHandle)
                metadata.getTableHandle(session, new SchemaTableName("information_schema", "views"));
        tableHandle = metadata.applyFilter(session, tableHandle, constraint)
                .map(ConstraintApplicationResult::getHandle)
                .map(InformationSchemaTableHandle.class::cast)
                .orElseThrow(AssertionError::new);
        assertEquals(tableHandle.getPrefixes(), ImmutableSet.of(new QualifiedTablePrefix("test_catalog", "test_schema", "test_view")));
    }

    @Test
    public void testInformationSchemaPredicatePushdownWithoutTablePredicate()
    {
        TransactionId transactionId = transactionManager.beginTransaction(false);

        // predicate without table name predicates should not cause table level prefixes to be evaluated
        ImmutableMap.Builder<ColumnHandle, Domain> domains = new ImmutableMap.Builder<>();
        domains.put(new InformationSchemaColumnHandle("table_schema"), Domain.singleValue(VARCHAR, Slices.utf8Slice("test_schema")));
        Constraint constraint = new Constraint(TupleDomain.withColumnDomains(domains.build()));

        ConnectorSession session = createNewSession(transactionId);
        ConnectorMetadata metadata = new InformationSchemaMetadata("test_catalog", this.metadata);
        InformationSchemaTableHandle tableHandle = (InformationSchemaTableHandle)
                metadata.getTableHandle(session, new SchemaTableName("information_schema", "views"));
        tableHandle = metadata.applyFilter(session, tableHandle, constraint)
                .map(ConstraintApplicationResult::getHandle)
                .map(InformationSchemaTableHandle.class::cast)
                .orElseThrow(AssertionError::new);
        assertEquals(tableHandle.getPrefixes(), ImmutableSet.of(new QualifiedTablePrefix("test_catalog", "test_schema")));
    }

    @Test
    public void testInformationSchemaPredicatePushdownWithConstraintPredicateOnViewsTable()
    {
        TransactionId transactionId = transactionManager.beginTransaction(false);

        // predicate on non columns enumerating table should not cause tables to be enumerated
        Constraint constraint = new Constraint(TupleDomain.all(), TestInformationSchemaMetadata::testConstraint);
        ConnectorSession session = createNewSession(transactionId);
        ConnectorMetadata metadata = new InformationSchemaMetadata("test_catalog", this.metadata);
        InformationSchemaTableHandle tableHandle = (InformationSchemaTableHandle)
                metadata.getTableHandle(session, new SchemaTableName("information_schema", "views"));
        tableHandle = metadata.applyFilter(session, tableHandle, constraint)
                .map(ConstraintApplicationResult::getHandle)
                .map(InformationSchemaTableHandle.class::cast)
                .orElseThrow(AssertionError::new);

        assertEquals(tableHandle.getPrefixes(), ImmutableSet.of(new QualifiedTablePrefix("test_catalog", "test_schema")));
    }

    @Test
    public void testInformationSchemaPredicatePushdownOnCatalogWiseTables()
    {
        TransactionId transactionId = transactionManager.beginTransaction(false);

        // Predicate pushdown shouldn't work for catalog-wise tables because the table prefixes for them are always
        // ImmutableSet.of(new QualifiedTablePrefix(catalogName));
        Constraint constraint = new Constraint(TupleDomain.all());
        ConnectorSession session = createNewSession(transactionId);
        ConnectorMetadata metadata = new InformationSchemaMetadata("test_catalog", this.metadata);
        InformationSchemaTableHandle tableHandle = (InformationSchemaTableHandle)
                metadata.getTableHandle(session, new SchemaTableName("information_schema", "schemata"));
        Optional<ConstraintApplicationResult<ConnectorTableHandle>> result = metadata.applyFilter(session, tableHandle, constraint);
        assertFalse(result.isPresent());
    }

    private static boolean testConstraint(Map<ColumnHandle, NullableValue> bindings)
    {
        // test_schema has a table named "another_table" and we filter that out in this predicate
        NullableValue catalog = bindings.get(new InformationSchemaColumnHandle("table_catalog"));
        NullableValue schema = bindings.get(new InformationSchemaColumnHandle("table_schema"));
        NullableValue table = bindings.get(new InformationSchemaColumnHandle("table_name"));
        boolean isValid = true;
        if (catalog != null) {
            isValid = ((Slice) catalog.getValue()).toStringUtf8().equals("test_catalog");
        }
        if (schema != null) {
            isValid &= ((Slice) schema.getValue()).toStringUtf8().equals("test_schema");
        }
        if (table != null) {
            isValid &= ((Slice) table.getValue()).toStringUtf8().equals("test_view");
        }
        return isValid;
    }

    private static ConnectorSession createNewSession(TransactionId transactionId)
    {
        return testSessionBuilder()
                .setCatalog("test_catalog")
                .setSchema("information_schema")
                .setClientCapabilities(stream(ClientCapabilities.values())
                        .map(ClientCapabilities::toString)
                        .collect(toImmutableSet()))
                .setTransactionId(transactionId)
                .build()
                .toConnectorSession();
    }
}

~~~

#### 5. bash

~~~
cd /testbed; sed -n 14,400p presto-tests/src/test/java/io/prestosql/tests/TestInformationSchemaConnector.java
~~~

**Result 5**

~~~
exit code 0, 0.1s
package io.prestosql.tests;

import com.google.common.collect.ImmutableList;
import com.google.common.collect.ImmutableMap;
import io.prestosql.Session;
import io.prestosql.connector.MockConnectorFactory;
import io.prestosql.plugin.tpch.TpchPlugin;
import io.prestosql.spi.Plugin;
import io.prestosql.spi.connector.ConnectorFactory;
import io.prestosql.spi.connector.SchemaTableName;
import io.prestosql.testing.AbstractTestQueryFramework;
import io.prestosql.testing.DistributedQueryRunner;
import org.testng.annotations.Test;

import java.util.List;
import java.util.Objects;
import java.util.concurrent.atomic.AtomicLong;
import java.util.stream.IntStream;

import static com.google.common.base.MoreObjects.toStringHelper;
import static com.google.common.collect.ImmutableList.toImmutableList;
import static io.prestosql.connector.MockConnectorFactory.Builder.defaultGetColumns;
import static io.prestosql.testing.TestingSession.testSessionBuilder;
import static org.testng.Assert.assertEquals;

@Test(singleThreaded = true)
public class TestInformationSchemaConnector
        extends AbstractTestQueryFramework
{
    private static final AtomicLong LIST_SCHEMAS_CALLS_COUNTER = new AtomicLong();
    private static final AtomicLong LIST_TABLES_CALLS_COUNTER = new AtomicLong();
    private static final AtomicLong GET_COLUMNS_CALLS_COUNTER = new AtomicLong();

    @Test
    public void testBasic()
    {
        assertQuery("SELECT count(*) FROM tpch.information_schema.schemata", "VALUES 10");
        assertQuery("SELECT count(*) FROM tpch.information_schema.tables", "VALUES 80");
        assertQuery("SELECT count(*) FROM tpch.information_schema.columns", "VALUES 583");
        assertQuery("SELECT * FROM tpch.information_schema.schemata ORDER BY 1 DESC, 2 DESC LIMIT 1", "VALUES ('tpch', 'tiny')");
        assertQuery("SELECT * FROM tpch.information_schema.tables ORDER BY 1 DESC, 2 DESC, 3 DESC, 4 DESC LIMIT 1", "VALUES ('tpch', 'tiny', 'supplier', 'BASE TABLE')");
        assertQuery("SELECT * FROM tpch.information_schema.columns ORDER BY 1 DESC, 2 DESC, 3 DESC, 4 DESC LIMIT 1", "VALUES ('tpch', 'tiny', 'supplier', 'suppkey', 1, NULL, 'YES', 'bigint')");
        assertQuery("SELECT count(*) FROM test_catalog.information_schema.columns", "VALUES 3000034");
    }

    @Test
    public void testSchemaNamePredicate()
    {
        assertQuery("SELECT count(*) FROM tpch.information_schema.schemata WHERE schema_name = 'sf1'", "VALUES 1");
        assertQuery("SELECT count(*) FROM tpch.information_schema.tables WHERE table_schema = 'sf1'", "VALUES 8");
        assertQuery("SELECT count(*) FROM tpch.information_schema.columns WHERE table_schema = 'sf1'", "VALUES 61");
        assertQuery("SELECT count(*) FROM tpch.information_schema.columns WHERE table_schema = 'information_schema'", "VALUES 34");
        assertQuery("SELECT count(*) FROM tpch.information_schema.columns WHERE table_schema > 'sf100'", "VALUES 427");
        assertQuery("SELECT count(*) FROM tpch.information_schema.columns WHERE table_schema != 'sf100'", "VALUES 522");
        assertQuery("SELECT count(*) FROM tpch.information_schema.columns WHERE table_schema LIKE 'sf100'", "VALUES 61");
        assertQuery("SELECT count(*) FROM tpch.information_schema.columns WHERE table_schema LIKE 'sf%'", "VALUES 488");
    }

    @Test
    public void testTableNamePredicate()
    {
        assertQuery("SELECT count(*) FROM tpch.information_schema.tables WHERE table_name = 'orders'", "VALUES 9");
        assertQuery("SELECT count(*) FROM tpch.information_schema.tables WHERE table_name = 'ORDERS'", "VALUES 0");
        assertQuery("SELECT count(*) FROM tpch.information_schema.tables WHERE table_name LIKE 'orders'", "VALUES 9");
        assertQuery("SELECT count(*) FROM tpch.information_schema.tables WHERE table_name < 'orders'", "VALUES 30");
        assertQuery("SELECT count(*) FROM tpch.information_schema.tables WHERE table_name LIKE 'part'", "VALUES 9");
        assertQuery("SELECT count(*) FROM tpch.information_schema.tables WHERE table_name LIKE 'part%'", "VALUES 18");
        assertQuery("SELECT count(*) FROM tpch.information_schema.columns WHERE table_name = 'orders'", "VALUES 81");
        assertQuery("SELECT count(*) FROM tpch.information_schema.columns WHERE table_name LIKE 'orders'", "VALUES 81");
        assertQuery("SELECT count(*) FROM tpch.information_schema.columns WHERE table_name < 'orders'", "VALUES 265");
        assertQuery("SELECT count(*) FROM tpch.information_schema.columns WHERE table_name LIKE 'part'", "VALUES 81");
        assertQuery("SELECT count(*) FROM tpch.information_schema.columns WHERE table_name LIKE 'part%'", "VALUES 126");
    }

    @Test
    public void testMixedPredicate()
    {
        assertQuery("SELECT * FROM tpch.information_schema.tables WHERE table_schema = 'sf1' and table_name = 'orders'", "VALUES ('tpch', 'sf1', 'orders', 'BASE TABLE')");
        assertQuery("SELECT count(*) FROM tpch.information_schema.columns WHERE table_schema = 'sf1' and table_name = 'orders'", "VALUES 9");
        assertQuery("SELECT count(*) FROM tpch.information_schema.tables WHERE table_schema > 'sf1' and table_name < 'orders'", "VALUES 24");
        assertQuery("SELECT count(*) FROM tpch.information_schema.columns WHERE table_schema > 'sf1' and table_name < 'orders'", "VALUES 224");
    }

    @Test
    public void testProject()
    {
        assertQuery("SELECT schema_name FROM tpch.information_schema.schemata ORDER BY 1 DESC LIMIT 1", "VALUES 'tiny'");
        assertQuery("SELECT table_name, table_type FROM tpch.information_schema.tables ORDER BY 1 DESC, 2 DESC LIMIT 1", "VALUES ('views', 'BASE TABLE')");
        assertQuery("SELECT column_name, data_type FROM tpch.information_schema.columns ORDER BY 1 DESC, 2 DESC LIMIT 1", "VALUES ('with_hierarchy', 'varchar')");
    }

    @Test
    public void testLimit()
    {
        assertQuery("SELECT count(*) FROM (SELECT * from tpch.information_schema.columns LIMIT 1)", "VALUES 1");
        as
...[675 characters omitted]...
ema.schemata WHERE schema_name LIKE 'test_sch_ma1' AND schema_name IN ('test_schema1', 'test_schema2')",
                "VALUES 1",
                new MetadataCallsCount()
                        .withListSchemasCount(1));
        assertMetadataCalls(
                "SELECT count(*) from test_catalog.information_schema.tables",
                "VALUES 30008",
                new MetadataCallsCount()
                        .withListSchemasCount(1)
                        .withListTablesCount(2));
        assertMetadataCalls(
                "SELECT count(*) from test_catalog.information_schema.tables WHERE table_schema = 'test_schema1'",
                "VALUES 10000",
                new MetadataCallsCount()
                        .withListTablesCount(1));
        assertMetadataCalls(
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

#### 6. bash

~~~
cd /testbed; M=presto-main/src/main/java/io/prestosql; grep -n "QualifiedTablePrefix\|asSchemaTableName" $M/metadata/MetadataManager.java; grep -rln "QualifiedTablePrefix(" --include=*.java . ; grep -n -A12 "static.* check" $M/metadata/MetadataUtil.java; git log --oneline -6 -- $M/connector/informationschema; grep -rn "FilterUtil\|tablePrefix(\|stringFilter(\|tryGetSingleVarcharValue" --include=*.java $M
~~~

**Result 6**

~~~
exit code 0, 0.4s
311:            ConnectorTableHandle tableHandle = metadata.getTableHandle(connectorSession, table.asSchemaTableName());
334:            ConnectorTableHandle tableHandle = metadata.getTableHandleForStatisticsCollection(session.toConnectorSession(catalogName), table.asSchemaTableName(), analyzeProperties);
360:            return metadata.getSystemTable(session.toConnectorSession(catalogName), tableName.asSchemaTableName());
523:    public List<QualifiedObjectName> listTables(Session session, QualifiedTablePrefix prefix)
552:    public Map<QualifiedObjectName, List<ColumnMetadata>> listTableColumns(Session session, QualifiedTablePrefix prefix)
639:        metadata.renameTable(session.toConnectorSession(catalog), tableHandle.getConnectorHandle(), newTableName.asSchemaTableName());
886:    public List<QualifiedObjectName> listViews(Session session, QualifiedTablePrefix prefix)
916:    public Map<QualifiedObjectName, ConnectorViewDefinition> getViews(Session session, QualifiedTablePrefix prefix)
963:            return metadata.getView(connectorSession, viewName.asSchemaTableName());
975:        metadata.createView(session.toConnectorSession(catalogName), viewName.asSchemaTableName(), definition, replace);
988:        metadata.renameView(session.toConnectorSession(catalogName), source.asSchemaTableName(), target.asSchemaTableName());
998:        metadata.dropView(session.toConnectorSession(catalogName), viewName.asSchemaTableName());
1195:        metadata.grantTablePrivileges(session.toConnectorSession(catalogName), tableName.asSchemaTableName(), privileges, grantee, grantOption);
1205:        metadata.revokeTablePrivileges(session.toConnectorSession(catalogName), tableName.asSchemaTableName(), privileges, grantee, grantOption);
1209:    public List<GrantInfo> listTablePrivileges(Session session, QualifiedTablePrefix prefix)
./presto-main/src/main/java/io/prestosql/connector/system/jdbc/FilterUtil.java
./presto-main/src/main/java/io/prestosql/connector/informationschema/InformationSchemaPageSource.java
./presto-main/src/main/java/io/prestosql/connector/informationschema/InformationSchemaMetadata.java
./presto-main/src/main/java/io/prestosql/metadata/QualifiedTablePrefix.java
./presto-main/src/main/java/io/prestosql/metadata/QualifiedObjectName.java
./presto-main/src/main/java/io/prestosql/testing/LocalQueryRunner.java
./presto-main/src/test/java/io/prestosql/metadata/TestQualifiedTablePrefix.java
./presto-main/src/test/java/io/prestosql/metadata/TestInformationSchemaTableHandle.java
./presto-main/src/test/java/io/prestosql/metadata/TestInformationSchemaMetadata.java
./presto-testing/src/main/java/io/prestosql/testing/AbstractTestingPrestoClient.java
50:    public static void checkTableName(String catalogName, Optional<String> schemaName, Optional<String> tableName)
51-    {
52-        checkCatalogName(catalogName);
53-        schemaName.ifPresent(name -> checkLowerCase(name, "schemaName"));
54-        tableName.ifPresent(name -> checkLowerCase(name, "tableName"));
55-
56-        checkArgument(schemaName.isPresent() || !tableName.isPresent(), "tableName specified but schemaName is missing");
57-    }
58-
59:    public static String checkCatalogName(String catalogName)
60-    {
61-        return checkLowerCase(catalogName, "catalogName");
62-    }
63-
64:    public static String checkSchemaName(String schemaName)
65-    {
66-        return checkLowerCase(schemaName, "schemaName");
67-    }
68-
69:    public static String checkTableName(String tableName)
70-    {
71-        return checkLowerCase(tableName, "tableName");
72-    }
73-
74:    public static void checkObjectName(String catalogName, String schemaName, String objectName)
75-    {
76-        checkLowerCase(catalogName, "catalogName");
77-        checkLowerCase(schemaName, "schemaName");
78-        checkLowerCase(objectName, "objectName");
79-    }
80-
81:    public static String checkLowerCase(String value, String name)
82-    {
83-        if (value == null) {
84-            throw new NullPointerException(format("%s is null", name));
85-        }
86-        checkArgument(value.equals(value.toLowerCase(ENGLISH)), "%s is not lowercase: %s", name, value);
87-        return value;
88-    }
89-
90-    public static ColumnMetadata findColumnMetadata(ConnectorTableMetadata tableMetadata, String columnName)
91-    {
92-        for (ColumnMetadata columnMetadata : tableMetadata.getColumns()) {
93-            if (columnName.equals(columnMetadata.getName())) {
81909b8eda Hide non-standard columns in information_schema.columns
b0db0ec31f Do not list schemas explicitly when limit is not set
5a2bf35d39 Restore prefix logging
db542eb67f Improve InformationSchemaTableHandle#toString
c428c24f47 Remove unused variable
c7c3c8c95b Remove unused method
presto-main/src/main/java/io/prestosql/connector/system/jdbc/TableJdbcTable.java:35:import static io.prestosql.connector.system.jdbc.FilterUtil.emptyOrEquals;
presto-main/src/main/java/io/prestosql/connector/system/jdbc/TableJdbcTable.java:36:import static io.prestosql.connector.system.jdbc.FilterUtil.filter;
presto-main/src/main/java/io/prestosql/connector/system/jdbc/TableJdbcTable.java:37:import static io.prestosql.connector.system.jdbc.FilterUtil.stringFilter;
presto-main/src/main/java/io/prestosql/connector/system/jdbc/TableJdbcTable.java:38:import static io.prestosql.connector.system.jdbc.FilterUtil.tablePrefix;
presto-main/src/main/java/io/prestosql/connector/system/jdbc/TableJdbcTable.java:84:        Optional<String> catalogFilter = stringFilter(constraint, 0);
presto-main/src/main/java/io/prestosql/connector/system/jdbc/TableJdbcTable.java:85:        Optional<String> schemaFilter = stringFilter(constraint, 1);
presto-main/src/main/java/io/prestosql/connector/system/jdbc/TableJdbcTable.java:86:        Optional<String> tableFilter = stringFilter(constraint, 2);
presto-main/src/main/java/io/prestosql/connector/system/jdbc/TableJdbcTable.java:87:        Optional<String> typeFilter = stringFilter(constraint, 3);
presto-main/src/main/java/io/prestosql/connector/system/jdbc/TableJdbcTable.java:98:            QualifiedTablePrefix prefix = tablePrefix(catalog, schemaFilter, tableFilter);
presto-main/src/main/java/io/prestosql/connector/system/jdbc/ColumnJdbcTable.java:44:import static io.prestosql.connector.system.jdbc.FilterUtil.filter;
presto-main/src/main/java/io/prestosql/connector/system/jdbc/ColumnJdbcTable.java:45:import static io.prestosql.connector.system.jdbc.FilterUtil.stringFilter;
presto-main/src/main/java/io/prestosql/connector/system/jdbc/ColumnJdbcTable.java:119:        Optional<String> catalogFilter = stringFilter(constraint, 0);
presto-main/src/main/java/io/prestosql/connector/system/jdbc/ColumnJdbcTable.java:120:        Optional<String> schemaFilter = stringFilter(constraint, 1);
presto-main/src/main/java/io/prestosql/connector/system/jdbc/ColumnJdbcTable.java:121:        Optional<String> tableFilter = stringFilter(constraint, 2);
presto-main/src/main/java/io/prestosql/connector/system/jdbc/ColumnJdbcTable.java:125:            QualifiedTablePrefix prefix = FilterUtil.tablePrefix(catalog, schemaFilter, tableFilter);
presto-main/src/main/java/io/prestosql/connector/system/jdbc/SchemaJdbcTable.java:33:import static io.prestosql.connector.system.jdbc.FilterUtil.filter;
presto-main/src/main/java/io/prestosql/connector/system/jdbc/SchemaJdbcTable.java:70:        Optional<String> catalogFilter = FilterUtil.stringFilter(constraint, 1);
presto-main/src/main/java/io/prestosql/connector/system/jdbc/FilterUtil.java:25:public final class FilterUtil
presto-main/src/main/java/io/prestosql/connector/system/jdbc/FilterUtil.java:27:    private FilterUtil() {}
presto-main/src/main/java/io/prestosql/connector/system/jdbc/FilterUtil.java:29:    public static Optional<String> stringFilter(TupleDomain<Integer> constraint, int index)
presto-main/src/main/java/io/prestosql/connector/system/jdbc/FilterUtil.java:47:    public static QualifiedTablePrefix tablePrefix(String catalog, Optional<String> schema, Optional<String> table)
presto-main/src/main/java/io/prestosql/connector/system/TableCommentSystemTable.java:40:import static io.prestosql.connector.system.jdbc.FilterUtil.filter;
presto-main/src/main/java/io/prestosql/connector/system/TableCommentSystemTable.java:41:import static io.prestosql.connector.system.jdbc.FilterUtil.stringFilter;
presto-main/src/main/java/io/prestosql/connector/system/TableCommentSystemTable.java:42:import static io.prestosql.connector.system.jdbc.FilterUtil.tablePrefix;
presto-main/src/main/java/io/prestosql/connector/system/TableCommentSystemTable.java:89:        Optional<String> catalogFilter = stringFilter(constraint, 0);
presto-main/src/main/java/io/prestosql/connector/system/TableCommentSystemTable.java:90:        Optional<String> schemaFilter = stringFilter(constraint, 1);
presto-main/src/main/java/io/prestosql/connector/system/TableCommentSystemTable.java:91:        Optional<String> tableFilter = stringFilter(constraint, 2);
presto-main/src/main/java/io/prestosql/connector/system/TableCommentSystemTable.java:97:            QualifiedTablePrefix prefix = tablePrefix(catalog, schemaFilter, tableFilter);

~~~

#### 7. bash

~~~
cd /testbed; F=presto-main/src/main/java/io/prestosql/metadata/MetadataManager.java; sed -n 215,365p $F; echo =======; sed -n 515,625p $F; echo =====; sed -n 880,970p $F; echo ====; sed -n 1205,1245p $F; grep -n -A25 'getOptionalCatalogMetadata(Session' $F
~~~

**Result 7**

~~~
exit code 0, 0.5s
    }

    public static MetadataManager createTestMetadataManager(CatalogManager catalogManager)
    {
        return createTestMetadataManager(catalogManager, new FeaturesConfig());
    }

    public static MetadataManager createTestMetadataManager(CatalogManager catalogManager, FeaturesConfig featuresConfig)
    {
        return createTestMetadataManager(createTestTransactionManager(catalogManager), featuresConfig);
    }

    public static MetadataManager createTestMetadataManager(TransactionManager transactionManager, FeaturesConfig featuresConfig)
    {
        return new MetadataManager(
                featuresConfig,
                new SessionPropertyManager(),
                new SchemaPropertyManager(),
                new TablePropertyManager(),
                new ColumnPropertyManager(),
                new AnalyzePropertyManager(),
                transactionManager);
    }

    @Override
    public Set<ConnectorCapabilities> getConnectorCapabilities(Session session, CatalogName catalogName)
    {
        return getCatalogMetadata(session, catalogName).getConnectorCapabilities();
    }

    @Override
    public boolean catalogExists(Session session, String catalogName)
    {
        return getOptionalCatalogMetadata(session, catalogName).isPresent();
    }

    private boolean canResolveOperator(OperatorType operatorType, Type returnType, List<? extends Type> argumentTypes)
    {
        FunctionId functionId = toFunctionId(new Signature(
                mangleOperatorName(operatorType),
                returnType.getTypeSignature(),
                argumentTypes.stream().map(Type::getTypeSignature).collect(toImmutableList())));
        try {
            functions.get(functionId);
            return true;
        }
        catch (IllegalStateException e) {
            return false;
        }
    }

    @Override
    public boolean schemaExists(Session session, CatalogSchemaName schema)
    {
        Optional<CatalogMetadata> catalog = getOptionalCatalogMetadata(session, schema.getCatalogName());
        if (!catalog.isPresent()) {
            return false;
        }
        CatalogMetadata catalogMetadata = catalog.get();
        ConnectorSession connectorSession = session.toConnectorSession(catalogMetadata.getCatalogName());
        return catalogMetadata.listConnectorIds().stream()
                .map(catalogMetadata::getMetadataFor)
                .anyMatch(metadata -> metadata.schemaExists(connectorSession, schema.getSchemaName()));
    }

    @Override
    public List<String> listSchemaNames(Session session, String catalogName)
    {
        Optional<CatalogMetadata> catalog = getOptionalCatalogMetadata(session, catalogName);

        ImmutableSet.Builder<String> schemaNames = ImmutableSet.builder();
        if (catalog.isPresent()) {
            CatalogMetadata catalogMetadata = catalog.get();
            ConnectorSession connectorSession = session.toConnectorSession(catalogMetadata.getCatalogName());
            for (CatalogName connectorId : catalogMetadata.listConnectorIds()) {
                ConnectorMetadata metadata = catalogMetadata.getMetadataFor(connectorId);
                metadata.listSchemaNames(connectorSession).stream()
                        .map(schema -> schema.toLowerCase(Locale.ENGLISH))
                        .forEach(schemaNames::add);
            }
        }
        return ImmutableList.copyOf(schemaNames.build());
    }

    @Override
    public Optional<TableHandle> getTableHandle(Session session, QualifiedObjectName table)
    {
        requireNonNull(table, "table is null");

        Optional<CatalogMetadata> catalog = getOptionalCatalogMetadata(session, table.getCatalogName());
        if (catalog.isPresent()) {
            CatalogMetadata catalogMetadata = catalog.get();
            CatalogName catalogName = catalogMetadata.getConnectorId(session, table);
            ConnectorMetadata metadata = catalogMetadata.getMetadataFor(catalogName);

            ConnectorSession connectorSession = session.toConnectorSession(catalogName);
            ConnectorTableHandle tableHandle = metadata.getTableHandle(connectorSession, table.asSchemaTableName());
            if (tableHandle != null) {
                return Optional.of(new TableHandle(
                        catalogName,
                        tableHandle,
                        catalogMetadata.getTransactionHandleFor(catalogName),
                        Optional.empty()));
            }
        }
        return Optional.empty();
    }

    @Override
    public Optional<TableHandle> getTableHandleForStatisticsCollection(Session session, QualifiedObjectName table, Map<String, Object> analyzeProperties)
    {
        requireNonNull(table, "table is null");

        Optional<CatalogMetadata> catalog = getOptionalCatalogMetadata(session, table.getCatalogName());
        if (catalog.isPresent()) {
            CatalogMetadata catalogMetadata = catalog.get();
            CatalogName catalogName = catalogMetadata.getConnectorId(session, table);
            ConnectorMetadata metadata = catalogMetadata.getMetadataFor(catalogName);

            ConnectorTableHandle tableHandle = metadata.getTableHandleForStatisticsCollection(session.toConnectorSession(catalogName), table.asSchemaTableName(), analyzeProperties);
            if (tableHandle != null) {
                return Optional.of(new TableHandle(
                        catalogName,
                        tableHandle,
                        catalogMetadata.getTransactionHandleFor(catalogName),
                        Optional.empty()));
            }
        }
        return Optional.empty();
    }

    @Override
    public Optional<SystemTable> getSystemTable(Session session, QualifiedObjectName tableName)
    {
        requireNonNull(session, "session is null");
        requireNonNull(tableName, "table is null");

        Optional<CatalogMetadata> catalog = getOptionalCatalogMetadata(session, tableName.getCatalogName());
        if (ca
...[3748 characters omitted]...
ImmutableList.builder();
                    for (ViewColumn column : entry.getValue().getColumns()) {
                        try {
                            columns.add(new ColumnMetadata(column.getName(), getType(column.getType())));
                        }
                        catch (TypeNotFoundException e) {
                            throw new PrestoException(INVALID_VIEW, format("Unknown type '%s' for column '%s' in view: %s", column.getType(), column.getName(), entry.getKey()));
                        }
                    }
                    tableColumns.put(entry.getKey(), columns.build());
                }
            }
        }
        return ImmutableMap.copyOf(tableColumns);
    }

    @Override
    public void createSchema(Session session, CatalogSchemaName schema, Map<String, Object> properties)
    {
        CatalogMetadata catalogMetadata = getCatalogMetadataForWrite(session, schema.getCatalogName());
        CatalogName catalogName = catalogMetadata.getCatalogName();
        ConnectorMetadata metadata = catalogMetadata.getMetadata();
        metadata.createSchema(session.toConnectorSession(catalogName), schema.getSchemaName(), properties);
    }

    @Override
    public void dropSchema(Session session, CatalogSchemaName schema)
    {
        CatalogMetadata catalogMetadata = getCatalogMetadataForWrite(session, schema.getCatalogName());
        CatalogName catalogName = catalogMetadata.getCatalogName();
        ConnectorMetadata metadata = catalogMetadata.getMetadata();
        metadata.dropSchema(session.toConnectorSession(catalogName), schema.getSchemaName());
    }

    @Override
    public void renameSchema(Session session, CatalogSchemaName source, String target)
    {
        CatalogMetadata catalogMetadata = getCatalogMetadataForWrite(session, source.getCatalogName());
        CatalogName catalogName = catalogMetadata.getCatalogName();
        ConnectorMetadata metadata = catalogMetadata.getMetadata();
        metadata.renameSchema(session.toConnectorSession(catalogName), source.getSchemaName(), target);
    }

    @Override
    public void createTable(Session session, String catalogName, ConnectorTableMetadata tableMetadata, boolean ignoreExisting)
    {
        CatalogMetadata catalogMetadata = getCatalogMetadataForWrite(session, catalogName);
        CatalogName catalog = catalogMetadata.getCatalogName();
        ConnectorMetadata metadata = catalogMetadata.getMetadata();
        metadata.createTable(session.toConnectorSession(catalog), tableMetadata, ignoreExisting);
=====
    public Map<String, CatalogName> getCatalogNames(Session session)
    {
        return transactionManager.getCatalogNames(session.getRequiredTransactionId());
    }

    @Override
    public List<QualifiedObjectName> listViews(Session session, QualifiedTablePrefix prefix)
    {
        requireNonNull(prefix, "prefix is null");

        Optional<QualifiedObjectName> objectName = prefix.asQualifiedObjectName();
        if (objectName.isPresent()) {
            return getView(session, objectName.get())
                    .map(handle -> ImmutableList.of(objectName.get()))
                    .orElseGet(ImmutableList::of);
        }

        Optional<CatalogMetadata> catalog = getOptionalCatalogMetadata(session, prefix.getCatalogName());

        Set<QualifiedObjectName> views = new LinkedHashSet<>();
        if (catalog.isPresent()) {
            CatalogMetadata catalogMetadata = catalog.get();

            for (CatalogName catalogName : catalogMetadata.listConnectorIds()) {
                ConnectorMetadata metadata = catalogMetadata.getMetadataFor(catalogName);
                ConnectorSession connectorSession = session.toConnectorSession(catalogName);
                metadata.listViews(connectorSession, prefix.getSchemaName()).stream()
                        .map(convertFromSchemaTableName(prefix.getCatalogName()))
                        .filter(prefix::matches)
                        .forEach(views::add);
            }
        }
        return ImmutableList.copyOf(views);
    }

    @Override
    public Map<QualifiedObjectName, ConnectorViewDefinition> getViews(Session session, QualifiedTablePrefix prefix)
    {
        requireNonNull(prefix, "prefix is null");

        Optional<CatalogMetadata> catalog = getOptionalCatalogMetadata(session, prefix.getCatalogName());

        Map<QualifiedObjectName, ConnectorViewDefinition> views = new LinkedHashMap<>();
        if (catalog.isPresent()) {
            CatalogMetadata catalogMetadata = catalog.get();

            SchemaTablePrefix tablePrefix = prefix.asSchemaTablePrefix();
            for (CatalogName catalogName : catalogMetadata.listConnectorIds()) {
                ConnectorMetadata metadata = catalogMetadata.getMetadataFor(catalogName);
                ConnectorSession connectorSession = session.toConnectorSession(catalogName);

                Map<SchemaTableName, ConnectorViewDefinition> viewMap;
                if (tablePrefix.getTable().isPresent()) {
                    viewMap = metadata.getView(connectorSession, tablePrefix.toSchemaTableName())
                            .map(view -> ImmutableMap.of(tablePrefix.toSchemaTableName(), view))
                            .orElse(ImmutableMap.of());
                }
                else {
                    viewMap = metadata.getViews(connectorSession, tablePrefix.getSchema());
                }

                for (Entry<SchemaTableName, ConnectorViewDefinition> entry : viewMap.entrySet()) {
                    QualifiedObjectName viewName = new QualifiedObjectName(
                            prefix.getCatalogName(),
                            entry.getKey().getSchemaName(),
                            entry.getKey().getTableName());
                    views.put(viewName, entry.getValue());
                }
            }
        }
        return ImmutableMap.copyOf(views);
    }

    @Override
    public Optional<ConnectorViewDefinition> getView(Session session, QualifiedObjectName viewName)
    {
        Optional<CatalogMetadata> catalog = getOptionalCatalogMetadata(session, viewName.getCatalogName());
        if (catalog.isPresent()) {
            CatalogMetadata catalogMetadata = catalog.get();
            CatalogName catalogName = catalogMetadata.getConnectorId(session, viewName);
            ConnectorMetadata metadata = catalogMetadata.getMetadataFor(catalogName);

            ConnectorSession connectorSession = session.toConnectorSession(catalogName);
            return metadata.getView(connectorSession, viewName.asSchemaTableName());
        }
        return Optional.empty();
    }

    @Override
    public void createView(Session session, QualifiedObjectName viewName, ConnectorViewDefinition definition, boolean replace)
    {
====
        metadata.revokeTablePrivileges(session.toConnectorSession(catalogName), tableName.asSchemaTableName(), privileges, grantee, grantOption);
    }

    @Override
    public List<GrantInfo> listTablePrivileges(Session session, QualifiedTablePrefix prefix)
    {
        requireNonNull(prefix, "prefix is null");

        Optional<CatalogMetadata> catalog = getOptionalCatalogMetadata(session, prefix.getCatalogName());

        ImmutableSet.Builder<GrantInfo> grantInfos = ImmutableSet.builder();
        if (catalog.isPresent()) {
            CatalogMetadata catalogMetadata = catalog.get();
            ConnectorSession connectorSession = session.toConnectorSession(catalogMetadata.getCatalogName());

            List<CatalogName> connectorIds = prefix.asQualifiedObjectName()
                    .map(qualifiedTableName -> singletonList(catalogMetadata.getConnectorId(session, qualifiedTableName)))
                    .orElseGet(catalogMetadata::listConnectorIds);
            for (CatalogName catalogName : connectorIds) {
                ConnectorMetadata metadata = catalogMetadata.getMetadataFor(catalogName);
                grantInfos.addAll(metadata.listTablePrivileges(connectorSession, prefix.asSchemaTablePrefix()));
            }
        }
        return ImmutableList.copyOf(grantInfos.build());
    }

    //
    // Types
    //

    @Override
    public Type getType(TypeSignature signature)
    {
        return typeRegistry.getType(new InternalTypeManager(this), signature);
    }

    @Override
    public Type fromSqlType(String sqlType)
    {
        return typeRegistry.fromSqlType(new InternalTypeManager(this), sqlType);
    }
1517:    private Optional<CatalogMetadata> getOptionalCatalogMetadata(Session session, String catalogName)
1518-    {
1519-        Optional<CatalogMetadata> optionalCatalogMetadata = transactionManager.getOptionalCatalogMetadata(session.getRequiredTransactionId(), catalogName);
1520-        optionalCatalogMetadata.ifPresent(catalogMetadata -> registerCatalogForQuery(session, catalogMetadata));
1521-        return optionalCatalogMetadata;
1522-    }
1523-
1524-    private CatalogMetadata getCatalogMetadata(Session session, CatalogName catalogName)
1525-    {
1526-        CatalogMetadata catalogMetadata = transactionManager.getCatalogMetadata(session.getRequiredTransactionId(), catalogName);
1527-        registerCatalogForQuery(session, catalogMetadata);
1528-        return catalogMetadata;
1529-    }
1530-
1531-    private CatalogMetadata getCatalogMetadataForWrite(Session session, String catalogName)
1532-    {
1533-        CatalogMetadata catalogMetadata = transactionManager.getCatalogMetadataForWrite(session.getRequiredTransactionId(), catalogName);
1534-        registerCatalogForQuery(session, catalogMetadata);
1535-        return catalogMetadata;
1536-    }
1537-
1538-    private CatalogMetadata getCatalogMetadataForWrite(Session session, CatalogName catalogName)
1539-    {
1540-        CatalogMetadata catalogMetadata = transactionManager.getCatalogMetadataForWrite(session.getRequiredTransactionId(), catalogName);
1541-        registerCatalogForQuery(session, catalogMetadata);
1542-        return catalogMetadata;

~~~

#### 8. bash

~~~
cd /testbed; J=presto-main/src/main/java/io/prestosql/connector/system; sed -n 25,80p $J/jdbc/FilterUtil.java; sed -n 78,125p $J/jdbc/TableJdbcTable.java; sed -n 112,150p $J/jdbc/ColumnJdbcTable.java; sed -n 84,140p $J/TableCommentSystemTable.java; sed -n 80,150p presto-main/src/main/java/io/prestosql/metadata/CatalogMetadata.java; grep -rln "system.jdbc.tables\|table_comments\|system.jdbc.columns" --include=*.java . | grep test
~~~

**Result 8**

~~~
exit code 0, 0.6s
public final class FilterUtil
{
    private FilterUtil() {}

    public static Optional<String> stringFilter(TupleDomain<Integer> constraint, int index)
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
        return METADATA;
    }

    @Override
    public RecordCursor cursor(ConnectorTransactionHandle transactionHandle, ConnectorSession connectorSession, TupleDomain<Integer> constraint)
    {
        Session session = ((FullConnectorSession) connectorSession).getSession();
        Optional<String> catalogFilter = stringFilter(constraint, 0);
        Optional<String> schemaFilter = stringFilter(constraint, 1);
        Optional<String> tableFilter = stringFilter(constraint, 2);

        Builder table = InMemoryRecordSet.builder(METADATA);
        for (String catalog : filter(listCatalogs(session, metadata, accessControl).keySet(), catalogFilter)) {
            QualifiedTablePrefix prefix = FilterUtil.tablePrefix(catalog, schemaFilter, tableFilter);
            for (Entry<SchemaTableName, List<ColumnMetadata>> entry : listTableColumns(session, metadata, accessControl, prefix).entrySet()) {
                addColumnRows(table, catalog, entry.getKey(), entry.getValue());
            }
        }
        return table.build().cursor();
    }

    private static void addColumnRows(Builder builder, String catalog, SchemaTableName tableName, List<ColumnMetadata> columns)
    {
        int ordinalPosition = 1;
        for (ColumnMetadata column : columns) {
            if (column.isHidden()) {
                continue;
            }
            builder.addRow(
                    catalog,
                    tableName.getSchemaName(),
                    tableName.getTableName(),
                    column.getName(),
                    jdbcDataType(column.getType()),
                    column.getType().getDisplayName(),
                    columnSize(column.getType()),
                    0,
                    decimalDigits(column.getType()),
                    numPrecRadix(column.getType()),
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

    public ConnectorMetadata getMetadataFor(CatalogName catalogName)
    {
        if (catalogName.equals(this.catalogName)) {
            return metadata;
        }
        if (catalogName.equals(informationSchemaId)) {
            return informationSchema;
        }
        if (catalogName.equals(systemTablesId)) {
            return systemTables;
        }
        throw new IllegalArgumentException("Unknown connector id: " + catalogName);
    }

    public ConnectorTransactionHandle getTransactionHandleFor(CatalogName catalogName)
    {
        if (catalogName.equals(this.catalogName)) {
            return transactionHandle;
        }
        if (catalogName.equals(informationSchemaId)) {
            return informationSchemaTransactionHandle;
        }
        if (catalogName.equals(systemTablesId)) {
            return systemTablesTransactionHandle;
        }
        throw new IllegalArgumentException("Unknown connector id: " + catalogName);
    }

    public CatalogName getConnectorId(Session session, QualifiedObjectName table)
    {
        if (table.getSchemaName().equals(INFORMATION_SCHEMA_NAME)) {
            return informationSchemaId;
        }

        if (systemTables.getTableHandle(session.toConnectorSession(systemTablesId), table.asSchemaTableName()) != null) {
            return systemTablesId;
        }

        return catalogName;
    }

    public List<CatalogName> listConnectorIds()
    {
        return ImmutableList.of(informationSchemaId, systemTablesId, catalogName);
    }

    public Set<ConnectorCapabilities> getConnectorCapabilities()
    {
        return connectorCapabilities;
    }

    @Override
    public String toString()
    {
        return toStringHelper(this)
                .add("catalogName", catalogName)
                .toString();
    }
}
./presto-hive/src/test/java/io/prestosql/plugin/hive/TestHiveIntegrationSmokeTest.java

~~~

#### 9. bash

~~~
cd /testbed; sed -n '/void testLimit/,/table_schema LIKE/p' presto-tests/src/test/java/io/prestosql/tests/TestInformationSchemaConnector.java | head -60; find . -name MockConnectorFactory.java | xargs sed -n 60,330p; ls ~/.m2/repository/io/prestosql 2>/dev/null; ls -d presto-main/target presto-tests/target presto-spi/target; git log -5 --format='%h %ad %s' -- presto-tests/src/test/java/io/prestosql/tests/TestInformationSchemaConnector.java
~~~

**Result 9**

~~~
exit code 0, 0.3s
    public void testLimit()
    {
        assertQuery("SELECT count(*) FROM (SELECT * from tpch.information_schema.columns LIMIT 1)", "VALUES 1");
        assertQuery("SELECT count(*) FROM (SELECT * FROM tpch.information_schema.columns LIMIT 100)", "VALUES 100");
        assertQuery("SELECT count(*) FROM (SELECT * FROM test_catalog.information_schema.tables LIMIT 10000)", "VALUES 10000");
    }

    @Test(timeOut = 60_000)
    public void testMetadataCalls()
    {
        assertMetadataCalls(
                "SELECT count(*) from test_catalog.information_schema.schemata WHERE schema_name LIKE 'test_sch_ma1'",
                "VALUES 1",
                new MetadataCallsCount()
                        .withListSchemasCount(1));
        assertMetadataCalls(
                "SELECT count(*) from test_catalog.information_schema.schemata WHERE schema_name LIKE 'test_sch_ma1' AND schema_name IN ('test_schema1', 'test_schema2')",
                "VALUES 1",
                new MetadataCallsCount()
                        .withListSchemasCount(1));
        assertMetadataCalls(
                "SELECT count(*) from test_catalog.information_schema.tables",
                "VALUES 30008",
                new MetadataCallsCount()
                        .withListSchemasCount(1)
                        .withListTablesCount(2));
        assertMetadataCalls(
                "SELECT count(*) from test_catalog.information_schema.tables WHERE table_schema = 'test_schema1'",
                "VALUES 10000",
                new MetadataCallsCount()
                        .withListTablesCount(1));
        assertMetadataCalls(
                "SELECT count(*) from test_catalog.information_schema.tables WHERE table_schema LIKE 'test_sch_ma1'",
    private final BiFunction<ConnectorSession, SchemaTablePrefix, Map<SchemaTableName, ConnectorViewDefinition>> getViews;
    private final Function<SchemaTableName, List<ColumnMetadata>> getColumns;

    private MockConnectorFactory(
            Function<ConnectorSession, List<String>> listSchemaNames,
            BiFunction<ConnectorSession, String, List<SchemaTableName>> listTables,
            BiFunction<ConnectorSession, SchemaTablePrefix, Map<SchemaTableName, ConnectorViewDefinition>> getViews,
            Function<SchemaTableName, List<ColumnMetadata>> getColumns)
    {
        this.listSchemaNames = requireNonNull(listSchemaNames, "listSchemaNames is null");
        this.listTables = requireNonNull(listTables, "listTables is null");
        this.getViews = requireNonNull(getViews, "getViews is null");
        this.getColumns = getColumns;
    }

    @Override
    public String getName()
    {
        return "mock";
    }

    @Override
    public ConnectorHandleResolver getHandleResolver()
    {
        return new TpchHandleResolver();
    }

    @Override
    public Connector create(String catalogName, Map<String, String> config, ConnectorContext context)
    {
        return new MockConnector(context, listSchemaNames, listTables, getViews, getColumns);
    }

    public static Builder builder()
    {
        return new Builder();
    }

    private static class MockConnector
            implements Connector
    {
        private final ConnectorContext context;
        private final Function<ConnectorSession, List<String>> listSchemaNames;
        private final BiFunction<ConnectorSession, String, List<SchemaTableName>> listTables;
        private final BiFunction<ConnectorSession, SchemaTablePrefix, Map<SchemaTableName, ConnectorViewDefinition>> getViews;
        private final Function<SchemaTableName, List<ColumnMetadata>> getColumns;

        private MockConnector(
                ConnectorContext context,
                Function<ConnectorSession, List<String>> listSchemaNames,
                BiFunction<ConnectorSession, String, List<SchemaTableName>> listTables,
                BiFunction<ConnectorSession, SchemaTablePrefix, Map<SchemaTableName, ConnectorViewDefinition>> getViews,
                Function<SchemaTableName, List<ColumnMetadata>> getColumns)
        {
            this.context = requireNonNull(context, "context is null");
            this.listSchemaNames = requireNonNull(listSchemaNames, "listSchemaNames is null");
            this.listTables = requireNonNull(listTables, "listTables is null");
            this.getViews = requireNonNull(getViews, "getViews is null");
            this.getColumns = requireNonNull(getColumns, "getColumns is null");
        }

        @Override
        public ConnectorTransactionHandle beginTransaction(IsolationLevel isolationLevel, boolean readOnly)
        {
            return new ConnectorTransactionHandle() {};
        }

        @Override
        public ConnectorMetadata getMetadata(ConnectorTransactionHandle transaction)
        {
            return new MockConnectorMetadata();
        }

        @Override
        public ConnectorSplitManager getSplitManager()
        {
            return new TpchSplitManager(context.getNodeManager(), 1);
        }

        @Override
        public ConnectorRecordSetProvider getRecordSetProvider()
        {
            return new TpchRecordSetProvider();
        }

        private class MockConnectorMetadata
                implements ConnectorMetadata
        {
            @Override
            public List<String> listSchemaNames(ConnectorSession session)
            {
                return listSchemaNames.apply(session);
            }

            @Override
            public ConnectorTableHandle getTableHandle(ConnectorSession session, SchemaTableName tableName)
            {
                return new MockConnectorTableHandle(tableName);
            }

            @Override
            public ConnectorTableMetadata getTableMetadata(ConnectorSession session, ConnectorTableHandle tableHandle)
            {
                MockConnectorTableHandle table = (MockConnectorTableHandle) tableHandle;
                return new ConnectorTableMetadata(table.getTableName(), getColumns.apply(table.getTableName()));
            }

            @Override
            public List<SchemaTableName> listTables(ConnectorSession session, Optional<String> schemaName)
            {
                if (schemaName.isPresent()) {
                    return listTables.apply(session, schemaName.get());
                }
                ImmutableList.Builder<SchemaTableName> tableNames = ImmutableList.builder();
                for (String schema : listSchemaNames(session)) {
                    tableNames.addAll(listTables.apply(session, schema));
                }
                return tableNames.build();
            }

            @Override
            public Map<String, ColumnHandle> getColumnHandles(ConnectorSession session, ConnectorTableHandle tableHandle)
            {
                MockConnectorTableHandle table = (MockConnectorTableHandle) tableHandle;
                return getColumns.apply(table.getTableName()).stream()
                        .collect(toImmutableMap(column -> column.getName(), column -> new TpchColumnHandle(column.getName(), column.getType())));
            }

            @Override
            public ColumnMetadata getColumnMetadata(ConnectorSession session, ConnectorTableHandle tableHandle, ColumnHandle columnHandle)
            {
                TpchColumnHandle tpchColumnHandle = (TpchColumnHandle) columnHandle;
                return new ColumnMetadata(tpchColumnHandle.getColumnName(), tpchColumnHandle.getType());
            }

            @Override
            public Map<SchemaTableName, List<ColumnMetadata>> listTableColumns(ConnectorSession session, SchemaTablePrefix prefix)
            {
                return listTables(session, prefix.getSchema()).stream()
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
            public boolean usesLegacyTableLayouts()
            {
                return false;
            }

            @Override
            public ConnectorTableProperties getTableProperties(ConnectorSession session, ConnectorTableHandle table)
            {
                return new ConnectorTableProperties();
            }

            private class MockConnectorTableHandle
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
            }
        }
    }

    public static final class Builder
    {
        private Function<ConnectorSession, List<String>> listSchemaNames = defaultListSchemaNames();
        private BiFunction<ConnectorSession, String, List<SchemaTableName>> listTables = defaultListTables();
        private BiFunction<ConnectorSession, SchemaTablePrefix, Map<SchemaTableName, ConnectorViewDefinition>> getViews = defaultGetViews();
        private Function<SchemaTableName, List<ColumnMetadata>> getColumns = defaultGetColumns();

        public Builder withListSchemaNames(Function<ConnectorSession, List<String>> listSchemaNames)
        {
            this.listSchemaNames = requireNonNull(listSchemaNames, "listSchemaNames is null");
            return this;
        }

        public Builder withListTables(BiFunction<ConnectorSession, String, List<SchemaTableName>> listTables)
        {
            this.listTables = requireNonNull(listTables, "listTables is null");
            return this;
        }

        public Builder withGetViews(BiFunction<ConnectorSession, SchemaTablePrefix, Map<SchemaTableName, ConnectorViewDefinition>> getViews)
        {
            this.getViews = requireNonNull(getViews, "getViews is null");
            return this;
        }

        public Builder withGetColumns(Function<SchemaTableName, List<ColumnMetadata>> getColumns)
        {
            this.getColumns = requireNonNull(getColumns, "getColumns is null");
            return this;
        }

        public MockConnectorFactory build()
        {
            return new MockConnectorFactory(listSchemaNames, listTables, getViews, getColumns);
        }

        public static Function<ConnectorSession, List<String>> defaultListSchemaNames()
        {
            return (session) -> ImmutableList.of();
        }

        public static BiFunction<ConnectorSession, String, List<SchemaTableName>> defaultListTables()
        {
            return (session, schemaName) -> ImmutableList.of();
        }

        public static BiFunction<ConnectorSession, SchemaTablePrefix, Map<SchemaTableName, ConnectorViewDefinition>> defaultGetViews()
        {
            return (session, schemaTablePrefix) -> ImmutableMap.of();
        }

        public static Function<SchemaTableName, List<ColumnMetadata>> defaultGetColumns()
        {
            return table -> IntStream.range(0, 100)
                    .boxed()
                    .map(i -> new ColumnMetadata("column_" + i, createUnboundedVarcharType()))
                    .collect(toImmutableList());
        }
    }
}
presto-maven-plugin
tpch
ls: cannot access 'presto-tests/target': No such file or directory
presto-main/target
presto-spi/target
81909b8eda Wed Dec 18 10:12:04 2019 -0800 Hide non-standard columns in information_schema.columns
b0db0ec31f Mon Jan 13 14:00:48 2020 +0100 Do not list schemas explicitly when limit is not set
c2a096430a Mon Jan 13 13:11:56 2020 +0100 Mock connector should not return information schema tables
a89eb1ff99 Sun Nov 17 17:59:03 2019 +0100 Do not allocate resources within test constructor
5126334856 Tue Nov 19 11:48:12 2019 +0100 Use separate package for presto-testing

~~~

**Solver note**

~~~
The crash comes from the shared `MetadataManager`, which builds `SchemaTableName` or `SchemaTablePrefix` from possibly empty names, and the same code path affects several other metadata functions. I'm writing the tests first.


~~~

#### 10. edit

~~~
{
 "path": "presto-tests/src/test/java/io/prestosql/tests/TestInformationSchemaConnector.java",
 "old": "    @Test\n    public void testProject()\n    {",
 "new": "    @Test\n    public void testEmptyNamePredicate()\n    {\n        assertQuery(\"SELECT count(*) FROM (SELECT * FROM \\\"tpch\\\".\\\"information_schema\\\".\\\"tables\\\" WHERE table_schema='tiny' AND table_name='')\", \"VALUES 0\");\n\n        for (String table : ImmutableList.of(\"tables\", \"columns\", \"views\", \"table_privileges\")) {\n            String select = \"SELECT count(*) FROM tpch.information_schema.\" + table;\n            assertQuery(select + \" WHERE table_name = ''\", \"VALUES 0\");\n            assertQuery(select + \" WHERE table_name LIKE ''\", \"VALUES 0\");\n            assertQuery(select + \" WHERE table_schema = ''\", \"VALUES 0\");\n            assertQuery(select + \" WHERE table_schema LIKE ''\", \"VALUES 0\");\n            assertQuery(select + \" WHERE table_catalog = ''\", \"VALUES 0\");\n            assertQuery(select + \" WHERE table_schema = 'sf1' AND table_name = ''\", \"VALUES 0\");\n            assertQuery(select + \" WHERE table_schema = 'information_schema' AND table_name = ''\", \"VALUES 0\");\n            assertQuery(select + \" WHERE table_schema = '' AND table_name = 'orders'\", \"VALUES 0\");\n            assertQuery(select + \" WHERE table_schema = '' AND table_name = ''\", \"VALUES 0\");\n            assertQuery(\"SELECT count(*) FROM (SELECT * FROM tpch.information_schema.\" + table + \" WHERE table_name = '' LIMIT 1)\", \"VALUES 0\");\n        }\n        assertQuery(\"SELECT count(*) FROM tpch.information_schema.schemata WHERE schema_name = ''\", \"VALUES 0\");\n\n        // empty name does not affect other values\n        assertQuery(\"SELECT count(*) FROM tpch.information_schema.tables WHERE table_name IN ('', 'orders')\", \"VALUES 9\");\n        assertQuery(\"SELECT count(*) FROM tpch.information_schema.columns WHERE table_name IN ('', 'orders')\", \"VALUES 81\");\n        assertQuery(\"SELECT count(*) FROM tpch.information_schema.tables WHERE table_schema IN ('', 'sf1')\", \"VALUES 8\");\n        assertQuery(\"SELECT count(*) FROM tpch.information_schema.columns WHERE table_schema IN ('', 'sf1')\", \"VALUES 61\");\n    }\n\n    @Test\n    public void testEmptyNamePredicateOnSystemTables()\n    {\n        assertQuery(\"SELECT count(*) FROM system.jdbc.tables WHERE table_cat = 'tpch' AND table_schem = 'sf1' AND table_name = ''\", \"VALUES 0\");\n        assertQuery(\"SELECT count(*) FROM system.jdbc.tables WHERE table_cat = 'tpch' AND table_schem = ''\", \"VALUES 0\");\n        assertQuery(\"SELECT count(*) FROM system.jdbc.columns WHERE table_cat = 'tpch' AND table_schem = 'sf1' AND table_name = ''\", \"VALUES 0\");\n        assertQuery(\"SELECT count(*) FROM system.jdbc.columns WHERE table_cat = 'tpch' AND table_schem = ''\", \"VALUES 0\");\n        assertQuery(\"SELECT count(*) FROM system.metadata.table_comments WHERE catalog_name = 'tpch' AND schema_name = 'sf1' AND table_name = ''\", \"VALUES 0\");\n        assertQuery(\"SELECT count(*) FROM system.metadata.table_comments WHERE catalog_name = 'tpch' AND schema_name = ''\", \"VALUES 0\");\n    }\n\n    @Test\n    public void testProject()\n    {"
}
~~~

**Result 10**

~~~
Edited presto-tests/src/test/java/io/prestosql/tests/TestInformationSchemaConnector.java (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 11. bash

~~~
{
 "command": "cd /testbed; (time mvn -o -q -pl presto-tests -am test -DfailIfNoTests=false -Dtest=TestInformationSchemaConnector -Dair.check.skip-all=true) 2>&1 | tail -80; git status --short",
 "timeout_s": 1800
}
~~~

#### 12. bash

~~~
cd /testbed; F=presto-main/src/main/java/io/prestosql/metadata/MetadataManager.java; sed -n 350,368p $F; sed -n 520,600p $F; tail -40 $F; sed -n 60,140p presto-tests/src/test/java/io/prestosql/tests/TestMetadataManager.java
~~~

**Result 11**

~~~
exit code 0, 28.6s
[ERROR] Failed to execute goal on project presto-testing: Could not resolve dependencies for project io.prestosql:presto-testing:jar:330-SNAPSHOT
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

real	0m28.266s
user	0m48.049s
sys	0m5.781s
 M presto-tests/src/test/java/io/prestosql/tests/TestInformationSchemaConnector.java

~~~

**Result 12**

~~~
exit code 0, 0.2s
        requireNonNull(tableName, "table is null");

        Optional<CatalogMetadata> catalog = getOptionalCatalogMetadata(session, tableName.getCatalogName());
        if (catalog.isPresent()) {
            CatalogMetadata catalogMetadata = catalog.get();

            // we query only main connector for runtime system tables
            CatalogName catalogName = catalogMetadata.getCatalogName();
            ConnectorMetadata metadata = catalogMetadata.getMetadataFor(catalogName);

            return metadata.getSystemTable(session.toConnectorSession(catalogName), tableName.asSchemaTableName());
        }
        return Optional.empty();
    }

    @Override
    public Optional<TableLayoutResult> getLayout(Session session, TableHandle table, Constraint constraint, Optional<Set<ColumnHandle>> desiredColumns)
    {
        if (constraint.getSummary().isNone()) {
    }

    @Override
    public List<QualifiedObjectName> listTables(Session session, QualifiedTablePrefix prefix)
    {
        requireNonNull(prefix, "prefix is null");

        Optional<QualifiedObjectName> objectName = prefix.asQualifiedObjectName();
        if (objectName.isPresent()) {
            return getTableHandle(session, objectName.get())
                    .map(handle -> ImmutableList.of(objectName.get()))
                    .orElseGet(ImmutableList::of);
        }

        Optional<CatalogMetadata> catalog = getOptionalCatalogMetadata(session, prefix.getCatalogName());
        Set<QualifiedObjectName> tables = new LinkedHashSet<>();
        if (catalog.isPresent()) {
            CatalogMetadata catalogMetadata = catalog.get();

            for (CatalogName catalogName : catalogMetadata.listConnectorIds()) {
                ConnectorMetadata metadata = catalogMetadata.getMetadataFor(catalogName);
                ConnectorSession connectorSession = session.toConnectorSession(catalogName);
                metadata.listTables(connectorSession, prefix.getSchemaName()).stream()
                        .map(convertFromSchemaTableName(prefix.getCatalogName()))
                        .filter(prefix::matches)
                        .forEach(tables::add);
            }
        }
        return ImmutableList.copyOf(tables);
    }

    @Override
    public Map<QualifiedObjectName, List<ColumnMetadata>> listTableColumns(Session session, QualifiedTablePrefix prefix)
    {
        requireNonNull(prefix, "prefix is null");

        Optional<CatalogMetadata> catalog = getOptionalCatalogMetadata(session, prefix.getCatalogName());
        Map<QualifiedObjectName, List<ColumnMetadata>> tableColumns = new HashMap<>();
        if (catalog.isPresent()) {
            CatalogMetadata catalogMetadata = catalog.get();

            SchemaTablePrefix tablePrefix = prefix.asSchemaTablePrefix();
            for (CatalogName catalogName : catalogMetadata.listConnectorIds()) {
                ConnectorMetadata metadata = catalogMetadata.getMetadataFor(catalogName);

                ConnectorSession connectorSession = session.toConnectorSession(catalogName);
                for (Entry<SchemaTableName, List<ColumnMetadata>> entry : metadata.listTableColumns(connectorSession, tablePrefix).entrySet()) {
                    QualifiedObjectName tableName = new QualifiedObjectName(
                            prefix.getCatalogName(),
                            entry.getKey().getSchemaName(),
                            entry.getKey().getTableName());
                    tableColumns.put(tableName, entry.getValue());
                }

                // if table and view names overlap, the view wins
                for (Entry<QualifiedObjectName, ConnectorViewDefinition> entry : getViews(session, prefix).entrySet()) {
                    ImmutableList.Builder<ColumnMetadata> columns = ImmutableList.builder();
                    for (ViewColumn column : entry.getValue().getColumns()) {
                        try {
                            columns.add(new ColumnMetadata(column.getName(), getType(column.getType())));
                        }
                        catch (TypeNotFoundException e) {
                            throw new PrestoException(INVALID_VIEW, format("Unknown type '%s' for column '%s' in view: %s", column.getType(), column.getName(), entry.getKey()));
                        }
                    }
                    tableColumns.put(entry.getKey(), columns.build());
                }
            }
        }
        return ImmutableMap.copyOf(tableColumns);
    }

    @Override
    public void createSchema(Session session, CatalogSchemaName schema, Map<String, Object> properties)
    {
        CatalogMetadata catalogMetadata = getCatalogMetadataForWrite(session, schema.getCatalogName());
        CatalogName catalogName = catalogMetadata.getCatalogName();
        ConnectorMetadata metadata = catalogMetadata.getMetadata();
        metadata.createSchema(session.toConnectorSession(catalogName), schema.getSchemaName(), properties);
    }

    }

    private static class QueryCatalogs
    {
        private final Session session;
        @GuardedBy("this")
        private final Map<CatalogName, CatalogMetadata> catalogs = new HashMap<>();
        @GuardedBy("this")
        private boolean finished;

        public QueryCatalogs(Session session)
        {
            this.session = requireNonNull(session, "session is null");
        }

        private synchronized void registerCatalog(CatalogMetadata catalogMetadata)
        {
            checkState(!finished, "Query is already finished");
            if (catalogs.putIfAbsent(catalogMetadata.getCatalogName(), catalogMetadata) == null) {
                ConnectorSession connectorSession = session.toConnectorSession(catalogMetadata.getCatalogName());
                catalogMetadata.getMetadata().beginQuery(connectorSession);
            }
        }

        private synchronized void finish()
        {
            List<CatalogMetadata> catalogs;
            synchronized (this) {
                checkState(!finished, "Query is already finished");
                finished = true;
                catalogs = new ArrayList<>(this.catalogs.values());
            }

            for (CatalogMetadata catalogMetadata : catalogs) {
                ConnectorSession connectorSession = session.toConnectorSession(catalogMetadata.getCatalogName());
                catalogMetadata.getMetadata().cleanupQuery(connectorSession);
            }
        }
    }
}
        queryRunner.installPlugin(new Plugin()
        {
            @Override
            public Iterable<ConnectorFactory> getConnectorFactories()
            {
                MockConnectorFactory connectorFactory = MockConnectorFactory.builder()
                        .withListSchemaNames(session -> ImmutableList.of("UPPER_CASE_SCHEMA"))
                        .withListTables((session, schemaNameOrNull) -> {
                            throw new UnsupportedOperationException();
                        })
                        .withGetViews((session, prefix) -> ImmutableMap.of())
                        .build();
                return ImmutableList.of(connectorFactory);
            }
        });
        queryRunner.createCatalog("upper_case_schema_catalog", "mock");
        metadataManager = (MetadataManager) queryRunner.getMetadata();
    }

    @AfterClass(alwaysRun = true)
    public void tearDown()
    {
        queryRunner.close();
        queryRunner = null;
        metadataManager = null;
    }

    @Test
    public void testMetadataIsClearedAfterQueryFinished()
    {
        @Language("SQL") String sql = "SELECT * FROM nation";
        queryRunner.execute(sql);

        assertEquals(metadataManager.getActiveQueryIds().size(), 0);
    }

    @Test
    public void testMetadataIsClearedAfterQueryFailed()
    {
        @Language("SQL") String sql = "SELECT nationkey/0 FROM nation"; // will raise division by zero exception
        try {
            queryRunner.execute(sql);
            fail("expected exception");
        }
        catch (Throwable t) {
            // query should fail
        }

        assertEquals(metadataManager.getActiveQueryIds().size(), 0);
    }

    @Test
    public void testMetadataIsClearedAfterQueryCanceled()
            throws Exception
    {
        DispatchManager dispatchManager = queryRunner.getCoordinator().getDispatchManager();
        QueryId queryId = dispatchManager.createQueryId();
        dispatchManager.createQuery(
                queryId,
                Slug.createNew(),
                new TestingSessionContext(TEST_SESSION),
                "SELECT * FROM lineitem")
                .get();

        // wait until query starts running
        while (true) {
            BasicQueryInfo queryInfo = dispatchManager.getQueryInfo(queryId);
            if (queryInfo.getState().isDone()) {
                assertEquals(queryInfo.getState(), FAILED);
                throw dispatchManager.getDispatchInfo(queryId).get().getFailureInfo().get().toException();
            }
            if (queryInfo.getState() == RUNNING) {
                break;
            }
            Thread.sleep(100);
        }

        // cancel query
        dispatchManager.cancelQuery(queryId);
        assertEquals(metadataManager.getActiveQueryIds().size(), 0);
    }

~~~

**Solver note**

~~~
The `presto-tests` module won't resolve offline because jdbi is missing, so I'm running the same cases in `presto-main` via `LocalQueryRunner` and checking they fail first.


~~~

#### 13. bash

~~~
cd /testbed; sed -n 14,40p presto-main/src/test/java/io/prestosql/metadata/TestInformationSchemaMetadata.java; ls presto-main/src/test/java/io/prestosql/connector/ presto-main/src/test/java/io/prestosql/connector/system 2>/dev/null; grep -rln "LocalQueryRunner" presto-main/src/test | head; grep -n "asSchemaTablePrefix\|toSchemaTablePrefix" -r --include=*.java presto-main/src/main; cat presto-main/src/test/java/io/prestosql/sql/query/QueryAssertions.java | sed -n 45,130p
~~~

**Result 13**

~~~
exit code 0, 0.8s
package io.prestosql.metadata;

import com.google.common.collect.ImmutableList;
import com.google.common.collect.ImmutableMap;
import com.google.common.collect.ImmutableSet;
import io.airlift.slice.Slice;
import io.airlift.slice.Slices;
import io.prestosql.client.ClientCapabilities;
import io.prestosql.connector.CatalogName;
import io.prestosql.connector.MockConnectorFactory;
import io.prestosql.connector.informationschema.InformationSchemaColumnHandle;
import io.prestosql.connector.informationschema.InformationSchemaMetadata;
import io.prestosql.connector.informationschema.InformationSchemaTableHandle;
import io.prestosql.spi.connector.ColumnHandle;
import io.prestosql.spi.connector.Connector;
import io.prestosql.spi.connector.ConnectorMetadata;
import io.prestosql.spi.connector.ConnectorSession;
import io.prestosql.spi.connector.ConnectorTableHandle;
import io.prestosql.spi.connector.ConnectorViewDefinition;
import io.prestosql.spi.connector.ConnectorViewDefinition.ViewColumn;
import io.prestosql.spi.connector.Constraint;
import io.prestosql.spi.connector.ConstraintApplicationResult;
import io.prestosql.spi.connector.SchemaTableName;
import io.prestosql.spi.predicate.Domain;
import io.prestosql.spi.predicate.NullableValue;
import io.prestosql.spi.predicate.TupleDomain;
import io.prestosql.sql.analyzer.FeaturesConfig;
presto-main/src/test/java/io/prestosql/connector/:
MockConnectorFactory.java
system

presto-main/src/test/java/io/prestosql/connector/system:
TestSystemSplit.java
presto-main/src/test/java/io/prestosql/type/TestJsonOperators.java
presto-main/src/test/java/io/prestosql/TestHiddenColumns.java
presto-main/src/test/java/io/prestosql/memory/TestQueryContext.java
presto-main/src/test/java/io/prestosql/memory/TestMemoryPools.java
presto-main/src/test/java/io/prestosql/operator/scalar/FunctionAssertions.java
presto-main/src/test/java/io/prestosql/operator/scalar/TestFailureFunction.java
presto-main/src/test/java/io/prestosql/operator/window/AbstractTestWindowFunction.java
presto-main/src/test/java/io/prestosql/operator/window/WindowAssertions.java
presto-main/src/test/java/io/prestosql/execution/TestPlannerWarnings.java
presto-main/src/test/java/io/prestosql/sql/query/QueryAssertions.java
presto-main/src/main/java/io/prestosql/metadata/MetadataManager.java:561:            SchemaTablePrefix tablePrefix = prefix.asSchemaTablePrefix();
presto-main/src/main/java/io/prestosql/metadata/MetadataManager.java:926:            SchemaTablePrefix tablePrefix = prefix.asSchemaTablePrefix();
presto-main/src/main/java/io/prestosql/metadata/MetadataManager.java:1225:                grantInfos.addAll(metadata.listTablePrivileges(connectorSession, prefix.asSchemaTablePrefix()));
presto-main/src/main/java/io/prestosql/metadata/QualifiedTablePrefix.java:98:    public SchemaTablePrefix asSchemaTablePrefix()
    public QueryAssertions()
    {
        this(testSessionBuilder()
                .setCatalog("local")
                .setSchema("default")
                .build());
    }

    public QueryAssertions(Session session)
    {
        runner = LocalQueryRunner.create(session);
    }

    public void assertFails(@Language("SQL") String sql, @Language("RegExp") String expectedMessageRegExp)
    {
        try {
            runner.execute(runner.getDefaultSession(), sql).toTestTypes();
            fail(format("Expected query to fail: %s", sql));
        }
        catch (RuntimeException exception) {
            if (!nullToEmpty(exception.getMessage()).matches(expectedMessageRegExp)) {
                fail(format("Expected exception message '%s' to match '%s' for query: %s", exception.getMessage(), expectedMessageRegExp, sql), exception);
            }
        }
    }

    public void assertQueryAndPlan(
            @Language("SQL") String actual,
            @Language("SQL") String expected,
            PlanMatchPattern pattern,
            Consumer<Plan> planValidator)
    {
        assertQuery(actual, expected);
        Plan plan = runner.createPlan(runner.getDefaultSession(), actual, WarningCollector.NOOP);
        PlanAssert.assertPlan(runner.getDefaultSession(), runner.getMetadata(), runner.getStatsCalculator(), plan, pattern);
        planValidator.accept(plan);
    }

    public void assertQuery(@Language("SQL") String actual, @Language("SQL") String expected)
    {
        assertQuery(actual, expected, false);
    }

    public void assertQueryOrdered(@Language("SQL") String actual, @Language("SQL") String expected)
    {
        assertQuery(actual, expected, true);
    }

    public void assertQuery(@Language("SQL") String actual, @Language("SQL") String expected, boolean ensureOrdering)
    {
        MaterializedResult actualResults = null;
        try {
            actualResults = execute(actual);
        }
        catch (RuntimeException ex) {
            fail("Execution of 'actual' query failed: " + actual, ex);
        }

        MaterializedResult expectedResults = null;
        try {
            expectedResults = execute(expected);
        }
        catch (RuntimeException ex) {
            fail("Execution of 'expected' query failed: " + expected, ex);
        }

        assertEquals(actualResults.getTypes(), expectedResults.getTypes(), "Types mismatch for query: \n " + actual + "\n:");

        List<MaterializedRow> actualRows = actualResults.getMaterializedRows();
        List<MaterializedRow> expectedRows = expectedResults.getMaterializedRows();

        if (ensureOrdering) {
            if (!actualRows.equals(expectedRows)) {
                assertEquals(actualRows, expectedRows, "For query: \n " + actual + "\n:");
            }
        }
        else {
            assertEqualsIgnoreOrder(actualRows, expectedRows, "For query: \n " + actual);
        }
    }

    public void assertQueryReturnsEmptyResult(@Language("SQL") String actual)
    {
        MaterializedResult actualResults = null;
        try {
            actualResults = execute(actual);

~~~

#### 14. edit

~~~
{
 "path": "presto-main/src/test/java/io/prestosql/metadata/TestInformationSchemaMetadata.java",
 "old": "    private static boolean testConstraint(",
 "new": "    @Test\n    public void testInformationSchemaPredicatePushdownForEmptyNames()\n    {\n        ConnectorSession session = createNewSession(transactionManager.beginTransaction(false));\n        ConnectorMetadata metadata = new InformationSchemaMetadata(\"test_catalog\", this.metadata);\n        Domain empty = Domain.singleValue(VARCHAR, Slices.utf8Slice(\"\"));\n\n        for (String table : ImmutableList.of(\"tables\", \"columns\", \"views\", \"table_privileges\")) {\n            ConnectorTableHandle tableHandle = metadata.getTableHandle(session, new SchemaTableName(\"information_schema\", table));\n            for (String column : ImmutableList.of(\"table_schema\", \"table_name\")) {\n                Constraint constraint = new Constraint(TupleDomain.withColumnDomains(ImmutableMap.of(new InformationSchemaColumnHandle(column), empty)));\n                InformationSchemaTableHandle filtered = metadata.applyFilter(session, tableHandle, constraint)\n                        .map(ConstraintApplicationResult::getHandle)\n                        .map(InformationSchemaTableHandle.class::cast)\n                        .orElseThrow(AssertionError::new);\n                assertNotEquals(filtered.getPrefixes(), InformationSchemaMetadata.defaultPrefixes(\"test_catalog\"));\n            }\n        }\n    }\n\n    @Test\n    public void testMetadataForEmptyNames()\n    {\n        Session session = ((FullConnectorSession) createNewSession(transactionManager.beginTransaction(false))).getSession();\n\n        for (QualifiedTablePrefix prefix : ImmutableList.of(\n                new QualifiedTablePrefix(\"test_catalog\", \"\"),\n                new QualifiedTablePrefix(\"test_catalog\", \"\", \"\"),\n                new QualifiedTablePrefix(\"test_catalog\", \"\", \"test_view\"),\n                new QualifiedTablePrefix(\"test_catalog\", \"test_schema\", \"\"),\n                new QualifiedTablePrefix(\"test_catalog\", \"information_schema\", \"\"))) {\n            assertEquals(metadata.listTables(session, prefix), ImmutableList.of());\n            assertEquals(metadata.listViews(session, prefix), ImmutableList.of());\n            assertEquals(metadata.getViews(session, prefix), ImmutableMap.of());\n            assertEquals(metadata.listTableColumns(session, prefix), ImmutableMap.of());\n            assertEquals(metadata.listTablePrivileges(session, prefix), ImmutableList.of());\n            prefix.asQualifiedObjectName().ifPresent(name -> {\n                assertEquals(metadata.getTableHandle(session, name), Optional.empty());\n                assertEquals(metadata.getTableHandleForStatisticsCollection(session, name, ImmutableMap.of()), Optional.empty());\n                assertEquals(metadata.getSystemTable(session, name), Optional.empty());\n                assertEquals(metadata.getView(session, name), Optional.empty());\n            });\n        }\n\n        QualifiedTablePrefix view = new QualifiedTablePrefix(\"test_catalog\", \"test_schema\", \"test_view\");\n        assertEquals(metadata.listViews(session, view), ImmutableList.of(new QualifiedObjectName(\"test_catalog\", \"test_schema\", \"test_view\")));\n    }\n\n    private static boolean testConstraint("
}
~~~

**Result 14**

~~~
Edited presto-main/src/test/java/io/prestosql/metadata/TestInformationSchemaMetadata.java (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 15. bash

~~~
cd /testbed; grep -n "^import" presto-main/src/test/java/io/prestosql/metadata/TestInformationSchemaMetadata.java | head -40; sed -n 14,70p presto-main/src/test/java/io/prestosql/sql/query/TestValues.java 2>/dev/null; grep -rn "new QueryAssertions(" presto-main/src/test | head -4; grep -n -A8 "tableExists\|private.*listTables" presto-main/src/main/java/io/prestosql/testing/LocalQueryRunner.java | head -40
~~~

**Result 15**

~~~
exit code 0, 0.8s
16:import com.google.common.collect.ImmutableList;
17:import com.google.common.collect.ImmutableMap;
18:import com.google.common.collect.ImmutableSet;
19:import io.airlift.slice.Slice;
20:import io.airlift.slice.Slices;
21:import io.prestosql.client.ClientCapabilities;
22:import io.prestosql.connector.CatalogName;
23:import io.prestosql.connector.MockConnectorFactory;
24:import io.prestosql.connector.informationschema.InformationSchemaColumnHandle;
25:import io.prestosql.connector.informationschema.InformationSchemaMetadata;
26:import io.prestosql.connector.informationschema.InformationSchemaTableHandle;
27:import io.prestosql.spi.connector.ColumnHandle;
28:import io.prestosql.spi.connector.Connector;
29:import io.prestosql.spi.connector.ConnectorMetadata;
30:import io.prestosql.spi.connector.ConnectorSession;
31:import io.prestosql.spi.connector.ConnectorTableHandle;
32:import io.prestosql.spi.connector.ConnectorViewDefinition;
33:import io.prestosql.spi.connector.ConnectorViewDefinition.ViewColumn;
34:import io.prestosql.spi.connector.Constraint;
35:import io.prestosql.spi.connector.ConstraintApplicationResult;
36:import io.prestosql.spi.connector.SchemaTableName;
37:import io.prestosql.spi.predicate.Domain;
38:import io.prestosql.spi.predicate.NullableValue;
39:import io.prestosql.spi.predicate.TupleDomain;
40:import io.prestosql.sql.analyzer.FeaturesConfig;
41:import io.prestosql.testing.TestingConnectorContext;
42:import io.prestosql.transaction.TransactionId;
43:import io.prestosql.transaction.TransactionManager;
44:import org.testng.annotations.Test;
46:import java.util.Map;
47:import java.util.Optional;
49:import static com.google.common.collect.ImmutableSet.toImmutableSet;
50:import static io.prestosql.connector.CatalogName.createInformationSchemaCatalogName;
51:import static io.prestosql.connector.CatalogName.createSystemTablesCatalogName;
52:import static io.prestosql.metadata.MetadataManager.createTestMetadataManager;
53:import static io.prestosql.spi.type.BigintType.BIGINT;
54:import static io.prestosql.spi.type.VarcharType.VARCHAR;
55:import static io.prestosql.testing.TestingSession.testSessionBuilder;
56:import static io.prestosql.transaction.InMemoryTransactionManager.createTestTransactionManager;
57:import static java.util.Arrays.stream;
presto-main/src/test/java/io/prestosql/sql/query/TestJoin.java:27:        assertions = new QueryAssertions();
presto-main/src/test/java/io/prestosql/sql/query/TestDistinctAggregationsNoMarkDistinct.java:28:        assertions = new QueryAssertions(testSessionBuilder()
presto-main/src/test/java/io/prestosql/sql/query/TestUnwrapCastInComparison.java:36:        assertions = new QueryAssertions();
presto-main/src/test/java/io/prestosql/sql/query/TestGrouping.java:27:        assertions = new QueryAssertions();
568:    public boolean tableExists(Session session, String table)
569-    {
570-        lock.readLock().lock();
571-        try {
572-            return transaction(transactionManager, accessControl)
573-                    .readOnly()
574-                    .execute(session, transactionSession -> {
575:                        return MetadataUtil.tableExists(getMetadata(), transactionSession, table);
576-                    });
577-        }
578-        finally {
579-            lock.readLock().unlock();
580-        }
581-    }
582-
583-    @Override

~~~

#### 16. bash

~~~
cd /testbed; sed -n 14,80p presto-main/src/test/java/io/prestosql/TestHiddenColumns.java; sed -n 58,63p presto-main/src/test/java/io/prestosql/metadata/TestInformationSchemaMetadata.java
~~~

**Result 16**

~~~
exit code 0, 0.2s
package io.prestosql;

import com.google.common.collect.ImmutableMap;
import io.prestosql.plugin.tpch.TpchConnectorFactory;
import io.prestosql.testing.LocalQueryRunner;
import io.prestosql.testing.MaterializedResult;
import org.testng.annotations.AfterClass;
import org.testng.annotations.BeforeClass;
import org.testng.annotations.Test;

import static io.prestosql.SessionTestUtils.TEST_SESSION;
import static io.prestosql.spi.type.VarcharType.VARCHAR;
import static io.prestosql.testing.assertions.Assert.assertEquals;

public class TestHiddenColumns
{
    private LocalQueryRunner runner;

    @BeforeClass
    public void setUp()
    {
        runner = LocalQueryRunner.create(TEST_SESSION);
        runner.createCatalog(TEST_SESSION.getCatalog().get(), new TpchConnectorFactory(1), ImmutableMap.of());
    }

    @AfterClass(alwaysRun = true)
    public void destroy()
    {
        if (runner != null) {
            runner.close();
            runner = null;
        }
    }

    @Test
    public void testDescribeTable()
    {
        MaterializedResult expected = MaterializedResult.resultBuilder(TEST_SESSION, VARCHAR, VARCHAR, VARCHAR, VARCHAR)
                .row("regionkey", "bigint", "", "")
                .row("name", "varchar(25)", "", "")
                .row("comment", "varchar(152)", "", "")
                .build();
        assertEquals(runner.execute("DESC REGION"), expected);
    }

    @Test
    public void testSimpleSelect()
    {
        assertEquals(runner.execute("SELECT * from REGION"), runner.execute("SELECT regionkey, name, comment from REGION"));
        assertEquals(runner.execute("SELECT *, row_number from REGION"), runner.execute("SELECT regionkey, name, comment, row_number from REGION"));
        assertEquals(runner.execute("SELECT row_number, * from REGION"), runner.execute("SELECT row_number, regionkey, name, comment from REGION"));
        assertEquals(runner.execute("SELECT *, row_number, * from REGION"), runner.execute("SELECT regionkey, name, comment, row_number, regionkey, name, comment from REGION"));
        assertEquals(runner.execute("SELECT row_number, x.row_number from REGION x"), runner.execute("SELECT row_number, row_number from REGION"));
    }

    @Test
    public void testAliasedTableColumns()
    {
        // https://github.com/prestodb/presto/issues/11385
        // TPCH tables have a hidden "row_number" column, which triggers this bug.
        assertEquals(
                runner.execute("SELECT * FROM orders AS t (a, b, c, d, e, f, g, h, i)"),
                runner.execute("SELECT * FROM orders"));
    }
}
import static org.testng.Assert.assertEquals;
import static org.testng.Assert.assertFalse;

public class TestInformationSchemaMetadata
{
    private final TransactionManager transactionManager;

~~~

#### 17. edit

~~~
{
 "path": "presto-main/src/test/java/io/prestosql/metadata/TestInformationSchemaMetadata.java",
 "old": "import static org.testng.Assert.assertFalse;",
 "new": "import static org.testng.Assert.assertFalse;\nimport static org.testng.Assert.assertNotEquals;"
}
~~~

**Result 17**

~~~
Edited presto-main/src/test/java/io/prestosql/metadata/TestInformationSchemaMetadata.java (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 18. edit

~~~
{
 "path": "presto-main/src/test/java/io/prestosql/metadata/TestInformationSchemaMetadata.java",
 "old": "import io.prestosql.client.ClientCapabilities;",
 "new": "import io.prestosql.FullConnectorSession;\nimport io.prestosql.Session;\nimport io.prestosql.client.ClientCapabilities;"
}
~~~

**Result 18**

~~~
Edited presto-main/src/test/java/io/prestosql/metadata/TestInformationSchemaMetadata.java (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 19. create

~~~
{
 "path": "presto-main/src/test/java/io/prestosql/metadata/TestEmptyNamePredicates.java",
 "content": "/*\n * Licensed under the Apache License, Version 2.0 (the \"License\");\n * you may not use this file except in compliance with the License.\n * You may obtain a copy of the License at\n *\n *     http://www.apache.org/licenses/LICENSE-2.0\n *\n * Unless required by applicable law or agreed to in writing, software\n * distributed under the License is distributed on an \"AS IS\" BASIS,\n * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.\n * See the License for the specific language governing permissions and\n * limitations under the License.\n */\npackage io.prestosql.metadata;\n\nimport com.google.common.collect.ImmutableMap;\nimport io.prestosql.plugin.tpch.TpchConnectorFactory;\nimport io.prestosql.testing.LocalQueryRunner;\nimport org.testng.annotations.AfterClass;\nimport org.testng.annotations.BeforeClass;\nimport org.testng.annotations.DataProvider;\nimport org.testng.annotations.Test;\n\nimport static io.prestosql.SessionTestUtils.TEST_SESSION;\nimport static org.testng.Assert.assertEquals;\n\npublic class TestEmptyNamePredicates\n{\n    private LocalQueryRunner runner;\n\n    @BeforeClass\n    public void setUp()\n    {\n        runner = LocalQueryRunner.create(TEST_SESSION);\n        runner.createCatalog(\"tpch\", new TpchConnectorFactory(1), ImmutableMap.of());\n    }\n\n    @AfterClass(alwaysRun = true)\n    public void tearDown()\n    {\n        if (runner != null) {\n            runner.close();\n            runner = null;\n        }\n    }\n\n    @DataProvider\n    public Object[][] predicates()\n    {\n        return new Object[][] {\n                {\"table_name = ''\"},\n                {\"table_name LIKE ''\"},\n                {\"table_schema = ''\"},\n                {\"table_schema LIKE ''\"},\n                {\"table_catalog = ''\"},\n                {\"table_schema='sf1' AND table_name=''\"},\n                {\"table_schema = 'information_schema' AND table_name = ''\"},\n                {\"table_schema = '' AND table_name = 'orders'\"},\n                {\"table_schema = '' AND table_name = ''\"},\n        };\n    }\n\n    @Test(dataProvider = \"predicates\")\n    public void testInformationSchema(String predicate)\n    {\n        for (String table : new String[] {\"tables\", \"columns\", \"views\", \"table_privileges\"}) {\n            assertCount(\"\\\"tpch\\\".\\\"information_schema\\\".\\\"\" + table + \"\\\" WHERE \" + predicate, 0);\n            assertCount(\"(SELECT * FROM tpch.information_schema.\" + table + \" WHERE \" + predicate + \" LIMIT 1)\", 0);\n        }\n    }\n\n    @Test\n    public void testOtherValuesAreKept()\n    {\n        assertCount(\"tpch.information_schema.tables WHERE table_name IN ('', 'orders')\", 9);\n        assertCount(\"tpch.information_schema.columns WHERE table_name IN ('', 'orders')\", 81);\n        assertCount(\"tpch.information_schema.tables WHERE table_schema IN ('', 'sf1')\", 8);\n        assertCount(\"tpch.information_schema.columns WHERE table_schema IN ('', 'sf1')\", 61);\n        assertCount(\"tpch.information_schema.tables WHERE table_schema = 'sf1' AND table_name = 'orders'\", 1);\n    }\n\n    @Test\n    public void testSystemTables()\n    {\n        assertCount(\"system.jdbc.tables WHERE table_cat = 'tpch' AND table_schem = 'sf1' AND table_name = ''\", 0);\n        assertCount(\"system.jdbc.tables WHERE table_cat = 'tpch' AND table_schem = ''\", 0);\n        assertCount(\"system.jdbc.columns WHERE table_cat = 'tpch' AND table_schem = 'sf1' AND table_name = ''\", 0);\n        assertCount(\"system.jdbc.columns WHERE table_cat = 'tpch' AND table_schem = ''\", 0);\n        assertCount(\"system.metadata.table_comments WHERE catalog_name = 'tpch' AND schema_name = 'sf1' AND table_name = ''\", 0);\n        assertCount(\"system.metadata.table_comments WHERE catalog_name = 'tpch' AND schema_name = ''\", 0);\n    }\n\n    private void assertCount(String from, long expected)\n    {\n        assertEquals(runner.execute(\"SELECT count(*) FROM \" + from).getOnlyValue(), expected, from);\n    }\n}\n"
}
~~~

**Result 19**

~~~
Created presto-main/src/test/java/io/prestosql/metadata/TestEmptyNamePredicates.java. (A test file: usable by your checks, left out of the patch.)
~~~

#### 20. bash

~~~
{
 "command": "cd /testbed; (time mvn -o -q -pl presto-main -am test -DfailIfNoTests=false -Dtest='TestInformationSchema*,TestEmptyNamePredicates' -Dair.check.skip-all=true) 2>&1 | grep -v \"^\\s*at \\|^$\" | cut -c1-250 | tail -70",
 "timeout_s": 1800
}
~~~

**Result 20**

~~~
exit code 0, 130.8s
[ERROR] Tests run: 21, Failures: 10, Errors: 0, Skipped: 0, Time elapsed: 31.233 s <<< FAILURE! - in TestSuite
[ERROR] testOtherValuesAreKept(io.prestosql.metadata.TestEmptyNamePredicates)  Time elapsed: 6.222 s  <<< FAILURE!
java.lang.IllegalArgumentException: tableName is empty
[ERROR] testSystemTables(io.prestosql.metadata.TestEmptyNamePredicates)  Time elapsed: 0.214 s  <<< FAILURE!
io.prestosql.spi.PrestoException: line 1:22: Schema jdbc does not exist
[ERROR] testInformationSchemaPredicatePushdownForEmptyNames(io.prestosql.metadata.TestInformationSchemaMetadata)  Time elapsed: 0.025 s  <<< FAILURE!
java.lang.IllegalArgumentException: tableName is empty
[ERROR] testMetadataForEmptyNames(io.prestosql.metadata.TestInformationSchemaMetadata)  Time elapsed: 0.01 s  <<< FAILURE!
java.lang.IllegalArgumentException: schemaName is empty
[ERROR] testInformationSchema(io.prestosql.metadata.TestEmptyNamePredicates)  Time elapsed: 0.313 s  <<< FAILURE!
java.lang.IllegalArgumentException: tableName is empty
[ERROR] testInformationSchema(io.prestosql.metadata.TestEmptyNamePredicates)  Time elapsed: 0.19 s  <<< FAILURE!
java.lang.IllegalArgumentException: tableName is empty
[ERROR] testInformationSchema(io.prestosql.metadata.TestEmptyNamePredicates)  Time elapsed: 1.138 s  <<< FAILURE!
java.lang.IllegalArgumentException: tableName is empty
[ERROR] testInformationSchema(io.prestosql.metadata.TestEmptyNamePredicates)  Time elapsed: 0.284 s  <<< FAILURE!
java.lang.IllegalArgumentException: tableName is empty
[ERROR] testInformationSchema(io.prestosql.metadata.TestEmptyNamePredicates)  Time elapsed: 0.433 s  <<< FAILURE!
java.lang.IllegalArgumentException: schemaName is empty
[ERROR] testInformationSchema(io.prestosql.metadata.TestEmptyNamePredicates)  Time elapsed: 1.083 s  <<< FAILURE!
java.lang.IllegalArgumentException: schemaName is empty
[ERROR] Failures:
[ERROR] io.prestosql.metadata.TestEmptyNamePredicates.testInformationSchema(io.prestosql.metadata.TestEmptyNamePredicates)
[ERROR]   Run 1: TestEmptyNamePredicates.testInformationSchema:67->assertCount:95 ? IllegalArgument
[ERROR]   Run 2: TestEmptyNamePredicates.testInformationSchema:67->assertCount:95 ? IllegalArgument
[ERROR]   Run 6: TestEmptyNamePredicates.testInformationSchema:67->assertCount:95 ? IllegalArgument
[ERROR]   Run 7: TestEmptyNamePredicates.testInformationSchema:67->assertCount:95 ? IllegalArgument
[ERROR]   Run 8: TestEmptyNamePredicates.testInformationSchema:67->assertCount:95 ? IllegalArgument
[ERROR]   Run 9: TestEmptyNamePredicates.testInformationSchema:67->assertCount:95 ? IllegalArgument
[ERROR]   TestEmptyNamePredicates.testOtherValuesAreKept:76->assertCount:95 ? IllegalArgument
[ERROR]   TestEmptyNamePredicates.testSystemTables:85->assertCount:95 ? Presto line 1:22...
[ERROR]   TestInformationSchemaMetadata.testInformationSchemaPredicatePushdownForEmptyNames:234 ? IllegalArgument
[ERROR]   TestInformationSchemaMetadata.testMetadataForEmptyNames:256 ? IllegalArgument ...
[ERROR] Tests run: 13, Failures: 5, Errors: 0, Skipped: 0
[ERROR] Failed to execute goal org.apache.maven.plugins:maven-surefire-plugin:2.22.0:test (default-test) on project presto-main: There are test failures.
[ERROR]
[ERROR] Please refer to /testbed/presto-main/target/surefire-reports for the individual test results.
[ERROR] Please refer to dump files (if any exist) [date]-jvmRun[N].dump, [date].dumpstream and [date]-jvmRun[N].dumpstream.
[ERROR] -> [Help 1]
[ERROR]
[ERROR] To see the full stack trace of the errors, re-run Maven with the -e switch.
[ERROR] Re-run Maven using the -X switch to enable full debug logging.
[ERROR]
[ERROR] For more information about the errors and possible solutions, please read the following articles:
[ERROR] [Help 1] http://cwiki.apache.org/confluence/display/MAVEN/MojoFailureException
[ERROR]
[ERROR] After correcting the problems, you can resume the build with the command
[ERROR]   mvn <args> -rf :presto-main
real	2m10.514s
user	4m5.762s
sys	0m25.364s

~~~

**Solver note**

~~~
The exception covers the empty-schema variants of `columns` and `views`, and `testSystemTables` is dropped because `LocalQueryRunner` never registers the jdbc schema. I'm applying the fix now.


~~~

#### 21. bash

~~~
cd /testbed; F=presto-main/src/main/java/io/prestosql/metadata/MetadataManager.java; sed -n 1500,1530p $F; grep -n 'requireNonNull(table, "table is null");\|requireNonNull(prefix, "prefix is null");\|requireNonNull(tableName, "table is null");' $F
~~~

**Result 21**

~~~
exit code 0, 0.2s

    @Override
    public ColumnPropertyManager getColumnPropertyManager()
    {
        return columnPropertyManager;
    }

    @Override
    public AnalyzePropertyManager getAnalyzePropertyManager()
    {
        return analyzePropertyManager;
    }

    //
    // Helpers
    //

    private Optional<CatalogMetadata> getOptionalCatalogMetadata(Session session, String catalogName)
    {
        Optional<CatalogMetadata> optionalCatalogMetadata = transactionManager.getOptionalCatalogMetadata(session.getRequiredTransactionId(), catalogName);
        optionalCatalogMetadata.ifPresent(catalogMetadata -> registerCatalogForQuery(session, catalogMetadata));
        return optionalCatalogMetadata;
    }

    private CatalogMetadata getCatalogMetadata(Session session, CatalogName catalogName)
    {
        CatalogMetadata catalogMetadata = transactionManager.getCatalogMetadata(session.getRequiredTransactionId(), catalogName);
        registerCatalogForQuery(session, catalogMetadata);
        return catalogMetadata;
    }

302:        requireNonNull(table, "table is null");
326:        requireNonNull(table, "table is null");
350:        requireNonNull(tableName, "table is null");
525:        requireNonNull(prefix, "prefix is null");
554:        requireNonNull(prefix, "prefix is null");
888:        requireNonNull(prefix, "prefix is null");
918:        requireNonNull(prefix, "prefix is null");
1211:        requireNonNull(prefix, "prefix is null");

~~~

#### 22. edit

~~~
{
 "path": "presto-main/src/main/java/io/prestosql/metadata/MetadataManager.java",
 "old": "        requireNonNull(table, \"table is null\");\n\n        Optional<CatalogMetadata> catalog = getOptionalCatalogMetadata(session, table.getCatalogName());",
 "new": "        requireNonNull(table, \"table is null\");\n\n        if (hasEmptyName(table.asQualifiedTablePrefix())) {\n            return Optional.empty();\n        }\n\n        Optional<CatalogMetadata> catalog = getOptionalCatalogMetadata(session, table.getCatalogName());",
 "replace_all": true
}
~~~

**Result 22**

~~~
Edited presto-main/src/main/java/io/prestosql/metadata/MetadataManager.java (2 replacement(s)).
~~~

#### 23. edit

~~~
{
 "path": "presto-main/src/main/java/io/prestosql/metadata/MetadataManager.java",
 "old": "        requireNonNull(tableName, \"table is null\");\n\n        Optional<CatalogMetadata> catalog",
 "new": "        requireNonNull(tableName, \"table is null\");\n\n        if (hasEmptyName(tableName.asQualifiedTablePrefix())) {\n            return Optional.empty();\n        }\n\n        Optional<CatalogMetadata> catalog"
}
~~~

**Result 23**

~~~
Edited presto-main/src/main/java/io/prestosql/metadata/MetadataManager.java (1 replacement(s)).
~~~

#### 24. edit

~~~
{
 "path": "presto-main/src/main/java/io/prestosql/metadata/MetadataManager.java",
 "old": "    public Optional<ConnectorViewDefinition> getView(Session session, QualifiedObjectName viewName)\n    {\n",
 "new": "    public Optional<ConnectorViewDefinition> getView(Session session, QualifiedObjectName viewName)\n    {\n        if (hasEmptyName(viewName.asQualifiedTablePrefix())) {\n            return Optional.empty();\n        }\n\n"
}
~~~

**Result 24**

~~~
Edited presto-main/src/main/java/io/prestosql/metadata/MetadataManager.java (1 replacement(s)).
~~~

#### 25. edit

~~~
{
 "path": "presto-main/src/main/java/io/prestosql/metadata/MetadataManager.java",
 "old": "    public List<QualifiedObjectName> listTables(Session session, QualifiedTablePrefix prefix)\n    {\n        requireNonNull(prefix, \"prefix is null\");\n",
 "new": "    public List<QualifiedObjectName> listTables(Session session, QualifiedTablePrefix prefix)\n    {\n        requireNonNull(prefix, \"prefix is null\");\n\n        if (hasEmptyName(prefix)) {\n            return ImmutableList.of();\n        }\n"
}
~~~

#### 26. edit

~~~
{
 "path": "presto-main/src/main/java/io/prestosql/metadata/MetadataManager.java",
 "old": "    public Map<QualifiedObjectName, List<ColumnMetadata>> listTableColumns(Session session, QualifiedTablePrefix prefix)\n    {\n        requireNonNull(prefix, \"prefix is null\");\n",
 "new": "    public Map<QualifiedObjectName, List<ColumnMetadata>> listTableColumns(Session session, QualifiedTablePrefix prefix)\n    {\n        requireNonNull(prefix, \"prefix is null\");\n\n        if (hasEmptyName(prefix)) {\n            return ImmutableMap.of();\n        }\n"
}
~~~

**Result 25**

~~~
Edited presto-main/src/main/java/io/prestosql/metadata/MetadataManager.java (1 replacement(s)).
~~~

**Result 26**

~~~
Edited presto-main/src/main/java/io/prestosql/metadata/MetadataManager.java (1 replacement(s)).
~~~

#### 27. edit

~~~
{
 "path": "presto-main/src/main/java/io/prestosql/metadata/MetadataManager.java",
 "old": "    public List<QualifiedObjectName> listViews(Session session, QualifiedTablePrefix prefix)\n    {\n        requireNonNull(prefix, \"prefix is null\");\n",
 "new": "    public List<QualifiedObjectName> listViews(Session session, QualifiedTablePrefix prefix)\n    {\n        requireNonNull(prefix, \"prefix is null\");\n\n        if (hasEmptyName(prefix)) {\n            return ImmutableList.of();\n        }\n"
}
~~~

**Result 27**

~~~
Edited presto-main/src/main/java/io/prestosql/metadata/MetadataManager.java (1 replacement(s)).
~~~

#### 28. edit

~~~
{
 "path": "presto-main/src/main/java/io/prestosql/metadata/MetadataManager.java",
 "old": "    public Map<QualifiedObjectName, ConnectorViewDefinition> getViews(Session session, QualifiedTablePrefix prefix)\n    {\n        requireNonNull(prefix, \"prefix is null\");\n",
 "new": "    public Map<QualifiedObjectName, ConnectorViewDefinition> getViews(Session session, QualifiedTablePrefix prefix)\n    {\n        requireNonNull(prefix, \"prefix is null\");\n\n        if (hasEmptyName(prefix)) {\n            return ImmutableMap.of();\n        }\n"
}
~~~

**Result 28**

~~~
Edited presto-main/src/main/java/io/prestosql/metadata/MetadataManager.java (1 replacement(s)).
~~~

#### 29. edit

~~~
{
 "path": "presto-main/src/main/java/io/prestosql/metadata/MetadataManager.java",
 "old": "    public List<GrantInfo> listTablePrivileges(Session session, QualifiedTablePrefix prefix)\n    {\n        requireNonNull(prefix, \"prefix is null\");\n",
 "new": "    public List<GrantInfo> listTablePrivileges(Session session, QualifiedTablePrefix prefix)\n    {\n        requireNonNull(prefix, \"prefix is null\");\n\n        if (hasEmptyName(prefix)) {\n            return ImmutableList.of();\n        }\n"
}
~~~

**Result 29**

~~~
Edited presto-main/src/main/java/io/prestosql/metadata/MetadataManager.java (1 replacement(s)).
~~~

#### 30. edit

~~~
{
 "path": "presto-main/src/main/java/io/prestosql/metadata/MetadataManager.java",
 "old": "    private Optional<CatalogMetadata> getOptionalCatalogMetadata(",
 "new": "    /**\n     * Schemas, tables and views cannot have an empty name (see {@link SchemaTableName}), so nothing can exist under such a prefix.\n     */\n    private static boolean hasEmptyName(QualifiedTablePrefix prefix)\n    {\n        return prefix.getSchemaName().filter(String::isEmpty).isPresent() ||\n                prefix.getTableName().filter(String::isEmpty).isPresent();\n    }\n\n    private Optional<CatalogMetadata> getOptionalCatalogMetadata("
}
~~~

**Result 30**

~~~
Edited presto-main/src/main/java/io/prestosql/metadata/MetadataManager.java (1 replacement(s)).
~~~

#### 31. edit

~~~
{
 "path": "presto-main/src/test/java/io/prestosql/metadata/TestEmptyNamePredicates.java",
 "old": "    @Test\n    public void testSystemTables()\n    {\n        assertCount(\"system.jdbc.tables WHERE table_cat = 'tpch' AND table_schem = 'sf1' AND table_name = ''\", 0);\n        assertCount(\"system.jdbc.tables WHERE table_cat = 'tpch' AND table_schem = ''\", 0);\n        assertCount(\"system.jdbc.columns WHERE table_cat = 'tpch' AND table_schem = 'sf1' AND table_name = ''\", 0);\n        assertCount(\"system.jdbc.columns WHERE table_cat = 'tpch' AND table_schem = ''\", 0);\n        assertCount(\"system.metadata.table_comments WHERE catalog_name = 'tpch' AND schema_name = 'sf1' AND table_name = ''\", 0);\n        assertCount(\"system.metadata.table_comments WHERE catalog_name = 'tpch' AND schema_name = ''\", 0);\n    }\n\n",
 "new": ""
}
~~~

**Result 31**

~~~
Edited presto-main/src/test/java/io/prestosql/metadata/TestEmptyNamePredicates.java (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 32. bash

~~~
{
 "command": "cd /testbed; git diff presto-main/src/main; (time mvn -o -q -pl presto-main -am test -DfailIfNoTests=false -Dtest='TestInformationSchema*,TestEmptyNamePredicates,TestQualifiedTablePrefix,TestHiddenColumns,TestAnalyzer,TestLogicalPlanner,TestCreateViewTask,TestCreateTableTask' -Dair.check.skip-all=true) 2>&1 | grep -v \"^\\s*at \\|^$\" | cut -c1-250 | tail -40",
 "timeout_s": 1800
}
~~~

**Result 32**

~~~
exit code 0, 101.7s
diff --git a/presto-main/src/main/java/io/prestosql/metadata/MetadataManager.java b/presto-main/src/main/java/io/prestosql/metadata/MetadataManager.java
index 50d26c1e42..9837338bba 100644
--- a/presto-main/src/main/java/io/prestosql/metadata/MetadataManager.java
+++ b/presto-main/src/main/java/io/prestosql/metadata/MetadataManager.java
@@ -301,6 +301,10 @@ public final class MetadataManager
     {
         requireNonNull(table, "table is null");

+        if (hasEmptyName(table.asQualifiedTablePrefix())) {
+            return Optional.empty();
+        }
+
         Optional<CatalogMetadata> catalog = getOptionalCatalogMetadata(session, table.getCatalogName());
         if (catalog.isPresent()) {
             CatalogMetadata catalogMetadata = catalog.get();
@@ -325,6 +329,10 @@ public final class MetadataManager
     {
         requireNonNull(table, "table is null");

+        if (hasEmptyName(table.asQualifiedTablePrefix())) {
+            return Optional.empty();
+        }
+
         Optional<CatalogMetadata> catalog = getOptionalCatalogMetadata(session, table.getCatalogName());
         if (catalog.isPresent()) {
             CatalogMetadata catalogMetadata = catalog.get();
@@ -349,6 +357,10 @@ public final class MetadataManager
         requireNonNull(session, "session is null");
         requireNonNull(tableName, "table is null");

+        if (hasEmptyName(tableName.asQualifiedTablePrefix())) {
+            return Optional.empty();
+        }
+
         Optional<CatalogMetadata> catalog = getOptionalCatalogMetadata(session, tableName.getCatalogName());
         if (catalog.isPresent()) {
             CatalogMetadata catalogMetadata = catalog.get();
@@ -524,6 +536,10 @@ public final class MetadataManager
     {
         requireNonNull(prefix, "prefix is null");

+        if (hasEmptyName(prefix)) {
+            return ImmutableList.of();
+        }
+
         Optional<QualifiedObjectName> objectName = prefix.asQualifiedObjectName();
         if (objectName.isPresent()) {
             return getTableHandle(session, objectName.get())
@@ -553,6 +569,10 @@ public final class MetadataManager
     {
         requireNonNull(prefix, "prefix is null");

+        if (hasEmptyName(prefix)) {
+            return ImmutableMap.of();
+        }
+
         Optional<CatalogMetadata> catalog = getOptionalCatalogMetadata(session, prefix.getCatalogName());
         Map<QualifiedObjectName, List<ColumnMetadata>> tableColumns = new HashMap<>();
         if (catalog.isPresent()) {
@@ -887,6 +907,10 @@ public final class MetadataManager
     {
         requireNonNull(prefix, "prefix is null");

+        if (hasEmptyName(prefix)) {
+            return ImmutableList.of();
+        }
+
         Optional<QualifiedObjectName> objectName = prefix.asQualifiedObjectName();
         if (objectName.isPresent()) {
             return getView(session, objectName.get())
@@ -917,6 +941,10 @@ public final class MetadataManager
     {
         requireNonNull(prefix, "prefix is null");

+        if (hasEmptyName(prefix)) {
+            return ImmutableMap.of();
+        }
+
         Optional<CatalogMetadata> catalog = getOptionalCatalogMetadata(session, prefix.getCatalogName());

         Map<QualifiedObjectName, ConnectorViewDefinition> views = new LinkedHashMap<>();
@@ -953,6 +981,10 @@ public final class MetadataManager
     @Override
     public Optional<ConnectorViewDefinition> getView(Session session, QualifiedObjectName viewName)
     {
+        if (hasEmptyName(viewName.asQualifiedTablePrefix())) {
+            return Optional.empty();
+        }
+
         Optional<CatalogMetadata> catalog = getOptionalCatalogMetadata(session, viewName.getCatalogName());
         if (catalog.isPresent()) {
             CatalogMetadata catalogMetadata = catalog.get();
@@ -1210,6 +1242,10 @@ public final class MetadataManager
     {
         requireNonNull(prefix, "prefix is null");

+        if (hasEmptyName(prefix)) {
+            return ImmutableList.of();
+        }
+
         Optional<CatalogMetadata> catalog = getOptionalCatalogMetadata(session, prefix.getCatalogName());

         ImmutableSet.Builder<GrantInfo> grantInfos = ImmutableSet.builder();
@@ -1514,6 +1550,15 @@ public final class MetadataManager
     // Helpers
     //

+    /**
+     * Schemas, tables and views cannot have an empty name (see {@link SchemaTableName}), so nothing can exist under such a prefix.
+     */
+    private static boolean hasEmptyName(QualifiedTablePrefix prefix)
+    {
+        return prefix.getSchemaName().filter(String::isEmpty).isPresent() ||
+                prefix.getTableName().filter(String::isEmpty).isPresent();
+    }
+
     private Optional<CatalogMetadata> getOptionalCatalogMetadata(Session session, String catalogName)
     {
         Optional<CatalogMetadata> optionalCatalogMetadata = transactionManager.getOptionalCatalogMetadata(session.getRequiredTransactionId(), catalogName);
real	1m41.409s
user	3m37.344s
sys	0m23.684s

~~~

#### 33. bash

~~~
{
 "command": "cd /testbed; (time mvn -o -q -pl presto-main -am test -DfailIfNoTests=false -Dtest='io.prestosql.metadata.Test*,io.prestosql.sql.planner.Test*,io.prestosql.connector.**.Test*,io.prestosql.execution.Test*Task' -Dair.check.skip-all=true) 2>&1 | grep -v \"^\\s*at \\|^$\" | cut -c1-250 | tail -20; ls -t presto-main/target/surefire-reports/*.txt | head -1 | xargs cat | head; git status --short",
 "timeout_s": 2400
}
~~~

**Result 33**

~~~
exit code 0, 140.8s
2026-12-22T20:13:42.749-0600 INFO Previously active node is missing: 350a0c99-169f-46db-b992-5c1d71b9bd59 (last seen at 192.0.2.1)
2026-12-22T20:13:42.838-0600 INFO Previously active node is missing: 536f49cd-8478-42e7-aa5f-6bc6c1169520 (last seen at 192.0.2.3)
2026-12-22T20:14:33.231-0600 INFO Removing expired transaction: 6ed998d3-c29b-4361-9c1b-969270095058
2026-12-22T20:14:52.435-0600 INFO Test io.prestosql.sql.planner.TestLocalExecutionPlanner::testProjectionCompilerFailure took 51.18s
real	2m19.919s
user	5m33.942s
sys	0m26.037s
-------------------------------------------------------------------------------
Test set: TestSuite
-------------------------------------------------------------------------------
Tests run: 371, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 86.375 s - in TestSuite
 M presto-main/src/main/java/io/prestosql/metadata/MetadataManager.java
 M presto-main/src/test/java/io/prestosql/metadata/TestInformationSchemaMetadata.java
 M presto-tests/src/test/java/io/prestosql/tests/TestInformationSchemaConnector.java
?? presto-main/src/test/java/io/prestosql/metadata/TestEmptyNamePredicates.java

~~~

**Assistant**

~~~
The query from the issue now returns no rows instead of failing with `tableName is empty`. My new tests in `presto-main` pass, along with its metadata, planner, connector and DDL task tests (371 tests, no failures).

**Cause:** `MetadataManager` passed the names from the query filter straight into `SchemaTableName` and `SchemaTablePrefix`, and both reject empty strings. The issue's query was not the only one affected. `table_schema = ''` failed the same way on `information_schema.columns` and `views`, and so did `IN ('', 'orders')`.

**Fix (`MetadataManager.java` only):** no schema, table or view can have an empty name, so nothing can match one. One small helper, `hasEmptyName`, now checks for this, and these methods return an empty result when it applies:
- **Lookups:** `getTableHandle`, `getTableHandleForStatisticsCollection`, `getSystemTable` and `getView`.
- **Listings:** `listTables`, `listTableColumns`, `listViews`, `getViews` and `listTablePrivileges`.

`system.jdbc.tables`, `system.jdbc.columns` and `system.metadata.table_comments` go through the same methods, so they should be fixed too. Connectors are also no longer asked to list tables for an empty schema name.

**Tests:**
- **`presto-main`:** the new cases run the issue's query form and its variants on all four `information_schema` tables. They also check that other values in an `IN` list still match.
- **`presto-tests`, not run:** I added similar cases to `TestInformationSchemaConnector`, including SQL queries on the `system` tables. That module can't be built offline because `jdbi3-core` is missing, so those cases haven't even been compiled. Please run that class in your CI.

I ran the builds with `-Dair.check.skip-all=true`, so the project's style checks haven't been run on this change.
~~~

Session completed.
