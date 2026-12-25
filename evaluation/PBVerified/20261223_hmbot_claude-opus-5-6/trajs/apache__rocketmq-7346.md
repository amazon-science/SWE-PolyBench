# apache__rocketmq-7346

Local evaluation result: unresolved.

Submitted patch SHA-256: `bbb4d4c18a681c83b7cf9e609925d64de683e5c26805efa0e2055ec40e34c4c2`

## Submitted run

Claude Code 2.1.355 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
cd /testbed && git log --oneline | head -3; grep -rn "getFileByTime\|getOffsetInConsumeQueueByTime\|BoundaryType" --include=*.java tieredstore | grep -v import; cat tieredstore/src/main/java/org/apache/rocketmq/tieredstore/file/TieredFlatFile.java | sed -n 150,480p
~~~

**Result 1**

~~~
exit code 0, 0.4s
57f04c95d [ISSUE #7343] Rollback modifications to registerProcessor
a9e353285 Add the configuration of topicQueueLock number to better support different scenarios (#7317)
0dbd0772b [ISSUE #7326] Split the request to register to the nameserver (#7325)
tieredstore/src/main/java/org/apache/rocketmq/tieredstore/TieredMessageFetcher.java:538:    public long getOffsetInQueueByTime(String topic, int queueId, long timestamp, BoundaryType type) {
tieredstore/src/main/java/org/apache/rocketmq/tieredstore/TieredMessageFetcher.java:545:            return flatFile.getOffsetInConsumeQueueByTime(timestamp, type);
tieredstore/src/main/java/org/apache/rocketmq/tieredstore/TieredMessageStore.java:290:        return getOffsetInQueueByTime(topic, queueId, timestamp, BoundaryType.LOWER);
tieredstore/src/main/java/org/apache/rocketmq/tieredstore/TieredMessageStore.java:294:    public long getOffsetInQueueByTime(String topic, int queueId, long timestamp, BoundaryType boundaryType) {
tieredstore/src/main/java/org/apache/rocketmq/tieredstore/MessageStoreFetcher.java:53:    long getOffsetInQueueByTime(String topic, int queueId, long timestamp, BoundaryType type);
tieredstore/src/main/java/org/apache/rocketmq/tieredstore/file/CompositeAccess.java:131:    long getOffsetInConsumeQueueByTime(long timestamp, BoundaryType boundaryType);
tieredstore/src/main/java/org/apache/rocketmq/tieredstore/file/CompositeFlatFile.java:159:    public long getOffsetInConsumeQueueByTime(long timestamp, BoundaryType boundaryType) {
tieredstore/src/main/java/org/apache/rocketmq/tieredstore/file/TieredConsumeQueue.java:104:    protected Pair<Long, Long> getQueueOffsetInFileByTime(long timestamp, BoundaryType boundaryType) {
tieredstore/src/main/java/org/apache/rocketmq/tieredstore/file/TieredConsumeQueue.java:105:        TieredFileSegment fileSegment = flatFile.getFileByTime(timestamp, boundaryType);
tieredstore/src/main/java/org/apache/rocketmq/tieredstore/file/TieredFlatFile.java:358:    protected TieredFileSegment getFileByTime(long timestamp, BoundaryType boundaryType) {
tieredstore/src/main/java/org/apache/rocketmq/tieredstore/file/TieredFlatFile.java:362:                .sorted(boundaryType == BoundaryType.UPPER ? Comparator.comparingLong(TieredFileSegment::getMaxTimestamp) : Comparator.comparingLong(TieredFileSegment::getMinTimestamp))
tieredstore/src/main/java/org/apache/rocketmq/tieredstore/file/TieredFlatFile.java:363:                .filter(segment -> boundaryType == BoundaryType.UPPER ? segment.getMaxTimestamp() >= timestamp : segment.getMinTimestamp() <= timestamp)
tieredstore/src/main/java/org/apache/rocketmq/tieredstore/file/TieredFlatFile.java:366:                return boundaryType == BoundaryType.UPPER ? segmentList.get(0) : segmentList.get(segmentList.size() - 1);
tieredstore/src/test/java/org/apache/rocketmq/tieredstore/file/CompositeQueueFlatFileTest.java:178:        Assert.assertEquals(54, flatFile.getOffsetInConsumeQueueByTime(timestamp3 + 1, BoundaryType.UPPER));
tieredstore/src/test/java/org/apache/rocketmq/tieredstore/file/CompositeQueueFlatFileTest.java:179:        Assert.assertEquals(54, flatFile.getOffsetInConsumeQueueByTime(timestamp3, BoundaryType.UPPER));
tieredstore/src/test/java/org/apache/rocketmq/tieredstore/file/CompositeQueueFlatFileTest.java:181:        Assert.assertEquals(50, flatFile.getOffsetInConsumeQueueByTime(timestamp1 - 1, BoundaryType.LOWER));
tieredstore/src/test/java/org/apache/rocketmq/tieredstore/file/CompositeQueueFlatFileTest.java:182:        Assert.assertEquals(50, flatFile.getOffsetInConsumeQueueByTime(timestamp1, BoundaryType.LOWER));
tieredstore/src/test/java/org/apache/rocketmq/tieredstore/file/CompositeQueueFlatFileTest.java:184:        Assert.assertEquals(51, flatFile.getOffsetInConsumeQueueByTime(timestamp1 + 1, BoundaryType.LOWER));
tieredstore/src/test/java/org/apache/rocketmq/tieredstore/file/CompositeQueueFlatFileTest.java:185:        Assert.assertEquals(51, flatFile.getOffsetInConsumeQueueByTime(timestamp2, BoundaryType.LOWER));
tieredstore/src/test/java/org/apache/rocketmq/tieredstore/file/CompositeQueueFlatFileTest.java:186:        Assert.assertEquals(54, flatFile.getOffsetInConsumeQueueByTime(timestamp2 + 1, BoundaryType.LOWER));
tieredstore/src/test/java/org/apache/rocketmq/tieredstore/file/CompositeQueueFlatFileTest.java:187:        Assert.assertEquals(54, flatFile.getOffsetInConsumeQueueByTime(timestamp3, BoundaryType.LOWER));
tieredstore/src/test/java/org/apache/rocketmq/tieredstore/file/CompositeQueueFlatFileTest.java:189:        Assert.assertEquals(50, flatFile.getOffsetInConsumeQueueByTime(timestamp1, BoundaryType.UPPER));
tieredstore/src/test/java/org/apache/rocketmq/tieredstore/file/CompositeQueueFlatFileTest.java:190:        Assert.assertEquals(50, flatFile.getOffsetInConsumeQueueByTime(timestamp1 + 1, BoundaryType.UPPER));
tieredstore/src/test/java/org/apache/rocketmq/tieredstore/file/CompositeQueueFlatFileTest.java:191:        Assert.assertEquals(53, flatFile.getOffsetInConsumeQueueByTime(timestamp2, BoundaryType.UPPER));
tieredstore/src/test/java/org/apache/rocketmq/tieredstore/file/CompositeQueueFlatFileTest.java:192:        Assert.assertEquals(53, flatFile.getOffsetInConsumeQueueByTime(timestamp2 + 1, BoundaryType.UPPER));
tieredstore/src/test/java/org/apache/rocketmq/tieredstore/file/CompositeQueueFlatFileTest.java:194:        Assert.assertEquals(0, flatFile.getOffsetInConsumeQueueByTime(timestamp1 - 1, BoundaryType.UPPER));
tieredstore/src/test/java/org/apache/rocketmq/tieredstore/file/CompositeQueueFlatFileTest.java:195:        Assert.assertEquals(55, flatFile.getOffsetInConsumeQueueByTime(timestamp3 + 1, BoundaryType.LOWER));
tieredstore/src/test/java/org/apache/rocketmq/tieredstore/TieredMessageStoreTest.java:227:        Mockito.when(fetcher.getOffsetInQueueByTime(anyString(), anyInt(), anyLong(), eq(BoundaryType.LOWER))).thenReturn(1L);
tieredstore/src/test/java/org/apache/rocketmq/tieredstore/TieredMessageStoreTest.java:230:        Assert.assertEqu
...[5473 characters omitted]...
      try {
                    long actualSize = pre.getSize();
                    if (pre.getBaseOffset() + actualSize != cur.getBaseOffset()) {
                        logger.error("[Bug]TieredFlatFile#checkAndFixFileSize: " +
                                "file segment has incorrect size and can not fix: " +
                                "filePath:{}, file type: {}, base offset: {}, actual size: {}, next file offset: {}",
                            filePath, fileType, pre.getBaseOffset(), actualSize, cur.getBaseOffset());
                        continue;
                    }
                    pre.initPosition(actualSize);
                    this.updateFileSegment(pre);
                } catch (Exception e) {
                    logger.error("TieredFlatFile#checkAndFixFileSize: " +
                            "fix file segment size failed: filePath: {}, file type: {}, base offset: {}",
                        filePath, fileType, pre.getBaseOffset());
                }
            }
        }

        if (!fileSegmentList.isEmpty()) {
            TieredFileSegment lastFile = fileSegmentList.get(fileSegmentList.size() - 1);
            long lastFileSize = lastFile.getSize();
            if (lastFile.getCommitPosition() != lastFileSize) {
                logger.warn("TieredFlatFile#checkAndFixFileSize: fix last file {} size: origin: {}, actual: {}",
                    lastFile.getPath(), lastFile.getCommitOffset() - lastFile.getBaseOffset(), lastFileSize);
                lastFile.initPosition(lastFileSize);
                this.updateFileSegment(lastFile);
            }
        }
    }

    private TieredFileSegment newSegment(FileSegmentType fileType, long baseOffset, boolean createMetadata) {
        TieredFileSegment segment = null;
        try {
            segment = fileSegmentAllocator.createSegment(fileType, filePath, baseOffset);
            if (fileType != FileSegmentType.INDEX) {
                segment.createFile();
            }
            if (createMetadata) {
                this.updateFileSegment(segment);
            }
        } catch (Exception e) {
            logger.error("create file segment failed: filePath:{}, file type: {}, base offset: {}",
                filePath, fileType, baseOffset, e);
        }
        return segment;
    }

    public void rollingNewFile() {
        TieredFileSegment segment = getFileToWrite();
        segment.setFull();
        // create new segment
        getFileToWrite();
    }

    public int getFileSegmentCount() {
        return fileSegmentList.size();
    }

    @Nullable
    protected TieredFileSegment getFileByIndex(int index) {
        fileSegmentLock.readLock().lock();
        try {
            if (index < fileSegmentList.size()) {
                return fileSegmentList.get(index);
            }
            return null;
        } finally {
            fileSegmentLock.readLock().unlock();
        }
    }

    protected TieredFileSegment getFileToWrite() {
        if (baseOffset == -1) {
            throw new IllegalStateException("need to set base offset before create file segment");
        }
        fileSegmentLock.readLock().lock();
        try {
            if (!fileSegmentList.isEmpty()) {
                TieredFileSegment fileSegment = fileSegmentList.get(fileSegmentList.size() - 1);
                if (!fileSegment.isFull()) {
                    return fileSegment;
                }
            }
        } finally {
            fileSegmentLock.readLock().unlock();
        }
        // Create new file segment
        fileSegmentLock.writeLock().lock();
        try {
            long offset = baseOffset;
            if (!fileSegmentList.isEmpty()) {
                TieredFileSegment segment = fileSegmentList.get(fileSegmentList.size() - 1);
                if (!segment.isFull()) {
                    return segment;
                }
                if (segment.commit()) {
                    try {
                        this.updateFileSegment(segment);
                    } catch (Exception e) {
                        return segment;
                    }
                } else {
                    return segment;
                }

                offset = segment.getMaxOffset();
            }
            TieredFileSegment fileSegment = this.newSegment(fileType, offset, true);
            fileSegmentList.add(fileSegment);
            needCommitFileSegmentList.add(fileSegment);
            Collections.sort(fileSegmentList);
            logger.debug("Create a new file segment: baseOffset: {}, file: {}, file type: {}",
                offset, fileSegment.getPath(), fileType);
            return fileSegment;
        } finally {
            fileSegmentLock.writeLock().unlock();
        }
    }

    @Nullable
    protected TieredFileSegment getFileByTime(long timestamp, BoundaryType boundaryType) {
        fileSegmentLock.readLock().lock();
        try {
            List<TieredFileSegment> segmentList = fileSegmentList.stream()
                .sorted(boundaryType == BoundaryType.UPPER ? Comparator.comparingLong(TieredFileSegment::getMaxTimestamp) : Comparator.comparingLong(TieredFileSegment::getMinTimestamp))
                .filter(segment -> boundaryType == BoundaryType.UPPER ? segment.getMaxTimestamp() >= timestamp : segment.getMinTimestamp() <= timestamp)
                .collect(Collectors.toList());
            if (!segmentList.isEmpty()) {
                return boundaryType == BoundaryType.UPPER ? segmentList.get(0) : segmentList.get(segmentList.size() - 1);
            }
            return fileSegmentList.isEmpty() ? null : fileSegmentList.get(fileSegmentList.size() - 1);
        } finally {
            fileSegmentLock.readLock().unlock();
        }
    }

    protected List<TieredFileSegment> getFileListByTime(long beginTime, long endTime) {
        fileSegmentLock.readLock().lock();
        try {
            return fileSegmentList.stream()
                .filter(segment -> Math.max(beginTime, segment.getMinTimestamp()) <= Math.min(endTime, segment.getMaxTimestamp()))
                .collect(Collectors.toList());
        } finally {
            fileSegmentLock.readLock().unlock();
        }
    }

    protected int getSegmentIndexByOffset(long offset) {
        fileSegmentLock.readLock().lock();
        try {
            if (fileSegmentList.size() == 0) {
                return -1;
            }

            int left = 0;
            int right = fileSegmentList.size() - 1;
            int mid = (left + right) / 2;

            long firstSegmentOffset = fileSegmentList.get(left).getBaseOffset();
            long lastSegmentOffset = fileSegmentList.get(right).getCommitOffset();
            long midSegmentOffset = fileSegmentList.get(mid).getBaseOffset();

            if (offset < firstSegmentOffset || offset > lastSegmentOffset) {
                return -1;
            }

            while (left < right - 1) {
                if (offset == midSegmentOffset) {
                    return mid;
                }
                if (offset < midSegmentOffset) {
                    right = mid;
                } else {
                    left = mid;
                }
                mid = (left + right) / 2;
                midSegmentOffset = fileSegmentList.get(mid).getBaseOffset();
            }
            return offset < fileSegmentList.get(right).getBaseOffset() ? mid : right;
        } finally {
            fileSegmentLock.readLock().unlock();
        }
    }

    public AppendResult append(ByteBuffer byteBuf) {
        return append(byteBuf, Long.MAX_VALUE, false);
    }

    public AppendResult append(ByteBuffer byteBuf, long timeStamp) {
        return append(byteBuf, timeStamp, false);
    }

    public AppendResult append(ByteBuffer byteBuf, long timeStamp, boolean commit) {
        TieredFileSegment fileSegment = getFileToWrite();
        AppendResult result = fileSegment.append(byteBuf, timeStamp);
        if (commit && result == AppendResult.BUFFER_FULL && fileSegment.commit()) {
            result = fileSegment.append(byteBuf, timeStamp);
        }
        if (result == AppendResult.FILE_FULL) {
            // write to new file
            return getFileToWrite().append(byteBuf, timeStamp);
        }
        return result;
    }

    public int cleanExpiredFile(long expireTimestamp) {
        Set<Long> needToDeleteSet = new HashSet<>();
        try {
            tieredMetadataStore.iterateFileSegment(filePath, fileType, metadata -> {
                if (metadata.getEndTimestamp() < expireTimestamp) {
                    needToDeleteSet.add(metadata.getBaseOffset());
                }
            });
        } catch (Exception e) {
            logger.error("Clean expired file, filePath: {}, file type: {}, expire timestamp: {}",
                filePath, fileType, expireTimestamp);
        }

        if (needToDeleteSet.isEmpty()) {
            return 0;
        }

        fileSegmentLock.writeLock().lock();
        try {
            for (int i = 0; i < fileSegmentList.size(); i++) {
                TieredFileSegment fileSegment = fileSegmentList.get(i);
                try {
                    if (needToDeleteSet.contains(fileSegment.getBaseOffset())) {
                        fileSegment.close();
                        fileSegmentList.remove(fileSegment);
                        needCommitFileSegmentList.remove(fileSegment);
                        i--;
                        this.updateFileSegment(fileSegment);
                        logger.debug("Clean expired file, filePath: {}", fileSegment.getPath());
                    } else {
                        break;
                    }
                } catch (Exception e) {
                    logger.error("Clean expired file failed: filePath: {}, file type: {}, expire timestamp: {}",
                        fileSegment.getPath(), fileSegment.getFileType(), expireTimestamp, e);
                }
            }
            if (fileSegmentList.size() > 0) {

~~~

#### 2. bash

~~~
cd /testbed && cat tieredstore/src/main/java/org/apache/rocketmq/tieredstore/file/TieredConsumeQueue.java | sed -n 30,200p; cat tieredstore/src/test/java/org/apache/rocketmq/tieredstore/file/TieredFlatFileTest.java tieredstore/src/test/java/org/apache/rocketmq/tieredstore/file/CompositeQueueFlatFileTest.java | grep -v ^import; ls tieredstore/src/test/java/org/apache/rocketmq/tieredstore/file
~~~

**Result 2**

~~~
exit code 0, 0.3s
     * commit log offset: long, 8 bytes
     * message size: int, 4 bytes
     * tag hash code: long, 8 bytes
     */
    public static final int CONSUME_QUEUE_STORE_UNIT_SIZE = 8 + 4 + 8;

    private final TieredFlatFile flatFile;

    public TieredConsumeQueue(TieredFileAllocator fileQueueFactory, String filePath) {
        this.flatFile = fileQueueFactory.createFlatFileForConsumeQueue(filePath);
    }

    public boolean isInitialized() {
        return flatFile.getBaseOffset() != -1;
    }

    @VisibleForTesting
    public TieredFlatFile getFlatFile() {
        return flatFile;
    }

    public long getBaseOffset() {
        return flatFile.getBaseOffset();
    }

    public void setBaseOffset(long baseOffset) {
        flatFile.setBaseOffset(baseOffset);
    }

    public long getMinOffset() {
        return flatFile.getMinOffset();
    }

    public long getCommitOffset() {
        return flatFile.getCommitOffset();
    }

    public long getMaxOffset() {
        return flatFile.getMaxOffset();
    }

    public long getEndTimestamp() {
        return flatFile.getFileToWrite().getMaxTimestamp();
    }

    public AppendResult append(final long offset, final int size, final long tagsCode, long timeStamp) {
        return append(offset, size, tagsCode, timeStamp, false);
    }

    public AppendResult append(final long offset, final int size, final long tagsCode, long timeStamp, boolean commit) {
        ByteBuffer cqItem = ByteBuffer.allocate(CONSUME_QUEUE_STORE_UNIT_SIZE);
        cqItem.putLong(offset);
        cqItem.putInt(size);
        cqItem.putLong(tagsCode);
        cqItem.flip();
        return flatFile.append(cqItem, timeStamp, commit);
    }

    public CompletableFuture<ByteBuffer> readAsync(long offset, int length) {
        return flatFile.readAsync(offset, length);
    }

    public void commit(boolean sync) {
        flatFile.commit(sync);
    }

    public void cleanExpiredFile(long expireTimestamp) {
        flatFile.cleanExpiredFile(expireTimestamp);
    }

    public void destroyExpiredFile() {
        flatFile.destroyExpiredFile();
    }

    protected Pair<Long, Long> getQueueOffsetInFileByTime(long timestamp, BoundaryType boundaryType) {
        TieredFileSegment fileSegment = flatFile.getFileByTime(timestamp, boundaryType);
        if (fileSegment == null) {
            return Pair.of(-1L, -1L);
        }
        return Pair.of(fileSegment.getBaseOffset() / TieredConsumeQueue.CONSUME_QUEUE_STORE_UNIT_SIZE,
            fileSegment.getCommitOffset() / TieredConsumeQueue.CONSUME_QUEUE_STORE_UNIT_SIZE - 1);
    }

    public void destroy() {
        flatFile.destroy();
    }
}
/*
 * Licensed to the Apache Software Foundation (ASF) under one or more
 * contributor license agreements.  See the NOTICE file distributed with
 * this work for additional information regarding copyright ownership.
 * The ASF licenses this file to You under the Apache License, Version 2.0
 * (the "License"); you may not use this file except in compliance with
 * the License.  You may obtain a copy of the License at
 *
 *     http://www.apache.org/licenses/LICENSE-2.0
 *
 * Unless required by applicable law or agreed to in writing, software
 * distributed under the License is distributed on an "AS IS" BASIS,
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * See the License for the specific language governing permissions and
 * limitations under the License.
 */
package org.apache.rocketmq.tieredstore.file;


public class TieredFlatFileTest {

    private final String storePath = TieredStoreTestUtil.getRandomStorePath();
    private MessageQueue queue;
    private TieredMessageStoreConfig storeConfig;
    private TieredFileAllocator fileQueueFactory;

    @Before
    public void setUp() throws ClassNotFoundException, NoSuchMethodException {
        storeConfig = new TieredMessageStoreConfig();
        storeConfig.setBrokerName("brokerName");
        storeConfig.setStorePathRootDir(storePath);
        storeConfig.setTieredBackendServiceProvider("org.apache.rocketmq.tieredstore.provider.memory.MemoryFileSegment");
        queue = new MessageQueue("TieredFlatFileTest", storeConfig.getBrokerName(), 0);
        fileQueueFactory = new TieredFileAllocator(storeConfig);
    }

    @After
    public void tearDown() throws IOException {
        TieredStoreTestUtil.destroyMetadataStore();
        TieredStoreTestUtil.destroyTempDir(storePath);
        TieredStoreExecutor.shutdown();
    }

    private List<FileSegmentMetadata> getSegmentMetadataList(TieredMetadataStore metadataStore) {
        List<FileSegmentMetadata> result = new ArrayList<>();
        metadataStore.iterateFileSegment(result::add);
        return result;
    }

    @Test
    public void testFileSegment() {
        MemoryFileSegment fileSegment = new MemoryFileSegment(
            FileSegmentType.COMMIT_LOG, queue, 100, storeConfig);
        fileSegment.initPosition(fileSegment.getSize());

        String filePath = TieredStoreUtil.toPath(queue);
        TieredFlatFile fileQueue = fileQueueFactory.createFlatFileForCommitLog(filePath);
        fileQueue.updateFileSegment(fileSegment);

        TieredMetadataStore metadataStore = TieredStoreUtil.getMetadataStore(storeConfig);
        FileSegmentMetadata metadata =
            metadataStore.getFileSegment(filePath, FileSegmentType.COMMIT_LOG, 100);
        Assert.assertEquals(fileSegment.getPath(), metadata.getPath());
        Assert.assertEquals(FileSegmentType.COMMIT_LOG, FileSegmentType.valueOf(metadata.getType()));
        Assert.assertEquals(100, metadata.getBaseOffset());
        Assert.assertEquals(0, metadata.getSealTimestamp());

        fileSegment.setFull();
        fileQueue.updateFileSegment(fileSegment);
        metadata = metadataStore.getFileSegment(fileSegment.getPath(), FileSegmentType.COMMIT_LOG, 100);
        Assert.assertEquals(1000, metadata.getSize());
        Assert.assertEquals(0, metadata.getSealTimestamp());

        fileSegment
...[8825 characters omitted]...
etadataStore metadataStore, TieredFileSegment fileSegment) {
        return metadataStore.getFileSegment(
            fileSegment.getPath(), fileSegment.getFileType(), fileSegment.getBaseOffset());
    }

    @Test
    public void testRollingNewFile() {
        String filePath = TieredStoreUtil.toPath(queue);
        TieredFlatFile tieredFlatFile = fileQueueFactory.createFlatFileForCommitLog(filePath);

        TieredFileSegment fileSegment1 = new MemoryFileSegment(
            FileSegmentType.CONSUME_QUEUE, queue, 100, storeConfig);
        fileSegment1.initPosition(fileSegment1.getSize() - 100);
        tieredFlatFile.updateFileSegment(fileSegment1);

        TieredFlatFile fileQueue = fileQueueFactory.createFlatFileForConsumeQueue(filePath);
        Assert.assertEquals(1, fileQueue.getFileSegmentCount());

        fileQueue.rollingNewFile();
        Assert.assertEquals(2, fileQueue.getFileSegmentCount());
    }
}
/*
 * Licensed to the Apache Software Foundation (ASF) under one or more
 * contributor license agreements.  See the NOTICE file distributed with
 * this work for additional information regarding copyright ownership.
 * The ASF licenses this file to You under the Apache License, Version 2.0
 * (the "License"); you may not use this file except in compliance with
 * the License.  You may obtain a copy of the License at
 *
 *     http://www.apache.org/licenses/LICENSE-2.0
 *
 * Unless required by applicable law or agreed to in writing, software
 * distributed under the License is distributed on an "AS IS" BASIS,
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * See the License for the specific language governing permissions and
 * limitations under the License.
 */
package org.apache.rocketmq.tieredstore.file;


public class CompositeQueueFlatFileTest {

    private final String storePath = TieredStoreTestUtil.getRandomStorePath();
    private TieredMessageStoreConfig storeConfig;
    private TieredMetadataStore metadataStore;
    private TieredFileAllocator tieredFileAllocator;
    private MessageQueue mq;

    @Before
    public void setUp() throws ClassNotFoundException, NoSuchMethodException {
        storeConfig = new TieredMessageStoreConfig();
        storeConfig.setBrokerName("brokerName");
        storeConfig.setStorePathRootDir(storePath);
        storeConfig.setTieredBackendServiceProvider("org.apache.rocketmq.tieredstore.provider.memory.MemoryFileSegment");
        storeConfig.setCommitLogRollingInterval(0);
        storeConfig.setCommitLogRollingMinimumSize(999);
        mq = new MessageQueue("CompositeQueueFlatFileTest", storeConfig.getBrokerName(), 0);
        metadataStore = TieredStoreUtil.getMetadataStore(storeConfig);
        tieredFileAllocator = new TieredFileAllocator(storeConfig);
        TieredStoreExecutor.init();
    }

    @After
    public void tearDown() throws IOException {
        TieredStoreTestUtil.destroyCompositeFlatFileManager();
        TieredStoreTestUtil.destroyMetadataStore();
        TieredStoreTestUtil.destroyTempDir(storePath);
        TieredStoreExecutor.shutdown();
    }

    @Test
    public void testAppendCommitLog() {
        CompositeQueueFlatFile flatFile = new CompositeQueueFlatFile(tieredFileAllocator, mq);
        ByteBuffer message = MessageBufferUtilTest.buildMockedMessageBuffer();
        AppendResult result = flatFile.appendCommitLog(message);
        Assert.assertEquals(AppendResult.SUCCESS, result);
        Assert.assertEquals(122L, flatFile.commitLog.getFlatFile().getFileToWrite().getAppendPosition());
        Assert.assertEquals(0L, flatFile.commitLog.getFlatFile().getFileToWrite().getCommitPosition());

        flatFile = new CompositeQueueFlatFile(tieredFileAllocator, mq);
        flatFile.initOffset(6);
        result = flatFile.appendCommitLog(message);
        Assert.assertEquals(AppendResult.SUCCESS, result);

        message.putLong(MessageBufferUtil.QUEUE_OFFSET_POSITION, 7);
        result = flatFile.appendCommitLog(message);
        Assert.assertEquals(AppendResult.SUCCESS, result);

        flatFile.commit(true);
        Assert.assertEquals(7, flatFile.getCommitLogDispatchCommitOffset());

        flatFile.cleanExpiredFile(0);
        flatFile.destroyExpiredFile();
    }

    @Test
    public void testAppendConsumeQueue() {
        CompositeQueueFlatFile file = new CompositeQueueFlatFile(tieredFileAllocator, mq);
        DispatchRequest request = new DispatchRequest(
            mq.getTopic(), mq.getQueueId(), 51, 2, 3, 4);
        AppendResult result = file.appendConsumeQueue(request);
        Assert.assertEquals(AppendResult.OFFSET_INCORRECT, result);

        // Create new segment in file queue
        MemoryFileSegment segment = new MemoryFileSegment(FileSegmentType.CONSUME_QUEUE, mq, 20, storeConfig);
        segment.initPosition(segment.getSize());
        file.consumeQueue.getFlatFile().setBaseOffset(20L);
        file.consumeQueue.getFlatFile().getFileToWrite();

        // Recreate will load metadata and build consume queue
        file = new CompositeQueueFlatFile(tieredFileAllocator, mq);
        segment.initPosition(ConsumeQueue.CQ_STORE_UNIT_SIZE);
        result = file.appendConsumeQueue(request);
        Assert.assertEquals(AppendResult.SUCCESS, result);

        request = new DispatchRequest(
            mq.getTopic(), mq.getQueueId(), 52, 2, 3, 4);
        result = file.appendConsumeQueue(request);
        Assert.assertEquals(AppendResult.SUCCESS, result);

        file.commit(true);
        file.flushMetadata();

        QueueMetadata queueMetadata = metadataStore.getQueue(mq);
        Assert.assertEquals(53, queueMetadata.getMaxOffset());
    }

    @Test
    public void testBinarySearchInQueueByTime() throws ClassNotFoundException, NoSuchMethodException {

        // replace provider, need new factory again
        storeConfig.setTieredBackendServiceProvider("org.apache.rocketmq.tieredstore.provider.memory.MemoryFileSegmentWithoutCheck");
        tieredFileAllocator = new TieredFileAllocator(storeConfig);

        // inject store time: 0, +100, +100, +100, +200
        CompositeQueueFlatFile flatFile = new CompositeQueueFlatFile(tieredFileAllocator, mq);
        flatFile.initOffset(50);
        long timestamp1 = System.currentTimeMillis();
        ByteBuffer buffer = MessageBufferUtilTest.buildMockedMessageBuffer();
        buffer.putLong(MessageBufferUtil.QUEUE_OFFSET_POSITION, 50);
        buffer.putLong(MessageBufferUtil.STORE_TIMESTAMP_POSITION, timestamp1);
        flatFile.appendCommitLog(buffer, true);

        long timestamp2 = timestamp1 + 100;
        buffer = MessageBufferUtilTest.buildMockedMessageBuffer();
        buffer.putLong(MessageBufferUtil.QUEUE_OFFSET_POSITION, 51);
        buffer.putLong(MessageBufferUtil.STORE_TIMESTAMP_POSITION, timestamp2);
        flatFile.appendCommitLog(buffer, true);
        buffer = MessageBufferUtilTest.buildMockedMessageBuffer();
        buffer.putLong(MessageBufferUtil.QUEUE_OFFSET_POSITION, 52);
        buffer.putLong(MessageBufferUtil.STORE_TIMESTAMP_POSITION, timestamp2);
        flatFile.appendCommitLog(buffer, true);
        buffer = MessageBufferUtilTest.buildMockedMessageBuffer();
        buffer.putLong(MessageBufferUtil.QUEUE_OFFSET_POSITION, 53);
        buffer.putLong(MessageBufferUtil.STORE_TIMESTAMP_POSITION, timestamp2);
        flatFile.appendCommitLog(buffer, true);

        long timestamp3 = timestamp2 + 100;
        buffer = MessageBufferUtilTest.buildMockedMessageBuffer();
        buffer.putLong(MessageBufferUtil.QUEUE_OFFSET_POSITION, 54);
        buffer.putLong(MessageBufferUtil.STORE_TIMESTAMP_POSITION, timestamp3);
        flatFile.appendCommitLog(buffer, true);

        // append message to consume queue
        flatFile.consumeQueue.getFlatFile().setBaseOffset(50 * ConsumeQueue.CQ_STORE_UNIT_SIZE);

        for (int i = 0; i < 5; i++) {
            AppendResult appendResult = flatFile.appendConsumeQueue(new DispatchRequest(
                mq.getTopic(), mq.getQueueId(), MessageBufferUtilTest.MSG_LEN * i,
                MessageBufferUtilTest.MSG_LEN, 0, timestamp1, 50 + i,
                "", "", 0, 0, null), true);
            Assert.assertEquals(AppendResult.SUCCESS, appendResult);
        }

        // commit message will increase max consume queue offset
        flatFile.commit(true);

        Assert.assertEquals(54, flatFile.getOffsetInConsumeQueueByTime(timestamp3 + 1, BoundaryType.UPPER));
        Assert.assertEquals(54, flatFile.getOffsetInConsumeQueueByTime(timestamp3, BoundaryType.UPPER));

        Assert.assertEquals(50, flatFile.getOffsetInConsumeQueueByTime(timestamp1 - 1, BoundaryType.LOWER));
        Assert.assertEquals(50, flatFile.getOffsetInConsumeQueueByTime(timestamp1, BoundaryType.LOWER));

        Assert.assertEquals(51, flatFile.getOffsetInConsumeQueueByTime(timestamp1 + 1, BoundaryType.LOWER));
        Assert.assertEquals(51, flatFile.getOffsetInConsumeQueueByTime(timestamp2, BoundaryType.LOWER));
        Assert.assertEquals(54, flatFile.getOffsetInConsumeQueueByTime(timestamp2 + 1, BoundaryType.LOWER));
        Assert.assertEquals(54, flatFile.getOffsetInConsumeQueueByTime(timestamp3, BoundaryType.LOWER));

        Assert.assertEquals(50, flatFile.getOffsetInConsumeQueueByTime(timestamp1, BoundaryType.UPPER));
        Assert.assertEquals(50, flatFile.getOffsetInConsumeQueueByTime(timestamp1 + 1, BoundaryType.UPPER));
        Assert.assertEquals(53, flatFile.getOffsetInConsumeQueueByTime(timestamp2, BoundaryType.UPPER));
        Assert.assertEquals(53, flatFile.getOffsetInConsumeQueueByTime(timestamp2 + 1, BoundaryType.UPPER));

        Assert.assertEquals(0, flatFile.getOffsetInConsumeQueueByTime(timestamp1 - 1, BoundaryType.UPPER));
        Assert.assertEquals(55, flatFile.getOffsetInConsumeQueueByTime(timestamp3 + 1, BoundaryType.LOWER));
    }
}
CompositeQueueFlatFileTest.java
TieredCommitLogTest.java
TieredFlatFileManagerTest.java
TieredFlatFileTest.java
TieredIndexFileTest.java

~~~

#### 3. bash

~~~
cd /testbed && cat tieredstore/src/main/java/org/apache/rocketmq/tieredstore/file/CompositeFlatFile.java; grep -rn "getOffsetInQueueByTime\|getOffsetInConsumeQueueByTime\|getOffsetByTime" --include=*.java . | head -60
~~~

**Result 3**

~~~
exit code 0, 0.5s
/*
 * Licensed to the Apache Software Foundation (ASF) under one or more
 * contributor license agreements.  See the NOTICE file distributed with
 * this work for additional information regarding copyright ownership.
 * The ASF licenses this file to You under the Apache License, Version 2.0
 * (the "License"); you may not use this file except in compliance with
 * the License.  You may obtain a copy of the License at
 *
 *     http://www.apache.org/licenses/LICENSE-2.0
 *
 * Unless required by applicable law or agreed to in writing, software
 * distributed under the License is distributed on an "AS IS" BASIS,
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * See the License for the specific language governing permissions and
 * limitations under the License.
 */
package org.apache.rocketmq.tieredstore.file;

import com.github.benmanes.caffeine.cache.Cache;
import com.github.benmanes.caffeine.cache.Caffeine;
import com.github.benmanes.caffeine.cache.RemovalCause;
import java.nio.ByteBuffer;
import java.util.ArrayList;
import java.util.Comparator;
import java.util.List;
import java.util.Map;
import java.util.Optional;
import java.util.concurrent.CompletableFuture;
import java.util.concurrent.ConcurrentHashMap;
import java.util.concurrent.ConcurrentMap;
import java.util.concurrent.TimeUnit;
import java.util.concurrent.atomic.AtomicLong;
import java.util.concurrent.locks.ReentrantLock;
import org.apache.commons.lang3.StringUtils;
import org.apache.commons.lang3.tuple.Pair;
import org.apache.rocketmq.logging.org.slf4j.Logger;
import org.apache.rocketmq.logging.org.slf4j.LoggerFactory;
import org.apache.rocketmq.store.DispatchRequest;
import org.apache.rocketmq.tieredstore.common.AppendResult;
import org.apache.rocketmq.tieredstore.common.FileSegmentType;
import org.apache.rocketmq.tieredstore.common.InFlightRequestFuture;
import org.apache.rocketmq.tieredstore.common.InFlightRequestKey;
import org.apache.rocketmq.tieredstore.common.TieredMessageStoreConfig;
import org.apache.rocketmq.tieredstore.metadata.TieredMetadataStore;
import org.apache.rocketmq.tieredstore.util.CQItemBufferUtil;
import org.apache.rocketmq.tieredstore.util.MessageBufferUtil;
import org.apache.rocketmq.tieredstore.util.TieredStoreUtil;
import org.apache.rocketmq.common.BoundaryType;

public class CompositeFlatFile implements CompositeAccess {

    protected static final Logger LOGGER = LoggerFactory.getLogger(TieredStoreUtil.TIERED_STORE_LOGGER_NAME);

    protected volatile boolean closed = false;
    protected int readAheadFactor;

    /**
     * Dispatch offset represents the offset of the messages that have been
     * dispatched to the current chunk, indicating the progress of the message distribution.
     * It's consume queue current offset.
     */
    protected final AtomicLong dispatchOffset;

    protected final ReentrantLock compositeFlatFileLock;
    protected final TieredMessageStoreConfig storeConfig;
    protected final TieredMetadataStore metadataStore;

    protected final String filePath;
    protected final TieredCommitLog commitLog;
    protected final TieredConsumeQueue consumeQueue;
    protected final Cache<String, Long> groupOffsetCache;
    protected final ConcurrentMap<InFlightRequestKey, InFlightRequestFuture> inFlightRequestMap;

    public CompositeFlatFile(TieredFileAllocator fileQueueFactory, String filePath) {
        this.filePath = filePath;
        this.storeConfig = fileQueueFactory.getStoreConfig();
        this.readAheadFactor = this.storeConfig.getReadAheadMinFactor();
        this.metadataStore = TieredStoreUtil.getMetadataStore(this.storeConfig);
        this.compositeFlatFileLock = new ReentrantLock();
        this.inFlightRequestMap = new ConcurrentHashMap<>();
        this.commitLog = new TieredCommitLog(fileQueueFactory, filePath);
        this.consumeQueue = new TieredConsumeQueue(fileQueueFactory, filePath);
        this.dispatchOffset = new AtomicLong(
            this.consumeQueue.isInitialized() ? this.getConsumeQueueCommitOffset() : -1L);
        this.groupOffsetCache = this.initOffsetCache();
    }

    private Cache<String, Long> initOffsetCache() {
        return Caffeine.newBuilder()
            .expireAfterWrite(2, TimeUnit.MINUTES)
            .removalListener((key, value, cause) -> {
                if (cause.equals(RemovalCause.EXPIRED)) {
                    inFlightRequestMap.remove(new InFlightRequestKey((String) key));
                }
            }).build();
    }

    public boolean isClosed() {
        return closed;
    }

    public ReentrantLock getCompositeFlatFileLock() {
        return compositeFlatFileLock;
    }

    public long getCommitLogMinOffset() {
        return commitLog.getMinOffset();
    }

    public long getCommitLogMaxOffset() {
        return commitLog.getMaxOffset();
    }

    public long getCommitLogBeginTimestamp() {
        return commitLog.getBeginTimestamp();
    }

    @Override
    public long getCommitLogDispatchCommitOffset() {
        return commitLog.getDispatchCommitOffset();
    }

    public long getConsumeQueueBaseOffset() {
        return consumeQueue.getBaseOffset();
    }

    public long getConsumeQueueMinOffset() {
        long cqOffset = consumeQueue.getMinOffset() / TieredConsumeQueue.CONSUME_QUEUE_STORE_UNIT_SIZE;
        long effectiveOffset = this.commitLog.getMinConsumeQueueOffset();
        return Math.max(cqOffset, effectiveOffset);
    }

    public long getConsumeQueueCommitOffset() {
        return consumeQueue.getCommitOffset() / TieredConsumeQueue.CONSUME_QUEUE_STORE_UNIT_SIZE;
    }

    public long getConsumeQueueMaxOffset() {
        return consumeQueue.getMaxOffset() / TieredConsumeQueue.CONSUME_QUEUE_STORE_UNIT_SIZE;
    }

    public long getConsumeQueueEndTimestamp() {
        return consumeQueue.getEndTimestamp();
    }

    public long getDispatchOffset() {
        return dispatchOffset.get();
    }

    @Override
    public CompletableFuture<ByteBuffer> getMe
...[13599 characters omitted]...
   long offsetInTieredStore = fetcher.getOffsetInQueueByTime(topic, queueId, timestamp, boundaryType);
./tieredstore/src/main/java/org/apache/rocketmq/tieredstore/TieredMessageStore.java:310:                return next.getOffsetInQueueByTime(topic, queueId, timestamp);
./tieredstore/src/main/java/org/apache/rocketmq/tieredstore/TieredMessageStore.java:314:        return next.getOffsetInQueueByTime(topic, queueId, timestamp);
./tieredstore/src/main/java/org/apache/rocketmq/tieredstore/MessageStoreFetcher.java:53:    long getOffsetInQueueByTime(String topic, int queueId, long timestamp, BoundaryType type);
./tieredstore/src/main/java/org/apache/rocketmq/tieredstore/file/CompositeAccess.java:131:    long getOffsetInConsumeQueueByTime(long timestamp, BoundaryType boundaryType);
./tieredstore/src/main/java/org/apache/rocketmq/tieredstore/file/CompositeFlatFile.java:159:    public long getOffsetInConsumeQueueByTime(long timestamp, BoundaryType boundaryType) {
./tieredstore/src/test/java/org/apache/rocketmq/tieredstore/file/CompositeQueueFlatFileTest.java:178:        Assert.assertEquals(54, flatFile.getOffsetInConsumeQueueByTime(timestamp3 + 1, BoundaryType.UPPER));
./tieredstore/src/test/java/org/apache/rocketmq/tieredstore/file/CompositeQueueFlatFileTest.java:179:        Assert.assertEquals(54, flatFile.getOffsetInConsumeQueueByTime(timestamp3, BoundaryType.UPPER));
./tieredstore/src/test/java/org/apache/rocketmq/tieredstore/file/CompositeQueueFlatFileTest.java:181:        Assert.assertEquals(50, flatFile.getOffsetInConsumeQueueByTime(timestamp1 - 1, BoundaryType.LOWER));
./tieredstore/src/test/java/org/apache/rocketmq/tieredstore/file/CompositeQueueFlatFileTest.java:182:        Assert.assertEquals(50, flatFile.getOffsetInConsumeQueueByTime(timestamp1, BoundaryType.LOWER));
./tieredstore/src/test/java/org/apache/rocketmq/tieredstore/file/CompositeQueueFlatFileTest.java:184:        Assert.assertEquals(51, flatFile.getOffsetInConsumeQueueByTime(timestamp1 + 1, BoundaryType.LOWER));
./tieredstore/src/test/java/org/apache/rocketmq/tieredstore/file/CompositeQueueFlatFileTest.java:185:        Assert.assertEquals(51, flatFile.getOffsetInConsumeQueueByTime(timestamp2, BoundaryType.LOWER));
./tieredstore/src/test/java/org/apache/rocketmq/tieredstore/file/CompositeQueueFlatFileTest.java:186:        Assert.assertEquals(54, flatFile.getOffsetInConsumeQueueByTime(timestamp2 + 1, BoundaryType.LOWER));
./tieredstore/src/test/java/org/apache/rocketmq/tieredstore/file/CompositeQueueFlatFileTest.java:187:        Assert.assertEquals(54, flatFile.getOffsetInConsumeQueueByTime(timestamp3, BoundaryType.LOWER));
./tieredstore/src/test/java/org/apache/rocketmq/tieredstore/file/CompositeQueueFlatFileTest.java:189:        Assert.assertEquals(50, flatFile.getOffsetInConsumeQueueByTime(timestamp1, BoundaryType.UPPER));
./tieredstore/src/test/java/org/apache/rocketmq/tieredstore/file/CompositeQueueFlatFileTest.java:190:        Assert.assertEquals(50, flatFile.getOffsetInConsumeQueueByTime(timestamp1 + 1, BoundaryType.UPPER));
./tieredstore/src/test/java/org/apache/rocketmq/tieredstore/file/CompositeQueueFlatFileTest.java:191:        Assert.assertEquals(53, flatFile.getOffsetInConsumeQueueByTime(timestamp2, BoundaryType.UPPER));
./tieredstore/src/test/java/org/apache/rocketmq/tieredstore/file/CompositeQueueFlatFileTest.java:192:        Assert.assertEquals(53, flatFile.getOffsetInConsumeQueueByTime(timestamp2 + 1, BoundaryType.UPPER));
./tieredstore/src/test/java/org/apache/rocketmq/tieredstore/file/CompositeQueueFlatFileTest.java:194:        Assert.assertEquals(0, flatFile.getOffsetInConsumeQueueByTime(timestamp1 - 1, BoundaryType.UPPER));
./tieredstore/src/test/java/org/apache/rocketmq/tieredstore/file/CompositeQueueFlatFileTest.java:195:        Assert.assertEquals(55, flatFile.getOffsetInConsumeQueueByTime(timestamp3 + 1, BoundaryType.LOWER));
./tieredstore/src/test/java/org/apache/rocketmq/tieredstore/TieredMessageStoreTest.java:227:        Mockito.when(fetcher.getOffsetInQueueByTime(anyString(), anyInt(), anyLong(), eq(BoundaryType.LOWER))).thenReturn(1L);
./tieredstore/src/test/java/org/apache/rocketmq/tieredstore/TieredMessageStoreTest.java:228:        Mockito.when(nextStore.getOffsetInQueueByTime(anyString(), anyInt(), anyLong())).thenReturn(2L);
./tieredstore/src/test/java/org/apache/rocketmq/tieredstore/TieredMessageStoreTest.java:230:        Assert.assertEquals(1, store.getOffsetInQueueByTime(mq.getTopic(), mq.getQueueId(), 0, BoundaryType.LOWER));
./tieredstore/src/test/java/org/apache/rocketmq/tieredstore/TieredMessageStoreTest.java:231:        Assert.assertEquals(2, store.getOffsetInQueueByTime(mq.getTopic(), mq.getQueueId(), 1000, BoundaryType.LOWER));
./tieredstore/src/test/java/org/apache/rocketmq/tieredstore/TieredMessageStoreTest.java:233:        Mockito.when(fetcher.getOffsetInQueueByTime(anyString(), anyInt(), anyLong(), eq(BoundaryType.LOWER))).thenReturn(-1L);
./tieredstore/src/test/java/org/apache/rocketmq/tieredstore/TieredMessageStoreTest.java:234:        Assert.assertEquals(2, store.getOffsetInQueueByTime(mq.getTopic(), mq.getQueueId(), 0, BoundaryType.LOWER));
./tieredstore/src/test/java/org/apache/rocketmq/tieredstore/TieredMessageFetcherTest.java:237:        Assert.assertEquals(-1, fetcher.getOffsetInQueueByTime(mq.getTopic(), mq.getQueueId(), 0, BoundaryType.LOWER));
./tieredstore/src/test/java/org/apache/rocketmq/tieredstore/TieredMessageFetcherTest.java:240:        Assert.assertEquals(-1, fetcher.getOffsetInQueueByTime(mq.getTopic(), mq.getQueueId(), 0, BoundaryType.LOWER));
./tieredstore/src/test/java/org/apache/rocketmq/tieredstore/TieredMessageFetcherTest.java:247:        Assert.assertEquals(-1, fetcher.getOffsetInQueueByTime(mq.getTopic(), mq.getQueueId(), 0, BoundaryType.LOWER));
./tieredstore/src/test/java/org/apache/rocketmq/tieredstore/TieredMessageFetcherTest.java:258:        Assert.assertEquals(50, fetcher.getOffsetInQueueByTime(mq.getTopic(), mq.getQueueId(), 0, BoundaryType.LOWER));
./broker/src/main/java/org/apache/rocketmq/broker/processor/AdminBrokerProcessor.java:1019:                    offset = this.brokerController.getMessageStore().getOffsetInQueueByTime(mappingContext.getTopic(), item.getQueueId(), timestamp, requestHeader.getBoundaryType());
./broker/src/main/java/org/apache/rocketmq/broker/processor/AdminBrokerProcessor.java:1069:        long offset = this.brokerController.getMessageStore().getOffsetInQueueByTime(requestHeader.getTopic(), requestHeader.getQueueId(),
./broker/src/main/java/org/apache/rocketmq/broker/processor/AdminBrokerProcessor.java:1859:            return brokerController.getMessageStore().getOffsetInQueueByTime(topic, queueId, timestamp);
./broker/src/main/java/org/apache/rocketmq/broker/client/net/Broker2Client.java:141:                timeStampOffset = this.brokerController.getMessageStore().getOffsetInQueueByTime(topic, i, timeStamp);
./broker/src/test/java/org/apache/rocketmq/broker/processor/AdminBrokerProcessorTest.java:432:        when(messageStore.getOffsetInQueueByTime(anyString(), anyInt(), anyLong(), any(BoundaryType.class))).thenReturn(Long.MIN_VALUE);
./store/src/main/java/org/apache/rocketmq/store/MessageStore.java:226:    long getOffsetInQueueByTime(final String topic, final int queueId, final long timestamp);
./store/src/main/java/org/apache/rocketmq/store/MessageStore.java:237:    long getOffsetInQueueByTime(final String topic, final int queueId, final long timestamp, final BoundaryType boundaryType);
./store/src/main/java/org/apache/rocketmq/store/plugin/AbstractPluginMessageStore.java:160:    public long getOffsetInQueueByTime(String topic, int queueId, long timestamp) {
./store/src/main/java/org/apache/rocketmq/store/plugin/AbstractPluginMessageStore.java:161:        return next.getOffsetInQueueByTime(topic, queueId, timestamp);
./store/src/main/java/org/apache/rocketmq/store/ConsumeQueue.java:209:    public long getOffsetInQueueByTime(final long timestamp) {
./store/src/main/java/org/apache/rocketmq/store/ConsumeQueue.java:216:    public long getOffsetInQueueByTime(final long timestamp, final BoundaryType boundaryType) {
./store/src/main/java/org/apache/rocketmq/store/queue/BatchConsumeQueue.java:714:    public long getOffsetInQueueByTime(final long timestamp) {
./store/src/main/java/org/apache/rocketmq/store/queue/BatchConsumeQueue.java:715:        return getOffsetInQueueByTime(timestamp, BoundaryType.LOWER);
./store/src/main/java/org/apache/rocketmq/store/queue/BatchConsumeQueue.java:719:    public long getOffsetInQueueByTime(long timestamp, BoundaryType boundaryType) {
./store/src/main/java/org/apache/rocketmq/store/queue/ConsumeQueueInterface.java:95:    long getOffsetInQueueByTime(final long timestamp);
./store/src/main/java/org/apache/rocketmq/store/queue/ConsumeQueueInterface.java:104:    long getOffsetInQueueByTime(final long timestamp, final BoundaryType boundaryType);
./store/src/main/java/org/apache/rocketmq/store/DefaultMessageStore.java:1018:    public long getOffsetInQueueByTime(String topic, int queueId, long timestamp) {
./store/src/main/java/org/apache/rocketmq/store/DefaultMessageStore.java:1019:        return getOffsetInQueueByTime(topic, queueId, timestamp, BoundaryType.LOWER);
./store/src/main/java/org/apache/rocketmq/store/DefaultMessageStore.java:1022:    public long getOffsetInQueueByTime(String topic, int queueId, long timestamp, BoundaryType boundaryType) {
./store/src/main/java/org/apache/rocketmq/store/DefaultMessageStore.java:1025:            long resultOffset = logic.getOffsetInQueueByTime(timestamp, boundaryType);
./store/src/test/java/org/apache/rocketmq/store/DefaultMessageStoreTest.java:233:            long offset = messageStore.getOffsetInQueueByTime(topic, queueId, appendMessageResult.getStoreTimestamp());
./store/src/test/java/org/apache/rocketmq/store/DefaultMessageStoreTest.java:252:            long offset = messageStore.getOffsetInQueueByTime(topic, queueId, appendMessageResult.getStoreTimestamp() - skewing);

~~~

#### 4. bash

~~~
cd /testbed && sed -n 140,235p tieredstore/src/main/java/org/apache/rocketmq/tieredstore/file/CompositeFlatFile.java; sed -n 110,135p tieredstore/src/main/java/org/apache/rocketmq/tieredstore/file/CompositeAccess.java; sed -n 280,330p tieredstore/src/main/java/org/apache/rocketmq/tieredstore/TieredMessageStore.java; sed -n 530,560p tieredstore/src/main/java/org/apache/rocketmq/tieredstore/TieredMessageFetcher.java
~~~

**Result 4**

~~~
exit code 0, 0.2s

    public long getConsumeQueueEndTimestamp() {
        return consumeQueue.getEndTimestamp();
    }

    public long getDispatchOffset() {
        return dispatchOffset.get();
    }

    @Override
    public CompletableFuture<ByteBuffer> getMessageAsync(long queueOffset) {
        return getConsumeQueueAsync(queueOffset).thenComposeAsync(cqBuffer -> {
            long commitLogOffset = CQItemBufferUtil.getCommitLogOffset(cqBuffer);
            int length = CQItemBufferUtil.getSize(cqBuffer);
            return getCommitLogAsync(commitLogOffset, length);
        });
    }

    @Override
    public long getOffsetInConsumeQueueByTime(long timestamp, BoundaryType boundaryType) {
        Pair<Long, Long> pair = consumeQueue.getQueueOffsetInFileByTime(timestamp, boundaryType);
        long minQueueOffset = pair.getLeft();
        long maxQueueOffset = pair.getRight();

        if (maxQueueOffset == -1 || maxQueueOffset < minQueueOffset) {
            return -1L;
        }

        long low = minQueueOffset;
        long high = maxQueueOffset;

        long offset = 0;

        // Handle the following corner cases first:
        // 1. store time of (high) < timestamp
        // 2. store time of (low) > timestamp
        long storeTime;
        // Handle case 1
        ByteBuffer message = getMessageAsync(maxQueueOffset).join();
        storeTime = MessageBufferUtil.getStoreTimeStamp(message);
        if (storeTime < timestamp) {
            switch (boundaryType) {
                case LOWER:
                    return maxQueueOffset + 1;
                case UPPER:
                    return maxQueueOffset;
                default:
                    LOGGER.warn("CompositeFlatFile#getQueueOffsetByTime: unknown boundary boundaryType");
                    break;
            }
        }

        // Handle case 2
        message = getMessageAsync(minQueueOffset).join();
        storeTime = MessageBufferUtil.getStoreTimeStamp(message);
        if (storeTime > timestamp) {
            switch (boundaryType) {
                case LOWER:
                    return minQueueOffset;
                case UPPER:
                    return 0L;
                default:
                    LOGGER.warn("CompositeFlatFile#getQueueOffsetByTime: unknown boundary boundaryType");
                    break;
            }
        }

        // Perform binary search
        long midOffset = -1;
        long targetOffset = -1;
        long leftOffset = -1;
        long rightOffset = -1;
        while (high >= low) {
            midOffset = (low + high) / 2;
            message = getMessageAsync(midOffset).join();
            storeTime = MessageBufferUtil.getStoreTimeStamp(message);
            if (storeTime == timestamp) {
                targetOffset = midOffset;
                break;
            } else if (storeTime > timestamp) {
                high = midOffset - 1;
                rightOffset = midOffset;
            } else {
                low = midOffset + 1;
                leftOffset = midOffset;
            }
        }

        if (targetOffset != -1) {
            // We just found ONE matched record. These next to it might also share the same store-timestamp.
            offset = targetOffset;
            long previousAttempt = targetOffset;
            switch (boundaryType) {
                case LOWER:
                    while (true) {
                        long attempt = previousAttempt - 1;
     *
     * @param consumeQueueOffset the message offset
     * @param count              the number of messages to read
     * @return the consumer queue unit serialized content
     */
    CompletableFuture<ByteBuffer> getConsumeQueueAsync(long consumeQueueOffset, int count);

    /**
     * Return the consensus queue site corresponding to the confirmed site in the commitlog
     *
     * @return the maximum offset
     */
    long getCommitLogDispatchCommitOffset();

    /**
     * Gets the offset in the consume queue by timestamp and boundary type
     *
     * @param timestamp    search time
     * @param boundaryType lower or upper to decide boundary
     * @return Returns the offset of the message
     */
    long getOffsetInConsumeQueueByTime(long timestamp, BoundaryType boundaryType);

    /**
     * Mark some commit log and consume file sealed and expired
     *
                        return next.getMessageStoreTimeStamp(topic, queueId, consumeQueueOffset);
                    }
                    return time;
                });
        }
        return next.getMessageStoreTimeStampAsync(topic, queueId, consumeQueueOffset);
    }

    @Override
    public long getOffsetInQueueByTime(String topic, int queueId, long timestamp) {
        return getOffsetInQueueByTime(topic, queueId, timestamp, BoundaryType.LOWER);
    }

    @Override
    public long getOffsetInQueueByTime(String topic, int queueId, long timestamp, BoundaryType boundaryType) {
        long earliestTimeInNextStore = next.getEarliestMessageTime();
        if (earliestTimeInNextStore <= 0) {
            logger.warn("TieredMessageStore#getOffsetInQueueByTimeAsync: get earliest message time in next store failed: {}", earliestTimeInNextStore);
            return next.getOffsetInQueueByTime(topic, queueId, timestamp);
        }
        boolean isForce = storeConfig.getTieredStorageLevel() == TieredMessageStoreConfig.TieredStorageLevel.FORCE;
        if (timestamp < earliestTimeInNextStore || isForce) {
            Stopwatch stopwatch = Stopwatch.createStarted();
            long offsetInTieredStore = fetcher.getOffsetInQueueByTime(topic, queueId, timestamp, boundaryType);
            Attributes latencyAttributes = TieredStoreMetricsManager.newAttributesBuilder()
                .put(TieredStoreMetricsConstant.LABEL_OPERATION, TieredStoreMetricsConstant.OPERATION_API_GET_OFFSET_BY_TIME)
                .put(TieredStoreMetricsConstant.LABEL_TOPIC, topic)
                .build();
            TieredStoreMetricsManager.apiLatency.record(stopwatch.elapsed(TimeUnit.MILLISECONDS), latencyAttributes);
            if (offsetInTieredStore == -1 && !isForce) {
                return next.getOffsetInQueueByTime(topic, queueId, timestamp);
            }
            return offsetInTieredStore;
        }
        return next.getOffsetInQueueByTime(topic, queueId, timestamp);
    }

    @Override
    public QueryMessageResult queryMessage(String topic, String key, int maxNum, long begin, long end) {
        return queryMessageAsync(topic, key, maxNum, begin, end).join();
    }

    @Override
    public CompletableFuture<QueryMessageResult> queryMessageAsync(String topic, String key,
        int maxNum, long begin, long end) {
        long earliestTimeInNextStore = next.getEarliestMessageTime();
        if (earliestTimeInNextStore <= 0) {
            logger.warn("TieredMessageStore#queryMessageAsync: get earliest message time in next store failed: {}", earliestTimeInNextStore);
        }
        boolean isForce = storeConfig.getTieredStorageLevel() == TieredMessageStoreConfig.TieredStorageLevel.FORCE;
        QueryMessageResult result = end < earliestTimeInNextStore || isForce ?
            .exceptionally(e -> {
                LOGGER.error("TieredMessageFetcher#getMessageStoreTimeStampAsync: " +
                    "get or decode message failed: topic: {}, queue: {}, offset: {}", topic, queueId, queueOffset, e);
                return -1L;
            });
    }

    @Override
    public long getOffsetInQueueByTime(String topic, int queueId, long timestamp, BoundaryType type) {
        CompositeFlatFile flatFile = flatFileManager.getFlatFile(new MessageQueue(topic, brokerName, queueId));
        if (flatFile == null) {
            return -1L;
        }

        try {
            return flatFile.getOffsetInConsumeQueueByTime(timestamp, type);
        } catch (Exception e) {
            LOGGER.error("TieredMessageFetcher#getOffsetInQueueByTime: " +
                "get offset in queue by time failed: topic: {}, queue: {}, timestamp: {}, type: {}",
                topic, queueId, timestamp, type, e);
        }
        return -1L;
    }

    @Override
    public CompletableFuture<QueryMessageResult> queryMessageAsync(
        String topic, String key, int maxCount, long begin, long end) {

        TieredIndexFile indexFile = TieredFlatFileManager.getIndexFile(storeConfig);

        int hashCode = TieredIndexFile.indexKeyHashMethod(TieredIndexFile.buildKey(topic, key));

~~~

#### 5. bash

~~~
cd /testbed && sed -n 17,175p tieredstore/src/main/java/org/apache/rocketmq/tieredstore/file/TieredFlatFile.java; grep -rn "imestamp" tieredstore/src/main/java/org/apache/rocketmq/tieredstore/provider/TieredFileSegment.java; grep -rn "fileSegmentList\|getFileListByTime" --include=*.java tieredstore | grep -v "file/TieredFlatFile.java"
~~~

**Result 5**

~~~
exit code 0, 0.3s
package org.apache.rocketmq.tieredstore.file;

import com.alibaba.fastjson.JSON;
import com.google.common.annotations.VisibleForTesting;
import java.nio.ByteBuffer;
import java.util.ArrayList;
import java.util.Collections;
import java.util.Comparator;
import java.util.HashSet;
import java.util.LinkedList;
import java.util.List;
import java.util.Objects;
import java.util.Set;
import java.util.concurrent.CompletableFuture;
import java.util.concurrent.CopyOnWriteArrayList;
import java.util.concurrent.locks.ReentrantReadWriteLock;
import java.util.stream.Collectors;
import javax.annotation.Nullable;
import org.apache.rocketmq.logging.org.slf4j.Logger;
import org.apache.rocketmq.logging.org.slf4j.LoggerFactory;
import org.apache.rocketmq.tieredstore.common.AppendResult;
import org.apache.rocketmq.tieredstore.common.FileSegmentType;
import org.apache.rocketmq.tieredstore.exception.TieredStoreErrorCode;
import org.apache.rocketmq.tieredstore.exception.TieredStoreException;
import org.apache.rocketmq.tieredstore.metadata.FileSegmentMetadata;
import org.apache.rocketmq.tieredstore.metadata.TieredMetadataStore;
import org.apache.rocketmq.tieredstore.provider.FileSegmentAllocator;
import org.apache.rocketmq.tieredstore.provider.TieredFileSegment;
import org.apache.rocketmq.tieredstore.util.TieredStoreUtil;
import org.apache.rocketmq.common.BoundaryType;

public class TieredFlatFile {

    private static final Logger logger = LoggerFactory.getLogger(TieredStoreUtil.TIERED_STORE_LOGGER_NAME);

    private final String filePath;
    private final FileSegmentType fileType;
    private final TieredMetadataStore tieredMetadataStore;

    private volatile long baseOffset = -1L;
    private final FileSegmentAllocator fileSegmentAllocator;
    private final List<TieredFileSegment> fileSegmentList;
    private final List<TieredFileSegment> needCommitFileSegmentList;
    private final ReentrantReadWriteLock fileSegmentLock;

    public TieredFlatFile(FileSegmentAllocator fileSegmentAllocator,
        FileSegmentType fileType, String filePath) {

        this.fileType = fileType;
        this.filePath = filePath;
        this.fileSegmentList = new LinkedList<>();
        this.fileSegmentLock = new ReentrantReadWriteLock();
        this.fileSegmentAllocator = fileSegmentAllocator;
        this.needCommitFileSegmentList = new CopyOnWriteArrayList<>();
        this.tieredMetadataStore = TieredStoreUtil.getMetadataStore(fileSegmentAllocator.getStoreConfig());
        this.recoverMetadata();

        if (fileType != FileSegmentType.INDEX) {
            checkAndFixFileSize();
        }
    }

    public long getBaseOffset() {
        return baseOffset;
    }

    public void setBaseOffset(long baseOffset) {
        if (fileSegmentList.size() > 0) {
            throw new IllegalStateException("Can not set base offset after file segment has been created");
        }
        this.baseOffset = baseOffset;
    }

    public long getMinOffset() {
        fileSegmentLock.readLock().lock();
        try {
            if (fileSegmentList.isEmpty()) {
                return baseOffset;
            }
            return fileSegmentList.get(0).getBaseOffset();
        } finally {
            fileSegmentLock.readLock().unlock();
        }
    }

    public long getCommitOffset() {
        fileSegmentLock.readLock().lock();
        try {
            if (fileSegmentList.isEmpty()) {
                return baseOffset;
            }
            return fileSegmentList.get(fileSegmentList.size() - 1).getCommitOffset();
        } finally {
            fileSegmentLock.readLock().unlock();
        }
    }

    public long getMaxOffset() {
        fileSegmentLock.readLock().lock();
        try {
            if (fileSegmentList.isEmpty()) {
                return baseOffset;
            }
            return fileSegmentList.get(fileSegmentList.size() - 1).getMaxOffset();
        } finally {
            fileSegmentLock.readLock().unlock();
        }
    }

    public long getDispatchCommitOffset() {
        fileSegmentLock.readLock().lock();
        try {
            if (fileSegmentList.isEmpty()) {
                return 0;
            }
            return fileSegmentList.get(fileSegmentList.size() - 1).getDispatchCommitOffset();
        } finally {
            fileSegmentLock.readLock().unlock();
        }
    }

    public String getFilePath() {
        return filePath;
    }

    public FileSegmentType getFileType() {
        return fileType;
    }

    @VisibleForTesting
    public List<TieredFileSegment> getFileSegmentList() {
        return fileSegmentList;
    }

    protected void recoverMetadata() {
        fileSegmentList.clear();
        needCommitFileSegmentList.clear();

        tieredMetadataStore.iterateFileSegment(filePath, fileType, metadata -> {
            if (metadata.getStatus() == FileSegmentMetadata.STATUS_DELETED) {
                return;
            }

            TieredFileSegment segment = this.newSegment(fileType, metadata.getBaseOffset(), false);
            segment.initPosition(metadata.getSize());
            segment.setMinTimestamp(metadata.getBeginTimestamp());
            segment.setMaxTimestamp(metadata.getEndTimestamp());
            if (metadata.getStatus() == FileSegmentMetadata.STATUS_SEALED) {
                segment.setFull(false);
            }

            // TODO check coda/size
            fileSegmentList.add(segment);
        });

        if (!fileSegmentList.isEmpty()) {
            fileSegmentList.sort(Comparator.comparingLong(TieredFileSegment::getBaseOffset));
            baseOffset = fileSegmentList.get(0).getBaseOffset();
            needCommitFileSegmentList.addAll(
56:    private volatile long minTimestamp = Long.MAX_VALUE;
57:    private volatile long maxTimestamp = Long.MAX_VALUE;
124:    public long getMinTimestamp() {
125:        return minTimestamp;
128:    public void setMinTimestamp(long minTimestamp) {
129:        this.minTimestamp = minTimestamp;
132:    public long getMaxTimestamp() {
133:        return maxTimestamp;
136:    public void setMaxTimestamp(long maxTimestamp) {
137:        this.maxTimestamp = maxTimestamp;
189:    public AppendResult append(ByteBuffer byteBuf, long timestamp) {
201:                minTimestamp = byteBuf.getLong(TieredIndexFile.INDEX_FILE_HEADER_BEGIN_TIME_STAMP_POSITION);
202:                maxTimestamp = byteBuf.getLong(TieredIndexFile.INDEX_FILE_HEADER_END_TIME_STAMP_POSITION);
226:            if (timestamp != Long.MAX_VALUE) {
227:                maxTimestamp = timestamp;
228:                if (minTimestamp == Long.MAX_VALUE) {
229:                    minTimestamp = timestamp;
268:        codaBuffer.putLong(maxTimestamp);
tieredstore/src/main/java/org/apache/rocketmq/tieredstore/file/TieredIndexFile.java:281:        List<TieredFileSegment> fileSegmentList = flatFile.getFileListByTime(beginTime, endTime);
tieredstore/src/main/java/org/apache/rocketmq/tieredstore/file/TieredIndexFile.java:283:        for (int i = fileSegmentList.size() - 1; i >= 0; i--) {
tieredstore/src/main/java/org/apache/rocketmq/tieredstore/file/TieredIndexFile.java:284:            TieredFileSegment fileSegment = fileSegmentList.get(i);

~~~

#### 6. bash

~~~
cd /testbed && sed -n 200,420p store/src/main/java/org/apache/rocketmq/store/ConsumeQueue.java; cat common/src/main/java/org/apache/rocketmq/common/BoundaryType.java | tail -40; sed -n 205,240p store/src/main/java/org/apache/rocketmq/store/MessageStore.java
~~~

**Result 6**

~~~
exit code 0, 0.3s
    }

    @Override
    public int getUnitSize() {
        return CQ_STORE_UNIT_SIZE;
    }

    @Deprecated
    @Override
    public long getOffsetInQueueByTime(final long timestamp) {
        MappedFile mappedFile = this.mappedFileQueue.getConsumeQueueMappedFileByTime(timestamp,
            messageStore.getCommitLog(), BoundaryType.LOWER);
        return binarySearchInQueueByTime(mappedFile, timestamp, BoundaryType.LOWER);
    }

    @Override
    public long getOffsetInQueueByTime(final long timestamp, final BoundaryType boundaryType) {
        MappedFile mappedFile = this.mappedFileQueue.getConsumeQueueMappedFileByTime(timestamp,
            messageStore.getCommitLog(), boundaryType);
        return binarySearchInQueueByTime(mappedFile, timestamp, boundaryType);
    }

    private long binarySearchInQueueByTime(final MappedFile mappedFile, final long timestamp,
        BoundaryType boundaryType) {
        if (mappedFile != null) {
            long offset = 0;
            int low = minLogicOffset > mappedFile.getFileFromOffset() ? (int) (minLogicOffset - mappedFile.getFileFromOffset()) : 0;
            int high = 0;
            int midOffset = -1, targetOffset = -1, leftOffset = -1, rightOffset = -1;
            long minPhysicOffset = this.messageStore.getMinPhyOffset();
            int range = mappedFile.getFileSize();
            if (mappedFile.getWrotePosition() != 0 && mappedFile.getWrotePosition() != mappedFile.getFileSize()) {
                // mappedFile is the last one and is currently being written.
                range = mappedFile.getWrotePosition();
            }
            SelectMappedBufferResult sbr = mappedFile.selectMappedBuffer(0, range);
            if (null != sbr) {
                ByteBuffer byteBuffer = sbr.getByteBuffer();
                int ceiling = byteBuffer.limit() - CQ_STORE_UNIT_SIZE;
                int floor = low;
                high = ceiling;
                try {
                    // Handle the following corner cases first:
                    // 1. store time of (high) < timestamp
                    // 2. store time of (low) > timestamp
                    long storeTime;
                    long phyOffset;
                    int size;
                    // Handle case 1
                    byteBuffer.position(ceiling);
                    phyOffset = byteBuffer.getLong();
                    size = byteBuffer.getInt();
                    storeTime = messageStore.getCommitLog().pickupStoreTimestamp(phyOffset, size);
                    if (storeTime < timestamp) {
                        switch (boundaryType) {
                            case LOWER:
                                return (mappedFile.getFileFromOffset() + ceiling + CQ_STORE_UNIT_SIZE) / CQ_STORE_UNIT_SIZE;
                            case UPPER:
                                return (mappedFile.getFileFromOffset() + ceiling) / CQ_STORE_UNIT_SIZE;
                            default:
                                log.warn("Unknown boundary type");
                                break;
                        }
                    }

                    // Handle case 2
                    byteBuffer.position(floor);
                    phyOffset = byteBuffer.getLong();
                    size = byteBuffer.getInt();
                    storeTime = messageStore.getCommitLog().pickupStoreTimestamp(phyOffset, size);
                    if (storeTime > timestamp) {
                        switch (boundaryType) {
                            case LOWER:
                                return mappedFile.getFileFromOffset() / CQ_STORE_UNIT_SIZE;
                            case UPPER:
                                return 0;
                            default:
                                log.warn("Unknown boundary type");
                                break;
                        }
                    }

                    // Perform binary search
                    while (high >= low) {
                        midOffset = (low + high) / (2 * CQ_STORE_UNIT_SIZE) * CQ_STORE_UNIT_SIZE;
                        byteBuffer.position(midOffset);
                        phyOffset = byteBuffer.getLong();
                        size = byteBuffer.getInt();
                        if (phyOffset < minPhysicOffset) {
                            low = midOffset + CQ_STORE_UNIT_SIZE;
                            leftOffset = midOffset;
                            continue;
                        }

                        storeTime = this.messageStore.getCommitLog().pickupStoreTimestamp(phyOffset, size);
                        if (storeTime < 0) {
                            log.warn("Failed to query store timestamp for commit log offset: {}", phyOffset);
                            return 0;
                        } else if (storeTime == timestamp) {
                            targetOffset = midOffset;
                            break;
                        } else if (storeTime > timestamp) {
                            high = midOffset - CQ_STORE_UNIT_SIZE;
                            rightOffset = midOffset;
                        } else {
                            low = midOffset + CQ_STORE_UNIT_SIZE;
                            leftOffset = midOffset;
                        }
                    }

                    if (targetOffset != -1) {
                        // We just found ONE matched record. These next to it might also share the same store-timestamp.
                        offset = targetOffset;
                        switch (boundaryType) {
                            case LOWER: {
                                int previousAttempt = targetOffset;
                                while (true) {
                                    int attempt = previousAttempt - CQ_STORE_UNIT_SIZE;
                                    if (attempt < floor) {
                                        break;
                                    }
                                    byteBuffer.position(attempt);
                                    long physicalOffset = byteBuffer.getLong();
                                    int messageSize = byteBuffer.getInt();
                                    long messageStoreTimestamp = messageStore.getCommitLog()
                                        .pickupStoreTimestamp(physicalOffset, messageSize);
                                    if (messageStoreTimestamp == timestamp) {
                                        previousAttempt = attempt;
                                        continue;
                                    }
                                    break;
                                }
                                offset = previousAttempt;
                                break;
                            }
                            case UPPER: {
                                int previousAttempt = targetOffset;
                                while (true) {
                                    int attempt = previousAttempt + CQ_STORE_UNIT_SIZE;
                                    if (attempt > ceiling) {
                                        break;
                                    }
                                    byteBuffer.position(attempt);
                                    long physicalOffset = byteBuffer.getLong();
                                    int messageSize = byteBuffer.getInt();
                                    long messageStoreTimestamp = messageStore.getCommitLog()
                                        .pickupStoreTimestamp(physicalOffset, messageSize);
                                    if (messageStoreTimestamp == timestamp) {
                                        previousAttempt = attempt;
                                        continue;
                                    }
                                    break;
                                }
                                offset = previousAttempt;
                                break;
                            }
                            default: {
                                log.warn("Unknown boundary type");
                                break;
                            }
                        }
                    } else {
                        // Given timestamp does not have any message records. But we have a range enclosing the
                        // timestamp.
                        /*
                         * Consider the follow case: t2 has no consume queue entry and we are searching offset of
                         * t2 for lower and upper boundaries.
                         *  --------------------------
                         *   timestamp   Consume Queue
                         *       t1          1
                         *       t1          2
                         *       t1          3
                         *       t3          4
                         *       t3          5
                         *   --------------------------
                         * Now, we return 3 as upper boundary of t2 and 4 as its lower boundary. It looks
                         * contradictory at first sight, but it does make sense when performing range queries.
                         */
                        switch (boundaryType) {
                            case LOWER: {
                                offset = rightOffset;
                                break;
                            }

                            case UPPER: {
                                offset = leftOffset;
                                break;
                            }
                            default: {
                                log.warn("Unknown boundary type");
                                break;
                            }
                        }
                    }
                    return (mappedFile.getFileFromOffset() + offset) / CQ_STORE_UNIT_SIZE;
                } finally {
                    sbr.release();
                }
            }
        }
        return 0;
    }

    @Override
    public void truncateDirtyLogicFiles(long phyOffset) {
        truncateDirtyLogicFiles(phyOffset, true);
    }

    public void truncateDirtyLogicFiles(long phyOffset, boolean deleteFile) {

        int logicFileSize = this.mappedFileSize;

        this.setMaxPhysicOffset(phyOffset);
        long maxExtAddr = 1;
        boolean shouldDeleteFile = false;
        while (true) {
            MappedFile mappedFile = this.mappedFileQueue.getLastMappedFile();
            if (mappedFile != null) {
                ByteBuffer byteBuffer = mappedFile.sliceByteBuffer();

                mappedFile.setWrotePosition(0);
 * the License.  You may obtain a copy of the License at
 *
 *     http://www.apache.org/licenses/LICENSE-2.0
 *
 * Unless required by applicable law or agreed to in writing, software
 * distributed under the License is distributed on an "AS IS" BASIS,
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * See the License for the specific language governing permissions and
 * limitations under the License.
 */
package org.apache.rocketmq.common;

public enum BoundaryType {
    /**
     * Indicate that lower boundary is expected.
     */
    LOWER("lower"),

    /**
     * Indicate that upper boundary is expected.
     */
    UPPER("upper");

    private String name;

    BoundaryType(String name) {
        this.name = name;
    }

    public String getName() {
        return name;
    }

    public static BoundaryType getType(String name) {
        if (BoundaryType.UPPER.getName().equalsIgnoreCase(name)) {
            return UPPER;
        }
        return LOWER;
    }
}

    void setTimerMessageStore(TimerMessageStore timerMessageStore);

    /**
     * Get the offset of the message in the commit log, which is also known as physical offset.
     *
     * @param topic              Topic of the message to lookup.
     * @param queueId            Queue ID.
     * @param consumeQueueOffset offset of consume queue.
     * @return physical offset.
     */
    long getCommitLogOffsetInQueue(final String topic, final int queueId, final long consumeQueueOffset);

    /**
     * Look up the physical offset of the message whose store timestamp is as specified.
     *
     * @param topic     Topic of the message.
     * @param queueId   Queue ID.
     * @param timestamp Timestamp to look up.
     * @return physical offset which matches.
     */
    long getOffsetInQueueByTime(final String topic, final int queueId, final long timestamp);

    /**
     * Look up the physical offset of the message whose store timestamp is as specified with specific boundaryType.
     *
     * @param topic        Topic of the message.
     * @param queueId      Queue ID.
     * @param timestamp    Timestamp to look up.
     * @param boundaryType Lower or Upper
     * @return physical offset which matches.
     */
    long getOffsetInQueueByTime(final String topic, final int queueId, final long timestamp, final BoundaryType boundaryType);

    /**
     * Look up the message by given commit log offset.

~~~

#### 7. bash

~~~
cd /testbed && sed -n 640,800p store/src/main/java/org/apache/rocketmq/store/queue/BatchConsumeQueue.java; sed -n 17,60p tieredstore/src/test/java/org/apache/rocketmq/tieredstore/file/TieredFlatFileTest.java; sed -n 225,265p tieredstore/src/test/java/org/apache/rocketmq/tieredstore/TieredMessageFetcherTest.java; git log --oneline -8 -- tieredstore/src/main/java/org/apache/rocketmq/tieredstore/file/TieredFlatFile.java; git log --oneline -S"getFileByTime" | cat
~~~

**Result 7**

~~~
exit code 0, 3.1s
            targetBcq = lastBcq;
            targetMinOffset = minForLastBcq;
        } else {
            boolean searchBcqByCacheEnable = this.messageStore.getMessageStoreConfig().isSearchBcqByCacheEnable();
            if (searchBcqByCacheEnable) {
                // it's not the last BCQ file, so search it through cache.
                targetBcq = this.searchOffsetFromCache(msgOffset);
                // not found in cache
                if (targetBcq == null) {
                    MappedFile firstBcq = mappedFileQueue.getFirstMappedFile();
                    BatchOffsetIndex minForFirstBcq = getMinMsgOffset(firstBcq, false, false);
                    if (minForFirstBcq != null && minForFirstBcq.getMsgOffset() <= msgOffset && msgOffset < minForLastBcq.getMsgOffset()) {
                        // old search logic
                        targetBcq = this.searchOffsetFromFiles(msgOffset);
                    }
                    log.warn("cache is not working on BCQ [Topic: {}, QueueId: {}] for msgOffset: {}, targetBcq: {}", this.topic, this.queueId, msgOffset, targetBcq);
                }
            } else {
                // old search logic
                targetBcq = this.searchOffsetFromFiles(msgOffset);
            }

            if (targetBcq == null) {
                return null;
            }

            targetMinOffset = getMinMsgOffset(targetBcq, false, false);
        }

        BatchOffsetIndex targetMaxOffset = getMaxMsgOffset(targetBcq, false, false);
        if (null == targetMinOffset || null == targetMaxOffset) {
            return null;
        }

        // then use binary search to find the indexed position
        SelectMappedBufferResult sbr = targetMinOffset.getMappedFile().selectMappedBuffer(0);
        try {
            ByteBuffer byteBuffer = sbr.getByteBuffer();
            int left = targetMinOffset.getIndexPos(), right = targetMaxOffset.getIndexPos();
            int mid = binarySearch(byteBuffer, left, right, CQ_STORE_UNIT_SIZE, MSG_BASE_OFFSET_INDEX, msgOffset);
            if (mid != -1) {
                // return a buffer that needs to be released manually.
                return targetMinOffset.getMappedFile().selectMappedBuffer(mid);
            }
        } finally {
            sbr.release();
        }
        return null;
    }

    public MappedFile searchOffsetFromFiles(long msgOffset) {
        MappedFile targetBcq = null;
        // find the mapped file one by one reversely
        int mappedFileNum = this.mappedFileQueue.getMappedFiles().size();
        for (int i = mappedFileNum - 1; i >= 0; i--) {
            MappedFile mappedFile = mappedFileQueue.getMappedFiles().get(i);
            BatchOffsetIndex tmpMinMsgOffset = getMinMsgOffset(mappedFile, false, false);
            if (null != tmpMinMsgOffset && tmpMinMsgOffset.getMsgOffset() <= msgOffset) {
                targetBcq = mappedFile;
                break;
            }
        }

        return targetBcq;
    }

    /**
     * Find the message whose timestamp is the smallest, greater than or equal to the given time.
     *
     * @param timestamp
     * @return
     */
    @Deprecated
    @Override
    public long getOffsetInQueueByTime(final long timestamp) {
        return getOffsetInQueueByTime(timestamp, BoundaryType.LOWER);
    }

    @Override
    public long getOffsetInQueueByTime(long timestamp, BoundaryType boundaryType) {
        MappedFile targetBcq;
        BatchOffsetIndex targetMinOffset;

        // first check the last bcq
        MappedFile lastBcq = mappedFileQueue.getLastMappedFile();
        BatchOffsetIndex minForLastBcq = getMinMsgOffset(lastBcq, false, true);
        if (null != minForLastBcq && minForLastBcq.getStoreTimestamp() <= timestamp) {
            // found, it's the last bcq.
            targetBcq = lastBcq;
            targetMinOffset = minForLastBcq;
        } else {
            boolean searchBcqByCacheEnable = this.messageStore.getMessageStoreConfig().isSearchBcqByCacheEnable();
            if (searchBcqByCacheEnable) {
                // it's not the last BCQ file, so search it through cache.
                targetBcq = this.searchTimeFromCache(timestamp);
                if (targetBcq == null) {
                    // not found in cache
                    MappedFile firstBcq = mappedFileQueue.getFirstMappedFile();
                    BatchOffsetIndex minForFirstBcq = getMinMsgOffset(firstBcq, false, true);
                    if (minForFirstBcq != null && minForFirstBcq.getStoreTimestamp() <= timestamp && timestamp < minForLastBcq.getStoreTimestamp()) {
                        // old search logic
                        targetBcq = this.searchTimeFromFiles(timestamp);
                    }
                    log.warn("cache is not working on BCQ [Topic: {}, QueueId: {}] for timestamp: {}, targetBcq: {}", this.topic, this.queueId, timestamp, targetBcq);
                }
            } else {
                // old search logic
                targetBcq = this.searchTimeFromFiles(timestamp);
            }

            if (targetBcq == null) {
                return -1;
            }
            targetMinOffset = getMinMsgOffset(targetBcq, false, true);
        }

        BatchOffsetIndex targetMaxOffset = getMaxMsgOffset(targetBcq, false, true);
        if (null == targetMinOffset || null == targetMaxOffset) {
            return -1;
        }

        //then use binary search to find the indexed position
        SelectMappedBufferResult sbr = targetMinOffset.getMappedFile().selectMappedBuffer(0);
        try {
            ByteBuffer byteBuffer = sbr.getByteBuffer();
            int left = targetMinOffset.getIndexPos(), right = targetMaxOffset.getIndexPos();
            long maxQueueTimestamp = byteBuffer.getLong(right + MSG_STORE_TIME_OFFSET_INDEX);
            if (timestamp >= maxQueueTimestamp) {
                return byteBuffer.getLong(right + MSG_BASE_OFFSET_INDEX);
            }
            int mid = binarySearchRight(byteBuffer, left, right, CQ_STORE_UNIT_SIZE, MSG_STORE_TIME_OFFSET_INDEX, timestamp, boundaryType);
            if (mid != -1) {
                return byteBuffer.getLong(mid + MSG_BASE_OFFSET_INDEX);
            }
        } finally {
            sbr.release();
        }

        return -1;
    }

    private MappedFile searchTimeFromFiles(long timestamp) {
        MappedFile targetBcq = null;

        int mappedFileNum = this.mappedFileQueue.getMappedFiles().size();
        for (int i = mappedFileNum - 1; i >= 0; i--) {
            MappedFile mappedFile = mappedFileQueue.getMappedFiles().get(i);
            BatchOffsetIndex tmpMinMsgOffset = getMinMsgOffset(mappedFile, false, true);
            if (tmpMinMsgOffset == null) {
                //Maybe the new file
                continue;
            }
            BatchOffsetIndex tmpMaxMsgOffset = getMaxMsgOffset(mappedFile, false, true);
            //Here should not be null
            if (tmpMaxMsgOffset == null) {
                break;
            }
            if (tmpMaxMsgOffset.getStoreTimestamp() >= timestamp) {
                if (tmpMinMsgOffset.getStoreTimestamp() <= timestamp) {
                    targetBcq = mappedFile;
                    break;
package org.apache.rocketmq.tieredstore.file;

import java.io.IOException;
import java.nio.ByteBuffer;
import java.util.ArrayList;
import java.util.List;
import org.apache.rocketmq.common.message.MessageQueue;
import org.apache.rocketmq.tieredstore.TieredStoreTestUtil;
import org.apache.rocketmq.tieredstore.common.FileSegmentType;
import org.apache.rocketmq.tieredstore.common.TieredMessageStoreConfig;
import org.apache.rocketmq.tieredstore.common.TieredStoreExecutor;
import org.apache.rocketmq.tieredstore.metadata.FileSegmentMetadata;
import org.apache.rocketmq.tieredstore.metadata.TieredMetadataStore;
import org.apache.rocketmq.tieredstore.provider.TieredFileSegment;
import org.apache.rocketmq.tieredstore.provider.memory.MemoryFileSegment;
import org.apache.rocketmq.tieredstore.util.TieredStoreUtil;
import org.junit.After;
import org.junit.Assert;
import org.junit.Before;
import org.junit.Test;

public class TieredFlatFileTest {

    private final String storePath = TieredStoreTestUtil.getRandomStorePath();
    private MessageQueue queue;
    private TieredMessageStoreConfig storeConfig;
    private TieredFileAllocator fileQueueFactory;

    @Before
    public void setUp() throws ClassNotFoundException, NoSuchMethodException {
        storeConfig = new TieredMessageStoreConfig();
        storeConfig.setBrokerName("brokerName");
        storeConfig.setStorePathRootDir(storePath);
        storeConfig.setTieredBackendServiceProvider("org.apache.rocketmq.tieredstore.provider.memory.MemoryFileSegment");
        queue = new MessageQueue("TieredFlatFileTest", storeConfig.getBrokerName(), 0);
        fileQueueFactory = new TieredFileAllocator(storeConfig);
    }

    @After
    public void tearDown() throws IOException {
        TieredStoreTestUtil.destroyMetadataStore();
        TieredStoreTestUtil.destroyTempDir(storePath);
        TieredStoreExecutor.shutdown();
    }
        long result1 = fetcher.getEarliestMessageTimeAsync(mq.getTopic(), mq.getQueueId()).join();
        long result2 = fetcher.getMessageStoreTimeStampAsync(mq.getTopic(), mq.getQueueId(), 0).join();
        Assert.assertEquals(result1, result2);
        Assert.assertEquals(currentTimeMillis1, result1);

        long result3 = fetcher.getMessageStoreTimeStampAsync(mq.getTopic(), mq.getQueueId(), 1).join();
        Assert.assertEquals(currentTimeMillis2, result3);
    }

    @Test
    public void testGetOffsetInQueueByTime() {
        TieredMessageFetcher fetcher = new TieredMessageFetcher(storeConfig);
        Assert.assertEquals(-1, fetcher.getOffsetInQueueByTime(mq.getTopic(), mq.getQueueId(), 0, BoundaryType.LOWER));

        CompositeQueueFlatFile flatFile = TieredFlatFileManager.getInstance(storeConfig).getOrCreateFlatFileIfAbsent(mq);
        Assert.assertEquals(-1, fetcher.getOffsetInQueueByTime(mq.getTopic(), mq.getQueueId(), 0, BoundaryType.LOWER));
        Assert.assertNotNull(flatFile);

        // offset has not been initialized, so put message would be failed
        AppendResult appendResult = flatFile.appendConsumeQueue(new DispatchRequest(mq.getTopic(), mq.getQueueId(), 50, 0, MessageBufferUtilTest.MSG_LEN, 0), true);
        Assert.assertEquals(AppendResult.OFFSET_INCORRECT, appendResult);
        flatFile.commit(true);
        Assert.assertEquals(-1, fetcher.getOffsetInQueueByTime(mq.getTopic(), mq.getQueueId(), 0, BoundaryType.LOWER));

        long timestamp = System.currentTimeMillis();
        ByteBuffer buffer = MessageBufferUtilTest.buildMockedMessageBuffer();
        buffer.putLong(MessageBufferUtil.QUEUE_OFFSET_POSITION, 50);
        buffer.putLong(MessageBufferUtil.STORE_TIMESTAMP_POSITION, timestamp);
        flatFile.initOffset(50);
        flatFile.appendCommitLog(buffer, true);
        appendResult = flatFile.appendConsumeQueue(new DispatchRequest(mq.getTopic(), mq.getQueueId(), 0, MessageBufferUtilTest.MSG_LEN, 0, timestamp, 50, "", "", 0, 0, null), true);
        Assert.assertEquals(AppendResult.SUCCESS, appendResult);
        flatFile.commit(true);
        Assert.assertEquals(50, fetcher.getOffsetInQueueByTime(mq.getTopic(), mq.getQueueId(), 0, BoundaryType.LOWER));
    }

    @Test
    public void testQueryMessageAsync() {
        // skip this test on windows
        Assume.assumeFalse(SystemUtils.IS_OS_WINDOWS);
        Assume.assumeFalse(SystemUtils.IS_OS_LINUX);
b2deef179 [ISSUE #7144] Accelerate the recovery speed of the tiered storage module (#7145)
1fe5d6233 [ISSUE #7074] Allow a BoundaryType to be specified when retrieving offset based on the timestamp (#7082)
2c5808b9f [#ISSUE 7035] Fix correct min offset behavior in tiered storage (#7038)
c96a0b566 [ISSUE #6933] Support delete expired or damaged file in tiered storage and optimize fetch code (#6952)
6eac10700 [ISSUE #6633] [RIP-65] Improving Tiered Storage Implementation (#6781)
970021128 [ISSUE #5874] implement file queue for tiered storage (#5875)

~~~

#### 8. bash

~~~
cd /testbed && grep -n "getConsumeQueueMappedFileByTime" -A75 store/src/main/java/org/apache/rocketmq/store/MappedFileQueue.java; grep -n "ByTime" -B3 -A40 store/src/test/java/org/apache/rocketmq/store/MappedFileQueueTest.java | head -150
~~~

**Result 8**

~~~
exit code 0, 0.3s
83:    public MappedFile getConsumeQueueMappedFileByTime(final long timestamp, CommitLog commitLog,
84-        BoundaryType boundaryType) {
85-        Object[] mfs = copyMappedFiles(0);
86-        if (null == mfs) {
87-            return null;
88-        }
89-
90-        /*
91-         * Make sure each mapped file in consume queue has accurate start and stop time in accordance with commit log
92-         * mapped files. Note last modified time from file system is not reliable.
93-         */
94-        for (int i = mfs.length - 1; i >= 0; i--) {
95-            DefaultMappedFile mappedFile = (DefaultMappedFile) mfs[i];
96-            // Figure out the earliest message store time in the consume queue mapped file.
97-            if (mappedFile.getStartTimestamp() < 0) {
98-                SelectMappedBufferResult selectMappedBufferResult = mappedFile.selectMappedBuffer(0, ConsumeQueue.CQ_STORE_UNIT_SIZE);
99-                if (null != selectMappedBufferResult) {
100-                    try {
101-                        ByteBuffer buffer = selectMappedBufferResult.getByteBuffer();
102-                        long physicalOffset = buffer.getLong();
103-                        int messageSize = buffer.getInt();
104-                        long messageStoreTime = commitLog.pickupStoreTimestamp(physicalOffset, messageSize);
105-                        if (messageStoreTime > 0) {
106-                            mappedFile.setStartTimestamp(messageStoreTime);
107-                        }
108-                    } finally {
109-                        selectMappedBufferResult.release();
110-                    }
111-                }
112-            }
113-            // Figure out the latest message store time in the consume queue mapped file.
114-            if (i < mfs.length - 1 && mappedFile.getStopTimestamp() < 0) {
115-                SelectMappedBufferResult selectMappedBufferResult = mappedFile.selectMappedBuffer(mappedFileSize - ConsumeQueue.CQ_STORE_UNIT_SIZE, ConsumeQueue.CQ_STORE_UNIT_SIZE);
116-                if (null != selectMappedBufferResult) {
117-                    try {
118-                        ByteBuffer buffer = selectMappedBufferResult.getByteBuffer();
119-                        long physicalOffset = buffer.getLong();
120-                        int messageSize = buffer.getInt();
121-                        long messageStoreTime = commitLog.pickupStoreTimestamp(physicalOffset, messageSize);
122-                        if (messageStoreTime > 0) {
123-                            mappedFile.setStopTimestamp(messageStoreTime);
124-                        }
125-                    } finally {
126-                        selectMappedBufferResult.release();
127-                    }
128-                }
129-            }
130-        }
131-
132-        switch (boundaryType) {
133-            case LOWER: {
134-                for (int i = 0; i < mfs.length; i++) {
135-                    DefaultMappedFile mappedFile = (DefaultMappedFile) mfs[i];
136-                    if (i < mfs.length - 1) {
137-                        long stopTimestamp = mappedFile.getStopTimestamp();
138-                        if (stopTimestamp >= timestamp) {
139-                            return mappedFile;
140-                        }
141-                    }
142-
143-                    // Just return the latest one.
144-                    if (i == mfs.length - 1) {
145-                        return mappedFile;
146-                    }
147-                }
148-            }
149-            case UPPER: {
150-                for (int i = mfs.length - 1; i >= 0; i--) {
151-                    DefaultMappedFile mappedFile = (DefaultMappedFile) mfs[i];
152-                    if (mappedFile.getStartTimestamp() <= timestamp) {
153-                        return mappedFile;
154-                    }
155-                }
156-            }
157-
158-            default: {
224-    }
225-
226-    @Test
227:    public void testDeleteExpiredFileByTime() throws Exception {
228-        MappedFileQueue mappedFileQueue =
229-            new MappedFileQueue(storePath + File.separator + "f/", 1024, null);
230-
231-        for (int i = 0; i < 100; i++) {
232-            MappedFile mappedFile = mappedFileQueue.getLastMappedFile(0);
233-            assertThat(mappedFile).isNotNull();
234-            byte[] bytes = new byte[512];
235-            assertThat(mappedFile.appendMessage(bytes)).isTrue();
236-        }
237-
238-        assertThat(mappedFileQueue.getMappedFiles().size()).isEqualTo(50);
239-        long expiredTime = 100 * 1000;
240-        for (int i = 0; i < mappedFileQueue.getMappedFiles().size(); i++) {
241-            DefaultMappedFile mappedFile = (DefaultMappedFile) mappedFileQueue.getMappedFiles().get(i);
242-            if (i < 5) {
243-                mappedFile.getFile().setLastModified(System.currentTimeMillis() - expiredTime * 2);
244-            }
245-            if (i > 20) {
246-                mappedFile.getFile().setLastModified(System.currentTimeMillis() - expiredTime * 2);
247-            }
248-        }
249-        int maxBatchDeleteFilesNum = 50;
250:        mappedFileQueue.deleteExpiredFileByTime(expiredTime, 0, 0, false, maxBatchDeleteFilesNum);
251-        assertThat(mappedFileQueue.getMappedFiles().size()).isEqualTo(45);
252-    }
253-
254-    @Test
255-    public void testFindMappedFile_ByIteration() {
256-        MappedFileQueue mappedFileQueue =
257-            new MappedFileQueue(storePath + File.separator + "g/", 1024, null);
258-        for (int i = 0; i < 3; i++) {
259-            MappedFile mappedFile = mappedFileQueue.getLastMappedFile(1024 * i);
260-            mappedFile.setWrotePosition(1024);
261-        }
262-
263-        assertThat(mappedFileQueue.findMappedFileByOffset(1028).getFileFromOffset()).isEqualTo(1024);
264-
265-        // Switch two MappedFiles and verify findMappedFileByOffset method
266-        MappedFile tmpFile = mappedFileQueue.getMappedFiles().get(1);
267-        mappedFileQueue.getMappedFiles().set(1, mappedFileQueue.getMappedFiles().get(2));
268-        mappedFileQueue.getMappedFiles().set(2, tmpFile);
269-        assertThat(mappedFileQueue.findMappedFileByOffset(1028).getFileFromOffset()).isEqualTo(1024);
270-    }
271-
272-    @Test
273-    public void testMappedFile_SwapMap() {
274-        // four-byte string.
275-        final String fixedMsg = "abcdefgh";
276-        final int mappedFileSize = 102400;
277-
278-        MappedFileQueue mappedFileQueue =
279-            new MappedFileQueue(storePath + File.separator + "b/", mappedFileSize, null);
280-
281-        ThreadPoolExecutor executor = new ThreadPoolExecutor(3, 3, 1000 * 60,
282-            TimeUnit.MILLISECONDS,
283-            new LinkedBlockingQueue<>(),
284-            new ThreadFactoryImpl("testThreadPool"));
285-
286-        for (int i = 0; i < mappedFileSize; i++) {
287-            MappedFile mappedFile = mappedFileQueue.getLastMappedFile(0);
288-            assertThat(mappedFile).isNotNull();
289-            assertThat(mappedFile.appendMessage(fixedMsg.getBytes())).isTrue();
290-        }

~~~

#### 9. bash

~~~
cd /testbed && sed -n 185,250p tieredstore/src/main/java/org/apache/rocketmq/tieredstore/provider/TieredFileSegment.java; sed -n 222,330p tieredstore/src/main/java/org/apache/rocketmq/tieredstore/file/CompositeFlatFile.java; sed -n 215,240p tieredstore/src/test/java/org/apache/rocketmq/tieredstore/TieredMessageStoreTest.java; git show 1fe5d6233 --stat | cat
~~~

**Result 9**

~~~
exit code 0, 0.4s
        }
    }

    @SuppressWarnings("NonAtomicOperationOnVolatileField")
    public AppendResult append(ByteBuffer byteBuf, long timestamp) {
        if (closed) {
            return AppendResult.FILE_CLOSED;
        }

        bufferLock.lock();
        try {
            if (full || codaBuffer != null) {
                return AppendResult.FILE_FULL;
            }

            if (fileType == FileSegmentType.INDEX) {
                minTimestamp = byteBuf.getLong(TieredIndexFile.INDEX_FILE_HEADER_BEGIN_TIME_STAMP_POSITION);
                maxTimestamp = byteBuf.getLong(TieredIndexFile.INDEX_FILE_HEADER_END_TIME_STAMP_POSITION);
                appendPosition += byteBuf.remaining();
                // IndexFile is large and not change after compaction, no need deep copy
                bufferList.add(byteBuf);
                setFull();
                return AppendResult.SUCCESS;
            }

            if (appendPosition + byteBuf.remaining() > maxSize) {
                setFull();
                return AppendResult.FILE_FULL;
            }

            if (bufferList.size() > storeConfig.getTieredStoreGroupCommitCount()
                || appendPosition - commitPosition > storeConfig.getTieredStoreGroupCommitSize()) {
                commitAsync();
            }

            if (bufferList.size() > storeConfig.getTieredStoreMaxGroupCommitCount()) {
                logger.debug("File segment append buffer full, file: {}, buffer size: {}, pending bytes: {}",
                    getPath(), bufferList.size(), appendPosition - commitPosition);
                return AppendResult.BUFFER_FULL;
            }

            if (timestamp != Long.MAX_VALUE) {
                maxTimestamp = timestamp;
                if (minTimestamp == Long.MAX_VALUE) {
                    minTimestamp = timestamp;
                }
            }

            appendPosition += byteBuf.remaining();

            // deep copy buffer
            ByteBuffer byteBuffer = ByteBuffer.allocateDirect(byteBuf.remaining());
            byteBuffer.put(byteBuf);
            byteBuffer.flip();
            byteBuf.rewind();

            bufferList.add(byteBuffer);
            return AppendResult.SUCCESS;
        } finally {
            bufferLock.unlock();
        }
    }

    public void setCommitPosition(long commitPosition) {
        this.commitPosition = commitPosition;
    }
            } else {
                low = midOffset + 1;
                leftOffset = midOffset;
            }
        }

        if (targetOffset != -1) {
            // We just found ONE matched record. These next to it might also share the same store-timestamp.
            offset = targetOffset;
            long previousAttempt = targetOffset;
            switch (boundaryType) {
                case LOWER:
                    while (true) {
                        long attempt = previousAttempt - 1;
                        if (attempt < minQueueOffset) {
                            break;
                        }
                        message = getMessageAsync(attempt).join();
                        storeTime = MessageBufferUtil.getStoreTimeStamp(message);
                        if (storeTime == timestamp) {
                            previousAttempt = attempt;
                            continue;
                        }
                        break;
                    }
                    offset = previousAttempt;
                    break;
                case UPPER:
                    while (true) {
                        long attempt = previousAttempt + 1;
                        if (attempt > maxQueueOffset) {
                            break;
                        }

                        message = getMessageAsync(attempt).join();
                        storeTime = MessageBufferUtil.getStoreTimeStamp(message);
                        if (storeTime == timestamp) {
                            previousAttempt = attempt;
                            continue;
                        }
                        break;
                    }
                    offset = previousAttempt;
                    break;
                default:
                    LOGGER.warn("CompositeFlatFile#getQueueOffsetByTime: unknown boundary boundaryType");
                    break;
            }
        } else {
            // Given timestamp does not have any message records. But we have a range enclosing the
            // timestamp.
            /*
             * Consider the follow case: t2 has no consume queue entry and we are searching offset of
             * t2 for lower and upper boundaries.
             *  --------------------------
             *   timestamp   Consume Queue
             *       t1          1
             *       t1          2
             *       t1          3
             *       t3          4
             *       t3          5
             *   --------------------------
             * Now, we return 3 as upper boundary of t2 and 4 as its lower boundary. It looks
             * contradictory at first sight, but it does make sense when performing range queries.
             */
            switch (boundaryType) {
                case LOWER: {
                    offset = rightOffset;
                    break;
                }

                case UPPER: {
                    offset = leftOffset;
                    break;
                }
                default: {
                    LOGGER.warn("CompositeFlatFile#getQueueOffsetByTime: unknown boundary boundaryType");
                    break;
                }
            }
        }
        return offset;
    }

    @Override
    public void initOffset(long offset) {
        if (consumeQueue.isInitialized()) {
            dispatchOffset.set(this.getConsumeQueueCommitOffset());
        } else {
            consumeQueue.setBaseOffset(offset * TieredConsumeQueue.CONSUME_QUEUE_STORE_UNIT_SIZE);
            dispatchOffset.set(offset);
        }
    }

    @Override
    public AppendResult appendCommitLog(ByteBuffer message) {
        return appendCommitLog(message, false);
    }

    @Override
    public AppendResult appendCommitLog(ByteBuffer message, boolean commit) {
        if (closed) {
            return AppendResult.FILE_CLOSED;
        }

        AppendResult result = commitLog.append(message, commit);
        if (result == AppendResult.SUCCESS) {
            dispatchOffset.incrementAndGet();
        }

        // TieredStorageLevel.FORCE
        properties.setProperty("tieredStorageLevel", "FORCE");
        configuration.update(properties);
        Assert.assertEquals(1, (long) store.getMessageStoreTimeStampAsync(mq.getTopic(), mq.getQueueId(), 0).join());

        Mockito.when(fetcher.getMessageStoreTimeStampAsync(anyString(), anyInt(), anyLong())).thenReturn(CompletableFuture.completedFuture(-1L));
        Assert.assertEquals(3, (long) store.getMessageStoreTimeStampAsync(mq.getTopic(), mq.getQueueId(), 0).join());
    }

    @Test
    public void testGetOffsetInQueueByTime() {
        Mockito.when(fetcher.getOffsetInQueueByTime(anyString(), anyInt(), anyLong(), eq(BoundaryType.LOWER))).thenReturn(1L);
        Mockito.when(nextStore.getOffsetInQueueByTime(anyString(), anyInt(), anyLong())).thenReturn(2L);
        Mockito.when(nextStore.getEarliestMessageTime()).thenReturn(100L);
        Assert.assertEquals(1, store.getOffsetInQueueByTime(mq.getTopic(), mq.getQueueId(), 0, BoundaryType.LOWER));
        Assert.assertEquals(2, store.getOffsetInQueueByTime(mq.getTopic(), mq.getQueueId(), 1000, BoundaryType.LOWER));

        Mockito.when(fetcher.getOffsetInQueueByTime(anyString(), anyInt(), anyLong(), eq(BoundaryType.LOWER))).thenReturn(-1L);
        Assert.assertEquals(2, store.getOffsetInQueueByTime(mq.getTopic(), mq.getQueueId(), 0, BoundaryType.LOWER));
    }

    @Test
    public void testQueryMessage() {
        QueryMessageResult result1 = new QueryMessageResult();
        result1.addMessage(new SelectMappedBufferResult(0, null, 0, null));
commit 1fe5d6233455f191d7195fb5f6e27dc46510dd3e
Author: [author removed]
Date:   Thu Aug 3 11:40:16 2023 +0800

    [ISSUE #7074] Allow a BoundaryType to be specified when retrieving offset based on the timestamp (#7082)

    * add new interface for searching offset with boundary type

    * format code

    * fix failed test

    * unify two BoundaryType class

    * add interface getOffsetInQueueByTime(long timestamp, BoundaryType boundaryTYpe) in ConsumeQueueInterface

    * fix AdminBrokerProcessorTest unnecessary Mockito stubbings

 .../broker/processor/AdminBrokerProcessor.java     |  4 +-
 .../broker/processor/AdminBrokerProcessorTest.java |  3 +-
 .../apache/rocketmq/client/impl/MQAdminImpl.java   |  9 +++-
 .../rocketmq/client/impl/MQClientAPIImpl.java      | 10 ++++-
 .../remoting/protocol/RemotingCommand.java         |  4 ++
 .../protocol/header/SearchOffsetRequestHeader.java | 13 ++++++
 .../org/apache/rocketmq/store/ConsumeQueue.java    |  2 +
 .../apache/rocketmq/store/DefaultMessageStore.java |  7 ++-
 .../org/apache/rocketmq/store/MessageStore.java    | 12 +++++
 .../rocketmq/store/queue/BatchConsumeQueue.java    | 37 ++++++++++++----
 .../store/queue/ConsumeQueueInterface.java         | 10 +++++
 .../rocketmq/store/queue/SparseConsumeQueue.java   |  3 +-
 .../rocketmq/tieredstore/MessageStoreFetcher.java  |  2 +-
 .../rocketmq/tieredstore/TieredMessageFetcher.java |  2 +-
 .../rocketmq/tieredstore/TieredMessageStore.java   |  3 +-
 .../rocketmq/tieredstore/common/BoundaryType.java  | 51 ----------------------
 .../rocketmq/tieredstore/file/CompositeAccess.java |  2 +-
 .../tieredstore/file/CompositeFlatFile.java        |  2 +-
 .../tieredstore/file/TieredConsumeQueue.java       |  2 +-
 .../rocketmq/tieredstore/file/TieredFlatFile.java  |  2 +-
 .../tieredstore/TieredMessageFetcherTest.java      |  2 +-
 .../tieredstore/TieredMessageStoreTest.java        |  2 +-
 .../file/CompositeQueueFlatFileTest.java           |  2 +-
 .../rocketmq/tools/admin/DefaultMQAdminExt.java    |  9 ++++
 .../tools/admin/DefaultMQAdminExtImpl.java         |  5 +++
 .../tools/admin/DefaultMQAdminExtTest.java         | 30 +++++++++++++
 26 files changed, 154 insertions(+), 76 deletions(-)

~~~

#### 10. bash

~~~
cd /testbed && sed -n 175,205p tieredstore/src/main/java/org/apache/rocketmq/tieredstore/file/TieredFlatFile.java; grep -n "void updateFileSegment" -A45 tieredstore/src/main/java/org/apache/rocketmq/tieredstore/file/TieredFlatFile.java; grep -n "imestamp" tieredstore/src/main/java/org/apache/rocketmq/tieredstore/metadata/FileSegmentMetadata.java; sed -n 156,166p store/src/main/java/org/apache/rocketmq/store/MappedFileQueue.java; tail -25 tieredstore/src/test/java/org/apache/rocketmq/tieredstore/file/TieredFlatFileTest.java; grep -n "class\|public" tieredstore/src/test/java/org/apache/rocketmq/tieredstore/provider/memory/*.java; sed -n 50,150p tieredstore/src/main/java/org/apache/rocketmq/tieredstore/provider/TieredFileSegment.java
~~~

**Result 10**

~~~
exit code 0, 0.3s
            needCommitFileSegmentList.addAll(
                fileSegmentList.stream().filter(segment -> !segment.isFull()).collect(Collectors.toList()));
        }
    }

    private FileSegmentMetadata getOrCreateFileSegmentMetadata(TieredFileSegment fileSegment) {

        FileSegmentMetadata metadata = tieredMetadataStore.getFileSegment(
            this.filePath, fileSegment.getFileType(), fileSegment.getBaseOffset());

        // Note: file segment path may not the same as file base path, use base path here.
        if (metadata == null) {
            metadata = new FileSegmentMetadata(
                this.filePath, fileSegment.getBaseOffset(), fileSegment.getFileType().getType());
            metadata.setCreateTimestamp(fileSegment.getMinTimestamp());
            metadata.setBeginTimestamp(fileSegment.getMinTimestamp());
            metadata.setEndTimestamp(fileSegment.getMaxTimestamp());
            if (fileSegment.isClosed()) {
                metadata.setStatus(FileSegmentMetadata.STATUS_DELETED);
            }
            this.tieredMetadataStore.updateFileSegment(metadata);
        }
        return metadata;
    }

    /**
     * FileQueue Status: Sealed | Sealed | Sealed | Not sealed, Allow appended && Not Full
     */
    public void updateFileSegment(TieredFileSegment fileSegment) {
        FileSegmentMetadata segmentMetadata = getOrCreateFileSegmentMetadata(fileSegment);

203:    public void updateFileSegment(TieredFileSegment fileSegment) {
204-        FileSegmentMetadata segmentMetadata = getOrCreateFileSegmentMetadata(fileSegment);
205-
206-        if (segmentMetadata.getStatus() == FileSegmentMetadata.STATUS_NEW
207-            && fileSegment.isFull()
208-            && !fileSegment.needCommit()) {
209-
210-            segmentMetadata.markSealed();
211-        }
212-
213-        if (fileSegment.isClosed()) {
214-            segmentMetadata.setStatus(FileSegmentMetadata.STATUS_DELETED);
215-        }
216-
217-        segmentMetadata.setSize(fileSegment.getCommitPosition());
218-        segmentMetadata.setEndTimestamp(fileSegment.getMaxTimestamp());
219-
220-        FileSegmentMetadata metadata = tieredMetadataStore.getFileSegment(
221-            this.filePath, fileSegment.getFileType(), fileSegment.getBaseOffset());
222-
223-        if (!Objects.equals(metadata, segmentMetadata)) {
224-            this.tieredMetadataStore.updateFileSegment(segmentMetadata);
225-            logger.debug("TieredFlatFile#UpdateSegmentMetadata, filePath: {}, content: {}",
226-                segmentMetadata.getPath(), JSON.toJSONString(segmentMetadata));
227-        }
228-    }
229-
230-    private void checkAndFixFileSize() {
231-        for (int i = 1; i < fileSegmentList.size(); i++) {
232-            TieredFileSegment pre = fileSegmentList.get(i - 1);
233-            TieredFileSegment cur = fileSegmentList.get(i);
234-            if (pre.getCommitOffset() != cur.getBaseOffset()) {
235-                logger.warn("TieredFlatFile#checkAndFixFileSize: file segment has incorrect size: " +
236-                    "filePath:{}, file type: {}, base offset: {}", filePath, fileType, pre.getBaseOffset());
237-                try {
238-                    long actualSize = pre.getSize();
239-                    if (pre.getBaseOffset() + actualSize != cur.getBaseOffset()) {
240-                        logger.error("[Bug]TieredFlatFile#checkAndFixFileSize: " +
241-                                "file segment has incorrect size and can not fix: " +
242-                                "filePath:{}, file type: {}, base offset: {}, actual size: {}, next file offset: {}",
243-                            filePath, fileType, pre.getBaseOffset(), actualSize, cur.getBaseOffset());
244-                        continue;
245-                    }
246-                    pre.initPosition(actualSize);
247-                    this.updateFileSegment(pre);
248-                } catch (Exception e) {
33:    private long createTimestamp;
34:    private long beginTimestamp;
35:    private long endTimestamp;
36:    private long sealTimestamp;
52:        this.sealTimestamp = System.currentTimeMillis();
95:    public long getCreateTimestamp() {
96:        return createTimestamp;
99:    public void setCreateTimestamp(long createTimestamp) {
100:        this.createTimestamp = createTimestamp;
103:    public long getBeginTimestamp() {
104:        return beginTimestamp;
107:    public void setBeginTimestamp(long beginTimestamp) {
108:        this.beginTimestamp = beginTimestamp;
111:    public long getEndTimestamp() {
112:        return endTimestamp;
115:    public void setEndTimestamp(long endTimestamp) {
116:        this.endTimestamp = endTimestamp;
119:    public long getSealTimestamp() {
120:        return sealTimestamp;
123:    public void setSealTimestamp(long sealTimestamp) {
124:        this.sealTimestamp = sealTimestamp;
139:            && createTimestamp == metadata.createTimestamp
140:            && beginTimestamp == metadata.beginTimestamp
141:            && endTimestamp == metadata.endTimestamp
142:            && sealTimestamp == metadata.sealTimestamp;
147:        return Objects.hash(type, path, baseOffset, status, size, createTimestamp, beginTimestamp, endTimestamp, sealTimestamp);
            }

            default: {
                log.warn("Unknown boundary type");
                break;
            }
        }
        return null;
    }

    public MappedFile getMappedFileByTime(final long timestamp) {
        Assert.assertNull(getMetadata(metadataStore, fileSegment2));
    }

    private FileSegmentMetadata getMetadata(TieredMetadataStore metadataStore, TieredFileSegment fileSegment) {
        return metadataStore.getFileSegment(
            fileSegment.getPath(), fileSegment.getFileType(), fileSegment.getBaseOffset());
    }

    @Test
    public void testRollingNewFile() {
        String filePath = TieredStoreUtil.toPath(queue);
        TieredFlatFile tieredFlatFile = fileQueueFactory.createFlatFileForCommitLog(filePath);

        TieredFileSegment fileSegment1 = new MemoryFileSegment(
            FileSegmentType.CONSUME_QUEUE, queue, 100, storeConfig);
        fileSegment1.initPosition(fileSegment1.getSize() - 100);
        tieredFlatFile.updateFileSegment(fileSegment1);

        TieredFlatFile fileQueue = fileQueueFactory.createFlatFileForConsumeQueue(filePath);
        Assert.assertEquals(1, fileQueue.getFileSegmentCount());

        fileQueue.rollingNewFile();
        Assert.assertEquals(2, fileQueue.getFileSegmentCount());
    }
}
tieredstore/src/test/java/org/apache/rocketmq/tieredstore/provider/memory/MemoryFileSegment.java:30:public class MemoryFileSegment extends TieredFileSegment {
tieredstore/src/test/java/org/apache/rocketmq/tieredstore/provider/memory/MemoryFileSegment.java:34:    public CompletableFuture<Boolean> blocker;
tieredstore/src/test/java/org/apache/rocketmq/tieredstore/provider/memory/MemoryFileSegment.java:40:    public MemoryFileSegment(FileSegmentType fileType, MessageQueue messageQueue, long baseOffset,
tieredstore/src/test/java/org/apache/rocketmq/tieredstore/provider/memory/MemoryFileSegment.java:45:    public MemoryFileSegment(TieredMessageStoreConfig storeConfig,
tieredstore/src/test/java/org/apache/rocketmq/tieredstore/provider/memory/MemoryFileSegment.java:61:    public boolean isCheckSize() {
tieredstore/src/test/java/org/apache/rocketmq/tieredstore/provider/memory/MemoryFileSegment.java:65:    public void setCheckSize(boolean checkSize) {
tieredstore/src/test/java/org/apache/rocketmq/tieredstore/provider/memory/MemoryFileSegment.java:69:    public ByteBuffer getMemStore() {
tieredstore/src/test/java/org/apache/rocketmq/tieredstore/provider/memory/MemoryFileSegment.java:74:    public String getPath() {
tieredstore/src/test/java/org/apache/rocketmq/tieredstore/provider/memory/MemoryFileSegment.java:79:    public long getSize() {
tieredstore/src/test/java/org/apache/rocketmq/tieredstore/provider/memory/MemoryFileSegment.java:86:    public void setSize(int size) {
tieredstore/src/test/java/org/apache/rocketmq/tieredstore/provider/memory/MemoryFileSegment.java:91:    public void createFile() {
tieredstore/src/test/java/org/apache/rocketmq/tieredstore/provider/memory/MemoryFileSegment.java:96:    public CompletableFuture<ByteBuffer> read0(long position, int length) {
tieredstore/src/test/java/org/apache/rocketmq/tieredstore/provider/memory/MemoryFileSegment.java:105:    public CompletableFuture<Boolean> commit0(
tieredstore/src/test/java/org/apache/rocketmq/tieredstore/provider/memory/MemoryFileSegment.java:134:    public boolean exists() {
tieredstore/src/test/java/org/apache/rocketmq/tieredstore/provider/memory/MemoryFileSegment.java:139:    public void destroyFile() {
tieredstore/src/test/java/org/apache/rocketmq/tieredstore/provider/memory/MemoryFileSegmentWithoutCheck.java:29:public class MemoryFileSegmentWithoutCheck extends MemoryFileSegment {
tieredstore/src/test/java/org/apache/rocketmq/tieredstore/provider/memory/MemoryFileSegmentWithoutCheck.java:31:    public MemoryFileSegmentWithoutCheck(FileSegmentType fileType,
tieredstore/src/test/java/org/apache/rocketmq/tieredstore/provider/memory/MemoryFileSegmentWithoutCheck.java:38:    public MemoryFileSegmentWithoutCheck(TieredMessageStoreConfig storeConfig,
tieredstore/src/test/java/org/apache/rocketmq/tieredstore/provider/memory/MemoryFileSegmentWithoutCheck.java:44:    public long getSize() {
tieredstore/src/test/java/org/apache/rocketmq/tieredstore/provider/memory/MemoryFileSegmentWithoutCheck.java:49:    public CompletableFuture<Boolean> commit0(FileSegmentInputStream inputStream, long position, int length,
    private final ReentrantLock bufferLock = new ReentrantLock();
    private final Semaphore commitLock = new Semaphore(1);

    private volatile boolean full = false;
    private volatile boolean closed = false;

    private volatile long minTimestamp = Long.MAX_VALUE;
    private volatile long maxTimestamp = Long.MAX_VALUE;
    private volatile long commitPosition = 0L;
    private volatile long appendPosition = 0L;

    // only used in commitLog
    private volatile long dispatchCommitOffset = 0L;

    private ByteBuffer codaBuffer;
    private List<ByteBuffer> bufferList = new ArrayList<>();
    private FileSegmentInputStream fileSegmentInputStream;
    private CompletableFuture<Boolean> flightCommitRequest = CompletableFuture.completedFuture(false);

    public TieredFileSegment(TieredMessageStoreConfig storeConfig,
        FileSegmentType fileType, String filePath, long baseOffset) {

        this.storeConfig = storeConfig;
        this.fileType = fileType;
        this.filePath = filePath;
        this.baseOffset = baseOffset;
        this.maxSize = getMaxSizeByFileType();
    }

    /**
     * The max segment size of a file is determined by the file type
     */
    protected long getMaxSizeByFileType() {
        switch (fileType) {
            case COMMIT_LOG:
                return storeConfig.getTieredStoreCommitLogMaxSize();
            case CONSUME_QUEUE:
                return storeConfig.getTieredStoreConsumeQueueMaxSize();
            case INDEX:
                return Long.MAX_VALUE;
            default:
                throw new IllegalArgumentException("Unsupported file type: " + fileType);
        }
    }

    @Override
    public int compareTo(TieredFileSegment o) {
        return Long.compare(this.baseOffset, o.baseOffset);
    }

    public long getBaseOffset() {
        return baseOffset;
    }

    public long getCommitOffset() {
        return baseOffset + commitPosition;
    }

    public long getCommitPosition() {
        return commitPosition;
    }

    public long getDispatchCommitOffset() {
        return dispatchCommitOffset;
    }

    public long getMaxOffset() {
        return baseOffset + appendPosition;
    }

    public long getMaxSize() {
        return maxSize;
    }

    public long getMinTimestamp() {
        return minTimestamp;
    }

    public void setMinTimestamp(long minTimestamp) {
        this.minTimestamp = minTimestamp;
    }

    public long getMaxTimestamp() {
        return maxTimestamp;
    }

    public void setMaxTimestamp(long maxTimestamp) {
        this.maxTimestamp = maxTimestamp;
    }

    public boolean isFull() {
        return full;
    }

    public void setFull() {
        setFull(true);
    }

    public void setFull(boolean appendCoda) {
        bufferLock.lock();
        try {

~~~

#### 11. bash

~~~
cd /testbed && sed -n 145,186p tieredstore/src/main/java/org/apache/rocketmq/tieredstore/provider/TieredFileSegment.java; grep -n "FileSegment" -A14 tieredstore/src/main/java/org/apache/rocketmq/tieredstore/metadata/TieredMetadataManager.java | sed -n 1,170p; grep -rn "flatFile.append(\|setBeginTimestamp\|getBeginTimestamp" --include=*.java tieredstore; git status --short
~~~

**Result 11**

~~~
exit code 0, 0.3s
        setFull(true);
    }

    public void setFull(boolean appendCoda) {
        bufferLock.lock();
        try {
            full = true;
            if (fileType == FileSegmentType.COMMIT_LOG && appendCoda) {
                appendCoda();
            }
        } finally {
            bufferLock.unlock();
        }
    }

    public boolean isClosed() {
        return closed;
    }

    public void close() {
        closed = true;
    }

    public FileSegmentType getFileType() {
        return fileType;
    }

    public void initPosition(long pos) {
        this.commitPosition = pos;
        this.appendPosition = pos;
    }

    private List<ByteBuffer> borrowBuffer() {
        bufferLock.lock();
        try {
            List<ByteBuffer> tmp = bufferList;
            bufferList = new ArrayList<>();
            return tmp;
        } finally {
            bufferLock.unlock();
        }
    }
32:import org.apache.rocketmq.tieredstore.common.FileSegmentType;
33-import org.apache.rocketmq.tieredstore.common.TieredMessageStoreConfig;
34-
35-public class TieredMetadataManager extends ConfigManager implements TieredMetadataStore {
36-
37-    private static final int DEFAULT_CAPACITY = 1024;
38-    private static final String DEFAULT_CONFIG_NAME = "config";
39-    private static final String DEFAULT_FILE_NAME = "tieredStoreMetadata.json";
40-
41-    private final AtomicLong topicSequenceNumber;
42-    private final TieredMessageStoreConfig storeConfig;
43-    private final ConcurrentMap<String /* topic */, TopicMetadata> topicMetadataTable;
44-    private final ConcurrentMap<String /* topic */, ConcurrentMap<Integer, QueueMetadata>> queueMetadataTable;
45-
46-    // Declare concurrent mapping tables to store file segment metadata for different types of files
--
48:    private final ConcurrentMap<String, ConcurrentMap<Long, FileSegmentMetadata>> commitLogFileSegmentTable;
49:    private final ConcurrentMap<String, ConcurrentMap<Long, FileSegmentMetadata>> consumeQueueFileSegmentTable;
50:    private final ConcurrentMap<String, ConcurrentMap<Long, FileSegmentMetadata>> indexFileSegmentTable;
51-
52-    public TieredMetadataManager(TieredMessageStoreConfig storeConfig) {
53-        this.storeConfig = storeConfig;
54-        this.topicSequenceNumber = new AtomicLong(-1L);
55-        this.topicMetadataTable = new ConcurrentHashMap<>(DEFAULT_CAPACITY);
56-        this.queueMetadataTable = new ConcurrentHashMap<>(DEFAULT_CAPACITY);
57:        this.commitLogFileSegmentTable = new ConcurrentHashMap<>(DEFAULT_CAPACITY);
58:        this.consumeQueueFileSegmentTable = new ConcurrentHashMap<>(DEFAULT_CAPACITY);
59:        this.indexFileSegmentTable = new ConcurrentHashMap<>(DEFAULT_CAPACITY);
60-        this.load();
61-    }
62-
63-    @Override
64-    public String encode() {
65-        return this.encode(false);
66-    }
67-
68-    @Override
69-    public String encode(boolean prettyFormat) {
70-        TieredMetadataSerializeWrapper dataWrapper = new TieredMetadataSerializeWrapper();
71-        dataWrapper.setTopicSerialNumber(topicSequenceNumber);
72-        dataWrapper.setTopicMetadataTable(topicMetadataTable);
73-        dataWrapper.setQueueMetadataTable(new ConcurrentHashMap<>(queueMetadataTable));
74:        dataWrapper.setCommitLogFileSegmentTable(new ConcurrentHashMap<>(commitLogFileSegmentTable));
75:        dataWrapper.setConsumeQueueFileSegmentTable(new ConcurrentHashMap<>(consumeQueueFileSegmentTable));
76:        dataWrapper.setIndexFileSegmentTable(new ConcurrentHashMap<>(indexFileSegmentTable));
77-
78-        if (prettyFormat) {
79-            return JSON.toJSONString(
80-                dataWrapper, SerializerFeature.DisableCircularReferenceDetect, SerializerFeature.PrettyFormat);
81-        } else {
82-            return JSON.toJSONString(
83-                dataWrapper, SerializerFeature.DisableCircularReferenceDetect);
84-        }
85-    }
86-
87-    @Override
88-    public String configFilePath() {
89-        return Paths.get(storeConfig.getStorePathRootDir(), DEFAULT_CONFIG_NAME, DEFAULT_FILE_NAME).toString();
90-    }
--
102:                dataWrapper.getCommitLogFileSegmentTable().forEach(
103:                    (filePath, entry) -> this.commitLogFileSegmentTable.put(filePath, new ConcurrentHashMap<>(entry)));
104:                dataWrapper.getConsumeQueueFileSegmentTable().forEach(
105:                    (filePath, entry) -> this.consumeQueueFileSegmentTable.put(filePath, new ConcurrentHashMap<>(entry)));
106:                dataWrapper.getIndexFileSegmentTable().forEach(
107:                    (filePath, entry) -> this.indexFileSegmentTable.put(filePath, new ConcurrentHashMap<>(entry)));
108-            }
109-        }
110-    }
111-
112-    @Override
113-    public void setTopicSequenceNumber(long topicSequenceNumber) {
114-        this.topicSequenceNumber.set(topicSequenceNumber);
115-    }
116-
117-    @Override
118-    public TopicMetadata getTopic(String topic) {
119-        return topicMetadataTable.get(topic);
120-    }
121-
--
201:    public Map<String, ConcurrentMap<Long, FileSegmentMetadata>> getTableByFileType(
202:        FileSegmentType fileType) {
203-
204-        switch (fileType) {
205-            case COMMIT_LOG:
206:                return commitLogFileSegmentTable;
207-            case CONSUME_QUEUE:
208:                return consumeQueueFileSegmentTable;
209-            case INDEX:
210:                return indexFileSegmentTable;
211-        }
212-        return new HashMap<>();
213-    }
214-
215-    @Override
216:    public FileSegmentMetadata getFileSegment(
217:        String basePath, FileSegmentType fileType, long baseOffset) {
218-
219-        return Optional.ofNullable(this.getTableByFileType(fileType).get(basePath))
220-            .map(fileMap -> fileMap.get(baseOffset)).orElse(null);
221-    }
222-
223-    @Override
224:    public void updateFileSegment(FileSegmentMetadata fileSegmentMetadata) {
225:        FileSegmentType fileType =
226:            FileSegmentType.valueOf(fileSegmentMetadata.getType());
227:        ConcurrentMap<Long, FileSegmentMetadata> offsetTable = this.getTableByFileType(fileType)
228-            .computeIfAbsent(fileSegmentMetadata.getPath(), s -> new ConcurrentHashMap<>());
229-        offsetTable.put(fileSegmentMetadata.getBaseOffset(), fileSegmentMetadata);
230-        persist();
231-    }
232-
233-    @Override
234:    public void iterateFileSegment(Consumer<FileSegmentMetadata> callback) {
235:        commitLogFileSegmentTable
236-            .forEach((filePath, map) -> map.forEach((offset, metadata) -> callback.accept(metadata)));
237:        consumeQueueFileSegmentTable
238-            .forEach((filePath, map) -> map.forEach((offset, metadata) -> callback.accept(metadata)));
239:        indexFileSegmentTable
240-            .forEach((filePath, map) -> map.forEach((offset, metadata) -> callback.accept(metadata)));
241-    }
242-
243-    @Override
244:    public void iterateFileSegment(String basePath, FileSegmentType fileType, Consumer<FileSegmentMetadata> callback) {
245-        this.getTableByFileType(fileType).getOrDefault(basePath, new ConcurrentHashMap<>())
246-            .forEach((offset, metadata) -> callback.accept(metadata));
247-    }
248-
249-    @Override
250:    public void deleteFileSegment(String filePath, FileSegmentType fileType) {
251:        Map<String, ConcurrentMap<Long, FileSegmentMetadata>> offsetTable = this.getTableByFileType(fileType);
252-        if (offsetTable != null) {
253-            offsetTable.remove(filePath);
254-        }
255-        persist();
256-    }
257-
258-    @Override
259:    public void deleteFileSegment(String basePath, FileSegmentType fileType, long baseOffset) {
260:        ConcurrentMap<Long, FileSegmentMetadata> offsetTable = this.getTableByFileType(fileType).get(basePath);
261-        if (offsetTable != null) {
262-            offsetTable.remove(baseOffset);
263-        }
264-        persist();
265-    }
266-
267-    @Override
268-    public void destroy() {
269-        topicSequenceNumber.set(0L);
270-        topicMetadataTable.clear();
271-        queueMetadataTable.clear();
272:        commitLogFileSegmentTable.clear();
273:        consumeQueueFileSegmentTable.clear();
274:        indexFileSegmentTable.clear();
275-        persist();
276-    }
277-}
tieredstore/src/main/java/org/apache/rocketmq/tieredstore/file/TieredCommitLog.java:81:    public long getBeginTimestamp() {
tieredstore/src/main/java/org/apache/rocketmq/tieredstore/file/TieredCommitLog.java:138:        return flatFile.append(byteBuf, MessageBufferUtil.getStoreTimeStamp(byteBuf));
tieredstore/src/main/java/org/apache/rocketmq/tieredstore/file/TieredCommitLog.java:142:        return flatFile.append(byteBuf, MessageBufferUtil.getStoreTimeStamp(byteBuf), commit);
tieredstore/src/main/java/org/apache/rocketmq/tieredstore/file/CompositeFlatFile.java:115:        return commitLog.getBeginTimestamp();
tieredstore/src/main/java/org/apache/rocketmq/tieredstore/file/TieredConsumeQueue.java:85:        return flatFile.append(cqItem, timeStamp, commit);
tieredstore/src/main/java/org/apache/rocketmq/tieredstore/file/TieredFlatFile.java:162:            segment.setMinTimestamp(metadata.getBeginTimestamp());
tieredstore/src/main/java/org/apache/rocketmq/tieredstore/file/TieredFlatFile.java:190:            metadata.setBeginTimestamp(fileSegment.getMinTimestamp());
tieredstore/src/main/java/org/apache/rocketmq/tieredstore/metadata/FileSegmentMetadata.java:103:    public long getBeginTimestamp() {
tieredstore/src/main/java/org/apache/rocketmq/tieredstore/metadata/FileSegmentMetadata.java:107:    public void setBeginTimestamp(long beginTimestamp) {
 M pom.xml

~~~

#### 12. edit

~~~
{
 "path": "tieredstore/src/test/java/org/apache/rocketmq/tieredstore/file/TieredFlatFileTest.java",
 "old": "        fileQueue.rollingNewFile();\n        Assert.assertEquals(2, fileQueue.getFileSegmentCount());\n    }\n}",
 "new": "        fileQueue.rollingNewFile();\n        Assert.assertEquals(2, fileQueue.getFileSegmentCount());\n    }\n\n    private TieredFileSegment addSegment(TieredFlatFile flatFile, long baseOffset, long minTime, long maxTime) {\n        TieredFileSegment segment = new MemoryFileSegment(\n            FileSegmentType.CONSUME_QUEUE, queue, baseOffset, storeConfig);\n        segment.setMinTimestamp(minTime);\n        segment.setMaxTimestamp(maxTime);\n        flatFile.getFileSegmentList().add(segment);\n        return segment;\n    }\n\n    @Test\n    public void testGetFileByTime() {\n        TieredFlatFile flatFile = fileQueueFactory.createFlatFileForConsumeQueue(TieredStoreUtil.toPath(queue));\n        Assert.assertNull(flatFile.getFileByTime(0, BoundaryType.LOWER));\n        Assert.assertNull(flatFile.getFileByTime(0, BoundaryType.UPPER));\n\n        TieredFileSegment segment1 = addSegment(flatFile, 1000, 100, 200);\n        TieredFileSegment segment2 = addSegment(flatFile, 2000, 200, 300);\n        TieredFileSegment segment3 = addSegment(flatFile, 3000, 400, 500);\n\n        // before the first message\n        Assert.assertSame(segment1, flatFile.getFileByTime(0, BoundaryType.LOWER));\n        Assert.assertSame(segment1, flatFile.getFileByTime(0, BoundaryType.UPPER));\n        // inside a segment\n        Assert.assertSame(segment1, flatFile.getFileByTime(150, BoundaryType.LOWER));\n        Assert.assertSame(segment1, flatFile.getFileByTime(150, BoundaryType.UPPER));\n        Assert.assertSame(segment2, flatFile.getFileByTime(250, BoundaryType.LOWER));\n        Assert.assertSame(segment2, flatFile.getFileByTime(250, BoundaryType.UPPER));\n        // the same store time in two segments\n        Assert.assertSame(segment1, flatFile.getFileByTime(200, BoundaryType.LOWER));\n        Assert.assertSame(segment2, flatFile.getFileByTime(200, BoundaryType.UPPER));\n        // between two segments\n        Assert.assertSame(segment3, flatFile.getFileByTime(350, BoundaryType.LOWER));\n        Assert.assertSame(segment2, flatFile.getFileByTime(350, BoundaryType.UPPER));\n        // after the last message\n        Assert.assertSame(segment3, flatFile.getFileByTime(600, BoundaryType.LOWER));\n        Assert.assertSame(segment3, flatFile.getFileByTime(600, BoundaryType.UPPER));\n\n        // a new segment without any message never matches\n        addSegment(flatFile, 4000, Long.MAX_VALUE, Long.MAX_VALUE);\n        Assert.assertSame(segment1, flatFile.getFileByTime(0, BoundaryType.LOWER));\n        Assert.assertSame(segment3, flatFile.getFileByTime(600, BoundaryType.LOWER));\n        Assert.assertSame(segment3, flatFile.getFileByTime(600, BoundaryType.UPPER));\n        Assert.assertSame(segment3, flatFile.getFileByTime(Long.MAX_VALUE, BoundaryType.LOWER));\n        Assert.assertSame(segment3, flatFile.getFileByTime(Long.MAX_VALUE, BoundaryType.UPPER));\n    }\n\n    @Test\n    public void testGetFileByTimeWithUnknownBeginTime() {\n        // metadata written by older versions does not contain the begin time\n        TieredFlatFile flatFile = fileQueueFactory.createFlatFileForConsumeQueue(TieredStoreUtil.toPath(queue));\n        TieredFileSegment segment1 = addSegment(flatFile, 1000, Long.MAX_VALUE, 200);\n        TieredFileSegment segment2 = addSegment(flatFile, 2000, Long.MAX_VALUE, 300);\n        Assert.assertSame(segment1, flatFile.getFileByTime(0, BoundaryType.LOWER));\n        Assert.assertSame(segment2, flatFile.getFileByTime(250, BoundaryType.LOWER));\n        Assert.assertSame(segment1, flatFile.getFileByTime(150, BoundaryType.UPPER));\n        Assert.assertSame(segment2, flatFile.getFileByTime(250, BoundaryType.UPPER));\n        Assert.assertSame(segment2, flatFile.getFileByTime(400, BoundaryType.UPPER));\n    }\n\n    @Test\n    public void testRecoverSegmentTimestamp() {\n        String filePath = TieredStoreUtil.toPath(queue);\n        TieredFlatFile flatFile = fileQueueFactory.createFlatFileForConsumeQueue(filePath);\n        flatFile.setBaseOffset(0);\n        flatFile.append(ByteBuffer.allocate(20), 100);\n        flatFile.append(ByteBuffer.allocate(20), 200);\n        flatFile.commit(true);\n\n        TieredFileSegment recovered =\n            fileQueueFactory.createFlatFileForConsumeQueue(filePath).getFileByIndex(0);\n        Assert.assertNotNull(recovered);\n        Assert.assertEquals(100, recovered.getMinTimestamp());\n        Assert.assertEquals(200, recovered.getMaxTimestamp());\n    }\n}"
}
~~~

**Result 12**

~~~
Edited tieredstore/src/test/java/org/apache/rocketmq/tieredstore/file/TieredFlatFileTest.java (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 13. edit

~~~
{
 "path": "tieredstore/src/test/java/org/apache/rocketmq/tieredstore/file/TieredFlatFileTest.java",
 "old": "import org.apache.rocketmq.common.message.MessageQueue;",
 "new": "import org.apache.rocketmq.common.BoundaryType;\nimport org.apache.rocketmq.common.message.MessageQueue;"
}
~~~

**Result 13**

~~~
Edited tieredstore/src/test/java/org/apache/rocketmq/tieredstore/file/TieredFlatFileTest.java (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 14. edit

~~~
{
 "path": "tieredstore/src/test/java/org/apache/rocketmq/tieredstore/file/CompositeQueueFlatFileTest.java",
 "old": "        Assert.assertEquals(55, flatFile.getOffsetInConsumeQueueByTime(timestamp3 + 1, BoundaryType.LOWER));\n    }\n",
 "new": "        Assert.assertEquals(55, flatFile.getOffsetInConsumeQueueByTime(timestamp3 + 1, BoundaryType.LOWER));\n    }\n\n    @Test\n    public void testSearchOffsetInMultipleSegments() throws ClassNotFoundException, NoSuchMethodException {\n        storeConfig.setTieredBackendServiceProvider(\"org.apache.rocketmq.tieredstore.provider.memory.MemoryFileSegmentWithoutCheck\");\n        tieredFileAllocator = new TieredFileAllocator(storeConfig);\n\n        // three consume queue segments: [50, 51], [52, 53], [54, 55]\n        long[] storeTimes = {100, 200, 200, 300, 500, 600};\n        CompositeQueueFlatFile flatFile = new CompositeQueueFlatFile(tieredFileAllocator, mq);\n        flatFile.initOffset(50);\n        for (int i = 0; i < storeTimes.length; i++) {\n            ByteBuffer buffer = MessageBufferUtilTest.buildMockedMessageBuffer();\n            buffer.putLong(MessageBufferUtil.QUEUE_OFFSET_POSITION, 50 + i);\n            buffer.putLong(MessageBufferUtil.STORE_TIMESTAMP_POSITION, storeTimes[i]);\n            Assert.assertEquals(AppendResult.SUCCESS, flatFile.appendCommitLog(buffer, true));\n        }\n        flatFile.commit(true);\n        for (int i = 0; i < storeTimes.length; i++) {\n            if (i == 2 || i == 4) {\n                flatFile.consumeQueue.getFlatFile().rollingNewFile();\n            }\n            Assert.assertEquals(AppendResult.SUCCESS, flatFile.appendConsumeQueue(new DispatchRequest(\n                mq.getTopic(), mq.getQueueId(), MessageBufferUtilTest.MSG_LEN * i,\n                MessageBufferUtilTest.MSG_LEN, 0, storeTimes[i], 50 + i, \"\", \"\", 0, 0, null), true));\n        }\n        flatFile.commit(true);\n        Assert.assertEquals(3, flatFile.consumeQueue.getFlatFile().getFileSegmentCount());\n\n        Assert.assertEquals(50, flatFile.getOffsetInConsumeQueueByTime(0, BoundaryType.LOWER));\n        Assert.assertEquals(50, flatFile.getOffsetInConsumeQueueByTime(100, BoundaryType.LOWER));\n        Assert.assertEquals(51, flatFile.getOffsetInConsumeQueueByTime(200, BoundaryType.LOWER));\n        Assert.assertEquals(53, flatFile.getOffsetInConsumeQueueByTime(250, BoundaryType.LOWER));\n        Assert.assertEquals(54, flatFile.getOffsetInConsumeQueueByTime(400, BoundaryType.LOWER));\n        Assert.assertEquals(56, flatFile.getOffsetInConsumeQueueByTime(700, BoundaryType.LOWER));\n\n        Assert.assertEquals(0, flatFile.getOffsetInConsumeQueueByTime(0, BoundaryType.UPPER));\n        Assert.assertEquals(50, flatFile.getOffsetInConsumeQueueByTime(100, BoundaryType.UPPER));\n        Assert.assertEquals(52, flatFile.getOffsetInConsumeQueueByTime(200, BoundaryType.UPPER));\n        Assert.assertEquals(53, flatFile.getOffsetInConsumeQueueByTime(400, BoundaryType.UPPER));\n        Assert.assertEquals(55, flatFile.getOffsetInConsumeQueueByTime(700, BoundaryType.UPPER));\n\n        // a new segment without any message\n        flatFile.consumeQueue.getFlatFile().rollingNewFile();\n        Assert.assertEquals(50, flatFile.getOffsetInConsumeQueueByTime(0, BoundaryType.LOWER));\n        Assert.assertEquals(56, flatFile.getOffsetInConsumeQueueByTime(700, BoundaryType.LOWER));\n        Assert.assertEquals(55, flatFile.getOffsetInConsumeQueueByTime(700, BoundaryType.UPPER));\n    }\n"
}
~~~

**Result 14**

~~~
Edited tieredstore/src/test/java/org/apache/rocketmq/tieredstore/file/CompositeQueueFlatFileTest.java (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 15. bash

~~~
{
 "command": "cd /testbed && mvn -o -q -pl tieredstore -am -DfailIfNoTests=false -Dtest='TieredFlatFileTest,CompositeQueueFlatFileTest' test 2>&1 | tail -60",
 "timeout_s": 1200
}
~~~

**Result 15**

~~~
exit code 0, 69.4s
     [java] JVM args ignored when same JVM is used.
     [java] JVM args ignored when same JVM is used.
     [java] JVM args ignored when same JVM is used.
     [java] JVM args ignored when same JVM is used.

-------------------------------------------------------
 T E S T S
-------------------------------------------------------
Running org.apache.rocketmq.tieredstore.file.CompositeQueueFlatFileTest
06:26:56.231 [main] INFO  RocketmqStore - /tmp/unit_test_tiered_store2ca05984-af75-4cfb-b0df-121874f9980d/tiered_index_file mkdir OK
06:26:56.324 [main] WARN  RocketmqTieredStore - TieredFlatFile#checkAndFixFileSize: fix last file brokerName/CompositeQueueFlatFileTest/0 size: origin: 0, actual: 1000
06:26:56.386 [main] WARN  RocketmqTieredStore - TieredFlatFile#checkAndFixFileSize: fix last file brokerName/CompositeQueueFlatFileTest/0 size: origin: 0, actual: 1000
Tests run: 4, Failures: 1, Errors: 0, Skipped: 0, Time elapsed: 1.847 sec <<< FAILURE! - in org.apache.rocketmq.tieredstore.file.CompositeQueueFlatFileTest
testSearchOffsetInMultipleSegments(org.apache.rocketmq.tieredstore.file.CompositeQueueFlatFileTest)  Time elapsed: 0.076 sec  <<< FAILURE!
java.lang.AssertionError: expected:<50> but was:<54>
	at org.apache.rocketmq.tieredstore.file.CompositeQueueFlatFileTest.testSearchOffsetInMultipleSegments(CompositeQueueFlatFileTest.java:225)

Running org.apache.rocketmq.tieredstore.file.TieredFlatFileTest
Tests run: 1, Failures: 0, Errors: 0, Skipped: 1, Time elapsed: 0 sec - in org.apache.rocketmq.tieredstore.file.TieredFlatFileTest

Results :

Failed tests:
  CompositeQueueFlatFileTest.testSearchOffsetInMultipleSegments:225 expected:<50> but was:<54>

Tests run: 5, Failures: 1, Errors: 0, Skipped: 1

[ERROR] Failed to execute goal org.apache.maven.plugins:maven-surefire-plugin:2.19.1:test (default-test) on project rocketmq-tiered-store: There are test failures.
[ERROR]
[ERROR] Please refer to /testbed/tieredstore/target/surefire-reports for the individual test results.
[ERROR] -> [Help 1]
[ERROR]
[ERROR] To see the full stack trace of the errors, re-run Maven with the -e switch.
[ERROR] Re-run Maven using the -X switch to enable full debug logging.
[ERROR]
[ERROR] For more information about the errors and possible solutions, please read the following articles:
[ERROR] [Help 1] http://cwiki.apache.org/confluence/display/MAVEN/MojoFailureException
[ERROR]
[ERROR] After correcting the problems, you can resume the build with the command
[ERROR]   mvn <args> -rf :rocketmq-tiered-store

~~~

**Solver note**

~~~
The multi-segment test fails with 54 instead of 50, and `updateFileSegment` never saves the begin time, so I'm fixing both.


~~~

#### 16. edit

~~~
{
 "path": "tieredstore/src/main/java/org/apache/rocketmq/tieredstore/file/TieredFlatFile.java",
 "old": "    @Nullable\n    protected TieredFileSegment getFileByTime(long timestamp, BoundaryType boundaryType) {\n        fileSegmentLock.readLock().lock();\n        try {\n            List<TieredFileSegment> segmentList = fileSegmentList.stream()\n                .sorted(boundaryType == BoundaryType.UPPER ? Comparator.comparingLong(TieredFileSegment::getMaxTimestamp) : Comparator.comparingLong(TieredFileSegment::getMinTimestamp))\n                .filter(segment -> boundaryType == BoundaryType.UPPER ? segment.getMaxTimestamp() >= timestamp : segment.getMinTimestamp() <= timestamp)\n                .collect(Collectors.toList());\n            if (!segmentList.isEmpty()) {\n                return boundaryType == BoundaryType.UPPER ? segmentList.get(0) : segmentList.get(segmentList.size() - 1);\n            }\n            return fileSegmentList.isEmpty() ? null : fileSegmentList.get(fileSegmentList.size() - 1);\n        } finally {\n            fileSegmentLock.readLock().unlock();\n        }\n    }",
 "new": "    /**\n     * Get the file segment that contains the boundary of the given timestamp.\n     * <ul>\n     * <li>LOWER: the first segment whose max timestamp is not less than the given timestamp,\n     * or the last segment if all messages are earlier than the timestamp.</li>\n     * <li>UPPER: the last segment whose min timestamp is not greater than the given timestamp,\n     * or the first segment if all messages are later than the timestamp.</li>\n     * </ul>\n     * Segments that have no message yet are ignored, unless there is no other segment.\n     *\n     * @param timestamp    search time\n     * @param boundaryType lower or upper to decide boundary\n     * @return the file segment, or null if there is no file segment\n     */\n    @Nullable\n    protected TieredFileSegment getFileByTime(long timestamp, BoundaryType boundaryType) {\n        fileSegmentLock.readLock().lock();\n        try {\n            if (fileSegmentList.isEmpty()) {\n                return null;\n            }\n\n            // The timestamp of a segment is Long.MAX_VALUE until the first message is appended\n            List<TieredFileSegment> segmentList = fileSegmentList.stream()\n                .filter(segment -> segment.getMaxTimestamp() != Long.MAX_VALUE)\n                .collect(Collectors.toList());\n            if (segmentList.isEmpty()) {\n                return fileSegmentList.get(fileSegmentList.size() - 1);\n            }\n\n            if (boundaryType == BoundaryType.UPPER) {\n                TieredFileSegment result = segmentList.get(0);\n                long previousMaxTimestamp = Long.MIN_VALUE;\n                for (TieredFileSegment segment : segmentList) {\n                    // The min timestamp may be missing in the metadata written by older versions,\n                    // in this case the segment begins no earlier than the end of the previous one.\n                    long minTimestamp = segment.getMinTimestamp() != Long.MAX_VALUE ?\n                        segment.getMinTimestamp() : previousMaxTimestamp;\n                    if (minTimestamp <= timestamp) {\n                        result = segment;\n                    }\n                    previousMaxTimestamp = segment.getMaxTimestamp();\n                }\n                return result;\n            }\n\n            return segmentList.stream()\n                .filter(segment -> segment.getMaxTimestamp() >= timestamp)\n                .findFirst()\n                .orElse(segmentList.get(segmentList.size() - 1));\n        } finally {\n            fileSegmentLock.readLock().unlock();\n        }\n    }"
}
~~~

**Result 16**

~~~
Edited tieredstore/src/main/java/org/apache/rocketmq/tieredstore/file/TieredFlatFile.java (1 replacement(s)).
~~~

#### 17. edit

~~~
{
 "path": "tieredstore/src/main/java/org/apache/rocketmq/tieredstore/file/TieredFlatFile.java",
 "old": "        segmentMetadata.setEndTimestamp(fileSegment.getMaxTimestamp());\n\n        FileSegmentMetadata metadata",
 "new": "        segmentMetadata.setBeginTimestamp(fileSegment.getMinTimestamp());\n        segmentMetadata.setEndTimestamp(fileSegment.getMaxTimestamp());\n\n        FileSegmentMetadata metadata"
}
~~~

**Result 17**

~~~
Edited tieredstore/src/main/java/org/apache/rocketmq/tieredstore/file/TieredFlatFile.java (1 replacement(s)).
~~~

#### 18. bash

~~~
{
 "command": "cd /testbed && mvn -o -q -pl tieredstore -am -DfailIfNoTests=false -Dtest='org.apache.rocketmq.tieredstore.**.*Test' test 2>&1 | grep -v \"RocketmqTieredStore\\|RocketmqStore\" | tail -90; git status --short",
 "timeout_s": 1800
}
~~~

**Result 18**

~~~
exit code 0, 119.1s
     [java] JVM args ignored when same JVM is used.
     [java] JVM args ignored when same JVM is used.
     [java] JVM args ignored when same JVM is used.
     [java] JVM args ignored when same JVM is used.

-------------------------------------------------------
 T E S T S
-------------------------------------------------------
Running org.apache.rocketmq.tieredstore.metrics.TieredStoreMetricsManagerTest
Tests run: 3, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 3.566 sec - in org.apache.rocketmq.tieredstore.metrics.TieredStoreMetricsManagerTest
Running org.apache.rocketmq.tieredstore.TieredMessageFetcherTest
Tests run: 6, Failures: 0, Errors: 0, Skipped: 1, Time elapsed: 1.677 sec - in org.apache.rocketmq.tieredstore.TieredMessageFetcherTest
Running org.apache.rocketmq.tieredstore.TieredDispatcherTest
Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 4.481 sec - in org.apache.rocketmq.tieredstore.TieredDispatcherTest
Running org.apache.rocketmq.tieredstore.file.CompositeQueueFlatFileTest
Tests run: 4, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.143 sec - in org.apache.rocketmq.tieredstore.file.CompositeQueueFlatFileTest
Running org.apache.rocketmq.tieredstore.file.TieredCommitLogTest
Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.178 sec - in org.apache.rocketmq.tieredstore.file.TieredCommitLogTest
Running org.apache.rocketmq.tieredstore.file.TieredIndexFileTest
Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.211 sec - in org.apache.rocketmq.tieredstore.file.TieredIndexFileTest
Running org.apache.rocketmq.tieredstore.file.TieredFlatFileManagerTest
Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.233 sec - in org.apache.rocketmq.tieredstore.file.TieredFlatFileManagerTest
Running org.apache.rocketmq.tieredstore.file.TieredFlatFileTest
Tests run: 5, Failures: 1, Errors: 0, Skipped: 1, Time elapsed: 0.109 sec <<< FAILURE! - in org.apache.rocketmq.tieredstore.file.TieredFlatFileTest
testRecoverSegmentTimestamp(org.apache.rocketmq.tieredstore.file.TieredFlatFileTest)  Time elapsed: 0.055 sec  <<< FAILURE!
java.lang.AssertionError
	at org.apache.rocketmq.tieredstore.file.TieredFlatFileTest.testRecoverSegmentTimestamp(TieredFlatFileTest.java:372)

Running org.apache.rocketmq.tieredstore.provider.TieredStoreTopicBlackListFilterTest
Tests run: 1, Failures: 0, Errors: 0, Skipped: 1, Time elapsed: 0 sec - in org.apache.rocketmq.tieredstore.provider.TieredStoreTopicBlackListFilterTest
Running org.apache.rocketmq.tieredstore.provider.posix.PosixFileSegmentTest
Tests run: 1, Failures: 0, Errors: 0, Skipped: 1, Time elapsed: 0 sec - in org.apache.rocketmq.tieredstore.provider.posix.PosixFileSegmentTest
Running org.apache.rocketmq.tieredstore.provider.TieredFileSegmentTest
Tests run: 1, Failures: 0, Errors: 0, Skipped: 1, Time elapsed: 0 sec - in org.apache.rocketmq.tieredstore.provider.TieredFileSegmentTest
Running org.apache.rocketmq.tieredstore.provider.TieredFileSegmentInputStreamTest
Tests run: 1, Failures: 0, Errors: 0, Skipped: 1, Time elapsed: 0 sec - in org.apache.rocketmq.tieredstore.provider.TieredFileSegmentInputStreamTest
Running org.apache.rocketmq.tieredstore.common.InFlightRequestFutureTest
Tests run: 1, Failures: 0, Errors: 0, Skipped: 1, Time elapsed: 0 sec - in org.apache.rocketmq.tieredstore.common.InFlightRequestFutureTest
Running org.apache.rocketmq.tieredstore.metadata.TieredMetadataManagerTest
Tests run: 1, Failures: 0, Errors: 0, Skipped: 1, Time elapsed: 0.001 sec - in org.apache.rocketmq.tieredstore.metadata.TieredMetadataManagerTest
Running org.apache.rocketmq.tieredstore.util.CQItemBufferUtilTest
Tests run: 1, Failures: 0, Errors: 0, Skipped: 1, Time elapsed: 0 sec - in org.apache.rocketmq.tieredstore.util.CQItemBufferUtilTest
Running org.apache.rocketmq.tieredstore.util.TieredStoreUtilTest
Tests run: 1, Failures: 0, Errors: 0, Skipped: 1, Time elapsed: 0 sec - in org.apache.rocketmq.tieredstore.util.TieredStoreUtilTest
Running org.apache.rocketmq.tieredstore.util.MessageBufferUtilTest
Tests run: 1, Failures: 0, Errors: 0, Skipped: 1, Time elapsed: 0 sec - in org.apache.rocketmq.tieredstore.util.MessageBufferUtilTest
Running org.apache.rocketmq.tieredstore.TieredMessageStoreTest
Tests run: 1, Failures: 0, Errors: 0, Skipped: 1, Time elapsed: 0 sec - in org.apache.rocketmq.tieredstore.TieredMessageStoreTest

Results :

Failed tests:
  TieredFlatFileTest.testRecoverSegmentTimestamp:372

Tests run: 33, Failures: 1, Errors: 0, Skipped: 12

[ERROR] Failed to execute goal org.apache.maven.plugins:maven-surefire-plugin:2.19.1:test (default-test) on project rocketmq-tiered-store: There are test failures.
[ERROR]
[ERROR] Please refer to /testbed/tieredstore/target/surefire-reports for the individual test results.
[ERROR] -> [Help 1]
[ERROR]
[ERROR] To see the full stack trace of the errors, re-run Maven with the -e switch.
[ERROR] Re-run Maven using the -X switch to enable full debug logging.
[ERROR]
[ERROR] For more information about the errors and possible solutions, please read the following articles:
[ERROR] [Help 1] http://cwiki.apache.org/confluence/display/MAVEN/MojoFailureException
[ERROR]
[ERROR] After correcting the problems, you can resume the build with the command
[ERROR]   mvn <args> -rf :rocketmq-tiered-store
 M pom.xml
 M tieredstore/src/main/java/org/apache/rocketmq/tieredstore/file/TieredFlatFile.java
 M tieredstore/src/test/java/org/apache/rocketmq/tieredstore/file/CompositeQueueFlatFileTest.java
 M tieredstore/src/test/java/org/apache/rocketmq/tieredstore/file/TieredFlatFileTest.java

~~~

#### 19. bash

~~~
cd /testbed && grep -n "public void commit" -A35 tieredstore/src/main/java/org/apache/rocketmq/tieredstore/file/TieredFlatFile.java; grep -n "destroyMetadataStore" -A18 tieredstore/src/test/java/org/apache/rocketmq/tieredstore/TieredStoreTestUtil.java; grep -n "getMetadataStore" -A22 tieredstore/src/main/java/org/apache/rocketmq/tieredstore/util/TieredStoreUtil.java; sed -n 360,378p tieredstore/src/test/java/org/apache/rocketmq/tieredstore/file/TieredFlatFileTest.java; sed -n 28,95p tieredstore/src/test/java/org/apache/rocketmq/tieredstore/provider/memory/MemoryFileSegment.java; cat tieredstore/src/main/java/org/apache/rocketmq/tieredstore/file/TieredFileAllocator.java | sed -n 25,90p
~~~

**Result 19**

~~~
exit code 0, 0.4s
559:    public void commit(boolean sync) {
560-        ArrayList<CompletableFuture<Void>> futureList = new ArrayList<>();
561-        try {
562-            for (TieredFileSegment segment : needCommitFileSegmentList) {
563-                if (segment.isClosed()) {
564-                    continue;
565-                }
566-                futureList.add(segment
567-                    .commitAsync()
568-                    .thenAccept(success -> {
569-                        try {
570-                            this.updateFileSegment(segment);
571-                        } catch (Exception e) {
572-                            // TODO handle update segment metadata failed exception
573-                            logger.error("Update file segment metadata failed: " +
574-                                    "file path: {}, file type: {}, base offset: {}",
575-                                filePath, fileType, segment.getBaseOffset(), e);
576-                        }
577-                        if (segment.isFull() && !segment.needCommit()) {
578-                            needCommitFileSegmentList.remove(segment);
579-                        }
580-                    })
581-                );
582-            }
583-        } catch (Exception e) {
584-            logger.error("Commit file segment failed: topic: {}, queue: {}, file type: {}", filePath, fileType, e);
585-        }
586-        if (sync) {
587-            CompletableFuture.allOf(futureList.toArray(new CompletableFuture[0])).join();
588-        }
589-    }
590-
591-    public CompletableFuture<ByteBuffer> readAsync(long offset, int length) {
592-        int index = getSegmentIndexByOffset(offset);
593-        if (index == -1) {
594-            String errorMsg = String.format("TieredFlatFile#readAsync: offset is illegal, " +
34:    public static void destroyMetadataStore() {
35-        TieredMetadataStore metadataStore = TieredStoreUtil.getMetadataStore(null);
36-        if (metadataStore != null) {
37-            metadataStore.destroy();
38-        }
39-        try {
40-            Field field = TieredStoreUtil.class.getDeclaredField("metadataStoreInstance");
41-            field.setAccessible(true);
42-            field.set(null, null);
43-        } catch (NoSuchFieldException | IllegalAccessException e) {
44-            Assert.fail(e.getClass().getCanonicalName() + ": " + e.getMessage());
45-        }
46-    }
47-
48-    public static void destroyCompositeFlatFileManager() {
49-        TieredFlatFileManager flatFileManagerManager = TieredFlatFileManager.getInstance(null);
50-        if (flatFileManagerManager != null) {
51-            flatFileManagerManager.destroy();
52-        }
142:    public static TieredMetadataStore getMetadataStore(TieredMessageStoreConfig storeConfig) {
143-        if (storeConfig == null) {
144-            return metadataStoreInstance;
145-        }
146-
147-        if (metadataStoreInstance == null) {
148-            synchronized (TieredMetadataStore.class) {
149-                if (metadataStoreInstance == null) {
150-                    try {
151-                        Class<? extends TieredMetadataStore> clazz = Class.forName(
152-                            storeConfig.getTieredMetadataServiceProvider()).asSubclass(TieredMetadataStore.class);
153-                        Constructor<? extends TieredMetadataStore> constructor =
154-                            clazz.getConstructor(TieredMessageStoreConfig.class);
155-                        metadataStoreInstance = constructor.newInstance(storeConfig);
156-                    } catch (Exception e) {
157-                        logger.error("TieredMetadataStore#getInstance: " +
158-                            "build metadata store failed, provider class: {}",
159-                            storeConfig.getTieredMetadataServiceProvider(), e);
160-                    }
161-                }
162-            }
163-        }
164-        return metadataStoreInstance;
        Assert.assertSame(segment1, flatFile.getFileByTime(150, BoundaryType.UPPER));
        Assert.assertSame(segment2, flatFile.getFileByTime(250, BoundaryType.UPPER));
        Assert.assertSame(segment2, flatFile.getFileByTime(400, BoundaryType.UPPER));
    }

    @Test
    public void testRecoverSegmentTimestamp() {
        String filePath = TieredStoreUtil.toPath(queue);
        TieredFlatFile flatFile = fileQueueFactory.createFlatFileForConsumeQueue(filePath);
        flatFile.setBaseOffset(0);
        flatFile.append(ByteBuffer.allocate(20), 100);
        flatFile.append(ByteBuffer.allocate(20), 200);
        flatFile.commit(true);

        TieredFileSegment recovered =
            fileQueueFactory.createFlatFileForConsumeQueue(filePath).getFileByIndex(0);
        Assert.assertNotNull(recovered);
        Assert.assertEquals(100, recovered.getMinTimestamp());
        Assert.assertEquals(200, recovered.getMaxTimestamp());
import org.junit.Assert;

public class MemoryFileSegment extends TieredFileSegment {

    protected final ByteBuffer memStore;

    public CompletableFuture<Boolean> blocker;

    protected int size = 0;

    protected boolean checkSize = true;

    public MemoryFileSegment(FileSegmentType fileType, MessageQueue messageQueue, long baseOffset,
        TieredMessageStoreConfig storeConfig) {
        this(storeConfig, fileType, TieredStoreUtil.toPath(messageQueue), baseOffset);
    }

    public MemoryFileSegment(TieredMessageStoreConfig storeConfig,
        FileSegmentType fileType, String filePath, long baseOffset) {
        super(storeConfig, fileType, filePath, baseOffset);
        switch (fileType) {
            case COMMIT_LOG:
            case INDEX:
            case CONSUME_QUEUE:
                memStore = ByteBuffer.allocate(10000);
                break;
            default:
                memStore = null;
                break;
        }
        memStore.position((int) getSize());
    }

    public boolean isCheckSize() {
        return checkSize;
    }

    public void setCheckSize(boolean checkSize) {
        this.checkSize = checkSize;
    }

    public ByteBuffer getMemStore() {
        return memStore;
    }

    @Override
    public String getPath() {
        return filePath;
    }

    @Override
    public long getSize() {
        if (checkSize) {
            return 1000;
        }
        return size;
    }

    public void setSize(int size) {
        this.size = size;
    }

    @Override
    public void createFile() {

    }

    @Override

    private final FileSegmentAllocator fileSegmentAllocator;
    private final TieredMessageStoreConfig storeConfig;

    public TieredFileAllocator(TieredMessageStoreConfig storeConfig)
        throws ClassNotFoundException, NoSuchMethodException {

        this.storeConfig = storeConfig;
        this.fileSegmentAllocator = new FileSegmentAllocator(storeConfig);
    }

    public TieredMessageStoreConfig getStoreConfig() {
        return storeConfig;
    }

    public TieredFlatFile createFlatFileForCommitLog(String filePath) {
        TieredFlatFile tieredFlatFile =
            new TieredFlatFile(fileSegmentAllocator, FileSegmentType.COMMIT_LOG, filePath);
        if (tieredFlatFile.getBaseOffset() == -1L) {
            tieredFlatFile.setBaseOffset(0L);
        }
        return tieredFlatFile;
    }

    public TieredFlatFile createFlatFileForConsumeQueue(String filePath) {
        return new TieredFlatFile(fileSegmentAllocator, FileSegmentType.CONSUME_QUEUE, filePath);
    }

    public TieredFlatFile createFlatFileForIndexFile(String filePath) {
        return new TieredFlatFile(fileSegmentAllocator, FileSegmentType.INDEX, filePath);
    }
}

~~~

#### 20. bash

~~~
cd /testbed && git diff pom.xml; sed -n 25,110p tieredstore/src/main/java/org/apache/rocketmq/tieredstore/provider/FileSegmentAllocator.java
~~~

**Result 20**

~~~
exit code 0, 0.2s
diff --git a/pom.xml b/pom.xml
index 9f0b3eb96..ca7ca5c19 100644
--- a/pom.xml
+++ b/pom.xml
@@ -390,7 +390,7 @@
                     <forkCount>1</forkCount>
                     <reuseForks>true</reuseForks>
                     <excludes>
-                        <exclude>**/IT*.java</exclude>
+<exclude>**/IT*.java</exclude><exclude>%regex[.*MixCommitlogTest.*]</exclude>
                     </excludes>
                 </configuration>
             </plugin>
import org.apache.rocketmq.tieredstore.metadata.TieredMetadataStore;
import org.apache.rocketmq.tieredstore.util.TieredStoreUtil;

public class FileSegmentAllocator {

    private static final Logger log = LoggerFactory.getLogger(TieredStoreUtil.TIERED_STORE_LOGGER_NAME);

    private final TieredMessageStoreConfig storeConfig;

    private final Constructor<? extends TieredFileSegment> fileSegmentConstructor;

    public FileSegmentAllocator(
        TieredMessageStoreConfig storeConfig) throws ClassNotFoundException, NoSuchMethodException {
        this.storeConfig = storeConfig;
        Class<? extends TieredFileSegment> clazz =
            Class.forName(storeConfig.getTieredBackendServiceProvider()).asSubclass(TieredFileSegment.class);
        fileSegmentConstructor = clazz.getConstructor(
            TieredMessageStoreConfig.class, FileSegmentType.class, String.class, Long.TYPE);
    }

    public TieredMessageStoreConfig getStoreConfig() {
        return storeConfig;
    }

    public TieredMetadataStore getMetadataStore() {
        return TieredStoreUtil.getMetadataStore(storeConfig);
    }

    public TieredFileSegment createSegment(
        FileSegmentType fileType, String filePath, long baseOffset) {

        switch (fileType) {
            case COMMIT_LOG:
                return this.createCommitLogFileSegment(filePath, baseOffset);
            case CONSUME_QUEUE:
                return this.createConsumeQueueFileSegment(filePath, baseOffset);
            case INDEX:
                return this.createIndexFileSegment(filePath, baseOffset);
        }
        return null;
    }

    public TieredFileSegment createCommitLogFileSegment(String filePath, long baseOffset) {
        TieredFileSegment segment = null;
        try {
            segment = fileSegmentConstructor.newInstance(
                this.storeConfig, FileSegmentType.COMMIT_LOG, filePath, baseOffset);
        } catch (Exception e) {
            log.error("create file segment of commitlog failed, filePath: {}, baseOffset: {}",
                filePath, baseOffset, e);
        }
        return segment;
    }

    public TieredFileSegment createConsumeQueueFileSegment(String filePath, long baseOffset) {
        TieredFileSegment segment = null;
        try {
            segment = fileSegmentConstructor.newInstance(
                this.storeConfig, FileSegmentType.CONSUME_QUEUE, filePath, baseOffset);
        } catch (Exception e) {
            log.error("create file segment of commitlog failed, filePath: {}, baseOffset: {}",
                filePath, baseOffset, e);
        }
        return segment;
    }

    public TieredFileSegment createIndexFileSegment(String filePath, long baseOffset) {
        TieredFileSegment segment = null;
        try {
            segment = fileSegmentConstructor.newInstance(
                this.storeConfig, FileSegmentType.INDEX, filePath, baseOffset);
        } catch (Exception e) {
            log.error("create file segment of commitlog failed, filePath: {}, baseOffset: {}",
                filePath, baseOffset, e);
        }
        return segment;
    }
}

~~~

**Solver note**

~~~
The failure is in the memory segment's size check during commit, a flaw in my test setup, so I'm switching to the WithoutCheck provider and rerunning everything since the first failure skipped many classes.


~~~

#### 21. edit

~~~
{
 "path": "tieredstore/src/test/java/org/apache/rocketmq/tieredstore/file/TieredFlatFileTest.java",
 "old": "    public void testRecoverSegmentTimestamp() {\n",
 "new": "    public void testRecoverSegmentTimestamp() throws ClassNotFoundException, NoSuchMethodException {\n        storeConfig.setTieredBackendServiceProvider(\"org.apache.rocketmq.tieredstore.provider.memory.MemoryFileSegmentWithoutCheck\");\n        fileQueueFactory = new TieredFileAllocator(storeConfig);\n"
}
~~~

**Result 21**

~~~
Edited tieredstore/src/test/java/org/apache/rocketmq/tieredstore/file/TieredFlatFileTest.java (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 22. bash

~~~
{
 "command": "cd /testbed && mvn -o -q -pl tieredstore -am -DfailIfNoTests=false -Dtest='org.apache.rocketmq.tieredstore.**.*Test' test 2>&1 | grep \"Tests run\\|FAIL\\|ERROR\\] \\|expected\\|Test.java\" | tail -60; git status --short",
 "timeout_s": 1800
}
~~~

**Result 22**

~~~
exit code 0, 154.9s
Tests run: 3, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 2.574 sec - in org.apache.rocketmq.tieredstore.metrics.TieredStoreMetricsManagerTest
Tests run: 6, Failures: 0, Errors: 0, Skipped: 1, Time elapsed: 0.845 sec - in org.apache.rocketmq.tieredstore.TieredMessageFetcherTest
Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 1.83 sec - in org.apache.rocketmq.tieredstore.TieredDispatcherTest
Tests run: 4, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.077 sec - in org.apache.rocketmq.tieredstore.file.CompositeQueueFlatFileTest
Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.099 sec - in org.apache.rocketmq.tieredstore.file.TieredCommitLogTest
Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.149 sec - in org.apache.rocketmq.tieredstore.file.TieredIndexFileTest
Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.145 sec - in org.apache.rocketmq.tieredstore.file.TieredFlatFileManagerTest
Tests run: 10, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.045 sec - in org.apache.rocketmq.tieredstore.file.TieredFlatFileTest
Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0 sec - in org.apache.rocketmq.tieredstore.provider.TieredStoreTopicBlackListFilterTest
Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.022 sec - in org.apache.rocketmq.tieredstore.provider.posix.PosixFileSegmentTest
	at org.apache.rocketmq.tieredstore.provider.TieredFileSegmentTest.testCommitFailed3Times(TieredFileSegmentTest.java:206)
	at org.apache.rocketmq.tieredstore.provider.TieredFileSegmentTest.testCommitFailed3Times(TieredFileSegmentTest.java:206)
	at org.apache.rocketmq.tieredstore.provider.TieredFileSegmentTest.testCommitFailed3Times(TieredFileSegmentTest.java:206)
	at org.apache.rocketmq.tieredstore.provider.TieredFileSegmentTest.testCommitFailedThenSuccess(TieredFileSegmentTest.java:150)
Tests run: 4, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 4.109 sec - in org.apache.rocketmq.tieredstore.provider.TieredFileSegmentTest
Tests run: 4, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.028 sec - in org.apache.rocketmq.tieredstore.provider.TieredFileSegmentInputStreamTest
Tests run: 9, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.005 sec - in org.apache.rocketmq.tieredstore.common.InFlightRequestFutureTest
Tests run: 5, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.058 sec - in org.apache.rocketmq.tieredstore.metadata.TieredMetadataManagerTest
Tests run: 3, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 sec - in org.apache.rocketmq.tieredstore.util.CQItemBufferUtilTest
Tests run: 4, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 sec - in org.apache.rocketmq.tieredstore.util.TieredStoreUtilTest
Tests run: 7, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 sec - in org.apache.rocketmq.tieredstore.util.MessageBufferUtilTest
Tests run: 11, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.886 sec - in org.apache.rocketmq.tieredstore.TieredMessageStoreTest
Tests run: 77, Failures: 0, Errors: 0, Skipped: 1
 M pom.xml
 M tieredstore/src/main/java/org/apache/rocketmq/tieredstore/file/TieredFlatFile.java
 M tieredstore/src/test/java/org/apache/rocketmq/tieredstore/file/CompositeQueueFlatFileTest.java
 M tieredstore/src/test/java/org/apache/rocketmq/tieredstore/file/TieredFlatFileTest.java

~~~

**Assistant**

~~~
Searching with timestamp 0 and `LOWER` now returns the first segment, so `searchOffset` gives the minimum offset. The full `tieredstore` test suite passes (77 run, 1 skipped by an existing platform condition).

**Cause:** `TieredFlatFile.getFileByTime` had its conditions the wrong way round. When nothing matched, it always fell back to the last segment.

**Fix, all in `TieredFlatFile.java`:**
- **Segment choice:** it now follows the same rule as the regular (non-tiered) consume queue.
  - `LOWER` picks the first segment that ends at or after the timestamp, or the last segment if there is none.
  - `UPPER` picks the last segment that starts at or before the timestamp, or the first segment if there is none.
- **Empty segments:** a newly rolled segment with no messages yet is ignored, so it can't hide the real result.
- **Start time after a restart:** a segment's start time was never saved once messages arrived, so it was lost when the broker restarted. It is now saved. For metadata written by older versions, `UPPER` uses the end of the previous segment instead.

**Tests:** I added tests for:
- timestamps before, inside, between and after segments, and timestamps shared by two segments
- empty segments
- older metadata and recovery after a restart
- an offset search across three segments, which returned 54 instead of 50 before the fix

**Not changed:** when `TieredMessageStore.getOffsetInQueueByTime` hands a search to the local store, it doesn't pass the boundary type on, so `UPPER` is treated as `LOWER` there. Existing tests are written around that call, and it's separate from this issue.

`pom.xml` also shows as modified, but that was there before I started.
~~~

Session completed.
