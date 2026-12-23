# apache__rocketmq-4122

Local evaluation result: resolved.

Submitted patch SHA-256: `c39886b6ed5402bfa1b05b9b86993500ce1ae25769e863d4587c507624c2ed4d`

## Submitted run

Claude Code 2.1.355 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
cd /testbed; git log --oneline | head -5; git status --short; grep -rn -i "dledger" --include=pom.xml .; ls ~/.m2/repository/io/openmessaging/storage/dledger/ ~/.m2/repository/io/openmessaging/storage/*/*; grep -rln -i "dledger" --include=*.java --include=*.bazel --include=*.md --include=*.conf . ; cat store/src/main/java/org/apache/rocketmq/store/dledger/DLedgerCommitLog.java
~~~

**Result 1**

~~~
exit code 0, 0.6s
ead6274b fix mac 12+ slow bug (#4010)
47561bdd [ISSUE #3666] fix npe (#4136)
50f2b324 Bump junit from 4.12 to 4.13.1 in /test (#4119)
8745d4c5 [ISSUE #4129] Fix typo in CommitLog.java
13765b04 [ISSUE #3940]Optimize AllocateMessageQueueStrategy (#3941)
 M pom.xml
./store/pom.xml:33:            <artifactId>dledger</artifactId>
/root/.m2/repository/io/openmessaging/storage/dledger/:
0.2.4

/root/.m2/repository/io/openmessaging/storage/dledger/0.2.4:
_remote.repositories
dledger-0.2.4.jar
dledger-0.2.4.jar.sha1
dledger-0.2.4.pom
dledger-0.2.4.pom.sha1
./broker/src/main/java/org/apache/rocketmq/broker/dledger/DLedgerRoleChangeHandler.java
./broker/src/main/java/org/apache/rocketmq/broker/BrokerController.java
./test/src/test/java/org/apache/rocketmq/test/base/dledger/DLedgerProduceAndConsumeIT.java
./store/src/main/java/org/apache/rocketmq/store/dledger/DLedgerCommitLog.java
./store/src/main/java/org/apache/rocketmq/store/DefaultMessageStore.java
./store/src/test/java/org/apache/rocketmq/store/dledger/DLedgerCommitlogTest.java
./store/src/test/java/org/apache/rocketmq/store/dledger/MessageStoreTestBase.java
./store/src/test/java/org/apache/rocketmq/store/dledger/MixCommitlogTest.java
./store/src/test/java/org/apache/rocketmq/store/StoreTestUtil.java
./client/src/test/java/org/apache/rocketmq/client/impl/factory/MQClientInstanceTest.java
./README.md
./docs/en/README.md
./docs/en/dledger/quick_start.md
./docs/en/dledger/deploy_guide.md
./docs/cn/README.md
./docs/cn/dledger/quick_start.md
./docs/cn/dledger/deploy_guide.md
./docs/cn/acl/user_guide.md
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
package org.apache.rocketmq.store.dledger;

import io.openmessaging.storage.dledger.AppendFuture;
import io.openmessaging.storage.dledger.BatchAppendFuture;
import io.openmessaging.storage.dledger.DLedgerConfig;
import io.openmessaging.storage.dledger.DLedgerServer;
import io.openmessaging.storage.dledger.entry.DLedgerEntry;
import io.openmessaging.storage.dledger.protocol.AppendEntryRequest;
import io.openmessaging.storage.dledger.protocol.AppendEntryResponse;
import io.openmessaging.storage.dledger.protocol.BatchAppendEntryRequest;
import io.openmessaging.storage.dledger.protocol.DLedgerResponseCode;
import io.openmessaging.storage.dledger.store.file.DLedgerMmapFileStore;
import io.openmessaging.storage.dledger.store.file.MmapFile;
import io.openmessaging.storage.dledger.store.file.MmapFileList;
import io.openmessaging.storage.dledger.store.file.SelectMmapBufferResult;
import io.openmessaging.storage.dledger.utils.DLedgerUtils;
import java.net.Inet6Address;
import java.net.InetSocketAddress;
import java.nio.ByteBuffer;
import java.util.HashMap;
import java.util.LinkedList;
import java.util.List;
import java.util.concurrent.CompletableFuture;
import org.apache.rocketmq.common.UtilAll;
import org.apache.rocketmq.common.message.MessageAccessor;
import org.apache.rocketmq.common.message.MessageConst;
import org.apache.rocketmq.common.message.MessageDecoder;
import org.apache.rocketmq.common.message.MessageExtBatch;
import org.apache.rocketmq.common.sysflag.MessageSysFlag;
import org.apache.rocketmq.common.topic.TopicValidator;
import org.apache.rocketmq.store.AppendMessageResult;
import org.apache.rocketmq.store.AppendMessageStatus;
import org.apache.rocketmq.store.CommitLog;
import org.apache.rocketmq.store.DefaultMessageStore;
import org.apache.rocketmq.store.DispatchRequest;
import org.apache.rocketmq.store.MappedFile;
import org.apache.rocketmq.store.MessageExtBrokerInner;
import org.apache.rocketmq.store.PutMessageResult;
import org.apache.rocketmq.store.PutMessageStatus;
import org.apache.rocketmq.store.SelectMappedBufferResult;
import org.apache.rocketmq.store.StoreStatsService;
import org.apache.rocketmq.store.schedule.ScheduleMessageService;

/**
 * Store all metadata downtime for recovery, data protection reliability
 */
public class DLedgerCommitLog extends CommitLog {
    private final DLedgerServer dLedgerServer;
    private final DLedgerConfig dLedgerConfig;
    private final DLedgerMmapFileStore dLedgerFileStore;
    private final MmapFileList dLedgerFileList;

    //The id identifies the broker role, 0 means master, others means slave
    private final int id;

    private final MessageSerializer messageSerializer;
    private volatile long beginTimeInDledgerLock = 0;

    //This offset separate the old commitlog from dledger commitlog
    private long dividedCommitlogOffset = -1;

    private boolean isInrecoveringOldCommitlog = false;

    private final StringBuilder msgIdBuilder = new StringBuilder();

    public DLedgerCommitLog(final DefaultMessageStore defaultMessageStore) {
        super(defaultMessageStore);
        dLedgerConfig = new DLedgerConfig();
        dLedgerConfig.setEnableDiskForceClean(defaultMessageStore.getMessageStoreConfig().isCleanFileForciblyEnable());
        dLedgerConfig.setStoreType(DLedgerConfig.FILE);
        dLedgerConfig.setSelfId(defaultMessageStore.getMessageStoreConfig().getdLegerSelfId());
        dLedgerConfig.setGroup(defaultMessageStore.getMessageStoreConfig().getdLegerGroup());
        dLedgerConfig.setPeers(defaultMessageStore.getMessageStoreConfig().getdLegerPeers());
        dLedgerConfig.setStoreBaseDir(d
...[29744 characters omitted]...
   ByteBuffer storeHostHolder = ByteBuffer.allocate(storeHostLength);

            String key = msgInner.getTopic() + "-" + msgInner.getQueueId();

            /**
             * Serialize message
             */
            final byte[] propertiesData =
                msgInner.getPropertiesString() == null ? null : msgInner.getPropertiesString().getBytes(MessageDecoder.CHARSET_UTF8);

            final int propertiesLength = propertiesData == null ? 0 : propertiesData.length;

            if (propertiesLength > Short.MAX_VALUE) {
                log.warn("putMessage message properties length too long. length={}", propertiesData.length);
                return new EncodeResult(AppendMessageStatus.PROPERTIES_SIZE_EXCEEDED, null, key);
            }

            final byte[] topicData = msgInner.getTopic().getBytes(MessageDecoder.CHARSET_UTF8);
            final int topicLength = topicData.length;

            final int bodyLength = msgInner.getBody() == null ? 0 : msgInner.getBody().length;

            final int msgLen = calMsgLength(msgInner.getSysFlag(), bodyLength, topicLength, propertiesLength);

            ByteBuffer msgStoreItemMemory = ByteBuffer.allocate(msgLen);

            // Exceeds the maximum message
            if (msgLen > this.maxMessageSize) {
                DLedgerCommitLog.log.warn("message size exceeded, msg total size: " + msgLen + ", msg body size: " + bodyLength
                    + ", maxMessageSize: " + this.maxMessageSize);
                return new EncodeResult(AppendMessageStatus.MESSAGE_SIZE_EXCEEDED, null, key);
            }
            // Initialization of storage space
            this.resetByteBuffer(msgStoreItemMemory, msgLen);
            // 1 TOTALSIZE
            msgStoreItemMemory.putInt(msgLen);
            // 2 MAGICCODE
            msgStoreItemMemory.putInt(DLedgerCommitLog.MESSAGE_MAGIC_CODE);
            // 3 BODYCRC
            msgStoreItemMemory.putInt(msgInner.getBodyCRC());
            // 4 QUEUEID
            msgStoreItemMemory.putInt(msgInner.getQueueId());
            // 5 FLAG
            msgStoreItemMemory.putInt(msgInner.getFlag());
            // 6 QUEUEOFFSET
            msgStoreItemMemory.putLong(queueOffset);
            // 7 PHYSICALOFFSET
            msgStoreItemMemory.putLong(wroteOffset);
            // 8 SYSFLAG
            msgStoreItemMemory.putInt(msgInner.getSysFlag());
            // 9 BORNTIMESTAMP
            msgStoreItemMemory.putLong(msgInner.getBornTimestamp());
            // 10 BORNHOST
            resetByteBuffer(bornHostHolder, bornHostLength);
            msgStoreItemMemory.put(msgInner.getBornHostBytes(bornHostHolder));
            // 11 STORETIMESTAMP
            msgStoreItemMemory.putLong(msgInner.getStoreTimestamp());
            // 12 STOREHOSTADDRESS
            resetByteBuffer(storeHostHolder, storeHostLength);
            msgStoreItemMemory.put(msgInner.getStoreHostBytes(storeHostHolder));
            //this.msgBatchMemory.put(msgInner.getStoreHostBytes());
            // 13 RECONSUMETIMES
            msgStoreItemMemory.putInt(msgInner.getReconsumeTimes());
            // 14 Prepared Transaction Offset
            msgStoreItemMemory.putLong(msgInner.getPreparedTransactionOffset());
            // 15 BODY
            msgStoreItemMemory.putInt(bodyLength);
            if (bodyLength > 0) {
                msgStoreItemMemory.put(msgInner.getBody());
            }
            // 16 TOPIC
            msgStoreItemMemory.put((byte) topicLength);
            msgStoreItemMemory.put(topicData);
            // 17 PROPERTIES
            msgStoreItemMemory.putShort((short) propertiesLength);
            if (propertiesLength > 0) {
                msgStoreItemMemory.put(propertiesData);
            }
            return new EncodeResult(AppendMessageStatus.PUT_OK, msgStoreItemMemory, key);
        }

        public EncodeResult serialize(final MessageExtBatch messageExtBatch) {
            String key = messageExtBatch.getTopic() + "-" + messageExtBatch.getQueueId();

            int totalMsgLen = 0;
            ByteBuffer messagesByteBuff = messageExtBatch.wrap();
            List<byte[]> batchBody = new LinkedList<>();

            int sysFlag = messageExtBatch.getSysFlag();
            int bornHostLength = (sysFlag & MessageSysFlag.BORNHOST_V6_FLAG) == 0 ? 4 + 4 : 16 + 4;
            int storeHostLength = (sysFlag & MessageSysFlag.STOREHOSTADDRESS_V6_FLAG) == 0 ? 4 + 4 : 16 + 4;
            ByteBuffer bornHostHolder = ByteBuffer.allocate(bornHostLength);
            ByteBuffer storeHostHolder = ByteBuffer.allocate(storeHostLength);

            while (messagesByteBuff.hasRemaining()) {
                // 1 TOTALSIZE
                messagesByteBuff.getInt();
                // 2 MAGICCODE
                messagesByteBuff.getInt();
                // 3 BODYCRC
                messagesByteBuff.getInt();
                // 4 FLAG
                int flag = messagesByteBuff.getInt();
                // 5 BODY
                int bodyLen = messagesByteBuff.getInt();
                int bodyPos = messagesByteBuff.position();
                int bodyCrc = UtilAll.crc32(messagesByteBuff.array(), bodyPos, bodyLen);
                messagesByteBuff.position(bodyPos + bodyLen);
                // 6 properties
                short propertiesLen = messagesByteBuff.getShort();
                int propertiesPos = messagesByteBuff.position();
                messagesByteBuff.position(propertiesPos + propertiesLen);

                final byte[] topicData = messageExtBatch.getTopic().getBytes(MessageDecoder.CHARSET_UTF8);

                final int topicLength = topicData.length;

                final int msgLen = calMsgLength(messageExtBatch.getSysFlag(), bodyLen, topicLength, propertiesLen);
                ByteBuffer msgStoreItemMemory = ByteBuffer.allocate(msgLen);

                // Exceeds the maximum message
                if (msgLen > this.maxMessageSize) {
                    CommitLog.log.warn("message size exceeded, msg total size: " + msgLen + ", msg body size: " +
                            bodyLen
                            + ", maxMessageSize: " + this.maxMessageSize);
                    throw new RuntimeException("message size exceeded");
                }

                totalMsgLen += msgLen;
                // Determines whether there is sufficient free space
                if (totalMsgLen > maxMessageSize) {
                    throw new RuntimeException("message size exceeded");
                }

                // Initialization of storage space
                this.resetByteBuffer(msgStoreItemMemory, msgLen);
                // 1 TOTALSIZE
                msgStoreItemMemory.putInt(msgLen);
                // 2 MAGICCODE
                msgStoreItemMemory.putInt(DLedgerCommitLog.MESSAGE_MAGIC_CODE);
                // 3 BODYCRC
                msgStoreItemMemory.putInt(bodyCrc);
                // 4 QUEUEID
                msgStoreItemMemory.putInt(messageExtBatch.getQueueId());
                // 5 FLAG
                msgStoreItemMemory.putInt(flag);
                // 6 QUEUEOFFSET
                msgStoreItemMemory.putLong(0L);
                // 7 PHYSICALOFFSET
                msgStoreItemMemory.putLong(0);
                // 8 SYSFLAG
                msgStoreItemMemory.putInt(messageExtBatch.getSysFlag());
                // 9 BORNTIMESTAMP
                msgStoreItemMemory.putLong(messageExtBatch.getBornTimestamp());
                // 10 BORNHOST
                resetByteBuffer(bornHostHolder, bornHostLength);
                msgStoreItemMemory.put(messageExtBatch.getBornHostBytes(bornHostHolder));
                // 11 STORETIMESTAMP
                msgStoreItemMemory.putLong(messageExtBatch.getStoreTimestamp());
                // 12 STOREHOSTADDRESS
                resetByteBuffer(storeHostHolder, storeHostLength);
                msgStoreItemMemory.put(messageExtBatch.getStoreHostBytes(storeHostHolder));
                // 13 RECONSUMETIMES
                msgStoreItemMemory.putInt(messageExtBatch.getReconsumeTimes());
                // 14 Prepared Transaction Offset
                msgStoreItemMemory.putLong(0);
                // 15 BODY
                msgStoreItemMemory.putInt(bodyLen);
                if (bodyLen > 0) {
                    msgStoreItemMemory.put(messagesByteBuff.array(), bodyPos, bodyLen);
                }
                // 16 TOPIC
                msgStoreItemMemory.put((byte) topicLength);
                msgStoreItemMemory.put(topicData);
                // 17 PROPERTIES
                msgStoreItemMemory.putShort(propertiesLen);
                if (propertiesLen > 0) {
                    msgStoreItemMemory.put(messagesByteBuff.array(), propertiesPos, propertiesLen);
                }
                byte[] data = new byte[msgLen];
                msgStoreItemMemory.clear();
                msgStoreItemMemory.get(data);
                batchBody.add(data);
            }

            return new EncodeResult(AppendMessageStatus.PUT_OK, key, batchBody, totalMsgLen);
        }

        private void resetByteBuffer(final ByteBuffer byteBuffer, final int limit) {
            byteBuffer.flip();
            byteBuffer.limit(limit);
        }
    }

    public static class DLedgerSelectMappedBufferResult extends SelectMappedBufferResult {

        private SelectMmapBufferResult sbr;

        public DLedgerSelectMappedBufferResult(SelectMmapBufferResult sbr) {
            super(sbr.getStartOffset(), sbr.getByteBuffer(), sbr.getSize(), null);
            this.sbr = sbr;
        }

        @Override
        public synchronized void release() {
            super.release();
            if (sbr != null) {
                sbr.release();
            }
        }

    }

    public DLedgerServer getdLedgerServer() {
        return dLedgerServer;
    }

    public int getId() {
        return id;
    }

    public long getDividedCommitlogOffset() {
        return dividedCommitlogOffset;
    }
}

~~~

#### 2. bash

~~~
cd /testbed; ls store/src/test/java/org/apache/rocketmq/store/dledger/; cat store/src/test/java/org/apache/rocketmq/store/dledger/DLedgerCommitlogTest.java store/src/test/java/org/apache/rocketmq/store/dledger/MessageStoreTestBase.java store/src/test/java/org/apache/rocketmq/store/StoreTestBase.java; grep -rn "MultiPath\|MULTI_PATH\|ReadOnlyCommitLog\|getStorePathCommitLog" --include=*.java . ; git log --oneline -8 -- store/src/main/java/org/apache/rocketmq/store/dledger store/src/main/java/org/apache/rocketmq/store/MultiPathMappedFileQueue.java
~~~

**Result 2**

~~~
exit code 0, 0.3s
DLedgerCommitlogTest.java
MessageStoreTestBase.java
MixCommitlogTest.java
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
package org.apache.rocketmq.store.dledger;

import io.openmessaging.storage.dledger.DLedgerServer;
import io.openmessaging.storage.dledger.store.file.DLedgerMmapFileStore;
import io.openmessaging.storage.dledger.store.file.MmapFileList;

import java.nio.ByteBuffer;
import java.util.ArrayList;
import java.util.List;
import java.util.UUID;
import java.util.concurrent.CompletableFuture;
import java.util.concurrent.TimeUnit;

import org.apache.rocketmq.common.message.MessageDecoder;
import org.apache.rocketmq.common.message.MessageExt;
import org.apache.rocketmq.common.message.MessageExtBatch;
import org.apache.rocketmq.store.DefaultMessageStore;
import org.apache.rocketmq.store.GetMessageResult;
import org.apache.rocketmq.store.GetMessageStatus;
import org.apache.rocketmq.store.MessageExtBrokerInner;
import org.apache.rocketmq.store.PutMessageResult;
import org.apache.rocketmq.store.PutMessageStatus;
import org.junit.Assert;
import org.junit.Test;

import static org.apache.rocketmq.store.StoreTestUtil.releaseMmapFilesOnWindows;

public class DLedgerCommitlogTest extends MessageStoreTestBase {


    @Test
    public void testTruncateCQ() throws Exception {
        String base = createBaseDir();
        String peers = String.format("n0-localhost:%d", nextPort());
        String group = UUID.randomUUID().toString();
        String topic = UUID.randomUUID().toString();
        {
            DefaultMessageStore messageStore = createDledgerMessageStore(base, group, "n0", peers, null, false, 0);
            DLedgerCommitLog dLedgerCommitLog = (DLedgerCommitLog) messageStore.getCommitLog();
            DLedgerServer dLedgerServer = dLedgerCommitLog.getdLedgerServer();
            DLedgerMmapFileStore dLedgerMmapFileStore = (DLedgerMmapFileStore) dLedgerServer.getdLedgerStore();
            MmapFileList mmapFileList = dLedgerMmapFileStore.getDataFileList();
            Thread.sleep(2000);
            doPutMessages(messageStore, topic, 0, 2000, 0);
            Thread.sleep(100);
            Assert.assertEquals(24, mmapFileList.getMappedFiles().size());
            Assert.assertEquals(0, messageStore.getMinOffsetInQueue(topic, 0));
            Assert.assertEquals(2000, messageStore.getMaxOffsetInQueue(topic, 0));
            Assert.assertEquals(0, messageStore.dispatchBehindBytes());
            doGetMessages(messageStore, topic, 0, 2000, 0);
            messageStore.shutdown();
            releaseMmapFilesOnWindows(dLedgerMmapFileStore.getDataFileList().getMappedFiles());
        }

        {
            //Abnormal recover, left some commitlogs
            DefaultMessageStore messageStore = createDledgerMessageStore(base, group, "n0", peers, null, true, 4);
            DLedgerCommitLog dLedgerCommitLog = (DLedgerCommitLog) messageStore.getCommitLog();
            DLedgerServer dLedgerServer = dLedgerCommitLog.getdLedgerServer();
            DLedgerMmapFileStore dLedgerMmapFileStore = (DLedgerMmapFileStore) dLedgerServer.getdLedgerStore();
            MmapFileList mmapFileList = dLedgerMmapFileStore.getDataFileList();
            Thread.sleep(1000);
            Assert.assertEquals(20, mmapFileList.getMappedFiles().size());
            Assert.assertEquals(0, messageStore.getMinOffsetInQueue(topic, 0));
            Assert.assertEquals(1700, messageStore.getMaxOffsetInQueue(topic, 0));
            Assert.assertEquals(0, messageStore.dispatchBehindBytes());
            doGetMessages(messageStore, topic, 0, 1700, 0);
            messageStore.shutdown();
            releaseMmapFilesOnWindows(dLedgerMmapFileStore.getDataFileList().getMappedFiles());
        }
        {
            //Abnormal recover, left none commitlogs
            DefaultMessageStore messageStore = createDledgerMessageStore(base, group, "n0", peers, null, true, 20);
            DLedgerCommitLog dLedgerCommitLog = (DLedgerCommitLog) messageStore.getCommitLog();
            DLedgerServer dLedgerServer = dLedgerCommitLog.getdLedgerServer();
            DLedgerMmapFileStore dLedgerMmapFileStore = (DLedgerMmapFileStore) dLedgerServer.getdLedgerStore();
            MmapFileList mmapFileList = dLedgerMmapFileStore.getDataFileList();
            Thread.sleep(1000);
            Assert.assertEquals(0, mmapFileList.getMappedFiles().size());
            Assert.assertEquals(0, messageStore.getMinOffsetInQueue(topic, 0));
            Assert.assertEquals(0, messageStore.getMaxOffsetInQueue(topic, 0));
            Assert.assertEquals(0, messageStore.dispatchBehindBytes());
            messageStore.shutdown();
        }
    }


    @Test
    public void testRecover() throws Exception {
        String base = createBaseDir();
        String peers = String.format("n0-localhost:%d", nextPort());
        String group = UUID.randomUUID().toString();
        String topic = UUID.randomUUID().toString();
        {
            DefaultMessageStore messageStore = createDledgerMessageStore(base, group, "n0", peers, null, false, 0);
            Thread.sleep(1000);
            doPutMessages(messageStore, topic, 0, 1000, 0);
            Thread.sleep(100);
            Assert.assertEquals(0, messageStore.getMinOffs
...[26474 characters omitted]...
ssV6Flag();
        msg.setBornTimestamp(System.currentTimeMillis());
        try {
            msg.setBornHost(new InetSocketAddress(InetAddress.getByName("1050:0000:0000:0000:0005:0600:300c:326b"), 8123));
        } catch (UnknownHostException e) {
            e.printStackTrace();
        }

        try {
            msg.setStoreHost(new InetSocketAddress(InetAddress.getByName("::1"), 8123));
        } catch (UnknownHostException e) {
            e.printStackTrace();
        }
        return msg;
    }

    public static String createBaseDir() {
        String baseDir = System.getProperty("user.home") + File.separator + "unitteststore" + File.separator + UUID.randomUUID();
        final File file = new File(baseDir);
        if (file.exists()) {
            System.exit(1);
        }
        return baseDir;
    }

    public static boolean makeSureFileExists(String fileName) throws Exception {
        File file = new File(fileName);
        MappedFile.ensureDirOK(file.getParent());
        return file.createNewFile();
    }

    public static void deleteFile(String fileName) {
        deleteFile(new File(fileName));
    }

    public static void deleteFile(File file) {
        UtilAll.deleteFile(file);
    }

    @After
    public void clear() {
        for (String baseDir : baseDirs) {
            deleteFile(baseDir);
        }
    }

}
./broker/src/main/java/org/apache/rocketmq/broker/processor/SendMessageProcessor.java:656:            storePath = this.brokerController.getMessageStoreConfig().getStorePathCommitLog();
./broker/src/main/java/org/apache/rocketmq/broker/processor/SendMessageProcessor.java:658:        String[] paths = storePath.trim().split(MessageStoreConfig.MULTI_PATH_SPLITTER);
./store/src/main/java/org/apache/rocketmq/store/MappedFile.java:84:            if (dirName.contains(MessageStoreConfig.MULTI_PATH_SPLITTER)) {
./store/src/main/java/org/apache/rocketmq/store/MappedFile.java:85:                String[] dirs = dirName.trim().split(MessageStoreConfig.MULTI_PATH_SPLITTER);
./store/src/main/java/org/apache/rocketmq/store/config/MessageStoreConfig.java:26:    public static final String MULTI_PATH_SPLITTER = System.getProperty("rocketmq.broker.multiPathSplitter", ",");
./store/src/main/java/org/apache/rocketmq/store/config/MessageStoreConfig.java:304:    public String getStorePathCommitLog() {
./store/src/main/java/org/apache/rocketmq/store/config/MessageStoreConfig.java:704:    public String getReadOnlyCommitLogStorePaths() {
./store/src/main/java/org/apache/rocketmq/store/config/MessageStoreConfig.java:708:    public void setReadOnlyCommitLogStorePaths(String readOnlyCommitLogStorePaths) {
./store/src/main/java/org/apache/rocketmq/store/MultiPathMappedFileQueue.java:33:public class MultiPathMappedFileQueue extends MappedFileQueue {
./store/src/main/java/org/apache/rocketmq/store/MultiPathMappedFileQueue.java:38:    public MultiPathMappedFileQueue(MessageStoreConfig messageStoreConfig, int mappedFileSize,
./store/src/main/java/org/apache/rocketmq/store/MultiPathMappedFileQueue.java:41:        super(messageStoreConfig.getStorePathCommitLog(), mappedFileSize, allocateMappedFileService);
./store/src/main/java/org/apache/rocketmq/store/MultiPathMappedFileQueue.java:47:        String[] paths = config.getStorePathCommitLog().trim().split(MessageStoreConfig.MULTI_PATH_SPLITTER);
./store/src/main/java/org/apache/rocketmq/store/MultiPathMappedFileQueue.java:52:        String pathStr = config.getReadOnlyCommitLogStorePaths();
./store/src/main/java/org/apache/rocketmq/store/MultiPathMappedFileQueue.java:56:        String[] paths = pathStr.trim().split(MessageStoreConfig.MULTI_PATH_SPLITTER);
./store/src/main/java/org/apache/rocketmq/store/DefaultMessageStore.java:831:            storePathPhysic = DefaultMessageStore.this.getMessageStoreConfig().getStorePathCommitLog();
./store/src/main/java/org/apache/rocketmq/store/DefaultMessageStore.java:847:            String[] paths = commitLogStorePath.trim().split(MessageStoreConfig.MULTI_PATH_SPLITTER);
./store/src/main/java/org/apache/rocketmq/store/DefaultMessageStore.java:1764:                String[] storePaths = commitLogStorePath.trim().split(MessageStoreConfig.MULTI_PATH_SPLITTER);
./store/src/main/java/org/apache/rocketmq/store/DefaultMessageStore.java:1843:            String[] paths = storePath.trim().split(MessageStoreConfig.MULTI_PATH_SPLITTER);
./store/src/main/java/org/apache/rocketmq/store/CommitLog.java:85:        String storePath = defaultMessageStore.getMessageStoreConfig().getStorePathCommitLog();
./store/src/main/java/org/apache/rocketmq/store/CommitLog.java:86:        if (storePath.contains(MessageStoreConfig.MULTI_PATH_SPLITTER)) {
./store/src/main/java/org/apache/rocketmq/store/CommitLog.java:87:            this.mappedFileQueue = new MultiPathMappedFileQueue(defaultMessageStore.getMessageStoreConfig(),
./store/src/test/java/org/apache/rocketmq/store/DefaultMessageStoreTest.java:627:        File file = new File(messageStoreConfig.getStorePathCommitLog() + File.separator + "00000000000000000000");
./store/src/test/java/org/apache/rocketmq/store/DefaultMessageStoreCleanFilesTest.java:108:        String storePath = config.getStorePathCommitLog();
./store/src/test/java/org/apache/rocketmq/store/DefaultMessageStoreCleanFilesTest.java:111:            storePathBuilder.append(storePath).append(i).append(MessageStoreConfig.MULTI_PATH_SPLITTER);
./store/src/test/java/org/apache/rocketmq/store/DefaultMessageStoreCleanFilesTest.java:114:        String[] paths = config.getStorePathCommitLog().trim().split(MessageStoreConfig.MULTI_PATH_SPLITTER);
./store/src/test/java/org/apache/rocketmq/store/MultiPathMappedFileQueueTest.java:28:public class MultiPathMappedFileQueueTest {
./store/src/test/java/org/apache/rocketmq/store/MultiPathMappedFileQueueTest.java:35:        config.setStorePathCommitLog("target/unit_test_store/a/" + MessageStoreConfig.MULTI_PATH_SPLITTER
./store/src/test/java/org/apache/rocketmq/store/MultiPathMappedFileQueueTest.java:36:                + "target/unit_test_store/b/" + MessageStoreConfig.MULTI_PATH_SPLITTER
./store/src/test/java/org/apache/rocketmq/store/MultiPathMappedFileQueueTest.java:38:        MappedFileQueue mappedFileQueue = new MultiPathMappedFileQueue(config, 1024, null, null);
./store/src/test/java/org/apache/rocketmq/store/MultiPathMappedFileQueueTest.java:39:        String[] storePaths = config.getStorePathCommitLog().trim().split(MessageStoreConfig.MULTI_PATH_SPLITTER);
./store/src/test/java/org/apache/rocketmq/store/MultiPathMappedFileQueueTest.java:57:            config.setStorePathCommitLog("target/unit_test_store/a/" + MessageStoreConfig.MULTI_PATH_SPLITTER
./store/src/test/java/org/apache/rocketmq/store/MultiPathMappedFileQueueTest.java:58:                    + "target/unit_test_store/b/" + MessageStoreConfig.MULTI_PATH_SPLITTER
./store/src/test/java/org/apache/rocketmq/store/MultiPathMappedFileQueueTest.java:60:            MappedFileQueue mappedFileQueue = new MultiPathMappedFileQueue(config, 1024, null, null);
./store/src/test/java/org/apache/rocketmq/store/MultiPathMappedFileQueueTest.java:61:            String[] storePaths = config.getStorePathCommitLog().trim().split(MessageStoreConfig.MULTI_PATH_SPLITTER);
./store/src/test/java/org/apache/rocketmq/store/MultiPathMappedFileQueueTest.java:75:        config.setReadOnlyCommitLogStorePaths("target/unit_test_store/a" + MessageStoreConfig.MULTI_PATH_SPLITTER
./store/src/test/java/org/apache/rocketmq/store/MultiPathMappedFileQueueTest.java:77:        MultiPathMappedFileQueue mappedFileQueue = new MultiPathMappedFileQueue(config, 1024, null, null);
./store/src/test/java/org/apache/rocketmq/store/MultiPathMappedFileQueueTest.java:95:        config.setStorePathCommitLog("target/unit_test_store/a/" + MessageStoreConfig.MULTI_PATH_SPLITTER
./store/src/test/java/org/apache/rocketmq/store/MultiPathMappedFileQueueTest.java:96:                + "target/unit_test_store/b/" + MessageStoreConfig.MULTI_PATH_SPLITTER
./store/src/test/java/org/apache/rocketmq/store/MultiPathMappedFileQueueTest.java:98:        MappedFileQueue mappedFileQueue = new MultiPathMappedFileQueue(config, 1024, null, null);
./store/src/test/java/org/apache/rocketmq/store/MultiPathMappedFileQueueTest.java:99:        String[] storePaths = config.getStorePathCommitLog().trim().split(MessageStoreConfig.MULTI_PATH_SPLITTER);
./store/src/test/java/org/apache/rocketmq/store/MultiPathMappedFileQueueTest.java:108:                config.setStorePathCommitLog("target/unit_test_store/a/" + MessageStoreConfig.MULTI_PATH_SPLITTER
./store/src/test/java/org/apache/rocketmq/store/MultiPathMappedFileQueueTest.java:110:                storePaths = config.getStorePathCommitLog().trim().split(MessageStoreConfig.MULTI_PATH_SPLITTER);
./store/src/test/java/org/apache/rocketmq/store/MultiPathMappedFileQueueTest.java:123:        config.setStorePathCommitLog("target/unit_test_store/a/" + MessageStoreConfig.MULTI_PATH_SPLITTER
./store/src/test/java/org/apache/rocketmq/store/MultiPathMappedFileQueueTest.java:124:                + "target/unit_test_store/b/" + MessageStoreConfig.MULTI_PATH_SPLITTER
./store/src/test/java/org/apache/rocketmq/store/MultiPathMappedFileQueueTest.java:126:        MappedFileQueue mappedFileQueue = new MultiPathMappedFileQueue(config, 1024, null, () -> fullStorePath);
./store/src/test/java/org/apache/rocketmq/store/MultiPathMappedFileQueueTest.java:127:        String[] storePaths = config.getStorePathCommitLog().trim().split(MessageStoreConfig.MULTI_PATH_SPLITTER);
f395fa68 [ISSUE #3601] Fix dledger put batch msg stats bug (#3600)
a779d698 Unnecessary boxing of primitives (#3596)
14d50f98 fix a typo
8e19069c fix test error
a9a7dfa7 RIP-7 Multiple Directories Storage Suppor
d7a830cf [ISSUE 3194] [PART A] Use LongAdder instead of AtomicLong in BrokerStatsService to improve performance. (#3195)
03257725 [ISSUE #2883] [Part E] Improve produce performance in M/S mode.  (#2889)
3183122c Eliminate array copy (#2886)

~~~

#### 3. bash

~~~
cd /testbed; git diff; sed -n 20,60p store/pom.xml; J=~/.m2/repository/io/openmessaging/storage/dledger/0.2.4/dledger-0.2.4.jar; javap -cp $J io.openmessaging.storage.dledger.DLedgerConfig | grep -i "dir\|path\|split\|disk\|clean\|ratio"; unzip -l $J | grep store; for c in store.file.DLedgerMmapFileStore store.file.MmapFileList store.file.MultiPathMmapFileList; do javap -p -cp $J io.openmessaging.storage.dledger.$c; done; find / -name "*dledger*" -not -path "/proc/*" 2>/dev/null | grep -v testbed/
~~~

#### 4. bash

~~~
cd /testbed; sed -n 80,420p store/src/main/java/org/apache/rocketmq/store/dledger/DLedgerCommitLog.java
~~~

#### 5. bash

~~~
cd /testbed; sed -n 17,220p store/src/test/java/org/apache/rocketmq/store/dledger/MessageStoreTestBase.java; cat store/src/main/java/org/apache/rocketmq/store/MultiPathMappedFileQueue.java | sed -n 30,140p; sed -n 80,125p store/src/main/java/org/apache/rocketmq/store/CommitLog.java
~~~

#### 6. bash

~~~
cd /testbed; sed -n 820,865p store/src/main/java/org/apache/rocketmq/store/DefaultMessageStore.java; sed -n 1660,1870p store/src/main/java/org/apache/rocketmq/store/DefaultMessageStore.java; grep -n -i "dledger\|dleger" -r store/src/main/java/org/apache/rocketmq/store/DefaultMessageStore.java store/src/main/java/org/apache/rocketmq/store/config broker/src/main; sed -n 645,675p broker/src/main/java/org/apache/rocketmq/broker/processor/SendMessageProcessor.java
~~~

#### 7. bash

~~~
cd /testbed; git show --stat a9a7dfa7 | head -40; grep -rn -i "storePathCommitLog\|multiPath\|readOnlyCommitLog" docs distribution *.md | head -20; grep -n -i "store\|dleg" docs/en/dledger/*.md docs/cn/dledger/*.md; ls ~/.m2/repository/org/apache/rocketmq 2>/dev/null
~~~

**Result 3**

~~~
exit code 0, 5.1s
diff --git a/pom.xml b/pom.xml
index ec051303..c5111284 100644
--- a/pom.xml
+++ b/pom.xml
@@ -303,7 +303,7 @@
                     <forkCount>1</forkCount>
                     <reuseForks>true</reuseForks>
                     <excludes>
-                        <exclude>**/IT*.java</exclude>
+<exclude>**/IT*.java</exclude><exclude>%regex[.*MixCommitlogTest.*]</exclude>
                     </excludes>
                 </configuration>
             </plugin>
        <groupId>org.apache.rocketmq</groupId>
        <artifactId>rocketmq-all</artifactId>
        <version>4.9.4-SNAPSHOT</version>
    </parent>

    <modelVersion>4.0.0</modelVersion>
    <packaging>jar</packaging>
    <artifactId>rocketmq-store</artifactId>
    <name>rocketmq-store ${project.version}</name>

    <dependencies>
        <dependency>
            <groupId>io.openmessaging.storage</groupId>
            <artifactId>dledger</artifactId>
            <version>0.2.4</version>
            <exclusions>
                <exclusion>
                    <groupId>org.apache.rocketmq</groupId>
                    <artifactId>rocketmq-remoting</artifactId>
                </exclusion>
                <exclusion>
                    <groupId>org.slf4j</groupId>
                    <artifactId>slf4j-log4j12</artifactId>
                </exclusion>
            </exclusions>
        </dependency>
        <dependency>
            <groupId>${project.groupId}</groupId>
            <artifactId>rocketmq-common</artifactId>
        </dependency>
        <dependency>
            <groupId>net.java.dev.jna</groupId>
            <artifactId>jna</artifactId>
        </dependency>
        <dependency>
            <groupId>ch.qos.logback</groupId>
            <artifactId>logback-classic</artifactId>
            <scope>test</scope>
        </dependency>
    </dependencies>
</project>
  public static final java.lang.String MULTI_PATH_SPLITTER;
  public java.lang.String getDefaultPath();
  public java.lang.String getDataStorePath();
  public void setDataStorePath(java.lang.String);
  public java.lang.String getIndexStorePath();
  public java.lang.String getStoreBaseDir();
  public void setStoreBaseDir(java.lang.String);
  public io.openmessaging.storage.dledger.DLedgerConfig storeBaseDir(java.lang.String);
  public float getDiskSpaceRatioToCheckExpired();
  public void setDiskSpaceRatioToCheckExpired(float);
  public float getDiskSpaceRatioToForceClean();
  public void setDiskSpaceRatioToForceClean(float);
  public float getDiskFullRatio();
  public boolean isEnableDiskForceClean();
  public void setEnableDiskForceClean(boolean);
  public java.lang.String getReadOnlyDataStoreDirs();
  public void setReadOnlyDataStoreDirs(java.lang.String);
        0  04-03-2022 11:34   io/openmessaging/storage/dledger/store/
        0  04-03-2022 11:34   io/openmessaging/storage/dledger/store/file/
      388  04-03-2022 11:34   io/openmessaging/storage/dledger/store/file/DLedgerMmapFileStore$AppendHook.class
     2586  04-03-2022 11:34   io/openmessaging/storage/dledger/store/file/DLedgerMmapFileStore$FlushDataService.class
     1216  04-03-2022 11:34   io/openmessaging/storage/dledger/store/file/MmapFile.class
     4609  04-03-2022 11:34   io/openmessaging/storage/dledger/store/DLedgerMemoryStore.class
     1738  04-03-2022 11:34   io/openmessaging/storage/dledger/store/file/ReferenceResource.class
     5333  04-03-2022 11:34   io/openmessaging/storage/dledger/store/file/DLedgerMmapFileStore$CleanSpaceService.class
    27359  04-03-2022 11:34   io/openmessaging/storage/dledger/store/file/DLedgerMmapFileStore.class
     4883  04-03-2022 11:34   io/openmessaging/storage/dledger/store/file/MultiPathMmapFileList.class
     1857  04-03-2022 11:34   io/openmessaging/storage/dledger/store/DLedgerStore.class
    19668  04-03-2022 11:34   io/openmessaging/storage/dledger/store/file/MmapFileList.class
     1691  04-03-2022 11:34   io/openmessaging/storage/dledger/store/file/SelectMmapBufferResult.class
    13878  04-03-2022 11:34   io/openmessaging/storage/dledger/store/file/DefaultMmapFile.class
Compiled from "DLedgerMmapFileStore.java"
public class io.openmessaging.storage.dledger.store.file.DLedgerMmapFileStore extends io.openmessaging.storage.dledger.store.DLedgerStore {
  public static final java.lang.String CHECK_POINT_FILE;
  public static final java.lang.String END_INDEX_KEY;
  public static final java.lang.String COMMITTED_INDEX_KEY;
  public static final int MAGIC_1;
  public static final int CURRENT_MAGIC;
  public static final int INDEX_UNIT_SIZE;
  private static org.slf4j.Logger logger;
  public java.util.List<io.openmessaging.storage.dledger.store.file.DLedgerMmapFileStore$AppendHook> appendHooks;
  private long ledgerBeginIndex;
  private long ledgerEndIndex;
  private long committedIndex;
  private long committedPos;
  private long ledgerEndTerm;
  private io.openmessaging.storage.dledger.DLedgerConfig dLedgerConfig;
  private io.openmessaging.storage.dledger.MemberState memberState;
  private io.openmessaging.storage.dledger.store.file.MmapFileList dataFileList;
  private io.openmessaging.storage.dledger.store.file.MmapFileList indexFileList;
  private java.lang.ThreadLocal<java.nio.ByteBuffer> localEntryBuffer;
  private java.lang.ThreadLocal<java.nio.ByteBuffer> localIndexBuffer;
  private io.openmessaging.storage.dledger.store.file.DLedgerMmapFileStore$FlushDataService flushDataService;
  private io.openmessaging.storage.dledger.store.file.DLedgerMmapFileStore$CleanSpaceService cleanSpaceService;
  private volatile boolean isDiskFull;
  private long lastCheckPointTimeMs;
  private java.util.concurrent.atomic.AtomicBoolean hasLoaded;
  private java.util.concurrent.atomic.AtomicBoolean hasRecovered;
  private volatile java.util.Set<java.lang.String> fullStorePaths;
  public io.openmessaging.storage.dledger.store.file.DLedgerMmapFileStore(io.openmessaging.storage.dledger.DLedgerConfig, io.openmessaging.storage.dledger.MemberState);
  public void startup();
  public void shutdown();
  public long getWritePos();
  public long getFlushPos();
  public void flush();
  public void load();
  public void recover();
  private void reviseLedgerBeginIndex();
  public io.openmessaging.storage.dledger.entry.DLedgerEntry appendAsLeader(io.openmessaging.storage.dledger.entry.DLedgerEntry);
  public long truncate(io.openmessaging.storage.dledger.entry.DLedgerEntry, long, java.lang.String);
  private void reviseDataFileListFlushedWhere(long);
  private void reviseIndexFileListFlushedWhere(long);
  private long calculateWherePosition(io.openmessaging.storage.dledger.store.file.MmapFileList, long);
  public io.openmessaging.storage.dledger.entry.DLedgerEntry appendAsFollower(io.openmessaging.storage.dledger.entry.DLedgerEntry, long, java.lang.String);
  void persistCheckPoint();
  java.util.Properties loadCheckPoint();
  public long getLedgerEndIndex();
  public long getLedgerBeginIndex();
  public io.openmessaging.storage.dledger.entry.DLedgerEntry get(java.lang.Long);
  public io.openmessaging.storage.dledger.utils.Pair<java.lang.Long, java.lang.Integer> getEntryPosAndSize(java.lang.Long);
  public void indexCheck(java.lang.Long);
  public long getCommittedIndex();
  public void updateCommittedIndex(long, long);
  public long getLedgerEndTerm();
  public long getCommittedPos();
  public void addAppendHook(io.openmessaging.storage.dledger.store.file.DLedgerMmapFileStore$AppendHook);
  public io.openmessaging.storage.dledger.MemberState getMemberState();
  public io.openmessaging.storage.dledger.store.file.MmapFileList getDataFileList();
  public io.openmessaging.storage.dledger.store.file.MmapFileList getIndexFileList();
  public java.util.Set<java.lang.String> getFullStorePaths();
  public void setFullStorePaths(java.util.Set<java.lang.String>);
  public void shutdownFlushService();
  private static java.nio.ByteBuffer lambda$new$1();
  private static java.nio.ByteBuffer lambda$new$0();
  static io.openmessaging.storage.dledger.store.file.MmapFileList access$000(io.openmessaging.storage.dledger.store.file.DLedgerMmapFileStore);
  static io.openmessaging.storage.dledger.store.file.MmapFileList access$100(io.openmessaging.storage.dledger.store.file.DLedgerMmapFileStore);
  static long access$200(io.openmessaging.storage.dledger.store.file.DLedgerMmapFileStore);
  static io.openmessaging.storage.dledger.DLedgerConfig access$300(io.openmessaging.storage.dledger.store.file.DLedgerMmapFileStore);
  static long access$202(io.openmessaging.storage.dledger.store.file.DLedgerMmapFileStore, long);
  static boolean access$402(io.openmessaging.storage.dledger.store.file.DLedgerMmapFileStore, boolean);
  static boolean access$400(io.openmessaging.storage.dledger.store.file.DLedgerMmapFileStore);
  static void access$500(io.openmessaging.storage.dledger.store.file.DLedgerMmapFileStore);
  static {};
}
Compiled from "MmapFileList.java"
public class io.openmessaging.storage.dledger.store.file.MmapFileList {
  public static final int MIN_BLANK_LEN;
  public static final int BLANK_MAGIC_CODE;
  private static org.slf4j.Logger logger;
  private static final int DELETE_FILES_BATCH_MAX;
  private final java.lang.String storePath;
  private final int mappedFileSize;
  private final java.util.concurrent.CopyOnWriteArrayList<io.openmessaging.storage.dledger.store.file.MmapFile> mappedFiles;
  private long flushedWhere;
  private long committedWhere;
  private volatile long storeTimestamp;
  public io.openmessaging.storage.dledger.store.file.MmapFileList(java.lang.String, int);
  public boolean checkSelf();
  public io.openmessaging.storage.dledger.store.file.MmapFile getMappedFileByTime(long);
  private java.lang.Object[] copyMappedFiles();
  public void truncateOffset(long);
  void destroyExpiredFiles(java.util.List<io.openmessaging.storage.dledger.store.file.MmapFile>);
  public void resetOffset(long);
  public void updateWherePosition(long);
  public long append(byte[]);
  public long append(byte[], int, int);
  public long append(byte[], boolean);
  public long preAppend(int);
  public long preAppend(int, boolean);
  public long append(byte[], int, int, boolean);
  public io.openmessaging.storage.dledger.store.file.SelectMmapBufferResult getData(long, int);
  public io.openmessaging.storage.dledger.store.file.SelectMmapBufferResult getData(long);
  void deleteExpiredFiles(java.util.List<io.openmessaging.storage.dledger.store.file.MmapFile>);
  public boolean load();
  public boolean doLoad(java.util.List<java.io.File>);
  public io.openmessaging.storage.dledger.store.file.MmapFile getLastMappedFile(long, boolean);
  protected io.openmessaging.storage.dledger.store.file.MmapFile tryCreateMappedFile(long);
  protected io.openmessaging.storage.dledger.store.file.MmapFile doCreateMappedFile(java.lang.String);
  public io.openmessaging.storage.dledger.store.file.MmapFile getLastMappedFile(long);
  public io.openmessaging.storage.dledger.store.file.MmapFile getLastMappedFile();
  public long getMinOffset();
  public long getMaxReadPosition();
  public long getMaxWrotePosition();
  public long remainHowManyDataToCommit();
  public long remainHowManyDataToFlush();
  public void deleteLastMappedFile();
  public int deleteExpiredFileByTime(long, int, long, boolean);
  public int deleteExpiredFileByOffset(long, int);
  public boolean flush(int);
  public boolean commit(int);
  public io.openmessaging.storage.dledger.store.file.MmapFile findMappedFileByOffset(long, boolean);
  public io.openmessaging.storage.dledger.store.file.MmapFile getFirstMappedFile();
  public io.openmessaging.storage.dledger.store.file.MmapFile findMappedFileByOffset(long);
  public long getMappedMemorySize();
  public boolean retryDeleteFirstFile(long);
  public void shutdown(long);
  public void destroy();
  public boolean rebuildWithPos(long);
  public long getFlushedWhere();
  public void setFlushedWhere(long);
  public long getStoreTimestamp();
  public java.util.List<io.openmessaging.storage.dledger.store.file.MmapFile> getMappedFiles();
  public int getMappedFileSize();
  public long getCommittedWhere();
  public void setCommittedWhere(long);
  private static int lambda$destroyExpiredFiles$0(io.openmessaging.storage.dledger.store.file.MmapFile, io.openmessaging.storage.dledger.store.file.MmapFile);
  static {};
}
Compiled from "MultiPathMmapFileList.java"
public class io.openmessaging.storage.dledger.store.file.MultiPathMmapFileList extends io.openmessaging.storage.dledger.store.file.MmapFileList {
  private final java.util.function.Supplier<java.util.Set<java.lang.String>> fullStorePathsSupplier;
  private final io.openmessaging.storage.dledger.DLedgerConfig config;
  public io.openmessaging.storage.dledger.store.file.MultiPathMmapFileList(io.openmessaging.storage.dledger.DLedgerConfig, int, java.util.function.Supplier<java.util.Set<java.lang.String>>);
  private java.util.Set<java.lang.String> getPaths();
  private java.util.Set<java.lang.String> getReadonlyPaths();
  public boolean load();
  protected io.openmessaging.storage.dledger.store.file.MmapFile tryCreateMappedFile(long);
  public void destroy();
}
/root/.m2/repository/io/openmessaging/storage/dledger
/root/.m2/repository/io/openmessaging/storage/dledger/0.2.4/dledger-0.2.4.pom
/root/.m2/repository/io/openmessaging/storage/dledger/0.2.4/dledger-0.2.4.jar
/root/.m2/repository/io/openmessaging/storage/dledger/0.2.4/dledger-0.2.4.pom.sha1
/root/.m2/repository/io/openmessaging/storage/dledger/0.2.4/dledger-0.2.4.jar.sha1

~~~

**Result 4**

~~~
exit code 0, 0.2s
    private final StringBuilder msgIdBuilder = new StringBuilder();

    public DLedgerCommitLog(final DefaultMessageStore defaultMessageStore) {
        super(defaultMessageStore);
        dLedgerConfig = new DLedgerConfig();
        dLedgerConfig.setEnableDiskForceClean(defaultMessageStore.getMessageStoreConfig().isCleanFileForciblyEnable());
        dLedgerConfig.setStoreType(DLedgerConfig.FILE);
        dLedgerConfig.setSelfId(defaultMessageStore.getMessageStoreConfig().getdLegerSelfId());
        dLedgerConfig.setGroup(defaultMessageStore.getMessageStoreConfig().getdLegerGroup());
        dLedgerConfig.setPeers(defaultMessageStore.getMessageStoreConfig().getdLegerPeers());
        dLedgerConfig.setStoreBaseDir(defaultMessageStore.getMessageStoreConfig().getStorePathRootDir());
        dLedgerConfig.setMappedFileSizeForEntryData(defaultMessageStore.getMessageStoreConfig().getMappedFileSizeCommitLog());
        dLedgerConfig.setDeleteWhen(defaultMessageStore.getMessageStoreConfig().getDeleteWhen());
        dLedgerConfig.setFileReservedHours(defaultMessageStore.getMessageStoreConfig().getFileReservedTime() + 1);
        dLedgerConfig.setPreferredLeaderId(defaultMessageStore.getMessageStoreConfig().getPreferredLeaderId());
        dLedgerConfig.setEnableBatchPush(defaultMessageStore.getMessageStoreConfig().isEnableBatchPush());

        id = Integer.parseInt(dLedgerConfig.getSelfId().substring(1)) + 1;
        dLedgerServer = new DLedgerServer(dLedgerConfig);
        dLedgerFileStore = (DLedgerMmapFileStore) dLedgerServer.getdLedgerStore();
        DLedgerMmapFileStore.AppendHook appendHook = (entry, buffer, bodyOffset) -> {
            assert bodyOffset == DLedgerEntry.BODY_OFFSET;
            buffer.position(buffer.position() + bodyOffset + MessageDecoder.PHY_POS_POSITION);
            buffer.putLong(entry.getPos() + bodyOffset);
        };
        dLedgerFileStore.addAppendHook(appendHook);
        dLedgerFileList = dLedgerFileStore.getDataFileList();
        this.messageSerializer = new MessageSerializer(defaultMessageStore.getMessageStoreConfig().getMaxMessageSize());

    }

    @Override
    public boolean load() {
        return super.load();
    }

    private void refreshConfig() {
        dLedgerConfig.setEnableDiskForceClean(defaultMessageStore.getMessageStoreConfig().isCleanFileForciblyEnable());
        dLedgerConfig.setDeleteWhen(defaultMessageStore.getMessageStoreConfig().getDeleteWhen());
        dLedgerConfig.setFileReservedHours(defaultMessageStore.getMessageStoreConfig().getFileReservedTime() + 1);
    }

    private void disableDeleteDledger() {
        dLedgerConfig.setEnableDiskForceClean(false);
        dLedgerConfig.setFileReservedHours(24 * 365 * 10);
    }

    @Override
    public void start() {
        dLedgerServer.startup();
    }

    @Override
    public void shutdown() {
        dLedgerServer.shutdown();
    }

    @Override
    public long flush() {
        dLedgerFileStore.flush();
        return dLedgerFileList.getFlushedWhere();
    }

    @Override
    public long getMaxOffset() {
        if (dLedgerFileStore.getCommittedPos() > 0) {
            return dLedgerFileStore.getCommittedPos();
        }
        if (dLedgerFileList.getMinOffset() > 0) {
            return dLedgerFileList.getMinOffset();
        }
        return 0;
    }

    @Override
    public long getMinOffset() {
        if (!mappedFileQueue.getMappedFiles().isEmpty()) {
            return mappedFileQueue.getMinOffset();
        }
        return dLedgerFileList.getMinOffset();
    }

    @Override
    public long getConfirmOffset() {
        return this.getMaxOffset();
    }

    @Override
    public void setConfirmOffset(long phyOffset) {
        log.warn("Should not set confirm offset {} for dleger commitlog", phyOffset);
    }

    @Override
    public long remainHowManyDataToCommit() {
        return dLedgerFileList.remainHowManyDataToCommit();
    }

    @Override
    public long remainHowManyDataToFlush() {
        return dLedgerFileList.remainHowManyDataToFlush();
    }

    @Override
    public int deleteExpiredFile(
        final long expiredTime,
        final int deleteFilesInterval,
        final long intervalForcibly,
        final boolean cleanImmediately
    ) {
        if (mappedFileQueue.getMappedFiles().isEmpty()) {
            refreshConfig();
            //To prevent too much log in defaultMessageStore
            return Integer.MAX_VALUE;
        } else {
            disableDeleteDledger();
        }
        int count = super.deleteExpiredFile(expiredTime, deleteFilesInterval, intervalForcibly, cleanImmediately);
        if (count > 0 || mappedFileQueue.getMappedFiles().size() != 1) {
            return count;
        }
        //the old logic will keep the last file, here to delete it
        MappedFile mappedFile = mappedFileQueue.getLastMappedFile();
        log.info("Try to delete the last old commitlog file {}", mappedFile.getFileName());
        long liveMaxTimestamp = mappedFile.getLastModifiedTimestamp() + expiredTime;
        if (System.currentTimeMillis() >= liveMaxTimestamp || cleanImmediately) {
            while (!mappedFile.destroy(10 * 1000)) {
                DLedgerUtils.sleep(1000);
            }
            mappedFileQueue.getMappedFiles().remove(mappedFile);
        }
        return 1;
    }

    public SelectMappedBufferResult convertSbr(SelectMmapBufferResult sbr) {
        if (sbr == null) {
            return null;
        } else {
            return new DLedgerSelectMappedBufferResult(sbr);
        }

    }

    public SelectMmapBufferResult truncate(SelectMmapBufferResult sbr) {
        long committedPos = dLedgerFileStore.getCommittedPos();
        if (sbr == null || sbr.getStartOffset() == committedPos) {
            return null;
        }
        if (sbr.getStartOffset() + sbr.getSize() <= committedPos) {
            return sbr;
        } else {
            sbr.setSize((int) (committedPos - sbr.getStartOffset()));
            return sbr;
        }
    }

    @Override
    public SelectMappedBufferResult getData(final long offset) {
        if (offset < dividedCommitlogOffset) {
            return super.getData(offset);
        }
        return this.getData(offset, offset == 0);
    }

    @Override
    public SelectMappedBufferResult getData(final long offset, final boolean returnFirstOnNotFound) {
        if (offset < dividedCommitlogOffset) {
            return super.getData(offset, returnFirstOnNotFound);
        }
        if (offset >= dLedgerFileStore.getCommittedPos()) {
            return null;
        }
        int mappedFileSize = this.dLedgerServer.getdLedgerConfig().getMappedFileSizeForEntryData();
        MmapFile mappedFile = this.dLedgerFileList.findMappedFileByOffset(offset, returnFirstOnNotFound);
        if (mappedFile != null) {
            int pos = (int) (offset % mappedFileSize);
            SelectMmapBufferResult sbr = mappedFile.selectMappedBuffer(pos);
            return convertSbr(truncate(sbr));
        }

        return null;
    }

    private void recover(long maxPhyOffsetOfConsumeQueue) {
        dLedgerFileStore.load();
        if (dLedgerFileList.getMappedFiles().size() > 0) {
            dLedgerFileStore.recover();
            dividedCommitlogOffset = dLedgerFileList.getFirstMappedFile().getFileFromOffset();
            MappedFile mappedFile = this.mappedFileQueue.getLastMappedFile();
            if (mappedFile != null) {
                disableDeleteDledger();
            }
            long maxPhyOffset = dLedgerFileList.getMaxWrotePosition();
            // Clear ConsumeQueue redundant data
            if (maxPhyOffsetOfConsumeQueue >= maxPhyOffset) {
                log.warn("[TruncateCQ]maxPhyOffsetOfConsumeQueue({}) >= processOffset({}), truncate dirty logic files", maxPhyOffsetOfConsumeQueue, maxPhyOffset);
                this.defaultMessageStore.truncateDirtyLogicFiles(maxPhyOffset);
            }
            return;
        }
        //Indicate that, it is the first time to load mixed commitlog, need to recover the old commitlog
        isInrecoveringOldCommitlog = true;
        //No need the abnormal recover
        super.recoverNormally(maxPhyOffsetOfConsumeQueue);
        isInrecoveringOldCommitlog = false;
        MappedFile mappedFile = this.mappedFileQueue.getLastMappedFile();
        if (mappedFile == null) {
            return;
        }
        ByteBuffer byteBuffer = mappedFile.sliceByteBuffer();
        byteBuffer.position(mappedFile.getWrotePosition());
        boolean needWriteMagicCode = true;
        // 1 TOTAL SIZE
        byteBuffer.getInt(); //size
        int magicCode = byteBuffer.getInt();
        if (magicCode == CommitLog.BLANK_MAGIC_CODE) {
            needWriteMagicCode = false;
        } else {
            log.info("Recover old commitlog found a illegal magic code={}", magicCode);
        }
        dLedgerConfig.setEnableDiskForceClean(false);
        dividedCommitlogOffset = mappedFile.getFileFromOffset() + mappedFile.getFileSize();
        log.info("Recover old commitlog needWriteMagicCode={} pos={} file={} dividedCommitlogOffset={}", needWriteMagicCode, mappedFile.getFileFromOffset() + mappedFile.getWrotePosition(), mappedFile.getFileName(), dividedCommitlogOffset);
        if (needWriteMagicCode) {
            byteBuffer.position(mappedFile.getWrotePosition());
            byteBuffer.putInt(mappedFile.getFileSize() - mappedFile.getWrotePosition());
            byteBuffer.putInt(BLANK_MAGIC_CODE);
            mappedFile.flush(0);
        }
        mappedFile.setWrotePosition(mappedFile.getFileSize());
        mappedFile.setCommittedPosition(mappedFile.getFileSize());
        mappedFile.setFlushedPosition(mappedFile.getFileSize());
        dLedgerFileList.getLastMappedFile(dividedCommitlogOffset);
        log.info("Will set the initial commitlog offset={} for dledger", dividedCommitlogOffset);
    }

    @Override
    public void recoverNormally(long maxPhyOffsetOfConsumeQueue) {
        recover(maxPhyOffsetOfConsumeQueue);
    }

    @Override
    public void recoverAbnormally(long maxPhyOffsetOfConsumeQueue) {
        recover(maxPhyOffsetOfConsumeQueue);
    }

    @Override
    public DispatchRequest checkMessageAndReturnSize(ByteBuffer byteBuffer, final boolean checkCRC) {
        return this.checkMessageAndReturnSize(byteBuffer, checkCRC, true);
    }

    @Override
    public DispatchRequest checkMessageAndReturnSize(ByteBuffer byteBuffer, final boolean checkCRC,
        final boolean readBody) {
        if (isInrecoveringOldCommitlog) {
            return super.checkMessageAndReturnSize(byteBuffer, checkCRC, readBody);
        }
        try {
            int bodyOffset = DLedgerEntry.BODY_OFFSET;
            int pos = byteBuffer.position();
            int magic = byteBuffer.getInt();
            //In dledger, this field is size, it must be gt 0, so it could prevent collision
            int magicOld = byteBuffer.getInt();
            if (magicOld == CommitLog.BLANK_MAGIC_CODE || magicOld == CommitLog.MESSAGE_MAGIC_CODE) {
                byteBuffer.position(pos);
                return super.checkMessageAndReturnSize(byteBuffer, checkCRC, readBody);
            }
            if (magic == MmapFileList.BLANK_MAGIC_CODE) {
                return new DispatchRequest(0, true);
            }
            byteBuffer.position(pos + bodyOffset);
            DispatchRequest dispatchRequest = super.checkMessageAndReturnSize(byteBuffer, checkCRC, readBody);
            if (dispatchRequest.isSuccess()) {
                dispatchRequest.setBufferSize(dispatchRequest.getMsgSize() + bodyOffset);
            } else if (dispatchRequest.getMsgSize() > 0) {
                dispatchRequest.setBufferSize(dispatchRequest.getMsgSize() + bodyOffset);
            }
            return dispatchRequest;
        } catch (Throwable ignored) {
        }

        return new DispatchRequest(-1, false /* success */);
    }

    @Override
    public boolean resetOffset(long offset) {
        //currently, it seems resetOffset has no use
        return false;
    }

    @Override
    public long getBeginTimeInLock() {
        return beginTimeInDledgerLock;
    }

    private void setMessageInfo(MessageExtBrokerInner msg, int tranType) {
        // Set the storage time
        msg.setStoreTimestamp(System.currentTimeMillis());
        // Set the message body BODY CRC (consider the most appropriate setting
        // on the client)
        msg.setBodyCRC(UtilAll.crc32(msg.getBody()));

        //should be consistent with the old version
        if (tranType == MessageSysFlag.TRANSACTION_NOT_TYPE
            || tranType == MessageSysFlag.TRANSACTION_COMMIT_TYPE) {
            // Delay Delivery
            if (msg.getDelayTimeLevel() > 0) {
                if (msg.getDelayTimeLevel() > this.defaultMessageStore.getScheduleMessageService().getMaxDelayLevel()) {
                    msg.setDelayTimeLevel(this.defaultMessageStore.getScheduleMessageService().getMaxDelayLevel());
                }


                String topic = TopicValidator.RMQ_SYS_SCHEDULE_TOPIC;
                int queueId = ScheduleMessageService.delayLevel2QueueId(msg.getDelayTimeLevel());

                // Backup real topic, queueId
                MessageAccessor.putProperty(msg, MessageConst.PROPERTY_REAL_TOPIC, msg.getTopic());
                MessageAccessor.putProperty(msg, MessageConst.PROPERTY_REAL_QUEUE_ID, String.valueOf(msg.getQueueId()));
                msg.setPropertiesString(MessageDecoder.messageProperties2String(msg.getProperties()));

                msg.setTopic(topic);
                msg.setQueueId(queueId);
            }
        }

        InetSocketAddress bornSocketAddress = (InetSocketAddress) msg.getBornHost();
        if (bornSocketAddress.getAddress() instanceof Inet6Address) {
            msg.setBornHostV6Flag();
        }

        InetSocketAddress storeSocketAddress = (InetSocketAddress) msg.getStoreHost();
        if (storeSocketAddress.getAddress() instanceof Inet6Address) {
            msg.setStoreHostAddressV6Flag();
        }
    }

    @Override
    public CompletableFuture<PutMessageResult> asyncPutMessage(MessageExtBrokerInner msg) {

        StoreStatsService storeStatsService = this.defaultMessageStore.getStoreStatsService();

        final int tranType = MessageSysFlag.getTransactionValue(msg.getSysFlag());

~~~

**Result 5**

~~~
exit code 0, 0.2s
package org.apache.rocketmq.store.dledger;

import io.openmessaging.storage.dledger.DLedgerConfig;
import io.openmessaging.storage.dledger.DLedgerServer;
import java.io.File;
import java.net.UnknownHostException;
import java.util.Arrays;
import org.apache.rocketmq.common.BrokerConfig;
import org.apache.rocketmq.common.message.MessageDecoder;
import org.apache.rocketmq.common.message.MessageExt;
import org.apache.rocketmq.store.DefaultMessageStore;
import org.apache.rocketmq.store.GetMessageResult;
import org.apache.rocketmq.store.MessageExtBrokerInner;
import org.apache.rocketmq.store.MessageStore;
import org.apache.rocketmq.store.PutMessageResult;
import org.apache.rocketmq.store.PutMessageStatus;
import org.apache.rocketmq.store.StoreTestBase;
import org.apache.rocketmq.store.config.FlushDiskType;
import org.apache.rocketmq.store.config.MessageStoreConfig;
import org.apache.rocketmq.store.config.StorePathConfigHelper;
import org.apache.rocketmq.store.stats.BrokerStatsManager;
import org.junit.Assert;

public class MessageStoreTestBase extends StoreTestBase {

    protected DefaultMessageStore createDledgerMessageStore(String base, String group, String selfId, String peers, String leaderId, boolean createAbort, int deleteFileNum) throws Exception {
        System.setProperty("dledger.disk.ratio.check", "0.95");
        System.setProperty("dledger.disk.ratio.clean", "0.95");
        baseDirs.add(base);
        MessageStoreConfig storeConfig = new MessageStoreConfig();
        storeConfig.setMappedFileSizeCommitLog(1024 * 100);
        storeConfig.setMappedFileSizeConsumeQueue(1024);
        storeConfig.setMaxHashSlotNum(100);
        storeConfig.setMaxIndexNum(100 * 10);
        storeConfig.setStorePathRootDir(base);
        storeConfig.setStorePathCommitLog(base + File.separator + "commitlog");
        storeConfig.setFlushDiskType(FlushDiskType.ASYNC_FLUSH);

        storeConfig.setEnableDLegerCommitLog(true);
        storeConfig.setdLegerGroup(group);
        storeConfig.setdLegerPeers(peers);
        storeConfig.setdLegerSelfId(selfId);
        DefaultMessageStore defaultMessageStore = new DefaultMessageStore(storeConfig,  new BrokerStatsManager("DLedgerCommitlogTest", true), (topic, queueId, logicOffset, tagsCode, msgStoreTime, filterBitMap, properties) -> {

        }, new BrokerConfig());
        DLedgerServer dLegerServer = ((DLedgerCommitLog) defaultMessageStore.getCommitLog()).getdLedgerServer();
        if (leaderId != null) {
            dLegerServer.getdLedgerConfig().setEnableLeaderElector(false);
            if (selfId.equals(leaderId)) {
                dLegerServer.getMemberState().changeToLeader(0);
            } else {
                dLegerServer.getMemberState().changeToFollower(0, leaderId);
            }

        }
        if (createAbort) {
            String fileName = StorePathConfigHelper.getAbortFile(storeConfig.getStorePathRootDir());
            makeSureFileExists(fileName);
        }
        if (deleteFileNum > 0) {
            DLedgerConfig config = dLegerServer.getdLedgerConfig();
            if (deleteFileNum > 0) {
                File dir = new File(config.getDataStorePath());
                File[] files = dir.listFiles();
                if (files != null) {
                    Arrays.sort(files);
                    for (int i = files.length - 1; i >= 0; i--) {
                        File file = files[i];
                        file.delete();
                        if (files.length - i >= deleteFileNum) {
                            break;
                        }
                    }
                }
            }
        }
        Assert.assertTrue(defaultMessageStore.load());
        defaultMessageStore.start();
        return defaultMessageStore;
    }


    protected DefaultMessageStore createMessageStore(String base, boolean createAbort) throws Exception {
        baseDirs.add(base);
        MessageStoreConfig storeConfig = new MessageStoreConfig();
        storeConfig.setMappedFileSizeCommitLog(1024 * 100);
        storeConfig.setMappedFileSizeConsumeQueue(1024);
        storeConfig.setMaxHashSlotNum(100);
        storeConfig.setMaxIndexNum(100 * 10);
        storeConfig.setStorePathRootDir(base);
        storeConfig.setStorePathCommitLog(base + File.separator + "commitlog");
        storeConfig.setFlushDiskType(FlushDiskType.ASYNC_FLUSH);
        DefaultMessageStore defaultMessageStore = new DefaultMessageStore(storeConfig,  new BrokerStatsManager("CommitlogTest", true), (topic, queueId, logicOffset, tagsCode, msgStoreTime, filterBitMap, properties) -> {

        }, new BrokerConfig());

        if (createAbort) {
            String fileName = StorePathConfigHelper.getAbortFile(storeConfig.getStorePathRootDir());
            makeSureFileExists(fileName);
        }
        Assert.assertTrue(defaultMessageStore.load());
        defaultMessageStore.start();
        return defaultMessageStore;
    }

    protected void doPutMessages(MessageStore messageStore, String topic, int queueId, int num, long beginLogicsOffset) throws UnknownHostException {
        for (int i = 0; i < num; i++) {
            MessageExtBrokerInner msgInner = buildMessage();
            msgInner.setTopic(topic);
            msgInner.setQueueId(queueId);
            PutMessageResult putMessageResult = messageStore.putMessage(msgInner);
            Assert.assertEquals(PutMessageStatus.PUT_OK, putMessageResult.getPutMessageStatus());
            Assert.assertEquals(beginLogicsOffset + i, putMessageResult.getAppendMessageResult().getLogicsOffset());
        }
    }

    protected void doGetMessages(MessageStore messageStore, String topic, int queueId, int num, long beginLogicsOffset) {
        for (int i = 0; i < num; i++) {
            GetMessageResult getMessageResult =  messageStore.getMessage("group", topic, queueId, beginLogicsOffset + i, 3, null);
            Assert.assertNotNull(getMessageResult);
            Assert.assertTrue(!getMessageResult.getMessageBufferList().isEmpty());
            MessageExt messageExt = MessageDecoder.decode(getMessageResult.getMessageBufferList().get(0));
            Assert.assertEquals(beginLogicsOffset + i, messageExt.getQueueOffset());
            getMessageResult.release();
        }
    }

}
import java.util.Collections;
import java.util.List;

public class MultiPathMappedFileQueue extends MappedFileQueue {

    private final MessageStoreConfig config;
    private final Supplier<Set<String>> fullStorePathsSupplier;

    public MultiPathMappedFileQueue(MessageStoreConfig messageStoreConfig, int mappedFileSize,
                                    AllocateMappedFileService allocateMappedFileService,
                                    Supplier<Set<String>> fullStorePathsSupplier) {
        super(messageStoreConfig.getStorePathCommitLog(), mappedFileSize, allocateMappedFileService);
        this.config = messageStoreConfig;
        this.fullStorePathsSupplier = fullStorePathsSupplier;
    }

    private Set<String> getPaths() {
        String[] paths = config.getStorePathCommitLog().trim().split(MessageStoreConfig.MULTI_PATH_SPLITTER);
        return new HashSet<>(Arrays.asList(paths));
    }

    private Set<String> getReadonlyPaths() {
        String pathStr = config.getReadOnlyCommitLogStorePaths();
        if (StringUtils.isBlank(pathStr)) {
            return Collections.emptySet();
        }
        String[] paths = pathStr.trim().split(MessageStoreConfig.MULTI_PATH_SPLITTER);
        return new HashSet<>(Arrays.asList(paths));
    }

    @Override
    public boolean load() {
        Set<String> storePathSet = getPaths();
        storePathSet.addAll(getReadonlyPaths());

        List<File> files = new ArrayList<>();
        for (String path : storePathSet) {
            File dir = new File(path);
            File[] ls = dir.listFiles();
            if (ls != null) {
                Collections.addAll(files, ls);
            }
        }

        return doLoad(files);
    }

    @Override
    protected MappedFile tryCreateMappedFile(long createOffset) {
        long fileIdx = createOffset / this.mappedFileSize;
        Set<String> storePath = getPaths();
        Set<String> readonlyPathSet = getReadonlyPaths();
        Set<String> fullStorePaths =
                fullStorePathsSupplier == null ? Collections.emptySet() : fullStorePathsSupplier.get();


        HashSet<String> availableStorePath = new HashSet<>(storePath);
        //do not create file in readonly store path.
        availableStorePath.removeAll(readonlyPathSet);

        //do not create file is space is nearly full.
        availableStorePath.removeAll(fullStorePaths);

        //if no store path left, fall back to writable store path.
        if (availableStorePath.isEmpty()) {
            availableStorePath = new HashSet<>(storePath);
            availableStorePath.removeAll(readonlyPathSet);
        }

        String[] paths = availableStorePath.toArray(new String[]{});
        Arrays.sort(paths);
        String nextFilePath = paths[(int) (fileIdx % paths.length)] + File.separator
                + UtilAll.offset2FileName(createOffset);
        String nextNextFilePath = paths[(int) ((fileIdx + 1) % paths.length)] + File.separator
                + UtilAll.offset2FileName(createOffset + this.mappedFileSize);
        return doCreateMappedFile(nextFilePath, nextNextFilePath);
    }

    @Override
    public void destroy() {
        for (MappedFile mf : this.mappedFiles) {
            mf.destroy(1000 * 3);
        }
        this.mappedFiles.clear();
        this.flushedWhere = 0;


        Set<String> storePathSet = getPaths();
        storePathSet.addAll(getReadonlyPaths());

        for (String path : storePathSet) {
            File file = new File(path);
            if (file.isDirectory()) {
                file.delete();
            }
        }
    }
}

    private final MultiDispatch multiDispatch;
    private final FlushDiskWatcher flushDiskWatcher;

    public CommitLog(final DefaultMessageStore defaultMessageStore) {
        String storePath = defaultMessageStore.getMessageStoreConfig().getStorePathCommitLog();
        if (storePath.contains(MessageStoreConfig.MULTI_PATH_SPLITTER)) {
            this.mappedFileQueue = new MultiPathMappedFileQueue(defaultMessageStore.getMessageStoreConfig(),
                    defaultMessageStore.getMessageStoreConfig().getMappedFileSizeCommitLog(),
                    defaultMessageStore.getAllocateMappedFileService(), this::getFullStorePaths);
        } else {
            this.mappedFileQueue = new MappedFileQueue(storePath,
                    defaultMessageStore.getMessageStoreConfig().getMappedFileSizeCommitLog(),
                    defaultMessageStore.getAllocateMappedFileService());
        }

        this.defaultMessageStore = defaultMessageStore;

        if (FlushDiskType.SYNC_FLUSH == defaultMessageStore.getMessageStoreConfig().getFlushDiskType()) {
            this.flushCommitLogService = new GroupCommitService();
        } else {
            this.flushCommitLogService = new FlushRealTimeService();
        }

        this.commitLogService = new CommitRealTimeService();

        this.appendMessageCallback = new DefaultAppendMessageCallback(defaultMessageStore.getMessageStoreConfig().getMaxMessageSize());
        putMessageThreadLocal = new ThreadLocal<PutMessageThreadLocal>() {
            @Override
            protected PutMessageThreadLocal initialValue() {
                return new PutMessageThreadLocal(defaultMessageStore.getMessageStoreConfig().getMaxMessageSize());
            }
        };
        this.putMessageLock = defaultMessageStore.getMessageStoreConfig().isUseReentrantLockWhenPutMessage() ? new PutMessageReentrantLock() : new PutMessageSpinLock();

        this.multiDispatch = new MultiDispatch(defaultMessageStore, this);

        flushDiskWatcher = new FlushDiskWatcher();
    }

    public void setFullStorePaths(Set<String> fullStorePaths) {
        this.fullStorePaths = fullStorePaths;
    }

    public Set<String> getFullStorePaths() {
        return fullStorePaths;

~~~

**Result 6**

~~~
exit code 0, 0.2s
    }

    public String getRunningDataInfo() {
        return this.storeStatsService.toString();
    }

    public String getStorePathPhysic() {
        String storePathPhysic;
        if (DefaultMessageStore.this.getMessageStoreConfig().isEnableDLegerCommitLog()) {
            storePathPhysic = ((DLedgerCommitLog)DefaultMessageStore.this.getCommitLog()).getdLedgerServer().getdLedgerConfig().getDataStorePath();
        } else {
            storePathPhysic = DefaultMessageStore.this.getMessageStoreConfig().getStorePathCommitLog();
        }
        return storePathPhysic;
    }

    public String getStorePathLogic() {
        return StorePathConfigHelper.getStorePathConsumeQueue(this.messageStoreConfig.getStorePathRootDir());
    }

    @Override
    public HashMap<String, String> getRuntimeInfo() {
        HashMap<String, String> result = this.storeStatsService.getRuntimeInfo();

        {
            double minPhysicsUsedRatio = Double.MAX_VALUE;
            String commitLogStorePath = getStorePathPhysic();
            String[] paths = commitLogStorePath.trim().split(MessageStoreConfig.MULTI_PATH_SPLITTER);
            for (String clPath : paths) {
                double physicRatio = UtilAll.isPathExists(clPath) ?
                        UtilAll.getDiskPartitionSpaceUsedPercent(clPath) : -1;
                result.put(RunningStats.commitLogDiskRatio.name() + "_" + clPath, String.valueOf(physicRatio));
                minPhysicsUsedRatio = Math.min(minPhysicsUsedRatio, physicRatio);
            }
            result.put(RunningStats.commitLogDiskRatio.name(), String.valueOf(minPhysicsUsedRatio));
        }

        {
            double logicsRatio = UtilAll.getDiskPartitionSpaceUsedPercent(getStorePathLogic());
            result.put(RunningStats.consumeQueueDiskRatio.name(), String.valueOf(logicsRatio));
        }

        {
            if (this.scheduleMessageService != null) {
                this.scheduleMessageService.buildRunningStats(result);
            }
        public void dispatch(DispatchRequest request) {
            if (DefaultMessageStore.this.messageStoreConfig.isMessageIndexEnable()) {
                DefaultMessageStore.this.indexService.buildIndex(request);
            }
        }
    }

    class CleanCommitLogService {

        private final static int MAX_MANUAL_DELETE_FILE_TIMES = 20;
        private final double diskSpaceWarningLevelRatio =
            Double.parseDouble(System.getProperty("rocketmq.broker.diskSpaceWarningLevelRatio", "0.90"));

        private final double diskSpaceCleanForciblyRatio =
            Double.parseDouble(System.getProperty("rocketmq.broker.diskSpaceCleanForciblyRatio", "0.85"));
        private long lastRedeleteTimestamp = 0;

        private volatile int manualDeleteFileSeveralTimes = 0;

        private volatile boolean cleanImmediately = false;

        public void executeDeleteFilesManually() {
            this.manualDeleteFileSeveralTimes = MAX_MANUAL_DELETE_FILE_TIMES;
            DefaultMessageStore.log.info("executeDeleteFilesManually was invoked");
        }

        public void run() {
            try {
                this.deleteExpiredFiles();

                this.redeleteHangedFile();
            } catch (Throwable e) {
                DefaultMessageStore.log.warn(this.getServiceName() + " service has exception. ", e);
            }
        }

        private void deleteExpiredFiles() {
            int deleteCount = 0;
            long fileReservedTime = DefaultMessageStore.this.getMessageStoreConfig().getFileReservedTime();
            int deletePhysicFilesInterval = DefaultMessageStore.this.getMessageStoreConfig().getDeleteCommitLogFilesInterval();
            int destroyMapedFileIntervalForcibly = DefaultMessageStore.this.getMessageStoreConfig().getDestroyMapedFileIntervalForcibly();

            boolean timeup = this.isTimeToDelete();
            boolean spacefull = this.isSpaceToDelete();
            boolean manualDelete = this.manualDeleteFileSeveralTimes > 0;

            if (timeup || spacefull || manualDelete) {

                if (manualDelete)
                    this.manualDeleteFileSeveralTimes--;

                boolean cleanAtOnce = DefaultMessageStore.this.getMessageStoreConfig().isCleanFileForciblyEnable() && this.cleanImmediately;

                log.info("begin to delete before {} hours file. timeup: {} spacefull: {} manualDeleteFileSeveralTimes: {} cleanAtOnce: {}",
                    fileReservedTime,
                    timeup,
                    spacefull,
                    manualDeleteFileSeveralTimes,
                    cleanAtOnce);

                fileReservedTime *= 60 * 60 * 1000;

                deleteCount = DefaultMessageStore.this.commitLog.deleteExpiredFile(fileReservedTime, deletePhysicFilesInterval,
                    destroyMapedFileIntervalForcibly, cleanAtOnce);
                if (deleteCount > 0) {
                } else if (spacefull) {
                    log.warn("disk space will be full soon, but delete file failed.");
                }
            }
        }

        private void redeleteHangedFile() {
            int interval = DefaultMessageStore.this.getMessageStoreConfig().getRedeleteHangedFileInterval();
            long currentTimestamp = System.currentTimeMillis();
            if ((currentTimestamp - this.lastRedeleteTimestamp) > interval) {
                this.lastRedeleteTimestamp = currentTimestamp;
                int destroyMapedFileIntervalForcibly =
                    DefaultMessageStore.this.getMessageStoreConfig().getDestroyMapedFileIntervalForcibly();
                if (DefaultMessageStore.this.commitLog.retryDeleteFirstFile(destroyMapedFileIntervalForcibly)) {
                }
            }
        }

        public String getServiceName() {
            return CleanCommitLogService.class.getSimpleName();
        }

        private boolean isTimeToDelete() {
            String when = DefaultMessageStore.this.getMessageStoreConfig().getDeleteW
...[6898 characters omitted]...
/src/main/java/org/apache/rocketmq/store/DefaultMessageStore.java:828:        if (DefaultMessageStore.this.getMessageStoreConfig().isEnableDLegerCommitLog()) {
store/src/main/java/org/apache/rocketmq/store/DefaultMessageStore.java:829:            storePathPhysic = ((DLedgerCommitLog)DefaultMessageStore.this.getCommitLog()).getdLedgerServer().getdLedgerConfig().getDataStorePath();
store/src/main/java/org/apache/rocketmq/store/DefaultMessageStore.java:2088:                                    // If user open the dledger pattern or the broker is master node,
store/src/main/java/org/apache/rocketmq/store/DefaultMessageStore.java:2090:                                    if (DefaultMessageStore.this.getMessageStoreConfig().isEnableDLegerCommitLog() ||
store/src/main/java/org/apache/rocketmq/store/config/MessageStoreConfig.java:151:    private boolean enableDLegerCommitLog = false;
store/src/main/java/org/apache/rocketmq/store/config/MessageStoreConfig.java:152:    private String dLegerGroup;
store/src/main/java/org/apache/rocketmq/store/config/MessageStoreConfig.java:153:    private String dLegerPeers;
store/src/main/java/org/apache/rocketmq/store/config/MessageStoreConfig.java:154:    private String dLegerSelfId;
store/src/main/java/org/apache/rocketmq/store/config/MessageStoreConfig.java:711:    public String getdLegerGroup() {
store/src/main/java/org/apache/rocketmq/store/config/MessageStoreConfig.java:712:        return dLegerGroup;
store/src/main/java/org/apache/rocketmq/store/config/MessageStoreConfig.java:715:    public void setdLegerGroup(String dLegerGroup) {
store/src/main/java/org/apache/rocketmq/store/config/MessageStoreConfig.java:716:        this.dLegerGroup = dLegerGroup;
store/src/main/java/org/apache/rocketmq/store/config/MessageStoreConfig.java:719:    public String getdLegerPeers() {
store/src/main/java/org/apache/rocketmq/store/config/MessageStoreConfig.java:720:        return dLegerPeers;
store/src/main/java/org/apache/rocketmq/store/config/MessageStoreConfig.java:723:    public void setdLegerPeers(String dLegerPeers) {
store/src/main/java/org/apache/rocketmq/store/config/MessageStoreConfig.java:724:        this.dLegerPeers = dLegerPeers;
store/src/main/java/org/apache/rocketmq/store/config/MessageStoreConfig.java:727:    public String getdLegerSelfId() {
store/src/main/java/org/apache/rocketmq/store/config/MessageStoreConfig.java:728:        return dLegerSelfId;
store/src/main/java/org/apache/rocketmq/store/config/MessageStoreConfig.java:731:    public void setdLegerSelfId(String dLegerSelfId) {
store/src/main/java/org/apache/rocketmq/store/config/MessageStoreConfig.java:732:        this.dLegerSelfId = dLegerSelfId;
store/src/main/java/org/apache/rocketmq/store/config/MessageStoreConfig.java:735:    public boolean isEnableDLegerCommitLog() {
store/src/main/java/org/apache/rocketmq/store/config/MessageStoreConfig.java:736:        return enableDLegerCommitLog;
store/src/main/java/org/apache/rocketmq/store/config/MessageStoreConfig.java:739:    public void setEnableDLegerCommitLog(boolean enableDLegerCommitLog) {
store/src/main/java/org/apache/rocketmq/store/config/MessageStoreConfig.java:740:        this.enableDLegerCommitLog = enableDLegerCommitLog;
broker/src/main/java/org/apache/rocketmq/broker/dledger/DLedgerRoleChangeHandler.java:17:package org.apache.rocketmq.broker.dledger;
broker/src/main/java/org/apache/rocketmq/broker/dledger/DLedgerRoleChangeHandler.java:19:import io.openmessaging.storage.dledger.DLedgerLeaderElector;
broker/src/main/java/org/apache/rocketmq/broker/dledger/DLedgerRoleChangeHandler.java:20:import io.openmessaging.storage.dledger.DLedgerServer;
broker/src/main/java/org/apache/rocketmq/broker/dledger/DLedgerRoleChangeHandler.java:21:import io.openmessaging.storage.dledger.MemberState;
broker/src/main/java/org/apache/rocketmq/broker/dledger/DLedgerRoleChangeHandler.java:22:import io.openmessaging.storage.dledger.utils.DLedgerUtils;
broker/src/main/java/org/apache/rocketmq/broker/dledger/DLedgerRoleChangeHandler.java:32:import org.apache.rocketmq.store.dledger.DLedgerCommitLog;
broker/src/main/java/org/apache/rocketmq/broker/dledger/DLedgerRoleChangeHandler.java:34:public class DLedgerRoleChangeHandler implements DLedgerLeaderElector.RoleChangeHandler {
broker/src/main/java/org/apache/rocketmq/broker/dledger/DLedgerRoleChangeHandler.java:37:    private ExecutorService executorService = Executors.newSingleThreadExecutor(new ThreadFactoryImpl("DLegerRoleChangeHandler_"));
broker/src/main/java/org/apache/rocketmq/broker/dledger/DLedgerRoleChangeHandler.java:40:    private DLedgerCommitLog dLedgerCommitLog;
broker/src/main/java/org/apache/rocketmq/broker/dledger/DLedgerRoleChangeHandler.java:41:    private DLedgerServer dLegerServer;
broker/src/main/java/org/apache/rocketmq/broker/dledger/DLedgerRoleChangeHandler.java:42:    public DLedgerRoleChangeHandler(BrokerController brokerController, DefaultMessageStore messageStore) {
broker/src/main/java/org/apache/rocketmq/broker/dledger/DLedgerRoleChangeHandler.java:45:        this.dLedgerCommitLog = (DLedgerCommitLog) messageStore.getCommitLog();
broker/src/main/java/org/apache/rocketmq/broker/dledger/DLedgerRoleChangeHandler.java:46:        this.dLegerServer = dLedgerCommitLog.getdLedgerServer();
broker/src/main/java/org/apache/rocketmq/broker/dledger/DLedgerRoleChangeHandler.java:59:                                brokerController.changeToSlave(dLedgerCommitLog.getId());
broker/src/main/java/org/apache/rocketmq/broker/dledger/DLedgerRoleChangeHandler.java:63:                            brokerController.changeToSlave(dLedgerCommitLog.getId());
broker/src/main/java/org/apache/rocketmq/broker/dledger/DLedgerRoleChangeHandler.java:67:                                if (!dLegerServer.getMemberState().isLeader()) {
broker/src/main/java/org/apache/rocketmq/broker/dledger/DLedgerRoleChangeHandler.java:71:                                if (dLegerServer.getdLedgerStore().getLedgerEndIndex() == -1) {
broker/src/main/java/org/apache/rocketmq/broker/dledger/DLedgerRoleChangeHandler.java:74:                                if (dLegerServer.getdLedgerStore().getLedgerEndIndex() == dLegerServer.getdLedgerStore().getCommittedIndex()
broker/src/main/java/org/apache/rocketmq/broker/dledger/DLedgerRoleChangeHandler.java:88:                    log.info("Finish handling broker role change succ={} term={} role={} currStoreRole={} cost={}", succ, term, role, messageStore.getMessageStoreConfig().getBrokerRole(), DLedgerUtils.elapsed(start));
broker/src/main/java/org/apache/rocketmq/broker/dledger/DLedgerRoleChangeHandler.java:90:                    log.info("[MONITOR]Failed handling broker role change term={} role={} currStoreRole={} cost={}", term, role, messageStore.getMessageStoreConfig().getBrokerRole(), DLedgerUtils.elapsed(start), t);
broker/src/main/java/org/apache/rocketmq/broker/BrokerStartup.java:172:            if (messageStoreConfig.isEnableDLegerCommitLog()) {
broker/src/main/java/org/apache/rocketmq/broker/BrokerStartup.java:185:            if (brokerConfig.isIsolateLogEnable() && messageStoreConfig.isEnableDLegerCommitLog()) {
broker/src/main/java/org/apache/rocketmq/broker/BrokerStartup.java:186:                System.setProperty("brokerLogDir", brokerConfig.getBrokerName() + "_" + messageStoreConfig.getdLegerSelfId());
broker/src/main/java/org/apache/rocketmq/broker/BrokerController.java:44:import org.apache.rocketmq.broker.dledger.DLedgerRoleChangeHandler;
broker/src/main/java/org/apache/rocketmq/broker/BrokerController.java:110:import org.apache.rocketmq.store.dledger.DLedgerCommitLog;
broker/src/main/java/org/apache/rocketmq/broker/BrokerController.java:255:                if (messageStoreConfig.isEnableDLegerCommitLog()) {
broker/src/main/java/org/apache/rocketmq/broker/BrokerController.java:256:                    DLedgerRoleChangeHandler roleChangeHandler = new DLedgerRoleChangeHandler(this, (DefaultMessageStore) messageStore);
broker/src/main/java/org/apache/rocketmq/broker/BrokerController.java:257:                    ((DLedgerCommitLog)((DefaultMessageStore) messageStore).getCommitLog()).getdLedgerServer().getdLedgerLeaderElector().addRoleChangeHandler(roleChangeHandler);
broker/src/main/java/org/apache/rocketmq/broker/BrokerController.java:414:            if (!messageStoreConfig.isEnableDLegerCommitLog()) {
broker/src/main/java/org/apache/rocketmq/broker/BrokerController.java:879:        if (!messageStoreConfig.isEnableDLegerCommitLog()) {
    public SocketAddress getStoreHost() {
        return storeHost;
    }

    private String diskUtil() {
        double physicRatio = 100;
        String storePath;
        MessageStore messageStore = this.brokerController.getMessageStore();
        if (messageStore instanceof DefaultMessageStore) {
            storePath = ((DefaultMessageStore) messageStore).getStorePathPhysic();
        } else {
            storePath = this.brokerController.getMessageStoreConfig().getStorePathCommitLog();
        }
        String[] paths = storePath.trim().split(MessageStoreConfig.MULTI_PATH_SPLITTER);
        for (String storePathPhysic : paths) {
            physicRatio = Math.min(physicRatio, UtilAll.getDiskPartitionSpaceUsedPercent(storePathPhysic));
        }

        String storePathLogis =
            StorePathConfigHelper.getStorePathConsumeQueue(this.brokerController.getMessageStoreConfig().getStorePathRootDir());
        double logisRatio = UtilAll.getDiskPartitionSpaceUsedPercent(storePathLogis);

        String storePathIndex =
            StorePathConfigHelper.getStorePathIndex(this.brokerController.getMessageStoreConfig().getStorePathRootDir());
        double indexRatio = UtilAll.getDiskPartitionSpaceUsedPercent(storePathIndex);

        return String.format("CL: %5.2f CQ: %5.2f INDEX: %5.2f", physicRatio, logisRatio, indexRatio);
    }

    public void registerConsumeMessageHook(List<ConsumeMessageHook> consumeMessageHookList) {
        this.consumeMessageHookList = consumeMessageHookList;

~~~

**Result 7**

~~~
exit code 0, 0.3s
commit a9a7dfa722ab7ac10752d09f838014bca5911c01
Author: [author removed]
Date:   Wed Sep 15 22:30:26 2021 +0800

    RIP-7 Multiple Directories Storage Suppor

 .../broker/processor/SendMessageProcessor.java     |  15 ++-
 .../java/org/apache/rocketmq/store/CommitLog.java  |  26 +++-
 .../apache/rocketmq/store/DefaultMessageStore.java |  55 ++++++--
 .../org/apache/rocketmq/store/MappedFileQueue.java | 113 +++++++++--------
 .../rocketmq/store/MultiPathMappedFileQueue.java   | 128 +++++++++++++++++++
 .../rocketmq/store/config/MessageStoreConfig.java  |  16 +++
 .../store/MultiPathMappedFileQueueTest.java        | 140 +++++++++++++++++++++
 7 files changed, 428 insertions(+), 65 deletions(-)
docs/en/msg_trace/user_guide.md:25:storePathCommitLog=/data/rocketmq/commitlog-a-m
docs/en/Operations_Broker.md:17:| storePathCommitLog                      | $HOME/store/commitlog/                              | file path for commit log                                                 |
docs/en/dledger/deploy_guide.md:33:storePathCommitLog=/tmp/rmqstore/node00/commitlog
docs/en/acl/Operations_ACL.md:46:storePathCommitLog=/data/rocketmq/commitlog-a-m
docs/en/best_practice.md:103:| storePathCommitLog                      | $HOME/store/commitlog/                              | file path for commit log                                                 |
docs/en/Operations_Trace.md:27:storePathCommitLog=/data/rocketmq/commitlog-a-m
docs/cn/msg_trace/user_guide.md:25:storePathCommitLog=/data/rocketmq/commitlog-a-m
docs/cn/dledger/deploy_guide.md:33:storePathCommitLog=/tmp/rmqstore/node00/commitlog
docs/cn/acl/user_guide.md:47:storePathCommitLog=/data/rocketmq/commitlog-a-m
docs/cn/best_practice.md:190:| storePathCommitLog                      | $HOME/store/commitlog/                              | 存储 commit log 的路径                                                |
distribution/conf/dledger/broker-n1.conf:21:storePathCommitLog=/tmp/rmqstore/node01/commitlog
distribution/conf/dledger/broker-n2.conf:21:storePathCommitLog=/tmp/rmqstore/node02/commitlog
distribution/conf/dledger/broker-n0.conf:21:storePathCommitLog=/tmp/rmqstore/node00/commitlog
docs/en/dledger/deploy_guide.md:19:| enableDLegerCommitLog | whether enable DLedger  | true |
docs/en/dledger/deploy_guide.md:20:| dLegerGroup | DLedger Raft Group's name, advising maintain consistent to brokerName | RaftNode00 |
docs/en/dledger/deploy_guide.md:21:| dLegerPeers | DLedger Group's nodes port infos, each node's configuration stay consistent in the same group. | n0-127.0.0.1:40911;n1-127.0.0.1:40912;n2-127.0.0.1:40913 |
docs/en/dledger/deploy_guide.md:22:| dLegerSelfId | node id, must belongs to dLegerPeers; each node is unique in the same group. | n0 |
docs/en/dledger/deploy_guide.md:32:storePathRootDir=/tmp/rmqstore/node00
docs/en/dledger/deploy_guide.md:33:storePathCommitLog=/tmp/rmqstore/node00/commitlog
docs/en/dledger/deploy_guide.md:34:enableDLegerCommitLog=true
docs/en/dledger/deploy_guide.md:35:dLegerGroup=RaftNode00
docs/en/dledger/deploy_guide.md:36:dLegerPeers=n0-127.0.0.1:40911;n1-127.0.0.1:40912;n2-127.0.0.1:40913
docs/en/dledger/deploy_guide.md:38:dLegerSelfId=n0
docs/en/dledger/quick_start.md:25:`git checkout -b store_with_dledger origin/store_with_dledger`
docs/en/dledger/quick_start.md:53:Quick deployment, default configuration is in directory conf/dledger，default storage path is /tmp/rmqstore.
docs/cn/dledger/deploy_guide.md:19:| enableDLegerCommitLog | 是否启动 DLedger  | true |
docs/cn/dledger/deploy_guide.md:20:| dLegerGroup | DLedger Raft Group的名字，建议和 brokerName 保持一致 | RaftNode00 |
docs/cn/dledger/deploy_guide.md:21:| dLegerPeers | DLedger Group 内各节点的端口信息，同一个 Group 内的各个节点配置必须要保证一致 | n0-127.0.0.1:40911;n1-127.0.0.1:40912;n2-127.0.0.1:40913 |
docs/cn/dledger/deploy_guide.md:22:| dLegerSelfId | 节点 id, 必须属于 dLegerPeers 中的一个；同 Group 内各个节点要唯一 | n0 |
docs/cn/dledger/deploy_guide.md:32:storePathRootDir=/tmp/rmqstore/node00
docs/cn/dledger/deploy_guide.md:33:storePathCommitLog=/tmp/rmqstore/node00/commitlog
docs/cn/dledger/deploy_guide.md:34:enableDLegerCommitLog=true
docs/cn/dledger/deploy_guide.md:35:dLegerGroup=RaftNode00
docs/cn/dledger/deploy_guide.md:36:dLegerPeers=n0-127.0.0.1:40911;n1-127.0.0.1:40912;n2-127.0.0.1:40913
docs/cn/dledger/deploy_guide.md:38:dLegerSelfId=n0
docs/cn/dledger/quick_start.md:25:`git checkout -b store_with_dledger origin/store_with_dledger`
docs/cn/dledger/quick_start.md:53:快速部署，默认配置在 conf/dledger 里面，默认的存储路径在 /tmp/rmqstore。
rocketmq-acl
rocketmq-all
rocketmq-broker
rocketmq-client
rocketmq-common
rocketmq-distribution
rocketmq-example
rocketmq-filter
rocketmq-logging
rocketmq-namesrv
rocketmq-openmessaging
rocketmq-remoting
rocketmq-srvutil
rocketmq-store
rocketmq-test
rocketmq-tools

~~~

#### 8. bash

~~~
cd /testbed; J=~/.m2/repository/io/openmessaging/storage/dledger/0.2.4/dledger-0.2.4.jar; P=io.openmessaging.storage.dledger; ls ~/.m2/repository -R 2>/dev/null | grep -i "cfr\|fernflower\|procyon"; f() { javap -p -c -cp $J $P.$1 | awk "/$2/{p=1} p{print} p&&/^\$/{p=0}" | grep -v "aload\|^\$"; }; f DLedgerConfig 'getDefaultPath\(|DataStorePath\(|static \{\}|DataStoreDirs\(|getDiskFullRatio\(|getDiskSpaceRatioTo|public io.openmessaging.storage.dledger.DLedgerConfig\(\)'; echo =======; f store.file.DLedgerMmapFileStore 'DLedgerMmapFileStore\(io'; echo =====; f 'store.file.DLedgerMmapFileStore\$CleanSpaceService' 'doWork|isNeed|private|CleanSpaceService\('; echo ====; f store.file.MultiPathMmapFileList 'getPaths|getReadonly|load\(|tryCreate'
~~~

#### 9. bash

~~~
cd /testbed; sed -n 1745,1880p store/src/main/java/org/apache/rocketmq/store/DefaultMessageStore.java; grep -n "FullStorePaths\|fullStorePaths" -r store/src broker/src; git log --oneline -S'0.2.4' -- store/pom.xml; sed -n 25,65p store/src/main/java/org/apache/rocketmq/store/config/MessageStoreConfig.java; sed -n 298,315p store/src/main/java/org/apache/rocketmq/store/config/MessageStoreConfig.java; sed -n 695,712p store/src/main/java/org/apache/rocketmq/store/config/MessageStoreConfig.java
~~~

#### 10. bash

~~~
cd /testbed; sed -n 10,45p docs/en/dledger/deploy_guide.md; echo; sed -n 10,45p docs/cn/dledger/deploy_guide.md; cat store/src/test/java/org/apache/rocketmq/store/dledger/MixCommitlogTest.java | sed -n 30,200p; ls store/src/test/java/org/apache/rocketmq/store store/src/test/java/org/apache/rocketmq/store/config; cat store/BUILD.bazel 2>/dev/null; sed -n 95,103p docs/en/best_practice.md; ls store/target | head
~~~

**Result 8**

~~~
exit code 0, 5.2s
  public io.openmessaging.storage.dledger.DLedgerConfig();
    Code:
       1: invokespecial #1                  // Method java/lang/Object."<init>":()V
       5: ldc           #2                  // String default
       7: putfield      #3                  // Field group:Ljava/lang/String;
      11: ldc           #4                  // String n0
      13: putfield      #5                  // Field selfId:Ljava/lang/String;
      17: ldc           #6                  // String n0-localhost:20911
      19: putfield      #7                  // Field peers:Ljava/lang/String;
      23: new           #8                  // class java/lang/StringBuilder
      26: dup
      27: invokespecial #9                  // Method java/lang/StringBuilder."<init>":()V
      30: getstatic     #10                 // Field java/io/File.separator:Ljava/lang/String;
      33: invokevirtual #11                 // Method java/lang/StringBuilder.append:(Ljava/lang/String;)Ljava/lang/StringBuilder;
      36: ldc           #12                 // String tmp
      38: invokevirtual #11                 // Method java/lang/StringBuilder.append:(Ljava/lang/String;)Ljava/lang/StringBuilder;
      41: getstatic     #10                 // Field java/io/File.separator:Ljava/lang/String;
      44: invokevirtual #11                 // Method java/lang/StringBuilder.append:(Ljava/lang/String;)Ljava/lang/StringBuilder;
      47: ldc           #13                 // String dledgerstore
      49: invokevirtual #11                 // Method java/lang/StringBuilder.append:(Ljava/lang/String;)Ljava/lang/StringBuilder;
      52: invokevirtual #14                 // Method java/lang/StringBuilder.toString:()Ljava/lang/String;
      55: putfield      #15                 // Field storeBaseDir:Ljava/lang/String;
      59: aconst_null
      60: putfield      #16                 // Field readOnlyDataStoreDirs:Ljava/lang/String;
      64: ldc           #17                 // int 314572800
      66: putfield      #18                 // Field peerPushThrottlePoint:I
      70: ldc           #19                 // int 20971520
      72: putfield      #20                 // Field peerPushQuota:I
      76: ldc           #22                 // String FILE
      78: putfield      #23                 // Field storeType:Ljava/lang/String;
      82: sipush        10000
      85: putfield      #24                 // Field maxPendingRequestsNum:I
      89: sipush        2500
      92: putfield      #25                 // Field maxWaitAckTimeMs:I
      96: sipush        1000
      99: putfield      #26                 // Field maxPushTimeOutMs:I
     103: iconst_1
     104: putfield      #27                 // Field enableLeaderElector:Z
     108: sipush        2000
     111: putfield      #28                 // Field heartBeatTimeIntervalMs:I
     115: iconst_3
     116: putfield      #29                 // Field maxHeartBeatLeak:I
     120: sipush        300
     123: putfield      #30                 // Field minVoteIntervalMs:I
     127: sipush        1000
     130: putfield      #31                 // Field maxVoteIntervalMs:I
     134: bipush        72
     136: putfield      #32                 // Field fileReservedHours:I
     140: ldc           #33                 // String 04
     142: putfield      #34                 // Field deleteWhen:Ljava/lang/String;
     146: ldc           #35                 // String dledger.disk.ratio.check
     148: ldc           #36                 // String 0.70
     150: invokestatic  #37                 // Method java/lang/System.getProperty:(Ljava/lang/String;Ljava/lang/String;)Ljava/lang/String;
     153: invokestatic  #38                 // Method java/lang/Float.parseFloat:(Ljava/lang/String;)F
     156: putfield      #39                 // Field diskSpaceRatioToCheckExpired:F
     160: ldc           #40                 // String dledger.disk.ratio.clean
     162: ldc           #41                 // String 0.85
     164: invokestatic  #37                 // Method java/lang/System.getProperty:(Ljava/lang/String;Ljava/lang/String;)Ljava/lang/String;
     167: invokestatic  #38                 // Method java/lang/Float.parseFloat:(Ljava/lang/String;)F
     170: putfield      #42                 // Field diskSpaceRatioToForceClean:F
     174: iconst_1
     175: putfield      #43                 // Field enableDiskForceClean:Z
     179: ldc2_w        #44                 // long 10l
     182: putfield      #46                 // Field flushFileInterval:J
     186: ldc2_w        #47                 // long 3000l
     189: putfield      #49                 // Field checkPointInterval:J
     193: ldc           #50                 // int 1073741824
     195: putfield      #51                 // Field mappedFileSizeForEntryData:I
     199: ldc           #53                 // int 167772160
     201: putfield      #54                 // Field mappedFileSizeForEntryIndex:I
     205: iconst_1
     206: putfield      #55                 // Field enablePushToFollower:Z
     210: ldc2_w        #56                 // long 1000l
     213: putfield      #58                 // Field maxLeadershipTransferWaitIndex:J
     217: bipush        30
     219: putfield      #59                 // Field minTakeLeadershipVoteIntervalMs:I
     223: bipush        100
     225: putfield      #60                 // Field maxTakeLeadershipVoteIntervalMs:I
     229: iconst_0
     230: putfield      #61                 // Field isEnableBatchPush:Z
     234: sipush        4096
     237: putfield      #62                 // Field maxBatchPushSize:I
     241: ldc2_w        #56                 // long 1000l
     244: putfield      #63                 // Field leadershipTransferWaitTimeout:J
     247: return
  public java.lang.String getDefaultPath();
    Code:
       0: new           #8                  // class java/lang/StringBuilder
       3: dup
       4: invokespecial #9                  // Method java/lang/StringBuilder."<init>":()V
       8
...[10093 characters omitted]...
ger;
     207: invokespecial #45                 // Method io/openmessaging/storage/dledger/store/file/DLedgerMmapFileStore$FlushDataService."<init>":(Lio/openmessaging/storage/dledger/store/file/DLedgerMmapFileStore;Ljava/lang/String;Lorg/slf4j/Logger;)V
     210: putfield      #46                 // Field flushDataService:Lio/openmessaging/storage/dledger/store/file/DLedgerMmapFileStore$FlushDataService;
     214: new           #47                 // class io/openmessaging/storage/dledger/store/file/DLedgerMmapFileStore$CleanSpaceService
     217: dup
     219: ldc           #48                 // String DLedgerCleanSpaceService
     221: getstatic     #44                 // Field logger:Lorg/slf4j/Logger;
     224: invokespecial #49                 // Method io/openmessaging/storage/dledger/store/file/DLedgerMmapFileStore$CleanSpaceService."<init>":(Lio/openmessaging/storage/dledger/store/file/DLedgerMmapFileStore;Ljava/lang/String;Lorg/slf4j/Logger;)V
     227: putfield      #50                 // Field cleanSpaceService:Lio/openmessaging/storage/dledger/store/file/DLedgerMmapFileStore$CleanSpaceService;
     230: return
=====
Error: class not found: io.openmessaging.storage.dledger.store.file.DLedgerMmapFileStore\$CleanSpaceService
====
  private java.util.Set<java.lang.String> getPaths();
    Code:
       1: getfield      #3                  // Field config:Lio/openmessaging/storage/dledger/DLedgerConfig;
       4: invokevirtual #1                  // Method io/openmessaging/storage/dledger/DLedgerConfig.getDataStorePath:()Ljava/lang/String;
       7: invokevirtual #5                  // Method java/lang/String.trim:()Ljava/lang/String;
      10: getstatic     #6                  // Field io/openmessaging/storage/dledger/DLedgerConfig.MULTI_PATH_SPLITTER:Ljava/lang/String;
      13: invokevirtual #7                  // Method java/lang/String.split:(Ljava/lang/String;)[Ljava/lang/String;
      16: astore_1
      17: new           #8                  // class java/util/HashSet
      20: dup
      22: invokestatic  #9                  // Method java/util/Arrays.asList:([Ljava/lang/Object;)Ljava/util/List;
      25: invokespecial #10                 // Method java/util/HashSet."<init>":(Ljava/util/Collection;)V
      28: areturn
  private java.util.Set<java.lang.String> getReadonlyPaths();
    Code:
       1: getfield      #3                  // Field config:Lio/openmessaging/storage/dledger/DLedgerConfig;
       4: invokevirtual #11                 // Method io/openmessaging/storage/dledger/DLedgerConfig.getReadOnlyDataStoreDirs:()Ljava/lang/String;
       7: astore_1
       9: invokestatic  #12                 // Method io/netty/util/internal/StringUtil.isNullOrEmpty:(Ljava/lang/String;)Z
      12: ifeq          19
      15: invokestatic  #13                 // Method java/util/Collections.emptySet:()Ljava/util/Set;
      18: areturn
      20: invokevirtual #5                  // Method java/lang/String.trim:()Ljava/lang/String;
      23: getstatic     #6                  // Field io/openmessaging/storage/dledger/DLedgerConfig.MULTI_PATH_SPLITTER:Ljava/lang/String;
      26: invokevirtual #7                  // Method java/lang/String.split:(Ljava/lang/String;)[Ljava/lang/String;
      29: astore_2
      30: new           #8                  // class java/util/HashSet
      33: dup
      35: invokestatic  #9                  // Method java/util/Arrays.asList:([Ljava/lang/Object;)Ljava/util/List;
      38: invokespecial #10                 // Method java/util/HashSet."<init>":(Ljava/util/Collection;)V
      41: areturn
  public boolean load();
    Code:
       1: invokespecial #14                 // Method getPaths:()Ljava/util/Set;
       4: astore_1
       7: invokespecial #15                 // Method getReadonlyPaths:()Ljava/util/Set;
      10: invokeinterface #16,  2           // InterfaceMethod java/util/Set.addAll:(Ljava/util/Collection;)Z
      15: pop
      16: new           #17                 // class java/util/ArrayList
      19: dup
      20: invokespecial #18                 // Method java/util/ArrayList."<init>":()V
      23: astore_2
      25: invokeinterface #19,  1           // InterfaceMethod java/util/Set.iterator:()Ljava/util/Iterator;
      30: astore_3
      32: invokeinterface #20,  1           // InterfaceMethod java/util/Iterator.hasNext:()Z
      37: ifeq          84
      41: invokeinterface #21,  1           // InterfaceMethod java/util/Iterator.next:()Ljava/lang/Object;
      46: checkcast     #22                 // class java/lang/String
      49: astore        4
      51: new           #23                 // class java/io/File
      54: dup
      57: invokespecial #24                 // Method java/io/File."<init>":(Ljava/lang/String;)V
      60: astore        5
      64: invokevirtual #25                 // Method java/io/File.listFiles:()[Ljava/io/File;
      67: astore        6
      71: ifnull        81
      77: invokestatic  #26                 // Method java/util/Collections.addAll:(Ljava/util/Collection;[Ljava/lang/Object;)Z
      80: pop
      81: goto          31
      86: invokevirtual #27                 // Method doLoad:(Ljava/util/List;)Z
      89: ireturn
  protected io.openmessaging.storage.dledger.store.file.MmapFile tryCreateMappedFile(long);
    Code:
       0: lload_1
       2: invokevirtual #28                 // Method getMappedFileSize:()I
       5: i2l
       6: ldiv
       7: lstore_3
       9: invokespecial #14                 // Method getPaths:()Ljava/util/Set;
      12: astore        5
      15: invokespecial #15                 // Method getReadonlyPaths:()Ljava/util/Set;
      18: astore        6
      21: getfield      #4                  // Field fullStorePathsSupplier:Ljava/util/function/Supplier;
      24: ifnonnull     33
      27: invokestatic  #13                 // Method java/util/Collections.emptySet:()Ljava/util/Set;
      30: goto          45
      34: getfield      #4                  // Field fullStorePathsSupplier:Ljava/util/function/Supplier;
      37: invokeinterface #29,  1           // InterfaceMethod java/util/function/Supplier.get:()Ljava/lang/Object;
      42: checkcast     #30                 // class java/util/Set
      45: astore        7
      47: new           #8                  // class java/util/HashSet
      50: dup
      53: invokespecial #10                 // Method java/util/HashSet."<init>":(Ljava/util/Collection;)V
      56: astore        8
      62: invokevirtual #31                 // Method java/util/HashSet.removeAll:(Ljava/util/Collection;)Z
      65: pop
      70: invokevirtual #31                 // Method java/util/HashSet.removeAll:(Ljava/util/Collection;)Z
      73: pop
      76: invokevirtual #32                 // Method java/util/HashSet.isEmpty:()Z
      79: ifeq          101
      82: new           #8                  // class java/util/HashSet
      85: dup
      88: invokespecial #10                 // Method java/util/HashSet."<init>":(Ljava/util/Collection;)V
      91: astore        8
      97: invokevirtual #31                 // Method java/util/HashSet.removeAll:(Ljava/util/Collection;)Z
     100: pop
     103: iconst_0
     104: anewarray     #22                 // class java/lang/String
     107: invokevirtual #33                 // Method java/util/HashSet.toArray:([Ljava/lang/Object;)[Ljava/lang/Object;
     110: checkcast     #34                 // class "[Ljava/lang/String;"
     113: astore        9
     117: invokestatic  #35                 // Method java/util/Arrays.sort:([Ljava/lang/Object;)V
     120: new           #36                 // class java/lang/StringBuilder
     123: dup
     124: invokespecial #37                 // Method java/lang/StringBuilder."<init>":()V
     129: lload_3
     132: arraylength
     133: i2l
     134: lrem
     135: l2i
     137: invokevirtual #38                 // Method java/lang/StringBuilder.append:(Ljava/lang/String;)Ljava/lang/StringBuilder;
     140: getstatic     #39                 // Field java/io/File.separator:Ljava/lang/String;
     143: invokevirtual #38                 // Method java/lang/StringBuilder.append:(Ljava/lang/String;)Ljava/lang/StringBuilder;
     146: lload_1
     147: invokestatic  #40                 // Method io/openmessaging/storage/dledger/utils/DLedgerUtils.offset2FileName:(J)Ljava/lang/String;
     150: invokevirtual #38                 // Method java/lang/StringBuilder.append:(Ljava/lang/String;)Ljava/lang/StringBuilder;
     153: invokevirtual #41                 // Method java/lang/StringBuilder.toString:()Ljava/lang/String;
     156: astore        10
     161: invokevirtual #42                 // Method doCreateMappedFile:(Ljava/lang/String;)Lio/openmessaging/storage/dledger/store/file/MmapFile;
     164: areturn
      57: invokespecial #14                 // Method getPaths:()Ljava/util/Set;
      60: astore_1
      63: invokespecial #15                 // Method getReadonlyPaths:()Ljava/util/Set;
      66: invokeinterface #16,  2           // InterfaceMethod java/util/Set.addAll:(Ljava/util/Collection;)Z
      71: pop
      73: invokeinterface #19,  1           // InterfaceMethod java/util/Set.iterator:()Ljava/util/Iterator;
      78: astore_2
      80: invokeinterface #20,  1           // InterfaceMethod java/util/Iterator.hasNext:()Z
      85: ifeq          125
      89: invokeinterface #21,  1           // InterfaceMethod java/util/Iterator.next:()Ljava/lang/Object;
      94: checkcast     #22                 // class java/lang/String
      97: astore_3
      98: new           #23                 // class java/io/File
     101: dup
     103: invokespecial #24                 // Method java/io/File."<init>":(Ljava/lang/String;)V
     106: astore        4
     110: invokevirtual #51                 // Method java/io/File.isDirectory:()Z
     113: ifeq          122
     118: invokevirtual #52                 // Method java/io/File.delete:()Z
     121: pop
     122: goto          79
     125: return
}

~~~

**Result 9**

~~~
exit code 0, 0.4s
        }

        private boolean isTimeToDelete() {
            String when = DefaultMessageStore.this.getMessageStoreConfig().getDeleteWhen();
            if (UtilAll.isItTimeToDo(when)) {
                DefaultMessageStore.log.info("it's time to reclaim disk space, " + when);
                return true;
            }

            return false;
        }

        private boolean isSpaceToDelete() {
            double ratio = DefaultMessageStore.this.getMessageStoreConfig().getDiskMaxUsedSpaceRatio() / 100.0;

            cleanImmediately = false;

            {
                String commitLogStorePath = DefaultMessageStore.this.getStorePathPhysic();
                String[] storePaths = commitLogStorePath.trim().split(MessageStoreConfig.MULTI_PATH_SPLITTER);
                Set<String> fullStorePath = new HashSet<>();
                double minPhysicRatio = 100;
                String minStorePath = null;
                for (String storePathPhysic : storePaths) {
                    double physicRatio = UtilAll.getDiskPartitionSpaceUsedPercent(storePathPhysic);
                    if (minPhysicRatio > physicRatio) {
                        minPhysicRatio =  physicRatio;
                        minStorePath = storePathPhysic;
                    }
                    if (physicRatio > diskSpaceCleanForciblyRatio) {
                        fullStorePath.add(storePathPhysic);
                    }
                }
                DefaultMessageStore.this.commitLog.setFullStorePaths(fullStorePath);
                if (minPhysicRatio > diskSpaceWarningLevelRatio) {
                    boolean diskok = DefaultMessageStore.this.runningFlags.getAndMakeDiskFull();
                    if (diskok) {
                        DefaultMessageStore.log.error("physic disk maybe full soon " + minPhysicRatio +
                                ", so mark disk full, storePathPhysic=" + minStorePath);
                    }

                    cleanImmediately = true;
                } else if (minPhysicRatio > diskSpaceCleanForciblyRatio) {
                    cleanImmediately = true;
                } else {
                    boolean diskok = DefaultMessageStore.this.runningFlags.getAndMakeDiskOK();
                    if (!diskok) {
                        DefaultMessageStore.log.info("physic disk space OK " + minPhysicRatio +
                                ", so mark disk ok, storePathPhysic=" + minStorePath);
                    }
                }

                if (minPhysicRatio < 0 || minPhysicRatio > ratio) {
                    DefaultMessageStore.log.info("physic disk maybe full soon, so reclaim space, "
                            + minPhysicRatio + ", storePathPhysic=" + minStorePath);
                    return true;
                }
            }

            {
                String storePathLogics = DefaultMessageStore.this.getStorePathLogic();
                double logicsRatio = UtilAll.getDiskPartitionSpaceUsedPercent(storePathLogics);
                if (logicsRatio > diskSpaceWarningLevelRatio) {
                    boolean diskok = DefaultMessageStore.this.runningFlags.getAndMakeDiskFull();
                    if (diskok) {
                        DefaultMessageStore.log.error("logics disk maybe full soon " + logicsRatio + ", so mark disk full");
                    }

                    cleanImmediately = true;
                } else if (logicsRatio > diskSpaceCleanForciblyRatio) {
                    cleanImmediately = true;
                } else {
                    boolean diskok = DefaultMessageStore.this.runningFlags.getAndMakeDiskOK();
                    if (!diskok) {
                        DefaultMessageStore.log.info("logics disk space OK " + logicsRatio + ", so mark disk ok");
                    }
                }

                if (logicsRatio < 0 || logicsRatio > ratio) {
                    DefaultMessageStore.log.info("logics disk maybe full soon, so reclaim space, " + logicsRatio);
                    return true;
                }
            }

            return false;
        }

        public int getManualDeleteFileSeveralTimes() {
            return manualDeleteFileSeveralTimes;
        }

        public void setManualDeleteFileSeveralTimes(int manualDeleteFileSeveralTimes) {
            this.manualDeleteFileSeveralTimes = manualDeleteFileSeveralTimes;
        }

        public double calcStorePathPhysicRatio() {
            Set<String> fullStorePath = new HashSet<>();
            String storePath = getStorePathPhysic();
            String[] paths = storePath.trim().split(MessageStoreConfig.MULTI_PATH_SPLITTER);
            double minPhysicRatio = 100;
            for (String path : paths) {
                double physicRatio = UtilAll.isPathExists(path) ?
                        UtilAll.getDiskPartitionSpaceUsedPercent(path) : -1;
                minPhysicRatio = Math.min(minPhysicRatio, physicRatio);
                if (physicRatio > diskSpaceCleanForciblyRatio) {
                    fullStorePath.add(path);
                }
            }
            DefaultMessageStore.this.commitLog.setFullStorePaths(fullStorePath);
            return minPhysicRatio;

        }

        public boolean isSpaceFull() {
            double physicRatio = calcStorePathPhysicRatio();
            double ratio = DefaultMessageStore.this.getMessageStoreConfig().getDiskMaxUsedSpaceRatio() / 100.0;
            if (physicRatio > ratio) {
                DefaultMessageStore.log.info("physic disk of commitLog used: " + physicRatio);
            }
            if (physicRatio > this.diskSpaceWarningLevelRatio) {
                boolean diskok = DefaultMessageStore.this.runningFlags.getAndMakeDiskFull();
                if (diskok) {
                    DefaultMessageStore.log.error("physic disk of commitLog maybe full soon, used " + physicRatio + ", so mark disk full");
                }

                return true;
            } else {
                boolean diskok = DefaultMessageStore.this.runningFlags.getAndMakeDiskOK();

                if (!diskok) {
                    DefaultMessageStore.log.info("physic disk space of commitLog OK " + physicRatio + ", so mark disk ok");
                }

                return false;
            }
        }
store/src/main/java/org/apache/rocketmq/store/MultiPathMappedFileQueue.java:36:    private final Supplier<Set<String>> fullStorePathsSupplier;
store/src/main/java/org/apache/rocketmq/store/MultiPathMappedFileQueue.java:40:                                    Supplier<Set<String>> fullStorePathsSupplier) {
store/src/main/java/org/apache/rocketmq/store/MultiPathMappedFileQueue.java:43:        this.fullStorePathsSupplier = fullStorePathsSupplier;
store/src/main/java/org/apache/rocketmq/store/MultiPathMappedFileQueue.java:82:        Set<String> fullStorePaths =
store/src/main/java/org/apache/rocketmq/store/MultiPathMappedFileQueue.java:83:                fullStorePathsSupplier == null ? Collections.emptySet() : fullStorePathsSupplier.get();
store/src/main/java/org/apache/rocketmq/store/MultiPathMappedFileQueue.java:91:        availableStorePath.removeAll(fullStorePaths);
store/src/main/java/org/apache/rocketmq/store/DefaultMessageStore.java:1778:                DefaultMessageStore.this.commitLog.setFullStorePaths(fullStorePath);
store/src/main/java/org/apache/rocketmq/store/DefaultMessageStore.java:1853:            DefaultMessageStore.this.commitLog.setFullStorePaths(fullStorePath);
store/src/main/java/org/apache/rocketmq/store/CommitLog.java:79:    private volatile Set<String> fullStorePaths = Collections.emptySet();
store/src/main/java/org/apache/rocketmq/store/CommitLog.java:89:                    defaultMessageStore.getAllocateMappedFileService(), this::getFullStorePaths);
store/src/main/java/org/apache/rocketmq/store/CommitLog.java:120:    public void setFullStorePaths(Set<String> fullStorePaths) {
store/src/main/java/org/apache/rocketmq/store/CommitLog.java:121:        this.fullStorePaths = fullStorePaths;
store/src/main/java/org/apache/rocketmq/store/CommitLog.java:124:    public Set<String> getFullStorePaths() {
store/src/main/java/org/apache/rocketmq/store/CommitLog.java:125:        return fullStorePaths;
e7c87fa1 [ISSUE #4110] Update dledger version to 0.2.4 (#4111)

    public static final String MULTI_PATH_SPLITTER = System.getProperty("rocketmq.broker.multiPathSplitter", ",");

    //The root directory in which the log data is kept
    @ImportantField
    private String storePathRootDir = System.getProperty("user.home") + File.separator + "store";

    //The directory in which the commitlog is kept
    @ImportantField
    private String storePathCommitLog = null;

    private String readOnlyCommitLogStorePaths = null;

    // CommitLog file size,default is 1G
    private int mappedFileSizeCommitLog = 1024 * 1024 * 1024;
    // ConsumeQueue file size,default is 30W
    private int mappedFileSizeConsumeQueue = 300000 * ConsumeQueue.CQ_STORE_UNIT_SIZE;
    // enable consume queue ext
    private boolean enableConsumeQueueExt = false;
    // ConsumeQueue extend file size, 48M
    private int mappedFileSizeConsumeQueueExt = 48 * 1024 * 1024;
    // Bit count of filter bit map.
    // this will be set by pipe of calculate filter bit map.
    private int bitMapLengthConsumeQueueExt = 64;

    // CommitLog flush interval
    // flush data to disk
    @ImportantField
    private int flushIntervalCommitLog = 500;

    // Only used if TransientStorePool enabled
    // flush data to FileChannel
    @ImportantField
    private int commitIntervalCommitLog = 200;

    /**
     * introduced since 4.0.x. Determine whether to use mutex reentrantLock when putting message.<br/>
     */
    private boolean useReentrantLockWhenPutMessage = true;

    // Whether schedule flush
    }

    public void setCheckCRCOnRecover(boolean checkCRCOnRecover) {
        this.checkCRCOnRecover = checkCRCOnRecover;
    }

    public String getStorePathCommitLog() {
        if (storePathCommitLog == null) {
            return storePathRootDir + File.separator + "commitlog";
        }
        return storePathCommitLog;
    }

    public void setStorePathCommitLog(String storePathCommitLog) {
        this.storePathCommitLog = storePathCommitLog;
    }

    public String getDeleteWhen() {

    public int getCommitCommitLogThoroughInterval() {
        return commitCommitLogThoroughInterval;
    }

    public void setCommitCommitLogThoroughInterval(final int commitCommitLogThoroughInterval) {
        this.commitCommitLogThoroughInterval = commitCommitLogThoroughInterval;
    }

    public String getReadOnlyCommitLogStorePaths() {
        return readOnlyCommitLogStorePaths;
    }

    public void setReadOnlyCommitLogStorePaths(String readOnlyCommitLogStorePaths) {
        this.readOnlyCommitLogStorePaths = readOnlyCommitLogStorePaths;
    }
    public String getdLegerGroup() {
        return dLegerGroup;

~~~

**Result 10**

~~~
exit code 0, 0.3s
## 1. New cluster deployment

#### 1.1 Write the configuration
each RocketMQ-on-DLedger Group needs at least 3 machines.(assuming 3 in this document)
write 3 configuration files, advising refer to the directory of conf/dledger 's example configuration file.
key configuration items：

| name | meaning | example |
| --- | --- | --- |
| enableDLegerCommitLog | whether enable DLedger  | true |
| dLegerGroup | DLedger Raft Group's name, advising maintain consistent to brokerName | RaftNode00 |
| dLegerPeers | DLedger Group's nodes port infos, each node's configuration stay consistent in the same group. | n0-127.0.0.1:40911;n1-127.0.0.1:40912;n2-127.0.0.1:40913 |
| dLegerSelfId | node id, must belongs to dLegerPeers; each node is unique in the same group. | n0 |
| sendMessageThreadPoolNums | the count of sending thread, advising set equal to the cpu cores. | 16 |

the following presents an example configuration conf/dledger/broker-n0.conf.

```
brokerClusterName = RaftCluster
brokerName=RaftNode00
listenPort=30911
namesrvAddr=127.0.0.1:9876
storePathRootDir=/tmp/rmqstore/node00
storePathCommitLog=/tmp/rmqstore/node00/commitlog
enableDLegerCommitLog=true
dLegerGroup=RaftNode00
dLegerPeers=n0-127.0.0.1:40911;n1-127.0.0.1:40912;n2-127.0.0.1:40913
## must be unique
dLegerSelfId=n0
sendMessageThreadPoolNums=16
```

### 1.2 Start Broker

Startup stays consistent with the old version.


## 1. 新集群部署

#### 1.1 编写配置
每个 RocketMQ-on-DLedger Group 至少准备三台机器（本文假设为 3）。
编写 3 个配置文件，建议参考 conf/dledger 目录下的配置文件样例。
关键配置介绍：

| name | 含义 | 举例 |
| --- | --- | --- |
| enableDLegerCommitLog | 是否启动 DLedger  | true |
| dLegerGroup | DLedger Raft Group的名字，建议和 brokerName 保持一致 | RaftNode00 |
| dLegerPeers | DLedger Group 内各节点的端口信息，同一个 Group 内的各个节点配置必须要保证一致 | n0-127.0.0.1:40911;n1-127.0.0.1:40912;n2-127.0.0.1:40913 |
| dLegerSelfId | 节点 id, 必须属于 dLegerPeers 中的一个；同 Group 内各个节点要唯一 | n0 |
| sendMessageThreadPoolNums | 发送线程个数，建议配置成 Cpu 核数 | 16 |

这里贴出 conf/dledger/broker-n0.conf 的配置举例。

```
brokerClusterName = RaftCluster
brokerName=RaftNode00
listenPort=30911
namesrvAddr=127.0.0.1:9876
storePathRootDir=/tmp/rmqstore/node00
storePathCommitLog=/tmp/rmqstore/node00/commitlog
enableDLegerCommitLog=true
dLegerGroup=RaftNode00
dLegerPeers=n0-127.0.0.1:40911;n1-127.0.0.1:40912;n2-127.0.0.1:40913
## must be unique
dLegerSelfId=n0
sendMessageThreadPoolNums=16
```

### 1.2 启动 Broker

与老版本的启动方式一致。

    @Test
    public void testFallBehindCQ() throws Exception {
        String base =  createBaseDir();
        String topic = UUID.randomUUID().toString();
        String peers = String.format("n0-localhost:%d", nextPort());
        String group = UUID.randomUUID().toString();
        {
            DefaultMessageStore originalStore = createMessageStore(base, false);
            doPutMessages(originalStore, topic, 0, 1000, 0);
            Assert.assertEquals(11, originalStore.getMaxPhyOffset()/originalStore.getMessageStoreConfig().getMappedFileSizeCommitLog());
            Thread.sleep(500);
            Assert.assertEquals(0, originalStore.getMinOffsetInQueue(topic, 0));
            Assert.assertEquals(1000, originalStore.getMaxOffsetInQueue(topic, 0));
            Assert.assertEquals(0, originalStore.dispatchBehindBytes());
            doGetMessages(originalStore, topic, 0, 1000, 0);
            originalStore.shutdown();
        }
        //delete the cq files
        {
            StoreTestBase.deleteFile(StorePathConfigHelper.getStorePathConsumeQueue(base));
        }
        {
            DefaultMessageStore dledgerStore = createDledgerMessageStore(base, group, "n0", peers, null, true, 0);
            Thread.sleep(2000);
            Assert.assertEquals(0, dledgerStore.getMinOffsetInQueue(topic, 0));
            Assert.assertEquals(1000, dledgerStore.getMaxOffsetInQueue(topic, 0));
            Assert.assertEquals(0, dledgerStore.dispatchBehindBytes());
            doGetMessages(dledgerStore, topic, 0, 1000, 0);
            doPutMessages(dledgerStore, topic, 0, 1000, 1000);
            Thread.sleep(500);
            Assert.assertEquals(0, dledgerStore.getMinOffsetInQueue(topic, 0));
            Assert.assertEquals(2000, dledgerStore.getMaxOffsetInQueue(topic, 0));
            Assert.assertEquals(0, dledgerStore.dispatchBehindBytes());
            doGetMessages(dledgerStore, topic, 0, 2000, 0);
            dledgerStore.shutdown();
        }
    }



    @Test
    public void testPutAndGet() throws Exception {
        String base =  createBaseDir();
        String topic = UUID.randomUUID().toString();
        String peers = String.format("n0-localhost:%d", nextPort());
        String group = UUID.randomUUID().toString();

        long dividedOffset;
        {
            DefaultMessageStore originalStore = createMessageStore(base, false);
            doPutMessages(originalStore, topic, 0, 1000, 0);
            Thread.sleep(500);
            Assert.assertEquals(0, originalStore.getMinOffsetInQueue(topic, 0));
            Assert.assertEquals(1000, originalStore.getMaxOffsetInQueue(topic, 0));
            Assert.assertEquals(0, originalStore.dispatchBehindBytes());
            dividedOffset = originalStore.getCommitLog().getMaxOffset();
            dividedOffset = dividedOffset - dividedOffset % originalStore.getMessageStoreConfig().getMappedFileSizeCommitLog() + originalStore.getMessageStoreConfig().getMappedFileSizeCommitLog();
            doGetMessages(originalStore, topic, 0, 1000, 0);
            originalStore.shutdown();
        }
        {
            DefaultMessageStore recoverOriginalStore = createMessageStore(base, true);
            Thread.sleep(500);
            Assert.assertEquals(0, recoverOriginalStore.getMinOffsetInQueue(topic, 0));
            Assert.assertEquals(1000, recoverOriginalStore.getMaxOffsetInQueue(topic, 0));
            Assert.assertEquals(0, recoverOriginalStore.dispatchBehindBytes());
            doGetMessages(recoverOriginalStore, topic, 0, 1000, 0);
            recoverOriginalStore.shutdown();
        }
        {
            DefaultMessageStore dledgerStore = createDledgerMessageStore(base, group, "n0", peers, null, true, 0);
            DLedgerCommitLog dLedgerCommitLog = (DLedgerCommitLog) dledgerStore.getCommitLog();
            Assert.assertFalse(dLedgerCommitLog.getdLedgerServer().getdLedgerConfig().isEnableDiskForceClean());
            Assert.assertEquals(dividedOffset, dLedgerCommitLog.getDividedCommitlogOffset());
            Assert.assertEquals(0, dledgerStore.dispatchBehindBytes());
            Assert.assertEquals(dividedOffset, dLedgerCommitLog.getMaxOffset());
            Thread.sleep(2000);
            doPutMessages(dledgerStore, topic, 0, 1000, 1000);
            Thread.sleep(500);
            Assert.assertEquals(0, dledgerStore.getMinOffsetInQueue(topic, 0));
            Assert.assertEquals(2000, dledgerStore.getMaxOffsetInQueue(topic, 0));
            Assert.assertEquals(0, dledgerStore.dispatchBehindBytes());
            doGetMessages(dledgerStore, topic, 0, 2000, 0);
            dledgerStore.shutdown();
        }
        {
            DefaultMessageStore recoverDledgerStore = createDledgerMessageStore(base, group, "n0", peers, null, true, 0);
            DLedgerCommitLog dLedgerCommitLog = (DLedgerCommitLog) recoverDledgerStore.getCommitLog();
            Assert.assertFalse(dLedgerCommitLog.getdLedgerServer().getdLedgerConfig().isEnableDiskForceClean());
            Assert.assertEquals(dividedOffset, dLedgerCommitLog.getDividedCommitlogOffset());
            Thread.sleep(2000);
            doPutMessages(recoverDledgerStore, topic, 0, 1000, 2000);
            Thread.sleep(500);
            Assert.assertEquals(0, recoverDledgerStore.getMinOffsetInQueue(topic, 0));
            Assert.assertEquals(3000, recoverDledgerStore.getMaxOffsetInQueue(topic, 0));
            Assert.assertEquals(0, recoverDledgerStore.dispatchBehindBytes());
            doGetMessages(recoverDledgerStore, topic, 0, 3000, 0);
            recoverDledgerStore.shutdown();
        }
    }

    @Test
    public void testDeleteExpiredFiles() throws Exception {
        String base =  createBaseDir();
        String topic = UUID.randomUUID().toString();
        String peers = String.format("n0-localhost:%d", nextPort());
        String group = UUID.randomUUID().toString();

        long dividedOffset;
        {
            DefaultMessageStore originalStore = createMessageStore(base, false);
            doPutMessages(originalStore, topic, 0, 1000, 0);
            Thread.sleep(500);
            Assert.assertEquals(0, originalStore.getMinOffsetInQueue(topic, 0));
            Assert.assertEquals(1000, originalStore.getMaxOffsetInQueue(topic, 0));
            Assert.assertEquals(0, originalStore.dispatchBehindBytes());
            dividedOffset = originalStore.getCommitLog().getMaxOffset();
            dividedOffset = dividedOffset - dividedOffset % originalStore.getMessageStoreConfig().getMappedFileSizeCommitLog() + originalStore.getMessageStoreConfig().getMappedFileSizeCommitLog();
            originalStore.shutdown();
        }
        long maxPhysicalOffset;
        {
            DefaultMessageStore dledgerStore = createDledgerMessageStore(base, group, "n0", peers, null, true, 0);
            DLedgerCommitLog dLedgerCommitLog = (DLedgerCommitLog) dledgerStore.getCommitLog();
            Assert.assertTrue(dledgerStore.getMessageStoreConfig().isCleanFileForciblyEnable());
            Assert.assertFalse(dLedgerCommitLog.getdLedgerServer().getdLedgerConfig().isEnableDiskForceClean());
            Assert.assertEquals(dividedOffset, dLedgerCommitLog.getDividedCommitlogOffset());
            Thread.sleep(2000);
            doPutMessages(dledgerStore, topic, 0, 1000, 1000);
            Thread.sleep(500);
            Assert.assertEquals(0, dledgerStore.getMinOffsetInQueue(topic, 0));
            Assert.assertEquals(2000, dledgerStore.getMaxOffsetInQueue(topic, 0));
            Assert.assertEquals(0, dledgerStore.dispatchBehindBytes());
            Assert.assertEquals(0, dledgerStore.getMinPhyOffset());
            maxPhysicalOffset = dledgerStore.getMaxPhyOffset();
            Assert.assertTrue(maxPhysicalOffset > 0);

            doGetMessages(dledgerStore, topic, 0, 2000, 0);

            for (int i = 0; i < 100; i++) {
                dledgerStore.getCommitLog().deleteExpiredFile(System.currentTimeMillis(), 0, 0, true);
            }
            Assert.assertEquals(dividedOffset, dledgerStore.getMinPhyOffset());
            Assert.assertEquals(maxPhysicalOffset, dledgerStore.getMaxPhyOffset());
            for (int i = 0; i < 100; i++) {
                Assert.assertEquals(Integer.MAX_VALUE, dledgerStore.getCommitLog().deleteExpiredFile(System.currentTimeMillis(), 0, 0, true));
            }
            Assert.assertEquals(dividedOffset, dledgerStore.getMinPhyOffset());
            Assert.assertEquals(maxPhysicalOffset, dledgerStore.getMaxPhyOffset());

            Assert.assertTrue(dledgerStore.getMessageStoreConfig().isCleanFileForciblyEnable());
            Assert.assertTrue(dLedgerCommitLog.getdLedgerServer().getdLedgerConfig().isEnableDiskForceClean());

            //Test fresh
            dledgerStore.getMessageStoreConfig().setCleanFileForciblyEnable(false);
            for (int i = 0; i < 100; i++) {
                Assert.assertEquals(Integer.MAX_VALUE, dledgerStore.getCommitLog().deleteExpiredFile(System.currentTimeMillis(), 0, 0, true));
            }
            Assert.assertFalse(dLedgerCommitLog.getdLedgerServer().getdLedgerConfig().isEnableDiskForceClean());
            doGetMessages(dledgerStore, topic, 0, 1000, 1000);
            dledgerStore.shutdown();
        }
    }
}
ls: cannot access 'store/src/test/java/org/apache/rocketmq/store/config': No such file or directory
store/src/test/java/org/apache/rocketmq/store:
AppendCallbackTest.java
BatchPutMessageTest.java
ConsumeQueueExtTest.java
ConsumeQueueTest.java
DefaultMessageStoreCleanFilesTest.java
DefaultMessageStoreShutDownTest.java
DefaultMessageStoreTest.java
FlushDiskWatcherTest.java
HATest.java
MappedFileQueueTest.java
MappedFileTest.java
MultiDispatchTest.java
MultiPathMappedFileQueueTest.java
ScheduleMessageServiceTest.java
StoreCheckpointTest.java
StoreStatsServiceTest.java
StoreTestBase.java
StoreTestUtil.java
dledger
ha
index
schedule
| listenPort                    | 10911              | listen port for client |
| namesrvAddr       | null                         | name server address     |
| brokerIP1 | InetAddress for network interface                         | Should be configured if having multiple addresses |
| brokerIP2 | InetAddress for network interface                         | If configured for the Master broker in the Master/Slave cluster, slave broker will connect to this port for data synchronization   |
| brokerName        | null                         | broker name                           |
| brokerClusterName                     | DefaultCluster                  | this broker belongs to which cluster           |
| brokerId             | 0                              | broker id, 0 means master, positive integers mean slave                                                 |
| storePathRootDir                         | $HOME/store/                   | file path for root store                                            |
| storePathCommitLog                      | $HOME/store/commitlog/                              | file path for commit log                                                 |
checkstyle-cachefile
checkstyle-checker.xml
checkstyle-result.xml
classes
generated-sources
generated-test-sources
maven-archiver
maven-shared-archive-resources
maven-status
rocketmq-store-4.9.4-SNAPSHOT-sources.jar

~~~

#### 11. bash

~~~
cd /testbed; J=~/.m2/repository/io/openmessaging/storage/dledger/0.2.4/dledger-0.2.4.jar; P=io.openmessaging.storage.dledger; f() { javap -p -c -cp $J "$P.$1" | awk "/$2/{p=1} p{print} p&&/^\$/{p=0}" | grep "^  [a-z]\|Method\|Field\|String\|if\|goto\|float" | sed 's/io.openmessaging.storage.dledger.//g' | cut -c1-170; }; f DLedgerConfig ' getDefaultPath\(| getDataStorePath\(|static \{\}|getDiskFullRatio\(|getDiskSpaceRatioTo'; echo =======; f store.file.DLedgerMmapFileStore 'DLedgerMmapFileStore\(io'; echo =====; f 'store.file.DLedgerMmapFileStore$CleanSpaceService' 'doWork|isNeed|calc|checkDisk'
~~~

#### 12. bash

~~~
cd /testbed; grep -n "getDiskPartitionSpaceUsedPercent" -A32 common/src/main/java/org/apache/rocketmq/common/UtilAll.java | head -50; sed -n 70,110p store/src/main/java/org/apache/rocketmq/store/MappedFile.java; grep -n "ensureDirOK\|StorePath" -r store/src/main broker/src/main | grep -v "^store/src/main/java/org/apache/rocketmq/store/config/MessageStoreConfig" | head -60
~~~

**Result 11**

~~~
exit code 0, 3.8s
  public java.lang.String getDefaultPath();
       0: new           #8                  // class java/lang/StringBuilder
       4: invokespecial #9                  // Method java/lang/StringBuilder."<init>":()V
       8: getfield      #15                 // Field storeBaseDir:Ljava/lang/String;
      11: invokevirtual #11                 // Method java/lang/StringBuilder.append:(Ljava/lang/String;)Ljava/lang/StringBuilder;
      14: getstatic     #10                 // Field java/io/File.separator:Ljava/lang/String;
      17: invokevirtual #11                 // Method java/lang/StringBuilder.append:(Ljava/lang/String;)Ljava/lang/StringBuilder;
      20: ldc           #64                 // String dledger-
      22: invokevirtual #11                 // Method java/lang/StringBuilder.append:(Ljava/lang/String;)Ljava/lang/StringBuilder;
      26: getfield      #5                  // Field selfId:Ljava/lang/String;
      29: invokevirtual #11                 // Method java/lang/StringBuilder.append:(Ljava/lang/String;)Ljava/lang/StringBuilder;
      32: invokevirtual #14                 // Method java/lang/StringBuilder.toString:()Ljava/lang/String;
  public java.lang.String getDataStorePath();
       1: getfield      #65                 // Field dataStorePath:Ljava/lang/String;
       4: ifnonnull     36
       7: new           #8                  // class java/lang/StringBuilder
      11: invokespecial #9                  // Method java/lang/StringBuilder."<init>":()V
      15: invokevirtual #66                 // Method getDefaultPath:()Ljava/lang/String;
      18: invokevirtual #11                 // Method java/lang/StringBuilder.append:(Ljava/lang/String;)Ljava/lang/StringBuilder;
      21: getstatic     #10                 // Field java/io/File.separator:Ljava/lang/String;
      24: invokevirtual #11                 // Method java/lang/StringBuilder.append:(Ljava/lang/String;)Ljava/lang/StringBuilder;
      27: ldc           #67                 // String data
      29: invokevirtual #11                 // Method java/lang/StringBuilder.append:(Ljava/lang/String;)Ljava/lang/StringBuilder;
      32: invokevirtual #14                 // Method java/lang/StringBuilder.toString:()Ljava/lang/String;
      37: getfield      #65                 // Field dataStorePath:Ljava/lang/String;
  public float getDiskSpaceRatioToCheckExpired();
       1: getfield      #39                 // Field diskSpaceRatioToCheckExpired:F
  public float getDiskSpaceRatioToForceClean();
       1: getfield      #42                 // Field diskSpaceRatioToForceClean:F
       4: ldc           #69                 // float 0.5f
       7: ifge          13
      10: ldc           #69                 // float 0.5f
      14: getfield      #42                 // Field diskSpaceRatioToForceClean:F
  public float getDiskFullRatio();
       1: getfield      #42                 // Field diskSpaceRatioToForceClean:F
       4: ldc           #70                 // float 0.05f
       9: ldc           #71                 // float 0.95f
      12: ifle          18
      15: ldc           #71                 // float 0.95f
  static {};
       0: ldc           #73                 // String dLedger.multiPath.Splitter
       2: ldc           #74                 // String ,
       4: invokestatic  #37                 // Method java/lang/System.getProperty:(Ljava/lang/String;Ljava/lang/String;)Ljava/lang/String;
       7: putstatic     #75                 // Field MULTI_PATH_SPLITTER:Ljava/lang/String;
 =======
  public store.file.DLedgerMmapFileStore(DLedgerConfig, MemberState);
       1: invokespecial #8                  // Method store/DLedgerStore."<init>":()V
       9: invokespecial #10                 // Method java/util/ArrayList."<init>":()V
      12: putfield      #11                 // Field appendHooks:Ljava/util/List;
      19: putfield      #14                 // Field ledgerBeginIndex:J
      26: putfield      #15                 // Field ledgerEndIndex:J
      33: putfield      #16                 // Field committedIndex:J
      40: putfield      #17                 // Field committedPos:J
      45: putfield      #3                  // Field isDiskFull:Z
      49: invokestatic  #18                 // Method java/lang/System.currentTimeMillis:()J
      52: putfield      #5                  // Field lastCheckPointTimeMs:J
      61: invokespecial #20                 // Method java/util/concurrent/atomic/AtomicBoolean."<init>":(Z)V
      64: putfield      #21                 // Field hasLoaded:Ljava/util/concurrent/atomic/AtomicBoolean;
      73: invokespecial #20                 // Method java/util/concurrent/atomic/AtomicBoolean."<init>":(Z)V
      76: putfield      #22                 // Field hasRecovered:Ljava/util/concurrent/atomic/AtomicBoolean;
      80: invokestatic  #23                 // Method java/util/Collections.emptySet:()Ljava/util/Set;
      83: putfield      #24                 // Field fullStorePaths:Ljava/util/Set;
      88: putfield      #4                  // Field dLedgerConfig:LDLedgerConfig;
      93: putfield      #25                 // Field memberState:LMemberState;
      97: invokevirtual #26                 // Method DLedgerConfig.getDataStorePath:()Ljava/lang/String;
     100: getstatic     #27                 // Field DLedgerConfig.MULTI_PATH_SPLITTER:Ljava/lang/String;
     103: invokevirtual #28                 // Method java/lang/String.contains:(Ljava/lang/CharSequence;)Z
     106: ifeq          134
     116: invokevirtual #30                 // Method DLedgerConfig.getMappedFileSizeForEntryData:()I
     125: invokespecial #32                 // Method store/file/MultiPathMmapFileList."<init>":(LDLedgerConfig;ILjava/util/function/Supplier;)V
     128: putfield      #7                  // Field dataFileList:Lstore/file/MmapFileList;
     131: goto          153
     140: invokevirtual #26                 // Method DLedgerConfig.getDataStorePath:()Ljava/lang/String;
     144: invokevirtual #30
...[2530 characters omitted]...
 // Method DLedgerConfig.getStoreBaseDir:()Ljava/lang/String;
      11: invokestatic  #5                  // Method utils/DLedgerUtils.getDiskPartitionSpaceUsedPercent:(Ljava/lang/String;)D
      14: putfield      #6                  // Field storeBaseRatio:D
      19: invokevirtual #7                  // Method calcDataStorePathPhysicRatio:()D
      22: putfield      #8                  // Field dataRatio:D
      30: getfield      #1                  // Field this$0:Lstore/file/DLedgerMmapFileStore;
      33: invokestatic  #3                  // Method store/file/DLedgerMmapFileStore.access$300:(Lstore/file/DLedgerMmapFileStore;)LDLedgerConfig;
      36: invokevirtual #11                 // Method DLedgerConfig.getFileReservedHours:()I
      46: ifge          70
      50: getfield      #12                 // Field logger:Lorg/slf4j/Logger;
      53: ldc           #13                 // String The fileReservedTimeMs={} is smaller than hourOfMs={}
      56: invokestatic  #14                 // Method java/lang/Long.valueOf:(J)Ljava/lang/Long;
      60: invokestatic  #14                 // Method java/lang/Long.valueOf:(J)Ljava/lang/Long;
      63: invokeinterface #15,  4           // InterfaceMethod org/slf4j/Logger.warn:(Ljava/lang/String;Ljava/lang/Object;Ljava/lang/Object;)V
      71: getfield      #1                  // Field this$0:Lstore/file/DLedgerMmapFileStore;
      75: invokespecial #16                 // Method isNeedForbiddenWrite:()Z
      78: invokestatic  #17                 // Method store/file/DLedgerMmapFileStore.access$402:(Lstore/file/DLedgerMmapFileStore;Z)Z
      83: invokespecial #18                 // Method isTimeToDelete:()Z
      89: invokespecial #19                 // Method isNeedCheckExpired:()Z
      95: invokespecial #20                 // Method isNeedForceClean:()Z
     101: getfield      #1                  // Field this$0:Lstore/file/DLedgerMmapFileStore;
     104: invokestatic  #3                  // Method store/file/DLedgerMmapFileStore.access$300:(Lstore/file/DLedgerMmapFileStore;)LDLedgerConfig;
     107: invokevirtual #21                 // Method DLedgerConfig.isEnableDiskForceClean:()Z
     114: ifne          122
     119: ifeq          283
     123: getfield      #1                  // Field this$0:Lstore/file/DLedgerMmapFileStore;
     126: invokevirtual #22                 // Method store/file/DLedgerMmapFileStore.getDataFileList:()Lstore/file/MmapFileList;
     137: ifeq          149
     142: ifeq          149
     146: goto          150
     150: invokevirtual #25                 // Method store/file/MmapFileList.deleteExpiredFileByTime:(JIJZ)I
     157: ifgt          180
     162: ifeq          170
     167: ifne          180
     171: getfield      #1                  // Field this$0:Lstore/file/DLedgerMmapFileStore;
     174: invokestatic  #26                 // Method store/file/DLedgerMmapFileStore.access$400:(Lstore/file/DLedgerMmapFileStore;)Z
     177: ifeq          271
     181: getfield      #12                 // Field logger:Lorg/slf4j/Logger;
     184: ldc           #27                 // String Clean space count={} timeUp={} checkExpired={} forceClean={} enableForceClean={} diskFull={} storeBaseRatio={} dataR
     195: invokestatic  #29                 // Method java/lang/Integer.valueOf:(I)Ljava/lang/Integer;
     203: invokestatic  #30                 // Method java/lang/Boolean.valueOf:(Z)Ljava/lang/Boolean;
     211: invokestatic  #30                 // Method java/lang/Boolean.valueOf:(Z)Ljava/lang/Boolean;
     219: invokestatic  #30                 // Method java/lang/Boolean.valueOf:(Z)Ljava/lang/Boolean;
     227: invokestatic  #30                 // Method java/lang/Boolean.valueOf:(Z)Ljava/lang/Boolean;
     234: getfield      #1                  // Field this$0:Lstore/file/DLedgerMmapFileStore;
     237: invokestatic  #26                 // Method store/file/DLedgerMmapFileStore.access$400:(Lstore/file/DLedgerMmapFileStore;)Z
     240: invokestatic  #30                 // Method java/lang/Boolean.valueOf:(Z)Ljava/lang/Boolean;
     248: getfield      #6                  // Field storeBaseRatio:D
     251: invokestatic  #31                 // Method java/lang/Double.valueOf:(D)Ljava/lang/Double;
     259: getfield      #8                  // Field dataRatio:D
     262: invokestatic  #31                 // Method java/lang/Double.valueOf:(D)Ljava/lang/Double;
     266: invokeinterface #32,  3           // InterfaceMethod org/slf4j/Logger.info:(Ljava/lang/String;[Ljava/lang/Object;)V
     273: ifle          283
     277: getfield      #1                  // Field this$0:Lstore/file/DLedgerMmapFileStore;
     280: invokestatic  #33                 // Method store/file/DLedgerMmapFileStore.access$500:(Lstore/file/DLedgerMmapFileStore;)V
     287: invokevirtual #36                 // Method waitForRunning:(J)V
     290: goto          316
     295: getfield      #12                 // Field logger:Lorg/slf4j/Logger;
     298: ldc           #38                 // String Error in {}
     301: invokevirtual #39                 // Method getName:()Ljava/lang/String;
     305: invokeinterface #40,  4           // InterfaceMethod org/slf4j/Logger.info:(Ljava/lang/String;Ljava/lang/Object;Ljava/lang/Object;)V
     313: invokestatic  #43                 // Method utils/DLedgerUtils.sleep:(J)V
  private boolean isNeedCheckExpired();
       1: getfield      #6                  // Field storeBaseRatio:D
       5: getfield      #1                  // Field this$0:Lstore/file/DLedgerMmapFileStore;
       8: invokestatic  #3                  // Method store/file/DLedgerMmapFileStore.access$300:(Lstore/file/DLedgerMmapFileStore;)LDLedgerConfig;
      11: invokevirtual #46                 // Method DLedgerConfig.getDiskSpaceRatioToCheckExpired:()F
      16: ifgt          38
      20: getfield      #8                  // Field dataRatio:D
      24: getfield      #1                  // Field this$0:Lstore/file/DLedgerMmapFileStore;
      27: invokestatic  #3                  // Method store/file/DLedgerMmapFileStore.access$300:(Lstore/file/DLedgerMmapFileStore;)LDLedgerConfig;
      30: invokevirtual #46                 // Method DLedgerConfig.getDiskSpaceRatioToCheckExpired:()F
      35: ifle          40
  private boolean isNeedForceClean();
       1: getfield      #6                  // Field storeBaseRatio:D
       5: getfield      #1                  // Field this$0:Lstore/file/DLedgerMmapFileStore;
       8: invokestatic  #3                  // Method store/file/DLedgerMmapFileStore.access$300:(Lstore/file/DLedgerMmapFileStore;)LDLedgerConfig;
      11: invokevirtual #47                 // Method DLedgerConfig.getDiskSpaceRatioToForceClean:()F
      16: ifgt          38
      20: getfield      #8                  // Field dataRatio:D
      24: getfield      #1                  // Field this$0:Lstore/file/DLedgerMmapFileStore;
      27: invokestatic  #3                  // Method store/file/DLedgerMmapFileStore.access$300:(Lstore/file/DLedgerMmapFileStore;)LDLedgerConfig;
      30: invokevirtual #47                 // Method DLedgerConfig.getDiskSpaceRatioToForceClean:()F
      35: ifle          40
  private boolean isNeedForbiddenWrite();
       1: getfield      #6                  // Field storeBaseRatio:D
       5: getfield      #1                  // Field this$0:Lstore/file/DLedgerMmapFileStore;
       8: invokestatic  #3                  // Method store/file/DLedgerMmapFileStore.access$300:(Lstore/file/DLedgerMmapFileStore;)LDLedgerConfig;
      11: invokevirtual #48                 // Method DLedgerConfig.getDiskFullRatio:()F
      16: ifgt          38
      20: getfield      #8                  // Field dataRatio:D
      24: getfield      #1                  // Field this$0:Lstore/file/DLedgerMmapFileStore;
      27: invokestatic  #3                  // Method store/file/DLedgerMmapFileStore.access$300:(Lstore/file/DLedgerMmapFileStore;)LDLedgerConfig;
      30: invokevirtual #48                 // Method DLedgerConfig.getDiskFullRatio:()F
      35: ifle          40
  public double calcDataStorePathPhysicRatio();
       4: invokespecial #50                 // Method java/util/HashSet."<init>":()V
       9: getfield      #1                  // Field this$0:Lstore/file/DLedgerMmapFileStore;
      12: invokestatic  #3                  // Method store/file/DLedgerMmapFileStore.access$300:(Lstore/file/DLedgerMmapFileStore;)LDLedgerConfig;
      15: invokevirtual #51                 // Method DLedgerConfig.getDataStorePath:()Ljava/lang/String;
      20: invokevirtual #52                 // Method java/lang/String.trim:()Ljava/lang/String;
      23: getstatic     #53                 // Field DLedgerConfig.MULTI_PATH_SPLITTER:Ljava/lang/String;
      26: invokevirtual #54                 // Method java/lang/String.split:(Ljava/lang/String;)[Ljava/lang/String;
      50: if_icmpge     122
      62: invokestatic  #57                 // Method utils/DLedgerUtils.isPathExists:(Ljava/lang/String;)Z
      65: ifeq          76
      70: invokestatic  #5                  // Method utils/DLedgerUtils.getDiskPartitionSpaceUsedPercent:(Ljava/lang/String;)D
      73: goto          79
      85: invokestatic  #60                 // Method java/lang/Math.min:(DD)D
      93: getfield      #1                  // Field this$0:Lstore/file/DLedgerMmapFileStore;
      96: invokestatic  #3                  // Method store/file/DLedgerMmapFileStore.access$300:(Lstore/file/DLedgerMmapFileStore;)LDLedgerConfig;
      99: invokevirtual #47                 // Method DLedgerConfig.getDiskSpaceRatioToForceClean:()F
     104: ifle          116
     110: invokeinterface #61,  2           // InterfaceMethod java/util/Set.add:(Ljava/lang/Object;)Z
     119: goto          46
     123: getfield      #1                  // Field this$0:Lstore/file/DLedgerMmapFileStore;
     127: invokevirtual #62                 // Method store/file/DLedgerMmapFileStore.setFullStorePaths:(Ljava/util/Set;)V

~~~

**Result 12**

~~~
exit code 0, 0.2s
204:    public static double getDiskPartitionSpaceUsedPercent(final String path) {
205-        if (null == path || path.isEmpty()) {
206-            log.error("Error when measuring disk space usage, path is null or empty, path : {}", path);
207-            return -1;
208-        }
209-
210-
211-        try {
212-            File file = new File(path);
213-
214-            if (!file.exists()) {
215-                log.error("Error when measuring disk space usage, file doesn't exist on this path: {}", path);
216-                return -1;
217-            }
218-
219-
220-            long totalSpace = file.getTotalSpace();
221-
222-            if (totalSpace > 0) {
223-                long usedSpace = totalSpace - file.getFreeSpace();
224-                long usableSpace = file.getUsableSpace();
225-                long entireSpace = usedSpace + usableSpace;
226-                long roundNum = 0;
227-                if (usedSpace * 100 % entireSpace != 0) {
228-                    roundNum = 1;
229-                }
230-                long result = usedSpace * 100 / entireSpace + roundNum;
231-                return result / 100.0;
232-            }
233-        } catch (Exception e) {
234-            log.error("Error when measuring disk space usage, got exception: :", e);
235-            return -1;
236-        }
    public MappedFile() {
    }

    public MappedFile(final String fileName, final int fileSize) throws IOException {
        init(fileName, fileSize);
    }

    public MappedFile(final String fileName, final int fileSize,
        final TransientStorePool transientStorePool) throws IOException {
        init(fileName, fileSize, transientStorePool);
    }

    public static void ensureDirOK(final String dirName) {
        if (dirName != null) {
            if (dirName.contains(MessageStoreConfig.MULTI_PATH_SPLITTER)) {
                String[] dirs = dirName.trim().split(MessageStoreConfig.MULTI_PATH_SPLITTER);
                for (String dir : dirs) {
                    createDirIfNotExist(dir);
                }
            } else {
                createDirIfNotExist(dirName);
            }
        }
    }

    private static void  createDirIfNotExist(String dirName) {
        File f = new File(dirName);
        if (!f.exists()) {
            boolean result = f.mkdirs();
            log.info(dirName + " mkdir " + (result ? "OK" : "Failed"));
        }
    }

    public static void clean(final ByteBuffer buffer) {
        if (buffer == null || !buffer.isDirect() || buffer.capacity() == 0)
            return;
        invoke(invoke(viewed(buffer), "cleaner"), "clean");
    }

    private static Object invoke(final Object target, final String methodName, final Class<?>... args) {
        return AccessController.doPrivileged(new PrivilegedAction<Object>() {
store/src/main/java/org/apache/rocketmq/store/schedule/ScheduleMessageService.java:53:import org.apache.rocketmq.store.config.StorePathConfigHelper;
store/src/main/java/org/apache/rocketmq/store/schedule/ScheduleMessageService.java:254:        return StorePathConfigHelper.getDelayOffsetStorePath(this.defaultMessageStore.getMessageStoreConfig()
store/src/main/java/org/apache/rocketmq/store/schedule/ScheduleMessageService.java:255:            .getStorePathRootDir());
store/src/main/java/org/apache/rocketmq/store/StoreCheckpoint.java:41:        MappedFile.ensureDirOK(file.getParent());
store/src/main/java/org/apache/rocketmq/store/MappedFile.java:82:    public static void ensureDirOK(final String dirName) {
store/src/main/java/org/apache/rocketmq/store/MappedFile.java:171:        ensureDirOK(this.file.getParent());
store/src/main/java/org/apache/rocketmq/store/config/StorePathConfigHelper.java:21:public class StorePathConfigHelper {
store/src/main/java/org/apache/rocketmq/store/config/StorePathConfigHelper.java:23:    public static String getStorePathConsumeQueue(final String rootDir) {
store/src/main/java/org/apache/rocketmq/store/config/StorePathConfigHelper.java:27:    public static String getStorePathConsumeQueueExt(final String rootDir) {
store/src/main/java/org/apache/rocketmq/store/config/StorePathConfigHelper.java:31:    public static String getStorePathIndex(final String rootDir) {
store/src/main/java/org/apache/rocketmq/store/config/StorePathConfigHelper.java:47:    public static String getDelayOffsetStorePath(final String rootDir) {
store/src/main/java/org/apache/rocketmq/store/config/StorePathConfigHelper.java:51:    public static String getTranStateTableStorePath(final String rootDir) {
store/src/main/java/org/apache/rocketmq/store/config/StorePathConfigHelper.java:55:    public static String getTranRedoLogStorePath(final String rootDir) {
store/src/main/java/org/apache/rocketmq/store/MultiPathMappedFileQueue.java:36:    private final Supplier<Set<String>> fullStorePathsSupplier;
store/src/main/java/org/apache/rocketmq/store/MultiPathMappedFileQueue.java:40:                                    Supplier<Set<String>> fullStorePathsSupplier) {
store/src/main/java/org/apache/rocketmq/store/MultiPathMappedFileQueue.java:41:        super(messageStoreConfig.getStorePathCommitLog(), mappedFileSize, allocateMappedFileService);
store/src/main/java/org/apache/rocketmq/store/MultiPathMappedFileQueue.java:43:        this.fullStorePathsSupplier = fullStorePathsSupplier;
store/src/main/java/org/apache/rocketmq/store/MultiPathMappedFileQueue.java:47:        String[] paths = config.getStorePathCommitLog().trim().split(MessageStoreConfig.MULTI_PATH_SPLITTER);
store/src/main/java/org/apache/rocketmq/store/MultiPathMappedFileQueue.java:52:        String pathStr = config.getReadOnlyCommitLogStorePaths();
store/src/main/java/org/apache/rocketmq/store/MultiPathMappedFileQueue.java:82:        Set<String> fullStorePaths =
store/src/main/java/org/apache/rocketmq/store/MultiPathMappedFileQueue.java:83:                fullStorePathsSupplier == null ? Collections.emptySet() : fullStorePathsSupplier.get();
store/src/main/java/org/apache/rocketmq/store/MultiPathMappedFileQueue.java:86:        HashSet<String> availableStorePath = new HashSet<>(storePath);
store/src/main/java/org/apache/rocketmq/store/MultiPathMappedFileQueue.java:88:        availableStorePath.removeAll(readonlyPathSet);
store/src/main/java/org/apache/rocketmq/store/MultiPathMappedFileQueue.java:91:        availableStorePath.removeAll(fullStorePaths);
store/src/main/java/org/apache/rocketmq/store/MultiPathMappedFileQueue.java:94:        if (availableStorePath.isEmpty()) {
store/src/main/java/org/apache/rocketmq/store/MultiPathMappedFileQueue.java:95:            availableStorePath = new HashSet<>(storePath);
store/src/main/java/org/apache/rocketmq/store/MultiPathMappedFileQueue.java:96:            availableStorePath.removeAll(readonlyPathSet);
store/src/main/java/org/apache/rocketmq/store/MultiPathMappedFileQueue.java:99:        String[] paths = availableStorePath.toArray(new String[]{});
store/src/main/java/org/apache/rocketmq/store/dledger/DLedgerCommitLog.java:90:        dLedgerConfig.setStoreBaseDir(defaultMessageStore.getMessageStoreConfig().getStorePathRootDir());
store/src/main/java/org/apache/rocketmq/store/ConsumeQueue.java:30:import org.apache.rocketmq.store.config.StorePathConfigHelper;
store/src/main/java/org/apache/rocketmq/store/ConsumeQueue.java:76:                StorePathConfigHelper.getStorePathConsumeQueueExt(defaultMessageStore.getMessageStoreConfig().getStorePathRootDir()),
store/src/main/java/org/apache/rocketmq/store/index/IndexService.java:34:import org.apache.rocketmq.store.config.StorePathConfigHelper;
store/src/main/java/org/apache/rocketmq/store/index/IndexService.java:54:            StorePathConfigHelper.getStorePathIndex(store.getMessageStoreConfig().getStorePathRootDir());
store/src/main/java/org/apache/rocketmq/store/DefaultMessageStore.java:65:import org.apache.rocketmq.store.config.StorePathConfigHelper;
store/src/main/java/org/apache/rocketmq/store/DefaultMessageStore.java:172:        File file = new File(StorePathConfigHelper.getLockFile(messageStoreConfig.getStorePathRootDir()));
store/src/main/java/org/apache/rocketmq/store/DefaultMessageStore.java:173:        MappedFile.ensureDirOK(file.getParent());
store/src/main/java/org/apache/rocketmq/store/DefaultMessageStore.java:174:        MappedFile.ensureDirOK(getStorePathPhysic());
store/src/main/java/org/apache/rocketmq/store/DefaultMessageStore.java:175:        MappedFile.ensureDirOK(getStorePathLogic());
store/src/main/java/org/apache/rocketmq/store/DefaultMessageStore.java:207:                    new StoreCheckpoint(StorePathConfigHelper.getStoreCheckpoint(this.messageStoreConfig.getStorePathRootDir()));
store/src/main/java/org/apache/rocketmq/store/DefaultMessageStore.java:337:                this.deleteFile(StorePathConfigHelper.getAbortFile(this.messageStoreConfig.getStorePathRootDir()));
store/src/main/java/org/apache/rocketmq/store/DefaultMessageStore.java:359:        this.deleteFile(StorePathConfigHelper.getAbortFile(this.messageStoreConfig.getStorePathRootDir()));
store/src/main/java/org/apache/rocketmq/store/DefaultMessageStore.java:360:        this.deleteFile(StorePathConfigHelper.getStoreCheckpoint(this.messageStoreConfig.getStorePathRootDir()));
store/src/main/java/org/apache/rocketmq/store/DefaultMessageStore.java:826:    public String getStorePathPhysic() {
store/src/main/java/org/apache/rocketmq/store/DefaultMessageStore.java:829:            storePathPhysic = ((DLedgerCommitLog)DefaultMessageStore.this.getCommitLog()).getdLedgerServer().getdLedgerConfig().getDataStorePath();
store/src/main/java/org/apache/rocketmq/store/DefaultMessageStore.java:831:            storePathPhysic = DefaultMessageStore.this.getMessageStoreConfig().getStorePathCommitLog();
store/src/main/java/org/apache/rocketmq/store/DefaultMessageStore.java:836:    public String getStorePathLogic() {
store/src/main/java/org/apache/rocketmq/store/DefaultMessageStore.java:837:        return StorePathConfigHelper.getStorePathConsumeQueue(this.messageStoreConfig.getStorePathRootDir());
store/src/main/java/org/apache/rocketmq/store/DefaultMessageStore.java:846:            String commitLogStorePath = getStorePathPhysic();
store/src/main/java/org/apache/rocketmq/store/DefaultMessageStore.java:847:            String[] paths = commitLogStorePath.trim().split(MessageStoreConfig.MULTI_PATH_SPLITTER);
store/src/main/java/org/apache/rocketmq/store/DefaultMessageStore.java:858:            double logicsRatio = UtilAll.getDiskPartitionSpaceUsedPercent(getStorePathLogic());
store/src/main/java/org/apache/rocketmq/store/DefaultMessageStore.java:1257:                StorePathConfigHelper.getStorePathConsumeQueue(this.messageStoreConfig.getStorePathRootDir()),
store/src/main/java/org/apache/rocketmq/store/DefaultMessageStore.java:1328:        String fileName = StorePathConfigHelper.getAbortFile(this.messageStoreConfig.getStorePathRootDir());
store/src/main/java/org/apache/rocketmq/store/DefaultMessageStore.java:1330:        MappedFile.ensureDirOK(file.getParent());
store/src/main/java/org/apache/rocketmq/store/DefaultMessageStore.java:1405:        String fileName = StorePathConfigHelper.getAbortFile(this.messageStoreConfig.getStorePathRootDir());
store/src/main/java/org/apache/rocketmq/store/DefaultMessageStore.java:1411:        File dirLogic = new File(StorePathConfigHelper.getStorePathConsumeQueue(this.messageStoreConfig.getStorePathRootDir()));
store/src/main/java/org/apache/rocketmq/store/DefaultMessageStore.java:1430:                            StorePathConfigHelper.getStorePathConsumeQueue(this.messageStoreConfig.getStorePathRootDir()),
store/src/main/java/org/apache/rocketmq/store/DefaultMessageStore.java:1763:                String commitLogStorePath = DefaultMessageStore.this.getStorePathPhysic();
store/src/main/java/org/apache/rocketmq/store/DefaultMessageStore.java:1764:                String[] storePaths = commitLogStorePath.trim().split(MessageStoreConfig.MULTI_PATH_SPLITTER);
store/src/main/java/org/apache/rocketmq/store/DefaultMessageStore.java:1765:                Set<String> fullStorePath = new HashSet<>();
store/src/main/java/org/apache/rocketmq/store/DefaultMessageStore.java:1767:                String minStorePath = null;

~~~

#### 13. create

~~~
{
 "path": "/testbed/store/src/test/java/org/apache/rocketmq/store/dledger/DLedgerMultiPathTest.java",
 "content": "/*\n * Licensed to the Apache Software Foundation (ASF) under one or more\n * contributor license agreements.  See the NOTICE file distributed with\n * this work for additional information regarding copyright ownership.\n * The ASF licenses this file to You under the Apache License, Version 2.0\n * (the \"License\"); you may not use this file except in compliance with\n * the License.  You may obtain a copy of the License at\n *\n *     http://www.apache.org/licenses/LICENSE-2.0\n *\n * Unless required by applicable law or agreed to in writing, software\n * distributed under the License is distributed on an \"AS IS\" BASIS,\n * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.\n * See the License for the specific language governing permissions and\n * limitations under the License.\n */\npackage org.apache.rocketmq.store.dledger;\n\nimport io.openmessaging.storage.dledger.store.file.DLedgerMmapFileStore;\nimport io.openmessaging.storage.dledger.store.file.MmapFile;\nimport java.io.File;\nimport java.util.List;\nimport java.util.Map;\nimport java.util.UUID;\nimport org.apache.rocketmq.common.BrokerConfig;\nimport org.apache.rocketmq.store.DefaultMessageStore;\nimport org.apache.rocketmq.store.config.MessageStoreConfig;\nimport org.apache.rocketmq.store.stats.BrokerStatsManager;\nimport org.junit.Assert;\nimport org.junit.Test;\n\nimport static org.apache.rocketmq.store.StoreTestUtil.releaseMmapFilesOnWindows;\n\npublic class DLedgerMultiPathTest extends MessageStoreTestBase {\n\n    private final String base = createBaseDir();\n    private final String topic = UUID.randomUUID().toString();\n    private final String group = UUID.randomUUID().toString();\n    private final String peers = String.format(\"n0-localhost:%d\", nextPort());\n\n    @Test\n    public void testMultiDirsStorage() throws Exception {\n        {\n            DefaultMessageStore store = createStore(true, dir(\"commitlog\"), paths(dir(\"a\"), dir(\"b\"), dir(\"c\")), null);\n            Thread.sleep(2000);\n            doPutMessages(store, topic, 0, 1000, 0);\n            Thread.sleep(500);\n            List<MmapFile> files = dataFiles(store);\n            Assert.assertEquals(12, files.size());\n            String[] expected = {dir(\"a\"), dir(\"b\"), dir(\"c\")};\n            for (int i = 0; i < files.size(); i++) {\n                assertInDir(expected[i % expected.length], files.get(i));\n            }\n            checkMessages(store, 1000);\n\n            Map<String, String> runtimeInfo = store.getRuntimeInfo();\n            for (String path : expected) {\n                Assert.assertTrue(runtimeInfo.containsKey(\"commitLogDiskRatio_\" + path));\n            }\n            shutdown(store);\n        }\n        {\n            //a and b become read only, d is a new directory\n            DefaultMessageStore store = createStore(true, dir(\"commitlog\"), paths(dir(\"c\"), dir(\"d\")), paths(dir(\"a\"), dir(\"b\")));\n            Thread.sleep(2000);\n            Assert.assertEquals(12, dataFiles(store).size());\n            checkMessages(store, 1000);\n            doPutMessages(store, topic, 0, 1000, 1000);\n            Thread.sleep(500);\n            List<MmapFile> files = dataFiles(store);\n            Assert.assertTrue(files.size() > 20);\n            String[] expected = {dir(\"c\"), dir(\"d\")};\n            for (int i = 12; i < files.size(); i++) {\n                assertInDir(expected[i % expected.length], files.get(i));\n            }\n            checkMessages(store, 2000);\n            shutdown(store);\n        }\n    }\n\n    @Test\n    public void testSingleDir() throws Exception {\n        DefaultMessageStore store = createStore(true, dir(\"commitlog\"), dir(\"a\"), null);\n        Thread.sleep(2000);\n        doPutMessages(store, topic, 0, 10, 0);\n        Thread.sleep(500);\n        assertInDir(dir(\"a\"), dataFiles(store).get(0));\n        Assert.assertEquals(dir(\"a\"), store.getStorePathPhysic());\n        checkMessages(store, 10);\n        shutdown(store);\n    }\n\n    @Test\n    public void testDefaultDir() throws Exception {\n        //storePathCommitLog only concerns the old commitlog, and never moves the data of an existing DLedger broker\n        String defaultDir = dir(\"dledger-n0\" + File.separator + \"data\");\n        int num = 0;\n        for (String dLedgerPath : new String[] {null, \"\", \" \"}) {\n            DefaultMessageStore store = createStore(true, paths(dir(\"a\"), dir(\"b\")), dLedgerPath, null);\n            Thread.sleep(2000);\n            doPutMessages(store, topic, 0, 10, num);\n            num += 10;\n            Thread.sleep(500);\n            assertInDir(defaultDir, dataFiles(store).get(0));\n            Assert.assertEquals(defaultDir, store.getStorePathPhysic());\n            checkMessages(store, num);\n            shutdown(store);\n        }\n    }\n\n    @Test\n    public void testUpgradeFromMultiDirsCommitLog() throws Exception {\n        String oldPaths = paths(dir(\"old1\"), dir(\"old2\"));\n        {\n            DefaultMessageStore store = createStore(false, oldPaths, null, null);\n            doPutMessages(store, topic, 0, 1000, 0);\n            Thread.sleep(500);\n            checkMessages(store, 1000);\n            store.shutdown();\n        }\n        long dividedOffset;\n        {\n            DefaultMessageStore store = createStore(true, oldPaths, paths(dir(\"a\"), dir(\"b\")), null);\n            dividedOffset = ((DLedgerCommitLog) store.getCommitLog()).getDividedCommitlogOffset();\n            Assert.assertTrue(dividedOffset > 0);\n            Thread.sleep(2000);\n            doPutMessages(store, topic, 0, 1000, 1000);\n            Thread.sleep(500);\n            checkMessages(store, 2000);\n            shutdown(store);\n        }\n        {\n            //The read only directory holds dledger files, they must not be taken for the old commitlog\n            DefaultMessageStore store = createStore(true, oldPaths, paths(dir(\"b\"), dir(\"c\")), dir(\"a\"));\n            Assert.assertEquals(dividedOffset, ((DLedgerCommitLog) store.getCommitLog()).getDividedCommitlogOffset());\n            Thread.sleep(2000);\n            doPutMessages(store, topic, 0, 1000, 2000);\n            Thread.sleep(500);\n            checkMessages(store, 3000);\n\n            for (int i = 0; i < 20; i++) {\n                store.getCommitLog().deleteExpiredFile(0, 0, 0, true);\n            }\n            Assert.assertEquals(dividedOffset, store.getMinPhyOffset());\n            doGetMessages(store, topic, 0, 2000, 1000);\n            shutdown(store);\n        }\n    }\n\n    private String dir(String name) {\n        return base + File.separator + name;\n    }\n\n    private String paths(String... dirs) {\n        return String.join(MessageStoreConfig.MULTI_PATH_SPLITTER, dirs);\n    }\n\n    private void assertInDir(String dir, MmapFile file) {\n        Assert.assertEquals(new File(dir), new File(file.getFileName()).getParentFile());\n    }\n\n    private List<MmapFile> dataFiles(DefaultMessageStore store) {\n        DLedgerCommitLog commitLog = (DLedgerCommitLog) store.getCommitLog();\n        return ((DLedgerMmapFileStore) commitLog.getdLedgerServer().getdLedgerStore()).getDataFileList().getMappedFiles();\n    }\n\n    private void checkMessages(DefaultMessageStore store, int num) {\n        Assert.assertEquals(0, store.getMinOffsetInQueue(topic, 0));\n        Assert.assertEquals(num, store.getMaxOffsetInQueue(topic, 0));\n        Assert.assertEquals(0, store.dispatchBehindBytes());\n        doGetMessages(store, topic, 0, num, 0);\n    }\n\n    private void shutdown(DefaultMessageStore store) {\n        List<MmapFile> files = dataFiles(store);\n        store.shutdown();\n        releaseMmapFilesOnWindows(files);\n    }\n\n    private DefaultMessageStore createStore(boolean enableDLedger, String commitLogPath, String dLedgerCommitLogPath,\n        String readOnlyPath) throws Exception {\n        System.setProperty(\"dledger.disk.ratio.check\", \"0.95\");\n        System.setProperty(\"dledger.disk.ratio.clean\", \"0.95\");\n        baseDirs.add(base);\n        MessageStoreConfig storeConfig = new MessageStoreConfig();\n        storeConfig.setMappedFileSizeCommitLog(1024 * 100);\n        storeConfig.setMappedFileSizeConsumeQueue(1024);\n        storeConfig.setMaxHashSlotNum(100);\n        storeConfig.setMaxIndexNum(100 * 10);\n        storeConfig.setStorePathRootDir(base);\n        storeConfig.setStorePathCommitLog(commitLogPath);\n        storeConfig.setStorePathDLedgerCommitLog(dLedgerCommitLogPath);\n        storeConfig.setReadOnlyCommitLogStorePaths(readOnlyPath);\n\n        storeConfig.setEnableDLegerCommitLog(enableDLedger);\n        storeConfig.setdLegerGroup(group);\n        storeConfig.setdLegerPeers(peers);\n        storeConfig.setdLegerSelfId(\"n0\");\n        DefaultMessageStore store = new DefaultMessageStore(storeConfig, new BrokerStatsManager(\"DLedgerMultiPathTest\", true),\n            (topic, queueId, logicOffset, tagsCode, msgStoreTime, filterBitMap, properties) -> {\n            }, new BrokerConfig());\n        Assert.assertTrue(store.load());\n        store.start();\n        return store;\n    }\n}\n"
}
~~~

**Result 13**

~~~
Created /testbed/store/src/test/java/org/apache/rocketmq/store/dledger/DLedgerMultiPathTest.java. (A test file: usable by your checks, left out of the patch.)
~~~

#### 14. edit

~~~
{
 "path": "/testbed/store/src/main/java/org/apache/rocketmq/store/config/MessageStoreConfig.java",
 "old": "    private String storePathCommitLog = null;\n\n    private",
 "new": "    private String storePathCommitLog = null;\n\n    //The directories in which the DLedger commitlog is kept, separated by MULTI_PATH_SPLITTER.\n    //If not set, it is kept in ${storePathRootDir}/dledger-${dLegerSelfId}/data\n    @ImportantField\n    private String storePathDLedgerCommitLog = null;\n\n    //If the DLedger commitlog is kept in multiple directories, these are directories of the DLedger commitlog\n    private"
}
~~~

**Result 14**

~~~
Edited /testbed/store/src/main/java/org/apache/rocketmq/store/config/MessageStoreConfig.java (1 replacement(s)).
~~~

#### 15. edit

~~~
{
 "path": "/testbed/store/src/main/java/org/apache/rocketmq/store/config/MessageStoreConfig.java",
 "old": "        this.storePathCommitLog = storePathCommitLog;\n    }\n",
 "new": "        this.storePathCommitLog = storePathCommitLog;\n    }\n\n    public String getStorePathDLedgerCommitLog() {\n        return storePathDLedgerCommitLog;\n    }\n\n    public void setStorePathDLedgerCommitLog(String storePathDLedgerCommitLog) {\n        this.storePathDLedgerCommitLog = storePathDLedgerCommitLog;\n    }\n"
}
~~~

#### 16. bash

~~~
{
 "command": "cd /testbed; mvn -o -q -pl store -am -DfailIfNoTests=false -Dtest=DLedgerMultiPathTest test 2>&1 | grep -v \"^\\s*at \\|DEBUG\\|INFO\" | tail -40",
 "timeout_s": 900
}
~~~

**Result 15**

~~~
Edited /testbed/store/src/main/java/org/apache/rocketmq/store/config/MessageStoreConfig.java (1 replacement(s)).
~~~

**Result 16**

~~~
exit code 0, 24.7s
[ERROR] COMPILATION ERROR :
[ERROR] /testbed/store/src/test/java/org/apache/rocketmq/store/dledger/DLedgerMultiPathTest.java:[177,34] unreported exception java.io.IOException; must be caught or declared to be thrown
[ERROR] Failed to execute goal org.apache.maven.plugins:maven-compiler-plugin:3.5.1:testCompile (default-testCompile) on project rocketmq-store: Compilation failure
[ERROR] /testbed/store/src/test/java/org/apache/rocketmq/store/dledger/DLedgerMultiPathTest.java:[177,34] unreported exception java.io.IOException; must be caught or declared to be thrown
[ERROR]
[ERROR] -> [Help 1]
[ERROR]
[ERROR] To see the full stack trace of the errors, re-run Maven with the -e switch.
[ERROR] Re-run Maven using the -X switch to enable full debug logging.
[ERROR]
[ERROR] For more information about the errors and possible solutions, please read the following articles:
[ERROR] [Help 1] http://cwiki.apache.org/confluence/display/MAVEN/MojoFailureException
[ERROR]
[ERROR] After correcting the problems, you can resume the build with the command
[ERROR]   mvn <args> -rf :rocketmq-store

~~~

#### 17. edit

~~~
{
 "path": "/testbed/store/src/test/java/org/apache/rocketmq/store/dledger/DLedgerMultiPathTest.java",
 "old": "    private void shutdown(DefaultMessageStore store) {",
 "new": "    private void shutdown(DefaultMessageStore store) throws Exception {"
}
~~~

**Result 17**

~~~
Edited /testbed/store/src/test/java/org/apache/rocketmq/store/dledger/DLedgerMultiPathTest.java (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 18. bash

~~~
{
 "command": "cd /testbed; mvn -o -q -pl store -am -DfailIfNoTests=false -Dtest=DLedgerMultiPathTest test 2>&1 | grep -v \"DEBUG\\|INFO\" | grep \"ERROR\\|Tests\\|DLedgerMultiPathTest\" | head -40",
 "timeout_s": 900
}
~~~

**Result 18**

~~~
exit code 0, 26.0s
Running org.apache.rocketmq.store.dledger.DLedgerMultiPathTest
Tests run: 2, Failures: 1, Errors: 0, Skipped: 1, Time elapsed: 7.418 sec <<< FAILURE! - in org.apache.rocketmq.store.dledger.DLedgerMultiPathTest
testMultiDirsStorage(org.apache.rocketmq.store.dledger.DLedgerMultiPathTest)  Time elapsed: 7.256 sec  <<< FAILURE!
	at org.apache.rocketmq.store.dledger.DLedgerMultiPathTest.assertInDir(DLedgerMultiPathTest.java:159)
	at org.apache.rocketmq.store.dledger.DLedgerMultiPathTest.testMultiDirsStorage(DLedgerMultiPathTest.java:52)
  DLedgerMultiPathTest.testMultiDirsStorage:52->assertInDir:159 expected:</root/unitteststore/cb3ce8ab-af42-4731-8c66-9ba062ac721f/a> but was:</root/unitteststore/cb3ce8ab-af42-4731-8c66-9ba062ac721f/dledger-n0/data>
Tests run: 2, Failures: 1, Errors: 0, Skipped: 1
[ERROR] Failed to execute goal org.apache.maven.plugins:maven-surefire-plugin:2.19.1:test (default-test) on project rocketmq-store: There are test failures.
[ERROR]
[ERROR] Please refer to /testbed/store/target/surefire-reports for the individual test results.
[ERROR] -> [Help 1]
[ERROR]
[ERROR] To see the full stack trace of the errors, re-run Maven with the -e switch.
[ERROR] Re-run Maven using the -X switch to enable full debug logging.
[ERROR]
[ERROR] For more information about the errors and possible solutions, please read the following articles:
[ERROR] [Help 1] http://cwiki.apache.org/confluence/display/MAVEN/MojoFailureException
[ERROR]
[ERROR] After correcting the problems, you can resume the build with the command
[ERROR]   mvn <args> -rf :rocketmq-store

~~~

**Assistant**

~~~
Fails for the issue's reason (data goes to the single default directory). First wire up only the paths, to see whether the mixed-upgrade concern about read-only directories is real.
~~~

#### 19. edit

~~~
{
 "path": "/testbed/store/src/main/java/org/apache/rocketmq/store/dledger/DLedgerCommitLog.java",
 "old": "        dLedgerConfig.setStoreBaseDir(defaultMessageStore.getMessageStoreConfig().getStorePathRootDir());\n",
 "new": "        dLedgerConfig.setStoreBaseDir(defaultMessageStore.getMessageStoreConfig().getStorePathRootDir());\n        //If not set, DLedger keeps the data in its default directory under the store base dir\n        if (StringUtils.isNotBlank(defaultMessageStore.getMessageStoreConfig().getStorePathDLedgerCommitLog())) {\n            dLedgerConfig.setDataStorePath(defaultMessageStore.getMessageStoreConfig().getStorePathDLedgerCommitLog());\n        }\n        dLedgerConfig.setReadOnlyDataStoreDirs(defaultMessageStore.getMessageStoreConfig().getReadOnlyCommitLogStorePaths());\n"
}
~~~

**Result 19**

~~~
Edited /testbed/store/src/main/java/org/apache/rocketmq/store/dledger/DLedgerCommitLog.java (1 replacement(s)).
~~~

#### 20. edit

~~~
{
 "path": "/testbed/store/src/main/java/org/apache/rocketmq/store/dledger/DLedgerCommitLog.java",
 "old": "public class DLedgerCommitLog extends CommitLog {\n",
 "new": "public class DLedgerCommitLog extends CommitLog {\n\n    static {\n        //DLedger reads its splitter when DLedgerConfig is initialized, keep it the same as the one of the broker\n        System.setProperty(\"dLedger.multiPath.Splitter\", MessageStoreConfig.MULTI_PATH_SPLITTER);\n    }\n\n"
}
~~~

**Result 20**

~~~
Edited /testbed/store/src/main/java/org/apache/rocketmq/store/dledger/DLedgerCommitLog.java (1 replacement(s)).
~~~

#### 21. edit

~~~
{
 "path": "/testbed/store/src/main/java/org/apache/rocketmq/store/dledger/DLedgerCommitLog.java",
 "old": "import org.apache.rocketmq.store.StoreStatsService;\n",
 "new": "import org.apache.rocketmq.store.StoreStatsService;\nimport org.apache.rocketmq.store.config.MessageStoreConfig;\n"
}
~~~

**Result 21**

~~~
Edited /testbed/store/src/main/java/org/apache/rocketmq/store/dledger/DLedgerCommitLog.java (1 replacement(s)).
~~~

#### 22. edit

~~~
{
 "path": "/testbed/store/src/main/java/org/apache/rocketmq/store/dledger/DLedgerCommitLog.java",
 "old": "import org.apache.rocketmq.common.UtilAll;\n",
 "new": "import org.apache.commons.lang3.StringUtils;\nimport org.apache.rocketmq.common.UtilAll;\n"
}
~~~

**Result 22**

~~~
Edited /testbed/store/src/main/java/org/apache/rocketmq/store/dledger/DLedgerCommitLog.java (1 replacement(s)).
~~~

#### 23. bash

~~~
{
 "command": "cd /testbed; grep -n \"StringUtils;\" store/src/main/java/org/apache/rocketmq/store/*.java; for m in testMultiDirsStorage testSingleDir testDefaultDir testUpgradeFromMultiDirsCommitLog; do echo \"## $m\"; mvn -o -q -pl store -am -DfailIfNoTests=false -Dtest=DLedgerMultiPathTest#$m test 2>&1 | grep \"ERROR.*java\\|Tests run\\|DLedgerMultiPathTest\\|Error:\\|Exception\" | head -12; done",
 "timeout_s": 1500
}
~~~

**Result 23**

~~~
exit code 0, 131.1s
store/src/main/java/org/apache/rocketmq/store/DefaultMessageStore.java:46:import org.apache.commons.lang3.StringUtils;
store/src/main/java/org/apache/rocketmq/store/MultiDispatch.java:19:import org.apache.commons.lang3.StringUtils;
store/src/main/java/org/apache/rocketmq/store/MultiPathMappedFileQueue.java:24:import org.apache.commons.lang3.StringUtils;
## testMultiDirsStorage
Running org.apache.rocketmq.store.dledger.DLedgerMultiPathTest
Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 12.916 sec - in org.apache.rocketmq.store.dledger.DLedgerMultiPathTest
Tests run: 1, Failures: 0, Errors: 0, Skipped: 0
## testSingleDir
Running org.apache.rocketmq.store.dledger.DLedgerMultiPathTest
Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 9.749 sec - in org.apache.rocketmq.store.dledger.DLedgerMultiPathTest
Tests run: 1, Failures: 0, Errors: 0, Skipped: 0
## testDefaultDir
Running org.apache.rocketmq.store.dledger.DLedgerMultiPathTest
Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 18.187 sec - in org.apache.rocketmq.store.dledger.DLedgerMultiPathTest
Tests run: 1, Failures: 0, Errors: 0, Skipped: 0
## testUpgradeFromMultiDirsCommitLog
Running org.apache.rocketmq.store.dledger.DLedgerMultiPathTest
Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 17.332 sec - in org.apache.rocketmq.store.dledger.DLedgerMultiPathTest
Tests run: 1, Failures: 0, Errors: 0, Skipped: 0

~~~

**Assistant**

~~~
The upgrade test passes, but it only checks in-memory state. If the old queue also loads the DLedger files in `a`, it would delete them from disk. I'll assert on the files themselves.
~~~

#### 24. edit

~~~
{
 "path": "/testbed/store/src/test/java/org/apache/rocketmq/store/dledger/DLedgerMultiPathTest.java",
 "old": "            doGetMessages(store, topic, 0, 2000, 1000);\n            shutdown(store);",
 "new": "            doGetMessages(store, topic, 0, 2000, 1000);\n            for (MmapFile file : dataFiles(store)) {\n                Assert.assertTrue(file.getFileName(), new File(file.getFileName()).exists());\n            }\n            shutdown(store);"
}
~~~

**Result 24**

~~~
Edited /testbed/store/src/test/java/org/apache/rocketmq/store/dledger/DLedgerMultiPathTest.java (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 25. bash

~~~
{
 "command": "cd /testbed; mvn -o -q -pl store -am -DfailIfNoTests=false -Dtest=DLedgerMultiPathTest#testUpgrade* test 2>&1 | grep \"ERROR.*java\\|Tests run\\|DLedgerMultiPathTest\\|Error:\\|Exception\" | head -12",
 "timeout_s": 900
}
~~~

**Result 25**

~~~
exit code 0, 42.6s
Running org.apache.rocketmq.store.dledger.DLedgerMultiPathTest
Tests run: 1, Failures: 1, Errors: 0, Skipped: 0, Time elapsed: 16.564 sec <<< FAILURE! - in org.apache.rocketmq.store.dledger.DLedgerMultiPathTest
testUpgradeFromMultiDirsCommitLog(org.apache.rocketmq.store.dledger.DLedgerMultiPathTest)  Time elapsed: 16.038 sec  <<< FAILURE!
java.lang.AssertionError: /root/unitteststore/e45c5bc8-4be9-46f0-89ca-6e13a34c5d3c/a/00000000000001228800
	at org.apache.rocketmq.store.dledger.DLedgerMultiPathTest.testUpgradeFromMultiDirsCommitLog(DLedgerMultiPathTest.java:147)
  DLedgerMultiPathTest.testUpgradeFromMultiDirsCommitLog:147 /root/unitteststore/e45c5bc8-4be9-46f0-89ca-6e13a34c5d3c/a/00000000000001228800
Tests run: 1, Failures: 1, Errors: 0, Skipped: 0
[ERROR] [Help 1] http://cwiki.apache.org/confluence/display/MAVEN/MojoFailureException

~~~

**Assistant**

~~~
Confirmed: real data loss after an upgrade. When DLedger uses multiple directories, the read-only directories belong to it, so the old queue has to leave them alone.
~~~

#### 26. edit

~~~
{
 "path": "/testbed/store/src/main/java/org/apache/rocketmq/store/MultiPathMappedFileQueue.java",
 "old": "    private Set<String> getReadonlyPaths() {\n        String pathStr",
 "new": "    private Set<String> getReadonlyPaths() {\n        //the readonly paths hold files of the DLedger commitlog, never load (and delete) them as the old commitlog.\n        if (config.isEnableDLegerCommitLog()\n                && StringUtils.contains(config.getStorePathDLedgerCommitLog(), MessageStoreConfig.MULTI_PATH_SPLITTER)) {\n            return Collections.emptySet();\n        }\n        String pathStr"
}
~~~

**Result 26**

~~~
Edited /testbed/store/src/main/java/org/apache/rocketmq/store/MultiPathMappedFileQueue.java (1 replacement(s)).
~~~

#### 27. edit

~~~
{
 "path": "/testbed/docs/en/dledger/deploy_guide.md",
 "old": "| sendMessageThreadPoolNums | the count of sending thread, advising set equal to the cpu cores. | 16 |\n",
 "new": "| sendMessageThreadPoolNums | the count of sending thread, advising set equal to the cpu cores. | 16 |\n| storePathDLedgerCommitLog | optional, the directories of the DLedger commitlog, separated by commas. The default is ${storePathRootDir}/dledger-${dLegerSelfId}/data. If it is set on an existing DLedger node, keep the directory in use in the list. | /data1/dledger,/data2/dledger |\n| readOnlyCommitLogStorePaths | optional, the directories of the DLedger commitlog in which no new files are created, separated by commas. It takes effect only if storePathDLedgerCommitLog has multiple directories; directories of the old commitlog belong in storePathCommitLog. | /data0/dledger |\n"
}
~~~

**Result 27**

~~~
Edited /testbed/docs/en/dledger/deploy_guide.md (1 replacement(s)).
~~~

#### 28. edit

~~~
{
 "path": "/testbed/docs/cn/dledger/deploy_guide.md",
 "old": "| sendMessageThreadPoolNums | 发送线程个数，建议配置成 Cpu 核数 | 16 |\n",
 "new": "| sendMessageThreadPoolNums | 发送线程个数，建议配置成 Cpu 核数 | 16 |\n| storePathDLedgerCommitLog | 可选，DLedger commitlog 的存储目录，多个目录用逗号分隔；默认为 ${storePathRootDir}/dledger-${dLegerSelfId}/data。已有的 DLedger 节点配置该项时，需要保留正在使用的目录 | /data1/dledger,/data2/dledger |\n| readOnlyCommitLogStorePaths | 可选，DLedger commitlog 的只读目录，不会在其中创建新文件，多个目录用逗号分隔；仅当 storePathDLedgerCommitLog 配置了多个目录时生效，旧 commitlog 的目录应配置在 storePathCommitLog 中 | /data0/dledger |\n"
}
~~~

**Result 28**

~~~
Edited /testbed/docs/cn/dledger/deploy_guide.md (1 replacement(s)).
~~~

#### 29. bash

~~~
{
 "command": "cd /testbed; mvn -o -pl store -am -DfailIfNoTests=false -Dtest='org.apache.rocketmq.store.**.*Test' test 2>&1 | grep \"ERROR\\|Tests run\\|FAIL\\|BUILD\\|checkstyle\\|WARN.*java\" | head -60\necho \"## splitter\"; CP=$(find ~/.m2/repository -name \"*.jar\" | grep -v \"org/apache/rocketmq\\|maven\\|surefire\\|plexus\" | tr '\\n' ':'); java -Drocketmq.broker.multiPathSplitter=';' -cp store/target/test-classes:store/target/classes:common/target/classes:remoting/target/classes:logging/target/classes:$CP org.junit.runner.JUnitCore org.apache.rocketmq.store.dledger.DLedgerMultiPathTest 2>&1 | grep -v DEBUG | tail -15\ngit status --short",
 "timeout_s": 1800
}
~~~

**Result 29**

~~~
exit code 0, 321.2s
[WARNING] /testbed/store/src/main/java/org/apache/rocketmq/store/MappedFile.java:[44,18] sun.nio.ch.DirectBuffer is internal proprietary API and may be removed in a future release
[WARNING] /testbed/store/src/main/java/org/apache/rocketmq/store/TransientStorePool.java:[29,18] sun.nio.ch.DirectBuffer is internal proprietary API and may be removed in a future release
[WARNING] /testbed/store/src/main/java/org/apache/rocketmq/store/MappedFile.java:[569,32] sun.nio.ch.DirectBuffer is internal proprietary API and may be removed in a future release
[WARNING] /testbed/store/src/main/java/org/apache/rocketmq/store/MappedFile.java:[584,32] sun.nio.ch.DirectBuffer is internal proprietary API and may be removed in a future release
[WARNING] /testbed/store/src/main/java/org/apache/rocketmq/store/TransientStorePool.java:[53,36] sun.nio.ch.DirectBuffer is internal proprietary API and may be removed in a future release
[WARNING] /testbed/store/src/main/java/org/apache/rocketmq/store/TransientStorePool.java:[63,36] sun.nio.ch.DirectBuffer is internal proprietary API and may be removed in a future release
[WARNING] /testbed/store/src/main/java/org/apache/rocketmq/store/DefaultMessageStore.java:[1453,27] recoverAbnormally(long) in org.apache.rocketmq.store.CommitLog has been deprecated
[WARNING] /testbed/store/src/main/java/org/apache/rocketmq/store/dledger/DLedgerCommitLog.java:[107,22] setPreferredLeaderId(java.lang.String) in io.openmessaging.storage.dledger.DLedgerConfig has been deprecated
[WARNING] /testbed/store/src/main/java/org/apache/rocketmq/store/dledger/DLedgerCommitLog.java:[334,17] recoverAbnormally(long) in org.apache.rocketmq.store.CommitLog has been deprecated
Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 9.451 sec - in org.apache.rocketmq.store.BatchPutMessageTest
Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 13.116 sec - in org.apache.rocketmq.store.schedule.ScheduleMessageServiceTest
Tests run: 4, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 9.826 sec - in org.apache.rocketmq.store.ConsumeQueueTest
Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 49.014 sec - in org.apache.rocketmq.store.HATest
Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0 sec - in org.apache.rocketmq.store.StoreCheckpointTest
Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 15.251 sec - in org.apache.rocketmq.store.FlushDiskWatcherTest
Tests run: 7, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 18.708 sec - in org.apache.rocketmq.store.DefaultMessageStoreCleanFilesTest
Tests run: 4, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.069 sec - in org.apache.rocketmq.store.AppendCallbackTest
Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.004 sec - in org.apache.rocketmq.store.MappedFileTest
Tests run: 3, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.97 sec - in org.apache.rocketmq.store.MultiDispatchTest
Tests run: 3, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 29.162 sec - in org.apache.rocketmq.store.dledger.MixCommitlogTest
Tests run: 8, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 49.734 sec - in org.apache.rocketmq.store.dledger.DLedgerCommitlogTest
Tests run: 4, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 36.77 sec - in org.apache.rocketmq.store.dledger.DLedgerMultiPathTest
Tests run: 19, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 30.088 sec - in org.apache.rocketmq.store.DefaultMessageStoreTest
Tests run: 6, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 2.099 sec - in org.apache.rocketmq.store.ConsumeQueueExtTest
Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.054 sec - in org.apache.rocketmq.store.index.IndexFileTest
Tests run: 8, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.065 sec - in org.apache.rocketmq.store.MappedFileQueueTest
Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 2.257 sec - in org.apache.rocketmq.store.ScheduleMessageServiceTest
Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 1.167 sec - in org.apache.rocketmq.store.DefaultMessageStoreShutDownTest
Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.511 sec - in org.apache.rocketmq.store.ha.WaitNotifyObjectTest
Tests run: 4, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.28 sec - in org.apache.rocketmq.store.MultiPathMappedFileQueueTest
Tests run: 3, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.287 sec - in org.apache.rocketmq.store.StoreStatsServiceTest
Tests run: 89, Failures: 0, Errors: 0, Skipped: 0
[INFO] BUILD SUCCESS
## splitter
JUnit version 3.8.1
.SLF4J: The requested version 1.7.16 by your slf4j binding is not compatible with [1.5.5, 1.5.6]
SLF4J: See http://www.slf4j.org/codes.html#version_mismatch for further details.
...
Time: 38.424

OK (4 tests)

 M docs/cn/dledger/deploy_guide.md
 M docs/en/dledger/deploy_guide.md
 M pom.xml
 M store/src/main/java/org/apache/rocketmq/store/MultiPathMappedFileQueue.java
 M store/src/main/java/org/apache/rocketmq/store/config/MessageStoreConfig.java
 M store/src/main/java/org/apache/rocketmq/store/dledger/DLedgerCommitLog.java
?? store/src/test/java/org/apache/rocketmq/store/dledger/DLedgerMultiPathTest.java

~~~

**Assistant**

~~~
A DLedger broker can now keep its commitlog in several directories. All 89 tests in the store module pass, including 4 new ones. The DLedger dependency was already at 0.2.4, which supports multiple directories, so what was missing was the RocketMQ side.

**What changed**
- **New setting:** `storePathDLedgerCommitLog` in `MessageStoreConfig` takes a list of directories, separated like the other multi-path settings. If it is unset or blank, data stays in `<storePathRootDir>/dledger-<selfId>/data`, so existing brokers are unaffected. I kept it separate from `storePathCommitLog` because that one still points to the old, pre-DLedger commitlog on upgraded brokers.
- **`DLedgerCommitLog`:** it passes the directories and the existing `readOnlyCommitLogStorePaths` to DLedger. It also makes DLedger use the broker's path separator, so a custom `rocketmq.broker.multiPathSplitter` works; the new tests also pass with `;`.
- **`MultiPathMappedFileQueue`:** when DLedger uses several directories, the read-only ones now belong to DLedger only. Without this, a broker upgraded from multi-directory master-slave storage treated the DLedger files there as old commitlog and deleted them from disk. A new test reproduced that before the fix.
- **Docs:** both settings are described in the English and Chinese DLedger deploy guides.

**Tests:** the new `DLedgerMultiPathTest` covers:
- spreading files across directories
- restarting with read-only and added directories
- a single custom directory
- the default location
- the upgrade from multi-directory master-slave storage

**Before you merge**
- The issue doesn't name the setting, so `storePathDLedgerCommitLog` is my choice.
- Changing the directories needs a broker restart.
- When setting it on an existing DLedger node, keep the directory already in use in the list.
- With several DLedger directories, old commitlog directories must be listed in `storePathCommitLog`, not in the read-only setting.
~~~

Session completed.
