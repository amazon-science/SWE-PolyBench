# trinodb__trino-2081

Local evaluation result: resolved.

Submitted patch SHA-256: `6bab562b4252ac739140687619a7bcd9a55842b184c9f90d33cf3a9fbb409e96`

## Submitted run

Claude Code 2.1.355 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
cd /testbed; git log --oneline | head -5; git status --short | head; grep -rlE "QualifiedName\.of\(|getSuffix\(\)" --include=*.java . | grep -v /test/ | xargs grep -nE "QualifiedName\.of\(|getSuffix\(\)" | head -150
~~~

#### 2. bash

~~~
cd /testbed; cat presto-parser/src/main/java/io/prestosql/sql/tree/QualifiedName.java | sed -n 14,200p; grep -n "resolveFunction\|QualifiedName" -r presto-main/src/main/java/io/prestosql/metadata/{FunctionRegistry,MetadataManager,Metadata,FunctionResolver}.java; grep -rln "Function.*not registered" --include=*.java .
~~~

**Result 1**

~~~
exit code 0, 2.2s
14a301a6f7 Update constructor visibility in ReferenceAwareExpressionNodeInliner
24bae387a6 Support partial projection pushdown into table scan
ebebc4adee Add validation for projections returned from metadata#applyProjection invocation
f0bd99f6cf Fix translation of FieldDereference to DereferenceExpression
fb06db00f5 Verify correlation in LATERAL relation according to the Standard
./presto-main/src/main/java/io/prestosql/operator/annotations/ImplementationDependency.java:111:                        QualifiedName.of(functionDependency.name()),
./presto-main/src/main/java/io/prestosql/operator/scalar/FormatFunction.java:193:            ResolvedFunction function = metadata.resolveFunction(QualifiedName.of("json_format"), fromTypes(JSON));
./presto-main/src/main/java/io/prestosql/metadata/MetadataUtil.java:124:            schemaName = schema.get().getSuffix();
./presto-main/src/main/java/io/prestosql/metadata/FunctionRegistry.java:1028:            return resolveFunction(QualifiedName.of(mangleOperatorName(operatorType)), fromTypes(argumentTypes));
./presto-main/src/main/java/io/prestosql/metadata/FunctionRegistry.java:1059:        ResolvedFunction resolvedFunction = resolveCoercion(new Signature(name.getSuffix(), toType.getTypeSignature(), ImmutableList.of(fromType.getTypeSignature())));
./presto-main/src/main/java/io/prestosql/metadata/FunctionRegistry.java:1066:        Collection<FunctionMetadata> allCandidates = functions.get(QualifiedName.of(signature.getName()));
./presto-main/src/main/java/io/prestosql/metadata/FunctionRegistry.java:1155:                    .forEach(functionMetadata -> functionsByName.put(QualifiedName.of(functionMetadata.getSignature().getName()), functionMetadata));
./presto-main/src/main/java/io/prestosql/metadata/ResolvedFunction.java:66:        return QualifiedName.of(PREFIX + encodeSimpleSignature(signature) + PREFIX + functionId);
./presto-main/src/main/java/io/prestosql/metadata/ResolvedFunction.java:71:        String data = name.getSuffix();
./presto-main/src/main/java/io/prestosql/sql/rewrite/ShowQueriesRewrite.java:446:                String sql = formatSql(new CreateView(QualifiedName.of(ImmutableList.of(catalogName, schemaName, tableName)), query, false, Optional.empty())).trim();
./presto-main/src/main/java/io/prestosql/sql/rewrite/ShowQueriesRewrite.java:478:                        QualifiedName.of(objectName.getCatalogName(), objectName.getSchemaName(), objectName.getObjectName()),
./presto-main/src/main/java/io/prestosql/sql/rewrite/ShowQueriesRewrite.java:655:            return table(QualifiedName.of(catalog, table.getSchemaName(), table.getTableName()));
./presto-main/src/main/java/io/prestosql/sql/DynamicFilters.java:52:                .setName(QualifiedName.of(Function.NAME))
./presto-main/src/main/java/io/prestosql/sql/planner/DesugarTryExpressionRewriter.java:72:                    .setName(QualifiedName.of(NAME))
./presto-main/src/main/java/io/prestosql/sql/planner/LiteralInterpreter.java:138:                ResolvedFunction resolvedFunction = metadata.resolveFunction(QualifiedName.of("json_parse"), fromTypes(VARCHAR));
./presto-main/src/main/java/io/prestosql/sql/planner/StatisticsAggregationPlanner.java:79:                    metadata.resolveFunction(QualifiedName.of("count"), ImmutableList.of()),
./presto-main/src/main/java/io/prestosql/sql/planner/StatisticsAggregationPlanner.java:111:                return createAggregation(QualifiedName.of("min"), input.toSymbolReference(), inputType, inputType);
./presto-main/src/main/java/io/prestosql/sql/planner/StatisticsAggregationPlanner.java:113:                return createAggregation(QualifiedName.of("max"), input.toSymbolReference(), inputType, inputType);
./presto-main/src/main/java/io/prestosql/sql/planner/StatisticsAggregationPlanner.java:115:                return createAggregation(QualifiedName.of("approx_distinct"), input.toSymbolReference(), inputType, BIGINT);
./presto-main/src/main/java/io/prestosql/sql/planner/StatisticsAggregationPlanner.java:117:                return createAggregation(QualifiedName.of("count"), input.toSymbolReference(), inputType, BIGINT);
./presto-main/src/main/java/io/prestosql/sql/planner/StatisticsAggregationPlanner.java:119:                return createAggregation(QualifiedName.of("count_if"), input.toSymbolReference(), BOOLEAN, BIGINT);
./presto-main/src/main/java/io/prestosql/sql/planner/StatisticsAggregationPlanner.java:121:                return createAggregation(QualifiedName.of(SumDataSizeForStats.NAME), input.toSymbolReference(), inputType, BIGINT);
./presto-main/src/main/java/io/prestosql/sql/planner/StatisticsAggregationPlanner.java:123:                return createAggregation(QualifiedName.of(MaxDataSizeForStats.NAME), input.toSymbolReference(), inputType, BIGINT);
./presto-main/src/main/java/io/prestosql/sql/planner/optimizations/WindowFilterPushDown.java:100:            rowNumberFunctionId = metadata.resolveFunction(QualifiedName.of("row_number"), ImmutableList.of()).getFunctionId();
./presto-main/src/main/java/io/prestosql/sql/planner/optimizations/ImplementIntersectAndExceptAsUnion.java:262:                        metadata.resolveFunction(QualifiedName.of("count"), fromTypes(BOOLEAN)),
./presto-main/src/main/java/io/prestosql/sql/planner/optimizations/TransformQuantifiedComparisonApplyToCorrelatedJoin.java:92:        private static final QualifiedName MIN = QualifiedName.of("min");
./presto-main/src/main/java/io/prestosql/sql/planner/optimizations/TransformQuantifiedComparisonApplyToCorrelatedJoin.java:93:        private static final QualifiedName MAX = QualifiedName.of("max");
./presto-main/src/main/java/io/prestosql/sql/planner/optimizations/TransformQuantifiedComparisonApplyToCorrelatedJoin.java:94:        private static final QualifiedName COUNT = QualifiedName.of("count");
./presto-main/src/main/java/io/prestosql/sql/planner/optimizations/OptimizeMixedDistinctAggregations.java:171:                    QualifiedName functionName = QualifiedName.
...[8917 characters omitted]...
);
./presto-main/src/main/java/io/prestosql/sql/planner/iterative/rule/RewriteSpatialPartitioningAggregation.java:109:                            .setName(QualifiedName.of("ST_Envelope"))
./presto-main/src/main/java/io/prestosql/sql/planner/iterative/rule/PruneCountAggregationOverScalar.java:62:        FunctionId countFunctionId = metadata.resolveFunction(QualifiedName.of("count"), ImmutableList.of()).getFunctionId();
./presto-main/src/main/java/io/prestosql/sql/planner/iterative/rule/SetOperationNodeTranslator.java:69:        this.countAggregation = metadata.resolveFunction(QualifiedName.of("count"), fromTypes(BOOLEAN));
./presto-main/src/main/java/io/prestosql/sql/planner/ExpressionInterpreter.java:1151:                                    .setName(QualifiedName.of(ArrayConstructor.ARRAY_CONSTRUCTOR))
./presto-main/src/main/java/io/prestosql/sql/planner/ExpressionInterpreter.java:1343:                .setName(QualifiedName.of("json_parse"))
./presto-main/src/main/java/io/prestosql/sql/planner/ExpressionInterpreter.java:1347:                .setName(QualifiedName.of("fail"))
./presto-main/src/main/java/io/prestosql/sql/planner/DesugarLikeRewriter.java:78:                        .setName(QualifiedName.of(LIKE_PATTERN_FUNCTION_NAME))
./presto-main/src/main/java/io/prestosql/sql/planner/DesugarLikeRewriter.java:85:                        .setName(QualifiedName.of(LIKE_PATTERN_FUNCTION_NAME))
./presto-main/src/main/java/io/prestosql/sql/planner/DesugarLikeRewriter.java:91:                    .setName(QualifiedName.of("LIKE"))
./presto-main/src/main/java/io/prestosql/sql/planner/DesugarAtTimeZoneRewriter.java:91:                    .setName(QualifiedName.of("at_timezone"))
./presto-main/src/main/java/io/prestosql/sql/relational/SqlToRowExpressionTranslator.java:253:                        metadata.resolveFunction(QualifiedName.of("json_parse"), fromTypes(VARCHAR)),
./presto-main/src/main/java/io/prestosql/sql/relational/SqlToRowExpressionTranslator.java:442:                        metadata.getCoercion(QualifiedName.of("TRY_CAST"), value.getType(), returnType),
./presto-main/src/main/java/io/prestosql/sql/relational/SqlToRowExpressionTranslator.java:654:                    metadata.resolveFunction(QualifiedName.of("not"), fromTypes(BOOLEAN)),
./presto-main/src/main/java/io/prestosql/sql/relational/optimizer/ExpressionOptimizer.java:221:                                metadata.getCoercion(QualifiedName.of(JSON_STRING_TO_ARRAY_NAME), VARCHAR, returnType),
./presto-main/src/main/java/io/prestosql/sql/relational/optimizer/ExpressionOptimizer.java:227:                                metadata.getCoercion(QualifiedName.of(JSON_STRING_TO_MAP_NAME), VARCHAR, returnType),
./presto-main/src/main/java/io/prestosql/sql/relational/optimizer/ExpressionOptimizer.java:233:                                metadata.getCoercion(QualifiedName.of(JSON_STRING_TO_ROW_NAME), VARCHAR, returnType),
./presto-main/src/main/java/io/prestosql/sql/analyzer/Field.java:154:        return matchesPrefix(name.getPrefix()) && this.name.get().equalsIgnoreCase(name.getSuffix());
./presto-main/src/main/java/io/prestosql/sql/analyzer/ExpressionAnalyzer.java:382:                Optional<ResolvedField> resolvedField = context.getContext().getScope().tryResolveField(node, QualifiedName.of(node.getName()));
./presto-main/src/main/java/io/prestosql/sql/analyzer/ExpressionAnalyzer.java:394:            ResolvedField resolvedField = context.getContext().getScope().resolveField(node, QualifiedName.of(node.getValue()));
./presto-main/src/main/java/io/prestosql/sql/analyzer/ExpressionAnalyzer.java:1276:                ResolvedField resolvedField = lambdaScope.resolveField(lambdaArgument, QualifiedName.of(lambdaArgument.getName().getValue()));
./presto-main/src/main/java/io/prestosql/sql/analyzer/ExpressionTreeUtils.java:111:            name = QualifiedName.of(((Identifier) expression).getValue());
./presto-main/src/main/java/io/prestosql/sql/analyzer/RelationType.java:178:                        QualifiedName.of(relationAlias),
./presto-main/src/main/java/io/prestosql/sql/analyzer/RelationType.java:191:                        QualifiedName.of(relationAlias),
./presto-main/src/main/java/io/prestosql/sql/analyzer/Scope.java:166:                    .anyMatch(field -> field.matchesPrefix(Optional.of(QualifiedName.of(identifierChain.getParts().get(0))))
./presto-main/src/main/java/io/prestosql/sql/analyzer/StatementAnalyzer.java:890:                Optional<WithQuery> withQuery = createScope(scope).getNamedQuery(table.getName().getSuffix());
./presto-main/src/main/java/io/prestosql/sql/analyzer/StatementAnalyzer.java:958:                            QualifiedName.of(table.getName().getSuffix()),
./presto-main/src/main/java/io/prestosql/sql/analyzer/StatementAnalyzer.java:974:                                QualifiedName.of(table.getName().getSuffix()),
./presto-main/src/main/java/io/prestosql/sql/analyzer/StatementAnalyzer.java:1606:                        assignments.put(QualifiedName.of(alias.get().getValue()), column.getExpression()); // TODO: need to know if alias was quoted
./presto-main/src/main/java/io/prestosql/sql/analyzer/StatementAnalyzer.java:1609:                        assignments.put(QualifiedName.of(((Identifier) column.getExpression()).getValue()), column.getExpression());
./presto-main/src/main/java/io/prestosql/sql/analyzer/StatementAnalyzer.java:1631:                QualifiedName name = QualifiedName.of(reference.getValue());
./presto-main/src/main/java/io/prestosql/sql/analyzer/StatementAnalyzer.java:1818:                        name = QualifiedName.of(((Identifier) expression).getValue());
./presto-parser/src/main/java/io/prestosql/sql/parser/AstBuilder.java:1330:                QualifiedName.of("concat"), ImmutableList.of(
./presto-parser/src/main/java/io/prestosql/sql/parser/AstBuilder.java:1424:        return new FunctionCall(getLocation(context), QualifiedName.of("substr"), visit(context.valueExpression(), Expression.class));
./presto-parser/src/main/java/io/prestosql/sql/parser/AstBuilder.java:1431:        return new FunctionCall(getLocation(context), QualifiedName.of("strpos"), arguments);
./presto-parser/src/main/java/io/prestosql/sql/parser/AstBuilder.java:1441:                QualifiedName.of(ImmutableList.of(new Identifier("normalize", true))), // delimited to avoid ambiguity with NORMALIZE SQL construct
./presto-parser/src/main/java/io/prestosql/sql/parser/AstBuilder.java:2154:        return QualifiedName.of(visit(context.identifier(), Identifier.class));
./presto-parser/src/main/java/io/prestosql/sql/tree/QualifiedName.java:103:    public String getSuffix()
./presto-parser/src/main/java/io/prestosql/sql/tree/DereferenceExpression.java:91:        return parts == null ? null : QualifiedName.of(parts);
./presto-parser/src/main/java/io/prestosql/sql/QueryUtil.java:134:        return new FunctionCall(QualifiedName.of(name), ImmutableList.copyOf(arguments));
./presto-parser/src/main/java/io/prestosql/sql/ExpressionFormatter.java:358:            if (node.getArguments().isEmpty() && "count".equalsIgnoreCase(node.getName().getSuffix())) {
./presto-verifier/src/main/java/io/prestosql/verifier/QueryRewriter.java:154:        return QualifiedName.of(parts);
./presto-verifier/src/main/java/io/prestosql/verifier/QueryRewriter.java:174:        return rewritePrefix.getSuffix() + UUID.randomUUID().toString().replace("-", "");
./presto-verifier/src/main/java/io/prestosql/verifier/QueryRewriter.java:250:                expression = new FunctionCall(QualifiedName.of("round"), ImmutableList.of(expression, new LongLiteral(Integer.toString(doublePrecision))));
./presto-verifier/src/main/java/io/prestosql/verifier/QueryRewriter.java:252:            selectItems.add(new SingleColumn(new FunctionCall(QualifiedName.of("checksum"), ImmutableList.of(expression))));
./presto-verifier/src/main/java/io/prestosql/verifier/VerifierConfig.java:740:        return QualifiedName.of(Arrays.stream(shadowTestTablePrefix.split("\\."))
./presto-verifier/src/main/java/io/prestosql/verifier/VerifierConfig.java:755:        return QualifiedName.of(Arrays.stream(shadowControlTablePrefix.split("\\."))
./presto-benchmark/src/main/java/io/prestosql/benchmark/HandTpchQuery1.java:63:        longAverage = metadata.getAggregateFunctionImplementation(metadata.resolveFunction(QualifiedName.of("avg"), fromTypes(BIGINT)));
./presto-benchmark/src/main/java/io/prestosql/benchmark/HandTpchQuery1.java:64:        doubleAverage = metadata.getAggregateFunctionImplementation(metadata.resolveFunction(QualifiedName.of("avg"), fromTypes(DOUBLE)));
./presto-benchmark/src/main/java/io/prestosql/benchmark/HandTpchQuery1.java:65:        doubleSum = metadata.getAggregateFunctionImplementation(metadata.resolveFunction(QualifiedName.of("sum"), fromTypes(DOUBLE)));
./presto-benchmark/src/main/java/io/prestosql/benchmark/HandTpchQuery1.java:66:        countFunction = metadata.getAggregateFunctionImplementation(metadata.resolveFunction(QualifiedName.of("count"), ImmutableList.of()));
./presto-benchmark/src/main/java/io/prestosql/benchmark/HandTpchQuery6.java:60:        doubleSum = metadata.getAggregateFunctionImplementation(metadata.resolveFunction(QualifiedName.of("sum"), fromTypes(DOUBLE)));
./presto-benchmark/src/main/java/io/prestosql/benchmark/HashAggregationBenchmark.java:47:        doubleSum = metadata.getAggregateFunctionImplementation(metadata.resolveFunction(QualifiedName.of("sum"), fromTypes(DOUBLE)));
./presto-benchmark/src/main/java/io/prestosql/benchmark/CountAggregationBenchmark.java:44:        InternalAggregationFunction countFunction = metadata.getAggregateFunctionImplementation(metadata.resolveFunction(QualifiedName.of("count"), ImmutableList.of()));
./presto-benchmark/src/main/java/io/prestosql/benchmark/DoubleSumAggregationBenchmark.java:47:        InternalAggregationFunction doubleSum = metadata.getAggregateFunctionImplementation(metadata.resolveFunction(QualifiedName.of("sum"), fromTypes(DOUBLE)));

~~~

**Result 2**

~~~
exit code 0, 0.4s
package io.prestosql.sql.tree;

import com.google.common.base.Joiner;
import com.google.common.collect.ImmutableList;
import com.google.common.collect.Iterables;
import com.google.common.collect.Lists;

import java.util.List;
import java.util.Optional;
import java.util.stream.Collectors;

import static com.google.common.base.Preconditions.checkArgument;
import static com.google.common.collect.ImmutableList.toImmutableList;
import static com.google.common.collect.Iterables.isEmpty;
import static java.util.Locale.ENGLISH;
import static java.util.Objects.requireNonNull;

public class QualifiedName
{
    private final List<String> parts;
    private final List<Identifier> originalParts;

    public static QualifiedName of(String first, String... rest)
    {
        requireNonNull(first, "first is null");
        return of(ImmutableList.copyOf(Lists.asList(first, rest).stream().map(Identifier::new).collect(Collectors.toList())));
    }

    public static QualifiedName of(String name)
    {
        requireNonNull(name, "name is null");
        return of(ImmutableList.of(new Identifier(name)));
    }

    public static QualifiedName of(Iterable<Identifier> originalParts)
    {
        requireNonNull(originalParts, "originalParts is null");
        checkArgument(!isEmpty(originalParts), "originalParts is empty");

        return new QualifiedName(ImmutableList.copyOf(originalParts));
    }

    private QualifiedName(List<Identifier> originalParts)
    {
        this.originalParts = originalParts;
        this.parts = originalParts.stream().map(identifier -> identifier.getValue().toLowerCase(ENGLISH)).collect(toImmutableList());
    }

    public List<String> getParts()
    {
        return parts;
    }

    public List<Identifier> getOriginalParts()
    {
        return originalParts;
    }

    @Override
    public String toString()
    {
        return Joiner.on('.').join(parts);
    }

    /**
     * For an identifier of the form "a.b.c.d", returns "a.b.c"
     * For an identifier of the form "a", returns absent
     */
    public Optional<QualifiedName> getPrefix()
    {
        if (parts.size() == 1) {
            return Optional.empty();
        }

        List<Identifier> subList = originalParts.subList(0, originalParts.size() - 1);
        return Optional.of(new QualifiedName(subList));
    }

    public boolean hasSuffix(QualifiedName suffix)
    {
        if (parts.size() < suffix.getParts().size()) {
            return false;
        }

        int start = parts.size() - suffix.getParts().size();

        return parts.subList(start, parts.size()).equals(suffix.getParts());
    }

    public String getSuffix()
    {
        return Iterables.getLast(parts);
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
        return parts.equals(((QualifiedName) o).parts);
    }

    @Override
    public int hashCode()
    {
        return parts.hashCode();
    }
}
presto-main/src/main/java/io/prestosql/metadata/FunctionRegistry.java:168:import io.prestosql.sql.tree.QualifiedName;
presto-main/src/main/java/io/prestosql/metadata/FunctionRegistry.java:692:    public boolean isAggregationFunction(QualifiedName name)
presto-main/src/main/java/io/prestosql/metadata/FunctionRegistry.java:699:    ResolvedFunction resolveFunction(QualifiedName name, List<TypeSignatureProvider> parameterTypes)
presto-main/src/main/java/io/prestosql/metadata/FunctionRegistry.java:1028:            return resolveFunction(QualifiedName.of(mangleOperatorName(operatorType)), fromTypes(argumentTypes));
presto-main/src/main/java/io/prestosql/metadata/FunctionRegistry.java:1057:    public ResolvedFunction getCoercion(QualifiedName name, Type fromType, Type toType)
presto-main/src/main/java/io/prestosql/metadata/FunctionRegistry.java:1066:        Collection<FunctionMetadata> allCandidates = functions.get(QualifiedName.of(signature.getName()));
presto-main/src/main/java/io/prestosql/metadata/FunctionRegistry.java:1136:        private final Multimap<QualifiedName, FunctionMetadata> functionsByName;
presto-main/src/main/java/io/prestosql/metadata/FunctionRegistry.java:1151:            ImmutableListMultimap.Builder<QualifiedName, FunctionMetadata> functionsByName = ImmutableListMultimap.<QualifiedName, FunctionMetadata>builder()
presto-main/src/main/java/io/prestosql/metadata/FunctionRegistry.java:1155:                    .forEach(functionMetadata -> functionsByName.put(QualifiedName.of(functionMetadata.getSignature().getName()), functionMetadata));
presto-main/src/main/java/io/prestosql/metadata/FunctionRegistry.java:1159:            for (Map.Entry<QualifiedName, Collection<FunctionMetadata>> entry : this.functionsByName.asMap().entrySet()) {
presto-main/src/main/java/io/prestosql/metadata/FunctionRegistry.java:1174:        public Collection<FunctionMetadata> get(QualifiedName name)
presto-main/src/main/java/io/prestosql/metadata/MetadataManager.java:92:import io.prestosql.sql.tree.QualifiedName;
presto-main/src/main/java/io/prestosql/metadata/MetadataManager.java:1320:    public ResolvedFunction resolveFunction(QualifiedName name, List<TypeSignatureProvider> parameterTypes)
presto-main/src/main/java/io/prestosql/metadata/MetadataManager.java:1322:        return ResolvedFunction.fromQualifiedName(name)
presto-main/src/main/java/io/prestosql/metadata/MetadataManager.java:1323:                .orElseGet(() -> functions.resolveFunction(name, parameterTypes));
presto-main/src/main/java/io/prestosql/metadata/MetadataManager.java:1340:    public ResolvedFunction getCoercion(QualifiedName name, Type fromType, Type toType)
presto-main/src/main/java/io/prestosql/metadata/MetadataManager.java:1346:    public boolean isAggregationFunction(QualifiedName name)
presto-main/src/main/java/io/prestosql/metadata/Metadata.java:57:import io.prestosql.sql.tree.QualifiedName;
presto-main/src/main/java/io/prestosql/metadata/Metadata.java:432:    ResolvedFunction resolveFunction(QualifiedName name, List<TypeSignatureProvider> parameterTypes);
presto-main/src/main/java/io/prestosql/metadata/Metadata.java:444:    ResolvedFunction getCoercion(QualifiedName name, Type fromType, Type toType);
presto-main/src/main/java/io/prestosql/metadata/Metadata.java:450:    boolean isAggregationFunction(QualifiedName name);
/usr/bin/grep: presto-main/src/main/java/io/prestosql/metadata/FunctionResolver.java: No such file or directory
./presto-main/src/main/java/io/prestosql/metadata/FunctionRegistry.java
./presto-verifier/src/main/java/io/prestosql/verifier/Validator.java

~~~

#### 3. bash

~~~
cd /testbed/presto-main; F=src/main/java/io/prestosql/metadata; sed -n 685,860p $F/FunctionRegistry.java; echo =======; sed -n 1000,1240p $F/FunctionRegistry.java; echo ====; sed -n 14,250p $F/ResolvedFunction.java
~~~

**Result 3**

~~~
exit code 0, 0.3s
    }

    public List<FunctionMetadata> list()
    {
        return functions.list();
    }

    public boolean isAggregationFunction(QualifiedName name)
    {
        return functions.get(name).stream()
                .map(FunctionMetadata::getKind)
                .anyMatch(AGGREGATE::equals);
    }

    ResolvedFunction resolveFunction(QualifiedName name, List<TypeSignatureProvider> parameterTypes)
    {
        Collection<FunctionMetadata> allCandidates = functions.get(name);
        List<FunctionMetadata> exactCandidates = allCandidates.stream()
                .filter(function -> function.getSignature().getTypeVariableConstraints().isEmpty())
                .collect(Collectors.toList());

        Optional<ResolvedFunction> match = matchFunctionExact(exactCandidates, parameterTypes);
        if (match.isPresent()) {
            return match.get();
        }

        List<FunctionMetadata> genericCandidates = allCandidates.stream()
                .filter(function -> !function.getSignature().getTypeVariableConstraints().isEmpty())
                .collect(Collectors.toList());

        match = matchFunctionExact(genericCandidates, parameterTypes);
        if (match.isPresent()) {
            return match.get();
        }

        match = matchFunctionWithCoercion(allCandidates, parameterTypes);
        if (match.isPresent()) {
            return match.get();
        }

        List<String> expectedParameters = new ArrayList<>();
        for (FunctionMetadata function : allCandidates) {
            expectedParameters.add(format("%s(%s) %s",
                    name,
                    Joiner.on(", ").join(function.getSignature().getArgumentTypes()),
                    Joiner.on(", ").join(function.getSignature().getTypeVariableConstraints())));
        }
        String parameters = Joiner.on(", ").join(parameterTypes);
        String message = format("Function %s not registered", name);
        if (!expectedParameters.isEmpty()) {
            String expected = Joiner.on(", ").join(expectedParameters);
            message = format("Unexpected parameters (%s) for function %s. Expected: %s", parameters, name, expected);
        }

        throw new PrestoException(FUNCTION_NOT_FOUND, message);
    }

    private Optional<ResolvedFunction> matchFunctionExact(List<FunctionMetadata> candidates, List<TypeSignatureProvider> actualParameters)
    {
        return matchFunction(candidates, actualParameters, false);
    }

    private Optional<ResolvedFunction> matchFunctionWithCoercion(Collection<FunctionMetadata> candidates, List<TypeSignatureProvider> actualParameters)
    {
        return matchFunction(candidates, actualParameters, true);
    }

    private Optional<ResolvedFunction> matchFunction(Collection<FunctionMetadata> candidates, List<TypeSignatureProvider> parameters, boolean coercionAllowed)
    {
        List<ApplicableFunction> applicableFunctions = identifyApplicableFunctions(candidates, parameters, coercionAllowed);
        if (applicableFunctions.isEmpty()) {
            return Optional.empty();
        }

        if (coercionAllowed) {
            applicableFunctions = selectMostSpecificFunctions(applicableFunctions, parameters);
            checkState(!applicableFunctions.isEmpty(), "at least single function must be left");
        }

        if (applicableFunctions.size() == 1) {
            return Optional.of(getOnlyElement(applicableFunctions).getResolvedFunction());
        }

        StringBuilder errorMessageBuilder = new StringBuilder();
        errorMessageBuilder.append("Could not choose a best candidate operator. Explicit type casts must be added.\n");
        errorMessageBuilder.append("Candidates are:\n");
        for (ApplicableFunction function : applicableFunctions) {
            errorMessageBuilder.append("\t * ");
            errorMessageBuilder.append(function.getBoundSignature());
            errorMessageBuilder.append("\n");
        }
        throw new PrestoException(AMBIGUOUS_FUNCTION_CALL, errorMessageBuilder.toString());
    }

    private List<ApplicableFunction> identifyApplicableFunctions(Collection<FunctionMetadata> candidates, List<TypeSignatureProvider> actualParameters, boolean allowCoercion)
    {
        ImmutableList.Builder<ApplicableFunction> applicableFunctions = ImmutableList.builder();
        for (FunctionMetadata function : candidates) {
            new SignatureBinder(metadata, function.getSignature(), allowCoercion)
                    .bind(actualParameters)
                    .ifPresent(signature -> applicableFunctions.add(new ApplicableFunction(function.getFunctionId(), function.getSignature(), signature)));
        }
        return applicableFunctions.build();
    }

    private List<ApplicableFunction> selectMostSpecificFunctions(List<ApplicableFunction> applicableFunctions, List<TypeSignatureProvider> parameters)
    {
        checkArgument(!applicableFunctions.isEmpty());

        List<ApplicableFunction> mostSpecificFunctions = selectMostSpecificFunctions(applicableFunctions);
        if (mostSpecificFunctions.size() <= 1) {
            return mostSpecificFunctions;
        }

        Optional<List<Type>> optionalParameterTypes = toTypes(parameters);
        if (!optionalParameterTypes.isPresent()) {
            // give up and return all remaining matches
            return mostSpecificFunctions;
        }

        List<Type> parameterTypes = optionalParameterTypes.get();
        if (!someParameterIsUnknown(parameterTypes)) {
            // give up and return all remaining matches
            return mostSpecificFunctions;
        }

        // look for functions that only cast the unknown arguments
        List<ApplicableFunction> unknownOnlyCastFunctions = getUnknownOnlyCastFunctions(applicableFunctions, parameterTypes);
        if (!unknownOnlyCastFunctions.isEmpty()) {
            mostSpecificFunctions = unknownOnlyCastFunctions;
            if (mostSpecificFunctions.size() == 1) {
                return mostSpecifi
...[5686 characters omitted]...
tTypeVariableConstraints().isEmpty())
                .collect(Collectors.toList());
        for (FunctionMetadata candidate : genericCandidates) {
            Optional<BoundVariables> boundVariables = new SignatureBinder(metadata, candidate.getSignature(), false)
                    .bindVariables(argumentTypeSignatureProviders, signature.getReturnType());
            if (boundVariables.isPresent()) {
                return new ResolvedFunction(signature, candidate.getFunctionId());
            }
        }

        throw new PrestoException(FUNCTION_IMPLEMENTATION_MISSING, format("%s not found", signature));
    }

    private static boolean possibleExactCastMatch(Signature signature, Signature declaredSignature)
    {
        if (!declaredSignature.getTypeVariableConstraints().isEmpty()) {
            return false;
        }
        if (!declaredSignature.getReturnType().getBase().equalsIgnoreCase(signature.getReturnType().getBase())) {
            return false;
        }
        if (!declaredSignature.getArgumentTypes().get(0).getBase().equalsIgnoreCase(signature.getArgumentTypes().get(0).getBase())) {
            return false;
        }
        return true;
    }

    private Optional<List<Type>> toTypes(List<TypeSignatureProvider> typeSignatureProviders)
    {
        ImmutableList.Builder<Type> resultBuilder = ImmutableList.builder();
        for (TypeSignatureProvider typeSignatureProvider : typeSignatureProviders) {
            if (typeSignatureProvider.hasDependency()) {
                return Optional.empty();
            }
            resultBuilder.add(metadata.getType(typeSignatureProvider.getTypeSignature()));
        }
        return Optional.of(resultBuilder.build());
    }

    /**
     * One method is more specific than another if invocation handled by the first method could be passed on to the other one
     */
    private boolean isMoreSpecificThan(ApplicableFunction left, ApplicableFunction right)
    {
        List<TypeSignatureProvider> resolvedTypes = fromTypeSignatures(left.getBoundSignature().getArgumentTypes());
        Optional<BoundVariables> boundVariables = new SignatureBinder(metadata, right.getDeclaredSignature(), true)
                .bindVariables(resolvedTypes);
        return boundVariables.isPresent();
    }

    private static class FunctionMap
    {
        private final Map<FunctionId, SqlFunction> functions;
        private final Multimap<QualifiedName, FunctionMetadata> functionsByName;

        public FunctionMap()
        {
            functions = ImmutableMap.of();
            functionsByName = ImmutableListMultimap.of();
        }

        public FunctionMap(FunctionMap map, Collection<? extends SqlFunction> functions)
        {
            this.functions = ImmutableMap.<FunctionId, SqlFunction>builder()
                    .putAll(map.functions)
                    .putAll(Maps.uniqueIndex(functions, function -> function.getFunctionMetadata().getFunctionId()))
                    .build();

            ImmutableListMultimap.Builder<QualifiedName, FunctionMetadata> functionsByName = ImmutableListMultimap.<QualifiedName, FunctionMetadata>builder()
                    .putAll(map.functionsByName);
            functions.stream()
                    .map(SqlFunction::getFunctionMetadata)
                    .forEach(functionMetadata -> functionsByName.put(QualifiedName.of(functionMetadata.getSignature().getName()), functionMetadata));
            this.functionsByName = functionsByName.build();

            // Make sure all functions with the same name are aggregations or none of them are
            for (Map.Entry<QualifiedName, Collection<FunctionMetadata>> entry : this.functionsByName.asMap().entrySet()) {
                Collection<FunctionMetadata> values = entry.getValue();
                long aggregations = values.stream()
                        .map(FunctionMetadata::getKind)
                        .filter(kind -> kind == AGGREGATE)
                        .count();
                checkState(aggregations == 0 || aggregations == values.size(), "'%s' is both an aggregation and a scalar function", entry.getKey());
            }
        }

        public List<FunctionMetadata> list()
        {
            return ImmutableList.copyOf(functionsByName.values());
        }

        public Collection<FunctionMetadata> get(QualifiedName name)
        {
            return functionsByName.get(name);
        }

        public SqlFunction get(FunctionId functionId)
        {
            SqlFunction sqlFunction = functions.get(functionId);
            checkArgument(sqlFunction != null, "Unknown function implementation: " + functionId);
            return sqlFunction;
        }
    }

    private static class ApplicableFunction
    {
        private final FunctionId functionId;
        private final Signature declaredSignature;
        private final Signature boundSignature;

        private ApplicableFunction(FunctionId functionId, Signature declaredSignature, Signature boundSignature)
        {
            this.functionId = functionId;
            this.declaredSignature = declaredSignature;
            this.boundSignature = boundSignature;
        }

        public Signature getDeclaredSignature()
        {
            return declaredSignature;
        }

        public Signature getBoundSignature()
        {
            return boundSignature;
        }

        public ResolvedFunction getResolvedFunction()
        {
            return new ResolvedFunction(boundSignature, functionId);
        }

        @Override
        public String toString()
        {
            return toStringHelper(this)
                    .add("declaredSignature", declaredSignature)
                    .add("boundSignature", boundSignature)
                    .toString();
        }
    }
}
====
package io.prestosql.metadata;

import com.fasterxml.jackson.annotation.JsonCreator;
import com.fasterxml.jackson.annotation.JsonProperty;
import com.google.common.base.Joiner;
import com.google.common.base.Splitter;
import com.google.common.collect.ImmutableSet;
import io.prestosql.operator.TypeSignatureParser;
import io.prestosql.spi.type.TypeSignature;
import io.prestosql.sql.tree.QualifiedName;

import java.util.ArrayList;
import java.util.List;
import java.util.Locale;
import java.util.Objects;
import java.util.Optional;

import static com.google.common.base.Preconditions.checkArgument;
import static com.google.common.collect.ImmutableList.toImmutableList;
import static java.util.Objects.requireNonNull;

public class ResolvedFunction
{
    private static final String PREFIX = "@";
    private final Signature signature;
    private final FunctionId functionId;

    @JsonCreator
    public ResolvedFunction(
            @JsonProperty("signature") Signature signature,
            @JsonProperty("id") FunctionId functionId)
    {
        this.signature = requireNonNull(signature, "signature is null");
        this.functionId = requireNonNull(functionId, "functionId is null");
        checkArgument(signature.getTypeVariableConstraints().isEmpty() && signature.getLongVariableConstraints().isEmpty(), "%s has unbound type parameters", signature);
        checkArgument(!signature.isVariableArity(), "%s has variable arity", signature);
    }

    @JsonProperty
    public Signature getSignature()
    {
        return signature;
    }

    @JsonProperty("id")
    public FunctionId getFunctionId()
    {
        return functionId;
    }

    public QualifiedName toQualifiedName()
    {
        return QualifiedName.of(PREFIX + encodeSimpleSignature(signature) + PREFIX + functionId);
    }

    public static Optional<ResolvedFunction> fromQualifiedName(QualifiedName name)
    {
        String data = name.getSuffix();
        if (!data.startsWith(PREFIX)) {
            return Optional.empty();
        }
        List<String> parts = Splitter.on(PREFIX).splitToList(data.subSequence(1, data.length()));
        checkArgument(parts.size() == 2, "Expected encoded resolved function to contain two parts: %s", name);
        Signature signature = decodeSimpleSignature(parts.get(0));
        FunctionId functionId = new FunctionId(parts.get(1));
        return Optional.of(new ResolvedFunction(signature, functionId));
    }

    private static String encodeSimpleSignature(Signature signature)
    {
        List<Object> parts = new ArrayList<>(2 + signature.getArgumentTypes().size());
        parts.add(signature.getName());
        parts.add(signature.getReturnType());
        parts.addAll(signature.getArgumentTypes());
        // TODO: this needs to be canonicalized elsewhere
        return Joiner.on('|').join(parts).toLowerCase(Locale.US);
    }

    private static Signature decodeSimpleSignature(String encodedSignature)
    {
        List<String> parts = Splitter.on('|').splitToList(encodedSignature);
        checkArgument(parts.size() >= 2, "Expected encoded signature to contain at least 2 parts: %s", encodedSignature);
        String name = parts.get(0);
        TypeSignature returnType = TypeSignatureParser.parseTypeSignature(parts.get(1), ImmutableSet.of());
        List<TypeSignature> argumentTypes = parts.subList(2, parts.size()).stream()
                .map(part -> TypeSignatureParser.parseTypeSignature(part, ImmutableSet.of()))
                .collect(toImmutableList());
        return new Signature(name, returnType, argumentTypes);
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
        ResolvedFunction that = (ResolvedFunction) o;
        return Objects.equals(signature, that.signature) &&
                Objects.equals(functionId, that.functionId);
    }

    @Override
    public int hashCode()
    {
        return Objects.hash(signature, functionId);
    }

    @Override
    public String toString()
    {
        return signature.toString();
    }
}

~~~

#### 4. bash

~~~
cd /testbed/presto-main; find . -name "*CustomFunctions*"; cat $(find src/test -name "*CustomFunctions.java"); F=src/main/java/io/prestosql/metadata; sed -n 1280,1420p $F/MetadataManager.java; sed -n 14,260p $F/Signature.java; grep -rn "fromQualifiedName\|toQualifiedName\|isAggregationFunction" --include=*.java /testbed | grep -v "^import"
~~~

**Result 4**

~~~
exit code 0, 0.4s
./src/test/java/io/prestosql/operator/scalar/CustomFunctions.java
./src/test/java/io/prestosql/operator/scalar/TestCustomFunctions.java
./target/test-classes/io/prestosql/operator/scalar/CustomFunctions.class
./target/test-classes/io/prestosql/operator/scalar/TestCustomFunctions.class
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
package io.prestosql.operator.scalar;

import io.airlift.slice.Slice;
import io.prestosql.spi.function.LiteralParameters;
import io.prestosql.spi.function.ScalarFunction;
import io.prestosql.spi.function.SqlNullable;
import io.prestosql.spi.function.SqlType;
import io.prestosql.spi.type.StandardTypes;

public final class CustomFunctions
{
    private CustomFunctions() {}

    @ScalarFunction
    @SqlType(StandardTypes.BIGINT)
    public static long customAdd(@SqlType(StandardTypes.BIGINT) long x, @SqlType(StandardTypes.BIGINT) long y)
    {
        return x + y;
    }

    @ScalarFunction("custom_is_null")
    @LiteralParameters("x")
    @SqlType(StandardTypes.BOOLEAN)
    public static boolean customIsNullVarchar(@SqlNullable @SqlType("varchar(x)") Slice slice)
    {
        return slice == null;
    }

    @ScalarFunction("custom_is_null")
    @SqlType(StandardTypes.BOOLEAN)
    public static boolean customIsNullBigint(@SqlNullable @SqlType(StandardTypes.BIGINT) Long value)
    {
        return value == null;
    }
}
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
package io.prestosql.operator.scalar;

import org.testng.annotations.BeforeClass;
import org.testng.annotations.Test;

import static io.prestosql.spi.type.BigintType.BIGINT;
import static io.prestosql.spi.type.BooleanType.BOOLEAN;

public class TestCustomFunctions
        extends AbstractTestFunctions
{
    @BeforeClass
    public void setupClass()
    {
        registerScalar(CustomFunctions.class);
    }

    @Test
    public void testCustomAdd()
    {
        assertFunction("custom_add(123, 456)", BIGINT, 579L);
    }

    @Test
    public void testSliceIsNull()
    {
        assertFunction("custom_is_null(CAST(NULL AS VARCHAR))", BOOLEAN, true);
        assertFunction("custom_is_null('not null')", BOOLEAN, false);
    }

    @Test
    public void testLongIsNull()
    {
        assertFunction("custom_is_null(CAST(NULL AS BIGINT))", BOOLEAN, true);
        assertFunction("custom_is_null(0)", BOOLEAN, false);
    }
}
                    }
                }
                if (!functions.canResolveOperator(BETWEEN, BOOLEAN, ImmutableList.of(type, type, type))) {
                    missingOperators.put(type, BETWEEN);
                }
            }
        }
        // TODO: verify the parametric types too
        if (!missingOperators.isEmpty()) {
            List<String> messages = new ArrayList<>();
            for (Type type : missingOperators.keySet()) {
                messages.add(format("%s missing for %s", missingOperators.get(type), type));
            }
            throw new IllegalStateException(Joiner.on(", ").join(messages));
        }
    }

    //
    // Functions
    //

    @Override
    public void addFunctions(List<? extends SqlFunction> functionInfos)
    {
        functions.addFunctions(functionInfos);
    }

    @Override
    public List<FunctionMetadata> listFunctions()
    {
        return functions.list();
    }

    @Override
    public FunctionInvokerProvider getFunctionInvokerProvider()
    {
        return new FunctionInvokerProvider(this);
    }

    @Override
    public ResolvedFunction resolveFunction(QualifiedName name, List<TypeSignatureProvider> parameterTypes)
    {
        return ResolvedFunction.fromQualifiedName(name)
                .orElseGet(() -> functions.resolveFunction(name, parameterTypes));
    }

    @Override
    public ResolvedFunction resolveOperator(OperatorType operatorType, List<? extends Type> argumentTypes)
            throws OperatorNotFoundException
    {
        return functions.resolveOperator(operatorType, argumentTypes);
    }

    @Override
    public ResolvedFunction getCoercion(OperatorType operatorType, Type fromType, Type toType)
    {
        return functions.getCoercion(operatorType, fromType, toType);
    }

    @Override
    public ResolvedFunction getCoercion(QualifiedName name, Type fromType, Type toType)
    {
        return functions.getCoercion(name, fromType, toType);
    }

    @Override
    public boolean isAggregationFunction(QualifiedName name)
    {
        return functions.isAggregationFunction(name);
    }

    @Override
    public FunctionMetadata getFunctionMetadata(ResolvedFunction resolvedFunction)
    {
        return functions.getFunctionMetadata(resolvedFunction);
    }

    @Override
    public AggregationFunctionMetadata getAggregationFunctionMetadata(ResolvedFunction resolvedFunction)
    {
        return functions.getAggregationFunctionMetadata(resolvedFunction);
    }

    @Override
    public WindowFunctionSupplier getWindowFunctionImplementation(ResolvedFunction resolvedFunction)
    {

...[4732 characters omitted]...
 }

    @JsonProperty
    public TypeSignature getReturnType()
    {
        return returnType;
    }

    @JsonProperty
    public List<TypeSignature> getArgumentTypes()
    {
        return argumentTypes;
    }

    @JsonProperty
    public boolean isVariableArity()
    {
        return variableArity;
    }

    @JsonProperty
    public List<TypeVariableConstraint> getTypeVariableConstraints()
    {
        return typeVariableConstraints;
    }

    @JsonProperty
    public List<LongVariableConstraint> getLongVariableConstraints()
    {
        return longVariableConstraints;
    }

    @Override
    public int hashCode()
    {
        return Objects.hash(name, typeVariableConstraints, longVariableConstraints, returnType, argumentTypes, variableArity);
    }

    @Override
    public boolean equals(Object obj)
    {
        if (this == obj) {
            return true;
        }
        if (!(obj instanceof Signature)) {
            return false;
        }
        Signature other = (Signature) obj;
        return Objects.equals(this.name, other.name) &&
                Objects.equals(this.typeVariableConstraints, other.typeVariableConstraints) &&
                Objects.equals(this.longVariableConstraints, other.longVariableConstraints) &&
                Objects.equals(this.returnType, other.returnType) &&
                Objects.equals(this.argumentTypes, other.argumentTypes) &&
                Objects.equals(this.variableArity, other.variableArity);
    }

    @Override
    public String toString()
    {
        List<String> allConstraints = concat(
                typeVariableConstraints.stream().map(TypeVariableConstraint::toString),
                longVariableConstraints.stream().map(LongVariableConstraint::toString))
                .collect(Collectors.toList());

        return name + (allConstraints.isEmpty() ? "" : "<" + Joiner.on(",").join(allConstraints) + ">") + "(" + Joiner.on(",").join(argumentTypes) + "):" + returnType;
    }

    /*
     * similar to T extends MyClass<?...>, if Java supported varargs wildcards
     */
    public static TypeVariableConstraint withVariadicBound(String name, String variadicBound)
    {
        return new TypeVariableConstraint(name, false, false, variadicBound, ImmutableSet.of(), ImmutableSet.of());
    }

    public static TypeVariableConstraint comparableWithVariadicBound(String name, String variadicBound)
    {
        return new TypeVariableConstraint(name, true, false, variadicBound, ImmutableSet.of(), ImmutableSet.of());
    }

    public static TypeVariableConstraint typeVariable(String name)
    {
        return new TypeVariableConstraint(name, false, false, null, ImmutableSet.of(), ImmutableSet.of());
    }

    public static TypeVariableConstraint comparableTypeParameter(String name)
    {
        return new TypeVariableConstraint(name, true, false, null, ImmutableSet.of(), ImmutableSet.of());
    }

    public static TypeVariableConstraint orderableWithVariadicBound(String name, String variadicBound)
    {
        return new TypeVariableConstraint(name, false, true, variadicBound, ImmutableSet.of(), ImmutableSet.of());
    }

    public static TypeVariableConstraint orderableTypeParameter(String name)
    {
        return new TypeVariableConstraint(name, false, true, null, ImmutableSet.of(), ImmutableSet.of());
    }

    public static TypeVariableConstraint castableToTypeParameter(String name, TypeSignature... toType)
    {
        return new TypeVariableConstraint(name, false, false, null, ImmutableSet.copyOf(toType), ImmutableSet.of());
    }

    public static TypeVariableConstraint castableToTypeParameter(String name, Set<TypeSignature> toType)
    {
        return new TypeVariableConstraint(name, false, false, null, toType, ImmutableSet.of());
    }

    public static TypeVariableConstraint castableFromTypeParameter(String name, TypeSignature... toType)
    {
        return new TypeVariableConstraint(name, false, false, null, ImmutableSet.of(), ImmutableSet.copyOf(toType));
    }

    public static TypeVariableConstraint castableFromTypeParameter(String name, Set<TypeSignature> toType)
    {
        return new TypeVariableConstraint(name, false, false, null, ImmutableSet.of(), toType);
    }

    public static LongVariableConstraint longVariableExpression(String variable, String expression)
    {
        return new LongVariableConstraint(variable, expression);
    }

    public static SignatureBuilder builder()
    {
        return new SignatureBuilder();
    }
}
/testbed/presto-main/src/main/java/io/prestosql/metadata/MetadataManager.java:1322:        return ResolvedFunction.fromQualifiedName(name)
/testbed/presto-main/src/main/java/io/prestosql/metadata/MetadataManager.java:1346:    public boolean isAggregationFunction(QualifiedName name)
/testbed/presto-main/src/main/java/io/prestosql/metadata/MetadataManager.java:1348:        return functions.isAggregationFunction(name);
/testbed/presto-main/src/main/java/io/prestosql/metadata/FunctionRegistry.java:692:    public boolean isAggregationFunction(QualifiedName name)
/testbed/presto-main/src/main/java/io/prestosql/metadata/Metadata.java:450:    boolean isAggregationFunction(QualifiedName name);
/testbed/presto-main/src/main/java/io/prestosql/metadata/ResolvedFunction.java:64:    public QualifiedName toQualifiedName()
/testbed/presto-main/src/main/java/io/prestosql/metadata/ResolvedFunction.java:69:    public static Optional<ResolvedFunction> fromQualifiedName(QualifiedName name)
/testbed/presto-main/src/main/java/io/prestosql/sql/rewrite/ShowQueriesRewrite.java:506:                    throw new PrestoException(errorCode, format("Property %s for %s cannot have a null value", propertyName, toQualifiedName(objectName, columnName)));
/testbed/presto-main/src/main/java/io/prestosql/sql/rewrite/ShowQueriesRewrite.java:514:                            toQualifiedName(objectName, columnName),
/testbed/presto-main/src/main/java/io/prestosql/sql/rewrite/ShowQueriesRewrite.java:528:        private static String toQualifiedName(Object objectName, Optional<String> columnName)
/testbed/presto-main/src/main/java/io/prestosql/sql/DynamicFilters.java:90:        boolean isDynamicFilterFunction = ResolvedFunction.fromQualifiedName(functionCall.getName())
/testbed/presto-main/src/main/java/io/prestosql/sql/planner/DeterminismEvaluator.java:39:                    ResolvedFunction resolvedFunction = ResolvedFunction.fromQualifiedName(functionCall.getName())
/testbed/presto-main/src/main/java/io/prestosql/sql/planner/FunctionCallBuilder.java:135:                metadata.resolveFunction(name, TypeSignatureProvider.fromTypeSignatures(argumentTypes)).toQualifiedName(),
/testbed/presto-main/src/main/java/io/prestosql/sql/planner/optimizations/IndexJoinOptimizer.java:360:                    .allMatch(metadata::isAggregationFunction)) {
/testbed/presto-main/src/main/java/io/prestosql/sql/planner/LocalExecutionPlanner.java:1730:            String functionName = ResolvedFunction.fromQualifiedName(functionCall.getName())
/testbed/presto-main/src/main/java/io/prestosql/sql/planner/sanity/AllFunctionsResolved.java:54:            checkArgument(ResolvedFunction.fromQualifiedName(node.getName()).isPresent(), "Function call has not been resolved: %s", node);
/testbed/presto-main/src/main/java/io/prestosql/sql/planner/SymbolAllocator.java:114:            nameHint = ResolvedFunction.fromQualifiedName(functionCall.getName())
/testbed/presto-main/src/main/java/io/prestosql/sql/planner/planprinter/PlanPrinter.java:1336:                return ResolvedFunction.fromQualifiedName(node.getName())
/testbed/presto-main/src/main/java/io/prestosql/sql/planner/LiteralEncoder.java:252:                .setName(resolvedFunction.toQualifiedName())
/testbed/presto-main/src/main/java/io/prestosql/sql/planner/ResolvedFunctionCallRewriter.java:56:                    resolvedFunction.toQualifiedName(),
/testbed/presto-main/src/main/java/io/prestosql/sql/planner/iterative/rule/ExpressionRewriteRuleSet.java:173:                        ResolvedFunction.fromQualifiedName(call.getName())
/testbed/presto-main/src/main/java/io/prestosql/sql/planner/iterative/rule/RewriteSpatialPartitioningAggregation.java:153:        return ResolvedFunction.fromQualifiedName(functionCall.getName())
/testbed/presto-main/src/main/java/io/prestosql/sql/planner/ExpressionInterpreter.java:915:            ResolvedFunction resolvedFunction = ResolvedFunction.fromQualifiedName(node.getName())
/testbed/presto-main/src/main/java/io/prestosql/sql/planner/TranslationMap.java:230:                        resolvedFunction.toQualifiedName(),
/testbed/presto-main/src/main/java/io/prestosql/sql/relational/SqlToRowExpressionTranslator.java:329:            ResolvedFunction resolvedFunction = ResolvedFunction.fromQualifiedName(node.getName())
/testbed/presto-main/src/main/java/io/prestosql/sql/analyzer/AggregationAnalyzer.java:314:            if (metadata.isAggregationFunction(node.getName())) {
/testbed/presto-main/src/main/java/io/prestosql/sql/analyzer/ExpressionTreeUtils.java:58:        return ((metadata.isAggregationFunction(functionCall.getName()) || functionCall.getFilter().isPresent())
/testbed/presto-main/src/main/java/io/prestosql/util/SpatialJoinUtils.java:115:        return ResolvedFunction.fromQualifiedName(functionCall.getName())
/testbed/presto-main/src/test/java/io/prestosql/metadata/AbstractMockMetadata.java:591:    public boolean isAggregationFunction(QualifiedName name)
/testbed/presto-main/src/test/java/io/prestosql/sql/planner/TestEffectivePredicateExtractor.java:591:                                ImmutableList.of(bigintLiteral(1), new FunctionCall(rand.toQualifiedName(), ImmutableList.of())))),
/testbed/presto-main/src/test/java/io/prestosql/sql/ExpressionTestUtils.java:57:        return ResolvedFunction.fromQualifiedName(actual.getName())
/testbed/presto-main/src/test/java/io/prestosql/sql/ExpressionTestUtils.java:117:                        resolvedFunction.toQualifiedName(),

~~~

#### 5. bash

~~~
cd /testbed; git log --oneline -8 -- presto-main/src/main/java/io/prestosql/metadata/FunctionRegistry.java presto-main/src/main/java/io/prestosql/metadata/ResolvedFunction.java; grep -rnE "identity.function|default\.[a-z]+\"" --include=*.java presto-main/src | head; grep -rn "getSignature().getName()" --include=*.java presto-*/src/main | head -60; grep -rniE "alias" presto-docs/src/main/sphinx/develop/functions.rst; ls ~/.m2 presto-main/target presto-parser/target 2>&1 | head -30
~~~

**Result 5**

~~~
exit code 0, 0.4s
5bd872a968 Remove use of TypeSignature from OperatorNotFoundException
ee981837f4 Make lambda brace placement consistent
f7c1f5ad53 Add aggregation function metadata
a6eb5bb8fb Move Signature kind to FunctionMetadata
174e822346 Change function resolution to use FunctionMetadata nullability
77428a5042 Add nullability to FunctionMetadata
72b70c53ff Add function metadata
15f41be5b7 Move type signature parser to engine
presto-main/src/main/java/io/prestosql/operator/aggregation/minmaxby/AbstractMinMaxBy.java:170:        String name = getFunctionMetadata().getSignature().getName();
presto-main/src/main/java/io/prestosql/operator/aggregation/AbstractMinMaxNAggregationFunction.java:114:        String name = getFunctionMetadata().getSignature().getName();
presto-main/src/main/java/io/prestosql/operator/aggregation/ReduceAggregationFunction.java:148:        String name = getFunctionMetadata().getSignature().getName();
presto-main/src/main/java/io/prestosql/operator/aggregation/AbstractMinMaxAggregationFunction.java:158:        String name = getFunctionMetadata().getSignature().getName();
presto-main/src/main/java/io/prestosql/operator/scalar/MapTransformKeyFunction.java:190:                constantString(MAP_TRANSFORM_KEY_FUNCTION.getFunctionMetadata().getSignature().getName()))));
presto-main/src/main/java/io/prestosql/operator/scalar/RowIndeterminateOperator.java:142:                        .condition(invokeFunction(scope, cachedInstanceBinder, resolvedFunction.getSignature().getName(), function, element))
presto-main/src/main/java/io/prestosql/operator/scalar/RowToRowCast.java:161:            BytecodeExpression toElement = invokeFunction(scope, cachedInstanceBinder, resolvedFunction.getSignature().getName(), function, fromElement);
presto-main/src/main/java/io/prestosql/operator/scalar/AbstractGreatestLeast.java:107:        MethodHandle methodHandle = methodHandle(clazz, getFunctionMetadata().getSignature().getName(), javaTypes.toArray(new Class<?>[javaTypes.size()]));
presto-main/src/main/java/io/prestosql/metadata/FunctionRegistry.java:678:            checkArgument(!functionMetadata.getSignature().getName().contains("|"), "Function name can not contain '|' character: %s", functionMetadata.getSignature());
presto-main/src/main/java/io/prestosql/metadata/FunctionRegistry.java:1155:                    .forEach(functionMetadata -> functionsByName.put(QualifiedName.of(functionMetadata.getSignature().getName()), functionMetadata));
presto-main/src/main/java/io/prestosql/sql/rewrite/ShowQueriesRewrite.java:540:                            new StringLiteral(function.getSignature().getName()),
presto-main/src/main/java/io/prestosql/sql/planner/plan/StatisticAggregations.java:70:            Symbol partialSymbol = symbolAllocator.newSymbol(resolvedFunction.getSignature().getName(), intermediateType);
presto-main/src/main/java/io/prestosql/sql/planner/optimizations/MetadataQueryOptimizer.java:108:                if (!ALLOWED_FUNCTIONS.contains(aggregation.getResolvedFunction().getSignature().getName()) && !aggregation.isDistinct()) {
presto-main/src/main/java/io/prestosql/sql/planner/optimizations/OptimizeMixedDistinctAggregations.java:179:                    String signatureName = aggregation.getResolvedFunction().getSignature().getName();
presto-main/src/main/java/io/prestosql/sql/planner/optimizations/ExpressionEquivalence.java:131:            String callName = call.getResolvedFunction().getSignature().getName();
presto-main/src/main/java/io/prestosql/sql/planner/planprinter/PlanPrinter.java:618:                        function.getResolvedFunction().getSignature().getName(),
presto-main/src/main/java/io/prestosql/sql/planner/planprinter/PlanPrinter.java:1305:        if (aggregation.getArguments().isEmpty() && "count".equalsIgnoreCase(aggregation.getResolvedFunction().getSignature().getName())) {
presto-main/src/main/java/io/prestosql/sql/planner/planprinter/PlanPrinter.java:1312:        builder.append(aggregation.getResolvedFunction().getSignature().getName())
presto-main/src/main/java/io/prestosql/sql/planner/planprinter/PlanPrinter.java:1339:                                QualifiedName.of(function.getSignature().getName()),
presto-main/src/main/java/io/prestosql/sql/planner/iterative/rule/PushPartialAggregationThroughExchange.java:207:            Symbol intermediateSymbol = context.getSymbolAllocator().newSymbol(resolvedFunction.getSignature().getName(), intermediateType);
presto-main/src/main/java/io/prestosql/sql/planner/iterative/rule/PushAggregationThroughOuterJoin.java:314:            Symbol overNullSymbol = symbolAllocator.newSymbol(overNullAggregation.getResolvedFunction().getSignature().getName(), symbolAllocator.getTypes().get(aggregationSymbol));
presto-main/src/main/java/io/prestosql/sql/planner/iterative/rule/ExpressionRewriteRuleSet.java:159:                                QualifiedName.of(aggregation.getResolvedFunction().getSignature().getName()),
presto-main/src/main/java/io/prestosql/sql/planner/iterative/rule/ExpressionRewriteRuleSet.java:178:                                .equals(QualifiedName.of(aggregation.getResolvedFunction().getSignature().getName())),
presto-main/src/main/java/io/prestosql/sql/planner/iterative/rule/RewriteSpatialPartitioningAggregation.java:80:                .anyMatch(aggregation -> aggregation.getResolvedFunction().getSignature().getName().equals(NAME) && aggregation.getArguments().size() == 1);
presto-main/src/main/java/io/prestosql/sql/planner/iterative/rule/RewriteSpatialPartitioningAggregation.java:100:            String name = aggregation.getResolvedFunction().getSignature().getName();
presto-main/src/main/java/io/prestosql/sql/planner/ExpressionInterpreter.java:929:                    resolvedFunction.getSignature().getName().equals("fail"))) {
presto-main/src/main/java/io/prestosql/sql/relational/optimizer/ExpressionOptimizer.java:91:            if (call.getResolvedFunction().getSignature().getName().equals(mangleOperatorName(CAST))) {
presto-main/src/main/java/io/prestosql/sql/relational/optimizer/ExpressionOptimizer.java:215:                if (innerCall.getResolvedFunction().getSignature().getName().equals("json_parse")) {
presto-main/src/main/java/io/prestosql/sql/relational/CallExpression.java:63:        return resolvedFunction.getSignature().getName() + "(" + Joiner.on(", ").join(arguments) + ")";
presto-main/src/main/java/io/prestosql/sql/analyzer/ExpressionAnalyzer.java:908:            if (function.getSignature().getName().equalsIgnoreCase(ARRAY_CONSTRUCTOR)) {
presto-main/src/main/java/io/prestosql/sql/analyzer/ExpressionAnalyzer.java:912:                    throw semanticException(TOO_MANY_ARGUMENTS, node, "Too many arguments for array constructor", function.getSignature().getName());
presto-main/src/main/java/io/prestosql/sql/analyzer/ExpressionAnalyzer.java:916:                throw semanticException(TOO_MANY_ARGUMENTS, node, "Too many arguments for function call %s()", function.getSignature().getName());
presto-main/src/main/java/io/prestosql/sql/analyzer/WindowFunctionValidator.java:43:            throw semanticException(MISSING_OVER, functionCall, "Window function %s requires an OVER clause", resolvedFunction.getSignature().getName());
presto-main/src/main/java/io/prestosql/sql/gen/InCodeGenerator.java:344:                    resolvedEqualsFunction.getSignature().getName(),
presto-main/src/main/java/io/prestosql/sql/gen/FunctionCallCodeGenerator.java:52:                resolvedFunction.getSignature().getName(),
presto-main/src/main/java/io/prestosql/sql/gen/NullIfCodeGenerator.java:67:                resolvedEqualsFunction.getSignature().getName(),
presto-main/src/main/java/io/prestosql/sql/gen/NullIfCodeGenerator.java:108:                function.getSignature().getName(),
presto-main/src/main/java/io/prestosql/sql/gen/SwitchCodeGenerator.java:125:                    equalsFunction.getSignature().getName(),
/root/.m2:
repository

presto-main/target:
classes
generated-sources
generated-test-sources
maven-status
surefire-reports
test-classes

presto-parser/target:
classes
generated-sources
generated-test-sources
maven-status
test-classes

~~~

#### 6. bash

~~~
cd /testbed/presto-main/src/main/java/io/prestosql; cat sql/gen/BytecodeUtils.java | sed -n 14,420p; cat util/CompilerUtils.java | sed -n 30,120p
~~~

**Result 6**

~~~
exit code 0, 0.2s
package io.prestosql.sql.gen;

import com.google.common.base.Joiner;
import com.google.common.collect.ImmutableList;
import com.google.common.collect.Lists;
import com.google.common.primitives.Primitives;
import io.airlift.bytecode.BytecodeBlock;
import io.airlift.bytecode.BytecodeNode;
import io.airlift.bytecode.Scope;
import io.airlift.bytecode.Variable;
import io.airlift.bytecode.control.IfStatement;
import io.airlift.bytecode.expression.BytecodeExpression;
import io.airlift.bytecode.instruction.LabelNode;
import io.airlift.slice.Slice;
import io.prestosql.metadata.Signature;
import io.prestosql.operator.scalar.ScalarFunctionImplementation;
import io.prestosql.operator.scalar.ScalarFunctionImplementation.ArgumentProperty;
import io.prestosql.operator.scalar.ScalarFunctionImplementation.NullConvention;
import io.prestosql.operator.scalar.ScalarFunctionImplementation.ScalarImplementationChoice;
import io.prestosql.spi.block.BlockBuilder;
import io.prestosql.spi.connector.ConnectorSession;
import io.prestosql.spi.type.Type;
import io.prestosql.sql.gen.InputReferenceCompiler.InputReferenceNode;

import java.lang.invoke.MethodHandles;
import java.lang.invoke.MethodType;
import java.util.ArrayList;
import java.util.List;
import java.util.Optional;

import static com.google.common.base.Preconditions.checkArgument;
import static com.google.common.base.Preconditions.checkState;
import static io.airlift.bytecode.OpCode.NOP;
import static io.airlift.bytecode.expression.BytecodeExpressions.constantFalse;
import static io.airlift.bytecode.expression.BytecodeExpressions.constantTrue;
import static io.airlift.bytecode.expression.BytecodeExpressions.invokeDynamic;
import static io.prestosql.operator.scalar.ScalarFunctionImplementation.ArgumentType.VALUE_TYPE;
import static io.prestosql.sql.gen.Bootstrap.BOOTSTRAP_METHOD;
import static java.lang.String.format;

public final class BytecodeUtils
{
    private BytecodeUtils() {}

    public static BytecodeNode ifWasNullPopAndGoto(Scope scope, LabelNode label, Class<?> returnType, Class<?>... stackArgsToPop)
    {
        return handleNullValue(scope, label, returnType, ImmutableList.copyOf(stackArgsToPop), false);
    }

    public static BytecodeNode ifWasNullPopAndGoto(Scope scope, LabelNode label, Class<?> returnType, Iterable<? extends Class<?>> stackArgsToPop)
    {
        return handleNullValue(scope, label, returnType, ImmutableList.copyOf(stackArgsToPop), false);
    }

    public static BytecodeNode ifWasNullClearPopAndGoto(Scope scope, LabelNode label, Class<?> returnType, Class<?>... stackArgsToPop)
    {
        return handleNullValue(scope, label, returnType, ImmutableList.copyOf(stackArgsToPop), true);
    }

    public static BytecodeNode handleNullValue(
            Scope scope,
            LabelNode label,
            Class<?> returnType,
            List<Class<?>> stackArgsToPop,
            boolean clearNullFlag)
    {
        Variable wasNull = scope.getVariable("wasNull");

        BytecodeBlock nullCheck = new BytecodeBlock()
                .setDescription("ifWasNullGoto")
                .append(wasNull);

        String clearComment = null;
        if (clearNullFlag) {
            nullCheck.append(wasNull.set(constantFalse()));
            clearComment = "clear wasNull";
        }

        BytecodeBlock isNull = new BytecodeBlock();
        for (Class<?> parameterType : stackArgsToPop) {
            isNull.pop(parameterType);
        }

        isNull.pushJavaDefault(returnType);
        String loadDefaultComment;
        loadDefaultComment = format("loadJavaDefault(%s)", returnType.getName());

        isNull.gotoLabel(label);

        String popComment = null;
        if (!stackArgsToPop.isEmpty()) {
            popComment = format("pop(%s)", Joiner.on(", ").join(stackArgsToPop));
        }

        return new IfStatement("if wasNull then %s", Joiner.on(", ").skipNulls().join(clearComment, popComment, loadDefaultComment, "goto " + label.getLabel()))
                .condition(nullCheck)
                .ifTrue(isNull);
    }

    public static BytecodeNode boxPrimitive(Class<?> type)
    {
        BytecodeBlock block = new BytecodeBlock().comment("box primitive");
        if (type == long.class) {
            return block.invokeStatic(Long.class, "valueOf", Long.class, long.class);
        }
        if (type == double.class) {
            return block.invokeStatic(Double.class, "valueOf", Double.class, double.class);
        }
        if (type == boolean.class) {
            return block.invokeStatic(Boolean.class, "valueOf", Boolean.class, boolean.class);
        }
        if (type.isPrimitive()) {
            throw new UnsupportedOperationException("not yet implemented: " + type);
        }

        return NOP;
    }

    public static BytecodeNode unboxPrimitive(Class<?> unboxedType)
    {
        BytecodeBlock block = new BytecodeBlock().comment("unbox primitive");
        if (unboxedType == long.class) {
            return block.invokeVirtual(Long.class, "longValue", long.class);
        }
        if (unboxedType == double.class) {
            return block.invokeVirtual(Double.class, "doubleValue", double.class);
        }
        if (unboxedType == boolean.class) {
            return block.invokeVirtual(Boolean.class, "booleanValue", boolean.class);
        }
        throw new UnsupportedOperationException("not yet implemented: " + unboxedType);
    }

    public static BytecodeExpression loadConstant(CallSiteBinder callSiteBinder, Object constant, Class<?> type)
    {
        Binding binding = callSiteBinder.bind(MethodHandles.constant(type, constant));
        return loadConstant(binding);
    }

    public static BytecodeExpression loadConstant(Binding binding)
    {
        return invokeDynamic(
                BOOTSTRAP_METHOD,
                ImmutableList.of(binding.getBindingId()),
                "constant_" + binding.getBindingId(),
                binding.getType().returnType());
    }

    public static Bytec
...[2144 characters omitted]...
pes.add(type);
            if (bestChoice.getInstanceFactory().isPresent() && !boundInstance) {
                checkState(type.equals(bestChoice.getInstanceFactory().get().type().returnType()), "Mismatched type for instance parameter");
                block.append(instance.get());
                boundInstance = true;
            }
            else if (type == ConnectorSession.class) {
                block.append(scope.getVariable("session"));
            }
            else {
                ArgumentProperty argumentProperty = bestChoice.getArgumentProperty(realParameterIndex);
                switch (argumentProperty.getArgumentType()) {
                    case VALUE_TYPE:
                        // Apply null convention for value type argument
                        switch (argumentProperty.getNullConvention()) {
                            case RETURN_NULL_ON_NULL:
                                block.append(arguments.get(realParameterIndex));
                                checkArgument(!Primitives.isWrapperType(type), "Non-nullable argument must not be primitive wrapper type");
                                block.append(ifWasNullPopAndGoto(scope, end, unboxedReturnType, Lists.reverse(stackTypes)));
                                break;
                            case USE_NULL_FLAG:
                                block.append(arguments.get(realParameterIndex));
                                block.append(scope.getVariable("wasNull"));
                                block.append(scope.getVariable("wasNull").set(constantFalse()));
                                stackTypes.add(boolean.class);
                                currentParameterIndex++;
                                break;
                            case USE_BOXED_TYPE:
                                block.append(arguments.get(realParameterIndex));
                                block.append(boxPrimitiveIfNecessary(scope, type));
                                block.append(scope.getVariable("wasNull").set(constantFalse()));
                                break;
                            case BLOCK_AND_POSITION:
                                InputReferenceNode inputReferenceNode = (InputReferenceNode) arguments.get(realParameterIndex);
                                block.append(inputReferenceNode.produceBlockAndPosition());
                                stackTypes.add(int.class);
                                currentParameterIndex++;
                                break;
                            default:
                                throw new UnsupportedOperationException(format("Unsupported null convention: %s", argumentProperty.getNullConvention()));
                        }
                        break;
                    case FUNCTION_TYPE:
                        block.append(arguments.get(realParameterIndex));
                        break;
                    default:
                        throw new UnsupportedOperationException(format("Unsupported argument type: %s", argumentProperty.getArgumentType()));
                }
                realParameterIndex++;
            }
            currentParameterIndex++;
        }
        block.append(invoke(binding, name));

        if (function.isNullable()) {
            block.append(unboxPrimitiveIfNecessary(scope, returnType));
        }
        block.visitLabel(end);

        return block;
    }

    public static BytecodeBlock unboxPrimitiveIfNecessary(Scope scope, Class<?> boxedType)
    {
        BytecodeBlock block = new BytecodeBlock();
        LabelNode end = new LabelNode("end");
        Class<?> unboxedType = Primitives.unwrap(boxedType);
        Variable wasNull = scope.getVariable("wasNull");

        if (unboxedType.isPrimitive()) {
            LabelNode notNull = new LabelNode("notNull");
            block.dup(boxedType)
                    .ifNotNullGoto(notNull)
                    .append(wasNull.set(constantTrue()))
                    .comment("swap boxed null with unboxed default")
                    .pop(boxedType)
                    .pushJavaDefault(unboxedType)
                    .gotoLabel(end)
                    .visitLabel(notNull)
                    .append(unboxPrimitive(unboxedType));
        }
        else {
            block.dup(boxedType)
                    .ifNotNullGoto(end)
                    .append(wasNull.set(constantTrue()));
        }
        block.visitLabel(end);

        return block;
    }

    public static BytecodeNode boxPrimitiveIfNecessary(Scope scope, Class<?> type)
    {
        checkArgument(!type.isPrimitive(), "cannot box into primitive type");
        if (!Primitives.isWrapperType(type)) {
            return NOP;
        }
        BytecodeBlock notNull = new BytecodeBlock().comment("box primitive");
        Class<?> expectedCurrentStackType;
        if (type == Long.class) {
            notNull.invokeStatic(Long.class, "valueOf", Long.class, long.class);
            expectedCurrentStackType = long.class;
        }
        else if (type == Double.class) {
            notNull.invokeStatic(Double.class, "valueOf", Double.class, double.class);
            expectedCurrentStackType = double.class;
        }
        else if (type == Boolean.class) {
            notNull.invokeStatic(Boolean.class, "valueOf", Boolean.class, boolean.class);
            expectedCurrentStackType = boolean.class;
        }
        else {
            throw new UnsupportedOperationException("not yet implemented: " + type);
        }

        BytecodeBlock condition = new BytecodeBlock().append(scope.getVariable("wasNull"));

        BytecodeBlock wasNull = new BytecodeBlock()
                .pop(expectedCurrentStackType)
                .pushNull()
                .checkCast(type);

        return new IfStatement()
                .condition(condition)
                .ifTrue(wasNull)
                .ifFalse(notNull);
    }

    public static BytecodeExpression invoke(Binding binding, String name)
    {
        return invokeDynamic(BOOTSTRAP_METHOD, ImmutableList.of(binding.getBindingId()), name, binding.getType());
    }

    public static BytecodeExpression invoke(Binding binding, Signature signature)
    {
        return invoke(binding, signature.getName());
    }

    public static BytecodeNode generateWrite(CallSiteBinder callSiteBinder, Scope scope, Variable wasNullVariable, Type type)
    {
        Class<?> valueJavaType = type.getJavaType();
        if (!valueJavaType.isPrimitive() && valueJavaType != Slice.class) {
            valueJavaType = Object.class;
        }
        String methodName = "write" + Primitives.wrap(valueJavaType).getSimpleName();

        // the stack contains [output, value]

        // We should be able to insert the code to get the output variable and compute the value
        // at the right place instead of assuming they are in the stack. We should also not need to
        // use temp variables to re-shuffle the stack to the right shape before Type.writeXXX is called
        // Unfortunately, because of the assumptions made by try_cast, we can't get around it yet.
        // TODO: clean up once try_cast is fixed
        Variable tempValue = scope.createTempVariable(valueJavaType);
        Variable tempOutput = scope.createTempVariable(BlockBuilder.class);
        return new BytecodeBlock()
                .comment("if (wasNull)")
                .append(new IfStatement()
                        .condition(wasNullVariable)
                        .ifTrue(new BytecodeBlock()
                                .comment("output.appendNull();")
                                .pop(valueJavaType)
                                .invokeInterface(BlockBuilder.class, "appendNull", BlockBuilder.class)
                                .pop())
                        .ifFalse(new BytecodeBlock()
                                .comment("%s.%s(output, %s)", type.getTypeSignature(), methodName, valueJavaType.getSimpleName())
                                .putVariable(tempValue)
                                .putVariable(tempOutput)
                                .append(loadConstant(callSiteBinder.bind(type, Type.class)))
                                .getVariable(tempOutput)
                                .getVariable(tempValue)
                                .invokeInterface(Type.class, methodName, void.class, BlockBuilder.class, valueJavaType)));
    }
}
import static io.airlift.bytecode.ParameterizedType.typeFromJavaClassName;
import static java.time.ZoneOffset.UTC;

public final class CompilerUtils
{
    private static final Logger log = Logger.get(CompilerUtils.class);

    private static final AtomicLong CLASS_ID = new AtomicLong();
    private static final DateTimeFormatter TIMESTAMP_FORMAT = DateTimeFormatter.ofPattern("YYYYMMdd_HHmmss");

    private CompilerUtils() {}

    public static ParameterizedType makeClassName(String baseName, Optional<String> suffix)
    {
        String className = baseName
                + "_" + suffix.orElseGet(() -> Instant.now().atZone(UTC).format(TIMESTAMP_FORMAT))
                + "_" + CLASS_ID.incrementAndGet();
        return typeFromJavaClassName("io.prestosql.$gen." + toJavaIdentifierString(className));
    }

    public static ParameterizedType makeClassName(String baseName)
    {
        return makeClassName(baseName, Optional.empty());
    }

    public static <T> Class<? extends T> defineClass(ClassDefinition classDefinition, Class<T> superType, Map<Long, MethodHandle> callSiteBindings, ClassLoader parentClassLoader)
    {
        return defineClass(classDefinition, superType, new DynamicClassLoader(parentClassLoader, callSiteBindings));
    }

    public static <T> Class<? extends T> defineClass(ClassDefinition classDefinition, Class<T> superType, DynamicClassLoader classLoader)
    {
        log.debug("Defining class: %s", classDefinition.getName());
        return classGenerator(classLoader).defineClass(classDefinition, superType);
    }
}

~~~

#### 7. bash

~~~
cd /testbed/presto-main/src/main/java/io/prestosql; grep -rn "\.bind(\|makeClassName(\|invokeFunction(\|generateInvocation(\|generateCall(" --include=*.java . ; sed -n 60,170p sql/planner/SymbolAllocator.java; grep -rn "callSiteBinder.bind\|invokeDynamic(" --include=*.java . | head -60
~~~

**Result 7**

~~~
exit code 0, 0.3s
./version/EmbedVersion.java:61:                makeClassName(baseClassName(serverConfig)),
./connector/system/SystemConnectorModule.java:75:        binder.bind(KillQueryProcedure.class).in(Scopes.SINGLETON);
./connector/system/SystemConnectorModule.java:77:        binder.bind(GlobalSystemConnectorFactory.class).in(Scopes.SINGLETON);
./connector/system/SystemConnectorModule.java:78:        binder.bind(SystemConnectorRegistrar.class).asEagerSingleton();
./security/AccessControlModule.java:33:        binder.bind(AccessControlManager.class).in(Scopes.SINGLETON);
./failuredetector/FailureDetectorModule.java:36:        binder.bind(HeartbeatFailureDetector.class).in(Scopes.SINGLETON);
./failuredetector/FailureDetectorModule.java:38:        binder.bind(FailureDetector.class)
./operator/aggregation/AccumulatorCompiler.java:112:                makeClassName(metadata.getName() + accumulatorInterface.getSimpleName()),
./operator/aggregation/AccumulatorCompiler.java:358:        Binding binding = callSiteBinder.bind(inputFunction);
./operator/aggregation/AccumulatorCompiler.java:624:        block.append(invoke(callSiteBinder.bind(inputFunction), "input"));
./operator/aggregation/AccumulatorCompiler.java:749:        loopBody.append(invoke(callSiteBinder.bind(combineFunction), "combine"));
./operator/aggregation/AccumulatorCompiler.java:919:        body.append(invoke(callSiteBinder.bind(outputFunction), "output"));
./operator/aggregation/AccumulatorCompiler.java:950:        body.append(invoke(callSiteBinder.bind(outputFunction), "output"));
./operator/aggregation/minmaxby/AbstractMinMaxBy.java:160:                makeClassName("processMaxOrMinBy"),
./operator/aggregation/state/StateCompiler.java:157:                makeClassName(clazz.getSimpleName() + "Serializer"),
./operator/aggregation/state/StateCompiler.java:365:                makeClassName(clazz.getSimpleName() + "Factory"),
./operator/aggregation/state/StateCompiler.java:412:                makeClassName("Single" + clazz.getSimpleName()),
./operator/aggregation/state/StateCompiler.java:462:                makeClassName("Grouped" + clazz.getSimpleName()),
./operator/aggregation/LazyAccumulatorFactoryBinder.java:58:        return binder.get().bind(argumentChannels, maskChannel, sourceTypes, orderByChannels, orderings, pagesIndexFactory, distinct, joinCompiler, lambdaProviders, session);
./operator/aggregation/InternalAggregationFunction.java:132:        return factory.bind(
./operator/aggregation/InternalAggregationFunction.java:157:        return factory.bind(inputChannels, maskChannel, sourceTypes, orderByChannels, orderings, pagesIndexFactory, distinct, joinCompiler, lambdaProviders, session);
./operator/scalar/MapTransformKeyFunction.java:148:                makeClassName("MapTransformKey"),
./operator/scalar/ArrayToArrayCast.java:96:                makeClassName(Joiner.on("$").join("ArrayCast", elementCastSignature.getArgumentTypes().get(0), elementCastSignature.getReturnType())),
./operator/scalar/RowIndeterminateOperator.java:93:                makeClassName("RowIndeterminateOperator"),
./operator/scalar/RowIndeterminateOperator.java:142:                        .condition(invokeFunction(scope, cachedInstanceBinder, resolvedFunction.getSignature().getName(), function, element))
./operator/scalar/ConcatFunction.java:114:                makeClassName(type.getBase() + "_concat" + arity + "ScalarFunction"),
./operator/scalar/ArrayConstructor.java:136:                makeClassName(Joiner.on("").join(stackTypeNames) + "ArrayConstructor"),
./operator/scalar/MapFilterFunction.java:139:                makeClassName("MapFilter"),
./operator/scalar/RowToRowCast.java:118:                makeClassName(Joiner.on("$").join("RowCast", BaseEncoding.base16().encode(md5Suffix))),
./operator/scalar/RowToRowCast.java:161:            BytecodeExpression toElement = invokeFunction(scope, cachedInstanceBinder, resolvedFunction.getSignature().getName(), function, fromElement);
./operator/scalar/MapTransformValueFunction.java:143:                makeClassName("MapTransformValue"),
./operator/scalar/AbstractGreatestLeast.java:133:                makeClassName(javaTypeName + "$" + signature.getName()),
./operator/scalar/AbstractGreatestLeast.java:156:                body.append(invoke(binder.bind(CHECK_NOT_NAN.bindTo(signature.getName())), "checkNotNaN"));
./operator/scalar/AbstractGreatestLeast.java:169:                            .append(invoke(binder.bind(compareMethod), "compare")))
./operator/scalar/ArrayTransformFunction.java:122:                makeClassName("ArrayTransform"),
./operator/window/AggregateWindowFunction.java:47:        this.accumulatorFactory = function.bind(createArgs(function), Optional.empty());
./execution/scheduler/UniformNodeSelectorModule.java:26:        binder.bind(NodeSelectorFactory.class).to(UniformNodeSelectorFactory.class).in(Scopes.SINGLETON);
./execution/scheduler/TopologyAwareNodeSelectorModule.java:34:        binder.bind(TopologyAwareNodeSelectorFactory.class).in(Scopes.SINGLETON);
./execution/scheduler/TopologyAwareNodeSelectorModule.java:35:        binder.bind(NodeSelectorFactory.class).to(TopologyAwareNodeSelectorFactory.class).in(Scopes.SINGLETON);
./execution/scheduler/TopologyAwareNodeSelectorModule.java:36:        binder.bind(NodeSchedulerExporter.class).in(Scopes.SINGLETON);
./execution/scheduler/TopologyAwareNodeSelectorModule.java:44:                binder -> binder.bind(NetworkTopology.class).to(FlatNetworkTopology.class).in(Scopes.SINGLETON)));
./execution/scheduler/TopologyAwareNodeSelectorModule.java:51:                    binder.bind(NetworkTopology.class).to(FileBasedNetworkTopology.class).in(Scopes.SINGLETON);
./metadata/HandleJsonModule.java:36:        binder.bind(HandleResolver.class).in(Scopes.SINGLETON);
./metadata/FunctionRegistry.java:784:                    .bind(actualParameters)
./sql/planner/LocalExecutionPlanner.java:2663:            return internalAggregationFunction.bind(
./sql/gen/InCodeGenerator.jav
...[15244 characters omitted]...
PageSourceProvider.class).to(PageSourceManager.class).in(Scopes.SINGLETON);
./server/ServerMainModule.java:341:        binder.bind(PageSinkManager.class).in(Scopes.SINGLETON);
./server/ServerMainModule.java:342:        binder.bind(PageSinkProvider.class).to(PageSinkManager.class).in(Scopes.SINGLETON);
./server/ServerMainModule.java:345:        binder.bind(StaticCatalogStore.class).in(Scopes.SINGLETON);
./server/ServerMainModule.java:347:        binder.bind(MetadataManager.class).in(Scopes.SINGLETON);
./server/ServerMainModule.java:348:        binder.bind(Metadata.class).to(MetadataManager.class).in(Scopes.SINGLETON);
./server/ServerMainModule.java:351:        binder.bind(TypeAnalyzer.class).in(Scopes.SINGLETON);
./server/ServerMainModule.java:357:        binder.bind(SplitManager.class).in(Scopes.SINGLETON);
./server/ServerMainModule.java:360:        binder.bind(NodePartitioningManager.class).in(Scopes.SINGLETON);
./server/ServerMainModule.java:363:        binder.bind(IndexManager.class).in(Scopes.SINGLETON);
./server/ServerMainModule.java:369:        binder.bind(ConnectorManager.class).in(Scopes.SINGLETON);
./server/ServerMainModule.java:383:        binder.bind(SplitMonitor.class).in(Scopes.SINGLETON);
./server/ServerMainModule.java:387:        binder.bind(NodeVersion.class).toInstance(nodeVersion);
./server/ServerMainModule.java:395:        jaxrsBinder(binder).bind(ServerInfoResource.class);
./server/ServerMainModule.java:399:        jaxrsBinder(binder).bind(StatusResource.class);
./server/ServerMainModule.java:403:        binder.bind(PluginManager.class).in(Scopes.SINGLETON);
./server/ServerMainModule.java:406:        binder.bind(CatalogManager.class).in(Scopes.SINGLETON);
./server/ServerMainModule.java:413:        jaxrsBinder(binder).bind(ThreadResource.class);
./server/ServerMainModule.java:416:        binder.bind(PageSorter.class).to(PagesIndexPageSorter.class).in(Scopes.SINGLETON);
./server/ServerMainModule.java:419:        binder.bind(PageIndexerFactory.class).to(GroupByHashPageIndexerFactory.class).in(Scopes.SINGLETON);
./server/ServerMainModule.java:422:        binder.bind(FinalizerService.class).in(Scopes.SINGLETON);
./server/ServerMainModule.java:425:        binder.bind(SpillerFactory.class).to(GenericSpillerFactory.class).in(Scopes.SINGLETON);
./server/ServerMainModule.java:426:        binder.bind(SingleStreamSpillerFactory.class).to(FileSingleStreamSpillerFactory.class).in(Scopes.SINGLETON);
./server/ServerMainModule.java:427:        binder.bind(PartitioningSpillerFactory.class).to(GenericPartitioningSpillerFactory.class).in(Scopes.SINGLETON);
./server/ServerMainModule.java:428:        binder.bind(SpillerStats.class).in(Scopes.SINGLETON);
./server/ServerMainModule.java:430:        binder.bind(LocalSpillManager.class).in(Scopes.SINGLETON);
./server/ServerMainModule.java:438:        binder.bind(ExecutorCleanup.class).in(Scopes.SINGLETON);
./server/GracefulShutdownModule.java:26:        binder.bind(ShutdownAction.class).to(DefaultShutdownAction.class).in(Scopes.SINGLETON);
./server/GracefulShutdownModule.java:27:        binder.bind(GracefulShutdownHandler.class).in(Scopes.SINGLETON);
./server/testing/TestingPrestoServer.java:228:                    binder.bind(TestingAccessControlManager.class).in(Scopes.SINGLETON);
./server/testing/TestingPrestoServer.java:229:                    binder.bind(TestingEventListenerManager.class).in(Scopes.SINGLETON);
./server/testing/TestingPrestoServer.java:230:                    binder.bind(AccessControlManager.class).to(TestingAccessControlManager.class).in(Scopes.SINGLETON);
./server/testing/TestingPrestoServer.java:231:                    binder.bind(EventListenerManager.class).to(TestingEventListenerManager.class).in(Scopes.SINGLETON);
./server/testing/TestingPrestoServer.java:232:                    binder.bind(AccessControl.class).to(AccessControlManager.class).in(Scopes.SINGLETON);
./server/testing/TestingPrestoServer.java:233:                    binder.bind(ShutdownAction.class).to(TestShutdownAction.class).in(Scopes.SINGLETON);
./server/testing/TestingPrestoServer.java:234:                    binder.bind(GracefulShutdownHandler.class).in(Scopes.SINGLETON);
./server/testing/TestingPrestoServer.java:235:                    binder.bind(ProcedureTester.class).in(Scopes.SINGLETON);
./server/WorkerModule.java:39:        binder.bind(SessionSupplier.class).to(NoOpSessionSupplier.class).in(Scopes.SINGLETON);
./server/WorkerModule.java:42:        binder.bind(ResourceGroupManager.class).to(NoOpResourceGroupManager.class).in(Scopes.SINGLETON);
./server/WorkerModule.java:45:        binder.bind(TransactionManager.class).to(NoOpTransactionManager.class).in(Scopes.SINGLETON);
./server/WorkerModule.java:48:        binder.bind(FailureDetector.class).to(NoOpFailureDetector.class).in(Scopes.SINGLETON);
./server/WorkerModule.java:51:        binder.bind(QueryManager.class).toInstance(newProxy(QueryManager.class, (proxy, method, args) -> {

    public Symbol newHashSymbol()
    {
        return newSymbol("$hashValue", BigintType.BIGINT);
    }

    public Symbol newSymbol(String nameHint, Type type, String suffix)
    {
        requireNonNull(nameHint, "name is null");
        requireNonNull(type, "type is null");

        // TODO: workaround for the fact that QualifiedName lowercases parts
        nameHint = nameHint.toLowerCase(ENGLISH);

        // don't strip the tail if the only _ is the first character
        int index = nameHint.lastIndexOf("_");
        if (index > 0) {
            String tail = nameHint.substring(index + 1);

            // only strip if tail is numeric or _ is the last character
            if (Ints.tryParse(tail) != null || index == nameHint.length() - 1) {
                nameHint = nameHint.substring(0, index);
            }
        }

        String unique = nameHint;

        if (suffix != null) {
            unique = unique + "$" + suffix;
        }

        String attempt = unique;
        while (symbols.containsKey(new Symbol(attempt))) {
            attempt = unique + "_" + nextId();
        }

        Symbol symbol = new Symbol(attempt);
        symbols.put(symbol, type);
        return symbol;
    }

    public Symbol newSymbol(Expression expression, Type type)
    {
        return newSymbol(expression, type, null);
    }

    public Symbol newSymbol(Expression expression, Type type, String suffix)
    {
        String nameHint = "expr";
        if (expression instanceof Identifier) {
            nameHint = ((Identifier) expression).getValue();
        }
        else if (expression instanceof FunctionCall) {
            FunctionCall functionCall = (FunctionCall) expression;
            nameHint = ResolvedFunction.fromQualifiedName(functionCall.getName())
                    .map(ResolvedFunction::getSignature)
                    .map(Signature::getName)
                    .orElse(functionCall.getName().getSuffix());
        }
        else if (expression instanceof SymbolReference) {
            nameHint = ((SymbolReference) expression).getName();
        }
        else if (expression instanceof GroupingOperation) {
            nameHint = "grouping";
        }

        return newSymbol(nameHint, type, suffix);
    }

    public Symbol newSymbol(Field field)
    {
        String nameHint = field.getName().orElse("field");
        return newSymbol(nameHint, field.getType());
    }

    public TypeProvider getTypes()
    {
        return TypeProvider.viewOf(symbols);
    }

    private int nextId()
    {
        return nextId++;
    }
}
./operator/aggregation/AccumulatorCompiler.java:358:        Binding binding = callSiteBinder.bind(inputFunction);
./operator/aggregation/AccumulatorCompiler.java:359:        BytecodeExpression invokeInputFunction = invokeDynamic(
./operator/aggregation/AccumulatorCompiler.java:624:        block.append(invoke(callSiteBinder.bind(inputFunction), "input"));
./operator/aggregation/AccumulatorCompiler.java:749:        loopBody.append(invoke(callSiteBinder.bind(combineFunction), "combine"));
./operator/aggregation/AccumulatorCompiler.java:919:        body.append(invoke(callSiteBinder.bind(outputFunction), "output"));
./operator/aggregation/AccumulatorCompiler.java:950:        body.append(invoke(callSiteBinder.bind(outputFunction), "output"));
./sql/gen/PageFunctionCompiler.java:425:                .append(invoke(callSiteBinder.bind(inputChannels, InputChannels.class), "getInputChannels"))
./sql/gen/PageFunctionCompiler.java:436:                .append(invoke(callSiteBinder.bind(toStringResult, String.class), "toString"))
./sql/gen/CachedInstanceBinder.java:60:            Binding binding = callSiteBinder.bind(entry.getValue());
./sql/gen/JoinCompiler.java:696:            Binding binding = callSiteBinder.bind(operator.getMethodHandle());
./sql/gen/SqlTypeBytecodeExpression.java:39:        Binding binding = callSiteBinder.bind(type, Type.class);
./sql/gen/SqlTypeBytecodeExpression.java:68:        return InvokeInstruction.invokeDynamic(generateName(type), binding.getType(), bootstrapMethod, binding.getBindingId());
./sql/gen/ExpressionCompiler.java:174:                .append(invoke(callSiteBinder.bind(string, String.class), "toString"))
./sql/gen/JoinFilterFunctionCompiler.java:244:                .append(invoke(callSiteBinder.bind(string, String.class), "toString"))
./sql/gen/LambdaBytecodeGenerator.java:219:                invokeDynamic(
./sql/gen/BytecodeUtils.java:149:        Binding binding = callSiteBinder.bind(MethodHandles.constant(type, constant));
./sql/gen/BytecodeUtils.java:155:        return invokeDynamic(
./sql/gen/BytecodeUtils.java:338:        return invokeDynamic(BOOTSTRAP_METHOD, ImmutableList.of(binding.getBindingId()), name, binding.getType());
./sql/gen/BytecodeUtils.java:376:                                .append(loadConstant(callSiteBinder.bind(type, Type.class)))
./sql/gen/RowExpressionCompiler.java:193:            Binding binding = callSiteBinder.bind(value, constant.getType().getJavaType());

~~~

#### 8. bash

~~~
cd /testbed/presto-main/src/main/java/io/prestosql; sed -n 845,1000p sql/analyzer/ExpressionAnalyzer.java; sed -n 140,190p sql/planner/iterative/rule/ExpressionRewriteRuleSet.java; sed -n 1325,1350p sql/planner/planprinter/PlanPrinter.java; grep -rn "getName()" --include=*.java sql/analyzer sql/rewrite sql/planner | grep -iE "function|call|node.getName|aggreg" | head -90
~~~

**Result 8**

~~~
exit code 0, 0.2s
        {
            if (node.getWindow().isPresent()) {
                for (Expression expression : node.getWindow().get().getPartitionBy()) {
                    process(expression, context);
                    Type type = getExpressionType(expression);
                    if (!type.isComparable()) {
                        throw semanticException(TYPE_MISMATCH, node, "%s is not comparable, and therefore cannot be used in window function PARTITION BY", type);
                    }
                }

                for (SortItem sortItem : getSortItemsFromOrderBy(node.getWindow().get().getOrderBy())) {
                    process(sortItem.getSortKey(), context);
                    Type type = getExpressionType(sortItem.getSortKey());
                    if (!type.isOrderable()) {
                        throw semanticException(TYPE_MISMATCH, node, "%s is not orderable, and therefore cannot be used in window function ORDER BY", type);
                    }
                }

                if (node.getWindow().get().getFrame().isPresent()) {
                    WindowFrame frame = node.getWindow().get().getFrame().get();

                    if (frame.getStart().getValue().isPresent()) {
                        Type type = process(frame.getStart().getValue().get(), context);
                        if (!type.equals(INTEGER) && !type.equals(BIGINT)) {
                            throw semanticException(TYPE_MISMATCH, node, "Window frame start value type must be INTEGER or BIGINT(actual %s)", type);
                        }
                    }

                    if (frame.getEnd().isPresent() && frame.getEnd().get().getValue().isPresent()) {
                        Type type = process(frame.getEnd().get().getValue().get(), context);
                        if (!type.equals(INTEGER) && !type.equals(BIGINT)) {
                            throw semanticException(TYPE_MISMATCH, node, "Window frame end value type must be INTEGER or BIGINT (actual %s)", type);
                        }
                    }
                }

                windowFunctions.add(NodeRef.of(node));
            }

            if (node.getFilter().isPresent()) {
                Expression expression = node.getFilter().get();
                process(expression, context);
            }

            List<TypeSignatureProvider> argumentTypes = getCallArgumentTypes(node.getArguments(), context);

            ResolvedFunction function;
            try {
                function = metadata.resolveFunction(node.getName(), argumentTypes);
            }
            catch (PrestoException e) {
                if (e.getLocation().isPresent()) {
                    // If analysis of any of the argument types (which is done lazily to deal with lambda
                    // expressions) fails, we want to report the original reason for the failure
                    throw e;
                }

                // otherwise, it must have failed due to a missing function or other reason, so we report an error at the
                // current location

                throw new PrestoException(e::getErrorCode, extractLocation(node), e.getMessage(), e);
            }

            if (function.getSignature().getName().equalsIgnoreCase(ARRAY_CONSTRUCTOR)) {
                // After optimization, array constructor is rewritten to a function call.
                // For historic reasons array constructor is allowed to have 254 arguments
                if (node.getArguments().size() > 254) {
                    throw semanticException(TOO_MANY_ARGUMENTS, node, "Too many arguments for array constructor", function.getSignature().getName());
                }
            }
            else if (node.getArguments().size() > 127) {
                throw semanticException(TOO_MANY_ARGUMENTS, node, "Too many arguments for function call %s()", function.getSignature().getName());
            }

            if (node.getOrderBy().isPresent()) {
                for (SortItem sortItem : node.getOrderBy().get().getSortItems()) {
                    Type sortKeyType = process(sortItem.getSortKey(), context);
                    if (!sortKeyType.isOrderable()) {
                        throw semanticException(TYPE_MISMATCH, node, "ORDER BY can only be applied to orderable types (actual: %s)", sortKeyType.getDisplayName());
                    }
                }
            }

            Signature signature = function.getSignature();
            for (int i = 0; i < node.getArguments().size(); i++) {
                Expression expression = node.getArguments().get(i);
                Type expectedType = metadata.getType(signature.getArgumentTypes().get(i));
                requireNonNull(expectedType, format("Type %s not found", signature.getArgumentTypes().get(i)));
                if (node.isDistinct() && !expectedType.isComparable()) {
                    throw semanticException(TYPE_MISMATCH, node, "DISTINCT can only be applied to comparable types (actual: %s)", expectedType);
                }
                if (argumentTypes.get(i).hasDependency()) {
                    FunctionType expectedFunctionType = (FunctionType) expectedType;
                    process(expression, new StackableAstVisitorContext<>(context.getContext().expectingLambda(expectedFunctionType.getArgumentTypes())));
                }
                else {
                    Type actualType = metadata.getType(argumentTypes.get(i).getTypeSignature());
                    coerceType(expression, actualType, expectedType, format("Function %s argument %d", function, i));
                }
            }
            resolvedFunctions.put(NodeRef.of(node), function);

            Type type = metadata.getType(signature.getReturnType());
            return setExpressionType(node, type);
        }

        public List<TypeSignatureProvider> getCallArgumentTypes(List<Expression> arguments, StackableAstVisitorContext<Context> context)
        {
            ImmutableList.Builder<Typ
...[6525 characters omitted]...
                             rewritten.getArguments()))
                        .orElse(rewritten);
            }
        }, expression);
    }
}
sql/analyzer/AggregationAnalyzer.java:177:            throw new UnsupportedOperationException("aggregation analysis not yet implemented for: " + node.getClass().getName());
sql/analyzer/AggregationAnalyzer.java:314:            if (metadata.isAggregationFunction(node.getName())) {
sql/analyzer/AggregationAnalyzer.java:323:                                node.getName(),
sql/analyzer/AggregationAnalyzer.java:331:                                node.getName(),
sql/analyzer/AggregationAnalyzer.java:517:                if (!field.getName().isPresent()) {
sql/analyzer/AggregationAnalyzer.java:521:                    column = format("'%s.%s'", field.getRelationAlias().get(), field.getName().get());
sql/analyzer/AggregationAnalyzer.java:524:                    column = "'" + field.getName().get() + "'";
sql/analyzer/ExpressionAnalyzer.java:372:                    throw semanticException(NOT_SUPPORTED, node, "%s not yet supported", node.getFunction().getName());
sql/analyzer/ExpressionAnalyzer.java:382:                Optional<ResolvedField> resolvedField = context.getContext().getScope().tryResolveField(node, QualifiedName.of(node.getName()));
sql/analyzer/ExpressionAnalyzer.java:893:                function = metadata.resolveFunction(node.getName(), argumentTypes);
sql/analyzer/ExpressionAnalyzer.java:908:            if (function.getSignature().getName().equalsIgnoreCase(ARRAY_CONSTRUCTOR)) {
sql/analyzer/ExpressionAnalyzer.java:912:                    throw semanticException(TOO_MANY_ARGUMENTS, node, "Too many arguments for array constructor", function.getSignature().getName());
sql/analyzer/ExpressionAnalyzer.java:916:                throw semanticException(TOO_MANY_ARGUMENTS, node, "Too many arguments for function call %s()", function.getSignature().getName());
sql/analyzer/ExpressionTreeUtils.java:58:        return ((metadata.isAggregationFunction(functionCall.getName()) || functionCall.getFilter().isPresent())
sql/analyzer/WindowFunctionValidator.java:43:            throw semanticException(MISSING_OVER, functionCall, "Window function %s requires an OVER clause", resolvedFunction.getSignature().getName());
sql/analyzer/StatementAnalyzer.java:488:            QualifiedObjectName targetTable = createQualifiedObjectName(session, node, node.getName());
sql/analyzer/StatementAnalyzer.java:575:            QualifiedObjectName viewName = createQualifiedObjectName(session, node, node.getName());
sql/analyzer/StatementAnalyzer.java:1515:                String name = windowFunction.getName().toString().toLowerCase(ENGLISH);
sql/analyzer/StatementAnalyzer.java:1518:                        throw semanticException(MISSING_ORDER_BY, window, "%s function requires an ORDER BY window clause", windowFunction.getName());
sql/analyzer/StatementAnalyzer.java:1521:                        throw semanticException(INVALID_WINDOW_FRAME, window.getFrame().get(), "Cannot specify window frame for %s function", windowFunction.getName());
sql/analyzer/StatementAnalyzer.java:1526:                    throw semanticException(NULL_TREATMENT_NOT_ALLOWED, windowFunction, "Cannot specify null treatment clause for %s function", windowFunction.getName());
sql/analyzer/StatementAnalyzer.java:1535:                ResolvedFunction resolvedFunction = metadata.resolveFunction(windowFunction.getName(), fromTypes(argumentTypes));
sql/analyzer/StatementAnalyzer.java:1538:                    throw semanticException(FUNCTION_NOT_WINDOW, node, "Not a window function: %s", windowFunction.getName());
sql/rewrite/ShowQueriesRewrite.java:427:            QualifiedObjectName objectName = createQualifiedObjectName(session, node, node.getName());
sql/rewrite/ShowQueriesRewrite.java:439:                List<Identifier> parts = Lists.reverse(node.getName().getOriginalParts());
sql/rewrite/ShowQueriesRewrite.java:540:                            new StringLiteral(function.getSignature().getName()),
sql/rewrite/DescribeInputRewrite.java:109:            String sqlString = session.getPreparedStatement(node.getName().getValue());
sql/rewrite/DescribeOutputRewrite.java:108:            String sqlString = session.getPreparedStatement(node.getName().getValue());
sql/planner/ExpressionSymbolInliner.java:63:            if (excludedNames.contains(node.getName())) {
sql/planner/ExpressionSymbolInliner.java:68:            checkState(expression != null, "Cannot resolve symbol %s", node.getName());
sql/planner/DeterminismEvaluator.java:39:                    ResolvedFunction resolvedFunction = ResolvedFunction.fromQualifiedName(functionCall.getName())
sql/planner/plan/StatisticAggregations.java:70:            Symbol partialSymbol = symbolAllocator.newSymbol(resolvedFunction.getSignature().getName(), intermediateType);
sql/planner/optimizations/MetadataQueryOptimizer.java:108:                if (!ALLOWED_FUNCTIONS.contains(aggregation.getResolvedFunction().getSignature().getName()) && !aggregation.isDistinct()) {
sql/planner/optimizations/OptimizeMixedDistinctAggregations.java:179:                    String signatureName = aggregation.getResolvedFunction().getSignature().getName();
sql/planner/optimizations/OptimizeMixedDistinctAggregations.java:244:                Symbol newSymbol = symbolAllocator.newSymbol(distinctSymbol.getName(), symbolAllocator.getTypes().get(distinctSymbol));
sql/planner/optimizations/ExpressionEquivalence.java:131:            String callName = call.getResolvedFunction().getSignature().getName();
sql/planner/LocalExecutionPlanner.java:1730:            String functionName = ResolvedFunction.fromQualifiedName(functionCall.getName())
sql/planner/LocalExecutionPlanner.java:1734:                    .orElse(functionCall.getName().toString());
sql/planner/sanity/AllFunctionsResolved.java:54:            checkArgument(ResolvedFunction.fromQualifiedName(node.getName()).isPresent(), "Function call has not been resolved: %s", node);
sql/planner/SymbolAllocator.java:114:            nameHint = ResolvedFunction.fromQualifiedName(functionCall.getName())
sql/planner/SymbolAllocator.java:117:                    .orElse(functionCall.getName().getSuffix());
sql/planner/planprinter/PlanPrinter.java:618:                        function.getResolvedFunction().getSignature().getName(),
sql/planner/planprinter/PlanPrinter.java:1305:        if (aggregation.getArguments().isEmpty() && "count".equalsIgnoreCase(aggregation.getResolvedFunction().getSignature().getName())) {
sql/planner/planprinter/PlanPrinter.java:1312:        builder.append(aggregation.getResolvedFunction().getSignature().getName())
sql/planner/planprinter/PlanPrinter.java:1336:                return ResolvedFunction.fromQualifiedName(node.getName())
sql/planner/planprinter/PlanPrinter.java:1339:                                QualifiedName.of(function.getSignature().getName()),
sql/planner/planprinter/TextRenderer.java:67:                .append(node.getName())
sql/planner/planprinter/JsonRenderer.java:48:                node.getName(),
sql/planner/iterative/rule/LambdaCaptureDesugaringRewriter.java:109:            context.getReferencedSymbols().add(new Symbol(node.getName()));
sql/planner/iterative/rule/ExtractSpatialJoins.java:434:                .setName(spatialFunction.getName())
sql/planner/iterative/rule/PushPartialAggregationThroughExchange.java:207:            Symbol intermediateSymbol = context.getSymbolAllocator().newSymbol(resolvedFunction.getSignature().getName(), intermediateType);
sql/planner/iterative/rule/MultipleDistinctAggregationToMarkDistinct.java:130:                    marker = context.getSymbolAllocator().newSymbol(Iterables.getLast(inputs).getName(), BOOLEAN, "distinct");
sql/planner/iterative/rule/PushAggregationThroughOuterJoin.java:314:            Symbol overNullSymbol = symbolAllocator.newSymbol(overNullAggregation.getResolvedFunction().getSignature().getName(), symbolAllocator.getTypes().get(aggregationSymbol));
sql/planner/iterative/rule/ExpressionRewriteRuleSet.java:159:                                QualifiedName.of(aggregation.getResolvedFunction().getSignature().getName()),
sql/planner/iterative/rule/ExpressionRewriteRuleSet.java:161:                                aggregation.getFilter().map(symbol -> new SymbolReference(symbol.getName())),
sql/planner/iterative/rule/ExpressionRewriteRuleSet.java:173:                        ResolvedFunction.fromQualifiedName(call.getName())
sql/planner/iterative/rule/ExpressionRewriteRuleSet.java:177:                                .orElse(call.getName())
sql/planner/iterative/rule/ExpressionRewriteRuleSet.java:178:                                .equals(QualifiedName.of(aggregation.getResolvedFunction().getSignature().getName())),
sql/planner/iterative/rule/RewriteSpatialPartitioningAggregation.java:80:                .anyMatch(aggregation -> aggregation.getResolvedFunction().getSignature().getName().equals(NAME) && aggregation.getArguments().size() == 1);
sql/planner/iterative/rule/RewriteSpatialPartitioningAggregation.java:100:            String name = aggregation.getResolvedFunction().getSignature().getName();
sql/planner/iterative/rule/RewriteSpatialPartitioningAggregation.java:153:        return ResolvedFunction.fromQualifiedName(functionCall.getName())
sql/planner/iterative/rule/ImplementFilteredAggregations.java:105:                Symbol symbol = context.getSymbolAllocator().newSymbol(filter.getName(), BOOLEAN);
sql/planner/iterative/rule/ImplementFilteredAggregations.java:107:                newAssignments.put(symbol, new SymbolReference(filter.getName()));
sql/planner/ExpressionInterpreter.java:915:            ResolvedFunction resolvedFunction = ResolvedFunction.fromQualifiedName(node.getName())
sql/planner/ExpressionInterpreter.java:929:                    resolvedFunction.getSignature().getName().equals("fail"))) {
sql/planner/ExpressionInterpreter.java:934:                        .setName(node.getName())

~~~

#### 9. bash

~~~
cd /testbed/presto-main/src; sed -n 665,685p main/java/io/prestosql/metadata/FunctionRegistry.java; sed -n 1015,1085p main/java/io/prestosql/metadata/FunctionRegistry.java; sed -n 40,200p main/java/io/prestosql/operator/scalar/annotations/ScalarFromAnnotationsParser.java; cat main/java/io/prestosql/operator/scalar/annotations/../ScalarHeader.java | sed -n 14,130p; grep -n "registerScalar\|registerParametricScalar\|registerFunctions" -A6 test/java/io/prestosql/operator/scalar/AbstractTestFunctions.java; ls test/java/io/prestosql/metadata test/java/io/prestosql/sql/gen; sed -n 330,440p /testbed/presto-parser/src/main/java/io/prestosql/sql/ExpressionFormatter.java
~~~

**Result 9**

~~~
exit code 0, 0.2s
            case RE2J:
                builder.scalars(Re2JRegexpFunctions.class);
                builder.scalar(Re2JRegexpReplaceLambdaFunction.class);
                break;
        }

        addFunctions(builder.getFunctions());
    }

    public final synchronized void addFunctions(List<? extends SqlFunction> functions)
    {
        for (SqlFunction function : functions) {
            FunctionMetadata functionMetadata = function.getFunctionMetadata();
            checkArgument(!functionMetadata.getSignature().getName().contains("|"), "Function name can not contain '|' character: %s", functionMetadata.getSignature());
            for (FunctionMetadata existingFunction : this.functions.list()) {
                checkArgument(!functionMetadata.getFunctionId().equals(existingFunction.getFunctionId()), "Function already registered: %s", functionMetadata.getFunctionId());
                checkArgument(!functionMetadata.getSignature().equals(existingFunction.getSignature()), "Function already registered: %s", functionMetadata.getSignature());
            }
        }
        this.functions = new FunctionMap(this.functions, functions);
    }
        }
        catch (PrestoException e) {
            if (e.getErrorCode().getCode() == FUNCTION_IMPLEMENTATION_MISSING.toErrorCode().getCode()) {
                return false;
            }
            throw e;
        }
    }

    public ResolvedFunction resolveOperator(OperatorType operatorType, List<? extends Type> argumentTypes)
            throws OperatorNotFoundException
    {
        try {
            return resolveFunction(QualifiedName.of(mangleOperatorName(operatorType)), fromTypes(argumentTypes));
        }
        catch (PrestoException e) {
            if (e.getErrorCode().getCode() == FUNCTION_NOT_FOUND.toErrorCode().getCode()) {
                throw new OperatorNotFoundException(operatorType, argumentTypes);
            }
            else {
                throw e;
            }
        }
    }

    public ResolvedFunction getCoercion(OperatorType operatorType, Type fromType, Type toType)
    {
        checkArgument(operatorType == OperatorType.CAST || operatorType == OperatorType.SATURATED_FLOOR_CAST);
        try {
            Signature signature = new Signature(mangleOperatorName(operatorType), toType.getTypeSignature(), ImmutableList.of(fromType.getTypeSignature()));
            ResolvedFunction resolvedFunction = resolveCoercion(signature);
            getScalarFunctionImplementation(resolvedFunction);
            return resolvedFunction;
        }
        catch (PrestoException e) {
            if (e.getErrorCode().getCode() == FUNCTION_IMPLEMENTATION_MISSING.toErrorCode().getCode()) {
                throw new OperatorNotFoundException(operatorType, ImmutableList.of(fromType), toType.getTypeSignature());
            }
            throw e;
        }
    }

    public ResolvedFunction getCoercion(QualifiedName name, Type fromType, Type toType)
    {
        ResolvedFunction resolvedFunction = resolveCoercion(new Signature(name.getSuffix(), toType.getTypeSignature(), ImmutableList.of(fromType.getTypeSignature())));
        getScalarFunctionImplementation(resolvedFunction);
        return resolvedFunction;
    }

    private ResolvedFunction resolveCoercion(Signature signature)
    {
        Collection<FunctionMetadata> allCandidates = functions.get(QualifiedName.of(signature.getName()));

        List<TypeSignatureProvider> argumentTypeSignatureProviders = fromTypeSignatures(signature.getArgumentTypes());

        List<FunctionMetadata> exactCandidates = allCandidates.stream()
                .filter(function -> possibleExactCastMatch(signature, function.getSignature()))
                .collect(Collectors.toList());
        for (FunctionMetadata candidate : exactCandidates) {
            Optional<BoundVariables> boundVariables = new SignatureBinder(metadata, candidate.getSignature(), false)
                    .bindVariables(argumentTypeSignatureProviders, signature.getReturnType());
            if (boundVariables.isPresent()) {
                return new ResolvedFunction(signature, candidate.getFunctionId());
            }
        }

        // only consider generic genericCandidates
        List<FunctionMetadata> genericCandidates = allCandidates.stream()
                .filter(function -> !function.getSignature().getTypeVariableConstraints().isEmpty())
                .collect(Collectors.toList());
        for (FunctionMetadata candidate : genericCandidates) {
import static java.util.Objects.requireNonNull;

public final class ScalarFromAnnotationsParser
{
    private ScalarFromAnnotationsParser() {}

    public static List<SqlScalarFunction> parseFunctionDefinition(Class<?> clazz)
    {
        ImmutableList.Builder<SqlScalarFunction> builder = ImmutableList.builder();
        for (ScalarHeaderAndMethods scalar : findScalarsInFunctionDefinitionClass(clazz)) {
            builder.add(parseParametricScalar(scalar, FunctionsParserHelper.findConstructor(clazz)));
        }
        return builder.build();
    }

    public static List<SqlScalarFunction> parseFunctionDefinitions(Class<?> clazz)
    {
        ImmutableList.Builder<SqlScalarFunction> builder = ImmutableList.builder();
        for (ScalarHeaderAndMethods methods : findScalarsInFunctionSetClass(clazz)) {
            // Non-static function only makes sense in classes annotated with @ScalarFunction or @ScalarOperator.
            builder.add(parseParametricScalar(methods, Optional.empty()));
        }
        return builder.build();
    }

    private static List<ScalarHeaderAndMethods> findScalarsInFunctionDefinitionClass(Class<?> annotated)
    {
        ImmutableList.Builder<ScalarHeaderAndMethods> builder = ImmutableList.builder();
        List<ScalarImplementationHeader> classHeaders = ScalarImplementationHeader.fromAnnotatedElement(annotated);
        checkArgument(!classHeaders.isEmpty(), "Class [%s] that defines function must be annotated with @ScalarFunction
...[663 characters omitted]...
thod.getAnnotation(ScalarOperator.class) == null, "Parametric class method [%s] is annotated with @ScalarOperator", method);
            }
            builder.add(new ScalarHeaderAndMethods(header, methods));
        }

        return builder.build();
    }

    private static List<ScalarHeaderAndMethods> findScalarsInFunctionSetClass(Class<?> annotated)
    {
        ImmutableList.Builder<ScalarHeaderAndMethods> builder = ImmutableList.builder();
        for (Method method : FunctionsParserHelper.findPublicMethodsWithAnnotation(annotated, SqlType.class, ScalarFunction.class, ScalarOperator.class)) {
            checkCondition((method.getAnnotation(ScalarFunction.class) != null) || (method.getAnnotation(ScalarOperator.class) != null),
                    FUNCTION_IMPLEMENTATION_ERROR, "Method [%s] annotated with @SqlType is missing @ScalarFunction or @ScalarOperator", method);
            for (ScalarImplementationHeader header : ScalarImplementationHeader.fromAnnotatedElement(method)) {
                builder.add(new ScalarHeaderAndMethods(header, ImmutableSet.of(method)));
            }
        }
        List<ScalarHeaderAndMethods> methods = builder.build();
        checkArgument(!methods.isEmpty(), "Class [%s] does not have any methods annotated with @ScalarFunction or @ScalarOperator", annotated.getName());
        return methods;
    }

    private static SqlScalarFunction parseParametricScalar(ScalarHeaderAndMethods scalar, Optional<Constructor<?>> constructor)
    {
        ScalarImplementationHeader header = scalar.getHeader();
        checkArgument(!header.getName().isEmpty());

        Map<SpecializedSignature, ParametricScalarImplementation.Builder> signatures = new HashMap<>();
        for (Method method : scalar.getMethods()) {
            ParametricScalarImplementation.Parser implementation = new ParametricScalarImplementation.Parser(header.getName(), method, constructor);
            if (!signatures.containsKey(implementation.getSpecializedSignature())) {
                ParametricScalarImplementation.Builder builder = new ParametricScalarImplementation.Builder(
                        implementation.getSignature(),
                        implementation.getArgumentNativeContainerTypes(),
                        implementation.getSpecializedTypeParameters(),
                        implementation.getReturnNativeContainerType());
                signatures.put(implementation.getSpecializedSignature(), builder);
                builder.addChoice(implementation.getChoice());
            }
            else {
                ParametricScalarImplementation.Builder builder = signatures.get(implementation.getSpecializedSignature());
                builder.addChoice(implementation.getChoice());
            }
        }

        ParametricImplementationsGroup.Builder<ParametricScalarImplementation> implementationsBuilder = ParametricImplementationsGroup.builder();
        for (ParametricScalarImplementation.Builder implementation : signatures.values()) {
            implementationsBuilder.addImplementation(implementation.build());
        }
        ParametricImplementationsGroup<ParametricScalarImplementation> implementations = implementationsBuilder.build();
        Signature scalarSignature = implementations.getSignature();

        header.getOperatorType().ifPresent(operatorType ->
                validateOperator(operatorType, scalarSignature.getReturnType(), scalarSignature.getArgumentTypes()));

        return new ParametricScalar(scalarSignature, header.getHeader(), implementations);
    }

    private static class ScalarHeaderAndMethods
    {
        private final ScalarImplementationHeader header;
        private final Set<Method> methods;

        public ScalarHeaderAndMethods(ScalarImplementationHeader header, Set<Method> methods)
        {
            this.header = requireNonNull(header);
            this.methods = requireNonNull(methods);
        }

        public ScalarImplementationHeader getHeader()
        {
            return header;
        }

        public Set<Method> getMethods()
        {
            return methods;
        }
    }
}
package io.prestosql.operator.scalar;

import java.util.Optional;

public class ScalarHeader
{
    private final Optional<String> description;
    private final boolean hidden;
    private final boolean deterministic;

    public ScalarHeader(Optional<String> description, boolean hidden, boolean deterministic)
    {
        this.description = description;
        this.hidden = hidden;
        this.deterministic = deterministic;
    }

    public Optional<String> getDescription()
    {
        return description;
    }

    public boolean isHidden()
    {
        return hidden;
    }

    public boolean isDeterministic()
    {
        return deterministic;
    }
}
160:    protected void registerScalarFunction(SqlScalarFunction sqlScalarFunction)
161-    {
162-        functionAssertions.getMetadata().addFunctions(ImmutableList.of(sqlScalarFunction));
163-    }
164-
165:    protected void registerScalar(Class<?> clazz)
166-    {
167-        functionAssertions.getMetadata().addFunctions(new FunctionListBuilder()
168-                .scalars(clazz)
169-                .getFunctions());
170-    }
171-
172:    protected void registerParametricScalar(Class<?> clazz)
173-    {
174-        functionAssertions.getMetadata().addFunctions(new FunctionListBuilder()
175-                .scalar(clazz)
176-                .getFunctions());
177-    }
178-
test/java/io/prestosql/metadata:
AbstractMockMetadata.java
TestDiscoveryNodeManager.java
TestFunctionInvokerProvider.java
TestFunctionRegistry.java
TestInformationSchemaMetadata.java
TestInformationSchemaTableHandle.java
TestPolymorphicScalarFunction.java
TestQualifiedTablePrefix.java
TestSignature.java
TestSignatureBinder.java
TestStaticCatalogStoreConfig.java
TestSystemTableHandle.java
TestTableLayoutResult.java

test/java/io/prestosql/sql/gen:
BenchmarkInCodeGenerator.java
BenchmarkPageProcessor.java
BenchmarkPageProcessor2.java
TestExpressionCompiler.java
TestInCodeGenerator.java
TestJoinCompiler.java
TestPageFunctionCompiler.java
TestVarArgsToArrayAdapterGenerator.java
        }

        @Override
        protected String visitSymbolReference(SymbolReference node, Void context)
        {
            return formatIdentifier(node.getName());
        }

        @Override
        protected String visitDereferenceExpression(DereferenceExpression node, Void context)
        {
            String baseString = process(node.getBase(), context);
            return baseString + "." + process(node.getField());
        }

        @Override
        public String visitFieldReference(FieldReference node, Void context)
        {
            // add colon so this won't parse
            return ":input(" + node.getFieldIndex() + ")";
        }

        @Override
        protected String visitFunctionCall(FunctionCall node, Void context)
        {
            StringBuilder builder = new StringBuilder();

            String arguments = joinExpressions(node.getArguments());
            if (node.getArguments().isEmpty() && "count".equalsIgnoreCase(node.getName().getSuffix())) {
                arguments = "*";
            }
            if (node.isDistinct()) {
                arguments = "DISTINCT " + arguments;
            }

            builder.append(formatName(node.getName()))
                    .append('(').append(arguments);

            if (node.getOrderBy().isPresent()) {
                builder.append(' ').append(formatOrderBy(node.getOrderBy().get()));
            }

            builder.append(')');

            node.getNullTreatment().ifPresent(nullTreatment -> {
                switch (nullTreatment) {
                    case IGNORE:
                        builder.append(" IGNORE NULLS");
                        break;
                    case RESPECT:
                        builder.append(" RESPECT NULLS");
                        break;
                }
            });

            if (node.getFilter().isPresent()) {
                builder.append(" FILTER ").append(visitFilter(node.getFilter().get(), context));
            }

            if (node.getWindow().isPresent()) {
                builder.append(" OVER ").append(visitWindow(node.getWindow().get(), context));
            }

            return builder.toString();
        }

        @Override
        protected String visitLambdaExpression(LambdaExpression node, Void context)
        {
            StringBuilder builder = new StringBuilder();

            builder.append('(');
            Joiner.on(", ").appendTo(builder, node.getArguments());
            builder.append(") -> ");
            builder.append(process(node.getBody(), context));
            return builder.toString();
        }

        @Override
        protected String visitBindExpression(BindExpression node, Void context)
        {
            StringBuilder builder = new StringBuilder();

            builder.append("\"$INTERNAL$BIND\"(");
            for (Expression value : node.getValues()) {
                builder.append(process(value, context))
                        .append(", ");
            }
            builder.append(process(node.getFunction(), context))
                    .append(")");
            return builder.toString();
        }

        @Override
        protected String visitLogicalBinaryExpression(LogicalBinaryExpression node, Void context)
        {
            return formatBinaryExpression(node.getOperator().toString(), node.getLeft(), node.getRight());
        }

        @Override
        protected String visitNotExpression(NotExpression node, Void context)
        {
            return "(NOT " + process(node.getValue(), context) + ")";
        }

        @Override
        protected String visitComparisonExpression(ComparisonExpression node, Void context)
        {
            return formatBinaryExpression(node.getOperator().getValue(), node.getLeft(), node.getRight());
        }


~~~

#### 10. bash

~~~
cd /testbed/presto-main/src/main/java/io/prestosql; sed -n 30,200p sql/gen/InvokeFunctionBytecodeExpression.java; sed -n 350,375p operator/aggregation/AccumulatorCompiler.java; sed -n 195,215p sql/gen/BytecodeUtils.java; grep -n "generateInvocation" -B2 -A8 sql/gen/BytecodeUtils.java | head -40; grep -rn "generateInvocation\|invokeFunction(" --include=*.java . ; sed -n 30,80p sql/gen/Bootstrap.java; sed -n 1505,1545p sql/analyzer/StatementAnalyzer.java; sed -n 40,75p operator/aggregation/AggregationUtils.java; grep -rn "generateAggregationName" --include=*.java . | head -4; grep -n "generateAggregationName" -A12 operator/aggregation/AggregationUtils.java; sed -n 1715,1760p sql/planner/LocalExecutionPlanner.java; sed -n 45,90p sql/analyzer/ExpressionTreeUtils.java
~~~

**Result 10**

~~~
exit code 0, 0.4s
import static io.airlift.bytecode.ParameterizedType.type;
import static io.prestosql.sql.gen.BytecodeUtils.generateInvocation;
import static java.util.Objects.requireNonNull;

public class InvokeFunctionBytecodeExpression
        extends BytecodeExpression
{
    public static BytecodeExpression invokeFunction(Scope scope, CachedInstanceBinder cachedInstanceBinder, String name, ScalarFunctionImplementation function, BytecodeExpression... parameters)
    {
        return invokeFunction(scope, cachedInstanceBinder, name, function, ImmutableList.copyOf(parameters));
    }

    public static BytecodeExpression invokeFunction(Scope scope, CachedInstanceBinder cachedInstanceBinder, String name, ScalarFunctionImplementation function, List<BytecodeExpression> parameters)
    {
        requireNonNull(scope, "scope is null");
        requireNonNull(function, "function is null");

        Optional<BytecodeNode> instance = Optional.empty();
        if (function.getInstanceFactory().isPresent()) {
            FieldDefinition field = cachedInstanceBinder.getCachedInstance(function.getInstanceFactory().get());
            instance = Optional.of(scope.getThis().getField(field));
        }
        return new InvokeFunctionBytecodeExpression(scope, cachedInstanceBinder.getCallSiteBinder(), name, function, instance, parameters);
    }

    private final BytecodeNode invocation;
    private final String oneLineDescription;

    private InvokeFunctionBytecodeExpression(
            Scope scope,
            CallSiteBinder binder,
            String name,
            ScalarFunctionImplementation function,
            Optional<BytecodeNode> instance,
            List<BytecodeExpression> parameters)
    {
        super(type(Primitives.unwrap(function.getMethodHandle().type().returnType())));

        this.invocation = generateInvocation(scope, name, function, instance, parameters.stream().map(BytecodeNode.class::cast).collect(toImmutableList()), binder);
        this.oneLineDescription = name + "(" + Joiner.on(", ").join(parameters) + ")";
    }

    @Override
    public BytecodeNode getBytecode(MethodGenerationContext generationContext)
    {
        return invocation;
    }

    @Override
    public List<BytecodeNode> getChildNodes()
    {
        return ImmutableList.of();
    }

    @Override
    protected String formatOneLine()
    {
        return oneLineDescription;
    }
}
                a(PUBLIC),
                generatedFunctionName,
                type(void.class),
                ImmutableList.of(index, channels, startPosition, endPosition));
        Scope scope = method.getScope();

        Variable position = scope.declareVariable(int.class, "position");

        Binding binding = callSiteBinder.bind(inputFunction);
        BytecodeExpression invokeInputFunction = invokeDynamic(
                BOOTSTRAP_METHOD,
                ImmutableList.of(binding.getBindingId()),
                generatedFunctionName,
                binding.getType(),
                getInvokeFunctionOnWindowIndexParameters(
                        scope,
                        inputFunction.type().parameterArray(),
                        parameterMetadatas,
                        lambdaInterfaces,
                        lambdaProviderFields,
                        stateField,
                        index,
                        channels,
                        position));

        method.getBody()
            }
        }

        checkState(bestChoice != null, "None of the scalar function implementation choices are valid");
        Binding binding = binder.bind(bestChoice.getMethodHandle());

        MethodType methodType = binding.getType();
        Class<?> returnType = methodType.returnType();
        Class<?> unboxedReturnType = Primitives.unwrap(returnType);

        boolean boundInstance = false;
        while (currentParameterIndex < methodType.parameterArray().length) {
            Class<?> type = methodType.parameterArray()[currentParameterIndex];
            stackTypes.add(type);
            if (bestChoice.getInstanceFactory().isPresent() && !boundInstance) {
                checkState(type.equals(bestChoice.getInstanceFactory().get().type().returnType()), "Mismatched type for instance parameter");
                block.append(instance.get());
                boundInstance = true;
            }
            else if (type == ConnectorSession.class) {
                block.append(scope.getVariable("session"));
160-    }
161-
162:    public static BytecodeNode generateInvocation(Scope scope, String name, ScalarFunctionImplementation function, Optional<BytecodeNode> instance, List<BytecodeNode> arguments, CallSiteBinder binder)
163-    {
164-        LabelNode end = new LabelNode("end");
165-        BytecodeBlock block = new BytecodeBlock()
166-                .setDescription("invoke " + name);
167-
168-        List<Class<?>> stackTypes = new ArrayList<>();
169-        if (function.getInstanceFactory().isPresent()) {
170-            checkArgument(instance.isPresent());
./operator/scalar/RowIndeterminateOperator.java:142:                        .condition(invokeFunction(scope, cachedInstanceBinder, resolvedFunction.getSignature().getName(), function, element))
./operator/scalar/RowToRowCast.java:161:            BytecodeExpression toElement = invokeFunction(scope, cachedInstanceBinder, resolvedFunction.getSignature().getName(), function, fromElement);
./sql/gen/JoinCompiler.java:702:                    .condition(BytecodeUtils.generateInvocation(scope, "isDistinctFrom", operator, Optional.empty(), argumentsBytecode, callSiteBinder))
./sql/gen/BytecodeGeneratorContext.java:27:import static io.prestosql.sql.gen.BytecodeUtils.generateInvocation;
./sql/gen/BytecodeGeneratorContext.java:95:        return generateInvocation(scope, name, function, instance, arguments, callSiteBinder);
./sql/gen/ArrayGeneratorUtils.java:38:                element -> invokeFunction(scope, cachedInstanceBinder, elementFunctionName, elemen
...[1623 characters omitted]...
allerLookup, String name, MethodType type, long bindingId)
    {
        ClassLoader classLoader = callerLookup.lookupClass().getClassLoader();
        checkArgument(classLoader instanceof DynamicClassLoader, "Expected %s's classloader to be of type %s", callerLookup.lookupClass().getName(), DynamicClassLoader.class.getName());

        DynamicClassLoader dynamicClassLoader = (DynamicClassLoader) classLoader;
        MethodHandle target = dynamicClassLoader.getCallSiteBindings().get(bindingId);
        checkArgument(target != null, "Binding %s for function %s%s not found", bindingId, name, type.parameterList());

        return new ConstantCallSite(target);
    }
}
                    throw semanticException(NESTED_WINDOW, node, "Cannot nest window functions inside window function '%s': %s",
                            windowFunction,
                            windowFunctions);
                }

                if (windowFunction.isDistinct()) {
                    throw semanticException(NOT_SUPPORTED, node, "DISTINCT in window function parameters not yet supported: %s", windowFunction);
                }

                // TODO get function requirements from window function metadata when we have it
                String name = windowFunction.getName().toString().toLowerCase(ENGLISH);
                if (name.equals("lag") || name.equals("lead")) {
                    if (!window.getOrderBy().isPresent()) {
                        throw semanticException(MISSING_ORDER_BY, window, "%s function requires an ORDER BY window clause", windowFunction.getName());
                    }
                    if (window.getFrame().isPresent()) {
                        throw semanticException(INVALID_WINDOW_FRAME, window.getFrame().get(), "Cannot specify window frame for %s function", windowFunction.getName());
                    }
                }

                if (!WINDOW_VALUE_FUNCTIONS.contains(name) && windowFunction.getNullTreatment().isPresent()) {
                    throw semanticException(NULL_TREATMENT_NOT_ALLOWED, windowFunction, "Cannot specify null treatment clause for %s function", windowFunction.getName());
                }

                if (window.getFrame().isPresent()) {
                    analyzeWindowFrame(window.getFrame().get());
                }

                List<Type> argumentTypes = mappedCopy(windowFunction.getArguments(), analysis::getType);

                ResolvedFunction resolvedFunction = metadata.resolveFunction(windowFunction.getName(), fromTypes(argumentTypes));
                FunctionKind kind = metadata.getFunctionMetadata(resolvedFunction).getKind();
                if (kind != AGGREGATE && kind != WINDOW) {
                    throw semanticException(FUNCTION_NOT_WINDOW, node, "Not a window function: %s", windowFunction.getName());
                }
            }

            return windowFunctions;
        }

        private void analyzeWindowFrame(WindowFrame frame)
        state.setMean(state.getMean() + delta / state.getCount());
        state.setM2(state.getM2() + delta * (value - state.getMean()));
    }

    public static void updateCentralMomentsState(CentralMomentsState state, double value)
    {
        long n1 = state.getCount();
        long n = n1 + 1;
        double m1 = state.getM1();
        double m2 = state.getM2();
        double m3 = state.getM3();
        double delta = value - m1;
        double deltaN = delta / n;
        double deltaN2 = deltaN * deltaN;
        double dm2 = delta * deltaN * n1;
        state.setCount(n);
        state.setM1(m1 + deltaN);
        state.setM2(m2 + dm2);
        state.setM3(m3 + dm2 * deltaN * (n - 2) - 3 * deltaN * m2);
        state.setM4(state.getM4() + dm2 * deltaN2 * (n * (double) n - 3 * n + 3) + 6 * deltaN2 * m2 - 4 * deltaN * m3);
    }

    public static void updateCovarianceState(CovarianceState state, double x, double y)
    {
        long n = state.getCount() + 1;
        state.setCount(n);
        double oldMeanX = state.getMeanX();
        state.setMeanX(oldMeanX + (x - oldMeanX) / n);
        double oldMeanY = state.getMeanY();
        double newMeanY = oldMeanY + (y - oldMeanY) / n;
        state.setMeanY(newMeanY);
        state.setC2(state.getC2() + (x - oldMeanX) * (y - newMeanY));
    }

    public static double getCovarianceSample(CovarianceState state)
    {
./operator/aggregation/MapAggregationFunction.java:49:import static io.prestosql.operator.aggregation.AggregationUtils.generateAggregationName;
./operator/aggregation/MapAggregationFunction.java:104:                generateAggregationName(NAME, outputType.getTypeSignature(), inputTypes.stream().map(Type::getTypeSignature).collect(toImmutableList())),
./operator/aggregation/DecimalAverageAggregation.java:55:import static io.prestosql.operator.aggregation.AggregationUtils.generateAggregationName;
./operator/aggregation/DecimalAverageAggregation.java:126:                generateAggregationName(NAME, type.getTypeSignature(), inputTypes.stream().map(Type::getTypeSignature).collect(toImmutableList())),
231:    public static String generateAggregationName(String baseName, TypeSignature outputType, List<TypeSignature> inputTypes)
232-    {
233-        StringBuilder sb = new StringBuilder();
234-        sb.append(CaseFormat.LOWER_CAMEL.to(CaseFormat.UPPER_CAMEL, outputType.toString()));
235-        for (TypeSignature inputType : inputTypes) {
236-            sb.append(CaseFormat.LOWER_CAMEL.to(CaseFormat.UPPER_CAMEL, inputType.toString()));
237-        }
238-        sb.append(CaseFormat.LOWER_UNDERSCORE.to(CaseFormat.UPPER_CAMEL, baseName.toLowerCase(ENGLISH)));
239-
240-        return sb.toString();
241-    }
242-
243-    // used by aggregation compiler
                        spatialTest(spatialFunction, false, comparisonOperator),
                        filterExpression,
                        context));
            }
            return Optional.empty();
        }

        private Optional<Expression> removeExpressionFromFilter(Expression filter, Expression expression)
        {
            Expression updatedJoinFilter = replaceExpression(filter, ImmutableMap.of(expression, TRUE_LITERAL));
            return updatedJoinFilter == TRUE_LITERAL ? Optional.empty() : Optional.of(updatedJoinFilter);
        }

        private SpatialPredicate spatialTest(FunctionCall functionCall, boolean probeFirst, Optional<ComparisonExpression.Operator> comparisonOperator)
        {
            String functionName = ResolvedFunction.fromQualifiedName(functionCall.getName())
                    .map(ResolvedFunction::getSignature)
                    .map(Signature::getName)
                    .map(name -> name.toLowerCase(Locale.ENGLISH))
                    .orElse(functionCall.getName().toString());
            switch (functionName) {
                case ST_CONTAINS:
                    if (probeFirst) {
                        return (buildGeometry, probeGeometry, radius) -> probeGeometry.contains(buildGeometry);
                    }
                    return (buildGeometry, probeGeometry, radius) -> buildGeometry.contains(probeGeometry);
                case ST_WITHIN:
                    if (probeFirst) {
                        return (buildGeometry, probeGeometry, radius) -> probeGeometry.within(buildGeometry);
                    }
                    return (buildGeometry, probeGeometry, radius) -> buildGeometry.within(probeGeometry);
                case ST_INTERSECTS:
                    return (buildGeometry, probeGeometry, radius) -> buildGeometry.intersects(probeGeometry);
                case ST_DISTANCE:
                    if (comparisonOperator.get() == LESS_THAN) {
                        return (buildGeometry, probeGeometry, radius) -> buildGeometry.distance(probeGeometry) < radius.getAsDouble();
                    }
                    if (comparisonOperator.get() == LESS_THAN_OR_EQUAL) {
                        return (buildGeometry, probeGeometry, radius) -> buildGeometry.distance(probeGeometry) <= radius.getAsDouble();
                    }
                    throw new UnsupportedOperationException("Unsupported comparison operator: " + comparisonOperator.get());
                default:
                    throw new UnsupportedOperationException("Unsupported spatial function: " + functionName);
            }
        }

    {
        return extractExpressions(nodes, FunctionCall.class, ExpressionTreeUtils::isWindowFunction);
    }

    public static <T extends Expression> List<T> extractExpressions(
            Iterable<? extends Node> nodes,
            Class<T> clazz)
    {
        return extractExpressions(nodes, clazz, alwaysTrue());
    }

    private static boolean isAggregation(FunctionCall functionCall, Metadata metadata)
    {
        return ((metadata.isAggregationFunction(functionCall.getName()) || functionCall.getFilter().isPresent())
                && !functionCall.getWindow().isPresent())
                || functionCall.getOrderBy().isPresent();
    }

    private static boolean isWindowFunction(FunctionCall functionCall)
    {
        return functionCall.getWindow().isPresent();
    }

    private static <T extends Expression> List<T> extractExpressions(
            Iterable<? extends Node> nodes,
            Class<T> clazz,
            Predicate<T> predicate)
    {
        requireNonNull(nodes, "nodes is null");
        requireNonNull(clazz, "clazz is null");
        requireNonNull(predicate, "predicate is null");

        return ImmutableList.copyOf(nodes).stream()
                .flatMap(node -> linearizeNodes(node).stream())
                .filter(clazz::isInstance)
                .map(clazz::cast)
                .filter(predicate)
                .collect(toImmutableList());
    }

    private static List<Node> linearizeNodes(Node node)
    {
        ImmutableList.Builder<Node> nodes = ImmutableList.builder();
        new DefaultExpressionTraversalVisitor<Node, Void>()
        {
            @Override

~~~

#### 11. bash

~~~
cd /testbed; sed -n 60,330p presto-main/src/test/java/io/prestosql/metadata/TestFunctionRegistry.java; grep -rn "getFunctionInvokerProvider\|registerFunctions\|addFunctions(" --include=*.java presto-main/src/test | head -30; cat presto-docs/src/main/sphinx/develop/functions.rst | head -120; find . -name "TestQualifiedName*"; (cd ~/.m2/repository; find . -path "*bytecode*jar"); ls presto-docs/src/main/sphinx/release | sort -V | tail -3
~~~

**Result 11**

~~~
exit code 0, 0.5s
    @Test
    public void testIdentityCast()
    {
        Signature exactOperator = createTestMetadataManager().getCoercion(HYPER_LOG_LOG, HYPER_LOG_LOG).getSignature();
        assertEquals(exactOperator.getName(), mangleOperatorName(OperatorType.CAST));
        assertEquals(
                exactOperator.getArgumentTypes().stream()
                        .map(Object::toString)
                        .collect(Collectors.toList()),
                ImmutableList.of(StandardTypes.HYPER_LOG_LOG));
        assertEquals(exactOperator.getReturnType().getBase(), StandardTypes.HYPER_LOG_LOG);
    }

    @Test
    public void testExactMatchBeforeCoercion()
    {
        Metadata metadata = createTestMetadataManager();
        boolean foundOperator = false;
        for (FunctionMetadata function : listOperators(metadata)) {
            OperatorType operatorType = unmangleOperator(function.getSignature().getName());
            if (operatorType == OperatorType.CAST || operatorType == OperatorType.SATURATED_FLOOR_CAST) {
                continue;
            }
            if (!function.getSignature().getTypeVariableConstraints().isEmpty()) {
                continue;
            }
            if (function.getSignature().getArgumentTypes().stream().anyMatch(TypeSignature::isCalculated)) {
                continue;
            }
            List<Type> argumentTypes = function.getSignature().getArgumentTypes().stream()
                    .map(metadata::getType)
                    .collect(toImmutableList());
            Signature exactOperator = metadata.resolveOperator(operatorType, argumentTypes).getSignature();
            assertEquals(exactOperator, function.getSignature());
            foundOperator = true;
        }
        assertTrue(foundOperator);
    }

    @Test(expectedExceptions = IllegalArgumentException.class, expectedExceptionsMessageRegExp = "\\QFunction already registered: custom_add(bigint,bigint):bigint\\E")
    public void testDuplicateFunctions()
    {
        List<SqlFunction> functions = new FunctionListBuilder()
                .scalars(CustomFunctions.class)
                .getFunctions()
                .stream()
                .filter(input -> input.getFunctionMetadata().getSignature().getName().equals("custom_add"))
                .collect(toImmutableList());

        Metadata metadata = createTestMetadataManager();
        metadata.addFunctions(functions);
        metadata.addFunctions(functions);
    }

    @Test(expectedExceptions = IllegalStateException.class, expectedExceptionsMessageRegExp = "'sum' is both an aggregation and a scalar function")
    public void testConflictingScalarAggregation()
    {
        List<SqlFunction> functions = new FunctionListBuilder()
                .scalars(ScalarSum.class)
                .getFunctions();

        createTestMetadataManager().addFunctions(functions);
    }

    @Test
    public void testResolveFunctionByExactMatch()
    {
        assertThatResolveFunction()
                .among(functionSignature("bigint", "bigint"))
                .forParameters(BIGINT, BIGINT)
                .returns(functionSignature("bigint", "bigint"));
    }

    @Test
    public void testResolveTypeParametrizedFunction()
    {
        assertThatResolveFunction()
                .among(functionSignature(ImmutableList.of("T", "T"), "boolean", ImmutableList.of(typeVariable("T"))))
                .forParameters(BIGINT, BIGINT)
                .returns(functionSignature("bigint", "bigint"));
    }

    @Test
    public void testResolveFunctionWithCoercion()
    {
        assertThatResolveFunction()
                .among(
                        functionSignature("decimal(p,s)", "double"),
                        functionSignature("decimal(p,s)", "decimal(p,s)"),
                        functionSignature("double", "double"))
                .forParameters(BIGINT, BIGINT)
                .returns(functionSignature("decimal(19,0)", "decimal(19,0)"));
    }

    @Test
    public void testAmbiguousCallWithNoCoercion()
    {
        assertThatResolveFunction()
                .among(
                        functionSignature("decimal(p,s)", "decimal(p,s)"),
                        functionSignature(ImmutableList.of("T", "T"), "boolean", ImmutableList.of(typeVariable("T"))))
                .forParameters(createDecimalType(3, 1), createDecimalType(3, 1))
                .returns(functionSignature("decimal(3,1)", "decimal(3,1)"));
    }

    @Test
    public void testAmbiguousCallWithCoercion()
    {
        assertThatResolveFunction()
                .among(
                        functionSignature("decimal(p,s)", "double"),
                        functionSignature("double", "decimal(p,s)"))
                .forParameters(BIGINT, BIGINT)
                .failsWithMessage("Could not choose a best candidate operator. Explicit type casts must be added.");
    }

    @Test
    public void testResolveFunctionWithCoercionInTypes()
    {
        assertThatResolveFunction()
                .among(
                        functionSignature("array(decimal(p,s))", "array(double)"),
                        functionSignature("array(decimal(p,s))", "array(decimal(p,s))"),
                        functionSignature("array(double)", "array(double)"))
                .forParameters(new ArrayType(BIGINT), new ArrayType(BIGINT))
                .returns(functionSignature("array(decimal(19,0))", "array(decimal(19,0))"));
    }

    @Test
    public void testResolveFunctionWithVariableArity()
    {
        assertThatResolveFunction()
                .among(
                        functionSignature("double", "double", "double"),
                        functionSignature("decimal(p,s)").setVariableArity(true))
                .forParameters(BIGINT, BIGINT, BIGINT)
                .returns(functionSignature("decimal(19,0)", "decimal(19,0)", "decimal(19,0)"));

        assertThatResolveFunction()
                .among(
                        functionSignature("double
...[3447 characters omitted]...
       .collect(toImmutableList());
    }

    private SignatureBuilder functionSignature(String... argumentTypes)
    {
        return functionSignature(ImmutableList.copyOf(argumentTypes), "boolean");
    }

    private static SignatureBuilder functionSignature(List<String> arguments, String returnType)
    {
        return functionSignature(arguments, returnType, ImmutableList.of());
    }

    private static SignatureBuilder functionSignature(List<String> arguments, String returnType, List<TypeVariableConstraint> typeVariableConstraints)
    {
        ImmutableSet<String> literalParameters = ImmutableSet.of("p", "s", "p1", "s1", "p2", "s2", "p3", "s3");
        List<TypeSignature> argumentSignatures = arguments.stream()
                .map((signature) -> parseTypeSignature(signature, literalParameters))
                .collect(toImmutableList());
        return new SignatureBuilder()
                .returnType(parseTypeSignature(returnType, literalParameters))
                .argumentTypes(argumentSignatures)
                .typeVariableConstraints(typeVariableConstraints)
                .kind(SCALAR);
    }

    private static ResolveFunctionAssertion assertThatResolveFunction()
    {
        return new ResolveFunctionAssertion();
    }

    private static class ResolveFunctionAssertion
    {
        private static final String TEST_FUNCTION_NAME = "TEST_FUNCTION_NAME";

        private List<SignatureBuilder> functionSignatures = ImmutableList.of();
        private List<TypeSignature> parameterTypes = ImmutableList.of();

        public ResolveFunctionAssertion among(SignatureBuilder... functionSignatures)
        {
            this.functionSignatures = ImmutableList.copyOf(functionSignatures);
            return this;
        }

        public ResolveFunctionAssertion forParameters(Type... parameters)
        {
            this.parameterTypes = parseTypeSignatures(parameters);
            return this;
        }

        public ResolveFunctionAssertion returns(SignatureBuilder functionSignature)
        {
            Signature expectedSignature = functionSignature.name(TEST_FUNCTION_NAME).build();
            Signature actualSignature = resolveSignature();
            assertEquals(actualSignature, expectedSignature);
            return this;
        }

presto-main/src/test/java/io/prestosql/operator/aggregation/TestCountNullAggregation.java:43:        metadata.addFunctions(new FunctionListBuilder().aggregates(CountNull.class).getFunctions());
presto-main/src/test/java/io/prestosql/operator/TestScanFilterAndProjectOperator.java:271:        metadata.addFunctions(functions.build());
presto-main/src/test/java/io/prestosql/operator/TestScanFilterAndProjectOperator.java:335:        metadata.addFunctions(ImmutableList.of(new GenericLongFunction("record_cursor", value -> {
presto-main/src/test/java/io/prestosql/operator/scalar/TestLambdaExpression.java:53:        functionAssertions.getMetadata().addFunctions(ImmutableList.of(APPLY_FUNCTION, INVOKE_FUNCTION));
presto-main/src/test/java/io/prestosql/operator/scalar/AbstractTestFunctions.java:162:        functionAssertions.getMetadata().addFunctions(ImmutableList.of(sqlScalarFunction));
presto-main/src/test/java/io/prestosql/operator/scalar/AbstractTestFunctions.java:167:        functionAssertions.getMetadata().addFunctions(new FunctionListBuilder()
presto-main/src/test/java/io/prestosql/operator/scalar/AbstractTestFunctions.java:174:        functionAssertions.getMetadata().addFunctions(new FunctionListBuilder()
presto-main/src/test/java/io/prestosql/operator/scalar/BenchmarkArrayHashCodeOperator.java:120:            metadata.addFunctions(new FunctionListBuilder().scalar(BenchmarkOldArrayHash.class).getFunctions());
presto-main/src/test/java/io/prestosql/operator/scalar/BenchmarkArrayHashCodeOperator.java:121:            metadata.addFunctions(new FunctionListBuilder().scalar(BenchmarkAnotherArrayHash.class).getFunctions());
presto-main/src/test/java/io/prestosql/operator/scalar/BenchmarkArraySort.java:109:            metadata.addFunctions(extractFunctions(BenchmarkArraySort.class));
presto-main/src/test/java/io/prestosql/operator/scalar/BenchmarkArrayDistinct.java:109:            metadata.addFunctions(extractFunctions(BenchmarkArrayDistinct.class));
presto-main/src/test/java/io/prestosql/operator/scalar/BenchmarkArrayFilter.java:130:            metadata.addFunctions(new FunctionListBuilder().function(EXACT_ARRAY_FILTER_FUNCTION).getFunctions());
presto-main/src/test/java/io/prestosql/metadata/TestFunctionRegistry.java:110:        metadata.addFunctions(functions);
presto-main/src/test/java/io/prestosql/metadata/TestFunctionRegistry.java:111:        metadata.addFunctions(functions);
presto-main/src/test/java/io/prestosql/metadata/TestFunctionRegistry.java:121:        createTestMetadataManager().addFunctions(functions);
presto-main/src/test/java/io/prestosql/metadata/TestFunctionRegistry.java:351:            metadata.addFunctions(createFunctionsFromSignatures());
presto-main/src/test/java/io/prestosql/metadata/AbstractMockMetadata.java:543:    public void addFunctions(List<? extends SqlFunction> functions)
presto-main/src/test/java/io/prestosql/metadata/AbstractMockMetadata.java:555:    public FunctionInvokerProvider getFunctionInvokerProvider()
presto-main/src/test/java/io/prestosql/sql/analyzer/TestAnalyzer.java:1988:        metadata.addFunctions(ImmutableList.of(APPLY_FUNCTION));
=========
Functions
=========

Plugin Implementation
---------------------

The function framework is used to implement SQL functions. Presto includes a
number of built-in functions. In order to implement new functions, you can
write a plugin that returns one more more functions from ``getFunctions()``:

.. code-block:: java

    public class ExampleFunctionsPlugin
            implements Plugin
    {
        @Override
        public Set<Class<?>> getFunctions()
        {
            return ImmutableSet.<Class<?>>builder()
                    .add(ExampleNullFunction.class)
                    .add(IsNullFunction.class)
                    .add(IsEqualOrNullFunction.class)
                    .add(ExampleStringFunction.class)
                    .add(ExampleAverageFunction.class)
                    .build();
        }
    }

Note that the ``ImmutableSet`` class is a utility class from Guava.
The ``getFunctions()`` method contains all of the classes for the functions
that we will implement below in this tutorial.

For a full example in the codebase, see either the ``presto-ml`` module for machine
learning functions or the ``presto-teradata-functions`` module for Teradata-compatible
functions, both in the root of the Presto source.

Scalar Function Implementation
------------------------------

The function framework uses annotations to indicate relevant information
about functions, including name, description, return type and parameter
types. Below is a sample function which implements ``is_null``:

.. code-block:: java

    public class ExampleNullFunction
    {
        @ScalarFunction("is_null")
        @Description("Returns TRUE if the argument is NULL")
        @SqlType(StandardTypes.BOOLEAN)
        public static boolean isNull(@SqlNullable @SqlType(StandardTypes.VARCHAR) Slice string)
        {
            return (string == null);
        }
    }

The function ``is_null`` takes a single ``VARCHAR`` argument and returns a
``BOOLEAN`` indicating if the argument was ``NULL``. Note that the argument to
the function is of type ``Slice``. ``VARCHAR`` uses ``Slice``, which is essentially
a wrapper around ``byte[]``, rather than ``String`` for its native container type.

* ``@SqlType``:

  The ``@SqlType`` annotation is used to declare the return type and the argument
  types. Note that the return type and arguments of the Java code must match
  the native container types of the corresponding annotations.

* ``@SqlNullable``:

  The ``@SqlNullable`` annotation indicates that the argument may be ``NULL``. Without
  this annotation the framework assumes that all functions return ``NULL`` if
  any of their arguments are ``NULL``. When working with a ``Type`` that has a
  primitive native container type, such as ``BigintType``, use the object wrapper for the
  native container type when using ``@SqlNullable``. The method must be annotated with
  ``@SqlNullable`` if it can return ``NULL`` when the arguments are non-null.

Parametric Scalar Functions
---------------------------

Scalar functions that have type parameters have some additional complexity.
To make our previous example work with any type we need the following:

.. code-block:: java

    @ScalarFunction(name = "is_null")
    @Description("Returns TRUE if the argument is NULL")
    public final class IsNullFunction
    {
        @TypeParameter("T")
        @SqlType(StandardTypes.BOOLEAN)
        public static boolean isNullSlice(@SqlNullable @SqlType("T") Slice value)
        {
            return (value == null);
        }

        @TypeParameter("T")
        @SqlType(StandardTypes.BOOLEAN)
        public static boolean isNullLong(@SqlNullable @SqlType("T") Long value)
        {
            return (value == null);
        }

        @TypeParameter("T")
        @SqlType(StandardTypes.BOOLEAN)
        public static boolean isNullDouble(@SqlNullable @SqlType("T") Double value)
        {
            return (value == null);
        }

        // ...and so on for each native container type
    }

* ``@TypeParameter``:

  The ``@TypeParameter`` annotation is used to declare a type parameter which can
  be used in the argument types ``@SqlType`` annotation, or return type of the function.
  It can also be used to annotate a parameter of type ``Type``. At runtime, the engine
  will bind the concrete type to this parameter. ``@OperatorDependency`` may be used
  to declare that an additional function for operating on the given type parameter is needed.
./io/airlift/bytecode/1.2/bytecode-1.2.jar
release-324.rst
release-325.rst
release-326.rst

~~~

#### 12. bash

~~~
cd /testbed/presto-main; sed -n 340,365p src/main/java/io/prestosql/sql/planner/optimizations/IndexJoinOptimizer.java; sed -n 14,80p src/test/java/io/prestosql/operator/aggregation/TestCountNullAggregation.java; cat $(find src -name CountNull.java) | sed -n 14,80p; ls src/test/java/io/prestosql/sql/query | head -70; sed -n 14,90p src/test/java/io/prestosql/sql/query/QueryAssertions.java; grep -n "assertInvalidFunction\|assertCachableFunction" src/test/java/io/prestosql/operator/scalar/AbstractTestFunctions.java; grep -rn "ExpressionFormatter\|getName()" src/main/java/io/prestosql/sql/planner/iterative/rule/ExpressionRewriteRuleSet.java; cat src/test/java/io/prestosql/sql/query/TestFilteredAggregations.java | sed -n 14,60p; sed -n 25,60p /testbed/presto-spi/src/main/java/io/prestosql/spi/function/AggregationFunction.java
~~~

**Result 12**

~~~
exit code 0, 0.3s
        }

        @Override
        public PlanNode visitFilter(FilterNode node, RewriteContext<Context> context)
        {
            if (node.getSource() instanceof TableScanNode) {
                return planTableScan((TableScanNode) node.getSource(), node.getPredicate(), context.get());
            }

            return context.defaultRewrite(node, new Context(context.get().getLookupSymbols(), context.get().getSuccess()));
        }

        @Override
        public PlanNode visitWindow(WindowNode node, RewriteContext<Context> context)
        {
            if (!node.getWindowFunctions().values().stream()
                    .map(Function::getResolvedFunction)
                    .map(ResolvedFunction::getSignature)
                    .map(Signature::getName)
                    .map(QualifiedName::of)
                    .allMatch(metadata::isAggregationFunction)) {
                return node;
            }

            // Don't need this restriction if we can prove that all order by symbols are deterministically produced
            if (node.getOrderingScheme().isPresent()) {
package io.prestosql.operator.aggregation;

import com.google.common.collect.ImmutableList;
import io.prestosql.metadata.FunctionListBuilder;
import io.prestosql.operator.aggregation.state.NullableLongState;
import io.prestosql.spi.block.Block;
import io.prestosql.spi.block.BlockBuilder;
import io.prestosql.spi.function.AggregationFunction;
import io.prestosql.spi.function.AggregationState;
import io.prestosql.spi.function.BlockIndex;
import io.prestosql.spi.function.BlockPosition;
import io.prestosql.spi.function.CombineFunction;
import io.prestosql.spi.function.InputFunction;
import io.prestosql.spi.function.OutputFunction;
import io.prestosql.spi.function.SqlType;
import io.prestosql.spi.type.StandardTypes;
import io.prestosql.spi.type.Type;
import org.testng.annotations.BeforeClass;

import java.util.List;

import static io.prestosql.spi.type.BigintType.BIGINT;

public class TestCountNullAggregation
        extends AbstractTestAggregationFunction
{
    @BeforeClass
    public void setup()
    {
        metadata.addFunctions(new FunctionListBuilder().aggregates(CountNull.class).getFunctions());
    }

    @Override
    protected Block[] getSequenceBlocks(int start, int length)
    {
        BlockBuilder blockBuilder = BIGINT.createBlockBuilder(null, length);
        for (int i = start; i < start + length; i++) {
            BIGINT.writeLong(blockBuilder, i);
        }
        return new Block[] {blockBuilder.build()};
    }

    @Override
    protected Number getExpectedValue(int start, int length)
    {
        if (length == 0) {
            return null;
        }
        return 0L;
    }

    @Override
    protected Object getExpectedValueIncludingNulls(int start, int length, int lengthIncludingNulls)
    {
        return (long) lengthIncludingNulls - length;
    }

    @AggregationFunction("count_null")
    public static final class CountNull
    {
        private CountNull() {}

        @InputFunction
        public static void input(@AggregationState NullableLongState state, @BlockPosition @NullablePosition @SqlType(StandardTypes.BIGINT) Block block, @BlockIndex int position)
        {
            if (block.isNull(position)) {
                state.setLong(state.getLong() + 1);
QueryAssertions.java
TestAggregationOverJoin.java
TestDistinctAggregations.java
TestDistinctAggregationsNoMarkDistinct.java
TestExpressions.java
TestFilteredAggregations.java
TestFullJoin.java
TestGrouping.java
TestGroupingSets.java
TestHaving.java
TestJoin.java
TestJoinUsing.java
TestNumericalStability.java
TestOrderedAggregation.java
TestPrecomputedHashes.java
TestPredicatePushdown.java
TestSelectAll.java
TestSessionFunctions.java
TestShowQueries.java
TestSubqueries.java
TestUnnest.java
TestUnwrapCastInComparison.java
package io.prestosql.sql.query;

import com.google.common.base.Joiner;
import com.google.common.collect.Iterables;
import io.prestosql.Session;
import io.prestosql.execution.warnings.WarningCollector;
import io.prestosql.sql.planner.Plan;
import io.prestosql.sql.planner.assertions.PlanAssert;
import io.prestosql.sql.planner.assertions.PlanMatchPattern;
import io.prestosql.testing.LocalQueryRunner;
import io.prestosql.testing.MaterializedResult;
import io.prestosql.testing.MaterializedRow;
import io.prestosql.testing.QueryRunner;
import org.intellij.lang.annotations.Language;

import java.io.Closeable;
import java.util.List;
import java.util.function.Consumer;

import static com.google.common.base.Strings.nullToEmpty;
import static io.airlift.testing.Assertions.assertEqualsIgnoreOrder;
import static io.prestosql.testing.TestingSession.testSessionBuilder;
import static java.lang.String.format;
import static org.testng.Assert.assertEquals;
import static org.testng.Assert.fail;

class QueryAssertions
        implements Closeable
{
    private final QueryRunner runner;

    public QueryAssertions()
    {
        this(testSessionBuilder()
                .setCatalog("local")
                .setSchema("default")
                .build());
    }

    public QueryAssertions(Session session)
    {
        runner = new LocalQueryRunner(session);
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
108:    protected void assertInvalidFunction(String projection)
110:        functionAssertions.assertInvalidFunction(projection);
113:    protected void assertInvalidFunction(String projection, ErrorCodeSupplier errorCode, String message)
115:        functionAssertions.assertInvalidFunction(projection, errorCode, message);
118:    protected void assertInvalidFunction(String projection, String message)
120:        functionAssertions.assertInvalidFunction(projection, INVALID_FUNCTION_ARGUMENT, message);
123:    protected void assertInvalidFunction(String projection, ErrorCodeSupplier expectedErrorCode)
125:        functionAssertions.assertInvalidFunction(projection, expectedErrorCode);
159:                                QualifiedName.of(aggregation.getResolvedFunction().getSignature().getName()),
161:                                aggregation.getFilter().map(symbol -> new SymbolReference(symbol.getName())),
164:                                                new SymbolReference(symbol.getName()),
173:                        ResolvedFunction.fromQualifiedName(call.getName())
177:                                .orElse(call.getName())
178:                                .equals(QualifiedName.of(aggregation.getResolvedFunction().getSignature().getName())),
package io.prestosql.sql.query;

import com.google.common.collect.ImmutableMap;
import io.prestosql.sql.planner.assertions.BasePlanTest;
import io.prestosql.sql.planner.plan.FilterNode;
import org.testng.annotations.AfterClass;
import org.testng.annotations.BeforeClass;
import org.testng.annotations.Test;

import static io.prestosql.sql.planner.LogicalPlanner.Stage.OPTIMIZED;
import static io.prestosql.sql.planner.assertions.PlanMatchPattern.anyTree;
import static io.prestosql.sql.planner.assertions.PlanMatchPattern.filter;
import static io.prestosql.sql.planner.assertions.PlanMatchPattern.tableScan;
import static io.prestosql.sql.planner.optimizations.PlanNodeSearcher.searchFrom;
import static io.prestosql.util.MorePredicates.isInstanceOfAny;
import static org.testng.Assert.assertFalse;

public class TestFilteredAggregations
        extends BasePlanTest
{
    private QueryAssertions assertions;

    @BeforeClass
    public void init()
    {
        assertions = new QueryAssertions();
    }

    @AfterClass(alwaysRun = true)
    public void teardown()
    {
        assertions.close();
        assertions = null;
    }

    @Test
    public void testAddPredicateForFilterClauses()
    {
        assertions.assertQuery(
                "SELECT sum(x) FILTER(WHERE x > 0) FROM (VALUES 1, 1, 0, 2, 3, 3) t(x)",
                "VALUES (BIGINT '10')");

        assertions.assertQuery(
                "SELECT sum(x) FILTER(WHERE x > 0), sum(x) FILTER(WHERE x < 3) FROM (VALUES 1, 1, 0, 5, 3, 8) t(x)",
                "VALUES (BIGINT '18', BIGINT '2')");

        assertions.assertQuery(
public @interface AggregationFunction
{
    String value() default "";

    boolean decomposable() default true;

    /**
     * Indicates whether the result of the function depends on the order in which data is fed in,
     * which allows the engine to optimize away ORDER BY clauses in aggregation calls
     */
    boolean isOrderSensitive() default false;

    boolean hidden() default false;

    String[] alias() default {};
}

~~~

#### 13. bash

~~~
cd /tmp && J=$(find ~/.m2 -name "bytecode-1.2.jar"); javap -cp $J -public io.airlift.bytecode.BytecodeUtils; grep -rn "toJavaIdentifierString" --include=*.java /testbed | head
~~~

**Result 13**

~~~
exit code 0, 1.0s
Compiled from "BytecodeUtils.java"
public final class io.airlift.bytecode.BytecodeUtils {
  public static io.airlift.bytecode.ParameterizedType uniqueClassName(java.lang.String, java.lang.String);
  public static java.lang.String toJavaIdentifierString(java.lang.String);
  public static java.lang.String dumpBytecodeTree(io.airlift.bytecode.ClassDefinition);
}
/testbed/presto-main/src/main/java/io/prestosql/util/CompilerUtils.java:28:import static io.airlift.bytecode.BytecodeUtils.toJavaIdentifierString;
/testbed/presto-main/src/main/java/io/prestosql/util/CompilerUtils.java:47:        return typeFromJavaClassName("io.prestosql.$gen." + toJavaIdentifierString(className));

~~~

**Assistant**

~~~
Two separate defects are likely here. Lookup compares a two-part name with a one-part key, and dotted names also go into JVM method names. I'll write the tests first.
~~~

#### 14. edit

~~~
{
 "path": "presto-main/src/test/java/io/prestosql/operator/scalar/CustomFunctions.java",
 "old": "        return value == null;\n    }\n}",
 "new": "        return value == null;\n    }\n\n    @ScalarFunction(value = \"identity&function\", alias = \"identity.function\")\n    @SqlType(StandardTypes.BIGINT)\n    public static long customIdentityFunction(@SqlType(StandardTypes.BIGINT) long x)\n    {\n        return x;\n    }\n\n    @ScalarFunction(value = \"pretradedate\", alias = \"default.pretradedate\")\n    @SqlType(StandardTypes.BIGINT)\n    public static long preTradeDate(@SqlType(StandardTypes.BIGINT) long x)\n    {\n        return x - 1;\n    }\n\n    @ScalarFunction(\"a;b[c/d<e>.f\")\n    @SqlType(StandardTypes.BIGINT)\n    public static long specialCharacters(@SqlType(StandardTypes.BIGINT) long x)\n    {\n        return x;\n    }\n}"
}
~~~

**Result 14**

~~~
Edited presto-main/src/test/java/io/prestosql/operator/scalar/CustomFunctions.java (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 15. edit

~~~
{
 "path": "presto-main/src/test/java/io/prestosql/operator/scalar/TestCustomFunctions.java",
 "old": "        assertFunction(\"custom_is_null(0)\", BOOLEAN, false);\n    }\n}",
 "new": "        assertFunction(\"custom_is_null(0)\", BOOLEAN, false);\n    }\n\n    @Test\n    public void testIdentityFunction()\n    {\n        assertFunction(\"\\\"identity&function\\\"(\\\"identity.function\\\"(123))\", BIGINT, 123L);\n        assertFunction(\"\\\"identity.function\\\"(\\\"identity&function\\\"(123))\", BIGINT, 123L);\n    }\n\n    @Test\n    public void testFunctionNameWithDot()\n    {\n        assertFunction(\"pretradedate(123)\", BIGINT, 122L);\n        assertFunction(\"default.pretradedate(123)\", BIGINT, 122L);\n        assertFunction(\"\\\"default.pretradedate\\\"(123)\", BIGINT, 122L);\n        assertFunction(\"\\\"default\\\".\\\"pretradedate\\\"(123)\", BIGINT, 122L);\n        assertFunction(\"DEFAULT.PreTradeDate(123)\", BIGINT, 122L);\n        assertFunction(\"default.pretradedate(CAST(NULL AS BIGINT))\", BIGINT, null);\n    }\n\n    @Test\n    public void testFunctionNameWithSpecialCharacters()\n    {\n        assertFunction(\"\\\"a;b[c/d<e>.f\\\"(123)\", BIGINT, 123L);\n    }\n\n    @Test\n    public void testUnknownQualifiedFunction()\n    {\n        // the qualifier is part of the name and must not be ignored\n        assertInvalidFunction(\"default.custom_add(123, 456)\", FUNCTION_NOT_FOUND, \"line 1:1: Function default.custom_add not registered\");\n        assertInvalidFunction(\"other.pretradedate(123)\", FUNCTION_NOT_FOUND, \"line 1:1: Function other.pretradedate not registered\");\n        assertInvalidFunction(\"function(123)\", FUNCTION_NOT_FOUND, \"line 1:1: Function function not registered\");\n    }\n}"
}
~~~

**Result 15**

~~~
Edited presto-main/src/test/java/io/prestosql/operator/scalar/TestCustomFunctions.java (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 16. edit

~~~
{
 "path": "presto-main/src/test/java/io/prestosql/operator/scalar/TestCustomFunctions.java",
 "old": "import static io.prestosql.spi.type.BigintType.BIGINT;",
 "new": "import static io.prestosql.spi.StandardErrorCode.FUNCTION_NOT_FOUND;\nimport static io.prestosql.spi.type.BigintType.BIGINT;"
}
~~~

**Result 16**

~~~
Edited presto-main/src/test/java/io/prestosql/operator/scalar/TestCustomFunctions.java (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 17. create

~~~
{
 "path": "presto-main/src/test/java/io/prestosql/sql/query/TestFunctionNamesWithDots.java",
 "content": "/*\n * Licensed under the Apache License, Version 2.0 (the \"License\");\n * you may not use this file except in compliance with the License.\n * You may obtain a copy of the License at\n *\n *     http://www.apache.org/licenses/LICENSE-2.0\n *\n * Unless required by applicable law or agreed to in writing, software\n * distributed under the License is distributed on an \"AS IS\" BASIS,\n * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.\n * See the License for the specific language governing permissions and\n * limitations under the License.\n */\npackage io.prestosql.sql.query;\n\nimport io.prestosql.metadata.FunctionListBuilder;\nimport io.prestosql.operator.aggregation.state.NullableLongState;\nimport io.prestosql.operator.scalar.CustomFunctions;\nimport io.prestosql.operator.window.RankFunction;\nimport io.prestosql.operator.window.RankingWindowFunction;\nimport io.prestosql.spi.block.BlockBuilder;\nimport io.prestosql.spi.function.AggregationFunction;\nimport io.prestosql.spi.function.AggregationState;\nimport io.prestosql.spi.function.CombineFunction;\nimport io.prestosql.spi.function.InputFunction;\nimport io.prestosql.spi.function.OutputFunction;\nimport io.prestosql.spi.function.SqlType;\nimport io.prestosql.spi.function.WindowFunctionSignature;\nimport io.prestosql.spi.type.StandardTypes;\nimport io.prestosql.testing.LocalQueryRunner;\nimport org.testng.annotations.AfterClass;\nimport org.testng.annotations.BeforeClass;\nimport org.testng.annotations.Test;\n\nimport static io.prestosql.spi.type.BigintType.BIGINT;\nimport static io.prestosql.testing.TestingSession.testSessionBuilder;\nimport static org.testng.Assert.assertEquals;\n\npublic class TestFunctionNamesWithDots\n{\n    private LocalQueryRunner runner;\n\n    @BeforeClass\n    public void init()\n    {\n        runner = new LocalQueryRunner(testSessionBuilder().build());\n        runner.getMetadata().addFunctions(new FunctionListBuilder()\n                .scalars(CustomFunctions.class)\n                .aggregates(CustomSum.class)\n                .window(CustomRowNumber.class)\n                .getFunctions());\n    }\n\n    @AfterClass(alwaysRun = true)\n    public void teardown()\n    {\n        runner.close();\n        runner = null;\n    }\n\n    @Test\n    public void testScalar()\n    {\n        for (String name : new String[] {\"default.pretradedate\", \"\\\"default.pretradedate\\\"\"}) {\n            assertQuery(\"SELECT \" + name + \"(5)\", \"VALUES BIGINT '4'\");\n            assertQuery(\"SELECT \" + name + \"(x) FROM (VALUES 1, 2, 3) t(x) WHERE \" + name + \"(x) > 0\", \"VALUES BIGINT '1', BIGINT '2'\");\n            assertQuery(\"SELECT \" + name + \"(x), count(*) FROM (VALUES 1, 1) t(x) GROUP BY \" + name + \"(x)\", \"VALUES (BIGINT '0', BIGINT '2')\");\n            assertQuery(\"SELECT transform(ARRAY[1, 2], x -> \" + name + \"(x))\", \"SELECT ARRAY[BIGINT '0', BIGINT '1']\");\n        }\n    }\n\n    @Test\n    public void testAggregation()\n    {\n        for (String name : new String[] {\"custom.sum\", \"\\\"custom.sum\\\"\"}) {\n            assertQuery(\"SELECT \" + name + \"(x) FROM (VALUES 1, 2, 3) t(x)\", \"VALUES BIGINT '6'\");\n            assertQuery(\"SELECT y, \" + name + \"(x) FROM (VALUES (1, 1), (2, 1), (3, 2)) t(x, y) GROUP BY y\", \"VALUES (1, BIGINT '3'), (2, BIGINT '3')\");\n            assertQuery(\"SELECT \" + name + \"(DISTINCT x), \" + name + \"(x) FILTER (WHERE x > 1) FROM (VALUES 1, 1, 2) t(x)\", \"VALUES (BIGINT '3', BIGINT '2')\");\n            assertQuery(\"SELECT y FROM (VALUES (1, 1), (2, 1), (4, 2)) t(x, y) GROUP BY y HAVING \" + name + \"(x) > 3\", \"VALUES 2\");\n            assertQuery(\"SELECT \" + name + \"(x) OVER () FROM (VALUES 1, 2) t(x)\", \"VALUES BIGINT '3', BIGINT '3'\");\n        }\n    }\n\n    @Test\n    public void testWindow()\n    {\n        for (String name : new String[] {\"custom.row_number\", \"\\\"custom.row_number\\\"\"}) {\n            assertQuery(\"SELECT x, \" + name + \"() OVER (ORDER BY x) FROM (VALUES 7, 8) t(x)\", \"VALUES (7, BIGINT '1'), (8, BIGINT '2')\");\n        }\n    }\n\n    private void assertQuery(String actual, String expected)\n    {\n        assertEquals(runner.execute(actual).toTestTypes().getMaterializedRows().stream().map(Object::toString).sorted().toArray(),\n                runner.execute(expected).toTestTypes().getMaterializedRows().stream().map(Object::toString).sorted().toArray(),\n                actual);\n    }\n\n    @AggregationFunction(\"custom.sum\")\n    public static final class CustomSum\n    {\n        private CustomSum() {}\n\n        @InputFunction\n        public static void input(@AggregationState NullableLongState state, @SqlType(StandardTypes.BIGINT) long value)\n        {\n            state.setNull(false);\n            state.setLong(state.getLong() + value);\n        }\n\n        @CombineFunction\n        public static void combine(@AggregationState NullableLongState state, @AggregationState NullableLongState other)\n        {\n            state.setNull(state.isNull() && other.isNull());\n            state.setLong(state.getLong() + other.getLong());\n        }\n\n        @OutputFunction(StandardTypes.BIGINT)\n        public static void output(@AggregationState NullableLongState state, BlockBuilder out)\n        {\n            NullableLongState.write(BIGINT, state, out);\n        }\n    }\n\n    @WindowFunctionSignature(name = \"custom.row_number\", returnType = \"bigint\")\n    public static class CustomRowNumber\n            extends RankingWindowFunction\n    {\n        private long row;\n\n        @Override\n        public void reset()\n        {\n            row = 0;\n        }\n\n        @Override\n        public void processRow(BlockBuilder output, boolean newPeerGroup, int peerGroupCount, int currentPosition)\n        {\n            row++;\n            BIGINT.writeLong(output, row);\n        }\n    }\n}\n"
}
~~~

#### 18. bash

~~~
cd /testbed; grep -rn "class RankingWindowFunction" --include=*.java .; sed -n 14,60p presto-main/src/main/java/io/prestosql/operator/window/RowNumberFunction.java; grep -n "public FunctionListBuilder" presto-main/src/main/java/io/prestosql/metadata/FunctionListBuilder.java
~~~

**Result 17**

~~~
Created presto-main/src/test/java/io/prestosql/sql/query/TestFunctionNamesWithDots.java. (A test file: usable by your checks, left out of the patch.)
~~~

**Result 18**

~~~
exit code 0, 0.3s
./presto-spi/src/main/java/io/prestosql/spi/function/RankingWindowFunction.java:18:public abstract class RankingWindowFunction
package io.prestosql.operator.window;

import io.prestosql.spi.block.BlockBuilder;
import io.prestosql.spi.function.RankingWindowFunction;
import io.prestosql.spi.function.WindowFunctionSignature;

import static io.prestosql.spi.type.BigintType.BIGINT;

@WindowFunctionSignature(name = "row_number", returnType = "bigint")
public class RowNumberFunction
        extends RankingWindowFunction
{
    @Override
    public void processRow(BlockBuilder output, boolean newPeerGroup, int peerGroupCount, int currentPosition)
    {
        BIGINT.writeLong(output, currentPosition + 1);
    }
}
30:    public FunctionListBuilder window(Class<? extends WindowFunction> clazz)
36:    public FunctionListBuilder aggregate(Class<?> aggregationDefinition)
42:    public FunctionListBuilder aggregates(Class<?> aggregationDefinition)
48:    public FunctionListBuilder scalar(Class<?> clazz)
54:    public FunctionListBuilder scalars(Class<?> clazz)
60:    public FunctionListBuilder functions(SqlFunction... sqlFunctions)
68:    public FunctionListBuilder function(SqlFunction sqlFunction)

~~~

#### 19. edit

~~~
{
 "path": "presto-main/src/test/java/io/prestosql/sql/query/TestFunctionNamesWithDots.java",
 "old": "import io.prestosql.operator.window.RankFunction;\nimport io.prestosql.operator.window.RankingWindowFunction;\n",
 "new": ""
}
~~~

**Result 19**

~~~
Edited presto-main/src/test/java/io/prestosql/sql/query/TestFunctionNamesWithDots.java (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 20. edit

~~~
{
 "path": "presto-main/src/test/java/io/prestosql/sql/query/TestFunctionNamesWithDots.java",
 "old": "import io.prestosql.spi.function.SqlType;",
 "new": "import io.prestosql.spi.function.RankingWindowFunction;\nimport io.prestosql.spi.function.SqlType;"
}
~~~

**Result 20**

~~~
Edited presto-main/src/test/java/io/prestosql/sql/query/TestFunctionNamesWithDots.java (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 21. edit

~~~
{
 "path": "presto-main/src/test/java/io/prestosql/sql/query/TestFunctionNamesWithDots.java",
 "old": "        private long row;\n\n        @Override\n        public void reset()\n        {\n            row = 0;\n        }\n\n        @Override\n        public void processRow(BlockBuilder output, boolean newPeerGroup, int peerGroupCount, int currentPosition)\n        {\n            row++;\n            BIGINT.writeLong(output, row);\n        }",
 "new": "        @Override\n        public void processRow(BlockBuilder output, boolean newPeerGroup, int peerGroupCount, int currentPosition)\n        {\n            BIGINT.writeLong(output, currentPosition + 1);\n        }"
}
~~~

**Result 21**

~~~
Edited presto-main/src/test/java/io/prestosql/sql/query/TestFunctionNamesWithDots.java (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 22. bash

~~~
{
 "command": "cd /testbed; mvn -o -q -pl presto-main -am test -DfailIfNoTests=false -Dtest='TestCustomFunctions,TestFunctionNamesWithDots' 2>&1 | cut -c1-300 | grep -vE \"^\\s+at (org.testng|java|sun|org.apache)\" | head -150",
 "timeout_s": 1800
}
~~~

**Result 22**

~~~
exit code 0, 112.6s
[ERROR] Tests run: 10, Failures: 6, Errors: 0, Skipped: 0, Time elapsed: 10.137 s <<< FAILURE! - in TestSuite
[ERROR] testFunctionNameWithDot(io.prestosql.operator.scalar.TestCustomFunctions)  Time elapsed: 0.055 s  <<< FAILURE!
io.prestosql.spi.PrestoException: line 1:1: Function default.pretradedate not registered
	at io.prestosql.sql.analyzer.ExpressionAnalyzer$Visitor.visitFunctionCall(ExpressionAnalyzer.java:905)
	at io.prestosql.sql.analyzer.ExpressionAnalyzer$Visitor.visitFunctionCall(ExpressionAnalyzer.java:310)
	at io.prestosql.sql.tree.FunctionCall.accept(FunctionCall.java:110)
	at io.prestosql.sql.tree.StackableAstVisitor.process(StackableAstVisitor.java:27)
	at io.prestosql.sql.analyzer.ExpressionAnalyzer$Visitor.process(ExpressionAnalyzer.java:333)
	at io.prestosql.sql.analyzer.ExpressionAnalyzer.analyze(ExpressionAnalyzer.java:276)
	at io.prestosql.sql.analyzer.ExpressionAnalyzer.analyzeExpressions(ExpressionAnalyzer.java:1537)
	at io.prestosql.sql.planner.TypeAnalyzer.getTypes(TypeAnalyzer.java:50)
	at io.prestosql.sql.planner.TypeAnalyzer.getTypes(TypeAnalyzer.java:55)
	at io.prestosql.sql.planner.DesugarLikeRewriter.rewrite(DesugarLikeRewriter.java:53)
	at io.prestosql.sql.ExpressionTestUtils.planExpression(ExpressionTestUtils.java:89)
	at io.prestosql.operator.scalar.FunctionAssertions.createExpression(FunctionAssertions.java:627)
	at io.prestosql.operator.scalar.FunctionAssertions.executeProjectionWithAll(FunctionAssertions.java:466)
	at io.prestosql.operator.scalar.FunctionAssertions.selectUniqueValue(FunctionAssertions.java:281)
	at io.prestosql.operator.scalar.FunctionAssertions.selectSingleValue(FunctionAssertions.java:276)
	at io.prestosql.operator.scalar.FunctionAssertions.assertFunction(FunctionAssertions.java:239)
	at io.prestosql.operator.scalar.AbstractTestFunctions.assertFunction(AbstractTestFunctions.java:90)
	at io.prestosql.operator.scalar.TestCustomFunctions.testFunctionNameWithDot(TestCustomFunctions.java:63)
Caused by: io.prestosql.spi.PrestoException: Function default.pretradedate not registered
	at io.prestosql.metadata.FunctionRegistry.resolveFunction(FunctionRegistry.java:739)
	at io.prestosql.metadata.MetadataManager.lambda$resolveFunction$19(MetadataManager.java:1323)
	at io.prestosql.metadata.MetadataManager.resolveFunction(MetadataManager.java:1323)
	at io.prestosql.sql.analyzer.ExpressionAnalyzer$Visitor.visitFunctionCall(ExpressionAnalyzer.java:893)
	... 30 more

[ERROR] testIdentityFunction(io.prestosql.operator.scalar.TestCustomFunctions)  Time elapsed: 0.139 s  <<< FAILURE!
java.lang.RuntimeException: Error compiling identity&function(identity.function($operator$CAST(123))): invalid name: identity.function
	at io.prestosql.operator.scalar.FunctionAssertions.compileFilterProject(FunctionAssertions.java:766)
	at io.prestosql.operator.scalar.FunctionAssertions.executeProjectionWithAll(FunctionAssertions.java:482)
	at io.prestosql.operator.scalar.FunctionAssertions.selectUniqueValue(FunctionAssertions.java:281)
	at io.prestosql.operator.scalar.FunctionAssertions.selectSingleValue(FunctionAssertions.java:276)
	at io.prestosql.operator.scalar.FunctionAssertions.assertFunction(FunctionAssertions.java:239)
	at io.prestosql.operator.scalar.AbstractTestFunctions.assertFunction(AbstractTestFunctions.java:90)
	at io.prestosql.operator.scalar.TestCustomFunctions.testIdentityFunction(TestCustomFunctions.java:55)
Caused by: io.prestosql.spi.PrestoException: invalid name: identity.function
	at io.prestosql.sql.gen.PageFunctionCompiler.compileProjectionInternal(PageFunctionCompiler.java:197)
	at io.prestosql.sql.gen.PageFunctionCompiler.compileProjection(PageFunctionCompiler.java:164)
	at io.prestosql.sql.gen.ExpressionCompiler.lambda$compilePageProcessor$3(ExpressionCompiler.java:106)
	at io.prestosql.sql.gen.ExpressionCompiler.compilePageProcessor(ExpressionCompiler.java:107)
	at io.prestosql.sql.gen.ExpressionCompiler.compilePageProcessor(ExpressionCompiler.java:95)
	at io.prestosql.sql.gen.ExpressionCompiler.compilePageProcessor(ExpressionCompiler.java:120)
	at io.prestosql.operator.scalar.FunctionAssertions.compileFilterProject(FunctionAssertions.java:759)
	... 19 more
Caused by: java.lang.IllegalArgumentException: invalid name: identity.function
	at com.google.common.base.Preconditions.checkArgument(Preconditions.java:216)
	at io.airlift.bytecode.instruction.InvokeInstruction.checkUnqualifiedName(InvokeInstruction.java:441)
	at io.airlift.bytecode.instruction.InvokeInstruction.<init>(InvokeInstruction.java:319)
	at io.airlift.bytecode.instruction.InvokeInstruction$InvokeDynamicInstruction.<init>(InvokeInstruction.java:387)
	at io.airlift.bytecode.instruction.InvokeInstruction.invokeDynamic(InvokeInstruction.java:267)
	at io.airlift.bytecode.BytecodeBlock.invokeDynamic(BytecodeBlock.java:493)
	at io.airlift.bytecode.expression.InvokeDynamicBytecodeExpression.getBytecode(InvokeDynamicBytecodeExpression.java:63)
	at io.airlift.bytecode.expression.BytecodeExpression.accept(BytecodeExpression.java:234)
	at io.airlift.bytecode.BytecodeBlock.accept(BytecodeBlock.java:950)
	at io.airlift.bytecode.BytecodeBlock.accept(BytecodeBlock.java:950)
	at io.airlift.bytecode.BytecodeBlock.accept(BytecodeBlock.java:950)
	at io.airlift.bytecode.MethodDefinition.visit(MethodDefinition.java:250)
	at io.airlift.bytecode.MethodDefinition.visit(MethodDefinition.java:211)
	at io.airlift.bytecode.ClassDefinition.visit(ClassDefinition.java:167)
	at io.airlift.bytecode.ClassInfoLoader.createClassInfoLoader(ClassInfoLoader.java:52)
	at io.airlift.bytecode.ClassGenerator.defineClasses(ClassGenerator.java:123)
	at io.airlift.bytecode.ClassGenerator.defineClass(ClassGenerator.java:117)
	at io.prestosql.util.CompilerUtils.defineClass(CompilerUtils.java:63)
	at io.prestosql.util.CompilerUtils.defineClass(CompilerUtils.java:57)
	at io.prestosql.sql.gen.PageFunctionCompiler.compileProjectionInternal(PageFunctionCompiler.java:194)
	... 33 more

[ERROR] testFunctionNameWithSpecialCharacters(io.prestosql.operator.scalar.TestCustomFunctions)  Time elapsed: 0.14 s  <<< FAILURE!
java.lang.RuntimeException: Error compiling a;b[c/d<e>.f($operator$CAST(123)): invalid name: a;b[c/d<e>.f
	at io.prestosql.operator.scalar.FunctionAssertions.compileFilterProject(FunctionAssertions.java:766)
	at io.prestosql.operator.scalar.FunctionAssertions.executeProjectionWithAll(FunctionAssertions.java:482)
	at io.prestosql.operator.scalar.FunctionAssertions.selectUniqueValue(FunctionAssertions.java:281)
	at io.prestosql.operator.scalar.FunctionAssertions.selectSingleValue(FunctionAssertions.java:276)
	at io.prestosql.operator.scalar.FunctionAssertions.assertFunction(FunctionAssertions.java:239)
	at io.prestosql.operator.scalar.AbstractTestFunctions.assertFunction(AbstractTestFunctions.java:90)
	at io.prestosql.operator.scalar.TestCustomFunctions.testFunctionNameWithSpecialCharacters(TestCustomFunctions.java:73)
Caused by: io.prestosql.spi.PrestoException: invalid name: a;b[c/d<e>.f
	at io.prestosql.sql.gen.PageFunctionCompiler.compileProjectionInternal(PageFunctionCompiler.java:197)
	at io.prestosql.sql.gen.PageFunctionCompiler.compileProjection(PageFunctionCompiler.java:164)
	at io.prestosql.sql.gen.ExpressionCompiler.lambda$compilePageProcessor$3(ExpressionCompiler.java:106)
	at io.prestosql.sql.gen.ExpressionCompiler.compilePageProcessor(ExpressionCompiler.java:107)
	at io.prestosql.sql.gen.ExpressionCompiler.compilePageProcessor(ExpressionCompiler.java:95)
	at io.prestosql.sql.gen.ExpressionCompiler.compilePageProcessor(ExpressionCompiler.java:120)
	at io.prestosql.operator.scalar.FunctionAssertions.compileFilterProject(FunctionAssertions.java:759)
	... 19 more
Caused by: java.lang.IllegalArgumentException: invalid name: a;b[c/d<e>.f
	at com.google.common.base.Preconditions.checkArgument(Preconditions.java:216)
	at io.airlift.bytecode.instruction.InvokeInstruction.checkUnqualifiedName(InvokeInstruction.java:441)
	at io.airlift.bytecode.instruction.InvokeInstruction.<init>(InvokeInstruction.java:319)
	at io.airlift.bytecode.instruction.InvokeInstruction$InvokeDynamicInstruction.<init>(InvokeInstruction.java:387)
	at io.airlift.bytecode.instruction.InvokeInstruction.invokeDynamic(InvokeInstruction.java:267)
	at io.airlift.bytecode.BytecodeBlock.invokeDynamic(BytecodeBlock.java:493)
	at io.airlift.bytecode.expression.InvokeDynamicBytecodeExpression.getBytecode(InvokeDynamicBytecodeExpression.java:63)
	at io.airlift.bytecode.expression.BytecodeExpression.accept(BytecodeExpression.java:234)
	at io.airlift.bytecode.BytecodeBlock.accept(BytecodeBlock.java:950)
	at io.airlift.bytecode.BytecodeBlock.accept(BytecodeBlock.java:950)
	at io.airlift.bytecode.MethodDefinition.visit(MethodDefinition.java:250)
	at io.airlift.bytecode.MethodDefinition.visit(MethodDefinition.java:211)
	at io.airlift.bytecode.ClassDefinition.visit(ClassDefinition.java:167)
	at io.airlift.bytecode.ClassInfoLoader.createClassInfoLoader(ClassInfoLoader.java:52)
	at io.airlift.bytecode.ClassGenerator.defineClasses(ClassGenerator.java:123)
	at io.airlift.bytecode.ClassGenerator.defineClass(ClassGenerator.java:117)
	at io.prestosql.util.CompilerUtils.defineClass(CompilerUtils.java:63)
	at io.prestosql.util.CompilerUtils.defineClass(CompilerUtils.java:57)
	at io.prestosql.sql.gen.PageFunctionCompiler.compileProjectionInternal(PageFunctionCompiler.java:194)
	... 33 more

[ERROR] testScalar(io.prestosql.sql.query.TestFunctionNamesWithDots)  Time elapsed: 0.073 s  <<< FAILURE!
io.prestosql.spi.PrestoException: line 1:8: Function default.pretradedate not registered
	at io.prestosql.sql.analyzer.ExpressionAnalyzer$Visitor.visitFunctionCall(ExpressionAnalyzer.java:905)
	at io.prestosql.sql.analyzer.ExpressionAnalyzer$Visitor.visitFunctionCall(ExpressionAnalyzer.java:310)
	at io.prestosql.sql.tree.FunctionCall.accept(FunctionCall.java:110)
	at io.prestosql.sql.tree.StackableAstVisitor.process(StackableAstVisitor.java:27)
	at io.prestosql.sql.analyzer.ExpressionAnalyzer$Visitor.process(ExpressionAnalyzer.java:333)
	at io.prestosql.sql.analyzer.ExpressionAnalyzer.analyze(ExpressionAnalyzer.java:276)
	at io.prestosql.sql.analyzer.ExpressionAnalyzer.analyzeExpression(ExpressionAnalyzer.java:1564)
	at io.prestosql.sql.analyzer.StatementAnalyzer$Visitor.analyzeExpression(StatementAnalyzer.java:2261)
	at io.prestosql.sql.analyzer.StatementAnalyzer$Visitor.analyzeSelectSingleColumn(StatementAnalyzer.java:2089)
	at io.prestosql.sql.analyzer.StatementAnalyzer$Visitor.analyzeSelect(StatementAnalyzer.java:1913)
	at io.prestosql.sql.analyzer.StatementAnalyzer$Visitor.visitQuerySpecification(StatementAnalyzer.java:1116)
	at io.prestosql.sql.analyzer.StatementAnalyzer$Visitor.visitQuerySpecification(StatementAnalyzer.java:283)
	at io.prestosql.sql.tree.QuerySpecification.accept(QuerySpecification.java:144)
	at io.prestosql.sql.tree.AstVisitor.process(AstVisitor.java:27)
	at io.prestosql.sql.analyzer.StatementAnalyzer$Visitor.process(StatementAnalyzer.java:298)
	at io.prestosql.sql.analyzer.StatementAnalyzer$Visitor.process(StatementAnalyzer.java:308)
	at io.prestosql.sql.analyzer.StatementAnalyzer$Visitor.visitQuery(StatementAnalyzer.java:804)
	at io.prestosql.sql.analyzer.StatementAnalyzer$Visitor.visitQuery(StatementAnalyzer.java:283)
	at io.prestosql.sql.tree.Query.accept(Query.java:107)
	at io.prestosql.sql.tree.AstVisitor.process(AstVisitor.java:27)
	at io.prestosql.sql.analyzer.StatementAnalyzer$Visitor.process(StatementAnalyzer.java:298)
	at io.prestosql.sql.analyzer.StatementAnalyzer.analyze(StatementAnalyzer.java:275)
	at io.prestosql.sql.analyzer.Analyzer.analyze(Analyzer.java:83)
	at io.prestosql.sql.analyzer.Analyzer.analyze(Analyzer.java:75)
	at io.prestosql.testing.LocalQueryRunner.createPlan(LocalQueryRunner.java:861)
	at io.prestosql.testing.LocalQueryRunner.createPlan(LocalQueryRunner.java:815)
	at io.prestosql.testing.LocalQueryRunner.createPlan(LocalQueryRunner.java:806)
	at io.prestosql.testing.LocalQueryRunner.createPlan(LocalQueryRunner.java:801)
	at io.prestosql.testing.LocalQueryRunner.executeInternal(LocalQueryRunner.java:641)
	at io.prestosql.testing.LocalQueryRunner.lambda$executeWithPlan$3(LocalQueryRunner.java:611)
	at io.prestosql.transaction.TransactionBuilder.execute(TransactionBuilder.java:150)
	at io.prestosql.testing.LocalQueryRunner.inTransaction(LocalQueryRunner.java:623)
	at io.prestosql.testing.LocalQueryRunner.executeWithPlan(LocalQueryRunner.java:611)
	at io.prestosql.testing.LocalQueryRunner.execute(LocalQueryRunner.java:605)
	at io.prestosql.testing.LocalQueryRunner.execute(LocalQueryRunner.java:599)
	at io.prestosql.sql.query.TestFunctionNamesWithDots.assertQuery(TestFunctionNamesWithDots.java:93)
	at io.prestosql.sql.query.TestFunctionNamesWithDots.testScalar(TestFunctionNamesWithDots.java:64)
Caused by: io.prestosql.spi.PrestoException: Function default.pretradedate not registered
	at io.prestosql.metadata.FunctionRegistry.resolveFunction(FunctionRegistry.java:739)

~~~

**Assistant**

~~~
Both defects are confirmed: `not registered` for the unquoted form, and `invalid name` from bytecode generation for the quoted one. Now the fix.
~~~

#### 23. edit

~~~
{
 "path": "presto-main/src/main/java/io/prestosql/metadata/FunctionRegistry.java",
 "old": "            return functionsByName.get(name);\n        }",
 "new": "            // Functions are registered under a single part name, which may contain dots. A reference to such a function\n            // can be written as a single delimited identifier (\"a.b\") or as a multi-part name (a.b).\n            return functionsByName.get(QualifiedName.of(name.toString()));\n        }"
}
~~~

**Result 23**

~~~
Edited presto-main/src/main/java/io/prestosql/metadata/FunctionRegistry.java (1 replacement(s)).
~~~

#### 24. edit

~~~
{
 "path": "presto-main/src/main/java/io/prestosql/metadata/FunctionRegistry.java",
 "old": "resolveCoercion(new Signature(name.getSuffix(), ",
 "new": "resolveCoercion(new Signature(name.toString(), "
}
~~~

**Result 24**

~~~
Edited presto-main/src/main/java/io/prestosql/metadata/FunctionRegistry.java (1 replacement(s)).
~~~

#### 25. edit

~~~
{
 "path": "presto-main/src/main/java/io/prestosql/sql/gen/BytecodeUtils.java",
 "old": "        return invokeDynamic(BOOTSTRAP_METHOD, ImmutableList.of(binding.getBindingId()), name, binding.getType());",
 "new": "        // The name is only informative, but it must be a valid method name in the JVM, while SQL function names can contain any character (e.g., a dot)\n        return invokeDynamic(BOOTSTRAP_METHOD, ImmutableList.of(binding.getBindingId()), toJavaIdentifierString(name), binding.getType());"
}
~~~

**Result 25**

~~~
Edited presto-main/src/main/java/io/prestosql/sql/gen/BytecodeUtils.java (1 replacement(s)).
~~~

#### 26. edit

~~~
{
 "path": "presto-main/src/main/java/io/prestosql/sql/gen/BytecodeUtils.java",
 "old": "import static io.airlift.bytecode.OpCode.NOP;",
 "new": "import static io.airlift.bytecode.BytecodeUtils.toJavaIdentifierString;\nimport static io.airlift.bytecode.OpCode.NOP;"
}
~~~

**Result 26**

~~~
Edited presto-main/src/main/java/io/prestosql/sql/gen/BytecodeUtils.java (1 replacement(s)).
~~~

#### 27. bash

~~~
{
 "command": "cd /testbed; mvn -o -q -pl presto-main -am test -DfailIfNoTests=false -Dtest='TestCustomFunctions,TestFunctionNamesWithDots,TestFunctionRegistry,TestExpressionCompiler,TestPageFunctionCompiler,TestInCodeGenerator,TestAnalyzer,TestLambdaExpression,TestCountNullAggregation,TestSessionFunctions,TestTryCast*,TestRow*,TestArrayOperators,TestJson*,TestFilteredAggregations,TestExpressionInterpreter,TestShowQueries,TestJoinCompiler,TestPolymorphicScalarFunction' 2>&1 | cut -c1-300 | grep -vE \"^\\s+at (org.testng|java|sun|org.apache)\" | tail -80; git status --short",
 "timeout_s": 3000
}
~~~

**Result 27**

~~~
exit code 0, 828.9s
2026-12-22T10:57:33.060-0600	INFO	pool-2-thread-2	io.airlift.log.Logging	Logging to stderr
2026-12-22T10:57:34.056-0600	INFO	pool-2-thread-2	io.prestosql.sql.gen.TestExpressionCompiler	FINISHED filterFunction in 632.87ms verified 0 expressions
2026-12-22T10:57:34.992-0600	INFO	pool-2-thread-2	io.prestosql.sql.gen.TestExpressionCompiler	FINISHED smokedTest in 925.47ms verified 0 expressions
2026-12-22T10:57:35.483-0600	INFO	pool-2-thread-2	io.prestosql.sql.gen.TestExpressionCompiler	FINISHED testAnd in 489.79ms verified 0 expressions
2026-12-22T10:57:45.272-0600	INFO	pool-2-thread-2	io.prestosql.sql.gen.TestExpressionCompiler	FINISHED testBinaryOperatorsBigintDecimal in 9.78s verified 0 expressions
2026-12-22T10:57:46.607-0600	INFO	pool-2-thread-2	io.prestosql.sql.gen.TestExpressionCompiler	FINISHED testBinaryOperatorsBoolean in 1.33s verified 0 expressions
2026-12-22T10:58:14.507-0600	INFO	pool-2-thread-2	io.prestosql.sql.gen.TestExpressionCompiler	FINISHED testBinaryOperatorsDecimalBigint in 27.89s verified 0 expressions
2026-12-22T10:58:57.014-0600	INFO	pool-2-thread-2	io.prestosql.tests.LogTestDurationListener	Test io.prestosql.sql.gen.TestExpressionCompiler::testBinaryOperatorsDecimalDouble took 42.49s
2026-12-22T10:58:57.029-0600	INFO	pool-2-thread-2	io.prestosql.sql.gen.TestExpressionCompiler	FINISHED testBinaryOperatorsDecimalDouble in 42.51s verified 0 expressions
2026-12-22T10:59:13.598-0600	INFO	pool-2-thread-2	io.prestosql.sql.gen.TestExpressionCompiler	FINISHED testBinaryOperatorsDecimalInteger in 16.56s verified 0 expressions
2026-12-22T10:59:40.897-0600	INFO	pool-2-thread-2	io.prestosql.sql.gen.TestExpressionCompiler	FINISHED testBinaryOperatorsDoubleDecimal in 27.29s verified 0 expressions
2026-12-22T11:00:11.422-0600	INFO	pool-2-thread-2	io.prestosql.tests.LogTestDurationListener	Test io.prestosql.sql.gen.TestExpressionCompiler::testBinaryOperatorsDoubleDouble took 30.52s
2026-12-22T11:00:11.436-0600	INFO	pool-2-thread-2	io.prestosql.sql.gen.TestExpressionCompiler	FINISHED testBinaryOperatorsDoubleDouble in 30.54s verified 0 expressions
2026-12-22T11:00:26.448-0600	INFO	pool-2-thread-2	io.prestosql.sql.gen.TestExpressionCompiler	FINISHED testBinaryOperatorsDoubleIntegral in 15.01s verified 0 expressions
2026-12-22T11:00:31.820-0600	INFO	pool-2-thread-2	io.prestosql.sql.gen.TestExpressionCompiler	FINISHED testBinaryOperatorsIntegerDecimal in 5.37s verified 0 expressions
2026-12-22T11:00:44.354-0600	INFO	pool-2-thread-2	io.prestosql.sql.gen.TestExpressionCompiler	FINISHED testBinaryOperatorsIntegralDouble in 12.53s verified 0 expressions
2026-12-22T11:01:00.739-0600	INFO	pool-2-thread-2	io.prestosql.sql.gen.TestExpressionCompiler	FINISHED testBinaryOperatorsIntegralIntegral in 16.38s verified 0 expressions
2026-12-22T11:01:09.101-0600	INFO	pool-2-thread-2	io.prestosql.sql.gen.TestExpressionCompiler	FINISHED testBinaryOperatorsString in 8.34s verified 0 expressions
2026-12-22T11:01:12.394-0600	INFO	pool-2-thread-2	io.prestosql.sql.gen.TestExpressionCompiler	FINISHED testCast in 3.28s verified 0 expressions
2026-12-22T11:01:13.051-0600	INFO	pool-2-thread-2	io.prestosql.sql.gen.TestExpressionCompiler	FINISHED testCoalesce in 653.57ms verified 0 expressions
2026-12-22T11:01:15.166-0600	INFO	pool-2-thread-2	io.prestosql.sql.gen.TestExpressionCompiler	FINISHED testExtract in 2.11s verified 0 expressions
2026-12-22T11:01:15.235-0600	INFO	pool-2-thread-2	io.prestosql.sql.gen.TestExpressionCompiler	FINISHED testFilterEmptyInput in 63.25ms verified 0 expressions
2026-12-22T11:01:31.158-0600	INFO	pool-2-thread-2	io.prestosql.sql.gen.TestExpressionCompiler	FINISHED testFunctionCall in 15.92s verified 0 expressions
2026-12-22T11:01:39.807-0600	INFO	pool-2-thread-2	io.prestosql.sql.gen.TestExpressionCompiler	FINISHED testFunctionCallJson in 8.64s verified 0 expressions
2026-12-22T11:01:44.758-0600	INFO	pool-2-thread-2	io.prestosql.sql.gen.TestExpressionCompiler	FINISHED testFunctionCallRegexp in 4.94s verified 0 expressions
2026-12-22T11:01:45.184-0600	INFO	pool-2-thread-2	io.prestosql.sql.gen.TestExpressionCompiler	FINISHED testFunctionWithSessionCall in 417.53ms verified 0 expressions
2026-12-22T11:01:58.216-0600	INFO	pool-2-thread-2	io.prestosql.sql.gen.TestExpressionCompiler	FINISHED testHugeIn in 13.02s verified 0 expressions
2026-12-22T11:02:04.302-0600	INFO	pool-2-thread-2	io.prestosql.sql.gen.TestExpressionCompiler	FINISHED testIf in 6.05s verified 0 expressions
2026-12-22T11:02:43.565-0600	INFO	pool-2-thread-2	io.prestosql.tests.LogTestDurationListener	Test io.prestosql.sql.gen.TestExpressionCompiler::testIn took 39.22s
2026-12-22T11:02:43.726-0600	INFO	pool-2-thread-2	io.prestosql.sql.gen.TestExpressionCompiler	FINISHED testIn in 39.41s verified 0 expressions
2026-12-22T11:02:56.368-0600	INFO	pool-2-thread-2	io.prestosql.sql.gen.TestExpressionCompiler	FINISHED testInComplexTypes in 12.58s verified 0 expressions
2026-12-22T11:02:58.530-0600	INFO	pool-2-thread-2	io.prestosql.sql.gen.TestExpressionCompiler	FINISHED testLike in 2.15s verified 0 expressions
2026-12-22T11:03:03.535-0600	INFO	pool-2-thread-2	io.prestosql.sql.gen.TestExpressionCompiler	FINISHED testNestedColumnFilter in 5.00s verified 0 expressions
2026-12-22T11:03:03.874-0600	INFO	pool-2-thread-2	io.prestosql.sql.gen.TestExpressionCompiler	FINISHED testNot in 325.57ms verified 0 expressions
2026-12-22T11:03:04.415-0600	INFO	pool-2-thread-2	io.prestosql.sql.gen.TestExpressionCompiler	FINISHED testNullif in 527.91ms verified 0 expressions
2026-12-22T11:03:04.810-0600	INFO	pool-2-thread-2	io.prestosql.sql.gen.TestExpressionCompiler	FINISHED testOr in 387.58ms verified 0 expressions
2026-12-22T11:04:38.255-0600	INFO	pool-2-thread-2	io.prestosql.tests.LogTestDurationListener	Test io.prestosql.sql.gen.TestExpressionCompiler::testSearchCaseMultiple took 1.56m
2026-12-22T11:04:38.399-0600	INFO	pool-2-thread-2	io.prestosql.sql.gen.TestExpressionCompiler	FINISHED testSearchCaseMultiple in 1.56m verified 0 expressions
2026-12-22T11:06:12.302-0600	INFO	pool-2-thread-2	io.prestosql.tests.LogTestDurationListener	Test io.prestosql.sql.gen.TestExpressionCompiler::testSearchCaseSingle took 1.56m
2026-12-22T11:06:12.371-0600	INFO	pool-2-thread-2	io.prestosql.sql.gen.TestExpressionCompiler	FINISHED testSearchCaseSingle in 1.57m verified 0 expressions
2026-12-22T11:06:40.573-0600	INFO	pool-2-thread-2	io.prestosql.sql.gen.TestExpressionCompiler	FINISHED testSimpleCase in 28.18s verified 0 expressions
2026-12-22T11:07:00.300-0600	INFO	pool-2-thread-2	io.prestosql.sql.gen.TestExpressionCompiler	FINISHED testTernaryOperatorsDecimalDouble in 19.70s verified 0 expressions
2026-12-22T11:08:02.117-0600	INFO	pool-2-thread-2	io.prestosql.tests.LogTestDurationListener	Test io.prestosql.sql.gen.TestExpressionCompiler::testTernaryOperatorsDoubleDouble took 1.03m
2026-12-22T11:08:02.140-0600	INFO	pool-2-thread-2	io.prestosql.sql.gen.TestExpressionCompiler	FINISHED testTernaryOperatorsDoubleDouble in 1.03m verified 0 expressions
2026-12-22T11:08:06.091-0600	INFO	pool-2-thread-2	io.prestosql.sql.gen.TestExpressionCompiler	FINISHED testTernaryOperatorsLongDecimal in 3.94s verified 0 expressions
2026-12-22T11:08:29.055-0600	INFO	pool-2-thread-2	io.prestosql.sql.gen.TestExpressionCompiler	FINISHED testTernaryOperatorsLongDouble in 22.95s verified 0 expressions
2026-12-22T11:08:37.719-0600	INFO	pool-2-thread-2	io.prestosql.sql.gen.TestExpressionCompiler	FINISHED testTernaryOperatorsLongLong in 8.63s verified 0 expressions
2026-12-22T11:08:40.794-0600	INFO	pool-2-thread-2	io.prestosql.sql.gen.TestExpressionCompiler	FINISHED testTernaryOperatorsString in 3.06s verified 0 expressions
2026-12-22T11:08:41.354-0600	INFO	pool-2-thread-2	io.prestosql.sql.gen.TestExpressionCompiler	FINISHED testTryCast in 557.05ms verified 0 expressions
2026-12-22T11:08:43.089-0600	INFO	pool-2-thread-2	io.prestosql.sql.gen.TestExpressionCompiler	FINISHED testUnaryOperators in 1.73s verified 0 expressions
2026-12-22T11:08:43.094-0600	WARN	pool-2-thread-2	io.prestosql.tests.LogTestDurationListener	Tests from io.prestosql.sql.gen.TestExpressionCompiler took 11.17m
 M presto-main/src/main/java/io/prestosql/metadata/FunctionRegistry.java
 M presto-main/src/main/java/io/prestosql/sql/gen/BytecodeUtils.java
 M presto-main/src/test/java/io/prestosql/operator/scalar/CustomFunctions.java
 M presto-main/src/test/java/io/prestosql/operator/scalar/TestCustomFunctions.java
?? presto-main/src/test/java/io/prestosql/sql/query/TestFunctionNamesWithDots.java

~~~

#### 28. bash

~~~
cd /testbed; ls -t presto-main/target/surefire-reports/*.xml | head -3; grep -ho '<testsuite [^>]*' presto-main/target/surefire-reports/TEST-*.xml | grep -oE '(name|tests|failures|errors|skipped)="[^"]*"' | paste -sd' '; grep -c "TestFunctionNamesWithDots\|TestCustomFunctions" presto-main/target/surefire-reports/TEST-*.xml; git diff -- presto-main/src/main
~~~

**Result 28**

~~~
exit code 0, 0.3s
presto-main/target/surefire-reports/TEST-TestSuite.xml
presto-main/target/surefire-reports/testng-results.xml
presto-main/target/surefire-reports/testng-failed.xml
name="TestSuite" tests="403" errors="0" skipped="0" failures="0" name="io.prestosql.tests.TestVerifyPrestoMainTestSetup" tests="1" errors="0" skipped="0" failures="0"
presto-main/target/surefire-reports/TEST-TestSuite.xml:11
presto-main/target/surefire-reports/TEST-io.prestosql.tests.TestVerifyPrestoMainTestSetup.xml:0
diff --git a/presto-main/src/main/java/io/prestosql/metadata/FunctionRegistry.java b/presto-main/src/main/java/io/prestosql/metadata/FunctionRegistry.java
index e5ea57abd3..f53621e0fe 100644
--- a/presto-main/src/main/java/io/prestosql/metadata/FunctionRegistry.java
+++ b/presto-main/src/main/java/io/prestosql/metadata/FunctionRegistry.java
@@ -1056,7 +1056,7 @@ public class FunctionRegistry

     public ResolvedFunction getCoercion(QualifiedName name, Type fromType, Type toType)
     {
-        ResolvedFunction resolvedFunction = resolveCoercion(new Signature(name.getSuffix(), toType.getTypeSignature(), ImmutableList.of(fromType.getTypeSignature())));
+        ResolvedFunction resolvedFunction = resolveCoercion(new Signature(name.toString(), toType.getTypeSignature(), ImmutableList.of(fromType.getTypeSignature())));
         getScalarFunctionImplementation(resolvedFunction);
         return resolvedFunction;
     }
@@ -1173,7 +1173,9 @@ public class FunctionRegistry

         public Collection<FunctionMetadata> get(QualifiedName name)
         {
-            return functionsByName.get(name);
+            // Functions are registered under a single part name, which may contain dots. A reference to such a function
+            // can be written as a single delimited identifier ("a.b") or as a multi-part name (a.b).
+            return functionsByName.get(QualifiedName.of(name.toString()));
         }

         public SqlFunction get(FunctionId functionId)
diff --git a/presto-main/src/main/java/io/prestosql/sql/gen/BytecodeUtils.java b/presto-main/src/main/java/io/prestosql/sql/gen/BytecodeUtils.java
index 95c6fec9db..9dff36c2a3 100644
--- a/presto-main/src/main/java/io/prestosql/sql/gen/BytecodeUtils.java
+++ b/presto-main/src/main/java/io/prestosql/sql/gen/BytecodeUtils.java
@@ -43,6 +43,7 @@ import java.util.Optional;

 import static com.google.common.base.Preconditions.checkArgument;
 import static com.google.common.base.Preconditions.checkState;
+import static io.airlift.bytecode.BytecodeUtils.toJavaIdentifierString;
 import static io.airlift.bytecode.OpCode.NOP;
 import static io.airlift.bytecode.expression.BytecodeExpressions.constantFalse;
 import static io.airlift.bytecode.expression.BytecodeExpressions.constantTrue;
@@ -335,7 +336,8 @@ public final class BytecodeUtils

     public static BytecodeExpression invoke(Binding binding, String name)
     {
-        return invokeDynamic(BOOTSTRAP_METHOD, ImmutableList.of(binding.getBindingId()), name, binding.getType());
+        // The name is only informative, but it must be a valid method name in the JVM, while SQL function names can contain any character (e.g., a dot)
+        return invokeDynamic(BOOTSTRAP_METHOD, ImmutableList.of(binding.getBindingId()), toJavaIdentifierString(name), binding.getType());
     }

     public static BytecodeExpression invoke(Binding binding, Signature signature)

~~~

**Assistant**

~~~
Functions with a dot in their name or alias now work, so the issue's `default.pretradedate(...)` resolves and runs. It works written either as `default.pretradedate(x)` or as `"default.pretradedate"(x)`. My new tests and the related existing tests in `presto-main` pass (403 tests); I did not run the full module suite.

There were two separate bugs:

- **Function not found (the error in the issue):** functions are registered under one name that may contain dots, but `default.pretradedate(...)` is parsed as a two-part name, so the two never matched. `FunctionRegistry` now looks up the full dotted name. This covers scalar, aggregate and window functions. I made the by-name coercion lookup use the full name too.
- **Compilation failure:** the quoted form was found, but then failed with `invalid name`. The SQL name was used directly as a JVM method name, which can't contain characters such as `.`, `;`, `[` or `/`. `BytecodeUtils.invoke` now replaces those characters. That name is only a label, so it doesn't affect which function runs.

The qualifier still counts as part of the name: `other.pretradedate(1)` and `default.custom_add(1, 2)` still report "not registered".

Because both forms map to the same function, `a.b(...)` and `"a.b"(...)` can't be registered as two different functions.

I added cases to `TestCustomFunctions` and a new `TestFunctionNamesWithDots`. They cover both ways of writing the name, upper/lower case, nulls, special characters, lambdas, `GROUP BY`, `DISTINCT`, `FILTER`, `HAVING` and window use.
~~~

Session completed.
