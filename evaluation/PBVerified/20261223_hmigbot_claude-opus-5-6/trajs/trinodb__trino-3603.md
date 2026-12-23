# trinodb__trino-3603

Local evaluation result: resolved.

Submitted patch SHA-256: `9075de0d4cfee9d2006448a7420e1ae55f1be6188e4fea2861d851411f8358bb`

## Interrupted work before a clean restart

Discarded at a service interruption, before scoring. No patch from this workspace was selected.

Claude Code 2.1.355 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
cd /testbed; git log --oneline | head -3; git status --short | head; F=$(find . -name AddLocalExchanges.java); echo $F; sed -n 95,420p $F; git log --oneline -8 -- $F; grep -rln "AddLocalExchanges\|LocalExchange\|ROUND_ROBIN\|REPARTITION, LOCAL\|LOCAL, REPARTITION" --include=*.java . | grep test
~~~

#### 2. bash

~~~
cd /testbed; F=$(find . -name AddLocalExchanges.java); sed -n 420,1000p $F; cat $(find . -name StreamPreferredProperties.java) | sed -n 40,330p
~~~

**Result 1**

~~~
exit code 0, 1.6s
19abcb7dde Quote special row field names containing special characters
b1a2969882 Skip whitespace padded char data mapping test for Kudu
4d80836fb8 Verify data integrity in exchanges
./presto-main/src/main/java/io/prestosql/sql/planner/optimizations/AddLocalExchanges.java
import static java.util.stream.Collectors.toList;

public class AddLocalExchanges
        implements PlanOptimizer
{
    private final Metadata metadata;
    private final TypeAnalyzer typeAnalyzer;

    public AddLocalExchanges(Metadata metadata, TypeAnalyzer typeAnalyzer)
    {
        this.metadata = requireNonNull(metadata, "metadata is null");
        this.typeAnalyzer = requireNonNull(typeAnalyzer, "typeAnalyzer is null");
    }

    @Override
    public PlanNode optimize(PlanNode plan, Session session, TypeProvider types, SymbolAllocator symbolAllocator, PlanNodeIdAllocator idAllocator, WarningCollector warningCollector)
    {
        PlanWithProperties result = plan.accept(new Rewriter(symbolAllocator, idAllocator, session), any());
        return result.getNode();
    }

    private class Rewriter
            extends PlanVisitor<PlanWithProperties, StreamPreferredProperties>
    {
        private final PlanNodeIdAllocator idAllocator;
        private final Session session;
        private final TypeProvider types;

        public Rewriter(SymbolAllocator symbolAllocator, PlanNodeIdAllocator idAllocator, Session session)
        {
            this.types = symbolAllocator.getTypes();
            this.idAllocator = idAllocator;
            this.session = session;
        }

        @Override
        protected PlanWithProperties visitPlan(PlanNode node, StreamPreferredProperties parentPreferences)
        {
            return planAndEnforceChildren(
                    node,
                    parentPreferences.withoutPreference().withDefaultParallelism(session),
                    parentPreferences.withDefaultParallelism(session));
        }

        @Override
        public PlanWithProperties visitApply(ApplyNode node, StreamPreferredProperties parentPreferences)
        {
            throw new IllegalStateException("Unexpected node: " + node.getClass().getName());
        }

        @Override
        public PlanWithProperties visitCorrelatedJoin(CorrelatedJoinNode node, StreamPreferredProperties parentPreferences)
        {
            throw new IllegalStateException("Unexpected node: " + node.getClass().getName());
        }

        @Override
        public PlanWithProperties visitOutput(OutputNode node, StreamPreferredProperties parentPreferences)
        {
            return planAndEnforceChildren(
                    node,
                    any().withOrderSensitivity(),
                    any().withOrderSensitivity());
        }

        @Override
        public PlanWithProperties visitExplainAnalyze(ExplainAnalyzeNode node, StreamPreferredProperties parentPreferences)
        {
            // Although explain analyze discards all output, we want to maintain the behavior
            // of a normal output node, so declare the node to be order sensitive
            return planAndEnforceChildren(
                    node,
                    singleStream().withOrderSensitivity(),
                    singleStream().withOrderSensitivity());
        }

        //
        // Nodes that always require a single stream
        //

        @Override
        public PlanWithProperties visitSort(SortNode node, StreamPreferredProperties parentPreferences)
        {
            if (isDistributedSortEnabled(session)) {
                PlanWithProperties sortPlan = planAndEnforceChildren(node, fixedParallelism(), fixedParallelism());

                if (!sortPlan.getProperties().isSingleStream()) {
                    return deriveProperties(
                            mergingExchange(
                                    idAllocator.getNextId(),
                                    LOCAL,
                                    sortPlan.getNode(),
                                    node.getOrderingScheme()),
                            sortPlan.getProperties());
                }

                return sortPlan;
            }
            // sort requires that all data be in one stream
            // this node changes the input organization completely, so we do not pass through parent preferences
            return planAndEnforceChildren(node, singleStream(), defaultParallelism(session));
        }

        @Override
        public PlanWithProperties visitStatisticsWriterNode(StatisticsWriterNode node, StreamPreferredProperties context)
        {
            // analyze finish requires that all data be in one stream
            // this node changes the input organization completely, so we do not pass through parent preferences
            return planAndEnforceChildren(node, singleStream(), defaultParallelism(session));
        }

        @Override
        public PlanWithProperties visitTableFinish(TableFinishNode node, StreamPreferredProperties parentPreferences)
        {
            // table commit requires that all data be in one stream
            // this node changes the input organization completely, so we do not pass through parent preferences
            return planAndEnforceChildren(node, singleStream(), defaultParallelism(session));
        }

        @Override
        public PlanWithProperties visitTopN(TopNNode node, StreamPreferredProperties parentPreferences)
        {
            if (node.getStep() == TopNNode.Step.PARTIAL) {
                return planAndEnforceChildren(
                        node,
                        parentPreferences.withoutPreference().withDefaultParallelism(session),
                        parentPreferences.withDefaultParallelism(session));
            }

            // final topN requires that all data be in one stream
            // also, a final changes the input organization completely, so we do not pass through parent preferences
            return planAndEnforceChildren(

...[497 characters omitted]...
      node,
                        parentPreferences.withoutPreference().withDefaultParallelism(session),
                        parentPreferences.withDefaultParallelism(session));
            }

            // final limit requires that all data be in one stream
            // also, a final changes the input organization completely, so we do not pass through parent preferences
            return planAndEnforceChildren(
                    node,
                    singleStream(),
                    defaultParallelism(session));
        }

        @Override
        public PlanWithProperties visitDistinctLimit(DistinctLimitNode node, StreamPreferredProperties parentPreferences)
        {
            // final limit requires that all data be in one stream
            StreamPreferredProperties requiredProperties;
            StreamPreferredProperties preferredProperties;
            if (node.isPartial()) {
                requiredProperties = parentPreferences.withoutPreference().withDefaultParallelism(session);
                preferredProperties = parentPreferences.withDefaultParallelism(session);
            }
            else {
                // a final changes the input organization completely, so we do not pass through parent preferences
                requiredProperties = singleStream();
                preferredProperties = defaultParallelism(session);
            }

            return planAndEnforceChildren(node, requiredProperties, preferredProperties);
        }

        @Override
        public PlanWithProperties visitEnforceSingleRow(EnforceSingleRowNode node, StreamPreferredProperties parentPreferences)
        {
            return planAndEnforceChildren(node, singleStream(), defaultParallelism(session));
        }

        //
        // Nodes that require parallel streams to be partitioned
        //

        @Override
        public PlanWithProperties visitAggregation(AggregationNode node, StreamPreferredProperties parentPreferences)
        {
            checkState(node.getStep() == AggregationNode.Step.SINGLE, "step of aggregation is expected to be SINGLE, but it is %s", node.getStep());

            if (node.hasSingleNodeExecutionPreference(metadata)) {
                return planAndEnforceChildren(node, singleStream(), defaultParallelism(session));
            }

            List<Symbol> groupingKeys = node.getGroupingKeys();
            if (node.hasDefaultOutput()) {
                checkState(node.isDecomposable(metadata));

                // Put fixed local exchange directly below final aggregation to ensure that final and partial aggregations are separated by exchange (in a local runner mode)
                // This is required so that default outputs from multiple instances of partial aggregations are passed to a single final aggregation.
                PlanWithProperties child = planAndEnforce(node.getSource(), any(), defaultParallelism(session));
                PlanWithProperties exchange = deriveProperties(
                        partitionedExchange(
                                idAllocator.getNextId(),
                                LOCAL,
                                child.getNode(),
                                groupingKeys,
                                Optional.empty()),
                        child.getProperties());
                return rebaseAndDeriveProperties(node, ImmutableList.of(exchange));
            }

            StreamPreferredProperties childRequirements = parentPreferences
                    .constrainTo(node.getSource().getOutputSymbols())
                    .withDefaultParallelism(session)
                    .withPartitioning(groupingKeys);

            PlanWithProperties child = planAndEnforce(node.getSource(), childRequirements, childRequirements);

            List<Symbol> preGroupedSymbols = ImmutableList.of();
            if (!LocalProperties.match(child.getProperties().getLocalProperties(), LocalProperties.grouped(groupingKeys)).get(0).isPresent()) {
                // !isPresent() indicates the property was satisfied completely
                preGroupedSymbols = groupingKeys;
            }

            AggregationNode result = new AggregationNode(
                    node.getId(),
                    child.getNode(),
                    node.getAggregations(),
                    node.getGroupingSets(),
                    preGroupedSymbols,
                    node.getStep(),
                    node.getHashSymbol(),
                    node.getGroupIdSymbol());

            return deriveProperties(result, child.getProperties());
        }

        @Override
        public PlanWithProperties visitWindow(WindowNode node, StreamPreferredProperties parentPreferences)
        {
            StreamPreferredProperties childRequirements = parentPreferences
                    .constrainTo(node.getSource().getOutputSymbols())
                    .withDefaultParallelism(session)
                    .withPartitioning(node.getPartitionBy());

            PlanWithProperties child = planAndEnforce(node.getSource(), childRequirements, childRequirements);

            List<LocalProperty<Symbol>> desiredProperties = new ArrayList<>();
            if (!node.getPartitionBy().isEmpty()) {
                desiredProperties.add(new GroupingProperty<>(node.getPartitionBy()));
            }
            node.getOrderingScheme().ifPresent(orderingScheme ->
                    orderingScheme.getOrderBy().stream()
                            .map(symbol -> new SortingProperty<>(symbol, orderingScheme.getOrdering(symbol)))
                            .forEach(desiredProperties::add));
            Iterator<Optional<LocalProperty<Symbol>>> matchIterator = LocalProperties.match(child.getProperties().getLocalProperties(), desiredProperties).iterator();

            Set<Symbol> prePartitionedInputs = ImmutableSet.of();
            if (!node.getPartitionBy().isEmpty()) {
                Optional<LocalProperty<Symbol>> groupingRequirement = matchIterator.next();
                Set<Symbol> unPartitionedInputs = groupingRequirement.map(LocalProperty::getColumns).orElse(ImmutableSet.of());
                prePartitionedInputs = node.getPartitionBy().stream()
                        .filter(symbol -> !unPartitionedInputs.contains(symbol))
                        .collect(toImmutableSet());
            }

            int preSortedOrderPrefix = 0;
            if (prePartitionedInputs.equals(ImmutableSet.copyOf(node.getPartitionBy()))) {
                while (matchIterator.hasNext() && !matchIterator.next().isPresent()) {
                    preSortedOrderPrefix++;
                }
            }

            WindowNode result = new WindowNode(
                    node.getId(),
                    child.getNode(),
                    node.getSpecification(),
                    node.getWindowFunctions(),
                    node.getHashSymbol(),
                    prePartitionedInputs,
                    preSortedOrderPrefix);

            return deriveProperties(result, child.getProperties());
        }

        @Override
        public PlanWithProperties visitMarkDistinct(MarkDistinctNode node, StreamPreferredProperties parentPreferences)
        {
            // mark distinct requires that all data partitioned
            StreamPreferredProperties childRequirements = parentPreferences
                    .constrainTo(node.getSource().getOutputSymbols())
                    .withDefaultParallelism(session)
                    .withPartitioning(node.getDistinctSymbols());

            PlanWithProperties child = planAndEnforce(node.getSource(), childRequirements, childRequirements);

            MarkDistinctNode result = new MarkDistinctNode(
                    node.getId(),
                    child.getNode(),
                    node.getMarkerSymbol(),
                    pruneMarkDistinctSymbols(node, child.getProperties().getLocalProperties()),
                    node.getHashSymbol());

            return deriveProperties(result, child.getProperties());
        }

        /**
         * Prune redundant distinct symbols to reduce CPU cost of hashing corresponding values and amount of memory
         * needed to store all the distinct values.
         * <p>
         * Consider the following plan,
         * <pre>
         *  - MarkDistinctNode (unique, c1, c2)
         *      - Join
         *          - AssignUniqueId (unique)
         *              - probe (c1, c2)
         *          - build
         * </pre>
         * In this case MarkDistinctNode (unique, c1, c2) is equivalent to MarkDistinctNode (unique),
         * because if two rows match on `unique`, they must match on `c1` and `c2` as well.
         * <p>
         * More generally, any distinct symbol that is functionally dependent on a subset of
052214ec4b Support order sensitivity in RowNumberNode
e3615c1e5e Compare enums with ==
b8e4e3f035 Allow connectors to specify evenly partitioning for create or insert
76abeb34bd Don't use fixed hash local exchange for single stream table writers
3844df5d97 Update wording
5ab3e1397c Rename LateralJoin to CorrelatedJoin
c0049cf2f7 Make FunctionRegistry an internal detail of Metadata
5e218edd93 Implement FETCH FIRST WITH TIES in Analyzer and Planner
./presto-main/src/test/java/io/prestosql/operator/exchange/TestLocalExchange.java
./presto-main/src/test/java/io/prestosql/operator/TestHashJoinOperator.java
./presto-main/src/test/java/io/prestosql/execution/TestTaskManagerConfig.java
./presto-main/src/test/java/io/prestosql/sql/query/TestSubqueries.java
./presto-main/src/test/java/io/prestosql/sql/planner/optimizations/TestAddExchangesPlans.java
./presto-main/src/test/java/io/prestosql/sql/planner/TestInsert.java
./presto-main/src/test/java/io/prestosql/sql/planner/iterative/rule/TestAddIntermediateAggregations.java
./presto-main/src/test/java/io/prestosql/sql/planner/TestLogicalPlanner.java
./presto-tests/src/test/java/io/prestosql/execution/TestEventListener.java

~~~

**Result 2**

~~~
exit code 0, 0.2s
         * More generally, any distinct symbol that is functionally dependent on a subset of
         * other distinct symbols can be dropped.
         * <p>
         * Ideally, this logic would be encapsulated in a separate rule, but currently no rule other
         * than AddLocalExchanges can reason about local properties.
         */
        private List<Symbol> pruneMarkDistinctSymbols(MarkDistinctNode node, List<LocalProperty<Symbol>> localProperties)
        {
            if (localProperties.isEmpty()) {
                return node.getDistinctSymbols();
            }

            // Identify functional dependencies between distinct symbols: in the list of local properties any constant
            // symbol is functionally dependent on the set of symbols that appears earlier.
            ImmutableSet.Builder<Symbol> redundantSymbolsBuilder = ImmutableSet.builder();
            for (LocalProperty<Symbol> property : localProperties) {
                if (property instanceof ConstantProperty) {
                    redundantSymbolsBuilder.add(((ConstantProperty<Symbol>) property).getColumn());
                }
                else if (!node.getDistinctSymbols().containsAll(property.getColumns())) {
                    // Ran into a non-distinct symbol. There will be no more symbols that are functionally dependent on distinct symbols exclusively.
                    break;
                }
            }

            Set<Symbol> redundantSymbols = redundantSymbolsBuilder.build();
            List<Symbol> remainingSymbols = node.getDistinctSymbols().stream()
                    .filter(symbol -> !redundantSymbols.contains(symbol))
                    .collect(toImmutableList());
            if (remainingSymbols.isEmpty()) {
                // This happens when all distinct symbols are constants.
                // In that case, keep the first symbol (don't drop them all).
                return ImmutableList.of(node.getDistinctSymbols().get(0));
            }
            return remainingSymbols;
        }

        @Override
        public PlanWithProperties visitRowNumber(RowNumberNode node, StreamPreferredProperties parentPreferences)
        {
            StreamPreferredProperties requiredProperties;
            if (node.isOrderSensitive()) {
                // for an order sensitive RowNumberNode pass the orderSensitive context
                verify(node.getPartitionBy().isEmpty(), "unexpected partitioning");
                requiredProperties = singleStream().withOrderSensitivity();
            }
            else {
                requiredProperties = parentPreferences.withDefaultParallelism(session).withPartitioning(node.getPartitionBy());
            }
            return planAndEnforceChildren(node, requiredProperties, requiredProperties);
        }

        @Override
        public PlanWithProperties visitTopNRowNumber(TopNRowNumberNode node, StreamPreferredProperties parentPreferences)
        {
            StreamPreferredProperties requiredProperties = parentPreferences.withDefaultParallelism(session);

            // final topN row number requires that all data be partitioned
            if (!node.isPartial()) {
                requiredProperties = requiredProperties.withPartitioning(node.getPartitionBy());
            }

            return planAndEnforceChildren(node, requiredProperties, requiredProperties);
        }

        //
        // Table Writer
        //

        @Override
        public PlanWithProperties visitTableWriter(TableWriterNode node, StreamPreferredProperties parentPreferences)
        {
            StreamPreferredProperties requiredProperties;
            StreamPreferredProperties preferredProperties;
            // TODO: add support for arbitrary partitioning in local exchanges
            if (getTaskWriterCount(session) > 1) {
                boolean hasFixedHashDistribution = node.getPartitioningScheme()
                        .map(scheme -> scheme.getPartitioning().getHandle())
                        .filter(isEqual(FIXED_HASH_DISTRIBUTION))
                        .isPresent();
                if (!node.getPartitioningScheme().isPresent()) {
                    requiredProperties = fixedParallelism();
                    preferredProperties = fixedParallelism();
                }
                else if (hasFixedHashDistribution) {
                    requiredProperties = exactlyPartitionedOn(node.getPartitioningScheme().get().getPartitioning().getColumns());
                    preferredProperties = requiredProperties;
                }
                else {
                    requiredProperties = singleStream();
                    preferredProperties = defaultParallelism(session);
                }
            }
            else {
                requiredProperties = singleStream();
                preferredProperties = defaultParallelism(session);
            }
            return planAndEnforceChildren(node, requiredProperties, preferredProperties);
        }

        //
        // Exchanges
        //

        @Override
        public PlanWithProperties visitExchange(ExchangeNode node, StreamPreferredProperties parentPreferences)
        {
            checkArgument(node.getScope() != LOCAL, "AddLocalExchanges cannot process a plan containing a local exchange");
            // this node changes the input organization completely, so we do not pass through parent preferences
            if (node.getOrderingScheme().isPresent()) {
                return planAndEnforceChildren(
                        node,
                        any().withOrderSensitivity(),
                        any().withOrderSensitivity());
            }
            return planAndEnforceChildren(node, any(), defaultParallelism(session));
        }

        @Override
        public PlanWithProperties visitUnion(UnionNode node, StreamPreferredProperties preferredProperties)
        {
            // Union is replaced with an exchange which does not retain streaming properti
...[11308 characters omitted]...
ies::getProperties)
                    .collect(toImmutableList());

            return deriveProperties(result, inputProperties);
        }

        private PlanWithProperties deriveProperties(PlanNode result, StreamProperties inputProperties)
        {
            return new PlanWithProperties(result, StreamPropertyDerivations.deriveProperties(result, inputProperties, metadata, session, types, typeAnalyzer));
        }

        private PlanWithProperties deriveProperties(PlanNode result, List<StreamProperties> inputProperties)
        {
            return new PlanWithProperties(result, StreamPropertyDerivations.deriveProperties(result, inputProperties, metadata, session, types, typeAnalyzer));
        }
    }

    private static class PlanWithProperties
    {
        private final PlanNode node;
        private final StreamProperties properties;

        public PlanWithProperties(PlanNode node, StreamProperties properties)
        {
            this.node = requireNonNull(node, "node is null");
            this.properties = requireNonNull(properties, "StreamProperties is null");
        }

        public PlanNode getNode()
        {
            return node;
        }

        public StreamProperties getProperties()
        {
            return properties;
        }
    }
}
public class StreamPreferredProperties
{
    private final Optional<StreamDistribution> distribution;

    private final boolean exactColumnOrder;
    private final Optional<List<Symbol>> partitioningColumns; // if missing => any partitioning scheme is acceptable

    private final boolean orderSensitive;

    private StreamPreferredProperties(Optional<StreamDistribution> distribution, Optional<? extends Iterable<Symbol>> partitioningColumns, boolean orderSensitive)
    {
        this(distribution, false, partitioningColumns, orderSensitive);
    }

    private StreamPreferredProperties(
            Optional<StreamDistribution> distribution,
            boolean exactColumnOrder,
            Optional<? extends Iterable<Symbol>> partitioningColumns,
            boolean orderSensitive)
    {
        this.distribution = requireNonNull(distribution, "distribution is null");
        this.partitioningColumns = requireNonNull(partitioningColumns, "partitioningColumns is null").map(ImmutableList::copyOf);
        this.exactColumnOrder = exactColumnOrder;
        this.orderSensitive = orderSensitive;

        checkArgument(!orderSensitive || !partitioningColumns.isPresent(), "An order sensitive context cannot prefer partitioning");
    }

    public static StreamPreferredProperties any()
    {
        return new StreamPreferredProperties(Optional.empty(), Optional.empty(), false);
    }

    public static StreamPreferredProperties singleStream()
    {
        return new StreamPreferredProperties(Optional.of(SINGLE), Optional.empty(), false);
    }

    public static StreamPreferredProperties fixedParallelism()
    {
        return new StreamPreferredProperties(Optional.of(FIXED), Optional.empty(), false);
    }

    public static StreamPreferredProperties defaultParallelism(Session session)
    {
        if (getTaskConcurrency(session) > 1 && !preferStreamingOperators(session)) {
            return new StreamPreferredProperties(Optional.of(MULTIPLE), Optional.empty(), false);
        }
        return any();
    }

    public StreamPreferredProperties withParallelism()
    {
        // do not override an existing parallel preference
        if (isParallelPreferred()) {
            return this;
        }
        return new StreamPreferredProperties(Optional.of(MULTIPLE), Optional.empty(), orderSensitive);
    }

    public StreamPreferredProperties withFixedParallelism()
    {
        if (distribution.isPresent() && distribution.get() == FIXED) {
            return this;
        }
        return fixedParallelism();
    }

    public static StreamPreferredProperties exactlyPartitionedOn(Collection<Symbol> partitionSymbols)
    {
        if (partitionSymbols.isEmpty()) {
            return singleStream();
        }

        // this must be the exact partitioning symbols, in the exact order
        return new StreamPreferredProperties(Optional.of(FIXED), true, Optional.of(ImmutableList.copyOf(partitionSymbols)), false);
    }

    public StreamPreferredProperties withoutPreference()
    {
        return new StreamPreferredProperties(Optional.empty(), Optional.empty(), orderSensitive);
    }

    public StreamPreferredProperties withPartitioning(Collection<Symbol> partitionSymbols)
    {
        if (partitionSymbols.isEmpty()) {
            return singleStream();
        }

        Iterable<Symbol> desiredPartitioning = partitionSymbols;
        if (partitioningColumns.isPresent()) {
            if (exactColumnOrder) {
                if (partitioningColumns.get().equals(desiredPartitioning)) {
                    return this;
                }
            }
            else {
                // If there are common columns between our requirements and the desired partitionSymbols, both can be satisfied in one shot
                Set<Symbol> common = Sets.intersection(ImmutableSet.copyOf(desiredPartitioning), ImmutableSet.copyOf(partitioningColumns.get()));

                // If we find common partitioning columns, use them, else use child's partitioning columns
                if (!common.isEmpty()) {
                    desiredPartitioning = common;
                }
            }
        }

        return new StreamPreferredProperties(distribution, Optional.of(desiredPartitioning), false);
    }

    public StreamPreferredProperties withDefaultParallelism(Session session)
    {
        if (getTaskConcurrency(session) > 1 && !preferStreamingOperators(session)) {
            return withParallelism();
        }
        return this;
    }

    public boolean isSatisfiedBy(StreamProperties actualProperties)
    {
        // is there a specific preference
        if (!distribution.isPresent() && !partitioningColumns.isPresent()) {
            return true;
        }

        if (isOrderSensitive() && actualProperties.isOrdered()) {
            // ordered is required to be a single stream, so in this ordered case SINGLE is
            // considered satisfactory for MULTIPLE and FIXED
            return true;
        }

        if (distribution.isPresent()) {
            StreamDistribution actualDistribution = actualProperties.getDistribution();
            if (distribution.get() == SINGLE && actualDistribution != SINGLE) {
                return false;
            }
            else if (distribution.get() == FIXED && actualDistribution != FIXED) {
                return false;
            }
            else if (distribution.get() == MULTIPLE && actualDistribution != FIXED && actualDistribution != MULTIPLE) {
                return false;
            }
        }
        else if (actualProperties.getDistribution() == SINGLE) {
            // when there is no explicit distribution preference, SINGLE satisfies everything
            return true;
        }

        // is there a preference for a specific partitioning scheme?
        if (partitioningColumns.isPresent()) {
            if (exactColumnOrder) {
                return actualProperties.isExactlyPartitionedOn(partitioningColumns.get());
            }
            return actualProperties.isPartitionedOn(partitioningColumns.get());
        }

        return true;
    }

    public boolean isSingleStreamPreferred()
    {
        return distribution.isPresent() && distribution.get() == SINGLE;
    }

    public boolean isParallelPreferred()
    {
        return distribution.isPresent() && distribution.get() != SINGLE;
    }

    public Optional<List<Symbol>> getPartitioningColumns()
    {
        return partitioningColumns;
    }

    public boolean isOrderSensitive()
    {
        return orderSensitive;
    }

    public StreamPreferredProperties translate(Function<Symbol, Optional<Symbol>> translator)
    {
        return new StreamPreferredProperties(
                distribution,
                partitioningColumns.flatMap(partitioning -> translateSymbols(partitioning, translator)),
                orderSensitive);
    }

    private static Optional<List<Symbol>> translateSymbols(Iterable<Symbol> partitioning, Function<Symbol, Optional<Symbol>> translator)
    {
        ImmutableList.Builder<Symbol> newPartitioningColumns = ImmutableList.builder();
        for (Symbol partitioningColumn : partitioning) {
            Optional<Symbol> translated = translator.apply(partitioningColumn);
            if (!translated.isPresent()) {
                return Optional.empty();
            }
            newPartitioningColumns.add(translated.get());
        }
        return Optional.of(newPartitioningColumns.build());
    }

    @Override
    public String toString()
    {
        return toStringHelper(this)
                .add("distribution", distribution.orElse(null))
                .add("partitioningColumns", partitioningColumns.orElse(null))
                .omitNullValues()
                .toString();
    }

    public StreamPreferredProperties withOrderSensitivity()
    {
        return new StreamPreferredProperties(distribution, false, Optional.empty(), true);
    }

    public StreamPreferredProperties constrainTo(Iterable<Symbol> symbols)
    {
        if (!partitioningColumns.isPresent()) {
            return this;
        }

        ImmutableSet<Symbol> availableSymbols = ImmutableSet.copyOf(symbols);
        if (exactColumnOrder) {
            if (availableSymbols.containsAll(partitioningColumns.get())) {
                return this;
            }
            return any();
        }

        List<Symbol> common = partitioningColumns.get().stream()
                .filter(availableSymbols::contains)
                .collect(toImmutableList());
        if (common.isEmpty()) {
            return any();
        }
        return new StreamPreferredProperties(distribution, Optional.of(common), false);
    }
}

~~~

#### 3. bash

~~~
cd /testbed; F=$(find . -name AddLocalExchanges.java); grep -n "Helpers\|planAndEnforce(\|visitUnion" $F; awk '/visitUnion/{p=1} p' $F | sed -n 1,70p; sed -n 14,95p $F
~~~

**Result 3**

~~~
exit code 0, 0.3s
298:                PlanWithProperties child = planAndEnforce(node.getSource(), any(), defaultParallelism(session));
315:            PlanWithProperties child = planAndEnforce(node.getSource(), childRequirements, childRequirements);
344:            PlanWithProperties child = planAndEnforce(node.getSource(), childRequirements, childRequirements);
393:            PlanWithProperties child = planAndEnforce(node.getSource(), childRequirements, childRequirements);
539:        public PlanWithProperties visitUnion(UnionNode node, StreamPreferredProperties preferredProperties)
608:            PlanWithProperties probe = planAndEnforce(
634:            PlanWithProperties build = planAndEnforce(node.getRight(), buildPreference, buildPreference);
642:            PlanWithProperties source = planAndEnforce(
648:            PlanWithProperties filteringSource = planAndEnforce(node.getFilteringSource(), singleStream(), singleStream());
656:            PlanWithProperties probe = planAndEnforce(
662:            PlanWithProperties build = planAndEnforce(node.getRight(), singleStream(), singleStream());
670:            PlanWithProperties probe = planAndEnforce(
684:        // Helpers
692:                    .map(source -> planAndEnforce(
701:        private PlanWithProperties planAndEnforce(PlanNode node, StreamPreferredProperties requiredProperties, StreamPreferredProperties preferredProperties)
        public PlanWithProperties visitUnion(UnionNode node, StreamPreferredProperties preferredProperties)
        {
            // Union is replaced with an exchange which does not retain streaming properties from the children
            List<PlanWithProperties> sourcesWithProperties = node.getSources().stream()
                    .map(source -> source.accept(this, defaultParallelism(session)))
                    .collect(toImmutableList());

            List<PlanNode> sources = sourcesWithProperties.stream()
                    .map(PlanWithProperties::getNode)
                    .collect(toImmutableList());

            List<StreamProperties> inputProperties = sourcesWithProperties.stream()
                    .map(PlanWithProperties::getProperties)
                    .collect(toImmutableList());

            List<List<Symbol>> inputLayouts = new ArrayList<>(sources.size());
            for (int i = 0; i < sources.size(); i++) {
                inputLayouts.add(node.sourceOutputLayout(i));
            }

            if (preferredProperties.isSingleStreamPreferred()) {
                ExchangeNode exchangeNode = new ExchangeNode(
                        idAllocator.getNextId(),
                        GATHER,
                        LOCAL,
                        new PartitioningScheme(Partitioning.create(SINGLE_DISTRIBUTION, ImmutableList.of()), node.getOutputSymbols()),
                        sources,
                        inputLayouts,
                        Optional.empty());
                return deriveProperties(exchangeNode, inputProperties);
            }

            Optional<List<Symbol>> preferredPartitionColumns = preferredProperties.getPartitioningColumns();
            if (preferredPartitionColumns.isPresent()) {
                ExchangeNode exchangeNode = new ExchangeNode(
                        idAllocator.getNextId(),
                        REPARTITION,
                        LOCAL,
                        new PartitioningScheme(
                                Partitioning.create(FIXED_HASH_DISTRIBUTION, preferredPartitionColumns.get()),
                                node.getOutputSymbols(),
                                Optional.empty()),
                        sources,
                        inputLayouts,
                        Optional.empty());
                return deriveProperties(exchangeNode, inputProperties);
            }

            // multiple streams preferred
            ExchangeNode result = new ExchangeNode(
                    idAllocator.getNextId(),
                    REPARTITION,
                    LOCAL,
                    new PartitioningScheme(Partitioning.create(FIXED_ARBITRARY_DISTRIBUTION, ImmutableList.of()), node.getOutputSymbols()),
                    sources,
                    inputLayouts,
                    Optional.empty());
            ExchangeNode exchangeNode = result;

            return deriveProperties(exchangeNode, inputProperties);
        }

        //
        // Joins
        //

        @Override
        public PlanWithProperties visitJoin(JoinNode node, StreamPreferredProperties parentPreferences)
        {
            PlanWithProperties probe = planAndEnforce(
package io.prestosql.sql.planner.optimizations;

import com.google.common.collect.ImmutableList;
import com.google.common.collect.ImmutableSet;
import com.google.common.collect.Lists;
import io.prestosql.Session;
import io.prestosql.execution.warnings.WarningCollector;
import io.prestosql.metadata.Metadata;
import io.prestosql.spi.connector.ConstantProperty;
import io.prestosql.spi.connector.GroupingProperty;
import io.prestosql.spi.connector.LocalProperty;
import io.prestosql.spi.connector.SortingProperty;
import io.prestosql.sql.planner.Partitioning;
import io.prestosql.sql.planner.PartitioningScheme;
import io.prestosql.sql.planner.PlanNodeIdAllocator;
import io.prestosql.sql.planner.Symbol;
import io.prestosql.sql.planner.SymbolAllocator;
import io.prestosql.sql.planner.TypeAnalyzer;
import io.prestosql.sql.planner.TypeProvider;
import io.prestosql.sql.planner.optimizations.StreamPropertyDerivations.StreamProperties;
import io.prestosql.sql.planner.plan.AggregationNode;
import io.prestosql.sql.planner.plan.ApplyNode;
import io.prestosql.sql.planner.plan.CorrelatedJoinNode;
import io.prestosql.sql.planner.plan.DistinctLimitNode;
import io.prestosql.sql.planner.plan.EnforceSingleRowNode;
import io.prestosql.sql.planner.plan.ExchangeNode;
import io.prestosql.sql.planner.plan.ExplainAnalyzeNode;
import io.prestosql.sql.planner.plan.IndexJoinNode;
import io.prestosql.sql.planner.plan.JoinNode;
import io.prestosql.sql.planner.plan.LimitNode;
import io.prestosql.sql.planner.plan.MarkDistinctNode;
import io.prestosql.sql.planner.plan.OutputNode;
import io.prestosql.sql.planner.plan.PlanNode;
import io.prestosql.sql.planner.plan.PlanVisitor;
import io.prestosql.sql.planner.plan.RowNumberNode;
import io.prestosql.sql.planner.plan.SemiJoinNode;
import io.prestosql.sql.planner.plan.SortNode;
import io.prestosql.sql.planner.plan.SpatialJoinNode;
import io.prestosql.sql.planner.plan.StatisticsWriterNode;
import io.prestosql.sql.planner.plan.TableFinishNode;
import io.prestosql.sql.planner.plan.TableWriterNode;
import io.prestosql.sql.planner.plan.TopNNode;
import io.prestosql.sql.planner.plan.TopNRowNumberNode;
import io.prestosql.sql.planner.plan.UnionNode;
import io.prestosql.sql.planner.plan.WindowNode;

import java.util.ArrayList;
import java.util.Iterator;
import java.util.List;
import java.util.Optional;
import java.util.Set;

import static com.google.common.base.Preconditions.checkArgument;
import static com.google.common.base.Preconditions.checkState;
import static com.google.common.base.Verify.verify;
import static com.google.common.collect.ImmutableList.toImmutableList;
import static com.google.common.collect.ImmutableSet.toImmutableSet;
import static io.prestosql.SystemSessionProperties.getTaskConcurrency;
import static io.prestosql.SystemSessionProperties.getTaskWriterCount;
import static io.prestosql.SystemSessionProperties.isDistributedSortEnabled;
import static io.prestosql.SystemSessionProperties.isSpillEnabled;
import static io.prestosql.sql.planner.SystemPartitioningHandle.FIXED_ARBITRARY_DISTRIBUTION;
import static io.prestosql.sql.planner.SystemPartitioningHandle.FIXED_HASH_DISTRIBUTION;
import static io.prestosql.sql.planner.SystemPartitioningHandle.SINGLE_DISTRIBUTION;
import static io.prestosql.sql.planner.optimizations.StreamPreferredProperties.any;
import static io.prestosql.sql.planner.optimizations.StreamPreferredProperties.defaultParallelism;
import static io.prestosql.sql.planner.optimizations.StreamPreferredProperties.exactlyPartitionedOn;
import static io.prestosql.sql.planner.optimizations.StreamPreferredProperties.fixedParallelism;
import static io.prestosql.sql.planner.optimizations.StreamPreferredProperties.singleStream;
import static io.prestosql.sql.planner.optimizations.StreamPropertyDerivations.StreamProperties.StreamDistribution.FIXED;
import static io.prestosql.sql.planner.optimizations.StreamPropertyDerivations.StreamProperties.StreamDistribution.SINGLE;
import static io.prestosql.sql.planner.optimizations.StreamPropertyDerivations.derivePropertiesRecursively;
import static io.prestosql.sql.planner.plan.ChildReplacer.replaceChildren;
import static io.prestosql.sql.planner.plan.ExchangeNode.Scope.LOCAL;
import static io.prestosql.sql.planner.plan.ExchangeNode.Type.GATHER;
import static io.prestosql.sql.planner.plan.ExchangeNode.Type.REPARTITION;
import static io.prestosql.sql.planner.plan.ExchangeNode.gatheringExchange;
import static io.prestosql.sql.planner.plan.ExchangeNode.mergingExchange;
import static io.prestosql.sql.planner.plan.ExchangeNode.partitionedExchange;
import static java.util.Objects.requireNonNull;
import static java.util.function.Predicate.isEqual;
import static java.util.stream.Collectors.toList;

~~~

#### 4. bash

~~~
cd /testbed; F=$(find . -name AddLocalExchanges.java); awk '/private PlanWithProperties planAndEnforceChildren/{p=1} p' $F | sed -n 1,150p; D=$(find . -name StreamPropertyDerivations.java); grep -n "visitProject" -A45 $D
~~~

**Result 4**

~~~
exit code 0, 0.3s
        private PlanWithProperties planAndEnforceChildren(PlanNode node, StreamPreferredProperties requiredProperties, StreamPreferredProperties preferredProperties)
        {
            // plan and enforce each child, but strip any requirement not in terms of symbols produced from the child
            // Note: this assumes the child uses the same symbols as the parent
            List<PlanWithProperties> children = node.getSources().stream()
                    .map(source -> planAndEnforce(
                            source,
                            requiredProperties.constrainTo(source.getOutputSymbols()),
                            preferredProperties.constrainTo(source.getOutputSymbols())))
                    .collect(toImmutableList());

            return rebaseAndDeriveProperties(node, children);
        }

        private PlanWithProperties planAndEnforce(PlanNode node, StreamPreferredProperties requiredProperties, StreamPreferredProperties preferredProperties)
        {
            // verify properties are in terms of symbols produced by the node
            List<Symbol> outputSymbols = node.getOutputSymbols();
            checkArgument(requiredProperties.getPartitioningColumns().map(outputSymbols::containsAll).orElse(true));
            checkArgument(preferredProperties.getPartitioningColumns().map(outputSymbols::containsAll).orElse(true));

            // plan the node using the preferred properties
            PlanWithProperties result = node.accept(this, preferredProperties);

            // enforce the required properties
            result = enforce(result, requiredProperties);

            checkState(requiredProperties.isSatisfiedBy(result.getProperties()), "required properties not enforced");
            return result;
        }

        private PlanWithProperties enforce(PlanWithProperties planWithProperties, StreamPreferredProperties requiredProperties)
        {
            if (requiredProperties.isSatisfiedBy(planWithProperties.getProperties())) {
                return planWithProperties;
            }

            if (requiredProperties.isSingleStreamPreferred()) {
                ExchangeNode exchangeNode = gatheringExchange(idAllocator.getNextId(), LOCAL, planWithProperties.getNode());
                return deriveProperties(exchangeNode, planWithProperties.getProperties());
            }

            Optional<List<Symbol>> requiredPartitionColumns = requiredProperties.getPartitioningColumns();
            if (!requiredPartitionColumns.isPresent()) {
                // unpartitioned parallel streams required
                ExchangeNode exchangeNode = partitionedExchange(
                        idAllocator.getNextId(),
                        LOCAL,
                        planWithProperties.getNode(),
                        new PartitioningScheme(Partitioning.create(FIXED_ARBITRARY_DISTRIBUTION, ImmutableList.of()), planWithProperties.getNode().getOutputSymbols()));

                return deriveProperties(exchangeNode, planWithProperties.getProperties());
            }

            if (requiredProperties.isParallelPreferred()) {
                // partitioned parallel streams required
                ExchangeNode exchangeNode = partitionedExchange(
                        idAllocator.getNextId(),
                        LOCAL,
                        planWithProperties.getNode(),
                        requiredPartitionColumns.get(),
                        Optional.empty());
                return deriveProperties(exchangeNode, planWithProperties.getProperties());
            }

            // no explicit parallel requirement, so gather to a single stream
            ExchangeNode exchangeNode = gatheringExchange(
                    idAllocator.getNextId(),
                    LOCAL,
                    planWithProperties.getNode());
            return deriveProperties(exchangeNode, planWithProperties.getProperties());
        }

        private PlanWithProperties rebaseAndDeriveProperties(PlanNode node, List<PlanWithProperties> children)
        {
            PlanNode result = replaceChildren(
                    node,
                    children.stream()
                            .map(PlanWithProperties::getNode)
                            .collect(toList()));

            List<StreamProperties> inputProperties = children.stream()
                    .map(PlanWithProperties::getProperties)
                    .collect(toImmutableList());

            return deriveProperties(result, inputProperties);
        }

        private PlanWithProperties deriveProperties(PlanNode result, StreamProperties inputProperties)
        {
            return new PlanWithProperties(result, StreamPropertyDerivations.deriveProperties(result, inputProperties, metadata, session, types, typeAnalyzer));
        }

        private PlanWithProperties deriveProperties(PlanNode result, List<StreamProperties> inputProperties)
        {
            return new PlanWithProperties(result, StreamPropertyDerivations.deriveProperties(result, inputProperties, metadata, session, types, typeAnalyzer));
        }
    }

    private static class PlanWithProperties
    {
        private final PlanNode node;
        private final StreamProperties properties;

        public PlanWithProperties(PlanNode node, StreamProperties properties)
        {
            this.node = requireNonNull(node, "node is null");
            this.properties = requireNonNull(properties, "StreamProperties is null");
        }

        public PlanNode getNode()
        {
            return node;
        }

        public StreamProperties getProperties()
        {
            return properties;
        }
    }
}
337:        public StreamProperties visitProject(ProjectNode node, List<StreamProperties> inputProperties)
338-        {
339-            StreamProperties properties = Iterables.getOnlyElement(inputProperties);
340-
341-            // We can describe properties in terms of inputs that are projected unmodified (i.e., identity projections)
342-            Map<Symbol, Symbol> identities = computeIdentityTranslations(node.getAssignments().getMap());
343-            return properties.translate(column -> Optional.ofNullable(identities.get(column)));
344-        }
345-
346-        private static Map<Symbol, Symbol> computeIdentityTranslations(Map<Symbol, Expression> assignments)
347-        {
348-            Map<Symbol, Symbol> inputToOutput = new HashMap<>();
349-            for (Map.Entry<Symbol, Expression> assignment : assignments.entrySet()) {
350-                if (assignment.getValue() instanceof SymbolReference) {
351-                    inputToOutput.put(Symbol.from(assignment.getValue()), assignment.getKey());
352-                }
353-            }
354-            return inputToOutput;
355-        }
356-
357-        @Override
358-        public StreamProperties visitGroupId(GroupIdNode node, List<StreamProperties> inputProperties)
359-        {
360-            Map<Symbol, Symbol> inputToOutputMappings = new HashMap<>();
361-            for (Map.Entry<Symbol, Symbol> setMapping : node.getGroupingColumns().entrySet()) {
362-                if (node.getCommonGroupingColumns().contains(setMapping.getKey())) {
363-                    // TODO: Add support for translating a property on a single column to multiple columns
364-                    // when GroupIdNode is copying a single input grouping column into multiple output grouping columns (i.e. aliases), this is basically picking one arbitrarily
365-                    inputToOutputMappings.putIfAbsent(setMapping.getValue(), setMapping.getKey());
366-                }
367-            }
368-
369-            // TODO: Add support for translating a property on a single column to multiple columns
370-            // this is deliberately placed after the grouping columns, because preserving properties has a bigger perf impact
371-            for (Symbol argument : node.getAggregationArguments()) {
372-                inputToOutputMappings.putIfAbsent(argument, argument);
373-            }
374-
375-            return Iterables.getOnlyElement(inputProperties).translate(column -> Optional.ofNullable(inputToOutputMappings.get(column)));
376-        }
377-
378-        @Override
379-        public StreamProperties visitAggregation(AggregationNode node, List<StreamProperties> inputProperties)
380-        {
381-            StreamProperties properties = Iterables.getOnlyElement(inputProperties);
382-

~~~

#### 5. bash

~~~
cd /testbed/presto-main/src/test/java/io/prestosql/sql/planner; cat optimizations/TestAddExchangesPlans.java; grep -n "LOCAL" TestLogicalPlanner.java | head -60; git log --oneline -6 -- optimizations/TestAddExchangesPlans.java
~~~

**Result 5**

~~~
exit code 0, 0.2s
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

import com.google.common.collect.ImmutableList;
import com.google.common.collect.ImmutableMap;
import com.google.common.collect.ImmutableSet;
import io.prestosql.Session;
import io.prestosql.plugin.tpch.TpchConnectorFactory;
import io.prestosql.sql.analyzer.FeaturesConfig;
import io.prestosql.sql.analyzer.FeaturesConfig.JoinDistributionType;
import io.prestosql.sql.analyzer.FeaturesConfig.JoinReorderingStrategy;
import io.prestosql.sql.planner.assertions.BasePlanTest;
import io.prestosql.sql.planner.assertions.PlanMatchPattern;
import io.prestosql.sql.planner.assertions.RowNumberSymbolMatcher;
import io.prestosql.sql.planner.plan.ExchangeNode;
import io.prestosql.sql.planner.plan.FilterNode;
import io.prestosql.sql.planner.plan.JoinNode.DistributionType;
import io.prestosql.sql.planner.plan.MarkDistinctNode;
import io.prestosql.sql.planner.plan.ValuesNode;
import io.prestosql.testing.LocalQueryRunner;
import org.testng.annotations.Test;

import java.util.Optional;

import static io.prestosql.SystemSessionProperties.IGNORE_DOWNSTREAM_PREFERENCES;
import static io.prestosql.SystemSessionProperties.JOIN_DISTRIBUTION_TYPE;
import static io.prestosql.SystemSessionProperties.JOIN_REORDERING_STRATEGY;
import static io.prestosql.SystemSessionProperties.SPILL_ENABLED;
import static io.prestosql.SystemSessionProperties.TASK_CONCURRENCY;
import static io.prestosql.sql.analyzer.FeaturesConfig.JoinDistributionType.PARTITIONED;
import static io.prestosql.sql.analyzer.FeaturesConfig.JoinReorderingStrategy.ELIMINATE_CROSS_JOINS;
import static io.prestosql.sql.planner.assertions.PlanMatchPattern.aggregation;
import static io.prestosql.sql.planner.assertions.PlanMatchPattern.any;
import static io.prestosql.sql.planner.assertions.PlanMatchPattern.anyNot;
import static io.prestosql.sql.planner.assertions.PlanMatchPattern.anyTree;
import static io.prestosql.sql.planner.assertions.PlanMatchPattern.equiJoinClause;
import static io.prestosql.sql.planner.assertions.PlanMatchPattern.exchange;
import static io.prestosql.sql.planner.assertions.PlanMatchPattern.expression;
import static io.prestosql.sql.planner.assertions.PlanMatchPattern.filter;
import static io.prestosql.sql.planner.assertions.PlanMatchPattern.join;
import static io.prestosql.sql.planner.assertions.PlanMatchPattern.limit;
import static io.prestosql.sql.planner.assertions.PlanMatchPattern.node;
import static io.prestosql.sql.planner.assertions.PlanMatchPattern.output;
import static io.prestosql.sql.planner.assertions.PlanMatchPattern.project;
import static io.prestosql.sql.planner.assertions.PlanMatchPattern.rowNumber;
import static io.prestosql.sql.planner.assertions.PlanMatchPattern.sort;
import static io.prestosql.sql.planner.assertions.PlanMatchPattern.tableScan;
import static io.prestosql.sql.planner.assertions.PlanMatchPattern.topN;
import static io.prestosql.sql.planner.assertions.PlanMatchPattern.values;
import static io.prestosql.sql.planner.plan.ExchangeNode.Scope.LOCAL;
import static io.prestosql.sql.planner.plan.ExchangeNode.Scope.REMOTE;
import static io.prestosql.sql.planner.plan.ExchangeNode.Type.REPARTITION;
import static io.prestosql.sql.planner.plan.ExchangeNode.Type.REPLICATE;
import static io.prestosql.sql.planner.plan.JoinNode.DistributionType.REPLICATED;
import static io.prestosql.sql.planner.plan.JoinNode.Type.INNER;
import static io.prestosql.sql.planner.plan.TopNNode.Step.FINAL;
import static io.prestosql.sql.tree.SortItem.NullOrdering.LAST;
import static io.prestosql.sql.tree.SortItem.Ordering.ASCENDING;
import static io.prestosql.testing.TestingSession.testSessionBuilder;

public class TestAddExchangesPlans
        extends BasePlanTest
{
    @Override
    protected LocalQueryRunner createLocalQueryRunner()
    {
        Session session = testSessionBuilder()
                .setCatalog("tpch")
                .setSchema("tiny")
                .build();
        FeaturesConfig featuresConfig = new FeaturesConfig()
                .setSpillerSpillPaths("/tmp/test_spill_path");
        LocalQueryRunner queryRunner = LocalQueryRunner.builder(session)
                .withFeaturesConfig(featuresConfig)
                .build();
        queryRunner.createCatalog("tpch", new TpchConnectorFactory(1), ImmutableMap.of());
        return queryRunner;
    }

    @Test
    public void testRepartitionForUnionWithAnyTableScans()
    {
        assertDistributedPlan("SELECT nationkey FROM nation UNION select regionkey from region",
                anyTree(
                        aggregation(ImmutableMap.of(),
                                anyTree(
                                        anyTree(
                                                exchange(REMOTE, REPARTITION,
                                                        anyTree(
                                                                tableScan("nation")))),
                                        anyTree(
                                                exchange(REMOTE, REPARTITION,
                                                        anyTree(
                                                                tableScan("region"))))))));
        assertDistributedPlan("SELECT nationkey FROM nation UNION select 1",
                anyTree(
                        aggregation(ImmutableMap.of(),
                                anyTree(
                                        a
...[2455 characters omitted]...
                                             tableScan("nation", ImmutableMap.of("nationkey", "nationkey")))),
                                        exchange(REMOTE, REPARTITION,
                                                anyTree(
                                                        values()))),
                                anyTree(
                                        exchange(REMOTE, REPARTITION,
                                                anyTree(
                                                        tableScan("region", ImmutableMap.of("regionkey", "regionkey"))))))));
    }

    @Test
    public void testNonSpillableBroadcastJoinAboveTableScan()
    {
        assertDistributedPlan(
                "SELECT * FROM nation n join region r on n.nationkey = r.regionkey",
                noJoinReordering(),
                anyTree(
                        join(INNER, ImmutableList.of(equiJoinClause("nationkey", "regionkey")), Optional.empty(), Optional.of(REPLICATED), Optional.of(false),
                                anyNot(ExchangeNode.class,
                                        node(
                                                FilterNode.class,
                                                tableScan("nation", ImmutableMap.of("nationkey", "nationkey")))),
                                anyTree(
                                        exchange(REMOTE, REPLICATE,
                                                anyTree(
                                                        tableScan("region", ImmutableMap.of("regionkey", "regionkey"))))))));

        assertDistributedPlan(
                "SELECT * FROM nation n join region r on n.nationkey = r.regionkey",
                spillEnabledWithJoinDistributionType(PARTITIONED),
                anyTree(
                        join(INNER, ImmutableList.of(equiJoinClause("nationkey", "regionkey")), Optional.empty(), Optional.of(DistributionType.PARTITIONED), Optional.empty(),
                                exchange(REMOTE, REPARTITION,
                                        anyTree(
                                                tableScan("nation", ImmutableMap.of("nationkey", "nationkey")))),
                                exchange(LOCAL, REPARTITION,
                                        exchange(REMOTE, REPARTITION,
                                                anyTree(
                                                        tableScan("region", ImmutableMap.of("regionkey", "regionkey"))))))));
    }

    @Test
    public void testForcePartitioningMarkDistinctInput()
    {
        String query = "SELECT count(orderkey), count(distinct orderkey), custkey , count(1) FROM ( SELECT * FROM (VALUES (1, 2)) as t(custkey, orderkey) UNION ALL SELECT 3, 4) GROUP BY 3";
        assertDistributedPlan(
                query,
                Session.builder(getQueryRunner().getDefaultSession())
                        .setSystemProperty(IGNORE_DOWNSTREAM_PREFERENCES, "true")
                        .build(),
                anyTree(
                        node(MarkDistinctNode.class,
                                anyTree(
                                        exchange(REMOTE, REPARTITION, ImmutableList.of(), ImmutableSet.of("partition1", "partition2"),
                                                anyTree(
                                                        values(ImmutableList.of("partition1", "partition2")))),
                                        exchange(REMOTE, REPARTITION, ImmutableList.of(), ImmutableSet.of("partition3", "partition3"),
                                                project(
                                                        project(ImmutableMap.of("partition3", expression("3"), "partition4", expression("4")),
                                                                anyTree(
                                                                        node(ValuesNode.class)))))))));

        assertDistributedPlan(
                query,
                Session.builder(getQueryRunner().getDefaultSession())
                        .setSystemProperty(IGNORE_DOWNSTREAM_PREFERENCES, "false")
                        .build(),
                anyTree(
                        node(MarkDistinctNode.class,
                                anyTree(
                                        exchange(REMOTE, REPARTITION, ImmutableList.of(), ImmutableSet.of("partition1"),
                                                anyTree(
                                                        values(ImmutableList.of("partition1", "partition2")))),
                                        exchange(REMOTE, REPARTITION, ImmutableList.of(), ImmutableSet.of("partition3"),
                                                project(
                                                        project(ImmutableMap.of("partition3", expression("3"), "partition4", expression("4")),
                                                                anyTree(
                                                                        node(ValuesNode.class)))))))));
    }

    @Test
    public void testImplementOffsetWithOrderedSource()
    {
        // no repartitioning exchange is added below row number, so the ordering established by topN is preserved.
        // also, no repartitioning exchange is added above row number, so the order is respected at output.
        assertPlan(
                "SELECT name FROM nation ORDER BY regionkey, name OFFSET 5 LIMIT 2",
                output(
                        project(
                                ImmutableMap.of("name", PlanMatchPattern.expression("name")),
                                filter(
                                        "row_num > BIGINT '5'",
                                        rowNumber(
                                                pattern -> pattern
                                                        .partitionBy(ImmutableList.of()),
                                                project(
                                                        ImmutableMap.of("name", PlanMatchPattern.expression("name")),
                                                        topN(
                                                                7,
                                                                ImmutableList.of(sort("regionkey", ASCENDING, LAST), sort("name", ASCENDING, LAST)),
                                                                FINAL,
                                                                anyTree(
                                                                        tableScan("nation", ImmutableMap.of("NAME", "name", "REGIONKEY", "regionkey"))))))
                                                .withAlias("row_num", new RowNumberSymbolMatcher())))));
    }

    @Test
    public void testImplementOffsetWithUnorderedSource()
    {
        // no ordering of output is expected; repartitioning exchange is present in the plan
        assertPlan(
                "SELECT name FROM nation OFFSET 5 LIMIT 2",
                any(
                        project(
                                ImmutableMap.of("name", PlanMatchPattern.expression("name")),
                                filter(
                                        "row_num > BIGINT '5'",
                                        exchange(
                                                LOCAL,
                                                REPARTITION,
                                                rowNumber(
                                                        pattern -> pattern
                                                                .partitionBy(ImmutableList.of()),
                                                        limit(
                                                                7,
                                                                anyTree(
                                                                        tableScan("nation", ImmutableMap.of("NAME", "name")))))
                                                        .withAlias("row_num", new RowNumberSymbolMatcher()))))));
    }

    private Session spillEnabledWithJoinDistributionType(JoinDistributionType joinDistributionType)
    {
        return Session.builder(getQueryRunner().getDefaultSession())
                .setSystemProperty(JOIN_DISTRIBUTION_TYPE, joinDistributionType.toString())
                .setSystemProperty(SPILL_ENABLED, "true")
                .setSystemProperty(TASK_CONCURRENCY, "16")
                .build();
    }

    private Session noJoinReordering()
    {
        return Session.builder(getQueryRunner().getDefaultSession())
                .setSystemProperty(JOIN_REORDERING_STRATEGY, JoinReorderingStrategy.NONE.name())
                .setSystemProperty(JOIN_DISTRIBUTION_TYPE, JoinDistributionType.BROADCAST.name())
                .setSystemProperty(SPILL_ENABLED, "true")
                .setSystemProperty(TASK_CONCURRENCY, "16")
                .build();
    }
}
105:import static io.prestosql.sql.planner.plan.ExchangeNode.Scope.LOCAL;
150:                                exchange(LOCAL, GATHER,
163:                                exchange(LOCAL, GATHER,
943:                                exchange(LOCAL, GATHER, orderBy,
956:                                exchange(LOCAL, GATHER,
1198:                        exchange(LOCAL, GATHER,
1200:                                        exchange(LOCAL, REPARTITION,
1238:                                        exchange(LOCAL, REPARTITION,
1277:                                                        exchange(LOCAL, REPARTITION,
052214ec4b Support order sensitivity in RowNumberNode
ddcbe76d60 Enable dynamic filtering by default
95997812ef Set up LocalQueryRunner outside BasePlanTest constructor
1936a50432 Set CBO on by default
1d92bda6dd Add LocalQueryRunner builder
47da1f13e7 Toggle usage of Parent preferred properties in AddExchange

~~~

#### 6. bash

~~~
cd /testbed; cat presto-main/src/main/java/io/prestosql/sql/planner/plan/Assignments.java | grep -n "public"; grep -rn "allMatch(SymbolReference\|isIdentity()" --include=*.java presto-main/src/main | head; grep -rln "AddLocalExchanges\|LocalExchange\[" --include=* presto-*/src | head; ls presto-main/target | head; ls presto-main/src/test/java/io/prestosql/sql/planner/optimizations; grep -n "public static.*\(exchange\|project\|topN\|window\|strictProject\)(" -A6 presto-main/src/test/java/io/prestosql/sql/planner/assertions/PlanMatchPattern.java
~~~

**Result 6**

~~~
exit code 0, 0.6s
42:public class Assignments
44:    public static Builder builder()
49:    public static Assignments identity(Symbol... symbols)
54:    public static Assignments identity(Iterable<Symbol> symbols)
59:    public static Assignments copyOf(Map<Symbol, Expression> assignments)
66:    public static Assignments of()
71:    public static Assignments of(Symbol symbol, Expression expression)
76:    public static Assignments of(Symbol symbol1, Expression expression1, Symbol symbol2, Expression expression2)
84:    public Assignments(@JsonProperty("assignments") Map<Symbol, Expression> assignments)
89:    public List<Symbol> getOutputs()
95:    public Map<Symbol, Expression> getMap()
100:    public Assignments rewrite(ExpressionRewriter<Void> rewriter)
105:    public Assignments rewrite(Function<Expression, Expression> rewrite)
112:    public Assignments filter(Collection<Symbol> symbols)
117:    public Assignments filter(Predicate<Symbol> predicate)
124:    public boolean isIdentity(Symbol output)
131:    public boolean isIdentity()
155:    public Collection<Expression> getExpressions()
160:    public Set<Symbol> getSymbols()
165:    public Set<Entry<Symbol, Expression>> entrySet()
170:    public Expression get(Symbol symbol)
175:    public int size()
180:    public boolean isEmpty()
185:    public void forEach(BiConsumer<Symbol, Expression> consumer)
191:    public boolean equals(Object o)
206:    public int hashCode()
211:    public static class Builder
215:        public Builder putAll(Assignments assignments)
220:        public Builder putAll(Map<Symbol, Expression> assignments)
228:        public Builder put(Symbol symbol, Expression expression)
243:        public Builder put(Entry<Symbol, Expression> assignment)
249:        public Builder putIdentities(Iterable<Symbol> symbols)
257:        public Builder putIdentity(Symbol symbol)
263:        public Assignments build()
presto-main/src/main/java/io/prestosql/sql/planner/plan/Assignments.java:131:    public boolean isIdentity()
presto-main/src/main/java/io/prestosql/sql/planner/plan/ProjectNode.java:74:    public boolean isIdentity()
presto-main/src/main/java/io/prestosql/sql/planner/plan/ProjectNode.java:76:        return assignments.isIdentity();
presto-main/src/main/java/io/prestosql/sql/planner/optimizations/PropertyDerivations.java:866:        if (!arguments.stream().allMatch(SymbolReference.class::isInstance)) {
presto-main/src/main/java/io/prestosql/sql/planner/optimizations/PropertyDerivations.java:876:                if (!candidateArguments.stream().allMatch(SymbolReference.class::isInstance)) {
presto-main/src/main/java/io/prestosql/sql/planner/iterative/rule/PushLimitThroughProject.java:43:                            .matching(projectNode -> !projectNode.isIdentity())
presto-main/src/main/java/io/prestosql/sql/planner/iterative/rule/PushProjectionThroughExchange.java:192:        return project.getAssignments().getExpressions().stream().allMatch(SymbolReference.class::isInstance);
presto-main/src/main/java/io/prestosql/sql/planner/iterative/rule/PushTopNThroughProject.java:64:                                    .matching(projectNode -> !projectNode.isIdentity())
presto-main/src/main/java/io/prestosql/sql/planner/iterative/rule/InlineProjections.java:110:        if (newChildAssignments.isIdentity()) {
presto-main/src/main/java/io/prestosql/sql/planner/iterative/rule/PushProjectionThroughUnion.java:96:                .allMatch(SymbolReference.class::isInstance);
presto-docs/src/main/sphinx/sql/explain.rst
presto-docs/src/main/sphinx/sql/explain-analyze.rst
presto-main/src/main/java/io/prestosql/sql/planner/optimizations/PropertyDerivations.java
presto-main/src/main/java/io/prestosql/sql/planner/optimizations/AddLocalExchanges.java
presto-main/src/main/java/io/prestosql/sql/planner/iterative/rule/AddExchangesBelowPartialAggregationOverGroupIdRuleSet.java
presto-main/src/main/java/io/prestosql/sql/planner/PlanOptimizers.java
presto-main/src/test/java/io/prestosql/sql/planner/TestLogicalPlanner.java
presto-tests/src/test/java/io/prestosql/execution/TestEventListener.java
classes
generated-sources
generated-test-sources
maven-status
surefire-reports
test-classes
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
TestRemoveUnsupportedDynamicFilters.java
TestReorderWindows.java
TestSetFlatteningOptimizer.java
TestUnion.java
TestUnionWithReplicatedJoin.java
TestWindow.java
TestWindowFilterPushDown.java
318:    public static PlanMatchPattern window(Consumer<WindowMatcher.Builder> handler, PlanMatchPattern source)
319-    {
320-        WindowMatcher.Builder builder = new WindowMatcher.Builder(source);
321-        handler.accept(builder);
322-        return builder.build();
323-    }
324-
--
350:    public static PlanMatchPattern topN(long count, List<Ordering> orderBy, PlanMatchPattern source)
351-    {
352-        return topN(count, orderBy, TopNNode.Step.SINGLE, source);
353-    }
354-
355:    public static PlanMatchPattern topN(long count, List<Ordering> orderBy, TopNNode.Step step, PlanMatchPattern source)
356-    {
357-        return node(TopNNode.class, source).with(new TopNMatcher(count, orderBy, step));
358-    }
359-
360-    public static PlanMatchPattern output(PlanMatchPattern source)
361-    {
--
377:    public static PlanMatchPattern project(PlanMatchPattern source)
378-    {
379-        return node(ProjectNode.class, source);
380-    }
381-
382:    public static PlanMatchPattern project(Map<String, ExpressionMatcher> assignments, PlanMatchPattern source)
383-    {
384-        PlanMatchPattern result = project(source);
385-        assignments.entrySet().forEach(
386-                assignment -> result.withAlias(assignment.getKey(), assignment.getValue()));
387-        return result;
388-    }
--
395:    public static PlanMatchPattern strictProject(Map<String, ExpressionMatcher> assignments, PlanMatchPattern source)
396-    {
397-        /*
398-         * Under the current implementation of project, all of the outputs are also in the assignment.
399-         * If the implementation changes, this will need to change too.
400-         */
401-        return project(assignments, source)
--
499:    public static PlanMatchPattern exchange(PlanMatchPattern... sources)
500-    {
501-        return node(ExchangeNode.class, sources);
502-    }
503-
504:    public static PlanMatchPattern exchange(ExchangeNode.Scope scope, ExchangeNode.Type type, PlanMatchPattern... sources)
505-    {
506-        return exchange(scope, type, ImmutableList.of(), sources);
507-    }
508-
509:    public static PlanMatchPattern exchange(ExchangeNode.Scope scope, ExchangeNode.Type type, List<Ordering> orderBy, PlanMatchPattern... sources)
510-    {
511-        return exchange(scope, type, orderBy, ImmutableSet.of(), sources);
512-    }
513-
514:    public static PlanMatchPattern exchange(ExchangeNode.Scope scope, ExchangeNode.Type type, List<Ordering> orderBy, Set<String> partitionedBy, PlanMatchPattern... sources)
515-    {
516-        return exchange(scope, type, orderBy, partitionedBy, Optional.empty(), sources);
517-    }
518-
519:    public static PlanMatchPattern exchange(
520-            ExchangeNode.Scope scope,
521-            ExchangeNode.Type type,
522-            List<Ordering> orderBy,
523-            Set<String> partitionedBy,
524-            Optional<List<List<String>>> inputs,
525-            PlanMatchPattern... sources)

~~~

#### 7. bash

~~~
cd /testbed; T=presto-main/src/test/java/io/prestosql/sql/planner; sed -n 320,350p $T/assertions/PlanMatchPattern.java; grep -n "public Builder" -A4 $T/assertions/WindowMatcher.java $T/assertions/RowNumberMatcher.java; grep -n "public static.*\(aggregation\|specification\|functionCall\|anySymbol\|rowNumber\|union\)(" -A3 $T/assertions/PlanMatchPattern.java; grep -n "void assert" -A3 $T/assertions/BasePlanTest.java; sed -n 80,125p presto-main/src/main/java/io/prestosql/sql/planner/iterative/rule/PushProjectionThroughUnion.java; grep -rln "local exchange" --include=*.sql --include=*.txt . | head -5; grep -rln "local exchange (" --include=*.java . | head; git grep -n "strictProject(\|OPTIMIZE_HASH" -- $T/TestLogicalPlanner.java | head -5; ls ~/.m2/repository/io/prestosql | head -80
~~~

#### 8. bash

~~~
{
 "command": "cd /testbed; (time mvn -o -q -pl presto-main test -Dtest=TestAddExchangesPlans -DfailIfNoTests=false -Dair.check.skip-all=true) 2>&1 | tail -40",
 "timeout_s": 1500
}
~~~

**Result 7**

~~~
exit code 0, 1.0s
        WindowMatcher.Builder builder = new WindowMatcher.Builder(source);
        handler.accept(builder);
        return builder.build();
    }

    public static PlanMatchPattern rowNumber(Consumer<RowNumberMatcher.Builder> handler, PlanMatchPattern source)
    {
        RowNumberMatcher.Builder builder = new RowNumberMatcher.Builder(source);
        handler.accept(builder);
        return builder.build();
    }

    public static PlanMatchPattern topNRowNumber(Consumer<TopNRowNumberMatcher.Builder> handler, PlanMatchPattern source)
    {
        TopNRowNumberMatcher.Builder builder = new TopNRowNumberMatcher.Builder(source);
        handler.accept(builder);
        return builder.build();
    }

    public static PlanMatchPattern sort(PlanMatchPattern source)
    {
        return node(SortNode.class, source);
    }

    public static PlanMatchPattern sort(List<Ordering> orderBy, PlanMatchPattern source)
    {
        return node(SortNode.class, source)
                .with(new SortMatcher(orderBy));
    }

    public static PlanMatchPattern topN(long count, List<Ordering> orderBy, PlanMatchPattern source)
presto-main/src/test/java/io/prestosql/sql/planner/assertions/WindowMatcher.java:146:        public Builder prePartitionedInputs(Set<String> prePartitionedInputs)
presto-main/src/test/java/io/prestosql/sql/planner/assertions/WindowMatcher.java-147-        {
presto-main/src/test/java/io/prestosql/sql/planner/assertions/WindowMatcher.java-148-            requireNonNull(prePartitionedInputs, "prePartitionedInputs is null");
presto-main/src/test/java/io/prestosql/sql/planner/assertions/WindowMatcher.java-149-            this.prePartitionedInputs = Optional.of(
presto-main/src/test/java/io/prestosql/sql/planner/assertions/WindowMatcher.java-150-                    prePartitionedInputs.stream()
--
presto-main/src/test/java/io/prestosql/sql/planner/assertions/WindowMatcher.java:156:        public Builder specification(
presto-main/src/test/java/io/prestosql/sql/planner/assertions/WindowMatcher.java-157-                List<String> partitionBy,
presto-main/src/test/java/io/prestosql/sql/planner/assertions/WindowMatcher.java-158-                List<String> orderBy,
presto-main/src/test/java/io/prestosql/sql/planner/assertions/WindowMatcher.java-159-                Map<String, SortOrder> orderings)
presto-main/src/test/java/io/prestosql/sql/planner/assertions/WindowMatcher.java-160-        {
--
presto-main/src/test/java/io/prestosql/sql/planner/assertions/WindowMatcher.java:164:        public Builder specification(ExpectedValueProvider<WindowNode.Specification> specification)
presto-main/src/test/java/io/prestosql/sql/planner/assertions/WindowMatcher.java-165-        {
presto-main/src/test/java/io/prestosql/sql/planner/assertions/WindowMatcher.java-166-            requireNonNull(specification, "specification is null");
presto-main/src/test/java/io/prestosql/sql/planner/assertions/WindowMatcher.java-167-            this.specification = Optional.of(specification);
presto-main/src/test/java/io/prestosql/sql/planner/assertions/WindowMatcher.java-168-            return this;
--
presto-main/src/test/java/io/prestosql/sql/planner/assertions/WindowMatcher.java:171:        public Builder preSortedOrderPrefix(int preSortedOrderPrefix)
presto-main/src/test/java/io/prestosql/sql/planner/assertions/WindowMatcher.java-172-        {
presto-main/src/test/java/io/prestosql/sql/planner/assertions/WindowMatcher.java-173-            this.preSortedOrderPrefix = Optional.of(preSortedOrderPrefix);
presto-main/src/test/java/io/prestosql/sql/planner/assertions/WindowMatcher.java-174-            return this;
presto-main/src/test/java/io/prestosql/sql/planner/assertions/WindowMatcher.java-175-        }
--
presto-main/src/test/java/io/prestosql/sql/planner/assertions/WindowMatcher.java:177:        public Builder addFunction(String outputAlias, ExpectedValueProvider<FunctionCall> functionCall)
presto-main/src/test/java/io/prestosql/sql/planner/assertions/WindowMatcher.java-178-        {
presto-main/src/test/java/io/prestosql/sql/planner/assertions/WindowMatcher.java-179-            return addFunction(Optional.of(outputAlias), functionCall);
presto-main/src/test/java/io/prestosql/sql/planner/assertions/WindowMatcher.java-180-        }
presto-main/src/test/java/io/prestosql/sql/planner/assertions/WindowMatcher.java-181-
presto-main/src/test/java/io/prestosql/sql/planner/assertions/WindowMatcher.java:182:        public Builder addFunction(ExpectedValueProvider<FunctionCall> functionCall)
presto-main/src/test/java/io/prestosql/sql/planner/assertions/WindowMatcher.java-183-        {
presto-main/src/test/java/io/prestosql/sql/planner/assertions/WindowMatcher.java-184-            return addFunction(Optional.empty(), functionCall);
presto-main/src/test/java/io/prestosql/sql/planner/assertions/WindowMatcher.java-185-        }
presto-main/src/test/java/io/prestosql/sql/planner/assertions/WindowMatcher.java-186-
--
presto-main/src/test/java/io/prestosql/sql/planner/assertions/WindowMatcher.java:193:        public Builder addFunction(
presto-main/src/test/java/io/prestosql/sql/planner/assertions/WindowMatcher.java-194-                String outputAlias,
presto-main/src/test/java/io/prestosql/sql/planner/assertions/WindowMatcher.java-195-                ExpectedValueProvider<FunctionCall> functionCall,
presto-main/src/test/java/io/prestosql/sql/planner/assertions/WindowMatcher.java-196-                ResolvedFunction resolvedFunction,
presto-main/src/test/java/io/prestosql/sql/planner/assertions/WindowMatcher.java-197-                ExpectedValueProvider<WindowNode.Frame> frame)
--
presto-main/src/test/java/io/prestosql/sql/planner/assertions/WindowMatcher.java:209:        public Builder hashSymbol()
presto-main/src/test/java/io/prestosql/sql/planner/assertions/WindowMatcher.java-210-        {
presto-main/src/test/java/io/prestosql/sql/planner/assertions/WindowMatcher.java-211-            this.hashSymbol = Optional.of(Optional.em
...[833 characters omitted]...
wMatcher.java-222-            return this;
--
presto-main/src/test/java/io/prestosql/sql/planner/assertions/RowNumberMatcher.java:129:        public Builder partitionBy(List<String> partitionBy)
presto-main/src/test/java/io/prestosql/sql/planner/assertions/RowNumberMatcher.java-130-        {
presto-main/src/test/java/io/prestosql/sql/planner/assertions/RowNumberMatcher.java-131-            requireNonNull(partitionBy, "partitionBy is null");
presto-main/src/test/java/io/prestosql/sql/planner/assertions/RowNumberMatcher.java-132-            this.partitionBy = Optional.of(partitionBy.stream()
presto-main/src/test/java/io/prestosql/sql/planner/assertions/RowNumberMatcher.java-133-                    .map(SymbolAlias::new)
--
presto-main/src/test/java/io/prestosql/sql/planner/assertions/RowNumberMatcher.java:138:        public Builder maxRowCountPerPartition(Optional<Integer> maxRowCountPerPartition)
presto-main/src/test/java/io/prestosql/sql/planner/assertions/RowNumberMatcher.java-139-        {
presto-main/src/test/java/io/prestosql/sql/planner/assertions/RowNumberMatcher.java-140-            this.maxRowCountPerPartition = Optional.of(requireNonNull(maxRowCountPerPartition, "maxRowCountPerPartition is null"));
presto-main/src/test/java/io/prestosql/sql/planner/assertions/RowNumberMatcher.java-141-            return this;
presto-main/src/test/java/io/prestosql/sql/planner/assertions/RowNumberMatcher.java-142-        }
--
presto-main/src/test/java/io/prestosql/sql/planner/assertions/RowNumberMatcher.java:144:        public Builder rowNumberSymbol(SymbolAlias rowNumberSymbol)
presto-main/src/test/java/io/prestosql/sql/planner/assertions/RowNumberMatcher.java-145-        {
presto-main/src/test/java/io/prestosql/sql/planner/assertions/RowNumberMatcher.java-146-            this.rowNumberSymbol = Optional.of(requireNonNull(rowNumberSymbol, "rowNumberSymbol is null"));
presto-main/src/test/java/io/prestosql/sql/planner/assertions/RowNumberMatcher.java-147-            return this;
presto-main/src/test/java/io/prestosql/sql/planner/assertions/RowNumberMatcher.java-148-        }
--
presto-main/src/test/java/io/prestosql/sql/planner/assertions/RowNumberMatcher.java:150:        public Builder hashSymbol(Optional<SymbolAlias> hashSymbol)
presto-main/src/test/java/io/prestosql/sql/planner/assertions/RowNumberMatcher.java-151-        {
presto-main/src/test/java/io/prestosql/sql/planner/assertions/RowNumberMatcher.java-152-            this.hashSymbol = Optional.of(requireNonNull(hashSymbol, "hashSymbol is null"));
presto-main/src/test/java/io/prestosql/sql/planner/assertions/RowNumberMatcher.java-153-            return this;
presto-main/src/test/java/io/prestosql/sql/planner/assertions/RowNumberMatcher.java-154-        }
217:    public static PlanMatchPattern aggregation(
218-            Map<String, ExpectedValueProvider<FunctionCall>> aggregations,
219-            PlanMatchPattern source)
220-    {
--
227:    public static PlanMatchPattern aggregation(
228-            Map<String, ExpectedValueProvider<FunctionCall>> aggregations,
229-            Step step,
230-            PlanMatchPattern source)
--
238:    public static PlanMatchPattern aggregation(
239-            GroupingSetDescriptor groupingSets,
240-            Map<Optional<String>, ExpectedValueProvider<FunctionCall>> aggregations,
241-            Map<Symbol, Symbol> masks,
--
249:    public static PlanMatchPattern aggregation(
250-            GroupingSetDescriptor groupingSets,
251-            Map<Optional<String>, ExpectedValueProvider<FunctionCall>> aggregations,
252-            List<String> preGroupedSymbols,
--
325:    public static PlanMatchPattern rowNumber(Consumer<RowNumberMatcher.Builder> handler, PlanMatchPattern source)
326-    {
327-        RowNumberMatcher.Builder builder = new RowNumberMatcher.Builder(source);
328-        handler.accept(builder);
--
531:    public static PlanMatchPattern union(PlanMatchPattern... sources)
532-    {
533-        return node(UnionNode.class, sources);
534-    }
--
835:    public static PlanTestSymbol anySymbol()
836-    {
837-        return new AnySymbol();
838-    }
--
840:    public static ExpectedValueProvider<FunctionCall> functionCall(String name, List<String> args)
841-    {
842-        return new FunctionCallProvider(QualifiedName.of(name), toSymbolAliases(args));
843-    }
--
845:    public static ExpectedValueProvider<FunctionCall> functionCall(String name, List<String> args, List<Ordering> orderBy)
846-    {
847-        return new FunctionCallProvider(QualifiedName.of(name), toSymbolAliases(args), orderBy);
848-    }
--
850:    public static ExpectedValueProvider<FunctionCall> functionCall(
851-            String name,
852-            Optional<WindowFrame> frame,
853-            List<String> args)
--
858:    public static ExpectedValueProvider<FunctionCall> functionCall(
859-            String name,
860-            boolean distinct,
861-            List<PlanTestSymbol> args)
--
882:    public static ExpectedValueProvider<WindowNode.Specification> specification(
883-            List<String> partitionBy,
884-            List<String> orderBy,
885-            Map<String, SortOrder> orderings)
106:    protected void assertPlan(String sql, PlanMatchPattern pattern)
107-    {
108-        assertPlan(sql, OPTIMIZED_AND_VALIDATED, pattern);
109-    }
--
111:    protected void assertPlan(String sql, Session session, PlanMatchPattern pattern)
112-    {
113-        assertPlanWithSession(sql, session, true, pattern);
114-    }
--
116:    protected void assertPlan(String sql, LogicalPlanner.Stage stage, PlanMatchPattern pattern)
117-    {
118-        List<PlanOptimizer> optimizers = queryRunner.getPlanOptimizers(true);
119-
--
123:    protected void assertPlan(String sql, PlanMatchPattern pattern, List<PlanOptimizer> optimizers)
124-    {
125-        assertPlan(sql, OPTIMIZED, pattern, optimizers);
126-    }
--
128:    protected void assertPlan(String sql, LogicalPlanner.Stage stage, PlanMatchPattern pattern, Predicate<PlanOptimizer> optimizerPredicate)
129-    {
130-        List<PlanOptimizer> optimizers = queryRunner.getPlanOptimizers(true).stream()
131-                .filter(optimizerPredicate)
--
137:    protected void assertPlan(String sql, LogicalPlanner.Stage stage, PlanMatchPattern pattern, List<PlanOptimizer> optimizers)
138-    {
139-        queryRunner.inTransaction(transactionSession -> {
140-            Plan actualPlan = queryRunner.createPlan(transactionSession, sql, optimizers, stage, WarningCollector.NOOP);
--
146:    protected void assertDistributedPlan(String sql, PlanMatchPattern pattern)
147-    {
148-        assertDistributedPlan(sql, getQueryRunner().getDefaultSession(), pattern);
149-    }
--
151:    protected void assertDistributedPlan(String sql, Session session, PlanMatchPattern pattern)
152-    {
153-        assertPlanWithSession(sql, session, false, pattern);
154-    }
--
156:    protected void assertMinimallyOptimizedPlan(@Language("SQL") String sql, PlanMatchPattern pattern)
157-    {
158-        List<PlanOptimizer> optimizers = ImmutableList.of(
159-                new UnaliasSymbolReferences(getQueryRunner().getMetadata()),
--
170:    protected void assertPlanWithSession(@Language("SQL") String sql, Session session, boolean forceSingleNode, PlanMatchPattern pattern)
171-    {
172-        queryRunner.inTransaction(session, transactionSession -> {
173-            Plan actualPlan = queryRunner.createPlan(transactionSession, sql, OPTIMIZED_AND_VALIDATED, forceSingleNode, WarningCollector.NOOP);
--
179:    protected void assertPlanWithSession(@Language("SQL") String sql, Session session, boolean forceSingleNode, PlanMatchPattern pattern, Consumer<Plan> planValidator)
180-    {
181-        queryRunner.inTransaction(session, transactionSession -> {
182-            Plan actualPlan = queryRunner.createPlan(transactionSession, sql, OPTIMIZED_AND_VALIDATED, forceSingleNode, WarningCollector.NOOP);
                Type type = context.getSymbolAllocator().getTypes().get(entry.getKey());
                Symbol symbol = context.getSymbolAllocator().newSymbol(translatedExpression, type);
                assignments.put(symbol, translatedExpression);
                projectSymbolMapping.put(entry.getKey(), symbol);
            }
            outputSources.add(new ProjectNode(context.getIdAllocator().getNextId(), source.getSources().get(i), assignments.build()));
            outputLayout.forEach(symbol -> mappings.put(symbol, projectSymbolMapping.get(symbol)));
        }

        return Result.ofPlanNode(new UnionNode(parent.getId(), outputSources.build(), mappings.build(), ImmutableList.copyOf(mappings.build().keySet())));
    }

    private static boolean nonTrivialProjection(ProjectNode project)
    {
        return !project.getAssignments()
                .getExpressions().stream()
                .allMatch(SymbolReference.class::isInstance);
    }
}
./presto-benchto-benchmarks/src/test/resources/sql/presto/tpch/q06.plan.txt
./presto-benchto-benchmarks/src/test/resources/sql/presto/tpch/q03.plan.txt
./presto-benchto-benchmarks/src/test/resources/sql/presto/tpch/q18.plan.txt
./presto-benchto-benchmarks/src/test/resources/sql/presto/tpch/q21.plan.txt
./presto-benchto-benchmarks/src/test/resources/sql/presto/tpch/q19.plan.txt
presto-main/src/test/java/io/prestosql/sql/planner/TestLogicalPlanner.java:63:import static io.prestosql.SystemSessionProperties.OPTIMIZE_HASH_GENERATION;
presto-main/src/test/java/io/prestosql/sql/planner/TestLogicalPlanner.java:882:                .setSystemProperty(OPTIMIZE_HASH_GENERATION, Boolean.toString(false))
presto-main/src/test/java/io/prestosql/sql/planner/TestLogicalPlanner.java:1002:                        strictProject(
presto-main/src/test/java/io/prestosql/sql/planner/TestLogicalPlanner.java:1016:                        strictProject(
presto-main/src/test/java/io/prestosql/sql/planner/TestLogicalPlanner.java:1033:                        strictProject(
presto-maven-plugin
tpch

~~~

**Result 8**

~~~
exit code 0, 9.2s
[ERROR] Failed to execute goal on project presto-main: Could not resolve dependencies for project io.prestosql:presto-main:jar:333-SNAPSHOT
[ERROR] dependency: io.prestosql:presto-geospatial-toolkit:jar:333-SNAPSHOT (compile)
[ERROR] 	Cannot access sonatype-nexus-snapshots (https://oss.sonatype.org/content/repositories/snapshots) in offline mode and the artifact io.prestosql:presto-geospatial-toolkit:jar:333-SNAPSHOT has not been downloaded from it before.
[ERROR] dependency: io.prestosql:presto-spi:jar:333-SNAPSHOT (compile)
[ERROR] 	Cannot access sonatype-nexus-snapshots (https://oss.sonatype.org/content/repositories/snapshots) in offline mode and the artifact io.prestosql:presto-spi:jar:333-SNAPSHOT has not been downloaded from it before.
[ERROR] dependency: io.prestosql:presto-array:jar:333-SNAPSHOT (compile)
[ERROR] 	Cannot access sonatype-nexus-snapshots (https://oss.sonatype.org/content/repositories/snapshots) in offline mode and the artifact io.prestosql:presto-array:jar:333-SNAPSHOT has not been downloaded from it before.
[ERROR] dependency: io.prestosql:presto-client:jar:333-SNAPSHOT (compile)
[ERROR] 	Cannot access sonatype-nexus-snapshots (https://oss.sonatype.org/content/repositories/snapshots) in offline mode and the artifact io.prestosql:presto-client:jar:333-SNAPSHOT has not been downloaded from it before.
[ERROR] dependency: io.prestosql:presto-parser:jar:333-SNAPSHOT (compile)
[ERROR] 	Cannot access sonatype-nexus-snapshots (https://oss.sonatype.org/content/repositories/snapshots) in offline mode and the artifact io.prestosql:presto-parser:jar:333-SNAPSHOT has not been downloaded from it before.
[ERROR] dependency: io.prestosql:presto-matching:jar:333-SNAPSHOT (compile)
[ERROR] 	Cannot access sonatype-nexus-snapshots (https://oss.sonatype.org/content/repositories/snapshots) in offline mode and the artifact io.prestosql:presto-matching:jar:333-SNAPSHOT has not been downloaded from it before.
[ERROR] dependency: io.prestosql:presto-memory-context:jar:333-SNAPSHOT (compile)
[ERROR] 	Cannot access sonatype-nexus-snapshots (https://oss.sonatype.org/content/repositories/snapshots) in offline mode and the artifact io.prestosql:presto-memory-context:jar:333-SNAPSHOT has not been downloaded from it before.
[ERROR] dependency: io.prestosql:presto-plugin-toolkit:jar:333-SNAPSHOT (compile)
[ERROR] 	Cannot access sonatype-nexus-snapshots (https://oss.sonatype.org/content/repositories/snapshots) in offline mode and the artifact io.prestosql:presto-plugin-toolkit:jar:333-SNAPSHOT has not been downloaded from it before.
[ERROR] dependency: io.prestosql:presto-tpch:jar:333-SNAPSHOT (test)
[ERROR] 	Cannot access sonatype-nexus-snapshots (https://oss.sonatype.org/content/repositories/snapshots) in offline mode and the artifact io.prestosql:presto-tpch:jar:333-SNAPSHOT has not been downloaded from it before.
[ERROR] dependency: io.prestosql:presto-parser:jar:tests:333-SNAPSHOT (test)
[ERROR] 	Cannot access sonatype-nexus-snapshots (https://oss.sonatype.org/content/repositories/snapshots) in offline mode and the artifact io.prestosql:presto-parser:jar:tests:333-SNAPSHOT has not been downloaded from it before.
[ERROR] dependency: io.prestosql:presto-spi:jar:tests:333-SNAPSHOT (test)
[ERROR] 	Cannot access sonatype-nexus-snapshots (https://oss.sonatype.org/content/repositories/snapshots) in offline mode and the artifact io.prestosql:presto-spi:jar:tests:333-SNAPSHOT has not been downloaded from it before.
[ERROR]
[ERROR] -> [Help 1]
[ERROR]
[ERROR] To see the full stack trace of the errors, re-run Maven with the -e switch.
[ERROR] Re-run Maven using the -X switch to enable full debug logging.
[ERROR]
[ERROR] For more information about the errors and possible solutions, please read the following articles:
[ERROR] [Help 1] http://cwiki.apache.org/confluence/display/MAVEN/DependencyResolutionException

real	0m9.039s
user	0m16.805s
sys	0m1.772s

~~~

#### 9. edit

~~~
{
 "path": "/testbed/presto-main/src/test/java/io/prestosql/sql/planner/optimizations/TestAddExchangesPlans.java",
 "old": "    private Session spillEnabledWithJoinDistributionType(",
 "new": "    @Test\n    public void testTrivialProjectionBelowSingleStreamParent()\n    {\n        // source of projection is a single stream (topN), so no exchange is needed below or above the projection\n        assertPlan(\n                \"SELECT name, row_number() OVER (ORDER BY name) FROM (SELECT * FROM tpch.tiny.nation ORDER BY nationkey LIMIT 5)\",\n                output(\n                        node(WindowNode.class,\n                                project(\n                                        ImmutableMap.of(\"name\", expression(\"name\")),\n                                        topNationsByKey()))));\n\n        assertPlan(\n                \"SELECT name, row_number() OVER () FROM (SELECT * FROM nation ORDER BY nationkey LIMIT 5)\",\n                output(\n                        rowNumber(\n                                pattern -> pattern.partitionBy(ImmutableList.of()),\n                                project(\n                                        ImmutableMap.of(\"name\", expression(\"name\")),\n                                        topNationsByKey()))));\n\n        // global sort\n        assertPlan(\n                \"SELECT name FROM (SELECT * FROM nation ORDER BY nationkey LIMIT 5) ORDER BY name\",\n                Session.builder(getQueryRunner().getDefaultSession())\n                        .setSystemProperty(DISTRIBUTED_SORT, \"false\")\n                        .build(),\n                output(\n                        node(SortNode.class,\n                                project(\n                                        ImmutableMap.of(\"name\", expression(\"name\")),\n                                        topNationsByKey()))));\n\n        // aggregation that has to be executed in a single step\n        assertPlan(\n                \"SELECT array_agg(name ORDER BY name) FROM (SELECT * FROM nation ORDER BY nationkey LIMIT 5)\",\n                output(\n                        node(AggregationNode.class,\n                                project(\n                                        ImmutableMap.of(\"name\", expression(\"name\")),\n                                        topNationsByKey()))));\n    }\n\n    @Test\n    public void testTrivialProjectionOverDistributedSource()\n    {\n        // projection is executed with the distribution of its source, and the streams are gathered above it\n        assertPlan(\n                \"SELECT b, row_number() OVER (ORDER BY b) FROM (VALUES (1, 2)) t(a, b) WHERE a < 10\",\n                output(\n                        node(WindowNode.class,\n                                exchange(LOCAL, GATHER,\n                                        project(\n                                                ImmutableMap.of(\"b\", expression(\"b\")),\n                                                filter(\n                                                        \"a < 10\",\n                                                        exchange(LOCAL, REPARTITION,\n                                                                values(\"a\", \"b\"))))))));\n\n        assertPlan(\n                \"SELECT b, row_number() OVER (PARTITION BY b ORDER BY b) FROM (VALUES (1, 2)) t(a, b) WHERE a < 10\",\n                anyTree(\n                        node(WindowNode.class,\n                                exchange(LOCAL, REPARTITION, ImmutableList.of(), ImmutableSet.of(\"b\"),\n                                        project(\n                                                ImmutableMap.of(\"b\", expression(\"b\")),\n                                                filter(\n                                                        \"a < 10\",\n                                                        exchange(LOCAL, REPARTITION,\n                                                                values(\"a\", \"b\"))))))));\n    }\n\n    @Test\n    public void testTrivialProjectionBelowPartitionedParent()\n    {\n        // only the hash partitioning exchange above the projection is needed\n        assertPlan(\n                \"SELECT row_number() OVER (PARTITION BY regionkey) FROM (SELECT * FROM nation ORDER BY nationkey LIMIT 5)\",\n                anyTree(\n                        node(RowNumberNode.class,\n                                exchange(LOCAL, REPARTITION, ImmutableList.of(), ImmutableSet.of(\"regionkey\"),\n                                        project(\n                                                ImmutableMap.of(\"regionkey\", expression(\"regionkey\")),\n                                                topNationsByKey())))));\n\n        assertPlan(\n                \"SELECT name, rank() OVER (PARTITION BY regionkey ORDER BY name) FROM (SELECT * FROM nation ORDER BY nationkey LIMIT 5)\",\n                anyTree(\n                        node(WindowNode.class,\n                                exchange(LOCAL, REPARTITION, ImmutableList.of(), ImmutableSet.of(\"regionkey\"),\n                                        project(\n                                                ImmutableMap.of(\"regionkey\", expression(\"regionkey\"), \"name\", expression(\"name\")),\n                                                topNationsByKey())))));\n    }\n\n    @Test\n    public void testTrivialProjectionBelowParallelParent()\n    {\n        // parent benefits from multiple streams, so round robin exchange is kept below the projection\n        assertPlan(\n                \"SELECT count(name) FROM (SELECT * FROM nation ORDER BY nationkey LIMIT 5)\",\n                anyTree(\n                        node(AggregationNode.class,\n                                project(\n                                        ImmutableMap.of(\"name\", expression(\"name\")),\n                                        exchange(LOCAL, REPARTITION,\n                                                topNationsByKey())))));\n    }\n\n    @Test\n    public void testTrivialProjectionOverUnion()\n    {\n        // the exchange that replaces union directly provides the distribution required above the projection\n        assertPlan(\n                \"SELECT b, row_number() OVER (ORDER BY b) FROM (SELECT DISTINCT a, b FROM (VALUES (1, 2)) t(a, b) UNION ALL SELECT DISTINCT a, b FROM (VALUES (3, 4)) u(a, b))\",\n                output(\n                        node(WindowNode.class,\n                                anyNot(ExchangeNode.class,\n                                        exchange(LOCAL, GATHER,\n                                                anyTree(values(\"a\", \"b\")),\n                                                anyTree(values(\"c\", \"d\")))))));\n    }\n\n    @Test\n    public void testNonTrivialProjectionBelowSingleStreamParent()\n    {\n        // computation is still executed in parallel\n        assertPlan(\n                \"SELECT l, row_number() OVER (ORDER BY l) FROM (SELECT length(name) l FROM (SELECT * FROM nation ORDER BY nationkey LIMIT 5))\",\n                output(\n                        node(WindowNode.class,\n                                exchange(LOCAL, GATHER,\n                                        project(\n                                                ImmutableMap.of(\"l\", expression(\"length(name)\")),\n                                                exchange(LOCAL, REPARTITION,\n                                                        topNationsByKey()))))));\n    }\n\n    private static PlanMatchPattern topNationsByKey()\n    {\n        return topN(\n                5,\n                ImmutableList.of(sort(\"nationkey\", ASCENDING, LAST)),\n                FINAL,\n                anyTree(\n                        tableScan(\"nation\", ImmutableMap.of(\"name\", \"name\", \"nationkey\", \"nationkey\", \"regionkey\", \"regionkey\"))));\n    }\n\n    private Session spillEnabledWithJoinDistributionType("
}
~~~

**Result 9**

~~~
Edited /testbed/presto-main/src/test/java/io/prestosql/sql/planner/optimizations/TestAddExchangesPlans.java (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 10. edit

~~~
{
 "path": "/testbed/presto-main/src/test/java/io/prestosql/sql/planner/optimizations/TestAddExchangesPlans.java",
 "old": "import io.prestosql.sql.planner.plan.ExchangeNode;\nimport io.prestosql.sql.planner.plan.FilterNode;\nimport io.prestosql.sql.planner.plan.JoinNode.DistributionType;\nimport io.prestosql.sql.planner.plan.MarkDistinctNode;\nimport io.prestosql.sql.planner.plan.ValuesNode;\n",
 "new": "import io.prestosql.sql.planner.plan.AggregationNode;\nimport io.prestosql.sql.planner.plan.ExchangeNode;\nimport io.prestosql.sql.planner.plan.FilterNode;\nimport io.prestosql.sql.planner.plan.JoinNode.DistributionType;\nimport io.prestosql.sql.planner.plan.MarkDistinctNode;\nimport io.prestosql.sql.planner.plan.RowNumberNode;\nimport io.prestosql.sql.planner.plan.SortNode;\nimport io.prestosql.sql.planner.plan.ValuesNode;\nimport io.prestosql.sql.planner.plan.WindowNode;\n"
}
~~~

**Result 10**

~~~
Edited /testbed/presto-main/src/test/java/io/prestosql/sql/planner/optimizations/TestAddExchangesPlans.java (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 11. edit

~~~
{
 "path": "/testbed/presto-main/src/test/java/io/prestosql/sql/planner/optimizations/TestAddExchangesPlans.java",
 "old": "import static io.prestosql.SystemSessionProperties.IGNORE_DOWNSTREAM_PREFERENCES;",
 "new": "import static io.prestosql.SystemSessionProperties.DISTRIBUTED_SORT;\nimport static io.prestosql.SystemSessionProperties.IGNORE_DOWNSTREAM_PREFERENCES;"
}
~~~

**Result 11**

~~~
Edited /testbed/presto-main/src/test/java/io/prestosql/sql/planner/optimizations/TestAddExchangesPlans.java (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 12. edit

~~~
{
 "path": "/testbed/presto-main/src/test/java/io/prestosql/sql/planner/optimizations/TestAddExchangesPlans.java",
 "old": "import static io.prestosql.sql.planner.plan.ExchangeNode.Type.REPARTITION;",
 "new": "import static io.prestosql.sql.planner.plan.ExchangeNode.Type.GATHER;\nimport static io.prestosql.sql.planner.plan.ExchangeNode.Type.REPARTITION;"
}
~~~

**Result 12**

~~~
Edited /testbed/presto-main/src/test/java/io/prestosql/sql/planner/optimizations/TestAddExchangesPlans.java (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 13. bash

~~~
{
 "command": "cd /testbed; git status --short; (time mvn -o -q -pl presto-main -am test -Dtest=TestAddExchangesPlans -DfailIfNoTests=false -Dair.check.skip-all=true) > /tmp/o.txt 2>&1; grep -v \"^\\s*at \" /tmp/o.txt | cut -c1-220 | head -330",
 "timeout_s": 2400
}
~~~

**Result 13**

~~~
exit code 0, 76.7s
 M presto-main/src/test/java/io/prestosql/sql/planner/optimizations/TestAddExchangesPlans.java
[ERROR] Tests run: 12, Failures: 6, Errors: 0, Skipped: 0, Time elapsed: 9.617 s <<< FAILURE! - in io.prestosql.sql.planner.optimizations.TestAddExchangesPlans
[ERROR] testNonTrivialProjectionBelowSingleStreamParent(io.prestosql.sql.planner.optimizations.TestAddExchangesPlans)  Time elapsed: 0.7 s  <<< FAILURE!
java.lang.AssertionError:
Plan does not match, expected [

- node(OutputNode)
    - node(WindowNode)
        - node(ExchangeNode)
            ExchangeMatcher{scope=LOCAL, type=GATHER, orderBy=[], partitionedBy=[]}
            - node(ProjectNode)
                bind l -> length(name)
                - node(ExchangeNode)
                    ExchangeMatcher{scope=LOCAL, type=REPARTITION, orderBy=[], partitionedBy=[]}
                    - node(TopNNode)
                        TopNMatcher{count=5, orderBy=[nationkey ASCENDING NULLS LAST], step=FINAL}
                        - anyTree
                            - node(TableScanNode)
                                TableScanMatcher{expectedTableName=nation}
                                bind name -> Column nation:name
                                bind nationkey -> Column nation:nationkey
                                bind regionkey -> Column nation:regionkey

] but found [

Output[l, _col1]
?   Layout: [length:bigint, row_number_15:bigint]
?   l := length
?   _col1 := row_number_15
?? Window[order by (length ASC_NULLS_LAST)]
   ?   Layout: [length:bigint, row_number_15:bigint]
   ?   row_number_15 := row_number() RANGE UNBOUNDED_PRECEDING CURRENT_ROW
   ?? LocalExchange[SINGLE] ()
      ?   Layout: [length:bigint]
      ?? Project[]
         ?   Layout: [length:bigint]
         ?   length := length("name")
         ?? Project[]
            ?   Layout: [name:varchar(25)]
            ?? LocalExchange[ROUND_ROBIN] ()
               ?   Layout: [nationkey:bigint, name:varchar(25)]
               ?? TopN[5 by (nationkey ASC_NULLS_LAST)]
                  ?   Layout: [nationkey:bigint, name:varchar(25)]
                  ?? LocalExchange[SINGLE] ()
                     ?   Layout: [nationkey:bigint, name:varchar(25)]
                     ?? TopNPartial[5 by (nationkey ASC_NULLS_LAST)]
                        ?   Layout: [nationkey:bigint, name:varchar(25)]
                        ?? TableScan[tpch:nation:sf0.01]
                               Layout: [nationkey:bigint, name:varchar(25)]
                               nationkey := tpch:nationkey
                               name := tpch:name

] which resolves to [

Output[l, _col1]
?   Layout: [length:bigint, row_number_15:bigint]
?   l := length
?   _col1 := row_number_15
?? Window[order by (length ASC_NULLS_LAST)]
   ?   Layout: [length:bigint, row_number_15:bigint]
   ?   row_number_15 := row_number() RANGE UNBOUNDED_PRECEDING CURRENT_ROW
   ?? LocalExchange[SINGLE] ()
      ?   Layout: [length:bigint]
      ?? Project[]
         ?   Layout: [length:bigint]
         ?   length := length("name")
         ?? Project[]
            ?   Layout: [name:varchar(25)]
            ?? LocalExchange[ROUND_ROBIN] ()
               ?   Layout: [nationkey:bigint, name:varchar(25)]
               ?? TopN[5 by (nationkey ASC_NULLS_LAST)]
                  ?   Layout: [nationkey:bigint, name:varchar(25)]
                  ?? LocalExchange[SINGLE] ()
                     ?   Layout: [nationkey:bigint, name:varchar(25)]
                     ?? TopNPartial[5 by (nationkey ASC_NULLS_LAST)]
                        ?   Layout: [nationkey:bigint, name:varchar(25)]
                        ?? TableScan[tpch:nation:sf0.01]
                               Layout: [nationkey:bigint, name:varchar(25)]
                               nationkey := tpch:nationkey
                               name := tpch:name

]

[ERROR] testTrivialProjectionBelowParallelParent(io.prestosql.sql.planner.optimizations.TestAddExchangesPlans)  Time elapsed: 0.176 s  <<< FAILURE!
java.lang.AssertionError:
Plan does not match, expected [

- anyTree
    - node(AggregationNode)
        - node(ProjectNode)
            bind name -> name
            - node(ExchangeNode)
                ExchangeMatcher{scope=LOCAL, type=REPARTITION, orderBy=[], partitionedBy=[]}
                - node(TopNNode)
                    TopNMatcher{count=5, orderBy=[nationkey ASCENDING NULLS LAST], step=FINAL}
                    - anyTree
                        - node(TableScanNode)
                            TableScanMatcher{expectedTableName=nation}
                            bind name -> Column nation:name
                            bind nationkey -> Column nation:nationkey
                            bind regionkey -> Column nation:regionkey

] but found [

Output[_col0]
?   Layout: [count:bigint]
?   _col0 := count
?? Aggregate(FINAL)
   ?   Layout: [count:bigint]
   ?   count := count("count_17")
   ?? LocalExchange[SINGLE] ()
      ?   Layout: [count_17:bigint]
      ?? Aggregate(PARTIAL)
         ?   Layout: [count_17:bigint]
         ?   count_17 := count("name")
         ?? Project[]
            ?   Layout: [name:varchar(25)]
            ?? LocalExchange[ROUND_ROBIN] ()
               ?   Layout: [nationkey:bigint, name:varchar(25)]
               ?? TopN[5 by (nationkey ASC_NULLS_LAST)]
                  ?   Layout: [nationkey:bigint, name:varchar(25)]
                  ?? LocalExchange[SINGLE] ()
                     ?   Layout: [nationkey:bigint, name:varchar(25)]
                     ?? TopNPartial[5 by (nationkey ASC_NULLS_LAST)]
                        ?   Layout: [nationkey:bigint, name:varchar(25)]
                        ?? TableScan[tpch:nation:sf0.01]
                               Layout: [nationkey:bigint, name:varchar(25)]
                               nationkey := tpch:nationkey
                               name := tpch:name

] which resolves to [

Output[_col0]
?   Layout: [count:bigint]
?   _col0 := count
?? Aggregate(FINAL)
   ?   Layout: [count:bigint]
   ?   count := count("count_17")
   ?? LocalExchange[SINGLE] ()
      ?   Layout: [count_17:bigint]
      ?? Aggregate(PARTIAL)
         ?   Layout: [count_17:bigint]
         ?   count_17 := count("name")
         ?? Project[]
            ?   Layout: [name:varchar(25)]
            ?? LocalExchange[ROUND_ROBIN] ()
               ?   Layout: [nationkey:bigint, name:varchar(25)]
               ?? TopN[5 by (nationkey ASC_NULLS_LAST)]
                  ?   Layout: [nationkey:bigint, name:varchar(25)]
                  ?? LocalExchange[SINGLE] ()
                     ?   Layout: [nationkey:bigint, name:varchar(25)]
                     ?? TopNPartial[5 by (nationkey ASC_NULLS_LAST)]
                        ?   Layout: [nationkey:bigint, name:varchar(25)]
                        ?? TableScan[tpch:nation:sf0.01]
                               Layout: [nationkey:bigint, name:varchar(25)]
                               nationkey := tpch:nationkey
                               name := tpch:name

]

[ERROR] testTrivialProjectionBelowPartitionedParent(io.prestosql.sql.planner.optimizations.TestAddExchangesPlans)  Time elapsed: 0.062 s  <<< FAILURE!
java.lang.AssertionError:
Plan does not match, expected [

- anyTree
    - node(RowNumberNode)
        - node(ExchangeNode)
            ExchangeMatcher{scope=LOCAL, type=REPARTITION, orderBy=[], partitionedBy=[regionkey]}
            - node(ProjectNode)
                bind regionkey -> regionkey
                - node(TopNNode)
                    TopNMatcher{count=5, orderBy=[nationkey ASCENDING NULLS LAST], step=FINAL}
                    - anyTree
                        - node(TableScanNode)
                            TableScanMatcher{expectedTableName=nation}
                            bind name -> Column nation:name
                            bind nationkey -> Column nation:nationkey
                            bind regionkey -> Column nation:regionkey

] but found [

Output[_col0]
?   Layout: [row_number_13:bigint]
?   _col0 := row_number_13
?? Project[]
   ?   Layout: [row_number_13:bigint]
   ?? RowNumber[partition by (regionkey)][$hashvalue]
      ?   Layout: [regionkey:bigint, $hashvalue:bigint, row_number_13:bigint]
      ?   row_number_13 := row_number()
      ?? LocalExchange[HASH][$hashvalue] ("regionkey")
         ?   Layout: [regionkey:bigint, $hashvalue:bigint]
         ?? Project[]
            ?   Layout: [regionkey:bigint, $hashvalue_18:bigint]
            ?? LocalExchange[ROUND_ROBIN] ()
               ?   Layout: [nationkey:bigint, regionkey:bigint, $hashvalue_18:bigint]
               ?? TopN[5 by (nationkey ASC_NULLS_LAST)]
                  ?   Layout: [nationkey:bigint, regionkey:bigint, $hashvalue_19:bigint]
                  ?? LocalExchange[SINGLE] ()
                     ?   Layout: [nationkey:bigint, regionkey:bigint, $hashvalue_19:bigint]
                     ?? Project[]
                        ?   Layout: [nationkey:bigint, regionkey:bigint, $hashvalue_20:bigint]
                        ?   $hashvalue_20 := combine_hash(bigint '0', COALESCE("$operator$hash_code"("regionkey"), 0))
                        ?? TopNPartial[5 by (nationkey ASC_NULLS_LAST)]
                           ?   Layout: [nationkey:bigint, regionkey:bigint]
                           ?? TableScan[tpch:nation:sf0.01]
                                  Layout: [nationkey:bigint, regionkey:bigint]
                                  nationkey := tpch:nationkey
                                  regionkey := tpch:regionkey

] which resolves to [

Output[_col0]
?   Layout: [row_number_13:bigint]
?   _col0 := row_number_13
?? Project[]
   ?   Layout: [row_number_13:bigint]
   ?? RowNumber[partition by (regionkey)][$hashvalue]
      ?   Layout: [regionkey:bigint, $hashvalue:bigint, row_number_13:bigint]
      ?   row_number_13 := row_number()
      ?? LocalExchange[HASH][$hashvalue] ("regionkey")
         ?   Layout: [regionkey:bigint, $hashvalue:bigint]
         ?? Project[]
            ?   Layout: [regionkey:bigint, $hashvalue_18:bigint]
            ?? LocalExchange[ROUND_ROBIN] ()
               ?   Layout: [nationkey:bigint, regionkey:bigint, $hashvalue_18:bigint]
               ?? TopN[5 by (nationkey ASC_NULLS_LAST)]
                  ?   Layout: [nationkey:bigint, regionkey:bigint, $hashvalue_19:bigint]
                  ?? LocalExchange[SINGLE] ()
                     ?   Layout: [nationkey:bigint, regionkey:bigint, $hashvalue_19:bigint]
                     ?? Project[]
                        ?   Layout: [nationkey:bigint, regionkey:bigint, $hashvalue_20:bigint]
                        ?   $hashvalue_20 := combine_hash(bigint '0', COALESCE("$operator$hash_code"("regionkey"), 0))
                        ?? TopNPartial[5 by (nationkey ASC_NULLS_LAST)]
                           ?   Layout: [nationkey:bigint, regionkey:bigint]
                           ?? TableScan[tpch:nation:sf0.01]
                                  Layout: [nationkey:bigint, regionkey:bigint]
                                  nationkey := tpch:nationkey
                                  regionkey := tpch:regionkey

]

[ERROR] testTrivialProjectionBelowSingleStreamParent(io.prestosql.sql.planner.optimizations.TestAddExchangesPlans)  Time elapsed: 0.119 s  <<< FAILURE!
java.lang.AssertionError:
Plan does not match, expected [

- node(OutputNode)
    - node(WindowNode)
        - node(ProjectNode)
            bind name -> name
            - node(TopNNode)
                TopNMatcher{count=5, orderBy=[nationkey ASCENDING NULLS LAST], step=FINAL}
                - anyTree
                    - node(TableScanNode)
                        TableScanMatcher{expectedTableName=nation}
                        bind name -> Column nation:name
                        bind nationkey -> Column nation:nationkey
                        bind regionkey -> Column nation:regionkey

] but found [

Output[name, _col1]
?   Layout: [name:varchar(25), row_number_13:bigint]
?   _col1 := row_number_13
?? Window[order by (name ASC_NULLS_LAST)]
   ?   Layout: [name:varchar(25), row_number_13:bigint]
   ?   row_number_13 := row_number() RANGE UNBOUNDED_PRECEDING CURRENT_ROW
   ?? LocalExchange[SINGLE] ()
      ?   Layout: [name:varchar(25)]
      ?? Project[]
         ?   Layout: [name:varchar(25)]
         ?? LocalExchange[ROUND_ROBIN] ()
            ?   Layout: [nationkey:bigint, name:varchar(25)]
            ?? TopN[5 by (nationkey ASC_NULLS_LAST)]
               ?   Layout: [nationkey:bigint, name:varchar(25)]
               ?? LocalExchange[SINGLE] ()
                  ?   Layout: [nationkey:bigint, name:varchar(25)]
                  ?? TopNPartial[5 by (nationkey ASC_NULLS_LAST)]
                     ?   Layout: [nationkey:bigint, name:varchar(25)]
                     ?? TableScan[tpch:nation:sf0.01]
                            Layout: [nationkey:bigint, name:varchar(25)]
                            nationkey := tpch:nationkey
                            name := tpch:name

] which resolves to [

Output[name, _col1]
?   Layout: [name:varchar(25), row_number_13:bigint]
?   _col1 := row_number_13
?? Window[order by (name ASC_NULLS_LAST)]
   ?   Layout: [name:varchar(25), row_number_13:bigint]
   ?   row_number_13 := row_number() RANGE UNBOUNDED_PRECEDING CURRENT_ROW
   ?? LocalExchange[SINGLE] ()
      ?   Layout: [name:varchar(25)]
      ?? Project[]
         ?   Layout: [name:varchar(25)]
         ?? LocalExchange[ROUND_ROBIN] ()
            ?   Layout: [nationkey:bigint, name:varchar(25)]
            ?? TopN[5 by (nationkey ASC_NULLS_LAST)]
               ?   Layout: [nationkey:bigint, name:varchar(25)]
               ?? LocalExchange[SINGLE] ()
                  ?   Layout: [nationkey:bigint, name:varchar(25)]
                  ?? TopNPartial[5 by (nationkey ASC_NULLS_LAST)]
                     ?   Layout: [nationkey:bigint, name:varchar(25)]
                     ?? TableScan[tpch:nation:sf0.01]
                            Layout: [nationkey:bigint, name:varchar(25)]
                            nationkey := tpch:nationkey
                            name := tpch:name

]

[ERROR] testTrivialProjectionOverUnion(io.prestosql.sql.planner.optimizations.TestAddExchangesPlans)  Time elapsed: 0.228 s  <<< FAILURE!
java.lang.AssertionError:
Plan does not match, expected [

- node(OutputNode)
    - node(WindowNode)
        - node
            NotPlanNodeMatcher{excludedNodeClass=class io.prestosql.sql.planner.plan.ExchangeNode}
            - node(ExchangeNode)
                ExchangeMatcher{scope=LOCAL, type=GATHER, orderBy=[], partitionedBy=[]}
                - anyTree
                    - node(ValuesNode)
                        ValuesMatcher{outputSymbolAliases={a=0, b=1}, expectedOutputSymbolCount=Optional[2], expectedRows=Optional.empty}
                - anyTree
                    - node(ValuesNode)
                        ValuesMatcher{outputSymbolAliases={c=0, d=1}, expectedOutputSymbolCount=Optional[2], expectedRows=Optional.empty}

] but found [

Output[b, _col1]
?   Layout: [b_21:integer, row_number:bigint]

~~~

#### 14. bash

~~~
cd /testbed; grep -v "^\s*at " /tmp/o.txt | cut -c1-220 | sed -n '/testTrivialProjectionOverUnion(/,$p' | sed -n 20,65p;  grep -v "^\s*at " /tmp/o.txt | cut -c1-220 | sed -n '/testTrivialProjectionOverDist/,$p' | sed -n 1,60p
~~~

**Result 14**

~~~
exit code 0, 0.2s
Output[b, _col1]
?   Layout: [b_21:integer, row_number:bigint]
?   b := b_21
?   _col1 := row_number
?? Window[order by (b_21 ASC_NULLS_LAST)]
   ?   Layout: [b_21:integer, row_number:bigint]
   ?   row_number := row_number() RANGE UNBOUNDED_PRECEDING CURRENT_ROW
   ?? LocalExchange[SINGLE] ()
      ?   Layout: [b_21:integer]
      ?? Project[]
      ?  ?   Layout: [field_0:integer]
      ?  ?? Aggregate(FINAL)[field, field_0][$hashvalue]
      ?     ?   Layout: [field:integer, field_0:integer, $hashvalue:bigint]
      ?     ?? LocalExchange[HASH][$hashvalue] ("field", "field_0")
      ?        ?   Layout: [field:integer, field_0:integer, $hashvalue:bigint]
      ?        ?? Aggregate(PARTIAL)[field, field_0][$hashvalue_35]
      ?           ?   Layout: [field:integer, field_0:integer, $hashvalue_35:bigint]
      ?           ?? Project[]
      ?              ?   Layout: [field:integer, field_0:integer, $hashvalue_35:bigint]
      ?              ?   $hashvalue_35 := combine_hash(combine_hash(bigint '0', COALESCE("$operator$hash_code"("field"), 0)), COALESCE("$operator$hash_code"("field_0"), 0))
      ?              ?? Values
      ?                     Layout: [field:integer, field_0:integer]
      ?                     (1, 2)
      ?? Project[]
         ?   Layout: [field_9:integer]
         ?? Aggregate(FINAL)[field_8, field_9][$hashvalue_36]
            ?   Layout: [field_8:integer, field_9:integer, $hashvalue_36:bigint]
            ?? LocalExchange[HASH][$hashvalue_36] ("field_8", "field_9")
               ?   Layout: [field_8:integer, field_9:integer, $hashvalue_36:bigint]
               ?? Aggregate(PARTIAL)[field_8, field_9][$hashvalue_37]
                  ?   Layout: [field_8:integer, field_9:integer, $hashvalue_37:bigint]
                  ?? Project[]
                     ?   Layout: [field_8:integer, field_9:integer, $hashvalue_37:bigint]
                     ?   $hashvalue_37 := combine_hash(combine_hash(bigint '0', COALESCE("$operator$hash_code"("field_8"), 0)), COALESCE("$operator$hash_code"("field_9"), 0))
                     ?? Values
                            Layout: [field_8:integer, field_9:integer]
                            (3, 4)

] which resolves to [

Output[b, _col1]
?   Layout: [b_21:integer, row_number:bigint]
?   b := b_21
?   _col1 := row_number
?? Window[order by (b_21 ASC_NULLS_LAST)]
   ?   Layout: [b_21:integer, row_number:bigint]
[ERROR] testTrivialProjectionOverDistributedSource(io.prestosql.sql.planner.optimizations.TestAddExchangesPlans)  Time elapsed: 0.282 s  <<< FAILURE!
java.lang.AssertionError:
Plan does not match, expected [

- anyTree
    - node(WindowNode)
        - node(ExchangeNode)
            ExchangeMatcher{scope=LOCAL, type=REPARTITION, orderBy=[], partitionedBy=[b]}
            - node(ProjectNode)
                bind b -> b
                - node(FilterNode)
                    FilterMatcher{predicate=("a" < 10)}
                    - node(ExchangeNode)
                        ExchangeMatcher{scope=LOCAL, type=REPARTITION, orderBy=[], partitionedBy=[]}
                        - node(ValuesNode)
                            ValuesMatcher{outputSymbolAliases={a=0, b=1}, expectedOutputSymbolCount=Optional[2], expectedRows=Optional.empty}

] but found [

Output[b, _col1]
?   Layout: [field_0:integer, row_number:bigint]
?   b := field_0
?   _col1 := row_number
?? Project[]
   ?   Layout: [field_0:integer, row_number:bigint]
   ?? Window[partition by (field_0), order by (field_0 ASC_NULLS_LAST)][$hashvalue]
      ?   Layout: [field_0:integer, $hashvalue:bigint, row_number:bigint]
      ?   row_number := row_number() RANGE UNBOUNDED_PRECEDING CURRENT_ROW
      ?? LocalExchange[HASH][$hashvalue] ("field_0")
         ?   Layout: [field_0:integer, $hashvalue:bigint]
         ?? FilterProject[filterPredicate = ("field" < 10)]
            ?   Layout: [field_0:integer, $hashvalue_15:bigint]
            ?? LocalExchange[ROUND_ROBIN] ()
               ?   Layout: [field:integer, field_0:integer, $hashvalue_15:bigint]
               ?? Project[]
                  ?   Layout: [field:integer, field_0:integer, $hashvalue_16:bigint]
                  ?   $hashvalue_16 := combine_hash(bigint '0', COALESCE("$operator$hash_code"("field_0"), 0))
                  ?? Values
                         Layout: [field:integer, field_0:integer]
                         (1, 2)

] which resolves to [

Output[b, _col1]
?   Layout: [field_0:integer, row_number:bigint]
?   b := field_0
?   _col1 := row_number
?? Project[]
   ?   Layout: [field_0:integer, row_number:bigint]
   ?? Window[partition by (field_0), order by (field_0 ASC_NULLS_LAST)][$hashvalue]
      ?   Layout: [field_0:integer, $hashvalue:bigint, row_number:bigint]
      ?   row_number := row_number() RANGE UNBOUNDED_PRECEDING CURRENT_ROW
      ?? LocalExchange[HASH][$hashvalue] ("field_0")
         ?   Layout: [field_0:integer, $hashvalue:bigint]
         ?? FilterProject[filterPredicate = ("field" < 10)]
            ?   Layout: [field_0:integer, $hashvalue_15:bigint]
            ?? LocalExchange[ROUND_ROBIN] ()
               ?   Layout: [field:integer, field_0:integer, $hashvalue_15:bigint]
               ?? Project[]
                  ?   Layout: [field:integer, field_0:integer, $hashvalue_16:bigint]

~~~

#### 15. bash

~~~
cd /testbed; grep -n "topNationsByKey()\|values(\"a\", \"b\")\|testTrivialProjectionOverUnion" presto-main/src/test/java/io/prestosql/sql/planner/optimizations/TestAddExchangesPlans.java
~~~

**Result 15**

~~~
exit code 0, 0.2s
299:                                        topNationsByKey()))));
308:                                        topNationsByKey()))));
320:                                        topNationsByKey()))));
329:                                        topNationsByKey()))));
346:                                                                values("a", "b"))))))));
358:                                                                values("a", "b"))))))));
372:                                                topNationsByKey())))));
381:                                                topNationsByKey())))));
395:                                                topNationsByKey())))));
399:    public void testTrivialProjectionOverUnion()
408:                                                anyTree(values("a", "b")),
424:                                                        topNationsByKey()))))));
427:    private static PlanMatchPattern topNationsByKey()

~~~

#### 16. edit

~~~
{
 "path": "/testbed/presto-main/src/test/java/io/prestosql/sql/planner/optimizations/TestAddExchangesPlans.java",
 "old": "topNationsByKey()",
 "new": "topNationsByKey(\"name\")",
 "replace_all": true
}
~~~

**Result 16**

~~~
Edited /testbed/presto-main/src/test/java/io/prestosql/sql/planner/optimizations/TestAddExchangesPlans.java (9 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 17. edit

~~~
{
 "path": "/testbed/presto-main/src/test/java/io/prestosql/sql/planner/optimizations/TestAddExchangesPlans.java",
 "old": "    private static PlanMatchPattern topNationsByKey(\"name\")\n    {\n        return topN(\n                5,\n                ImmutableList.of(sort(\"nationkey\", ASCENDING, LAST)),\n                FINAL,\n                anyTree(\n                        tableScan(\"nation\", ImmutableMap.of(\"name\", \"name\", \"nationkey\", \"nationkey\", \"regionkey\", \"regionkey\"))));\n    }",
 "new": "    private static PlanMatchPattern topNationsByKey(String... columns)\n    {\n        ImmutableMap.Builder<String, String> columnReferences = ImmutableMap.<String, String>builder()\n                .put(\"nationkey\", \"nationkey\");\n        for (String column : columns) {\n            columnReferences.put(column, column);\n        }\n        return topN(\n                5,\n                ImmutableList.of(sort(\"nationkey\", ASCENDING, LAST)),\n                FINAL,\n                anyTree(\n                        tableScan(\"nation\", columnReferences.build())));\n    }"
}
~~~

**Result 17**

~~~
Edited /testbed/presto-main/src/test/java/io/prestosql/sql/planner/optimizations/TestAddExchangesPlans.java (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 18. edit

~~~
{
 "path": "/testbed/presto-main/src/test/java/io/prestosql/sql/planner/optimizations/TestAddExchangesPlans.java",
 "old": "                                                ImmutableMap.of(\"regionkey\", expression(\"regionkey\")),\n                                                topNationsByKey(\"name\"))))));",
 "new": "                                                ImmutableMap.of(\"regionkey\", expression(\"regionkey\")),\n                                                topNationsByKey(\"regionkey\"))))));"
}
~~~

**Result 18**

~~~
Edited /testbed/presto-main/src/test/java/io/prestosql/sql/planner/optimizations/TestAddExchangesPlans.java (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 19. edit

~~~
{
 "path": "/testbed/presto-main/src/test/java/io/prestosql/sql/planner/optimizations/TestAddExchangesPlans.java",
 "old": "                                                ImmutableMap.of(\"regionkey\", expression(\"regionkey\"), \"name\", expression(\"name\")),\n                                                topNationsByKey(\"name\"))))));",
 "new": "                                                ImmutableMap.of(\"regionkey\", expression(\"regionkey\"), \"name\", expression(\"name\")),\n                                                topNationsByKey(\"regionkey\", \"name\"))))));"
}
~~~

**Result 19**

~~~
Edited /testbed/presto-main/src/test/java/io/prestosql/sql/planner/optimizations/TestAddExchangesPlans.java (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 20. edit

~~~
{
 "path": "/testbed/presto-main/src/test/java/io/prestosql/sql/planner/optimizations/TestAddExchangesPlans.java",
 "old": "                                exchange(LOCAL, REPARTITION, ImmutableList.of(), ImmutableSet.of(\"b\"),\n                                        project(\n                                                ImmutableMap.of(\"b\", expression(\"b\")),\n                                                filter(\n                                                        \"a < 10\",\n                                                        exchange(LOCAL, REPARTITION,\n                                                                values(\"a\", \"b\"))))))));",
 "new": "                                exchange(LOCAL, REPARTITION, ImmutableList.of(), ImmutableSet.of(\"b\"),\n                                        project(\n                                                ImmutableMap.of(\"b\", expression(\"b\")),\n                                                filter(\n                                                        \"a < 10\",\n                                                        exchange(LOCAL, REPARTITION,\n                                                                anyTree(values(\"a\", \"b\")))))))));"
}
~~~

**Result 20**

~~~
Edited /testbed/presto-main/src/test/java/io/prestosql/sql/planner/optimizations/TestAddExchangesPlans.java (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 21. edit

~~~
{
 "path": "/testbed/presto-main/src/test/java/io/prestosql/sql/planner/optimizations/TestAddExchangesPlans.java",
 "old": "                                                ImmutableMap.of(\"l\", expression(\"length(name)\")),\n                                                exchange(LOCAL, REPARTITION,\n                                                        topNationsByKey(\"name\")))))));",
 "new": "                                                ImmutableMap.of(\"l\", expression(\"length(name)\")),\n                                                project(\n                                                        ImmutableMap.of(\"name\", expression(\"name\")),\n                                                        exchange(LOCAL, REPARTITION,\n                                                                topNationsByKey(\"name\"))))))));"
}
~~~

**Result 21**

~~~
Edited /testbed/presto-main/src/test/java/io/prestosql/sql/planner/optimizations/TestAddExchangesPlans.java (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 22. edit

~~~
{
 "path": "/testbed/presto-main/src/test/java/io/prestosql/sql/planner/optimizations/TestAddExchangesPlans.java",
 "old": "    public void testTrivialProjectionOverUnion()\n    {\n        // the exchange that replaces union directly provides the distribution required above the projection\n        assertPlan(\n                \"SELECT b, row_number() OVER (ORDER BY b) FROM (SELECT DISTINCT a, b FROM (VALUES (1, 2)) t(a, b) UNION ALL SELECT DISTINCT a, b FROM (VALUES (3, 4)) u(a, b))\",\n                output(\n                        node(WindowNode.class,\n                                anyNot(ExchangeNode.class,\n                                        exchange(LOCAL, GATHER,\n                                                anyTree(values(\"a\", \"b\")),\n                                                anyTree(values(\"c\", \"d\")))))));\n    }",
 "new": "    public void testTrivialProjectionPassesPartitioningPreference()\n    {\n        // aggregation is partitioned on the subset of grouping keys preferred by window, so no exchange is needed between them\n        assertPlan(\n                \"SELECT rank() OVER (PARTITION BY a ORDER BY c) FROM (SELECT a, b, count(*) c FROM (VALUES (1, 2)) t(a, b) GROUP BY a, b)\",\n                anyTree(\n                        node(WindowNode.class,\n                                project(\n                                        node(ProjectNode.class,\n                                                node(AggregationNode.class,\n                                                        exchange(LOCAL, REPARTITION, ImmutableList.of(), ImmutableSet.of(\"a\"),\n                                                                anyTree(values(\"a\", \"b\")))))))));\n    }"
}
~~~

**Result 22**

~~~
Edited /testbed/presto-main/src/test/java/io/prestosql/sql/planner/optimizations/TestAddExchangesPlans.java (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 23. edit

~~~
{
 "path": "/testbed/presto-main/src/test/java/io/prestosql/sql/planner/optimizations/TestAddExchangesPlans.java",
 "old": "import io.prestosql.sql.planner.plan.RowNumberNode;",
 "new": "import io.prestosql.sql.planner.plan.ProjectNode;\nimport io.prestosql.sql.planner.plan.RowNumberNode;"
}
~~~

**Result 23**

~~~
Edited /testbed/presto-main/src/test/java/io/prestosql/sql/planner/optimizations/TestAddExchangesPlans.java (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 24. bash

~~~
{
 "command": "cd /testbed; mvn -o -q -pl presto-main -am test -Dtest=TestAddExchangesPlans -DfailIfNoTests=false -Dair.check.skip-all=true > /tmp/o.txt 2>&1; grep \"^\\[ERROR\\]\" /tmp/o.txt | cut -c1-200 | head -20;  grep -v \"^\\s*at \" /tmp/o.txt | cut -c1-180 | sed -n '/PartitioningPreference(\\|testNonTriv.*(\\|ParallelParent(/,/which resolves/p' | head -150",
 "timeout_s": 2400
}
~~~

**Result 24**

~~~
exit code 0, 63.8s
[ERROR] Tests run: 12, Failures: 3, Errors: 0, Skipped: 0, Time elapsed: 7.81 s <<< FAILURE! - in io.prestosql.sql.planner.optimizations.TestAddExchangesPlans
[ERROR] testTrivialProjectionBelowSingleStreamParent(io.prestosql.sql.planner.optimizations.TestAddExchangesPlans)  Time elapsed: 0.105 s  <<< FAILURE!
[ERROR] testTrivialProjectionBelowPartitionedParent(io.prestosql.sql.planner.optimizations.TestAddExchangesPlans)  Time elapsed: 0.106 s  <<< FAILURE!
[ERROR] testTrivialProjectionPassesPartitioningPreference(io.prestosql.sql.planner.optimizations.TestAddExchangesPlans)  Time elapsed: 0.216 s  <<< FAILURE!
[ERROR] Failures:
[ERROR]   TestAddExchangesPlans.testTrivialProjectionBelowPartitionedParent:366->BasePlanTest.assertPlan:108->BasePlanTest.assertPlan:120->BasePlanTest.assertPlan:139->BasePlanTest.lambda$assertPlan$2
[ERROR]   TestAddExchangesPlans.testTrivialProjectionBelowSingleStreamParent:294->BasePlanTest.assertPlan:108->BasePlanTest.assertPlan:120->BasePlanTest.assertPlan:139->BasePlanTest.lambda$assertPlan$
[ERROR]   TestAddExchangesPlans.testTrivialProjectionPassesPartitioningPreference:403->BasePlanTest.assertPlan:108->BasePlanTest.assertPlan:120->BasePlanTest.assertPlan:139->BasePlanTest.lambda$assert
[ERROR] Tests run: 12, Failures: 3, Errors: 0, Skipped: 0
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
[ERROR] testTrivialProjectionPassesPartitioningPreference(io.prestosql.sql.planner.optimizations.TestAddExchangesPlans)  Time elapsed: 0.216 s  <<< FAILURE!
java.lang.AssertionError:
Plan does not match, expected [

- anyTree
    - node(WindowNode)
        - node(ProjectNode)
            - node(ProjectNode)
                - node(AggregationNode)
                    - node(ExchangeNode)
                        ExchangeMatcher{scope=LOCAL, type=REPARTITION, orderBy=[], partitionedBy=[a]}
                        - anyTree
                            - node(ValuesNode)
                                ValuesMatcher{outputSymbolAliases={a=0, b=1}, expectedOutputSymbolCount=Optional[2], expectedRows=Optional.empty}

] but found [

Output[_col0]
?   Layout: [rank:bigint]
?   _col0 := rank
?? Project[]
   ?   Layout: [rank:bigint]
   ?? Window[partition by (field), order by (count ASC_NULLS_LAST)][$hashvalue_27]
      ?   Layout: [field:integer, count:bigint, $hashvalue_27:bigint, rank:bigint]
      ?   rank := rank() RANGE UNBOUNDED_PRECEDING CURRENT_ROW
      ?? Project[]
         ?   Layout: [field:integer, count:bigint, $hashvalue_27:bigint]
         ?   $hashvalue_27 := combine_hash(bigint '0', COALESCE("$operator$hash_code"("field"), 0))
         ?? Aggregate(FINAL)[field, field_0][$hashvalue]
            ?   Layout: [field:integer, field_0:integer, $hashvalue:bigint, count:bigint]
            ?   count := count("count_23")
            ?? LocalExchange[HASH][$hashvalue_24] ("field")
               ?   Layout: [field:integer, field_0:integer, count_23:bigint, $hashvalue:bigint, $hashvalue_24:bigint]
               ?? Project[]
                  ?   Layout: [field:integer, field_0:integer, $hashvalue_25:bigint, count_23:bigint, $hashvalue_26:bigint]
                  ?   $hashvalue_26 := combine_hash(bigint '0', COALESCE("$operator$hash_code"("field"), 0))
                  ?? Aggregate(PARTIAL)[field, field_0][$hashvalue_25]
                     ?   Layout: [field:integer, field_0:integer, $hashvalue_25:bigint, count_23:bigint]
                     ?   count_23 := count(*)
                     ?? Project[]
                        ?   Layout: [field:integer, field_0:integer, $hashvalue_25:bigint]
                        ?   $hashvalue_25 := combine_hash(combine_hash(bigint '0', COALESCE("$operator$hash_code"("field"), 0)), COALESCE("$operator$hash_code"("field_0"), 0))
                        ?? Values
                               Layout: [field:integer, field_0:integer]
                               (1, 2)

] which resolves to [

~~~

#### 25. edit

~~~
{
 "path": "/testbed/presto-main/src/test/java/io/prestosql/sql/planner/optimizations/TestAddExchangesPlans.java",
 "old": "                                project(\n                                        node(ProjectNode.class,\n                                                node(AggregationNode.class,\n                                                        exchange(LOCAL, REPARTITION, ImmutableList.of(), ImmutableSet.of(\"a\"),\n                                                                anyTree(values(\"a\", \"b\")))))))));",
 "new": "                                project(\n                                        node(AggregationNode.class,\n                                                exchange(LOCAL, REPARTITION, ImmutableList.of(), ImmutableSet.of(\"a\"),\n                                                        anyTree(values(\"a\", \"b\"))))))));"
}
~~~

**Result 25**

~~~
Edited /testbed/presto-main/src/test/java/io/prestosql/sql/planner/optimizations/TestAddExchangesPlans.java (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 26. edit

~~~
{
 "path": "/testbed/presto-main/src/test/java/io/prestosql/sql/planner/optimizations/TestAddExchangesPlans.java",
 "old": "import io.prestosql.sql.planner.plan.ProjectNode;\n",
 "new": ""
}
~~~

**Result 26**

~~~
Edited /testbed/presto-main/src/test/java/io/prestosql/sql/planner/optimizations/TestAddExchangesPlans.java (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 27. edit

~~~
{
 "path": "/testbed/presto-main/src/main/java/io/prestosql/sql/planner/optimizations/AddLocalExchanges.java",
 "old": "        //\n        // Nodes that always require a single stream\n        //\n",
 "new": "        @Override\n        public PlanWithProperties visitProject(ProjectNode node, StreamPreferredProperties parentPreferences)\n        {\n            boolean unpartitionedParallelismPreferred = parentPreferences.isParallelPreferred() && !parentPreferences.getPartitioningColumns().isPresent();\n            if (isTrivialProjection(node) && !unpartitionedParallelismPreferred) {\n                // A trivial projection does not benefit from parallelism, so execute it with the distribution of its source.\n                // If that does not satisfy the parent's requirements, a single exchange is added above the projection.\n                // The parent's preferences are still passed down, so that the source can satisfy them on its own if it needs an exchange anyway.\n                return planAndEnforceChildren(\n                        node,\n                        parentPreferences.withoutPreference(),\n                        parentPreferences);\n            }\n\n            // Either the projection itself or its parent benefits from parallelism.\n            return visitPlan(node, parentPreferences);\n        }\n\n        //\n        // Nodes that always require a single stream\n        //\n"
}
~~~

**Result 27**

~~~
Edited /testbed/presto-main/src/main/java/io/prestosql/sql/planner/optimizations/AddLocalExchanges.java (1 replacement(s)).
~~~

#### 28. edit

~~~
{
 "path": "/testbed/presto-main/src/main/java/io/prestosql/sql/planner/optimizations/AddLocalExchanges.java",
 "old": "            // plan the node using the preferred properties\n            PlanWithProperties result",
 "new": "            if (requiredProperties.isSingleStreamPreferred() && isTrivialProjection(node)) {\n                // There is no point in parallelizing a trivial projection only to gather its output immediately\n                preferredProperties = requiredProperties;\n            }\n\n            // plan the node using the preferred properties\n            PlanWithProperties result"
}
~~~

**Result 28**

~~~
Edited /testbed/presto-main/src/main/java/io/prestosql/sql/planner/optimizations/AddLocalExchanges.java (1 replacement(s)).
~~~

#### 29. edit

~~~
{
 "path": "/testbed/presto-main/src/main/java/io/prestosql/sql/planner/optimizations/AddLocalExchanges.java",
 "old": "    private static class PlanWithProperties\n    {",
 "new": "    /**\n     * Checks whether the projection only prunes, renames or reorders symbols.\n     */\n    private static boolean isTrivialProjection(PlanNode node)\n    {\n        return node instanceof ProjectNode &&\n                ((ProjectNode) node).getAssignments().getExpressions().stream()\n                        .allMatch(SymbolReference.class::isInstance);\n    }\n\n    private static class PlanWithProperties\n    {"
}
~~~

**Result 29**

~~~
Edited /testbed/presto-main/src/main/java/io/prestosql/sql/planner/optimizations/AddLocalExchanges.java (1 replacement(s)).
~~~

#### 30. edit

~~~
{
 "path": "/testbed/presto-main/src/main/java/io/prestosql/sql/planner/optimizations/AddLocalExchanges.java",
 "old": "import io.prestosql.sql.planner.plan.RowNumberNode;",
 "new": "import io.prestosql.sql.planner.plan.ProjectNode;\nimport io.prestosql.sql.planner.plan.RowNumberNode;"
}
~~~

**Result 30**

~~~
Edited /testbed/presto-main/src/main/java/io/prestosql/sql/planner/optimizations/AddLocalExchanges.java (1 replacement(s)).
~~~

#### 31. edit

~~~
{
 "path": "/testbed/presto-main/src/main/java/io/prestosql/sql/planner/optimizations/AddLocalExchanges.java",
 "old": "import io.prestosql.sql.planner.plan.WindowNode;\n",
 "new": "import io.prestosql.sql.planner.plan.WindowNode;\nimport io.prestosql.sql.tree.SymbolReference;\n"
}
~~~

**Result 31**

~~~
Edited /testbed/presto-main/src/main/java/io/prestosql/sql/planner/optimizations/AddLocalExchanges.java (1 replacement(s)).
~~~

#### 32. bash

~~~
{
 "command": "cd /testbed; mvn -o -q -pl presto-main -am test -Dtest='io.prestosql.sql.planner.**,io.prestosql.sql.query.**' -DfailIfNoTests=false -Dair.check.skip-all=true > /tmp/o.txt 2>&1; echo $?; grep \"^\\[ERROR\\]\\|COMPILATION\" /tmp/o.txt | cut -c1-250 | head -40; grep -h -o 'testsuite [^>]*' presto-main/target/surefire-reports/TEST-*.xml | grep -o ' tests=\"[0-9]*\"' | head; grep -v \"^\\s*at \" /tmp/o.txt | cut -c1-180 | grep -A110 \"<<< FAIL\" | head -250",
 "timeout_s": 3400
}
~~~

#### 33. bash

~~~
cd /testbed; find presto-benchto-benchmarks presto-tests -path '*test/java*' \( -name "*CostBasedPlan*" -o -name "TestEventListener.java" \); grep -rn "ROUND_ROBIN" presto-benchto-benchmarks/src/test/resources | wc -l
~~~

**Result 32**

~~~
exit code 0, 201.4s
1
[ERROR] Tests run: 958, Failures: 1, Errors: 0, Skipped: 0, Time elapsed: 130.805 s <<< FAILURE! - in TestSuite
[ERROR] testTrivialProjectionBelowParallelParent(io.prestosql.sql.planner.optimizations.TestAddExchangesPlans)  Time elapsed: 0.14 s  <<< FAILURE!
[ERROR] Failures:
[ERROR]   TestAddExchangesPlans.testTrivialProjectionBelowParallelParent:388->BasePlanTest.assertPlan:108->BasePlanTest.assertPlan:120->BasePlanTest.assertPlan:139->BasePlanTest.lambda$assertPlan$2:141 Plan does not match, expected [
[ERROR] Tests run: 958, Failures: 1, Errors: 0, Skipped: 0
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
 tests="958"
 tests="12"
 tests="1"
[ERROR] Tests run: 958, Failures: 1, Errors: 0, Skipped: 0, Time elapsed: 130.805 s <<< FAILURE! - in TestSuite
[ERROR] testTrivialProjectionBelowParallelParent(io.prestosql.sql.planner.optimizations.TestAddExchangesPlans)  Time elapsed: 0.14 s  <<< FAILURE!
java.lang.AssertionError:
Plan does not match, expected [

- anyTree
    - node(AggregationNode)
        - node(ProjectNode)
            bind name -> name
            - node(ExchangeNode)
                ExchangeMatcher{scope=LOCAL, type=REPARTITION, orderBy=[], partitionedBy=[]}
                - node(TopNNode)
                    TopNMatcher{count=5, orderBy=[nationkey ASCENDING NULLS LAST], step=FINAL}
                    - anyTree
                        - node(TableScanNode)
                            TableScanMatcher{expectedTableName=nation}
                            bind nationkey -> Column nation:nationkey
                            bind name -> Column nation:name

] but found [

Output[_col0]
?   Layout: [count:bigint]
?   _col0 := count
?? Aggregate
   ?   Layout: [count:bigint]
   ?   count := count("name")
   ?? Project[]
      ?   Layout: [name:varchar(25)]
      ?? TopN[5 by (nationkey ASC_NULLS_LAST)]
         ?   Layout: [nationkey:bigint, name:varchar(25)]
         ?? LocalExchange[SINGLE] ()
            ?   Layout: [nationkey:bigint, name:varchar(25)]
            ?? TopNPartial[5 by (nationkey ASC_NULLS_LAST)]
               ?   Layout: [nationkey:bigint, name:varchar(25)]
               ?? TableScan[tpch:nation:sf0.01]
                      Layout: [nationkey:bigint, name:varchar(25)]
                      nationkey := tpch:nationkey
                      name := tpch:name

] which resolves to [

Output[_col0]
?   Layout: [count:bigint]
?   _col0 := count
?? Aggregate
   ?   Layout: [count:bigint]
   ?   count := count("name")
   ?? Project[]
      ?   Layout: [name:varchar(25)]
      ?? TopN[5 by (nationkey ASC_NULLS_LAST)]
         ?   Layout: [nationkey:bigint, name:varchar(25)]
         ?? LocalExchange[SINGLE] ()
            ?   Layout: [nationkey:bigint, name:varchar(25)]
            ?? TopNPartial[5 by (nationkey ASC_NULLS_LAST)]
               ?   Layout: [nationkey:bigint, name:varchar(25)]
               ?? TableScan[tpch:nation:sf0.01]
                      Layout: [nationkey:bigint, name:varchar(25)]
                      nationkey := tpch:nationkey
                      name := tpch:name

]

[ERROR] Failures:
[ERROR]   TestAddExchangesPlans.testTrivialProjectionBelowParallelParent:388->BasePlanTest.assertPlan:108->BasePlanTest.assertPlan:120->BasePlanTest.assertPlan:139->BasePlanTest.la

- anyTree
    - node(AggregationNode)
        - node(ProjectNode)
            bind name -> name
            - node(ExchangeNode)
                ExchangeMatcher{scope=LOCAL, type=REPARTITION, orderBy=[], partitionedBy=[]}
                - node(TopNNode)
                    TopNMatcher{count=5, orderBy=[nationkey ASCENDING NULLS LAST], step=FINAL}
                    - anyTree
                        - node(TableScanNode)
                            TableScanMatcher{expectedTableName=nation}
                            bind nationkey -> Column nation:nationkey
                            bind name -> Column nation:name

] but found [

Output[_col0]
?   Layout: [count:bigint]
?   _col0 := count
?? Aggregate
   ?   Layout: [count:bigint]
   ?   count := count("name")
   ?? Project[]
      ?   Layout: [name:varchar(25)]
      ?? TopN[5 by (nationkey ASC_NULLS_LAST)]
         ?   Layout: [nationkey:bigint, name:varchar(25)]
         ?? LocalExchange[SINGLE] ()
            ?   Layout: [nationkey:bigint, name:varchar(25)]
            ?? TopNPartial[5 by (nationkey ASC_NULLS_LAST)]
               ?   Layout: [nationkey:bigint, name:varchar(25)]
               ?? TableScan[tpch:nation:sf0.01]
                      Layout: [nationkey:bigint, name:varchar(25)]
                      nationkey := tpch:nationkey
                      name := tpch:name

] which resolves to [

Output[_col0]
?   Layout: [count:bigint]
?   _col0 := count
?? Aggregate
   ?   Layout: [count:bigint]
   ?   count := count("name")
   ?? Project[]
      ?   Layout: [name:varchar(25)]
      ?? TopN[5 by (nationkey ASC_NULLS_LAST)]

~~~

**Result 33**

~~~
exit code 0, 0.2s
presto-benchto-benchmarks/src/test/java/io/prestosql/sql/planner/AbstractCostBasedPlanTest.java
presto-benchto-benchmarks/src/test/java/io/prestosql/sql/planner/TestTpchCostBasedPlan.java
presto-benchto-benchmarks/src/test/java/io/prestosql/sql/planner/TestTpcdsCostBasedPlan.java
presto-tests/src/test/java/io/prestosql/execution/TestEventListener.java
38

~~~

**Solver note**

~~~
Global decomposable aggregations do benefit from parallel input, since partial aggregation runs below the gather, so my shortcut in planAndEnforce is too broad. I'll move the preference into the single-stream parents.


~~~

#### 34. edit

~~~
{
 "path": "/testbed/presto-main/src/main/java/io/prestosql/sql/planner/optimizations/AddLocalExchanges.java",
 "old": "            if (requiredProperties.isSingleStreamPreferred() && isTrivialProjection(node)) {\n                // There is no point in parallelizing a trivial projection only to gather its output immediately\n                preferredProperties = requiredProperties;\n            }\n\n",
 "new": ""
}
~~~

**Result 34**

~~~
Edited /testbed/presto-main/src/main/java/io/prestosql/sql/planner/optimizations/AddLocalExchanges.java (1 replacement(s)).
~~~

#### 35. bash

~~~
cd /testbed; F=presto-main/src/main/java/io/prestosql/sql/planner/optimizations/AddLocalExchanges.java; grep -n "singleStream()" -B4 -A3 $F; grep -n "hasSingleNodeExecutionPreference\|boolean isDecomposable\|hasDefaultOutput" -A14 presto-main/src/main/java/io/prestosql/sql/planner/plan/AggregationNode.java
~~~

**Result 35**

~~~
exit code 0, 0.2s
165-            // Although explain analyze discards all output, we want to maintain the behavior
166-            // of a normal output node, so declare the node to be order sensitive
167-            return planAndEnforceChildren(
168-                    node,
169:                    singleStream().withOrderSensitivity(),
170:                    singleStream().withOrderSensitivity());
171-        }
172-
173-        @Override
--
211-                return sortPlan;
212-            }
213-            // sort requires that all data be in one stream
214-            // this node changes the input organization completely, so we do not pass through parent preferences
215:            return planAndEnforceChildren(node, singleStream(), defaultParallelism(session));
216-        }
217-
218-        @Override
219-        public PlanWithProperties visitStatisticsWriterNode(StatisticsWriterNode node, StreamPreferredProperties context)
220-        {
221-            // analyze finish requires that all data be in one stream
222-            // this node changes the input organization completely, so we do not pass through parent preferences
223:            return planAndEnforceChildren(node, singleStream(), defaultParallelism(session));
224-        }
225-
226-        @Override
227-        public PlanWithProperties visitTableFinish(TableFinishNode node, StreamPreferredProperties parentPreferences)
228-        {
229-            // table commit requires that all data be in one stream
230-            // this node changes the input organization completely, so we do not pass through parent preferences
231:            return planAndEnforceChildren(node, singleStream(), defaultParallelism(session));
232-        }
233-
234-        @Override
--
244-            // final topN requires that all data be in one stream
245-            // also, a final changes the input organization completely, so we do not pass through parent preferences
246-            return planAndEnforceChildren(
247-                    node,
248:                    singleStream(),
249-                    defaultParallelism(session));
250-        }
251-
--
266-            // final limit requires that all data be in one stream
267-            // also, a final changes the input organization completely, so we do not pass through parent preferences
268-            return planAndEnforceChildren(
269-                    node,
270:                    singleStream(),
271-                    defaultParallelism(session));
272-        }
273-
--
282-                preferredProperties = parentPreferences.withDefaultParallelism(session);
283-            }
284-            else {
285-                // a final changes the input organization completely, so we do not pass through parent preferences
286:                requiredProperties = singleStream();
287-                preferredProperties = defaultParallelism(session);
288-            }
289-
--
292-
293-        @Override
294-        public PlanWithProperties visitEnforceSingleRow(EnforceSingleRowNode node, StreamPreferredProperties parentPreferences)
295-        {
296:            return planAndEnforceChildren(node, singleStream(), defaultParallelism(session));
297-        }
298-
299-        //
--
305-        {
306-            checkState(node.getStep() == AggregationNode.Step.SINGLE, "step of aggregation is expected to be SINGLE, but it is %s", node.getStep());
307-
308-            if (node.hasSingleNodeExecutionPreference(metadata)) {
309:                return planAndEnforceChildren(node, singleStream(), defaultParallelism(session));
310-            }
311-
312-            List<Symbol> groupingKeys = node.getGroupingKeys();
--
480-            StreamPreferredProperties requiredProperties;
481-            if (node.isOrderSensitive()) {
482-                // for an order sensitive RowNumberNode pass the orderSensitive context
483-                verify(node.getPartitionBy().isEmpty(), "unexpected partitioning");
484:                requiredProperties = singleStream().withOrderSensitivity();
485-            }
486-            else {
487-                requiredProperties = parentPreferences.withDefaultParallelism(session).withPartitioning(node.getPartitionBy());
--
525-                    requiredProperties = exactlyPartitionedOn(node.getPartitioningScheme().get().getPartitioning().getColumns());
526-                    preferredProperties = requiredProperties;
527-                }
528-                else {
529:                    requiredProperties = singleStream();
530-                    preferredProperties = defaultParallelism(session);
531-                }
532-            }
533-            else {
534:                requiredProperties = singleStream();
535-                preferredProperties = defaultParallelism(session);
536-            }
537-            return planAndEnforceChildren(node, requiredProperties, preferredProperties);
--
648-            if (getTaskConcurrency(session) > 1) {
649-                buildPreference = exactlyPartitionedOn(buildHashSymbols);
650-            }
651-            else {
652:                buildPreference = singleStream();
653-            }
654-            PlanWithProperties build = planAndEnforce(node.getRight(), buildPreference, buildPreference);
655-
--
664-                    defaultParallelism(session),
665-                    parentPreferences.constrainTo(node.getSource().getOutputSymbols()).withDefaultParallelism(session));
666-
667-            // this filter source consumes the input completely, so we do not pass through parent preferences
668:            PlanWithProperties filteringSource = planAndEnforce(node.getFilteringSource(), singleStream(), singleStream());
669-
670-            return rebaseAndDeriveProperties(node, ImmutableList.of(source, filteringSource));
671-        }
--
678-                    defaultParallelism(session),
679-                    parentPreferences.constrainTo(node.getLeft().getOutputSymbols())
680-                            .withDefaultParallelism(session));
681-
682:            PlanWithProperties build = planAndEnforce(node.getRight(), singleStream(), singleStream());
683-
684-            return rebaseAndDeriveProperties(node, ImmutableList.of(probe, build));
685-        }
121:    public boolean hasDefaultOutput()
122-    {
123-        return hasEmptyGroupingSet() && (step.isOutputPartial() || step == SINGLE);
124-    }
125-
126-    public boolean hasEmptyGroupingSet()
127-    {
128-        return !groupingSets.getGlobalGroupingSets().isEmpty();
129-    }
130-
131-    public boolean hasNonEmptyGroupingSet()
132-    {
133-        return groupingSets.getGroupingSetCount() > groupingSets.getGlobalGroupingSets().size();
134-    }
135-
--
221:    public boolean isDecomposable(Metadata metadata)
222-    {
223-        boolean hasOrderBy = getAggregations().values().stream()
224-                .map(Aggregation::getOrderingScheme)
225-                .anyMatch(Optional::isPresent);
226-
227-        boolean hasDistinct = getAggregations().values().stream()
228-                .anyMatch(Aggregation::isDistinct);
229-
230-        boolean decomposableFunctions = getAggregations().values().stream()
231-                .map(Aggregation::getResolvedFunction)
232-                .map(metadata::getAggregationFunctionMetadata)
233-                .map(AggregationFunctionMetadata::getIntermediateType)
234-                .allMatch(Optional::isPresent);
235-
--
239:    public boolean hasSingleNodeExecutionPreference(Metadata metadata)
240-    {
241-        // There are two kinds of aggregations the have single node execution preference:
242-        //
243-        // 1. aggregations with only empty grouping sets like
244-        //
245-        // SELECT count(*) FROM lineitem;
246-        //
247-        // there is no need for distributed aggregation. Single node FINAL aggregation will suffice,
248-        // since all input have to be aggregated into one line output.
249-        //
250-        // 2. aggregations that must produce default output and are not decomposable, we cannot distribute them.
251:        return (hasEmptyGroupingSet() && !hasNonEmptyGroupingSet()) || (hasDefaultOutput() && !isDecomposable(metadata));
252-    }
253-
254-    public boolean isStreamable()
255-    {
256-        return ImmutableSet.copyOf(preGroupedSymbols).equals(ImmutableSet.copyOf(groupingSets.getGroupingKeys()))
257-                && groupingSets.getGroupingSetCount() == 1
258-                && groupingSets.getGlobalGroupingSets().isEmpty();
259-    }
260-
261-    public static GroupingSetDescriptor globalAggregation()
262-    {
263-        return singleGroupingSet(ImmutableList.of());
264-    }
265-

~~~

#### 36. edit

~~~
{
 "path": "/testbed/presto-main/src/main/java/io/prestosql/sql/planner/optimizations/AddLocalExchanges.java",
 "old": "            if (node.hasSingleNodeExecutionPreference(metadata)) {\n                return planAndEnforceChildren(node, singleStream(), defaultParallelism(session));\n            }",
 "new": "            if (node.hasSingleNodeExecutionPreference(metadata)) {\n                // partial aggregation, if possible, is going to be pushed below the gathering exchange, so it benefits from parallelism\n                return planAndEnforceChildren(\n                        node,\n                        singleStream(),\n                        node.isDecomposable(metadata) ? defaultParallelism(session) : parallelismBelowGather(node.getSource()));\n            }"
}
~~~

**Result 36**

~~~
Edited /testbed/presto-main/src/main/java/io/prestosql/sql/planner/optimizations/AddLocalExchanges.java (1 replacement(s)).
~~~

#### 37. edit

~~~
{
 "path": "/testbed/presto-main/src/main/java/io/prestosql/sql/planner/optimizations/AddLocalExchanges.java",
 "old": "            return planAndEnforceChildren(node, singleStream(), defaultParallelism(session));",
 "new": "            return planAndEnforceChildren(node, singleStream(), parallelismBelowGather(node.getSource()));",
 "replace_all": true
}
~~~

**Result 37**

~~~
Edited /testbed/presto-main/src/main/java/io/prestosql/sql/planner/optimizations/AddLocalExchanges.java (4 replacement(s)).
~~~

#### 38. edit

~~~
{
 "path": "/testbed/presto-main/src/main/java/io/prestosql/sql/planner/optimizations/AddLocalExchanges.java",
 "old": "                    singleStream(),\n                    defaultParallelism(session));",
 "new": "                    singleStream(),\n                    parallelismBelowGather(node.getSource()));",
 "replace_all": true
}
~~~

**Result 38**

~~~
Edited /testbed/presto-main/src/main/java/io/prestosql/sql/planner/optimizations/AddLocalExchanges.java (2 replacement(s)).
~~~

#### 39. edit

~~~
{
 "path": "/testbed/presto-main/src/main/java/io/prestosql/sql/planner/optimizations/AddLocalExchanges.java",
 "old": "                preferredProperties = defaultParallelism(session);",
 "new": "                preferredProperties = parallelismBelowGather(node.getSource());",
 "replace_all": true
}
~~~

**Result 39**

~~~
Edited /testbed/presto-main/src/main/java/io/prestosql/sql/planner/optimizations/AddLocalExchanges.java (3 replacement(s)).
~~~

#### 40. edit

~~~
{
 "path": "/testbed/presto-main/src/main/java/io/prestosql/sql/planner/optimizations/AddLocalExchanges.java",
 "old": "        private PlanWithProperties planAndEnforceChildren(",
 "new": "        /**\n         * Preferred properties for the source of a node that requires a single stream.\n         * There is no point in parallelizing a trivial projection only to gather its output immediately.\n         */\n        private StreamPreferredProperties parallelismBelowGather(PlanNode source)\n        {\n            return isTrivialProjection(source) ? singleStream() : defaultParallelism(session);\n        }\n\n        private PlanWithProperties planAndEnforceChildren("
}
~~~

**Result 40**

~~~
Edited /testbed/presto-main/src/main/java/io/prestosql/sql/planner/optimizations/AddLocalExchanges.java (1 replacement(s)).
~~~

#### 41. bash

~~~
{
 "command": "cd /testbed; git diff presto-main/src/main; sed -i 's/x/x/' /dev/null; mvn -o -q -pl presto-main,presto-benchto-benchmarks -am test -Dtest='io.prestosql.sql.planner.**,io.prestosql.sql.query.**' -DfailIfNoTests=false -Dair.check.skip-all=true > /tmp/o.txt 2>&1; echo $?; grep \"^\\[ERROR\\]\\|COMPILATION\" /tmp/o.txt | cut -c1-300 | head -40; ls presto-benchto-benchmarks/target; grep -h -o '<testsuite [^>]*' presto-main/target/surefire-reports/TEST-TestSuite.xml presto-benchto-benchmarks/target/surefire-reports/TEST*.xml | grep -o ' \\(tests\\|failures\\|errors\\)=\"[0-9]*\"'",
 "timeout_s": 3500
}
~~~

**Result 41**

~~~
exit code 0, 191.7s
diff --git a/presto-main/src/main/java/io/prestosql/sql/planner/optimizations/AddLocalExchanges.java b/presto-main/src/main/java/io/prestosql/sql/planner/optimizations/AddLocalExchanges.java
index 25c568303b..39ee8247c3 100644
--- a/presto-main/src/main/java/io/prestosql/sql/planner/optimizations/AddLocalExchanges.java
+++ b/presto-main/src/main/java/io/prestosql/sql/planner/optimizations/AddLocalExchanges.java
@@ -45,6 +45,7 @@ import io.prestosql.sql.planner.plan.MarkDistinctNode;
 import io.prestosql.sql.planner.plan.OutputNode;
 import io.prestosql.sql.planner.plan.PlanNode;
 import io.prestosql.sql.planner.plan.PlanVisitor;
+import io.prestosql.sql.planner.plan.ProjectNode;
 import io.prestosql.sql.planner.plan.RowNumberNode;
 import io.prestosql.sql.planner.plan.SemiJoinNode;
 import io.prestosql.sql.planner.plan.SortNode;
@@ -56,6 +57,7 @@ import io.prestosql.sql.planner.plan.TopNNode;
 import io.prestosql.sql.planner.plan.TopNRowNumberNode;
 import io.prestosql.sql.planner.plan.UnionNode;
 import io.prestosql.sql.planner.plan.WindowNode;
+import io.prestosql.sql.tree.SymbolReference;

 import java.util.ArrayList;
 import java.util.Iterator;
@@ -168,6 +170,24 @@ public class AddLocalExchanges
                     singleStream().withOrderSensitivity());
         }

+        @Override
+        public PlanWithProperties visitProject(ProjectNode node, StreamPreferredProperties parentPreferences)
+        {
+            boolean unpartitionedParallelismPreferred = parentPreferences.isParallelPreferred() && !parentPreferences.getPartitioningColumns().isPresent();
+            if (isTrivialProjection(node) && !unpartitionedParallelismPreferred) {
+                // A trivial projection does not benefit from parallelism, so execute it with the distribution of its source.
+                // If that does not satisfy the parent's requirements, a single exchange is added above the projection.
+                // The parent's preferences are still passed down, so that the source can satisfy them on its own if it needs an exchange anyway.
+                return planAndEnforceChildren(
+                        node,
+                        parentPreferences.withoutPreference(),
+                        parentPreferences);
+            }
+
+            // Either the projection itself or its parent benefits from parallelism.
+            return visitPlan(node, parentPreferences);
+        }
+
         //
         // Nodes that always require a single stream
         //
@@ -192,7 +212,7 @@ public class AddLocalExchanges
             }
             // sort requires that all data be in one stream
             // this node changes the input organization completely, so we do not pass through parent preferences
-            return planAndEnforceChildren(node, singleStream(), defaultParallelism(session));
+            return planAndEnforceChildren(node, singleStream(), parallelismBelowGather(node.getSource()));
         }

         @Override
@@ -200,7 +220,7 @@ public class AddLocalExchanges
         {
             // analyze finish requires that all data be in one stream
             // this node changes the input organization completely, so we do not pass through parent preferences
-            return planAndEnforceChildren(node, singleStream(), defaultParallelism(session));
+            return planAndEnforceChildren(node, singleStream(), parallelismBelowGather(node.getSource()));
         }

         @Override
@@ -208,7 +228,7 @@ public class AddLocalExchanges
         {
             // table commit requires that all data be in one stream
             // this node changes the input organization completely, so we do not pass through parent preferences
-            return planAndEnforceChildren(node, singleStream(), defaultParallelism(session));
+            return planAndEnforceChildren(node, singleStream(), parallelismBelowGather(node.getSource()));
         }

         @Override
@@ -226,7 +246,7 @@ public class AddLocalExchanges
             return planAndEnforceChildren(
                     node,
                     singleStream(),
-                    defaultParallelism(session));
+                    parallelismBelowGather(node.getSource()));
         }

         @Override
@@ -248,7 +268,7 @@ public class AddLocalExchanges
             return planAndEnforceChildren(
                     node,
                     singleStream(),
-                    defaultParallelism(session));
+                    parallelismBelowGather(node.getSource()));
         }

         @Override
@@ -264,7 +284,7 @@ public class AddLocalExchanges
             else {
                 // a final changes the input organization completely, so we do not pass through parent preferences
                 requiredProperties = singleStream();
-                preferredProperties = defaultParallelism(session);
+                preferredProperties = parallelismBelowGather(node.getSource());
             }

             return planAndEnforceChildren(node, requiredProperties, preferredProperties);
@@ -273,7 +293,7 @@ public class AddLocalExchanges
         @Override
         public PlanWithProperties visitEnforceSingleRow(EnforceSingleRowNode node, StreamPreferredProperties parentPreferences)
         {
-            return planAndEnforceChildren(node, singleStream(), defaultParallelism(session));
+            return planAndEnforceChildren(node, singleStream(), parallelismBelowGather(node.getSource()));
         }

         //
@@ -286,7 +306,11 @@ public class AddLocalExchanges
             checkState(node.getStep() == AggregationNode.Step.SINGLE, "step of aggregation is expected to be SINGLE, but it is %s", node.getStep());

             if (node.hasSingleNodeExecutionPreference(metadata)) {
-                return planAndEnforceChildren(node, singleStream(), defaultParallelism(session));
+                // partial aggregation, if possible, is going to be pushed below the gathering exchange, so it benefits from parallelism
+                return planAndEnforceChildren(
+                        node,
+                        singleStream(),
+                        node.isDecomposable(metadata) ? defaultParallelism(session) : parallelismBelowGather(node.getSource()));
             }

             List<Symbol> groupingKeys = node.getGroupingKeys();
@@ -507,12 +531,12 @@ public class AddLocalExchanges
                 }
                 else {
                     requiredProperties = singleStream();
-                    preferredProperties = defaultParallelism(session);
+                    preferredProperties = parallelismBelowGather(node.getSource());
                 }
             }
             else {
                 requiredProperties = singleStream();
-                preferredProperties = defaultParallelism(session);
+                preferredProperties = parallelismBelowGather(node.getSource());
             }
             return planAndEnforceChildren(node, requiredProperties, preferredProperties);
         }
@@ -684,6 +708,15 @@ public class AddLocalExchanges
         // Helpers
         //

+        /**
+         * Preferred properties for the source of a node that requires a single stream.
+         * There is no point in parallelizing a trivial projection only to gather its output immediately.
+         */
+        private StreamPreferredProperties parallelismBelowGather(PlanNode source)
+        {
+            return isTrivialProjection(source) ? singleStream() : defaultParallelism(session);
+        }
+
         private PlanWithProperties planAndEnforceChildren(PlanNode node, StreamPreferredProperties requiredProperties, StreamPreferredProperties preferredProperties)
         {
             // plan and enforce each child, but strip any requirement not in terms of symbols produced from the child
@@ -783,6 +816,16 @@ public class AddLocalExchanges
         }
     }

+    /**
+     * Checks whether the projection only prunes, renames or reorders symbols.
+     */
+    private static boolean isTrivialProjection(PlanNode node)
+    {
+        return node instanceof ProjectNode &&
+                ((ProjectNode) node).getAssignments().getExpressions().stream()
+                        .allMatch(SymbolReference.class::isInstance);
+    }
+
     private static class PlanWithProperties
     {
         private final PlanNode node;
/usr/bin/sed: couldn't edit /dev/null: not a regular file
1
[ERROR] Failed to execute goal on project presto-testing: Could not resolve dependencies for project io.prestosql:presto-testing:jar:333-SNAPSHOT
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
ls: cannot access 'presto-benchto-benchmarks/target': No such file or directory
/usr/bin/grep: presto-benchto-benchmarks/target/surefire-reports/TEST*.xml: No such file or directory
 tests="958"
 errors="0"
 failures="0"

~~~

**Transport notice**

~~~
Usage limit reached.
~~~

Session interrupted (HTTP 429).

## Submitted run

Claude Code 2.1.355 · Claude Opus 5.6 · high effort

Transport retry by Claude Code.

Transport retry by Claude Code.

Transport retry by Claude Code.

Transport retry by Claude Code.

Transport retry by Claude Code.

Transport retry by Claude Code.

Transport retry by Claude Code.

Transport retry by Claude Code.

Transport retry by Claude Code.

Transport retry by Claude Code.

**Transport notice**

~~~
Upstream connection failed (HTTP 502).
~~~

Session interrupted (HTTP 502).

### Retry after connection failure

Claude Code 2.1.355 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
cd /testbed; git log --oneline | head -3; git status --short | head; F=$(find . -name AddLocalExchanges.java); echo $F; cat $F; grep -rl "AddLocalExchanges\|LocalExchange\|localExchange" --include=*.java . | grep -i test
~~~

#### 2. bash

~~~
cd /testbed; F=$(find . -name AddLocalExchanges.java); git log --oneline -- $F | head -20; git log --oneline -S"isIdentity" | head; cat $(find . -name ProjectNode.java) $(find . -name Assignments.java | head -1); cat $(find . -name StreamPropertyDerivations.java) | sed -n 90,330p
~~~

**Result 1**

~~~
exit code 0, 1.3s
19abcb7dde Quote special row field names containing special characters
b1a2969882 Skip whitespace padded char data mapping test for Kudu
4d80836fb8 Verify data integrity in exchanges
./presto-main/src/main/java/io/prestosql/sql/planner/optimizations/AddLocalExchanges.java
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

import com.google.common.collect.ImmutableList;
import com.google.common.collect.ImmutableSet;
import com.google.common.collect.Lists;
import io.prestosql.Session;
import io.prestosql.execution.warnings.WarningCollector;
import io.prestosql.metadata.Metadata;
import io.prestosql.spi.connector.ConstantProperty;
import io.prestosql.spi.connector.GroupingProperty;
import io.prestosql.spi.connector.LocalProperty;
import io.prestosql.spi.connector.SortingProperty;
import io.prestosql.sql.planner.Partitioning;
import io.prestosql.sql.planner.PartitioningScheme;
import io.prestosql.sql.planner.PlanNodeIdAllocator;
import io.prestosql.sql.planner.Symbol;
import io.prestosql.sql.planner.SymbolAllocator;
import io.prestosql.sql.planner.TypeAnalyzer;
import io.prestosql.sql.planner.TypeProvider;
import io.prestosql.sql.planner.optimizations.StreamPropertyDerivations.StreamProperties;
import io.prestosql.sql.planner.plan.AggregationNode;
import io.prestosql.sql.planner.plan.ApplyNode;
import io.prestosql.sql.planner.plan.CorrelatedJoinNode;
import io.prestosql.sql.planner.plan.DistinctLimitNode;
import io.prestosql.sql.planner.plan.EnforceSingleRowNode;
import io.prestosql.sql.planner.plan.ExchangeNode;
import io.prestosql.sql.planner.plan.ExplainAnalyzeNode;
import io.prestosql.sql.planner.plan.IndexJoinNode;
import io.prestosql.sql.planner.plan.JoinNode;
import io.prestosql.sql.planner.plan.LimitNode;
import io.prestosql.sql.planner.plan.MarkDistinctNode;
import io.prestosql.sql.planner.plan.OutputNode;
import io.prestosql.sql.planner.plan.PlanNode;
import io.prestosql.sql.planner.plan.PlanVisitor;
import io.prestosql.sql.planner.plan.RowNumberNode;
import io.prestosql.sql.planner.plan.SemiJoinNode;
import io.prestosql.sql.planner.plan.SortNode;
import io.prestosql.sql.planner.plan.SpatialJoinNode;
import io.prestosql.sql.planner.plan.StatisticsWriterNode;
import io.prestosql.sql.planner.plan.TableFinishNode;
import io.prestosql.sql.planner.plan.TableWriterNode;
import io.prestosql.sql.planner.plan.TopNNode;
import io.prestosql.sql.planner.plan.TopNRowNumberNode;
import io.prestosql.sql.planner.plan.UnionNode;
import io.prestosql.sql.planner.plan.WindowNode;

import java.util.ArrayList;
import java.util.Iterator;
import java.util.List;
import java.util.Optional;
import java.util.Set;

import static com.google.common.base.Preconditions.checkArgument;
import static com.google.common.base.Preconditions.checkState;
import static com.google.common.base.Verify.verify;
import static com.google.common.collect.ImmutableList.toImmutableList;
import static com.google.common.collect.ImmutableSet.toImmutableSet;
import static io.prestosql.SystemSessionProperties.getTaskConcurrency;
import static io.prestosql.SystemSessionProperties.getTaskWriterCount;
import static io.prestosql.SystemSessionProperties.isDistributedSortEnabled;
import static io.prestosql.SystemSessionProperties.isSpillEnabled;
import static io.prestosql.sql.planner.SystemPartitioningHandle.FIXED_ARBITRARY_DISTRIBUTION;
import static io.prestosql.sql.planner.SystemPartitioningHandle.FIXED_HASH_DISTRIBUTION;
import static io.prestosql.sql.planner.SystemPartitioningHandle.SINGLE_DISTRIBUTION;
import static io.prestosql.sql.planner.optimizations.StreamPreferredProperties.any;
import static io.prestosql.sql.planner.optimizations.StreamPreferredProperties.defaultParallelism;
import static io.prestosql.sql.planner.optimizations.StreamPreferredProperties.exactlyPartitionedOn;
import static io.prestosql.sql.planner.optimizations.StreamPreferredProperties.fixedParallelism;
import static io.prestosql.sql.planner.optimizations.StreamPreferredProperties.singleStream;
import static io.prestosql.sql.planner.optimizations.StreamPropertyDerivations.StreamProperties.StreamDistribution.FIXED;
import static io.prestosql.sql.planner.optimizations.StreamPropertyDerivations.StreamProperties.StreamDistribution.SINGLE;
import static io.prestosql.sql.planner.optimizations.StreamPropertyDerivations.derivePropertiesRecursively;
import static io.prestosql.sql.planner.plan.ChildReplacer.replaceChildren;
import static io.prestosql.sql.planner.plan.ExchangeNode.Scope.LOCAL;
import static io.prestosql.sql.planner.plan.ExchangeNode.Type.GATHER;
import static io.prestosql.sql.planner.plan.ExchangeNode.Type.REPARTITION;
import static io.prestosql.sql.planner.plan.ExchangeNode.gatheringExchange;
import static io.prestosql.sql.planner.plan.ExchangeNode.mergingExchange;
import static io.prestosql.sql.planner.plan.ExchangeNode.partitionedExchange;
import static java.util.Objects.requireNonNull;
import static java.util.function.Predicate.isEqual;
import static java.util.stream.Collectors.toList;

public class AddLocalExchanges
        implements PlanOptimizer
{
    private final Metadata metadata;
    private final TypeAnalyzer typeAnalyzer;

    public AddLocalExchanges(Metadata metadata, TypeAnalyzer typeAnalyzer)
    {
        this.metadata = requireNonNull(metadata, "metadata is null");
        this.typeAnalyzer = requireNonNull(typeAnalyzer, "typeAnalyzer is null");
    }

    @Override
    public PlanNode optimi
...[23535 characters omitted]...
efaultParallelism(session),
                    parentPreferences.constrainTo(node.getLeft().getOutputSymbols()).withDefaultParallelism(session));

            if (isSpillEnabled(session)) {
                if (probe.getProperties().getDistribution() != FIXED) {
                    // Disable spill for joins over non-fixed streams as otherwise we would need to insert local exchange.
                    // Such local exchanges can hurt performance when spill is not triggered.
                    // When spill is not triggered it should not induce performance penalty.
                    node = node.withSpillable(false);
                }
                else {
                    node = node.withSpillable(true);
                }
            }

            // this build consumes the input completely, so we do not pass through parent preferences
            List<Symbol> buildHashSymbols = Lists.transform(node.getCriteria(), JoinNode.EquiJoinClause::getRight);
            StreamPreferredProperties buildPreference;
            if (getTaskConcurrency(session) > 1) {
                buildPreference = exactlyPartitionedOn(buildHashSymbols);
            }
            else {
                buildPreference = singleStream();
            }
            PlanWithProperties build = planAndEnforce(node.getRight(), buildPreference, buildPreference);

            return rebaseAndDeriveProperties(node, ImmutableList.of(probe, build));
        }

        @Override
        public PlanWithProperties visitSemiJoin(SemiJoinNode node, StreamPreferredProperties parentPreferences)
        {
            PlanWithProperties source = planAndEnforce(
                    node.getSource(),
                    defaultParallelism(session),
                    parentPreferences.constrainTo(node.getSource().getOutputSymbols()).withDefaultParallelism(session));

            // this filter source consumes the input completely, so we do not pass through parent preferences
            PlanWithProperties filteringSource = planAndEnforce(node.getFilteringSource(), singleStream(), singleStream());

            return rebaseAndDeriveProperties(node, ImmutableList.of(source, filteringSource));
        }

        @Override
        public PlanWithProperties visitSpatialJoin(SpatialJoinNode node, StreamPreferredProperties parentPreferences)
        {
            PlanWithProperties probe = planAndEnforce(
                    node.getLeft(),
                    defaultParallelism(session),
                    parentPreferences.constrainTo(node.getLeft().getOutputSymbols())
                            .withDefaultParallelism(session));

            PlanWithProperties build = planAndEnforce(node.getRight(), singleStream(), singleStream());

            return rebaseAndDeriveProperties(node, ImmutableList.of(probe, build));
        }

        @Override
        public PlanWithProperties visitIndexJoin(IndexJoinNode node, StreamPreferredProperties parentPreferences)
        {
            PlanWithProperties probe = planAndEnforce(
                    node.getProbeSource(),
                    defaultParallelism(session),
                    parentPreferences.constrainTo(node.getProbeSource().getOutputSymbols()).withDefaultParallelism(session));

            // index source does not support local parallel and must produce a single stream
            StreamProperties indexStreamProperties = derivePropertiesRecursively(node.getIndexSource(), metadata, session, types, typeAnalyzer);
            checkArgument(indexStreamProperties.getDistribution() == SINGLE, "index source must be single stream");
            PlanWithProperties index = new PlanWithProperties(node.getIndexSource(), indexStreamProperties);

            return rebaseAndDeriveProperties(node, ImmutableList.of(probe, index));
        }

        //
        // Helpers
        //

        private PlanWithProperties planAndEnforceChildren(PlanNode node, StreamPreferredProperties requiredProperties, StreamPreferredProperties preferredProperties)
        {
            // plan and enforce each child, but strip any requirement not in terms of symbols produced from the child
            // Note: this assumes the child uses the same symbols as the parent
            List<PlanWithProperties> children = node.getSources().stream()
                    .map(source -> planAndEnforce(
                            source,
                            requiredProperties.constrainTo(source.getOutputSymbols()),
                            preferredProperties.constrainTo(source.getOutputSymbols())))
                    .collect(toImmutableList());

            return rebaseAndDeriveProperties(node, children);
        }

        private PlanWithProperties planAndEnforce(PlanNode node, StreamPreferredProperties requiredProperties, StreamPreferredProperties preferredProperties)
        {
            // verify properties are in terms of symbols produced by the node
            List<Symbol> outputSymbols = node.getOutputSymbols();
            checkArgument(requiredProperties.getPartitioningColumns().map(outputSymbols::containsAll).orElse(true));
            checkArgument(preferredProperties.getPartitioningColumns().map(outputSymbols::containsAll).orElse(true));

            // plan the node using the preferred properties
            PlanWithProperties result = node.accept(this, preferredProperties);

            // enforce the required properties
            result = enforce(result, requiredProperties);

            checkState(requiredProperties.isSatisfiedBy(result.getProperties()), "required properties not enforced");
            return result;
        }

        private PlanWithProperties enforce(PlanWithProperties planWithProperties, StreamPreferredProperties requiredProperties)
        {
            if (requiredProperties.isSatisfiedBy(planWithProperties.getProperties())) {
                return planWithProperties;
            }

            if (requiredProperties.isSingleStreamPreferred()) {
                ExchangeNode exchangeNode = gatheringExchange(idAllocator.getNextId(), LOCAL, planWithProperties.getNode());
                return deriveProperties(exchangeNode, planWithProperties.getProperties());
            }

            Optional<List<Symbol>> requiredPartitionColumns = requiredProperties.getPartitioningColumns();
            if (!requiredPartitionColumns.isPresent()) {
                // unpartitioned parallel streams required
                ExchangeNode exchangeNode = partitionedExchange(
                        idAllocator.getNextId(),
                        LOCAL,
                        planWithProperties.getNode(),
                        new PartitioningScheme(Partitioning.create(FIXED_ARBITRARY_DISTRIBUTION, ImmutableList.of()), planWithProperties.getNode().getOutputSymbols()));

                return deriveProperties(exchangeNode, planWithProperties.getProperties());
            }

            if (requiredProperties.isParallelPreferred()) {
                // partitioned parallel streams required
                ExchangeNode exchangeNode = partitionedExchange(
                        idAllocator.getNextId(),
                        LOCAL,
                        planWithProperties.getNode(),
                        requiredPartitionColumns.get(),
                        Optional.empty());
                return deriveProperties(exchangeNode, planWithProperties.getProperties());
            }

            // no explicit parallel requirement, so gather to a single stream
            ExchangeNode exchangeNode = gatheringExchange(
                    idAllocator.getNextId(),
                    LOCAL,
                    planWithProperties.getNode());
            return deriveProperties(exchangeNode, planWithProperties.getProperties());
        }

        private PlanWithProperties rebaseAndDeriveProperties(PlanNode node, List<PlanWithProperties> children)
        {
            PlanNode result = replaceChildren(
                    node,
                    children.stream()
                            .map(PlanWithProperties::getNode)
                            .collect(toList()));

            List<StreamProperties> inputProperties = children.stream()
                    .map(PlanWithProperties::getProperties)
                    .collect(toImmutableList());

            return deriveProperties(result, inputProperties);
        }

        private PlanWithProperties deriveProperties(PlanNode result, StreamProperties inputProperties)
        {
            return new PlanWithProperties(result, StreamPropertyDerivations.deriveProperties(result, inputProperties, metadata, session, types, typeAnalyzer));
        }

        private PlanWithProperties deriveProperties(PlanNode result, List<StreamProperties> inputProperties)
        {
            return new PlanWithProperties(result, StreamPropertyDerivations.deriveProperties(result, inputProperties, metadata, session, types, typeAnalyzer));
        }
    }

    private static class PlanWithProperties
    {
        private final PlanNode node;
        private final StreamProperties properties;

        public PlanWithProperties(PlanNode node, StreamProperties properties)
        {
            this.node = requireNonNull(node, "node is null");
            this.properties = requireNonNull(properties, "StreamProperties is null");
        }

        public PlanNode getNode()
        {
            return node;
        }

        public StreamProperties getProperties()
        {
            return properties;
        }
    }
}
./presto-main/src/test/java/io/prestosql/operator/exchange/TestLocalExchange.java
./presto-main/src/test/java/io/prestosql/operator/TestHashJoinOperator.java
./presto-main/src/test/java/io/prestosql/execution/TestTaskManagerConfig.java
./presto-main/src/test/java/io/prestosql/sql/planner/TestLogicalPlanner.java
./presto-main/src/test/java/io/prestosql/cost/TestCostCalculator.java
./presto-tests/src/test/java/io/prestosql/execution/TestEventListener.java

~~~

**Result 2**

~~~
exit code 0, 3.6s
052214ec4b Support order sensitivity in RowNumberNode
e3615c1e5e Compare enums with ==
b8e4e3f035 Allow connectors to specify evenly partitioning for create or insert
76abeb34bd Don't use fixed hash local exchange for single stream table writers
3844df5d97 Update wording
5ab3e1397c Rename LateralJoin to CorrelatedJoin
c0049cf2f7 Make FunctionRegistry an internal detail of Metadata
5e218edd93 Implement FETCH FIRST WITH TIES in Analyzer and Planner
f04adeb811 Encapsulate expression type analysis in planner
4644cd516c Do not spill for join over table scan
df3f4df8d5 ANALYZE statement: Analyzer, planner and execution
c74b775e10 Repackage as io.prestosql (step 3 of 4)
6c0ff741af Repackage as io.prestosql (step 2 of 4)
53d140c56d Repackage as io.prestosql (step 1 of 4)
385d826b15 Support schema evolution in partition schema for Parquet
ca0d25fecc Remove unneeded JoinGraph#assignments
396fc8bd2d Eliminate fully inlined child projection
6ec328dde4 Add Assignments#isIdentity() method
b5d5540d6d Add a PlanMatcher for matching identity projections
819dc06d2a Simplify OFFSET implementation
4d6325b661 Implement Offset
70e1204bf4 Add MergeLimitOverProjectWithSort rule
bd14140856 Push TopN through Project
3dcf464309 Stats calculator for simple Filter+Project+SemiJoin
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
package io.prestosql.sql.planner.plan;

import com.fasterxml.jackson.annotation.JsonCreator;
import com.fasterxml.jackson.annotation.JsonProperty;
import com.google.common.collect.ImmutableList;
import com.google.common.collect.Iterables;
import io.prestosql.sql.planner.Symbol;

import javax.annotation.concurrent.Immutable;

import java.util.List;

import static java.util.Objects.requireNonNull;

@Immutable
public class ProjectNode
        extends PlanNode
{
    private final PlanNode source;
    private final Assignments assignments;

    // TODO: pass in the "assignments" and the "outputs" separately (i.e., get rid if the symbol := symbol idiom)
    @JsonCreator
    public ProjectNode(@JsonProperty("id") PlanNodeId id,
            @JsonProperty("source") PlanNode source,
            @JsonProperty("assignments") Assignments assignments)
    {
        super(id);

        requireNonNull(source, "source is null");
        requireNonNull(assignments, "assignments is null");

        this.source = source;
        this.assignments = assignments;
    }

    @Override
    public List<Symbol> getOutputSymbols()
    {
        return assignments.getOutputs();
    }

    @JsonProperty
    public Assignments getAssignments()
    {
        return assignments;
    }

    @Override
    public List<PlanNode> getSources()
    {
        return ImmutableList.of(source);
    }

    @JsonProperty
    public PlanNode getSource()
    {
        return source;
    }

    public boolean isIdentity()
    {
        return assignments.isIdentity();
    }

    @Override
    public <R, C> R accept(PlanVisitor<R, C> visitor, C context)
    {
        return visitor.visitProject(this, context);
    }

    @Override
    public PlanNode replaceChildren(List<PlanNode> newChildren)
    {
        return new ProjectNode(getId(), Iterables.getOnlyElement(newChildren), assignments);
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
package io.prestosql.matching.example.rel;

public class ProjectNode
        implements SingleSourceRelNode
{
    private RelNode source;

    public ProjectNode(RelNode source)
    {
        this.source = source;
    }

    @Override
    public RelNode getSource()
    {
        return source;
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
package io.prestosql.sql.planner.plan;

import com.fasterxml.jackson.annotation.JsonCreator;
import com.fasterxml.jackson.annotation.JsonProperty;
import com.google.common.base.Predicate;
import com.google.common.collect.ImmutableList;
import com.google.common.collect.ImmutableMap;
import com.google.common.collect.Maps;
import io.prestosql.sql.planner.Symbol;
import io.prestosql.sql.tree.Expression;
import io.prestosql.sql.tree.ExpressionRewriter;
import io.prestosql.sql.tree.ExpressionTreeRewriter;
import io.prestosql.sql.tree.SymbolReference;

import java.util.Collection;
import java.util.LinkedHashMap;
import java.util.List;
import java.util.Map;
import java.util.Map.Entry;
import java.util.Set;
import java.util.function.BiConsumer;
import java.util.function.Function;
import java.util.stream.Collector;

import static com.google.common.base.P
...[8266 characters omitted]...
    // an external caller should obtain StreamProperties is from this method, and the
        // last line of this method assures otherActualProperties is set.
        ActualProperties otherProperties = PropertyDerivations.streamBackdoorDeriveProperties(
                node,
                inputProperties.stream()
                        .map(properties -> properties.otherActualProperties)
                        .collect(toImmutableList()),
                metadata,
                session,
                types,
                typeAnalyzer);

        StreamProperties result = node.accept(new Visitor(metadata, session), inputProperties)
                .withOtherActualProperties(otherProperties);

        result.getPartitioningColumns().ifPresent(columns ->
                verify(node.getOutputSymbols().containsAll(columns), "Stream-level partitioning properties contain columns not present in node's output"));

        Set<Symbol> localPropertyColumns = result.getLocalProperties().stream()
                .flatMap(property -> property.getColumns().stream())
                .collect(Collectors.toSet());

        verify(node.getOutputSymbols().containsAll(localPropertyColumns), "Stream-level local properties contain columns not present in node's output");

        return result;
    }

    private static class Visitor
            extends PlanVisitor<StreamProperties, List<StreamProperties>>
    {
        private final Metadata metadata;
        private final Session session;

        private Visitor(Metadata metadata, Session session)
        {
            this.metadata = metadata;
            this.session = session;
        }

        @Override
        protected StreamProperties visitPlan(PlanNode node, List<StreamProperties> inputProperties)
        {
            throw new UnsupportedOperationException("not yet implemented: " + node.getClass().getName());
        }

        //
        // Joins
        //

        @Override
        public StreamProperties visitJoin(JoinNode node, List<StreamProperties> inputProperties)
        {
            StreamProperties leftProperties = inputProperties.get(0);
            boolean unordered = spillPossible(session, node);

            switch (node.getType()) {
                case INNER:
                    return leftProperties
                            .translate(column -> PropertyDerivations.filterOrRewrite(node.getOutputSymbols(), node.getCriteria(), column))
                            .unordered(unordered);
                case LEFT:
                    return leftProperties
                            .translate(column -> PropertyDerivations.filterIfMissing(node.getOutputSymbols(), column))
                            .unordered(unordered);
                case RIGHT:
                    // since this is a right join, none of the matched output rows will contain nulls
                    // in the left partitioning columns, and all of the unmatched rows will have
                    // null for all left columns.  therefore, the output is still partitioned on the
                    // left columns.  the only change is there will be at least two streams so the
                    // output is multiple
                    // There is one exception to this.  If the left is partitioned on empty set, we
                    // we can't say that the output is partitioned on empty set, but we can say that
                    // it is partitioned on the left join symbols
                    // todo do something smarter after https://github.com/prestodb/presto/pull/5877 is merged
                    return new StreamProperties(MULTIPLE, Optional.empty(), false);
                case FULL:
                    // the left can contain nulls in any stream so we can't say anything about the
                    // partitioning, and nulls from the right are produced from a extra new stream
                    // so we will always have multiple streams.
                    return new StreamProperties(MULTIPLE, Optional.empty(), false);
                default:
                    throw new UnsupportedOperationException("Unsupported join type: " + node.getType());
            }
        }

        private static boolean spillPossible(Session session, JoinNode node)
        {
            return isSpillEnabled(session) && node.isSpillable().orElseThrow(() -> new IllegalArgumentException("spillable not yet set"));
        }

        @Override
        public StreamProperties visitSpatialJoin(SpatialJoinNode node, List<StreamProperties> inputProperties)
        {
            StreamProperties leftProperties = inputProperties.get(0);

            switch (node.getType()) {
                case INNER:
                case LEFT:
                    return leftProperties.translate(column -> PropertyDerivations.filterIfMissing(node.getOutputSymbols(), column));
                default:
                    throw new IllegalArgumentException("Unsupported spatial join type: " + node.getType());
            }
        }

        @Override
        public StreamProperties visitIndexJoin(IndexJoinNode node, List<StreamProperties> inputProperties)
        {
            StreamProperties probeProperties = inputProperties.get(0);

            switch (node.getType()) {
                case INNER:
                    return probeProperties;
                case SOURCE_OUTER:
                    // the probe can contain nulls in any stream so we can't say anything about the
                    // partitioning but the other properties of the probe will be maintained.
                    return probeProperties.withUnspecifiedPartitioning();
                default:
                    throw new UnsupportedOperationException("Unsupported join type: " + node.getType());
            }
        }

        //
        // Source nodes
        //

        @Override
        public StreamProperties visitValues(ValuesNode node, List<StreamProperties> context)
        {
            // values always produces a single stream
            return StreamProperties.singleStream();
        }

        @Override
        public StreamProperties visitTableScan(TableScanNode node, List<StreamProperties> inputProperties)
        {
            TableProperties layout = metadata.getTableProperties(session, node.getTable());
            Map<ColumnHandle, Symbol> assignments = ImmutableBiMap.copyOf(node.getAssignments()).inverse();

            // Globally constant assignments
            Set<ColumnHandle> constants = new HashSet<>();
            extractFixedValues(metadata.getTableProperties(session, node.getTable()).getPredicate())
                    .orElse(ImmutableMap.of())
                    .entrySet().stream()
                    .filter(entry -> !entry.getValue().isNull())  // TODO consider allowing nulls
                    .forEach(entry -> constants.add(entry.getKey()));

            Optional<Set<Symbol>> streamPartitionSymbols = layout.getStreamPartitioningColumns()
                    .flatMap(columns -> getNonConstantSymbols(columns, assignments, constants));

            // if we are partitioned on empty set, we must say multiple of unknown partitioning, because
            // the connector does not guarantee a single split in this case (since it might not understand
            // that the value is a constant).
            if (streamPartitionSymbols.isPresent() && streamPartitionSymbols.get().isEmpty()) {
                return new StreamProperties(MULTIPLE, Optional.empty(), false);
            }
            return new StreamProperties(MULTIPLE, streamPartitionSymbols, false);
        }

        private static Optional<Set<Symbol>> getNonConstantSymbols(Set<ColumnHandle> columnHandles, Map<ColumnHandle, Symbol> assignments, Set<ColumnHandle> globalConstants)
        {
            // Strip off the constants from the partitioning columns (since those are not required for translation)
            Set<ColumnHandle> constantsStrippedPartitionColumns = columnHandles.stream()
                    .filter(column -> !globalConstants.contains(column))
                    .collect(toImmutableSet());
            ImmutableSet.Builder<Symbol> builder = ImmutableSet.builder();

            for (ColumnHandle column : constantsStrippedPartitionColumns) {
                Symbol translated = assignments.get(column);
                if (translated == null) {
                    return Optional.empty();
                }
                builder.add(translated);
            }

            return Optional.of(builder.build());
        }

        @Override
        public StreamProperties visitExchange(ExchangeNode node, List<StreamProperties> inputProperties)
        {
            if (node.getOrderingScheme().isPresent()) {
                return StreamProperties.ordered();
            }

            if (node.getScope() == REMOTE) {
                // TODO: correctly determine if stream is parallelised
                // based on session properties
                return StreamProperties.fixedStreams();
            }

            switch (node.getType()) {
                case GATHER:
                    return StreamProperties.singleStream();
                case REPARTITION:
                    if (node.getPartitioningScheme().getPartitioning().getHandle().equals(FIXED_ARBITRARY_DISTRIBUTION)) {
                        return new StreamProperties(FIXED, Optional.empty(), false);
                    }
                    return new StreamProperties(
                            FIXED,
                            Optional.of(node.getPartitioningScheme().getPartitioning().getArguments().stream()
                                    .map(ArgumentBinding::getColumn)
                                    .collect(toImmutableList())), false);
                case REPLICATE:
                    return new StreamProperties(MULTIPLE, Optional.empty(), false);
            }

            throw new UnsupportedOperationException("not yet implemented");
        }

~~~

#### 3. bash

~~~
cd /testbed; F=presto-main/src/main/java/io/prestosql/sql/planner/optimizations/AddLocalExchanges.java; sed -n 105,330p $F
~~~

**Result 3**

~~~
exit code 0, 0.2s
        this.metadata = requireNonNull(metadata, "metadata is null");
        this.typeAnalyzer = requireNonNull(typeAnalyzer, "typeAnalyzer is null");
    }

    @Override
    public PlanNode optimize(PlanNode plan, Session session, TypeProvider types, SymbolAllocator symbolAllocator, PlanNodeIdAllocator idAllocator, WarningCollector warningCollector)
    {
        PlanWithProperties result = plan.accept(new Rewriter(symbolAllocator, idAllocator, session), any());
        return result.getNode();
    }

    private class Rewriter
            extends PlanVisitor<PlanWithProperties, StreamPreferredProperties>
    {
        private final PlanNodeIdAllocator idAllocator;
        private final Session session;
        private final TypeProvider types;

        public Rewriter(SymbolAllocator symbolAllocator, PlanNodeIdAllocator idAllocator, Session session)
        {
            this.types = symbolAllocator.getTypes();
            this.idAllocator = idAllocator;
            this.session = session;
        }

        @Override
        protected PlanWithProperties visitPlan(PlanNode node, StreamPreferredProperties parentPreferences)
        {
            return planAndEnforceChildren(
                    node,
                    parentPreferences.withoutPreference().withDefaultParallelism(session),
                    parentPreferences.withDefaultParallelism(session));
        }

        @Override
        public PlanWithProperties visitApply(ApplyNode node, StreamPreferredProperties parentPreferences)
        {
            throw new IllegalStateException("Unexpected node: " + node.getClass().getName());
        }

        @Override
        public PlanWithProperties visitCorrelatedJoin(CorrelatedJoinNode node, StreamPreferredProperties parentPreferences)
        {
            throw new IllegalStateException("Unexpected node: " + node.getClass().getName());
        }

        @Override
        public PlanWithProperties visitOutput(OutputNode node, StreamPreferredProperties parentPreferences)
        {
            return planAndEnforceChildren(
                    node,
                    any().withOrderSensitivity(),
                    any().withOrderSensitivity());
        }

        @Override
        public PlanWithProperties visitExplainAnalyze(ExplainAnalyzeNode node, StreamPreferredProperties parentPreferences)
        {
            // Although explain analyze discards all output, we want to maintain the behavior
            // of a normal output node, so declare the node to be order sensitive
            return planAndEnforceChildren(
                    node,
                    singleStream().withOrderSensitivity(),
                    singleStream().withOrderSensitivity());
        }

        //
        // Nodes that always require a single stream
        //

        @Override
        public PlanWithProperties visitSort(SortNode node, StreamPreferredProperties parentPreferences)
        {
            if (isDistributedSortEnabled(session)) {
                PlanWithProperties sortPlan = planAndEnforceChildren(node, fixedParallelism(), fixedParallelism());

                if (!sortPlan.getProperties().isSingleStream()) {
                    return deriveProperties(
                            mergingExchange(
                                    idAllocator.getNextId(),
                                    LOCAL,
                                    sortPlan.getNode(),
                                    node.getOrderingScheme()),
                            sortPlan.getProperties());
                }

                return sortPlan;
            }
            // sort requires that all data be in one stream
            // this node changes the input organization completely, so we do not pass through parent preferences
            return planAndEnforceChildren(node, singleStream(), defaultParallelism(session));
        }

        @Override
        public PlanWithProperties visitStatisticsWriterNode(StatisticsWriterNode node, StreamPreferredProperties context)
        {
            // analyze finish requires that all data be in one stream
            // this node changes the input organization completely, so we do not pass through parent preferences
            return planAndEnforceChildren(node, singleStream(), defaultParallelism(session));
        }

        @Override
        public PlanWithProperties visitTableFinish(TableFinishNode node, StreamPreferredProperties parentPreferences)
        {
            // table commit requires that all data be in one stream
            // this node changes the input organization completely, so we do not pass through parent preferences
            return planAndEnforceChildren(node, singleStream(), defaultParallelism(session));
        }

        @Override
        public PlanWithProperties visitTopN(TopNNode node, StreamPreferredProperties parentPreferences)
        {
            if (node.getStep() == TopNNode.Step.PARTIAL) {
                return planAndEnforceChildren(
                        node,
                        parentPreferences.withoutPreference().withDefaultParallelism(session),
                        parentPreferences.withDefaultParallelism(session));
            }

            // final topN requires that all data be in one stream
            // also, a final changes the input organization completely, so we do not pass through parent preferences
            return planAndEnforceChildren(
                    node,
                    singleStream(),
                    defaultParallelism(session));
        }

        @Override
        public PlanWithProperties visitLimit(LimitNode node, StreamPreferredProperties parentPreferences)
        {
            if (node.isWithTies()) {
                throw new IllegalStateException("Unexpected node: LimitNode with ties");
            }

            if (node.isPartial()) {
                return planAndEnforceChildren(
                        node,
                        parentPreferences.withoutPreference().withDefaultParallelism(session),
                        parentPreferences.withDefaultParallelism(session));
            }

            // final limit requires that all data be in one stream
            // also, a final changes the input organization completely, so we do not pass through parent preferences
            return planAndEnforceChildren(
                    node,
                    singleStream(),
                    defaultParallelism(session));
        }

        @Override
        public PlanWithProperties visitDistinctLimit(DistinctLimitNode node, StreamPreferredProperties parentPreferences)
        {
            // final limit requires that all data be in one stream
            StreamPreferredProperties requiredProperties;
            StreamPreferredProperties preferredProperties;
            if (node.isPartial()) {
                requiredProperties = parentPreferences.withoutPreference().withDefaultParallelism(session);
                preferredProperties = parentPreferences.withDefaultParallelism(session);
            }
            else {
                // a final changes the input organization completely, so we do not pass through parent preferences
                requiredProperties = singleStream();
                preferredProperties = defaultParallelism(session);
            }

            return planAndEnforceChildren(node, requiredProperties, preferredProperties);
        }

        @Override
        public PlanWithProperties visitEnforceSingleRow(EnforceSingleRowNode node, StreamPreferredProperties parentPreferences)
        {
            return planAndEnforceChildren(node, singleStream(), defaultParallelism(session));
        }

        //
        // Nodes that require parallel streams to be partitioned
        //

        @Override
        public PlanWithProperties visitAggregation(AggregationNode node, StreamPreferredProperties parentPreferences)
        {
            checkState(node.getStep() == AggregationNode.Step.SINGLE, "step of aggregation is expected to be SINGLE, but it is %s", node.getStep());

            if (node.hasSingleNodeExecutionPreference(metadata)) {
                return planAndEnforceChildren(node, singleStream(), defaultParallelism(session));
            }

            List<Symbol> groupingKeys = node.getGroupingKeys();
            if (node.hasDefaultOutput()) {
                checkState(node.isDecomposable(metadata));

                // Put fixed local exchange directly below final aggregation to ensure that final and partial aggregations are separated by exchange (in a local runner mode)
                // This is required so that default outputs from multiple instances of partial aggregations are passed to a single final aggregation.
                PlanWithProperties child = planAndEnforce(node.getSource(), any(), defaultParallelism(session));
                PlanWithProperties exchange = deriveProperties(
                        partitionedExchange(
                                idAllocator.getNextId(),
                                LOCAL,
                                child.getNode(),
                                groupingKeys,
                                Optional.empty()),
                        child.getProperties());
                return rebaseAndDeriveProperties(node, ImmutableList.of(exchange));
            }

            StreamPreferredProperties childRequirements = parentPreferences
                    .constrainTo(node.getSource().getOutputSymbols())
                    .withDefaultParallelism(session)
                    .withPartitioning(groupingKeys);

            PlanWithProperties child = planAndEnforce(node.getSource(), childRequirements, childRequirements);

            List<Symbol> preGroupedSymbols = ImmutableList.of();
            if (!LocalProperties.match(child.getProperties().getLocalProperties(), LocalProperties.grouped(groupingKeys)).get(0).isPresent()) {
                // !isPresent() indicates the property was satisfied completely
                preGroupedSymbols = groupingKeys;
            }

            AggregationNode result = new AggregationNode(
                    node.getId(),
                    child.getNode(),
                    node.getAggregations(),
                    node.getGroupingSets(),
                    preGroupedSymbols,
                    node.getStep(),
                    node.getHashSymbol(),

~~~

#### 4. bash

~~~
cd /testbed; F=presto-main/src/main/java/io/prestosql/sql/planner/optimizations/AddLocalExchanges.java; sed -n 330,570p $F
~~~

**Result 4**

~~~
exit code 0, 0.2s
                    node.getHashSymbol(),
                    node.getGroupIdSymbol());

            return deriveProperties(result, child.getProperties());
        }

        @Override
        public PlanWithProperties visitWindow(WindowNode node, StreamPreferredProperties parentPreferences)
        {
            StreamPreferredProperties childRequirements = parentPreferences
                    .constrainTo(node.getSource().getOutputSymbols())
                    .withDefaultParallelism(session)
                    .withPartitioning(node.getPartitionBy());

            PlanWithProperties child = planAndEnforce(node.getSource(), childRequirements, childRequirements);

            List<LocalProperty<Symbol>> desiredProperties = new ArrayList<>();
            if (!node.getPartitionBy().isEmpty()) {
                desiredProperties.add(new GroupingProperty<>(node.getPartitionBy()));
            }
            node.getOrderingScheme().ifPresent(orderingScheme ->
                    orderingScheme.getOrderBy().stream()
                            .map(symbol -> new SortingProperty<>(symbol, orderingScheme.getOrdering(symbol)))
                            .forEach(desiredProperties::add));
            Iterator<Optional<LocalProperty<Symbol>>> matchIterator = LocalProperties.match(child.getProperties().getLocalProperties(), desiredProperties).iterator();

            Set<Symbol> prePartitionedInputs = ImmutableSet.of();
            if (!node.getPartitionBy().isEmpty()) {
                Optional<LocalProperty<Symbol>> groupingRequirement = matchIterator.next();
                Set<Symbol> unPartitionedInputs = groupingRequirement.map(LocalProperty::getColumns).orElse(ImmutableSet.of());
                prePartitionedInputs = node.getPartitionBy().stream()
                        .filter(symbol -> !unPartitionedInputs.contains(symbol))
                        .collect(toImmutableSet());
            }

            int preSortedOrderPrefix = 0;
            if (prePartitionedInputs.equals(ImmutableSet.copyOf(node.getPartitionBy()))) {
                while (matchIterator.hasNext() && !matchIterator.next().isPresent()) {
                    preSortedOrderPrefix++;
                }
            }

            WindowNode result = new WindowNode(
                    node.getId(),
                    child.getNode(),
                    node.getSpecification(),
                    node.getWindowFunctions(),
                    node.getHashSymbol(),
                    prePartitionedInputs,
                    preSortedOrderPrefix);

            return deriveProperties(result, child.getProperties());
        }

        @Override
        public PlanWithProperties visitMarkDistinct(MarkDistinctNode node, StreamPreferredProperties parentPreferences)
        {
            // mark distinct requires that all data partitioned
            StreamPreferredProperties childRequirements = parentPreferences
                    .constrainTo(node.getSource().getOutputSymbols())
                    .withDefaultParallelism(session)
                    .withPartitioning(node.getDistinctSymbols());

            PlanWithProperties child = planAndEnforce(node.getSource(), childRequirements, childRequirements);

            MarkDistinctNode result = new MarkDistinctNode(
                    node.getId(),
                    child.getNode(),
                    node.getMarkerSymbol(),
                    pruneMarkDistinctSymbols(node, child.getProperties().getLocalProperties()),
                    node.getHashSymbol());

            return deriveProperties(result, child.getProperties());
        }

        /**
         * Prune redundant distinct symbols to reduce CPU cost of hashing corresponding values and amount of memory
         * needed to store all the distinct values.
         * <p>
         * Consider the following plan,
         * <pre>
         *  - MarkDistinctNode (unique, c1, c2)
         *      - Join
         *          - AssignUniqueId (unique)
         *              - probe (c1, c2)
         *          - build
         * </pre>
         * In this case MarkDistinctNode (unique, c1, c2) is equivalent to MarkDistinctNode (unique),
         * because if two rows match on `unique`, they must match on `c1` and `c2` as well.
         * <p>
         * More generally, any distinct symbol that is functionally dependent on a subset of
         * other distinct symbols can be dropped.
         * <p>
         * Ideally, this logic would be encapsulated in a separate rule, but currently no rule other
         * than AddLocalExchanges can reason about local properties.
         */
        private List<Symbol> pruneMarkDistinctSymbols(MarkDistinctNode node, List<LocalProperty<Symbol>> localProperties)
        {
            if (localProperties.isEmpty()) {
                return node.getDistinctSymbols();
            }

            // Identify functional dependencies between distinct symbols: in the list of local properties any constant
            // symbol is functionally dependent on the set of symbols that appears earlier.
            ImmutableSet.Builder<Symbol> redundantSymbolsBuilder = ImmutableSet.builder();
            for (LocalProperty<Symbol> property : localProperties) {
                if (property instanceof ConstantProperty) {
                    redundantSymbolsBuilder.add(((ConstantProperty<Symbol>) property).getColumn());
                }
                else if (!node.getDistinctSymbols().containsAll(property.getColumns())) {
                    // Ran into a non-distinct symbol. There will be no more symbols that are functionally dependent on distinct symbols exclusively.
                    break;
                }
            }

            Set<Symbol> redundantSymbols = redundantSymbolsBuilder.build();
            List<Symbol> remainingSymbols = node.getDistinctSymbols().stream()
                    .filter(symbol -> !redundantSymbols.contains(symbol))
                    .collect(toImmutableList());
            if (remainingSymbols.isEmpty()) {
                // This happens when all distinct symbols are constants.
                // In that case, keep the first symbol (don't drop them all).
                return ImmutableList.of(node.getDistinctSymbols().get(0));
            }
            return remainingSymbols;
        }

        @Override
        public PlanWithProperties visitRowNumber(RowNumberNode node, StreamPreferredProperties parentPreferences)
        {
            StreamPreferredProperties requiredProperties;
            if (node.isOrderSensitive()) {
                // for an order sensitive RowNumberNode pass the orderSensitive context
                verify(node.getPartitionBy().isEmpty(), "unexpected partitioning");
                requiredProperties = singleStream().withOrderSensitivity();
            }
            else {
                requiredProperties = parentPreferences.withDefaultParallelism(session).withPartitioning(node.getPartitionBy());
            }
            return planAndEnforceChildren(node, requiredProperties, requiredProperties);
        }

        @Override
        public PlanWithProperties visitTopNRowNumber(TopNRowNumberNode node, StreamPreferredProperties parentPreferences)
        {
            StreamPreferredProperties requiredProperties = parentPreferences.withDefaultParallelism(session);

            // final topN row number requires that all data be partitioned
            if (!node.isPartial()) {
                requiredProperties = requiredProperties.withPartitioning(node.getPartitionBy());
            }

            return planAndEnforceChildren(node, requiredProperties, requiredProperties);
        }

        //
        // Table Writer
        //

        @Override
        public PlanWithProperties visitTableWriter(TableWriterNode node, StreamPreferredProperties parentPreferences)
        {
            StreamPreferredProperties requiredProperties;
            StreamPreferredProperties preferredProperties;
            // TODO: add support for arbitrary partitioning in local exchanges
            if (getTaskWriterCount(session) > 1) {
                boolean hasFixedHashDistribution = node.getPartitioningScheme()
                        .map(scheme -> scheme.getPartitioning().getHandle())
                        .filter(isEqual(FIXED_HASH_DISTRIBUTION))
                        .isPresent();
                if (!node.getPartitioningScheme().isPresent()) {
                    requiredProperties = fixedParallelism();
                    preferredProperties = fixedParallelism();
                }
                else if (hasFixedHashDistribution) {
                    requiredProperties = exactlyPartitionedOn(node.getPartitioningScheme().get().getPartitioning().getColumns());
                    preferredProperties = requiredProperties;
                }
                else {
                    requiredProperties = singleStream();
                    preferredProperties = defaultParallelism(session);
                }
            }
            else {
                requiredProperties = singleStream();
                preferredProperties = defaultParallelism(session);
            }
            return planAndEnforceChildren(node, requiredProperties, preferredProperties);
        }

        //
        // Exchanges
        //

        @Override
        public PlanWithProperties visitExchange(ExchangeNode node, StreamPreferredProperties parentPreferences)
        {
            checkArgument(node.getScope() != LOCAL, "AddLocalExchanges cannot process a plan containing a local exchange");
            // this node changes the input organization completely, so we do not pass through parent preferences
            if (node.getOrderingScheme().isPresent()) {
                return planAndEnforceChildren(
                        node,
                        any().withOrderSensitivity(),
                        any().withOrderSensitivity());
            }
            return planAndEnforceChildren(node, any(), defaultParallelism(session));
        }

        @Override
        public PlanWithProperties visitUnion(UnionNode node, StreamPreferredProperties preferredProperties)
        {
            // Union is replaced with an exchange which does not retain streaming properties from the children
            List<PlanWithProperties> sourcesWithProperties = node.getSources().stream()
                    .map(source -> source.accept(this, defaultParallelism(session)))
                    .collect(toImmutableList());

            List<PlanNode> sources = sourcesWithProperties.stream()
                    .map(PlanWithProperties::getNode)
                    .collect(toImmutableList());

            List<StreamProperties> inputProperties = sourcesWithProperties.stream()
                    .map(PlanWithProperties::getProperties)
                    .collect(toImmutableList());

            List<List<Symbol>> inputLayouts = new ArrayList<>(sources.size());
            for (int i = 0; i < sources.size(); i++) {
                inputLayouts.add(node.sourceOutputLayout(i));
            }

            if (preferredProperties.isSingleStreamPreferred()) {
                ExchangeNode exchangeNode = new ExchangeNode(
                        idAllocator.getNextId(),
                        GATHER,
                        LOCAL,
                        new PartitioningScheme(Partitioning.create(SINGLE_DISTRIBUTION, ImmutableList.of()), node.getOutputSymbols()),
                        sources,
                        inputLayouts,
                        Optional.empty());
                return deriveProperties(exchangeNode, inputProperties);
            }


~~~

#### 5. bash

~~~
cd /testbed; cat presto-main/src/main/java/io/prestosql/sql/planner/optimizations/StreamPreferredProperties.java | sed -n 30,400p; sed -n 90,140p presto-main/src/main/java/io/prestosql/sql/planner/plan/Assignments.java
~~~

**Result 5**

~~~
exit code 0, 0.2s
import static com.google.common.base.MoreObjects.toStringHelper;
import static com.google.common.base.Preconditions.checkArgument;
import static com.google.common.collect.ImmutableList.toImmutableList;
import static io.prestosql.SystemSessionProperties.getTaskConcurrency;
import static io.prestosql.SystemSessionProperties.preferStreamingOperators;
import static io.prestosql.sql.planner.optimizations.StreamPropertyDerivations.StreamProperties.StreamDistribution.FIXED;
import static io.prestosql.sql.planner.optimizations.StreamPropertyDerivations.StreamProperties.StreamDistribution.MULTIPLE;
import static io.prestosql.sql.planner.optimizations.StreamPropertyDerivations.StreamProperties.StreamDistribution.SINGLE;
import static java.util.Objects.requireNonNull;

public class StreamPreferredProperties
{
    private final Optional<StreamDistribution> distribution;

    private final boolean exactColumnOrder;
    private final Optional<List<Symbol>> partitioningColumns; // if missing => any partitioning scheme is acceptable

    private final boolean orderSensitive;

    private StreamPreferredProperties(Optional<StreamDistribution> distribution, Optional<? extends Iterable<Symbol>> partitioningColumns, boolean orderSensitive)
    {
        this(distribution, false, partitioningColumns, orderSensitive);
    }

    private StreamPreferredProperties(
            Optional<StreamDistribution> distribution,
            boolean exactColumnOrder,
            Optional<? extends Iterable<Symbol>> partitioningColumns,
            boolean orderSensitive)
    {
        this.distribution = requireNonNull(distribution, "distribution is null");
        this.partitioningColumns = requireNonNull(partitioningColumns, "partitioningColumns is null").map(ImmutableList::copyOf);
        this.exactColumnOrder = exactColumnOrder;
        this.orderSensitive = orderSensitive;

        checkArgument(!orderSensitive || !partitioningColumns.isPresent(), "An order sensitive context cannot prefer partitioning");
    }

    public static StreamPreferredProperties any()
    {
        return new StreamPreferredProperties(Optional.empty(), Optional.empty(), false);
    }

    public static StreamPreferredProperties singleStream()
    {
        return new StreamPreferredProperties(Optional.of(SINGLE), Optional.empty(), false);
    }

    public static StreamPreferredProperties fixedParallelism()
    {
        return new StreamPreferredProperties(Optional.of(FIXED), Optional.empty(), false);
    }

    public static StreamPreferredProperties defaultParallelism(Session session)
    {
        if (getTaskConcurrency(session) > 1 && !preferStreamingOperators(session)) {
            return new StreamPreferredProperties(Optional.of(MULTIPLE), Optional.empty(), false);
        }
        return any();
    }

    public StreamPreferredProperties withParallelism()
    {
        // do not override an existing parallel preference
        if (isParallelPreferred()) {
            return this;
        }
        return new StreamPreferredProperties(Optional.of(MULTIPLE), Optional.empty(), orderSensitive);
    }

    public StreamPreferredProperties withFixedParallelism()
    {
        if (distribution.isPresent() && distribution.get() == FIXED) {
            return this;
        }
        return fixedParallelism();
    }

    public static StreamPreferredProperties exactlyPartitionedOn(Collection<Symbol> partitionSymbols)
    {
        if (partitionSymbols.isEmpty()) {
            return singleStream();
        }

        // this must be the exact partitioning symbols, in the exact order
        return new StreamPreferredProperties(Optional.of(FIXED), true, Optional.of(ImmutableList.copyOf(partitionSymbols)), false);
    }

    public StreamPreferredProperties withoutPreference()
    {
        return new StreamPreferredProperties(Optional.empty(), Optional.empty(), orderSensitive);
    }

    public StreamPreferredProperties withPartitioning(Collection<Symbol> partitionSymbols)
    {
        if (partitionSymbols.isEmpty()) {
            return singleStream();
        }

        Iterable<Symbol> desiredPartitioning = partitionSymbols;
        if (partitioningColumns.isPresent()) {
            if (exactColumnOrder) {
                if (partitioningColumns.get().equals(desiredPartitioning)) {
                    return this;
                }
            }
            else {
                // If there are common columns between our requirements and the desired partitionSymbols, both can be satisfied in one shot
                Set<Symbol> common = Sets.intersection(ImmutableSet.copyOf(desiredPartitioning), ImmutableSet.copyOf(partitioningColumns.get()));

                // If we find common partitioning columns, use them, else use child's partitioning columns
                if (!common.isEmpty()) {
                    desiredPartitioning = common;
                }
            }
        }

        return new StreamPreferredProperties(distribution, Optional.of(desiredPartitioning), false);
    }

    public StreamPreferredProperties withDefaultParallelism(Session session)
    {
        if (getTaskConcurrency(session) > 1 && !preferStreamingOperators(session)) {
            return withParallelism();
        }
        return this;
    }

    public boolean isSatisfiedBy(StreamProperties actualProperties)
    {
        // is there a specific preference
        if (!distribution.isPresent() && !partitioningColumns.isPresent()) {
            return true;
        }

        if (isOrderSensitive() && actualProperties.isOrdered()) {
            // ordered is required to be a single stream, so in this ordered case SINGLE is
            // considered satisfactory for MULTIPLE and FIXED
            return true;
        }

        if (distribution.isPresent()) {
            StreamDistribution actualDistribution = actualProperties.getDistribution();
            if (distribution.get() == SINGLE && actualDistribution != SINGLE) {
                return false;
            }
            else if (distribution.get() == FIXED && actualDistribution != FIXED) {
                return false;
            }
            else if (distribution.get() == MULTIPLE && actualDistribution != FIXED && actualDistribution != MULTIPLE) {
                return false;
            }
        }
        else if (actualProperties.getDistribution() == SINGLE) {
            // when there is no explicit distribution preference, SINGLE satisfies everything
            return true;
        }

        // is there a preference for a specific partitioning scheme?
        if (partitioningColumns.isPresent()) {
            if (exactColumnOrder) {
                return actualProperties.isExactlyPartitionedOn(partitioningColumns.get());
            }
            return actualProperties.isPartitionedOn(partitioningColumns.get());
        }

        return true;
    }

    public boolean isSingleStreamPreferred()
    {
        return distribution.isPresent() && distribution.get() == SINGLE;
    }

    public boolean isParallelPreferred()
    {
        return distribution.isPresent() && distribution.get() != SINGLE;
    }

    public Optional<List<Symbol>> getPartitioningColumns()
    {
        return partitioningColumns;
    }

    public boolean isOrderSensitive()
    {
        return orderSensitive;
    }

    public StreamPreferredProperties translate(Function<Symbol, Optional<Symbol>> translator)
    {
        return new StreamPreferredProperties(
                distribution,
                partitioningColumns.flatMap(partitioning -> translateSymbols(partitioning, translator)),
                orderSensitive);
    }

    private static Optional<List<Symbol>> translateSymbols(Iterable<Symbol> partitioning, Function<Symbol, Optional<Symbol>> translator)
    {
        ImmutableList.Builder<Symbol> newPartitioningColumns = ImmutableList.builder();
        for (Symbol partitioningColumn : partitioning) {
            Optional<Symbol> translated = translator.apply(partitioningColumn);
            if (!translated.isPresent()) {
                return Optional.empty();
            }
            newPartitioningColumns.add(translated.get());
        }
        return Optional.of(newPartitioningColumns.build());
    }

    @Override
    public String toString()
    {
        return toStringHelper(this)
                .add("distribution", distribution.orElse(null))
                .add("partitioningColumns", partitioningColumns.orElse(null))
                .omitNullValues()
                .toString();
    }

    public StreamPreferredProperties withOrderSensitivity()
    {
        return new StreamPreferredProperties(distribution, false, Optional.empty(), true);
    }

    public StreamPreferredProperties constrainTo(Iterable<Symbol> symbols)
    {
        if (!partitioningColumns.isPresent()) {
            return this;
        }

        ImmutableSet<Symbol> availableSymbols = ImmutableSet.copyOf(symbols);
        if (exactColumnOrder) {
            if (availableSymbols.containsAll(partitioningColumns.get())) {
                return this;
            }
            return any();
        }

        List<Symbol> common = partitioningColumns.get().stream()
                .filter(availableSymbols::contains)
                .collect(toImmutableList());
        if (common.isEmpty()) {
            return any();
        }
        return new StreamPreferredProperties(distribution, Optional.of(common), false);
    }
}
    {
        return ImmutableList.copyOf(assignments.keySet());
    }

    @JsonProperty("assignments")
    public Map<Symbol, Expression> getMap()
    {
        return assignments;
    }

    public Assignments rewrite(ExpressionRewriter<Void> rewriter)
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

~~~

#### 6. bash

~~~
cd /testbed; T=presto-main/src/test/java/io/prestosql/sql/planner/TestLogicalPlanner.java; sed -n 14,190p $T; grep -n "public void test" $T; ls presto-main/src/test/java/io/prestosql/sql/planner presto-main/src/test/java/io/prestosql/sql/planner/optimizations; ls presto-main/target | head
~~~

**Result 6**

~~~
exit code 0, 0.2s
package io.prestosql.sql.planner;

import com.google.common.collect.ImmutableList;
import com.google.common.collect.ImmutableMap;
import io.prestosql.Session;
import io.prestosql.spi.block.SortOrder;
import io.prestosql.sql.analyzer.FeaturesConfig.JoinDistributionType;
import io.prestosql.sql.analyzer.FeaturesConfig.JoinReorderingStrategy;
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
import io.prestosql.sql.planner.plan.ValuesNode;
import io.prestosql.sql.tree.LongLiteral;
import io.prestosql.tests.QueryTemplate;
import io.prestosql.util.MorePredicates;
import org.testng.annotations.Test;

import java.util.List;
import java.util.Optional;
import java.util.function.Consumer;
import java.util.function.Predicate;

import static io.airlift.slice.Slices.utf8Slice;
import static io.prestosql.SystemSessionProperties.DISTRIBUTED_SORT;
import static io.prestosql.SystemSessionProperties.FORCE_SINGLE_NODE_OUTPUT;
import static io.prestosql.SystemSessionProperties.JOIN_DISTRIBUTION_TYPE;
import static io.prestosql.SystemSessionProperties.JOIN_REORDERING_STRATEGY;
import static io.prestosql.SystemSessionProperties.OPTIMIZE_HASH_GENERATION;
import static io.prestosql.SystemSessionProperties.TASK_CONCURRENCY;
import static io.prestosql.spi.StandardErrorCode.SUBQUERY_MULTIPLE_ROWS;
import static io.prestosql.spi.predicate.Domain.singleValue;
import static io.prestosql.spi.type.VarcharType.createVarcharType;
import static io.prestosql.sql.planner.LogicalPlanner.Stage.OPTIMIZED;
import static io.prestosql.sql.planner.assertions.PlanMatchPattern.aggregation;
import static io.prestosql.sql.planner.assertions.PlanMatchPattern.any;
import static io.prestosql.sql.planner.assertions.PlanMatchPattern.anyNot;
import static io.prestosql.sql.planner.assertions.PlanMatchPattern.anyTree;
import static io.prestosql.sql.planner.assertions.PlanMatchPattern.apply;
import static io.prestosql.sql.planner.assertions.PlanMatchPattern.assignUniqueId;
import static io.prestosql.sql.planner.assertions.PlanMatchPattern.constrainedTableScan;
import static io.prestosql.sql.planner.assertions.PlanMatchPattern.constrainedTableScanWithTableLayout;
import static io.prestosql.sql.planner.assertions.PlanMatchPattern.equiJoinClause;
import static io.prestosql.sql.planner.assertions.PlanMatchPattern.exchange;
import static io.prestosql.sql.planner.assertions.PlanMatchPattern.expression;
import static io.prestosql.sql.planner.assertions.PlanMatchPattern.filter;
import static io.prestosql.sql.planner.assertions.PlanMatchPattern.functionCall;
import static io.prestosql.sql.planner.assertions.PlanMatchPattern.identityProject;
import static io.prestosql.sql.planner.assertions.PlanMatchPattern.join;
import static io.prestosql.sql.planner.assertions.PlanMatchPattern.limit;
import static io.prestosql.sql.planner.assertions.PlanMatchPattern.markDistinct;
import static io.prestosql.sql.planner.assertions.PlanMatchPattern.node;
import static io.prestosql.sql.planner.assertions.PlanMatchPattern.output;
import static io.prestosql.sql.planner.assertions.PlanMatchPattern.project;
import static io.prestosql.sql.planner.assertions.PlanMatchPattern.rowNumber;
import static io.prestosql.sql.planner.assertions.PlanMatchPattern.semiJoin;
import static io.prestosql.sql.planner.assertions.PlanMatchPattern.singleGroupingSet;
import static io.prestosql.sql.planner.assertions.PlanMatchPattern.sort;
import static io.prestosql.sql.planner.assertions.PlanMatchPattern.specification;
import static io.prestosql.sql.planner.assertions.PlanMatchPattern.strictProject;
import static io.prestosql.sql.planner.assertions.PlanMatchPattern.strictTableScan;
import static io.prestosql.sql.planner.assertions.PlanMatchPattern.tableScan;
import static io.prestosql.sql.planner.assertions.PlanMatchPattern.topN;
import static io.prestosql.sql.planner.assertions.PlanMatchPattern.topNRowNumber;
import static io.prestosql.sql.planner.assertions.PlanMatchPattern.values;
import static io.prestosql.sql.planner.assertions.PlanMatchPattern.window;
import static io.prestosql.sql.planner.optimizations.PlanNodeSearcher.searchFrom;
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
    public void testAllFieldsDereferenceOnSubquery()
    {
        assertPlan("SELECT (SELECT (min(regionkey), max(name)) FROM nation).*",
                any(
                        project(
                                ImmutableMap.of(
                                        "output_1", expression("CAST(\"row\" AS ROW(f0 bigint,f1 varchar(25))).f0"),
                                        "output_2", expression("CAST(\"row\" AS ROW(f0 bigint,f1 varchar(25))).f1")),
                                        project(
                                                ImmutableMap.of("row", expression("ROW(min, max)")),
                                                aggregation(
                                                        ImmutableMap.of(
                                                                "min", functionCall("min", ImmutableList.of("min_regionkey")),
                                                                "max", functionCall("max", ImmutableList.of("max_name"))),
                                                        FINAL,
                                                        any(
                                                                aggregation(
                                                                        ImmutableMap.of(
                                                                                "min_regionkey", functionCall("min", ImmutableList.of("REGIONKEY")),
127:    public void testAnalyze()
142:    public void testAggregation()
172:    public void testAllFieldsDereferenceOnSubquery()
197:    public void testAllFieldsDereferenceFromNonDeterministic()
213:    public void testDistinctLimitOverInequalityJoin()
244:    public void testDistinctOverConstants()
258:    public void testInnerInequalityJoinNoEquiJoinConjuncts()
269:    public void testInnerInequalityJoinWithEquiJoinConjuncts()
286:    public void testLeftConvertedToInnerInequalityJoinNoEquiJoinConjuncts()
299:    public void testJoin()
311:    public void testJoinWithOrderBySameKey()
323:    public void testTopNPushdownToJoinSource()
339:    public void testUncorrelatedSubqueries()
375:    public void testPushDownJoinConditionConjunctsToInnerSideBasedOnInheritedPredicate()
401:    public void testSameScalarSubqueryIsAppliedOnlyOnce()
418:    public void testSameInSubqueryIsAppliedOnlyOnce()
436:    public void testSameQualifiedSubqueryIsAppliedOnlyOnce()
459:    public void testRemoveUnreferencedScalarInputApplyNodes()
465:    public void testSubqueryPruning()
482:    public void testJoinOutputPruning()
512:    public void testCorrelatedSubqueries()
524:    public void testCorrelatedJoinWithLimit()
554:    public void testCorrelatedJoinWithTopN()
590:    public void testCorrelatedScalarSubqueryInSelect()
606:    public void testStreamingAggregationForCorrelatedSubquery()
647:    public void testStreamingAggregationOverJoin()
706:    public void testCorrelatedInUncorrelatedFiltersPushDown()
724:    public void testSymbolsPrunedInCorrelatedInPredicateSource()
737:    public void testDoubleNestedCorrelatedSubqueries()
759:    public void testCorrelatedScalarAggregationRewriteToLeftOuterJoin()
774:    public void testRemovesTrivialFilters()
787:    public void testPruneCountAggregationOverScalar()
804:    public void testPickTableLayoutWithFilter()
824:    public void testBroadcastCorrelatedSubqueryAvoidsRemoteExchangeBeforeAggregation()
877:    public void testUsesDistributedJoinIfNaturallyPartitionedOnProbeSymbols()
936:    public void testDistributedSort()
963:    public void testRemoveAggregationInSemiJoin()
971:    public void testOrderByFetch()
985:    public void testFetch()
997:    public void testOffset()
1067:    public void testWithTies()
1133:    public void testRedundantLimitNodeRemoval()
1156:    public void testRemoveSingleRowSort()
1174:    public void testRedundantTopNNodeRemoval()
1205:    public void testRedundantDistinctLimitNodeRemoval()
1231:    public void testRedundantHashRemovalForUnionAll()
1248:    public void testRedundantHashRemovalForMarkDistinct()
1268:    public void testRedundantHashRemovalForUnionAllAndMarkDistinct()
1287:    public void testRemoveRedundantCrossJoin()
1310:    public void testRemoveRedundantInnerJoin()
1322:    public void testRemoveRedundantLeftJoin()
1330:    public void testRemoveRedundantRightJoin()
presto-main/src/test/java/io/prestosql/sql/planner:
AbstractPredicatePushdownTest.java
BenchmarkPlanner.java
TestCanonicalize.java
TestCompilerConfig.java
TestConnectorExpressionTranslator.java
TestDesugarTryExpressionRewriter.java
TestDeterminismEvaluator.java
TestDomainTranslator.java
TestDynamicFilter.java
TestEffectivePredicateExtractor.java
TestEqualityInference.java
TestGroupingOperationRewriter.java
TestHaving.java
TestInsert.java
TestLiteralEncoder.java
TestLocalDynamicFilter.java
TestLocalDynamicFiltersCollector.java
TestLocalExecutionPlanner.java
TestLogicalPlanner.java
TestOrderBy.java
TestPartialTranslator.java
TestPlanMatchingFramework.java
TestPredicatePushdown.java
TestPredicatePushdownWithoutDynamicFilter.java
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
TestRemoveUnsupportedDynamicFilters.java
TestReorderWindows.java
TestSetFlatteningOptimizer.java
TestUnion.java
TestUnionWithReplicatedJoin.java
TestWindow.java
TestWindowFilterPushDown.java
classes
generated-sources
generated-test-sources
maven-status
surefire-reports
test-classes

~~~

#### 7. bash

~~~
cd /testbed; sed -n 330,620p presto-main/src/main/java/io/prestosql/sql/planner/optimizations/StreamPropertyDerivations.java; grep -n "LOCAL\|exchange(" -r presto-main/src/test/java/io/prestosql/sql/planner --include=*.java | head -120
~~~

**Result 7**

~~~
exit code 0, 0.2s
        }

        //
        // Nodes that rewrite and/or drop symbols
        //

        @Override
        public StreamProperties visitProject(ProjectNode node, List<StreamProperties> inputProperties)
        {
            StreamProperties properties = Iterables.getOnlyElement(inputProperties);

            // We can describe properties in terms of inputs that are projected unmodified (i.e., identity projections)
            Map<Symbol, Symbol> identities = computeIdentityTranslations(node.getAssignments().getMap());
            return properties.translate(column -> Optional.ofNullable(identities.get(column)));
        }

        private static Map<Symbol, Symbol> computeIdentityTranslations(Map<Symbol, Expression> assignments)
        {
            Map<Symbol, Symbol> inputToOutput = new HashMap<>();
            for (Map.Entry<Symbol, Expression> assignment : assignments.entrySet()) {
                if (assignment.getValue() instanceof SymbolReference) {
                    inputToOutput.put(Symbol.from(assignment.getValue()), assignment.getKey());
                }
            }
            return inputToOutput;
        }

        @Override
        public StreamProperties visitGroupId(GroupIdNode node, List<StreamProperties> inputProperties)
        {
            Map<Symbol, Symbol> inputToOutputMappings = new HashMap<>();
            for (Map.Entry<Symbol, Symbol> setMapping : node.getGroupingColumns().entrySet()) {
                if (node.getCommonGroupingColumns().contains(setMapping.getKey())) {
                    // TODO: Add support for translating a property on a single column to multiple columns
                    // when GroupIdNode is copying a single input grouping column into multiple output grouping columns (i.e. aliases), this is basically picking one arbitrarily
                    inputToOutputMappings.putIfAbsent(setMapping.getValue(), setMapping.getKey());
                }
            }

            // TODO: Add support for translating a property on a single column to multiple columns
            // this is deliberately placed after the grouping columns, because preserving properties has a bigger perf impact
            for (Symbol argument : node.getAggregationArguments()) {
                inputToOutputMappings.putIfAbsent(argument, argument);
            }

            return Iterables.getOnlyElement(inputProperties).translate(column -> Optional.ofNullable(inputToOutputMappings.get(column)));
        }

        @Override
        public StreamProperties visitAggregation(AggregationNode node, List<StreamProperties> inputProperties)
        {
            StreamProperties properties = Iterables.getOnlyElement(inputProperties);

            // Only grouped symbols projected symbols are passed through
            return properties.translate(symbol -> node.getGroupingKeys().contains(symbol) ? Optional.of(symbol) : Optional.empty());
        }

        @Override
        public StreamProperties visitStatisticsWriterNode(StatisticsWriterNode node, List<StreamProperties> inputProperties)
        {
            StreamProperties properties = Iterables.getOnlyElement(inputProperties);
            // analyze finish only outputs row count
            return properties.withUnspecifiedPartitioning();
        }

        @Override
        public StreamProperties visitTableFinish(TableFinishNode node, List<StreamProperties> inputProperties)
        {
            StreamProperties properties = Iterables.getOnlyElement(inputProperties);
            // table finish only outputs the row count
            return properties.withUnspecifiedPartitioning();
        }

        @Override
        public StreamProperties visitTableDelete(TableDeleteNode node, List<StreamProperties> inputProperties)
        {
            // delete only outputs a single row count
            return StreamProperties.singleStream();
        }

        @Override
        public StreamProperties visitDelete(DeleteNode node, List<StreamProperties> inputProperties)
        {
            StreamProperties properties = Iterables.getOnlyElement(inputProperties);
            // delete only outputs the row count
            return properties.withUnspecifiedPartitioning();
        }

        @Override
        public StreamProperties visitTableWriter(TableWriterNode node, List<StreamProperties> inputProperties)
        {
            StreamProperties properties = Iterables.getOnlyElement(inputProperties);
            // table writer only outputs the row count
            return properties.withUnspecifiedPartitioning();
        }

        @Override
        public StreamProperties visitUnnest(UnnestNode node, List<StreamProperties> inputProperties)
        {
            StreamProperties properties = Iterables.getOnlyElement(inputProperties);

            // We can describe properties in terms of inputs that are projected unmodified (i.e., not the unnested symbols)
            Set<Symbol> passThroughInputs = ImmutableSet.copyOf(node.getReplicateSymbols());
            StreamProperties translatedProperties = properties.translate(column -> {
                if (passThroughInputs.contains(column)) {
                    return Optional.of(column);
                }
                return Optional.empty();
            });

            switch (node.getJoinType()) {
                case INNER:
                case LEFT:
                    return translatedProperties;
                case RIGHT:
                case FULL:
                    return translatedProperties.unordered(true);
                default:
                    throw new UnsupportedOperationException("Unknown UNNEST join type: " + node.getJoinType());
            }
        }

        @Override
        public StreamProperties visitExplainAnalyze(ExplainAnalyzeNode node, List<StreamProperties> inputProperties)
        {
            StreamProperties properties = Iterables.getOnlyElement(inputProperties);
            // explain only outputs the plan string
            re
...[15464 characters omitted]...
dExchangesPlans.java:189:                                        exchange(REMOTE, REPARTITION,
presto-main/src/test/java/io/prestosql/sql/planner/optimizations/TestAddExchangesPlans.java:206:                                        exchange(REMOTE, REPARTITION, ImmutableList.of(), ImmutableSet.of("partition1", "partition2"),
presto-main/src/test/java/io/prestosql/sql/planner/optimizations/TestAddExchangesPlans.java:209:                                        exchange(REMOTE, REPARTITION, ImmutableList.of(), ImmutableSet.of("partition3", "partition3"),
presto-main/src/test/java/io/prestosql/sql/planner/optimizations/TestAddExchangesPlans.java:223:                                        exchange(REMOTE, REPARTITION, ImmutableList.of(), ImmutableSet.of("partition1"),
presto-main/src/test/java/io/prestosql/sql/planner/optimizations/TestAddExchangesPlans.java:226:                                        exchange(REMOTE, REPARTITION, ImmutableList.of(), ImmutableSet.of("partition3"),
presto-main/src/test/java/io/prestosql/sql/planner/optimizations/TestAddExchangesPlans.java:270:                                        exchange(
presto-main/src/test/java/io/prestosql/sql/planner/optimizations/TestAddExchangesPlans.java:271:                                                LOCAL,
presto-main/src/test/java/io/prestosql/sql/planner/optimizations/TestForceSingleNodeOutput.java:42:                        exchange(ExchangeNode.Scope.REMOTE, ExchangeNode.Type.GATHER,
presto-main/src/test/java/io/prestosql/sql/planner/optimizations/TestForceSingleNodeOutput.java:57:                        exchange(ExchangeNode.Scope.REMOTE, ExchangeNode.Type.GATHER,
presto-main/src/test/java/io/prestosql/sql/planner/optimizations/TestForceSingleNodeOutput.java:68:                        exchange(ExchangeNode.Scope.REMOTE, ExchangeNode.Type.GATHER,
presto-main/src/test/java/io/prestosql/sql/planner/optimizations/TestForceSingleNodeOutput.java:74:                        exchange(ExchangeNode.Scope.REMOTE, ExchangeNode.Type.GATHER,
presto-main/src/test/java/io/prestosql/sql/planner/sanity/TestValidateAggregationsWithDefaultValues.java:44:import static io.prestosql.sql.planner.plan.ExchangeNode.Scope.LOCAL;
presto-main/src/test/java/io/prestosql/sql/planner/sanity/TestValidateAggregationsWithDefaultValues.java:119:                        .source(builder.exchange(e -> e
presto-main/src/test/java/io/prestosql/sql/planner/sanity/TestValidateAggregationsWithDefaultValues.java:138:                        .source(builder.exchange(e -> e
presto-main/src/test/java/io/prestosql/sql/planner/sanity/TestValidateAggregationsWithDefaultValues.java:140:                                .scope(LOCAL)
presto-main/src/test/java/io/prestosql/sql/planner/sanity/TestValidateAggregationsWithDefaultValues.java:159:                                builder.exchange(e -> e
presto-main/src/test/java/io/prestosql/sql/planner/sanity/TestValidateAggregationsWithDefaultValues.java:161:                                        .scope(LOCAL)
presto-main/src/test/java/io/prestosql/sql/planner/TestInsert.java:40:import static io.prestosql.sql.planner.plan.ExchangeNode.Scope.LOCAL;
presto-main/src/test/java/io/prestosql/sql/planner/TestInsert.java:106:                                        exchange(LOCAL, REPARTITION, ImmutableList.of(), ImmutableSet.of("column1"),
presto-main/src/test/java/io/prestosql/sql/planner/TestInsert.java:107:                                                exchange(REMOTE, REPARTITION, ImmutableList.of(), ImmutableSet.of("column1"),
presto-main/src/test/java/io/prestosql/sql/planner/TestInsert.java:120:                                exchange(LOCAL, REPARTITION, ImmutableList.of(), ImmutableSet.of(),
presto-main/src/test/java/io/prestosql/sql/planner/TestInsert.java:133:                                        exchange(LOCAL, REPARTITION, ImmutableList.of(), ImmutableSet.of("column1"),
presto-main/src/test/java/io/prestosql/sql/planner/TestInsert.java:134:                                                exchange(REMOTE, REPARTITION, ImmutableList.of(), ImmutableSet.of("column1"),
presto-main/src/test/java/io/prestosql/sql/planner/TestInsert.java:148:                                exchange(LOCAL, REPARTITION, ImmutableList.of(), ImmutableSet.of(),
presto-main/src/test/java/io/prestosql/sql/planner/TestInsert.java:161:                                exchange(LOCAL, REPARTITION, ImmutableList.of(), ImmutableSet.of(),
presto-main/src/test/java/io/prestosql/sql/planner/TestInsert.java:173:                                exchange(LOCAL, GATHER, ImmutableList.of(), ImmutableSet.of(),
presto-main/src/test/java/io/prestosql/sql/planner/TestInsert.java:174:                                        exchange(REMOTE, REPARTITION, ImmutableList.of(), ImmutableSet.of("column1"),
presto-main/src/test/java/io/prestosql/sql/planner/TestInsert.java:187:                                exchange(LOCAL, REPARTITION, ImmutableList.of(), ImmutableSet.of(),
presto-main/src/test/java/io/prestosql/sql/planner/assertions/PlanMatchPattern.java:499:    public static PlanMatchPattern exchange(PlanMatchPattern... sources)
presto-main/src/test/java/io/prestosql/sql/planner/assertions/PlanMatchPattern.java:504:    public static PlanMatchPattern exchange(ExchangeNode.Scope scope, ExchangeNode.Type type, PlanMatchPattern... sources)
presto-main/src/test/java/io/prestosql/sql/planner/assertions/PlanMatchPattern.java:506:        return exchange(scope, type, ImmutableList.of(), sources);
presto-main/src/test/java/io/prestosql/sql/planner/assertions/PlanMatchPattern.java:509:    public static PlanMatchPattern exchange(ExchangeNode.Scope scope, ExchangeNode.Type type, List<Ordering> orderBy, PlanMatchPattern... sources)
presto-main/src/test/java/io/prestosql/sql/planner/assertions/PlanMatchPattern.java:511:        return exchange(scope, type, orderBy, ImmutableSet.of(), sources);
presto-main/src/test/java/io/prestosql/sql/planner/assertions/PlanMatchPattern.java:514:    public static PlanMatchPattern exchange(ExchangeNode.Scope scope, ExchangeNode.Type type, List<Ordering> orderBy, Set<String> partitionedBy, PlanMatchPattern... sources)
presto-main/src/test/java/io/prestosql/sql/planner/assertions/PlanMatchPattern.java:516:        return exchange(scope, type, orderBy, partitionedBy, Optional.empty(), sources);
presto-main/src/test/java/io/prestosql/sql/planner/assertions/PlanMatchPattern.java:519:    public static PlanMatchPattern exchange(
presto-main/src/test/java/io/prestosql/sql/planner/iterative/rule/TestPruneExchangeColumns.java:47:                            p.exchange(e -> e
presto-main/src/test/java/io/prestosql/sql/planner/iterative/rule/TestPruneExchangeColumns.java:64:                            p.exchange(e -> e
presto-main/src/test/java/io/prestosql/sql/planner/iterative/rule/TestPruneExchangeColumns.java:85:                            p.exchange(e -> e
presto-main/src/test/java/io/prestosql/sql/planner/iterative/rule/TestPruneExchangeColumns.java:105:                            p.exchange(e -> e
presto-main/src/test/java/io/prestosql/sql/planner/iterative/rule/TestPruneExchangeColumns.java:123:                            p.exchange(e -> e
presto-main/src/test/java/io/prestosql/sql/planner/iterative/rule/TestPruneExchangeColumns.java:131:                                exchange(
presto-main/src/test/java/io/prestosql/sql/planner/iterative/rule/TestPruneExchangeColumns.java:154:                            p.exchange(e -> e
presto-main/src/test/java/io/prestosql/sql/planner/iterative/rule/TestPruneExchangeColumns.java:163:                                exchange(
presto-main/src/test/java/io/prestosql/sql/planner/iterative/rule/TestPruneExchangeSourceColumns.java:39:                    return p.exchange(e -> e
presto-main/src/test/java/io/prestosql/sql/planner/iterative/rule/TestPruneExchangeSourceColumns.java:47:                        exchange(
presto-main/src/test/java/io/prestosql/sql/planner/iterative/rule/TestPruneExchangeSourceColumns.java:64:                    return p.exchange(e -> e
presto-main/src/test/java/io/prestosql/sql/planner/iterative/rule/TestPruneExchangeSourceColumns.java:72:                        exchange(
presto-main/src/test/java/io/prestosql/sql/planner/iterative/rule/TestPruneExchangeSourceColumns.java:89:                    return p.exchange(e -> e
presto-main/src/test/java/io/prestosql/sql/planner/iterative/rule/TestPushProjectionThroughExchange.java:67:                            p.exchange(e -> e
presto-main/src/test/java/io/prestosql/sql/planner/iterative/rule/TestPushProjectionThroughExchange.java:89:                            p.exchange(e -> e
presto-main/src/test/java/io/prestosql/sql/planner/iterative/rule/TestPushProjectionThroughExchange.java:99:                        exchange(
presto-main/src/test/java/io/prestosql/sql/planner/iterative/rule/TestPushProjectionThroughExchange.java:124:                            p.exchange(e -> e
presto-main/src/test/java/io/prestosql/sql/planner/iterative/rule/TestPushProjectionThroughExchange.java:135:                                exchange(
presto-main/src/test/java/io/prestosql/sql/planner/iterative/rule/TestPushProjectionThroughExchange.java:158:                            p.exchange(e -> e
presto-main/src/test/java/io/prestosql/sql/planner/iterative/rule/TestPushProjectionThroughExchange.java:164:                        exchange(
presto-main/src/test/java/io/prestosql/sql/planner/iterative/rule/TestPushProjectionThroughExchange.java:184:                            p.exchange(e -> e
presto-main/src/test/java/io/prestosql/sql/planner/iterative/rule/TestPushProjectionThroughExchange.java:190:                        exchange(
presto-main/src/test/java/io/prestosql/sql/planner/iterative/rule/TestPushProjectionThroughExchange.java:213:                            p.exchange(e -> e
presto-main/src/test/java/io/prestosql/sql/planner/iterative/rule/TestPushProjectionThroughExchange.java:219:                        exchange(

~~~

#### 8. bash

~~~
cd /testbed; sed -n 568,625p presto-main/src/main/java/io/prestosql/sql/planner/optimizations/AddLocalExchanges.java; T=presto-main/src/test/java/io/prestosql/sql/planner/optimizations/TestAddExchangesPlans.java; sed -n 14,85p $T; sed -n 230,340p $T; sed -n 60,90p presto-main/src/main/java/io/prestosql/sql/planner/plan/Assignments.java
~~~

**Result 8**

~~~
exit code 0, 0.3s
                return deriveProperties(exchangeNode, inputProperties);
            }

            Optional<List<Symbol>> preferredPartitionColumns = preferredProperties.getPartitioningColumns();
            if (preferredPartitionColumns.isPresent()) {
                ExchangeNode exchangeNode = new ExchangeNode(
                        idAllocator.getNextId(),
                        REPARTITION,
                        LOCAL,
                        new PartitioningScheme(
                                Partitioning.create(FIXED_HASH_DISTRIBUTION, preferredPartitionColumns.get()),
                                node.getOutputSymbols(),
                                Optional.empty()),
                        sources,
                        inputLayouts,
                        Optional.empty());
                return deriveProperties(exchangeNode, inputProperties);
            }

            // multiple streams preferred
            ExchangeNode result = new ExchangeNode(
                    idAllocator.getNextId(),
                    REPARTITION,
                    LOCAL,
                    new PartitioningScheme(Partitioning.create(FIXED_ARBITRARY_DISTRIBUTION, ImmutableList.of()), node.getOutputSymbols()),
                    sources,
                    inputLayouts,
                    Optional.empty());
            ExchangeNode exchangeNode = result;

            return deriveProperties(exchangeNode, inputProperties);
        }

        //
        // Joins
        //

        @Override
        public PlanWithProperties visitJoin(JoinNode node, StreamPreferredProperties parentPreferences)
        {
            PlanWithProperties probe = planAndEnforce(
                    node.getLeft(),
                    defaultParallelism(session),
                    parentPreferences.constrainTo(node.getLeft().getOutputSymbols()).withDefaultParallelism(session));

            if (isSpillEnabled(session)) {
                if (probe.getProperties().getDistribution() != FIXED) {
                    // Disable spill for joins over non-fixed streams as otherwise we would need to insert local exchange.
                    // Such local exchanges can hurt performance when spill is not triggered.
                    // When spill is not triggered it should not induce performance penalty.
                    node = node.withSpillable(false);
                }
                else {
                    node = node.withSpillable(true);
                }
            }

            // this build consumes the input completely, so we do not pass through parent preferences

package io.prestosql.sql.planner.optimizations;

import com.google.common.collect.ImmutableList;
import com.google.common.collect.ImmutableMap;
import com.google.common.collect.ImmutableSet;
import io.prestosql.Session;
import io.prestosql.plugin.tpch.TpchConnectorFactory;
import io.prestosql.sql.analyzer.FeaturesConfig;
import io.prestosql.sql.analyzer.FeaturesConfig.JoinDistributionType;
import io.prestosql.sql.analyzer.FeaturesConfig.JoinReorderingStrategy;
import io.prestosql.sql.planner.assertions.BasePlanTest;
import io.prestosql.sql.planner.assertions.PlanMatchPattern;
import io.prestosql.sql.planner.assertions.RowNumberSymbolMatcher;
import io.prestosql.sql.planner.plan.ExchangeNode;
import io.prestosql.sql.planner.plan.FilterNode;
import io.prestosql.sql.planner.plan.JoinNode.DistributionType;
import io.prestosql.sql.planner.plan.MarkDistinctNode;
import io.prestosql.sql.planner.plan.ValuesNode;
import io.prestosql.testing.LocalQueryRunner;
import org.testng.annotations.Test;

import java.util.Optional;

import static io.prestosql.SystemSessionProperties.IGNORE_DOWNSTREAM_PREFERENCES;
import static io.prestosql.SystemSessionProperties.JOIN_DISTRIBUTION_TYPE;
import static io.prestosql.SystemSessionProperties.JOIN_REORDERING_STRATEGY;
import static io.prestosql.SystemSessionProperties.SPILL_ENABLED;
import static io.prestosql.SystemSessionProperties.TASK_CONCURRENCY;
import static io.prestosql.sql.analyzer.FeaturesConfig.JoinDistributionType.PARTITIONED;
import static io.prestosql.sql.analyzer.FeaturesConfig.JoinReorderingStrategy.ELIMINATE_CROSS_JOINS;
import static io.prestosql.sql.planner.assertions.PlanMatchPattern.aggregation;
import static io.prestosql.sql.planner.assertions.PlanMatchPattern.any;
import static io.prestosql.sql.planner.assertions.PlanMatchPattern.anyNot;
import static io.prestosql.sql.planner.assertions.PlanMatchPattern.anyTree;
import static io.prestosql.sql.planner.assertions.PlanMatchPattern.equiJoinClause;
import static io.prestosql.sql.planner.assertions.PlanMatchPattern.exchange;
import static io.prestosql.sql.planner.assertions.PlanMatchPattern.expression;
import static io.prestosql.sql.planner.assertions.PlanMatchPattern.filter;
import static io.prestosql.sql.planner.assertions.PlanMatchPattern.join;
import static io.prestosql.sql.planner.assertions.PlanMatchPattern.limit;
import static io.prestosql.sql.planner.assertions.PlanMatchPattern.node;
import static io.prestosql.sql.planner.assertions.PlanMatchPattern.output;
import static io.prestosql.sql.planner.assertions.PlanMatchPattern.project;
import static io.prestosql.sql.planner.assertions.PlanMatchPattern.rowNumber;
import static io.prestosql.sql.planner.assertions.PlanMatchPattern.sort;
import static io.prestosql.sql.planner.assertions.PlanMatchPattern.tableScan;
import static io.prestosql.sql.planner.assertions.PlanMatchPattern.topN;
import static io.prestosql.sql.planner.assertions.PlanMatchPattern.values;
import static io.prestosql.sql.planner.plan.ExchangeNode.Scope.LOCAL;
import static io.prestosql.sql.planner.plan.ExchangeNode.Scope.REMOTE;
import static io.prestosql.sql.planner.plan.ExchangeNode.Type.REPARTITION;
import static io.prestosql.sql.planner.plan.ExchangeNode.Type.REPLICATE;
import static io.prestosql.sql.planner.plan.JoinNode.DistributionType.REPLICATED;
import static io.prestosql.sql.planner.plan.JoinNode.Type.INNER;
import static io.prestosql.sql.planner.plan.TopNNode.Step.FINAL;
import static io.prestosql.sql.tree.SortItem.NullOrdering.LAST;
import static io.prestosql.sql.tree.SortItem.Ordering.ASCENDING;
import static io.prestosql.testing.TestingSession.testSessionBuilder;

public class TestAddExchangesPlans
        extends BasePlanTest
{
    @Override
    protected LocalQueryRunner createLocalQueryRunner()
    {
        Session session = testSessionBuilder()
                .setCatalog("tpch")
                .setSchema("tiny")
                .build();
        FeaturesConfig featuresConfig = new FeaturesConfig()
                .setSpillerSpillPaths("/tmp/test_spill_path");
                                                                        node(ValuesNode.class)))))))));
    }

    @Test
    public void testImplementOffsetWithOrderedSource()
    {
        // no repartitioning exchange is added below row number, so the ordering established by topN is preserved.
        // also, no repartitioning exchange is added above row number, so the order is respected at output.
        assertPlan(
                "SELECT name FROM nation ORDER BY regionkey, name OFFSET 5 LIMIT 2",
                output(
                        project(
                                ImmutableMap.of("name", PlanMatchPattern.expression("name")),
                                filter(
                                        "row_num > BIGINT '5'",
                                        rowNumber(
                                                pattern -> pattern
                                                        .partitionBy(ImmutableList.of()),
                                                project(
                                                        ImmutableMap.of("name", PlanMatchPattern.expression("name")),
                                                        topN(
                                                                7,
                                                                ImmutableList.of(sort("regionkey", ASCENDING, LAST), sort("name", ASCENDING, LAST)),
                                                                FINAL,
                                                                anyTree(
                                                                        tableScan("nation", ImmutableMap.of("NAME", "name", "REGIONKEY", "regionkey"))))))
                                                .withAlias("row_num", new RowNumberSymbolMatcher())))));
    }

    @Test
    public void testImplementOffsetWithUnorderedSource()
    {
        // no ordering of output is expected; repartitioning exchange is present in the plan
        assertPlan(
                "SELECT name FROM nation OFFSET 5 LIMIT 2",
                any(
                        project(
                                ImmutableMap.of("name", PlanMatchPattern.expression("name")),
                                filter(
                                        "row_num > BIGINT '5'",
                                        exchange(
                                                LOCAL,
                                                REPARTITION,
                                                rowNumber(
                                                        pattern -> pattern
                                                                .partitionBy(ImmutableList.of()),
                                                        limit(
                                                                7,
                                                                anyTree(
                                                                        tableScan("nation", ImmutableMap.of("NAME", "name")))))
                                                        .withAlias("row_num", new RowNumberSymbolMatcher()))))));
    }

    private Session spillEnabledWithJoinDistributionType(JoinDistributionType joinDistributionType)
    {
        return Session.builder(getQueryRunner().getDefaultSession())
                .setSystemProperty(JOIN_DISTRIBUTION_TYPE, joinDistributionType.toString())
                .setSystemProperty(SPILL_ENABLED, "true")
                .setSystemProperty(TASK_CONCURRENCY, "16")
                .build();
    }

    private Session noJoinReordering()
    {
        return Session.builder(getQueryRunner().getDefaultSession())
                .setSystemProperty(JOIN_REORDERING_STRATEGY, JoinReorderingStrategy.NONE.name())
                .setSystemProperty(JOIN_DISTRIBUTION_TYPE, JoinDistributionType.BROADCAST.name())
                .setSystemProperty(SPILL_ENABLED, "true")
                .setSystemProperty(TASK_CONCURRENCY, "16")
                .build();
    }
}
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

~~~

#### 9. bash

~~~
cd /testbed; grep -n "public static PlanMatchPattern\|public static .*Pattern" -A3 presto-main/src/test/java/io/prestosql/sql/planner/assertions/PlanMatchPattern.java | grep -A3 "rowNumber\|topN\| window\|project\| sort\|limit\| values\|enforce"; sed -n 14,200p presto-main/src/test/java/io/prestosql/sql/planner/assertions/BasePlanTest.java; sed -n '/AddLocalExchanges/,$p' presto-main/src/main/java/io/prestosql/sql/planner/PlanOptimizers.java | tail -60; grep -rn "SymbolReference.class::isInstance\|instanceof SymbolReference)" presto-main/src/main/java/io/prestosql/sql/planner | head
~~~

**Result 9**

~~~
exit code 0, 0.2s
148-            TupleDomain<Predicate<ColumnHandle>> enforcedConstraints,
149-            Map<String, Predicate<ColumnHandle>> expectedColumns)
--
156:    public static PlanMatchPattern strictTableScan(String expectedTableName, Map<String, String> columnReferences)
--
264:    public static PlanMatchPattern distinctLimit(long limit, List<String> distinctSymbols, PlanMatchPattern source)
265-    {
266-        return node(DistinctLimitNode.class, source).with(new DistinctLimitMatcher(
267-                limit,
--
272:    public static PlanMatchPattern distinctLimit(long limit, List<String> distinctSymbols, String hashSymbol, PlanMatchPattern source)
273-    {
274-        return node(DistinctLimitNode.class, source).with(new DistinctLimitMatcher(
275-                limit,
--
280:    public static PlanMatchPattern markDistinct(
281-            String markerSymbol,
--
318:    public static PlanMatchPattern window(Consumer<WindowMatcher.Builder> handler, PlanMatchPattern source)
319-    {
320-        WindowMatcher.Builder builder = new WindowMatcher.Builder(source);
321-        handler.accept(builder);
--
325:    public static PlanMatchPattern rowNumber(Consumer<RowNumberMatcher.Builder> handler, PlanMatchPattern source)
326-    {
327-        RowNumberMatcher.Builder builder = new RowNumberMatcher.Builder(source);
328-        handler.accept(builder);
--
332:    public static PlanMatchPattern topNRowNumber(Consumer<TopNRowNumberMatcher.Builder> handler, PlanMatchPattern source)
333-    {
334-        TopNRowNumberMatcher.Builder builder = new TopNRowNumberMatcher.Builder(source);
335-        handler.accept(builder);
--
339:    public static PlanMatchPattern sort(PlanMatchPattern source)
340-    {
341-        return node(SortNode.class, source);
342-    }
--
344:    public static PlanMatchPattern sort(List<Ordering> orderBy, PlanMatchPattern source)
345-    {
346-        return node(SortNode.class, source)
347-                .with(new SortMatcher(orderBy));
--
350:    public static PlanMatchPattern topN(long count, List<Ordering> orderBy, PlanMatchPattern source)
351-    {
352-        return topN(count, orderBy, TopNNode.Step.SINGLE, source);
353-    }
--
355:    public static PlanMatchPattern topN(long count, List<Ordering> orderBy, TopNNode.Step step, PlanMatchPattern source)
356-    {
357-        return node(TopNNode.class, source).with(new TopNMatcher(count, orderBy, step));
358-    }
--
377:    public static PlanMatchPattern project(PlanMatchPattern source)
378-    {
379-        return node(ProjectNode.class, source);
380-    }
--
382:    public static PlanMatchPattern project(Map<String, ExpressionMatcher> assignments, PlanMatchPattern source)
383-    {
384-        PlanMatchPattern result = project(source);
385-        assignments.entrySet().forEach(
--
390:    public static PlanMatchPattern identityProject(PlanMatchPattern source)
--
398-         * Under the current implementation of project, all of the outputs are also in the assignment.
--
406:    public static PlanMatchPattern semiJoin(String sourceSymbolAlias, String filteringSymbolAlias, String outputAlias, PlanMatchPattern source, PlanMatchPattern filtering)
407-    {
--
620:    public static PlanMatchPattern values(Map<String, Integer> aliasToIndex)
621-    {
622-        return values(aliasToIndex, Optional.empty(), Optional.empty());
623-    }
--
625:    public static PlanMatchPattern values(String... aliases)
626-    {
627-        return values(ImmutableList.copyOf(aliases));
628-    }
--
630:    public static PlanMatchPattern values(List<String> aliases, List<List<Expression>> expectedRows)
631-    {
632-        return values(aliases, Optional.of(expectedRows));
633-    }
--
635:    public static PlanMatchPattern values(List<String> aliases)
636-    {
637-        return values(aliases, Optional.empty());
638-    }
--
640:    public static PlanMatchPattern offset(long rowCount, PlanMatchPattern source)
--
645:    public static PlanMatchPattern limit(long limit, PlanMatchPattern source)
646-    {
647-        return limit(limit, ImmutableList.of(), false, source);
648-    }
--
650:    public static PlanMatchPattern limit(long limit, List<Ordering> tiesResolvers, PlanMatchPattern source)
651-    {
652-        return limit(limit, tiesResolvers, false, source);
653-    }
--
655:    public static PlanMatchPattern limit(long limit, List<Ordering> tiesResolvers, boolean partial, PlanMatchPattern source)
656-    {
657-        return node(LimitNode.class, source).with(new LimitMatcher(limit, tiesResolvers, partial));
658-    }
--
660:    public static PlanMatchPattern enforceSingleRow(PlanMatchPattern source)
661-    {
662-        return node(EnforceSingleRowNode.class, source);
663-    }
package io.prestosql.sql.planner.assertions;

import com.google.common.collect.ImmutableList;
import com.google.common.collect.ImmutableMap;
import com.google.common.collect.ImmutableSet;
import io.prestosql.Session;
import io.prestosql.connector.CatalogName;
import io.prestosql.execution.warnings.WarningCollector;
import io.prestosql.plugin.tpch.TpchConnectorFactory;
import io.prestosql.sql.planner.LogicalPlanner;
import io.prestosql.sql.planner.Plan;
import io.prestosql.sql.planner.RuleStatsRecorder;
import io.prestosql.sql.planner.SubPlan;
import io.prestosql.sql.planner.TypeAnalyzer;
import io.prestosql.sql.planner.iterative.IterativeOptimizer;
import io.prestosql.sql.planner.iterative.rule.RemoveRedundantIdentityProjections;
import io.prestosql.sql.planner.optimizations.PlanOptimizer;
import io.prestosql.sql.planner.optimizations.PruneUnreferencedOutputs;
import io.prestosql.sql.planner.optimizations.UnaliasSymbolReferences;
import io.prestosql.testing.LocalQueryRunner;
import org.intellij.lang.annotations.Language;
import org.testng.annotations.AfterClass;
import org.testng.annotations.BeforeClass;

import java.util.List;
import java.util.Map;
import java.util.function.Consumer;
import java.util.function.Predicate;

import static io.airlift.testing
...[533 characters omitted]...
is(ImmutableMap.of());
    }

    public BasePlanTest(Map<String, String> sessionProperties)
    {
        this.sessionProperties = requireNonNull(sessionProperties, "sessionProperties is null");
    }

    // Subclasses should implement this method to inject their own query runners
    protected LocalQueryRunner createLocalQueryRunner()
    {
        Session.SessionBuilder sessionBuilder = testSessionBuilder()
                .setCatalog("local")
                .setSchema("tiny")
                .setSystemProperty("task_concurrency", "1"); // these tests don't handle exchanges from local parallel

        sessionProperties.entrySet().forEach(entry -> sessionBuilder.setSystemProperty(entry.getKey(), entry.getValue()));

        LocalQueryRunner queryRunner = LocalQueryRunner.create(sessionBuilder.build());

        queryRunner.createCatalog(queryRunner.getDefaultSession().getCatalog().get(),
                new TpchConnectorFactory(1),
                ImmutableMap.of());
        return queryRunner;
    }

    @BeforeClass
    public final void initPlanTest()
    {
        this.queryRunner = createLocalQueryRunner();
    }

    @AfterClass(alwaysRun = true)
    public final void destroyPlanTest()
    {
        closeAllRuntimeException(queryRunner);
        queryRunner = null;
    }

    protected CatalogName getCurrentConnectorId()
    {
        return queryRunner.inTransaction(transactionSession -> queryRunner.getMetadata().getCatalogHandle(transactionSession, transactionSession.getCatalog().get())).get();
    }

    protected LocalQueryRunner getQueryRunner()
    {
        return queryRunner;
    }

    protected void assertPlan(String sql, PlanMatchPattern pattern)
    {
        assertPlan(sql, OPTIMIZED_AND_VALIDATED, pattern);
    }

    protected void assertPlan(String sql, Session session, PlanMatchPattern pattern)
    {
        assertPlanWithSession(sql, session, true, pattern);
    }

    protected void assertPlan(String sql, LogicalPlanner.Stage stage, PlanMatchPattern pattern)
    {
        List<PlanOptimizer> optimizers = queryRunner.getPlanOptimizers(true);

        assertPlan(sql, stage, pattern, optimizers);
    }

    protected void assertPlan(String sql, PlanMatchPattern pattern, List<PlanOptimizer> optimizers)
    {
        assertPlan(sql, OPTIMIZED, pattern, optimizers);
    }

    protected void assertPlan(String sql, LogicalPlanner.Stage stage, PlanMatchPattern pattern, Predicate<PlanOptimizer> optimizerPredicate)
    {
        List<PlanOptimizer> optimizers = queryRunner.getPlanOptimizers(true).stream()
                .filter(optimizerPredicate)
                .collect(toList());

        assertPlan(sql, stage, pattern, optimizers);
    }

    protected void assertPlan(String sql, LogicalPlanner.Stage stage, PlanMatchPattern pattern, List<PlanOptimizer> optimizers)
    {
        queryRunner.inTransaction(transactionSession -> {
            Plan actualPlan = queryRunner.createPlan(transactionSession, sql, optimizers, stage, WarningCollector.NOOP);
            PlanAssert.assertPlan(transactionSession, queryRunner.getMetadata(), queryRunner.getStatsCalculator(), actualPlan, pattern);
            return null;
        });
    }

    protected void assertDistributedPlan(String sql, PlanMatchPattern pattern)
    {
        assertDistributedPlan(sql, getQueryRunner().getDefaultSession(), pattern);
    }

    protected void assertDistributedPlan(String sql, Session session, PlanMatchPattern pattern)
    {
        assertPlanWithSession(sql, session, false, pattern);
    }

    protected void assertMinimallyOptimizedPlan(@Language("SQL") String sql, PlanMatchPattern pattern)
    {
        List<PlanOptimizer> optimizers = ImmutableList.of(
                new UnaliasSymbolReferences(getQueryRunner().getMetadata()),
                new PruneUnreferencedOutputs(queryRunner.getMetadata(), new TypeAnalyzer(queryRunner.getSqlParser(), queryRunner.getMetadata())),
                new IterativeOptimizer(
                        new RuleStatsRecorder(),
                        queryRunner.getStatsCalculator(),
                        queryRunner.getCostCalculator(),
                        ImmutableSet.of(new RemoveRedundantIdentityProjections())));

        assertPlan(sql, OPTIMIZED, pattern, optimizers);
    }

    protected void assertPlanWithSession(@Language("SQL") String sql, Session session, boolean forceSingleNode, PlanMatchPattern pattern)
    {
        queryRunner.inTransaction(session, transactionSession -> {
            Plan actualPlan = queryRunner.createPlan(transactionSession, sql, OPTIMIZED_AND_VALIDATED, forceSingleNode, WarningCollector.NOOP);
            PlanAssert.assertPlan(transactionSession, queryRunner.getMetadata(), queryRunner.getStatsCalculator(), actualPlan, pattern);
            return null;
        });
    }

    protected void assertPlanWithSession(@Language("SQL") String sql, Session session, boolean forceSingleNode, PlanMatchPattern pattern, Consumer<Plan> planValidator)
    {
        queryRunner.inTransaction(session, transactionSession -> {
            Plan actualPlan = queryRunner.createPlan(transactionSession, sql, OPTIMIZED_AND_VALIDATED, forceSingleNode, WarningCollector.NOOP);
            PlanAssert.assertPlan(transactionSession, queryRunner.getMetadata(), queryRunner.getStatsCalculator(), actualPlan, pattern);
            planValidator.accept(actualPlan);
            return null;
        });
    }

    protected Plan plan(String sql)
    {
        return plan(sql, OPTIMIZED_AND_VALIDATED);
    }

    protected Plan plan(String sql, LogicalPlanner.Stage stage)
    {
        return plan(sql, stage, true);
    }

    protected Plan plan(String sql, LogicalPlanner.Stage stage, boolean forceSingleNode)
    {
                        .add(new RemoveRedundantIdentityProjections())
                        .add(new PushRemoteExchangeThroughAssignUniqueId())
                        .add(new InlineProjections())
                        .build()));

        // Optimizers above this don't understand local exchanges, so be careful moving this.
        builder.add(new AddLocalExchanges(metadata, typeAnalyzer));

        // Optimizers above this do not need to care about aggregations with the type other than SINGLE
        // This optimizer must be run after all exchange-related optimizers
        builder.add(new IterativeOptimizer(
                ruleStats,
                statsCalculator,
                costCalculator,
                ImmutableSet.of(
                        new PushPartialAggregationThroughJoin(),
                        new PushPartialAggregationThroughExchange(metadata),
                        new PruneJoinColumns(),
                        new PruneJoinChildrenColumns())));
        builder.add(new IterativeOptimizer(
                ruleStats,
                statsCalculator,
                costCalculator,
                new AddExchangesBelowPartialAggregationOverGroupIdRuleSet(metadata, typeAnalyzer, taskCountEstimator, taskManagerConfig).rules()));
        builder.add(new IterativeOptimizer(
                ruleStats,
                statsCalculator,
                costCalculator,
                ImmutableSet.of(
                        new AddIntermediateAggregations(),
                        new RemoveRedundantIdentityProjections())));
        // DO NOT add optimizers that change the plan shape (computations) after this point

        // Remove any remaining sugar
        builder.add(new IterativeOptimizer(
                ruleStats,
                statsCalculator,
                costCalculator,
                ImmutableSet.<Rule<?>>builder()
                        .addAll(new DesugarLike(metadata, typeAnalyzer).rules())
                        .addAll(new DesugarArrayConstructor(metadata, typeAnalyzer).rules())
                        .build()));

        // Precomputed hashes - this assumes that partitioning will not change
        builder.add(new HashGenerationOptimizer(metadata));

        builder.add(new TableDeleteOptimizer(metadata));
        builder.add(new BeginTableWrite(metadata)); // HACK! see comments in BeginTableWrite

        // TODO: consider adding a formal final plan sanitization optimizer that prepares the plan for transmission/execution/logging
        // TODO: figure out how to improve the set flattening optimizer so that it can run at any point

        this.optimizers = builder.build();
    }

    public List<PlanOptimizer> get()
    {
        return optimizers;
    }
}
presto-main/src/main/java/io/prestosql/sql/planner/DesugarTryExpressionRewriter.java:41:        if (expression instanceof SymbolReference) {
presto-main/src/main/java/io/prestosql/sql/planner/EqualityInference.java:325:        if (expression instanceof SymbolReference) {
presto-main/src/main/java/io/prestosql/sql/planner/EqualityInference.java:327:                    .filter(SymbolReference.class::isInstance)
presto-main/src/main/java/io/prestosql/sql/planner/QueryPlanner.java:397:            if (expression instanceof SymbolReference) {
presto-main/src/main/java/io/prestosql/sql/planner/QueryPlanner.java:446:            if (expression instanceof SymbolReference) {
presto-main/src/main/java/io/prestosql/sql/planner/QueryPlanner.java:856:            if (rewritten instanceof SymbolReference) {
presto-main/src/main/java/io/prestosql/sql/planner/optimizations/PropertyDerivations.java:641:                if (value instanceof SymbolReference) {
presto-main/src/main/java/io/prestosql/sql/planner/optimizations/PropertyDerivations.java:797:                if (assignment.getValue() instanceof SymbolReference) {
presto-main/src/main/java/io/prestosql/sql/planner/optimizations/PropertyDerivations.java:866:        if (!arguments.stream().allMatch(SymbolReference.class::isInstance)) {
presto-main/src/main/java/io/prestosql/sql/planner/optimizations/PropertyDerivations.java:876:                if (!candidateArguments.stream().allMatch(SymbolReference.class::isInstance)) {

~~~

**Assistant**

~~~
Now the tests, before touching the source.
~~~

#### 10. edit

~~~
{
 "path": "presto-main/src/test/java/io/prestosql/sql/planner/optimizations/TestAddExchangesPlans.java",
 "old": "    private Session spillEnabledWithJoinDistributionType(",
 "new": "    @Test\n    public void testTrivialProjectionSingleStreamParent()\n    {\n        // example from the issue: single stream source, window requires single stream\n        assertPlan(\n                \"SELECT name, row_number() OVER (ORDER BY name) FROM (SELECT * FROM nation ORDER BY nationkey LIMIT 5)\",\n                output(\n                        window(\n                                pattern -> pattern\n                                        .specification(ImmutableList.of(), ImmutableList.of(\"name\"), ImmutableMap.of(\"name\", ASC_NULLS_LAST))\n                                        .addFunction(functionCall(\"row_number\", Optional.empty(), ImmutableList.of())),\n                                pruneNationTopN(\"name\"))));\n\n        // row number\n        assertPlan(\n                \"SELECT name, row_number() OVER () FROM (SELECT * FROM nation ORDER BY nationkey LIMIT 5)\",\n                output(\n                        rowNumber(\n                                pattern -> pattern.partitionBy(ImmutableList.of()),\n                                pruneNationTopN(\"name\"))));\n\n        // sort, only local parallelism is preferred below, but single stream is required\n        assertPlan(\n                \"SELECT name FROM (SELECT * FROM nation ORDER BY nationkey LIMIT 5) ORDER BY name\",\n                noDistributedSort(),\n                output(sort(pruneNationTopN(\"name\"))));\n\n        // top N\n        assertPlan(\n                \"SELECT name FROM (SELECT * FROM nation ORDER BY nationkey LIMIT 5) ORDER BY name LIMIT 2\",\n                output(\n                        topN(2, ImmutableList.of(sort(\"name\", ASCENDING, LAST)), FINAL,\n                                topN(2, ImmutableList.of(sort(\"name\", ASCENDING, LAST)), PARTIAL,\n                                        anyTree(tableScan(\"nation\", ImmutableMap.of(\"name\", \"name\")))))),\n                false);\n    }\n\n    @Test\n    public void testTrivialProjectionDistributedSource()\n    {\n        // gathering exchange is added above projection only\n        assertPlan(\n                \"SELECT b, row_number() OVER () FROM (VALUES (1, 2)) t(a, b) WHERE a < 10\",\n                output(\n                        rowNumber(\n                                pattern -> pattern.partitionBy(ImmutableList.of()),\n                                exchange(LOCAL, GATHER,\n                                        project(\n                                                ImmutableMap.of(\"b\", expression(\"b\")),\n                                                filter(\"a < 10\",\n                                                        exchange(LOCAL, REPARTITION, values(\"a\", \"b\"))))))));\n    }\n\n    @Test\n    public void testTrivialProjectionOverUnion()\n    {\n        // union gathers its sources directly\n        assertPlan(\n                \"SELECT b, row_number() OVER () FROM (SELECT * FROM (SELECT nationkey a, name b FROM nation UNION ALL SELECT regionkey a, name b FROM region) ORDER BY a LIMIT 5)\",\n                output(\n                        rowNumber(\n                                pattern -> pattern.partitionBy(ImmutableList.of()),\n                                project(node(TopNNode.class, anyTree(tableScan(\"nation\"), tableScan(\"region\")))))));\n    }\n\n    @Test\n    public void testTrivialProjectionPartitionedParent()\n    {\n        // single stream source: only the partitioning exchange above projection\n        assertPlan(\n                \"SELECT row_number() OVER (PARTITION BY regionkey) FROM (SELECT * FROM nation ORDER BY nationkey LIMIT 5)\",\n                anyTree(\n                        rowNumber(\n                                pattern -> pattern.partitionBy(ImmutableList.of(\"regionkey\")),\n                                exchange(LOCAL, REPARTITION, ImmutableList.of(), ImmutableSet.of(\"regionkey\"),\n                                        pruneNationTopN(\"regionkey\")))));\n\n        // distributed source\n        assertPlan(\n                \"SELECT row_number() OVER (PARTITION BY b) FROM (VALUES (1, 2)) t(a, b) WHERE a < 10\",\n                anyTree(\n                        rowNumber(\n                                pattern -> pattern.partitionBy(ImmutableList.of(\"b\")),\n                                exchange(LOCAL, REPARTITION, ImmutableList.of(), ImmutableSet.of(\"b\"),\n                                        project(\n                                                ImmutableMap.of(\"b\", expression(\"b\")),\n                                                filter(\"a < 10\",\n                                                        exchange(LOCAL, REPARTITION, values(\"a\", \"b\"))))))));\n    }\n\n    @Test\n    public void testTrivialProjectionParallelParent()\n    {\n        // partial aggregation runs in parallel, so a single round robin exchange stays, below projection\n        assertPlan(\n                \"SELECT count(name) FROM (SELECT * FROM nation ORDER BY nationkey LIMIT 5)\",\n                anyTree(\n                        node(AggregationNode.class,\n                                project(\n                                        ImmutableMap.of(\"name\", expression(\"name\")),\n                                        exchange(LOCAL, REPARTITION,\n                                                nationTopN(\"name\"))))));\n    }\n\n    @Test\n    public void testNonTrivialProjectionIsParallelized()\n    {\n        assertPlan(\n                \"SELECT name, row_number() OVER () FROM (SELECT upper(name) name FROM (SELECT * FROM nation ORDER BY nationkey LIMIT 5))\",\n                output(\n                        rowNumber(\n                                pattern -> pattern.partitionBy(ImmutableList.of()),\n                                exchange(LOCAL, GATHER,\n                                        project(\n                                                ImmutableMap.of(\"upper\", expression(\"upper(name)\")),\n                                                exchange(LOCAL, REPARTITION,\n                                                        nationTopN(\"name\")))))));\n    }\n\n    private static PlanMatchPattern pruneNationTopN(String column)\n    {\n        return project(ImmutableMap.of(column, expression(column)), nationTopN(column));\n    }\n\n    private static PlanMatchPattern nationTopN(String column)\n    {\n        return topN(5, ImmutableList.of(sort(\"nationkey\", ASCENDING, LAST)), FINAL,\n                anyTree(tableScan(\"nation\", ImmutableMap.of(column, column, \"nationkey\", \"nationkey\"))));\n    }\n\n    private Session noDistributedSort()\n    {\n        return Session.builder(getQueryRunner().getDefaultSession())\n                .setSystemProperty(DISTRIBUTED_SORT, \"false\")\n                .build();\n    }\n\n    private Session spillEnabledWithJoinDistributionType("
}
~~~

**Result 10**

~~~
Edited presto-main/src/test/java/io/prestosql/sql/planner/optimizations/TestAddExchangesPlans.java (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 11. bash

~~~
cd /testbed; grep -n "ASC_NULLS_LAST" -r presto-main/src/test/java/io/prestosql/sql/planner/optimizations | head -4; grep -n "functionCall(\|window(" -A6 presto-main/src/test/java/io/prestosql/sql/planner/assertions/PlanMatchPattern.java | head -40; grep -n "public Builder" -A3 presto-main/src/test/java/io/prestosql/sql/planner/assertions/WindowMatcher.java; grep -n "specification(" -A8 presto-main/src/test/java/io/prestosql/sql/planner/assertions/PlanMatchPattern.java; ls */target -d | head -80 | tr '\n' ' '; ls ~/.m2/repository/io/prestosql 2>/dev/null
~~~

**Result 11**

~~~
exit code 0, 0.2s
presto-main/src/test/java/io/prestosql/sql/planner/optimizations/TestLocalProperties.java:691:                        .sorted("a", SortOrder.ASC_NULLS_LAST)
presto-main/src/test/java/io/prestosql/sql/planner/optimizations/TestLocalProperties.java:693:                Optional.of(sorted("a", SortOrder.ASC_NULLS_LAST)));
presto-main/src/test/java/io/prestosql/sql/planner/optimizations/TestReorderWindows.java:96:                ImmutableMap.of(ORDERKEY_ALIAS, SortOrder.ASC_NULLS_LAST));
presto-main/src/test/java/io/prestosql/sql/planner/optimizations/TestReorderWindows.java:101:                ImmutableMap.of(SHIPDATE_ALIAS, SortOrder.ASC_NULLS_LAST));
318:    public static PlanMatchPattern window(Consumer<WindowMatcher.Builder> handler, PlanMatchPattern source)
319-    {
320-        WindowMatcher.Builder builder = new WindowMatcher.Builder(source);
321-        handler.accept(builder);
322-        return builder.build();
323-    }
324-
--
840:    public static ExpectedValueProvider<FunctionCall> functionCall(String name, List<String> args)
841-    {
842-        return new FunctionCallProvider(QualifiedName.of(name), toSymbolAliases(args));
843-    }
844-
845:    public static ExpectedValueProvider<FunctionCall> functionCall(String name, List<String> args, List<Ordering> orderBy)
846-    {
847-        return new FunctionCallProvider(QualifiedName.of(name), toSymbolAliases(args), orderBy);
848-    }
849-
850:    public static ExpectedValueProvider<FunctionCall> functionCall(
851-            String name,
852-            Optional<WindowFrame> frame,
853-            List<String> args)
854-    {
855-        return new FunctionCallProvider(QualifiedName.of(name), frame, false, toSymbolAliases(args));
856-    }
--
858:    public static ExpectedValueProvider<FunctionCall> functionCall(
859-            String name,
860-            boolean distinct,
861-            List<PlanTestSymbol> args)
862-    {
863-        return new FunctionCallProvider(QualifiedName.of(name), distinct, args);
864-    }
146:        public Builder prePartitionedInputs(Set<String> prePartitionedInputs)
147-        {
148-            requireNonNull(prePartitionedInputs, "prePartitionedInputs is null");
149-            this.prePartitionedInputs = Optional.of(
--
156:        public Builder specification(
157-                List<String> partitionBy,
158-                List<String> orderBy,
159-                Map<String, SortOrder> orderings)
--
164:        public Builder specification(ExpectedValueProvider<WindowNode.Specification> specification)
165-        {
166-            requireNonNull(specification, "specification is null");
167-            this.specification = Optional.of(specification);
--
171:        public Builder preSortedOrderPrefix(int preSortedOrderPrefix)
172-        {
173-            this.preSortedOrderPrefix = Optional.of(preSortedOrderPrefix);
174-            return this;
--
177:        public Builder addFunction(String outputAlias, ExpectedValueProvider<FunctionCall> functionCall)
178-        {
179-            return addFunction(Optional.of(outputAlias), functionCall);
180-        }
--
182:        public Builder addFunction(ExpectedValueProvider<FunctionCall> functionCall)
183-        {
184-            return addFunction(Optional.empty(), functionCall);
185-        }
--
193:        public Builder addFunction(
194-                String outputAlias,
195-                ExpectedValueProvider<FunctionCall> functionCall,
196-                ResolvedFunction resolvedFunction,
--
209:        public Builder hashSymbol()
210-        {
211-            this.hashSymbol = Optional.of(Optional.empty());
212-            return this;
--
218:        public Builder hashSymbol(String hashSymbol)
219-        {
220-            requireNonNull(hashSymbol, "hashSymbol is null");
221-            this.hashSymbol = Optional.of(Optional.of(new SymbolAlias(hashSymbol)));
882:    public static ExpectedValueProvider<WindowNode.Specification> specification(
883-            List<String> partitionBy,
884-            List<String> orderBy,
885-            Map<String, SortOrder> orderings)
886-    {
887-        return new SpecificationProvider(
888-                partitionBy
889-                        .stream()
890-                        .map(SymbolAlias::new)
presto-array/target presto-client/target presto-geospatial-toolkit/target presto-main/target presto-matching/target presto-memory-context/target presto-parser/target presto-plugin-toolkit/target presto-product-tests-launcher/target presto-spi/target presto-tpch/target presto-maven-plugin
tpch

~~~

#### 12. bash

~~~
cd /testbed; grep -n "testTrivialProjectionOverUnion" -B2 -A11 presto-main/src/test/java/io/prestosql/sql/planner/optimizations/TestAddExchangesPlans.java; grep -n "PlanMatchPattern semiJoin" -A3 presto-main/src/test/java/io/prestosql/sql/planner/assertions/PlanMatchPattern.java
~~~

**Result 12**

~~~
exit code 0, 0.2s
335-
336-    @Test
337:    public void testTrivialProjectionOverUnion()
338-    {
339-        // union gathers its sources directly
340-        assertPlan(
341-                "SELECT b, row_number() OVER () FROM (SELECT * FROM (SELECT nationkey a, name b FROM nation UNION ALL SELECT regionkey a, name b FROM region) ORDER BY a LIMIT 5)",
342-                output(
343-                        rowNumber(
344-                                pattern -> pattern.partitionBy(ImmutableList.of()),
345-                                project(node(TopNNode.class, anyTree(tableScan("nation"), tableScan("region")))))));
346-    }
347-
348-    @Test
406:    public static PlanMatchPattern semiJoin(String sourceSymbolAlias, String filteringSymbolAlias, String outputAlias, PlanMatchPattern source, PlanMatchPattern filtering)
407-    {
408-        return semiJoin(sourceSymbolAlias, filteringSymbolAlias, outputAlias, Optional.empty(), source, filtering);
409-    }
--
411:    public static PlanMatchPattern semiJoin(String sourceSymbolAlias, String filteringSymbolAlias, String outputAlias, Optional<SemiJoinNode.DistributionType> distributionType, PlanMatchPattern source, PlanMatchPattern filtering)
412-    {
413-        return node(SemiJoinNode.class, source, filtering).with(new SemiJoinMatcher(sourceSymbolAlias, filteringSymbolAlias, outputAlias, distributionType));
414-    }

~~~

#### 13. edit

~~~
{
 "path": "presto-main/src/test/java/io/prestosql/sql/planner/optimizations/TestAddExchangesPlans.java",
 "old": "    @Test\n    public void testTrivialProjectionOverUnion()\n    {\n        // union gathers its sources directly\n        assertPlan(\n                \"SELECT b, row_number() OVER () FROM (SELECT * FROM (SELECT nationkey a, name b FROM nation UNION ALL SELECT regionkey a, name b FROM region) ORDER BY a LIMIT 5)\",\n                output(\n                        rowNumber(\n                                pattern -> pattern.partitionBy(ImmutableList.of()),\n                                project(node(TopNNode.class, anyTree(tableScan(\"nation\"), tableScan(\"region\")))))));\n    }\n\n",
 "new": ""
}
~~~

**Result 13**

~~~
Edited presto-main/src/test/java/io/prestosql/sql/planner/optimizations/TestAddExchangesPlans.java (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 14. edit

~~~
{
 "path": "presto-main/src/test/java/io/prestosql/sql/planner/optimizations/TestAddExchangesPlans.java",
 "old": "        // top N\n        assertPlan(\n                \"SELECT name FROM (SELECT * FROM nation ORDER BY nationkey LIMIT 5) ORDER BY name LIMIT 2\",\n                output(\n                        topN(2, ImmutableList.of(sort(\"name\", ASCENDING, LAST)), FINAL,\n                                topN(2, ImmutableList.of(sort(\"name\", ASCENDING, LAST)), PARTIAL,\n                                        anyTree(tableScan(\"nation\", ImmutableMap.of(\"name\", \"name\")))))),\n                false);\n    }",
 "new": "        // filtering source of semi join\n        assertPlan(\n                \"SELECT name IN (SELECT name FROM (SELECT * FROM nation ORDER BY nationkey LIMIT 5)) FROM region\",\n                anyTree(\n                        node(SemiJoinNode.class,\n                                anyTree(tableScan(\"region\")),\n                                pruneNationTopN(\"name\"))));\n\n        // no preference\n        assertPlan(\n                \"SELECT name FROM (SELECT * FROM nation ORDER BY nationkey LIMIT 5)\",\n                output(pruneNationTopN(\"name\")));\n    }"
}
~~~

**Result 14**

~~~
Edited presto-main/src/test/java/io/prestosql/sql/planner/optimizations/TestAddExchangesPlans.java (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 15. edit

~~~
{
 "path": "presto-main/src/test/java/io/prestosql/sql/planner/optimizations/TestAddExchangesPlans.java",
 "old": "import static io.prestosql.SystemSessionProperties.IGNORE_DOWNSTREAM_PREFERENCES;",
 "new": "import static io.prestosql.SystemSessionProperties.DISTRIBUTED_SORT;\nimport static io.prestosql.SystemSessionProperties.IGNORE_DOWNSTREAM_PREFERENCES;"
}
~~~

**Result 15**

~~~
Edited presto-main/src/test/java/io/prestosql/sql/planner/optimizations/TestAddExchangesPlans.java (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 16. edit

~~~
{
 "path": "presto-main/src/test/java/io/prestosql/sql/planner/optimizations/TestAddExchangesPlans.java",
 "old": "import static io.prestosql.SystemSessionProperties.TASK_CONCURRENCY;\n",
 "new": "import static io.prestosql.SystemSessionProperties.TASK_CONCURRENCY;\nimport static io.prestosql.spi.block.SortOrder.ASC_NULLS_LAST;\n"
}
~~~

**Result 16**

~~~
Edited presto-main/src/test/java/io/prestosql/sql/planner/optimizations/TestAddExchangesPlans.java (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 17. edit

~~~
{
 "path": "presto-main/src/test/java/io/prestosql/sql/planner/optimizations/TestAddExchangesPlans.java",
 "old": "import static io.prestosql.sql.planner.assertions.PlanMatchPattern.values;\nimport static io.prestosql.sql.planner.plan.ExchangeNode.Scope.LOCAL;\nimport static io.prestosql.sql.planner.plan.ExchangeNode.Scope.REMOTE;\n",
 "new": "import static io.prestosql.sql.planner.assertions.PlanMatchPattern.values;\nimport static io.prestosql.sql.planner.assertions.PlanMatchPattern.window;\nimport static io.prestosql.sql.planner.plan.ExchangeNode.Scope.LOCAL;\nimport static io.prestosql.sql.planner.plan.ExchangeNode.Scope.REMOTE;\nimport static io.prestosql.sql.planner.plan.ExchangeNode.Type.GATHER;\n"
}
~~~

**Result 17**

~~~
Edited presto-main/src/test/java/io/prestosql/sql/planner/optimizations/TestAddExchangesPlans.java (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 18. edit

~~~
{
 "path": "presto-main/src/test/java/io/prestosql/sql/planner/optimizations/TestAddExchangesPlans.java",
 "old": "import io.prestosql.sql.planner.plan.ExchangeNode;\n",
 "new": "import io.prestosql.sql.planner.plan.AggregationNode;\nimport io.prestosql.sql.planner.plan.ExchangeNode;\n"
}
~~~

**Result 18**

~~~
Edited presto-main/src/test/java/io/prestosql/sql/planner/optimizations/TestAddExchangesPlans.java (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 19. edit

~~~
{
 "path": "presto-main/src/test/java/io/prestosql/sql/planner/optimizations/TestAddExchangesPlans.java",
 "old": "import io.prestosql.sql.planner.plan.ValuesNode;\n",
 "new": "import io.prestosql.sql.planner.plan.SemiJoinNode;\nimport io.prestosql.sql.planner.plan.ValuesNode;\n"
}
~~~

**Result 19**

~~~
Edited presto-main/src/test/java/io/prestosql/sql/planner/optimizations/TestAddExchangesPlans.java (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 20. edit

~~~
{
 "path": "presto-main/src/test/java/io/prestosql/sql/planner/optimizations/TestAddExchangesPlans.java",
 "old": "                                        .specification(ImmutableList.of(), ImmutableList.of(\"name\"), ImmutableMap.of(\"name\", ASC_NULLS_LAST))\n                                        .addFunction(functionCall(\"row_number\", Optional.empty(), ImmutableList.of())),",
 "new": "                                        .specification(ImmutableList.of(), ImmutableList.of(\"name\"), ImmutableMap.of(\"name\", ASC_NULLS_LAST)),"
}
~~~

**Result 20**

~~~
Edited presto-main/src/test/java/io/prestosql/sql/planner/optimizations/TestAddExchangesPlans.java (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 21. bash

~~~
{
 "command": "cd /testbed; (mvn -o -q -pl presto-main -am test -DfailIfNoTests=false -Dtest=TestAddExchangesPlans -Dair.check.skip-all=true 2>&1 | grep -v \"^\\s*at \" | cut -c1-220 | tail -150)",
 "timeout_s": 1800
}
~~~

**Result 21**

~~~
exit code 0, 46.7s
                - node(TopNNode)
                    TopNMatcher{count=5, orderBy=[nationkey ASCENDING NULLS LAST], step=FINAL}
                    - anyTree
                        - node(TableScanNode)
                            TableScanMatcher{expectedTableName=nation}
                            bind regionkey -> Column nation:regionkey
                            bind nationkey -> Column nation:nationkey

] but found [

Output[_col0]
?   Layout: [row_number_13:bigint]
?   _col0 := row_number_13
?? Project[]
   ?   Layout: [row_number_13:bigint]
   ?? RowNumber[partition by (regionkey)][$hashvalue]
      ?   Layout: [regionkey:bigint, $hashvalue:bigint, row_number_13:bigint]
      ?   row_number_13 := row_number()
      ?? LocalExchange[HASH][$hashvalue] ("regionkey")
         ?   Layout: [regionkey:bigint, $hashvalue:bigint]
         ?? Project[]
            ?   Layout: [regionkey:bigint, $hashvalue_18:bigint]
            ?? LocalExchange[ROUND_ROBIN] ()
               ?   Layout: [nationkey:bigint, regionkey:bigint, $hashvalue_18:bigint]
               ?? TopN[5 by (nationkey ASC_NULLS_LAST)]
                  ?   Layout: [nationkey:bigint, regionkey:bigint, $hashvalue_19:bigint]
                  ?? LocalExchange[SINGLE] ()
                     ?   Layout: [nationkey:bigint, regionkey:bigint, $hashvalue_19:bigint]
                     ?? Project[]
                        ?   Layout: [nationkey:bigint, regionkey:bigint, $hashvalue_20:bigint]
                        ?   $hashvalue_20 := combine_hash(bigint '0', COALESCE("$operator$hash_code"("regionkey"), 0))
                        ?? TopNPartial[5 by (nationkey ASC_NULLS_LAST)]
                           ?   Layout: [nationkey:bigint, regionkey:bigint]
                           ?? TableScan[tpch:nation:sf0.01]
                                  Layout: [nationkey:bigint, regionkey:bigint]
                                  nationkey := tpch:nationkey
                                  regionkey := tpch:regionkey

] which resolves to [

Output[_col0]
?   Layout: [row_number_13:bigint]
?   _col0 := row_number_13
?? Project[]
   ?   Layout: [row_number_13:bigint]
   ?? RowNumber[partition by (regionkey)][$hashvalue]
      ?   Layout: [regionkey:bigint, $hashvalue:bigint, row_number_13:bigint]
      ?   row_number_13 := row_number()
      ?? LocalExchange[HASH][$hashvalue] ("regionkey")
         ?   Layout: [regionkey:bigint, $hashvalue:bigint]
         ?? Project[]
            ?   Layout: [regionkey:bigint, $hashvalue_18:bigint]
            ?? LocalExchange[ROUND_ROBIN] ()
               ?   Layout: [nationkey:bigint, regionkey:bigint, $hashvalue_18:bigint]
               ?? TopN[5 by (nationkey ASC_NULLS_LAST)]
                  ?   Layout: [nationkey:bigint, regionkey:bigint, $hashvalue_19:bigint]
                  ?? LocalExchange[SINGLE] ()
                     ?   Layout: [nationkey:bigint, regionkey:bigint, $hashvalue_19:bigint]
                     ?? Project[]
                        ?   Layout: [nationkey:bigint, regionkey:bigint, $hashvalue_20:bigint]
                        ?   $hashvalue_20 := combine_hash(bigint '0', COALESCE("$operator$hash_code"("regionkey"), 0))
                        ?? TopNPartial[5 by (nationkey ASC_NULLS_LAST)]
                           ?   Layout: [nationkey:bigint, regionkey:bigint]
                           ?? TableScan[tpch:nation:sf0.01]
                                  Layout: [nationkey:bigint, regionkey:bigint]
                                  nationkey := tpch:nationkey
                                  regionkey := tpch:regionkey

]
[ERROR]   TestAddExchangesPlans.testTrivialProjectionSingleStreamParent:293->BasePlanTest.assertPlan:108->BasePlanTest.assertPlan:120->BasePlanTest.assertPlan:139->BasePlanTest.lambda$assertPlan$2:141 Plan does not match

- node(OutputNode)
    - node(WindowNode)
        WindowMatcher{specification=SpecificationProvider{partitionBy=[], orderBy=[name], orderings={name=ASC_NULLS_LAST}}}
        - node(ProjectNode)
            bind name -> name
            - node(TopNNode)
                TopNMatcher{count=5, orderBy=[nationkey ASCENDING NULLS LAST], step=FINAL}
                - anyTree
                    - node(TableScanNode)
                        TableScanMatcher{expectedTableName=nation}
                        bind name -> Column nation:name
                        bind nationkey -> Column nation:nationkey

] but found [

Output[name, _col1]
?   Layout: [name:varchar(25), row_number_13:bigint]
?   _col1 := row_number_13
?? Window[order by (name ASC_NULLS_LAST)]
   ?   Layout: [name:varchar(25), row_number_13:bigint]
   ?   row_number_13 := row_number() RANGE UNBOUNDED_PRECEDING CURRENT_ROW
   ?? LocalExchange[SINGLE] ()
      ?   Layout: [name:varchar(25)]
      ?? Project[]
         ?   Layout: [name:varchar(25)]
         ?? LocalExchange[ROUND_ROBIN] ()
            ?   Layout: [nationkey:bigint, name:varchar(25)]
            ?? TopN[5 by (nationkey ASC_NULLS_LAST)]
               ?   Layout: [nationkey:bigint, name:varchar(25)]
               ?? LocalExchange[SINGLE] ()
                  ?   Layout: [nationkey:bigint, name:varchar(25)]
                  ?? TopNPartial[5 by (nationkey ASC_NULLS_LAST)]
                     ?   Layout: [nationkey:bigint, name:varchar(25)]
                     ?? TableScan[tpch:nation:sf0.01]
                            Layout: [nationkey:bigint, name:varchar(25)]
                            nationkey := tpch:nationkey
                            name := tpch:name

] which resolves to [

Output[name, _col1]
?   Layout: [name:varchar(25), row_number_13:bigint]
?   _col1 := row_number_13
?? Window[order by (name ASC_NULLS_LAST)]
   ?   Layout: [name:varchar(25), row_number_13:bigint]
   ?   row_number_13 := row_number() RANGE UNBOUNDED_PRECEDING CURRENT_ROW
   ?? LocalExchange[SINGLE] ()
      ?   Layout: [name:varchar(25)]
      ?? Project[]
         ?   Layout: [name:varchar(25)]
         ?? LocalExchange[ROUND_ROBIN] ()
            ?   Layout: [nationkey:bigint, name:varchar(25)]
            ?? TopN[5 by (nationkey ASC_NULLS_LAST)]
               ?   Layout: [nationkey:bigint, name:varchar(25)]
               ?? LocalExchange[SINGLE] ()
                  ?   Layout: [nationkey:bigint, name:varchar(25)]
                  ?? TopNPartial[5 by (nationkey ASC_NULLS_LAST)]
                     ?   Layout: [nationkey:bigint, name:varchar(25)]
                     ?? TableScan[tpch:nation:sf0.01]
                            Layout: [nationkey:bigint, name:varchar(25)]
                            nationkey := tpch:nationkey
                            name := tpch:name

]
[ERROR] Tests run: 11, Failures: 3, Errors: 0, Skipped: 0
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
The failures are the issue's surrounding exchanges. Now the fix.
~~~

#### 22. edit

~~~
{
 "path": "presto-main/src/main/java/io/prestosql/sql/planner/optimizations/AddLocalExchanges.java",
 "old": "        @Override\n        public PlanWithProperties visitOutput(OutputNode node, ",
 "new": "        @Override\n        public PlanWithProperties visitProject(ProjectNode node, StreamPreferredProperties parentPreferences)\n        {\n            boolean roundRobinPreferred = parentPreferences.isParallelPreferred() && !parentPreferences.getPartitioningColumns().isPresent();\n            if (!isTrivialProjection(node) || roundRobinPreferred) {\n                // Parallelize below the projection, so that the projection is computed in parallel.\n                // This also satisfies the parent, so no other exchange is needed on top of a trivial projection.\n                return visitPlan(node, parentPreferences);\n            }\n\n            // A trivial projection does not benefit from parallelism, so execute it with the same distribution as its source.\n            // If the source does not satisfy the parent's requirements, the parent adds a single exchange on top of the projection.\n            return planAndEnforceChildren(\n                    node,\n                    parentPreferences.withoutPreference(),\n                    parentPreferences);\n        }\n\n        @Override\n        public PlanWithProperties visitOutput(OutputNode node, "
}
~~~

**Result 22**

~~~
Edited presto-main/src/main/java/io/prestosql/sql/planner/optimizations/AddLocalExchanges.java (1 replacement(s)).
~~~

#### 23. edit

~~~
{
 "path": "presto-main/src/main/java/io/prestosql/sql/planner/optimizations/AddLocalExchanges.java",
 "old": "            // plan the node using the preferred properties\n",
 "new": "            if (requiredProperties.isSingleStreamPreferred() && isTrivialProjection(node)) {\n                // Parallelizing a trivial projection is not worth gathering its output afterwards\n                preferredProperties = requiredProperties;\n            }\n\n            // plan the node using the preferred properties\n"
}
~~~

**Result 23**

~~~
Edited presto-main/src/main/java/io/prestosql/sql/planner/optimizations/AddLocalExchanges.java (1 replacement(s)).
~~~

#### 24. edit

~~~
{
 "path": "presto-main/src/main/java/io/prestosql/sql/planner/optimizations/AddLocalExchanges.java",
 "old": "        private PlanWithProperties enforce(",
 "new": "        /**\n         * Checks if the node is a projection which only prunes, reorders or renames symbols.\n         */\n        private boolean isTrivialProjection(PlanNode node)\n        {\n            return node instanceof ProjectNode &&\n                    ((ProjectNode) node).getAssignments().getExpressions().stream()\n                            .allMatch(SymbolReference.class::isInstance);\n        }\n\n        private PlanWithProperties enforce("
}
~~~

**Result 24**

~~~
Edited presto-main/src/main/java/io/prestosql/sql/planner/optimizations/AddLocalExchanges.java (1 replacement(s)).
~~~

#### 25. edit

~~~
{
 "path": "presto-main/src/main/java/io/prestosql/sql/planner/optimizations/AddLocalExchanges.java",
 "old": "import io.prestosql.sql.planner.plan.RowNumberNode;\n",
 "new": "import io.prestosql.sql.planner.plan.ProjectNode;\nimport io.prestosql.sql.planner.plan.RowNumberNode;\n"
}
~~~

**Result 25**

~~~
Edited presto-main/src/main/java/io/prestosql/sql/planner/optimizations/AddLocalExchanges.java (1 replacement(s)).
~~~

#### 26. edit

~~~
{
 "path": "presto-main/src/main/java/io/prestosql/sql/planner/optimizations/AddLocalExchanges.java",
 "old": "import io.prestosql.sql.planner.plan.WindowNode;\n",
 "new": "import io.prestosql.sql.planner.plan.WindowNode;\nimport io.prestosql.sql.tree.SymbolReference;\n"
}
~~~

**Result 26**

~~~
Edited presto-main/src/main/java/io/prestosql/sql/planner/optimizations/AddLocalExchanges.java (1 replacement(s)).
~~~

#### 27. bash

~~~
{
 "command": "cd /testbed; grep -n \"getExpressions\" presto-main/src/main/java/io/prestosql/sql/planner/plan/Assignments.java; (mvn -o -q -pl presto-main -am test -DfailIfNoTests=false -Dtest='io.prestosql.sql.planner.**.*Test*,io.prestosql.sql.planner.Test*,io.prestosql.cost.Test*,io.prestosql.sql.query.Test*' -Dair.check.skip-all=true > /tmp/out.txt 2>&1); grep -n \"Tests run\\|FAIL\\|COMPILATION\\|ERROR.*java\" /tmp/out.txt | cut -c1-250| tail -40; grep \"ERROR\\] *Test\" -A45 /tmp/out.txt | cut -c1-200 | tail -170",
 "timeout_s": 3000
}
~~~

**Result 27**

~~~
exit code 0, 183.3s
155:    public Collection<Expression> getExpressions()
1:[ERROR] Tests run: 1064, Failures: 3, Errors: 0, Skipped: 0, Time elapsed: 138.978 s <<< FAILURE! - in TestSuite
2:[ERROR] testNonTrivialProjectionIsParallelized(io.prestosql.sql.planner.optimizations.TestAddExchangesPlans)  Time elapsed: 0.125 s  <<< FAILURE!
107:[ERROR] testTrivialProjectionParallelParent(io.prestosql.sql.planner.optimizations.TestAddExchangesPlans)  Time elapsed: 0.04 s  <<< FAILURE!
193:[ERROR] testTrivialProjectionPartitionedParent(io.prestosql.sql.planner.optimizations.TestAddExchangesPlans)  Time elapsed: 0.043 s  <<< FAILURE!
484:[ERROR] Tests run: 1064, Failures: 3, Errors: 0, Skipped: 0
      ?? Project[]
         ?   Layout: [upper:varchar(25)]
         ?   upper := upper("name")
         ?? Project[]
            ?   Layout: [name:varchar(25)]
            ?? LocalExchange[ROUND_ROBIN] ()
               ?   Layout: [nationkey:bigint, name:varchar(25)]
               ?? TopN[5 by (nationkey ASC_NULLS_LAST)]
                  ?   Layout: [nationkey:bigint, name:varchar(25)]
                  ?? LocalExchange[SINGLE] ()
                     ?   Layout: [nationkey:bigint, name:varchar(25)]
                     ?? TopNPartial[5 by (nationkey ASC_NULLS_LAST)]
                        ?   Layout: [nationkey:bigint, name:varchar(25)]
--
[ERROR]   TestAddExchangesPlans.testNonTrivialProjectionIsParallelized:387->BasePlanTest.assertPlan:108->BasePlanTest.assertPlan:120->BasePlanTest.assertPlan:139->BasePlanTest.lambda$assertPlan$2:141

- node(OutputNode)
    - node(RowNumberNode)
        RowNumberMatcher{partitionBy=Optional[[]], maxRowCountPerPartition=Optional.empty, rowNumberSymbol=Optional.empty, hashSymbol=Optional.empty}
        - node(ExchangeNode)
            ExchangeMatcher{scope=LOCAL, type=GATHER, orderBy=[], partitionedBy=[]}
            - node(ProjectNode)
                bind upper -> upper(name)
                - node(ExchangeNode)
                    ExchangeMatcher{scope=LOCAL, type=REPARTITION, orderBy=[], partitionedBy=[]}
                    - node(TopNNode)
                        TopNMatcher{count=5, orderBy=[nationkey ASCENDING NULLS LAST], step=FINAL}
                        - anyTree
                            - node(TableScanNode)
                                TableScanMatcher{expectedTableName=nation}
                                bind name -> Column nation:name
                                bind nationkey -> Column nation:nationkey

] but found [

Output[name, _col1]
?   Layout: [upper:varchar(25), row_number_15:bigint]
?   name := upper
?   _col1 := row_number_15
?? RowNumber[]
   ?   Layout: [upper:varchar(25), row_number_15:bigint]
   ?   row_number_15 := row_number()
   ?? LocalExchange[SINGLE] ()
      ?   Layout: [upper:varchar(25)]
      ?? Project[]
         ?   Layout: [upper:varchar(25)]
         ?   upper := upper("name")
         ?? Project[]
            ?   Layout: [name:varchar(25)]
            ?? LocalExchange[ROUND_ROBIN] ()
               ?   Layout: [nationkey:bigint, name:varchar(25)]
               ?? TopN[5 by (nationkey ASC_NULLS_LAST)]
                  ?   Layout: [nationkey:bigint, name:varchar(25)]
                  ?? LocalExchange[SINGLE] ()
                     ?   Layout: [nationkey:bigint, name:varchar(25)]
                     ?? TopNPartial[5 by (nationkey ASC_NULLS_LAST)]
                        ?   Layout: [nationkey:bigint, name:varchar(25)]
                        ?? TableScan[tpch:nation:sf0.01]
                               Layout: [nationkey:bigint, name:varchar(25)]
                               nationkey := tpch:nationkey
--
[ERROR]   TestAddExchangesPlans.testTrivialProjectionParallelParent:374->BasePlanTest.assertPlan:108->BasePlanTest.assertPlan:120->BasePlanTest.assertPlan:139->BasePlanTest.lambda$assertPlan$2:141 Pla

- anyTree
    - node(AggregationNode)
        - node(ProjectNode)
            bind name -> name
            - node(ExchangeNode)
                ExchangeMatcher{scope=LOCAL, type=REPARTITION, orderBy=[], partitionedBy=[]}
                - node(TopNNode)
                    TopNMatcher{count=5, orderBy=[nationkey ASCENDING NULLS LAST], step=FINAL}
                    - anyTree
                        - node(TableScanNode)
                            TableScanMatcher{expectedTableName=nation}
                            bind name -> Column nation:name
                            bind nationkey -> Column nation:nationkey

] but found [

Output[_col0]
?   Layout: [count:bigint]
?   _col0 := count
?? Aggregate
   ?   Layout: [count:bigint]
   ?   count := count("name")
   ?? Project[]
      ?   Layout: [name:varchar(25)]
      ?? TopN[5 by (nationkey ASC_NULLS_LAST)]
         ?   Layout: [nationkey:bigint, name:varchar(25)]
         ?? LocalExchange[SINGLE] ()
            ?   Layout: [nationkey:bigint, name:varchar(25)]
            ?? TopNPartial[5 by (nationkey ASC_NULLS_LAST)]
               ?   Layout: [nationkey:bigint, name:varchar(25)]
               ?? TableScan[tpch:nation:sf0.01]
                      Layout: [nationkey:bigint, name:varchar(25)]
                      nationkey := tpch:nationkey
                      name := tpch:name

] which resolves to [

Output[_col0]
?   Layout: [count:bigint]
?   _col0 := count
?? Aggregate
   ?   Layout: [count:bigint]
   ?   count := count("name")
   ?? Project[]
--
[ERROR]   TestAddExchangesPlans.testTrivialProjectionPartitionedParent:358->BasePlanTest.assertPlan:108->BasePlanTest.assertPlan:120->BasePlanTest.assertPlan:139->BasePlanTest.lambda$assertPlan$2:141

- anyTree
    - node(RowNumberNode)
        RowNumberMatcher{partitionBy=Optional[[b]], maxRowCountPerPartition=Optional.empty, rowNumberSymbol=Optional.empty, hashSymbol=Optional.empty}
        - node(ExchangeNode)
            ExchangeMatcher{scope=LOCAL, type=REPARTITION, orderBy=[], partitionedBy=[b]}
            - node(ProjectNode)
                bind b -> b
                - node(FilterNode)
                    FilterMatcher{predicate=("a" < 10)}
                    - node(ExchangeNode)
                        ExchangeMatcher{scope=LOCAL, type=REPARTITION, orderBy=[], partitionedBy=[]}
                        - node(ValuesNode)
                            ValuesMatcher{outputSymbolAliases={a=0, b=1}, expectedOutputSymbolCount=Optional[2], expectedRows=Optional.empty}

] but found [

Output[_col0]
?   Layout: [row_number:bigint]
?   _col0 := row_number
?? Project[]
   ?   Layout: [row_number:bigint]
   ?? RowNumber[partition by (field_0)][$hashvalue]
      ?   Layout: [field_0:integer, $hashvalue:bigint, row_number:bigint]
      ?   row_number := row_number()
      ?? LocalExchange[HASH][$hashvalue] ("field_0")
         ?   Layout: [field_0:integer, $hashvalue:bigint]
         ?? FilterProject[filterPredicate = ("field" < 10)]
            ?   Layout: [field_0:integer, $hashvalue_10:bigint]
            ?? LocalExchange[ROUND_ROBIN] ()
               ?   Layout: [field:integer, field_0:integer, $hashvalue_10:bigint]
               ?? Project[]
                  ?   Layout: [field:integer, field_0:integer, $hashvalue_11:bigint]
                  ?   $hashvalue_11 := combine_hash(bigint '0', COALESCE("$operator$hash_code"("field_0"), 0))
                  ?? Values
                         Layout: [field:integer, field_0:integer]
                         (1, 2)

] which resolves to [

Output[_col0]
?   Layout: [row_number:bigint]
?   _col0 := row_number
?? Project[]
   ?   Layout: [row_number:bigint]
--
[ERROR] Tests run: 1064, Failures: 3, Errors: 0, Skipped: 0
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

**Solver note**

~~~
Two of the three planner test failures were mistakes in my own tests, but the third is a real regression: global aggregation's exchanges are needed for parallel partial aggregation. I'll restrict the override to nodes that only need their input gathered.


~~~

#### 28. edit

~~~
{
 "path": "presto-main/src/main/java/io/prestosql/sql/planner/optimizations/AddLocalExchanges.java",
 "old": "            if (requiredProperties.isSingleStreamPreferred() && isTrivialProjection(node)) {\n                // Parallelizing a trivial projection is not worth gathering its output afterwards\n                preferredProperties = requiredProperties;\n            }\n\n",
 "new": ""
}
~~~

**Result 28**

~~~
Edited presto-main/src/main/java/io/prestosql/sql/planner/optimizations/AddLocalExchanges.java (1 replacement(s)).
~~~

#### 29. edit

~~~
{
 "path": "presto-main/src/main/java/io/prestosql/sql/planner/optimizations/AddLocalExchanges.java",
 "old": "        private PlanWithProperties planAndEnforceChildren(",
 "new": "        /**\n         * Plans a node which requires all of its input in a single stream.\n         * The source is parallelized if possible, unless it is a trivial projection, which is not worth the additional exchanges.\n         */\n        private PlanWithProperties planAndEnforceSingleStreamSource(PlanNode node)\n        {\n            return planAndEnforceChildren(node, singleStream(), singleStreamSourcePreference(node));\n        }\n\n        private StreamPreferredProperties singleStreamSourcePreference(PlanNode node)\n        {\n            if (isTrivialProjection(getOnlyElement(node.getSources()))) {\n                return singleStream();\n            }\n            return defaultParallelism(session);\n        }\n\n        private PlanWithProperties planAndEnforceChildren("
}
~~~

**Result 29**

~~~
Edited presto-main/src/main/java/io/prestosql/sql/planner/optimizations/AddLocalExchanges.java (1 replacement(s)).
~~~

#### 30. bash

~~~
cd /testbed; grep -n "singleStream()" -B4 -A3 presto-main/src/main/java/io/prestosql/sql/planner/optimizations/AddLocalExchanges.java | sed -n 1,200p; grep -rn "getOnlyElement;" presto-main/src/main/java/io/prestosql/sql/planner | head -3
~~~

**Result 30**

~~~
exit code 0, 0.2s
183-            // Although explain analyze discards all output, we want to maintain the behavior
184-            // of a normal output node, so declare the node to be order sensitive
185-            return planAndEnforceChildren(
186-                    node,
187:                    singleStream().withOrderSensitivity(),
188:                    singleStream().withOrderSensitivity());
189-        }
190-
191-        //
--
211-                return sortPlan;
212-            }
213-            // sort requires that all data be in one stream
214-            // this node changes the input organization completely, so we do not pass through parent preferences
215:            return planAndEnforceChildren(node, singleStream(), defaultParallelism(session));
216-        }
217-
218-        @Override
219-        public PlanWithProperties visitStatisticsWriterNode(StatisticsWriterNode node, StreamPreferredProperties context)
220-        {
221-            // analyze finish requires that all data be in one stream
222-            // this node changes the input organization completely, so we do not pass through parent preferences
223:            return planAndEnforceChildren(node, singleStream(), defaultParallelism(session));
224-        }
225-
226-        @Override
227-        public PlanWithProperties visitTableFinish(TableFinishNode node, StreamPreferredProperties parentPreferences)
228-        {
229-            // table commit requires that all data be in one stream
230-            // this node changes the input organization completely, so we do not pass through parent preferences
231:            return planAndEnforceChildren(node, singleStream(), defaultParallelism(session));
232-        }
233-
234-        @Override
--
244-            // final topN requires that all data be in one stream
245-            // also, a final changes the input organization completely, so we do not pass through parent preferences
246-            return planAndEnforceChildren(
247-                    node,
248:                    singleStream(),
249-                    defaultParallelism(session));
250-        }
251-
--
266-            // final limit requires that all data be in one stream
267-            // also, a final changes the input organization completely, so we do not pass through parent preferences
268-            return planAndEnforceChildren(
269-                    node,
270:                    singleStream(),
271-                    defaultParallelism(session));
272-        }
273-
--
282-                preferredProperties = parentPreferences.withDefaultParallelism(session);
283-            }
284-            else {
285-                // a final changes the input organization completely, so we do not pass through parent preferences
286:                requiredProperties = singleStream();
287-                preferredProperties = defaultParallelism(session);
288-            }
289-
--
292-
293-        @Override
294-        public PlanWithProperties visitEnforceSingleRow(EnforceSingleRowNode node, StreamPreferredProperties parentPreferences)
295-        {
296:            return planAndEnforceChildren(node, singleStream(), defaultParallelism(session));
297-        }
298-
299-        //
--
305-        {
306-            checkState(node.getStep() == AggregationNode.Step.SINGLE, "step of aggregation is expected to be SINGLE, but it is %s", node.getStep());
307-
308-            if (node.hasSingleNodeExecutionPreference(metadata)) {
309:                return planAndEnforceChildren(node, singleStream(), defaultParallelism(session));
310-            }
311-
312-            List<Symbol> groupingKeys = node.getGroupingKeys();
--
480-            StreamPreferredProperties requiredProperties;
481-            if (node.isOrderSensitive()) {
482-                // for an order sensitive RowNumberNode pass the orderSensitive context
483-                verify(node.getPartitionBy().isEmpty(), "unexpected partitioning");
484:                requiredProperties = singleStream().withOrderSensitivity();
485-            }
486-            else {
487-                requiredProperties = parentPreferences.withDefaultParallelism(session).withPartitioning(node.getPartitionBy());
--
525-                    requiredProperties = exactlyPartitionedOn(node.getPartitioningScheme().get().getPartitioning().getColumns());
526-                    preferredProperties = requiredProperties;
527-                }
528-                else {
529:                    requiredProperties = singleStream();
530-                    preferredProperties = defaultParallelism(session);
531-                }
532-            }
533-            else {
534:                requiredProperties = singleStream();
535-                preferredProperties = defaultParallelism(session);
536-            }
537-            return planAndEnforceChildren(node, requiredProperties, preferredProperties);
--
648-            if (getTaskConcurrency(session) > 1) {
649-                buildPreference = exactlyPartitionedOn(buildHashSymbols);
650-            }
651-            else {
652:                buildPreference = singleStream();
653-            }
654-            PlanWithProperties build = planAndEnforce(node.getRight(), buildPreference, buildPreference);
655-
--
664-                    defaultParallelism(session),
665-                    parentPreferences.constrainTo(node.getSource().getOutputSymbols()).withDefaultParallelism(session));
666-
667-            // this filter source consumes the input completely, so we do not pass through parent preferences
668:            PlanWithProperties filteringSource = planAndEnforce(node.getFilteringSource(), singleStream(), singleStream());
669-
670-            return rebaseAndDeriveProperties(node, ImmutableList.of(source, filteringSource));
671-        }
--
678-                    defaultParallelism(session),
679-                    parentPreferences.constrainTo(node.getLeft().getOutputSymbols())
680-                            .withDefaultParallelism(session));
681-
682:            PlanWithProperties build = planAndEnforce(node.getRight(), singleStream(), singleStream());
683-
684-            return rebaseAndDeriveProperties(node, ImmutableList.of(probe, build));
685-        }
--
709-         * The source is parallelized if possible, unless it is a trivial projection, which is not worth the additional exchanges.
710-         */
711-        private PlanWithProperties planAndEnforceSingleStreamSource(PlanNode node)
712-        {
713:            return planAndEnforceChildren(node, singleStream(), singleStreamSourcePreference(node));
714-        }
715-
716-        private StreamPreferredProperties singleStreamSourcePreference(PlanNode node)
717-        {
718-            if (isTrivialProjection(getOnlyElement(node.getSources()))) {
719:                return singleStream();
720-            }
721-            return defaultParallelism(session);
722-        }
presto-main/src/main/java/io/prestosql/sql/planner/SubqueryPlanner.java:59:import static com.google.common.collect.Iterables.getOnlyElement;
presto-main/src/main/java/io/prestosql/sql/planner/StatisticsAggregationPlanner.java:41:import static com.google.common.collect.Iterables.getOnlyElement;
presto-main/src/main/java/io/prestosql/sql/planner/PlanFragmenter.java:67:import static com.google.common.collect.Iterables.getOnlyElement;

~~~

#### 31. edit

~~~
{
 "path": "presto-main/src/main/java/io/prestosql/sql/planner/optimizations/AddLocalExchanges.java",
 "old": "        /**\n         * Plans a node which requires all of its input in a single stream.\n         * The source is parallelized if possible, unless it is a trivial projection, which is not worth the additional exchanges.\n         */\n        private PlanWithProperties planAndEnforceSingleStreamSource(PlanNode node)\n        {\n            return planAndEnforceChildren(node, singleStream(), singleStreamSourcePreference(node));\n        }\n\n        private StreamPreferredProperties singleStreamSourcePreference(PlanNode node)",
 "new": "        /**\n         * Returns the preference for the source of a node which requires all of its input in a single stream.\n         * Parallel source is preferred, unless it is a trivial projection, which is not worth the additional exchanges.\n         */\n        private StreamPreferredProperties singleStreamSourcePreference(PlanNode node)"
}
~~~

**Result 31**

~~~
Edited presto-main/src/main/java/io/prestosql/sql/planner/optimizations/AddLocalExchanges.java (1 replacement(s)).
~~~

#### 32. edit

~~~
{
 "path": "presto-main/src/main/java/io/prestosql/sql/planner/optimizations/AddLocalExchanges.java",
 "old": "            return planAndEnforceChildren(node, singleStream(), defaultParallelism(session));",
 "new": "            return planAndEnforceChildren(node, singleStream(), singleStreamSourcePreference(node));",
 "replace_all": true
}
~~~

**Result 32**

~~~
Edited presto-main/src/main/java/io/prestosql/sql/planner/optimizations/AddLocalExchanges.java (5 replacement(s)).
~~~

#### 33. edit

~~~
{
 "path": "presto-main/src/main/java/io/prestosql/sql/planner/optimizations/AddLocalExchanges.java",
 "old": "            if (node.hasSingleNodeExecutionPreference(metadata)) {\n                return planAndEnforceChildren(node, singleStream(), singleStreamSourcePreference(node));",
 "new": "            if (node.hasSingleNodeExecutionPreference(metadata)) {\n                // always prefer parallel source, because partial aggregation might be pushed below the gathering exchange\n                return planAndEnforceChildren(node, singleStream(), defaultParallelism(session));"
}
~~~

**Result 33**

~~~
Edited presto-main/src/main/java/io/prestosql/sql/planner/optimizations/AddLocalExchanges.java (1 replacement(s)).
~~~

#### 34. edit

~~~
{
 "path": "presto-main/src/main/java/io/prestosql/sql/planner/optimizations/AddLocalExchanges.java",
 "old": "                    singleStream(),\n                    defaultParallelism(session));",
 "new": "                    singleStream(),\n                    singleStreamSourcePreference(node));",
 "replace_all": true
}
~~~

**Result 34**

~~~
Edited presto-main/src/main/java/io/prestosql/sql/planner/optimizations/AddLocalExchanges.java (2 replacement(s)).
~~~

#### 35. edit

~~~
{
 "path": "presto-main/src/main/java/io/prestosql/sql/planner/optimizations/AddLocalExchanges.java",
 "old": "                requiredProperties = singleStream();\n                preferredProperties = defaultParallelism(session);",
 "new": "                requiredProperties = singleStream();\n                preferredProperties = singleStreamSourcePreference(node);",
 "replace_all": true
}
~~~

**Result 35**

~~~
Edited presto-main/src/main/java/io/prestosql/sql/planner/optimizations/AddLocalExchanges.java (2 replacement(s)).
~~~

#### 36. edit

~~~
{
 "path": "presto-main/src/main/java/io/prestosql/sql/planner/optimizations/AddLocalExchanges.java",
 "old": "                    requiredProperties = singleStream();\n                    preferredProperties = defaultParallelism(session);",
 "new": "                    requiredProperties = singleStream();\n                    preferredProperties = singleStreamSourcePreference(node);"
}
~~~

**Result 36**

~~~
Edited presto-main/src/main/java/io/prestosql/sql/planner/optimizations/AddLocalExchanges.java (1 replacement(s)).
~~~

#### 37. edit

~~~
{
 "path": "presto-main/src/main/java/io/prestosql/sql/planner/optimizations/AddLocalExchanges.java",
 "old": "import static com.google.common.collect.ImmutableSet.toImmutableSet;\n",
 "new": "import static com.google.common.collect.ImmutableSet.toImmutableSet;\nimport static com.google.common.collect.Iterables.getOnlyElement;\n"
}
~~~

**Result 37**

~~~
Edited presto-main/src/main/java/io/prestosql/sql/planner/optimizations/AddLocalExchanges.java (1 replacement(s)).
~~~

#### 38. edit

~~~
{
 "path": "presto-main/src/test/java/io/prestosql/sql/planner/optimizations/TestAddExchangesPlans.java",
 "old": "                                                ImmutableMap.of(\"upper\", expression(\"upper(name)\")),\n                                                exchange(LOCAL, REPARTITION,\n                                                        nationTopN(\"name\")))))));",
 "new": "                                                ImmutableMap.of(\"upper\", expression(\"upper(name)\")),\n                                                project(\n                                                        exchange(LOCAL, REPARTITION,\n                                                                nationTopN(\"name\"))))))));"
}
~~~

**Result 38**

~~~
Edited presto-main/src/test/java/io/prestosql/sql/planner/optimizations/TestAddExchangesPlans.java (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 39. edit

~~~
{
 "path": "presto-main/src/test/java/io/prestosql/sql/planner/optimizations/TestAddExchangesPlans.java",
 "old": "                                exchange(LOCAL, REPARTITION, ImmutableList.of(), ImmutableSet.of(\"b\"),\n                                        project(\n                                                ImmutableMap.of(\"b\", expression(\"b\")),\n                                                filter(\"a < 10\",\n                                                        exchange(LOCAL, REPARTITION, values(\"a\", \"b\"))))))));",
 "new": "                                exchange(LOCAL, REPARTITION, ImmutableList.of(), ImmutableSet.of(\"b\"),\n                                        project(\n                                                ImmutableMap.of(\"b\", expression(\"b\")),\n                                                filter(\"a < 10\",\n                                                        exchange(LOCAL, REPARTITION,\n                                                                // hash projection\n                                                                project(values(\"a\", \"b\")))))))));"
}
~~~

**Result 39**

~~~
Edited presto-main/src/test/java/io/prestosql/sql/planner/optimizations/TestAddExchangesPlans.java (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 40. bash

~~~
{
 "command": "cd /testbed; git diff presto-main/src/main; (mvn -o -q -pl presto-main -am test -DfailIfNoTests=false -Dtest='io.prestosql.sql.planner.**.*Test*,io.prestosql.sql.planner.Test*,io.prestosql.cost.Test*,io.prestosql.sql.query.Test*' -Dair.check.skip-all=true > /tmp/out.txt 2>&1); echo rc $?; grep -n \"Tests run\\|FAIL\\|COMPILATION\\|ERROR.*java\" /tmp/out.txt | cut -c1-250| tail -40; grep \"ERROR\\] *Test\" -A45 /tmp/out.txt | cut -c1-200 | tail -120; ls presto-main/target/surefire-reports | head; grep -rln \"createLocalQueryRunner\\|LocalExchange\\[\" --include=*.java presto-tests presto-hive presto-benchmark* presto-tpch* | head -20",
 "timeout_s": 3000
}
~~~

**Result 40**

~~~
exit code 0, 216.0s
diff --git a/presto-main/src/main/java/io/prestosql/sql/planner/optimizations/AddLocalExchanges.java b/presto-main/src/main/java/io/prestosql/sql/planner/optimizations/AddLocalExchanges.java
index 25c568303b..d33f62fab4 100644
--- a/presto-main/src/main/java/io/prestosql/sql/planner/optimizations/AddLocalExchanges.java
+++ b/presto-main/src/main/java/io/prestosql/sql/planner/optimizations/AddLocalExchanges.java
@@ -45,6 +45,7 @@ import io.prestosql.sql.planner.plan.MarkDistinctNode;
 import io.prestosql.sql.planner.plan.OutputNode;
 import io.prestosql.sql.planner.plan.PlanNode;
 import io.prestosql.sql.planner.plan.PlanVisitor;
+import io.prestosql.sql.planner.plan.ProjectNode;
 import io.prestosql.sql.planner.plan.RowNumberNode;
 import io.prestosql.sql.planner.plan.SemiJoinNode;
 import io.prestosql.sql.planner.plan.SortNode;
@@ -56,6 +57,7 @@ import io.prestosql.sql.planner.plan.TopNNode;
 import io.prestosql.sql.planner.plan.TopNRowNumberNode;
 import io.prestosql.sql.planner.plan.UnionNode;
 import io.prestosql.sql.planner.plan.WindowNode;
+import io.prestosql.sql.tree.SymbolReference;

 import java.util.ArrayList;
 import java.util.Iterator;
@@ -68,6 +70,7 @@ import static com.google.common.base.Preconditions.checkState;
 import static com.google.common.base.Verify.verify;
 import static com.google.common.collect.ImmutableList.toImmutableList;
 import static com.google.common.collect.ImmutableSet.toImmutableSet;
+import static com.google.common.collect.Iterables.getOnlyElement;
 import static io.prestosql.SystemSessionProperties.getTaskConcurrency;
 import static io.prestosql.SystemSessionProperties.getTaskWriterCount;
 import static io.prestosql.SystemSessionProperties.isDistributedSortEnabled;
@@ -148,6 +151,24 @@ public class AddLocalExchanges
             throw new IllegalStateException("Unexpected node: " + node.getClass().getName());
         }

+        @Override
+        public PlanWithProperties visitProject(ProjectNode node, StreamPreferredProperties parentPreferences)
+        {
+            boolean roundRobinPreferred = parentPreferences.isParallelPreferred() && !parentPreferences.getPartitioningColumns().isPresent();
+            if (!isTrivialProjection(node) || roundRobinPreferred) {
+                // Parallelize below the projection, so that the projection is computed in parallel.
+                // This also satisfies the parent, so no other exchange is needed on top of a trivial projection.
+                return visitPlan(node, parentPreferences);
+            }
+
+            // A trivial projection does not benefit from parallelism, so execute it with the same distribution as its source.
+            // If the source does not satisfy the parent's requirements, the parent adds a single exchange on top of the projection.
+            return planAndEnforceChildren(
+                    node,
+                    parentPreferences.withoutPreference(),
+                    parentPreferences);
+        }
+
         @Override
         public PlanWithProperties visitOutput(OutputNode node, StreamPreferredProperties parentPreferences)
         {
@@ -192,7 +213,7 @@ public class AddLocalExchanges
             }
             // sort requires that all data be in one stream
             // this node changes the input organization completely, so we do not pass through parent preferences
-            return planAndEnforceChildren(node, singleStream(), defaultParallelism(session));
+            return planAndEnforceChildren(node, singleStream(), singleStreamSourcePreference(node));
         }

         @Override
@@ -200,7 +221,7 @@ public class AddLocalExchanges
         {
             // analyze finish requires that all data be in one stream
             // this node changes the input organization completely, so we do not pass through parent preferences
-            return planAndEnforceChildren(node, singleStream(), defaultParallelism(session));
+            return planAndEnforceChildren(node, singleStream(), singleStreamSourcePreference(node));
         }

         @Override
@@ -208,7 +229,7 @@ public class AddLocalExchanges
         {
             // table commit requires that all data be in one stream
             // this node changes the input organization completely, so we do not pass through parent preferences
-            return planAndEnforceChildren(node, singleStream(), defaultParallelism(session));
+            return planAndEnforceChildren(node, singleStream(), singleStreamSourcePreference(node));
         }

         @Override
@@ -226,7 +247,7 @@ public class AddLocalExchanges
             return planAndEnforceChildren(
                     node,
                     singleStream(),
-                    defaultParallelism(session));
+                    singleStreamSourcePreference(node));
         }

         @Override
@@ -248,7 +269,7 @@ public class AddLocalExchanges
             return planAndEnforceChildren(
                     node,
                     singleStream(),
-                    defaultParallelism(session));
+                    singleStreamSourcePreference(node));
         }

         @Override
@@ -264,7 +285,7 @@ public class AddLocalExchanges
             else {
                 // a final changes the input organization completely, so we do not pass through parent preferences
                 requiredProperties = singleStream();
-                preferredProperties = defaultParallelism(session);
+                preferredProperties = singleStreamSourcePreference(node);
             }

             return planAndEnforceChildren(node, requiredProperties, preferredProperties);
@@ -273,7 +294,7 @@ public class AddLocalExchanges
         @Override
         public PlanWithProperties visitEnforceSingleRow(EnforceSingleRowNode node, StreamPreferredProperties parentPreferences)
         {
-            return planAndEnforceChildren(node, singleStream(), defaultParallelism(session));
+            return planAndEnforceChildren(node, singleStream(), singleStreamSourcePreference(node));
         }

         //
@@ -286,6 +307,7 @@ public class AddLocalExchanges
             checkState(node.getStep() == AggregationNode.Step.SINGLE, "step of aggregation is expected to be SINGLE, but it is %s", node.getStep());

             if (node.hasSingleNodeExecutionPreference(metadata)) {
+                // always prefer parallel source, because partial aggregation might be pushed below the gathering exchange
                 return planAndEnforceChildren(node, singleStream(), defaultParallelism(session));
             }

@@ -507,12 +529,12 @@ public class AddLocalExchanges
                 }
                 else {
                     requiredProperties = singleStream();
-                    preferredProperties = defaultParallelism(session);
+                    preferredProperties = singleStreamSourcePreference(node);
                 }
             }
             else {
                 requiredProperties = singleStream();
-                preferredProperties = defaultParallelism(session);
+                preferredProperties = singleStreamSourcePreference(node);
             }
             return planAndEnforceChildren(node, requiredProperties, preferredProperties);
         }
@@ -684,6 +706,18 @@ public class AddLocalExchanges
         // Helpers
         //

+        /**
+         * Returns the preference for the source of a node which requires all of its input in a single stream.
+         * Parallel source is preferred, unless it is a trivial projection, which is not worth the additional exchanges.
+         */
+        private StreamPreferredProperties singleStreamSourcePreference(PlanNode node)
+        {
+            if (isTrivialProjection(getOnlyElement(node.getSources()))) {
+                return singleStream();
+            }
+            return defaultParallelism(session);
+        }
+
         private PlanWithProperties planAndEnforceChildren(PlanNode node, StreamPreferredProperties requiredProperties, StreamPreferredProperties preferredProperties)
         {
             // plan and enforce each child, but strip any requirement not in terms of symbols produced from the child
@@ -715,6 +749,16 @@ public class AddLocalExchanges
             return result;
         }

+        /**
+         * Checks if the node is a projection which only prunes, reorders or renames symbols.
+         */
+        private boolean isTrivialProjection(PlanNode node)
+        {
+            return node instanceof ProjectNode &&
+                    ((ProjectNode) node).getAssignments().getExpressions().stream()
+                            .allMatch(SymbolReference.class::isInstance);
+        }
+
         private PlanWithProperties enforce(PlanWithProperties planWithProperties, StreamPreferredProperties requiredProperties)
         {
             if (requiredProperties.isSatisfiedBy(planWithProperties.getProperties())) {
rc 0
2026-12-23T01-09-31_252.dumpstream
2026-12-23T01-13-47_372.dumpstream
Surefire suite
TEST-TestSuite.xml
TEST-io.prestosql.sql.planner.optimizations.TestAddExchangesPlans.xml
TEST-io.prestosql.tests.TestVerifyPrestoMainTestSetup.xml
TestSuite.txt
bullet_point.png
collapseall.gif
emailable-report.html
presto-tests/src/test/java/io/prestosql/tests/TestLocalQueries.java
presto-tests/src/test/java/io/prestosql/tests/TestLocalEngineOnlyQueries.java
presto-tests/src/test/java/io/prestosql/tests/TestQuerySpillLimits.java
presto-tests/src/test/java/io/prestosql/tests/TestLocalQueryRunner.java
presto-tests/src/test/java/io/prestosql/execution/TestEventListener.java
presto-hive/src/test/java/io/prestosql/plugin/hive/HiveBenchmarkQueryRunner.java
presto-hive/src/test/java/io/prestosql/plugin/hive/optimizer/TestHiveProjectionPushdownIntoTableScan.java
presto-hive/src/test/java/io/prestosql/plugin/hive/optimizer/TestConnectorPushdownRulesWithHive.java
presto-benchmark/src/main/java/io/prestosql/benchmark/GroupBySumWithArithmeticSqlBenchmark.java
presto-benchmark/src/main/java/io/prestosql/benchmark/SqlDoubleSumAggregationBenchmark.java
presto-benchmark/src/main/java/io/prestosql/benchmark/SqlApproximateCountDistinctVarBinaryBenchmark.java
presto-benchmark/src/main/java/io/prestosql/benchmark/HashBuildAndJoinBenchmark.java
presto-benchmark/src/main/java/io/prestosql/benchmark/BenchmarkQueryRunner.java
presto-benchmark/src/main/java/io/prestosql/benchmark/SqlHashJoinBenchmark.java
presto-benchmark/src/main/java/io/prestosql/benchmark/PredicateFilterBenchmark.java
presto-benchmark/src/main/java/io/prestosql/benchmark/Top100Benchmark.java
presto-benchmark/src/main/java/io/prestosql/benchmark/SqlApproximateCountDistinctDoubleBenchmark.java
presto-benchmark/src/main/java/io/prestosql/benchmark/GroupByAggregationSqlBenchmark.java
presto-benchmark/src/main/java/io/prestosql/benchmark/ArrayAggregationBenchmark.java
presto-benchmark/src/main/java/io/prestosql/benchmark/HandTpchQuery1.java

~~~

**Assistant**

~~~
All planner, cost and query tests pass. Next, a wider check that runs real queries through local execution, plus tests in other modules that depend on plan shape.
~~~

#### 41. bash

~~~
{
 "command": "cd /testbed; (timeout 2400 mvn -o -q -pl presto-tests -am test -DfailIfNoTests=false -Dtest='TestLocalQueries,TestEventListener,TestTpchDistributedStats' -Dair.check.skip-all=true > /tmp/out2.txt 2>&1); echo rc $?; grep -n \"Tests run\\|FAIL\\|COMPILATION\\|ERROR\\|resolve\" /tmp/out2.txt | cut -c1-300| tail -30; (timeout 100 mvn -o -q -pl presto-main checkstyle:check@checkstyle 2>&1 | tail -5); git status --short",
 "timeout_s": 2700
}
~~~

**Result 41**

~~~
exit code 0, 83.0s
rc 1
1:[ERROR] Failed to execute goal on project presto-testing: Could not resolve dependencies for project io.prestosql:presto-testing:jar:333-SNAPSHOT
2:[ERROR] dependency: org.jdbi:jdbi3-core:jar:3.4.0 (compile)
3:[ERROR] 	Cannot access central (https://repo.maven.apache.org/maven2) in offline mode and the artifact org.jdbi:jdbi3-core:jar:3.4.0 has not been downloaded from it before.
4:[ERROR]
5:[ERROR] -> [Help 1]
6:[ERROR]
7:[ERROR] To see the full stack trace of the errors, re-run Maven with the -e switch.
8:[ERROR] Re-run Maven using the -X switch to enable full debug logging.
9:[ERROR]
10:[ERROR] For more information about the errors and possible solutions, please read the following articles:
11:[ERROR] [Help 1] http://cwiki.apache.org/confluence/display/MAVEN/DependencyResolutionException
12:[ERROR]
13:[ERROR] After correcting the problems, you can resume the build with the command
14:[ERROR]   mvn <args> -rf :presto-testing
 M presto-main/src/main/java/io/prestosql/sql/planner/optimizations/AddLocalExchanges.java
 M presto-main/src/test/java/io/prestosql/sql/planner/optimizations/TestAddExchangesPlans.java

~~~

**Assistant**

~~~
Trivial projections (ones that only prune, reorder or rename columns) are no longer wrapped in local exchanges. In the issue's query, both `***` exchanges are gone, so the plan is now `Window` → `Project` → `TopN`.

All tests in `presto-main` for the planner, cost and SQL query packages pass, including the new ones. I couldn't run `presto-tests`: its dependency `jdbi3-core` isn't available offline, so the larger query suites and tests in other modules (e.g. `presto-hive`) are unchecked.

The change is in `AddLocalExchanges.java`:

- **Parent needs a single stream or hash partitioning, or has no preference:** a trivial projection now runs with whatever distribution its source has. If the parent needs something else, one exchange goes on top.
- **Parent wants plain parallelism:** nothing changes; there is still one round-robin exchange below the projection.
- **Sort, final TopN/Limit/DistinctLimit, single-row check, table finish/statistics and single-stream table writers:** these need a single stream but used to ask for a parallel source, which caused the same wrapping. They no longer ask for that when their source is a trivial projection.

**Still has exchanges:**
- **Global aggregations** such as `count(name)` keep theirs, because a later optimizer step uses them to run partial aggregation in parallel.
- **Projections that compute something**, such as `upper(name)`, are still run in parallel.

I added tests to `TestAddExchangesPlans` for the issue's query, row number, sort, semi-join, partitioned and parallel parents, already-parallel sources, and a computing projection that must keep its exchanges. As you noted, test files are left out of the patch.
~~~

Session completed.
