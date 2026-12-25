# trinodb__trino-4393

Local evaluation result: unresolved.

Submitted patch SHA-256: `4cf53aa9b5b437ee9fd726b5f8aca190e7f4c813afee9f3f63e34ccd78fb8319`

## Submitted run

Claude Code 2.1.355 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
cd /testbed; git log --oneline | head -3; git status --short | head; F=$(find . -name BackgroundHiveSplitLoader.java); echo $F; grep -n -i "bucket" $F; grep -rln "HIVE_INVALID_BUCKET_FILES\|getBucketedSplits" --include=*.java --include=*.rst --include=*.md .
~~~

#### 2. bash

~~~
cd /testbed; F=$(find . -name TestBackgroundHiveSplitLoader.java); echo $F; wc -l $F; grep -n -i "bucket\|@Test\|public void" $F; git log --oneline -- $F | head -20
~~~

**Result 1**

~~~
exit code 0, 1.4s
50b0646ba8 Remove redundant stream call
93f79b5961 Remove redundant variable declaration
3832db5da7 Prefer containsKey over contains for key set
./presto-hive/src/main/java/io/prestosql/plugin/hive/BackgroundHiveSplitLoader.java
25:import io.prestosql.plugin.hive.HiveSplit.BucketConversion;
29:import io.prestosql.plugin.hive.util.HiveBucketing.BucketingVersion;
30:import io.prestosql.plugin.hive.util.HiveBucketing.HiveBucketFilter;
87:import static io.prestosql.plugin.hive.HiveErrorCode.HIVE_INVALID_BUCKET_FILES;
116:    private static final Pattern BUCKET_WITH_OPTIONAL_ATTEMPT_ID_PATTERN = Pattern.compile("bucket_(\\d+)(_\\d+)?$");
118:    private static final Iterable<Pattern> BUCKET_PATTERNS = ImmutableList.of(
120:            Pattern.compile("\\d{8}_\\d{6}_\\d{5}_[a-z0-9]{5}_bucket-(\\d+)(?:[-_.].*)?"),
121:            // Hive naming pattern per `org.apache.hadoop.hive.ql.exec.Utilities#getBucketIdFromFile()`
124:            BUCKET_WITH_OPTIONAL_ATTEMPT_ID_PATTERN);
132:    private final Optional<BucketSplitInfo> tableBucketInfo;
172:            Optional<BucketSplitInfo> tableBucketInfo,
187:        this.tableBucketInfo = tableBucketInfo;
339:            if (tableBucketInfo.isPresent()) {
340:                throw new PrestoException(NOT_SUPPORTED, "Bucketed table in SymlinkTextInputFormat is not yet supported");
387:        Optional<BucketConversion> bucketConversion = Optional.empty();
388:        boolean bucketConversionRequiresWorkerParticipation = false;
390:            Optional<HiveBucketProperty> partitionBucketProperty = partition.getPartition().get().getStorage().getBucketProperty();
391:            if (tableBucketInfo.isPresent() && partitionBucketProperty.isPresent()) {
392:                int readBucketCount = tableBucketInfo.get().getReadBucketCount();
393:                BucketingVersion bucketingVersion = partitionBucketProperty.get().getBucketingVersion(); // TODO can partition's bucketing_version be different from table's?
394:                int partitionBucketCount = partitionBucketProperty.get().getBucketCount();
396:                // Here, it's just trying to see if its needs the BucketConversion.
397:                if (readBucketCount != partitionBucketCount) {
398:                    bucketConversion = Optional.of(new BucketConversion(bucketingVersion, readBucketCount, partitionBucketCount, tableBucketInfo.get().getBucketColumns()));
399:                    if (readBucketCount > partitionBucketCount) {
400:                        bucketConversionRequiresWorkerParticipation = true;
414:                bucketConversionRequiresWorkerParticipation ? bucketConversion : Optional.empty(),
421:            if (tableBucketInfo.isPresent()) {
422:                throw new PrestoException(NOT_SUPPORTED, "Presto cannot read bucketed partition in an input format with UseFileSplitsFromInputFormat annotation: " + inputFormat.getClass().getSimpleName());
494:        // Bucketed partitions are fully loaded immediately since all files must be loaded to determine the file to bucket mapping
495:        if (tableBucketInfo.isPresent()) {
498:                lastResult = hiveSplitSource.addToQueue(getBucketedSplits(readPath, fs, splitFactory, tableBucketInfo.get(), bucketConversion, splittable, acidInfo));
543:    private List<InternalHiveSplit> getBucketedSplits(Path path, FileSystem fileSystem, InternalHiveSplitFactory splitFactory, BucketSplitInfo bucketSplitInfo, Optional<BucketConversion> bucketConversion, boolean splittable, Optional<AcidInfo> acidInfo)
545:        int readBucketCount = bucketSplitInfo.getReadBucketCount();
546:        int tableBucketCount = bucketSplitInfo.getTableBucketCount();
547:        int partitionBucketCount = bucketConversion.map(BucketConversion::getPartitionBucketCount).orElse(tableBucketCount);
548:        int bucketCount = max(readBucketCount, partitionBucketCount);
551:        List<LocatedFileStatus> files = new ArrayList<>(partitionBucketCount);
558:                    HIVE_INVALID_BUCKET_FILES,
559:                    format("Hive table '%s' is corrupt. Found sub-directory in bucket directory for partition: %s",
564:        // build mapping of file name to bucket
565:        ListMultimap<Integer, LocatedFileStatus> bucketFiles = ArrayListMultimap.create();
568:            OptionalInt bucket = getBucketNumber(fileName);
569:            if (bucket.isPresent()) {
570:                bucketFiles.put(bucket.getAsInt(), file);
574:            // legacy mode requires exactly one file per bucket
575:            if (files.size() != partitionBucketCount) {
576:                throw new PrestoException(HIVE_INVALID_BUCKET_FILES, format(
578:                                "of files in the directory (%s) does not match the declared bucket count (%s) for partition: %s",
582:                        partitionBucketCount,
589:            // use position in sorted list as the bucket number
590:            bucketFiles.clear();
592:                bucketFiles.put(i, files.get(i));
599:        for (int bucketNumber = 0; bucketNumber < bucketCount; bucketNumber++) {
600:            // Physical bucket #. This determine file name. It also determines the order of splits in the result.
601:            int partitionBucketNumber = bucketNumber % partitionBucketCount;
602:            // Logical bucket #. Each logical bucket corresponds to a "bucket" from engine's perspective.
603:            int readBucketNumber = bucketNumber % readBucketCount;
605:            boolean containsEligibleTableBucket = false;
606:            boolean containsIneligibleTableBucket = false;
607:            for (int tableBucketNumber = bucketNumber % tableBucketCount; tableBucketNumber < tableBucketCount; tableBucketNumber += bucketCount) {
608:                // table bucket number: this is used for evaluating "$bucket" filters.
609:                if (bucketSplitInfo.isTableBucketEnabled(tableBucketNumber)) {
610:                    containsEligibleTableBucket = true;
613:                    containsIneligibleTableBucket = true;
617:            if (containsEligibleTableBucket && containsIneligibleTableBucket) {
620:                        "The bucket filter cannot be satisfied. There are restrictions on the bucket filter when all the following is true: " +
621:                                "1. a table has a different buckets count as at least one of its partitions that is read in this query; " +
622:                                "2. the table has a different but compatible bucket number with another table in the query; " +
623:                                "3. some buckets of the table is filtered out from the query, most likely using a filter on \"$bucket\". " +
624:                                "(table name: " + table.getTableName() + ", table bucket count: " + tableBucketCount + ", " +
625:                                "partition bucket count: " + partitionBucketCount + ", effective reading bucket count: " + readBucketCount + ")");
627:            if (containsEligibleTableBucket) {
628:                for (LocatedFileStatus file : bucketFiles.get(partitionBucketNumber)) {
629:                    // OrcDeletedRows will load only delete delta files matching current bucket id,
631:                    splitFactory.createInternalHiveSplit(file, OptionalInt.of(readBucketNumber), splittable, acidInfo)
640:    static OptionalInt getBucketNumber(String name)
642:        for (Pattern pattern : BUCKET_PATTERNS) {
651:    public static boolean hasAttemptId(String bucketFilename)
653:        Matcher matcher = BUCKET_WITH_OPTIONAL_ATTEMPT_ID_PATTERN.matcher(bucketFilename);
707:    public static class BucketSplitInfo
709:        private final List<HiveColumnHandle> bucketColumns;
710:        private final int tableBucketCount;
711:        private final int readBucketCount;
712:        private final IntPredicate bucketFilter;
714:        public static Optional<BucketSplitInfo> createBucketSplitInfo(Optional<HiveBucketHandle> bucketHandle, Optional<HiveBucketFilter> bucketFilter)
716:            requireNonNull(bucketHandle, "bucketHandle is null");
717:            requireNonNull(bucketFilter, "buckets is null");
719:            if (bucketHandle.isEmpty()) {
720:                checkArgument(bucketFilter.isEmpty(), "bucketHandle must be present if bucketFilter is present");
724:            int tableBucketCount = bucketHandle.get().getTableBucketCount();
725:            int readBucketCount = bucketHandle.get().getReadBucketCount();
727:            if (tableBucketCount != readBucketCount && bucketFilter.isPresent()) {
729:                throw new PrestoException(NOT_SUPPORTED, "Filter on \"$bucket\" is not supported when the table has partitions with different bucket counts");
732:            List<HiveColumnHandle> bucketColumns = bucketHandle.get().getColumns();
733:            IntPredicate predicate = bucketFilter
734:                    .<IntPredicate>map(filter -> filter.getBucketsToKeep()::contains)
735:                    .orElse(bucket -> true);
736:            return Optional.of(new BucketSplitInfo(bucketColumns, tableBucketCount, readBucketCount, predicate));
739:        private BucketSplitInfo(List<HiveColumnHandle> bucketColumns, int tableBucketCount, int readBucketCount, IntPredicate bucketFilter)
741:            this.bucketColumns = ImmutableList.copyOf(requireNonNull(bucketColumns, "bucketColumns is null"));
742:            this.tableBucketCount = tableBucketCount;
743:            this.readBucketCount = readBucketCount;
744:            this.bucketFilter = requireNonNull(bucketFilter, "bucketFilter is null");
747:        public List<HiveColumnHandle> getBucketColumns()
749:            return bucketColumns;
752:        public int getTableBucketCount()
754:            return tableBucketCount;
757:        public int getReadBucketCount()
759:            return readBucketCount;
763:         * Evaluates whether the provided table bucket number passes the bucket predicate.
764:         * A bucket predicate can be present in two cases:
766:         * <li>Filter on "$bucket" column. e.g. {@code "$bucket" between 0 and 100}
767:         * <li>Single-value equality filter on all bucket columns. e.g. for a table with two bucketing columns,
768:         * {@code bucketCol1 = 'a' AND bucketCol2 = 123}
771:        public boolean isTableBucketEnabled(int tableBucketNumber)
773:            return bucketFilter.test(tableBucketNumber);
./presto-hive/src/main/java/io/prestosql/plugin/hive/BackgroundHiveSplitLoader.java
./presto-hive/src/main/java/io/prestosql/plugin/hive/HiveErrorCode.java
./presto-hive/src/main/java/io/prestosql/plugin/hive/HiveBucketAdapterRecordCursor.java
./presto-hive/src/main/java/io/prestosql/plugin/hive/HivePageSource.java

~~~

**Result 2**

~~~
exit code 0, 0.4s
./presto-hive/src/test/java/io/prestosql/plugin/hive/TestBackgroundHiveSplitLoader.java
1007 ./presto-hive/src/test/java/io/prestosql/plugin/hive/TestBackgroundHiveSplitLoader.java
28:import io.prestosql.plugin.hive.util.HiveBucketing.HiveBucketFilter;
77:import static io.prestosql.plugin.hive.BackgroundHiveSplitLoader.BucketSplitInfo.createBucketSplitInfo;
78:import static io.prestosql.plugin.hive.BackgroundHiveSplitLoader.getBucketNumber;
89:import static io.prestosql.plugin.hive.util.HiveBucketing.BucketingVersion.BUCKETING_V1;
107:    private static final int BUCKET_COUNT = 2;
128:    private static final List<HiveColumnHandle> BUCKET_COLUMN_HANDLES = ImmutableList.of(
131:    private static final Optional<HiveBucketProperty> BUCKET_PROPERTY = Optional.of(
132:            new HiveBucketProperty(ImmutableList.of("col1"), BUCKETING_V1, BUCKET_COUNT, ImmutableList.of()));
135:    private static final Table PARTITIONED_TABLE = table(PARTITION_COLUMNS, BUCKET_PROPERTY, ImmutableMap.of());
137:    @Test
138:    public void testNoPathFilter()
151:    @Test
152:    public void testCsv()
183:    @Test
184:    public void testPathFilter()
198:    @Test
199:    public void testPathFilterOneBucketMatchPartitionedTable()
205:                Optional.of(new HiveBucketFilter(ImmutableSet.of(0, 1))),
207:                Optional.of(new HiveBucketHandle(BUCKET_COLUMN_HANDLES, BUCKETING_V1, BUCKET_COUNT, BUCKET_COUNT)));
216:    @Test
217:    public void testPathFilterBucketedPartitionedTable()
226:                        new HiveBucketHandle(
228:                                BUCKETING_V1,
229:                                BUCKET_COUNT,
230:                                BUCKET_COUNT)));
239:    @Test
240:    public void testEmptyFileWithNoBlocks()
256:    @Test
257:    public void testNoHangIfPartitionIsOffline()
267:    @Test
268:    public void testCachedDirectoryLister()
308:    @Test
309:    public void testGetBucketNumber()
312:        assertEquals(getBucketNumber("20190526_072952_00009_fn7s5_bucket-00234"), OptionalInt.of(234));
313:        assertEquals(getBucketNumber("20190526_072952_00009_fn7s5_bucket-00234.txt"), OptionalInt.of(234));
314:        assertEquals(getBucketNumber("20190526_235847_87654_fn7s5_bucket-56789"), OptionalInt.of(56789));
317:        assertEquals(getBucketNumber("0234_0"), OptionalInt.of(234));
318:        assertEquals(getBucketNumber("000234_0"), OptionalInt.of(234));
319:        assertEquals(getBucketNumber("0234_99"), OptionalInt.of(234));
320:        assertEquals(getBucketNumber("0234_0.txt"), OptionalInt.of(234));
321:        assertEquals(getBucketNumber("0234_0_copy_1"), OptionalInt.of(234));
323:        assertEquals(getBucketNumber("234_99"), OptionalInt.of(234));
324:        assertEquals(getBucketNumber("1234_0_copy_1"), OptionalInt.of(1234));
327:        assertEquals(getBucketNumber("bucket_1234"), OptionalInt.of(1234));
328:        assertEquals(getBucketNumber("bucket_01234"), OptionalInt.of(1234));
331:        assertEquals(getBucketNumber("0234.txt"), OptionalInt.empty());
332:        assertEquals(getBucketNumber("0234.txt"), OptionalInt.empty());
335:    @Test
336:    public void testGetAttemptId()
338:        assertFalse(hasAttemptId("bucket_00000"));
339:        assertTrue(hasAttemptId("bucket_00000_0"));
340:        assertTrue(hasAttemptId("bucket_00000_10"));
341:        assertTrue(hasAttemptId("bucket_00000_1000"));
342:        assertFalse(hasAttemptId("bucket_00000__1000"));
343:        assertFalse(hasAttemptId("bucket_00000_a"));
344:        assertFalse(hasAttemptId("bucket_00000_ad"));
348:    @Test(dataProvider = "testPropagateExceptionDataProvider", timeOut = 60_000)
349:    public void testPropagateException(boolean error, int threads)
380:                createBucketSplitInfo(Optional.empty(), Optional.empty()),
418:    @Test
419:    public void testMultipleSplitsPerBucket()
427:                Optional.of(new HiveBucketHandle(BUCKET_COLUMN_HANDLES, BUCKETING_V1, BUCKET_COUNT, BUCKET_COUNT)));
435:    @Test
436:    public void testSplitsGenerationWithAbortedTransactions()
450:                tablePath + "/delta_0000001_0000001_0000/bucket_00000",
452:                tablePath + "/delta_0000002_0000002_0000/bucket_00000",
454:                tablePath + "/delta_0000003_0000003_0000/bucket_00000");
483:    @Test
484:    public void testFullAcidTableWithOriginalFilesFails()
497:                tablePath + "/delta_0000002_0000002_0000/bucket_00000");
527:    @Test
528:    public void testHive2VersionedFullAcidTableFails()
540:                tablePath + "/delta_0000002_0000002_0000/bucket_00000");
615:            Optional<HiveBucketFilter> hiveBucketFilter,
617:            Optional<HiveBucketHandle> bucketHandle)
622:                hiveBucketFilter,
624:                bucketHandle,
631:            Optional<HiveBucketFilter> hiveBucketFilter,
633:            Optional<HiveBucketHandle> bucketHandle,
639:                hiveBucketFilter,
641:                bucketHandle,
648:            Optional<HiveBucketFilter> hiveBucketFilter,
650:            Optional<HiveBucketHandle> bucketHandle,
666:                createBucketSplitInfo(bucketHandle, hiveBucketFilter),
718:                createBucketSplitInfo(Optional.empty(), Optional.empty()),
775:            Optional<HiveBucketProperty> bucketProperty,
779:                bucketProperty,
790:            Optional<HiveBucketProperty> bucketProperty,
795:                bucketProperty,
805:            Optional<HiveBucketProperty> bucketProperty,
811:                bucketProperty,
819:            Optional<HiveBucketProperty> bucketProperty,
828:                .setBucketProperty(bucketProperty);
926:        public void setWorkingDirectory(Path dir)
85009480f0 Replace lambda with method reference
d5879d5f11 Use diamond operator
1785960967 Support Hive direct insert
b451b8de30 Implement runtime partition pruning
24fcd000ff Fix matching Hive bucket filenames without leading zeros
a747d67557 Generate multiple splits for Hive buckets
4928507ecd Support projected columns in Hive
d30260f88d Introduce TableToPartitionMapping
9f3d54d692 Add check for Hive ACID table version
c58ff37c32 Simplify cleanup in test
c9c16a38ff Add DELETE_DELTA locations in HiveSplit
6a53550134 Automated refactor of deprecated DataSize methods
e102abe4fd Allow to skip absent Hive partition
e67155f693 Make createTestHdfsEnvironment private
9e6e45e7f2 Remove unnecessary UUID
e16cd8886a Read support for Hive's INSERT ONLY Acid tables
5b8f9bb716 Propagate Error from BackgroundHiveSplitLoader
622c9c82e8 Remove redundant variable
3271c4050e Remove redundant throws
6a5b79de9c Fix formatting

~~~

#### 3. bash

~~~
cd /testbed/presto-hive/src; sed -n 375,425p main/java/io/prestosql/plugin/hive/BackgroundHiveSplitLoader.java; echo -----; sed -n 425,665p main/java/io/prestosql/plugin/hive/BackgroundHiveSplitLoader.java
~~~

**Result 3**

~~~
exit code 0, 0.1s
                        partition.getTableToPartitionMapping(),
                        Optional.empty(),
                        isForceLocalScheduling(session),
                        s3SelectPushdownEnabled);
                lastResult = addSplitsToSource(targetSplits, splitFactory);
                if (stopped) {
                    return COMPLETED_FUTURE;
                }
            }
            return lastResult;
        }

        Optional<BucketConversion> bucketConversion = Optional.empty();
        boolean bucketConversionRequiresWorkerParticipation = false;
        if (partition.getPartition().isPresent()) {
            Optional<HiveBucketProperty> partitionBucketProperty = partition.getPartition().get().getStorage().getBucketProperty();
            if (tableBucketInfo.isPresent() && partitionBucketProperty.isPresent()) {
                int readBucketCount = tableBucketInfo.get().getReadBucketCount();
                BucketingVersion bucketingVersion = partitionBucketProperty.get().getBucketingVersion(); // TODO can partition's bucketing_version be different from table's?
                int partitionBucketCount = partitionBucketProperty.get().getBucketCount();
                // Validation was done in HiveSplitManager#getPartitionMetadata.
                // Here, it's just trying to see if its needs the BucketConversion.
                if (readBucketCount != partitionBucketCount) {
                    bucketConversion = Optional.of(new BucketConversion(bucketingVersion, readBucketCount, partitionBucketCount, tableBucketInfo.get().getBucketColumns()));
                    if (readBucketCount > partitionBucketCount) {
                        bucketConversionRequiresWorkerParticipation = true;
                    }
                }
            }
        }
        InternalHiveSplitFactory splitFactory = new InternalHiveSplitFactory(
                fs,
                partitionName,
                inputFormat,
                schema,
                partitionKeys,
                effectivePredicate,
                partitionMatchSupplier,
                partition.getTableToPartitionMapping(),
                bucketConversionRequiresWorkerParticipation ? bucketConversion : Optional.empty(),
                isForceLocalScheduling(session),
                s3SelectPushdownEnabled);

        // To support custom input formats, we want to call getSplits()
        // on the input format to obtain file splits.
        if (shouldUseFileSplitsFromInputFormat(inputFormat)) {
            if (tableBucketInfo.isPresent()) {
                throw new PrestoException(NOT_SUPPORTED, "Presto cannot read bucketed partition in an input format with UseFileSplitsFromInputFormat annotation: " + inputFormat.getClass().getSimpleName());
            }

            if (AcidUtils.isTransactionalTable(table.getParameters())) {
-----
            if (AcidUtils.isTransactionalTable(table.getParameters())) {
                throw new PrestoException(NOT_SUPPORTED, "Hive transactional tables in an input format with UseFileSplitsFromInputFormat annotation are not supported: " + inputFormat.getClass().getSimpleName());
            }

            JobConf jobConf = toJobConf(configuration);
            FileInputFormat.setInputPaths(jobConf, path);
            InputSplit[] splits = inputFormat.getSplits(jobConf, 0);

            return addSplitsToSource(splits, splitFactory);
        }

        List<Path> readPaths;
        Optional<AcidInfo> acidInfo;
        if (AcidUtils.isTransactionalTable(table.getParameters())) {
            AcidUtils.Directory directory = hdfsEnvironment.doAs(hdfsContext.getIdentity().getUser(), () -> AcidUtils.getAcidState(
                    path,
                    configuration,
                    validWriteIds.orElseThrow(() -> new IllegalStateException("No validWriteIds present")),
                    false,
                    true));

            if (AcidUtils.isFullAcidTable(table.getParameters())) {
                // From Hive version >= 3.0, delta/base files will always have file '_orc_acid_version' with value >= '2'.
                Path baseOrDeltaPath = directory.getBaseDirectory() != null
                        ? directory.getBaseDirectory()
                        : (directory.getCurrentDirectories().size() > 0 ? directory.getCurrentDirectories().get(0).getPath() : null);

                if (baseOrDeltaPath != null && AcidUtils.OrcAcidVersion.getAcidVersionFromMetaFile(baseOrDeltaPath, fs) < 2) {
                    throw new PrestoException(NOT_SUPPORTED, "Hive transactional tables are supported with Hive 3.0 and only after a major compaction has been run");
                }
            }

            readPaths = new ArrayList<>();

            if (!directory.getOriginalFiles().isEmpty()) {
                throw new PrestoException(NOT_SUPPORTED, "Original non-ACID files in transactional tables are not supported");
            }

            // base
            if (directory.getBaseDirectory() != null) {
                readPaths.add(directory.getBaseDirectory());
            }

            // delta directories
            for (AcidUtils.ParsedDelta delta : directory.getCurrentDirectories()) {
                if (!delta.isDeleteDelta()) {
                    readPaths.add(delta.getPath());
                }
            }

            // Create a registry of delete_delta directories for the partition
            AcidInfo.Builder acidInfoBuilder = AcidInfo.builder(path);
            for (AcidUtils.ParsedDelta delta : directory.getCurrentDirectories()) {
                if (delta.isDeleteDelta()) {
                    acidInfoBuilder.addDeleteDelta(delta.getPath(), delta.getMinWriteId(), delta.getMaxWriteId(), delta.getStatementId());
                }
            }

            acidInfo = acidInfoBuilder.build();
        }
        else {
            readPaths = ImmutableList.of(path);
            acidInfo = Optional.empty();
        }

        // S3 Select pushdown works at the granularity of individual S3 objects,
        // therefore we must not split files when it is enabled.
        boolean splittable = getHeaderCount(schema) == 0 && getFooterCount(schema) == 0 && !s3SelectPushdownEnabled;

        // Bucketed partitions are fully loaded immediately since all files must be loaded to determine the file to bucket mapping
        if (tableBucketInfo.isPresent()) {
            ListenableFuture<?> lastResult = immediateFuture(null); // TODO document in addToQueue() that it is sufficient to hold on to last returned future
            for (Path readPath : readPaths) {
                lastResult = hiveSplitSource.addToQueue(getBucketedSplits(readPath, fs, splitFactory, tableBucketInfo.get(), bucketConversion, splittable, acidInfo));
            }
            return lastResult;
        }

        for (Path readPath : readPaths) {
            fileIterators.addLast(createInternalHiveSplitIterator(readPath, fs, splitFactory, splittable, acidInfo));
        }

        return COMPLETED_FUTURE;
    }

    private ListenableFuture<?> addSplitsToSource(InputSplit[] targetSplits, InternalHiveSplitFactory splitFactory)
            throws IOException
    {
        ListenableFuture<?> lastResult = COMPLETED_FUTURE;
        for (InputSplit inputSplit : targetSplits) {
            Optional<InternalHiveSplit> internalHiveSplit = splitFactory.createInternalHiveSplit((FileSplit) inputSplit);
            if (internalHiveSplit.isPresent()) {
                lastResult = hiveSplitSource.addToQueue(internalHiveSplit.get());
            }
            if (stopped) {
                return COMPLETED_FUTURE;
            }
        }
        return lastResult;
    }

    private static boolean shouldUseFileSplitsFromInputFormat(InputFormat<?, ?> inputFormat)
    {
        return Arrays.stream(inputFormat.getClass().getAnnotations())
                .map(Annotation::annotationType)
                .map(Class::getSimpleName)
                .anyMatch(name -> name.equals("UseFileSplitsFromInputFormat"));
    }

    private Iterator<InternalHiveSplit> createInternalHiveSplitIterator(Path path, FileSystem fileSystem, InternalHiveSplitFactory splitFactory, boolean splittable, Optional<AcidInfo> acidInfo)
    {
        return Streams.stream(new HiveFileIterator(table, path, fileSystem, directoryLister, namenodeStats, recursiveDirWalkerEnabled ? RECURSE : IGNORED, ignoreAbsentPartitions))
                .map(status -> splitFactory.createInternalHiveSplit(status, OptionalInt.empty(), splittable, acidInfo))
                .filter(Optional::isPresent)
                .map(Optional::get)
                .iterator();
    }

    private List<InternalHiveSplit> getBucketedSplits(Path path, FileSystem fileSystem, InternalHiveSplitFactory splitFactory, BucketSplitInfo bucketSplitInfo, Optional<BucketConversion> bucketConversion, boolean splittable, Optional<AcidInfo> acidInfo)
    {
        int readBucketCount = bucketSplitInfo.getReadBucketCount();
        int tableBucketCount = bucketSplitInfo.getTableBucketCount();
        int partitionBucketCount = bucketConversion.map(BucketConversion::getPartitionBucketCount).orElse(tableBucketCount);
        int bucketCount = max(readBucketCount, partitionBucketCount);

        // list all files in the partition
        List<LocatedFileStatus> files = new ArrayList<>(partitionBucketCount);
        try {
            Iterators.addAll(files, new HiveFileIterator(table, path, fileSystem, directoryLister, namenodeStats, FAIL, ignoreAbsentPartitions));
        }
        catch (NestedDirectoryNotAllowedException e) {
            // Fail here to be on the safe side. This seems to be the same as what Hive does
            throw new PrestoException(
                    HIVE_INVALID_BUCKET_FILES,
                    format("Hive table '%s' is corrupt. Found sub-directory in bucket directory for partition: %s",
                            table.getSchemaTableName(),
                            splitFactory.getPartitionName()));
        }

        // build mapping of file name to bucket
        ListMultimap<Integer, LocatedFileStatus> bucketFiles = ArrayListMultimap.create();
        for (LocatedFileStatus file : files) {
            String fileName = file.getPath().getName();
            OptionalInt bucket = getBucketNumber(fileName);
            if (bucket.isPresent()) {
                bucketFiles.put(bucket.getAsInt(), file);
                continue;
            }

            // legacy mode requires exactly one file per bucket
            if (files.size() != partitionBucketCount) {
                throw new PrestoException(HIVE_INVALID_BUCKET_FILES, format(
                        "Hive table '%s' is corrupt. File '%s' does not match the standard naming pattern, and the number " +
                                "of files in the directory (%s) does not match the declared bucket count (%s) for partition: %s",
                        table.getSchemaTableName(),
                        fileName,
                        files.size(),
                        partitionBucketCount,
                        splitFactory.getPartitionName()));
            }

            // sort FileStatus objects per `org.apache.hadoop.hive.ql.metadata.Table#getSortedPaths()`
            files.sort(null);

            // use position in sorted list as the bucket number
            bucketFiles.clear();
            for (int i = 0; i < files.size(); i++) {
                bucketFiles.put(i, files.get(i));
            }
            break;
        }

        // convert files internal splits
        List<InternalHiveSplit> splitList = new ArrayList<>();
        for (int bucketNumber = 0; bucketNumber < bucketCount; bucketNumber++) {
            // Physical bucket #. This determine file name. It also determines the order of splits in the result.
            int partitionBucketNumber = bucketNumber % partitionBucketCount;
            // Logical bucket #. Each logical bucket corresponds to a "bucket" from engine's perspective.
            int readBucketNumber = bucketNumber % readBucketCount;

            boolean containsEligibleTableBucket = false;
            boolean containsIneligibleTableBucket = false;
            for (int tableBucketNumber = bucketNumber % tableBucketCount; tableBucketNumber < tableBucketCount; tableBucketNumber += bucketCount) {
                // table bucket number: this is used for evaluating "$bucket" filters.
                if (bucketSplitInfo.isTableBucketEnabled(tableBucketNumber)) {
                    containsEligibleTableBucket = true;
                }
                else {
                    containsIneligibleTableBucket = true;
                }
            }

            if (containsEligibleTableBucket && containsIneligibleTableBucket) {
                throw new PrestoException(
                        NOT_SUPPORTED,
                        "The bucket filter cannot be satisfied. There are restrictions on the bucket filter when all the following is true: " +
                                "1. a table has a different buckets count as at least one of its partitions that is read in this query; " +
                                "2. the table has a different but compatible bucket number with another table in the query; " +
                                "3. some buckets of the table is filtered out from the query, most likely using a filter on \"$bucket\". " +
                                "(table name: " + table.getTableName() + ", table bucket count: " + tableBucketCount + ", " +
                                "partition bucket count: " + partitionBucketCount + ", effective reading bucket count: " + readBucketCount + ")");
            }
            if (containsEligibleTableBucket) {
                for (LocatedFileStatus file : bucketFiles.get(partitionBucketNumber)) {
                    // OrcDeletedRows will load only delete delta files matching current bucket id,
                    // so we can pass all delete delta locations here, without filtering.
                    splitFactory.createInternalHiveSplit(file, OptionalInt.of(readBucketNumber), splittable, acidInfo)
                            .ifPresent(splitList::add);
                }
            }
        }
        return splitList;
    }

    @VisibleForTesting
    static OptionalInt getBucketNumber(String name)
    {
        for (Pattern pattern : BUCKET_PATTERNS) {
            Matcher matcher = pattern.matcher(name);
            if (matcher.matches()) {
                return OptionalInt.of(parseInt(matcher.group(1)));
            }
        }
        return OptionalInt.empty();
    }

    public static boolean hasAttemptId(String bucketFilename)
    {
        Matcher matcher = BUCKET_WITH_OPTIONAL_ATTEMPT_ID_PATTERN.matcher(bucketFilename);
        return matcher.matches() && matcher.group(2) != null;
    }

    private static List<Path> getTargetPathsFromSymlink(FileSystem fileSystem, Path symlinkDir)
    {
        try {
            FileStatus[] symlinks = fileSystem.listStatus(symlinkDir, HIDDEN_FILES_PATH_FILTER);
            List<Path> targets = new ArrayList<>();

            for (FileStatus symlink : symlinks) {
                try (BufferedReader reader = new BufferedReader(new InputStreamReader(fileSystem.open(symlink.getPath()), StandardCharsets.UTF_8))) {
                    CharStreams.readLines(reader).stream()

~~~

#### 4. bash

~~~
cd /testbed/presto-hive/src/test/java/io/prestosql/plugin/hive; sed -n 14,240p TestBackgroundHiveSplitLoader.java; echo ------; sed -n 415,1007p TestBackgroundHiveSplitLoader.java
~~~

**Result 4**

~~~
exit code 0, 0.1s
package io.prestosql.plugin.hive;

import com.google.common.collect.AbstractIterator;
import com.google.common.collect.ImmutableList;
import com.google.common.collect.ImmutableMap;
import com.google.common.collect.ImmutableSet;
import io.airlift.stats.CounterStat;
import io.airlift.units.DataSize;
import io.airlift.units.Duration;
import io.prestosql.plugin.hive.HiveColumnHandle.ColumnType;
import io.prestosql.plugin.hive.authentication.NoHdfsAuthentication;
import io.prestosql.plugin.hive.metastore.Column;
import io.prestosql.plugin.hive.metastore.StorageFormat;
import io.prestosql.plugin.hive.metastore.Table;
import io.prestosql.plugin.hive.util.HiveBucketing.HiveBucketFilter;
import io.prestosql.spi.PrestoException;
import io.prestosql.spi.connector.ConnectorSession;
import io.prestosql.spi.connector.SchemaTableName;
import io.prestosql.spi.predicate.Domain;
import io.prestosql.spi.predicate.TupleDomain;
import org.apache.hadoop.conf.Configuration;
import org.apache.hadoop.fs.BlockLocation;
import org.apache.hadoop.fs.FSDataInputStream;
import org.apache.hadoop.fs.FSDataOutputStream;
import org.apache.hadoop.fs.FileStatus;
import org.apache.hadoop.fs.FileSystem;
import org.apache.hadoop.fs.LocatedFileStatus;
import org.apache.hadoop.fs.Path;
import org.apache.hadoop.fs.RemoteIterator;
import org.apache.hadoop.fs.permission.FsPermission;
import org.apache.hadoop.hive.common.ValidReaderWriteIdList;
import org.apache.hadoop.hive.common.ValidWriteIdList;
import org.apache.hadoop.hive.metastore.TableType;
import org.apache.hadoop.util.Progressable;
import org.testng.annotations.DataProvider;
import org.testng.annotations.Test;

import java.io.File;
import java.io.IOException;
import java.net.URI;
import java.nio.file.Files;
import java.nio.file.Paths;
import java.util.ArrayList;
import java.util.Iterator;
import java.util.List;
import java.util.Map;
import java.util.Optional;
import java.util.OptionalInt;
import java.util.concurrent.CountDownLatch;
import java.util.concurrent.ExecutorService;
import java.util.concurrent.Future;
import java.util.concurrent.TimeUnit;
import java.util.concurrent.atomic.AtomicBoolean;

import static com.google.common.base.Preconditions.checkState;
import static com.google.common.collect.ImmutableList.toImmutableList;
import static com.google.common.io.MoreFiles.deleteRecursively;
import static com.google.common.io.RecursiveDeleteOption.ALLOW_INSECURE;
import static com.google.common.util.concurrent.MoreExecutors.directExecutor;
import static io.airlift.concurrent.Threads.daemonThreadsNamed;
import static io.airlift.slice.Slices.utf8Slice;
import static io.airlift.units.DataSize.Unit.GIGABYTE;
import static io.airlift.units.DataSize.Unit.MEGABYTE;
import static io.prestosql.plugin.hive.BackgroundHiveSplitLoader.BucketSplitInfo.createBucketSplitInfo;
import static io.prestosql.plugin.hive.BackgroundHiveSplitLoader.getBucketNumber;
import static io.prestosql.plugin.hive.BackgroundHiveSplitLoader.hasAttemptId;
import static io.prestosql.plugin.hive.HiveColumnHandle.createBaseColumn;
import static io.prestosql.plugin.hive.HiveColumnHandle.pathColumnHandle;
import static io.prestosql.plugin.hive.HiveStorageFormat.CSV;
import static io.prestosql.plugin.hive.HiveTestUtils.HDFS_ENVIRONMENT;
import static io.prestosql.plugin.hive.HiveTestUtils.SESSION;
import static io.prestosql.plugin.hive.HiveTestUtils.TYPE_MANAGER;
import static io.prestosql.plugin.hive.HiveTestUtils.getHiveSession;
import static io.prestosql.plugin.hive.HiveType.HIVE_INT;
import static io.prestosql.plugin.hive.HiveType.HIVE_STRING;
import static io.prestosql.plugin.hive.util.HiveBucketing.BucketingVersion.BUCKETING_V1;
import static io.prestosql.plugin.hive.util.HiveUtil.getRegularColumnHandles;
import static io.prestosql.spi.StandardErrorCode.NOT_SUPPORTED;
import static io.prestosql.spi.connector.NotPartitionedPartitionHandle.NOT_PARTITIONED;
import static io.prestosql.spi.predicate.TupleDomain.withColumnDomains;
import static io.prestosql.spi.type.IntegerType.INTEGER;
import static io.prestosql.spi.type.VarcharType.VARCHAR;
import static java.lang.String.format;
import static java.nio.charset.StandardCharsets.UTF_8;
import static java.util.concurrent.Executors.newCachedThreadPool;
import static org.assertj.core.api.Assertions.assertThatThrownBy;
import static org.testng.Assert.assertEquals;
import static org.testng.Assert.assertFalse;
import static org.testng.Assert.assertThrows;
import static org.testng.Assert.assertTrue;

public class TestBackgroundHiveSplitLoader
{
    private static final int BUCKET_COUNT = 2;

    private static final String SAMPLE_PATH = "hdfs://VOL1:9000/db_name/table_name/000000_0";
    private static final String SAMPLE_PATH_FILTERED = "hdfs://VOL1:9000/db_name/table_name/000000_1";

    private static final Path RETURNED_PATH = new Path(SAMPLE_PATH);
    private static final Path FILTERED_PATH = new Path(SAMPLE_PATH_FILTERED);

    private static final ExecutorService EXECUTOR = newCachedThreadPool(daemonThreadsNamed("test-%s"));

    private static final TupleDomain<HiveColumnHandle> RETURNED_PATH_DOMAIN = withColumnDomains(
            ImmutableMap.of(
                    pathColumnHandle(),
                    Domain.singleValue(VARCHAR, utf8Slice(RETURNED_PATH.toString()))));

    private static final List<LocatedFileStatus> TEST_FILES = ImmutableList.of(
            locatedFileStatus(RETURNED_PATH),
            locatedFileStatus(FILTERED_PATH));

    private static final List<Column> PARTITION_COLUMNS = ImmutableList.of(
            new Column("partitionColumn", HIVE_INT, Optional.empty()));
    private static final List<HiveColumnHandle> BUCKET_COLUMN_HANDLES = ImmutableList.of(
            createBaseColumn("col1", 0, HIVE_INT, INTEGER, ColumnType.REGULAR, Optional.empty()));

    private static final Optional<HiveBucketProperty> BUCKET_PROPERTY = Optional.of(
            new HiveBucketProperty(ImmutableList.of("col1"), BUCKETING_V1, BUCKET_COUNT, ImmutableList.of
...[16355 characters omitted]...
(
                SIMPLE_TABLE,
                hivePartitionMetadatas,
                TupleDomain.none(),
                TupleDomain::all,
                TYPE_MANAGER,
                Optional.empty(),
                connectorSession,
                new TestingHdfsEnvironment(files),
                new NamenodeStats(),
                directoryLister,
                EXECUTOR,
                2,
                false,
                false,
                Optional.empty());
    }

    private static BackgroundHiveSplitLoader backgroundHiveSplitLoaderOfflinePartitions()
    {
        ConnectorSession connectorSession = getHiveSession(new HiveConfig()
                .setMaxSplitSize(DataSize.of(1, GIGABYTE)));

        return new BackgroundHiveSplitLoader(
                SIMPLE_TABLE,
                createPartitionMetadataWithOfflinePartitions(),
                TupleDomain.all(),
                TupleDomain::all,
                TYPE_MANAGER,
                createBucketSplitInfo(Optional.empty(), Optional.empty()),
                connectorSession,
                new TestingHdfsEnvironment(TEST_FILES),
                new NamenodeStats(),
                new CachingDirectoryLister(new HiveConfig()),
                directExecutor(),
                2,
                false,
                false,
                Optional.empty());
    }

    private static Iterable<HivePartitionMetadata> createPartitionMetadataWithOfflinePartitions()
            throws RuntimeException
    {
        return () -> new AbstractIterator<>()
        {
            // This iterator is crafted to return a valid partition for the first calls to
            // hasNext() and next(), and then it should throw for the second call to hasNext()
            private int position = -1;

            @Override
            protected HivePartitionMetadata computeNext()
            {
                position++;
                switch (position) {
                    case 0:
                        return new HivePartitionMetadata(
                                new HivePartition(new SchemaTableName("testSchema", "table_name")),
                                Optional.empty(),
                                TableToPartitionMapping.empty());
                    case 1:
                        throw new RuntimeException("OFFLINE");
                    default:
                        return endOfData();
                }
            }
        };
    }

    private static HiveSplitSource hiveSplitSource(HiveSplitLoader hiveSplitLoader)
    {
        return HiveSplitSource.allAtOnce(
                SESSION,
                SIMPLE_TABLE.getDatabaseName(),
                SIMPLE_TABLE.getTableName(),
                1,
                1,
                DataSize.of(32, MEGABYTE),
                Integer.MAX_VALUE,
                hiveSplitLoader,
                EXECUTOR,
                new CounterStat());
    }

    private static Table table(
            List<Column> partitionColumns,
            Optional<HiveBucketProperty> bucketProperty,
            ImmutableMap<String, String> tableParameters)
    {
        return table(partitionColumns,
                bucketProperty,
                tableParameters,
                StorageFormat.create(
                        "com.facebook.hive.orc.OrcSerde",
                        "org.apache.hadoop.hive.ql.io.RCFileInputFormat",
                        "org.apache.hadoop.hive.ql.io.RCFileInputFormat"));
    }

    private static Table table(
            String location,
            List<Column> partitionColumns,
            Optional<HiveBucketProperty> bucketProperty,
            ImmutableMap<String, String> tableParameters)
    {
        return table(location,
                partitionColumns,
                bucketProperty,
                tableParameters,
                StorageFormat.create(
                        "com.facebook.hive.orc.OrcSerde",
                        "org.apache.hadoop.hive.ql.io.RCFileInputFormat",
                        "org.apache.hadoop.hive.ql.io.RCFileInputFormat"));
    }

    private static Table table(
            List<Column> partitionColumns,
            Optional<HiveBucketProperty> bucketProperty,
            Map<String, String> tableParameters,
            StorageFormat storageFormat)
    {
        return table("hdfs://VOL1:9000/db_name/table_name",
                partitionColumns,
                bucketProperty,
                tableParameters,
                storageFormat);
    }

    private static Table table(
            String location,
            List<Column> partitionColumns,
            Optional<HiveBucketProperty> bucketProperty,
            Map<String, String> tableParameters,
            StorageFormat storageFormat)
    {
        Table.Builder tableBuilder = Table.builder();
        tableBuilder.getStorageBuilder()
                .setStorageFormat(storageFormat)
                .setLocation(location)
                .setSkewed(false)
                .setBucketProperty(bucketProperty);

        return tableBuilder
                .setDatabaseName("test_dbname")
                .setOwner("testOwner")
                .setTableName("test_table")
                .setTableType(TableType.MANAGED_TABLE.toString())
                .setDataColumns(ImmutableList.of(new Column("col1", HIVE_STRING, Optional.empty())))
                .setParameters(tableParameters)
                .setPartitionColumns(partitionColumns)
                .build();
    }

    private static LocatedFileStatus locatedFileStatus(Path path)
    {
        return locatedFileStatus(path, 0);
    }

    private static LocatedFileStatus locatedFileStatus(Path path, long fileLength)
    {
        return new LocatedFileStatus(
                fileLength,
                false,
                0,
                0L,
                0L,
                0L,
                null,
                null,
                null,
                null,
                path,
                new BlockLocation[] {new BlockLocation(new String[1], new String[] {"localhost"}, 0, fileLength)});
    }

    private static LocatedFileStatus locatedFileStatusWithNoBlocks(Path path)
    {
        return new LocatedFileStatus(
                0L,
                false,
                0,
                0L,
                0L,
                0L,
                null,
                null,
                null,
                null,
                path,
                new BlockLocation[] {});
    }

    public static class TestingHdfsEnvironment
            extends HdfsEnvironment
    {
        private final List<LocatedFileStatus> files;

        public TestingHdfsEnvironment(List<LocatedFileStatus> files)
        {
            super(
                    new HiveHdfsConfiguration(
                            new HdfsConfigurationInitializer(new HdfsConfig()),
                            ImmutableSet.of()),
                    new HdfsConfig(),
                    new NoHdfsAuthentication());
            this.files = ImmutableList.copyOf(files);
        }

        @Override
        public FileSystem getFileSystem(String user, Path path, Configuration configuration)
        {
            return new TestingHdfsFileSystem(files);
        }
    }

    private static class TestingHdfsFileSystem
            extends FileSystem
    {
        private final List<LocatedFileStatus> files;

        public TestingHdfsFileSystem(List<LocatedFileStatus> files)
        {
            this.files = ImmutableList.copyOf(files);
        }

        @Override
        public boolean delete(Path f, boolean recursive)
        {
            throw new UnsupportedOperationException();
        }

        @Override
        public boolean rename(Path src, Path dst)
        {
            throw new UnsupportedOperationException();
        }

        @Override
        public void setWorkingDirectory(Path dir)
        {
            throw new UnsupportedOperationException();
        }

        @Override
        public FileStatus[] listStatus(Path f)
        {
            throw new UnsupportedOperationException();
        }

        @Override
        public RemoteIterator<LocatedFileStatus> listLocatedStatus(Path f)
        {
            return new RemoteIterator<>()
            {
                private final Iterator<LocatedFileStatus> iterator = files.iterator();

                @Override
                public boolean hasNext()
                {
                    return iterator.hasNext();
                }

                @Override
                public LocatedFileStatus next()
                {
                    return iterator.next();
                }
            };
        }

        @Override
        public FSDataOutputStream create(
                Path f,
                FsPermission permission,
                boolean overwrite,
                int bufferSize,
                short replication,
                long blockSize,
                Progressable progress)
        {
            throw new UnsupportedOperationException();
        }

        @Override
        public boolean mkdirs(Path f, FsPermission permission)
        {
            throw new UnsupportedOperationException();
        }

        @Override
        public FSDataOutputStream append(Path f, int bufferSize, Progressable progress)
        {
            throw new UnsupportedOperationException();
        }

        @Override
        public FSDataInputStream open(Path f, int bufferSize)
        {
            throw new UnsupportedOperationException();
        }

        @Override
        public FileStatus getFileStatus(Path f)
        {
            throw new UnsupportedOperationException();
        }

        @Override
        public Path getWorkingDirectory()
        {
            throw new UnsupportedOperationException();
        }

        @Override
        public URI getUri()
        {
            throw new UnsupportedOperationException();
        }
    }
}

~~~

#### 5. bash

~~~
cd /testbed; grep -rn "is corrupt\|does not match the declared bucket count" --include=*.java --include=*.rst . | head -20; git log --oneline -S"getBucketedSplits" | cat; git log -3 --stat a747d67557 | head -60; grep -rln "bucket" presto-product-tests/src/main/java/io/prestosql/tests/hive | head -20; ls ~/.m2/repository/io/prestosql 2>/dev/null | head -60; ls presto-hive/target presto-main/target 2>/dev/null | head
~~~

**Result 5**

~~~
exit code 0, 7.3s
./presto-main/src/main/java/io/prestosql/operator/SortedPositionLinks.java:92:                checkState(positionLinks.putIfAbsent(from, links) == null, "sorted links is corrupted");
./presto-raptor-legacy/src/main/java/io/prestosql/plugin/raptor/legacy/storage/ShardRecoveryManager.java:216:            quarantineFile(shardUuid, storageFile, "Local file is corrupt.");
./presto-raptor-legacy/src/main/java/io/prestosql/plugin/raptor/legacy/storage/ShardRecoveryManager.java:267:            quarantineFile(shardUuid, storageFile, "Local file is corrupt after recovery.");
./presto-raptor-legacy/src/main/java/io/prestosql/plugin/raptor/legacy/storage/ShardRecoveryManager.java:268:            throw new PrestoException(RAPTOR_BACKUP_CORRUPTION, "Backup is corrupt after read: " + shardUuid);
./presto-raptor-legacy/src/main/java/io/prestosql/plugin/raptor/legacy/backup/BackupManager.java:127:                    log.error("Backup is corrupt after write. Quarantining local file: %s", quarantineBase);
./presto-raptor-legacy/src/main/java/io/prestosql/plugin/raptor/legacy/backup/BackupManager.java:132:                    throw new PrestoException(RAPTOR_BACKUP_CORRUPTION, "Backup is corrupt after write: " + uuid);
./presto-raptor-legacy/src/main/java/io/prestosql/plugin/raptor/legacy/util/SyncingFileSystem.java:90:                    throw new IOException("File is corrupt after write");
./presto-raptor-legacy/src/test/java/io/prestosql/plugin/raptor/legacy/storage/TestShardRecovery.java:232:            assertEquals(e.getMessage(), "Backup is corrupt after read: " + shardUuid);
./presto-raptor-legacy/src/test/java/io/prestosql/plugin/raptor/legacy/backup/TestBackupManager.java:149:            assertEquals(e.getMessage(), "Backup is corrupt after write: " + CORRUPTION_UUID);
./presto-kafka/src/main/java/io/prestosql/plugin/kafka/KafkaInternalFieldDescription.java:53:    MESSAGE_CORRUPT_FIELD("_message_corrupt", BooleanType.BOOLEAN, "Message data is corrupt"),
./presto-kafka/src/main/java/io/prestosql/plugin/kafka/KafkaInternalFieldDescription.java:68:    KEY_CORRUPT_FIELD("_key_corrupt", BooleanType.BOOLEAN, "Key data is corrupt"),
./presto-docs/src/main/sphinx/connector/kafka-tutorial.rst:158:     _key_corrupt      | boolean |       | Key data is corrupt
./presto-docs/src/main/sphinx/connector/kafka-tutorial.rst:161:     _message_corrupt  | boolean |       | Message data is corrupt
./presto-docs/src/main/sphinx/connector/kafka-tutorial.rst:232:     _key_corrupt      | boolean |       | Key data is corrupt
./presto-docs/src/main/sphinx/connector/kafka-tutorial.rst:235:     _message_corrupt  | boolean |       | Message data is corrupt
./presto-docs/src/main/sphinx/connector/kafka-tutorial.rst:355:     _key_corrupt      | boolean |       | Key data is corrupt
./presto-docs/src/main/sphinx/connector/kafka-tutorial.rst:358:     _message_corrupt  | boolean |       | Message data is corrupt
./presto-hive/src/main/java/io/prestosql/plugin/hive/BackgroundHiveSplitLoader.java:559:                    format("Hive table '%s' is corrupt. Found sub-directory in bucket directory for partition: %s",
./presto-hive/src/main/java/io/prestosql/plugin/hive/BackgroundHiveSplitLoader.java:577:                        "Hive table '%s' is corrupt. File '%s' does not match the standard naming pattern, and the number " +
./presto-hive/src/main/java/io/prestosql/plugin/hive/BackgroundHiveSplitLoader.java:578:                                "of files in the directory (%s) does not match the declared bucket count (%s) for partition: %s",
a7969ebf93 Simplify Hive split generation for bucketed partitions
commit a747d67557a18a1755c33563ceadb68078e126b2
Author: [author removed]
Date:   Thu Apr 16 15:17:12 2020 -0700

    Generate multiple splits for Hive buckets

 .../plugin/hive/BackgroundHiveSplitLoader.java          | 16 ++++++++--------
 .../plugin/hive/util/InternalHiveSplitFactory.java      | 12 +-----------
 .../plugin/hive/TestBackgroundHiveSplitLoader.java      | 17 +++++++++++++++++
 3 files changed, 26 insertions(+), 19 deletions(-)

commit e6e4170b2d091b65e42a588ee3e2ea0ada8f8a95
Author: [author removed]
Date:   Fri Apr 24 23:13:07 2020 +0200

    Add project-off rule for RowNumberNode

 .../io/prestosql/sql/planner/PlanOptimizers.java   |   2 +
 .../iterative/rule/PruneRowNumberColumns.java      |  61 ++++++++
 .../iterative/rule/TestPruneRowNumberColumns.java  | 154 +++++++++++++++++++++
 .../planner/iterative/rule/test/PlanBuilder.java   |   7 +-
 4 files changed, 223 insertions(+), 1 deletion(-)

commit 1cbc72c87eb0bdff40cb9cabdf40f2a27411eaea
Author: [author removed]
Date:   Fri Apr 24 21:48:17 2020 +0200

    Remove unused RowNumberNode from plan

 .../sql/planner/optimizations/PruneUnreferencedOutputs.java      | 9 +++++++++
 1 file changed, 9 insertions(+)
presto-product-tests/src/main/java/io/prestosql/tests/hive/TestHiveBasicTableStatistics.java
presto-product-tests/src/main/java/io/prestosql/tests/hive/TestHiveBucketedTables.java
presto-product-tests/src/main/java/io/prestosql/tests/hive/BucketingType.java
presto-product-tests/src/main/java/io/prestosql/tests/hive/TestHiveTransactionalTable.java
hadoop
presto-maven-plugin
tpch
presto-main/target:
classes
generated-sources
generated-test-sources
maven-status
surefire-reports
test-classes

~~~

#### 6. bash

~~~
cd /testbed/presto-hive/src; sed -n 132,137p test/java/io/prestosql/plugin/hive/TestBackgroundHiveSplitLoader.java; sed -n 196,240p test/java/io/prestosql/plugin/hive/TestBackgroundHiveSplitLoader.java; echo ------; sed -n 415,435p test/java/io/prestosql/plugin/hive/TestBackgroundHiveSplitLoader.java;  sed -n 500,700p test/java/io/prestosql/plugin/hive/TestBackgroundHiveSplitLoader.java
~~~

**Result 6**

~~~
exit code 0, 0.2s
            new HiveBucketProperty(ImmutableList.of("col1"), BUCKETING_V1, BUCKET_COUNT, ImmutableList.of()));

    private static final Table SIMPLE_TABLE = table(ImmutableList.of(), Optional.empty(), ImmutableMap.of());
    private static final Table PARTITIONED_TABLE = table(PARTITION_COLUMNS, BUCKET_PROPERTY, ImmutableMap.of());

    @Test
    }

    @Test
    public void testPathFilterOneBucketMatchPartitionedTable()
            throws Exception
    {
        BackgroundHiveSplitLoader backgroundHiveSplitLoader = backgroundHiveSplitLoader(
                TEST_FILES,
                RETURNED_PATH_DOMAIN,
                Optional.of(new HiveBucketFilter(ImmutableSet.of(0, 1))),
                PARTITIONED_TABLE,
                Optional.of(new HiveBucketHandle(BUCKET_COLUMN_HANDLES, BUCKETING_V1, BUCKET_COUNT, BUCKET_COUNT)));

        HiveSplitSource hiveSplitSource = hiveSplitSource(backgroundHiveSplitLoader);
        backgroundHiveSplitLoader.start(hiveSplitSource);
        List<String> paths = drain(hiveSplitSource);
        assertEquals(paths.size(), 1);
        assertEquals(paths.get(0), RETURNED_PATH.toString());
    }

    @Test
    public void testPathFilterBucketedPartitionedTable()
            throws Exception
    {
        BackgroundHiveSplitLoader backgroundHiveSplitLoader = backgroundHiveSplitLoader(
                TEST_FILES,
                RETURNED_PATH_DOMAIN,
                Optional.empty(),
                PARTITIONED_TABLE,
                Optional.of(
                        new HiveBucketHandle(
                                getRegularColumnHandles(PARTITIONED_TABLE, TYPE_MANAGER),
                                BUCKETING_V1,
                                BUCKET_COUNT,
                                BUCKET_COUNT)));

        HiveSplitSource hiveSplitSource = hiveSplitSource(backgroundHiveSplitLoader);
        backgroundHiveSplitLoader.start(hiveSplitSource);
        List<String> paths = drain(hiveSplitSource);
        assertEquals(paths.size(), 1);
        assertEquals(paths.get(0), RETURNED_PATH.toString());
    }

    @Test
    public void testEmptyFileWithNoBlocks()
------
        };
    }

    @Test
    public void testMultipleSplitsPerBucket()
            throws Exception
    {
        BackgroundHiveSplitLoader backgroundHiveSplitLoader = backgroundHiveSplitLoader(
                ImmutableList.of(locatedFileStatus(new Path(SAMPLE_PATH), DataSize.of(1, GIGABYTE).toBytes())),
                TupleDomain.all(),
                Optional.empty(),
                SIMPLE_TABLE,
                Optional.of(new HiveBucketHandle(BUCKET_COLUMN_HANDLES, BUCKETING_V1, BUCKET_COUNT, BUCKET_COUNT)));

        HiveSplitSource hiveSplitSource = hiveSplitSource(backgroundHiveSplitLoader);
        backgroundHiveSplitLoader.start(hiveSplitSource);

        assertEquals(drainSplits(hiveSplitSource).size(), 17);
    }

    @Test
            File file = new File(path);
            assertTrue(file.getParentFile().exists() || file.getParentFile().mkdirs(), "Failed creating directory " + file.getParentFile());
            createOrcAcidFile(file);
        }
        Files.write(Paths.get(originalFile), "test".getBytes(UTF_8));

        // ValidWriteIdsList is of format <currentTxn>$<schema>.<table>:<highWatermark>:<minOpenWriteId>::<AbortedTxns>
        // This writeId list has high watermark transaction=3
        ValidReaderWriteIdList validWriteIdsList = new ValidReaderWriteIdList(format("4$%s.%s:3:9223372036854775807::", table.getDatabaseName(), table.getTableName()));

        BackgroundHiveSplitLoader backgroundHiveSplitLoader = backgroundHiveSplitLoader(
                HDFS_ENVIRONMENT,
                TupleDomain.all(),
                Optional.empty(),
                table,
                Optional.empty(),
                Optional.of(validWriteIdsList));

        HiveSplitSource hiveSplitSource = hiveSplitSource(backgroundHiveSplitLoader);
        backgroundHiveSplitLoader.start(hiveSplitSource);
        assertThatThrownBy(() -> drain(hiveSplitSource))
                .isInstanceOfSatisfying(PrestoException.class, e -> assertEquals(NOT_SUPPORTED.toErrorCode(), e.getErrorCode()))
                .hasMessage("Original non-ACID files in transactional tables are not supported");

        deleteRecursively(tablePath, ALLOW_INSECURE);
    }

    @Test
    public void testHive2VersionedFullAcidTableFails()
            throws Exception
    {
        java.nio.file.Path tablePath = Files.createTempDirectory("TestBackgroundHiveSplitLoader");
        Table table = table(
                tablePath.toString(),
                ImmutableList.of(),
                Optional.empty(),
                ImmutableMap.of("transactional", "true"));

        List<String> filePaths = ImmutableList.of(
                tablePath + "/000000_1", // _orc_acid_version does not exist so it's assumed to be "ORC ACID version 0"
                tablePath + "/delta_0000002_0000002_0000/bucket_00000");

        for (String path : filePaths) {
            File file = new File(path);
            assertTrue(file.getParentFile().exists() || file.getParentFile().mkdirs(), "Failed creating directory " + file.getParentFile());
            createOrcAcidFile(file);
        }

        // ValidWriteIdsList is of format <currentTxn>$<schema>.<table>:<highWatermark>:<minOpenWriteId>::<AbortedTxns>
        // This writeId list has high watermark transaction=3
        ValidReaderWriteIdList validWriteIdsList = new ValidReaderWriteIdList(format("4$%s.%s:3:9223372036854775807::", table.getDatabaseName(), table.getTableName()));

        BackgroundHiveSplitLoader backgroundHiveSplitLoader = backgroundHiveSplitLoader(
                HDFS_ENVIRONMENT,
                TupleDomain.all(),
                Optional.empty(),
                table,
                Optional.empty(),
                Optional.of(validWriteIdsList));

        HiveSplitSource hiveSplitSource = hiveSplitSource(backgroundHiveSplitLoader);
        backgroundHiveSplitLoader.start(hiveSplitSource);
        assertThatThrownBy(() -> drain(hiveSplitSource))
                .isInstanceOfSatisfying(PrestoException.class, e -> assertEquals(NOT_SUPPORTED.toErrorCode(), e.getErrorCode()))
                .hasMessage("Hive transactional tables are supported with Hive 3.0 and only after a major compaction has been run");

        deleteRecursively(tablePath, ALLOW_INSECURE);
    }

    private static void createOrcAcidFile(File file)
            throws IOException
    {
        if (file.getName().equals("_orc_acid_version")) {
            Files.write(file.toPath(), "2".getBytes(UTF_8));
            return;
        }
        checkState(file.createNewFile(), "Failed to create file %s", file);
    }

    private static List<String> drain(HiveSplitSource source)
            throws Exception
    {
        return drainSplits(source).stream()
                .map(HiveSplit::getPath)
                .collect(toImmutableList());
    }

    private static List<HiveSplit> drainSplits(HiveSplitSource source)
            throws Exception
    {
        ImmutableList.Builder<HiveSplit> splits = ImmutableList.builder();
        while (!source.isFinished()) {
            source.getNextBatch(NOT_PARTITIONED, 100).get()
                    .getSplits().stream()
                    .map(HiveSplit.class::cast)
                    .forEach(splits::add);
        }
        return splits.build();
    }

    private static BackgroundHiveSplitLoader backgroundHiveSplitLoader(
            List<LocatedFileStatus> files,
            TupleDomain<HiveColumnHandle> tupleDomain)
    {
        return backgroundHiveSplitLoader(
                files,
                tupleDomain,
                Optional.empty(),
                SIMPLE_TABLE,
                Optional.empty());
    }

    private static BackgroundHiveSplitLoader backgroundHiveSplitLoader(
            List<LocatedFileStatus> files,
            TupleDomain<HiveColumnHandle> compactEffectivePredicate,
            Optional<HiveBucketFilter> hiveBucketFilter,
            Table table,
            Optional<HiveBucketHandle> bucketHandle)
    {
        return backgroundHiveSplitLoader(
                files,
                compactEffectivePredicate,
                hiveBucketFilter,
                table,
                bucketHandle,
                Optional.empty());
    }

    private static BackgroundHiveSplitLoader backgroundHiveSplitLoader(
            List<LocatedFileStatus> files,
            TupleDomain<HiveColumnHandle> compactEffectivePredicate,
            Optional<HiveBucketFilter> hiveBucketFilter,
            Table table,
            Optional<HiveBucketHandle> bucketHandle,
            Optional<ValidWriteIdList> validWriteIds)
    {
        return backgroundHiveSplitLoader(
                new TestingHdfsEnvironment(files),
                compactEffectivePredicate,
                hiveBucketFilter,
                table,
                bucketHandle,
                validWriteIds);
    }

    private static BackgroundHiveSplitLoader backgroundHiveSplitLoader(
            HdfsEnvironment hdfsEnvironment,
            TupleDomain<HiveColumnHandle> compactEffectivePredicate,
            Optional<HiveBucketFilter> hiveBucketFilter,
            Table table,
            Optional<HiveBucketHandle> bucketHandle,
            Optional<ValidWriteIdList> validWriteIds)
    {
        List<HivePartitionMetadata> hivePartitionMetadatas =
                ImmutableList.of(
                        new HivePartitionMetadata(
                                new HivePartition(new SchemaTableName("testSchema", "table_name")),
                                Optional.empty(),
                                TableToPartitionMapping.empty()));

        return new BackgroundHiveSplitLoader(
                table,
                hivePartitionMetadatas,
                compactEffectivePredicate,
                TupleDomain::all,
                TYPE_MANAGER,
                createBucketSplitInfo(bucketHandle, hiveBucketFilter),
                SESSION,
                hdfsEnvironment,
                new NamenodeStats(),
                new CachingDirectoryLister(new HiveConfig()),
                EXECUTOR,
                2,
                false,
                false,
                validWriteIds);
    }

    private static BackgroundHiveSplitLoader backgroundHiveSplitLoader(List<LocatedFileStatus> files, DirectoryLister directoryLister)
    {
        List<HivePartitionMetadata> hivePartitionMetadatas = ImmutableList.of(
                new HivePartitionMetadata(
                        new HivePartition(new SchemaTableName("testSchema", "table_name")),
                        Optional.empty(),
                        TableToPartitionMapping.empty()));

        ConnectorSession connectorSession = getHiveSession(new HiveConfig()
                .setMaxSplitSize(DataSize.of(1, GIGABYTE)));

        return new BackgroundHiveSplitLoader(
                SIMPLE_TABLE,
                hivePartitionMetadatas,
                TupleDomain.none(),
                TupleDomain::all,
                TYPE_MANAGER,
                Optional.empty(),
                connectorSession,
                new TestingHdfsEnvironment(files),
                new NamenodeStats(),
                directoryLister,
                EXECUTOR,

~~~

#### 7. bash

~~~
cd /testbed; grep -n -i "bucket" presto-hive/src/main/java/io/prestosql/plugin/hive/HiveSplitManager.java; grep -rn "new HiveBucketHandle(\|ReadBucketCount()" --include=*.java presto-hive/src/main; grep -rn "assertPrestoExceptionThrownBy\|hasErrorCode" --include=*.java . | head -5; grep -n "getPartitionName" -A4 presto-hive/src/main/java/io/prestosql/plugin/hive/util/InternalHiveSplitFactory.java; grep -n "_[0-9]\|INSERT INTO\|void test" presto-product-tests/src/main/java/io/prestosql/tests/hive/TestHiveBucketedTables.java; grep -rln "bucket_count\|bucketed_by" --include=*.java presto-hive/src/test | head
~~~

**Result 7**

~~~
exit code 0, 0.3s
29:import io.prestosql.plugin.hive.util.HiveBucketing.HiveBucketFilter;
65:import static io.prestosql.plugin.hive.BackgroundHiveSplitLoader.BucketSplitInfo.createBucketSplitInfo;
220:        // get buckets from first partition (arbitrary)
221:        Optional<HiveBucketFilter> bucketFilter = hiveTable.getBucketFilter();
223:        // validate bucket bucketed execution
224:        Optional<HiveBucketHandle> bucketHandle = hiveTable.getBucketHandle();
225:        if ((splitSchedulingStrategy == GROUPED_SCHEDULING) && bucketHandle.isEmpty()) {
226:            throw new PrestoException(GENERIC_INTERNAL_ERROR, "SchedulingPolicy is bucketed, but BucketHandle is not present");
232:        Iterable<HivePartitionMetadata> hivePartitions = getPartitionMetadata(session, metastore, table, tableName, partitions, bucketHandle.map(HiveBucketHandle::toTableBucketProperty));
240:                createBucketSplitInfo(bucketHandle, bucketFilter),
268:                splitSource = HiveSplitSource.bucketed(
295:    private Iterable<HivePartitionMetadata> getPartitionMetadata(ConnectorSession session, SemiTransactionalHiveMetastore metastore, Table table, SchemaTableName tableName, List<HivePartition> hivePartitions, Optional<HiveBucketProperty> bucketProperty)
356:                if (bucketProperty.isPresent()) {
357:                    Optional<HiveBucketProperty> partitionBucketProperty = partition.getStorage().getBucketProperty();
358:                    if (partitionBucketProperty.isEmpty()) {
360:                                "Hive table (%s) is bucketed but partition (%s) is not bucketed",
364:                    int tableBucketCount = bucketProperty.get().getBucketCount();
365:                    int partitionBucketCount = partitionBucketProperty.get().getBucketCount();
366:                    List<String> tableBucketColumns = bucketProperty.get().getBucketedBy();
367:                    List<String> partitionBucketColumns = partitionBucketProperty.get().getBucketedBy();
368:                    if (!tableBucketColumns.equals(partitionBucketColumns) || !isBucketCountCompatible(tableBucketCount, partitionBucketCount)) {
370:                                "Hive table (%s) bucketing (columns=%s, buckets=%s) is not compatible with partition (%s) bucketing (columns=%s, buckets=%s)",
372:                                tableBucketColumns,
373:                                tableBucketCount,
375:                                partitionBucketColumns,
376:                                partitionBucketCount));
453:    static boolean isBucketCountCompatible(int tableBucketCount, int partitionBucketCount)
455:        checkArgument(tableBucketCount > 0 && partitionBucketCount > 0);
456:        int larger = Math.max(tableBucketCount, partitionBucketCount);
457:        int smaller = min(tableBucketCount, partitionBucketCount);
presto-hive/src/main/java/io/prestosql/plugin/hive/BackgroundHiveSplitLoader.java:392:                int readBucketCount = tableBucketInfo.get().getReadBucketCount();
presto-hive/src/main/java/io/prestosql/plugin/hive/BackgroundHiveSplitLoader.java:545:        int readBucketCount = bucketSplitInfo.getReadBucketCount();
presto-hive/src/main/java/io/prestosql/plugin/hive/BackgroundHiveSplitLoader.java:725:            int readBucketCount = bucketHandle.get().getReadBucketCount();
presto-hive/src/main/java/io/prestosql/plugin/hive/BackgroundHiveSplitLoader.java:757:        public int getReadBucketCount()
presto-hive/src/main/java/io/prestosql/plugin/hive/HiveMetadata.java:1955:                            bucketing.getReadBucketCount(),
presto-hive/src/main/java/io/prestosql/plugin/hive/HiveMetadata.java:2193:                Optional.of(new HiveBucketHandle(
presto-hive/src/main/java/io/prestosql/plugin/hive/HiveBucketHandle.java:73:    public int getReadBucketCount()
presto-hive/src/main/java/io/prestosql/plugin/hive/HiveTableHandle.java:287:                builder.append(" bucket=").append(bucket.getReadBucketCount()));
presto-hive/src/main/java/io/prestosql/plugin/hive/util/HiveBucketing.java:200:        return Optional.of(new HiveBucketHandle(bucketColumns.build(), bucketingVersion, bucketCount, bucketCount));
./presto-main/src/main/java/io/prestosql/testing/assertions/PrestoExceptionAssert.java:30:    public static PrestoExceptionAssert assertPrestoExceptionThrownBy(ThrowingCallable throwingCallable)
./presto-main/src/main/java/io/prestosql/testing/assertions/PrestoExceptionAssert.java:45:    public PrestoExceptionAssert hasErrorCode(ErrorCodeSupplier errorCodeSupplier)
./presto-main/src/test/java/io/prestosql/transaction/TestTransactionManager.java:48:import static io.prestosql.testing.assertions.PrestoExceptionAssert.assertPrestoExceptionThrownBy;
./presto-main/src/test/java/io/prestosql/transaction/TestTransactionManager.java:157:            assertPrestoExceptionThrownBy(() -> transactionManager.getCatalogMetadata(transactionId, CATALOG_NAME))
./presto-main/src/test/java/io/prestosql/transaction/TestTransactionManager.java:158:                    .hasErrorCode(TRANSACTION_ALREADY_ABORTED);
94:    public String getPartitionName()
95-    {
96-        return partitionName;
97-    }
98-
95:    public void testSelectStar()
104:    public void testIgnorePartitionBucketingIfNotBucketed()
107:        populateHivePartitionedTable(tableName, NATION.getName(), "part_key = 'insert_1'");
108:        populateHivePartitionedTable(tableName, NATION.getName(), "part_key = 'insert_2'");
121:    public void testAllowMultipleFilesPerBucket()
137:    public void testSelectAfterMultipleInserts()
154:    public void testSelectAfterMultipleInsertsForSortedTable()
171:    public void testSelectAfterMultipleInsertsForPartitionedTable()
174:        populateHivePartitionedTable(tableName, NATION.getName(), "part_key = 'insert_1'");
175:        populateHivePartitionedTable(tableName, NATION.getName(), "part_key = 'insert_2'");
176:        populateHivePartitionedTable(tableName, NATION.getName(), "part_key = 'insert_1'");
177:        populateHivePartitionedTable(tableName, NATION.getName(), "part_key = 'insert_2'");
183:        assertThat(query(format("SELECT count(*) FROM %s WHERE n_regionkey = 1 AND part_key = 'insert_1'", tableName)))
186:        assertThat(query(format("SELECT n_regionkey, count(*) FROM %s WHERE part_key = 'insert_2' GROUP BY n_regionkey", tableName)))
190:        assertThat(query(format("SELECT count(*) FROM %s n JOIN %s n1 ON n.n_regionkey = n1.n_regionkey WHERE n.part_key = 'insert_1'", tableName, tableName)))
195:    public void testSelectFromEmptyBucketedTableEmptyTablesAllowed()
203:    public void testSelectFromIncompleteBucketedTableEmptyTablesAllowed()
215:    public void testInsertPartitionedBucketed()
230:    public void testCreatePartitionedBucketedTableAsSelect()
234:        query(format("INSERT INTO %s SELECT n_nationkey, n_name, n_regionkey, n_comment, n_name FROM %s", tableName, NATION.getName()));
243:    public void testInsertIntoBucketedTables()
247:        query(format("INSERT INTO %s SELECT * FROM %s", tableName, NATION.getName()));
249:        query(format("INSERT INTO %s SELECT * FROM %s", tableName, NATION.getName()));
256:    public void testCreateBucketedTableAsSelect()
268:    public void testBucketingVersion()
271:        String bucketV1 = "000001_0";
272:        String bucketV2Standard = "000003_0";
273:        String bucketV2DirectInsert = "bucket_00003";
288:    private void testBucketingVersion(BucketingType bucketingType, String value, boolean insertWithPresto, List<String> expectedFileNameOptions)
300:            onPresto().executeQuery("INSERT INTO test_bucketing_version(a) VALUES (?)", param(VARCHAR, value));
304:            onHive().executeQuery("INSERT INTO test_bucketing_version(a) VALUES ('" + value + "')");
321:        String queryStatement = format("INSERT INTO TABLE %s" +
333:        String queryStatement = format("INSERT INTO TABLE %s PARTITION (%s) SELECT * FROM %s", destination, partition, source);
344:        onHive().executeQuery(format("INSERT INTO TABLE %s SELECT * FROM %s", destination, source));
presto-hive/src/test/java/io/prestosql/plugin/hive/TestHiveIntegrationSmokeTest.java
presto-hive/src/test/java/io/prestosql/plugin/hive/HiveQueryRunner.java
presto-hive/src/test/java/io/prestosql/plugin/hive/AbstractTestHive.java

~~~

#### 8. bash

~~~
cd /testbed; sed -n 1935,1965p presto-hive/src/main/java/io/prestosql/plugin/hive/HiveMetadata.java; sed -n 2165,2205p presto-hive/src/main/java/io/prestosql/plugin/hive/HiveMetadata.java; grep -n "public.*(" presto-hive/src/main/java/io/prestosql/plugin/hive/metastore/Partition.java presto-hive/src/main/java/io/prestosql/plugin/hive/HivePartition.java; sed -n 25,70p presto-main/src/main/java/io/prestosql/testing/assertions/PrestoExceptionAssert.java; grep -n "getPartitionName\|partitionName" presto-hive/src/main/java/io/prestosql/plugin/hive/BackgroundHiveSplitLoader.java; grep -n "UNPARTITIONED" -r presto-hive/src/main | head -4; sed -n 112,130p presto-hive/src/main/java/io/prestosql/plugin/hive/BackgroundHiveSplitLoader.java
~~~

#### 9. bash

~~~
{
 "command": "cd /testbed; (time mvn -o -q -pl presto-hive -am test -DfailIfNoTests=false -Dtest=TestBackgroundHiveSplitLoader -Dair.check.skip-all=true) 2>&1 | tail -40",
 "timeout_s": 1500
}
~~~

**Result 8**

~~~
exit code 0, 0.3s

        List<ColumnHandle> partitionColumns = ImmutableList.copyOf(hiveTable.getPartitionColumns());
        List<HivePartition> partitions = partitionManager.getOrLoadPartitions(metastore, new HiveIdentity(session), hiveTable);

        TupleDomain<ColumnHandle> predicate = createPredicate(partitionColumns, partitions);

        Optional<DiscretePredicates> discretePredicates = Optional.empty();
        if (!partitionColumns.isEmpty()) {
            // Do not create tuple domains for every partition at the same time!
            // There can be a huge number of partitions so use an iterable so
            // all domains do not need to be in memory at the same time.
            Iterable<TupleDomain<ColumnHandle>> partitionDomains = Iterables.transform(partitions, (hivePartition) -> TupleDomain.fromFixedValues(hivePartition.getKeys()));
            discretePredicates = Optional.of(new DiscretePredicates(partitionColumns, partitionDomains));
        }

        Optional<ConnectorTablePartitioning> tablePartitioning = Optional.empty();
        if (isBucketExecutionEnabled(session) && hiveTable.getBucketHandle().isPresent()) {
            tablePartitioning = hiveTable.getBucketHandle().map(bucketing -> new ConnectorTablePartitioning(
                    new HivePartitioningHandle(
                            bucketing.getBucketingVersion(),
                            bucketing.getReadBucketCount(),
                            bucketing.getColumns().stream()
                                    .map(HiveColumnHandle::getHiveType)
                                    .collect(toImmutableList()),
                            OptionalInt.empty()),
                    bucketing.getColumns().stream()
                            .map(ColumnHandle.class::cast)
                            .collect(toImmutableList())));
        }

        return new ConnectorTableProperties(
    @Override
    public ConnectorTableHandle makeCompatiblePartitioning(ConnectorSession session, ConnectorTableHandle tableHandle, ConnectorPartitioningHandle partitioningHandle)
    {
        HiveTableHandle hiveTable = (HiveTableHandle) tableHandle;
        HivePartitioningHandle hivePartitioningHandle = (HivePartitioningHandle) partitioningHandle;

        checkArgument(hiveTable.getBucketHandle().isPresent(), "Hive connector only provides alternative layout for bucketed table");
        HiveBucketHandle bucketHandle = hiveTable.getBucketHandle().get();
        ImmutableList<HiveType> bucketTypes = bucketHandle.getColumns().stream().map(HiveColumnHandle::getHiveType).collect(toImmutableList());
        checkArgument(
                hivePartitioningHandle.getHiveTypes().equals(bucketTypes),
                "Types from the new PartitioningHandle (%s) does not match the TableHandle (%s)",
                hivePartitioningHandle.getHiveTypes(),
                bucketTypes);
        int largerBucketCount = Math.max(bucketHandle.getTableBucketCount(), hivePartitioningHandle.getBucketCount());
        int smallerBucketCount = Math.min(bucketHandle.getTableBucketCount(), hivePartitioningHandle.getBucketCount());
        checkArgument(
                largerBucketCount % smallerBucketCount == 0 && Integer.bitCount(largerBucketCount / smallerBucketCount) == 1,
                "The requested partitioning is not a valid alternative for the table layout");

        return new HiveTableHandle(
                hiveTable.getSchemaName(),
                hiveTable.getTableName(),
                hiveTable.getTableParameters(),
                hiveTable.getPartitionColumns(),
                hiveTable.getPartitions(),
                hiveTable.getCompactEffectivePredicate(),
                hiveTable.getEnforcedConstraint(),
                Optional.of(new HiveBucketHandle(
                        bucketHandle.getColumns(),
                        bucketHandle.getBucketingVersion(),
                        bucketHandle.getTableBucketCount(),
                        hivePartitioningHandle.getBucketCount())),
                hiveTable.getBucketFilter(),
                hiveTable.getAnalyzePartitionValues(),
                hiveTable.getAnalyzeColumnNames(),
                Optional.empty());
    }

    @VisibleForTesting
    static TupleDomain<ColumnHandle> createPredicate(List<ColumnHandle> partitionColumns, List<HivePartition> partitions)
presto-hive/src/main/java/io/prestosql/plugin/hive/metastore/Partition.java:44:    public Partition(
presto-hive/src/main/java/io/prestosql/plugin/hive/metastore/Partition.java:61:    public String getDatabaseName()
presto-hive/src/main/java/io/prestosql/plugin/hive/metastore/Partition.java:67:    public String getTableName()
presto-hive/src/main/java/io/prestosql/plugin/hive/metastore/Partition.java:73:    public SchemaTableName getSchemaTableName()
presto-hive/src/main/java/io/prestosql/plugin/hive/metastore/Partition.java:79:    public List<String> getValues()
presto-hive/src/main/java/io/prestosql/plugin/hive/metastore/Partition.java:85:    public Storage getStorage()
presto-hive/src/main/java/io/prestosql/plugin/hive/metastore/Partition.java:91:    public List<Column> getColumns()
presto-hive/src/main/java/io/prestosql/plugin/hive/metastore/Partition.java:97:    public Map<String, String> getParameters()
presto-hive/src/main/java/io/prestosql/plugin/hive/metastore/Partition.java:103:    public String toString()
presto-hive/src/main/java/io/prestosql/plugin/hive/metastore/Partition.java:113:    public boolean equals(Object o)
presto-hive/src/main/java/io/prestosql/plugin/hive/metastore/Partition.java:132:    public int hashCode()
presto-hive/src/main/java/io/prestosql/plugin/hive/metastore/Partition.java:137:    public static Builder builder()
presto-hive/src/main/java/io/prestosql/plugin/hive/metastore/Partition.java:142:    public static Builder builder(Partition partition)
presto-hive/src/main/java/io/prestosql/plugin/hive/metastore/Partition.java:171:        public Builder setDatabaseName(String databaseName)
presto-hive/src/main/java/io/prestosql/plugin/hive/metastore/Partition.java:177:        public Builder setTableName(String tableName)
presto-hive/src/main/java/io/prestosql/plugin/hive/metastore/Partition.java:183:        public Builder setValues(List<String> values)
presto-hive/src/main/java/io/prestosql/plugin/hive/metastore/Partition.java:189:        public Storage.Builder getStorageBuilder()
presto-hive/src/main/java/io/prestosql/plugin/hive/metastore/Partition.java:194:        public Builder withStorage(Consumer<Storage.Builder> consumer)
presto-hive/src/main/java/io/prestosql/plugin/hive/metastore/Partition.java:200:        public Builder setColumns(List<Column> columns)
presto-hive/src/main/java/io/prestosql/plugin/hive/metastore/Partition.java:206:        public Builder setParameters(Map<String, String> parameters)
presto-hive/src/main/java/io/prestosql/plugin/hive/metastore/Partition.java:212:        public Partition build()
presto-hive/src/main/java/io/prestosql/plugin/hive/HivePartition.java:34:    public HivePartition(SchemaTableName tableName)
presto-hive/src/main/java/io/prestosql/plugin/hive/HivePartition.java:39:    public HivePartition(
presto-hive/src/main/java/io/prestosql/plugin/hive/HivePartition.java:49:    public SchemaTableName getTableName()
presto-hive/src/main/java/io/prestosql/plugin/hive/HivePartition.java:54:    public String getPartitionId()
presto-hive/src/main/java/io/prestosql/plugin/hive/HivePartition.java:59:    public Map<ColumnHandle, NullableValue> getKeys()
presto-hive/src/main/java/io/prestosql/plugin/hive/HivePartition.java:65:    public int hashCode()
presto-hive/src/main/java/io/prestosql/plugin/hive/HivePartition.java:71:    public boolean equals(Object obj)
presto-hive/src/main/java/io/prestosql/plugin/hive/HivePartition.java:84:    public String toString()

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
320:        String partitionName = hivePartition.getPartitionId();
369:                        partitionName,
407:                partitionName,
561:                            splitFactory.getPartitionName()));
583:                        splitFactory.getPartitionName()));
presto-hive/src/main/java/io/prestosql/plugin/hive/HivePartition.java:28:    public static final String UNPARTITIONED_ID = "<UNPARTITIONED>";
presto-hive/src/main/java/io/prestosql/plugin/hive/HivePartition.java:36:        this(tableName, UNPARTITIONED_ID, ImmutableMap.of());
presto-hive/src/main/java/io/prestosql/plugin/hive/statistics/MetastoreHiveStatisticsProvider.java:72:import static io.prestosql.plugin.hive.HivePartition.UNPARTITIONED_ID;
presto-hive/src/main/java/io/prestosql/plugin/hive/statistics/MetastoreHiveStatisticsProvider.java:119:        boolean unpartitioned = hivePartitions.stream().anyMatch(partition -> partition.getPartitionId().equals(UNPARTITIONED_ID));
public class BackgroundHiveSplitLoader
        implements HiveSplitLoader
{
    // See https://github.com/apache/hive/commit/ffee30e6267e85f00a22767262192abb9681cfb7#diff-5fe26c36b4e029dcd344fc5d484e7347R165
    private static final Pattern BUCKET_WITH_OPTIONAL_ATTEMPT_ID_PATTERN = Pattern.compile("bucket_(\\d+)(_\\d+)?$");

    private static final Iterable<Pattern> BUCKET_PATTERNS = ImmutableList.of(
            // legacy Presto naming pattern (current version matches Hive)
            Pattern.compile("\\d{8}_\\d{6}_\\d{5}_[a-z0-9]{5}_bucket-(\\d+)(?:[-_.].*)?"),
            // Hive naming pattern per `org.apache.hadoop.hive.ql.exec.Utilities#getBucketIdFromFile()`
            Pattern.compile("(\\d+)_\\d+.*"),
            // Hive ACID with optional direct insert attempt id
            BUCKET_WITH_OPTIONAL_ATTEMPT_ID_PATTERN);

    private static final ListenableFuture<?> COMPLETED_FUTURE = immediateFuture(null);

    private final Table table;
    private final TupleDomain<? extends ColumnHandle> compactEffectivePredicate;
    private final Supplier<TupleDomain<ColumnHandle>> dynamicFilterSupplier;

~~~

**Result 9**

~~~
exit code 0, 20.0s
[ERROR] Failed to execute goal on project presto-testing: Could not resolve dependencies for project io.prestosql:presto-testing:jar:339-SNAPSHOT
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

real	0m19.865s
user	0m34.446s
sys	0m3.680s

~~~

#### 10. bash

~~~
cd /testbed; grep -n "getCommonPartitioningHandle" -A40 presto-hive/src/main/java/io/prestosql/plugin/hive/HiveMetadata.java; git status --short | head; ls -d */target; ls presto-hive/target; find ~/.m2 -name "hive-apache*.jar" -o -name "testng*.jar" -o -name "alluxio*.jar" -o -name "aws-java-sdk*.jar" -o -name "hadoop-apache*.jar" -o -name "gcs*.jar"
~~~

**Result 10**

~~~
exit code 0, 0.4s
2111:    public Optional<ConnectorPartitioningHandle> getCommonPartitioningHandle(ConnectorSession session, ConnectorPartitioningHandle left, ConnectorPartitioningHandle right)
2112-    {
2113-        HivePartitioningHandle leftHandle = (HivePartitioningHandle) left;
2114-        HivePartitioningHandle rightHandle = (HivePartitioningHandle) right;
2115-
2116-        if (!leftHandle.getHiveTypes().equals(rightHandle.getHiveTypes())) {
2117-            return Optional.empty();
2118-        }
2119-        if (leftHandle.getBucketingVersion() != rightHandle.getBucketingVersion()) {
2120-            return Optional.empty();
2121-        }
2122-        if (leftHandle.getBucketCount() == rightHandle.getBucketCount()) {
2123-            return Optional.of(leftHandle);
2124-        }
2125-        if (!isOptimizedMismatchedBucketCount(session)) {
2126-            return Optional.empty();
2127-        }
2128-
2129-        int largerBucketCount = Math.max(leftHandle.getBucketCount(), rightHandle.getBucketCount());
2130-        int smallerBucketCount = Math.min(leftHandle.getBucketCount(), rightHandle.getBucketCount());
2131-        if (largerBucketCount % smallerBucketCount != 0) {
2132-            // must be evenly divisible
2133-            return Optional.empty();
2134-        }
2135-        if (Integer.bitCount(largerBucketCount / smallerBucketCount) != 1) {
2136-            // ratio must be power of two
2137-            return Optional.empty();
2138-        }
2139-
2140-        OptionalInt maxCompatibleBucketCount = min(leftHandle.getMaxCompatibleBucketCount(), rightHandle.getMaxCompatibleBucketCount());
2141-        if (maxCompatibleBucketCount.isPresent() && maxCompatibleBucketCount.getAsInt() < smallerBucketCount) {
2142-            // maxCompatibleBucketCount must be larger than or equal to smallerBucketCount
2143-            // because the current code uses the smallerBucketCount as the common partitioning handle.
2144-            return Optional.empty();
2145-        }
2146-
2147-        return Optional.of(new HivePartitioningHandle(
2148-                leftHandle.getBucketingVersion(), // same as rightHandle.getBucketingVersion()
2149-                smallerBucketCount,
2150-                leftHandle.getHiveTypes(),
2151-                maxCompatibleBucketCount));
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
ls: cannot access 'presto-hive/target': No such file or directory
/root/.m2/repository/io/prestosql/hadoop/hadoop-apache/2.7.7-1/hadoop-apache-2.7.7-1.jar
/root/.m2/repository/org/testng/testng/6.10/testng-6.10.jar

~~~

#### 11. bash

~~~
{
 "command": "cd /testbed; (mvn -o -q -pl presto-hive -am test-compile -DskipTests -Dair.check.skip-all=true -Dmaven.test.skip=true) 2>&1 | tail -15; grep -n \"<artifactId>\" presto-hive/pom.xml | sed 's/<[^>]*>//g' | tr -s ' \\n' ' '",
 "timeout_s": 1500
}
~~~

**Result 11**

~~~
exit code 0, 14.0s
[ERROR] Failed to execute goal on project presto-testing: Could not resolve dependencies for project io.prestosql:presto-testing:jar:339-SNAPSHOT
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
7: presto-root 11: presto-hive 22: presto-plugin-toolkit 27: presto-orc 32: presto-parquet 37: presto-memory-context 42: presto-rcfile 47: hadoop-apache 52: hive-apache 57: libthrift 62: aircompressor 67: stats 72: bootstrap 77: concurrent 82: log 87: event 92: json 97: configuration 102: units 107: guava 112: guice 117: jsr305 123: fastutil 128: validation-api 133: javax.annotation-api 138: jaxb-api 144: jmxutils 149: joda-time 154: aws-java-sdk-core 159: aws-java-sdk-glue 164: aws-java-sdk-s3 169: alluxio-shaded-client 174: util 179: gcsio 184: util-hadoop 189: gcs-connector 194: aws-java-sdk-sts 199: snappy-java 205: javax.inject 210: jackson-databind 215: security 221: log-manager 228: presto-spi 234: slice 240: jackson-annotations 246: jol-core 253: presto-spi 260: presto-client 266: presto-main 273: presto-main 279: presto-parser 285: presto-testing 291: presto-tpch 297: tpch 303: annotations 309: rubix-presto-shaded 314: testng 320: testing 326: assertj-core 332: lzo-hadoop 339: presto-benchmark 345: jmh-core 351: jmh-generator-annprocess 366: maven-surefire-plugin 384: maven-surefire-plugin 401: maven-surefire-plugin
~~~

**Solver note**

~~~
The read count is always the smaller one, so checking against the partition count is safe. Maven can't build presto-hive here because hive-apache and other jars are missing, so I'm checking how far javac gets on its own.


~~~

#### 12. bash

~~~
{
 "command": "cd /testbed; mkdir -p /tmp/w/out; CP=$(find ~/.m2 -name \"*.jar\" | tr '\\n' ':'); for m in presto-spi presto-main presto-plugin-toolkit presto-memory-context presto-parser presto-array presto-client presto-matching; do CP=\"$PWD/$m/target/classes:$CP\"; done; echo \"$CP\" > /tmp/w/cp\nSP=presto-hive/src/main/java:presto-hive/src/test/java:presto-orc/src/main/java:presto-parquet/src/main/java:presto-rcfile/src/main/java\njavac -version; javac -proc:none -nowarn -Xmaxerrs 5000 -d /tmp/w/out -cp \"$CP\" -sourcepath $SP presto-hive/src/test/java/io/prestosql/plugin/hive/TestBackgroundHiveSplitLoader.java > /tmp/w/log 2>&1; tail -3 /tmp/w/log\ngrep -A1 \"does not exist\" /tmp/w/log | grep import | sed 's/.*import *\\(static\\)* *//' | sort | uniq -c | sort -rn | head -150\ngrep \"error:\" /tmp/w/log | cut -d: -f1 | sort | uniq -c | sort -rn | wc -l",
 "timeout_s": 600
}
~~~

#### 13. bash

~~~
cd /testbed; unzip -l ~/.m2/repository/io/prestosql/hadoop/hadoop-apache/2.7.7-1/*.jar | grep -c "org/apache/hadoop/\(fs\|mapred\)/"; find / -name "*.jar" -not -path "/proc/*" 2>/dev/null | grep -i "hive\|alluxio\|aws\|ecj\|jdt\|assertj\|event-\|stats-" | head -20; sed -n 14,110p presto-hive/src/main/java/io/prestosql/plugin/hive/BackgroundHiveSplitLoader.java | grep import
~~~

**Result 12**

~~~
exit code 0, 13.6s
javac 17.0.16
Note: Recompile with -Xlint:unchecked for details.
Note: Some messages have been simplified; recompile with -Xdiags:verbose to get full output
3204 errors
     16 org.apache.parquet.schema.PrimitiveType;
     11 org.apache.parquet.column.ColumnDescriptor;
     10 org.apache.parquet.schema.MessageType;
     10 org.apache.parquet.column.values.ValuesWriter;
      9 org.apache.parquet.hadoop.metadata.CompressionCodecName;
      8 org.apache.parquet.io.api.Binary;
      8 org.apache.hadoop.hive.serde2.typeinfo.TypeInfo;
      7 org.apache.parquet.io.ParquetDecodingException;
      6 org.apache.parquet.schema.GroupType;
      6 org.apache.parquet.column.statistics.Statistics;
      6 org.apache.hadoop.hive.serde2.typeinfo.PrimitiveTypeInfo;
      6 org.apache.hadoop.hive.serde2.typeinfo.MapTypeInfo;
      5 org.apache.parquet.schema.OriginalType;
      5 org.apache.parquet.column.Encoding;
      5 org.apache.hadoop.hive.serde2.typeinfo.ListTypeInfo;
      5 org.apache.hadoop.hive.serde2.objectinspector.ObjectInspector;
      4 org.apache.parquet.hadoop.metadata.ColumnChunkMetaData;
      4 org.apache.parquet.hadoop.metadata.BlockMetaData;
      4 org.apache.parquet.format.ColumnMetaData;
      4 org.apache.parquet.column.values.ValuesReader;
      4 org.apache.parquet.bytes.BytesInput;
      4 org.apache.hadoop.hive.serde2.objectinspector.StructField;
      4 org.apache.hadoop.hive.serde2.objectinspector.PrimitiveObjectInspector.PrimitiveCategory;
      4 org.apache.hadoop.hive.serde2.SerDeException;
      4 org.apache.hadoop.hive.ql.exec.FileSinkOperator.RecordWriter;
      3 org.apache.parquet.schema.Type.Repetition.OPTIONAL;
      3 org.apache.parquet.schema.PrimitiveType.PrimitiveTypeName;
      3 org.apache.parquet.io.PrimitiveColumnIO;
      3 org.apache.parquet.io.MessageColumnIO;
      3 org.apache.parquet.format.Util;
      3 org.apache.parquet.format.Type;
      3 org.apache.parquet.column.values.rle.RunLengthBitPackingHybridDecoder;
      3 org.apache.parquet.bytes.BytesUtils;
      3 org.apache.parquet.bytes.ByteBufferInputStream;
      3 org.apache.hadoop.hive.serde2.typeinfo.StructTypeInfo;
      3 org.apache.hadoop.hive.serde2.typeinfo.DecimalTypeInfo;
      3 org.apache.hadoop.hive.serde2.objectinspector.StructObjectInspector;
      3 org.apache.hadoop.hive.serde2.objectinspector.ObjectInspector.Category;
      3 org.apache.hadoop.hive.serde2.lazy.LazySimpleSerDe;
      3 org.apache.hadoop.hive.serde2.io.HiveDecimalWritable;
      3 org.apache.hadoop.hive.serde2.columnar.LazyBinaryColumnarSerDe;
      3 org.apache.hadoop.hive.serde2.columnar.ColumnarSerDe;
      3 org.apache.hadoop.hive.serde2.avro.AvroSerDe;
      3 org.apache.hadoop.hive.ql.io.IOConstants;
      3 org.apache.hadoop.hive.ql.io.HiveIgnoreKeyTextOutputFormat;
      3 org.apache.hadoop.hive.metastore.TableType.MANAGED_TABLE;
      3 org.apache.hadoop.hive.conf.HiveConf.ConfVars.COMPRESSRESULT;
      3 org.apache.hadoop.hive.common.FileUtils;
      3 com.amazonaws.services.s3.model.SelectObjectContentRequest;
      3 com.amazonaws.services.s3.AmazonS3;
      3 com.amazonaws.auth.BasicAWSCredentials;
      2 org.apache.parquet.schema.Types;
      2 org.apache.parquet.schema.Type.Repetition.REPEATED;
      2 org.apache.parquet.schema.PrimitiveType.PrimitiveTypeName.INT64;
      2 org.apache.parquet.schema.PrimitiveType.PrimitiveTypeName.INT32;
      2 org.apache.parquet.io.GroupColumnIO;
      2 org.apache.parquet.io.ColumnIO;
      2 org.apache.parquet.hadoop.metadata.ParquetMetadata;
      2 org.apache.parquet.hadoop.metadata.ColumnPath;
      2 org.apache.parquet.hadoop.ParquetWriter;
      2 org.apache.parquet.hadoop.ParquetOutputFormat;
      2 org.apache.parquet.format.converter.ParquetMetadataConverter;
      2 org.apache.parquet.format.SchemaElement;
      2 org.apache.parquet.format.RowGroup;
      2 org.apache.parquet.format.PageHeader;
      2 org.apache.parquet.format.FileMetaData;
      2 org.apache.parquet.format.DictionaryPageHeader;
      2 org.apache.parquet.format.ConvertedType;
      2 org.apache.parquet.column.values.plain.PlainValuesReader.LongPlainValuesReader;
      2 org.apache.parquet.column.values.plain.PlainValuesReader.IntegerPlainValuesReader;
      2 org.apache.parquet.column.values.plain.PlainValuesReader.FloatPlainValuesReader;
      2 org.apache.parquet.column.values.plain.PlainValuesReader.DoublePlainValuesReader;
      2 org.apache.parquet.column.statistics.BinaryStatistics;
      2 org.apache.parquet.column.page.DictionaryPage;
      2 org.apache.parquet.column.ParquetProperties;
      2 org.apache.parquet.Preconditions.checkArgument;
      2 org.apache.orc.OrcConf;
      2 org.apache.hadoop.hive.serde2.typeinfo.TypeInfoUtils.getTypeInfosFromTypeString;
      2 org.apache.hadoop.hive.serde2.objectinspector.SettableStructObjectInspector;
      2 org.apache.hadoop.hive.serde2.objectinspector.PrimitiveObjectInspector;
      2 org.apache.hadoop.hive.serde2.io.TimestampWritable;
      2 org.apache.hadoop.hive.serde2.io.DateWritable;
      2 org.apache.hadoop.hive.serde2.avro.AvroSerdeUtils;
      2 org.apache.hadoop.hive.serde2.avro.AvroSerdeException;
      2 org.apache.hadoop.hive.serde2.Serializer;
      2 org.apache.hadoop.hive.serde2.OpenCSVSerde;
      2 org.apache.hadoop.hive.serde2.Deserializer;
      2 org.apache.hadoop.hive.serde.serdeConstants;
      2 org.apache.hadoop.hive.serde.serdeConstants.SERIALIZATION_LIB;
      2 org.apache.hadoop.hive.serde.serdeConstants.SERIALIZATION_FORMAT;
      2 org.apache.hadoop.hive.serde.serdeConstants.SERIALIZATION_DDL;
      2 org.apache.hadoop.hive.serde.serdeConstants.FIELD_DELIM;
      2 org.apache.hadoop.hive.serde.serdeConstants.ESCAPE_CHAR;
      2 org.apache.hadoop.hive.serde.serdeConstants.DECIMAL_TYPE_NAME;
      2 org.apache.hadoop.hive.serde.serdeConstants.COLLECTION_DELIM;
      2 org.apache.hadoop.hive.ql.io.parquet.serde.ParquetHiveSerDe;
      2 org.apache.hadoop.hive.ql.io.parquet.MapredParquetOutputFormat;
      2 org.apache.hadoop.hive.ql.io.parquet.MapredParquetInputFormat;
      2 org.apache.hadoop.hive.ql.io.orc.OrcSerde;
      2 org.apache.hadoop.hive.ql.io.orc.OrcOutputFormat;
      2 org.apache.hadoop.hive.ql.io.avro.AvroContainerOutputFormat;
      2 org.apache.hadoop.hive.ql.io.avro.AvroContainerInputFormat;
      2 org.apache.hadoop.hive.ql.io.SymlinkTextInputFormat;
      2 org.apache.hadoop.hive.ql.io.RCFileOutputFormat;
      2 org.apache.hadoop.hive.ql.io.HiveSequenceFileOutputFormat;
      2 org.apache.hadoop.hive.ql.io.AcidUtils;
      2 org.apache.hadoop.hive.metastore.api.hive_metastoreConstants.FILE_INPUT_FORMAT;
      2 org.apache.hadoop.hive.metastore.TableType;
      2 org.apache.hadoop.hive.metastore.ProtectMode;
      2 org.apache.hadoop.hive.conf.HiveConf;
      2 org.apache.hadoop.hive.common.type.HiveDecimal;
      2 org.apache.hadoop.hive.common.ValidWriteIdList;
      2 org.apache.hadoop.hive.common.ValidTxnWriteIdList;
      2 org.apache.hadoop.hive.common.JavaUtils;
      2 org.apache.avro.Schema;
      2 io.prestosql.orc.protobuf.ByteString;
      2 io.prestosql.orc.proto.OrcProto;
      2 io.prestosql.orc.proto.OrcProto.RowIndexEntry;
      2 com.amazonaws.services.s3.model.StorageClass;
      2 com.amazonaws.services.s3.model.CannedAccessControlList;
      2 com.amazonaws.services.s3.model.AmazonS3Exception;
      2 com.amazonaws.services.s3.AmazonS3Client;
      2 com.amazonaws.services.s3.AmazonS3Builder;
      2 com.amazonaws.regions.Regions.US_EAST_1;
      2 com.amazonaws.metrics.RequestMetricCollector;
      2 com.amazonaws.client.builder.AwsClientBuilder.EndpointConfiguration;
      2 com.amazonaws.auth.DefaultAWSCredentialsProviderChain;
      2 com.amazonaws.auth.AWSStaticCredentialsProvider;
      2 com.amazonaws.auth.AWSCredentialsProvider;
      2 com.amazonaws.auth.AWSCredentials;
      2 com.amazonaws.Protocol;
      2 com.amazonaws.ClientConfiguration;
      2 com.amazonaws.AbortedException;
      1 org.apache.parquet.schema.TypeVisitor;
      1 org.apache.parquet.schema.Type;
      1 org.apache.parquet.schema.Type.Repetition;
      1 org.apache.parquet.schema.PrimitiveType.PrimitiveTypeName.FIXED_LEN_BYTE_ARRAY;
      1 org.apache.parquet.schema.PrimitiveType.PrimitiveTypeName.BOOLEAN;
      1 org.apache.parquet.schema.PrimitiveType.PrimitiveTypeName.BINARY;
      1 org.apache.parquet.schema.OriginalType.MAP;
      1 org.apache.parquet.schema.OriginalType.LIST;
      1 org.apache.parquet.schema.OriginalType.DECIMAL;
      1 org.apache.parquet.schema.DecimalMetadata;
      1 org.apache.parquet.io.ColumnIOUtil.columnRepetitionLevel;
      1 org.apache.parquet.io.ColumnIOUtil.columnDefinitionLevel;
      1 org.apache.parquet.io.ColumnIOFactory;
      1 org.apache.parquet.hadoop.metadata.FileMetaData;
      1 org.apache.parquet.hadoop.ParquetRecordWriter;
      1 org.apache.parquet.hadoop.ParquetFileWriter;
      1 org.apache.parquet.format.Util.readFileMetaData;
183

~~~

**Result 13**

~~~
exit code 0, 1.2s
866
/root/.m2/repository/io/takari/takari-archiver/0.1.26/takari-archiver-0.1.26.jar
/root/.m2/repository/io/airlift/event/0.198/event-0.198.jar
/root/.m2/repository/io/airlift/stats/0.198/stats-0.198.jar
/root/.m2/repository/org/assertj/assertj-core/3.13.2/assertj-core-3.13.2.jar
/root/.m2/repository/org/assertj/assertj-core/3.14.0/assertj-core-3.14.0.jar
/root/.m2/repository/org/codehaus/plexus/plexus-archiver/4.2.2/plexus-archiver-4.2.2.jar
import com.google.common.annotations.VisibleForTesting;
import com.google.common.collect.ArrayListMultimap;
import com.google.common.collect.ImmutableList;
import com.google.common.collect.Iterators;
import com.google.common.collect.ListMultimap;
import com.google.common.collect.Streams;
import com.google.common.io.CharStreams;
import com.google.common.util.concurrent.ListenableFuture;
import io.prestosql.plugin.hive.HdfsEnvironment.HdfsContext;
import io.prestosql.plugin.hive.HiveSplit.BucketConversion;
import io.prestosql.plugin.hive.metastore.Column;
import io.prestosql.plugin.hive.metastore.Partition;
import io.prestosql.plugin.hive.metastore.Table;
import io.prestosql.plugin.hive.util.HiveBucketing.BucketingVersion;
import io.prestosql.plugin.hive.util.HiveBucketing.HiveBucketFilter;
import io.prestosql.plugin.hive.util.HiveFileIterator;
import io.prestosql.plugin.hive.util.HiveFileIterator.NestedDirectoryNotAllowedException;
import io.prestosql.plugin.hive.util.InternalHiveSplitFactory;
import io.prestosql.plugin.hive.util.ResumableTask;
import io.prestosql.plugin.hive.util.ResumableTasks;
import io.prestosql.spi.PrestoException;
import io.prestosql.spi.connector.ColumnHandle;
import io.prestosql.spi.connector.ConnectorSession;
import io.prestosql.spi.predicate.TupleDomain;
import io.prestosql.spi.type.TypeManager;
import org.apache.hadoop.conf.Configuration;
import org.apache.hadoop.fs.FileStatus;
import org.apache.hadoop.fs.FileSystem;
import org.apache.hadoop.fs.LocatedFileStatus;
import org.apache.hadoop.fs.Path;
import org.apache.hadoop.hive.common.ValidWriteIdList;
import org.apache.hadoop.hive.ql.io.AcidUtils;
import org.apache.hadoop.hive.ql.io.SymlinkTextInputFormat;
import org.apache.hadoop.mapred.FileInputFormat;
import org.apache.hadoop.mapred.FileSplit;
import org.apache.hadoop.mapred.InputFormat;
import org.apache.hadoop.mapred.InputSplit;
import org.apache.hadoop.mapred.JobConf;
import org.apache.hadoop.mapred.TextInputFormat;
import org.apache.hadoop.mapreduce.MRConfig;
import java.io.BufferedReader;
import java.io.IOException;
import java.io.InputStreamReader;
import java.lang.annotation.Annotation;
import java.nio.charset.StandardCharsets;
import java.security.Principal;
import java.util.ArrayList;
import java.util.Arrays;
import java.util.Deque;
import java.util.Iterator;
import java.util.List;
import java.util.Optional;
import java.util.OptionalInt;
import java.util.Properties;
import java.util.concurrent.ConcurrentLinkedDeque;
import java.util.concurrent.Executor;
import java.util.concurrent.locks.ReadWriteLock;
import java.util.concurrent.locks.ReentrantReadWriteLock;
import java.util.function.BooleanSupplier;
import java.util.function.IntPredicate;
import java.util.function.Supplier;
import java.util.regex.Matcher;
import java.util.regex.Pattern;
import static com.google.common.base.Preconditions.checkArgument;
import static com.google.common.base.Preconditions.checkState;
import static com.google.common.util.concurrent.Futures.immediateFuture;
import static io.airlift.concurrent.MoreFutures.addExceptionCallback;
import static io.prestosql.plugin.hive.HiveErrorCode.HIVE_BAD_DATA;
import static io.prestosql.plugin.hive.HiveErrorCode.HIVE_FILESYSTEM_ERROR;
import static io.prestosql.plugin.hive.HiveErrorCode.HIVE_INVALID_BUCKET_FILES;
import static io.prestosql.plugin.hive.HiveErrorCode.HIVE_INVALID_METADATA;
import static io.prestosql.plugin.hive.HiveErrorCode.HIVE_INVALID_PARTITION_VALUE;
import static io.prestosql.plugin.hive.HiveErrorCode.HIVE_UNKNOWN_ERROR;
import static io.prestosql.plugin.hive.HivePartitionManager.partitionMatches;
import static io.prestosql.plugin.hive.HiveSessionProperties.isForceLocalScheduling;
import static io.prestosql.plugin.hive.metastore.MetastoreUtil.getHiveSchema;
import static io.prestosql.plugin.hive.metastore.MetastoreUtil.getPartitionLocation;
import static io.prestosql.plugin.hive.s3select.S3SelectPushdown.shouldEnablePushdownForTable;
import static io.prestosql.plugin.hive.util.ConfigurationUtils.toJobConf;
import static io.prestosql.plugin.hive.util.HiveFileIterator.NestedDirectoryPolicy.FAIL;
import static io.prestosql.plugin.hive.util.HiveFileIterator.NestedDirectoryPolicy.IGNORED;
import static io.prestosql.plugin.hive.util.HiveFileIterator.NestedDirectoryPolicy.RECURSE;
import static io.prestosql.plugin.hive.util.HiveUtil.checkCondition;
import static io.prestosql.plugin.hive.util.HiveUtil.getFooterCount;
import static io.prestosql.plugin.hive.util.HiveUtil.getHeaderCount;
import static io.prestosql.plugin.hive.util.HiveUtil.getInputFormat;
import static io.prestosql.plugin.hive.util.HiveUtil.getPartitionKeyColumnHandles;
import static io.prestosql.spi.StandardErrorCode.NOT_SUPPORTED;
import static java.lang.Integer.parseInt;
import static java.lang.Math.max;
import static java.lang.String.format;
import static java.util.Objects.requireNonNull;
import static org.apache.hadoop.hive.common.FileUtils.HIDDEN_FILES_PATH_FILTER;

~~~

**Solver note**

~~~
Only a few external Hive classes the loader needs are missing, so I'll compile against small stubs kept outside the repo and write the tests first.


~~~

#### 14. edit

~~~
{
 "path": "presto-hive/src/test/java/io/prestosql/plugin/hive/TestBackgroundHiveSplitLoader.java",
 "old": "        assertEquals(drainSplits(hiveSplitSource).size(), 17);\n    }\n",
 "new": "        assertEquals(drainSplits(hiveSplitSource).size(), 17);\n    }\n\n    @Test\n    public void testExtraBucketFiles()\n    {\n        // example from the issue: buckets 4 and 9 do not exist in a table with 4 buckets\n        assertInvalidBucketFiles(4, Optional.empty(), \"0000_0\", \"0001_0\", \"0003_0\", \"0004_0\", \"0009_0\");\n\n        // first bucket number out of range, for every supported naming pattern\n        assertInvalidBucketFiles(4, Optional.empty(), \"000004_0\");\n        assertInvalidBucketFiles(4, Optional.empty(), \"000000_0\", \"000004_0_copy_1\");\n        assertInvalidBucketFiles(4, Optional.empty(), \"20190526_072952_00009_fn7s5_bucket-00004\");\n        assertInvalidBucketFiles(4, Optional.empty(), \"bucket_00004\");\n        assertInvalidBucketFiles(4, Optional.empty(), \"bucket_00004_0\");\n\n        // number of files matches the bucket count\n        assertInvalidBucketFiles(4, Optional.empty(), \"000000_0\", \"000001_0\", \"000002_0\", \"000004_0\");\n    }\n\n    @Test\n    public void testExtraBucketFilesWithBucketFilter()\n    {\n        assertInvalidBucketFiles(4, Optional.of(new HiveBucketFilter(ImmutableSet.of(0))), \"000000_0\", \"000004_0\");\n    }\n\n    @Test\n    public void testExtraBucketFilesWithDifferentPartitionBucketCount()\n            throws Exception\n    {\n        // the bucket count of the partition is the one that matters\n        assertEquals(drainBucketFiles(4, OptionalInt.of(8), Optional.empty(), \"000000_0\", \"000007_0\"), ImmutableList.of(\"000000_0\", \"000007_0\"));\n        assertPrestoExceptionThrownBy(() -> drainBucketFiles(4, OptionalInt.of(8), Optional.empty(), \"000000_0\", \"000008_0\"))\n                .hasErrorCode(HIVE_INVALID_BUCKET_FILES);\n\n        assertEquals(drainBucketFiles(4, OptionalInt.of(2), Optional.empty(), \"000000_0\", \"000001_0\"), ImmutableList.of(\"000000_0\", \"000001_0\", \"000000_0\", \"000001_0\"));\n        assertPrestoExceptionThrownBy(() -> drainBucketFiles(4, OptionalInt.of(2), Optional.empty(), \"000000_0\", \"000002_0\"))\n                .hasErrorCode(HIVE_INVALID_BUCKET_FILES);\n    }\n\n    @Test\n    public void testValidBucketFiles()\n            throws Exception\n    {\n        assertEquals(drainBucketFiles(4, OptionalInt.empty(), Optional.empty()), ImmutableList.of());\n\n        // missing buckets and multiple files per bucket are allowed\n        assertEquals(\n                drainBucketFiles(4, OptionalInt.empty(), Optional.empty(), \"000000_0\", \"000001_0\", \"000003_0\", \"000003_0_copy_1\"),\n                ImmutableList.of(\"000000_0\", \"000001_0\", \"000003_0\", \"000003_0_copy_1\"));\n\n        // when any name is non-standard, the position in the sorted list is the bucket number\n        assertEquals(\n                drainBucketFiles(4, OptionalInt.empty(), Optional.empty(), \"000009_0\", \"a\", \"b\", \"c\"),\n                ImmutableList.of(\"000009_0\", \"a\", \"b\", \"c\"));\n    }\n\n    private static void assertInvalidBucketFiles(int bucketCount, Optional<HiveBucketFilter> bucketFilter, String... fileNames)\n    {\n        assertPrestoExceptionThrownBy(() -> drainBucketFiles(bucketCount, OptionalInt.empty(), bucketFilter, fileNames))\n                .hasErrorCode(HIVE_INVALID_BUCKET_FILES)\n                .hasMessageContaining(\"Hive table 'test_dbname.test_table' is corrupt\");\n    }\n\n    private static List<String> drainBucketFiles(int tableBucketCount, OptionalInt partitionBucketCount, Optional<HiveBucketFilter> bucketFilter, String... fileNames)\n            throws Exception\n    {\n        List<LocatedFileStatus> files = Arrays.stream(fileNames)\n                .map(name -> locatedFileStatus(new Path(\"hdfs://VOL1:9000/db_name/table_name/\" + name), 1))\n                .collect(toImmutableList());\n\n        Optional<Partition> partition = Optional.empty();\n        if (partitionBucketCount.isPresent()) {\n            partition = Optional.of(Partition.builder()\n                    .setDatabaseName(PARTITIONED_TABLE.getDatabaseName())\n                    .setTableName(PARTITIONED_TABLE.getTableName())\n                    .setValues(ImmutableList.of(\"1\"))\n                    .setColumns(PARTITIONED_TABLE.getDataColumns())\n                    .withStorage(storage -> storage\n                            .setStorageFormat(PARTITIONED_TABLE.getStorage().getStorageFormat())\n                            .setLocation(PARTITIONED_TABLE.getStorage().getLocation())\n                            .setBucketProperty(Optional.of(new HiveBucketProperty(\n                                    ImmutableList.of(\"col1\"),\n                                    BUCKETING_V1,\n                                    partitionBucketCount.getAsInt(),\n                                    ImmutableList.of()))))\n                    .build());\n        }\n\n        SchemaTableName tableName = new SchemaTableName(\"testSchema\", \"table_name\");\n        BackgroundHiveSplitLoader backgroundHiveSplitLoader = new BackgroundHiveSplitLoader(\n                partition.isPresent() ? PARTITIONED_TABLE : SIMPLE_TABLE,\n                ImmutableList.of(new HivePartitionMetadata(\n                        partition.isPresent() ? new HivePartition(tableName, \"partitionColumn=1\", ImmutableMap.of()) : new HivePartition(tableName),\n                        partition,\n                        TableToPartitionMapping.empty())),\n                TupleDomain.all(),\n                TupleDomain::all,\n                TYPE_MANAGER,\n                createBucketSplitInfo(\n                        Optional.of(new HiveBucketHandle(BUCKET_COLUMN_HANDLES, BUCKETING_V1, tableBucketCount, tableBucketCount)),\n                        bucketFilter),\n                SESSION,\n                new TestingHdfsEnvironment(files),\n                new NamenodeStats(),\n                new CachingDirectoryLister(new HiveConfig()),\n                EXECUTOR,\n                2,\n                false,\n                false,\n                Optional.empty());\n\n        HiveSplitSource hiveSplitSource = hiveSplitSource(backgroundHiveSplitLoader);\n        backgroundHiveSplitLoader.start(hiveSplitSource);\n        return drain(hiveSplitSource).stream()\n                .map(path -> new Path(path).getName())\n                .collect(toImmutableList());\n    }\n"
}
~~~

**Result 14**

~~~
Edited presto-hive/src/test/java/io/prestosql/plugin/hive/TestBackgroundHiveSplitLoader.java (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 15. edit

~~~
{
 "path": "presto-hive/src/test/java/io/prestosql/plugin/hive/TestBackgroundHiveSplitLoader.java",
 "old": "import io.prestosql.plugin.hive.metastore.Column;\n",
 "new": "import io.prestosql.plugin.hive.metastore.Column;\nimport io.prestosql.plugin.hive.metastore.Partition;\n"
}
~~~

**Result 15**

~~~
Edited presto-hive/src/test/java/io/prestosql/plugin/hive/TestBackgroundHiveSplitLoader.java (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 16. edit

~~~
{
 "path": "presto-hive/src/test/java/io/prestosql/plugin/hive/TestBackgroundHiveSplitLoader.java",
 "old": "import java.util.ArrayList;\n",
 "new": "import java.util.ArrayList;\nimport java.util.Arrays;\n"
}
~~~

**Result 16**

~~~
Edited presto-hive/src/test/java/io/prestosql/plugin/hive/TestBackgroundHiveSplitLoader.java (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 17. edit

~~~
{
 "path": "presto-hive/src/test/java/io/prestosql/plugin/hive/TestBackgroundHiveSplitLoader.java",
 "old": "import static io.prestosql.plugin.hive.HiveStorageFormat.CSV;\n",
 "new": "import static io.prestosql.plugin.hive.HiveErrorCode.HIVE_INVALID_BUCKET_FILES;\nimport static io.prestosql.plugin.hive.HiveStorageFormat.CSV;\n"
}
~~~

**Result 17**

~~~
Edited presto-hive/src/test/java/io/prestosql/plugin/hive/TestBackgroundHiveSplitLoader.java (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 18. edit

~~~
{
 "path": "presto-hive/src/test/java/io/prestosql/plugin/hive/TestBackgroundHiveSplitLoader.java",
 "old": "import static io.prestosql.spi.type.VarcharType.VARCHAR;\n",
 "new": "import static io.prestosql.spi.type.VarcharType.VARCHAR;\nimport static io.prestosql.testing.assertions.PrestoExceptionAssert.assertPrestoExceptionThrownBy;\n"
}
~~~

**Result 18**

~~~
Edited presto-hive/src/test/java/io/prestosql/plugin/hive/TestBackgroundHiveSplitLoader.java (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 19. bash

~~~
cd /testbed/presto-hive/src; M=main/java/io/prestosql/plugin/hive; for f in HdfsEnvironment HiveSplitSource HiveSessionProperties HivePartitionManager HiveConfig HiveType HiveColumnHandle CachingDirectoryLister HiveStorageFormat HiveSplit metastore/Table metastore/Storage metastore/MetastoreUtil metastore/StorageFormat s3select/S3SelectPushdown util/ConfigurationUtils util/HiveUtil util/HiveBucketing util/HiveFileIterator util/InternalHiveSplitFactory HiveHdfsConfiguration HdfsConfigurationInitializer HdfsConfig AcidInfo HiveTypeTranslator HiveTypeName metastore/Partition HiveBucketProperty TableToPartitionMapping; do echo "== $f $(wc -l < $M/$f.java)"; grep -E "^import.*(hadoop\.hive|parquet|alluxio|amazonaws|avro|orc\.|plugin\.hive|rcfile)" $M/$f.java; done; cat test/java/io/prestosql/plugin/hive/HiveTestUtils.java | sed -n 60,260p
~~~

**Result 19**

~~~
exit code 0, 1.0s
== HdfsEnvironment 175
import io.prestosql.plugin.hive.authentication.GenericExceptionAction;
import io.prestosql.plugin.hive.authentication.HdfsAuthentication;
== HiveSplitSource 540
import io.prestosql.plugin.hive.InternalHiveSplit.InternalHiveBlock;
import io.prestosql.plugin.hive.util.AsyncQueue;
import io.prestosql.plugin.hive.util.AsyncQueue.BorrowResult;
import io.prestosql.plugin.hive.util.ThrottledAsyncQueue;
import static io.prestosql.plugin.hive.HiveErrorCode.HIVE_EXCEEDED_SPLIT_BUFFERING_LIMIT;
import static io.prestosql.plugin.hive.HiveErrorCode.HIVE_FILE_NOT_FOUND;
import static io.prestosql.plugin.hive.HiveErrorCode.HIVE_UNKNOWN_ERROR;
import static io.prestosql.plugin.hive.HiveSessionProperties.getMaxInitialSplitSize;
import static io.prestosql.plugin.hive.HiveSessionProperties.getMaxSplitSize;
import static io.prestosql.plugin.hive.HiveSplitSource.StateKind.CLOSED;
import static io.prestosql.plugin.hive.HiveSplitSource.StateKind.FAILED;
import static io.prestosql.plugin.hive.HiveSplitSource.StateKind.INITIAL;
import static io.prestosql.plugin.hive.HiveSplitSource.StateKind.NO_MORE_SPLITS;
== HiveSessionProperties 638
import io.prestosql.orc.OrcWriteValidation.OrcWriteValidationMode;
import io.prestosql.plugin.hive.orc.OrcReaderConfig;
import io.prestosql.plugin.hive.orc.OrcWriterConfig;
import io.prestosql.plugin.hive.parquet.ParquetReaderConfig;
import io.prestosql.plugin.hive.parquet.ParquetWriterConfig;
import static io.prestosql.plugin.hive.HiveSessionProperties.InsertExistingPartitionsBehavior.APPEND;
import static io.prestosql.plugin.hive.HiveSessionProperties.InsertExistingPartitionsBehavior.ERROR;
== HivePartitionManager 387
import io.prestosql.plugin.hive.authentication.HiveIdentity;
import io.prestosql.plugin.hive.metastore.SemiTransactionalHiveMetastore;
import io.prestosql.plugin.hive.metastore.Table;
import io.prestosql.plugin.hive.util.HiveBucketing.HiveBucketFilter;
import io.prestosql.plugin.hive.util.Optionals;
import org.apache.hadoop.hive.common.FileUtils;
import static io.prestosql.plugin.hive.HiveErrorCode.HIVE_EXCEEDED_PARTITION_LIMIT;
import static io.prestosql.plugin.hive.metastore.MetastoreUtil.toPartitionName;
import static io.prestosql.plugin.hive.util.HiveBucketing.getHiveBucketFilter;
import static io.prestosql.plugin.hive.util.HiveUtil.parsePartitionValue;
== HiveConfig 938
== HiveType 345
import io.prestosql.plugin.hive.metastore.StorageFormat;
import org.apache.hadoop.hive.serde2.typeinfo.CharTypeInfo;
import org.apache.hadoop.hive.serde2.typeinfo.DecimalTypeInfo;
import org.apache.hadoop.hive.serde2.typeinfo.ListTypeInfo;
import org.apache.hadoop.hive.serde2.typeinfo.MapTypeInfo;
import org.apache.hadoop.hive.serde2.typeinfo.PrimitiveTypeInfo;
import org.apache.hadoop.hive.serde2.typeinfo.StructTypeInfo;
import org.apache.hadoop.hive.serde2.typeinfo.TypeInfo;
import org.apache.hadoop.hive.serde2.typeinfo.UnionTypeInfo;
import org.apache.hadoop.hive.serde2.typeinfo.VarcharTypeInfo;
import static io.prestosql.plugin.hive.HiveStorageFormat.AVRO;
import static io.prestosql.plugin.hive.HiveStorageFormat.ORC;
import static org.apache.hadoop.hive.serde2.objectinspector.ObjectInspector.Category;
import static org.apache.hadoop.hive.serde2.typeinfo.TypeInfoFactory.binaryTypeInfo;
import static org.apache.hadoop.hive.serde2.typeinfo.TypeInfoFactory.booleanTypeInfo;
import static org.apache.hadoop.hive.serde2.typeinfo.TypeInfoFactory.byteTypeInfo;
import static org.apache.hadoop.hive.serde2.typeinfo.TypeInfoFactory.dateTypeInfo;
import static org.apache.hadoop.hive.serde2.typeinfo.TypeInfoFactory.doubleTypeInfo;
import static org.apache.hadoop.hive.serde2.typeinfo.TypeInfoFactory.floatTypeInfo;
import static org.apache.hadoop.hive.serde2.typeinfo.TypeInfoFactory.intTypeInfo;
import static org.apache.hadoop.hive.serde2.typeinfo.TypeInfoFactory.longTypeInfo;
import static org.apache.hadoop.hive.serde2.typeinfo.TypeInfoFactory.shortTypeInfo;
import static org.apache.hadoop.hive.serde2.typeinfo.TypeInfoFactory.stringTypeInfo;
import static org.apache.hadoop.hive.serde2.typeinfo.TypeInfoFactory.timestampTypeInfo;
import static org.apache.hadoop.hive.serde2.typeinfo.TypeInfoUtils.getTypeInfoFromTypeString;
import static org.apache.hadoop.hive.serde2.typeinfo.TypeInfoUtils.getTypeInfosFromTypeString;
== HiveColumnHandle 311
import static io.prestosql.plugin.hive.HiveColumnHandle.ColumnType.PARTITION_KEY;
import static io.prestosql.plugin.hive.HiveColumnHandle.ColumnType.SYNTHESIZED;
import static io.prestosql.plugin.hive.HiveType.HIVE_INT;
import static io.prestosql.plugin.hive.HiveType.HIVE_LONG;
import static io.prestosql.plugin.hive.HiveType.HIVE_STRING;
== CachingDirectoryLister 179
import io.prestosql.plugin.hive.metastore.Table;
== HiveStorageFormat 172
import org.apache.hadoop.hive.ql.io.HiveIgnoreKeyTextOutputFormat;
import org.apache.hadoop.hive.ql.io.HiveSequenceFileOutputFormat;
import org.apache.hadoop.hive.ql.io.RCFileInputFormat;
import org.apache.hadoop.hive.ql.io.RCFileOutputFormat;
import org.apache.hadoop.hive.ql.io.avro.AvroContainerInputFormat;
import org.apache.hadoop.hive.ql.io.avro.AvroContainerOutputFormat;
import org.apache.hadoop.hive.ql.io.orc.OrcInputFormat;
import org.apache.hadoop.hive.ql.io.orc.OrcOutputFormat;
import org.apache.hadoop.hive.ql.io.orc.OrcSerde;
import org.apache.hadoop.hive.ql.io.parquet.MapredParquetInputFormat;
import org.apache.hadoop.hive.ql.io.parquet.MapredParquetOutputFormat;
import org.apache.hadoop.hive.ql.io.parquet.serde.ParquetHiveSerDe;
import org.apache.hadoop.hive.serde2.OpenCSVSerde;
import org.apache.hadoop.hive.serde2.avro.AvroSerDe;
import org.apache.hadoop.hive.serde2.columnar.ColumnarSerDe;
import org.apache.hadoop.hive.serde2.columnar.LazyBinaryColumnarSerDe;
import org.apache.hadoop.hive.serde2.lazy.LazySimpleSerDe;
import org.apache.hadoop.hive.serde2.objectinspector.ObjectInspector.Category;
import org.apache.hadoop.hive.serde2.objectinspector.PrimitiveObjectInspector.PrimitiveCategory
...[10679 characters omitted]...
ache.hadoop.hive.serde2.typeinfo.DecimalTypeInfo;
import org.apache.hadoop.hive.serde2.typeinfo.TypeInfo;
import static io.prestosql.plugin.hive.HiveType.HIVE_BINARY;
import static io.prestosql.plugin.hive.HiveType.HIVE_BOOLEAN;
import static io.prestosql.plugin.hive.HiveType.HIVE_BYTE;
import static io.prestosql.plugin.hive.HiveType.HIVE_DATE;
import static io.prestosql.plugin.hive.HiveType.HIVE_DOUBLE;
import static io.prestosql.plugin.hive.HiveType.HIVE_FLOAT;
import static io.prestosql.plugin.hive.HiveType.HIVE_INT;
import static io.prestosql.plugin.hive.HiveType.HIVE_LONG;
import static io.prestosql.plugin.hive.HiveType.HIVE_SHORT;
import static io.prestosql.plugin.hive.HiveType.HIVE_STRING;
import static io.prestosql.plugin.hive.HiveType.HIVE_TIMESTAMP;
import static io.prestosql.plugin.hive.util.HiveUtil.isArrayType;
import static io.prestosql.plugin.hive.util.HiveUtil.isMapType;
import static io.prestosql.plugin.hive.util.HiveUtil.isRowType;
import static org.apache.hadoop.hive.serde2.typeinfo.TypeInfoFactory.getCharTypeInfo;
import static org.apache.hadoop.hive.serde2.typeinfo.TypeInfoFactory.getListTypeInfo;
import static org.apache.hadoop.hive.serde2.typeinfo.TypeInfoFactory.getMapTypeInfo;
import static org.apache.hadoop.hive.serde2.typeinfo.TypeInfoFactory.getStructTypeInfo;
import static org.apache.hadoop.hive.serde2.typeinfo.TypeInfoFactory.getVarcharTypeInfo;
== HiveTypeName 73
== metastore/Partition 217
== HiveBucketProperty 132
import io.prestosql.plugin.hive.metastore.SortingColumn;
import io.prestosql.plugin.hive.util.HiveBucketing;
import io.prestosql.plugin.hive.util.HiveBucketing.BucketingVersion;
import org.apache.hadoop.hive.metastore.api.StorageDescriptor;
import static io.prestosql.plugin.hive.HiveErrorCode.HIVE_INVALID_METADATA;
== TableToPartitionMapping 123
import java.util.List;
import java.util.Optional;
import java.util.Set;

import static com.google.common.collect.ImmutableList.toImmutableList;
import static io.airlift.units.DataSize.Unit.MEGABYTE;
import static io.prestosql.metadata.MetadataManager.createTestMetadataManager;
import static io.prestosql.spi.function.InvocationConvention.InvocationArgumentConvention.NULL_FLAG;
import static io.prestosql.spi.function.InvocationConvention.InvocationReturnConvention.FAIL_ON_NULL;
import static io.prestosql.spi.function.OperatorType.IS_DISTINCT_FROM;
import static io.prestosql.spi.type.Decimals.encodeScaledValue;

public final class HiveTestUtils
{
    private HiveTestUtils() {}

    public static final ConnectorSession SESSION = getHiveSession(new HiveConfig());

    private static final Metadata METADATA = createTestMetadataManager();
    public static final TypeManager TYPE_MANAGER = new InternalTypeManager(METADATA);

    public static final HdfsEnvironment HDFS_ENVIRONMENT = createTestHdfsEnvironment();

    public static final PageSorter PAGE_SORTER = new PagesIndexPageSorter(new PagesIndex.TestingFactory(false));

    public static ConnectorSession getHiveSession(HiveConfig hiveConfig)
    {
        return getHiveSession(hiveConfig, new OrcReaderConfig());
    }

    public static TestingConnectorSession getHiveSession(HiveConfig hiveConfig, OrcReaderConfig orcReaderConfig)
    {
        return TestingConnectorSession.builder()
                .setPropertyMetadata(getHiveSessionProperties(hiveConfig, orcReaderConfig).getSessionProperties())
                .build();
    }

    public static TestingConnectorSession getHiveSession(HiveConfig hiveConfig, ParquetWriterConfig parquetWriterConfig)
    {
        return TestingConnectorSession.builder()
                .setPropertyMetadata(getHiveSessionProperties(hiveConfig, parquetWriterConfig).getSessionProperties())
                .build();
    }

    public static HiveSessionProperties getHiveSessionProperties(HiveConfig hiveConfig)
    {
        return getHiveSessionProperties(hiveConfig, new OrcReaderConfig());
    }

    public static HiveSessionProperties getHiveSessionProperties(HiveConfig hiveConfig, OrcReaderConfig orcReaderConfig)
    {
        return getHiveSessionProperties(hiveConfig, new RubixEnabledConfig(), orcReaderConfig);
    }

    public static HiveSessionProperties getHiveSessionProperties(HiveConfig hiveConfig, RubixEnabledConfig rubixEnabledConfig, OrcReaderConfig orcReaderConfig)
    {
        return new HiveSessionProperties(
                hiveConfig,
                orcReaderConfig,
                new OrcWriterConfig(),
                new ParquetReaderConfig(),
                new ParquetWriterConfig());
    }

    public static HiveSessionProperties getHiveSessionProperties(HiveConfig hiveConfig, ParquetWriterConfig parquetWriterConfig)
    {
        return new HiveSessionProperties(
                hiveConfig,
                new OrcReaderConfig(),
                new OrcWriterConfig(),
                new ParquetReaderConfig(),
                parquetWriterConfig);
    }

    public static Set<HivePageSourceFactory> getDefaultHivePageSourceFactories(HdfsEnvironment hdfsEnvironment)
    {
        FileFormatDataSourceStats stats = new FileFormatDataSourceStats();
        return ImmutableSet.<HivePageSourceFactory>builder()
                .add(new RcFilePageSourceFactory(TYPE_MANAGER, hdfsEnvironment, stats))
                .add(new OrcPageSourceFactory(new OrcReaderConfig(), hdfsEnvironment, stats))
                .add(new ParquetPageSourceFactory(hdfsEnvironment, stats, new ParquetReaderConfig()))
                .build();
    }

    public static Set<HiveRecordCursorProvider> getDefaultHiveRecordCursorProviders(HiveConfig hiveConfig, HdfsEnvironment hdfsEnvironment)
    {
        return ImmutableSet.<HiveRecordCursorProvider>builder()
                .add(new S3SelectRecordCursorProvider(hdfsEnvironment, new PrestoS3ClientFactory(hiveConfig)))
                .build();
    }

    public static Set<HiveFileWriterFactory> getDefaultHiveFileWriterFactories(HiveConfig hiveConfig, HdfsEnvironment hdfsEnvironment)
    {
        return ImmutableSet.<HiveFileWriterFactory>builder()
                .add(new RcFileFileWriterFactory(hdfsEnvironment, TYPE_MANAGER, new NodeVersion("test_version"), hiveConfig, new FileFormatDataSourceStats()))
                .add(getDefaultOrcFileWriterFactory(hiveConfig, hdfsEnvironment))
                .build();
    }

    public static OrcFileWriterFactory getDefaultOrcFileWriterFactory(HiveConfig hiveConfig, HdfsEnvironment hdfsEnvironment)
    {
        return new OrcFileWriterFactory(
                hdfsEnvironment,
                TYPE_MANAGER,
                new NodeVersion("test_version"),
                hiveConfig,
                new OrcWriterConfig(),
                new FileFormatDataSourceStats(),
                new OrcWriterConfig());
    }

    public static List<Type> getTypes(List<? extends ColumnHandle> columnHandles)
    {
        ImmutableList.Builder<Type> types = ImmutableList.builder();
        for (ColumnHandle columnHandle : columnHandles) {
            types.add(((HiveColumnHandle) columnHandle).getType());
        }
        return types.build();
    }

    public static HiveRecordCursorProvider createGenericHiveRecordCursorProvider(HdfsEnvironment hdfsEnvironment)
    {
        return new GenericHiveRecordCursorProvider(hdfsEnvironment, DataSize.of(100, MEGABYTE));
    }

    private static HdfsEnvironment createTestHdfsEnvironment()
    {
        HdfsConfiguration hdfsConfig = new HiveHdfsConfiguration(
                new HdfsConfigurationInitializer(
                        new HdfsConfig(),
                        ImmutableSet.of(
                                new PrestoS3ConfigurationInitializer(new HiveS3Config()),
                                new GoogleGcsConfigurationInitializer(new HiveGcsConfig()),
                                new PrestoAzureConfigurationInitializer(new HiveAzureConfig()))),
                ImmutableSet.of());
        return new HdfsEnvironment(hdfsConfig, new HdfsConfig(), new NoHdfsAuthentication());
    }

    public static MapType mapType(Type keyType, Type valueType)
    {
        return (MapType) METADATA.getParameterizedType(StandardTypes.MAP, ImmutableList.of(
                TypeSignatureParameter.typeParameter(keyType.getTypeSignature()),
                TypeSignatureParameter.typeParameter(valueType.getTypeSignature())));
    }

    public static ArrayType arrayType(Type elementType)
    {
        return (ArrayType) METADATA.getParameterizedType(
                StandardTypes.ARRAY,
                ImmutableList.of(TypeSignatureParameter.typeParameter(elementType.getTypeSignature())));
    }

    public static RowType rowType(List<NamedTypeSignature> elementTypeSignatures)
    {
        return (RowType) METADATA.getParameterizedType(
                StandardTypes.ROW,
                ImmutableList.copyOf(elementTypeSignatures.stream()
                        .map(TypeSignatureParameter::namedTypeParameter)
                        .collect(toImmutableList())));
    }

    public static Long shortDecimal(String value)
    {
        return new BigDecimal(value).unscaledValue().longValueExact();
    }

    public static Slice longDecimal(String value)
    {
        return encodeScaledValue(new BigDecimal(value));
    }

    public static MethodHandle distinctFromOperator(Type type)
    {
        ResolvedFunction function = METADATA.resolveOperator(IS_DISTINCT_FROM, ImmutableList.of(type, type));
        InvocationConvention invocationConvention = new InvocationConvention(ImmutableList.of(NULL_FLAG, NULL_FLAG), FAIL_ON_NULL, false, false);
        return METADATA.getScalarFunctionInvoker(function, Optional.of(invocationConvention)).getMethodHandle();
    }

    public static boolean isDistinctFrom(MethodHandle handle, Block left, Block right)
    {
        try {
            return (boolean) handle.invokeExact(left, left == null, right, right == null);
        }
        catch (Throwable t) {
            throw new AssertionError(t);
        }
    }
}

~~~

**Assistant**

~~~
Now the source fix. The check goes after the name-to-bucket mapping is final, so the legacy fallback, which numbers files by sorted position, isn't affected.
~~~

#### 20. edit

~~~
{
 "path": "presto-hive/src/main/java/io/prestosql/plugin/hive/BackgroundHiveSplitLoader.java",
 "old": "            break;\n        }\n\n        // convert files internal splits",
 "new": "            break;\n        }\n\n        // files for buckets beyond the declared bucket count would never be read, so fail rather than silently ignoring them\n        bucketFiles.forEach((bucketNumber, file) -> {\n            if (bucketNumber >= partitionBucketCount) {\n                throw new PrestoException(HIVE_INVALID_BUCKET_FILES, format(\n                        \"Hive table '%s' is corrupt. File '%s' is for bucket %s, but bucket numbers must be less than the declared bucket count (%s) for partition: %s\",\n                        table.getSchemaTableName(),\n                        file.getPath().getName(),\n                        bucketNumber,\n                        partitionBucketCount,\n                        splitFactory.getPartitionName()));\n            }\n        });\n\n        // convert files internal splits"
}
~~~

**Result 20**

~~~
Edited presto-hive/src/main/java/io/prestosql/plugin/hive/BackgroundHiveSplitLoader.java (1 replacement(s)).
~~~

#### 21. bash

~~~
cd /testbed/presto-hive/src/main/java/io/prestosql/plugin/hive; grep -n "HiveUtil\|MetastoreUtil\|HiveSessionProperties\|HiveType\b\|HiveTypeName\|HiveStorageFormat" HiveSplitSource.java HiveSplit.java InternalHiveSplit.java HiveColumnHandle.java util/InternalHiveSplitFactory.java util/HiveFileIterator.java CachingDirectoryLister.java metastore/*.java| grep -v "metastore/\(thrift\|glue\)" | cut -c1-170 | head -90; grep -n "AcidUtils\|FileUtils\|ValidWriteIdList" BackgroundHiveSplitLoader.java | head -40; grep -n "getInputFormat\|getHiveSchema\|partitionMatches\|shouldEnablePushdown\|toJobConf\|getPartitionKeyColumnHandles\|getPartitionLocation\|checkCondition" BackgroundHiveSplitLoader.java; sed -n 14,80p util/HiveBucketing.java | grep import; cat HiveHdfsConfiguration.java HdfsConfigurationInitializer.java | grep import
~~~

**Result 21**

~~~
exit code 0, 0.2s
HiveSplitSource.java:57:import static io.prestosql.plugin.hive.HiveSessionProperties.getMaxInitialSplitSize;
HiveSplitSource.java:58:import static io.prestosql.plugin.hive.HiveSessionProperties.getMaxSplitSize;
HiveColumnHandle.java:28:import static io.prestosql.plugin.hive.HiveType.HIVE_INT;
HiveColumnHandle.java:29:import static io.prestosql.plugin.hive.HiveType.HIVE_LONG;
HiveColumnHandle.java:30:import static io.prestosql.plugin.hive.HiveType.HIVE_STRING;
HiveColumnHandle.java:47:    public static final HiveType PATH_HIVE_TYPE = HIVE_STRING;
HiveColumnHandle.java:52:    public static final HiveType BUCKET_HIVE_TYPE = HIVE_INT;
HiveColumnHandle.java:57:    public static final HiveType FILE_SIZE_TYPE = HIVE_LONG;
HiveColumnHandle.java:62:    // TODO introduce HiveType.HIVE_TIMESTAMP_WITH_TIME_ZONE
HiveColumnHandle.java:63:    public static final HiveType FILE_MODIFIED_TIME_TYPE = HiveType.HIVE_TIMESTAMP;
HiveColumnHandle.java:68:    public static final HiveType PARTITION_HIVE_TYPE = HIVE_STRING;
HiveColumnHandle.java:83:    private final HiveType baseHiveType;
HiveColumnHandle.java:97:            @JsonProperty("baseHiveType") HiveType baseHiveType,
HiveColumnHandle.java:106:        this.baseHiveType = requireNonNull(baseHiveType, "baseHiveType is null");
HiveColumnHandle.java:120:            HiveType hiveType,
HiveColumnHandle.java:130:        return isBaseColumn() ? this : createBaseColumn(baseColumnName, baseHiveColumnIndex, baseHiveType, baseType, columnType, comment);
HiveColumnHandle.java:145:    public HiveType getBaseHiveType()
HiveColumnHandle.java:147:        return baseHiveType;
HiveColumnHandle.java:168:    public HiveType getHiveType()
HiveColumnHandle.java:170:        return hiveColumnProjectionInfo.map(HiveColumnProjectionInfo::getHiveType).orElse(baseHiveType);
HiveColumnHandle.java:217:        return Objects.hash(baseColumnName, baseHiveColumnIndex, baseHiveType, baseType, hiveColumnProjectionInfo, columnType, comment);
HiveColumnHandle.java:232:                Objects.equals(this.baseHiveType, other.baseHiveType) &&
HiveColumnHandle.java:243:        return name + ":" + getHiveType() + ":" + columnType;
util/InternalHiveSplitFactory.java:51:import static io.prestosql.plugin.hive.util.HiveUtil.isSplittable;
metastore/Column.java:18:import io.prestosql.plugin.hive.HiveType;
metastore/Column.java:32:    private final HiveType type;
metastore/Column.java:38:            @JsonProperty("type") HiveType type,
metastore/Column.java:53:    public HiveType getType()
metastore/HiveMetastore.java:17:import io.prestosql.plugin.hive.HiveType;
metastore/HiveMetastore.java:80:    void addColumn(HiveIdentity identity, String databaseName, String tableName, String columnName, HiveType columnType, String columnComm
metastore/HivePartitionName.java:27:import static io.prestosql.plugin.hive.util.HiveUtil.toPartitionValues;
metastore/MetastoreUtil.java:37:import static io.prestosql.plugin.hive.HiveStorageFormat.AVRO;
metastore/MetastoreUtil.java:56:public final class MetastoreUtil
metastore/MetastoreUtil.java:58:    private MetastoreUtil() {}
metastore/MetastoreUtil.java:150:            partTypesString.append(partKey.getType().getHiveTypeName().toString());
metastore/MetastoreUtil.java:232:            ddl.append(typeToThriftType(column.getType().getHiveTypeName().toString()));
metastore/PartitionWithStatistics.java:19:import static io.prestosql.plugin.hive.util.HiveUtil.toPartitionValues;
metastore/RecordingHiveMetastore.java:25:import io.prestosql.plugin.hive.HiveType;
metastore/RecordingHiveMetastore.java:351:    public void addColumn(HiveIdentity identity, String databaseName, String tableName, String columnName, HiveType columnType,
metastore/SemiTransactionalHiveMetastore.java:31:import io.prestosql.plugin.hive.HiveType;
metastore/SemiTransactionalHiveMetastore.java:87:import static io.prestosql.plugin.hive.util.HiveUtil.isPrestoView;
metastore/SemiTransactionalHiveMetastore.java:88:import static io.prestosql.plugin.hive.util.HiveUtil.toPartitionValues;
metastore/SemiTransactionalHiveMetastore.java:478:    public synchronized void addColumn(HiveIdentity identity, String databaseName, String tableName, String columnName,
metastore/StorageFormat.java:18:import io.prestosql.plugin.hive.HiveStorageFormat;
metastore/StorageFormat.java:88:    public static StorageFormat fromHiveStorageFormat(HiveStorageFormat hiveStorageFormat)
46:import org.apache.hadoop.hive.common.ValidWriteIdList;
47:import org.apache.hadoop.hive.ql.io.AcidUtils;
110:import static org.apache.hadoop.hive.common.FileUtils.HIDDEN_FILES_PATH_FILTER;
144:    private final Optional<ValidWriteIdList> validWriteIds;
181:            Optional<ValidWriteIdList> validWriteIds)
425:            if (AcidUtils.isTransactionalTable(table.getParameters())) {
438:        if (AcidUtils.isTransactionalTable(table.getParameters())) {
439:            AcidUtils.Directory directory = hdfsEnvironment.doAs(hdfsContext.getIdentity().getUser(), () -> AcidUtils.getAcidState(
446:            if (AcidUtils.isFullAcidTable(table.getParameters())) {
452:                if (baseOrDeltaPath != null && AcidUtils.OrcAcidVersion.getAcidVersionFromMetaFile(baseOrDeltaPath, fs) < 2) {
469:            for (AcidUtils.ParsedDelta delta : directory.getCurrentDirectories()) {
477:            for (AcidUtils.ParsedDelta delta : directory.getCurrentDirectories()) {
91:import static io.prestosql.plugin.hive.HivePartitionManager.partitionMatches;
93:import static io.prestosql.plugin.hive.metastore.MetastoreUtil.getHiveSchema;
94:import static io.prestosql.plugin.hive.metastore.MetastoreUtil.getPartitionLocation;
95:import static io.prestosql.plugin.hive.s3select.S3SelectPushdown.shouldEnablePushdownForTable;
96:import static io.prestosql.plugin.hive.util.ConfigurationUtils.toJobConf;
100:import static io.prestosql.plugin.hive.util.HiveUtil.checkCondition;
103:import static io.prestosql.plugin.hive.util.HiveUtil.getInputFormat;
104:import static io.prestosql.plugin.hive.util.HiveUtil.getPartitionKeyColumnHandles;
325:        List<HiveColumnHandle> partitionColumns = getPartitionKeyColumnHandles(table, typeManager);
326:        BooleanSupplier partitionMatchSupplier = () -> partitionMatches(partitionColumns, dynamicFilterSupplier.get(), hivePartition);
332:        Path path = new Path(getPartitionLocation(table, partition.getPartition()));
334:        InputFormat<?, ?> inputFormat = getInputFormat(configuration, schema, false);
336:        boolean s3SelectPushdownEnabled = shouldEnablePushdownForTable(session, table, path.toString(), partition.getPartition());
350:                TextInputFormat targetInputFormat = new TextInputFormat();
354:                JobConf targetJob = toJobConf(targetFilesystem.getConf());
361:                targetInputFormat.configure(targetJob);
365:                        () -> targetInputFormat.getSplits(targetJob, 0));
429:            JobConf jobConf = toJobConf(configuration);
698:        checkCondition(keys.size() == values.size(), HIVE_INVALID_METADATA, "Expected %s partition key values, but got %s", keys.size(), values.size());
706:            checkCondition(value != null, HIVE_INVALID_PARTITION_VALUE, "partition key value cannot be null for field: %s", name);
715:            return getHiveSchema(table);
717:        return getHiveSchema(partition.get(), table);
import com.fasterxml.jackson.annotation.JsonCreator;
import com.fasterxml.jackson.annotation.JsonProperty;
import com.google.common.annotations.VisibleForTesting;
import com.google.common.collect.ImmutableList;
import com.google.common.collect.ImmutableSet;
import io.prestosql.plugin.hive.HiveBucketHandle;
import io.prestosql.plugin.hive.HiveBucketProperty;
import io.prestosql.plugin.hive.HiveColumnHandle;
import io.prestosql.plugin.hive.HiveType;
import io.prestosql.plugin.hive.metastore.Column;
import io.prestosql.plugin.hive.metastore.Table;
import io.prestosql.spi.Page;
import io.prestosql.spi.PrestoException;
import io.prestosql.spi.StandardErrorCode;
import io.prestosql.spi.connector.ColumnHandle;
import io.prestosql.spi.predicate.Domain;
import io.prestosql.spi.predicate.NullableValue;
import io.prestosql.spi.predicate.TupleDomain;
import io.prestosql.spi.predicate.ValueSet;
import io.prestosql.spi.type.TypeManager;
import org.apache.hadoop.hive.serde2.typeinfo.ListTypeInfo;
import org.apache.hadoop.hive.serde2.typeinfo.MapTypeInfo;
import org.apache.hadoop.hive.serde2.typeinfo.PrimitiveTypeInfo;
import org.apache.hadoop.hive.serde2.typeinfo.TypeInfo;
import java.util.HashMap;
import java.util.HashSet;
import java.util.List;
import java.util.Map;
import java.util.Objects;
import java.util.Optional;
import java.util.Set;
import java.util.stream.Collectors;
import static com.google.common.collect.ImmutableList.toImmutableList;
import static com.google.common.collect.Lists.cartesianProduct;
import static io.prestosql.plugin.hive.HiveColumnHandle.BUCKET_COLUMN_NAME;
import static io.prestosql.plugin.hive.HiveErrorCode.HIVE_INVALID_METADATA;
import static io.prestosql.plugin.hive.util.HiveBucketing.BucketingVersion.BUCKETING_V1;
import static io.prestosql.plugin.hive.util.HiveBucketing.BucketingVersion.BUCKETING_V2;
import static io.prestosql.plugin.hive.util.HiveUtil.getRegularColumnHandles;
import static java.lang.String.format;
import static java.util.Map.Entry;
import static java.util.function.Function.identity;
import static org.apache.hadoop.hive.metastore.api.hive_metastoreConstants.TABLE_BUCKETING_VERSION;
import static org.apache.hadoop.hive.serde2.objectinspector.PrimitiveObjectInspector.PrimitiveCategory.TIMESTAMP;
import com.google.common.collect.ImmutableSet;
import io.prestosql.plugin.hive.HdfsEnvironment.HdfsContext;
import org.apache.hadoop.conf.Configuration;
import javax.inject.Inject;
import java.net.URI;
import java.util.Set;
import static io.prestosql.plugin.hive.util.ConfigurationUtils.copy;
import static io.prestosql.plugin.hive.util.ConfigurationUtils.getInitialConfiguration;
import static java.util.Objects.requireNonNull;
import com.google.common.annotations.VisibleForTesting;
import com.google.common.collect.ImmutableList;
import com.google.common.collect.ImmutableSet;
import com.google.common.net.HostAndPort;
import io.airlift.units.Duration;
import io.prestosql.hadoop.SocksSocketFactory;
import org.apache.hadoop.conf.Configuration;
import org.apache.hadoop.hdfs.client.HdfsClientConfigKeys;
import org.apache.hadoop.net.DNSToSwitchMapping;
import javax.inject.Inject;
import javax.net.SocketFactory;
import java.util.List;
import java.util.Set;
import static com.google.common.base.Preconditions.checkArgument;
import static io.prestosql.plugin.hive.util.ConfigurationUtils.copy;
import static io.prestosql.plugin.hive.util.ConfigurationUtils.readConfiguration;
import static java.lang.Math.toIntExact;
import static java.util.Objects.requireNonNull;
import static org.apache.hadoop.fs.CommonConfigurationKeys.IPC_PING_INTERVAL_KEY;
import static org.apache.hadoop.fs.CommonConfigurationKeysPublic.HADOOP_RPC_PROTECTION;
import static org.apache.hadoop.fs.CommonConfigurationKeysPublic.HADOOP_RPC_SOCKET_FACTORY_CLASS_DEFAULT_KEY;
import static org.apache.hadoop.fs.CommonConfigurationKeysPublic.HADOOP_SOCKS_SERVER_KEY;
import static org.apache.hadoop.fs.CommonConfigurationKeysPublic.IPC_CLIENT_CONNECT_MAX_RETRIES_KEY;
import static org.apache.hadoop.fs.CommonConfigurationKeysPublic.IPC_CLIENT_CONNECT_TIMEOUT_KEY;
import static org.apache.hadoop.fs.CommonConfigurationKeysPublic.NET_TOPOLOGY_NODE_SWITCH_MAPPING_IMPL_KEY;
import static org.apache.hadoop.hdfs.client.HdfsClientConfigKeys.DFS_CLIENT_KEY_PROVIDER_CACHE_EXPIRY_MS;
import static org.apache.hadoop.hdfs.client.HdfsClientConfigKeys.DFS_CLIENT_SOCKET_TIMEOUT_KEY;
import static org.apache.hadoop.hdfs.client.HdfsClientConfigKeys.DFS_DOMAIN_SOCKET_PATH_KEY;

~~~

**Assistant**

~~~
Next, the stubs, all in `/tmp/w` outside the repo. The loader, split source, file iterator, split factory and test class stay the real sources.
~~~

#### 22. bash

~~~
cd /testbed/presto-hive/src; sed -n 60,140p main/java/io/prestosql/plugin/hive/HiveBucketProperty.java; grep -n "static.*(" main/java/io/prestosql/plugin/hive/util/HiveUtil.java | grep "isSplittable\|getInputFormat\|getHeaderCount\|getFooterCount\|checkCondition\|getPartitionKeyColumnHandles\|getRegularColumnHandles"; grep -n "static.*(" main/java/io/prestosql/plugin/hive/metastore/MetastoreUtil.java | grep "getHiveSchema\|getPartitionLocation"; grep -n "shouldEnablePushdownForTable" main/java/io/prestosql/plugin/hive/s3select/S3SelectPushdown.java; grep -n "partitionMatches(" main/java/io/prestosql/plugin/hive/HivePartitionManager.java; grep -n "HiveSessionProperties\." -r main/java/io/prestosql/plugin/hive/util/InternalHiveSplitFactory.java; grep import main/java/io/prestosql/plugin/hive/util/InternalHiveSplitFactory.java main/java/io/prestosql/plugin/hive/util/HiveFileIterator.java main/java/io/prestosql/plugin/hive/util/ConfigurationUtils.java | cut -d: -f2; sed -n 40,75p main/java/io/prestosql/plugin/hive/HiveBucketHandle.java; sed -n 45,80p main/java/io/prestosql/plugin/hive/HiveHdfsConfiguration.java;sed -n 60,100p main/java/io/prestosql/plugin/hive/metastore/StorageFormat.java; sed -n 158,190p test/java/io/prestosql/plugin/hive/TestBackgroundHiveSplitLoader.java
~~~

**Result 22**

~~~
exit code 0, 0.3s
            // In Hive, a table is considered as not bucketed when its bucketCols is set but its numBucket is not set.
            return Optional.empty();
        }
        if (!bucketColsSet) {
            throw new PrestoException(HIVE_INVALID_METADATA, "Table/partition metadata has 'numBuckets' set, but 'bucketCols' is not set: " + tablePartitionName);
        }
        List<SortingColumn> sortedBy = ImmutableList.of();
        if (storageDescriptor.isSetSortCols()) {
            sortedBy = storageDescriptor.getSortCols().stream()
                    .map(order -> SortingColumn.fromMetastoreApiOrder(order, tablePartitionName))
                    .collect(toImmutableList());
        }
        BucketingVersion bucketingVersion = HiveBucketing.getBucketingVersion(tableParameters);
        return Optional.of(new HiveBucketProperty(storageDescriptor.getBucketCols(), bucketingVersion, storageDescriptor.getNumBuckets(), sortedBy));
    }

    @JsonProperty
    public List<String> getBucketedBy()
    {
        return bucketedBy;
    }

    @JsonProperty
    public BucketingVersion getBucketingVersion()
    {
        return bucketingVersion;
    }

    @JsonProperty
    public int getBucketCount()
    {
        return bucketCount;
    }

    @JsonProperty
    public List<SortingColumn> getSortedBy()
    {
        return sortedBy;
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
        HiveBucketProperty that = (HiveBucketProperty) o;
        return bucketingVersion == that.bucketingVersion &&
                bucketCount == that.bucketCount &&
                Objects.equals(bucketedBy, that.bucketedBy) &&
                Objects.equals(sortedBy, that.sortedBy);
    }

    @Override
    public int hashCode()
    {
        return Objects.hash(bucketedBy, bucketingVersion, bucketCount, sortedBy);
    }

    @Override
    public String toString()
    {
        return toStringHelper(this)
                .add("bucketedBy", bucketedBy)
                .add("bucketingVersion", bucketingVersion)
                .add("bucketCount", bucketCount)
                .add("sortedBy", sortedBy)
                .toString();
    }
}
318:    public static InputFormat<?, ?> getInputFormat(Configuration configuration, Properties schema, boolean symlinkTarget)
342:    private static Class<? extends InputFormat<?, ?>> getInputFormatClass(JobConf conf, String inputFormatName)
355:    public static String getInputFormatName(Properties schema)
373:    public static boolean isSplittable(InputFormat<?, ?> inputFormat, FileSystem fileSystem, Path path)
912:    public static List<HiveColumnHandle> getRegularColumnHandles(Table table, TypeManager typeManager)
929:    public static List<HiveColumnHandle> getPartitionKeyColumnHandles(Table table, TypeManager typeManager)
945:    public static void checkCondition(boolean condition, ErrorCodeSupplier errorCode, String formatString, Object... args)
1034:    public static int getHeaderCount(Properties schema)
1039:    public static int getFooterCount(Properties schema)
60:    public static Properties getHiveSchema(Table table)
73:    public static Properties getHiveSchema(Partition partition, Table table)
86:    private static Properties getHiveSchema(
208:    public static String getPartitionLocation(Table table, Optional<Partition> partition)
145:    public static boolean shouldEnablePushdownForTable(ConnectorSession session, Table table, String path, Optional<Partition> optionalPartition)
160:        return shouldEnablePushdownForTable(table, path, schema);
163:    private static boolean shouldEnablePushdownForTable(Table table, String path, Properties schema)
152:                    .filter(partition -> partitionMatches(partitionColumns, effectivePredicate, predicate, partition))
248:        if (partitionMatches(partitionColumns, constraintSummary, constraint, partition)) {
254:    private boolean partitionMatches(List<HiveColumnHandle> partitionColumns, TupleDomain<ColumnHandle> constraintSummary, Predicate<Map<ColumnHandle, NullableValue>> constraint, HivePartition partition)
256:        return partitionMatches(partitionColumns, constraintSummary, partition) && constraint.test(partition.getKeys());
259:    public static boolean partitionMatches(List<HiveColumnHandle> partitionColumns, TupleDomain<ColumnHandle> constraintSummary, HivePartition partition)
import com.google.common.collect.ImmutableList;
import io.prestosql.plugin.hive.AcidInfo;
import io.prestosql.plugin.hive.HiveColumnHandle;
import io.prestosql.plugin.hive.HivePartitionKey;
import io.prestosql.plugin.hive.HiveSplit.BucketConversion;
import io.prestosql.plugin.hive.InternalHiveSplit;
import io.prestosql.plugin.hive.InternalHiveSplit.InternalHiveBlock;
import io.prestosql.plugin.hive.TableToPartitionMapping;
import io.prestosql.plugin.hive.s3select.S3SelectPushdown;
import io.prestosql.spi.HostAddress;
import io.prestosql.spi.predicate.Domain;
import io.prestosql.spi.predicate.TupleDomain;
import org.apache.hadoop.fs.BlockLocation;
import org.apache.hadoop.fs.FileStatus;
import org.apache.hadoop.fs.FileSystem;
import org.apache.hadoop.fs.LocatedFileStatus;
import org.apache.hadoop.fs.Path;
import org.apache.hadoop.mapred.FileSplit;
import org.apache.hadoop.mapred.InputFormat;
import java.io.IOException;
import java.io.UncheckedIOException;
import java.util.Arrays;
import java.util.Collection;
import java.util.List;
import java.util.Map;
import java.util.Optional;
import java.util.OptionalInt;
import java.util.Properties;
import java.util.function.BooleanSupplier;
import static com.google.common.base.Preconditions.checkArgument;
import static com.google.common.collect.ImmutableList.toImmutableList;
import static io.airlift.slice.Slices.utf8Slice;
import static io.prestosql.plugin.hive.HiveColumnHandle.isPathColumnHandle;
import static io.prestosql.plugin.hive.util.HiveUtil.isSplittable;
import static java.util.Objects.requireNonNull;
import com.google.common.collect.AbstractIterator;
import io.airlift.stats.TimeStat;
import io.prestosql.plugin.hive.DirectoryLister;
import io.prestosql.plugin.hive.NamenodeStats;
import io.prestosql.plugin.hive.metastore.Table;
import io.prestosql.spi.PrestoException;
import org.apache.hadoop.fs.FileSystem;
import org.apache.hadoop.fs.LocatedFileStatus;
import org.apache.hadoop.fs.Path;
import org.apache.hadoop.fs.RemoteIterator;
import java.io.FileNotFoundException;
import java.io.IOException;
import java.util.ArrayDeque;
import java.util.Deque;
import java.util.Iterator;
import static io.prestosql.plugin.hive.HiveErrorCode.HIVE_FILESYSTEM_ERROR;
import static io.prestosql.plugin.hive.HiveErrorCode.HIVE_FILE_NOT_FOUND;
import static java.util.Collections.emptyIterator;
import static java.util.Objects.requireNonNull;
import org.apache.hadoop.conf.Configuration;
import org.apache.hadoop.fs.Path;
import org.apache.hadoop.mapred.JobConf;
import java.io.File;
import java.util.List;
import java.util.Map;
import static com.google.common.base.Preconditions.checkArgument;
    @JsonCreator
    public HiveBucketHandle(
            @JsonProperty("columns") List<HiveColumnHandle> columns,
            @JsonProperty("bucketingVersion") BucketingVersion bucketingVersion,
            @JsonProperty("tableBucketCount") int tableBucketCount,
            @JsonProperty("readBucketCount") int readBucketCount)
    {
        this.columns = requireNonNull(columns, "columns is null");
        columns.forEach(column -> checkArgument(column.isBaseColumn(), format("projected column %s is not allowed for bucketing", column)));
        this.bucketingVersion = requireNonNull(bucketingVersion, "bucketingVersion is null");
        this.tableBucketCount = tableBucketCount;
        this.readBucketCount = readBucketCount;
    }

    @JsonProperty
    public List<HiveColumnHandle> getColumns()
    {
        return columns;
    }

    @JsonProperty
    public BucketingVersion getBucketingVersion()
    {
        return bucketingVersion;
    }

    @JsonProperty
    public int getTableBucketCount()
    {
        return tableBucketCount;
    }

    @JsonProperty
    public int getReadBucketCount()
    {
        return readBucketCount;
    };

    private final HdfsConfigurationInitializer initializer;
    private final Set<DynamicConfigurationProvider> dynamicProviders;

    @Inject
    public HiveHdfsConfiguration(HdfsConfigurationInitializer initializer, Set<DynamicConfigurationProvider> dynamicProviders)
    {
        this.initializer = requireNonNull(initializer, "initializer is null");
        this.dynamicProviders = ImmutableSet.copyOf(requireNonNull(dynamicProviders, "dynamicProviders is null"));
    }

    @Override
    public Configuration getConfiguration(HdfsContext context, URI uri)
    {
        if (dynamicProviders.isEmpty()) {
            // use the same configuration for everything
            return hadoopConfiguration.get();
        }
        Configuration config = copy(hadoopConfiguration.get());
        for (DynamicConfigurationProvider provider : dynamicProviders) {
            provider.updateConfiguration(config, context, uri);
        }
        return config;
    }
}
    }

    public String getOutputFormat()
    {
        if (outputFormat == null) {
            throw new PrestoException(HIVE_UNSUPPORTED_FORMAT, "OutputFormat is not present in StorageFormat");
        }
        return outputFormat;
    }

    @JsonProperty("serDe")
    public String getSerDeNullable()
    {
        return serDe;
    }

    @JsonProperty("inputFormat")
    public String getInputFormatNullable()
    {
        return inputFormat;
    }

    @JsonProperty("outputFormat")
    public String getOutputFormatNullable()
    {
        return outputFormat;
    }

    public static StorageFormat fromHiveStorageFormat(HiveStorageFormat hiveStorageFormat)
    {
        return new StorageFormat(hiveStorageFormat.getSerDe(), hiveStorageFormat.getInputFormat(), hiveStorageFormat.getOutputFormat());
    }

    public static StorageFormat create(String serde, String inputFormat, String outputFormat)
    {
        return new StorageFormat(
                requireNonNull(serde, "serDe is null"),
                requireNonNull(inputFormat, "inputFormat is null"),
                requireNonNull(outputFormat, "outputFormat is null"));
    }

    {
        assertSplitCount(CSV, ImmutableMap.of(), 33);
        assertSplitCount(CSV, ImmutableMap.of("skip.header.line.count", "1"), 1);
        assertSplitCount(CSV, ImmutableMap.of("skip.footer.line.count", "1"), 1);
        assertSplitCount(CSV, ImmutableMap.of("skip.header.line.count", "1", "skip.footer.line.count", "1"), 1);
    }

    private void assertSplitCount(HiveStorageFormat storageFormat, Map<String, String> tableProperties, int expectedSplitCount)
            throws Exception
    {
        Table table = table(
                ImmutableList.of(),
                Optional.empty(),
                ImmutableMap.copyOf(tableProperties),
                StorageFormat.fromHiveStorageFormat(storageFormat));

        BackgroundHiveSplitLoader backgroundHiveSplitLoader = backgroundHiveSplitLoader(
                ImmutableList.of(locatedFileStatus(new Path(SAMPLE_PATH), DataSize.of(2, GIGABYTE).toBytes())),
                TupleDomain.all(),
                Optional.empty(),
                table,
                Optional.empty());

        HiveSplitSource hiveSplitSource = hiveSplitSource(backgroundHiveSplitLoader);
        backgroundHiveSplitLoader.start(hiveSplitSource);

        assertEquals(drainSplits(hiveSplitSource).size(), expectedSplitCount);
    }

    @Test
    public void testPathFilter()
            throws Exception
    {

~~~

#### 23. create

~~~
{
 "path": "/tmp/w/stubs/io/prestosql/plugin/hive/HiveType.java",
 "content": "package io.prestosql.plugin.hive;\n\npublic final class HiveType\n{\n    public static final HiveType HIVE_INT = new HiveType(\"int\");\n    public static final HiveType HIVE_LONG = new HiveType(\"bigint\");\n    public static final HiveType HIVE_STRING = new HiveType(\"string\");\n    public static final HiveType HIVE_TIMESTAMP = new HiveType(\"timestamp\");\n    private final String name;\n\n    private HiveType(String name)\n    {\n        this.name = name;\n    }\n\n    @Override\n    public String toString()\n    {\n        return name;\n    }\n}\n"
}
~~~

**Result 23**

~~~
Created /tmp/w/stubs/io/prestosql/plugin/hive/HiveType.java.
~~~

#### 24. create

~~~
{
 "path": "/tmp/w/stubs/io/prestosql/plugin/hive/HiveStorageFormat.java",
 "content": "package io.prestosql.plugin.hive;\n\npublic enum HiveStorageFormat\n{\n    CSV;\n\n    public String getSerDe()\n    {\n        return \"csv\";\n    }\n\n    public String getInputFormat()\n    {\n        return \"org.apache.hadoop.mapred.TextInputFormat\";\n    }\n\n    public String getOutputFormat()\n    {\n        return \"text\";\n    }\n}\n"
}
~~~

**Result 24**

~~~
Created /tmp/w/stubs/io/prestosql/plugin/hive/HiveStorageFormat.java.
~~~

#### 25. create

~~~
{
 "path": "/tmp/w/stubs/io/prestosql/plugin/hive/HiveSessionProperties.java",
 "content": "package io.prestosql.plugin.hive;\n\nimport io.airlift.units.DataSize;\nimport io.prestosql.spi.connector.ConnectorSession;\n\npublic final class HiveSessionProperties\n{\n    private HiveSessionProperties() {}\n\n    public static boolean isForceLocalScheduling(ConnectorSession session)\n    {\n        return false;\n    }\n\n    public static DataSize getMaxInitialSplitSize(ConnectorSession session)\n    {\n        return new HiveConfig().getMaxInitialSplitSize();\n    }\n\n    public static DataSize getMaxSplitSize(ConnectorSession session)\n    {\n        return new HiveConfig().getMaxSplitSize();\n    }\n}\n"
}
~~~

**Result 25**

~~~
Created /tmp/w/stubs/io/prestosql/plugin/hive/HiveSessionProperties.java.
~~~

#### 26. create

~~~
{
 "path": "/tmp/w/stubs/io/prestosql/plugin/hive/HivePartitionManager.java",
 "content": "package io.prestosql.plugin.hive;\n\nimport io.prestosql.spi.connector.ColumnHandle;\nimport io.prestosql.spi.predicate.TupleDomain;\n\nimport java.util.List;\n\npublic class HivePartitionManager\n{\n    public static boolean partitionMatches(List<HiveColumnHandle> partitionColumns, TupleDomain<ColumnHandle> constraintSummary, HivePartition partition)\n    {\n        return true;\n    }\n}\n"
}
~~~

**Result 26**

~~~
Created /tmp/w/stubs/io/prestosql/plugin/hive/HivePartitionManager.java.
~~~

#### 27. create

~~~
{
 "path": "/tmp/w/stubs/io/prestosql/plugin/hive/HiveTestUtils.java",
 "content": "package io.prestosql.plugin.hive;\n\nimport com.google.common.collect.ImmutableSet;\nimport io.prestosql.plugin.hive.authentication.NoHdfsAuthentication;\nimport io.prestosql.spi.connector.ConnectorSession;\nimport io.prestosql.spi.type.TypeManager;\nimport io.prestosql.testing.TestingConnectorSession;\n\nimport java.lang.reflect.Proxy;\n\npublic final class HiveTestUtils\n{\n    private HiveTestUtils() {}\n\n    public static final ConnectorSession SESSION = TestingConnectorSession.builder().build();\n    public static final TypeManager TYPE_MANAGER = (TypeManager) Proxy.newProxyInstance(\n            HiveTestUtils.class.getClassLoader(), new Class<?>[] {TypeManager.class}, (proxy, method, args) -> null);\n    public static final HdfsEnvironment HDFS_ENVIRONMENT = new HdfsEnvironment(\n            new HiveHdfsConfiguration(new HdfsConfigurationInitializer(new HdfsConfig()), ImmutableSet.of()),\n            new HdfsConfig(),\n            new NoHdfsAuthentication());\n\n    public static ConnectorSession getHiveSession(HiveConfig config)\n    {\n        return SESSION;\n    }\n}\n"
}
~~~

**Result 27**

~~~
Created /tmp/w/stubs/io/prestosql/plugin/hive/HiveTestUtils.java.
~~~

#### 28. create

~~~
{
 "path": "/tmp/w/stubs/io/prestosql/plugin/hive/s3select/S3SelectPushdown.java",
 "content": "package io.prestosql.plugin.hive.s3select;\n\nimport io.prestosql.plugin.hive.metastore.Partition;\nimport io.prestosql.plugin.hive.metastore.Table;\nimport io.prestosql.spi.connector.ConnectorSession;\nimport org.apache.hadoop.fs.Path;\nimport org.apache.hadoop.mapred.InputFormat;\n\nimport java.util.Optional;\n\npublic final class S3SelectPushdown\n{\n    private S3SelectPushdown() {}\n\n    public static boolean shouldEnablePushdownForTable(ConnectorSession session, Table table, String path, Optional<Partition> partition)\n    {\n        return false;\n    }\n\n    public static boolean isCompressionCodecSupported(InputFormat<?, ?> inputFormat, Path path)\n    {\n        return false;\n    }\n}\n"
}
~~~

**Result 28**

~~~
Created /tmp/w/stubs/io/prestosql/plugin/hive/s3select/S3SelectPushdown.java.
~~~

#### 29. create

~~~
{
 "path": "/tmp/w/stubs/io/prestosql/plugin/hive/metastore/MetastoreUtil.java",
 "content": "package io.prestosql.plugin.hive.metastore;\n\nimport java.util.Optional;\nimport java.util.Properties;\n\npublic final class MetastoreUtil\n{\n    private MetastoreUtil() {}\n\n    public static Properties getHiveSchema(Table table)\n    {\n        Properties properties = new Properties();\n        properties.putAll(table.getParameters());\n        return properties;\n    }\n\n    public static Properties getHiveSchema(Partition partition, Table table)\n    {\n        return getHiveSchema(table);\n    }\n\n    public static String getPartitionLocation(Table table, Optional<Partition> partition)\n    {\n        return partition.map(value -> value.getStorage().getLocation()).orElseGet(() -> table.getStorage().getLocation());\n    }\n}\n"
}
~~~

**Result 29**

~~~
Created /tmp/w/stubs/io/prestosql/plugin/hive/metastore/MetastoreUtil.java.
~~~

#### 30. create

~~~
{
 "path": "/tmp/w/stubs/io/prestosql/plugin/hive/util/HiveUtil.java",
 "content": "package io.prestosql.plugin.hive.util;\n\nimport com.google.common.collect.ImmutableList;\nimport io.prestosql.plugin.hive.HiveColumnHandle;\nimport io.prestosql.plugin.hive.metastore.Column;\nimport io.prestosql.plugin.hive.metastore.Table;\nimport io.prestosql.spi.ErrorCodeSupplier;\nimport io.prestosql.spi.PrestoException;\nimport io.prestosql.spi.type.IntegerType;\nimport io.prestosql.spi.type.TypeManager;\nimport org.apache.hadoop.conf.Configuration;\nimport org.apache.hadoop.fs.FileSystem;\nimport org.apache.hadoop.fs.Path;\nimport org.apache.hadoop.mapred.InputFormat;\nimport org.apache.hadoop.mapred.TextInputFormat;\n\nimport java.util.List;\nimport java.util.Optional;\nimport java.util.Properties;\n\npublic final class HiveUtil\n{\n    private HiveUtil() {}\n\n    public static InputFormat<?, ?> getInputFormat(Configuration configuration, Properties schema, boolean symlinkTarget)\n    {\n        return new TextInputFormat();\n    }\n\n    public static boolean isSplittable(InputFormat<?, ?> inputFormat, FileSystem fileSystem, Path path)\n    {\n        return true;\n    }\n\n    public static List<HiveColumnHandle> getRegularColumnHandles(Table table, TypeManager typeManager)\n    {\n        return handles(table.getDataColumns(), HiveColumnHandle.ColumnType.REGULAR);\n    }\n\n    public static List<HiveColumnHandle> getPartitionKeyColumnHandles(Table table, TypeManager typeManager)\n    {\n        return handles(table.getPartitionColumns(), HiveColumnHandle.ColumnType.PARTITION_KEY);\n    }\n\n    private static List<HiveColumnHandle> handles(List<Column> columns, HiveColumnHandle.ColumnType type)\n    {\n        ImmutableList.Builder<HiveColumnHandle> handles = ImmutableList.builder();\n        for (Column column : columns) {\n            handles.add(HiveColumnHandle.createBaseColumn(column.getName(), type == HiveColumnHandle.ColumnType.REGULAR ? 0 : -1, column.getType(), IntegerType.INTEGER, type, Optional.empty()));\n        }\n        return handles.build();\n    }\n\n    public static void checkCondition(boolean condition, ErrorCodeSupplier errorCode, String formatString, Object... args)\n    {\n        if (!condition) {\n            throw new PrestoException(errorCode, String.format(formatString, args));\n        }\n    }\n\n    public static int getHeaderCount(Properties schema)\n    {\n        return Integer.parseInt(schema.getProperty(\"skip.header.line.count\", \"0\"));\n    }\n\n    public static int getFooterCount(Properties schema)\n    {\n        return Integer.parseInt(schema.getProperty(\"skip.footer.line.count\", \"0\"));\n    }\n}\n"
}
~~~

**Result 30**

~~~
Created /tmp/w/stubs/io/prestosql/plugin/hive/util/HiveUtil.java.
~~~

#### 31. create

~~~
{
 "path": "/tmp/w/stubs/io/prestosql/plugin/hive/util/HiveBucketing.java",
 "content": "package io.prestosql.plugin.hive.util;\n\nimport java.util.Map;\nimport java.util.Set;\n\npublic final class HiveBucketing\n{\n    public enum BucketingVersion\n    {\n        BUCKETING_V1, BUCKETING_V2\n    }\n\n    private HiveBucketing() {}\n\n    public static BucketingVersion getBucketingVersion(Map<String, String> tableProperties)\n    {\n        return BucketingVersion.BUCKETING_V1;\n    }\n\n    public static class HiveBucketFilter\n    {\n        private final Set<Integer> bucketsToKeep;\n\n        public HiveBucketFilter(Set<Integer> bucketsToKeep)\n        {\n            this.bucketsToKeep = bucketsToKeep;\n        }\n\n        public Set<Integer> getBucketsToKeep()\n        {\n            return bucketsToKeep;\n        }\n    }\n}\n"
}
~~~

**Result 31**

~~~
Created /tmp/w/stubs/io/prestosql/plugin/hive/util/HiveBucketing.java.
~~~

#### 32. create

~~~
{
 "path": "/tmp/w/stubs/org/apache/hadoop/hive/ql/io/AcidUtils.java",
 "content": "package org.apache.hadoop.hive.ql.io;\n\nimport org.apache.hadoop.conf.Configuration;\nimport org.apache.hadoop.fs.FileStatus;\nimport org.apache.hadoop.fs.FileSystem;\nimport org.apache.hadoop.fs.Path;\nimport org.apache.hadoop.hive.common.ValidWriteIdList;\n\nimport java.io.IOException;\nimport java.util.List;\nimport java.util.Map;\n\npublic class AcidUtils\n{\n    public interface Directory\n    {\n        Path getBaseDirectory();\n\n        List<FileStatus> getOriginalFiles();\n\n        List<ParsedDelta> getCurrentDirectories();\n    }\n\n    public interface ParsedDelta\n    {\n        Path getPath();\n\n        boolean isDeleteDelta();\n\n        long getMinWriteId();\n\n        long getMaxWriteId();\n\n        int getStatementId();\n    }\n\n    public static class OrcAcidVersion\n    {\n        public static int getAcidVersionFromMetaFile(Path path, FileSystem fileSystem)\n                throws IOException\n        {\n            throw new UnsupportedOperationException();\n        }\n    }\n\n    public static boolean isTransactionalTable(Map<String, String> parameters)\n    {\n        return false;\n    }\n\n    public static boolean isFullAcidTable(Map<String, String> parameters)\n    {\n        return false;\n    }\n\n    public static Directory getAcidState(Path path, Configuration configuration, ValidWriteIdList writeIds, boolean a, boolean b)\n            throws IOException\n    {\n        throw new UnsupportedOperationException();\n    }\n}\n"
}
~~~

**Result 32**

~~~
Created /tmp/w/stubs/org/apache/hadoop/hive/ql/io/AcidUtils.java.
~~~

#### 33. create

~~~
{
 "path": "/tmp/w/stubs/org/apache/hadoop/hive/ql/io/SymlinkTextInputFormat.java",
 "content": "package org.apache.hadoop.hive.ql.io;\n\nimport org.apache.hadoop.mapred.TextInputFormat;\n\npublic class SymlinkTextInputFormat\n        extends TextInputFormat {}\n"
}
~~~

**Result 33**

~~~
Created /tmp/w/stubs/org/apache/hadoop/hive/ql/io/SymlinkTextInputFormat.java.
~~~

#### 34. create

~~~
{
 "path": "/tmp/w/stubs/org/apache/hadoop/hive/common/FileUtils.java",
 "content": "package org.apache.hadoop.hive.common;\n\nimport org.apache.hadoop.fs.PathFilter;\n\npublic final class FileUtils\n{\n    public static final PathFilter HIDDEN_FILES_PATH_FILTER = path -> !path.getName().startsWith(\"_\") && !path.getName().startsWith(\".\");\n}\n"
}
~~~

**Result 34**

~~~
Created /tmp/w/stubs/org/apache/hadoop/hive/common/FileUtils.java.
~~~

#### 35. create

~~~
{
 "path": "/tmp/w/stubs/org/apache/hadoop/hive/common/ValidWriteIdList.java",
 "content": "package org.apache.hadoop.hive.common;\n\npublic interface ValidWriteIdList {}\n"
}
~~~

**Result 35**

~~~
Created /tmp/w/stubs/org/apache/hadoop/hive/common/ValidWriteIdList.java.
~~~

#### 36. create

~~~
{
 "path": "/tmp/w/stubs/org/apache/hadoop/hive/common/ValidReaderWriteIdList.java",
 "content": "package org.apache.hadoop.hive.common;\n\npublic class ValidReaderWriteIdList\n        implements ValidWriteIdList\n{\n    public ValidReaderWriteIdList(String value) {}\n}\n"
}
~~~

**Result 36**

~~~
Created /tmp/w/stubs/org/apache/hadoop/hive/common/ValidReaderWriteIdList.java.
~~~

#### 37. create

~~~
{
 "path": "/tmp/w/stubs/org/apache/hadoop/hive/metastore/TableType.java",
 "content": "package org.apache.hadoop.hive.metastore;\n\npublic enum TableType\n{\n    MANAGED_TABLE\n}\n"
}
~~~

**Result 37**

~~~
Created /tmp/w/stubs/org/apache/hadoop/hive/metastore/TableType.java.
~~~

#### 38. create

~~~
{
 "path": "/tmp/w/stubs/org/apache/hadoop/hive/metastore/api/Order.java",
 "content": "package org.apache.hadoop.hive.metastore.api;\n\npublic class Order\n{\n    public Order(String column, int order) {}\n\n    public String getCol()\n    {\n        return null;\n    }\n\n    public int getOrder()\n    {\n        return 0;\n    }\n}\n"
}
~~~

**Result 38**

~~~
Created /tmp/w/stubs/org/apache/hadoop/hive/metastore/api/Order.java.
~~~

#### 39. create

~~~
{
 "path": "/tmp/w/stubs/org/apache/hadoop/hive/metastore/api/StorageDescriptor.java",
 "content": "package org.apache.hadoop.hive.metastore.api;\n\nimport java.util.List;\n\npublic abstract class StorageDescriptor\n{\n    public abstract boolean isSetBucketCols();\n\n    public abstract boolean isSetNumBuckets();\n\n    public abstract boolean isSetSortCols();\n\n    public abstract List<String> getBucketCols();\n\n    public abstract int getNumBuckets();\n\n    public abstract List<Order> getSortCols();\n}\n"
}
~~~

**Result 39**

~~~
Created /tmp/w/stubs/org/apache/hadoop/hive/metastore/api/StorageDescriptor.java.
~~~

#### 40. bash

~~~
{
 "command": "cd /testbed; rm -rf /tmp/w/out; mkdir -p /tmp/w/out; CP=$(cat /tmp/w/cp); M=presto-hive/src/main/java\njavac -proc:none -nowarn -Xmaxerrs 500 -d /tmp/w/out -cp \"$CP\" -sourcepath /tmp/w/stubs:$M:presto-hive/src/test/java presto-hive/src/test/java/io/prestosql/plugin/hive/TestBackgroundHiveSplitLoader.java > /tmp/w/log 2>&1; grep -A1 \"error\" /tmp/w/log | head -60",
 "timeout_s": 600
}
~~~

**Result 40**

~~~
exit code 0, 4.8s
presto-hive/src/main/java/io/prestosql/plugin/hive/AcidInfo.java:172: error: cannot find symbol
        private final ImmutableList.Builder<DeleteDeltaInfo> deleteDeltaInfoBuilder = ImmutableList.builder();
--
presto-hive/src/main/java/io/prestosql/plugin/hive/HiveCompressionCodec.java:16: error: package io.prestosql.orc.metadata does not exist
import io.prestosql.orc.metadata.CompressionKind;
--
presto-hive/src/main/java/io/prestosql/plugin/hive/HiveCompressionCodec.java:21: error: cannot find symbol
import org.apache.hadoop.io.compress.ZStandardCodec;
--
presto-hive/src/main/java/io/prestosql/plugin/hive/HiveCompressionCodec.java:22: error: package org.apache.parquet.hadoop.metadata does not exist
import org.apache.parquet.hadoop.metadata.CompressionCodecName;
--
presto-hive/src/main/java/io/prestosql/plugin/hive/HiveCompressionCodec.java:37: error: cannot find symbol
    private final CompressionKind orcCompressionKind;
--
presto-hive/src/main/java/io/prestosql/plugin/hive/HiveCompressionCodec.java:38: error: cannot find symbol
    private final CompressionCodecName parquetCompressionCodec;
--
presto-hive/src/main/java/io/prestosql/plugin/hive/HiveCompressionCodec.java:40: error: cannot find symbol
    HiveCompressionCodec(Class<? extends CompressionCodec> codec, CompressionKind orcCompressionKind, CompressionCodecName parquetCompressionCodec)
--
presto-hive/src/main/java/io/prestosql/plugin/hive/HiveCompressionCodec.java:40: error: cannot find symbol
    HiveCompressionCodec(Class<? extends CompressionCodec> codec, CompressionKind orcCompressionKind, CompressionCodecName parquetCompressionCodec)
--
presto-hive/src/main/java/io/prestosql/plugin/hive/HiveCompressionCodec.java:52: error: cannot find symbol
    public CompressionKind getOrcCompressionKind()
--
presto-hive/src/main/java/io/prestosql/plugin/hive/HiveCompressionCodec.java:57: error: cannot find symbol
    public CompressionCodecName getParquetCompressionCodec()
--
presto-hive/src/test/java/io/prestosql/plugin/hive/TestBackgroundHiveSplitLoader.java:71: error: cannot find symbol
import static com.google.common.collect.ImmutableList.toImmutableList;
--
presto-hive/src/main/java/io/prestosql/plugin/hive/HiveBucketProperty.java:31: error: cannot find symbol
import static com.google.common.collect.ImmutableList.toImmutableList;
--
presto-hive/src/main/java/io/prestosql/plugin/hive/util/InternalHiveSplitFactory.java:48: error: cannot find symbol
import static com.google.common.collect.ImmutableList.toImmutableList;
--
presto-hive/src/main/java/io/prestosql/plugin/hive/HdfsConfig.java:33: error: cannot find symbol
import static com.google.common.collect.ImmutableList.toImmutableList;
--
/tmp/w/stubs/io/prestosql/plugin/hive/util/HiveUtil.java:47: error: cannot find symbol
        ImmutableList.Builder<HiveColumnHandle> handles = ImmutableList.builder();
--
/tmp/w/stubs/io/prestosql/plugin/hive/util/HiveUtil.java:47: error: cannot find symbol
        ImmutableList.Builder<HiveColumnHandle> handles = ImmutableList.builder();
--
presto-hive/src/main/java/io/prestosql/plugin/hive/BackgroundHiveSplitLoader.java:565: error: cannot find symbol
        ListMultimap<Integer, LocatedFileStatus> bucketFiles = ArrayListMultimap.create();
--
presto-hive/src/main/java/io/prestosql/plugin/hive/BackgroundHiveSplitLoader.java:598: error: cannot find symbol
        bucketFiles.forEach((bucketNumber, file) -> {
--
presto-hive/src/main/java/io/prestosql/plugin/hive/BackgroundHiveSplitLoader.java:695: error: cannot find symbol
        ImmutableList.Builder<HivePartitionKey> partitionKeys = ImmutableList.builder();
--
presto-hive/src/main/java/io/prestosql/plugin/hive/BackgroundHiveSplitLoader.java:695: error: cannot find symbol
        ImmutableList.Builder<HivePartitionKey> partitionKeys = ImmutableList.builder();
--

~~~

#### 41. create

~~~
{
 "path": "/tmp/w/stubs/io/prestosql/plugin/hive/HiveCompressionCodec.java",
 "content": "package io.prestosql.plugin.hive;\n\npublic enum HiveCompressionCodec\n{\n    NONE, SNAPPY, LZ4, ZSTD, GZIP\n}\n"
}
~~~

**Result 41**

~~~
Created /tmp/w/stubs/io/prestosql/plugin/hive/HiveCompressionCodec.java.
~~~

#### 42. create

~~~
{
 "path": "/tmp/w/run.sh",
 "content": "#!/bin/bash\n# usage: run.sh <main source root> <out dir>\ncd /testbed\nR=~/.m2/repository\nFIRST=$(for a in com/google/guava/guava com/google/code/findbugs io/airlift org/assertj org/testng com/fasterxml io/prestosql/hadoop; do find $R/$a -name \"*.jar\" | sort -Vr; done | tr '\\n' ':')\nCP=\"$FIRST$(cat /tmp/w/cp)\"\nrm -rf $2; mkdir -p $2\njavac -proc:none -nowarn -Xmaxerrs 500 -d $2 -cp \"$CP\" -sourcepath /tmp/w/stubs:$1:presto-hive/src/test/java \\\n    presto-hive/src/test/java/io/prestosql/plugin/hive/TestBackgroundHiveSplitLoader.java > $2.log 2>&1 || { grep -A1 error $2.log | head -40; exit 1; }\njava --add-opens java.base/java.lang=ALL-UNNAMED -cp \"$2:$CP\" org.testng.TestNG -d /tmp/w/report -verbose 2 \\\n    -testclass io.prestosql.plugin.hive.TestBackgroundHiveSplitLoader 2>&1 | grep -v \"^SLF4J\" | grep -E \"^(PASSED|FAILED|SKIPPED)|Tests run|Failures|Error|Exception|expected|Expect\" | head -80\n"
}
~~~

**Result 42**

~~~
Created /tmp/w/run.sh.
~~~

#### 43. bash

~~~
{
 "command": "cd /testbed; ls ~/.m2/repository/com/google/guava/guava; mkdir -p /tmp/w/orig && git archive HEAD presto-hive/src/main/java | tar x -C /tmp/w/orig; echo BEFORE; bash /tmp/w/run.sh /tmp/w/orig/presto-hive/src/main/java /tmp/w/out0; echo AFTER; bash /tmp/w/run.sh presto-hive/src/main/java /tmp/w/out1",
 "timeout_s": 600
}
~~~

**Result 43**

~~~
exit code 1, 10.6s
10.0.1
18.0
28.0-jre
28.1-jre
29.0-jre
BEFORE
/tmp/w/orig/presto-hive/src/main/java/io/prestosql/plugin/hive/BackgroundHiveSplitLoader.java:689: error: cannot find symbol
            if (!hiveType.isSupportedType(table.getStorage().getStorageFormat())) {
--
/tmp/w/orig/presto-hive/src/main/java/io/prestosql/plugin/hive/HdfsConfigurationInitializer.java:21: error: cannot find symbol
import io.prestosql.hadoop.SocksSocketFactory;
--
/tmp/w/orig/presto-hive/src/main/java/io/prestosql/plugin/hive/HdfsConfigurationInitializer.java:23: error: cannot find symbol
import org.apache.hadoop.hdfs.client.HdfsClientConfigKeys;
--
/tmp/w/orig/presto-hive/src/main/java/io/prestosql/plugin/hive/HdfsConfigurationInitializer.java:44: error: cannot find symbol
import static org.apache.hadoop.hdfs.client.HdfsClientConfigKeys.DFS_CLIENT_KEY_PROVIDER_CACHE_EXPIRY_MS;
--
/tmp/w/orig/presto-hive/src/main/java/io/prestosql/plugin/hive/HdfsConfigurationInitializer.java:44: error: static import only from classes and interfaces
import static org.apache.hadoop.hdfs.client.HdfsClientConfigKeys.DFS_CLIENT_KEY_PROVIDER_CACHE_EXPIRY_MS;
--
/tmp/w/orig/presto-hive/src/main/java/io/prestosql/plugin/hive/HdfsConfigurationInitializer.java:45: error: cannot find symbol
import static org.apache.hadoop.hdfs.client.HdfsClientConfigKeys.DFS_CLIENT_SOCKET_TIMEOUT_KEY;
--
/tmp/w/orig/presto-hive/src/main/java/io/prestosql/plugin/hive/HdfsConfigurationInitializer.java:45: error: static import only from classes and interfaces
import static org.apache.hadoop.hdfs.client.HdfsClientConfigKeys.DFS_CLIENT_SOCKET_TIMEOUT_KEY;
--
/tmp/w/orig/presto-hive/src/main/java/io/prestosql/plugin/hive/HdfsConfigurationInitializer.java:46: error: cannot find symbol
import static org.apache.hadoop.hdfs.client.HdfsClientConfigKeys.DFS_DOMAIN_SOCKET_PATH_KEY;
--
/tmp/w/orig/presto-hive/src/main/java/io/prestosql/plugin/hive/HdfsConfigurationInitializer.java:46: error: static import only from classes and interfaces
import static org.apache.hadoop.hdfs.client.HdfsClientConfigKeys.DFS_DOMAIN_SOCKET_PATH_KEY;
--
/tmp/w/orig/presto-hive/src/main/java/io/prestosql/plugin/hive/HiveTypeName.java:47: error: cannot find symbol
        return HiveType.valueOf(value);
--
/tmp/w/orig/presto-hive/src/main/java/io/prestosql/plugin/hive/HiveConfig.java:79: error: cannot find symbol
    private HiveStorageFormat hiveStorageFormat = HiveStorageFormat.ORC;
--
/tmp/w/orig/presto-hive/src/main/java/io/prestosql/plugin/hive/HdfsConfigurationInitializer.java:95: error: cannot find symbol
            config.setClass(HADOOP_RPC_SOCKET_FACTORY_CLASS_DEFAULT_KEY, SocksSocketFactory.class, SocketFactory.class);
--
/tmp/w/orig/presto-hive/src/main/java/io/prestosql/plugin/hive/HdfsConfigurationInitializer.java:100: error: cannot find symbol
            config.setStrings(DFS_DOMAIN_SOCKET_PATH_KEY, domainSocketPath);
--
/tmp/w/orig/presto-hive/src/main/java/io/prestosql/plugin/hive/HdfsConfigurationInitializer.java:104: error: cannot find symbol
AFTER
presto-hive/src/main/java/io/prestosql/plugin/hive/BackgroundHiveSplitLoader.java:702: error: cannot find symbol
            if (!hiveType.isSupportedType(table.getStorage().getStorageFormat())) {
--
presto-hive/src/main/java/io/prestosql/plugin/hive/HdfsConfigurationInitializer.java:21: error: cannot find symbol
import io.prestosql.hadoop.SocksSocketFactory;
--
presto-hive/src/main/java/io/prestosql/plugin/hive/HdfsConfigurationInitializer.java:23: error: cannot find symbol
import org.apache.hadoop.hdfs.client.HdfsClientConfigKeys;
--
presto-hive/src/main/java/io/prestosql/plugin/hive/HdfsConfigurationInitializer.java:44: error: cannot find symbol
import static org.apache.hadoop.hdfs.client.HdfsClientConfigKeys.DFS_CLIENT_KEY_PROVIDER_CACHE_EXPIRY_MS;
--
presto-hive/src/main/java/io/prestosql/plugin/hive/HdfsConfigurationInitializer.java:44: error: static import only from classes and interfaces
import static org.apache.hadoop.hdfs.client.HdfsClientConfigKeys.DFS_CLIENT_KEY_PROVIDER_CACHE_EXPIRY_MS;
--
presto-hive/src/main/java/io/prestosql/plugin/hive/HdfsConfigurationInitializer.java:45: error: cannot find symbol
import static org.apache.hadoop.hdfs.client.HdfsClientConfigKeys.DFS_CLIENT_SOCKET_TIMEOUT_KEY;
--
presto-hive/src/main/java/io/prestosql/plugin/hive/HdfsConfigurationInitializer.java:45: error: static import only from classes and interfaces
import static org.apache.hadoop.hdfs.client.HdfsClientConfigKeys.DFS_CLIENT_SOCKET_TIMEOUT_KEY;
--
presto-hive/src/main/java/io/prestosql/plugin/hive/HdfsConfigurationInitializer.java:46: error: cannot find symbol
import static org.apache.hadoop.hdfs.client.HdfsClientConfigKeys.DFS_DOMAIN_SOCKET_PATH_KEY;
--
presto-hive/src/main/java/io/prestosql/plugin/hive/HdfsConfigurationInitializer.java:46: error: static import only from classes and interfaces
import static org.apache.hadoop.hdfs.client.HdfsClientConfigKeys.DFS_DOMAIN_SOCKET_PATH_KEY;
--
presto-hive/src/main/java/io/prestosql/plugin/hive/HiveTypeName.java:47: error: cannot find symbol
        return HiveType.valueOf(value);
--
presto-hive/src/main/java/io/prestosql/plugin/hive/HiveConfig.java:79: error: cannot find symbol
    private HiveStorageFormat hiveStorageFormat = HiveStorageFormat.ORC;
--
presto-hive/src/main/java/io/prestosql/plugin/hive/HdfsConfigurationInitializer.java:95: error: cannot find symbol
            config.setClass(HADOOP_RPC_SOCKET_FACTORY_CLASS_DEFAULT_KEY, SocksSocketFactory.class, SocketFactory.class);
--
presto-hive/src/main/java/io/prestosql/plugin/hive/HdfsConfigurationInitializer.java:100: error: cannot find symbol
            config.setStrings(DFS_DOMAIN_SOCKET_PATH_KEY, domainSocketPath);
--
presto-hive/src/main/java/io/prestosql/plugin/hive/HdfsConfigurationInitializer.java:104: error: cannot find symbol

~~~

#### 44. create

~~~
{
 "path": "/tmp/w/stubs/io/prestosql/plugin/hive/HdfsConfigurationInitializer.java",
 "content": "package io.prestosql.plugin.hive;\n\nimport org.apache.hadoop.conf.Configuration;\n\npublic class HdfsConfigurationInitializer\n{\n    public HdfsConfigurationInitializer(HdfsConfig config) {}\n\n    public void initializeConfiguration(Configuration config) {}\n}\n"
}
~~~

**Result 44**

~~~
Created /tmp/w/stubs/io/prestosql/plugin/hive/HdfsConfigurationInitializer.java.
~~~

#### 45. edit

~~~
{
 "path": "/tmp/w/stubs/io/prestosql/plugin/hive/HiveType.java",
 "old": "    @Override\n",
 "new": "    public static HiveType valueOf(String value)\n    {\n        return new HiveType(value);\n    }\n\n    public boolean isSupportedType(io.prestosql.plugin.hive.metastore.StorageFormat format)\n    {\n        return true;\n    }\n\n    @Override\n"
}
~~~

**Result 45**

~~~
Edited /tmp/w/stubs/io/prestosql/plugin/hive/HiveType.java (1 replacement(s)).
~~~

#### 46. edit

~~~
{
 "path": "/tmp/w/stubs/io/prestosql/plugin/hive/HiveStorageFormat.java",
 "old": "    CSV;",
 "new": "    CSV, ORC;"
}
~~~

**Result 46**

~~~
Edited /tmp/w/stubs/io/prestosql/plugin/hive/HiveStorageFormat.java (1 replacement(s)).
~~~

#### 47. bash

~~~
{
 "command": "cd /testbed; echo BEFORE; bash /tmp/w/run.sh /tmp/w/orig/presto-hive/src/main/java /tmp/w/out0; echo AFTER; bash /tmp/w/run.sh presto-hive/src/main/java /tmp/w/out1",
 "timeout_s": 600
}
~~~

**Result 47**

~~~
exit code 0, 12.7s
BEFORE
Exception in thread "main" java.lang.UnsupportedClassVersionError: io/prestosql/plugin/hive/TestBackgroundHiveSplitLoader has been compiled by a more recent version of the Java Runtime (class file version 61.0), this version of the Java Runtime only recognizes class file versions up to 55.0
AFTER
Exception in thread "main" java.lang.UnsupportedClassVersionError: io/prestosql/plugin/hive/TestBackgroundHiveSplitLoader has been compiled by a more recent version of the Java Runtime (class file version 61.0), this version of the Java Runtime only recognizes class file versions up to 55.0

~~~

#### 48. edit

~~~
{
 "path": "/tmp/w/run.sh",
 "old": "javac -proc:none",
 "new": "javac --release 11 -proc:none"
}
~~~

**Result 48**

~~~
Edited /tmp/w/run.sh (1 replacement(s)).
~~~

#### 49. bash

~~~
{
 "command": "cd /testbed; echo BEFORE; bash /tmp/w/run.sh /tmp/w/orig/presto-hive/src/main/java /tmp/w/out0; echo AFTER; bash /tmp/w/run.sh presto-hive/src/main/java /tmp/w/out1",
 "timeout_s": 600
}
~~~

**Result 49**

~~~
exit code 0, 144.7s
BEFORE
PASSED: testCachedDirectoryLister
PASSED: testCsv
PASSED: testEmptyFileWithNoBlocks
PASSED: testGetAttemptId
PASSED: testGetBucketNumber
PASSED: testMultipleSplitsPerBucket
PASSED: testNoHangIfPartitionIsOffline
PASSED: testNoPathFilter
PASSED: testPathFilter
PASSED: testPathFilterBucketedPartitionedTable
PASSED: testPathFilterOneBucketMatchPartitionedTable
PASSED: testPropagateException(false, 1)
PASSED: testPropagateException(true, 1)
PASSED: testPropagateException(false, 2)
PASSED: testPropagateException(true, 2)
PASSED: testPropagateException(false, 4)
PASSED: testPropagateException(true, 4)
PASSED: testValidBucketFiles
FAILED: testExtraBucketFiles
java.lang.AssertionError: PrestoException should have been thrown
	at io.prestosql.testing.assertions.PrestoExceptionAssert.assertPrestoExceptionThrownBy(PrestoExceptionAssert.java:34)
FAILED: testExtraBucketFilesWithBucketFilter
java.lang.AssertionError: PrestoException should have been thrown
	at io.prestosql.testing.assertions.PrestoExceptionAssert.assertPrestoExceptionThrownBy(PrestoExceptionAssert.java:34)
FAILED: testExtraBucketFilesWithDifferentPartitionBucketCount
java.lang.AssertionError: PrestoException should have been thrown
	at io.prestosql.testing.assertions.PrestoExceptionAssert.assertPrestoExceptionThrownBy(PrestoExceptionAssert.java:34)
FAILED: testFullAcidTableWithOriginalFilesFails
java.lang.AssertionError:
Expecting code to raise a throwable.
FAILED: testHive2VersionedFullAcidTableFails
java.lang.AssertionError:
Expecting code to raise a throwable.
FAILED: testSplitsGenerationWithAbortedTransactions
java.lang.AssertionError: /tmp/TestBackgroundHiveSplitLoader3363804956108363697/delta_0000001_0000001_0000/bucket_00000 not found in splits [] expected [true] but found [false]
    Tests run: 24, Failures: 6, Skips: 0
Total tests run: 24, Failures: 6, Skips: 0
AFTER
PASSED: testCachedDirectoryLister
PASSED: testCsv
PASSED: testEmptyFileWithNoBlocks
PASSED: testExtraBucketFiles
PASSED: testExtraBucketFilesWithBucketFilter
PASSED: testExtraBucketFilesWithDifferentPartitionBucketCount
PASSED: testGetAttemptId
PASSED: testGetBucketNumber
PASSED: testMultipleSplitsPerBucket
PASSED: testNoHangIfPartitionIsOffline
PASSED: testNoPathFilter
PASSED: testPathFilter
PASSED: testPathFilterBucketedPartitionedTable
PASSED: testPathFilterOneBucketMatchPartitionedTable
PASSED: testPropagateException(false, 1)
PASSED: testPropagateException(true, 1)
PASSED: testPropagateException(false, 2)
PASSED: testPropagateException(true, 2)
PASSED: testPropagateException(false, 4)
PASSED: testPropagateException(true, 4)
PASSED: testValidBucketFiles
FAILED: testFullAcidTableWithOriginalFilesFails
java.lang.AssertionError:
Expecting code to raise a throwable.
FAILED: testHive2VersionedFullAcidTableFails
java.lang.AssertionError:
Expecting code to raise a throwable.
FAILED: testSplitsGenerationWithAbortedTransactions
java.lang.AssertionError: /tmp/TestBackgroundHiveSplitLoader12223979477512736100/delta_0000001_0000001_0000/bucket_00000 not found in splits [] expected [true] but found [false]
    Tests run: 24, Failures: 3, Skips: 0
Total tests run: 24, Failures: 3, Skips: 0

~~~

#### 50. bash

~~~
cd /testbed; rm -rf /tmp/w; git status --short; git diff presto-hive/src/main
~~~

**Result 50**

~~~
exit code 0, 0.6s
 M presto-hive/src/main/java/io/prestosql/plugin/hive/BackgroundHiveSplitLoader.java
 M presto-hive/src/test/java/io/prestosql/plugin/hive/TestBackgroundHiveSplitLoader.java
diff --git a/presto-hive/src/main/java/io/prestosql/plugin/hive/BackgroundHiveSplitLoader.java b/presto-hive/src/main/java/io/prestosql/plugin/hive/BackgroundHiveSplitLoader.java
index 5e770f27a5..eed8fbb3cf 100644
--- a/presto-hive/src/main/java/io/prestosql/plugin/hive/BackgroundHiveSplitLoader.java
+++ b/presto-hive/src/main/java/io/prestosql/plugin/hive/BackgroundHiveSplitLoader.java
@@ -594,6 +594,19 @@ public class BackgroundHiveSplitLoader
             break;
         }

+        // files for buckets beyond the declared bucket count would never be read, so fail rather than silently ignoring them
+        bucketFiles.forEach((bucketNumber, file) -> {
+            if (bucketNumber >= partitionBucketCount) {
+                throw new PrestoException(HIVE_INVALID_BUCKET_FILES, format(
+                        "Hive table '%s' is corrupt. File '%s' is for bucket %s, but bucket numbers must be less than the declared bucket count (%s) for partition: %s",
+                        table.getSchemaTableName(),
+                        file.getPath().getName(),
+                        bucketNumber,
+                        partitionBucketCount,
+                        splitFactory.getPartitionName()));
+            }
+        });
+
         // convert files internal splits
         List<InternalHiveSplit> splitList = new ArrayList<>();
         for (int bucketNumber = 0; bucketNumber < bucketCount; bucketNumber++) {

~~~

**Assistant**

~~~
A query on a bucketed Hive table now fails with `HIVE_INVALID_BUCKET_FILES` when a file's bucket number is at or above the declared bucket count. In the issue's example, the files for buckets 4 and 9 now cause that error instead of being skipped.

**The fix** is in `BackgroundHiveSplitLoader.getBucketedSplits()`. The error names the table, file, bucket number, declared count and partition.
- **Every file is checked**, even when a `$bucket` filter would have skipped the bad one.
- **Partition bucket count:** if a partition's bucket count differs from the table's, the partition's count is used.
- **Unchanged:** missing buckets, several files per bucket and empty directories still work. So do directories with non-standard file names, where the sorted position is the bucket number.

**Tests:** I added four tests to `TestBackgroundHiveSplitLoader`. They cover the issue's example, each file naming pattern, the filter and partition-count cases, and what must stay the same.

**Not fully verified:** `presto-hive` can't be built offline here because `hive-apache` and other jars are missing. I compiled the real loader and test class against small temporary stand-ins for the missing classes.
- The three tests for extra buckets failed before the fix and pass now. The fourth, for valid layouts, passes both before and after.
- All the existing tests in that class pass except three ACID ones. Those fail with or without the fix, because Hive's `AcidUtils` was one of the stand-ins.
- Please run the full `presto-hive` tests in CI.

**Remaining gap:** when a join makes Presto read a table with fewer buckets than it declares, and a partition has exactly that smaller count, the method uses the table's count instead. An extra file in that partition can then go unreported, though it is still read rather than skipped. This was already the case, so I left it alone.
~~~

Session completed.
