# trinodb__trino-2768

Local evaluation result: resolved.

Submitted patch SHA-256: `8fd67dc5547722ff4fee24ab88bec1a60ef4d18f6327c8a12d24d7119838424c`

## Submitted run

Claude Code 2.1.355 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
git log --oneline | head -3; git status --short | head; f=$(find . -name SetRoleTask.java); echo $f; cat $f; ls $(dirname $f | sed s/main/test/); grep -rln "SetRole\|SET ROLE" --include=*.java . | head -50
~~~

#### 2. bash

~~~
sed -n 270,480p presto-main/src/main/java/io/prestosql/Session.java; for t in UseTask SetSessionTask ResetSessionTask CreateRoleTask DropRoleTask GrantRolesTask RevokeRolesTask; do find . -name $t.java | xargs sed -n '40,200p'; done
~~~

**Result 1**

~~~
exit code 0, 1.5s
b749331afc Avoid variable within format pattern
1413773bf6 Report taskInstanceId on mismatch
98db07b689 Limit pushdown for Elasticsearch connector
./presto-main/src/main/java/io/prestosql/execution/SetRoleTask.java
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
package io.prestosql.execution;

import com.google.common.util.concurrent.ListenableFuture;
import io.prestosql.Session;
import io.prestosql.metadata.Metadata;
import io.prestosql.security.AccessControl;
import io.prestosql.security.SecurityContext;
import io.prestosql.spi.security.SelectedRole;
import io.prestosql.sql.tree.Expression;
import io.prestosql.sql.tree.SetRole;
import io.prestosql.transaction.TransactionManager;

import java.util.List;

import static com.google.common.util.concurrent.Futures.immediateFuture;
import static io.prestosql.metadata.MetadataUtil.createCatalogName;
import static java.util.Locale.ENGLISH;

public class SetRoleTask
        implements DataDefinitionTask<SetRole>
{
    @Override
    public String getName()
    {
        return "SET ROLE";
    }

    @Override
    public ListenableFuture<?> execute(SetRole statement, TransactionManager transactionManager, Metadata metadata, AccessControl accessControl, QueryStateMachine stateMachine, List<Expression> parameters)
    {
        Session session = stateMachine.getSession();
        String catalog = createCatalogName(session, statement);
        if (statement.getType() == SetRole.Type.ROLE) {
            accessControl.checkCanSetRole(
                    SecurityContext.of(session),
                    statement.getRole().map(c -> c.getValue().toLowerCase(ENGLISH)).get(),
                    catalog);
        }
        SelectedRole.Type type;
        switch (statement.getType()) {
            case ROLE:
                type = SelectedRole.Type.ROLE;
                break;
            case ALL:
                type = SelectedRole.Type.ALL;
                break;
            case NONE:
                type = SelectedRole.Type.NONE;
                break;
            default:
                throw new IllegalArgumentException("Unsupported type: " + statement.getType());
        }
        stateMachine.addSetRole(catalog, new SelectedRole(type, statement.getRole().map(c -> c.getValue().toLowerCase(ENGLISH))));
        return immediateFuture(null);
    }
}
ls: cannot access './presto-test/src/main/java/io/prestosql/execution': No such file or directory
./presto-main/src/main/java/io/prestosql/security/DenyAllAccessControl.java
./presto-main/src/main/java/io/prestosql/security/AccessControlManager.java
./presto-main/src/main/java/io/prestosql/security/ForwardingAccessControl.java
./presto-main/src/main/java/io/prestosql/security/AllowAllAccessControl.java
./presto-main/src/main/java/io/prestosql/security/AccessControl.java
./presto-main/src/main/java/io/prestosql/execution/QueryStateMachine.java
./presto-main/src/main/java/io/prestosql/execution/QueryInfo.java
./presto-main/src/main/java/io/prestosql/execution/SetRoleTask.java
./presto-main/src/main/java/io/prestosql/metadata/MetadataUtil.java
./presto-main/src/main/java/io/prestosql/Session.java
./presto-main/src/main/java/io/prestosql/util/StatementUtils.java
./presto-main/src/main/java/io/prestosql/server/protocol/ExecutingStatementResource.java
./presto-main/src/main/java/io/prestosql/server/protocol/Query.java
./presto-main/src/main/java/io/prestosql/server/CoordinatorModule.java
./presto-main/src/test/java/io/prestosql/execution/TestSetRoleTask.java
./presto-client/src/main/java/io/prestosql/client/StatementClientV1.java
./presto-client/src/main/java/io/prestosql/client/StatementClient.java
./presto-spi/src/main/java/io/prestosql/spi/connector/ConnectorAccessControl.java
./presto-spi/src/main/java/io/prestosql/spi/security/AccessDeniedException.java
./presto-plugin-toolkit/src/main/java/io/prestosql/plugin/base/classloader/ClassLoaderSafeConnectorAccessControl.java
./presto-plugin-toolkit/src/main/java/io/prestosql/plugin/base/security/FileBasedAccessControl.java
./presto-plugin-toolkit/src/main/java/io/prestosql/plugin/base/security/AllowAllAccessControl.java
./presto-plugin-toolkit/src/main/java/io/prestosql/plugin/base/security/ForwardingConnectorAccessControl.java
./presto-parser/src/main/java/io/prestosql/sql/parser/AstBuilder.java
./presto-parser/src/main/java/io/prestosql/sql/tree/SetRole.java
./presto-parser/src/main/java/io/prestosql/sql/tree/AstVisitor.java
./presto-parser/src/main/java/io/prestosql/sql/SqlFormatter.java
./presto-parser/src/test/java/io/prestosql/sql/parser/TestSqlParser.java
./presto-parser/target/generated-sources/antlr4/io/prestosql/sql/parser/SqlBaseListener.java
./presto-parser/target/generated-sources/antlr4/io/prestosql/sql/parser/SqlBaseVisitor.java
./presto-parser/target/generated-sources/antlr4/io/prestosql/sql/parser/SqlBaseParser.java
./presto-parser/target/generated-sources/antlr4/io/prestosql/sql/parser/SqlBaseBaseVisitor.java
./presto-parser/target/generated-sources/antlr4/io/prestosql/sql/parser/SqlBaseBaseListener.java
./presto-product-tests/src/main/java/io/prestosql/tests/utils/JdbcDriverUtils.java
./presto-product-tests/src/main/java/io/prestosql/tests/cli/TestPrestoCli.java
./presto-product-tests/src/main/java/io/prestosql/tests/hive/TestGrantRevoke.java
./presto-product-tests/src/main/java/io/prestosql/tests/hive/TestSqlStandardAccessControlChecks.java
./presto-product-tests/src/main/java/io/prestosql/tests/hive/TestRoles.java
./presto-hive/src/main/java/io/prestosql/plugin/hive/security/LegacyAccessControl.java
./presto-hive/src/main/java/io/prestosql/plugin/hive/security/SqlStandardAccessControl.java
./presto-hive/src/test/java/io/prestosql/plugin/hive/TestHiveRoles.java
./presto-hive/src/test/java/io/prestosql/plugin/hive/HiveQueryRunner.java
./presto-cli/src/main/java/io/prestosql/cli/Console.java
./presto-cli/src/main/java/io/prestosql/cli/Query.java
./presto-jdbc/src/main/java/io/prestosql/jdbc/PrestoConnection.java
./presto-jdbc/src/test/java/io/prestosql/jdbc/TestPrestoDriver.java
./presto-jdbc/src/test/java/io/prestosql/jdbc/TestPrestoDatabaseMetaData.java
./presto-jdbc/src/test/java/io/prestosql/jdbc/TestJdbcConnection.java

~~~

**Result 2**

~~~
exit code 0, 0.7s
        return systemProperties;
    }

    public Map<String, String> getPreparedStatements()
    {
        return preparedStatements;
    }

    public String getPreparedStatementFromExecute(Execute execute)
    {
        return getPreparedStatement(execute.getName().getValue());
    }

    public String getPreparedStatement(String name)
    {
        String sql = preparedStatements.get(name);
        checkCondition(sql != null, NOT_FOUND, "Prepared statement not found: " + name);
        return sql;
    }

    public Session beginTransactionId(TransactionId transactionId, TransactionManager transactionManager, AccessControl accessControl)
    {
        requireNonNull(transactionId, "transactionId is null");
        checkArgument(!this.transactionId.isPresent(), "Session already has an active transaction");
        requireNonNull(transactionManager, "transactionManager is null");
        requireNonNull(accessControl, "accessControl is null");

        for (Entry<String, String> property : systemProperties.entrySet()) {
            // verify permissions
            accessControl.checkCanSetSystemSessionProperty(identity, property.getKey());

            // validate session property value
            sessionPropertyManager.validateSystemSessionProperty(property.getKey(), property.getValue());
        }

        // Now that there is a transaction, the catalog name can be resolved to a connector, and the catalog properties can be validated
        ImmutableMap.Builder<CatalogName, Map<String, String>> connectorProperties = ImmutableMap.builder();
        for (Entry<String, Map<String, String>> catalogEntry : unprocessedCatalogProperties.entrySet()) {
            String catalogName = catalogEntry.getKey();
            Map<String, String> catalogProperties = catalogEntry.getValue();
            if (catalogProperties.isEmpty()) {
                continue;
            }
            CatalogName catalog = transactionManager.getOptionalCatalogMetadata(transactionId, catalogName)
                    .orElseThrow(() -> new PrestoException(NOT_FOUND, "Session property catalog does not exist: " + catalogName))
                    .getCatalogName();

            for (Entry<String, String> property : catalogProperties.entrySet()) {
                // verify permissions
                accessControl.checkCanSetCatalogSessionProperty(new SecurityContext(transactionId, identity), catalogName, property.getKey());

                // validate session property value
                sessionPropertyManager.validateCatalogSessionProperty(catalog, catalogName, property.getKey(), property.getValue());
            }
            connectorProperties.put(catalog, catalogProperties);
        }

        ImmutableMap.Builder<String, SelectedRole> roles = ImmutableMap.builder();
        for (Entry<String, SelectedRole> entry : identity.getRoles().entrySet()) {
            String catalogName = entry.getKey();
            SelectedRole role = entry.getValue();
            CatalogName catalog = transactionManager.getOptionalCatalogMetadata(transactionId, catalogName)
                    .orElseThrow(() -> new PrestoException(NOT_FOUND, "Catalog does not exist: " + catalogName))
                    .getCatalogName();
            if (role.getType() == SelectedRole.Type.ROLE) {
                accessControl.checkCanSetRole(new SecurityContext(transactionId, identity), role.getRole().get(), catalogName);
            }
            roles.put(catalog.getCatalogName(), role);

            String informationSchemaCatalogName = createInformationSchemaCatalogName(catalog).getCatalogName();
            if (transactionManager.getCatalogNames(transactionId).containsKey(informationSchemaCatalogName)) {
                roles.put(informationSchemaCatalogName, role);
            }

            String systemTablesCatalogName = createSystemTablesCatalogName(catalog).getCatalogName();
            if (transactionManager.getCatalogNames(transactionId).containsKey(systemTablesCatalogName)) {
                roles.put(systemTablesCatalogName, role);
            }
        }

        return new Session(
                queryId,
                Optional.of(transactionId),
                clientTransactionSupport,
                Identity.from(identity)
                        .withRoles(roles.build())
                        .build(),
                source,
                catalog,
                schema,
                path,
                traceToken,
                timeZoneKey,
                locale,
                remoteUserAddress,
                userAgent,
                clientInfo,
                clientTags,
                clientCapabilities,
                resourceEstimates,
                startTime,
                systemProperties,
                connectorProperties.build(),
                ImmutableMap.of(),
                sessionPropertyManager,
                preparedStatements);
    }

    public Session withDefaultProperties(Map<String, String> systemPropertyDefaults, Map<String, Map<String, String>> catalogPropertyDefaults)
    {
        requireNonNull(systemPropertyDefaults, "systemPropertyDefaults is null");
        requireNonNull(catalogPropertyDefaults, "catalogPropertyDefaults is null");

        // to remove this check properties must be authenticated and validated as in beginTransactionId
        checkState(
                !this.transactionId.isPresent() && this.connectorProperties.isEmpty(),
                "Session properties cannot be overridden once a transaction is active");

        Map<String, String> systemProperties = new HashMap<>();
        systemProperties.putAll(systemPropertyDefaults);
        systemProperties.putAll(this.systemProperties);

        Map<String, Map<String, String>> connectorProperties = catalogPropertyDefaults.entrySet().stream()
                .map(entry -> Maps.immutableEntry(entry.getKey(), new HashMap<>(entry.getValue())))
                .collect(Collectors.toMap(Entry::getKey,
...[4482 characters omitted]...
cessControl accessControl, QueryStateMachine stateMachine, List<Expression> parameters)
    {
        Session session = stateMachine.getSession();
        QualifiedName propertyName = statement.getName();
        List<String> parts = propertyName.getParts();
        if (parts.size() > 2) {
            throw semanticException(INVALID_SESSION_PROPERTY, statement, "Invalid session property '%s'", propertyName);
        }

        // validate the property name
        PropertyMetadata<?> propertyMetadata;
        if (parts.size() == 1) {
            accessControl.checkCanSetSystemSessionProperty(session.getIdentity(), parts.get(0));
            propertyMetadata = metadata.getSessionPropertyManager().getSystemSessionPropertyMetadata(parts.get(0))
                    .orElseThrow(() -> semanticException(INVALID_SESSION_PROPERTY, statement, "Session property %s does not exist", statement.getName()));
        }
        else {
            CatalogName catalogName = metadata.getCatalogHandle(stateMachine.getSession(), parts.get(0))
                    .orElseThrow(() -> semanticException(CATALOG_NOT_FOUND, statement, "Catalog %s does not exist", parts.get(0)));
            accessControl.checkCanSetCatalogSessionProperty(SecurityContext.of(session), parts.get(0), parts.get(1));
            propertyMetadata = metadata.getSessionPropertyManager().getConnectorSessionPropertyMetadata(catalogName, parts.get(1))
                    .orElseThrow(() -> semanticException(INVALID_SESSION_PROPERTY, statement, "Session property %s does not exist", statement.getName()));
        }

        Type type = propertyMetadata.getSqlType();
        Object objectValue;

        try {
            objectValue = evaluatePropertyValue(statement.getValue(), type, session, metadata, parameterExtractor(statement, parameters));
        }
        catch (PrestoException e) {
            throw new PrestoException(
                    INVALID_SESSION_PROPERTY,
                    format("Unable to set session property '%s' to '%s': %s", propertyName, statement.getValue(), e.getRawMessage()));
        }

        String value = serializeSessionProperty(type, objectValue);

        // verify the SQL value can be decoded by the property
        propertyMetadata.decode(objectValue);

        stateMachine.addSetSessionProperties(propertyName.toString(), value);

        return immediateFuture(null);
    }
}
    @Override
    public ListenableFuture<?> execute(ResetSession statement, TransactionManager transactionManager, Metadata metadata, AccessControl accessControl, QueryStateMachine stateMachine, List<Expression> parameters)
    {
        List<String> parts = statement.getName().getParts();
        if (parts.size() > 2) {
            throw semanticException(INVALID_SESSION_PROPERTY, statement, "Invalid session property '%s'", statement.getName());
        }

        // validate the property name
        if (parts.size() == 1) {
            metadata.getSessionPropertyManager().getSystemSessionPropertyMetadata(parts.get(0))
                    .orElseThrow(() -> semanticException(INVALID_SESSION_PROPERTY, statement, "Session property %s does not exist", statement.getName()));
        }
        else {
            CatalogName catalogName = metadata.getCatalogHandle(stateMachine.getSession(), parts.get(0))
                    .orElseThrow(() -> semanticException(CATALOG_NOT_FOUND, statement, "Catalog %s does not exist", parts.get(0)));
            metadata.getSessionPropertyManager().getConnectorSessionPropertyMetadata(catalogName, parts.get(1))
                    .orElseThrow(() -> semanticException(INVALID_SESSION_PROPERTY, statement, "Session property %s does not exist", statement.getName()));
        }

        stateMachine.addResetSessionProperties(statement.getName().toString());

        return immediateFuture(null);
    }
}
{
    @Override
    public String getName()
    {
        return "CREATE ROLE";
    }

    @Override
    public ListenableFuture<?> execute(CreateRole statement, TransactionManager transactionManager, Metadata metadata, AccessControl accessControl, QueryStateMachine stateMachine, List<Expression> parameters)
    {
        Session session = stateMachine.getSession();
        String catalog = createCatalogName(session, statement);
        String role = statement.getName().getValue().toLowerCase(ENGLISH);
        Optional<PrestoPrincipal> grantor = statement.getGrantor().map(specification -> createPrincipal(session, specification));
        accessControl.checkCanCreateRole(session.toSecurityContext(), role, grantor, catalog);
        Set<String> existingRoles = metadata.listRoles(session, catalog);
        if (existingRoles.contains(role)) {
            throw semanticException(ROLE_ALREADY_EXISTS, statement, "Role '%s' already exists", role);
        }
        if (grantor.isPresent() && grantor.get().getType() == ROLE && !existingRoles.contains(grantor.get().getName())) {
            throw semanticException(ROLE_NOT_FOUND, statement, "Role '%s' does not exist", grantor.get().getName());
        }
        metadata.createRole(session, role, grantor, catalog);
        return immediateFuture(null);
    }
}
    }

    @Override
    public ListenableFuture<?> execute(DropRole statement, TransactionManager transactionManager, Metadata metadata, AccessControl accessControl, QueryStateMachine stateMachine, List<Expression> parameters)
    {
        Session session = stateMachine.getSession();
        String catalog = createCatalogName(session, statement);
        String role = statement.getName().getValue().toLowerCase(ENGLISH);
        accessControl.checkCanDropRole(session.toSecurityContext(), role, catalog);
        Set<String> existingRoles = metadata.listRoles(session, catalog);
        if (!existingRoles.contains(role)) {
            throw semanticException(ROLE_NOT_FOUND, statement, "Role '%s' does not exist", role);
        }
        metadata.dropRole(session, role, catalog);
        return immediateFuture(null);
    }
}
public class GrantRolesTask
        implements DataDefinitionTask<GrantRoles>
{
    @Override
    public String getName()
    {
        return "GRANT ROLE";
    }

    @Override
    public ListenableFuture<?> execute(GrantRoles statement, TransactionManager transactionManager, Metadata metadata, AccessControl accessControl, QueryStateMachine stateMachine, List<Expression> parameters)
    {
        Session session = stateMachine.getSession();

        Set<String> roles = statement.getRoles().stream().map(role -> role.getValue().toLowerCase(Locale.ENGLISH)).collect(toImmutableSet());
        Set<PrestoPrincipal> grantees = statement.getGrantees().stream()
                .map(MetadataUtil::createPrincipal)
                .collect(toImmutableSet());
        boolean withAdminOption = statement.isWithAdminOption();
        Optional<PrestoPrincipal> grantor = statement.getGrantor().map(specification -> createPrincipal(session, specification));
        String catalog = createCatalogName(session, statement);

        Set<String> availableRoles = metadata.listRoles(session, catalog);
        Set<String> specifiedRoles = new LinkedHashSet<>();
        specifiedRoles.addAll(roles);
        grantees.stream()
                .filter(principal -> principal.getType() == ROLE)
                .map(PrestoPrincipal::getName)
                .forEach(specifiedRoles::add);
        if (grantor.isPresent() && grantor.get().getType() == ROLE) {
            specifiedRoles.add(grantor.get().getName());
        }

        for (String role : specifiedRoles) {
            if (!availableRoles.contains(role)) {
                throw semanticException(ROLE_NOT_FOUND, statement, "Role '%s' does not exist", role);
            }
        }

        accessControl.checkCanGrantRoles(session.toSecurityContext(), roles, grantees, withAdminOption, grantor, catalog);
        metadata.grantRoles(session, roles, grantees, withAdminOption, grantor, catalog);

        return immediateFuture(null);
    }
}
public class RevokeRolesTask
        implements DataDefinitionTask<RevokeRoles>
{
    @Override
    public String getName()
    {
        return "GRANT ROLE";
    }

    @Override
    public ListenableFuture<?> execute(RevokeRoles statement, TransactionManager transactionManager, Metadata metadata, AccessControl accessControl, QueryStateMachine stateMachine, List<Expression> parameters)
    {
        Session session = stateMachine.getSession();

        Set<String> roles = statement.getRoles().stream().map(role -> role.getValue().toLowerCase(Locale.ENGLISH)).collect(toImmutableSet());
        Set<PrestoPrincipal> grantees = statement.getGrantees().stream()
                .map(MetadataUtil::createPrincipal)
                .collect(toImmutableSet());
        boolean adminOptionFor = statement.isAdminOptionFor();
        Optional<PrestoPrincipal> grantor = statement.getGrantor().map(specification -> createPrincipal(session, specification));
        String catalog = createCatalogName(session, statement);

        Set<String> availableRoles = metadata.listRoles(session, catalog);
        Set<String> specifiedRoles = new LinkedHashSet<>();
        specifiedRoles.addAll(roles);
        grantees.stream()
                .filter(principal -> principal.getType() == ROLE)
                .map(PrestoPrincipal::getName)
                .forEach(specifiedRoles::add);
        if (grantor.isPresent() && grantor.get().getType() == ROLE) {
            specifiedRoles.add(grantor.get().getName());
        }

        for (String role : specifiedRoles) {
            if (!availableRoles.contains(role)) {
                throw semanticException(ROLE_NOT_FOUND, statement, "Role '%s' does not exist", role);
            }
        }

        accessControl.checkCanRevokeRoles(session.toSecurityContext(), roles, grantees, adminOptionFor, grantor, catalog);
        metadata.revokeRoles(session, roles, grantees, adminOptionFor, grantor, catalog);

        return immediateFuture(null);
    }
}

~~~

#### 3. bash

~~~
cat presto-main/src/test/java/io/prestosql/execution/TestSetRoleTask.java | sed -n 14,250p; cat presto-main/src/main/java/io/prestosql/metadata/MetadataUtil.java | sed -n 14,260p; sed -n 14,200p presto-main/src/main/java/io/prestosql/execution/UseTask.java; ls presto-main/src/test/java/io/prestosql/execution | grep -i "task\|Session"
~~~

**Result 3**

~~~
exit code 0, 0.2s
package io.prestosql.execution;

import com.google.common.collect.ImmutableList;
import com.google.common.collect.ImmutableMap;
import io.prestosql.execution.warnings.WarningCollector;
import io.prestosql.metadata.CatalogManager;
import io.prestosql.metadata.Metadata;
import io.prestosql.security.AccessControl;
import io.prestosql.security.AllowAllAccessControl;
import io.prestosql.spi.resourcegroups.ResourceGroupId;
import io.prestosql.spi.security.SelectedRole;
import io.prestosql.sql.analyzer.FeaturesConfig;
import io.prestosql.sql.parser.ParsingOptions;
import io.prestosql.sql.parser.SqlParser;
import io.prestosql.sql.tree.SetRole;
import io.prestosql.transaction.TransactionManager;
import org.testng.annotations.AfterClass;
import org.testng.annotations.BeforeClass;
import org.testng.annotations.Test;

import java.net.URI;
import java.util.Map;
import java.util.Optional;
import java.util.concurrent.ExecutorService;

import static io.airlift.concurrent.Threads.daemonThreadsNamed;
import static io.prestosql.metadata.MetadataManager.createTestMetadataManager;
import static io.prestosql.testing.TestingSession.createBogusTestingCatalog;
import static io.prestosql.testing.TestingSession.testSessionBuilder;
import static io.prestosql.transaction.InMemoryTransactionManager.createTestTransactionManager;
import static java.util.concurrent.Executors.newCachedThreadPool;
import static org.testng.Assert.assertEquals;

public class TestSetRoleTask
{
    private static final String CATALOG_NAME = "foo";

    private TransactionManager transactionManager;
    private AccessControl accessControl;
    private Metadata metadata;
    private ExecutorService executor;
    private SqlParser parser;

    @BeforeClass
    public void setUp()
    {
        CatalogManager catalogManager = new CatalogManager();
        transactionManager = createTestTransactionManager(catalogManager);
        accessControl = new AllowAllAccessControl();

        metadata = createTestMetadataManager(transactionManager, new FeaturesConfig());

        catalogManager.registerCatalog(createBogusTestingCatalog(CATALOG_NAME));
        executor = newCachedThreadPool(daemonThreadsNamed("test-set-role-task-executor-%s"));
        parser = new SqlParser();
    }

    @AfterClass(alwaysRun = true)
    public void tearDown()
    {
        executor.shutdownNow();
        executor = null;
        metadata = null;
        accessControl = null;
        transactionManager = null;
        parser = null;
    }

    @Test
    public void testSetRole()
    {
        assertSetRole("SET ROLE ALL", ImmutableMap.of(CATALOG_NAME, new SelectedRole(SelectedRole.Type.ALL, Optional.empty())));
        assertSetRole("SET ROLE NONE", ImmutableMap.of(CATALOG_NAME, new SelectedRole(SelectedRole.Type.NONE, Optional.empty())));
        assertSetRole("SET ROLE bar", ImmutableMap.of(CATALOG_NAME, new SelectedRole(SelectedRole.Type.ROLE, Optional.of("bar"))));
    }

    private void assertSetRole(String statement, Map<String, SelectedRole> expected)
    {
        SetRole setRole = (SetRole) parser.createStatement(statement, new ParsingOptions());
        QueryStateMachine stateMachine = QueryStateMachine.begin(
                statement,
                Optional.empty(),
                testSessionBuilder()
                        .setCatalog(CATALOG_NAME)
                        .build(),
                URI.create("fake://uri"),
                new ResourceGroupId("test"),
                false,
                transactionManager,
                accessControl,
                executor,
                metadata,
                WarningCollector.NOOP);
        new SetRoleTask().execute(setRole, transactionManager, metadata, accessControl, stateMachine, ImmutableList.of());
        QueryInfo queryInfo = stateMachine.getQueryInfo(Optional.empty());
        assertEquals(queryInfo.getSetRoles(), expected);
    }
}
package io.prestosql.metadata;

import com.google.common.collect.ImmutableList;
import com.google.common.collect.ImmutableMap;
import com.google.common.collect.Lists;
import io.prestosql.Session;
import io.prestosql.spi.PrestoException;
import io.prestosql.spi.connector.CatalogSchemaName;
import io.prestosql.spi.connector.ColumnMetadata;
import io.prestosql.spi.connector.ConnectorTableMetadata;
import io.prestosql.spi.connector.SchemaTableName;
import io.prestosql.spi.security.PrestoPrincipal;
import io.prestosql.spi.type.Type;
import io.prestosql.sql.tree.GrantorSpecification;
import io.prestosql.sql.tree.Node;
import io.prestosql.sql.tree.PrincipalSpecification;
import io.prestosql.sql.tree.QualifiedName;

import java.util.List;
import java.util.Optional;

import static com.google.common.base.Preconditions.checkArgument;
import static io.prestosql.spi.StandardErrorCode.MISSING_CATALOG_NAME;
import static io.prestosql.spi.StandardErrorCode.MISSING_SCHEMA_NAME;
import static io.prestosql.spi.StandardErrorCode.SYNTAX_ERROR;
import static io.prestosql.spi.security.PrincipalType.ROLE;
import static io.prestosql.spi.security.PrincipalType.USER;
import static io.prestosql.sql.analyzer.SemanticExceptions.semanticException;
import static java.lang.String.format;
import static java.util.Locale.ENGLISH;
import static java.util.Objects.requireNonNull;

public final class MetadataUtil
{
    private MetadataUtil() {}

    public static void checkTableName(String catalogName, Optional<String> schemaName, Optional<String> tableName)
    {
        checkCatalogName(catalogName);
        schemaName.ifPresent(name -> checkLowerCase(name, "schemaName"));
        tableName.ifPresent(name -> checkLowerCase(name, "tableName"));

        checkArgument(schemaName.isPresent() || !tableName.isPresent(), "tableName specified but schemaName is missing");
    }

    public static String checkCatalogName(String catalogName)
    {
        return checkLowerCase(catalogName, "catalogName");
    }

    public static String checkSchemaName(String schemaName)
    {
        return checkLowerCase(schemaName, "schemaName");
    }

    public static String checkTableName(String tableName)
    {
        return checkLowerCase(tableName, "tableName");
    }

    public static void checkObjectName(String catalogName, String schemaName, String objectName)
    {
        checkLowerCase(catalogName, "catalogName");
        checkLowerCase(schemaName, "schemaName");
        checkLowerCase(objectName, "objectName");
    }

    public static String checkLowerCase(String value, String name)
    {
        if (value == null) {
            throw new NullPointerException(format("%s is null", name));
        }
        checkArgument(value.equals(value.toLowerCase(ENGLISH)), "%s is not lowercase: %s", name, value);
        return value;
    }

    public static ColumnMetadata findColumnMetadata(ConnectorTableMetadata tableMetadata, String columnName)
    {
        for (ColumnMetadata columnMetadata : tableMetadata.getColumns()) {
            if (columnName.equals(columnMetadata.getName())) {
                return columnMetadata;
            }
        }
        return null;
    }

    public static String createCatalogName(Session session, Node node)
    {
        Optional<String> sessionCatalog = session.getCatalog();

        if (!sessionCatalog.isPresent()) {
            throw semanticException(MISSING_CATALOG_NAME, node, "Session catalog must be set");
        }

        return sessionCatalog.get();
    }

    public static CatalogSchemaName createCatalogSchemaName(Session session, Node node, Optional<QualifiedName> schema)
    {
        String catalogName = session.getCatalog().orElse(null);
        String schemaName = session.getSchema().orElse(null);

        if (schema.isPresent()) {
            List<String> parts = schema.get().getParts();
            if (parts.size() > 2) {
                throw semanticException(SYNTAX_ERROR, node, "Too many parts in schema name: %s", schema.get());
            }
            if (parts.size() == 2) {
                catalogName = parts.get(0);
            }
            schemaName = schema.get().getSuffix();
        }

        if (catalogName == null) {
            throw semanticException(MISSING_CATALOG_NAME, node, "Catalog must be specified when session catalog is not set");
        }
        if (schemaName == null) {
            throw semanticException(MISSING_SCHEMA_NAME, node, "Schema must be specified when session schema is not set");
        }

        return new CatalogSchemaName(catalogName, schemaName);
    }

    public static QualifiedObjectName createQualifiedObjectName(Session session, Node node, QualifiedName name)
    {
        requireNonNull(session, "session is null");
        requireNonNull(name, "name is null");
        if (name.getParts().size() > 3) {
            throw new PrestoException(SYNTAX_ERROR, format("Too many dots in table name: %s", name));
        }

        List<String> parts = Lists.reverse(name.getParts());
        String objectName = parts.get(0);
        String schemaName = (parts.size() > 1) ? parts.get(1) : session.getSchema().orElseThrow(() ->
                semanticException(MISSING_SCHEMA_NAME, node, "Schema must be specified when session schema is not set"));
        String catalogName = (parts.size() > 2) ? parts.get(2) : session.getCatalog().orElseThrow(() ->
                semanticException(MISSING_CATALOG_NAME, node, "Catalog must be specified when session catalog is not set"));

        return new QualifiedObjectName(catalogName, schemaName, objectName);
    }

    public static PrestoPrincipal createPrincipal(Session session, GrantorSpecification specification)
    {
        GrantorSpecification.Type type = specification.getType();
        switch (type) {
            case PRINCIPAL:
                return createPrincipal(specification.getPrincipal().get());
            case CURRENT_USER:
                return new PrestoPrincipal(USER, session.getIdentity().getUser());
            case CURRENT_ROLE:
                // TODO: will be implemented once the "SET ROLE" statement is introduced
                throw new UnsupportedOperationException("CURRENT_ROLE is not yet supported");
            default:
                throw new IllegalArgumentException("Unsupported type: " + type);
        }
    }

    public static PrestoPrincipal createPrincipal(PrincipalSpecification specification)
    {
        PrincipalSpecification.Type type = specification.getType();
        switch (type) {
            case UNSPECIFIED:
            case USER:
                return new PrestoPrincipal(USER, specification.getName().getValue());
            case ROLE:
                return new PrestoPrincipal(ROLE, specification.getName().getValue());
            default:
                throw new IllegalArgumentException("Unsupported type: " + type);
        }
    }

    public static boolean tableExists(Metadata metadata, Session session, String table)
    {
        if (!session.getCatalog().isPresent() || !session.getSchema().isPresent()) {
            return false;
        }
        QualifiedObjectName name = new QualifiedObjectName(session.getCatalog().get(), session.getSchema().get(), table);
        return metadata.getTableHandle(session, name).isPresent();
    }

    public static class TableMetadataBuilder
    {
        public static TableMetadataBuilder tableMetadataBuilder(SchemaTableName tableName)
        {
            return new TableMetadataBuilder(tableName);
        }

        private final SchemaTableName tableName;
        private final ImmutableList.Builder<ColumnMetadata> columns = ImmutableList.builder();
        private final ImmutableMap.Builder<String, Object> properties = ImmutableMap.builder();
        private final Optional<String> comment;

        private TableMetadataBuilder(SchemaTableName tableName)
        {
            this(tableName, Optional.empty());
        }

        private TableMetadataBuilder(SchemaTableName tableName, Optional<String> comment)
        {
            this.tableName = tableName;
            this.comment = comment;
        }

        public TableMetadataBuilder column(String columnName, Type type)
        {
            columns.add(new ColumnMetadata(columnName, type));
            return this;
        }

        public TableMetadataBuilder hiddenColumn(String columnName, Type type)
        {
            columns.add(ColumnMetadata.builder()
                    .setName(columnName)
                    .setType(type)
                    .setHidden(true)
                    .build());
            return this;
        }

        public TableMetadataBuilder property(String name, Object value)
        {
            properties.put(name, value);
            return this;
        }

        public ConnectorTableMetadata build()
        {
            return new ConnectorTableMetadata(tableName, columns.build(), properties.build(), comment);
        }
    }
}
package io.prestosql.execution;

import com.google.common.util.concurrent.ListenableFuture;
import io.prestosql.Session;
import io.prestosql.metadata.Metadata;
import io.prestosql.security.AccessControl;
import io.prestosql.spi.PrestoException;
import io.prestosql.spi.connector.CatalogSchemaName;
import io.prestosql.sql.tree.Expression;
import io.prestosql.sql.tree.Use;
import io.prestosql.transaction.TransactionManager;

import java.util.List;

import static com.google.common.util.concurrent.Futures.immediateFuture;
import static io.prestosql.spi.StandardErrorCode.MISSING_CATALOG_NAME;
import static io.prestosql.spi.StandardErrorCode.NOT_FOUND;
import static io.prestosql.sql.analyzer.SemanticExceptions.semanticException;
import static java.util.Locale.ENGLISH;

public class UseTask
        implements DataDefinitionTask<Use>
{
    @Override
    public String getName()
    {
        return "USE";
    }

    @Override
    public ListenableFuture<?> execute(Use statement, TransactionManager transactionManager, Metadata metadata, AccessControl accessControl, QueryStateMachine stateMachine, List<Expression> parameters)
    {
        Session session = stateMachine.getSession();

        String catalog = statement.getCatalog()
                .map(identifier -> identifier.getValue().toLowerCase(ENGLISH))
                .orElseGet(() -> session.getCatalog().orElseThrow(() ->
                        semanticException(MISSING_CATALOG_NAME, statement, "Catalog must be specified when session catalog is not set")));

        if (!metadata.getCatalogHandle(session, catalog).isPresent()) {
            throw new PrestoException(NOT_FOUND, "Catalog does not exist: " + catalog);
        }

        String schema = statement.getSchema().getValue().toLowerCase(ENGLISH);

        CatalogSchemaName name = new CatalogSchemaName(catalog, schema);
        if (!metadata.schemaExists(session, name)) {
            throw new PrestoException(NOT_FOUND, "Schema does not exist: " + name);
        }

        if (statement.getCatalog().isPresent()) {
            stateMachine.setSetCatalog(catalog);
        }
        stateMachine.setSetSchema(schema);

        return immediateFuture(null);
    }
}
MockRemoteTaskFactory.java
TaskTestUtils.java
TestCommitTask.java
TestCreateTableTask.java
TestDeallocateTask.java
TestPrepareTask.java
TestResetSessionTask.java
TestRollbackTask.java
TestSetPathTask.java
TestSetRoleTask.java
TestSetSessionTask.java
TestSqlTask.java
TestSqlTaskExecution.java
TestSqlTaskManager.java
TestStartTransactionTask.java
TestTaskManagerConfig.java

~~~

#### 4. bash

~~~
grep -rn "createCatalogName(" --include=*.java . ; grep -rn "atalog does not exist\|atalog '.*does not exist\|CATALOG_NOT_FOUND" --include=*.java . | grep -v "^./presto-main/src/main/java/io/prestosql/connector/" | head -60; git log --oneline -8 -- presto-main/src/main/java/io/prestosql/execution/SetRoleTask.java presto-main/src/test/java/io/prestosql/execution/TestSetRoleTask.java; ls presto-main/target | head; ls presto-docs/src/main/sphinx/release | sort -V| tail -3
~~~

**Result 4**

~~~
exit code 0, 0.6s
./presto-main/src/main/java/io/prestosql/execution/RevokeRolesTask.java:60:        String catalog = createCatalogName(session, statement);
./presto-main/src/main/java/io/prestosql/execution/GrantRolesTask.java:60:        String catalog = createCatalogName(session, statement);
./presto-main/src/main/java/io/prestosql/execution/CreateRoleTask.java:51:        String catalog = createCatalogName(session, statement);
./presto-main/src/main/java/io/prestosql/execution/SetRoleTask.java:45:        String catalog = createCatalogName(session, statement);
./presto-main/src/main/java/io/prestosql/execution/DropRoleTask.java:46:        String catalog = createCatalogName(session, statement);
./presto-main/src/main/java/io/prestosql/metadata/MetadataUtil.java:100:    public static String createCatalogName(Session session, Node node)
./presto-main/src/main/java/io/prestosql/transaction/InMemoryTransactionManager.java:218:                .orElseThrow(() -> new PrestoException(NOT_FOUND, "Catalog does not exist: " + catalogName));
./presto-main/src/main/java/io/prestosql/execution/CallTask.java:51:import static io.prestosql.spi.StandardErrorCode.CATALOG_NOT_FOUND;
./presto-main/src/main/java/io/prestosql/execution/CallTask.java:81:                .orElseThrow(() -> semanticException(CATALOG_NOT_FOUND, call, "Catalog %s does not exist", procedureName.getCatalogName()));
./presto-main/src/main/java/io/prestosql/execution/UseTask.java:54:            throw new PrestoException(NOT_FOUND, "Catalog does not exist: " + catalog);
./presto-main/src/main/java/io/prestosql/execution/SetSessionTask.java:35:import static io.prestosql.spi.StandardErrorCode.CATALOG_NOT_FOUND;
./presto-main/src/main/java/io/prestosql/execution/SetSessionTask.java:69:                    .orElseThrow(() -> semanticException(CATALOG_NOT_FOUND, statement, "Catalog %s does not exist", parts.get(0)));
./presto-main/src/main/java/io/prestosql/execution/ResetSessionTask.java:27:import static io.prestosql.spi.StandardErrorCode.CATALOG_NOT_FOUND;
./presto-main/src/main/java/io/prestosql/execution/ResetSessionTask.java:55:                    .orElseThrow(() -> semanticException(CATALOG_NOT_FOUND, statement, "Catalog %s does not exist", parts.get(0)));
./presto-main/src/main/java/io/prestosql/execution/RenameViewTask.java:31:import static io.prestosql.spi.StandardErrorCode.CATALOG_NOT_FOUND;
./presto-main/src/main/java/io/prestosql/execution/RenameViewTask.java:58:            throw semanticException(CATALOG_NOT_FOUND, statement, "Target catalog '%s' does not exist", target.getCatalogName());
./presto-main/src/main/java/io/prestosql/execution/AddColumnTask.java:73:                .orElseThrow(() -> new PrestoException(NOT_FOUND, "Catalog does not exist: " + tableName.getCatalogName()));
./presto-main/src/main/java/io/prestosql/execution/CreateSchemaTask.java:72:                .orElseThrow(() -> new PrestoException(NOT_FOUND, "Catalog does not exist: " + schema.getCatalogName()));
./presto-main/src/main/java/io/prestosql/execution/SetPathTask.java:73:                    throw new PrestoException(NOT_FOUND, "Catalog does not exist: " + catalogName);
./presto-main/src/main/java/io/prestosql/execution/CreateTableTask.java:53:import static io.prestosql.spi.StandardErrorCode.CATALOG_NOT_FOUND;
./presto-main/src/main/java/io/prestosql/execution/CreateTableTask.java:106:                .orElseThrow(() -> new PrestoException(NOT_FOUND, "Catalog does not exist: " + tableName.getCatalogName()));
./presto-main/src/main/java/io/prestosql/execution/CreateTableTask.java:153:                    throw semanticException(CATALOG_NOT_FOUND, statement, "LIKE table catalog '%s' does not exist", likeTableName.getCatalogName());
./presto-main/src/main/java/io/prestosql/execution/RenameTableTask.java:31:import static io.prestosql.spi.StandardErrorCode.CATALOG_NOT_FOUND;
./presto-main/src/main/java/io/prestosql/execution/RenameTableTask.java:58:            throw semanticException(CATALOG_NOT_FOUND, statement, "Target catalog '%s' does not exist", target.getCatalogName());
./presto-main/src/main/java/io/prestosql/Session.java:314:                    .orElseThrow(() -> new PrestoException(NOT_FOUND, "Session property catalog does not exist: " + catalogName))
./presto-main/src/main/java/io/prestosql/Session.java:332:                    .orElseThrow(() -> new PrestoException(NOT_FOUND, "Catalog does not exist: " + catalogName))
./presto-main/src/main/java/io/prestosql/sql/rewrite/ShowQueriesRewrite.java:100:import static io.prestosql.spi.StandardErrorCode.CATALOG_NOT_FOUND;
./presto-main/src/main/java/io/prestosql/sql/rewrite/ShowQueriesRewrite.java:192:                throw semanticException(CATALOG_NOT_FOUND, showTables, "Catalog '%s' does not exist", schema.getCatalogName());
./presto-main/src/main/java/io/prestosql/sql/analyzer/StatementAnalyzer.java:176:import static io.prestosql.spi.StandardErrorCode.CATALOG_NOT_FOUND;
./presto-main/src/main/java/io/prestosql/sql/analyzer/StatementAnalyzer.java:580:                    .orElseThrow(() -> new PrestoException(NOT_FOUND, "Catalog does not exist: " + targetTable.getCatalogName()));
./presto-main/src/main/java/io/prestosql/sql/analyzer/StatementAnalyzer.java:966:                    throw semanticException(CATALOG_NOT_FOUND, table, "Catalog %s does not exist", name.getCatalogName());
./presto-main/src/test/java/io/prestosql/execution/TestSetPathTask.java:81:    @Test(expectedExceptions = PrestoException.class, expectedExceptionsMessageRegExp = "Catalog does not exist: .*")
./presto-main/src/test/java/io/prestosql/sql/analyzer/TestAnalyzer.java:69:import static io.prestosql.spi.StandardErrorCode.CATALOG_NOT_FOUND;
./presto-main/src/test/java/io/prestosql/sql/analyzer/TestAnalyzer.java:606:                .hasErrorCode(CATALOG_NOT_FOUND);
./presto-spi/src/main/java/io/prestosql/spi/StandardErrorCode.java:67:    CATALOG_NOT_FOUND(44, USER_ERROR),
./presto-tests/src/test/java/io/prestosql/tests/TestDistributedEngineOnlyQueries.java:33:        assertQueryFails("USE invalid.xyz", "Catalog does not exist: invalid");
./presto-testing/src/main/java/io/prestosql/testing/AbstractTestQueries.java:2539:        assertQueryFails("SHOW TABLES FROM UNKNOWNCATALOG.UNKNOWNSCHEMA", "line 1:1: Catalog 'unknowncatalog' does not exist");
./presto-jdbc/src/test/java/io/prestosql/jdbc/TestJdbcConnection.java:196:                        .hasMessageEndingWith("Catalog does not exist: abc");
f80c5da6d4 Remove deprecated createStatement usage in test code
f5ea92c70c Prefer to use SecurityContext
b3315f21f5 Minor code cleanup
cad323e333 Change TypeRegistry to an internal detail of MetadataManager
11d3734546 Add Prepared statement sql to query lifecycle events
05837d44e0 Remove BlockEncodingManager
d0e042f362 Remove obsolete copyright header
df3f4df8d5 ANALYZE statement: Analyzer, planner and execution
classes
generated-sources
generated-test-sources
maven-status
surefire-reports
test-classes
release-327.rst
release-328.rst
release-329.rst

~~~

#### 5. bash

~~~
sed -n 1,400p presto-product-tests/src/main/java/io/prestosql/tests/hive/TestRoles.java | grep -n -i "set role\|catalog" ; grep -n -i "role" -A12 presto-product-tests/src/main/java/io/prestosql/tests/cli/TestPrestoCli.java | head -80; grep -rn "SET ROLE\|setRole" presto-hive/src/test/java presto-jdbc/src/test/java presto-tests/src presto-main/src/test | head -40; grep -rn "listRoles\|createRole\|listRoleGrants" presto-main/src/main/java/io/prestosql/metadata/MetadataManager.java -A12 | head -60
~~~

**Result 5**

~~~
exit code 0, 0.3s
52:        onPresto().executeQuery("SET ROLE admin");
53:        onHive().executeQuery("SET ROLE admin");
294:    public void testSetRole()
295-            throws IOException
296-    {
297-        launchPrestoCliWithServerArgument();
298-        presto.waitForPrompt();
299-
300-        presto.getProcessInput().println("use hive.default;");
301-        assertThat(presto.readLinesUntilPrompt()).contains("USE");
302-
303:        presto.getProcessInput().println("show current roles;");
304-        assertThat(trimLines(presto.readLinesUntilPrompt())).contains("public");
305-
306:        presto.getProcessInput().println("set role admin;");
307:        assertThat(trimLines(presto.readLinesUntilPrompt())).contains("SET ROLE");
308:        presto.getProcessInput().println("show current roles;");
309-        assertThat(trimLines(presto.readLinesUntilPrompt())).contains("public", "admin");
310-
311:        presto.getProcessInput().println("set role none;");
312:        assertThat(trimLines(presto.readLinesUntilPrompt())).contains("SET ROLE");
313:        presto.getProcessInput().println("show current roles;");
314-        assertThat(trimLines(presto.readLinesUntilPrompt())).doesNotContain("admin");
315-    }
316-
317-    private void launchPrestoCliWithServerArgument(String... arguments)
318-            throws IOException
319-    {
320-        ImmutableList.Builder<String> prestoClientOptions = ImmutableList.builder();
321-        prestoClientOptions.add("--server", serverAddress);
322-        prestoClientOptions.add("--user", jdbcUser);
323-
324-        if (keystorePath != null) {
325-            prestoClientOptions.add("--keystore-path", keystorePath);
presto-hive/src/test/java/io/prestosql/plugin/hive/TestHiveRoles.java:352:        Session unsetRole = Session.builder(getQueryRunner().getDefaultSession())
presto-hive/src/test/java/io/prestosql/plugin/hive/TestHiveRoles.java:355:        Session setRoleAll = Session.builder(getQueryRunner().getDefaultSession())
presto-hive/src/test/java/io/prestosql/plugin/hive/TestHiveRoles.java:358:        Session setRoleNone = Session.builder(getQueryRunner().getDefaultSession())
presto-hive/src/test/java/io/prestosql/plugin/hive/TestHiveRoles.java:361:        Session setRole1 = Session.builder(getQueryRunner().getDefaultSession())
presto-hive/src/test/java/io/prestosql/plugin/hive/TestHiveRoles.java:364:        Session setRole2 = Session.builder(getQueryRunner().getDefaultSession())
presto-hive/src/test/java/io/prestosql/plugin/hive/TestHiveRoles.java:367:        Session setRole3 = Session.builder(getQueryRunner().getDefaultSession())
presto-hive/src/test/java/io/prestosql/plugin/hive/TestHiveRoles.java:370:        Session setRole4 = Session.builder(getQueryRunner().getDefaultSession())
presto-hive/src/test/java/io/prestosql/plugin/hive/TestHiveRoles.java:374:        MaterializedResult actual = getQueryRunner().execute(unsetRole, "SELECT * FROM hive.information_schema.applicable_roles");
presto-hive/src/test/java/io/prestosql/plugin/hive/TestHiveRoles.java:375:        MaterializedResult expected = MaterializedResult.resultBuilder(unsetRole, createUnboundedVarcharType(), createUnboundedVarcharType(), createUnboundedVarcharType(), createUnboundedVarcharType())
presto-hive/src/test/java/io/prestosql/plugin/hive/TestHiveRoles.java:383:        actual = getQueryRunner().execute(unsetRole, "SELECT * FROM hive.information_schema.enabled_roles");
presto-hive/src/test/java/io/prestosql/plugin/hive/TestHiveRoles.java:384:        expected = MaterializedResult.resultBuilder(unsetRole, createUnboundedVarcharType())
presto-hive/src/test/java/io/prestosql/plugin/hive/TestHiveRoles.java:392:        actual = getQueryRunner().execute(setRoleAll, "SELECT * FROM hive.information_schema.enabled_roles");
presto-hive/src/test/java/io/prestosql/plugin/hive/TestHiveRoles.java:393:        expected = MaterializedResult.resultBuilder(setRoleAll, createUnboundedVarcharType())
presto-hive/src/test/java/io/prestosql/plugin/hive/TestHiveRoles.java:401:        actual = getQueryRunner().execute(setRoleNone, "SELECT * FROM hive.information_schema.enabled_roles");
presto-hive/src/test/java/io/prestosql/plugin/hive/TestHiveRoles.java:402:        expected = MaterializedResult.resultBuilder(setRoleNone, createUnboundedVarcharType())
presto-hive/src/test/java/io/prestosql/plugin/hive/TestHiveRoles.java:407:        actual = getQueryRunner().execute(setRole1, "SELECT * FROM hive.information_schema.enabled_roles");
presto-hive/src/test/java/io/prestosql/plugin/hive/TestHiveRoles.java:408:        expected = MaterializedResult.resultBuilder(setRole1, createUnboundedVarcharType())
presto-hive/src/test/java/io/prestosql/plugin/hive/TestHiveRoles.java:416:        actual = getQueryRunner().execute(setRole2, "SELECT * FROM hive.information_schema.enabled_roles");
presto-hive/src/test/java/io/prestosql/plugin/hive/TestHiveRoles.java:417:        expected = MaterializedResult.resultBuilder(setRole2, createUnboundedVarcharType())
presto-hive/src/test/java/io/prestosql/plugin/hive/TestHiveRoles.java:424:        actual = getQueryRunner().execute(setRole3, "SELECT * FROM hive.information_schema.enabled_roles");
presto-hive/src/test/java/io/prestosql/plugin/hive/TestHiveRoles.java:425:        expected = MaterializedResult.resultBuilder(setRole3, createUnboundedVarcharType())
presto-hive/src/test/java/io/prestosql/plugin/hive/TestHiveRoles.java:431:        assertQueryFails(setRole4, "SELECT * FROM hive.information_schema.enabled_roles", ".*?Cannot set role set_role_4");
presto-hive/src/test/java/io/prestosql/plugin/hive/HiveQueryRunner.java:232:        // You need to add "--user admin" to your CLI and execute "SET ROLE admin" for queries to work
presto-jdbc/src/test/java/io/prestosql/jdbc/TestPrestoDriver.java:731:                statement.executeUpdate("SET ROLE ALL");
presto-jdbc/src/test/java/io/prestosql/jdbc/TestPrestoDriver.java:735:                statement.executeUpdate("SET ROLE NONE");
presto-jdbc/src/test/java/io/prestosql/jdbc/TestPrestoDriver.java:739:                statement.executeUpdate("SET ROLE bar");
presto-jdbc/src/test/java/io/prestosql/jdbc/TestPrestoDatabaseMetaData.java:118:                statement.execute("SET ROLE admin");
presto-jdbc/src/test/java/io/prestosql/jdbc/TestJdbcConnection.java:80:            statement.execute("SET ROLE admin");
presto-jdbc/src/test/java/io/prestosql/jdbc/TestJdbcConnection.java:243:                statement.execute("SET ROLE admin");
presto-main/src/test/java/io/prestosql/execution/TestSetRoleTask.java:85:        assertSetRole("SET ROLE ALL", ImmutableMap.of(CATALOG_NAME, new SelectedRole(SelectedRole.Type.ALL, Optional.empty())));
presto-main/src/test/java/io/prestosql/execution/TestSetRoleTask.java:86:        assertSetRole("SET ROLE NONE", ImmutableMap.of(CATALOG_NAME, new SelectedRole(SelectedRole.Type.NONE, Optional.empty())));
presto-main/src/test/java/io/prestosql/execution/TestSetRoleTask.java:87:        assertSetRole("SET ROLE bar", ImmutableMap.of(CATALOG_NAME, new SelectedRole(SelectedRole.Type.ROLE, Optional.of("bar"))));
presto-main/src/test/java/io/prestosql/execution/TestSetRoleTask.java:92:        SetRole setRole = (SetRole) parser.createStatement(statement, new ParsingOptions());
presto-main/src/test/java/io/prestosql/execution/TestSetRoleTask.java:107:        new SetRoleTask().execute(setRole, transactionManager, metadata, accessControl, stateMachine, ImmutableList.of());
1095:    public void createRole(Session session, String role, Optional<PrestoPrincipal> grantor, String catalog)
1096-    {
1097-        CatalogMetadata catalogMetadata = getCatalogMetadataForWrite(session, catalog);
1098-        CatalogName catalogName = catalogMetadata.getCatalogName();
1099-        ConnectorMetadata metadata = catalogMetadata.getMetadata();
1100-
1101:        metadata.createRole(session.toConnectorSession(catalogName), role, grantor);
1102-    }
1103-
1104-    @Override
1105-    public void dropRole(Session session, String role, String catalog)
1106-    {
1107-        CatalogMetadata catalogMetadata = getCatalogMetadataForWrite(session, catalog);
1108-        CatalogName catalogName = catalogMetadata.getCatalogName();
1109-        ConnectorMetadata metadata = catalogMetadata.getMetadata();
1110-
1111-        metadata.dropRole(session.toConnectorSession(catalogName), role);
1112-    }
1113-
--
1115:    public Set<String> listRoles(Session session, String catalog)
1116-    {
1117-        Optional<CatalogMetadata> catalogMetadata = getOptionalCatalogMetadata(session, catalog);
1118-        if (!catalogMetadata.isPresent()) {
1119-            return ImmutableSet.of();
1120-        }
1121-        CatalogName catalogName = catalogMetadata.get().getCatalogName();
1122-        ConnectorSession connectorSession = session.toConnectorSession(catalogName);
1123-        ConnectorMetadata metadata = catalogMetadata.get().getMetadataFor(catalogName);
1124:        return metadata.listRoles(connectorSession).stream()
1125-                .map(role -> role.toLowerCase(ENGLISH))
1126-                .collect(toImmutableSet());
1127-    }
1128-
1129-    @Override
1130:    public Set<RoleGrant> listRoleGrants(Session session, String catalog, PrestoPrincipal principal)
1131-    {
1132-        Optional<CatalogMetadata> catalogMetadata = getOptionalCatalogMetadata(session, catalog);
1133-        if (!catalogMetadata.isPresent()) {
1134-            return ImmutableSet.of();
1135-        }
1136-        CatalogName catalogName = catalogMetadata.get().getCatalogName();
1137-        ConnectorSession connectorSession = session.toConnectorSession(catalogName);
1138-        ConnectorMetadata metadata = catalogMetadata.get().getMetadataFor(catalogName);
1139:        return metadata.listRoleGrants(connectorSession, principal);
1140-    }
1141-
1142-    @Override
1143-    public void grantRoles(Session session, Set<String> roles, Set<PrestoPrincipal> grantees, boolean withAdminOption, Optional<PrestoPrincipal> grantor, String catalog)
1144-    {
1145-        CatalogMetadata catalogMetadata = getCatalogMetadataForWrite(session, catalog);
1146-        CatalogName catalogName = catalogMetadata.getCatalogName();
1147-        ConnectorMetadata metadata = catalogMetadata.getMetadata();
1148-
1149-        metadata.grantRoles(session.toConnectorSession(catalogName), roles, grantees, withAdminOption, grantor);
1150-    }
1151-

~~~

#### 6. bash

~~~
grep -n "Role\|getCatalog()" presto-main/src/main/java/io/prestosql/sql/rewrite/ShowQueriesRewrite.java; sed -n 270,350p presto-main/src/main/java/io/prestosql/sql/rewrite/ShowQueriesRewrite.java; grep -n "SET ROLE" -B22 -A12 presto-jdbc/src/test/java/io/prestosql/jdbc/TestPrestoDriver.java | sed -n 1,60p; sed -n 70,95p presto-jdbc/src/test/java/io/prestosql/jdbc/TestJdbcConnection.java;  sed -n 185,260p presto-jdbc/src/test/java/io/prestosql/jdbc/TestJdbcConnection.java; sed -n 100,125p presto-jdbc/src/test/java/io/prestosql/jdbc/TestPrestoDatabaseMetaData.java
~~~

**Result 6**

~~~
exit code 0, 0.3s
70:import io.prestosql.sql.tree.ShowRoleGrants;
71:import io.prestosql.sql.tree.ShowRoles;
220:            String catalogName = session.getCatalog().orElse(null);
272:        protected Node visitShowRoles(ShowRoles node, Void context)
274:            if (!node.getCatalog().isPresent() && !session.getCatalog().isPresent()) {
278:            String catalog = node.getCatalog().map(c -> c.getValue().toLowerCase(ENGLISH)).orElseGet(() -> session.getCatalog().get());
281:                accessControl.checkCanShowCurrentRoles(session.toSecurityContext(), catalog);
283:                        selectList(aliasedName("role_name", "Role")),
287:                accessControl.checkCanShowRoles(session.toSecurityContext(), catalog);
289:                        selectList(aliasedName("role_name", "Role")),
295:        protected Node visitShowRoleGrants(ShowRoleGrants node, Void context)
297:            if (!node.getCatalog().isPresent() && !session.getCatalog().isPresent()) {
301:            String catalog = node.getCatalog().map(c -> c.getValue().toLowerCase(ENGLISH)).orElseGet(() -> session.getCatalog().get());
304:            accessControl.checkCanShowRoleGrants(session.toSecurityContext(), catalog);
305:            List<Expression> rows = metadata.listRoleGrants(session, catalog, principal).stream()
306:                    .map(roleGrant -> row(new StringLiteral(roleGrant.getRoleName())))
311:                    aliased(new Values(rows), "role_grants", ImmutableList.of("Role Grants")),
312:                    ordering(ascending("Role Grants")));
318:            if (!node.getCatalog().isPresent() && !session.getCatalog().isPresent()) {
322:            String catalog = node.getCatalog().map(Identifier::getValue).orElseGet(() -> session.getCatalog().get());

        @Override
        protected Node visitShowRoles(ShowRoles node, Void context)
        {
            if (!node.getCatalog().isPresent() && !session.getCatalog().isPresent()) {
                throw semanticException(MISSING_CATALOG_NAME, node, "Catalog must be specified when session catalog is not set");
            }

            String catalog = node.getCatalog().map(c -> c.getValue().toLowerCase(ENGLISH)).orElseGet(() -> session.getCatalog().get());

            if (node.isCurrent()) {
                accessControl.checkCanShowCurrentRoles(session.toSecurityContext(), catalog);
                return simpleQuery(
                        selectList(aliasedName("role_name", "Role")),
                        from(catalog, ENABLED_ROLES.getSchemaTableName()));
            }
            else {
                accessControl.checkCanShowRoles(session.toSecurityContext(), catalog);
                return simpleQuery(
                        selectList(aliasedName("role_name", "Role")),
                        from(catalog, ROLES.getSchemaTableName()));
            }
        }

        @Override
        protected Node visitShowRoleGrants(ShowRoleGrants node, Void context)
        {
            if (!node.getCatalog().isPresent() && !session.getCatalog().isPresent()) {
                throw semanticException(MISSING_CATALOG_NAME, node, "Catalog must be specified when session catalog is not set");
            }

            String catalog = node.getCatalog().map(c -> c.getValue().toLowerCase(ENGLISH)).orElseGet(() -> session.getCatalog().get());
            PrestoPrincipal principal = new PrestoPrincipal(PrincipalType.USER, session.getUser());

            accessControl.checkCanShowRoleGrants(session.toSecurityContext(), catalog);
            List<Expression> rows = metadata.listRoleGrants(session, catalog, principal).stream()
                    .map(roleGrant -> row(new StringLiteral(roleGrant.getRoleName())))
                    .collect(toList());

            return simpleQuery(
                    selectList(new AllColumns()),
                    aliased(new Values(rows), "role_grants", ImmutableList.of("Role Grants")),
                    ordering(ascending("Role Grants")));
        }

        @Override
        protected Node visitShowSchemas(ShowSchemas node, Void context)
        {
            if (!node.getCatalog().isPresent() && !session.getCatalog().isPresent()) {
                throw semanticException(MISSING_CATALOG_NAME, node, "Catalog must be specified when session catalog is not set");
            }

            String catalog = node.getCatalog().map(Identifier::getValue).orElseGet(() -> session.getCatalog().get());
            accessControl.checkCanShowSchemas(session.toSecurityContext(), catalog);

            Optional<Expression> predicate = Optional.empty();
            Optional<String> likePattern = node.getLikePattern();
            if (likePattern.isPresent()) {
                predicate = Optional.of(new LikePredicate(
                        identifier("schema_name"),
                        new StringLiteral(likePattern.get()),
                        node.getEscape().map(StringLiteral::new)));
            }

            return simpleQuery(
                    selectList(aliasedName("schema_name", "Schema")),
                    from(catalog, SCHEMATA.getSchemaTableName()),
                    predicate,
                    Optional.of(ordering(ascending("schema_name"))));
        }

        @Override
        protected Node visitShowCatalogs(ShowCatalogs node, Void context)
        {
            List<Expression> rows = listCatalogs(session, metadata, accessControl).keySet().stream()
                    .map(name -> row(new StringLiteral(name)))
                    .collect(toImmutableList());

            Optional<Expression> predicate = Optional.empty();
            if (rows.isEmpty()) {
                rows = ImmutableList.of(new StringLiteral(""));
709-                try (ResultSet ignored = statement.executeQuery("SELECT * FROM bad_table")) {
710-                    fail("expected exception");
711-                }
712-            }
713-        }
714-    }
715-
716-    @Test(expectedExceptions = SQLException.class, expectedExceptionsMessageRegExp = "Connection property 'user' is required")
717-    public void testUserIsRequired()
718-            throws Exception
719-    {
720-        try (Connection ignored = DriverManager.getConnection(format("jdbc:presto://%s", server.getAddress()))) {
721-            fail("expected exception");
722-        }
723-    }
724-
725-    @Test
726-    public void testSetRole()
727-            throws Exception
728-    {
729-        try (PrestoConnection connection = createConnection(TEST_CATALOG, "tiny").unwrap(PrestoConnection.class)) {
730-            try (Statement statement = connection.createStatement()) {
731:                statement.executeUpdate("SET ROLE ALL");
732-            }
733-            assertEquals(connection.getRoles(), ImmutableMap.of(TEST_CATALOG, new ClientSelectedRole(ClientSelectedRole.Type.ALL, Optional.empty())));
734-            try (Statement statement = connection.createStatement()) {
735:                statement.executeUpdate("SET ROLE NONE");
736-            }
737-            assertEquals(connection.getRoles(), ImmutableMap.of(TEST_CATALOG, new ClientSelectedRole(ClientSelectedRole.Type.NONE, Optional.empty())));
738-            try (Statement statement = connection.createStatement()) {
739:                statement.executeUpdate("SET ROLE bar");
740-            }
741-            assertEquals(connection.getRoles(), ImmutableMap.of(TEST_CATALOG, new ClientSelectedRole(ClientSelectedRole.Type.ROLE, Optional.of("bar"))));
742-        }
743-    }
744-
745-    @Test(timeOut = 10000)
746-    public void testQueryCancelByInterrupt()
747-            throws Exception
748-    {
749-        CountDownLatch queryStarted = new CountDownLatch(1);
750-        CountDownLatch queryFinished = new CountDownLatch(1);
751-        AtomicReference<String> queryId = new AtomicReference<>();
        server = new TestingPrestoServer(ImmutableList.of(systemTables));
        server.installPlugin(new HiveHadoop2Plugin());
        server.createCatalog("hive", "hive-hadoop2", ImmutableMap.<String, String>builder()
                .put("hive.metastore", "file")
                .put("hive.metastore.catalog.dir", server.getBaseDataDir().resolve("hive").toAbsolutePath().toString())
                .put("hive.security", "sql-standard")
                .build());

        try (Connection connection = createConnection();
                Statement statement = connection.createStatement()) {
            statement.execute("SET ROLE admin");
            statement.execute("CREATE SCHEMA default");
            statement.execute("CREATE SCHEMA fruit");
        }
    }

    @AfterClass(alwaysRun = true)
    public void tearDownServer()
    {
        closeQuietly(server);
    }

    @Test
    public void testAutocommit()
            throws SQLException
    {
            // change catalog and schema
            try (Statement statement = connection.createStatement()) {
                statement.execute("USE system.runtime");
            }

            assertThat(connection.getCatalog()).isEqualTo("system");
            assertThat(connection.getSchema()).isEqualTo("runtime");

            // invalid catalog
            try (Statement statement = connection.createStatement()) {
                assertThatThrownBy(() -> statement.execute("USE abc.xyz"))
                        .hasMessageEndingWith("Catalog does not exist: abc");
            }

            // invalid schema
            try (Statement statement = connection.createStatement()) {
                assertThatThrownBy(() -> statement.execute("USE hive.xyz"))
                        .hasMessageEndingWith("Schema does not exist: hive.xyz");
            }

            // catalog and schema are unchanged
            assertThat(connection.getCatalog()).isEqualTo("system");
            assertThat(connection.getSchema()).isEqualTo("runtime");

            // run multiple queries
            assertThat(listTables(connection)).contains("nodes");
            assertThat(listTables(connection)).contains("queries");
            assertThat(listTables(connection)).contains("tasks");
        }
    }

    @Test
    public void testSession()
            throws SQLException
    {
        try (Connection connection = createConnection()) {
            assertThat(listSession(connection))
                    .contains("join_distribution_type|AUTOMATIC|AUTOMATIC")
                    .contains("exchange_compression|false|false");

            try (Statement statement = connection.createStatement()) {
                statement.execute("SET SESSION join_distribution_type = 'BROADCAST'");
            }

            assertThat(listSession(connection))
                    .contains("join_distribution_type|BROADCAST|AUTOMATIC")
                    .contains("exchange_compression|false|false");

            try (Statement statement = connection.createStatement()) {
                statement.execute("SET SESSION exchange_compression = true");
            }

            assertThat(listSession(connection))
                    .contains("join_distribution_type|BROADCAST|AUTOMATIC")
                    .contains("exchange_compression|true|false");

            try (Statement statement = connection.createStatement()) {
                // setting Hive session properties requires the admin role
                statement.execute("SET ROLE admin");
            }

            for (String part : ImmutableList.of(",", "=", ":", "|", "/", "\\", "'", "\\'", "''", "\"", "\\\"", "[", "]")) {
                String value = format("/tmp/presto-%s-${USER}", part);
                try {
                    try (Statement statement = connection.createStatement()) {
                        statement.execute(format("SET SESSION hive.temporary_staging_directory_path = '%s'", value.replace("'", "''")));
                    }

                    assertThat(listSession(connection))
                            .contains("join_distribution_type|BROADCAST|AUTOMATIC")
                            .contains("exchange_compression|true|false")
                            .contains(format("hive.temporary_staging_directory_path|%s|/tmp/presto-${USER}", value));
                }
                catch (Exception e) {
                    fail(format("Failed to set session property value to [%s]", value), e);
                }

        server.installPlugin(new HiveHadoop2Plugin());
        server.createCatalog("hive", "hive-hadoop2", ImmutableMap.<String, String>builder()
                .put("hive.metastore", "file")
                .put("hive.metastore.catalog.dir", server.getBaseDataDir().resolve("hive").toAbsolutePath().toString())
                .put("hive.security", "sql-standard")
                .build());

        waitForNodeRefresh(server);

        try (Connection connection = createConnection();
                Statement statement = connection.createStatement()) {
            statement.executeUpdate("CREATE SCHEMA blackhole.blackhole");
        }

        try (Connection connection = createConnection()) {
            connection.setCatalog("hive");
            try (Statement statement = connection.createStatement()) {
                statement.execute("SET ROLE admin");
                statement.execute("CREATE SCHEMA default");
                statement.execute("CREATE TABLE default.test_table (a varchar)");
                statement.execute("CREATE VIEW default.test_view AS SELECT * FROM hive.default.test_table");
            }
        }
    }


~~~

#### 7. bash

~~~
sed -n 14,60p presto-tests/src/test/java/io/prestosql/tests/TestDistributedEngineOnlyQueries.java; grep -rniE "(create|drop|grant|revoke|show)[a-z ]* roles?\b" --include=*.java presto-*/src/test presto-testing presto-tests/src | grep -v "/parser/\|TestHiveRoles" | head -20; grep -n "assertj" presto-main/pom.xml; grep -rn "assertPrestoExceptionThrownBy\|class PrestoExceptionAssert" --include=*.java presto-*/src | head -4; grep -n "Role" -A22 presto-main/src/main/java/io/prestosql/security/AccessControlManager.java | sed -n 1,140p
~~~

**Result 7**

~~~
exit code 0, 0.3s
package io.prestosql.tests;

import io.prestosql.testing.QueryRunner;
import io.prestosql.tests.tpch.TpchQueryRunnerBuilder;
import org.testng.annotations.Test;

public class TestDistributedEngineOnlyQueries
        extends AbstractTestEngineOnlyQueries
{
    @Override
    protected QueryRunner createQueryRunner()
            throws Exception
    {
        return TpchQueryRunnerBuilder.builder().build();
    }

    @Test
    public void testUse()
    {
        assertQueryFails("USE invalid.xyz", "Catalog does not exist: invalid");
        assertQueryFails("USE tpch.invalid", "Schema does not exist: tpch.invalid");
    }
}
319:            <groupId>org.assertj</groupId>
320:            <artifactId>assertj-core</artifactId>
presto-iceberg/src/test/java/io/prestosql/plugin/iceberg/TestIcebergTableHandle.java:22:import static io.prestosql.testing.assertions.PrestoExceptionAssert.assertPrestoExceptionThrownBy;
presto-iceberg/src/test/java/io/prestosql/plugin/iceberg/TestIcebergTableHandle.java:52:        assertPrestoExceptionThrownBy(() -> handleFrom(inputName))
presto-main/src/main/java/io/prestosql/testing/assertions/PrestoExceptionAssert.java:26:public final class PrestoExceptionAssert
presto-main/src/main/java/io/prestosql/testing/assertions/PrestoExceptionAssert.java:30:    public static PrestoExceptionAssert assertPrestoExceptionThrownBy(ThrowingCallable throwingCallable)
593:    public void checkCanCreateRole(SecurityContext securityContext, String role, Optional<PrestoPrincipal> grantor, String catalogName)
594-    {
595-        requireNonNull(securityContext, "securityContext is null");
596-        requireNonNull(role, "role is null");
597-        requireNonNull(grantor, "grantor is null");
598-        requireNonNull(catalogName, "catalogName is null");
599-
600-        checkCanAccessCatalog(securityContext, catalogName);
601-
602:        catalogAuthorizationCheck(catalogName, securityContext, (control, context) -> control.checkCanCreateRole(context, role, grantor));
603-    }
604-
605-    @Override
606:    public void checkCanDropRole(SecurityContext securityContext, String role, String catalogName)
607-    {
608-        requireNonNull(securityContext, "securityContext is null");
609-        requireNonNull(role, "role is null");
610-        requireNonNull(catalogName, "catalogName is null");
611-
612-        checkCanAccessCatalog(securityContext, catalogName);
613-
614:        catalogAuthorizationCheck(catalogName, securityContext, (control, context) -> control.checkCanDropRole(context, role));
615-    }
616-
617-    @Override
618:    public void checkCanGrantRoles(SecurityContext securityContext, Set<String> roles, Set<PrestoPrincipal> grantees, boolean withAdminOption, Optional<PrestoPrincipal> grantor, String catalogName)
619-    {
620-        requireNonNull(securityContext, "securityContext is null");
621-        requireNonNull(roles, "roles is null");
622-        requireNonNull(grantees, "grantees is null");
623-        requireNonNull(grantor, "grantor is null");
624-        requireNonNull(catalogName, "catalogName is null");
625-
626-        checkCanAccessCatalog(securityContext, catalogName);
627-
628:        catalogAuthorizationCheck(catalogName, securityContext, (control, context) -> control.checkCanGrantRoles(context, roles, grantees, withAdminOption, grantor, catalogName));
629-    }
630-
631-    @Override
632:    public void checkCanRevokeRoles(SecurityContext securityContext, Set<String> roles, Set<PrestoPrincipal> grantees, boolean adminOptionFor, Optional<PrestoPrincipal> grantor, String catalogName)
633-    {
634-        requireNonNull(securityContext, "securityContext is null");
635-        requireNonNull(roles, "roles is null");
636-        requireNonNull(grantees, "grantees is null");
637-        requireNonNull(grantor, "grantor is null");
638-        requireNonNull(catalogName, "catalogName is null");
639-
640-        checkCanAccessCatalog(securityContext, catalogName);
641-
642:        catalogAuthorizationCheck(catalogName, securityContext, (control, context) -> control.checkCanRevokeRoles(context, roles, grantees, adminOptionFor, grantor, catalogName));
643-    }
644-
645-    @Override
646:    public void checkCanSetRole(SecurityContext securityContext, String role, String catalogName)
647-    {
648-        requireNonNull(securityContext, "securityContext is null");
649-        requireNonNull(role, "role is null");
650-        requireNonNull(catalogName, "catalog is null");
651-
652-        checkCanAccessCatalog(securityContext, catalogName);
653-
654:        catalogAuthorizationCheck(catalogName, securityContext, (control, context) -> control.checkCanSetRole(context, role, catalogName));
655-    }
656-
657-    @Override
658:    public void checkCanShowRoles(SecurityContext securityContext, String catalogName)
659-    {
660-        requireNonNull(securityContext, "securityContext is null");
661-        requireNonNull(catalogName, "catalogName is null");
662-
663-        checkCanAccessCatalog(securityContext, catalogName);
664-
665:        catalogAuthorizationCheck(catalogName, securityContext, (control, context) -> control.checkCanShowRoles(context, catalogName));
666-    }
667-
668-    @Override
669:    public void checkCanShowCurrentRoles(SecurityContext securityContext, String catalogName)
670-    {
671-        requireNonNull(securityContext, "securityContext is null");
672-        requireNonNull(catalogName, "catalogName is null");
673-
674-        checkCanAccessCatalog(securityContext, catalogName);
675-
676:        catalogAuthorizationCheck(catalogName, securityContext, (control, context) -> control.checkCanShowCurrentRoles(context, catalogName));
677-    }
678-
679-    @Override
680:    public void checkCanShowRoleGrants(SecurityContext securityContext, String catalogName)
681-    {
682-        requireNonNull(securityContext, "securityContext is null");
683-        requireNonNull(catalogName, "catalogName is null");
684-
685-        checkCanAccessCatalog(securityContext, catalogName);
686-
687:        catalogAuthorizationCheck(catalogName, securityContext, (control, context) -> control.checkCanShowRoleGrants(context, catalogName));
688-    }
689-
690-    private CatalogAccessControlEntry getConnectorAccessControl(TransactionId transactionId, String catalogName)
691-    {
692-        return transactionManager.getOptionalCatalogMetadata(transactionId, catalogName)
693-                .map(metadata -> connectorAccessControl.get(metadata.getCatalogName()))
694-                .orElse(null);
695-    }
696-
697-    @Managed
698-    @Nested
699-    public CounterStat getAuthorizationSuccess()
700-    {
701-        return authorizationSuccess;
702-    }
703-
704-    @Managed
705-    @Nested
706-    public CounterStat getAuthorizationFail()
707-    {
708-        return authorizationFail;
709-    }

~~~

#### 8. bash

~~~
sed -n 26,90p presto-main/src/main/java/io/prestosql/testing/assertions/PrestoExceptionAssert.java; sed -n 40,110p presto-main/src/main/java/io/prestosql/testing/TestingSession.java; grep -n "SessionBuilder setCatalog" -A5 presto-main/src/main/java/io/prestosql/Session.java
~~~

**Result 8**

~~~
exit code 0, 0.2s
public final class PrestoExceptionAssert
        extends AbstractThrowableAssert<PrestoExceptionAssert, PrestoException>
{
    @CheckReturnValue
    public static PrestoExceptionAssert assertPrestoExceptionThrownBy(ThrowingCallable throwingCallable)
    {
        Throwable throwable = catchThrowable(throwingCallable);
        if (throwable == null) {
            failBecauseExceptionWasNotThrown(PrestoException.class);
        }
        assertThat(throwable).isInstanceOf(PrestoException.class);
        return new PrestoExceptionAssert((PrestoException) throwable);
    }

    private PrestoExceptionAssert(PrestoException actual)
    {
        super(actual, PrestoExceptionAssert.class);
    }

    public PrestoExceptionAssert hasErrorCode(ErrorCodeSupplier errorCodeSupplier)
    {
        try {
            assertThat(actual.getErrorCode()).isEqualTo(errorCodeSupplier.toErrorCode());
        }
        catch (AssertionError e) {
            e.addSuppressed(actual);
            throw e;
        }
        return myself;
    }

    public PrestoExceptionAssert hasLocation(int lineNumber, int columnNumber)
    {
        try {
            assertThat(actual.getLocation()).isPresent();
            assertThat(actual.getLocation().get())
                    .matches(location -> location.getColumnNumber() == columnNumber && location.getLineNumber() == lineNumber);
        }
        catch (AssertionError e) {
            e.addSuppressed(actual);
            throw e;
        }
        return myself;
    }
}
{
    public static final String TESTING_CATALOG = "testing_catalog";
    private static final QueryIdGenerator queryIdGenerator = new QueryIdGenerator();

    /*
     * Pacific/Apia
     *  - has DST (e.g. January 2017)
     *  - had DST change at midnight (on Sunday, 26 September 2010, 00:00:00 clocks were turned forward 1 hour)
     *  - had offset change since 1970 (offset in January 1970: -11:00, offset in January 2017: +14:00, offset in June 2017: +13:00)
     *  - a whole day was skipped during policy change (on Friday, 30 December 2011, 00:00:00 clocks were turned forward 24 hours)
     */
    public static final TimeZoneKey DEFAULT_TIME_ZONE_KEY = TimeZoneKey.getTimeZoneKey("Pacific/Apia");

    private TestingSession() {}

    public static SessionBuilder testSessionBuilder()
    {
        return testSessionBuilder(new SessionPropertyManager());
    }

    public static SessionBuilder testSessionBuilder(SessionPropertyManager sessionPropertyManager)
    {
        return Session.builder(sessionPropertyManager)
                .setQueryId(queryIdGenerator.createNextQueryId())
                .setIdentity(Identity.ofUser("user"))
                .setSource("test")
                .setCatalog("catalog")
                .setSchema("schema")
                .setPath(new SqlPath(Optional.of("path")))
                .setTimeZoneKey(DEFAULT_TIME_ZONE_KEY)
                .setLocale(ENGLISH)
                .setRemoteUserAddress("address")
                .setUserAgent("agent");
    }

    public static Catalog createBogusTestingCatalog(String catalogName)
    {
        CatalogName catalog = new CatalogName(catalogName);
        return new Catalog(
                catalogName,
                catalog,
                createTestSessionConnector(),
                createInformationSchemaCatalogName(catalog),
                createTestSessionConnector(),
                createSystemTablesCatalogName(catalog),
                createTestSessionConnector());
    }

    private static Connector createTestSessionConnector()
    {
        return new Connector()
        {
            @Override
            public ConnectorTransactionHandle beginTransaction(IsolationLevel isolationLevel, boolean readOnly)
            {
                return new ConnectorTransactionHandle() {};
            }

            @Override
            public ConnectorMetadata getMetadata(ConnectorTransactionHandle transaction)
            {
                return new SystemTablesMetadata(new StaticSystemTablesProvider(ImmutableSet.of()));
            }
        };
    }
}
598:        public SessionBuilder setCatalog(String catalog)
599-        {
600-            this.catalog = catalog;
601-            return this;
602-        }
603-
--
702:        public SessionBuilder setCatalogSessionProperty(String catalogName, String propertyName, String propertyValue)
703-        {
704-            checkArgument(transactionId == null, "Catalog session properties cannot be set if there is an open transaction");
705-            catalogSessionProperties.computeIfAbsent(catalogName, id -> new HashMap<>()).put(propertyName, propertyValue);
706-            return this;
707-        }

~~~

#### 9. edit

~~~
{
 "path": "presto-main/src/test/java/io/prestosql/execution/TestSetRoleTask.java",
 "old": "    private void assertSetRole(String statement, Map<String, SelectedRole> expected)\n    {\n        SetRole setRole = (SetRole) parser.createStatement(statement, new ParsingOptions());\n        QueryStateMachine stateMachine = QueryStateMachine.begin(\n                statement,\n                Optional.empty(),\n                testSessionBuilder()\n                        .setCatalog(CATALOG_NAME)\n                        .build(),",
 "new": "    @Test\n    public void testSetRoleInvalidCatalog()\n    {\n        for (String statement : ImmutableList.of(\"SET ROLE admin\", \"SET ROLE ALL\", \"SET ROLE NONE\")) {\n            assertPrestoExceptionThrownBy(() -> executeSetRole(\"test\", statement))\n                    .hasErrorCode(NOT_FOUND)\n                    .hasMessage(\"Catalog does not exist: test\");\n        }\n    }\n\n    @Test\n    public void testSetRoleMissingCatalog()\n    {\n        for (String statement : ImmutableList.of(\"SET ROLE admin\", \"SET ROLE ALL\", \"SET ROLE NONE\")) {\n            assertPrestoExceptionThrownBy(() -> executeSetRole(null, statement))\n                    .hasErrorCode(MISSING_CATALOG_NAME)\n                    .hasMessage(\"line 1:1: Session catalog must be set\");\n        }\n    }\n\n    private void assertSetRole(String statement, Map<String, SelectedRole> expected)\n    {\n        QueryStateMachine stateMachine = executeSetRole(CATALOG_NAME, statement);\n        QueryInfo queryInfo = stateMachine.getQueryInfo(Optional.empty());\n        assertEquals(queryInfo.getSetRoles(), expected);\n    }\n\n    private QueryStateMachine executeSetRole(String catalog, String statement)\n    {\n        SetRole setRole = (SetRole) parser.createStatement(statement, new ParsingOptions());\n        QueryStateMachine stateMachine = QueryStateMachine.begin(\n                statement,\n                Optional.empty(),\n                testSessionBuilder()\n                        .setCatalog(catalog)\n                        .setSchema(null)\n                        .build(),"
}
~~~

**Result 9**

~~~
Edited presto-main/src/test/java/io/prestosql/execution/TestSetRoleTask.java (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 10. edit

~~~
{
 "path": "presto-main/src/test/java/io/prestosql/execution/TestSetRoleTask.java",
 "old": "        QueryInfo queryInfo = stateMachine.getQueryInfo(Optional.empty());\n        assertEquals(queryInfo.getSetRoles(), expected);\n    }\n}",
 "new": "        return stateMachine;\n    }\n}"
}
~~~

**Result 10**

~~~
Edited presto-main/src/test/java/io/prestosql/execution/TestSetRoleTask.java (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 11. edit

~~~
{
 "path": "presto-main/src/test/java/io/prestosql/execution/TestSetRoleTask.java",
 "old": "import static io.prestosql.testing.TestingSession.createBogusTestingCatalog;\nimport static io.prestosql.testing.TestingSession.testSessionBuilder;\n",
 "new": "import static io.prestosql.spi.StandardErrorCode.MISSING_CATALOG_NAME;\nimport static io.prestosql.spi.StandardErrorCode.NOT_FOUND;\nimport static io.prestosql.testing.TestingSession.createBogusTestingCatalog;\nimport static io.prestosql.testing.TestingSession.testSessionBuilder;\nimport static io.prestosql.testing.assertions.PrestoExceptionAssert.assertPrestoExceptionThrownBy;\n"
}
~~~

**Result 11**

~~~
Edited presto-main/src/test/java/io/prestosql/execution/TestSetRoleTask.java (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 12. edit

~~~
{
 "path": "presto-tests/src/test/java/io/prestosql/tests/TestDistributedEngineOnlyQueries.java",
 "old": "        assertQueryFails(\"USE tpch.invalid\", \"Schema does not exist: tpch.invalid\");\n    }\n",
 "new": "        assertQueryFails(\"USE tpch.invalid\", \"Schema does not exist: tpch.invalid\");\n    }\n\n    @Test\n    public void testRoles()\n    {\n        Session invalid = Session.builder(getSession()).setCatalog(\"invalid\").build();\n        assertQueryFails(invalid, \"CREATE ROLE test\", \"Catalog does not exist: invalid\");\n        assertQueryFails(invalid, \"DROP ROLE test\", \"Catalog does not exist: invalid\");\n        assertQueryFails(invalid, \"GRANT test TO USER foo\", \"Catalog does not exist: invalid\");\n        assertQueryFails(invalid, \"REVOKE test FROM USER foo\", \"Catalog does not exist: invalid\");\n        assertQueryFails(invalid, \"SET ROLE test\", \"Catalog does not exist: invalid\");\n    }\n"
}
~~~

**Result 12**

~~~
Edited presto-tests/src/test/java/io/prestosql/tests/TestDistributedEngineOnlyQueries.java (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 13. edit

~~~
{
 "path": "presto-tests/src/test/java/io/prestosql/tests/TestDistributedEngineOnlyQueries.java",
 "old": "import io.prestosql.testing.QueryRunner;",
 "new": "import io.prestosql.Session;\nimport io.prestosql.testing.QueryRunner;"
}
~~~

**Result 13**

~~~
Edited presto-tests/src/test/java/io/prestosql/tests/TestDistributedEngineOnlyQueries.java (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 14. bash

~~~
{
 "command": "mvn -o -q -pl presto-main test -Dtest=TestSetRoleTask -DfailIfNoTests=false -Dair.check.skip-all=true 2>&1 | tail -60",
 "timeout_s": 1500
}
~~~

#### 15. bash

~~~
ls -d ~/.m2/repository/io/prestosql/* | head -80; ls ~/.m2/repository/io/prestosql/presto-main 2>/dev/null; ls presto-tests/target
~~~

**Result 14**

~~~
exit code 0, 10.0s
[ERROR] Failed to execute goal on project presto-main: Could not resolve dependencies for project io.prestosql:presto-main:jar:330-SNAPSHOT
[ERROR] dependency: io.prestosql:presto-geospatial-toolkit:jar:330-SNAPSHOT (compile)
[ERROR] 	Cannot access sonatype-nexus-snapshots (https://oss.sonatype.org/content/repositories/snapshots) in offline mode and the artifact io.prestosql:presto-geospatial-toolkit:jar:330-SNAPSHOT has not been downloaded from it before.
[ERROR] dependency: io.prestosql:presto-spi:jar:330-SNAPSHOT (compile)
[ERROR] 	Cannot access sonatype-nexus-snapshots (https://oss.sonatype.org/content/repositories/snapshots) in offline mode and the artifact io.prestosql:presto-spi:jar:330-SNAPSHOT has not been downloaded from it before.
[ERROR] dependency: io.prestosql:presto-array:jar:330-SNAPSHOT (compile)
[ERROR] 	Cannot access sonatype-nexus-snapshots (https://oss.sonatype.org/content/repositories/snapshots) in offline mode and the artifact io.prestosql:presto-array:jar:330-SNAPSHOT has not been downloaded from it before.
[ERROR] dependency: io.prestosql:presto-client:jar:330-SNAPSHOT (compile)
[ERROR] 	Cannot access sonatype-nexus-snapshots (https://oss.sonatype.org/content/repositories/snapshots) in offline mode and the artifact io.prestosql:presto-client:jar:330-SNAPSHOT has not been downloaded from it before.
[ERROR] dependency: io.prestosql:presto-parser:jar:330-SNAPSHOT (compile)
[ERROR] 	Cannot access sonatype-nexus-snapshots (https://oss.sonatype.org/content/repositories/snapshots) in offline mode and the artifact io.prestosql:presto-parser:jar:330-SNAPSHOT has not been downloaded from it before.
[ERROR] dependency: io.prestosql:presto-matching:jar:330-SNAPSHOT (compile)
[ERROR] 	Cannot access sonatype-nexus-snapshots (https://oss.sonatype.org/content/repositories/snapshots) in offline mode and the artifact io.prestosql:presto-matching:jar:330-SNAPSHOT has not been downloaded from it before.
[ERROR] dependency: io.prestosql:presto-memory-context:jar:330-SNAPSHOT (compile)
[ERROR] 	Cannot access sonatype-nexus-snapshots (https://oss.sonatype.org/content/repositories/snapshots) in offline mode and the artifact io.prestosql:presto-memory-context:jar:330-SNAPSHOT has not been downloaded from it before.
[ERROR] dependency: io.prestosql:presto-tpch:jar:330-SNAPSHOT (test)
[ERROR] 	Cannot access sonatype-nexus-snapshots (https://oss.sonatype.org/content/repositories/snapshots) in offline mode and the artifact io.prestosql:presto-tpch:jar:330-SNAPSHOT has not been downloaded from it before.
[ERROR] dependency: io.prestosql:presto-parser:jar:tests:330-SNAPSHOT (test)
[ERROR] 	Cannot access sonatype-nexus-snapshots (https://oss.sonatype.org/content/repositories/snapshots) in offline mode and the artifact io.prestosql:presto-parser:jar:tests:330-SNAPSHOT has not been downloaded from it before.
[ERROR] dependency: io.prestosql:presto-spi:jar:tests:330-SNAPSHOT (test)
[ERROR] 	Cannot access sonatype-nexus-snapshots (https://oss.sonatype.org/content/repositories/snapshots) in offline mode and the artifact io.prestosql:presto-spi:jar:tests:330-SNAPSHOT has not been downloaded from it before.
[ERROR] dependency: io.prestosql:presto-plugin-toolkit:jar:330-SNAPSHOT (compile)
[ERROR] 	Cannot access sonatype-nexus-snapshots (https://oss.sonatype.org/content/repositories/snapshots) in offline mode and the artifact io.prestosql:presto-plugin-toolkit:jar:330-SNAPSHOT has not been downloaded from it before.
[ERROR]
[ERROR] -> [Help 1]
[ERROR]
[ERROR] To see the full stack trace of the errors, re-run Maven with the -e switch.
[ERROR] Re-run Maven using the -X switch to enable full debug logging.
[ERROR]
[ERROR] For more information about the errors and possible solutions, please read the following articles:
[ERROR] [Help 1] http://cwiki.apache.org/confluence/display/MAVEN/DependencyResolutionException

~~~

**Result 15**

~~~
exit code 2, 0.2s
/root/.m2/repository/io/prestosql/presto-maven-plugin
/root/.m2/repository/io/prestosql/tpch
ls: cannot access 'presto-tests/target': No such file or directory

~~~

#### 16. bash

~~~
{
 "command": "mvn -o -q -pl presto-main -am test -Dtest=TestSetRoleTask -DfailIfNoTests=false -Dair.check.skip-all=true 2>&1 | grep -v \"^\\s*at \" | tail -60",
 "timeout_s": 2400
}
~~~

**Result 16**

~~~
exit code 0, 59.2s
[ERROR] Tests run: 3, Failures: 1, Errors: 0, Skipped: 0, Time elapsed: 3.579 s <<< FAILURE! - in io.prestosql.execution.TestSetRoleTask
[ERROR] testSetRoleInvalidCatalog(io.prestosql.execution.TestSetRoleTask)  Time elapsed: 0.401 s  <<< FAILURE!
java.lang.AssertionError: PrestoException should have been thrown

[ERROR] Failures:
[ERROR]   TestSetRoleTask.testSetRoleInvalidCatalog:97 PrestoException should have been thrown
[ERROR] Tests run: 3, Failures: 1, Errors: 0, Skipped: 0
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

~~~

**Assistant**

~~~
The new case fails for the issue's reason: `SET ROLE` accepts a catalog that doesn't exist. All five role statements resolve their catalog through one helper, so I'll put the check there.
~~~

#### 17. edit

~~~
{
 "path": "presto-main/src/main/java/io/prestosql/metadata/MetadataUtil.java",
 "old": "    public static String createCatalogName(Session session, Node node)\n    {\n        Optional<String> sessionCatalog = session.getCatalog();\n\n        if (!sessionCatalog.isPresent()) {\n            throw semanticException(MISSING_CATALOG_NAME, node, \"Session catalog must be set\");\n        }\n\n        return sessionCatalog.get();\n    }",
 "new": "    public static String getSessionCatalog(Metadata metadata, Session session, Node node)\n    {\n        String catalog = session.getCatalog().orElseThrow(() ->\n                semanticException(MISSING_CATALOG_NAME, node, \"Session catalog must be set\"));\n\n        if (!metadata.getCatalogHandle(session, catalog).isPresent()) {\n            throw new PrestoException(NOT_FOUND, \"Catalog does not exist: \" + catalog);\n        }\n\n        return catalog;\n    }"
}
~~~

**Result 17**

~~~
Edited presto-main/src/main/java/io/prestosql/metadata/MetadataUtil.java (1 replacement(s)).
~~~

#### 18. edit

~~~
{
 "path": "presto-main/src/main/java/io/prestosql/metadata/MetadataUtil.java",
 "old": "import static io.prestosql.spi.StandardErrorCode.SYNTAX_ERROR;",
 "new": "import static io.prestosql.spi.StandardErrorCode.NOT_FOUND;\nimport static io.prestosql.spi.StandardErrorCode.SYNTAX_ERROR;"
}
~~~

**Result 18**

~~~
Edited presto-main/src/main/java/io/prestosql/metadata/MetadataUtil.java (1 replacement(s)).
~~~

#### 19. bash

~~~
cd presto-main/src/main/java/io/prestosql/execution; grep -n "import static" {Set,Create,Drop,Grant,Revoke}Role*Task.java
~~~

**Result 19**

~~~
exit code 0, 0.2s
SetRoleTask.java:28:import static com.google.common.util.concurrent.Futures.immediateFuture;
SetRoleTask.java:29:import static io.prestosql.metadata.MetadataUtil.createCatalogName;
SetRoleTask.java:30:import static java.util.Locale.ENGLISH;
CreateRoleTask.java:29:import static com.google.common.util.concurrent.Futures.immediateFuture;
CreateRoleTask.java:30:import static io.prestosql.metadata.MetadataUtil.createCatalogName;
CreateRoleTask.java:31:import static io.prestosql.metadata.MetadataUtil.createPrincipal;
CreateRoleTask.java:32:import static io.prestosql.spi.StandardErrorCode.ROLE_ALREADY_EXISTS;
CreateRoleTask.java:33:import static io.prestosql.spi.StandardErrorCode.ROLE_NOT_FOUND;
CreateRoleTask.java:34:import static io.prestosql.spi.security.PrincipalType.ROLE;
CreateRoleTask.java:35:import static io.prestosql.sql.analyzer.SemanticExceptions.semanticException;
CreateRoleTask.java:36:import static java.util.Locale.ENGLISH;
DropRoleTask.java:27:import static com.google.common.util.concurrent.Futures.immediateFuture;
DropRoleTask.java:28:import static io.prestosql.metadata.MetadataUtil.createCatalogName;
DropRoleTask.java:29:import static io.prestosql.spi.StandardErrorCode.ROLE_NOT_FOUND;
DropRoleTask.java:30:import static io.prestosql.sql.analyzer.SemanticExceptions.semanticException;
DropRoleTask.java:31:import static java.util.Locale.ENGLISH;
GrantRolesTask.java:32:import static com.google.common.collect.ImmutableSet.toImmutableSet;
GrantRolesTask.java:33:import static com.google.common.util.concurrent.Futures.immediateFuture;
GrantRolesTask.java:34:import static io.prestosql.metadata.MetadataUtil.createCatalogName;
GrantRolesTask.java:35:import static io.prestosql.metadata.MetadataUtil.createPrincipal;
GrantRolesTask.java:36:import static io.prestosql.spi.StandardErrorCode.ROLE_NOT_FOUND;
GrantRolesTask.java:37:import static io.prestosql.spi.security.PrincipalType.ROLE;
GrantRolesTask.java:38:import static io.prestosql.sql.analyzer.SemanticExceptions.semanticException;
RevokeRolesTask.java:32:import static com.google.common.collect.ImmutableSet.toImmutableSet;
RevokeRolesTask.java:33:import static com.google.common.util.concurrent.Futures.immediateFuture;
RevokeRolesTask.java:34:import static io.prestosql.metadata.MetadataUtil.createCatalogName;
RevokeRolesTask.java:35:import static io.prestosql.metadata.MetadataUtil.createPrincipal;
RevokeRolesTask.java:36:import static io.prestosql.spi.StandardErrorCode.ROLE_NOT_FOUND;
RevokeRolesTask.java:37:import static io.prestosql.spi.security.PrincipalType.ROLE;
RevokeRolesTask.java:38:import static io.prestosql.sql.analyzer.SemanticExceptions.semanticException;

~~~

#### 20. edit

~~~
{
 "path": "presto-main/src/main/java/io/prestosql/execution/SetRoleTask.java",
 "old": "createCatalogName(session, statement)",
 "new": "getSessionCatalog(metadata, session, statement)"
}
~~~

**Result 20**

~~~
Edited presto-main/src/main/java/io/prestosql/execution/SetRoleTask.java (1 replacement(s)).
~~~

#### 21. edit

~~~
{
 "path": "presto-main/src/main/java/io/prestosql/execution/CreateRoleTask.java",
 "old": "createCatalogName(session, statement)",
 "new": "getSessionCatalog(metadata, session, statement)"
}
~~~

**Result 21**

~~~
Edited presto-main/src/main/java/io/prestosql/execution/CreateRoleTask.java (1 replacement(s)).
~~~

#### 22. edit

~~~
{
 "path": "presto-main/src/main/java/io/prestosql/execution/DropRoleTask.java",
 "old": "createCatalogName(session, statement)",
 "new": "getSessionCatalog(metadata, session, statement)"
}
~~~

**Result 22**

~~~
Edited presto-main/src/main/java/io/prestosql/execution/DropRoleTask.java (1 replacement(s)).
~~~

#### 23. edit

~~~
{
 "path": "presto-main/src/main/java/io/prestosql/execution/GrantRolesTask.java",
 "old": "createCatalogName(session, statement)",
 "new": "getSessionCatalog(metadata, session, statement)"
}
~~~

**Result 23**

~~~
Edited presto-main/src/main/java/io/prestosql/execution/GrantRolesTask.java (1 replacement(s)).
~~~

#### 24. edit

~~~
{
 "path": "presto-main/src/main/java/io/prestosql/execution/RevokeRolesTask.java",
 "old": "createCatalogName(session, statement)",
 "new": "getSessionCatalog(metadata, session, statement)"
}
~~~

**Result 24**

~~~
Edited presto-main/src/main/java/io/prestosql/execution/RevokeRolesTask.java (1 replacement(s)).
~~~

#### 25. edit

~~~
{
 "path": "presto-main/src/main/java/io/prestosql/execution/SetRoleTask.java",
 "old": "MetadataUtil.createCatalogName;",
 "new": "MetadataUtil.getSessionCatalog;"
}
~~~

**Result 25**

~~~
Edited presto-main/src/main/java/io/prestosql/execution/SetRoleTask.java (1 replacement(s)).
~~~

#### 26. edit

~~~
{
 "path": "presto-main/src/main/java/io/prestosql/execution/DropRoleTask.java",
 "old": "MetadataUtil.createCatalogName;",
 "new": "MetadataUtil.getSessionCatalog;"
}
~~~

**Result 26**

~~~
Edited presto-main/src/main/java/io/prestosql/execution/DropRoleTask.java (1 replacement(s)).
~~~

#### 27. edit

~~~
{
 "path": "presto-main/src/main/java/io/prestosql/execution/CreateRoleTask.java",
 "old": "import static io.prestosql.metadata.MetadataUtil.createCatalogName;\nimport static io.prestosql.metadata.MetadataUtil.createPrincipal;",
 "new": "import static io.prestosql.metadata.MetadataUtil.createPrincipal;\nimport static io.prestosql.metadata.MetadataUtil.getSessionCatalog;"
}
~~~

**Result 27**

~~~
Edited presto-main/src/main/java/io/prestosql/execution/CreateRoleTask.java (1 replacement(s)).
~~~

#### 28. edit

~~~
{
 "path": "presto-main/src/main/java/io/prestosql/execution/GrantRolesTask.java",
 "old": "import static io.prestosql.metadata.MetadataUtil.createCatalogName;\nimport static io.prestosql.metadata.MetadataUtil.createPrincipal;",
 "new": "import static io.prestosql.metadata.MetadataUtil.createPrincipal;\nimport static io.prestosql.metadata.MetadataUtil.getSessionCatalog;"
}
~~~

**Result 28**

~~~
Edited presto-main/src/main/java/io/prestosql/execution/GrantRolesTask.java (1 replacement(s)).
~~~

#### 29. edit

~~~
{
 "path": "presto-main/src/main/java/io/prestosql/execution/RevokeRolesTask.java",
 "old": "import static io.prestosql.metadata.MetadataUtil.createCatalogName;\nimport static io.prestosql.metadata.MetadataUtil.createPrincipal;",
 "new": "import static io.prestosql.metadata.MetadataUtil.createPrincipal;\nimport static io.prestosql.metadata.MetadataUtil.getSessionCatalog;"
}
~~~

**Result 29**

~~~
Edited presto-main/src/main/java/io/prestosql/execution/RevokeRolesTask.java (1 replacement(s)).
~~~

#### 30. bash

~~~
{
 "command": "grep -rn \"createCatalogName\" --include=*.java . ; mvn -o -q -pl presto-main -am test -Dtest='Test*Task,TestInformationSchemaMetadata' -DfailIfNoTests=false -Dair.check.skip-all=true 2>&1 | grep -v \"^\\s*at \" | tail -30; grep -h \"tests=\" presto-main/target/surefire-reports/TEST-*.xml | cut -c1-250 | tail -3\necho ==== ; mvn -o -q -pl presto-tests,presto-jdbc -am test -Dtest='TestDistributedEngineOnlyQueries#testRoles+testUse,TestJdbcConnection,TestPrestoDriver#testSetRole' -DfailIfNoTests=false -Dair.check.skip-all=true 2>&1 | grep -v \"^\\s*at \" | tail -40; ls presto-tests/target/surefire-reports presto-jdbc/target/surefire-reports; git status --short",
 "timeout_s": 3000
}
~~~

**Result 30**

~~~
exit code 0, 163.3s

2026-12-22T19:50:33.861-0600 INFO Loading configuration
2026-12-22T19:50:35.540-0600 INFO Loading configuration
2026-12-22T19:50:36.643-0600 INFO Creating InMemoryTestContainer configured at the base URI http://fake.invalid/
2026-12-22T19:50:36.643-0600 INFO Creating InMemoryTestContainer configured at the base URI http://fake.invalid/
2026-12-22T19:50:37.372-0600 WARNING A provider io.prestosql.server.remotetask.TestHttpRemoteTask$TestingTaskResource registered in SERVER runtime does not implement any provider interfaces applicable in the SERVER runtime. Due to constraint configuration problems the provider io.prestosql.server.remotetask.TestHttpRemoteTask$TestingTaskResource will be ignored.
2026-12-22T19:50:37.372-0600 WARNING A provider io.prestosql.server.remotetask.TestHttpRemoteTask$TestingTaskResource registered in SERVER runtime does not implement any provider interfaces applicable in the SERVER runtime. Due to constraint configuration problems the provider io.prestosql.server.remotetask.TestHttpRemoteTask$TestingTaskResource will be ignored.
2026-12-22T19:50:40.977-0600 SEVERE Task failed
java.lang.IllegalStateException: client is closed

2026-12-22T19:50:41.439-0600 INFO Loading configuration
2026-12-22T19:50:42.316-0600 INFO Creating InMemoryTestContainer configured at the base URI http://fake.invalid/
2026-12-22T19:50:42.461-0600 WARNING A provider io.prestosql.server.remotetask.TestHttpRemoteTask$TestingTaskResource registered in SERVER runtime does not implement any provider interfaces applicable in the SERVER runtime. Due to constraint configuration problems the provider io.prestosql.server.remotetask.TestHttpRemoteTask$TestingTaskResource will be ignored.
2026-12-22T19:50:44.248-0600 INFO Loading configuration
2026-12-22T19:50:44.642-0600 INFO Creating InMemoryTestContainer configured at the base URI http://fake.invalid/
2026-12-22T19:50:44.707-0600 WARNING A provider io.prestosql.server.remotetask.TestHttpRemoteTask$TestingTaskResource registered in SERVER runtime does not implement any provider interfaces applicable in the SERVER runtime. Due to constraint configuration problems the provider io.prestosql.server.remotetask.TestHttpRemoteTask$TestingTaskResource will be ignored.
2026-12-22T19:50:48.632-0600 INFO Removing expired transaction: 18863b41-5bd1-4884-a467-91721c67f772
<testsuite xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:noNamespaceSchemaLocation="https://maven.apache.org/surefire/maven-surefire-plugin/xsd/surefire-test-report.xsd" name="TestSuite" time="22.882" tests="49" errors="0" skipped="0" fai
<testsuite xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:noNamespaceSchemaLocation="https://maven.apache.org/surefire/maven-surefire-plugin/xsd/surefire-test-report.xsd" name="io.prestosql.execution.TestSetRoleTask" time="3.579" tests="3"
<testsuite xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:noNamespaceSchemaLocation="https://maven.apache.org/surefire/maven-surefire-plugin/xsd/surefire-test-report.xsd" name="io.prestosql.tests.TestVerifyPrestoMainTestSetup" time="0.851"
====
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
ls: cannot access 'presto-tests/target/surefire-reports': No such file or directory
ls: cannot access 'presto-jdbc/target/surefire-reports': No such file or directory
 M presto-main/src/main/java/io/prestosql/execution/CreateRoleTask.java
 M presto-main/src/main/java/io/prestosql/execution/DropRoleTask.java
 M presto-main/src/main/java/io/prestosql/execution/GrantRolesTask.java
 M presto-main/src/main/java/io/prestosql/execution/RevokeRolesTask.java
 M presto-main/src/main/java/io/prestosql/execution/SetRoleTask.java
 M presto-main/src/main/java/io/prestosql/metadata/MetadataUtil.java
 M presto-main/src/test/java/io/prestosql/execution/TestSetRoleTask.java
 M presto-tests/src/test/java/io/prestosql/tests/TestDistributedEngineOnlyQueries.java

~~~

**Assistant**

~~~
`presto-tests` and `presto-jdbc` can't be built offline because `jdbi3-core` is missing, so I'll cover the other four role statements at task level in `presto-main`.
~~~

#### 31. create

~~~
{
 "path": "presto-main/src/test/java/io/prestosql/execution/TestRoleTasksInvalidCatalog.java",
 "content": "/*\n * Licensed under the Apache License, Version 2.0 (the \"License\");\n * you may not use this file except in compliance with the License.\n * You may obtain a copy of the License at\n *\n *     http://www.apache.org/licenses/LICENSE-2.0\n *\n * Unless required by applicable law or agreed to in writing, software\n * distributed under the License is distributed on an \"AS IS\" BASIS,\n * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.\n * See the License for the specific language governing permissions and\n * limitations under the License.\n */\npackage io.prestosql.execution;\n\nimport com.google.common.collect.ImmutableList;\nimport io.prestosql.execution.warnings.WarningCollector;\nimport io.prestosql.metadata.CatalogManager;\nimport io.prestosql.metadata.Metadata;\nimport io.prestosql.security.AccessControl;\nimport io.prestosql.security.AllowAllAccessControl;\nimport io.prestosql.spi.resourcegroups.ResourceGroupId;\nimport io.prestosql.sql.analyzer.FeaturesConfig;\nimport io.prestosql.sql.parser.ParsingOptions;\nimport io.prestosql.sql.parser.SqlParser;\nimport io.prestosql.sql.tree.Statement;\nimport io.prestosql.transaction.TransactionManager;\nimport org.testng.annotations.AfterClass;\nimport org.testng.annotations.Test;\n\nimport java.net.URI;\nimport java.util.Optional;\nimport java.util.concurrent.ExecutorService;\n\nimport static io.airlift.concurrent.Threads.daemonThreadsNamed;\nimport static io.prestosql.metadata.MetadataManager.createTestMetadataManager;\nimport static io.prestosql.spi.StandardErrorCode.NOT_FOUND;\nimport static io.prestosql.testing.TestingSession.testSessionBuilder;\nimport static io.prestosql.testing.assertions.PrestoExceptionAssert.assertPrestoExceptionThrownBy;\nimport static io.prestosql.transaction.InMemoryTransactionManager.createTestTransactionManager;\nimport static java.util.concurrent.Executors.newCachedThreadPool;\n\npublic class TestRoleTasksInvalidCatalog\n{\n    private final TransactionManager transactionManager = createTestTransactionManager(new CatalogManager());\n    private final AccessControl accessControl = new AllowAllAccessControl();\n    private final Metadata metadata = createTestMetadataManager(transactionManager, new FeaturesConfig());\n    private final ExecutorService executor = newCachedThreadPool(daemonThreadsNamed(\"test-role-tasks-executor-%s\"));\n\n    @AfterClass(alwaysRun = true)\n    public void tearDown()\n    {\n        executor.shutdownNow();\n    }\n\n    @Test\n    public void testInvalidCatalog()\n    {\n        assertInvalidCatalog(new CreateRoleTask(), \"CREATE ROLE foo\");\n        assertInvalidCatalog(new DropRoleTask(), \"DROP ROLE foo\");\n        assertInvalidCatalog(new GrantRolesTask(), \"GRANT foo TO USER bar\");\n        assertInvalidCatalog(new RevokeRolesTask(), \"REVOKE foo FROM USER bar\");\n        assertInvalidCatalog(new SetRoleTask(), \"SET ROLE foo\");\n    }\n\n    @SuppressWarnings(\"unchecked\")\n    private <T extends Statement> void assertInvalidCatalog(DataDefinitionTask<T> task, String sql)\n    {\n        T statement = (T) new SqlParser().createStatement(sql, new ParsingOptions());\n        QueryStateMachine stateMachine = QueryStateMachine.begin(\n                sql,\n                Optional.empty(),\n                testSessionBuilder().setCatalog(\"invalid\").build(),\n                URI.create(\"fake://uri\"),\n                new ResourceGroupId(\"test\"),\n                false,\n                transactionManager,\n                accessControl,\n                executor,\n                metadata,\n                WarningCollector.NOOP);\n        assertPrestoExceptionThrownBy(() -> task.execute(statement, transactionManager, metadata, accessControl, stateMachine, ImmutableList.of()))\n                .hasErrorCode(NOT_FOUND)\n                .hasMessage(\"Catalog does not exist: invalid\");\n    }\n}\n"
}
~~~

**Result 31**

~~~
Created presto-main/src/test/java/io/prestosql/execution/TestRoleTasksInvalidCatalog.java. (A test file: usable by your checks, left out of the patch.)
~~~

#### 32. bash

~~~
{
 "command": "mvn -o -pl presto-main -am test -Dtest='TestSetRoleTask,TestRoleTasksInvalidCatalog' -DfailIfNoTests=false -Dair.check.skip-all=true 2>&1 | grep -E \"Tests run|FAIL|ERROR|BUILD\" | tail -20; mvn -o -q -pl presto-main checkstyle:check 2>&1 | tail -5; git diff presto-main/src/main",
 "timeout_s": 2400
}
~~~

**Result 32**

~~~
exit code 0, 140.5s
[INFO] Tests run: 4, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 6.683 s - in TestSuite
[INFO] Tests run: 4, Failures: 0, Errors: 0, Skipped: 0
[INFO] BUILD SUCCESS
[ERROR] To see the full stack trace of the errors, re-run Maven with the -e switch.
[ERROR] Re-run Maven using the -X switch to enable full debug logging.
[ERROR]
[ERROR] For more information about the errors and possible solutions, please read the following articles:
[ERROR] [Help 1] http://cwiki.apache.org/confluence/display/MAVEN/MojoFailureException
diff --git a/presto-main/src/main/java/io/prestosql/execution/CreateRoleTask.java b/presto-main/src/main/java/io/prestosql/execution/CreateRoleTask.java
index f37eca3d23..40e0292dc2 100644
--- a/presto-main/src/main/java/io/prestosql/execution/CreateRoleTask.java
+++ b/presto-main/src/main/java/io/prestosql/execution/CreateRoleTask.java
@@ -27,8 +27,8 @@ import java.util.Optional;
 import java.util.Set;

 import static com.google.common.util.concurrent.Futures.immediateFuture;
-import static io.prestosql.metadata.MetadataUtil.createCatalogName;
 import static io.prestosql.metadata.MetadataUtil.createPrincipal;
+import static io.prestosql.metadata.MetadataUtil.getSessionCatalog;
 import static io.prestosql.spi.StandardErrorCode.ROLE_ALREADY_EXISTS;
 import static io.prestosql.spi.StandardErrorCode.ROLE_NOT_FOUND;
 import static io.prestosql.spi.security.PrincipalType.ROLE;
@@ -48,7 +48,7 @@ public class CreateRoleTask
     public ListenableFuture<?> execute(CreateRole statement, TransactionManager transactionManager, Metadata metadata, AccessControl accessControl, QueryStateMachine stateMachine, List<Expression> parameters)
     {
         Session session = stateMachine.getSession();
-        String catalog = createCatalogName(session, statement);
+        String catalog = getSessionCatalog(metadata, session, statement);
         String role = statement.getName().getValue().toLowerCase(ENGLISH);
         Optional<PrestoPrincipal> grantor = statement.getGrantor().map(specification -> createPrincipal(session, specification));
         accessControl.checkCanCreateRole(session.toSecurityContext(), role, grantor, catalog);
diff --git a/presto-main/src/main/java/io/prestosql/execution/DropRoleTask.java b/presto-main/src/main/java/io/prestosql/execution/DropRoleTask.java
index e234d3cc92..1125886c3b 100644
--- a/presto-main/src/main/java/io/prestosql/execution/DropRoleTask.java
+++ b/presto-main/src/main/java/io/prestosql/execution/DropRoleTask.java
@@ -25,7 +25,7 @@ import java.util.List;
 import java.util.Set;

 import static com.google.common.util.concurrent.Futures.immediateFuture;
-import static io.prestosql.metadata.MetadataUtil.createCatalogName;
+import static io.prestosql.metadata.MetadataUtil.getSessionCatalog;
 import static io.prestosql.spi.StandardErrorCode.ROLE_NOT_FOUND;
 import static io.prestosql.sql.analyzer.SemanticExceptions.semanticException;
 import static java.util.Locale.ENGLISH;
@@ -43,7 +43,7 @@ public class DropRoleTask
     public ListenableFuture<?> execute(DropRole statement, TransactionManager transactionManager, Metadata metadata, AccessControl accessControl, QueryStateMachine stateMachine, List<Expression> parameters)
     {
         Session session = stateMachine.getSession();
-        String catalog = createCatalogName(session, statement);
+        String catalog = getSessionCatalog(metadata, session, statement);
         String role = statement.getName().getValue().toLowerCase(ENGLISH);
         accessControl.checkCanDropRole(session.toSecurityContext(), role, catalog);
         Set<String> existingRoles = metadata.listRoles(session, catalog);
diff --git a/presto-main/src/main/java/io/prestosql/execution/GrantRolesTask.java b/presto-main/src/main/java/io/prestosql/execution/GrantRolesTask.java
index 128ee7ea99..eb097dc031 100644
--- a/presto-main/src/main/java/io/prestosql/execution/GrantRolesTask.java
+++ b/presto-main/src/main/java/io/prestosql/execution/GrantRolesTask.java
@@ -31,8 +31,8 @@ import java.util.Set;

 import static com.google.common.collect.ImmutableSet.toImmutableSet;
 import static com.google.common.util.concurrent.Futures.immediateFuture;
-import static io.prestosql.metadata.MetadataUtil.createCatalogName;
 import static io.prestosql.metadata.MetadataUtil.createPrincipal;
+import static io.prestosql.metadata.MetadataUtil.getSessionCatalog;
 import static io.prestosql.spi.StandardErrorCode.ROLE_NOT_FOUND;
 import static io.prestosql.spi.security.PrincipalType.ROLE;
 import static io.prestosql.sql.analyzer.SemanticExceptions.semanticException;
@@ -57,7 +57,7 @@ public class GrantRolesTask
                 .collect(toImmutableSet());
         boolean withAdminOption = statement.isWithAdminOption();
         Optional<PrestoPrincipal> grantor = statement.getGrantor().map(specification -> createPrincipal(session, specification));
-        String catalog = createCatalogName(session, statement);
+        String catalog = getSessionCatalog(metadata, session, statement);

         Set<String> availableRoles = metadata.listRoles(session, catalog);
         Set<String> specifiedRoles = new LinkedHashSet<>();
diff --git a/presto-main/src/main/java/io/prestosql/execution/RevokeRolesTask.java b/presto-main/src/main/java/io/prestosql/execution/RevokeRolesTask.java
index 8ac92a699b..a3d7e1964b 100644
--- a/presto-main/src/main/java/io/prestosql/execution/RevokeRolesTask.java
+++ b/presto-main/src/main/java/io/prestosql/execution/RevokeRolesTask.java
@@ -31,8 +31,8 @@ import java.util.Set;

 import static com.google.common.collect.ImmutableSet.toImmutableSet;
 import static com.google.common.util.concurrent.Futures.immediateFuture;
-import static io.prestosql.metadata.MetadataUtil.createCatalogName;
 import static io.prestosql.metadata.MetadataUtil.createPrincipal;
+import static io.prestosql.metadata.MetadataUtil.getSessionCatalog;
 import static io.prestosql.spi.StandardErrorCode.ROLE_NOT_FOUND;
 import static io.prestosql.spi.security.PrincipalType.ROLE;
 import static io.prestosql.sql.analyzer.SemanticExceptions.semanticException;
@@ -57,7 +57,7 @@ public class RevokeRolesTask
                 .collect(toImmutableSet());
         boolean adminOptionFor = statement.isAdminOptionFor();
         Optional<PrestoPrincipal> grantor = statement.getGrantor().map(specification -> createPrincipal(session, specification));
-        String catalog = createCatalogName(session, statement);
+        String catalog = getSessionCatalog(metadata, session, statement);

         Set<String> availableRoles = metadata.listRoles(session, catalog);
         Set<String> specifiedRoles = new LinkedHashSet<>();
diff --git a/presto-main/src/main/java/io/prestosql/execution/SetRoleTask.java b/presto-main/src/main/java/io/prestosql/execution/SetRoleTask.java
index 8b0319c888..8ab8eaaa62 100644
--- a/presto-main/src/main/java/io/prestosql/execution/SetRoleTask.java
+++ b/presto-main/src/main/java/io/prestosql/execution/SetRoleTask.java
@@ -26,7 +26,7 @@ import io.prestosql.transaction.TransactionManager;
 import java.util.List;

 import static com.google.common.util.concurrent.Futures.immediateFuture;
-import static io.prestosql.metadata.MetadataUtil.createCatalogName;
+import static io.prestosql.metadata.MetadataUtil.getSessionCatalog;
 import static java.util.Locale.ENGLISH;

 public class SetRoleTask
@@ -42,7 +42,7 @@ public class SetRoleTask
     public ListenableFuture<?> execute(SetRole statement, TransactionManager transactionManager, Metadata metadata, AccessControl accessControl, QueryStateMachine stateMachine, List<Expression> parameters)
     {
         Session session = stateMachine.getSession();
-        String catalog = createCatalogName(session, statement);
+        String catalog = getSessionCatalog(metadata, session, statement);
         if (statement.getType() == SetRole.Type.ROLE) {
             accessControl.checkCanSetRole(
                     SecurityContext.of(session),
diff --git a/presto-main/src/main/java/io/prestosql/metadata/MetadataUtil.java b/presto-main/src/main/java/io/prestosql/metadata/MetadataUtil.java
index ef2e32fd23..61a867b72c 100644
--- a/presto-main/src/main/java/io/prestosql/metadata/MetadataUtil.java
+++ b/presto-main/src/main/java/io/prestosql/metadata/MetadataUtil.java
@@ -35,6 +35,7 @@ import java.util.Optional;
 import static com.google.common.base.Preconditions.checkArgument;
 import static io.prestosql.spi.StandardErrorCode.MISSING_CATALOG_NAME;
 import static io.prestosql.spi.StandardErrorCode.MISSING_SCHEMA_NAME;
+import static io.prestosql.spi.StandardErrorCode.NOT_FOUND;
 import static io.prestosql.spi.StandardErrorCode.SYNTAX_ERROR;
 import static io.prestosql.spi.security.PrincipalType.ROLE;
 import static io.prestosql.spi.security.PrincipalType.USER;
@@ -97,15 +98,16 @@ public final class MetadataUtil
         return null;
     }

-    public static String createCatalogName(Session session, Node node)
+    public static String getSessionCatalog(Metadata metadata, Session session, Node node)
     {
-        Optional<String> sessionCatalog = session.getCatalog();
+        String catalog = session.getCatalog().orElseThrow(() ->
+                semanticException(MISSING_CATALOG_NAME, node, "Session catalog must be set"));

-        if (!sessionCatalog.isPresent()) {
-            throw semanticException(MISSING_CATALOG_NAME, node, "Session catalog must be set");
+        if (!metadata.getCatalogHandle(session, catalog).isPresent()) {
+            throw new PrestoException(NOT_FOUND, "Catalog does not exist: " + catalog);
         }

-        return sessionCatalog.get();
+        return catalog;
     }

     public static CatalogSchemaName createCatalogSchemaName(Session session, Node node, Optional<QualifiedName> schema)

~~~

**Assistant**

~~~
I fixed the issue by making `SET ROLE` fail with `Catalog does not exist: test` when the session's catalog doesn't exist. In the issue's scenario the error now shows up on `set role admin`, and the later `use tpch.tiny` works because no bad role is stored.

**Cause:** `SET ROLE` never checked the catalog, so the client stored a role for `test` and sent it with every later query. Each of those queries, including `USE`, then failed as its transaction began.

**Fix:** all five role statements (`SET`, `CREATE`, `DROP`, `GRANT` and `REVOKE`) got their catalog from the same helper, `MetadataUtil.createCatalogName`. I replaced it with `getSessionCatalog`, which also checks that the catalog exists and gives the same error as `USE`. The "Session catalog must be set" error is unchanged.

**Behaviour change:** in a nonexistent catalog, `DROP`, `GRANT` and `REVOKE` used to report a misleading "Role 'x' does not exist". They now report the missing catalog.

**Tests:**
- **`presto-main`:** the existing `Test*Task` classes pass. So do my new cases for all forms of `SET ROLE` with an invalid or missing catalog, and for the other four statements with an invalid one. The invalid-catalog `SET ROLE` case failed before the fix.
- **Not run:** I also added SQL-level cases to `TestDistributedEngineOnlyQueries`, but `presto-tests` and `presto-jdbc` can't be built offline here because `jdbi3-core` is missing. That leaves those cases, the JDBC role tests and the full `SET ROLE` then `USE` sequence untested.
- **Checkstyle:** the standalone run failed and I didn't look into why, so the project's style checks are unconfirmed.
~~~

Session completed.
