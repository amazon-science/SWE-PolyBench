# trinodb__trino-3859

Local evaluation result: resolved.

Submitted patch SHA-256: `f16cf9bb66fe3c56cfa95face5872e7ad806fcab7f644c42b11fcb41bfbb930c`

## Submitted run

Claude Code 2.1.355 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
git log --oneline | head -3; git status --short | head; grep -rln "sql.tree.Format;\|visitFormat\|FormatFunction\|FORMAT_FUNCTION" --include=*.java .; grep -rn "sql.tree.TryExpression;\|sql.tree.AtTimeZone;\|sql.tree.CurrentUser;\|sql.tree.CurrentPath;" --include=*.java . | grep -v "/tree/"
~~~

#### 2. bash

~~~
f=$(find . -name QueryPlanner.java | grep planner); cat $f | sed -n 1,900p; cat $(find . -name AggregationAnalyzer.java)
~~~

#### 3. bash

~~~
cat $(find . -name ExpressionTreeUtils.java) $(find . -name DefaultTraversalVisitor.java) $(find . -name TranslationMap.java) $(find . -name DesugarAtTimeZoneRewriter.java)
~~~

**Result 1**

~~~
exit code 0, 1.9s
2f902bd6b0 Adds Prometheus connector
703f10d11e Unwrap Rubix CachingFileSystem
a13b34c96f Avoid repeated calls to ConnectorMetadata#getTableProperties()
./presto-main/src/main/java/io/prestosql/operator/scalar/FormatFunction.java
./presto-main/src/main/java/io/prestosql/metadata/FunctionRegistry.java
./presto-main/src/main/java/io/prestosql/sql/planner/iterative/rule/CanonicalizeExpressionRewriter.java
./presto-main/src/main/java/io/prestosql/sql/analyzer/ExpressionAnalyzer.java
./presto-main/src/test/java/io/prestosql/operator/scalar/TestFormatFunction.java
./presto-parser/src/main/java/io/prestosql/sql/parser/AstBuilder.java
./presto-parser/src/main/java/io/prestosql/sql/tree/Format.java
./presto-parser/src/main/java/io/prestosql/sql/tree/ExpressionTreeRewriter.java
./presto-parser/src/main/java/io/prestosql/sql/tree/AstVisitor.java
./presto-parser/src/main/java/io/prestosql/sql/ExpressionFormatter.java
./presto-parser/src/test/java/io/prestosql/sql/parser/TestSqlParser.java
./presto-main/src/main/java/io/prestosql/sql/planner/DesugarTryExpressionRewriter.java:28:import io.prestosql.sql.tree.TryExpression;
./presto-main/src/main/java/io/prestosql/sql/planner/optimizations/PredicatePushDown.java:62:import io.prestosql.sql.tree.TryExpression;
./presto-main/src/main/java/io/prestosql/sql/planner/sanity/SugarFreeChecker.java:26:import io.prestosql.sql.tree.AtTimeZone;
./presto-main/src/main/java/io/prestosql/sql/planner/sanity/SugarFreeChecker.java:27:import io.prestosql.sql.tree.CurrentPath;
./presto-main/src/main/java/io/prestosql/sql/planner/sanity/SugarFreeChecker.java:28:import io.prestosql.sql.tree.CurrentUser;
./presto-main/src/main/java/io/prestosql/sql/planner/sanity/SugarFreeChecker.java:34:import io.prestosql.sql.tree.TryExpression;
./presto-main/src/main/java/io/prestosql/sql/planner/NullabilityAnalyzer.java:27:import io.prestosql.sql.tree.TryExpression;
./presto-main/src/main/java/io/prestosql/sql/planner/iterative/rule/DesugarCurrentPath.java:18:import io.prestosql.sql.tree.CurrentPath;
./presto-main/src/main/java/io/prestosql/sql/planner/iterative/rule/DesugarCurrentUser.java:18:import io.prestosql.sql.tree.CurrentUser;
./presto-main/src/main/java/io/prestosql/sql/planner/iterative/rule/InlineProjections.java:30:import io.prestosql.sql.tree.TryExpression;
./presto-main/src/main/java/io/prestosql/sql/planner/ExpressionInterpreter.java:58:import io.prestosql.sql.tree.CurrentPath;
./presto-main/src/main/java/io/prestosql/sql/planner/ExpressionInterpreter.java:59:import io.prestosql.sql.tree.CurrentUser;
./presto-main/src/main/java/io/prestosql/sql/planner/DesugarAtTimeZoneRewriter.java:20:import io.prestosql.sql.tree.AtTimeZone;
./presto-main/src/main/java/io/prestosql/sql/analyzer/AggregationAnalyzer.java:23:import io.prestosql.sql.tree.AtTimeZone;
./presto-main/src/main/java/io/prestosql/sql/analyzer/AggregationAnalyzer.java:58:import io.prestosql.sql.tree.TryExpression;
./presto-main/src/main/java/io/prestosql/sql/analyzer/ExpressionAnalyzer.java:51:import io.prestosql.sql.tree.AtTimeZone;
./presto-main/src/main/java/io/prestosql/sql/analyzer/ExpressionAnalyzer.java:60:import io.prestosql.sql.tree.CurrentPath;
./presto-main/src/main/java/io/prestosql/sql/analyzer/ExpressionAnalyzer.java:62:import io.prestosql.sql.tree.CurrentUser;
./presto-main/src/main/java/io/prestosql/sql/analyzer/ExpressionAnalyzer.java:105:import io.prestosql.sql.tree.TryExpression;
./presto-main/src/test/java/io/prestosql/sql/planner/TestDesugarTryExpressionRewriter.java:26:import io.prestosql.sql.tree.TryExpression;
./presto-main/src/test/java/io/prestosql/sql/planner/assertions/ExpressionVerifier.java:48:import io.prestosql.sql.tree.TryExpression;
./presto-parser/src/main/java/io/prestosql/sql/parser/AstBuilder.java:27:import io.prestosql.sql.tree.AtTimeZone;
./presto-parser/src/main/java/io/prestosql/sql/parser/AstBuilder.java:47:import io.prestosql.sql.tree.CurrentPath;
./presto-parser/src/main/java/io/prestosql/sql/parser/AstBuilder.java:49:import io.prestosql.sql.tree.CurrentUser;
./presto-parser/src/main/java/io/prestosql/sql/parser/AstBuilder.java:177:import io.prestosql.sql.tree.TryExpression;
./presto-parser/src/main/java/io/prestosql/sql/ExpressionFormatter.java:24:import io.prestosql.sql.tree.AtTimeZone;
./presto-parser/src/main/java/io/prestosql/sql/ExpressionFormatter.java:34:import io.prestosql.sql.tree.CurrentPath;
./presto-parser/src/main/java/io/prestosql/sql/ExpressionFormatter.java:36:import io.prestosql.sql.tree.CurrentUser;
./presto-parser/src/main/java/io/prestosql/sql/ExpressionFormatter.java:87:import io.prestosql.sql.tree.TryExpression;
./presto-parser/src/test/java/io/prestosql/sql/parser/TestSqlParser.java:26:import io.prestosql.sql.tree.AtTimeZone;

~~~

**Result 2**

~~~
exit code 0, 0.4s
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
package io.prestosql.sql.planner;

import com.google.common.collect.ImmutableList;
import com.google.common.collect.ImmutableMap;
import com.google.common.collect.ImmutableSet;
import com.google.common.collect.Iterables;
import com.google.common.collect.Sets;
import io.prestosql.Session;
import io.prestosql.metadata.Metadata;
import io.prestosql.metadata.TableHandle;
import io.prestosql.spi.block.SortOrder;
import io.prestosql.spi.connector.ColumnHandle;
import io.prestosql.spi.type.Type;
import io.prestosql.sql.analyzer.Analysis;
import io.prestosql.sql.analyzer.Analysis.SelectExpression;
import io.prestosql.sql.analyzer.Field;
import io.prestosql.sql.analyzer.FieldId;
import io.prestosql.sql.analyzer.RelationType;
import io.prestosql.sql.analyzer.Scope;
import io.prestosql.sql.planner.plan.AggregationNode;
import io.prestosql.sql.planner.plan.AggregationNode.Aggregation;
import io.prestosql.sql.planner.plan.Assignments;
import io.prestosql.sql.planner.plan.DeleteNode;
import io.prestosql.sql.planner.plan.FilterNode;
import io.prestosql.sql.planner.plan.GroupIdNode;
import io.prestosql.sql.planner.plan.LimitNode;
import io.prestosql.sql.planner.plan.OffsetNode;
import io.prestosql.sql.planner.plan.ProjectNode;
import io.prestosql.sql.planner.plan.SortNode;
import io.prestosql.sql.planner.plan.TableWriterNode.DeleteTarget;
import io.prestosql.sql.planner.plan.ValuesNode;
import io.prestosql.sql.planner.plan.WindowNode;
import io.prestosql.sql.tree.Cast;
import io.prestosql.sql.tree.Delete;
import io.prestosql.sql.tree.Expression;
import io.prestosql.sql.tree.FetchFirst;
import io.prestosql.sql.tree.FieldReference;
import io.prestosql.sql.tree.FrameBound;
import io.prestosql.sql.tree.FunctionCall;
import io.prestosql.sql.tree.FunctionCall.NullTreatment;
import io.prestosql.sql.tree.GroupingOperation;
import io.prestosql.sql.tree.LambdaArgumentDeclaration;
import io.prestosql.sql.tree.LambdaExpression;
import io.prestosql.sql.tree.Node;
import io.prestosql.sql.tree.NodeRef;
import io.prestosql.sql.tree.Offset;
import io.prestosql.sql.tree.OrderBy;
import io.prestosql.sql.tree.Query;
import io.prestosql.sql.tree.QuerySpecification;
import io.prestosql.sql.tree.SortItem;
import io.prestosql.sql.tree.SymbolReference;
import io.prestosql.sql.tree.Table;
import io.prestosql.sql.tree.Window;
import io.prestosql.sql.tree.WindowFrame;
import io.prestosql.type.TypeCoercion;

import java.util.ArrayList;
import java.util.HashMap;
import java.util.Iterator;
import java.util.LinkedHashMap;
import java.util.List;
import java.util.Map;
import java.util.Optional;
import java.util.Set;
import java.util.stream.IntStream;

import static com.google.common.base.MoreObjects.firstNonNull;
import static com.google.common.collect.ImmutableList.toImmutableList;
import static com.google.common.collect.ImmutableMap.toImmutableMap;
import static com.google.common.collect.ImmutableSet.toImmutableSet;
import static com.google.common.collect.Streams.stream;
import static io.prestosql.SystemSessionProperties.isSkipRedundantSort;
import static io.prestosql.spi.type.BigintType.BIGINT;
import static io.prestosql.spi.type.VarbinaryType.VARBINARY;
import static io.prestosql.sql.NodeUtils.getSortItemsFromOrderBy;
import static io.prestosql.sql.analyzer.TypeSignatureTranslator.toSqlType;
import static io.prestosql.sql.planner.OrderingScheme.sortItemToSortOrder;
import static io.prestosql.sql.planner.plan.AggregationNode.groupingSets;
import static io.prestosql.sql.planner.plan.AggregationNode.singleGroupingSet;
import static java.util.Objects.requireNonNull;

class QueryPlanner
{
    private final Analysis analysis;
    private final SymbolAllocator symbolAllocator;
    private final PlanNodeIdAllocator idAllocator;
    private final Map<NodeRef<LambdaArgumentDeclaration>, Symbol> lambdaDeclarationToSymbolMap;
    private final Metadata metadata;
    private final TypeCoercion typeCoercion;
    private final Session session;
    private final SubqueryPlanner subqueryPlanner;

    QueryPlanner(
            Analysis analysis,
            SymbolAllocator symbolAllocator,
            PlanNodeIdAllocator idAllocator,
            Map<NodeRef<LambdaArgumentDeclaration>, Symbol> lambdaDeclarationToSymbolMap,
            Metadata metadata,
            Session session)
    {
        requireNonNull(analysis, "analysis is null");
        requireNonNull(symbolAllocator, "symbolAllocator is null");
        requireNonNull(idAllocator, "idAllocator is null");
        requireNonNull(lambdaDeclarationToSymbolMap, "lambdaDeclarationToSymbolMap is null");
        requireNonNull(metadata, "metadata is null");
        requireNonNull(session, "session is null");

        this.analysis = analysis;
        this.symbolAllocator = symbolAllocator;
        this.idAllocator = idAllocator;
        this.lambdaDeclarationToSymbolMap = lambdaDeclarationToSymbolMap;
        this.metadata = metadata;
        this.typeCoercion = new TypeCoercion(metadata::getType);
        this.session = session;
        this.subqueryPlanner = new SubqueryPlanner(analysis, symbolAllocator, idAllocator, lambdaDeclarationToSymbolMap, metadata, session);
    }

    public RelationPlan plan(Query query)
    {
        PlanBuilder builder = planQueryBody(query);

        List<Expression> orderBy = analysis.getOrderByExpressions(query);
        builder = handleSubqueries(builder, query, orderBy);

        List<SelectExpression> selectEx
...[52405 characters omitted]...
erride
        protected Boolean visitWindow(Window node, Void context)
        {
            for (Expression expression : node.getPartitionBy()) {
                if (!process(expression, context)) {
                    throw semanticException(EXPRESSION_NOT_AGGREGATE,
                            expression,
                            "PARTITION BY expression '%s' must be an aggregate expression or appear in GROUP BY clause",
                            expression);
                }
            }

            for (SortItem sortItem : getSortItemsFromOrderBy(node.getOrderBy())) {
                Expression expression = sortItem.getSortKey();
                if (!process(expression, context)) {
                    throw semanticException(EXPRESSION_NOT_AGGREGATE,
                            expression,
                            "ORDER BY expression '%s' must be an aggregate expression or appear in GROUP BY clause",
                            expression);
                }
            }

            if (node.getFrame().isPresent()) {
                process(node.getFrame().get(), context);
            }

            return true;
        }

        @Override
        protected Boolean visitWindowFrame(WindowFrame node, Void context)
        {
            Optional<Expression> start = node.getStart().getValue();
            if (start.isPresent()) {
                if (!process(start.get(), context)) {
                    throw semanticException(EXPRESSION_NOT_AGGREGATE, start.get(), "Window frame start must be an aggregate expression or appear in GROUP BY clause");
                }
            }
            if (node.getEnd().isPresent() && node.getEnd().get().getValue().isPresent()) {
                Expression endValue = node.getEnd().get().getValue().get();
                if (!process(endValue, context)) {
                    throw semanticException(EXPRESSION_NOT_AGGREGATE, endValue, "Window frame end must be an aggregate expression or appear in GROUP BY clause");
                }
            }

            return true;
        }

        @Override
        protected Boolean visitIdentifier(Identifier node, Void context)
        {
            if (analysis.getLambdaArgumentReferences().containsKey(NodeRef.of(node))) {
                return true;
            }

            if (!hasReferencesToScope(node, analysis, sourceScope)) {
                // reference to outer scope is group-invariant
                return true;
            }

            return isGroupingKey(node);
        }

        @Override
        protected Boolean visitDereferenceExpression(DereferenceExpression node, Void context)
        {
            if (!hasReferencesToScope(node, analysis, sourceScope)) {
                // reference to outer scope is group-invariant
                return true;
            }

            if (columnReferences.containsKey(NodeRef.<Expression>of(node))) {
                return isGroupingKey(node);
            }

            // Allow SELECT col1.f1 FROM table1 GROUP BY col1
            return process(node.getBase(), context);
        }

        private boolean isGroupingKey(Expression node)
        {
            FieldId fieldId = columnReferences.get(NodeRef.of(node));
            requireNonNull(fieldId, () -> "No FieldId for " + node);

            if (orderByScope.isPresent() && isFieldFromScope(fieldId, orderByScope.get())) {
                return true;
            }

            return groupingFields.contains(fieldId);
        }

        @Override
        protected Boolean visitFieldReference(FieldReference node, Void context)
        {
            if (orderByScope.isPresent()) {
                return true;
            }

            FieldId fieldId = requireNonNull(columnReferences.get(NodeRef.<Expression>of(node)), "No FieldId for FieldReference");
            boolean inGroup = groupingFields.contains(fieldId);
            if (!inGroup) {
                Field field = sourceScope.getRelationType().getFieldByIndex(node.getFieldIndex());

                String column;
                if (field.getName().isEmpty()) {
                    column = Integer.toString(node.getFieldIndex() + 1);
                }
                else if (field.getRelationAlias().isPresent()) {
                    column = format("'%s.%s'", field.getRelationAlias().get(), field.getName().get());
                }
                else {
                    column = "'" + field.getName().get() + "'";
                }

                throw semanticException(EXPRESSION_NOT_AGGREGATE, node, "Column %s not in GROUP BY clause", column);
            }
            return inGroup;
        }

        @Override
        protected Boolean visitArithmeticUnary(ArithmeticUnaryExpression node, Void context)
        {
            return process(node.getValue(), context);
        }

        @Override
        protected Boolean visitNotExpression(NotExpression node, Void context)
        {
            return process(node.getValue(), context);
        }

        @Override
        protected Boolean visitLogicalBinaryExpression(LogicalBinaryExpression node, Void context)
        {
            return process(node.getLeft(), context) && process(node.getRight(), context);
        }

        @Override
        protected Boolean visitIfExpression(IfExpression node, Void context)
        {
            ImmutableList.Builder<Expression> expressions = ImmutableList.<Expression>builder()
                    .add(node.getCondition())
                    .add(node.getTrueValue());

            if (node.getFalseValue().isPresent()) {
                expressions.add(node.getFalseValue().get());
            }

            return expressions.build().stream().allMatch(expression -> process(expression, context));
        }

        @Override
        protected Boolean visitSimpleCaseExpression(SimpleCaseExpression node, Void context)
        {
            if (!process(node.getOperand(), context)) {
                return false;
            }

            for (WhenClause whenClause : node.getWhenClauses()) {
                if (!process(whenClause.getOperand(), context) || !process(whenClause.getResult(), context)) {
                    return false;
                }
            }

            if (node.getDefaultValue().isPresent() && !process(node.getDefaultValue().get(), context)) {
                return false;
            }

            return true;
        }

        @Override
        protected Boolean visitSearchedCaseExpression(SearchedCaseExpression node, Void context)
        {
            for (WhenClause whenClause : node.getWhenClauses()) {
                if (!process(whenClause.getOperand(), context) || !process(whenClause.getResult(), context)) {
                    return false;
                }
            }

            return node.getDefaultValue().isEmpty() || process(node.getDefaultValue().get(), context);
        }

        @Override
        protected Boolean visitTryExpression(TryExpression node, Void context)
        {
            return process(node.getInnerExpression(), context);
        }

        @Override
        protected Boolean visitRow(Row node, final Void context)
        {
            return node.getItems().stream()
                    .allMatch(item -> process(item, context));
        }

        @Override
        protected Boolean visitParameter(Parameter node, Void context)
        {
            if (analysis.isDescribe()) {
                return true;
            }
            Map<NodeRef<Parameter>, Expression> parameters = analysis.getParameters();
            checkArgument(node.getPosition() < parameters.size(), "Invalid parameter number %s, max values is %s", node.getPosition(), parameters.size() - 1);
            return process(parameters.get(NodeRef.of(node)), context);
        }

        @Override
        protected Boolean visitGroupingOperation(GroupingOperation node, Void context)
        {
            // ensure that no output fields are referenced from ORDER BY clause
            if (orderByScope.isPresent()) {
                node.getGroupingColumns().forEach(groupingColumn -> verifyNoOrderByReferencesToOutputColumns(
                        groupingColumn,
                        INVALID_ARGUMENTS,
                        "Invalid reference to output of SELECT clause from grouping() expression in ORDER BY"));
            }

            Optional<Expression> argumentNotInGroupBy = node.getGroupingColumns().stream()
                    .filter(argument -> !columnReferences.containsKey(NodeRef.of(argument)) || !isGroupingKey(argument))
                    .findAny();
            if (argumentNotInGroupBy.isPresent()) {
                throw semanticException(
                        INVALID_ARGUMENTS,
                        node,
                        "The arguments to GROUPING() must be expressions referenced by the GROUP BY at the associated query level. Mismatch due to %s.",
                        argumentNotInGroupBy.get());
            }
            return true;
        }

        @Override
        public Boolean process(Node node, @Nullable Void context)
        {
            if (expressions.stream().anyMatch(node::equals)
                    && (orderByScope.isEmpty() || !hasOrderByReferencesToOutputColumns(node))
                    && !hasFreeReferencesToLambdaArgument(node, analysis)) {
                return true;
            }

            return super.process(node, context);
        }
    }

    private boolean hasOrderByReferencesToOutputColumns(Node node)
    {
        return hasReferencesToScope(node, analysis, orderByScope.get());
    }

    private void verifyNoOrderByReferencesToOutputColumns(Node node, StandardErrorCode errorCode, String errorString)
    {
        getReferencesToScope(node, analysis, orderByScope.get())
                .findFirst()
                .ifPresent(expression -> {
                    throw semanticException(errorCode, expression, errorString);
                });
    }
}

~~~

**Result 3**

~~~
exit code 0, 0.5s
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
package io.prestosql.sql.analyzer;

import com.google.common.collect.ImmutableList;
import io.prestosql.metadata.Metadata;
import io.prestosql.spi.Location;
import io.prestosql.sql.tree.DefaultExpressionTraversalVisitor;
import io.prestosql.sql.tree.DereferenceExpression;
import io.prestosql.sql.tree.Expression;
import io.prestosql.sql.tree.FunctionCall;
import io.prestosql.sql.tree.Identifier;
import io.prestosql.sql.tree.Node;
import io.prestosql.sql.tree.QualifiedName;

import java.util.List;
import java.util.Optional;
import java.util.function.Predicate;

import static com.google.common.base.Predicates.alwaysTrue;
import static com.google.common.collect.ImmutableList.toImmutableList;
import static com.google.common.collect.Streams.stream;
import static java.util.Objects.requireNonNull;

public final class ExpressionTreeUtils
{
    private ExpressionTreeUtils() {}

    static List<FunctionCall> extractAggregateFunctions(Iterable<? extends Node> nodes, Metadata metadata)
    {
        return extractExpressions(nodes, FunctionCall.class, function -> isAggregation(function, metadata));
    }

    static List<FunctionCall> extractWindowFunctions(Iterable<? extends Node> nodes)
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
                && functionCall.getWindow().isEmpty())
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

        return stream(nodes)
                .flatMap(node -> linearizeNodes(node).stream())
                .filter(clazz::isInstance)
                .map(clazz::cast)
                .filter(predicate)
                .collect(toImmutableList());
    }

    private static List<Node> linearizeNodes(Node node)
    {
        ImmutableList.Builder<Node> nodes = ImmutableList.builder();
        new DefaultExpressionTraversalVisitor<Void>()
        {
            @Override
            public Void process(Node node, Void context)
            {
                super.process(node, context);
                nodes.add(node);
                return null;
            }
        }.process(node, null);
        return nodes.build();
    }

    public static Optional<Location> extractLocation(Node node)
    {
        return node.getLocation()
                .map(location -> new Location(location.getLineNumber(), location.getColumnNumber()));
    }

    public static QualifiedName asQualifiedName(Expression expression)
    {
        QualifiedName name = null;
        if (expression instanceof Identifier) {
            name = QualifiedName.of(((Identifier) expression).getValue());
        }
        else if (expression instanceof DereferenceExpression) {
            name = DereferenceExpression.getQualifiedName((DereferenceExpression) expression);
        }
        return name;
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
package io.prestosql.sql.tree;

public abstract class DefaultTraversalVisitor<C>
        extends AstVisitor<Void, C>
{
    @Override
    protected Void visitExtract(Extract node, C context)
    {
        process(node.getExpression(), context);
        return null;
    }

    @Override
    protected Void visitCast(Cast node, C context)
    {
        process(node.getExpression(), context);
        return null;
    }

    @Override
    protected Void visitArithmeticBinary(ArithmeticBinaryExpression node, C context)
    {
        process(node.getLeft(), context);
        process(node.getRight(), context);

        return null;
    }

    @Override
    protected Void visitBetweenPredicate(BetweenPredicate node, C context)
    {
        process(node.getValue(), context);
        process(node.getMin(), context);
        process(node.getMax(), context);

        return null;
    }

    @Override
    protected Void visitCoalesceExpression(CoalesceExpression node, C context)
    {
        for (Expression operand : node.getOperands()) {
            process(operand, context);
        }

        return null;
    }

    @Override
    protected Void visitA
...[21915 characters omitted]...
sary(node, rewrittenExpression);
            }

            @Override
            public Expression rewriteFieldReference(FieldReference node, Void context, ExpressionTreeRewriter<Void> treeRewriter)
            {
                Symbol symbol = rewriteBase.getSymbol(node.getFieldIndex());
                checkState(symbol != null, "No symbol mapping for node '%s' (%s)", node, node.getFieldIndex());
                return symbol.toSymbolReference();
            }

            @Override
            public Expression rewriteIdentifier(Identifier node, Void context, ExpressionTreeRewriter<Void> treeRewriter)
            {
                LambdaArgumentDeclaration referencedLambdaArgumentDeclaration = analysis.getLambdaArgumentReference(node);
                if (referencedLambdaArgumentDeclaration != null) {
                    Symbol symbol = lambdaDeclarationToSymbolMap.get(NodeRef.of(referencedLambdaArgumentDeclaration));
                    return coerceIfNecessary(node, symbol.toSymbolReference());
                }
                return rewriteExpressionWithResolvedName(node);
            }

            private Expression rewriteExpressionWithResolvedName(Expression node)
            {
                return getSymbol(rewriteBase, node)
                        .map(symbol -> coerceIfNecessary(node, symbol.toSymbolReference()))
                        .orElse(coerceIfNecessary(node, node));
            }

            @Override
            public Expression rewriteFunctionCall(FunctionCall node, Void context, ExpressionTreeRewriter<Void> treeRewriter)
            {
                ResolvedFunction resolvedFunction = getAnalysis().getResolvedFunction(node);
                checkArgument(resolvedFunction != null, "Function has not been analyzed: %s", node);

                FunctionCall rewritten = treeRewriter.defaultRewrite(node, context);
                rewritten = new FunctionCall(
                        rewritten.getLocation(),
                        resolvedFunction.toQualifiedName(),
                        rewritten.getWindow(),
                        rewritten.getFilter(),
                        rewritten.getOrderBy(),
                        rewritten.isDistinct(),
                        rewritten.getNullTreatment(),
                        rewritten.getArguments());
                return coerceIfNecessary(node, rewritten);
            }

            @Override
            public Expression rewriteDereferenceExpression(DereferenceExpression node, Void context, ExpressionTreeRewriter<Void> treeRewriter)
            {
                if (analysis.isColumnReference(node)) {
                    Optional<ResolvedField> resolvedField = rewriteBase.getScope().tryResolveField(node);
                    if (resolvedField.isPresent()) {
                        if (resolvedField.get().isLocal()) {
                            return getSymbol(rewriteBase, node)
                                    .map(symbol -> coerceIfNecessary(node, symbol.toSymbolReference()))
                                    .orElseThrow(() -> new IllegalStateException("No symbol mapping for node " + node));
                        }
                    }
                    // do not rewrite outer references, it will be handled in outer scope planner
                    return node;
                }
                return rewriteExpression(node, context, treeRewriter);
            }

            @Override
            public Expression rewriteLambdaExpression(LambdaExpression node, Void context, ExpressionTreeRewriter<Void> treeRewriter)
            {
                checkState(analysis.getCoercion(node) == null, "cannot coerce a lambda expression");

                ImmutableList.Builder<LambdaArgumentDeclaration> newArguments = ImmutableList.builder();
                for (LambdaArgumentDeclaration argument : node.getArguments()) {
                    Symbol symbol = lambdaDeclarationToSymbolMap.get(NodeRef.of(argument));
                    newArguments.add(new LambdaArgumentDeclaration(new Identifier(symbol.getName())));
                }
                Expression rewrittenBody = treeRewriter.rewrite(node.getBody(), null);
                return new LambdaExpression(newArguments.build(), rewrittenBody);
            }

            @Override
            public Expression rewriteParameter(Parameter node, Void context, ExpressionTreeRewriter<Void> treeRewriter)
            {
                checkState(analysis.getParameters().size() > node.getPosition(), "Too few parameter values");
                return coerceIfNecessary(node, treeRewriter.rewrite(analysis.getParameters().get(NodeRef.of(node)), null));
            }

            private Expression coerceIfNecessary(Expression original, Expression rewritten)
            {
                Type coercion = analysis.getCoercion(original);
                if (coercion != null) {
                    rewritten = new Cast(
                            rewritten,
                            toSqlType(coercion),
                            false,
                            analysis.isTypeOnlyCoercion(original));
                }
                return rewritten;
            }
        }, expression, null);
    }

    private Optional<Symbol> getSymbol(RelationPlan plan, Expression expression)
    {
        if (!analysis.isColumnReference(expression)) {
            // Expression can be a reference to lambda argument (or DereferenceExpression based on lambda argument reference).
            // In such case, the expression might still be resolvable with plan.getScope() but we should not resolve it.
            return Optional.empty();
        }
        return plan.getScope()
                .tryResolveField(expression)
                .filter(ResolvedField::isLocal)
                .map(field -> requireNonNull(plan.getFieldMappings().get(field.getHierarchyFieldIndex())));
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
package io.prestosql.sql.planner;

import com.google.common.collect.ImmutableMap;
import io.prestosql.Session;
import io.prestosql.metadata.Metadata;
import io.prestosql.spi.type.Type;
import io.prestosql.sql.tree.AtTimeZone;
import io.prestosql.sql.tree.Cast;
import io.prestosql.sql.tree.Expression;
import io.prestosql.sql.tree.ExpressionRewriter;
import io.prestosql.sql.tree.ExpressionTreeRewriter;
import io.prestosql.sql.tree.NodeRef;
import io.prestosql.sql.tree.QualifiedName;
import io.prestosql.sql.tree.SymbolReference;

import java.util.Map;

import static io.prestosql.spi.type.TimeType.TIME;
import static io.prestosql.spi.type.TimeWithTimeZoneType.TIME_WITH_TIME_ZONE;
import static io.prestosql.spi.type.TimestampType.TIMESTAMP;
import static io.prestosql.spi.type.TimestampWithTimeZoneType.TIMESTAMP_WITH_TIME_ZONE;
import static io.prestosql.sql.analyzer.TypeSignatureTranslator.toSqlType;
import static java.util.Objects.requireNonNull;

public final class DesugarAtTimeZoneRewriter
{
    public static Expression rewrite(Expression expression, Map<NodeRef<Expression>, Type> expressionTypes, Metadata metadata)
    {
        return ExpressionTreeRewriter.rewriteWith(new Visitor(expressionTypes, metadata), expression);
    }

    private DesugarAtTimeZoneRewriter() {}

    public static Expression rewrite(Expression expression, Session session, Metadata metadata, TypeAnalyzer typeAnalyzer, SymbolAllocator symbolAllocator)
    {
        requireNonNull(metadata, "metadata is null");
        requireNonNull(typeAnalyzer, "typeAnalyzer is null");

        if (expression instanceof SymbolReference) {
            return expression;
        }
        Map<NodeRef<Expression>, Type> expressionTypes = typeAnalyzer.getTypes(session, symbolAllocator.getTypes(), expression);

        return rewrite(expression, expressionTypes, metadata);
    }

    private static class Visitor
            extends ExpressionRewriter<Void>
    {
        private final Map<NodeRef<Expression>, Type> expressionTypes;
        private final Metadata metadata;

        public Visitor(Map<NodeRef<Expression>, Type> expressionTypes, Metadata metadata)
        {
            this.expressionTypes = ImmutableMap.copyOf(requireNonNull(expressionTypes, "expressionTypes is null"));
            this.metadata = metadata;
        }

        @Override
        public Expression rewriteAtTimeZone(AtTimeZone node, Void context, ExpressionTreeRewriter<Void> treeRewriter)
        {
            Type valueType = getType(node.getValue());
            Expression value = treeRewriter.rewrite(node.getValue(), context);

            if (valueType.equals(TIME)) {
                valueType = TIME_WITH_TIME_ZONE;
                value = new Cast(value, toSqlType(valueType));
            }
            else if (valueType.equals(TIMESTAMP)) {
                valueType = TIMESTAMP_WITH_TIME_ZONE;
                value = new Cast(value, toSqlType(TIMESTAMP_WITH_TIME_ZONE));
            }

            Type timeZoneType = getType(node.getTimeZone());
            Expression timeZone = treeRewriter.rewrite(node.getTimeZone(), context);

            return new FunctionCallBuilder(metadata)
                    .setName(QualifiedName.of("at_timezone"))
                    .addArgument(valueType, value)
                    .addArgument(timeZoneType, timeZone)
                    .build();
        }

        private Type getType(Expression expression)
        {
            return expressionTypes.get(NodeRef.of(expression));
        }
    }
}

~~~

#### 4. bash

~~~
cd presto-parser/src/main/java/io/prestosql/sql/tree; echo EXPRS; grep -ln "extends Expression$\|extends Literal\|extends SubqueryExpression" *.java|tr '\n' ' '; echo; grep -rn "^ *extends Expression$" . | cut -d: -f1 | tr '\n' ' '; echo; echo DTV; grep -o "visit[A-Za-z]*(" DefaultTraversalVisitor.java | sort -u | tr '\n' ' '; echo; cat DefaultExpressionTraversalVisitor.java | tail -30; cat Format.java | tail -60
cd /testbed; echo AGG; grep -o "Boolean visit[A-Za-z]*(" $(find . -name AggregationAnalyzer.java)
grep -rln "DefaultTraversalVisitor\|DefaultExpressionTraversalVisitor" --include=*.java .
~~~

#### 5. bash

~~~
cd /testbed; sed -n 80,330p presto-main/src/main/java/io/prestosql/sql/analyzer/AggregationAnalyzer.java
~~~

**Result 4**

~~~
exit code 0, 0.9s
EXPRS
ArithmeticBinaryExpression.java ArithmeticUnaryExpression.java ArrayConstructor.java AtTimeZone.java BetweenPredicate.java BinaryLiteral.java BindExpression.java BooleanLiteral.java Cast.java CharLiteral.java CoalesceExpression.java ComparisonExpression.java CurrentPath.java CurrentTime.java CurrentUser.java DataType.java DecimalLiteral.java DereferenceExpression.java DoubleLiteral.java ExistsPredicate.java Extract.java FieldReference.java Format.java FunctionCall.java GenericLiteral.java GroupingOperation.java Identifier.java IfExpression.java InListExpression.java InPredicate.java IntervalLiteral.java IsNotNullPredicate.java IsNullPredicate.java LambdaArgumentDeclaration.java LambdaExpression.java LikePredicate.java Literal.java LogicalBinaryExpression.java LongLiteral.java NotExpression.java NullIfExpression.java NullLiteral.java Parameter.java QuantifiedComparisonExpression.java Row.java SearchedCaseExpression.java SimpleCaseExpression.java StringLiteral.java SubqueryExpression.java SubscriptExpression.java SymbolReference.java TimeLiteral.java TimestampLiteral.java TryExpression.java WhenClause.java
./SubqueryExpression.java ./CoalesceExpression.java ./Format.java ./SymbolReference.java ./Cast.java ./SimpleCaseExpression.java ./GroupingOperation.java ./SubscriptExpression.java ./Row.java ./LikePredicate.java ./CurrentPath.java ./LambdaArgumentDeclaration.java ./Extract.java ./WhenClause.java ./Parameter.java ./Literal.java ./ArrayConstructor.java ./FieldReference.java ./BetweenPredicate.java ./QuantifiedComparisonExpression.java ./LogicalBinaryExpression.java ./FunctionCall.java ./LambdaExpression.java ./IfExpression.java ./DataType.java ./IsNullPredicate.java ./IsNotNullPredicate.java ./AtTimeZone.java ./InPredicate.java ./NullIfExpression.java ./BindExpression.java ./DereferenceExpression.java ./Identifier.java ./SearchedCaseExpression.java ./ArithmeticUnaryExpression.java ./CurrentTime.java ./ExistsPredicate.java ./ArithmeticBinaryExpression.java ./TryExpression.java ./ComparisonExpression.java ./NotExpression.java ./InListExpression.java ./CurrentUser.java
DTV
visitAddColumn( visitAliasedRelation( visitAllColumns( visitAnalyze( visitArithmeticBinary( visitArithmeticUnary( visitArrayConstructor( visitAtTimeZone( visitBetweenPredicate( visitBindExpression( visitCast( visitCoalesceExpression( visitComparisonExpression( visitCreateTable( visitCreateTableAsSelect( visitCreateView( visitCube( visitDelete( visitDereferenceExpression( visitExists( visitExplain( visitExtract( visitFrameBound( visitFunctionCall( visitGroupBy( visitGroupingOperation( visitGroupingSets( visitIfExpression( visitInListExpression( visitInPredicate( visitInsert( visitIsNotNullPredicate( visitIsNullPredicate( visitJoin( visitLateral( visitLikePredicate( visitLogicalBinaryExpression( visitNotExpression( visitNullIfExpression( visitOrderBy( visitProperty( visitQuantifiedComparisonExpression( visitQuery( visitQuerySpecification( visitRollup( visitRow( visitSampledRelation( visitSearchedCaseExpression( visitSelect( visitSetOperation( visitSetSession( visitSimpleCaseExpression( visitSimpleGroupBy( visitSingleColumn( visitSortItem( visitStartTransaction( visitSubqueryExpression( visitSubscriptExpression( visitTableSubquery( visitTryExpression( visitUnnest( visitValues( visitWhenClause( visitWindow( visitWindowFrame( visitWith( visitWithQuery(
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
package io.prestosql.sql.tree;

/**
 * When walking Expressions, don't traverse into SubqueryExpressions
 */
public abstract class DefaultExpressionTraversalVisitor<C>
        extends DefaultTraversalVisitor<C>
{
    @Override
    protected Void visitSubqueryExpression(SubqueryExpression node, C context)
    {
        // Don't traverse into Subqueries within an Expression
        return null;
    }
}
public class Format
        extends Expression
{
    private final List<Expression> arguments;

    public Format(List<Expression> arguments)
    {
        this(Optional.empty(), arguments);
    }

    public Format(NodeLocation location, List<Expression> arguments)
    {
        this(Optional.of(location), arguments);
    }

    private Format(Optional<NodeLocation> location, List<Expression> arguments)
    {
        super(location);
        requireNonNull(arguments, "arguments is null");
        checkArgument(arguments.size() >= 2, "must have at least two arguments");
        this.arguments = ImmutableList.copyOf(arguments);
    }

    public List<Expression> getArguments()
    {
        return arguments;
    }

    @Override
    public <R, C> R accept(AstVisitor<R, C> visitor, C context)
    {
        return visitor.visitFormat(this, context);
    }

    @Override
    public List<? extends Node> getChildren()
    {
        return arguments;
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

        Format o = (Format) obj;
        return Objects.equals(arguments, o.arguments);
    }

    @Override
    public int hashCode()
    {
        return Objects.hash(arguments);
    }
}
AGG
Boolean visitExpression(
Boolean visitAtTimeZone(
Boolean visitSubqueryExpression(
Boolean visitExists(
Boolean visitSubscriptExpression(
Boolean visitArrayConstructor(
Boolean visitCast(
Boolean visitCoalesceExpression(
Boolean visitNullIfExpression(
Boolean visitExtract(
Boolean visitBetweenPredicate(
Boolean visitCurrentTime(
Boolean visitArithmeticBinary(
Boolean visitComparisonExpression(
Boolean visitLiteral(
Boolean visitIsNotNullPredicate(
Boolean visitIsNullPredicate(
Boolean visitLikePredicate(
Boolean visitInListExpression(
Boolean visitInPredicate(
Boolean visitFunctionCall(
Boolean visitLambdaExpression(
Boolean visitBindExpression(
Boolean visitWindow(
Boolean visitWindowFrame(
Boolean visitIdentifier(
Boolean visitDereferenceExpression(
Boolean visitFieldReference(
Boolean visitArithmeticUnary(
Boolean visitNotExpression(
Boolean visitLogicalBinaryExpression(
Boolean visitIfExpression(
Boolean visitSimpleCaseExpression(
Boolean visitSearchedCaseExpression(
Boolean visitTryExpression(
Boolean visitRow(
Boolean visitParameter(
Boolean visitGroupingOperation(
./presto-main/src/main/java/io/prestosql/execution/ParameterExtractor.java
./presto-main/src/main/java/io/prestosql/sql/planner/SubqueryPlanner.java
./presto-main/src/main/java/io/prestosql/sql/planner/DeterminismEvaluator.java
./presto-main/src/main/java/io/prestosql/sql/planner/sanity/AllFunctionsResolved.java
./presto-main/src/main/java/io/prestosql/sql/planner/sanity/NoSubqueryExpressionLeftChecker.java
./presto-main/src/main/java/io/prestosql/sql/planner/sanity/SugarFreeChecker.java
./presto-main/src/main/java/io/prestosql/sql/planner/InputReferenceExtractor.java
./presto-main/src/main/java/io/prestosql/sql/planner/SymbolsExtractor.java
./presto-main/src/main/java/io/prestosql/sql/planner/NullabilityAnalyzer.java
./presto-main/src/main/java/io/prestosql/sql/planner/iterative/rule/DereferencePushdown.java
./presto-main/src/main/java/io/prestosql/sql/analyzer/ConstantExpressionVerifier.java
./presto-main/src/main/java/io/prestosql/sql/analyzer/ExpressionTreeUtils.java
./presto-main/src/main/java/io/prestosql/sql/analyzer/WindowFunctionValidator.java
./presto-main/src/main/java/io/prestosql/sql/analyzer/FreeLambdaReferenceExtractor.java
./presto-main/src/test/java/io/prestosql/operator/scalar/FunctionAssertions.java
./presto-parser/src/main/java/io/prestosql/sql/tree/DefaultTraversalVisitor.java
./presto-parser/src/main/java/io/prestosql/sql/tree/DefaultExpressionTraversalVisitor.java
./presto-parser/src/main/java/io/prestosql/sql/testing/TreeAssertions.java
./presto-parser/src/main/java/io/prestosql/sql/TreePrinter.java

~~~

**Result 5**

~~~
exit code 0, 0.3s
import static io.prestosql.spi.StandardErrorCode.NESTED_AGGREGATION;
import static io.prestosql.spi.StandardErrorCode.NESTED_WINDOW;
import static io.prestosql.sql.NodeUtils.getSortItemsFromOrderBy;
import static io.prestosql.sql.analyzer.ExpressionTreeUtils.extractAggregateFunctions;
import static io.prestosql.sql.analyzer.ExpressionTreeUtils.extractWindowFunctions;
import static io.prestosql.sql.analyzer.FreeLambdaReferenceExtractor.hasFreeReferencesToLambdaArgument;
import static io.prestosql.sql.analyzer.ScopeReferenceExtractor.getReferencesToScope;
import static io.prestosql.sql.analyzer.ScopeReferenceExtractor.hasReferencesToScope;
import static io.prestosql.sql.analyzer.ScopeReferenceExtractor.isFieldFromScope;
import static io.prestosql.sql.analyzer.SemanticExceptions.semanticException;
import static java.lang.String.format;
import static java.util.Objects.requireNonNull;

/**
 * Checks whether an expression is constant with respect to the group
 */
class AggregationAnalyzer
{
    // fields and expressions in the group by clause
    private final Set<FieldId> groupingFields;
    private final List<Expression> expressions;
    private final Map<NodeRef<Expression>, FieldId> columnReferences;

    private final Metadata metadata;
    private final Analysis analysis;

    private final Scope sourceScope;
    private final Optional<Scope> orderByScope;

    public static void verifySourceAggregations(
            List<Expression> groupByExpressions,
            Scope sourceScope,
            Expression expression,
            Metadata metadata,
            Analysis analysis)
    {
        AggregationAnalyzer analyzer = new AggregationAnalyzer(groupByExpressions, sourceScope, Optional.empty(), metadata, analysis);
        analyzer.analyze(expression);
    }

    public static void verifyOrderByAggregations(
            List<Expression> groupByExpressions,
            Scope sourceScope,
            Scope orderByScope,
            Expression expression,
            Metadata metadata,
            Analysis analysis)
    {
        AggregationAnalyzer analyzer = new AggregationAnalyzer(groupByExpressions, sourceScope, Optional.of(orderByScope), metadata, analysis);
        analyzer.analyze(expression);
    }

    private AggregationAnalyzer(List<Expression> groupByExpressions, Scope sourceScope, Optional<Scope> orderByScope, Metadata metadata, Analysis analysis)
    {
        requireNonNull(groupByExpressions, "groupByExpressions is null");
        requireNonNull(sourceScope, "sourceScope is null");
        requireNonNull(orderByScope, "orderByScope is null");
        requireNonNull(metadata, "metadata is null");
        requireNonNull(analysis, "analysis is null");

        this.sourceScope = sourceScope;
        this.orderByScope = orderByScope;
        this.metadata = metadata;
        this.analysis = analysis;
        this.expressions = groupByExpressions;

        this.columnReferences = analysis.getColumnReferenceFields();

        this.groupingFields = groupByExpressions.stream()
                .map(NodeRef::of)
                .filter(columnReferences::containsKey)
                .map(columnReferences::get)
                .collect(toImmutableSet());

        this.groupingFields.forEach(fieldId -> {
            checkState(isFieldFromScope(fieldId, sourceScope),
                    "Grouping field %s should originate from %s", fieldId, sourceScope.getRelationType());
        });
    }

    private void analyze(Expression expression)
    {
        Visitor visitor = new Visitor();
        if (!visitor.process(expression, null)) {
            throw semanticException(EXPRESSION_NOT_AGGREGATE, expression, "'%s' must be an aggregate expression or appear in GROUP BY clause", expression);
        }
    }

    /**
     * visitor returns true if all expressions are constant with respect to the group.
     */
    private class Visitor
            extends AstVisitor<Boolean, Void>
    {
        @Override
        protected Boolean visitExpression(Expression node, Void context)
        {
            throw new UnsupportedOperationException("aggregation analysis not yet implemented for: " + node.getClass().getName());
        }

        @Override
        protected Boolean visitAtTimeZone(AtTimeZone node, Void context)
        {
            return process(node.getValue(), context);
        }

        @Override
        protected Boolean visitSubqueryExpression(SubqueryExpression node, Void context)
        {
            /*
             * Column reference can resolve to (a) some subquery's scope, (b) a projection (ORDER BY scope),
             * (c) source scope or (d) outer query scope (effectively a constant).
             * From AggregationAnalyzer's perspective, only case (c) needs verification.
             */
            getReferencesToScope(node, analysis, sourceScope)
                    .filter(expression -> !isGroupingKey(expression))
                    .findFirst()
                    .ifPresent(expression -> {
                        throw semanticException(EXPRESSION_NOT_AGGREGATE, expression,
                                "Subquery uses '%s' which must appear in GROUP BY clause", expression);
                    });

            return true;
        }

        @Override
        protected Boolean visitExists(ExistsPredicate node, Void context)
        {
            checkState(node.getSubquery() instanceof SubqueryExpression);
            return process(node.getSubquery(), context);
        }

        @Override
        protected Boolean visitSubscriptExpression(SubscriptExpression node, Void context)
        {
            return process(node.getBase(), context) &&
                    process(node.getIndex(), context);
        }

        @Override
        protected Boolean visitArrayConstructor(ArrayConstructor node, Void context)
        {
            return node.getValues().stream().allMatch(expression -> process(expression, context));
        }

        @Override
        protected Boolean visitCast(Cast node, Void context)
        {
            return process(node.getExpression(), context);
        }

        @Override
        protected Boolean visitCoalesceExpression(CoalesceExpression node, Void context)
        {
            return node.getOperands().stream().allMatch(expression -> process(expression, context));
        }

        @Override
        protected Boolean visitNullIfExpression(NullIfExpression node, Void context)
        {
            return process(node.getFirst(), context) && process(node.getSecond(), context);
        }

        @Override
        protected Boolean visitExtract(Extract node, Void context)
        {
            return process(node.getExpression(), context);
        }

        @Override
        protected Boolean visitBetweenPredicate(BetweenPredicate node, Void context)
        {
            return process(node.getMin(), context) &&
                    process(node.getValue(), context) &&
                    process(node.getMax(), context);
        }

        @Override
        protected Boolean visitCurrentTime(CurrentTime node, Void context)
        {
            return true;
        }

        @Override
        protected Boolean visitArithmeticBinary(ArithmeticBinaryExpression node, Void context)
        {
            return process(node.getLeft(), context) && process(node.getRight(), context);
        }

        @Override
        protected Boolean visitComparisonExpression(ComparisonExpression node, Void context)
        {
            return process(node.getLeft(), context) && process(node.getRight(), context);
        }

        @Override
        protected Boolean visitLiteral(Literal node, Void context)
        {
            return true;
        }

        @Override
        protected Boolean visitIsNotNullPredicate(IsNotNullPredicate node, Void context)
        {
            return process(node.getValue(), context);
        }

        @Override
        protected Boolean visitIsNullPredicate(IsNullPredicate node, Void context)
        {
            return process(node.getValue(), context);
        }

        @Override
        protected Boolean visitLikePredicate(LikePredicate node, Void context)
        {
            return process(node.getValue(), context) && process(node.getPattern(), context);
        }

        @Override
        protected Boolean visitInListExpression(InListExpression node, Void context)
        {
            return node.getValues().stream().allMatch(expression -> process(expression, context));
        }

        @Override
        protected Boolean visitInPredicate(InPredicate node, Void context)
        {
            return process(node.getValue(), context) && process(node.getValueList(), context);
        }

        @Override
        protected Boolean visitFunctionCall(FunctionCall node, Void context)
        {
            if (metadata.isAggregationFunction(node.getName())) {
                if (node.getWindow().isEmpty()) {
                    List<FunctionCall> aggregateFunctions = extractAggregateFunctions(node.getArguments(), metadata);
                    List<FunctionCall> windowFunctions = extractWindowFunctions(node.getArguments());

                    if (!aggregateFunctions.isEmpty()) {
                        throw semanticException(NESTED_AGGREGATION,
                                node,
                                "Cannot nest aggregations inside aggregation '%s': %s",
                                node.getName(),
                                aggregateFunctions);
                    }

                    if (!windowFunctions.isEmpty()) {
                        throw semanticException(NESTED_WINDOW,
                                node,
                                "Cannot nest window functions inside aggregation '%s': %s",

~~~

#### 6. bash

~~~
cd /testbed; sed -n 14,400p presto-parser/src/main/java/io/prestosql/sql/tree/DefaultTraversalVisitor.java
~~~

**Result 6**

~~~
exit code 0, 0.2s
package io.prestosql.sql.tree;

public abstract class DefaultTraversalVisitor<C>
        extends AstVisitor<Void, C>
{
    @Override
    protected Void visitExtract(Extract node, C context)
    {
        process(node.getExpression(), context);
        return null;
    }

    @Override
    protected Void visitCast(Cast node, C context)
    {
        process(node.getExpression(), context);
        return null;
    }

    @Override
    protected Void visitArithmeticBinary(ArithmeticBinaryExpression node, C context)
    {
        process(node.getLeft(), context);
        process(node.getRight(), context);

        return null;
    }

    @Override
    protected Void visitBetweenPredicate(BetweenPredicate node, C context)
    {
        process(node.getValue(), context);
        process(node.getMin(), context);
        process(node.getMax(), context);

        return null;
    }

    @Override
    protected Void visitCoalesceExpression(CoalesceExpression node, C context)
    {
        for (Expression operand : node.getOperands()) {
            process(operand, context);
        }

        return null;
    }

    @Override
    protected Void visitAtTimeZone(AtTimeZone node, C context)
    {
        process(node.getValue(), context);
        process(node.getTimeZone(), context);

        return null;
    }

    @Override
    protected Void visitArrayConstructor(ArrayConstructor node, C context)
    {
        for (Expression expression : node.getValues()) {
            process(expression, context);
        }

        return null;
    }

    @Override
    protected Void visitSubscriptExpression(SubscriptExpression node, C context)
    {
        process(node.getBase(), context);
        process(node.getIndex(), context);

        return null;
    }

    @Override
    protected Void visitComparisonExpression(ComparisonExpression node, C context)
    {
        process(node.getLeft(), context);
        process(node.getRight(), context);

        return null;
    }

    @Override
    protected Void visitQuery(Query node, C context)
    {
        if (node.getWith().isPresent()) {
            process(node.getWith().get(), context);
        }
        process(node.getQueryBody(), context);
        if (node.getOrderBy().isPresent()) {
            process(node.getOrderBy().get(), context);
        }

        return null;
    }

    @Override
    protected Void visitWith(With node, C context)
    {
        for (WithQuery query : node.getQueries()) {
            process(query, context);
        }

        return null;
    }

    @Override
    protected Void visitWithQuery(WithQuery node, C context)
    {
        process(node.getQuery(), context);
        return null;
    }

    @Override
    protected Void visitSelect(Select node, C context)
    {
        for (SelectItem item : node.getSelectItems()) {
            process(item, context);
        }

        return null;
    }

    @Override
    protected Void visitSingleColumn(SingleColumn node, C context)
    {
        process(node.getExpression(), context);

        return null;
    }

    @Override
    protected Void visitAllColumns(AllColumns node, C context)
    {
        node.getTarget().ifPresent(value -> process(value, context));

        return null;
    }

    @Override
    protected Void visitWhenClause(WhenClause node, C context)
    {
        process(node.getOperand(), context);
        process(node.getResult(), context);

        return null;
    }

    @Override
    protected Void visitInPredicate(InPredicate node, C context)
    {
        process(node.getValue(), context);
        process(node.getValueList(), context);

        return null;
    }

    @Override
    protected Void visitFunctionCall(FunctionCall node, C context)
    {
        for (Expression argument : node.getArguments()) {
            process(argument, context);
        }

        if (node.getOrderBy().isPresent()) {
            process(node.getOrderBy().get(), context);
        }

        if (node.getWindow().isPresent()) {
            process(node.getWindow().get(), context);
        }

        if (node.getFilter().isPresent()) {
            process(node.getFilter().get(), context);
        }

        return null;
    }

    @Override
    protected Void visitGroupingOperation(GroupingOperation node, C context)
    {
        for (Expression columnArgument : node.getGroupingColumns()) {
            process(columnArgument, context);
        }

        return null;
    }

    @Override
    protected Void visitDereferenceExpression(DereferenceExpression node, C context)
    {
        process(node.getBase(), context);
        return null;
    }

    @Override
    public Void visitWindow(Window node, C context)
    {
        for (Expression expression : node.getPartitionBy()) {
            process(expression, context);
        }

        if (node.getOrderBy().isPresent()) {
            process(node.getOrderBy().get(), context);
        }

        if (node.getFrame().isPresent()) {
            process(node.getFrame().get(), context);
        }

        return null;
    }

    @Override
    public Void visitWindowFrame(WindowFrame node, C context)
    {
        process(node.getStart(), context);
        if (node.getEnd().isPresent()) {
            process(node.getEnd().get(), context);
        }

        return null;
    }

    @Override
    public Void visitFrameBound(FrameBound node, C context)
    {
        if (node.getValue().isPresent()) {
            process(node.getValue().get(), context);
        }

        return null;
    }

    @Override
    protected Void visitSimpleCaseExpression(SimpleCaseExpression node, C context)
    {
        process(node.getOperand(), context);
        for (WhenClause clause : node.getWhenClauses()) {
            process(clause, context);
        }

        node.getDefaultValue()
                .ifPresent(value -> process(value, context));

        return null;
    }

    @Override
    protected Void visitInListExpression(InListExpression node, C context)
    {
        for (Expression value : node.getValues()) {
            process(value, context);
        }

        return null;
    }

    @Override
    protected Void visitNullIfExpression(NullIfExpression node, C context)
    {
        process(node.getFirst(), context);
        process(node.getSecond(), context);

        return null;
    }

    @Override
    protected Void visitIfExpression(IfExpression node, C context)
    {
        process(node.getCondition(), context);
        process(node.getTrueValue(), context);
        if (node.getFalseValue().isPresent()) {
            process(node.getFalseValue().get(), context);
        }

        return null;
    }

    @Override
    protected Void visitTryExpression(TryExpression node, C context)
    {
        process(node.getInnerExpression(), context);
        return null;
    }

    @Override
    protected Void visitBindExpression(BindExpression node, C context)
    {
        for (Expression value : node.getValues()) {
            process(value, context);
        }
        process(node.getFunction(), context);

        return null;
    }

    @Override
    protected Void visitArithmeticUnary(ArithmeticUnaryExpression node, C context)
    {
        process(node.getValue(), context);
        return null;
    }

    @Override
    protected Void visitNotExpression(NotExpression node, C context)
    {
        process(node.getValue(), context);
        return null;
    }

    @Override
    protected Void visitSearchedCaseExpression(SearchedCaseExpression node, C context)
    {
        for (WhenClause clause : node.getWhenClauses()) {
            process(clause, context);
        }
        node.getDefaultValue()
                .ifPresent(value -> process(value, context));

        return null;
    }

    @Override
    protected Void visitLikePredicate(LikePredicate node, C context)
    {
        process(node.getValue(), context);
        process(node.getPattern(), context);
        node.getEscape().ifPresent(value -> process(value, context));

        return null;
    }

    @Override
    protected Void visitIsNotNullPredicate(IsNotNullPredicate node, C context)
    {
        process(node.getValue(), context);
        return null;
    }

    @Override
    protected Void visitIsNullPredicate(IsNullPredicate node, C context)
    {
        process(node.getValue(), context);
        return null;
    }

    @Override
    protected Void visitLogicalBinaryExpression(LogicalBinaryExpression node, C context)
    {
        process(node.getLeft(), context);
        process(node.getRight(), context);

        return null;
    }

    @Override
    protected Void visitSubqueryExpression(SubqueryExpression node, C context)
    {
        process(node.getQuery(), context);
        return null;
    }

    @Override
    protected Void visitOrderBy(OrderBy node, C context)
    {
        for (SortItem sortItem : node.getSortItems()) {
            process(sortItem, context);
        }
        return null;
    }

    @Override
    protected Void visitSortItem(SortItem node, C context)
    {
        process(node.getSortKey(), context);
        return null;
    }

    @Override
    protected Void visitQuerySpecification(QuerySpecification node, C context)
    {
        process(node.getSelect(), context);

~~~

#### 7. bash

~~~
cd /testbed; grep -rn -i "format(" --include=*.java presto-main/src/test/java/io/prestosql/sql presto-testing/src/main presto-tests/src/test presto-main/src/test/java/io/prestosql/operator/scalar/TestFormatFunction.java| grep -i "select\|assertF" | grep -v "String.format\|= format(\|(format(\| format(\"" | head -20; for f in presto-parser/src/main/java/io/prestosql/sql/tree/DefaultTraversalVisitor.java presto-main/src/main/java/io/prestosql/sql/analyzer/AggregationAnalyzer.java; do git log --oneline -- $f | head -12; done; git log --oneline -S"visitFormat" ; ls presto-main/src/test/java/io/prestosql/sql/query presto-main/src/test/java/io/prestosql/sql/analyzer; grep -n -A25 visitFormat presto-main/src/main/java/io/prestosql/sql/analyzer/ExpressionAnalyzer.java; grep -n -i -A12 "format" presto-main/src/main/java/io/prestosql/sql/planner/iterative/rule/CanonicalizeExpressionRewriter.java; grep -n -i -A18 "rewriteFormat\|visitFormat" presto-parser/src/main/java/io/prestosql/sql/tree/ExpressionTreeRewriter.java presto-main/src/main/java/io/prestosql/sql/planner/ExpressionInterpreter.java presto-main/src/test/java/io/prestosql/sql/planner/assertions/ExpressionVerifier.java
~~~

#### 8. bash

~~~
cd /testbed; cat presto-main/src/test/java/io/prestosql/sql/query/TestGrouping*.java | sed -n 14,80p; grep -rn "GROUP BY" presto-main/src/test/java/io/prestosql/sql/query -l; ls presto-*/target | head -40; ls presto-parser/src/test/java/io/prestosql/sql/tree presto-parser/src/test/java/io/prestosql/sql; grep -n -i -B5 -A15 "function:: format(" -r presto-docs/src/main/sphinx/functions | head -60
~~~

**Result 7**

~~~
exit code 0, 15.4s
presto-tests/src/test/java/io/prestosql/tests/TestLocalQueries.java:122:                "SELECT json_format(CAST(try(transform_values(m, (k, v) -> k / v)) AS json)) " +
presto-tests/src/test/java/io/prestosql/tests/AbstractTestEngineOnlyQueries.java:133:        @Language("SQL") String sql = DateTimeFormatter.ofPattern("'SELECT TIMESTAMP '''uuuu-MM-dd HH:mm:ss''").format(localTimeThatDidNotExist);
presto-tests/src/test/java/io/prestosql/tests/AbstractTestEngineOnlyQueries.java:140:        sql = DateTimeFormatter.ofPattern("'SELECT DATE '''uuuu-MM-dd''").format(localDateThatDidNotHaveMidnight);
presto-tests/src/test/java/io/prestosql/tests/AbstractTestEngineOnlyQueries.java:147:        sql = DateTimeFormatter.ofPattern("'SELECT TIME '''HH:mm:ss''").format(localTimeThatDidNotOccurOn19700101);
presto-tests/src/test/java/io/prestosql/tests/AbstractTestEngineOnlyQueries.java:1523:        assertQuery("SELECT JSON_FORMAT(CAST(ROW(1 + 2, CONCAT('a', 'b')) AS JSON))", "SELECT '[3,\"ab\"]'");
presto-tests/src/test/java/io/prestosql/tests/AbstractTestEngineOnlyQueries.java:1524:        assertQuery("SELECT JSON_FORMAT(CAST(ROW(a + b) AS JSON)) FROM (VALUES (1, 2)) AS t(a, b)", "SELECT '[3]'");
presto-tests/src/test/java/io/prestosql/tests/AbstractTestEngineOnlyQueries.java:1525:        assertQuery("SELECT JSON_FORMAT(CAST(ROW(1, ROW(9, a, ARRAY[], NULL), ROW(1, 2)) AS JSON)) FROM (VALUES ('a')) t(a)", "SELECT '[1,[9,\"a\",[],null],[1,2]]'");
presto-tests/src/test/java/io/prestosql/tests/AbstractTestEngineOnlyQueries.java:1526:        assertQuery("SELECT JSON_FORMAT(CAST(ROW(ROW(ROW(ROW(ROW(a, b), c), d), e), f) AS JSON)) FROM (VALUES (ROW(0, 1), 2, '3', NULL, ARRAY[5], ARRAY[])) t(a, b, c, d, e, f)",
presto-tests/src/test/java/io/prestosql/tests/AbstractTestEngineOnlyQueries.java:1528:        assertQuery("SELECT JSON_FORMAT(CAST(ARRAY_AGG(ROW(a, b)) AS JSON)) FROM (VALUES (1, 2), (3, 4), (5, 6)) t(a, b)", "SELECT '[[1,2],[3,4],[5,6]]'");
presto-tests/src/test/java/io/prestosql/tests/AbstractTestEngineOnlyQueries.java:1530:        assertQuery("SELECT JSON_FORMAT(CAST(ARRAY_AGG(ROW(c, d)) AS JSON)) FROM (VALUES (ARRAY[1, 3, 5], ARRAY[2, 4, 6])) AS t(a, b) CROSS JOIN UNNEST(a, b) AS u(c, d)",
presto-tests/src/test/java/io/prestosql/tests/AbstractTestEngineOnlyQueries.java:1532:        assertQuery("SELECT JSON_FORMAT(CAST(ROW(x, y, z) AS JSON)) FROM (VALUES ROW(1, NULL, '3')) t(x,y,z)", "SELECT '[1,null,\"3\"]'");
presto-tests/src/test/java/io/prestosql/tests/AbstractTestEngineOnlyQueries.java:1533:        assertQuery("SELECT JSON_FORMAT(CAST(ROW(x, y, z) AS JSON)) FROM (VALUES ROW(1, CAST(NULL AS INTEGER), '3')) t(x,y,z)", "SELECT '[1,null,\"3\"]'");
presto-tests/src/test/java/io/prestosql/tests/AbstractTestEngineOnlyQueries.java:1542:        assertQuery("SELECT JSON_FORMAT(CAST(TRY(MAP(ARRAY[NULL], ARRAY[x])) AS JSON)) FROM (VALUES 1, 2) t(x)", "SELECT * FROM (VALUES NULL, NULL)");
presto-tests/src/test/java/io/prestosql/tests/AbstractTestEngineOnlyQueries.java:2991:        assertQuery("SELECT JSON_FORMAT(TRY(JSON 'INVALID'))", "SELECT NULL");
presto-tests/src/test/java/io/prestosql/tests/AbstractTestEngineOnlyQueries.java:2992:        assertQuery("SELECT JSON_FORMAT(TRY (JSON_PARSE('INVALID')))", "SELECT NULL");
presto-tests/src/test/java/io/prestosql/tests/AbstractTestEngineOnlyQueries.java:3005:        assertQuery("SELECT JSON_FORMAT(TRY(JSON '[]')) || '123'", "SELECT '[]123'");
presto-tests/src/test/java/io/prestosql/tests/AbstractTestEngineOnlyQueries.java:3006:        assertQuery("SELECT JSON_FORMAT(TRY(JSON 'INVALID')) || '123'", "SELECT NULL");
presto-main/src/test/java/io/prestosql/operator/scalar/TestFormatFunction.java:28:        assertFormat("format('%s%%', 123)", "123%");
presto-main/src/test/java/io/prestosql/operator/scalar/TestFormatFunction.java:29:        assertFormat("format('%.4f', pi())", "3.1416");
presto-main/src/test/java/io/prestosql/operator/scalar/TestFormatFunction.java:30:        assertFormat("format('%.5f', pi())", "3.14159");
1ce21bcb9c Enforce DefaultTraversalVisitor Void result
a8f1c6f361 Fix visitLateral in DefaultTraversalVisitor
bd0c4f2ea3 Add missing method to DefaultTraversalVisitor
82574c8d56 ANALYZE statement: Parser
6c0ff741af Repackage as io.prestosql (step 2 of 4)
53d140c56d Repackage as io.prestosql (step 1 of 4)
6d9d47e090 Use Optional.isEmpty() method
51fdb53ddc Ensure Parameters are in proper order for queries having WITH clause
3aad0c4d7e Add support for correlations in HAVING clause
e9263fa585 Reduce method visibility
8ba8f5ae50 Add missing @Override
1f40322942 Unify semantic errors with standard errors
12a0e2342b Remove ParameterRewriter usage from AggregationAnalyzer
c0049cf2f7 Make FunctionRegistry an internal detail of Metadata
cebdc9aa3c Import String.format statically
c74b775e10 Repackage as io.prestosql (step 3 of 4)
6c0ff741af Repackage as io.prestosql (step 2 of 4)
53d140c56d Repackage as io.prestosql (step 1 of 4)
fc1bfb5a0e Add format function
presto-main/src/test/java/io/prestosql/sql/analyzer:
TestAnalyzer.java
TestFeaturesConfig.java
TestOutput.java
TestScope.java
TestTypeSignatureTranslator.java

presto-main/src/test/java/io/prestosql/sql/query:
QueryAssertions.java
TestAggregationOverJoin.java
TestColumnMask.java
TestCorrelatedJoin.java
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
TestLambdaExpressions.java
TestLateral.java
TestNumericalStability.java
TestOrderedAggregation.java
TestPrecomputedHashes.java
TestPredicatePushdown.java
TestRowFilter.java
TestSelectAll.java
TestSessionFunctions.java
TestShowQueries.java
TestSubqueries.java
TestUnnest.java
TestUnwrapCastInComparison.java
1054:        protected Type visitFormat(Format node, StackableAstVisitorContext<Context> context)
1055-        {
1056-            List<Type> arguments = node.getArguments().stream()
1057-                    .map(expression -> process(expression, context))
1058-                    .collect(toImmutableList());
1059-
1060-            if (!isVarcharType(arguments.get(0))) {
1061-                throw semanticException(TYPE_MISMATCH, node.getArguments().get(0), "Type of first argument to format() must be VARCHAR (actual: %s)", arguments.get(0));
1062-            }
1063-
1064-            for (int i = 1; i < arguments.size(); i++) {
1065-                try {
1066-                    FormatFunction.validateType(metadata, arguments.get(i));
1067-                }
1068-                catch (PrestoException e) {
1069-                    if (e.getErrorCode().equals(NOT_SUPPORTED.toErrorCode())) {
1070-                        throw semanticException(NOT_SUPPORTED, node.getArguments().get(i), "%s", e.getRawMessage());
1071-                    }
1072-                    throw e;
1073-                }
1074-            }
1075-
1076-            return setExpressionType(node, VARCHAR);
1077-        }
1078-
1079-        @Override
19:import io.prestosql.operator.scalar.FormatFunction;
20-import io.prestosql.spi.type.RowType;
21-import io.prestosql.spi.type.Type;
22-import io.prestosql.sql.planner.FunctionCallBuilder;
23-import io.prestosql.sql.planner.TypeAnalyzer;
24-import io.prestosql.sql.planner.TypeProvider;
25-import io.prestosql.sql.tree.ArithmeticBinaryExpression;
26-import io.prestosql.sql.tree.Cast;
27-import io.prestosql.sql.tree.ComparisonExpression;
28-import io.prestosql.sql.tree.CurrentTime;
29-import io.prestosql.sql.tree.Expression;
30-import io.prestosql.sql.tree.ExpressionRewriter;
31-import io.prestosql.sql.tree.ExpressionTreeRewriter;
--
33:import io.prestosql.sql.tree.Format;
34-import io.prestosql.sql.tree.IfExpression;
35-import io.prestosql.sql.tree.IsNotNullPredicate;
36-import io.prestosql.sql.tree.IsNullPredicate;
37-import io.prestosql.sql.tree.Literal;
38-import io.prestosql.sql.tree.NodeRef;
39-import io.prestosql.sql.tree.NotExpression;
40-import io.prestosql.sql.tree.QualifiedName;
41-import io.prestosql.sql.tree.Row;
42-import io.prestosql.sql.tree.SearchedCaseExpression;
43-import io.prestosql.sql.tree.SymbolReference;
44-import io.prestosql.sql.tree.WhenClause;
45-
--
249:        public Expression rewriteFormat(Format node, Void context, ExpressionTreeRewriter<Void> treeRewriter)
250-        {
251-            List<Expression> arguments = node.getArguments().stream()
252-                    .map(value -> treeRewriter.rewrite(value, context))
253-                    .collect(toImmutableList());
254-            List<Type> argumentTypes = node.getArguments().stream()
255-                    .map(NodeRef::of)
256-                    .map(expressionTypes::get)
257-                    .collect(toImmutableList());
258-
259-            return new FunctionCallBuilder(metadata)
260:                    .setName(QualifiedName.of(FormatFunction.NAME))
261-                    .addArgument(VARCHAR, arguments.get(0))
262-                    .addArgument(RowType.anonymous(argumentTypes.subList(1, arguments.size())), new Row(arguments.subList(1, arguments.size())))
263-                    .build();
264-        }
265-    }
266-
267-    private static boolean isConstant(Expression expression)
268-    {
269-        // Current IR has no way to represent typed constants. It encodes simple ones as Cast(Literal)
270-        // This is the simplest possible check that
271-        //   1) doesn't require ExpressionInterpreter.optimize(), which is not cheap
272-        //   2) doesn't try to duplicate all the logic in LiteralEncoder
presto-parser/src/main/java/io/prestosql/sql/tree/ExpressionTreeRewriter.java:896:        protected Expression visitFormat(Format node, Context<C> context)
presto-parser/src/main/java/io/prestosql/sql/tree/ExpressionTreeRewriter.java-897-        {
presto-parser/src/main/java/io/prestosql/sql/tree/ExpressionTreeRewriter.java-898-            if (!context.isDefaultRewrite()) {
presto-parser/src/main/java/io/prestosql/sql/tree/ExpressionTreeRewriter.java:899:                Expression result = rewriter.rewriteFormat(node, context.get(), ExpressionTreeRewriter.this);
presto-parser/src/main/java/io/prestosql/sql/tree/ExpressionTreeRewriter.java-900-                if (result != null) {
presto-parser/src/main/java/io/prestosql/sql/tree/ExpressionTreeRewriter.java-901-                    return result;
presto-parser/src/main/java/io/prestosql/sql/tree/ExpressionTreeRewriter.java-902-                }
presto-parser/src/main/java/io/prestosql/sql/tree/ExpressionTreeRewriter.java-903-            }
presto-parser/src/main/java/io/prestosql/sql/tree/ExpressionTreeRewriter.java-904-
presto-parser/src/main/java/io/prestosql/sql/tree/ExpressionTreeRewriter.java-905-            List<Expression> arguments = rewrite(node.getArguments(), context);
presto-parser/src/main/java/io/prestosql/sql/tree/ExpressionTreeRewriter.java-906-            if (!sameElements(node.getArguments(), arguments)) {
presto-parser/src/main/java/io/prestosql/sql/tree/ExpressionTreeRewriter.java-907-                return new Format(arguments);
presto-parser/src/main/java/io/prestosql/sql/tree/ExpressionTreeRewriter.java-908-            }
presto-parser/src/main/java/io/prestosql/sql/tree/ExpressionTreeRewriter.java-909-
presto-parser/src/main/java/io/prestosql/sql/tree/ExpressionTreeRewriter.java-910-            return node;
presto-parser/src/main/java/io/prestosql/sql/tree/ExpressionTreeRewriter.java-911-        }
presto-parser/src/main/java/io/prestosql/sql/tree/ExpressionTreeRewriter.java-912-    }
presto-parser/src/main/java/io/prestosql/sql/tree/ExpressionTreeRewriter.java-913-
presto-parser/src/main/java/io/prestosql/sql/tree/ExpressionTreeRewriter.java-914-    public static class Context<C>
presto-parser/src/main/java/io/prestosql/sql/tree/ExpressionTreeRewriter.java-915-    {
presto-parser/src/main/java/io/prestosql/sql/tree/ExpressionTreeRewriter.java-916-        private final boolean defaultRewrite;
presto-parser/src/main/java/io/prestosql/sql/tree/ExpressionTreeRewriter.java-917-        private final C context;

~~~

**Result 8**

~~~
exit code 0, 0.4s
package io.prestosql.sql.query;

import org.testng.annotations.AfterClass;
import org.testng.annotations.BeforeClass;
import org.testng.annotations.Test;

public class TestGrouping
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
    public void testImplicitCoercions()
    {
        // GROUPING + implicit coercions (see https://github.com/prestodb/presto/issues/8738)
        assertions.assertQuery(
                "SELECT GROUPING(k), SUM(v) + 1e0 FROM (VALUES (1, 1)) AS t(k,v) GROUP BY k",
                "VALUES (0, 2e0)");

        assertions.assertQuery(
                "SELECT\n" +
                        "    1e0 * count(*), " +
                        "    grouping(x) " +
                        "FROM (VALUES 1) t(x) " +
                        "GROUP BY GROUPING SETS ((x), ()) ",
                "VALUES (1e0, 1), (1e0, 0)");
    }

    @Test
    public void testFilter()
    {
        assertions.assertQuery(
                "SELECT a, b, grouping(a, b) " +
                        "FROM (VALUES ('x0', 'y0'), ('x1', 'y1') ) AS t (a, b) " +
                        "GROUP BY CUBE (a, b)" +
                        "HAVING grouping(a, b) = 0",
                "VALUES ('x0', 'y0', 0), ('x1', 'y1', 0)");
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
package io.prestosql.sql.query;

import org.testng.annotations.AfterClass;
presto-main/src/test/java/io/prestosql/sql/query/TestGrouping.java
presto-main/src/test/java/io/prestosql/sql/query/TestLambdaExpressions.java
presto-main/src/test/java/io/prestosql/sql/query/TestPrecomputedHashes.java
presto-main/src/test/java/io/prestosql/sql/query/TestGroupingSets.java
presto-main/src/test/java/io/prestosql/sql/query/TestDistinctAggregations.java
presto-main/src/test/java/io/prestosql/sql/query/TestSelectAll.java
presto-main/src/test/java/io/prestosql/sql/query/TestOrderedAggregation.java
presto-main/src/test/java/io/prestosql/sql/query/TestFilteredAggregations.java
presto-main/src/test/java/io/prestosql/sql/query/TestSubqueries.java
presto-array/target:
classes
generated-sources
generated-test-sources
maven-status
test-classes

presto-client/target:
classes
generated-sources
generated-test-sources
maven-status
test-classes

presto-geospatial-toolkit/target:
classes
generated-sources
generated-test-sources
maven-status
test-classes

presto-main/target:
classes
generated-sources
generated-test-sources
maven-status
surefire-reports
test-classes

presto-matching/target:
classes
generated-sources
generated-test-sources
maven-status
test-classes

presto-memory-context/target:
classes
generated-sources
generated-test-sources
presto-parser/src/test/java/io/prestosql/sql:
parser
tree

presto-parser/src/test/java/io/prestosql/sql/tree:
TestLikePredicate.java
presto-docs/src/main/sphinx/functions/conversion.rst-23-    Like :func:`cast`, but returns null if the cast fails.
presto-docs/src/main/sphinx/functions/conversion.rst-24-
presto-docs/src/main/sphinx/functions/conversion.rst-25-Formatting
presto-docs/src/main/sphinx/functions/conversion.rst-26-----------
presto-docs/src/main/sphinx/functions/conversion.rst-27-
presto-docs/src/main/sphinx/functions/conversion.rst:28:.. function:: format(format, args...) -> varchar
presto-docs/src/main/sphinx/functions/conversion.rst-29-
presto-docs/src/main/sphinx/functions/conversion.rst-30-    Returns a formatted string using the specified `format string
presto-docs/src/main/sphinx/functions/conversion.rst-31-    <https://docs.oracle.com/javase/8/docs/api/java/util/Formatter.html#syntax>`_
presto-docs/src/main/sphinx/functions/conversion.rst-32-    and arguments::
presto-docs/src/main/sphinx/functions/conversion.rst-33-
presto-docs/src/main/sphinx/functions/conversion.rst-34-        SELECT format('%s%%', 123); -- '123%'
presto-docs/src/main/sphinx/functions/conversion.rst-35-        SELECT format('%.5f', pi()); -- '3.14159'
presto-docs/src/main/sphinx/functions/conversion.rst-36-        SELECT format('%03d', 8); -- '008'
presto-docs/src/main/sphinx/functions/conversion.rst-37-        SELECT format('%,.2f', 1234567.89); -- '1,234,567.89'
presto-docs/src/main/sphinx/functions/conversion.rst-38-        SELECT format('%-7s,%7s', 'hello', 'world'); --  'hello  ,  world'
presto-docs/src/main/sphinx/functions/conversion.rst-39-        SELECT format('%2$s %3$s %1$s', 'a', 'b', 'c'); -- 'b c a'
presto-docs/src/main/sphinx/functions/conversion.rst-40-        SELECT format('%1$tA, %1$tB %1$te, %1$tY', date '2006-07-04'); -- 'Tuesday, July 4, 2006'
presto-docs/src/main/sphinx/functions/conversion.rst-41-
presto-docs/src/main/sphinx/functions/conversion.rst-42-Data Size
presto-docs/src/main/sphinx/functions/conversion.rst-43----------

~~~

#### 9. bash

~~~
cd /testbed; sed -n 14,200p presto-main/src/test/java/io/prestosql/sql/query/TestExpressions.java; sed -n 14,80p presto-main/src/test/java/io/prestosql/operator/scalar/TestFormatFunction.java; sed -n 30,200p presto-main/src/main/java/io/prestosql/sql/planner/sanity/SugarFreeChecker.java; sed -n 14,80p presto-main/src/main/java/io/prestosql/execution/ParameterExtractor.java; sed -n 40,120p presto-main/src/main/java/io/prestosql/sql/planner/NullabilityAnalyzer.java; sed -n 30,90p presto-main/src/main/java/io/prestosql/sql/analyzer/FreeLambdaReferenceExtractor.java
~~~

**Result 9**

~~~
exit code 0, 0.4s
package io.prestosql.sql.query;

import org.testng.annotations.AfterClass;
import org.testng.annotations.BeforeClass;
import org.testng.annotations.Test;

public class TestExpressions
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
    public void testBooleanExpressionInCase()
    {
        assertions.assertQuery("VALUES CASE 1 IS NULL WHEN true THEN 10 ELSE 20 END", "VALUES 20");
        assertions.assertQuery("VALUES CASE 1 IS NOT NULL WHEN true THEN 10 ELSE 20 END", "VALUES 10");
        assertions.assertQuery("VALUES CASE 1 BETWEEN 0 AND 2 WHEN true THEN 10 ELSE 20 END", "VALUES 10");
        assertions.assertQuery("VALUES CASE 1 NOT BETWEEN 0 AND 2 WHEN true THEN 10 ELSE 20 END", "VALUES 20");
        assertions.assertQuery("VALUES CASE 1 IN (1, 2) WHEN true THEN 10 ELSE 20 END", "VALUES 10");
        assertions.assertQuery("VALUES CASE 1 NOT IN (1, 2) WHEN true THEN 10 ELSE 20 END", "VALUES 20");
        assertions.assertQuery("VALUES CASE 1 = 1 WHEN true THEN 10 ELSE 20 END", "VALUES 10");
        assertions.assertQuery("VALUES CASE 1 = 2 WHEN true THEN 10 ELSE 20 END", "VALUES 20");
        assertions.assertQuery("VALUES CASE 1 < 2 WHEN true THEN 10 ELSE 20 END", "VALUES 10");
        assertions.assertQuery("VALUES CASE 1 > 2 WHEN true THEN 10 ELSE 20 END", "VALUES 20");
    }

    @Test
    public void testInlineNullBind()
    {
        // https://github.com/prestosql/presto/issues/3411
        assertions.assertQuery("SELECT try(k) FROM (SELECT null) t(k)", "VALUES null");
    }
}
package io.prestosql.operator.scalar;

import org.testng.annotations.Test;

import static io.prestosql.spi.StandardErrorCode.NOT_SUPPORTED;
import static io.prestosql.spi.StandardErrorCode.TYPE_MISMATCH;
import static io.prestosql.spi.type.VarcharType.VARCHAR;

public class TestFormatFunction
        extends AbstractTestFunctions
{
    @Test
    public void testFormat()
    {
        assertFormat("format('%s%%', 123)", "123%");
        assertFormat("format('%.4f', pi())", "3.1416");
        assertFormat("format('%.5f', pi())", "3.14159");
        assertFormat("format('%03d', 8)", "008");
        assertFormat("format('%-7s,%7s', 'hello', 'world')", "hello  ,  world");
        assertFormat("format('%b %B %b', true, false, null)", "true FALSE false");
        assertFormat("format('%s %s %s', true, false, null)", "true false null");
        assertFormat("format('%S %S %S', true, false, null)", "TRUE FALSE NULL");
        assertFormat("format('%4$s %3$s %2$s %1$s %4$s %3$s %2$s %1$s', 'a', 'b', 'c', 'd')", "d c b a d c b a");
        assertFormat("format('%s %s %<s %<s', 'a', 'b', 'c', 'd')", "a b b b");
        assertFormat("format('%2$s %s %<s %s', 'a', 'b', 'c', 'd')", "b a a b");
        assertFormat("format('%2$s %3$s %1$s', 'a', 'b', 'c', 'd')", "b c a");
        assertFormat("format('%s %s', 2, 3, 4)", "2 3");
        assertFormat("format('%d', tinyint '123')", "123");
        assertFormat("format('%d', smallint '32123')", "32123");
        assertFormat("format('%d', 1234567890)", "1234567890");
        assertFormat("format('%d', 1234567890123)", "1234567890123");
        assertFormat("format('%,.2f', 1234567.89)", "1,234,567.89");
        assertFormat("format('%1$s %1$f %1$.2f', decimal '9.12345678')", "9.12345678 9.123457 9.12");
        assertFormat("format('%1$d %1$x %1$X %1$o', 1234)", "1234 4d2 4D2 2322");
        assertFormat("format('%s', ipaddress '192.168.88.123')", "192.168.88.123");
        assertFormat("format('%s', ipaddress '2001:db8:0:0:1:0:0:1')", "2001:db8::1:0:0:1");
        assertFormat("format('%s', json '[123,\"abc\",true]')", "[123,\"abc\",true]");
        assertFormat("format('%1$s %1$tF %1$tY-%1$tm-%1$td', date '2001-08-22')", "2001-08-22 2001-08-22 2001-08-22");
        assertFormat("format('%1$tA, %1$tB %1$te, %1$tY', date '2006-07-04')", "Tuesday, July 4, 2006");
        assertFormat("format('%1$s %1$tT %1$tr', time '16:17:13')", "16:17:13 16:17:13 04:17:13 PM");
        assertFormat("format('%1$s %1$tF %1$tT', timestamp '1969-07-20 16:17:00')", "1969-07-20T16:17 1969-07-20 16:17:00");
        assertFormat("format('%1$s %1$tF %1$tT', timestamp '1969-07-20 16:17:03')", "1969-07-20T16:17:03 1969-07-20 16:17:03");
        assertFormat("format('%1$s %1$tc', cast('1969-07-20 16:17:00 America/New_York' AS timestamp with time zone))", "1969-07-20T16:17-04:00[America/New_York] Sun Jul 20 16:17:00 EDT 1969");
        assertFormat("format('%1$s %1$tc', cast('1969-07-20 20:17:00 UTC' AS timestamp with time zone))", "1969-07-20T20:17Z[UTC] Sun Jul 20 20:17:00 UTC 1969");
        assertFormat("format('%s', cast('16:17:13 -05:00' AS time with time zone))", "16:17:13.000 -05:00");
        assertFormat("format('%s', cast('test' AS char(5)))", "test ");

        assertInvalidFunction("format('%.4d', 8)", "Invalid format string: %.4d (IllegalFormatPrecision: 4)");
        assertInvalidFunction("format('%-02d', 8)", "Invalid format string: %-02d (IllegalFormatFlags: Flags = '-0')");
        assertInvalidFunction("format('%--2d', 8)", "Invalid format string: %--2d (DuplicateFormatFlags: Flags = '-')");
        assertInvalidFunction("format('%+s', 8)", "Invalid format string: %+s (FormatFlagsConversionMismatch: Conversion = s, Flags = +)");
        assertInvalidFunction("format('%-s', 8)", "Invalid format string: %-s (MissingFormatWidth: %-s)");
        assertInvalidFunction("format('%5n', 8)", "Invalid format string: %5n (IllegalFormatWidth: 5)");
        assertInvalidFunction("format('%s %d', 8)", "Invalid format string: %s %d (MissingFormatArgument: Format specifier '%d')");
        assertInvalidFunction("format('%d', decimal '8')", "Invalid format string: %d (IllegalFormatConversion: d != java.math.BigDecimal)");
        assertInvalidFunction("format('%tT', current_time)", "Invalid format string: %tT (IllegalFormatConversion: T != java.lang.String)");
        assertInvalidFunction("format('%s', array[8])", NOT_SUPPORTED, "line 1:14: Type not supported for formatting: array(integer)");
        assertInvalidFunction("format(5, 8)", TYPE_MISMATCH, "line 1:8: Type of first argument to format() must be VARCHAR (actual: integer)");
    }

    private void assertFormat(String projection, String expected)
    {
        assertFunction(projection, VARCHAR, expected);
    }
}
import io.prestosql.sql.tree.Expression;
import io.prestosql.sql.tree.Extract;
import io.prestosql.sql.tree.LikePredicate;
import io.prestosql.sql.tree.Node;
import io.prestosql.sql.tree.TryExpression;

/**
 * Verifies the plan does not contain any "syntactic sugar" from the AST.
 */
public final class SugarFreeChecker
        implements PlanSanityChecker.Checker
{
    private static final Visitor VISITOR = new Visitor();

    @Override
    public void validate(PlanNode planNode, Session session, Metadata metadata, TypeAnalyzer typeAnalyzer, TypeProvider types, WarningCollector warningCollector)
    {
        ExpressionExtractor.forEachExpression(planNode, SugarFreeChecker::validate);
    }

    private static void validate(Expression expression)
    {
        VISITOR.process(expression, null);
    }

    private static class Visitor
            extends DefaultExpressionTraversalVisitor<Builder<Symbol>>
    {
        @Override
        protected Void visitExtract(Extract node, Builder<Symbol> context)
        {
            throw createIllegalNodeException(node);
        }

        @Override
        protected Void visitTryExpression(TryExpression node, Builder<Symbol> context)
        {
            throw createIllegalNodeException(node);
        }

        @Override
        protected Void visitAtTimeZone(AtTimeZone node, Builder<Symbol> context)
        {
            throw createIllegalNodeException(node);
        }

        @Override
        protected Void visitCurrentPath(CurrentPath node, Builder<Symbol> context)
        {
            throw createIllegalNodeException(node);
        }

        @Override
        protected Void visitCurrentUser(CurrentUser node, Builder<Symbol> context)
        {
            throw createIllegalNodeException(node);
        }

        @Override
        protected Void visitLikePredicate(LikePredicate node, Builder<Symbol> context)
        {
            throw createIllegalNodeException(node);
        }

        @Override
        protected Void visitArrayConstructor(ArrayConstructor node, Builder<Symbol> context)
        {
            throw createIllegalNodeException(node);
        }

        private static IllegalArgumentException createIllegalNodeException(Node node)
        {
            return new IllegalArgumentException(node.getClass().getSimpleName() + " should have been replaced with a function call");
        }
    }
}
package io.prestosql.execution;

import io.prestosql.sql.tree.DefaultTraversalVisitor;
import io.prestosql.sql.tree.Parameter;
import io.prestosql.sql.tree.Statement;

import java.util.ArrayList;
import java.util.List;

public final class ParameterExtractor
{
    private ParameterExtractor() {}

    public static int getParameterCount(Statement statement)
    {
        ParameterExtractingVisitor parameterExtractingVisitor = new ParameterExtractingVisitor();
        parameterExtractingVisitor.process(statement, null);
        return parameterExtractingVisitor.getParameters().size();
    }

    public static List<Parameter> getParameters(Statement statement)
    {
        ParameterExtractingVisitor parameterExtractingVisitor = new ParameterExtractingVisitor();
        parameterExtractingVisitor.process(statement, null);
        return parameterExtractingVisitor.getParameters();
    }

    private static class ParameterExtractingVisitor
            extends DefaultTraversalVisitor<Void>
    {
        private final List<Parameter> parameters = new ArrayList<>();

        public List<Parameter> getParameters()
        {
            return parameters;
        }

        @Override
        public Void visitParameter(Parameter node, Void context)
        {
            parameters.add(node);
            return null;
        }
    }
}
     * can return null (e.g., if(a, b, c) might return null for non-null a
     * only if b or c can be null.
     */
    public static boolean mayReturnNullOnNonNullInput(Expression expression)
    {
        requireNonNull(expression, "expression is null");

        AtomicBoolean result = new AtomicBoolean(false);
        new Visitor().process(expression, result);
        return result.get();
    }

    private static class Visitor
            extends DefaultExpressionTraversalVisitor<AtomicBoolean>
    {
        @Override
        protected Void visitCast(Cast node, AtomicBoolean result)
        {
            // Certain casts (e.g., cast(JSON 'null' AS ...)) can return null, but we know
            // that any "type-only" coercion cannot produce null on non-null input, so
            // take advantage of that fact to produce a more precise result.
            //
            // TODO: need a generic way to determine whether a CAST can produce null on non-null input.
            // This should be part of the metadata associated with the CAST. (N.B. the rules in
            // ISO/IEC 9075-2:2016, section 7.16.21 seems to imply that CAST cannot return NULL
            // except for the CAST(NULL AS x) case -- we should fix this at some point)
            //
            // Also, try_cast (i.e., safe cast) can return null
            result.set(node.isSafe() || !node.isTypeOnly());
            return null;
        }

        @Override
        protected Void visitNullIfExpression(NullIfExpression node, AtomicBoolean result)
        {
            result.set(true);
            return null;
        }

        @Override
        protected Void visitDereferenceExpression(DereferenceExpression node, AtomicBoolean result)
        {
            result.set(true);
            return null;
        }

        @Override
        protected Void visitInPredicate(InPredicate node, AtomicBoolean result)
        {
            result.set(true);
            return null;
        }

        @Override
        protected Void visitSearchedCaseExpression(SearchedCaseExpression node, AtomicBoolean result)
        {
            result.set(true);
            return null;
        }

        @Override
        protected Void visitSimpleCaseExpression(SimpleCaseExpression node, AtomicBoolean result)
        {
            result.set(true);
            return null;
        }

        @Override
        protected Void visitSubscriptExpression(SubscriptExpression node, AtomicBoolean result)
        {
            result.set(true);
            return null;
        }

        @Override
        protected Void visitTryExpression(TryExpression node, AtomicBoolean result)
        {
            result.set(true);
            return null;
        }

import static java.util.Objects.requireNonNull;

/**
 * Extract expressions that are free (unbound) references to a lambda argument.
 */
public final class FreeLambdaReferenceExtractor
{
    private FreeLambdaReferenceExtractor() {}

    public static boolean hasFreeReferencesToLambdaArgument(Node node, Analysis analysis)
    {
        return !getFreeReferencesToLambdaArgument(node, analysis).isEmpty();
    }

    public static List<Expression> getFreeReferencesToLambdaArgument(Node node, Analysis analysis)
    {
        Visitor visitor = new Visitor(analysis);
        visitor.process(node, ImmutableSet.of());
        return visitor.getFreeReferencesToLambdaArgument();
    }

    private static class Visitor
            extends DefaultExpressionTraversalVisitor<Set<String>>
    {
        private final Analysis analysis;
        private final ImmutableList.Builder<Expression> freeReferencesToLambdaArgument = ImmutableList.builder();

        private Visitor(Analysis analysis)
        {
            this.analysis = requireNonNull(analysis, "analysis is null");
        }

        List<Expression> getFreeReferencesToLambdaArgument()
        {
            return freeReferencesToLambdaArgument.build();
        }

        @Override
        protected Void visitIdentifier(Identifier node, Set<String> lambdaArgumentNames)
        {
            if (analysis.getLambdaArgumentReferences().containsKey(NodeRef.of(node)) && !lambdaArgumentNames.contains(node.getValue())) {
                freeReferencesToLambdaArgument.add(node);
            }
            return null;
        }

        @Override
        protected Void visitLambdaExpression(LambdaExpression node, Set<String> lambdaArgumentNames)
        {
            return process(node.getBody(), ImmutableSet.<String>builder()
                    .addAll(lambdaArgumentNames)
                    .addAll(node.getArguments().stream()
                            .map(LambdaArgumentDeclaration::getName)
                            .map(Identifier::getValue)
                            .collect(toImmutableSet()))
                    .build());
        }
    }
}

~~~

#### 10. bash

~~~
cd /testbed; ls presto-main/src/test/java/io/prestosql/sql presto-main/src/test/java/io/prestosql/execution | grep -i "param\|Analy\|Extract\|Determ"; ls presto-main/src/test/java/io/prestosql/sql/planner | grep -i "determ\|extract\|null"; sed -n 14,120p presto-main/src/test/java/io/prestosql/sql/planner/TestDeterminismEvaluator.java; grep -n "MUST_BE_AGGREGATE\|EXPRESSION_NOT_AGGREGATE\|NESTED_AGG" -B3 -A3 presto-main/src/test/java/io/prestosql/sql/analyzer/TestAnalyzer.java | head -120; grep -n "public void" presto-main/src/test/java/io/prestosql/sql/query/QueryAssertions.java; sed -n 14,70p presto-parser/src/test/java/io/prestosql/sql/tree/TestLikePredicate.java; grep -n "visitExpression\|visitNode\|visitRow\|visitTry\|visitCoalesce" presto-parser/src/main/java/io/prestosql/sql/TreePrinter.java presto-parser/src/main/java/io/prestosql/sql/tree/DefaultTraversalVisitor.java; tail -30 presto-parser/src/main/java/io/prestosql/sql/tree/DefaultTraversalVisitor.java
(time mvn -o -q -pl presto-main -am install -DskipTests -Dair.check.skip-all=true --help >/dev/null) 2>&1 | tail -3; ls ~/.m2/repository/io/prestosql 2>/dev/null
~~~

**Result 10**

~~~
exit code 0, 2.6s
analyzer
TestDeterminismEvaluator.java
TestEffectivePredicateExtractor.java
TestSortExpressionExtractor.java
package io.prestosql.sql.planner;

import com.google.common.collect.ImmutableList;
import io.prestosql.metadata.Metadata;
import io.prestosql.metadata.MetadataManager;
import io.prestosql.spi.type.ArrayType;
import io.prestosql.spi.type.Type;
import io.prestosql.sql.tree.Expression;
import io.prestosql.sql.tree.FunctionCall;
import io.prestosql.sql.tree.Identifier;
import io.prestosql.sql.tree.NullLiteral;
import io.prestosql.sql.tree.QualifiedName;
import org.testng.annotations.Test;

import java.util.List;

import static io.prestosql.spi.type.DoubleType.DOUBLE;
import static io.prestosql.spi.type.VarcharType.VARCHAR;
import static org.testng.Assert.assertFalse;
import static org.testng.Assert.assertTrue;

public class TestDeterminismEvaluator
{
    private final Metadata metadata = MetadataManager.createTestMetadataManager();

    @Test
    public void testSanity()
    {
        assertFalse(DeterminismEvaluator.isDeterministic(function("rand"), metadata));
        assertFalse(DeterminismEvaluator.isDeterministic(function("random"), metadata));
        assertFalse(DeterminismEvaluator.isDeterministic(function("shuffle", ImmutableList.of(new ArrayType(VARCHAR)), ImmutableList.of(new NullLiteral())), metadata));
        assertFalse(DeterminismEvaluator.isDeterministic(function("uuid"), metadata));
        assertTrue(DeterminismEvaluator.isDeterministic(function("abs", ImmutableList.of(DOUBLE), ImmutableList.of(input("symbol"))), metadata));
        assertFalse(DeterminismEvaluator.isDeterministic(function("abs", ImmutableList.of(DOUBLE), ImmutableList.of(function("rand"))), metadata));
        assertTrue(DeterminismEvaluator.isDeterministic(
                function(
                        "abs",
                        ImmutableList.of(DOUBLE),
                        ImmutableList.of(function("abs", ImmutableList.of(DOUBLE), ImmutableList.of(input("symbol"))))),
                metadata));
    }

    private FunctionCall function(String name)
    {
        return function(name, ImmutableList.of(), ImmutableList.of());
    }

    private FunctionCall function(String name, List<Type> types, List<Expression> arguments)
    {
        return new FunctionCallBuilder(metadata)
                .setName(QualifiedName.of(name))
                .setArguments(types, arguments)
                .build();
    }

    private static Identifier input(String symbol)
    {
        return new Identifier(symbol);
    }
}
72-import static io.prestosql.spi.StandardErrorCode.DUPLICATE_COLUMN_NAME;
73-import static io.prestosql.spi.StandardErrorCode.DUPLICATE_NAMED_QUERY;
74-import static io.prestosql.spi.StandardErrorCode.DUPLICATE_PROPERTY;
75:import static io.prestosql.spi.StandardErrorCode.EXPRESSION_NOT_AGGREGATE;
76-import static io.prestosql.spi.StandardErrorCode.EXPRESSION_NOT_CONSTANT;
77-import static io.prestosql.spi.StandardErrorCode.EXPRESSION_NOT_IN_DISTINCT;
78-import static io.prestosql.spi.StandardErrorCode.EXPRESSION_NOT_SCALAR;
--
91-import static io.prestosql.spi.StandardErrorCode.MISSING_ORDER_BY;
92-import static io.prestosql.spi.StandardErrorCode.MISSING_OVER;
93-import static io.prestosql.spi.StandardErrorCode.MISSING_SCHEMA_NAME;
94:import static io.prestosql.spi.StandardErrorCode.NESTED_AGGREGATION;
95-import static io.prestosql.spi.StandardErrorCode.NESTED_WINDOW;
96-import static io.prestosql.spi.StandardErrorCode.NOT_SUPPORTED;
97-import static io.prestosql.spi.StandardErrorCode.NULL_TREATMENT_NOT_ALLOWED;
--
238-                "    FROM u" +
239-                "    GROUP BY b.b" +
240-                ")")
241:                .hasErrorCode(EXPRESSION_NOT_AGGREGATE)
242-                .hasMessageMatching("line 1:171: 'b.a' must be an aggregate expression or appear in GROUP BY clause");
243-    }
244-
--
262-                .hasMessageMatching("line 1:81: Invalid reference to output projection attribute from ORDER BY aggregation");
263-
264-        assertFails("SELECT row_number() over() as a from (values (41, 42), (-41, -42)) t(a,b) group by a+b order by a+b")
265:                .hasErrorCode(EXPRESSION_NOT_AGGREGATE)
266-                .hasMessageMatching("\\Qline 1:98: '(a + b)' must be an aggregate expression or appear in GROUP BY clause\\E");
267-    }
268-
--
308-    public void testGroupByWithWildcard()
309-    {
310-        assertFails("SELECT * FROM t1 GROUP BY 1")
311:                .hasErrorCode(EXPRESSION_NOT_AGGREGATE);
312-        assertFails("SELECT u1.*, u2.* FROM (select a, b + 1 from t1) u1 JOIN (select a, b + 2 from t1) u2 ON u1.a = u2.a GROUP BY u1.a, u2.a, 3")
313:                .hasErrorCode(EXPRESSION_NOT_AGGREGATE);
314-    }
315-
316-    @Test
--
403-                "FROM t1 u GROUP BY b");
404-
405-        assertFails("SELECT (SELECT u.a from (values 1) x(a)) FROM t1 u GROUP BY b")
406:                .hasErrorCode(EXPRESSION_NOT_AGGREGATE)
407-                .hasMessageMatching("line 1:16: Subquery uses 'u.a' which must appear in GROUP BY clause");
408-
409-        assertFails("SELECT (SELECT a+2) FROM t1 GROUP BY a+1")
410:                .hasErrorCode(EXPRESSION_NOT_AGGREGATE)
411-                .hasMessageMatching("line 1:16: Subquery uses 'a' which must appear in GROUP BY clause");
412-
413-        assertFails("SELECT (SELECT 1 FROM t1 WHERE a = u.a) FROM t1 u GROUP BY b")
414:                .hasErrorCode(EXPRESSION_NOT_AGGREGATE)
415-                .hasMessageMatching("line 1:36: Subquery uses 'u.a' which must appear in GROUP BY clause");
416-
417-        // (t1.)a is not part of GROUP BY
418-        assertFails("SELECT (SELECT a as a) FROM t1 GROUP BY b")
419:                .hasErrorCode(EXPRESSION_NOT_AGGREGATE);
420-
421-        // u.a is not GROUP-ed BY but select Subquery expression is using a different (shadowing) u.a
422-        analyze("SELECT (SELECT 1 FROM t1 u WHERE a = u.a) FROM t1 u GROUP BY b");
--
433-                "FROM t1 u GROUP BY b");
434-
435-        assertFails("SELECT EXISTS(SELECT u.a from (values 1) x(a)) FROM t1 u GROUP BY b")
436:                .hasErrorCode(EXPRESSION_NOT_AGGREGATE)
437-                .hasMessageMatching("line 1:22: Subquery uses 'u.a' which must appear in GROUP BY clause");
438-
439-        assertFails("SELECT EXISTS(SELECT a+2) FROM t1 GROUP BY a+1")
440:                .hasErrorCode(EXPRESSION_NOT_AGGREGATE)
441-                .hasMessageMatching("line 1:22: Subquery uses 'a' which must appear in GROUP BY clause");
442-
443-        assertFails("SELECT EXISTS(SELECT 1 FROM t1 WHERE a = u.a) FROM t1 u GROUP BY b")
444:                .hasErrorCode(EXPRESSION_NOT_AGGREGATE)
445-                .hasMessageMatching("line 1:42: Subquery uses 'u.a' which must appear in GROUP BY clause");
446-
447-        // (t1.)a is not part of GROUP BY
448-        assertFails("SELECT EXISTS(SELECT a as a) FROM t1 GROUP BY b")
449:                .hasErrorCode(EXPRESSION_NOT_AGGREGATE);
450-
451-        // u.a is not GROUP-ed BY but select Subquery expression is using a different (shadowing) u.a
452-        analyze("SELECT EXISTS(SELECT 1 FROM t1 u WHERE a = u.a) FROM t1 u GROUP BY b");
--
462-        assertFails("SELECT (SELECT t.a.someField) " +
463-                "FROM (VALUES ROW(CAST(ROW(1) AS ROW(someField BIGINT)), 2)) t(a, b) " +
464-                "GROUP BY b")
465:                .hasErrorCode(EXPRESSION_NOT_AGGREGATE)
466-                .hasMessageMatching("line 1:16: Subquery uses 't.a' which must appear in GROUP BY clause");
467-    }
468-
--
524-    public void testNestedAggregation()
525-    {
526-        assertFails("SELECT sum(count(*)) FROM t1")
527:                .hasErrorCode(NESTED_AGGREGATION);
528-    }
529-
530-    @Test
--
624-    public void testNonAggregate()
625-    {
626-        assertFails("SELECT 'a', array[b][1] FROM t1 GROUP BY 1")
627:                .hasErrorCode(EXPRESSION_NOT_AGGREGATE);
628-        assertFails("SELECT a, sum(b) FROM t1")
629:                .hasErrorCode(EXPRESSION_NOT_AGGREGATE);
630-        assertFails("SELECT sum(b) / a FROM t1")
631:                .hasErrorCode(EXPRESSION_NOT_AGGREGATE);
632-        assertFails("SELECT sum(b) / a FROM t1 GROUP BY c")
633:                .hasErrorCode(EXPRESSION_NOT_AGGREGATE);
634-        assertFails("SELECT sum(b) FROM t1 ORDER BY a + 1")
635:                .hasErrorCode(EXPRESSION_NOT_AGGREGATE);
636-        assertFails("SELECT a, sum(b) FROM t1 GROUP BY a HAVING c > 5")
637:                .hasErrorCode(EXPRESSION_NOT_AGGREGATE);
638-        assertFails("SELECT count(*) over (PARTITION BY a) FROM t1 GROUP BY b")
639:                .hasErrorCode(EXPRESSION_NOT_AGGREGATE);
640-        assertFails("SELECT count(*) over (ORDER BY a) FROM t1 GROUP BY b")
641:                .hasErrorCode(EXPRESSION_NOT_AGGREGATE);
642-        assertFails("SELECT count(*) over (ORDER BY count(*) ROWS a PRECEDING) FROM t1 GROUP BY b")
643:                .hasErrorCode(EXPRESSION_NOT_AGGREGATE);
64:    public void assertFails(@Language("SQL") String sql, @Language("RegExp") String expectedMessageRegExp)
78:    public void assertQueryAndPlan(
89:    public void assertQuery(@Language("SQL") String actual, @Language("SQL") String expected)
94:    public void assertQuery(Session session, @Language("SQL") String actual, @Language("SQL") String expected)
99:    public void assertQueryOrdered(@Language("SQL") String actual, @Language("SQL") String expected)
104:    public void assertQuery(Session session, @Language("SQL") String actual, @Language("SQL") String expected, boolean ensureOrdering)
137:    public void assertQueryReturnsEmptyResult(@Language("SQL") String actual)
177:    public void close()
package io.prestosql.sql.tree;

import com.google.common.collect.ImmutableList;
import org.testng.annotations.Test;

import java.util.Optional;

import static org.testng.Assert.assertEquals;

public class TestLikePredicate
{
    @Test
    public void testGetChildren()
    {
        StringLiteral value = new StringLiteral("a");
        StringLiteral pattern = new StringLiteral("b");
        StringLiteral escape = new StringLiteral("c");

        assertEquals(new LikePredicate(value, pattern, escape).getChildren(), ImmutableList.of(value, pattern, escape));
        assertEquals(new LikePredicate(value, pattern, Optional.empty()).getChildren(), ImmutableList.of(value, pattern));
    }
}
presto-parser/src/main/java/io/prestosql/sql/TreePrinter.java:77:            protected Void visitNode(Node node, Integer indentLevel)
presto-parser/src/main/java/io/prestosql/sql/TreePrinter.java:354:            protected Void visitRow(Row node, Integer indentLevel)
presto-parser/src/main/java/io/prestosql/sql/TreePrinter.java:358:                super.visitRow(node, indentLevel + 1);
presto-parser/src/main/java/io/prestosql/sql/tree/DefaultTraversalVisitor.java:53:    protected Void visitCoalesceExpression(CoalesceExpression node, C context)
presto-parser/src/main/java/io/prestosql/sql/tree/DefaultTraversalVisitor.java:298:    protected Void visitTryExpression(TryExpression node, C context)
presto-parser/src/main/java/io/prestosql/sql/tree/DefaultTraversalVisitor.java:438:    protected Void visitRow(Row node, C context)
        }

        return null;
    }

    @Override
    protected Void visitQuantifiedComparisonExpression(QuantifiedComparisonExpression node, C context)
    {
        process(node.getValue(), context);
        process(node.getSubquery(), context);

        return null;
    }

    @Override
    protected Void visitExists(ExistsPredicate node, C context)
    {
        process(node.getSubquery(), context);

        return null;
    }

    @Override
    protected Void visitLateral(Lateral node, C context)
    {
        process(node.getQuery(), context);

        return null;
    }
}
real	0m2.047s
user	0m1.987s
sys	0m0.630s
presto-maven-plugin
tpch

~~~

#### 11. edit

~~~
{
 "path": "presto-main/src/test/java/io/prestosql/sql/query/TestExpressions.java",
 "old": "        assertions.assertQuery(\"SELECT try(k) FROM (SELECT null) t(k)\", \"VALUES null\");\n    }\n",
 "new": "        assertions.assertQuery(\"SELECT try(k) FROM (SELECT null) t(k)\", \"VALUES null\");\n    }\n\n    @Test\n    public void testAggregationInFormat()\n    {\n        assertions.assertQuery(\n                \"SELECT format('%.6f', sum(fees / 1e6)) FROM (VALUES (1000000, '2020-05-01'), (500000, '2020-05-01'), (7, '2020-05-02')) rollup(fees, logdate) WHERE logdate = '2020-05-01'\",\n                \"VALUES CAST('1.500000' AS varchar)\");\n        assertions.assertQuery(\"SELECT format('%.6f', sum(1000000 / 1e6))\", \"VALUES CAST('1.000000' AS varchar)\");\n        assertions.assertQuery(\"SELECT format('%s', avg(1))\", \"VALUES CAST('1.0' AS varchar)\");\n        assertions.assertQuery(\"SELECT format('%s %s', count(*), max(x)) FROM (VALUES 1, 2) t(x)\", \"VALUES CAST('2 2' AS varchar)\");\n        assertions.assertQuery(\"SELECT format('%s', sum(x)) FROM (VALUES 1) t(x) WHERE x > 1\", \"VALUES CAST('null' AS varchar)\");\n\n        // aggregation as the format string\n        assertions.assertQuery(\"SELECT format(max(f), 5) FROM (VALUES '%03d') t(f)\", \"VALUES CAST('005' AS varchar)\");\n\n        // aggregation nested in other expressions, and format nested in other expressions\n        assertions.assertQuery(\"SELECT upper(format('a%s', sum(x) + 1)) FROM (VALUES 1, 2) t(x)\", \"VALUES CAST('A4' AS varchar)\");\n        assertions.assertQuery(\"SELECT format('%s', format('%03d', sum(x))) FROM (VALUES 1, 2) t(x)\", \"VALUES CAST('003' AS varchar)\");\n        assertions.assertQuery(\"SELECT format('%s', count(*) FILTER (WHERE x > 1)) FROM (VALUES 1, 2) t(x)\", \"VALUES CAST('1' AS varchar)\");\n\n        // format inside aggregation\n        assertions.assertQuery(\"SELECT max(format('%03d', x)) FROM (VALUES 1, 2) t(x)\", \"VALUES CAST('002' AS varchar)\");\n\n        // GROUP BY, HAVING, ORDER BY\n        assertions.assertQuery(\n                \"SELECT format('%s:%s', k, sum(v)) FROM (VALUES ('a', 1), ('a', 2), ('b', 3)) t(k, v) GROUP BY k\",\n                \"VALUES CAST('a:3' AS varchar), CAST('b:3' AS varchar)\");\n        assertions.assertQuery(\n                \"SELECT format('%s', k), count(*) FROM (VALUES 'a', 'a', 'b') t(k) GROUP BY format('%s', k)\",\n                \"VALUES (CAST('a' AS varchar), BIGINT '2'), (CAST('b' AS varchar), BIGINT '1')\");\n        assertions.assertQuery(\n                \"SELECT k FROM (VALUES (1, 1), (1, 2), (2, 5)) t(k, v) GROUP BY k HAVING format('%s', sum(v)) = '3'\",\n                \"VALUES 1\");\n        assertions.assertQueryOrdered(\n                \"SELECT k FROM (VALUES (1, 1), (1, 2), (2, 1)) t(k, v) GROUP BY k ORDER BY format('%s', sum(v))\",\n                \"VALUES 2, 1\");\n    }\n\n    @Test\n    public void testWindowFunctionInFormat()\n    {\n        assertions.assertQuery(\n                \"SELECT format('%s', sum(x) OVER (ORDER BY x)) FROM (VALUES 1, 2) t(x)\",\n                \"VALUES CAST('1' AS varchar), CAST('3' AS varchar)\");\n        assertions.assertQuery(\n                \"SELECT format('%s/%s', sum(x), sum(sum(x)) OVER ()) FROM (VALUES 1, 2) t(x) GROUP BY x\",\n                \"VALUES CAST('1/3' AS varchar), CAST('2/3' AS varchar)\");\n    }\n\n    @Test\n    public void testSubqueryInFormat()\n    {\n        assertions.assertQuery(\"SELECT format('%s', (SELECT 5))\", \"VALUES CAST('5' AS varchar)\");\n        assertions.assertQuery(\"SELECT format('%s', (SELECT max(y) FROM (VALUES 7, 8) u(y))) FROM (VALUES 1) t(x)\", \"VALUES CAST('8' AS varchar)\");\n    }\n\n    @Test\n    public void testLambdaArgumentInFormat()\n    {\n        assertions.assertQuery(\n                \"SELECT transform(ARRAY[1, 2], x -> format('%03d', x))\",\n                \"VALUES ARRAY[CAST('001' AS varchar), CAST('002' AS varchar)]\");\n    }\n"
}
~~~

**Result 11**

~~~
Edited presto-main/src/test/java/io/prestosql/sql/query/TestExpressions.java (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 12. edit

~~~
{
 "path": "presto-main/src/test/java/io/prestosql/sql/analyzer/TestAnalyzer.java",
 "old": "        assertFails(\"SELECT sum(count(*)) FROM t1\")\n                .hasErrorCode(NESTED_AGGREGATION);\n    }\n",
 "new": "        assertFails(\"SELECT sum(count(*)) FROM t1\")\n                .hasErrorCode(NESTED_AGGREGATION);\n        assertFails(\"SELECT max(format('%s', count(*))) FROM t1\")\n                .hasErrorCode(NESTED_AGGREGATION);\n    }\n\n    @Test\n    public void testFormatWithAggregation()\n    {\n        analyze(\"SELECT format('%s', sum(b)) FROM t1\");\n        analyze(\"SELECT format('%s %s', a, sum(b)) FROM t1 GROUP BY a\");\n        analyze(\"SELECT format('%s', a) FROM t1 GROUP BY a\");\n        assertFails(\"SELECT format('%s %s', a, sum(b)) FROM t1\")\n                .hasErrorCode(EXPRESSION_NOT_AGGREGATE);\n        assertFails(\"SELECT format('%s', a) FROM t1 GROUP BY b\")\n                .hasErrorCode(EXPRESSION_NOT_AGGREGATE);\n        assertFails(\"SELECT a FROM t1 WHERE format('%s', sum(b)) = '1'\")\n                .hasErrorCode(EXPRESSION_NOT_SCALAR);\n    }\n"
}
~~~

**Result 12**

~~~
Edited presto-main/src/test/java/io/prestosql/sql/analyzer/TestAnalyzer.java (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 13. bash

~~~
{
 "command": "cd /testbed; (time mvn -o -q -pl presto-main -am test -DfailIfNoTests=false -Dair.check.skip-all=true -Dtest='TestExpressions,TestAnalyzer') 2>&1 | grep -v \"^\\s*at \" | cut -c1-300 | tail -90",
 "timeout_s": 1800
}
~~~

**Result 13**

~~~
exit code 0, 145.8s
[ERROR] Tests run: 135, Failures: 4, Errors: 0, Skipped: 0, Time elapsed: 22.609 s <<< FAILURE! - in TestSuite
[ERROR] testAggregationInFormat(io.prestosql.sql.query.TestExpressions)  Time elapsed: 0.257 s  <<< FAILURE!
java.lang.AssertionError: Execution of 'actual' query failed: SELECT format('%.6f', sum(fees / 1e6)) FROM (VALUES (1000000, '2020-05-01'), (500000, '2020-05-01'), (7, '2020-05-02')) rollup(fees, logdate) WHERE logdate = '2020-05-01'
Caused by: io.prestosql.sql.parser.ParsingException: line 1:121: mismatched input 'rollup'. Expecting: '%', ')', '*', '+', ',', '-', '.', '/', 'AND', 'AS', 'AT', 'CROSS', 'EXCEPT', 'FETCH', 'FULL', 'GROUP', 'HAVING', 'INNER', 'INTERSECT', 'JOIN', 'LEFT', 'LIMIT', 'NATURAL', 'OFFSET', 'OR', 'ORDER',
	... 15 more
Caused by: org.antlr.v4.runtime.InputMismatchException
	... 29 more

[ERROR] testFormatWithAggregation(io.prestosql.sql.analyzer.TestAnalyzer)  Time elapsed: 0.04 s  <<< FAILURE!
java.lang.UnsupportedOperationException: aggregation analysis not yet implemented for: io.prestosql.sql.tree.Format

[ERROR] testNestedAggregation(io.prestosql.sql.analyzer.TestAnalyzer)  Time elapsed: 0.061 s  <<< FAILURE!
java.lang.AssertionError: PrestoException should have been thrown

[ERROR] testWindowFunctionInFormat(io.prestosql.sql.query.TestExpressions)  Time elapsed: 0.031 s  <<< FAILURE!
java.lang.AssertionError: Execution of 'actual' query failed: SELECT format('%s', sum(x) OVER (ORDER BY x)) FROM (VALUES 1, 2) t(x)
Caused by: io.prestosql.spi.PrestoException: Compiler failed
	... 15 more
Caused by: java.lang.RuntimeException: java.lang.ClassCastException: class io.prestosql.operator.aggregation.ParametricAggregation cannot be cast to class io.prestosql.metadata.SqlScalarFunction (io.prestosql.operator.aggregation.ParametricAggregation and io.prestosql.metadata.SqlScalarFunction are
	... 31 more
Caused by: java.lang.ClassCastException: class io.prestosql.operator.aggregation.ParametricAggregation cannot be cast to class io.prestosql.metadata.SqlScalarFunction (io.prestosql.operator.aggregation.ParametricAggregation and io.prestosql.metadata.SqlScalarFunction are in unnamed module of loader
	... 68 more

[ERROR] Failures:
[ERROR]   TestAnalyzer.testFormatWithAggregation:536->analyze:2267->analyze:2275->lambda$analyze$19:2278 ? UnsupportedOperation
[ERROR]   TestAnalyzer.testNestedAggregation:528->assertFails:2289->assertFails:2284 PrestoException should have been thrown
[ERROR]   TestExpressions.testAggregationInFormat:62 Execution of 'actual' query failed: SELECT format('%.6f', sum(fees / 1e6)) FROM (VALUES (1000000, '2020-05-01'), (500000, '2020-05-01'), (7, '2020-05-02')) rollup(fees, logdate) WHERE logdate = '2020-05-01'
[ERROR]   TestExpressions.testWindowFunctionInFormat:99 Execution of 'actual' query failed: SELECT format('%s', sum(x) OVER (ORDER BY x)) FROM (VALUES 1, 2) t(x)
[ERROR] Tests run: 135, Failures: 4, Errors: 0, Skipped: 0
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

real	2m25.352s
user	4m30.841s
sys	0m26.501s

~~~

**Assistant**

~~~
Reproduced, including `Compiler failed`. One test failure is my own alias (`rollup` is reserved). I'll fix the alias, then the source.
~~~

#### 14. bash

~~~
cd /testbed; grep -n "tree\.\(FieldReference\|Extract\|ExistsPredicate\|Format\|FunctionCall\);" presto-main/src/main/java/io/prestosql/sql/analyzer/AggregationAnalyzer.java; sed -n 14,60p presto-main/src/main/java/io/prestosql/sql/analyzer/ScopeReferenceExtractor.java; sed -n 40,120p presto-main/src/main/java/io/prestosql/sql/planner/SubqueryPlanner.java | grep -n Visitor; sed -n 1,60p presto-docs/src/main/sphinx/release/release-334.rst 2>/dev/null; ls presto-docs/src/main/sphinx/release | sort -V | tail -2; grep -n -B3 -A25 "PARAMETER\|testParam" presto-parser/src/test/java/io/prestosql/sql/parser/TestSqlParser.java | grep -n "void" ; grep -rln "ParameterExtractor" --include=*.java . ; grep -rn "Wrong number of param\|Incorrect number of parameters" --include=*.java . | head
~~~

#### 15. edit

~~~
{
 "path": "presto-main/src/test/java/io/prestosql/sql/query/TestExpressions.java",
 "old": "rollup(fees, logdate)",
 "new": "t(fees, logdate)"
}
~~~

#### 16. edit

~~~
{
 "path": "presto-parser/src/main/java/io/prestosql/sql/tree/DefaultTraversalVisitor.java",
 "old": "    @Override\n    protected Void visitAtTimeZone(",
 "new": "    @Override\n    protected Void visitFormat(Format node, C context)\n    {\n        for (Expression argument : node.getArguments()) {\n            process(argument, context);\n        }\n\n        return null;\n    }\n\n    @Override\n    protected Void visitAtTimeZone("
}
~~~

#### 17. edit

~~~
{
 "path": "presto-main/src/main/java/io/prestosql/sql/analyzer/AggregationAnalyzer.java",
 "old": "        @Override\n        protected Boolean visitParameter(",
 "new": "        @Override\n        protected Boolean visitFormat(Format node, Void context)\n        {\n            return node.getArguments().stream().allMatch(expression -> process(expression, context));\n        }\n\n        @Override\n        protected Boolean visitParameter("
}
~~~

#### 18. edit

~~~
{
 "path": "presto-main/src/main/java/io/prestosql/sql/analyzer/AggregationAnalyzer.java",
 "old": "import io.prestosql.sql.tree.FunctionCall;\n",
 "new": "import io.prestosql.sql.tree.Format;\nimport io.prestosql.sql.tree.FunctionCall;\n"
}
~~~

**Result 14**

~~~
exit code 0, 4.9s
31:import io.prestosql.sql.tree.ExistsPredicate;
33:import io.prestosql.sql.tree.Extract;
34:import io.prestosql.sql.tree.FieldReference;
35:import io.prestosql.sql.tree.FunctionCall;
package io.prestosql.sql.analyzer;

import io.prestosql.sql.tree.Expression;
import io.prestosql.sql.tree.Node;
import io.prestosql.sql.tree.NodeRef;
import io.prestosql.sql.util.AstUtils;

import java.util.Map;
import java.util.Objects;
import java.util.stream.Stream;

import static java.util.Objects.requireNonNull;

/**
 * Extract expressions that are references to a given scope.
 */
final class ScopeReferenceExtractor
{
    private ScopeReferenceExtractor() {}

    public static boolean hasReferencesToScope(Node node, Analysis analysis, Scope scope)
    {
        return getReferencesToScope(node, analysis, scope).findAny().isPresent();
    }

    public static Stream<Expression> getReferencesToScope(Node node, Analysis analysis, Scope scope)
    {
        Map<NodeRef<Expression>, FieldId> columnReferences = analysis.getColumnReferenceFields();

        return AstUtils.preOrder(node)
                .filter(Expression.class::isInstance)
                .map(Expression.class::cast)
                .filter(expression -> columnReferences.containsKey(NodeRef.of(expression)))
                .filter(expression -> isReferenceToScope(expression, scope, columnReferences));
    }

    private static boolean isReferenceToScope(Expression node, Scope scope, Map<NodeRef<Expression>, FieldId> columnReferences)
    {
        FieldId fieldId = columnReferences.get(NodeRef.of(node));
        requireNonNull(fieldId, () -> "No FieldId for " + node);
        return isFieldFromScope(fieldId, scope);
    }

    public static boolean isFieldFromScope(FieldId fieldId, Scope scope)
    {
        return Objects.equals(fieldId.getRelationId(), scope.getRelationId());
    }
release-332.rst
release-333.rst
./presto-main/src/main/java/io/prestosql/execution/QueryPreparer.java
./presto-main/src/main/java/io/prestosql/execution/ParameterExtractor.java
./presto-main/src/main/java/io/prestosql/sql/rewrite/DescribeInputRewrite.java
./presto-main/src/main/java/io/prestosql/sql/ParameterUtils.java
./presto-main/src/main/java/io/prestosql/execution/QueryPreparer.java:88:            throw semanticException(INVALID_PARAMETER_USAGE, node, "Incorrect number of parameters: expected %s but found %s", parameterCount, parameterValues.size());
./presto-tests/src/test/java/io/prestosql/tests/AbstractTestEngineOnlyQueries.java:720:                "line 1:1: Incorrect number of parameters: expected 1 but found 0");

~~~

**Result 15**

~~~
Edited presto-main/src/test/java/io/prestosql/sql/query/TestExpressions.java (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

**Result 16**

~~~
Edited presto-parser/src/main/java/io/prestosql/sql/tree/DefaultTraversalVisitor.java (1 replacement(s)).
~~~

**Result 17**

~~~
Edited presto-main/src/main/java/io/prestosql/sql/analyzer/AggregationAnalyzer.java (1 replacement(s)).
~~~

**Result 18**

~~~
Edited presto-main/src/main/java/io/prestosql/sql/analyzer/AggregationAnalyzer.java (1 replacement(s)).
~~~

#### 19. bash

~~~
{
 "command": "cd /testbed; (time mvn -o -q -pl presto-parser,presto-main -am test -DfailIfNoTests=false -Dair.check.skip-all=true -Dtest='io.prestosql.sql.query.*Test*,Test*Analyzer,TestFormatFunction,TestSqlParser*,TestStatementBuilder,TestDeterminismEvaluator,TestLogicalPlanner,TestCanonicalize*,TestDescribe*,TestLambda*') 2>&1 | grep -v \"^\\s*at \" | cut -c1-300 | tail -50; ls -la presto-main/target/surefire-reports/*.txt; cat presto-main/target/surefire-reports/*.txt | grep \"Tests run\"; cat presto-parser/target/surefire-reports/*.txt | grep \"Tests run\"; git status --short; git diff -- '*/main/*'",
 "timeout_s": 2400
}
~~~

**Result 19**

~~~
exit code 0, 343.6s

real	5m42.040s
user	11m26.098s
sys	0m56.412s
-rw-r--r-- 1 root root 271 Dec 23 01:27 presto-main/target/surefire-reports/TestSuite.txt
-rw-r--r-- 1 root root 345 Dec 20 14:57 presto-main/target/surefire-reports/io.prestosql.tests.TestVerifyPrestoMainTestSetup.txt
Tests run: 344, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 212.561 s - in TestSuite
Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 1.068 s - in io.prestosql.tests.TestVerifyPrestoMainTestSetup
Tests run: 171, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 4.829 s - in TestSuite
 M presto-main/src/main/java/io/prestosql/sql/analyzer/AggregationAnalyzer.java
 M presto-main/src/test/java/io/prestosql/sql/analyzer/TestAnalyzer.java
 M presto-main/src/test/java/io/prestosql/sql/query/TestExpressions.java
 M presto-parser/src/main/java/io/prestosql/sql/tree/DefaultTraversalVisitor.java
diff --git a/presto-main/src/main/java/io/prestosql/sql/analyzer/AggregationAnalyzer.java b/presto-main/src/main/java/io/prestosql/sql/analyzer/AggregationAnalyzer.java
index 81ed6bc407..b76c85ef22 100644
--- a/presto-main/src/main/java/io/prestosql/sql/analyzer/AggregationAnalyzer.java
+++ b/presto-main/src/main/java/io/prestosql/sql/analyzer/AggregationAnalyzer.java
@@ -32,6 +32,7 @@ import io.prestosql.sql.tree.ExistsPredicate;
 import io.prestosql.sql.tree.Expression;
 import io.prestosql.sql.tree.Extract;
 import io.prestosql.sql.tree.FieldReference;
+import io.prestosql.sql.tree.Format;
 import io.prestosql.sql.tree.FunctionCall;
 import io.prestosql.sql.tree.GroupingOperation;
 import io.prestosql.sql.tree.Identifier;
@@ -606,6 +607,12 @@ class AggregationAnalyzer
                     .allMatch(item -> process(item, context));
         }

+        @Override
+        protected Boolean visitFormat(Format node, Void context)
+        {
+            return node.getArguments().stream().allMatch(expression -> process(expression, context));
+        }
+
         @Override
         protected Boolean visitParameter(Parameter node, Void context)
         {
diff --git a/presto-parser/src/main/java/io/prestosql/sql/tree/DefaultTraversalVisitor.java b/presto-parser/src/main/java/io/prestosql/sql/tree/DefaultTraversalVisitor.java
index 16d18ad49d..156d7af958 100644
--- a/presto-parser/src/main/java/io/prestosql/sql/tree/DefaultTraversalVisitor.java
+++ b/presto-parser/src/main/java/io/prestosql/sql/tree/DefaultTraversalVisitor.java
@@ -59,6 +59,16 @@ public abstract class DefaultTraversalVisitor<C>
         return null;
     }

+    @Override
+    protected Void visitFormat(Format node, C context)
+    {
+        for (Expression argument : node.getArguments()) {
+            process(argument, context);
+        }
+
+        return null;
+    }
+
     @Override
     protected Void visitAtTimeZone(AtTimeZone node, C context)
     {

~~~

**Assistant**

~~~
`format()` now accepts aggregations in its arguments, so the issue's `format('%.6f', sum(fees / 1e6))` works without the subquery workaround. The parser tests and the related `presto-main` tests (SQL query, analyzer, planner and `format` tests) pass. I didn't run the full test suite or checkstyle.

**Cause:** `format()` has its own syntax tree node, and two places didn't handle it:
- **`DefaultTraversalVisitor`** never looked inside `format()`, so the planner didn't see the `sum(...)`. It was then compiled as a scalar function, which gave "Compiler failed". It now visits every argument.
- **`AggregationAnalyzer`** had no case for `format()`, so any grouped query using it failed with "aggregation analysis not yet implemented". It now checks each argument against the `GROUP BY`.

**Also fixed by the same change:**
- Window functions inside `format()` failed with the same compiler error and now work.
- Aggregations nested through `format()`, such as `max(format('%s', count(*)))`, are now rejected with the usual nested-aggregation error.

**Tests:** I added cases to `TestExpressions` and `TestAnalyzer`:
- the issue's query run on inline sample data
- `GROUP BY`, `HAVING` and `ORDER BY`
- empty input and `FILTER`
- an aggregation used as the format string
- window functions, subqueries and lambdas
- the expected error cases

**Not changed:** from reading `AggregationAnalyzer`, `current_user`, `current_path` and quantified comparisons (such as `> ALL (subquery)`) also have no case there. They probably fail in aggregation queries with the same "not yet implemented" error. I didn't test this, and it is separate from this issue.
~~~

Session completed.
