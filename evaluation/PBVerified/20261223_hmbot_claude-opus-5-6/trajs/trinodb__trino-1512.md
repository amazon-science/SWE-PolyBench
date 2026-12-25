# trinodb__trino-1512

Local evaluation result: resolved.

Submitted patch SHA-256: `b4328ed285bb7eedc173d1246e90f4971b089ad91dacbb6baee317835a5f5f6e`

## Submitted run

Claude Code 2.1.355 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
cd /testbed; git log --oneline | head -3; git status --short | head; F=$(find . -name HashGenerationOptimizer.java); echo $F; git log --oneline -- $F | head; cat $F; grep -rln "HashGenerationOptimizer\|optimize_hash_generation\|OPTIMIZE_HASH_GENERATION" --include=*.java .
~~~

#### 2. bash

~~~
cd /testbed; git log -3 --stat 67bb04200505bbe69a28e0aefd4b17d977c81240 | head -40; git log --oneline -8 --stat -- presto-main/src/test/java/io/prestosql/sql/planner/TestLogicalPlanner.java | head -80; ls presto-main/src/test/java/io/prestosql/sql/query presto-main/src/test/java/io/prestosql/sql/planner presto-main/src/test/java/io/prestosql/sql/planner/optimizations
~~~

**Result 1**

~~~
exit code 0, 2.1s
0637de3ef0 Verify aggregation argument count matches function signature
38c4326a46 Update for Bootstrap and LifeCycleManager changes
2eda92a392 Simplify expression based on effective predicate
./presto-main/src/main/java/io/prestosql/sql/planner/optimizations/HashGenerationOptimizer.java
530d51bcee Pass metadata and types on use
fb8750ee42 Support OUTER / INNER JOIN UNNEST ON true
5ab3e1397c Rename LateralJoin to CorrelatedJoin
3583d8eef2 Remove unused variable
67bb042005 Remove redundant hash computation
9f78af6fec Add FunctionCallBuilder
58b86da0ed Move operator name mange to Signature
4f8d98abdc Remove unnecessary FunctionRegistry.mangleOperatorName(String)
b774c99cff Dynamic filtering: Planner
68145e4a2e Fix expression type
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
package io.prestosql.sql.planner.optimizations;

import com.google.common.collect.BiMap;
import com.google.common.collect.ImmutableBiMap;
import com.google.common.collect.ImmutableList;
import com.google.common.collect.ImmutableListMultimap;
import com.google.common.collect.ImmutableMap;
import com.google.common.collect.ImmutableSet;
import com.google.common.collect.Iterables;
import com.google.common.collect.Lists;
import io.prestosql.Session;
import io.prestosql.SystemSessionProperties;
import io.prestosql.execution.warnings.WarningCollector;
import io.prestosql.metadata.Metadata;
import io.prestosql.spi.function.OperatorType;
import io.prestosql.spi.type.StandardTypes;
import io.prestosql.sql.planner.FunctionCallBuilder;
import io.prestosql.sql.planner.Partitioning.ArgumentBinding;
import io.prestosql.sql.planner.PartitioningScheme;
import io.prestosql.sql.planner.PlanNodeIdAllocator;
import io.prestosql.sql.planner.Symbol;
import io.prestosql.sql.planner.SymbolAllocator;
import io.prestosql.sql.planner.TypeProvider;
import io.prestosql.sql.planner.plan.AggregationNode;
import io.prestosql.sql.planner.plan.ApplyNode;
import io.prestosql.sql.planner.plan.Assignments;
import io.prestosql.sql.planner.plan.CorrelatedJoinNode;
import io.prestosql.sql.planner.plan.DistinctLimitNode;
import io.prestosql.sql.planner.plan.EnforceSingleRowNode;
import io.prestosql.sql.planner.plan.ExchangeNode;
import io.prestosql.sql.planner.plan.GroupIdNode;
import io.prestosql.sql.planner.plan.IndexJoinNode;
import io.prestosql.sql.planner.plan.IndexJoinNode.EquiJoinClause;
import io.prestosql.sql.planner.plan.JoinNode;
import io.prestosql.sql.planner.plan.MarkDistinctNode;
import io.prestosql.sql.planner.plan.PlanNode;
import io.prestosql.sql.planner.plan.PlanVisitor;
import io.prestosql.sql.planner.plan.ProjectNode;
import io.prestosql.sql.planner.plan.RowNumberNode;
import io.prestosql.sql.planner.plan.SemiJoinNode;
import io.prestosql.sql.planner.plan.SpatialJoinNode;
import io.prestosql.sql.planner.plan.TopNRowNumberNode;
import io.prestosql.sql.planner.plan.UnionNode;
import io.prestosql.sql.planner.plan.UnnestNode;
import io.prestosql.sql.planner.plan.WindowNode;
import io.prestosql.sql.tree.CoalesceExpression;
import io.prestosql.sql.tree.Expression;
import io.prestosql.sql.tree.FunctionCall;
import io.prestosql.sql.tree.GenericLiteral;
import io.prestosql.sql.tree.LongLiteral;
import io.prestosql.sql.tree.QualifiedName;
import io.prestosql.sql.tree.SymbolReference;

import java.util.HashMap;
import java.util.List;
import java.util.Map;
import java.util.Map.Entry;
import java.util.Objects;
import java.util.Optional;
import java.util.Set;
import java.util.function.Function;

import static com.google.common.base.MoreObjects.toStringHelper;
import static com.google.common.base.Preconditions.checkArgument;
import static com.google.common.base.Preconditions.checkState;
import static com.google.common.base.Verify.verify;
import static com.google.common.collect.ImmutableList.toImmutableList;
import static com.google.common.collect.ImmutableMap.toImmutableMap;
import static io.prestosql.metadata.Signature.mangleOperatorName;
import static io.prestosql.spi.type.BigintType.BIGINT;
import static io.prestosql.sql.planner.SystemPartitioningHandle.FIXED_HASH_DISTRIBUTION;
import static io.prestosql.sql.planner.plan.ChildReplacer.replaceChildren;
import static io.prestosql.sql.planner.plan.JoinNode.Type.INNER;
import static io.prestosql.sql.planner.plan.JoinNode.Type.LEFT;
import static io.prestosql.sql.planner.plan.JoinNode.Type.RIGHT;
import static io.prestosql.type.TypeUtils.NULL_HASH_CODE;
import static java.util.Objects.requireNonNull;
import static java.util.stream.Stream.concat;

public class HashGenerationOptimizer
        implements PlanOptimizer
{
    public static final int INITIAL_HASH_VALUE = 0;
    private static final String HASH_CODE = mangleOperatorName(OperatorType.HASH_CODE);

    private final Metadata metadata;

    public HashGenerationOptimizer(Metadata metadata)
    {
        this.metadata = requireNonNull(metadata, "metadata is null");
    }

    @Override
    public PlanNode optimize(PlanNode plan, Session session, TypeProvider types, SymbolAllocator symbolAllocator, PlanNodeIdAllocator idAllocator, WarningCollector warningCollector)
    {
        requireNonNull(plan, "plan is null");
        requireNonNull(session, "session is null");
        requireNonNull(types, "types is null");
        requireNonNull(symbolAllocator, "symbolAllocator is null");
        requireNonNull(idAllocator, "idAllocator is null");
        if (SystemSessionProperties.isOptimizeHashGenerationEnabled(session)) {
            PlanWithProperti
...[33547 characters omitted]...
 projectNode = new ProjectNode(idAllocator.getNextId(), planWithProperties.getNode(), assignments.build());
            return new PlanWithProperties(projectNode, outputHashSymbols);
        }

        private PlanWithProperties plan(PlanNode node, HashComputationSet parentPreference)
        {
            PlanWithProperties result = node.accept(this, parentPreference);
            checkState(
                    result.getNode().getOutputSymbols().containsAll(result.getHashSymbols().values()),
                    "Node %s declares hash symbols not in the output",
                    result.getNode().getClass().getSimpleName());
            return result;
        }
    }

    private static class HashComputationSet
    {
        private final Map<HashComputation, HashComputation> hashes;

        public HashComputationSet()
        {
            hashes = ImmutableMap.of();
        }

        public HashComputationSet(Optional<HashComputation> hash)
        {
            requireNonNull(hash, "hash is null");
            if (hash.isPresent()) {
                this.hashes = ImmutableMap.of(hash.get(), hash.get());
            }
            else {
                this.hashes = ImmutableMap.of();
            }
        }

        private HashComputationSet(Map<HashComputation, HashComputation> hashes)
        {
            requireNonNull(hashes, "hashes is null");
            this.hashes = ImmutableMap.copyOf(hashes);
        }

        public Set<HashComputation> getHashes()
        {
            return hashes.keySet();
        }

        public HashComputationSet pruneSymbols(List<Symbol> symbols)
        {
            Set<Symbol> uniqueSymbols = ImmutableSet.copyOf(symbols);
            return new HashComputationSet(hashes.entrySet().stream()
                    .filter(hash -> hash.getKey().canComputeWith(uniqueSymbols))
                    .collect(toImmutableMap(Entry::getKey, Entry::getValue)));
        }

        public HashComputationSet translate(Function<Symbol, Optional<Symbol>> translator)
        {
            ImmutableMap.Builder<HashComputation, HashComputation> builder = ImmutableMap.builder();
            for (HashComputation hashComputation : hashes.keySet()) {
                hashComputation.translate(translator)
                        .ifPresent(hash -> builder.put(hash, hashComputation));
            }
            return new HashComputationSet(builder.build());
        }

        public HashComputation lookup(HashComputation hashComputation)
        {
            return hashes.get(hashComputation);
        }

        public HashComputationSet withHashComputation(PlanNode node, Optional<HashComputation> hashComputation)
        {
            return pruneSymbols(node.getOutputSymbols()).withHashComputation(hashComputation);
        }

        public HashComputationSet withHashComputation(Optional<HashComputation> hashComputation)
        {
            if (!hashComputation.isPresent() || hashes.containsKey(hashComputation.get())) {
                return this;
            }
            return new HashComputationSet(ImmutableMap.<HashComputation, HashComputation>builder()
                    .putAll(hashes)
                    .put(hashComputation.get(), hashComputation.get())
                    .build());
        }
    }

    private static Optional<HashComputation> computeHash(Iterable<Symbol> fields)
    {
        requireNonNull(fields, "fields is null");
        List<Symbol> symbols = ImmutableList.copyOf(fields);
        if (symbols.isEmpty()) {
            return Optional.empty();
        }
        return Optional.of(new HashComputation(fields));
    }

    public static Optional<Expression> getHashExpression(Metadata metadata, SymbolAllocator symbolAllocator, List<Symbol> symbols)
    {
        if (symbols.isEmpty()) {
            return Optional.empty();
        }

        Expression result = new GenericLiteral(StandardTypes.BIGINT, String.valueOf(INITIAL_HASH_VALUE));
        for (Symbol symbol : symbols) {
            Expression hashField = new FunctionCallBuilder(metadata)
                    .setName(QualifiedName.of(HASH_CODE))
                    .addArgument(symbolAllocator.getTypes().get(symbol), new SymbolReference(symbol.getName()))
                    .build();

            hashField = new CoalesceExpression(hashField, new LongLiteral(String.valueOf(NULL_HASH_CODE)));

            result = new FunctionCallBuilder(metadata)
                    .setName(QualifiedName.of("combine_hash"))
                    .addArgument(BIGINT, result)
                    .addArgument(BIGINT, hashField)
                    .build();
        }
        return Optional.of(result);
    }

    private static class HashComputation
    {
        private final List<Symbol> fields;

        private HashComputation(Iterable<Symbol> fields)
        {
            requireNonNull(fields, "fields is null");
            this.fields = ImmutableList.copyOf(fields);
            checkArgument(!this.fields.isEmpty(), "fields can not be empty");
        }

        public List<Symbol> getFields()
        {
            return fields;
        }

        public Optional<HashComputation> translate(Function<Symbol, Optional<Symbol>> translator)
        {
            ImmutableList.Builder<Symbol> newSymbols = ImmutableList.builder();
            for (Symbol field : fields) {
                Optional<Symbol> newSymbol = translator.apply(field);
                if (!newSymbol.isPresent()) {
                    return Optional.empty();
                }
                newSymbols.add(newSymbol.get());
            }
            return computeHash(newSymbols.build());
        }

        public boolean canComputeWith(Set<Symbol> availableFields)
        {
            return availableFields.containsAll(fields);
        }

        private Expression getHashExpression(Metadata metadata, TypeProvider types)
        {
            Expression hashExpression = new GenericLiteral(StandardTypes.BIGINT, Integer.toString(INITIAL_HASH_VALUE));
            for (Symbol field : fields) {
                hashExpression = getHashFunctionCall(hashExpression, field, metadata, types);
            }
            return hashExpression;
        }

        private Expression getHashFunctionCall(Expression previousHashValue, Symbol symbol, Metadata metadata, TypeProvider types)
        {
            FunctionCall functionCall = new FunctionCallBuilder(metadata)
                    .setName(QualifiedName.of(HASH_CODE))
                    .addArgument(types.get(symbol), symbol.toSymbolReference())
                    .build();

            return new FunctionCallBuilder(metadata)
                    .setName(QualifiedName.of("combine_hash"))
                    .addArgument(BIGINT, previousHashValue)
                    .addArgument(BIGINT, orNullHashCode(functionCall))
                    .build();
        }

        private static Expression orNullHashCode(Expression expression)
        {
            return new CoalesceExpression(expression, new LongLiteral(String.valueOf(NULL_HASH_CODE)));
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
            HashComputation that = (HashComputation) o;
            return Objects.equals(fields, that.fields);
        }

        @Override
        public int hashCode()
        {
            return Objects.hash(fields);
        }

        @Override
        public String toString()
        {
            return toStringHelper(this)
                    .add("fields", fields)
                    .toString();
        }
    }

    private static class PlanWithProperties
    {
        private final PlanNode node;
        private final BiMap<HashComputation, Symbol> hashSymbols;

        public PlanWithProperties(PlanNode node, Map<HashComputation, Symbol> hashSymbols)
        {
            this.node = requireNonNull(node, "node is null");
            this.hashSymbols = ImmutableBiMap.copyOf(requireNonNull(hashSymbols, "hashSymbols is null"));
        }

        public PlanNode getNode()
        {
            return node;
        }

        public BiMap<HashComputation, Symbol> getHashSymbols()
        {
            return hashSymbols;
        }

        public Symbol getRequiredHashSymbol(HashComputation hash)
        {
            Symbol hashSymbol = hashSymbols.get(hash);
            requireNonNull(hashSymbol, () -> "No hash symbol generated for " + hash);
            return hashSymbol;
        }
    }

    private static Map<Symbol, Symbol> computeIdentityTranslations(Map<Symbol, Expression> assignments)
    {
        Map<Symbol, Symbol> outputToInput = new HashMap<>();
        for (Map.Entry<Symbol, Expression> assignment : assignments.entrySet()) {
            if (assignment.getValue() instanceof SymbolReference) {
                outputToInput.put(assignment.getKey(), Symbol.from(assignment.getValue()));
            }
        }
        return outputToInput;
    }
}
./presto-main/src/main/java/io/prestosql/SystemSessionProperties.java
./presto-main/src/main/java/io/prestosql/operator/InterpretedHashGenerator.java
./presto-main/src/main/java/io/prestosql/operator/HashAggregationOperator.java
./presto-main/src/main/java/io/prestosql/sql/planner/optimizations/HashGenerationOptimizer.java
./presto-main/src/main/java/io/prestosql/sql/planner/PlanOptimizers.java
./presto-main/src/test/java/io/prestosql/sql/query/TestPrecomputedHashes.java
./presto-main/src/test/java/io/prestosql/sql/planner/TestLogicalPlanner.java
./presto-tests/src/main/java/io/prestosql/tests/AbstractTestQueries.java
./presto-benchmark/src/main/java/io/prestosql/benchmark/BenchmarkQueryRunner.java
./presto-benchmark/src/main/java/io/prestosql/benchmark/BenchmarkSuite.java
./presto-benchmark/src/main/java/io/prestosql/benchmark/AbstractOperatorBenchmark.java

~~~

**Result 2**

~~~
exit code 0, 0.4s
commit 67bb04200505bbe69a28e0aefd4b17d977c81240
Author: [author removed]
Date:   Tue Jul 2 17:16:58 2019 +0530

    Remove redundant hash computation

    Currently hash value is recomputed for aggregation node for queries
    with Union and also if a mark distinct operation is performed on
    a bigint column when optimize_hash_generation session is enabled.

 .../optimizations/HashGenerationOptimizer.java     | 49 ++++++++++++----------
 .../prestosql/sql/planner/TestLogicalPlanner.java  | 40 ++++++++++++++++++
 2 files changed, 66 insertions(+), 23 deletions(-)

commit b5d5540d6d283d64138598f164984bf1604bbae5
Author: [author removed]
Date:   Fri Jul 12 13:01:24 2019 +0530

    Add a PlanMatcher for matching identity projections

 .../assertions/IdentityProjectionMatcher.java      | 46 ++++++++++++++++++++++
 .../sql/planner/assertions/PlanMatchPattern.java   |  5 +++
 2 files changed, 51 insertions(+)

commit ab127b817f76a193e17fe822d62ef389dc8683d9
Author: [author removed]
Date:   Tue Aug 13 22:18:05 2019 +0900

    Fix wrong value in gsheets.properties

 presto-main/etc/catalog/gsheets.properties | 2 +-
 1 file changed, 1 insertion(+), 1 deletion(-)
4931d174fd Make planner test more robust
 .../test/java/io/prestosql/sql/planner/TestLogicalPlanner.java    | 8 ++++----
 1 file changed, 4 insertions(+), 4 deletions(-)
7cc8b1e28b Decorrelate subqueries with Limit or TopN
 .../prestosql/sql/planner/TestLogicalPlanner.java  | 67 ++++++++++++++++++++++
 1 file changed, 67 insertions(+)
5ab3e1397c Rename LateralJoin to CorrelatedJoin
 .../src/test/java/io/prestosql/sql/planner/TestLogicalPlanner.java    | 4 ++--
 1 file changed, 2 insertions(+), 2 deletions(-)
67bb042005 Remove redundant hash computation
 .../prestosql/sql/planner/TestLogicalPlanner.java  | 40 ++++++++++++++++++++++
 1 file changed, 40 insertions(+)
6b234df675 Implement FETCH FIRST WITH TIES
 .../prestosql/sql/planner/TestLogicalPlanner.java  | 69 ++++++++++++++++++++++
 1 file changed, 69 insertions(+)
5e218edd93 Implement FETCH FIRST WITH TIES in Analyzer and Planner
 .../src/test/java/io/prestosql/sql/planner/TestLogicalPlanner.java       | 1 -
 1 file changed, 1 deletion(-)
b6a7bc68be Inline unnecessary variable
 .../prestosql/sql/planner/TestLogicalPlanner.java  | 30 ++++++++--------------
 1 file changed, 11 insertions(+), 19 deletions(-)
b71ed68ddb Add missing @Test annotations
 .../test/java/io/prestosql/sql/planner/TestLogicalPlanner.java    | 8 ++++++--
 1 file changed, 6 insertions(+), 2 deletions(-)
presto-main/src/test/java/io/prestosql/sql/planner:
BenchmarkPlanner.java
TestCanonicalize.java
TestCompilerConfig.java
TestDesugarTryExpressionRewriter.java
TestDeterminismEvaluator.java
TestDomainTranslator.java
TestDynamicFilter.java
TestEffectivePredicateExtractor.java
TestEqualityInference.java
TestGroupingOperationRewriter.java
TestHaving.java
TestLocalExecutionPlanner.java
TestLogicalPlanner.java
TestOrderBy.java
TestPlanMatchingFramework.java
TestPredicatePushdown.java
TestQuantifiedComparison.java
TestRemoveDuplicatePredicates.java
TestSchedulingOrderVisitor.java
TestSimplifyIn.java
TestSortExpressionExtractor.java
TestSymbolAllocator.java
TestTypeValidator.java
TestUnwrapCastInComparison.java
TestingConnectorIndexHandle.java
TestingConnectorTransactionHandle.java
TestingWriterTarget.java
assertions
iterative
optimizations
plan
planprinter
sanity

presto-main/src/test/java/io/prestosql/sql/planner/optimizations:
TestAddExchangesPlans.java
TestCardinalityExtractorPlanVisitor.java
TestEliminateCrossJoins.java
TestEliminateSorts.java
TestExpressionEquivalence.java
TestForceSingleNodeOutput.java
TestFullOuterJoinWithCoalesce.java
TestLocalProperties.java
TestMergeWindows.java
TestOptimizeMixedDistinctAggregations.java
TestReorderWindows.java
TestSetFlatteningOptimizer.java
TestUnion.java
TestUnionWithReplicatedJoin.java
TestWindow.java
TestWindowFilterPushDown.java

presto-main/src/test/java/io/prestosql/sql/query:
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
TestJoinUsing.java
TestNumericalStability.java
TestOrderedAggregation.java
TestPrecomputedHashes.java
TestSessionFunctions.java
TestSubqueries.java
TestUnnest.java
TestUnwrapCastInComparison.java

~~~

#### 3. bash

~~~
cd /testbed; sed -n 100,480p presto-main/src/main/java/io/prestosql/sql/planner/optimizations/HashGenerationOptimizer.java
~~~

**Result 3**

~~~
exit code 0, 0.3s

    public HashGenerationOptimizer(Metadata metadata)
    {
        this.metadata = requireNonNull(metadata, "metadata is null");
    }

    @Override
    public PlanNode optimize(PlanNode plan, Session session, TypeProvider types, SymbolAllocator symbolAllocator, PlanNodeIdAllocator idAllocator, WarningCollector warningCollector)
    {
        requireNonNull(plan, "plan is null");
        requireNonNull(session, "session is null");
        requireNonNull(types, "types is null");
        requireNonNull(symbolAllocator, "symbolAllocator is null");
        requireNonNull(idAllocator, "idAllocator is null");
        if (SystemSessionProperties.isOptimizeHashGenerationEnabled(session)) {
            PlanWithProperties result = plan.accept(new Rewriter(metadata, idAllocator, symbolAllocator, types), new HashComputationSet());
            return result.getNode();
        }
        return plan;
    }

    private static class Rewriter
            extends PlanVisitor<PlanWithProperties, HashComputationSet>
    {
        private final Metadata metadata;
        private final PlanNodeIdAllocator idAllocator;
        private final SymbolAllocator symbolAllocator;
        private final TypeProvider types;

        private Rewriter(Metadata metadata, PlanNodeIdAllocator idAllocator, SymbolAllocator symbolAllocator, TypeProvider types)
        {
            this.metadata = requireNonNull(metadata, "metadata is null");
            this.idAllocator = requireNonNull(idAllocator, "idAllocator is null");
            this.symbolAllocator = requireNonNull(symbolAllocator, "symbolAllocator is null");
            this.types = requireNonNull(types, "types is null");
        }

        @Override
        protected PlanWithProperties visitPlan(PlanNode node, HashComputationSet parentPreference)
        {
            return planSimpleNodeWithProperties(node, parentPreference);
        }

        @Override
        public PlanWithProperties visitEnforceSingleRow(EnforceSingleRowNode node, HashComputationSet parentPreference)
        {
            // this plan node can only have a single input symbol, so do not add extra hash symbols
            return planSimpleNodeWithProperties(node, new HashComputationSet(), true);
        }

        @Override
        public PlanWithProperties visitApply(ApplyNode node, HashComputationSet context)
        {
            // Apply node is not supported by execution, so do not rewrite it
            // that way query will fail in sanity checkers
            return new PlanWithProperties(node, ImmutableMap.of());
        }

        @Override
        public PlanWithProperties visitCorrelatedJoin(CorrelatedJoinNode node, HashComputationSet context)
        {
            // Correlated join node is not supported by execution, so do not rewrite it
            // that way query will fail in sanity checkers
            return new PlanWithProperties(node, ImmutableMap.of());
        }

        @Override
        public PlanWithProperties visitAggregation(AggregationNode node, HashComputationSet parentPreference)
        {
            Optional<HashComputation> groupByHash = Optional.empty();
            if (!node.isStreamable() && !canSkipHashGeneration(node.getGroupingKeys())) {
                groupByHash = computeHash(node.getGroupingKeys());
            }

            // aggregation does not pass through preferred hash symbols
            HashComputationSet requiredHashes = new HashComputationSet(groupByHash);
            PlanWithProperties child = planAndEnforce(node.getSource(), requiredHashes, false, requiredHashes);

            Optional<Symbol> hashSymbol = groupByHash.map(child::getRequiredHashSymbol);

            return new PlanWithProperties(
                    new AggregationNode(
                            node.getId(),
                            child.getNode(),
                            node.getAggregations(),
                            node.getGroupingSets(),
                            node.getPreGroupedSymbols(),
                            node.getStep(),
                            hashSymbol,
                            node.getGroupIdSymbol()),
                    hashSymbol.isPresent() ? ImmutableMap.of(groupByHash.get(), hashSymbol.get()) : ImmutableMap.of());
        }

        private boolean canSkipHashGeneration(List<Symbol> partitionSymbols)
        {
            // HACK: bigint grouped aggregation has special operators that do not use precomputed hash, so we can skip hash generation
            return partitionSymbols.isEmpty() || (partitionSymbols.size() == 1 && types.get(Iterables.getOnlyElement(partitionSymbols)).equals(BIGINT));
        }

        @Override
        public PlanWithProperties visitGroupId(GroupIdNode node, HashComputationSet parentPreference)
        {
            // remove any hash symbols not exported by the source of this node
            return planSimpleNodeWithProperties(node, parentPreference.pruneSymbols(node.getSource().getOutputSymbols()));
        }

        @Override
        public PlanWithProperties visitDistinctLimit(DistinctLimitNode node, HashComputationSet parentPreference)
        {
            // skip hash symbol generation for single bigint
            if (canSkipHashGeneration(node.getDistinctSymbols())) {
                return planSimpleNodeWithProperties(node, parentPreference);
            }

            Optional<HashComputation> hashComputation = computeHash(node.getDistinctSymbols());
            PlanWithProperties child = planAndEnforce(
                    node.getSource(),
                    new HashComputationSet(hashComputation),
                    false,
                    parentPreference.withHashComputation(node, hashComputation));
            Symbol hashSymbol = child.getRequiredHashSymbol(hashComputation.get());

            // TODO: we need to reason about how pre-computed hashes from child relate to distinct symbols. We should be able to include any precomputed hash
            // that's functiona
...[3951 characters omitted]...
 @Override
        public PlanWithProperties visitJoin(JoinNode node, HashComputationSet parentPreference)
        {
            List<JoinNode.EquiJoinClause> clauses = node.getCriteria();
            if (clauses.isEmpty()) {
                // join does not pass through preferred hash symbols since they take more memory and since
                // the join node filters, may take more compute
                PlanWithProperties left = planAndEnforce(node.getLeft(), new HashComputationSet(), true, new HashComputationSet());
                PlanWithProperties right = planAndEnforce(node.getRight(), new HashComputationSet(), true, new HashComputationSet());
                checkState(left.getHashSymbols().isEmpty() && right.getHashSymbols().isEmpty());
                return new PlanWithProperties(
                        replaceChildren(node, ImmutableList.of(left.getNode(), right.getNode())),
                        ImmutableMap.of());
            }

            // join does not pass through preferred hash symbols since they take more memory and since
            // the join node filters, may take more compute
            Optional<HashComputation> leftHashComputation = computeHash(Lists.transform(clauses, JoinNode.EquiJoinClause::getLeft));
            PlanWithProperties left = planAndEnforce(node.getLeft(), new HashComputationSet(leftHashComputation), true, new HashComputationSet(leftHashComputation));
            Symbol leftHashSymbol = left.getRequiredHashSymbol(leftHashComputation.get());

            Optional<HashComputation> rightHashComputation = computeHash(Lists.transform(clauses, JoinNode.EquiJoinClause::getRight));
            // drop undesired hash symbols from build to save memory
            PlanWithProperties right = planAndEnforce(node.getRight(), new HashComputationSet(rightHashComputation), true, new HashComputationSet(rightHashComputation));
            Symbol rightHashSymbol = right.getRequiredHashSymbol(rightHashComputation.get());

            // build map of all hash symbols
            // NOTE: Full outer join doesn't use hash symbols
            Map<HashComputation, Symbol> allHashSymbols = new HashMap<>();
            if (node.getType() == INNER || node.getType() == LEFT) {
                allHashSymbols.putAll(left.getHashSymbols());
            }
            if (node.getType() == INNER || node.getType() == RIGHT) {
                allHashSymbols.putAll(right.getHashSymbols());
            }

            return buildJoinNodeWithPreferredHashes(node, left, right, allHashSymbols, parentPreference, Optional.of(leftHashSymbol), Optional.of(rightHashSymbol));
        }

        private PlanWithProperties buildJoinNodeWithPreferredHashes(
                JoinNode node,
                PlanWithProperties left,
                PlanWithProperties right,
                Map<HashComputation, Symbol> allHashSymbols,
                HashComputationSet parentPreference,
                Optional<Symbol> leftHashSymbol,
                Optional<Symbol> rightHashSymbol)
        {
            // retain only hash symbols preferred by parent nodes
            Map<HashComputation, Symbol> hashSymbolsWithParentPreferences =
                    allHashSymbols.entrySet()
                            .stream()
                            .filter(entry -> parentPreference.getHashes().contains(entry.getKey()))
                            .collect(toImmutableMap(Entry::getKey, Entry::getValue));

            List<Symbol> outputSymbols = concat(left.getNode().getOutputSymbols().stream(), right.getNode().getOutputSymbols().stream())
                    .filter(symbol -> node.getOutputSymbols().contains(symbol) || hashSymbolsWithParentPreferences.values().contains(symbol))
                    .collect(toImmutableList());

            return new PlanWithProperties(
                    new JoinNode(
                            node.getId(),
                            node.getType(),
                            left.getNode(),
                            right.getNode(),
                            node.getCriteria(),
                            outputSymbols,
                            node.getFilter(),
                            leftHashSymbol,
                            rightHashSymbol,
                            node.getDistributionType(),
                            node.isSpillable(),
                            node.getDynamicFilters()),
                    hashSymbolsWithParentPreferences);
        }

        @Override
        public PlanWithProperties visitSemiJoin(SemiJoinNode node, HashComputationSet parentPreference)
        {
            Optional<HashComputation> sourceHashComputation = computeHash(ImmutableList.of(node.getSourceJoinSymbol()));
            PlanWithProperties source = planAndEnforce(
                    node.getSource(),
                    new HashComputationSet(sourceHashComputation),
                    true,
                    new HashComputationSet(sourceHashComputation));
            Symbol sourceHashSymbol = source.getRequiredHashSymbol(sourceHashComputation.get());

            Optional<HashComputation> filterHashComputation = computeHash(ImmutableList.of(node.getFilteringSourceJoinSymbol()));
            HashComputationSet requiredHashes = new HashComputationSet(filterHashComputation);
            PlanWithProperties filteringSource = planAndEnforce(node.getFilteringSource(), requiredHashes, true, requiredHashes);
            Symbol filteringSourceHashSymbol = filteringSource.getRequiredHashSymbol(filterHashComputation.get());

            return new PlanWithProperties(
                    new SemiJoinNode(
                            node.getId(),
                            source.getNode(),
                            filteringSource.getNode(),
                            node.getSourceJoinSymbol(),
                            node.getFilteringSourceJoinSymbol(),
                            node.getSemiJoinOutput(),
                            Optional.of(sourceHashSymbol),
                            Optional.of(filteringSourceHashSymbol),
                            node.getDistributionType()),
                    source.getHashSymbols());
        }

        @Override
        public PlanWithProperties visitSpatialJoin(SpatialJoinNode node, HashComputationSet parentPreference)
        {
            PlanWithProperties left = planAndEnforce(node.getLeft(), new HashComputationSet(), true, new HashComputationSet());
            PlanWithProperties right = planAndEnforce(node.getRight(), new HashComputationSet(), true, new HashComputationSet());
            verify(left.getHashSymbols().isEmpty(), "probe side of the spatial join should not include hash symbols");
            verify(right.getHashSymbols().isEmpty(), "build side of the spatial join should not include hash symbols");
            return new PlanWithProperties(
                    replaceChildren(node, ImmutableList.of(left.getNode(), right.getNode())),
                    ImmutableMap.of());
        }

        @Override
        public PlanWithProperties visitIndexJoin(IndexJoinNode node, HashComputationSet parentPreference)
        {
            List<IndexJoinNode.EquiJoinClause> clauses = node.getCriteria();

            // join does not pass through preferred hash symbols since they take more memory and since
            // the join node filters, may take more compute
            Optional<HashComputation> probeHashComputation = computeHash(Lists.transform(clauses, IndexJoinNode.EquiJoinClause::getProbe));
            PlanWithProperties probe = planAndEnforce(
                    node.getProbeSource(),
                    new HashComputationSet(probeHashComputation),
                    true,
                    new HashComputationSet(probeHashComputation));
            Symbol probeHashSymbol = probe.getRequiredHashSymbol(probeHashComputation.get());

            Optional<HashComputation> indexHashComputation = computeHash(Lists.transform(clauses, EquiJoinClause::getIndex));
            HashComputationSet requiredHashes = new HashComputationSet(indexHashComputation);
            PlanWithProperties index = planAndEnforce(node.getIndexSource(), requiredHashes, true, requiredHashes);
            Symbol indexHashSymbol = index.getRequiredHashSymbol(indexHashComputation.get());

            // build map of all hash symbols
            Map<HashComputation, Symbol> allHashSymbols = new HashMap<>();
            if (node.getType() == IndexJoinNode.Type.INNER) {
                allHashSymbols.putAll(probe.getHashSymbols());
            }
            allHashSymbols.putAll(index.getHashSymbols());

            return new PlanWithProperties(
                    new IndexJoinNode(
                            node.getId(),
                            node.getType(),
                            probe.getNode(),
                            index.getNode(),
                            node.getCriteria(),
                            Optional.of(probeHashSymbol),
                            Optional.of(indexHashSymbol)),
                    allHashSymbols);
        }

        @Override
        public PlanWithProperties visitWindow(WindowNode node, HashComputationSet parentPreference)
        {
            if (node.getPartitionBy().isEmpty()) {
                return planSimpleNodeWithProperties(node, parentPreference, true);
            }

            Optional<HashComputation> hashComputation = computeHash(node.getPartitionBy());
            PlanWithProperties child = planAndEnforce(
                    node.getSource(),
                    new HashComputationSet(hashComputation),
                    true,
                    parentPreference.withHashComputation(node, hashComputation));

            Symbol hashSymbol = child.getRequiredHashSymbol(hashComputation.get());

            return new PlanWithProperties(
                    new WindowNode(
                            node.getId(),
                            child.getNode(),

~~~

#### 4. bash

~~~
cd /testbed; sed -n 480,860p presto-main/src/main/java/io/prestosql/sql/planner/optimizations/HashGenerationOptimizer.java
~~~

**Result 4**

~~~
exit code 0, 0.3s
                            child.getNode(),
                            node.getSpecification(),
                            node.getWindowFunctions(),
                            Optional.of(hashSymbol),
                            node.getPrePartitionedInputs(),
                            node.getPreSortedOrderPrefix()),
                    child.getHashSymbols());
        }

        @Override
        public PlanWithProperties visitExchange(ExchangeNode node, HashComputationSet parentPreference)
        {
            // remove any hash symbols not exported by this node
            HashComputationSet preference = parentPreference.pruneSymbols(node.getOutputSymbols());

            // Currently, precomputed hash values are only supported for system hash distributions without constants
            Optional<HashComputation> partitionSymbols = Optional.empty();
            PartitioningScheme partitioningScheme = node.getPartitioningScheme();
            if (partitioningScheme.getPartitioning().getHandle().equals(FIXED_HASH_DISTRIBUTION) &&
                    partitioningScheme.getPartitioning().getArguments().stream().allMatch(ArgumentBinding::isVariable)) {
                // add precomputed hash for exchange
                partitionSymbols = computeHash(partitioningScheme.getPartitioning().getArguments().stream()
                        .map(ArgumentBinding::getColumn)
                        .collect(toImmutableList()));
                preference = preference.withHashComputation(partitionSymbols);
            }

            // establish fixed ordering for hash symbols
            List<HashComputation> hashSymbolOrder = ImmutableList.copyOf(preference.getHashes());
            Map<HashComputation, Symbol> newHashSymbols = new HashMap<>();
            for (HashComputation preferredHashSymbol : hashSymbolOrder) {
                newHashSymbols.put(preferredHashSymbol, symbolAllocator.newHashSymbol());
            }

            // rewrite partition function to include new symbols (and precomputed hash
            partitioningScheme = new PartitioningScheme(
                    partitioningScheme.getPartitioning(),
                    ImmutableList.<Symbol>builder()
                            .addAll(partitioningScheme.getOutputLayout())
                            .addAll(hashSymbolOrder.stream()
                                    .map(newHashSymbols::get)
                                    .collect(toImmutableList()))
                            .build(),
                    partitionSymbols.map(newHashSymbols::get),
                    partitioningScheme.isReplicateNullsAndAny(),
                    partitioningScheme.getBucketToPartition());

            // add hash symbols to sources
            ImmutableList.Builder<List<Symbol>> newInputs = ImmutableList.builder();
            ImmutableList.Builder<PlanNode> newSources = ImmutableList.builder();
            for (int sourceId = 0; sourceId < node.getSources().size(); sourceId++) {
                PlanNode source = node.getSources().get(sourceId);
                List<Symbol> inputSymbols = node.getInputs().get(sourceId);

                Map<Symbol, Symbol> outputToInputMap = new HashMap<>();
                for (int symbolId = 0; symbolId < inputSymbols.size(); symbolId++) {
                    outputToInputMap.put(node.getOutputSymbols().get(symbolId), inputSymbols.get(symbolId));
                }
                Function<Symbol, Optional<Symbol>> outputToInputTranslator = symbol -> Optional.of(outputToInputMap.get(symbol));

                HashComputationSet sourceContext = preference.translate(outputToInputTranslator);
                PlanWithProperties child = planAndEnforce(source, sourceContext, true, sourceContext);
                newSources.add(child.getNode());

                // add hash symbols to inputs in the required order
                ImmutableList.Builder<Symbol> newInputSymbols = ImmutableList.builder();
                newInputSymbols.addAll(node.getInputs().get(sourceId));
                for (HashComputation preferredHashSymbol : hashSymbolOrder) {
                    HashComputation hashComputation = preferredHashSymbol.translate(outputToInputTranslator).get();
                    newInputSymbols.add(child.getRequiredHashSymbol(hashComputation));
                }

                newInputs.add(newInputSymbols.build());
            }

            return new PlanWithProperties(
                    new ExchangeNode(
                            node.getId(),
                            node.getType(),
                            node.getScope(),
                            partitioningScheme,
                            newSources.build(),
                            newInputs.build(),
                            node.getOrderingScheme()),
                    newHashSymbols);
        }

        @Override
        public PlanWithProperties visitUnion(UnionNode node, HashComputationSet parentPreference)
        {
            // remove any hash symbols not exported by this node
            HashComputationSet preference = parentPreference.pruneSymbols(node.getOutputSymbols());

            // create new hash symbols
            Map<HashComputation, Symbol> newHashSymbols = new HashMap<>();
            for (HashComputation preferredHashSymbol : preference.getHashes()) {
                newHashSymbols.put(preferredHashSymbol, symbolAllocator.newHashSymbol());
            }

            // add hash symbols to sources
            ImmutableListMultimap.Builder<Symbol, Symbol> newSymbolMapping = ImmutableListMultimap.builder();
            newSymbolMapping.putAll(node.getSymbolMapping());
            ImmutableList.Builder<PlanNode> newSources = ImmutableList.builder();
            for (int sourceId = 0; sourceId < node.getSources().size(); sourceId++) {
                // translate preference to input symbols
                Map<Symbol, Symbol> outputToInputMap = new HashMap<>();
                for (Symbol outpu
...[2747 characters omitted]...
ression);
                allHashSymbols.put(sourceContext.lookup(hashComputation), hashSymbol);
            }

            return new PlanWithProperties(new ProjectNode(node.getId(), child.getNode(), newAssignments.build()), allHashSymbols);
        }

        @Override
        public PlanWithProperties visitUnnest(UnnestNode node, HashComputationSet parentPreference)
        {
            PlanWithProperties child = plan(node.getSource(), parentPreference.pruneSymbols(node.getSource().getOutputSymbols()));

            // only pass through hash symbols requested by the parent
            Map<HashComputation, Symbol> hashSymbols = new HashMap<>(child.getHashSymbols());
            hashSymbols.keySet().retainAll(parentPreference.getHashes());

            return new PlanWithProperties(
                    new UnnestNode(
                            node.getId(),
                            child.getNode(),
                            ImmutableList.<Symbol>builder()
                                    .addAll(node.getReplicateSymbols())
                                    .addAll(hashSymbols.values())
                                    .build(),
                            node.getUnnestSymbols(),
                            node.getOrdinalitySymbol(),
                            node.isOuter()),
                    hashSymbols);
        }

        private PlanWithProperties planSimpleNodeWithProperties(PlanNode node, HashComputationSet preferredHashes)
        {
            return planSimpleNodeWithProperties(node, preferredHashes, true);
        }

        private PlanWithProperties planSimpleNodeWithProperties(
                PlanNode node,
                HashComputationSet preferredHashes,
                boolean alwaysPruneExtraHashSymbols)
        {
            if (node.getSources().isEmpty()) {
                return new PlanWithProperties(node, ImmutableMap.of());
            }

            // There is not requirement to produce hash symbols and only preference for symbols
            PlanWithProperties source = planAndEnforce(Iterables.getOnlyElement(node.getSources()), new HashComputationSet(), alwaysPruneExtraHashSymbols, preferredHashes);
            PlanNode result = replaceChildren(node, ImmutableList.of(source.getNode()));

            // return only hash symbols that are passed through the new node
            Map<HashComputation, Symbol> hashSymbols = new HashMap<>(source.getHashSymbols());
            hashSymbols.values().retainAll(result.getOutputSymbols());

            return new PlanWithProperties(result, hashSymbols);
        }

        private PlanWithProperties planAndEnforce(
                PlanNode node,
                HashComputationSet requiredHashes,
                boolean pruneExtraHashSymbols,
                HashComputationSet preferredHashes)
        {
            PlanWithProperties result = plan(node, preferredHashes);

            boolean preferenceSatisfied;
            if (pruneExtraHashSymbols) {
                // Make sure that
                // (1) result has all required hashes
                // (2) any extra hashes are preferred hashes (e.g. no pruning is needed)
                Set<HashComputation> resultHashes = result.getHashSymbols().keySet();
                Set<HashComputation> requiredAndPreferredHashes = ImmutableSet.<HashComputation>builder()
                        .addAll(requiredHashes.getHashes())
                        .addAll(preferredHashes.getHashes())
                        .build();
                preferenceSatisfied = resultHashes.containsAll(requiredHashes.getHashes()) &&
                        requiredAndPreferredHashes.containsAll(resultHashes);
            }
            else {
                preferenceSatisfied = result.getHashSymbols().keySet().containsAll(requiredHashes.getHashes());
            }

            if (preferenceSatisfied) {
                return result;
            }

            return enforce(result, requiredHashes);
        }

        private PlanWithProperties enforce(PlanWithProperties planWithProperties, HashComputationSet requiredHashes)
        {
            Assignments.Builder assignments = Assignments.builder();

            Map<HashComputation, Symbol> outputHashSymbols = new HashMap<>();

            // copy through all symbols from child, except for hash symbols not needed by the parent
            Map<Symbol, HashComputation> resultHashSymbols = planWithProperties.getHashSymbols().inverse();
            for (Symbol symbol : planWithProperties.getNode().getOutputSymbols()) {
                HashComputation partitionSymbols = resultHashSymbols.get(symbol);
                if (partitionSymbols == null || requiredHashes.getHashes().contains(partitionSymbols)) {
                    assignments.put(symbol, symbol.toSymbolReference());

                    if (partitionSymbols != null) {
                        outputHashSymbols.put(partitionSymbols, symbol);
                    }
                }
            }

            // add new projections for hash symbols needed by the parent
            for (HashComputation hashComputation : requiredHashes.getHashes()) {
                if (!planWithProperties.getHashSymbols().containsKey(hashComputation)) {
                    Expression hashExpression = hashComputation.getHashExpression(metadata, types);
                    Symbol hashSymbol = symbolAllocator.newHashSymbol();
                    assignments.put(hashSymbol, hashExpression);
                    outputHashSymbols.put(hashComputation, hashSymbol);
                }
            }

            ProjectNode projectNode = new ProjectNode(idAllocator.getNextId(), planWithProperties.getNode(), assignments.build());
            return new PlanWithProperties(projectNode, outputHashSymbols);
        }

        private PlanWithProperties plan(PlanNode node, HashComputationSet parentPreference)
        {
            PlanWithProperties result = node.accept(this, parentPreference);
            checkState(
                    result.getNode().getOutputSymbols().containsAll(result.getHashSymbols().values()),
                    "Node %s declares hash symbols not in the output",
                    result.getNode().getClass().getSimpleName());
            return result;
        }
    }

    private static class HashComputationSet
    {
        private final Map<HashComputation, HashComputation> hashes;

        public HashComputationSet()
        {
            hashes = ImmutableMap.of();
        }

        public HashComputationSet(Optional<HashComputation> hash)
        {
            requireNonNull(hash, "hash is null");
            if (hash.isPresent()) {
                this.hashes = ImmutableMap.of(hash.get(), hash.get());
            }
            else {
                this.hashes = ImmutableMap.of();
            }
        }

        private HashComputationSet(Map<HashComputation, HashComputation> hashes)
        {
            requireNonNull(hashes, "hashes is null");
            this.hashes = ImmutableMap.copyOf(hashes);
        }

        public Set<HashComputation> getHashes()
        {
            return hashes.keySet();
        }

        public HashComputationSet pruneSymbols(List<Symbol> symbols)
        {
            Set<Symbol> uniqueSymbols = ImmutableSet.copyOf(symbols);
            return new HashComputationSet(hashes.entrySet().stream()
                    .filter(hash -> hash.getKey().canComputeWith(uniqueSymbols))
                    .collect(toImmutableMap(Entry::getKey, Entry::getValue)));
        }

        public HashComputationSet translate(Function<Symbol, Optional<Symbol>> translator)
        {
            ImmutableMap.Builder<HashComputation, HashComputation> builder = ImmutableMap.builder();
            for (HashComputation hashComputation : hashes.keySet()) {
                hashComputation.translate(translator)
                        .ifPresent(hash -> builder.put(hash, hashComputation));
            }
            return new HashComputationSet(builder.build());
        }

        public HashComputation lookup(HashComputation hashComputation)
        {
            return hashes.get(hashComputation);
        }

        public HashComputationSet withHashComputation(PlanNode node, Optional<HashComputation> hashComputation)
        {
            return pruneSymbols(node.getOutputSymbols()).withHashComputation(hashComputation);
        }

        public HashComputationSet withHashComputation(Optional<HashComputation> hashComputation)
        {
            if (!hashComputation.isPresent() || hashes.containsKey(hashComputation.get())) {
                return this;
            }
            return new HashComputationSet(ImmutableMap.<HashComputation, HashComputation>builder()
                    .putAll(hashes)
                    .put(hashComputation.get(), hashComputation.get())
                    .build());
        }
    }

    private static Optional<HashComputation> computeHash(Iterable<Symbol> fields)
    {
        requireNonNull(fields, "fields is null");
        List<Symbol> symbols = ImmutableList.copyOf(fields);
        if (symbols.isEmpty()) {
            return Optional.empty();
        }
        return Optional.of(new HashComputation(fields));
    }

    public static Optional<Expression> getHashExpression(Metadata metadata, SymbolAllocator symbolAllocator, List<Symbol> symbols)
    {
        if (symbols.isEmpty()) {
            return Optional.empty();
        }

        Expression result = new GenericLiteral(StandardTypes.BIGINT, String.valueOf(INITIAL_HASH_VALUE));
        for (Symbol symbol : symbols) {
            Expression hashField = new FunctionCallBuilder(metadata)
                    .setName(QualifiedName.of(HASH_CODE))
                    .addArgument(symbolAllocator.getTypes().get(symbol), new SymbolReference(symbol.getName()))
                    .build();

            hashField = new CoalesceExpression(hashField, new LongLiteral(String.valueOf(NULL_HASH_CODE)));


~~~

#### 5. bash

~~~
cd /testbed; cat presto-main/src/test/java/io/prestosql/sql/query/TestPrecomputedHashes.java presto-main/src/test/java/io/prestosql/sql/query/TestDistinctAggregations.java | grep -v '^ \*'; git show 67bb042005; grep -n "OPTIMIZE_HASH\|optimize_hash" -B12 -A25 presto-tests/src/main/java/io/prestosql/tests/AbstractTestQueries.java | head -80
~~~

**Result 5**

~~~
exit code 0, 0.4s
/*
package io.prestosql.sql.query;

import io.prestosql.Session;
import org.testng.annotations.AfterClass;
import org.testng.annotations.BeforeClass;
import org.testng.annotations.Test;

import static io.prestosql.SystemSessionProperties.OPTIMIZE_HASH_GENERATION;
import static io.prestosql.testing.TestingSession.testSessionBuilder;

public class TestPrecomputedHashes
{
    private QueryAssertions assertions;

    @BeforeClass
    public void init()
    {
        Session session = testSessionBuilder()
                .setSystemProperty(OPTIMIZE_HASH_GENERATION, "true")
                .build();

        assertions = new QueryAssertions(session);
    }

    @AfterClass(alwaysRun = true)
    public void teardown()
    {
        assertions.close();
        assertions = null;
    }

    @Test
    public void testDistinctLimit()
    {
        // see https://github.com/prestodb/presto/issues/11593
        assertions.assertQuery(
                "SELECT a " +
                        "FROM (" +
                        "    SELECT a, b" +
                        "    FROM (VALUES (1, 2)) t(a, b)" +
                        "    WHERE a = 1" +
                        "    GROUP BY a, b" +
                        "    LIMIT 1" +
                        ")" +
                        "GROUP BY a",
                "VALUES (1)");
    }
}
/*
package io.prestosql.sql.query;

import org.testng.annotations.AfterClass;
import org.testng.annotations.BeforeClass;
import org.testng.annotations.Test;

public class TestDistinctAggregations
{
    protected QueryAssertions assertions;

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
    public void testGroupAllSingleDistinct()
    {
        assertions.assertQuery(
                "SELECT count(DISTINCT x) FROM " +
                        "(VALUES 1, 1, 2, 3) t(x)",
                "VALUES BIGINT '3'");

        assertions.assertQuery(
                "SELECT count(DISTINCT x), sum(DISTINCT x) FROM " +
                        "(VALUES 1, 1, 2, 3) t(x)",
                "VALUES (BIGINT '3', BIGINT '6')");
    }

    @Test
    public void testGroupBySingleDistinct()
    {
        assertions.assertQuery(
                "SELECT k, count(DISTINCT x) FROM " +
                        "(VALUES " +
                        "   (1, 1), " +
                        "   (1, 1), " +
                        "   (1, 2)," +
                        "   (1, 3)," +
                        "   (2, 1), " +
                        "   (2, 10), " +
                        "   (2, 10)," +
                        "   (2, 20)," +
                        "   (2, 30)" +
                        ") t(k, x) " +
                        "GROUP BY k",
                "VALUES " +
                        "(1, BIGINT '3'), " +
                        "(2, BIGINT '4')");

        assertions.assertQuery(
                "SELECT k, count(DISTINCT x), sum(DISTINCT x) FROM " +
                        "(VALUES " +
                        "   (1, 1), " +
                        "   (1, 1), " +
                        "   (1, 2)," +
                        "   (1, 3)," +
                        "   (2, 1), " +
                        "   (2, 10), " +
                        "   (2, 10)," +
                        "   (2, 20)," +
                        "   (2, 30)" +
                        ") t(k, x) " +
                        "GROUP BY k",
                "VALUES " +
                        "(1, BIGINT '3', BIGINT '6'), " +
                        "(2, BIGINT '4', BIGINT '61')");
    }

    @Test
    public void testGroupingSetsSingleDistinct()
    {
        assertions.assertQuery(
                "SELECT k, count(DISTINCT x) FROM " +
                        "(VALUES " +
                        "   (1, 1), " +
                        "   (1, 1), " +
                        "   (1, 2)," +
                        "   (1, 3)," +
                        "   (2, 1), " +
                        "   (2, 10), " +
                        "   (2, 10)," +
                        "   (2, 20)," +
                        "   (2, 30)" +
                        ") t(k, x) " +
                        "GROUP BY GROUPING SETS ((), (k))",
                "VALUES " +
                        "(1, BIGINT '3'), " +
                        "(2, BIGINT '4'), " +
                        "(CAST(NULL AS INTEGER), BIGINT '6')");

        assertions.assertQuery(
                "SELECT k, count(DISTINCT x), sum(DISTINCT x) FROM " +
                        "(VALUES " +
                        "   (1, 1), " +
                        "   (1, 1), " +
                        "   (1, 2)," +
                        "   (1, 3)," +
                        "   (2, 1), " +
                        "   (2, 10), " +
                        "   (2, 10)," +
                        "   (2, 20)," +
                        "   (2, 30)" +
                        ") t(k, x) " +
                        "GROUP BY GROUPING SETS ((), (k))",
                "VALUES " +
                        "(1, BIGINT '3', BIGINT '6'), " +
                        "(2, BIGINT '4', BIGINT '61'), " +
                        "(CAST(NULL AS INTEGER), BIGINT '6', BIGINT '66')");
    }

    @Test
    public void testGroupAllMixedDistinct()
    {
        assertions.assertQuery(
                "SELECT count(DISTINCT x), count(*) FROM " +
                        "(VALUES 1, 1, 2, 3) t(x)",
                "VALUES (BIGINT '3', BIGINT '4')");

        assertions.assertQuery(
                "SELECT count(DISTINCT x), count(DISTINCT y) FROM " +
                        "(VALUES " +
                        "   (1, 10), " +
                        "   (1, 20)," +
                        "   (1, 30)," +
                        "   (2, 30)) t(x, y)",
                "VALUES (BIGINT '2', BIGINT '3')");


...[8811 characters omitted]...
= ImmutableMap.of(hash.get(), hash.get());
             }
             else {
-                this.hashes = ImmutableSet.of();
+                this.hashes = ImmutableMap.of();
             }
         }

-        private HashComputationSet(Iterable<HashComputation> hashes)
+        private HashComputationSet(Map<HashComputation, HashComputation> hashes)
         {
             requireNonNull(hashes, "hashes is null");
-            this.hashes = ImmutableSet.copyOf(hashes);
+            this.hashes = ImmutableMap.copyOf(hashes);
         }

         public Set<HashComputation> getHashes()
         {
-            return hashes;
+            return hashes.keySet();
         }

         public HashComputationSet pruneSymbols(List<Symbol> symbols)
         {
             Set<Symbol> uniqueSymbols = ImmutableSet.copyOf(symbols);
-            return new HashComputationSet(hashes.stream()
-                    .filter(hash -> hash.canComputeWith(uniqueSymbols))
-                    .collect(toImmutableSet()));
+            return new HashComputationSet(hashes.entrySet().stream()
+                    .filter(hash -> hash.getKey().canComputeWith(uniqueSymbols))
+                    .collect(toImmutableMap(Entry::getKey, Entry::getValue)));
         }

         public HashComputationSet translate(Function<Symbol, Optional<Symbol>> translator)
         {
-            Set<HashComputation> newHashes = hashes.stream()
-                    .map(hash -> hash.translate(translator))
-                    .filter(Optional::isPresent)
-                    .map(Optional::get)
-                    .collect(toImmutableSet());
+            ImmutableMap.Builder<HashComputation, HashComputation> builder = ImmutableMap.builder();
+            for (HashComputation hashComputation : hashes.keySet()) {
+                hashComputation.translate(translator)
+                        .ifPresent(hash -> builder.put(hash, hashComputation));
+            }
+            return new HashComputationSet(builder.build());
+        }

-            return new HashComputationSet(newHashes);
+        public HashComputation lookup(HashComputation hashComputation)
+        {
+            return hashes.get(hashComputation);
         }

         public HashComputationSet withHashComputation(PlanNode node, Optional<HashComputation> hashComputation)
@@ -826,12 +829,12 @@ public class HashGenerationOptimizer

         public HashComputationSet withHashComputation(Optional<HashComputation> hashComputation)
         {
-            if (!hashComputation.isPresent()) {
+            if (!hashComputation.isPresent() || hashes.containsKey(hashComputation.get())) {
                 return this;
             }
-            return new HashComputationSet(ImmutableSet.<HashComputation>builder()
-                    .addAll(hashes)
-                    .add(hashComputation.get())
+            return new HashComputationSet(ImmutableMap.<HashComputation, HashComputation>builder()
+                    .putAll(hashes)
+                    .put(hashComputation.get(), hashComputation.get())
                     .build());
         }
     }
diff --git a/presto-main/src/test/java/io/prestosql/sql/planner/TestLogicalPlanner.java b/presto-main/src/test/java/io/prestosql/sql/planner/TestLogicalPlanner.java
index 4102f322b1..afc1a135ca 100644
--- a/presto-main/src/test/java/io/prestosql/sql/planner/TestLogicalPlanner.java
+++ b/presto-main/src/test/java/io/prestosql/sql/planner/TestLogicalPlanner.java
@@ -35,6 +35,7 @@ import io.prestosql.sql.planner.plan.IndexJoinNode;
 import io.prestosql.sql.planner.plan.JoinNode;
 import io.prestosql.sql.planner.plan.LateralJoinNode;
 import io.prestosql.sql.planner.plan.LimitNode;
+import io.prestosql.sql.planner.plan.MarkDistinctNode;
 import io.prestosql.sql.planner.plan.PlanNode;
 import io.prestosql.sql.planner.plan.ProjectNode;
 import io.prestosql.sql.planner.plan.SemiJoinNode;
@@ -58,6 +59,7 @@ import static io.prestosql.SystemSessionProperties.DISTRIBUTED_SORT;
 import static io.prestosql.SystemSessionProperties.FORCE_SINGLE_NODE_OUTPUT;
 import static io.prestosql.SystemSessionProperties.JOIN_DISTRIBUTION_TYPE;
 import static io.prestosql.SystemSessionProperties.OPTIMIZE_HASH_GENERATION;
+import static io.prestosql.SystemSessionProperties.TASK_CONCURRENCY;
 import static io.prestosql.spi.StandardErrorCode.SUBQUERY_MULTIPLE_ROWS;
 import static io.prestosql.spi.predicate.Domain.singleValue;
 import static io.prestosql.spi.type.VarcharType.createVarcharType;
@@ -75,6 +77,7 @@ import static io.prestosql.sql.planner.assertions.PlanMatchPattern.exchange;
 import static io.prestosql.sql.planner.assertions.PlanMatchPattern.expression;
 import static io.prestosql.sql.planner.assertions.PlanMatchPattern.filter;
 import static io.prestosql.sql.planner.assertions.PlanMatchPattern.functionCall;
+import static io.prestosql.sql.planner.assertions.PlanMatchPattern.identityProject;
 import static io.prestosql.sql.planner.assertions.PlanMatchPattern.join;
 import static io.prestosql.sql.planner.assertions.PlanMatchPattern.limit;
 import static io.prestosql.sql.planner.assertions.PlanMatchPattern.markDistinct;
@@ -1105,4 +1108,41 @@ public class TestLogicalPlanner
                                         node(ProjectNode.class,
                                                 values(ImmutableList.of("x")))))));
     }
+
+    @Test
+    public void testRedundantHashRemovalForUnionAll()
+    {
+        assertPlan(
+                "SELECT count(*) FROM ((SELECT nationkey FROM customer) UNION ALL (SELECT nationkey FROM customer)) GROUP BY nationkey",
+                output(
+                        project(
+                                node(AggregationNode.class,
+                                        exchange(LOCAL, REPARTITION,
+                                                project(ImmutableMap.of("hash", expression("combine_hash(bigint '0', coalesce(\"$operator$hash_code\"(nationkey), 0))")),
+                                                        node(AggregationNode.class,
+                                                                tableScan("customer", ImmutableMap.of("nationkey", "nationkey")))),
+                                                project(ImmutableMap.of("hash_1", expression("combine_hash(bigint '0', coalesce(\"$operator$hash_code\"(nationkey_6), 0))")),
+                                                        node(AggregationNode.class,
+                                                                tableScan("customer", ImmutableMap.of("nationkey_6", "nationkey")))))))));
+    }
+
+    @Test
+    public void testRedundantHashRemovalForMarkDistinct()
+    {
+        assertDistributedPlan(
+                "select count(*), count(distinct orderkey), count(distinct partkey), count(distinct suppkey) from lineitem",
+                Session.builder(this.getQueryRunner().getDefaultSession())
+                        .setSystemProperty(TASK_CONCURRENCY, "16")
+                        .build(),
+                output(
+                        anyTree(
+                                identityProject(
+                                        node(MarkDistinctNode.class,
+                                                anyTree(
+                                                        project(ImmutableMap.of(
+                                                                "hash_1", expression("combine_hash(bigint '0', coalesce(\"$operator$hash_code\"(suppkey), 0))"),
+                                                                "hash_2", expression("combine_hash(bigint '0', coalesce(\"$operator$hash_code\"(partkey), 0))")),
+                                                                node(MarkDistinctNode.class,
+                                                                        tableScan("lineitem", ImmutableMap.of("suppkey", "suppkey", "partkey", "partkey"))))))))));
+    }
 }
4980-                .row("my_alias", session.getCatalog().get(), session.getSchema().get(), "nation", "bigint", 8, true)
4981-                .build();
4982-        assertEqualsIgnoreOrder(actual, expected);
4983-    }
4984-
4985-    @Test
4986-    public void testDescribeOutputNonSelect()
4987-    {
4988-        assertDescribeOutputRowCount("CREATE TABLE foo AS SELECT * FROM nation");
4989-        assertDescribeOutputRowCount("DELETE FROM orders");
4990-
4991-        assertDescribeOutputEmpty("CALL foo()");
4992:        assertDescribeOutputEmpty("SET SESSION optimize_hash_generation=false");
4993:        assertDescribeOutputEmpty("RESET SESSION optimize_hash_generation");
4994-        assertDescribeOutputEmpty("START TRANSACTION");
4995-        assertDescribeOutputEmpty("COMMIT");
4996-        assertDescribeOutputEmpty("ROLLBACK");
4997-        assertDescribeOutputEmpty("GRANT INSERT ON foo TO bar");
4998-        assertDescribeOutputEmpty("REVOKE INSERT ON foo FROM bar");
4999-        assertDescribeOutputEmpty("CREATE SCHEMA foo");
5000-        assertDescribeOutputEmpty("ALTER SCHEMA foo RENAME TO bar");
5001-        assertDescribeOutputEmpty("DROP SCHEMA foo");
5002-        assertDescribeOutputEmpty("CREATE TABLE foo (x bigint)");
5003-        assertDescribeOutputEmpty("ALTER TABLE foo ADD COLUMN y bigint");
5004-        assertDescribeOutputEmpty("ALTER TABLE foo RENAME TO bar");
5005-        assertDescribeOutputEmpty("DROP TABLE foo");
5006-        assertDescribeOutputEmpty("CREATE VIEW foo AS SELECT * FROM nation");
5007-        assertDescribeOutputEmpty("DROP VIEW foo");
5008-        assertDescribeOutputEmpty("PREPARE test FROM SELECT * FROM orders");
5009-        assertDescribeOutputEmpty("EXECUTE test");
5010-        assertDescribeOutputEmpty("DEALLOCATE PREPARE test");
5011-    }
5012-
5013-    private void assertDescribeOutputRowCount(@Language("SQL") String sql)
5014-    {
5015-        Session session = Session.builder(getSession())
5016-                .addPreparedStatement("my_query", sql)
5017-                .build();
5018-

~~~

#### 6. bash

~~~
cd /testbed; grep -n "public PlanWithProperties visitUnion" presto-main/src/main/java/io/prestosql/sql/planner/optimizations/HashGenerationOptimizer.java; sed -n 588,672p presto-main/src/main/java/io/prestosql/sql/planner/optimizations/HashGenerationOptimizer.java
~~~

**Result 6**

~~~
exit code 0, 0.3s
568:        public PlanWithProperties visitUnion(UnionNode node, HashComputationSet parentPreference)
                }
                Function<Symbol, Optional<Symbol>> outputToInputTranslator = symbol -> Optional.of(outputToInputMap.get(symbol));

                HashComputationSet sourcePreference = preference.translate(outputToInputTranslator);
                PlanWithProperties child = planAndEnforce(node.getSources().get(sourceId), sourcePreference, true, sourcePreference);
                newSources.add(child.getNode());

                // add hash symbols to inputs
                for (Entry<HashComputation, Symbol> entry : newHashSymbols.entrySet()) {
                    HashComputation hashComputation = entry.getKey().translate(outputToInputTranslator).get();
                    newSymbolMapping.put(entry.getValue(), child.getRequiredHashSymbol(hashComputation));
                }
            }

            return new PlanWithProperties(
                    new UnionNode(
                            node.getId(),
                            newSources.build(),
                            newSymbolMapping.build(),
                            ImmutableList.copyOf(newSymbolMapping.build().keySet())),
                    newHashSymbols);
        }

        @Override
        public PlanWithProperties visitProject(ProjectNode node, HashComputationSet parentPreference)
        {
            Map<Symbol, Symbol> outputToInputMapping = computeIdentityTranslations(node.getAssignments().getMap());
            HashComputationSet sourceContext = parentPreference.translate(symbol -> Optional.ofNullable(outputToInputMapping.get(symbol)));
            PlanWithProperties child = plan(node.getSource(), sourceContext);

            // create a new project node with all assignments from the original node
            Assignments.Builder newAssignments = Assignments.builder();
            newAssignments.putAll(node.getAssignments());

            // and all hash symbols that could be translated to the source symbols
            Map<HashComputation, Symbol> allHashSymbols = new HashMap<>();
            for (HashComputation hashComputation : sourceContext.getHashes()) {
                Symbol hashSymbol = child.getHashSymbols().get(hashComputation);
                Expression hashExpression;
                if (hashSymbol == null) {
                    hashSymbol = symbolAllocator.newHashSymbol();
                    hashExpression = hashComputation.getHashExpression(metadata, types);
                }
                else {
                    hashExpression = hashSymbol.toSymbolReference();
                }
                newAssignments.put(hashSymbol, hashExpression);
                allHashSymbols.put(sourceContext.lookup(hashComputation), hashSymbol);
            }

            return new PlanWithProperties(new ProjectNode(node.getId(), child.getNode(), newAssignments.build()), allHashSymbols);
        }

        @Override
        public PlanWithProperties visitUnnest(UnnestNode node, HashComputationSet parentPreference)
        {
            PlanWithProperties child = plan(node.getSource(), parentPreference.pruneSymbols(node.getSource().getOutputSymbols()));

            // only pass through hash symbols requested by the parent
            Map<HashComputation, Symbol> hashSymbols = new HashMap<>(child.getHashSymbols());
            hashSymbols.keySet().retainAll(parentPreference.getHashes());

            return new PlanWithProperties(
                    new UnnestNode(
                            node.getId(),
                            child.getNode(),
                            ImmutableList.<Symbol>builder()
                                    .addAll(node.getReplicateSymbols())
                                    .addAll(hashSymbols.values())
                                    .build(),
                            node.getUnnestSymbols(),
                            node.getOrdinalitySymbol(),
                            node.isOuter()),
                    hashSymbols);
        }

        private PlanWithProperties planSimpleNodeWithProperties(PlanNode node, HashComputationSet preferredHashes)
        {
            return planSimpleNodeWithProperties(node, preferredHashes, true);
        }

        private PlanWithProperties planSimpleNodeWithProperties(
                PlanNode node,
                HashComputationSet preferredHashes,
                boolean alwaysPruneExtraHashSymbols)

~~~

#### 7. bash

~~~
cd /testbed; sed -n 208,296p presto-main/src/main/java/io/prestosql/sql/planner/optimizations/HashGenerationOptimizer.java; cat presto-main/src/main/java/io/prestosql/sql/planner/plan/Assignments.java | sed -n 40,330p
~~~

**Result 7**

~~~
exit code 0, 0.2s
        {
            // skip hash symbol generation for single bigint
            if (canSkipHashGeneration(node.getDistinctSymbols())) {
                return planSimpleNodeWithProperties(node, parentPreference);
            }

            Optional<HashComputation> hashComputation = computeHash(node.getDistinctSymbols());
            PlanWithProperties child = planAndEnforce(
                    node.getSource(),
                    new HashComputationSet(hashComputation),
                    false,
                    parentPreference.withHashComputation(node, hashComputation));
            Symbol hashSymbol = child.getRequiredHashSymbol(hashComputation.get());

            // TODO: we need to reason about how pre-computed hashes from child relate to distinct symbols. We should be able to include any precomputed hash
            // that's functionally dependent on the distinct field in the set of distinct fields of the new node to be able to propagate it downstream.
            // Currently, such precomputed hashes will be dropped by this operation.
            return new PlanWithProperties(
                    new DistinctLimitNode(node.getId(), child.getNode(), node.getLimit(), node.isPartial(), node.getDistinctSymbols(), Optional.of(hashSymbol)),
                    ImmutableMap.of(hashComputation.get(), hashSymbol));
        }

        @Override
        public PlanWithProperties visitMarkDistinct(MarkDistinctNode node, HashComputationSet parentPreference)
        {
            // skip hash symbol generation for single bigint
            if (canSkipHashGeneration(node.getDistinctSymbols())) {
                return planSimpleNodeWithProperties(node, parentPreference, false);
            }

            Optional<HashComputation> hashComputation = computeHash(node.getDistinctSymbols());
            PlanWithProperties child = planAndEnforce(
                    node.getSource(),
                    new HashComputationSet(hashComputation),
                    false,
                    parentPreference.withHashComputation(node, hashComputation));
            Symbol hashSymbol = child.getRequiredHashSymbol(hashComputation.get());

            return new PlanWithProperties(
                    new MarkDistinctNode(node.getId(), child.getNode(), node.getMarkerSymbol(), node.getDistinctSymbols(), Optional.of(hashSymbol)),
                    child.getHashSymbols());
        }

        @Override
        public PlanWithProperties visitRowNumber(RowNumberNode node, HashComputationSet parentPreference)
        {
            if (node.getPartitionBy().isEmpty()) {
                return planSimpleNodeWithProperties(node, parentPreference);
            }

            Optional<HashComputation> hashComputation = computeHash(node.getPartitionBy());
            PlanWithProperties child = planAndEnforce(
                    node.getSource(),
                    new HashComputationSet(hashComputation),
                    false,
                    parentPreference.withHashComputation(node, hashComputation));
            Symbol hashSymbol = child.getRequiredHashSymbol(hashComputation.get());

            return new PlanWithProperties(
                    new RowNumberNode(
                            node.getId(),
                            child.getNode(),
                            node.getPartitionBy(),
                            node.getRowNumberSymbol(),
                            node.getMaxRowCountPerPartition(),
                            Optional.of(hashSymbol)),
                    child.getHashSymbols());
        }

        @Override
        public PlanWithProperties visitTopNRowNumber(TopNRowNumberNode node, HashComputationSet parentPreference)
        {
            if (node.getPartitionBy().isEmpty()) {
                return planSimpleNodeWithProperties(node, parentPreference);
            }

            Optional<HashComputation> hashComputation = computeHash(node.getPartitionBy());
            PlanWithProperties child = planAndEnforce(
                    node.getSource(),
                    new HashComputationSet(hashComputation),
                    false,
                    parentPreference.withHashComputation(node, hashComputation));
            Symbol hashSymbol = child.getRequiredHashSymbol(hashComputation.get());

            return new PlanWithProperties(
                    new TopNRowNumberNode(
                            node.getId(),
                            child.getNode(),
                            node.getSpecification(),
import static java.util.Objects.requireNonNull;

public class Assignments
{
    public static Builder builder()
    {
        return new Builder();
    }

    public static Assignments identity(Symbol... symbols)
    {
        return identity(asList(symbols));
    }

    public static Assignments identity(Iterable<Symbol> symbols)
    {
        return builder().putIdentities(symbols).build();
    }

    public static Assignments copyOf(Map<Symbol, Expression> assignments)
    {
        return builder()
                .putAll(assignments)
                .build();
    }

    public static Assignments of()
    {
        return builder().build();
    }

    public static Assignments of(Symbol symbol, Expression expression)
    {
        return builder().put(symbol, expression).build();
    }

    public static Assignments of(Symbol symbol1, Expression expression1, Symbol symbol2, Expression expression2)
    {
        return builder().put(symbol1, expression1).put(symbol2, expression2).build();
    }

    private final Map<Symbol, Expression> assignments;

    @JsonCreator
    public Assignments(@JsonProperty("assignments") Map<Symbol, Expression> assignments)
    {
        this.assignments = ImmutableMap.copyOf(requireNonNull(assignments, "assignments is null"));
    }

    public List<Symbol> getOutputs()
    {
        return ImmutableList.copyOf(assignments.keySet());
    }

    @JsonProperty("assignments")
    public Map<Symbol, Expression> getMap()
    {
        return assignments;
    }

    public <C> Assignments rewrite(ExpressionRewriter<C> rewriter)
    {
        return rewrite(expression -> ExpressionTreeRewriter.rewriteWith(rewriter, expression));
    }

    public Assignments rewrite(Function<Expression, Expression> rewrite)
    {
        return assignments.entrySet().stream()
                .map(entry -> Maps.immutableEntry(entry.getKey(), rewrite.apply(entry.getValue())))
                .collect(toAssignments());
    }

    public Assignments filter(Collection<Symbol> symbols)
    {
        return filter(symbols::contains);
    }

    public Assignments filter(Predicate<Symbol> predicate)
    {
        return assignments.entrySet().stream()
                .filter(entry -> predicate.apply(entry.getKey()))
                .collect(toAssignments());
    }

    public boolean isIdentity(Symbol output)
    {
        Expression expression = assignments.get(output);

        return expression instanceof SymbolReference && ((SymbolReference) expression).getName().equals(output.getName());
    }

    public boolean isIdentity()
    {
        for (Map.Entry<Symbol, Expression> entry : assignments.entrySet()) {
            Expression expression = entry.getValue();
            Symbol symbol = entry.getKey();
            if (!(expression instanceof SymbolReference && ((SymbolReference) expression).getName().equals(symbol.getName()))) {
                return false;
            }
        }
        return true;
    }

    private Collector<Entry<Symbol, Expression>, Builder, Assignments> toAssignments()
    {
        return Collector.of(
                Assignments::builder,
                (builder, entry) -> builder.put(entry.getKey(), entry.getValue()),
                (left, right) -> {
                    left.putAll(right.build());
                    return left;
                },
                Assignments.Builder::build);
    }

    public Collection<Expression> getExpressions()
    {
        return assignments.values();
    }

    public Set<Symbol> getSymbols()
    {
        return assignments.keySet();
    }

    public Set<Entry<Symbol, Expression>> entrySet()
    {
        return assignments.entrySet();
    }

    public Expression get(Symbol symbol)
    {
        return assignments.get(symbol);
    }

    public int size()
    {
        return assignments.size();
    }

    public boolean isEmpty()
    {
        return size() == 0;
    }

    public void forEach(BiConsumer<Symbol, Expression> consumer)
    {
        assignments.forEach(consumer);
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

        Assignments that = (Assignments) o;

        return assignments.equals(that.assignments);
    }

    @Override
    public int hashCode()
    {
        return assignments.hashCode();
    }

    public static class Builder
    {
        private final Map<Symbol, Expression> assignments = new LinkedHashMap<>();

        public Builder putAll(Assignments assignments)
        {
            return putAll(assignments.getMap());
        }

        public Builder putAll(Map<Symbol, Expression> assignments)
        {
            for (Entry<Symbol, Expression> assignment : assignments.entrySet()) {
                put(assignment.getKey(), assignment.getValue());
            }
            return this;
        }

        public Builder put(Symbol symbol, Expression expression)
        {
            if (assignments.containsKey(symbol)) {
                Expression assignment = assignments.get(symbol);
                checkState(
                        assignment.equals(expression),
                        "Symbol %s already has assignment %s, while adding %s",
                        symbol,
                        assignment,
                        expression);
            }
            assignments.put(symbol, expression);
            return this;
        }

        public Builder put(Entry<Symbol, Expression> assignment)
        {
            put(assignment.getKey(), assignment.getValue());
            return this;
        }

        public Builder putIdentities(Iterable<Symbol> symbols)
        {
            for (Symbol symbol : symbols) {
                putIdentity(symbol);
            }
            return this;
        }

        public Builder putIdentity(Symbol symbol)
        {
            put(symbol, symbol.toSymbolReference());
            return this;
        }

        public Assignments build()
        {
            return new Assignments(assignments);
        }
    }
}

~~~

#### 8. bash

~~~
cd /testbed; sed -n 14,110p presto-main/src/test/java/io/prestosql/sql/query/QueryAssertions.java; ls presto-main/target | head; ls -d ~/.m2/repository/io/prestosql/* | head -80; sed -n 1,80p presto-tests/src/test/java/io/prestosql/tests/TestLocalQueries.java | tail -50; grep -n "testUnionAllAbove\|testRedundantHash\|void testUnion" -r presto-main/src/test presto-tests/src/main | head -40
~~~

**Result 8**

~~~
exit code 0, 0.3s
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

classes
generated-sources
generated-test-sources
maven-status
surefire-reports
test-classes
/root/.m2/repository/io/prestosql/presto-maven-plugin
import static io.prestosql.testing.TestingSession.TESTING_CATALOG;
import static io.prestosql.testing.TestingSession.testSessionBuilder;
import static io.prestosql.testing.assertions.Assert.assertEquals;

public class TestLocalQueries
        extends AbstractTestQueries
{
    public TestLocalQueries()
    {
        super(TestLocalQueries::createLocalQueryRunner);
    }

    public static LocalQueryRunner createLocalQueryRunner()
    {
        Session defaultSession = testSessionBuilder()
                .setCatalog("local")
                .setSchema(TINY_SCHEMA_NAME)
                .setSystemProperty(PUSH_PARTIAL_AGGREGATION_THROUGH_JOIN, "true")
                .setSystemProperty(ENABLE_DYNAMIC_FILTERING, "true")
                .build();

        LocalQueryRunner localQueryRunner = new LocalQueryRunner(defaultSession);

        // add the tpch catalog
        // local queries run directly against the generator
        localQueryRunner.createCatalog(
                defaultSession.getCatalog().get(),
                new TpchConnectorFactory(1),
                ImmutableMap.of());

        localQueryRunner.getMetadata().addFunctions(CUSTOM_FUNCTIONS);

        SessionPropertyManager sessionPropertyManager = localQueryRunner.getMetadata().getSessionPropertyManager();
        sessionPropertyManager.addSystemSessionProperties(TEST_SYSTEM_PROPERTIES);
        sessionPropertyManager.addConnectorSessionProperties(new CatalogName(TESTING_CATALOG), TEST_CATALOG_PROPERTIES);

        return localQueryRunner;
    }

    @Test
    public void testShowColumnStats()
    {
        // FIXME Add tests for more complex scenario with more stats
        MaterializedResult result = computeActual("SHOW STATS FOR nation");

        MaterializedResult expectedStatistics =
                resultBuilder(getSession(), VARCHAR, DOUBLE, DOUBLE, DOUBLE, DOUBLE, VARCHAR, VARCHAR)
                        .row("nationkey", null, 25.0, 0.0, null, "0", "24")
                        .row("name", 177.0, 25.0, 0.0, null, null, null)
                        .row("regionkey", null, 5.0, 0.0, null, "0", "4")
presto-main/src/test/java/io/prestosql/execution/scheduler/TestPhasedExecutionSchedule.java:73:    public void testUnion()
presto-main/src/test/java/io/prestosql/sql/planner/optimizations/TestUnion.java:70:    public void testUnionUnderTopN()
presto-main/src/test/java/io/prestosql/sql/planner/optimizations/TestUnion.java:97:    public void testUnionOverSingleNodeAggregationAndUnion()
presto-main/src/test/java/io/prestosql/sql/planner/optimizations/TestUnion.java:153:    public void testUnionOnProbeSide()
presto-main/src/test/java/io/prestosql/sql/planner/TestEffectivePredicateExtractor.java:569:    public void testUnion()
presto-main/src/test/java/io/prestosql/sql/planner/TestLogicalPlanner.java:1180:    public void testRedundantHashRemovalForUnionAll()
presto-main/src/test/java/io/prestosql/sql/planner/TestLogicalPlanner.java:1197:    public void testRedundantHashRemovalForMarkDistinct()
presto-main/src/test/java/io/prestosql/sql/analyzer/TestAnalyzer.java:1292:    public void testUnionUnmatchedOrderByAttribute()
presto-main/src/test/java/io/prestosql/cost/TestCostCalculator.java:482:    public void testUnion()
presto-main/src/test/java/io/prestosql/cost/TestUnionStatsRule.java:30:    public void testUnion()
presto-tests/src/main/java/io/prestosql/tests/AbstractTestQueries.java:2802:    public void testUnionWithProjectionPushDown()
presto-tests/src/main/java/io/prestosql/tests/AbstractTestQueries.java:2808:    public void testUnion()
presto-tests/src/main/java/io/prestosql/tests/AbstractTestQueries.java:2821:    public void testUnionDistinct()
presto-tests/src/main/java/io/prestosql/tests/AbstractTestQueries.java:2827:    public void testUnionAll()
presto-tests/src/main/java/io/prestosql/tests/AbstractTestQueries.java:2833:    public void testUnionArray()
presto-tests/src/main/java/io/prestosql/tests/AbstractTestQueries.java:2846:    public void testUnionWithTopN()
presto-tests/src/main/java/io/prestosql/tests/AbstractTestQueries.java:2858:    public void testUnionWithJoin()
presto-tests/src/main/java/io/prestosql/tests/AbstractTestQueries.java:2869:    public void testUnionWithAggregation()
presto-tests/src/main/java/io/prestosql/tests/AbstractTestQueries.java:2941:    public void testUnionWithUnionAndAggregation()
presto-tests/src/main/java/io/prestosql/tests/AbstractTestQueries.java:2962:    public void testUnionWithAggregationAndTableScan()
presto-tests/src/main/java/io/prestosql/tests/AbstractTestQueries.java:2982:    public void testUnionWithAggregationAndJoin()
presto-tests/src/main/java/io/prestosql/tests/AbstractTestQueries.java:2996:    public void testUnionWithJoinOnNonTranslateableSymbols()
presto-tests/src/main/java/io/prestosql/tests/AbstractTestQueries.java:3015:    public void testUnionWithFilterNotInSelect()
presto-tests/src/main/java/io/prestosql/tests/AbstractTestQueries.java:3035:    public void testUnionRequiringCoercion()
presto-tests/src/main/java/io/prestosql/tests/AbstractTestQueries.java:4002:    public void testUnionAllPredicateMoveAroundWithOverlappingProjections()

~~~

**Solver note**

~~~
The cause is a hash collision: `translate` maps two hash computations onto one source computation, which `PlanWithProperties`' BiMap rejects. I'm writing the failing tests first.


~~~

#### 9. bash

~~~
cd /testbed; sed -n 100,175p presto-main/src/test/java/io/prestosql/sql/planner/TestLogicalPlanner.java; sed -n 1135,1240p presto-main/src/test/java/io/prestosql/sql/planner/TestLogicalPlanner.java
~~~

**Result 9**

~~~
exit code 0, 0.4s
import static io.prestosql.sql.planner.plan.AggregationNode.Step.FINAL;
import static io.prestosql.sql.planner.plan.AggregationNode.Step.PARTIAL;
import static io.prestosql.sql.planner.plan.AggregationNode.Step.SINGLE;
import static io.prestosql.sql.planner.plan.ExchangeNode.Scope.LOCAL;
import static io.prestosql.sql.planner.plan.ExchangeNode.Scope.REMOTE;
import static io.prestosql.sql.planner.plan.ExchangeNode.Type.GATHER;
import static io.prestosql.sql.planner.plan.ExchangeNode.Type.REPARTITION;
import static io.prestosql.sql.planner.plan.ExchangeNode.Type.REPLICATE;
import static io.prestosql.sql.planner.plan.JoinNode.DistributionType.PARTITIONED;
import static io.prestosql.sql.planner.plan.JoinNode.DistributionType.REPLICATED;
import static io.prestosql.sql.planner.plan.JoinNode.Type.INNER;
import static io.prestosql.sql.planner.plan.JoinNode.Type.LEFT;
import static io.prestosql.sql.tree.SortItem.NullOrdering.LAST;
import static io.prestosql.sql.tree.SortItem.Ordering.ASCENDING;
import static io.prestosql.sql.tree.SortItem.Ordering.DESCENDING;
import static io.prestosql.tests.QueryTemplate.queryTemplate;
import static io.prestosql.util.MorePredicates.isInstanceOfAny;
import static java.lang.String.format;
import static org.testng.Assert.assertEquals;
import static org.testng.Assert.assertFalse;

public class TestLogicalPlanner
        extends BasePlanTest
{
    @Test
    public void testAnalyze()
    {
        assertDistributedPlan("ANALYZE orders",
                anyTree(
                        node(StatisticsWriterNode.class,
                                anyTree(
                                        exchange(REMOTE, GATHER,
                                                node(AggregationNode.class,
                                                        anyTree(
                                                                exchange(REMOTE, GATHER,
                                                                        node(AggregationNode.class,
                                                                                tableScan("orders", ImmutableMap.of()))))))))));
    }

    @Test
    public void testAggregation()
    {
        // simple group by
        assertDistributedPlan("SELECT orderstatus, sum(totalprice) FROM orders GROUP BY orderstatus",
                anyTree(
                        aggregation(
                                ImmutableMap.of("final_sum", functionCall("sum", ImmutableList.of("partial_sum"))),
                                FINAL,
                                exchange(LOCAL, GATHER,
                                        exchange(REMOTE, REPARTITION,
                                                aggregation(
                                                        ImmutableMap.of("partial_sum", functionCall("sum", ImmutableList.of("totalprice"))),
                                                        PARTIAL,
                                                        anyTree(tableScan("orders", ImmutableMap.of("totalprice", "totalprice")))))))));

        // simple group by over filter that keeps at most one group
        assertDistributedPlan("SELECT orderstatus, sum(totalprice) FROM orders WHERE orderstatus='O' GROUP BY orderstatus",
                anyTree(
                        aggregation(
                                ImmutableMap.of("final_sum", functionCall("sum", ImmutableList.of("partial_sum"))),
                                FINAL,
                                exchange(LOCAL, GATHER,
                                        exchange(REMOTE, REPARTITION,
                                                aggregation(
                                                        ImmutableMap.of("partial_sum", functionCall("sum", ImmutableList.of("totalprice"))),
                                                        PARTIAL,
                                                        anyTree(tableScan("orders", ImmutableMap.of("totalprice", "totalprice")))))))));
    }

    @Test
    public void testDistinctLimitOverInequalityJoin()
    {
        assertPlan("SELECT DISTINCT o.orderkey FROM orders o JOIN lineitem l ON o.orderkey < l.orderkey LIMIT 1",
                anyTree(
                        node(DistinctLimitNode.class,
                                anyTree(
                        node(TopNNode.class,
                                anyTree(
                                        tableScan("orders")))));

        assertPlan(
                "SELECT orderkey, count(*) FROM orders GROUP BY orderkey ORDER BY 1 LIMIT 0",
                output(
                        node(ValuesNode.class)));

        assertPlan(
                "SELECT * FROM (VALUES 1,2,3,4,5,6) AS t1 ORDER BY 1 LIMIT 10",
                output(
                        exchange(LOCAL, GATHER,
                                node(SortNode.class,
                                        exchange(LOCAL, REPARTITION,
                                                values(ImmutableList.of("x")))))));
    }

    @Test
    public void testRedundantDistinctLimitNodeRemoval()
    {
        String query = "SELECT distinct(c) FROM (SELECT count(*) as c FROM orders) LIMIT 10";
        assertFalse(
                searchFrom(plan(query, LogicalPlanner.Stage.OPTIMIZED).getRoot())
                        .where(isInstanceOfAny(DistinctLimitNode.class))
                        .matches(),
                format("Unexpected DistinctLimit node for query: '%s'", query));

        assertPlan(
                "SELECT distinct(c) FROM (SELECT count(*) as c FROM orders GROUP BY orderkey) LIMIT 10",
                output(
                        node(DistinctLimitNode.class,
                                anyTree(
                                        tableScan("orders")))));

        assertPlan(
                "SELECT distinct(id) FROM (VALUES 1, 2, 3, 4, 5, 6) as t1 (id) LIMIT 10",
                output(
                        node(ProjectNode.class,
                                node(AggregationNode.class,
                                        node(ProjectNode.class,
                                                values(ImmutableList.of("x")))))));
    }

    @Test
    public void testRedundantHashRemovalForUnionAll()
    {
        assertPlan(
                "SELECT count(*) FROM ((SELECT nationkey FROM customer) UNION ALL (SELECT nationkey FROM customer)) GROUP BY nationkey",
                output(
                        project(
                                node(AggregationNode.class,
                                        exchange(LOCAL, REPARTITION,
                                                project(ImmutableMap.of("hash", expression("combine_hash(bigint '0', coalesce(\"$operator$hash_code\"(nationkey), 0))")),
                                                        node(AggregationNode.class,
                                                                tableScan("customer", ImmutableMap.of("nationkey", "nationkey")))),
                                                project(ImmutableMap.of("hash_1", expression("combine_hash(bigint '0', coalesce(\"$operator$hash_code\"(nationkey_6), 0))")),
                                                        node(AggregationNode.class,
                                                                tableScan("customer", ImmutableMap.of("nationkey_6", "nationkey")))))))));
    }

    @Test
    public void testRedundantHashRemovalForMarkDistinct()
    {
        assertDistributedPlan(
                "select count(*), count(distinct orderkey), count(distinct partkey), count(distinct suppkey) from lineitem",
                Session.builder(this.getQueryRunner().getDefaultSession())
                        .setSystemProperty(TASK_CONCURRENCY, "16")
                        .build(),
                output(
                        anyTree(
                                identityProject(
                                        node(MarkDistinctNode.class,
                                                anyTree(
                                                        project(ImmutableMap.of(
                                                                "hash_1", expression("combine_hash(bigint '0', coalesce(\"$operator$hash_code\"(suppkey), 0))"),
                                                                "hash_2", expression("combine_hash(bigint '0', coalesce(\"$operator$hash_code\"(partkey), 0))")),
                                                                node(MarkDistinctNode.class,
                                                                        tableScan("lineitem", ImmutableMap.of("suppkey", "suppkey", "partkey", "partkey"))))))))));
    }
}

~~~

#### 10. bash

~~~
cd /testbed; sed -n 2938,3040p presto-tests/src/main/java/io/prestosql/tests/AbstractTestQueries.java; grep -n "count(DISTINCT" -i presto-tests/src/main/java/io/prestosql/tests/AbstractTestQueries.java | head -20; sed -n 560,760p presto-main/src/main/java/io/prestosql/sql/planner/PlanOptimizers.java | grep -n "Hash\|Unalias\|AddLocal\|AddExch" ; ls presto-tests/target presto-tpch/target presto-spi/target presto-parser/target | head -40
~~~

**Result 10**

~~~
exit code 0, 0.4s
    }

    @Test
    public void testUnionWithUnionAndAggregation()
    {
        assertQuery(
                "SELECT count(*) FROM (" +
                        "SELECT 1 FROM nation GROUP BY regionkey " +
                        "UNION ALL " +
                        "SELECT 1 FROM (" +
                        "   SELECT 1 FROM nation " +
                        "   UNION ALL " +
                        "   SELECT 1 FROM nation))");
        assertQuery(
                "SELECT count(*) FROM (" +
                        "SELECT 1 FROM (" +
                        "   SELECT 1 FROM nation " +
                        "   UNION ALL " +
                        "   SELECT 1 FROM nation)" +
                        "UNION ALL " +
                        "SELECT 1 FROM nation GROUP BY regionkey)");
    }

    @Test
    public void testUnionWithAggregationAndTableScan()
    {
        assertQuery(
                "SELECT orderkey, 1 FROM orders " +
                        "UNION ALL " +
                        "SELECT orderkey, count(*) FROM orders GROUP BY 1",
                "SELECT orderkey, 1 FROM orders " +
                        "UNION ALL " +
                        "SELECT orderkey, count(*) FROM orders GROUP BY orderkey");

        assertQuery(
                "SELECT orderkey, count(*) FROM orders GROUP BY 1 " +
                        "UNION ALL " +
                        "SELECT orderkey, 1 FROM orders",
                "SELECT orderkey, count(*) FROM orders GROUP BY orderkey " +
                        "UNION ALL " +
                        "SELECT orderkey, 1 FROM orders");
    }

    @Test
    public void testUnionWithAggregationAndJoin()
    {
        assertQuery(
                "SELECT * FROM ( " +
                        "SELECT orderkey, count(*) FROM (" +
                        "   SELECT orderdate ds, orderkey FROM orders " +
                        "   UNION ALL " +
                        "   SELECT shipdate ds, orderkey FROM lineitem) a " +
                        "GROUP BY orderkey) t " +
                        "JOIN orders o " +
                        "ON (o.orderkey = t.orderkey)");
    }

    @Test
    public void testUnionWithJoinOnNonTranslateableSymbols()
    {
        assertQuery("SELECT *\n" +
                "FROM (SELECT orderdate ds, orderkey\n" +
                "      FROM orders\n" +
                "      UNION ALL\n" +
                "      SELECT shipdate ds, orderkey\n" +
                "      FROM lineitem) a\n" +
                "JOIN orders o\n" +
                "ON (substr(cast(a.ds AS VARCHAR), 6, 2) = substr(cast(o.orderdate AS VARCHAR), 6, 2) AND a.orderkey = o.orderkey)");
    }

    @Test
    public void testSubqueryUnion()
    {
        assertQueryOrdered("SELECT * FROM (SELECT orderkey FROM orders UNION SELECT custkey FROM orders UNION SELECT orderkey FROM orders) ORDER BY orderkey LIMIT 1000");
    }

    @Test
    public void testUnionWithFilterNotInSelect()
    {
        assertQuery("SELECT orderkey, orderdate FROM orders WHERE custkey < 1000 UNION ALL SELECT orderkey, shipdate FROM lineitem WHERE linenumber < 2000");
        assertQuery("SELECT orderkey, orderdate FROM orders UNION ALL SELECT orderkey, shipdate FROM lineitem WHERE linenumber < 2000");
        assertQuery("SELECT orderkey, orderdate FROM orders WHERE custkey < 1000 UNION ALL SELECT orderkey, shipdate FROM lineitem");
    }

    @Test
    public void testSelectOnlyUnion()
    {
        assertQuery("SELECT 123, 'foo' UNION ALL SELECT 999, 'bar'");
    }

    @Test
    public void testMultiColumnUnionAll()
    {
        assertQuery("SELECT * FROM orders UNION ALL SELECT * FROM orders");
    }

    @Test
    public void testUnionRequiringCoercion()
    {
        assertQuery("VALUES 1 UNION ALL VALUES 1.0, 2", "SELECT * FROM (VALUES 1) UNION ALL SELECT * FROM (VALUES 1.0, 2)");
        assertQuery("(VALUES 1) UNION ALL (VALUES 1.0, 2)", "SELECT * FROM (VALUES 1) UNION ALL SELECT * FROM (VALUES 1.0, 2)");
        assertQuery("SELECT 0, 0 UNION ALL SELECT 1.0, 0"); // This test case generates a RelationPlan whose .outputSymbols is different .root.outputSymbols
        assertQuery("SELECT 0, 0, 0, 0 UNION ALL SELECT 0.0, 0.0, 0, 0"); // This test case generates a RelationPlan where multiple positions share the same symbol
503:                "SELECT COUNT(DISTINCT custkey) " +
807:        assertQuery("SELECT COUNT(DISTINCT clerk) AS count " +
810:                "HAVING COUNT(DISTINCT clerk) > 1");
2892:                "SELECT ds, count(DISTINCT orderkey) FROM (" +
2898:                "SELECT clerk, count(DISTINCT orderstatus) FROM (" +
2:        builder.add(new AddLocalExchanges(metadata, typeAnalyzer));
18:                new AddExchangesBelowPartialAggregationOverGroupIdRuleSet(metadata, typeAnalyzer, taskCountEstimator, taskManagerConfig).rules()));
29:        builder.add(new HashGenerationOptimizer(metadata));
ls: cannot access 'presto-tests/target': No such file or directory
presto-parser/target:
classes
generated-sources
generated-test-sources
maven-status
test-classes

presto-spi/target:
classes
generated-sources
generated-test-sources
maven-status
test-classes

presto-tpch/target:
classes
generated-sources
generated-test-sources
maven-status
test-classes

~~~

#### 11. bash

~~~
{
 "command": "cd /testbed; time mvn -o -q -pl presto-main -am test -DfailIfNoTests=false -Dtest=TestPrecomputedHashes 2>&1 | tail -40",
 "timeout_s": 1500
}
~~~

**Result 11**

~~~
exit code 0, 202.0s

real	3m21.574s
user	4m46.636s
sys	0m23.422s

~~~

**Assistant**

~~~
The offline build works. Now the tests: the issue query for its result and its plan, plus the operators that request or pass on hashes over a union branch where both columns map to one symbol.
~~~

#### 12. edit

~~~
{
 "path": "presto-main/src/test/java/io/prestosql/sql/query/TestPrecomputedHashes.java",
 "old": "                        \"GROUP BY a\",\n                \"VALUES (1)\");\n    }\n",
 "new": "                        \"GROUP BY a\",\n                \"VALUES (1)\");\n    }\n\n    @Test\n    public void testDistinctAggregationsOverUnionWithDuplicateInputs()\n    {\n        // both distinct expressions are the same constant in the second branch\n        assertions.assertQuery(\n                \"SELECT count(DISTINCT if(type = 'A', a, 0)), count(DISTINCT if(type = 'A', b, 0)) \" +\n                        \"FROM (\" +\n                        \"    SELECT a, b, 'A' AS type FROM (VALUES (1, 10), (2, 10), (2, 10)) t(a, b) GROUP BY a, b\" +\n                        \"    UNION ALL\" +\n                        \"    SELECT a, b, 'B' AS type FROM (VALUES (3, 30), (4, 40)) t(a, b) GROUP BY a, b\" +\n                        \")\",\n                \"VALUES (BIGINT '3', BIGINT '2')\");\n\n        // one input column feeds several union outputs in one, or in every branch\n        for (String columns : new String[] {\"a, b, c\", \"a, a, a\", \"a, a, b\", \"a, b, a\"}) {\n            assertions.assertQuery(\n                    \"SELECT count(DISTINCT x), count(DISTINCT y), count(DISTINCT z) \" +\n                            \"FROM (\" +\n                            \"    SELECT \" + columns + \" FROM (VALUES (1, 1, 1), (2, 2, 2)) t(a, b, c)\" +\n                            \"    UNION ALL\" +\n                            \"    SELECT a, a, a FROM (VALUES 2, 3, NULL) t(a)\" +\n                            \") u(x, y, z)\",\n                    \"VALUES (BIGINT '3', BIGINT '3', BIGINT '3')\");\n        }\n\n        // multiple columns per hash, grouped\n        assertions.assertQuery(\n                \"SELECT k, count(DISTINCT x), count(DISTINCT y) \" +\n                        \"FROM (\" +\n                        \"    SELECT k, a, b FROM (VALUES ('k', 1, 10), ('k', 2, 10)) t(k, a, b)\" +\n                        \"    UNION ALL\" +\n                        \"    SELECT k, a, a FROM (VALUES ('k', 3), ('l', 3)) t(k, a)\" +\n                        \") u(k, x, y) \" +\n                        \"GROUP BY k\",\n                \"VALUES ('k', BIGINT '3', BIGINT '2'), ('l', BIGINT '1', BIGINT '1')\");\n    }\n\n    @Test\n    public void testWindowsOverUnionWithDuplicateInputs()\n    {\n        String union = \"(\" +\n                \"    SELECT a, b FROM (VALUES (1, 10), (2, 10)) t(a, b)\" +\n                \"    UNION ALL\" +\n                \"    SELECT a, a FROM (VALUES 1, 10) t(a)\" +\n                \") u(x, y)\";\n\n        // window\n        assertions.assertQuery(\n                \"SELECT x, y, count(*) OVER (PARTITION BY x), count(*) OVER (PARTITION BY y) FROM \" + union,\n                \"VALUES \" +\n                        \"(1, 10, BIGINT '2', BIGINT '3'), \" +\n                        \"(2, 10, BIGINT '1', BIGINT '3'), \" +\n                        \"(1, 1, BIGINT '2', BIGINT '1'), \" +\n                        \"(10, 10, BIGINT '1', BIGINT '3')\");\n\n        // row number\n        assertions.assertQuery(\n                \"SELECT max(r), max(s) FROM (\" +\n                        \"SELECT row_number() OVER (PARTITION BY x) r, row_number() OVER (PARTITION BY y) s FROM \" + union + \")\",\n                \"VALUES (BIGINT '2', BIGINT '3')\");\n    }\n\n    @Test\n    public void testUnnestOverUnionWithDuplicateInputs()\n    {\n        assertions.assertQuery(\n                \"SELECT count(DISTINCT x), count(DISTINCT y), count(DISTINCT e) \" +\n                        \"FROM (\" +\n                        \"    SELECT a, b, ARRAY[1, 2] FROM (VALUES (1, 10), (2, 10)) t(a, b)\" +\n                        \"    UNION ALL\" +\n                        \"    SELECT a, a, ARRAY[3] FROM (VALUES 3, 4) t(a)\" +\n                        \") u(x, y, z) \" +\n                        \"CROSS JOIN UNNEST(z) v(e)\",\n                \"VALUES (BIGINT '4', BIGINT '3', BIGINT '3')\");\n\n        // unnest inside of the branch passes through the shared hash\n        assertions.assertQuery(\n                \"SELECT count(DISTINCT x), count(DISTINCT y) \" +\n                        \"FROM (\" +\n                        \"    SELECT a, b FROM (VALUES (1, 10), (2, 10)) t(a, b)\" +\n                        \"    UNION ALL\" +\n                        \"    SELECT a, a FROM (SELECT a, ARRAY[1, 2] FROM (VALUES 3, 4) t(a) GROUP BY a) t(a, z) CROSS JOIN UNNEST(z)\" +\n                        \") u(x, y)\",\n                \"VALUES (BIGINT '4', BIGINT '3')\");\n    }\n\n    @Test\n    public void testJoinOverUnionWithDuplicateInputs()\n    {\n        assertions.assertQuery(\n                \"SELECT count(DISTINCT x), count(DISTINCT y) \" +\n                        \"FROM (\" +\n                        \"    SELECT a, b FROM (VALUES (1, 10), (2, 10)) t(a, b)\" +\n                        \"    UNION ALL\" +\n                        \"    SELECT t.a, t.a FROM (VALUES 3, 4) t(a) JOIN (VALUES 3, 4) s(a) ON t.a = s.a\" +\n                        \") u(x, y) \" +\n                        \"JOIN (VALUES 1, 2, 3) v(k) ON u.x = v.k\",\n                \"VALUES (BIGINT '3', BIGINT '2')\");\n    }\n\n    @Test\n    public void testDuplicateProjections()\n    {\n        assertions.assertQuery(\n                \"SELECT count(DISTINCT x), count(DISTINCT y) FROM (SELECT a, a FROM (VALUES 1, 1, 2) t(a)) u(x, y)\",\n                \"VALUES (BIGINT '2', BIGINT '2')\");\n        assertions.assertQuery(\n                \"SELECT x, y, count(*) FROM (SELECT a, a FROM (VALUES 1, 1, 2) t(a)) u(x, y) GROUP BY GROUPING SETS ((x), (y))\",\n                \"VALUES (1, NULL, BIGINT '2'), (2, NULL, BIGINT '1'), (NULL, 1, BIGINT '2'), (NULL, 2, BIGINT '1')\");\n    }\n"
}
~~~

**Result 12**

~~~
Edited presto-main/src/test/java/io/prestosql/sql/query/TestPrecomputedHashes.java (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 13. edit

~~~
{
 "path": "presto-tests/src/main/java/io/prestosql/tests/AbstractTestQueries.java",
 "old": "    @Test\n    public void testUnionWithAggregationAndTableScan()\n    {",
 "new": "    @Test\n    public void testUnionWithMultipleDistinctAggregations()\n    {\n        assertQuery(\n                \"SELECT \" +\n                        \"  count(distinct(if(type='A', custkey, 0))), \" +\n                        \"  count(distinct(if(type='A', nationkey, 0))) \" +\n                        \"FROM (\" +\n                        \"  (SELECT custkey, nationkey, 'A' AS type FROM customer GROUP BY custkey, nationkey) \" +\n                        \"  UNION ALL \" +\n                        \"  (SELECT custkey, nationkey, 'B' AS type FROM customer GROUP BY custkey, nationkey))\",\n                \"VALUES (1501, 25)\");\n    }\n\n    @Test\n    public void testUnionWithAggregationAndTableScan()\n    {"
}
~~~

**Result 13**

~~~
Edited presto-tests/src/main/java/io/prestosql/tests/AbstractTestQueries.java (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 14. edit

~~~
{
 "path": "presto-main/src/test/java/io/prestosql/sql/planner/TestLogicalPlanner.java",
 "old": "    @Test\n    public void testRedundantHashRemovalForMarkDistinct()\n    {",
 "new": "    @Test\n    public void testHashGenerationForUnionAllWithDuplicateInputs()\n    {\n        @Language(\"SQL\") String query = \"SELECT count(distinct(if(type='A', custkey, 0))), count(distinct(if(type='A', nationkey, 0))) \" +\n                \"FROM (\" +\n                \"  (SELECT custkey, nationkey, 'A' AS type FROM customer GROUP BY custkey, nationkey) \" +\n                \"  UNION ALL \" +\n                \"  (SELECT custkey, nationkey, 'B' AS type FROM customer GROUP BY custkey, nationkey))\";\n\n        for (String taskConcurrency : ImmutableList.of(\"1\", \"16\")) {\n            Session session = Session.builder(this.getQueryRunner().getDefaultSession())\n                    .setSystemProperty(TASK_CONCURRENCY, taskConcurrency)\n                    .build();\n            PlanMatchPattern pattern = anyTree(\n                    node(MarkDistinctNode.class,\n                            anyTree(\n                                    node(MarkDistinctNode.class,\n                                            anyTree(\n                                                    anyTree(tableScan(\"customer\")),\n                                                    anyTree(tableScan(\"customer\")))))));\n            assertDistributedPlan(query, session, pattern);\n        }\n    }\n\n    @Test\n    public void testRedundantHashRemovalForMarkDistinct()\n    {"
}
~~~

**Result 14**

~~~
Edited presto-main/src/test/java/io/prestosql/sql/planner/TestLogicalPlanner.java (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 15. bash

~~~
cd /testbed; grep -n "^import.*\(Language\|PlanMatchPattern;\|MarkDistinctNode\|Session;\)" presto-main/src/test/java/io/prestosql/sql/planner/TestLogicalPlanner.java; grep -n "void assert.*Plan(" -A3 presto-main/src/test/java/io/prestosql/sql/planner/assertions/BasePlanTest.java; sed -n 14,45p presto-main/src/test/java/io/prestosql/sql/planner/TestLogicalPlanner.java
~~~

**Result 15**

~~~
exit code 0, 0.3s
18:import io.prestosql.Session;
23:import io.prestosql.sql.planner.assertions.PlanMatchPattern;
38:import io.prestosql.sql.planner.plan.MarkDistinctNode;
106:    protected void assertPlan(String sql, PlanMatchPattern pattern)
107-    {
108-        assertPlan(sql, LogicalPlanner.Stage.OPTIMIZED_AND_VALIDATED, pattern);
109-    }
--
111:    protected void assertPlan(String sql, LogicalPlanner.Stage stage, PlanMatchPattern pattern)
112-    {
113-        List<PlanOptimizer> optimizers = queryRunner.getPlanOptimizers(true);
114-
--
118:    protected void assertPlan(String sql, PlanMatchPattern pattern, List<PlanOptimizer> optimizers)
119-    {
120-        assertPlan(sql, LogicalPlanner.Stage.OPTIMIZED, pattern, optimizers);
121-    }
--
123:    protected void assertPlan(String sql, LogicalPlanner.Stage stage, PlanMatchPattern pattern, Predicate<PlanOptimizer> optimizerPredicate)
124-    {
125-        List<PlanOptimizer> optimizers = queryRunner.getPlanOptimizers(true).stream()
126-                .filter(optimizerPredicate)
--
132:    protected void assertPlan(String sql, LogicalPlanner.Stage stage, PlanMatchPattern pattern, List<PlanOptimizer> optimizers)
133-    {
134-        queryRunner.inTransaction(transactionSession -> {
135-            Plan actualPlan = queryRunner.createPlan(transactionSession, sql, optimizers, stage, WarningCollector.NOOP);
--
141:    protected void assertDistributedPlan(String sql, PlanMatchPattern pattern)
142-    {
143-        assertDistributedPlan(sql, getQueryRunner().getDefaultSession(), pattern);
144-    }
--
146:    protected void assertDistributedPlan(String sql, Session session, PlanMatchPattern pattern)
147-    {
148-        assertPlanWithSession(sql, session, false, pattern);
149-    }
--
151:    protected void assertMinimallyOptimizedPlan(@Language("SQL") String sql, PlanMatchPattern pattern)
152-    {
153-        List<PlanOptimizer> optimizers = ImmutableList.of(
154-                new UnaliasSymbolReferences(),
package io.prestosql.sql.planner;

import com.google.common.collect.ImmutableList;
import com.google.common.collect.ImmutableMap;
import io.prestosql.Session;
import io.prestosql.spi.block.SortOrder;
import io.prestosql.sql.analyzer.FeaturesConfig.JoinDistributionType;
import io.prestosql.sql.planner.assertions.BasePlanTest;
import io.prestosql.sql.planner.assertions.ExpressionMatcher;
import io.prestosql.sql.planner.assertions.PlanMatchPattern;
import io.prestosql.sql.planner.assertions.RowNumberSymbolMatcher;
import io.prestosql.sql.planner.optimizations.AddLocalExchanges;
import io.prestosql.sql.planner.optimizations.CheckSubqueryNodesAreRewritten;
import io.prestosql.sql.planner.optimizations.PlanOptimizer;
import io.prestosql.sql.planner.plan.AggregationNode;
import io.prestosql.sql.planner.plan.ApplyNode;
import io.prestosql.sql.planner.plan.CorrelatedJoinNode;
import io.prestosql.sql.planner.plan.DistinctLimitNode;
import io.prestosql.sql.planner.plan.EnforceSingleRowNode;
import io.prestosql.sql.planner.plan.ExchangeNode;
import io.prestosql.sql.planner.plan.FilterNode;
import io.prestosql.sql.planner.plan.IndexJoinNode;
import io.prestosql.sql.planner.plan.JoinNode;
import io.prestosql.sql.planner.plan.LimitNode;
import io.prestosql.sql.planner.plan.MarkDistinctNode;
import io.prestosql.sql.planner.plan.PlanNode;
import io.prestosql.sql.planner.plan.ProjectNode;
import io.prestosql.sql.planner.plan.SemiJoinNode;
import io.prestosql.sql.planner.plan.SortNode;
import io.prestosql.sql.planner.plan.StatisticsWriterNode;
import io.prestosql.sql.planner.plan.TableScanNode;
import io.prestosql.sql.planner.plan.TopNNode;

~~~

#### 16. edit

~~~
{
 "path": "presto-main/src/test/java/io/prestosql/sql/planner/TestLogicalPlanner.java",
 "old": "        @Language(\"SQL\") String query = \"SELECT count(distinct(if",
 "new": "        String query = \"SELECT count(distinct(if"
}
~~~

**Result 16**

~~~
Edited presto-main/src/test/java/io/prestosql/sql/planner/TestLogicalPlanner.java (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 17. bash

~~~
{
 "command": "cd /testbed; mvn -o -q -pl presto-main -am test -DfailIfNoTests=false -Dtest='TestPrecomputedHashes,TestLogicalPlanner#test*Hash*' 2>&1 | grep -v \"^\\s*at \\(org.testng\\|java\\|sun\\|org.apache\\)\" | head -120",
 "timeout_s": 1500
}
~~~

**Result 17**

~~~
exit code 0, 161.4s
[ERROR] Tests run: 9, Failures: 4, Errors: 0, Skipped: 0, Time elapsed: 15.143 s <<< FAILURE! - in TestSuite
[ERROR] testHashGenerationForUnionAllWithDuplicateInputs(io.prestosql.sql.planner.TestLogicalPlanner)  Time elapsed: 3.505 s  <<< FAILURE!
java.lang.IllegalArgumentException: Multiple entries with same key: HashComputation{fields=[expr_62]}=HashComputation{fields=[expr_47]} and HashComputation{fields=[expr_62]}=HashComputation{fields=[expr_48]}
	at com.google.common.collect.ImmutableMap.conflictException(ImmutableMap.java:215)
	at com.google.common.collect.ImmutableMap.checkNoConflict(ImmutableMap.java:209)
	at com.google.common.collect.RegularImmutableMap.checkNoConflictInKeyBucket(RegularImmutableMap.java:147)
	at com.google.common.collect.RegularImmutableMap.fromEntryArray(RegularImmutableMap.java:110)
	at com.google.common.collect.ImmutableMap$Builder.build(ImmutableMap.java:393)
	at io.prestosql.sql.planner.optimizations.HashGenerationOptimizer$HashComputationSet.translate(HashGenerationOptimizer.java:811)
	at io.prestosql.sql.planner.optimizations.HashGenerationOptimizer$Rewriter.visitExchange(HashGenerationOptimizer.java:540)
	at io.prestosql.sql.planner.optimizations.HashGenerationOptimizer$Rewriter.visitExchange(HashGenerationOptimizer.java:121)
	at io.prestosql.sql.planner.plan.ExchangeNode.accept(ExchangeNode.java:243)
	at io.prestosql.sql.planner.optimizations.HashGenerationOptimizer$Rewriter.plan(HashGenerationOptimizer.java:756)
	at io.prestosql.sql.planner.optimizations.HashGenerationOptimizer$Rewriter.planAndEnforce(HashGenerationOptimizer.java:695)
	at io.prestosql.sql.planner.optimizations.HashGenerationOptimizer$Rewriter.planSimpleNodeWithProperties(HashGenerationOptimizer.java:679)
	at io.prestosql.sql.planner.optimizations.HashGenerationOptimizer$Rewriter.visitMarkDistinct(HashGenerationOptimizer.java:235)
	at io.prestosql.sql.planner.optimizations.HashGenerationOptimizer$Rewriter.visitMarkDistinct(HashGenerationOptimizer.java:121)
	at io.prestosql.sql.planner.plan.MarkDistinctNode.accept(MarkDistinctNode.java:98)
	at io.prestosql.sql.planner.optimizations.HashGenerationOptimizer$Rewriter.plan(HashGenerationOptimizer.java:756)
	at io.prestosql.sql.planner.optimizations.HashGenerationOptimizer$Rewriter.planAndEnforce(HashGenerationOptimizer.java:695)
	at io.prestosql.sql.planner.optimizations.HashGenerationOptimizer$Rewriter.visitExchange(HashGenerationOptimizer.java:541)
	at io.prestosql.sql.planner.optimizations.HashGenerationOptimizer$Rewriter.visitExchange(HashGenerationOptimizer.java:121)
	at io.prestosql.sql.planner.plan.ExchangeNode.accept(ExchangeNode.java:243)
	at io.prestosql.sql.planner.optimizations.HashGenerationOptimizer$Rewriter.plan(HashGenerationOptimizer.java:756)
	at io.prestosql.sql.planner.optimizations.HashGenerationOptimizer$Rewriter.planAndEnforce(HashGenerationOptimizer.java:695)
	at io.prestosql.sql.planner.optimizations.HashGenerationOptimizer$Rewriter.visitExchange(HashGenerationOptimizer.java:541)
	at io.prestosql.sql.planner.optimizations.HashGenerationOptimizer$Rewriter.visitExchange(HashGenerationOptimizer.java:121)
	at io.prestosql.sql.planner.plan.ExchangeNode.accept(ExchangeNode.java:243)
	at io.prestosql.sql.planner.optimizations.HashGenerationOptimizer$Rewriter.plan(HashGenerationOptimizer.java:756)
	at io.prestosql.sql.planner.optimizations.HashGenerationOptimizer$Rewriter.planAndEnforce(HashGenerationOptimizer.java:695)
	at io.prestosql.sql.planner.optimizations.HashGenerationOptimizer$Rewriter.planSimpleNodeWithProperties(HashGenerationOptimizer.java:679)
	at io.prestosql.sql.planner.optimizations.HashGenerationOptimizer$Rewriter.visitMarkDistinct(HashGenerationOptimizer.java:235)
	at io.prestosql.sql.planner.optimizations.HashGenerationOptimizer$Rewriter.visitMarkDistinct(HashGenerationOptimizer.java:121)
	at io.prestosql.sql.planner.plan.MarkDistinctNode.accept(MarkDistinctNode.java:98)
	at io.prestosql.sql.planner.optimizations.HashGenerationOptimizer$Rewriter.plan(HashGenerationOptimizer.java:756)
	at io.prestosql.sql.planner.optimizations.HashGenerationOptimizer$Rewriter.planAndEnforce(HashGenerationOptimizer.java:695)
	at io.prestosql.sql.planner.optimizations.HashGenerationOptimizer$Rewriter.visitAggregation(HashGenerationOptimizer.java:176)
	at io.prestosql.sql.planner.optimizations.HashGenerationOptimizer$Rewriter.visitAggregation(HashGenerationOptimizer.java:121)
	at io.prestosql.sql.planner.plan.AggregationNode.accept(AggregationNode.java:204)
	at io.prestosql.sql.planner.optimizations.HashGenerationOptimizer$Rewriter.plan(HashGenerationOptimizer.java:756)
	at io.prestosql.sql.planner.optimizations.HashGenerationOptimizer$Rewriter.planAndEnforce(HashGenerationOptimizer.java:695)
	at io.prestosql.sql.planner.optimizations.HashGenerationOptimizer$Rewriter.visitExchange(HashGenerationOptimizer.java:541)
	at io.prestosql.sql.planner.optimizations.HashGenerationOptimizer$Rewriter.visitExchange(HashGenerationOptimizer.java:121)
	at io.prestosql.sql.planner.plan.ExchangeNode.accept(ExchangeNode.java:243)
	at io.prestosql.sql.planner.optimizations.HashGenerationOptimizer$Rewriter.plan(HashGenerationOptimizer.java:756)
	at io.prestosql.sql.planner.optimizations.HashGenerationOptimizer$Rewriter.planAndEnforce(HashGenerationOptimizer.java:695)
	at io.prestosql.sql.planner.optimizations.HashGenerationOptimizer$Rewriter.visitExchange(HashGenerationOptimizer.java:541)
	at io.prestosql.sql.planner.optimizations.HashGenerationOptimizer$Rewriter.visitExchange(HashGenerationOptimizer.java:121)
	at io.prestosql.sql.planner.plan.ExchangeNode.accept(ExchangeNode.java:243)
	at io.prestosql.sql.planner.optimizations.HashGenerationOptimizer$Rewriter.plan(HashGenerationOptimizer.java:756)
	at io.prestosql.sql.planner.optimizations.HashGenerationOptimizer$Rewriter.planAndEnforce(HashGenerationOptimizer.java:695)
	at io.prestosql.sql.planner.optimizations.HashGenerationOptimizer$Rewriter.visitAggregation(HashGenerationOptimizer.java:176)
	at io.prestosql.sql.planner.optimizations.HashGenerationOptimizer$Rewriter.visitAggregation(HashGenerationOptimizer.java:121)
	at io.prestosql.sql.planner.plan.AggregationNode.accept(AggregationNode.java:204)
	at io.prestosql.sql.planner.optimizations.HashGenerationOptimizer$Rewriter.plan(HashGenerationOptimizer.java:756)
	at io.prestosql.sql.planner.optimizations.HashGenerationOptimizer$Rewriter.planAndEnforce(HashGenerationOptimizer.java:695)
	at io.prestosql.sql.planner.optimizations.HashGenerationOptimizer$Rewriter.planSimpleNodeWithProperties(HashGenerationOptimizer.java:679)
	at io.prestosql.sql.planner.optimizations.HashGenerationOptimizer$Rewriter.planSimpleNodeWithProperties(HashGenerationOptimizer.java:666)
	at io.prestosql.sql.planner.optimizations.HashGenerationOptimizer$Rewriter.visitPlan(HashGenerationOptimizer.java:140)
	at io.prestosql.sql.planner.optimizations.HashGenerationOptimizer$Rewriter.visitPlan(HashGenerationOptimizer.java:121)
	at io.prestosql.sql.planner.plan.PlanVisitor.visitOutput(PlanVisitor.java:49)
	at io.prestosql.sql.planner.plan.OutputNode.accept(OutputNode.java:82)
	at io.prestosql.sql.planner.optimizations.HashGenerationOptimizer.optimize(HashGenerationOptimizer.java:115)
	at io.prestosql.sql.planner.LogicalPlanner.plan(LogicalPlanner.java:169)
	at io.prestosql.testing.LocalQueryRunner.createPlan(LocalQueryRunner.java:845)
	at io.prestosql.testing.LocalQueryRunner.createPlan(LocalQueryRunner.java:798)
	at io.prestosql.sql.planner.assertions.BasePlanTest.lambda$assertPlanWithSession$4(BasePlanTest.java:168)
	at io.prestosql.transaction.TransactionBuilder.execute(TransactionBuilder.java:150)
	at io.prestosql.testing.LocalQueryRunner.inTransaction(LocalQueryRunner.java:611)
	at io.prestosql.sql.planner.assertions.BasePlanTest.assertPlanWithSession(BasePlanTest.java:167)
	at io.prestosql.sql.planner.assertions.BasePlanTest.assertDistributedPlan(BasePlanTest.java:148)
	at io.prestosql.sql.planner.TestLogicalPlanner.testHashGenerationForUnionAllWithDuplicateInputs(TestLogicalPlanner.java:1216)

[ERROR] testDistinctAggregationsOverUnionWithDuplicateInputs(io.prestosql.sql.query.TestPrecomputedHashes)  Time elapsed: 0.704 s  <<< FAILURE!
java.lang.AssertionError: Execution of 'actual' query failed: SELECT count(DISTINCT if(type = 'A', a, 0)), count(DISTINCT if(type = 'A', b, 0)) FROM (    SELECT a, b, 'A' AS type FROM (VALUES (1, 10), (2, 10), (2, 10)) t(a, b) GROUP BY a, b    UNION ALL    SELECT a, b, 'B' AS type FROM (VALUES (3, 30), (4, 40)) t(a, b) GROUP BY a, b)
	at io.prestosql.sql.query.QueryAssertions.assertQuery(QueryAssertions.java:95)
	at io.prestosql.sql.query.QueryAssertions.assertQuery(QueryAssertions.java:85)
	at io.prestosql.sql.query.TestPrecomputedHashes.testDistinctAggregationsOverUnionWithDuplicateInputs(TestPrecomputedHashes.java:66)
Caused by: java.lang.IllegalArgumentException: Multiple entries with same key: HashComputation{fields=[expr_53]}=HashComputation{fields=[expr_39]} and HashComputation{fields=[expr_53]}=HashComputation{fields=[expr_40]}
	at com.google.common.collect.ImmutableMap.conflictException(ImmutableMap.java:215)
	at com.google.common.collect.ImmutableMap.checkNoConflict(ImmutableMap.java:209)
	at com.google.common.collect.RegularImmutableMap.checkNoConflictInKeyBucket(RegularImmutableMap.java:147)
	at com.google.common.collect.RegularImmutableMap.fromEntryArray(RegularImmutableMap.java:110)
	at com.google.common.collect.ImmutableMap$Builder.build(ImmutableMap.java:393)
	at io.prestosql.sql.planner.optimizations.HashGenerationOptimizer$HashComputationSet.translate(HashGenerationOptimizer.java:811)
	at io.prestosql.sql.planner.optimizations.HashGenerationOptimizer$Rewriter.visitExchange(HashGenerationOptimizer.java:540)
	at io.prestosql.sql.planner.optimizations.HashGenerationOptimizer$Rewriter.visitExchange(HashGenerationOptimizer.java:121)
	at io.prestosql.sql.planner.plan.ExchangeNode.accept(ExchangeNode.java:243)
	at io.prestosql.sql.planner.optimizations.HashGenerationOptimizer$Rewriter.plan(HashGenerationOptimizer.java:756)
	at io.prestosql.sql.planner.optimizations.HashGenerationOptimizer$Rewriter.planAndEnforce(HashGenerationOptimizer.java:695)
	at io.prestosql.sql.planner.optimizations.HashGenerationOptimizer$Rewriter.visitMarkDistinct(HashGenerationOptimizer.java:239)
	at io.prestosql.sql.planner.optimizations.HashGenerationOptimizer$Rewriter.visitMarkDistinct(HashGenerationOptimizer.java:121)
	at io.prestosql.sql.planner.plan.MarkDistinctNode.accept(MarkDistinctNode.java:98)
	at io.prestosql.sql.planner.optimizations.HashGenerationOptimizer$Rewriter.plan(HashGenerationOptimizer.java:756)
	at io.prestosql.sql.planner.optimizations.HashGenerationOptimizer$Rewriter.planAndEnforce(HashGenerationOptimizer.java:695)
	at io.prestosql.sql.planner.optimizations.HashGenerationOptimizer$Rewriter.visitExchange(HashGenerationOptimizer.java:541)
	at io.prestosql.sql.planner.optimizations.HashGenerationOptimizer$Rewriter.visitExchange(HashGenerationOptimizer.java:121)
	at io.prestosql.sql.planner.plan.ExchangeNode.accept(ExchangeNode.java:243)
	at io.prestosql.sql.planner.optimizations.HashGenerationOptimizer$Rewriter.plan(HashGenerationOptimizer.java:756)
	at io.prestosql.sql.planner.optimizations.HashGenerationOptimizer$Rewriter.planAndEnforce(HashGenerationOptimizer.java:695)
	at io.prestosql.sql.planner.optimizations.HashGenerationOptimizer$Rewriter.visitMarkDistinct(HashGenerationOptimizer.java:239)
	at io.prestosql.sql.planner.optimizations.HashGenerationOptimizer$Rewriter.visitMarkDistinct(HashGenerationOptimizer.java:121)
	at io.prestosql.sql.planner.plan.MarkDistinctNode.accept(MarkDistinctNode.java:98)
	at io.prestosql.sql.planner.optimizations.HashGenerationOptimizer$Rewriter.plan(HashGenerationOptimizer.java:756)
	at io.prestosql.sql.planner.optimizations.HashGenerationOptimizer$Rewriter.planAndEnforce(HashGenerationOptimizer.java:695)
	at io.prestosql.sql.planner.optimizations.HashGenerationOptimizer$Rewriter.visitAggregation(HashGenerationOptimizer.java:176)
	at io.prestosql.sql.planner.optimizations.HashGenerationOptimizer$Rewriter.visitAggregation(HashGenerationOptimizer.java:121)
	at io.prestosql.sql.planner.plan.AggregationNode.accept(AggregationNode.java:204)
	at io.prestosql.sql.planner.optimizations.HashGenerationOptimizer$Rewriter.plan(HashGenerationOptimizer.java:756)
	at io.prestosql.sql.planner.optimizations.HashGenerationOptimizer$Rewriter.planAndEnforce(HashGenerationOptimizer.java:695)
	at io.prestosql.sql.planner.optimizations.HashGenerationOptimizer$Rewriter.visitExchange(HashGenerationOptimizer.java:541)
	at io.prestosql.sql.planner.optimizations.HashGenerationOptimizer$Rewriter.visitExchange(HashGenerationOptimizer.java:121)
	at io.prestosql.sql.planner.plan.ExchangeNode.accept(ExchangeNode.java:243)
	at io.prestosql.sql.planner.optimizations.HashGenerationOptimizer$Rewriter.plan(HashGenerationOptimizer.java:756)
	at io.prestosql.sql.planner.optimizations.HashGenerationOptimizer$Rewriter.planAndEnforce(HashGenerationOptimizer.java:695)
	at io.prestosql.sql.planner.optimizations.HashGenerationOptimizer$Rewriter.visitAggregation(HashGenerationOptimizer.java:176)
	at io.prestosql.sql.planner.optimizations.HashGenerationOptimizer$Rewriter.visitAggregation(HashGenerationOptimizer.java:121)
	at io.prestosql.sql.planner.plan.AggregationNode.accept(AggregationNode.java:204)
	at io.prestosql.sql.planner.optimizations.HashGenerationOptimizer$Rewriter.plan(HashGenerationOptimizer.java:756)
	at io.prestosql.sql.planner.optimizations.HashGenerationOptimizer$Rewriter.planAndEnforce(HashGenerationOptimizer.java:695)

~~~

**Assistant**

~~~
The test reproduces the issue's exact error. For the fix, each translated computation keeps all of its originals, and several computations may share one hash symbol.
~~~

#### 18. bash

~~~
cd /testbed; grep -n "BiMap\|toImmutableMap\|getHashSymbols()\|ImmutableSetMultimap\|import java.util" presto-main/src/main/java/io/prestosql/sql/planner/optimizations/HashGenerationOptimizer.java
~~~

**Result 18**

~~~
exit code 0, 0.4s
16:import com.google.common.collect.BiMap;
17:import com.google.common.collect.ImmutableBiMap;
67:import java.util.HashMap;
68:import java.util.List;
69:import java.util.Map;
70:import java.util.Map.Entry;
71:import java.util.Objects;
72:import java.util.Optional;
73:import java.util.Set;
74:import java.util.function.Function;
81:import static com.google.common.collect.ImmutableMap.toImmutableMap;
248:                    child.getHashSymbols());
274:                    child.getHashSymbols());
301:                    child.getHashSymbols());
313:                checkState(left.getHashSymbols().isEmpty() && right.getHashSymbols().isEmpty());
334:                allHashSymbols.putAll(left.getHashSymbols());
337:                allHashSymbols.putAll(right.getHashSymbols());
357:                            .collect(toImmutableMap(Entry::getKey, Entry::getValue));
407:                    source.getHashSymbols());
415:            verify(left.getHashSymbols().isEmpty(), "probe side of the spatial join should not include hash symbols");
416:            verify(right.getHashSymbols().isEmpty(), "build side of the spatial join should not include hash symbols");
445:                allHashSymbols.putAll(probe.getHashSymbols());
447:            allHashSymbols.putAll(index.getHashSymbols());
486:                    child.getHashSymbols());
625:                Symbol hashSymbol = child.getHashSymbols().get(hashComputation);
647:            Map<HashComputation, Symbol> hashSymbols = new HashMap<>(child.getHashSymbols());
683:            Map<HashComputation, Symbol> hashSymbols = new HashMap<>(source.getHashSymbols());
702:                Set<HashComputation> resultHashes = result.getHashSymbols().keySet();
711:                preferenceSatisfied = result.getHashSymbols().keySet().containsAll(requiredHashes.getHashes());
728:            Map<Symbol, HashComputation> resultHashSymbols = planWithProperties.getHashSymbols().inverse();
742:                if (!planWithProperties.getHashSymbols().containsKey(hashComputation)) {
758:                    result.getNode().getOutputSymbols().containsAll(result.getHashSymbols().values()),
801:                    .collect(toImmutableMap(Entry::getKey, Entry::getValue)));
963:        private final BiMap<HashComputation, Symbol> hashSymbols;
968:            this.hashSymbols = ImmutableBiMap.copyOf(requireNonNull(hashSymbols, "hashSymbols is null"));
976:        public BiMap<HashComputation, Symbol> getHashSymbols()

~~~

#### 19. edit

~~~
{
 "path": "presto-main/src/main/java/io/prestosql/sql/planner/optimizations/HashGenerationOptimizer.java",
 "old": "                allHashSymbols.put(sourceContext.lookup(hashComputation), hashSymbol);\n            }",
 "new": "                // multiple output hashes can be translated to the same source hash, in which case they share the hash symbol\n                for (HashComputation outputHashComputation : sourceContext.lookup(hashComputation)) {\n                    allHashSymbols.put(outputHashComputation, hashSymbol);\n                }\n            }"
}
~~~

**Result 19**

~~~
Edited presto-main/src/main/java/io/prestosql/sql/planner/optimizations/HashGenerationOptimizer.java (1 replacement(s)).
~~~

#### 20. edit

~~~
{
 "path": "presto-main/src/main/java/io/prestosql/sql/planner/optimizations/HashGenerationOptimizer.java",
 "old": "                                    .addAll(hashSymbols.values())\n                                    .build(),\n                            node.getUnnestSymbols(),",
 "new": "                                    .addAll(ImmutableSet.copyOf(hashSymbols.values()))\n                                    .build(),\n                            node.getUnnestSymbols(),"
}
~~~

**Result 20**

~~~
Edited presto-main/src/main/java/io/prestosql/sql/planner/optimizations/HashGenerationOptimizer.java (1 replacement(s)).
~~~

#### 21. edit

~~~
{
 "path": "presto-main/src/main/java/io/prestosql/sql/planner/optimizations/HashGenerationOptimizer.java",
 "old": "            Map<HashComputation, Symbol> outputHashSymbols = new HashMap<>();\n\n            // copy through all symbols from child, except for hash symbols not needed by the parent\n            Map<Symbol, HashComputation> resultHashSymbols = planWithProperties.getHashSymbols().inverse();\n            for (Symbol symbol : planWithProperties.getNode().getOutputSymbols()) {\n                HashComputation partitionSymbols = resultHashSymbols.get(symbol);\n                if (partitionSymbols == null || requiredHashes.getHashes().contains(partitionSymbols)) {\n                    assignments.put(symbol, symbol.toSymbolReference());\n\n                    if (partitionSymbols != null) {\n                        outputHashSymbols.put(partitionSymbols, symbol);\n                    }\n                }\n            }",
 "new": "            // retain only hash symbols needed by the parent\n            Map<HashComputation, Symbol> outputHashSymbols = new HashMap<>(planWithProperties.getHashSymbols());\n            outputHashSymbols.keySet().retainAll(requiredHashes.getHashes());\n\n            // copy through all symbols from child, except for hash symbols not needed by the parent\n            Set<Symbol> childHashSymbols = ImmutableSet.copyOf(planWithProperties.getHashSymbols().values());\n            Set<Symbol> retainedHashSymbols = ImmutableSet.copyOf(outputHashSymbols.values());\n            for (Symbol symbol : planWithProperties.getNode().getOutputSymbols()) {\n                if (!childHashSymbols.contains(symbol) || retainedHashSymbols.contains(symbol)) {\n                    assignments.put(symbol, symbol.toSymbolReference());\n                }\n            }"
}
~~~

**Result 21**

~~~
Edited presto-main/src/main/java/io/prestosql/sql/planner/optimizations/HashGenerationOptimizer.java (1 replacement(s)).
~~~

#### 22. edit

~~~
{
 "path": "presto-main/src/main/java/io/prestosql/sql/planner/optimizations/HashGenerationOptimizer.java",
 "old": "        private final Map<HashComputation, HashComputation> hashes;\n\n        public HashComputationSet()\n        {\n            hashes = ImmutableMap.of();\n        }",
 "new": "        // maps each hash to the hashes it was translated from (or to itself, if it was not translated)\n        private final SetMultimap<HashComputation, HashComputation> hashes;\n\n        public HashComputationSet()\n        {\n            hashes = ImmutableSetMultimap.of();\n        }"
}
~~~

**Result 22**

~~~
Edited presto-main/src/main/java/io/prestosql/sql/planner/optimizations/HashGenerationOptimizer.java (1 replacement(s)).
~~~

#### 23. edit

~~~
{
 "path": "presto-main/src/main/java/io/prestosql/sql/planner/optimizations/HashGenerationOptimizer.java",
 "old": "                this.hashes = ImmutableMap.of(hash.get(), hash.get());\n            }\n            else {\n                this.hashes = ImmutableMap.of();\n            }\n        }\n\n        private HashComputationSet(Map<HashComputation, HashComputation> hashes)\n        {\n            requireNonNull(hashes, \"hashes is null\");\n            this.hashes = ImmutableMap.copyOf(hashes);\n        }",
 "new": "                this.hashes = ImmutableSetMultimap.of(hash.get(), hash.get());\n            }\n            else {\n                this.hashes = ImmutableSetMultimap.of();\n            }\n        }\n\n        private HashComputationSet(SetMultimap<HashComputation, HashComputation> hashes)\n        {\n            requireNonNull(hashes, \"hashes is null\");\n            this.hashes = ImmutableSetMultimap.copyOf(hashes);\n        }"
}
~~~

**Result 23**

~~~
Edited presto-main/src/main/java/io/prestosql/sql/planner/optimizations/HashGenerationOptimizer.java (1 replacement(s)).
~~~

#### 24. edit

~~~
{
 "path": "presto-main/src/main/java/io/prestosql/sql/planner/optimizations/HashGenerationOptimizer.java",
 "old": "            return new HashComputationSet(hashes.entrySet().stream()\n                    .filter(hash -> hash.getKey().canComputeWith(uniqueSymbols))\n                    .collect(toImmutableMap(Entry::getKey, Entry::getValue)));\n        }",
 "new": "            return new HashComputationSet(hashes.entries().stream()\n                    .filter(hash -> hash.getKey().canComputeWith(uniqueSymbols))\n                    .collect(toImmutableSetMultimap(Entry::getKey, Entry::getValue)));\n        }"
}
~~~

**Result 24**

~~~
Edited presto-main/src/main/java/io/prestosql/sql/planner/optimizations/HashGenerationOptimizer.java (1 replacement(s)).
~~~

#### 25. edit

~~~
{
 "path": "presto-main/src/main/java/io/prestosql/sql/planner/optimizations/HashGenerationOptimizer.java",
 "old": "            ImmutableMap.Builder<HashComputation, HashComputation> builder = ImmutableMap.builder();",
 "new": "            // different hashes can be translated to the same hash\n            ImmutableSetMultimap.Builder<HashComputation, HashComputation> builder = ImmutableSetMultimap.builder();"
}
~~~

**Result 25**

~~~
Edited presto-main/src/main/java/io/prestosql/sql/planner/optimizations/HashGenerationOptimizer.java (1 replacement(s)).
~~~

#### 26. edit

~~~
{
 "path": "presto-main/src/main/java/io/prestosql/sql/planner/optimizations/HashGenerationOptimizer.java",
 "old": "        public HashComputation lookup(",
 "new": "        public Set<HashComputation> lookup("
}
~~~

**Result 26**

~~~
Edited presto-main/src/main/java/io/prestosql/sql/planner/optimizations/HashGenerationOptimizer.java (1 replacement(s)).
~~~

#### 27. edit

~~~
{
 "path": "presto-main/src/main/java/io/prestosql/sql/planner/optimizations/HashGenerationOptimizer.java",
 "old": "            return new HashComputationSet(ImmutableMap.<HashComputation, HashComputation>builder()",
 "new": "            return new HashComputationSet(ImmutableSetMultimap.<HashComputation, HashComputation>builder()"
}
~~~

**Result 27**

~~~
Edited presto-main/src/main/java/io/prestosql/sql/planner/optimizations/HashGenerationOptimizer.java (1 replacement(s)).
~~~

#### 28. edit

~~~
{
 "path": "presto-main/src/main/java/io/prestosql/sql/planner/optimizations/HashGenerationOptimizer.java",
 "old": "        private final BiMap<HashComputation, Symbol> hashSymbols;",
 "new": "        // multiple hash computations can share the same symbol\n        private final Map<HashComputation, Symbol> hashSymbols;"
}
~~~

**Result 28**

~~~
Edited presto-main/src/main/java/io/prestosql/sql/planner/optimizations/HashGenerationOptimizer.java (1 replacement(s)).
~~~

#### 29. edit

~~~
{
 "path": "presto-main/src/main/java/io/prestosql/sql/planner/optimizations/HashGenerationOptimizer.java",
 "old": "ImmutableBiMap.copyOf(",
 "new": "ImmutableMap.copyOf("
}
~~~

**Result 29**

~~~
Edited presto-main/src/main/java/io/prestosql/sql/planner/optimizations/HashGenerationOptimizer.java (1 replacement(s)).
~~~

#### 30. edit

~~~
{
 "path": "presto-main/src/main/java/io/prestosql/sql/planner/optimizations/HashGenerationOptimizer.java",
 "old": "        public BiMap<HashComputation, Symbol> getHashSymbols()",
 "new": "        public Map<HashComputation, Symbol> getHashSymbols()"
}
~~~

**Result 30**

~~~
Edited presto-main/src/main/java/io/prestosql/sql/planner/optimizations/HashGenerationOptimizer.java (1 replacement(s)).
~~~

#### 31. edit

~~~
{
 "path": "presto-main/src/main/java/io/prestosql/sql/planner/optimizations/HashGenerationOptimizer.java",
 "old": "import com.google.common.collect.BiMap;\nimport com.google.common.collect.ImmutableBiMap;\n",
 "new": ""
}
~~~

**Result 31**

~~~
Edited presto-main/src/main/java/io/prestosql/sql/planner/optimizations/HashGenerationOptimizer.java (1 replacement(s)).
~~~

#### 32. edit

~~~
{
 "path": "presto-main/src/main/java/io/prestosql/sql/planner/optimizations/HashGenerationOptimizer.java",
 "old": "import com.google.common.collect.ImmutableSet;\nimport com.google.common.collect.Iterables;\nimport com.google.common.collect.Lists;\n",
 "new": "import com.google.common.collect.ImmutableSet;\nimport com.google.common.collect.ImmutableSetMultimap;\nimport com.google.common.collect.Iterables;\nimport com.google.common.collect.Lists;\nimport com.google.common.collect.SetMultimap;\n"
}
~~~

**Result 32**

~~~
Edited presto-main/src/main/java/io/prestosql/sql/planner/optimizations/HashGenerationOptimizer.java (1 replacement(s)).
~~~

#### 33. edit

~~~
{
 "path": "presto-main/src/main/java/io/prestosql/sql/planner/optimizations/HashGenerationOptimizer.java",
 "old": "import static com.google.common.collect.ImmutableMap.toImmutableMap;\n",
 "new": "import static com.google.common.collect.ImmutableMap.toImmutableMap;\nimport static com.google.common.collect.ImmutableSetMultimap.toImmutableSetMultimap;\n"
}
~~~

**Result 33**

~~~
Edited presto-main/src/main/java/io/prestosql/sql/planner/optimizations/HashGenerationOptimizer.java (1 replacement(s)).
~~~

#### 34. bash

~~~
{
 "command": "cd /testbed; mvn -o -q -pl presto-main -am test -DfailIfNoTests=false -Dtest='TestPrecomputedHashes,TestLogicalPlanner,TestDistinctAggregations*,TestUnnest,TestGroupingSets,TestUnion*,TestAddExchangesPlans' 2>&1 | grep -v \"^\\s*at \\(org.testng\\|java\\|sun\\|org.apache\\)\" | head -80; git diff presto-main/src/main",
 "timeout_s": 1800
}
~~~

**Result 34**

~~~
exit code 0, 131.2s
diff --git a/presto-main/src/main/java/io/prestosql/sql/planner/optimizations/HashGenerationOptimizer.java b/presto-main/src/main/java/io/prestosql/sql/planner/optimizations/HashGenerationOptimizer.java
index 9b77a31418..f1ed4b8ea1 100644
--- a/presto-main/src/main/java/io/prestosql/sql/planner/optimizations/HashGenerationOptimizer.java
+++ b/presto-main/src/main/java/io/prestosql/sql/planner/optimizations/HashGenerationOptimizer.java
@@ -13,14 +13,14 @@
  */
 package io.prestosql.sql.planner.optimizations;

-import com.google.common.collect.BiMap;
-import com.google.common.collect.ImmutableBiMap;
 import com.google.common.collect.ImmutableList;
 import com.google.common.collect.ImmutableListMultimap;
 import com.google.common.collect.ImmutableMap;
 import com.google.common.collect.ImmutableSet;
+import com.google.common.collect.ImmutableSetMultimap;
 import com.google.common.collect.Iterables;
 import com.google.common.collect.Lists;
+import com.google.common.collect.SetMultimap;
 import io.prestosql.Session;
 import io.prestosql.SystemSessionProperties;
 import io.prestosql.execution.warnings.WarningCollector;
@@ -79,6 +79,7 @@ import static com.google.common.base.Preconditions.checkState;
 import static com.google.common.base.Verify.verify;
 import static com.google.common.collect.ImmutableList.toImmutableList;
 import static com.google.common.collect.ImmutableMap.toImmutableMap;
+import static com.google.common.collect.ImmutableSetMultimap.toImmutableSetMultimap;
 import static io.prestosql.metadata.Signature.mangleOperatorName;
 import static io.prestosql.spi.type.BigintType.BIGINT;
 import static io.prestosql.sql.planner.SystemPartitioningHandle.FIXED_HASH_DISTRIBUTION;
@@ -632,7 +633,10 @@ public class HashGenerationOptimizer
                     hashExpression = hashSymbol.toSymbolReference();
                 }
                 newAssignments.put(hashSymbol, hashExpression);
-                allHashSymbols.put(sourceContext.lookup(hashComputation), hashSymbol);
+                // multiple output hashes can be translated to the same source hash, in which case they share the hash symbol
+                for (HashComputation outputHashComputation : sourceContext.lookup(hashComputation)) {
+                    allHashSymbols.put(outputHashComputation, hashSymbol);
+                }
             }

             return new PlanWithProperties(new ProjectNode(node.getId(), child.getNode(), newAssignments.build()), allHashSymbols);
@@ -653,7 +657,7 @@ public class HashGenerationOptimizer
                             child.getNode(),
                             ImmutableList.<Symbol>builder()
                                     .addAll(node.getReplicateSymbols())
-                                    .addAll(hashSymbols.values())
+                                    .addAll(ImmutableSet.copyOf(hashSymbols.values()))
                                     .build(),
                             node.getUnnestSymbols(),
                             node.getOrdinalitySymbol(),
@@ -722,18 +726,16 @@ public class HashGenerationOptimizer
         {
             Assignments.Builder assignments = Assignments.builder();

-            Map<HashComputation, Symbol> outputHashSymbols = new HashMap<>();
+            // retain only hash symbols needed by the parent
+            Map<HashComputation, Symbol> outputHashSymbols = new HashMap<>(planWithProperties.getHashSymbols());
+            outputHashSymbols.keySet().retainAll(requiredHashes.getHashes());

             // copy through all symbols from child, except for hash symbols not needed by the parent
-            Map<Symbol, HashComputation> resultHashSymbols = planWithProperties.getHashSymbols().inverse();
+            Set<Symbol> childHashSymbols = ImmutableSet.copyOf(planWithProperties.getHashSymbols().values());
+            Set<Symbol> retainedHashSymbols = ImmutableSet.copyOf(outputHashSymbols.values());
             for (Symbol symbol : planWithProperties.getNode().getOutputSymbols()) {
-                HashComputation partitionSymbols = resultHashSymbols.get(symbol);
-                if (partitionSymbols == null || requiredHashes.getHashes().contains(partitionSymbols)) {
+                if (!childHashSymbols.contains(symbol) || retainedHashSymbols.contains(symbol)) {
                     assignments.put(symbol, symbol.toSymbolReference());
-
-                    if (partitionSymbols != null) {
-                        outputHashSymbols.put(partitionSymbols, symbol);
-                    }
                 }
             }

@@ -764,28 +766,29 @@ public class HashGenerationOptimizer

     private static class HashComputationSet
     {
-        private final Map<HashComputation, HashComputation> hashes;
+        // maps each hash to the hashes it was translated from (or to itself, if it was not translated)
+        private final SetMultimap<HashComputation, HashComputation> hashes;

         public HashComputationSet()
         {
-            hashes = ImmutableMap.of();
+            hashes = ImmutableSetMultimap.of();
         }

         public HashComputationSet(Optional<HashComputation> hash)
         {
             requireNonNull(hash, "hash is null");
             if (hash.isPresent()) {
-                this.hashes = ImmutableMap.of(hash.get(), hash.get());
+                this.hashes = ImmutableSetMultimap.of(hash.get(), hash.get());
             }
             else {
-                this.hashes = ImmutableMap.of();
+                this.hashes = ImmutableSetMultimap.of();
             }
         }

-        private HashComputationSet(Map<HashComputation, HashComputation> hashes)
+        private HashComputationSet(SetMultimap<HashComputation, HashComputation> hashes)
         {
             requireNonNull(hashes, "hashes is null");
-            this.hashes = ImmutableMap.copyOf(hashes);
+            this.hashes = ImmutableSetMultimap.copyOf(hashes);
         }

         public Set<HashComputation> getHashes()
@@ -796,14 +799,15 @@ public class HashGenerationOptimizer
         public HashComputationSet pruneSymbols(List<Symbol> symbols)
         {
             Set<Symbol> uniqueSymbols = ImmutableSet.copyOf(symbols);
-            return new HashComputationSet(hashes.entrySet().stream()
+            return new HashComputationSet(hashes.entries().stream()
                     .filter(hash -> hash.getKey().canComputeWith(uniqueSymbols))
-                    .collect(toImmutableMap(Entry::getKey, Entry::getValue)));
+                    .collect(toImmutableSetMultimap(Entry::getKey, Entry::getValue)));
         }

         public HashComputationSet translate(Function<Symbol, Optional<Symbol>> translator)
         {
-            ImmutableMap.Builder<HashComputation, HashComputation> builder = ImmutableMap.builder();
+            // different hashes can be translated to the same hash
+            ImmutableSetMultimap.Builder<HashComputation, HashComputation> builder = ImmutableSetMultimap.builder();
             for (HashComputation hashComputation : hashes.keySet()) {
                 hashComputation.translate(translator)
                         .ifPresent(hash -> builder.put(hash, hashComputation));
@@ -811,7 +815,7 @@ public class HashGenerationOptimizer
             return new HashComputationSet(builder.build());
         }

-        public HashComputation lookup(HashComputation hashComputation)
+        public Set<HashComputation> lookup(HashComputation hashComputation)
         {
             return hashes.get(hashComputation);
         }
@@ -826,7 +830,7 @@ public class HashGenerationOptimizer
             if (!hashComputation.isPresent() || hashes.containsKey(hashComputation.get())) {
                 return this;
             }
-            return new HashComputationSet(ImmutableMap.<HashComputation, HashComputation>builder()
+            return new HashComputationSet(ImmutableSetMultimap.<HashComputation, HashComputation>builder()
                     .putAll(hashes)
                     .put(hashComputation.get(), hashComputation.get())
                     .build());
@@ -960,12 +964,13 @@ public class HashGenerationOptimizer
     private static class PlanWithProperties
     {
         private final PlanNode node;
-        private final BiMap<HashComputation, Symbol> hashSymbols;
+        // multiple hash computations can share the same symbol
+        private final Map<HashComputation, Symbol> hashSymbols;

         public PlanWithProperties(PlanNode node, Map<HashComputation, Symbol> hashSymbols)
         {
             this.node = requireNonNull(node, "node is null");
-            this.hashSymbols = ImmutableBiMap.copyOf(requireNonNull(hashSymbols, "hashSymbols is null"));
+            this.hashSymbols = ImmutableMap.copyOf(requireNonNull(hashSymbols, "hashSymbols is null"));
         }

         public PlanNode getNode()
@@ -973,7 +978,7 @@ public class HashGenerationOptimizer
             return node;
         }

-        public BiMap<HashComputation, Symbol> getHashSymbols()
+        public Map<HashComputation, Symbol> getHashSymbols()
         {
             return hashSymbols;
         }

~~~

**Assistant**

~~~
Everything passes so far. Next are the end-to-end query test in `presto-tests` and the wider planner and query suites.
~~~

#### 35. bash

~~~
{
 "command": "cd /testbed; (mvn -o -q -pl presto-tests -am test -DfailIfNoTests=false -Dtest='TestLocalQueries' 2>&1 | grep -v \"^\\s*at \" | tail -40); ls presto-tests/target 2>&1; git status --short",
 "timeout_s": 3000
}
~~~

#### 36. bash

~~~
{
 "command": "cd /testbed; mvn -o -pl presto-main -am test -DfailIfNoTests=false -Dtest='io.prestosql.sql.planner.**.Test*,io.prestosql.sql.query.Test*' 2>&1 | grep -v \"^\\s*at \" | grep \"Tests run\\|ERROR\\|FAIL\\|BUILD\\|checkstyle\" | tail -40",
 "timeout_s": 3000
}
~~~

**Result 35**

~~~
exit code 0, 44.5s
[ERROR] Failed to execute goal on project presto-resource-group-managers: Could not resolve dependencies for project io.prestosql:presto-resource-group-managers:presto-plugin:319-SNAPSHOT
[ERROR] dependency: org.jdbi:jdbi3-core:jar:3.4.0 (compile)
[ERROR] 	Cannot access central (https://repo.maven.apache.org/maven2) in offline mode and the artifact org.jdbi:jdbi3-core:jar:3.4.0 has not been downloaded from it before.
[ERROR] dependency: org.jdbi:jdbi3-sqlobject:jar:3.4.0 (compile)
[ERROR] 	Cannot access central (https://repo.maven.apache.org/maven2) in offline mode and the artifact org.jdbi:jdbi3-sqlobject:jar:3.4.0 has not been downloaded from it before.
[ERROR] dependency: mysql:mysql-connector-java:jar:5.1.48 (compile)
[ERROR] 	Cannot access central (https://repo.maven.apache.org/maven2) in offline mode and the artifact mysql:mysql-connector-java:jar:5.1.48 has not been downloaded from it before.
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
[ERROR]   mvn <args> -rf :presto-resource-group-managers
ls: cannot access 'presto-tests/target': No such file or directory
 M presto-main/src/main/java/io/prestosql/sql/planner/optimizations/HashGenerationOptimizer.java
 M presto-main/src/test/java/io/prestosql/sql/planner/TestLogicalPlanner.java
 M presto-main/src/test/java/io/prestosql/sql/query/TestPrecomputedHashes.java
 M presto-tests/src/main/java/io/prestosql/tests/AbstractTestQueries.java

~~~

**Result 36**

~~~
exit code 0, 236.2s
[INFO] --- checkstyle:3.0.0:check (checkstyle) @ presto-root ---
[INFO] --- checkstyle:3.0.0:check (checkstyle) @ presto-spi ---
[INFO] --- checkstyle:3.0.0:check (checkstyle) @ presto-plugin-toolkit ---
[INFO] --- checkstyle:3.0.0:check (checkstyle) @ presto-client ---
[INFO] --- checkstyle:3.0.0:check (checkstyle) @ presto-parser ---
[INFO] --- checkstyle:3.0.0:check (checkstyle) @ presto-geospatial-toolkit ---
[INFO] --- checkstyle:3.0.0:check (checkstyle) @ presto-array ---
[INFO] --- checkstyle:3.0.0:check (checkstyle) @ presto-matching ---
[INFO] --- checkstyle:3.0.0:check (checkstyle) @ presto-memory-context ---
[INFO] --- checkstyle:3.0.0:check (checkstyle) @ presto-tpch ---
[INFO] --- checkstyle:3.0.0:check (checkstyle) @ presto-main ---
[INFO] Tests run: 723, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 188.465 s - in TestSuite
[INFO] Tests run: 723, Failures: 0, Errors: 0, Skipped: 0
[INFO] BUILD SUCCESS

~~~

**Solver note**

~~~
723 planner and query tests pass with checkstyle clean, but presto-tests can't build offline because jdbi3 and the MySQL connector jars are missing. I'm running the issue query against TPC-H from a scratch class outside the repo instead.


~~~

#### 37. create

~~~
{
 "path": "/tmp/scratch/IssueQuery.java",
 "content": "import com.google.common.collect.ImmutableMap;\nimport io.prestosql.Session;\nimport io.prestosql.plugin.tpch.TpchConnectorFactory;\nimport io.prestosql.testing.LocalQueryRunner;\n\nimport static io.prestosql.testing.TestingSession.testSessionBuilder;\n\npublic class IssueQuery\n{\n    public static void main(String[] args)\n    {\n        String sql = \"SELECT count(distinct(if(type='A', custkey, 0))), count(distinct(if(type='A', nationkey, 0))) from (\" +\n                \"(select custkey, nationkey, 'A' as type from tpch.tiny.customer group by custkey, nationkey) union all \" +\n                \"(select custkey, nationkey, 'B' as type from tpch.tiny.customer group by custkey, nationkey))\";\n        for (String optimize : new String[] {\"true\", \"false\"}) {\n            Session session = testSessionBuilder().setCatalog(\"tpch\").setSchema(\"tiny\")\n                    .setSystemProperty(\"optimize_hash_generation\", optimize).build();\n            try (LocalQueryRunner runner = new LocalQueryRunner(session)) {\n                runner.createCatalog(\"tpch\", new TpchConnectorFactory(1), ImmutableMap.of());\n                System.out.println(\"RESULT \" + optimize + \" \" + runner.execute(sql).getMaterializedRows());\n            }\n        }\n        System.exit(0);\n    }\n}\n"
}
~~~

**Result 37**

~~~
Created /tmp/scratch/IssueQuery.java.
~~~

#### 38. bash

~~~
{
 "command": "cd /testbed; mvn -o -X -pl presto-main -am test -DfailIfNoTests=false -Dtest=TestPrecomputedHashes > /tmp/scratch/mvn.log 2>&1\nCP=$(tac /tmp/scratch/mvn.log | grep -m1 -i \"test.classpath:\\|test(compact) classpath\\|test classpath:\" | cut -c1-200); echo \"$CP\"\npython3 - <<'E'\nimport re\nt=open('/tmp/scratch/mvn.log').read()\ni=t.rfind('test Classpath:'); i=i if i>=0 else t.lower().rfind('test classpath:')\nline=t[i:t.find('\\n',i)]\nps=re.findall(r'/\\S+?(?:\\.jar|classes)(?=[\\s:,\\]]|$)',line) or re.findall(r'^\\[DEBUG\\]\\s+(/\\S+(?:\\.jar|classes))$',t[i:],re.M)\nopen('/tmp/scratch/cp','w').write(':'.join(dict.fromkeys(ps))); print(len(ps))\nE\ncd /tmp/scratch && javac -cp \"$(cat cp)\" IssueQuery.java && java -cp \"$(cat cp):.\" IssueQuery 2>&1 | grep -v \"INFO\\|DEBUG\" | tail -15; cd /testbed; git status --short",
 "timeout_s": 1500
}
~~~

**Result 38**

~~~
exit code 0, 82.9s
[DEBUG] test(compact) classpath:  test-classes  classes  jts-core-1.15.0.jar  esri-geometry-api-2.2.2.jar  classes  fastutil-6.5.9.jar  commons-math3-3.6.1.jar  classes  classes  classes  okhttp-3.9.0
165
WARNING: An illegal reflective access operation has occurred
WARNING: Illegal reflective access by io.airlift.slice.JvmUtils (file:/root/.m2/repository/io/airlift/slice/0.36/slice-0.36.jar) to constructor java.nio.DirectByteBuffer(long,int,java.lang.Object)
WARNING: Please consider reporting this to the maintainers of io.airlift.slice.JvmUtils
WARNING: Use --illegal-access=warn to enable warnings of further illegal reflective access operations
WARNING: All illegal access operations will be denied in a future release
RESULT true [[1501, 25]]
RESULT false [[1501, 25]]
 M presto-main/src/main/java/io/prestosql/sql/planner/optimizations/HashGenerationOptimizer.java
 M presto-main/src/test/java/io/prestosql/sql/planner/TestLogicalPlanner.java
 M presto-main/src/test/java/io/prestosql/sql/query/TestPrecomputedHashes.java
 M presto-tests/src/main/java/io/prestosql/tests/AbstractTestQueries.java

~~~

**Assistant**

~~~
The query from the issue now plans and runs. It returns `(1501, 25)` on `tpch.tiny`, the same result with `optimize_hash_generation` on or off.

**Cause:** in the issue's second union branch, both `if(type='A', …, 0)` expressions become the same constant, so they end up as one symbol. When `HashGenerationOptimizer` translates the two requested hashes into that branch, they become the same hash. The code stored them in a map that allows only one original per translated hash, which caused the "Multiple entries with same key" error.

**Fix** (all in `HashGenerationOptimizer.java`):
- A translated hash now remembers every hash it came from, not just one.
- Several hashes can share one precomputed hash column. The old lookup would have rejected that too, so projections now register the shared column for each original hash.
- Where hash columns are dropped, a shared one is kept if any hash still needs it.
- Unnest passes a shared column through only once.

**Tests:**
- **`TestLogicalPlanner`:** the issue's query as a plan test, which failed with the exact error from the issue before the fix.
- **`TestPrecomputedHashes`:** result tests for distinct aggregations, windows, unnest, joins and duplicate projections, mostly over unions where one column feeds several outputs.
- **`AbstractTestQueries`:** the issue's query with its expected result.

All 723 planner and query tests in `presto-main` pass, including the new ones there, and checkstyle is clean.

**Not run:** `presto-tests` can't be built offline because some dependency jars are missing, so the new `AbstractTestQueries` case hasn't been compiled or run. I got the result above by running the same query through `LocalQueryRunner` in a small program outside the repo.
~~~

Session completed.
