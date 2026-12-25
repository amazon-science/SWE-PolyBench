# apache__rocketmq-1636

Local evaluation result: unresolved.

Submitted patch SHA-256: `2d82c5bbe67bab14a72779d4dcd18becf966c460a4f1c92d964d5f9c66d611fa`

## Submitted run

Claude Code 2.1.355 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
git log --oneline | head -5; git status --short | head; grep -rnE "Byte\.MAX_VALUE|CHARACTER_MAX_LENGTH|TOPIC_MAX_LENGTH|\b(127|255)\b" --include=*.java . | grep -v "127\.0" | head -80
~~~

**Result 1**

~~~
exit code 0, 0.3s
44569e4d fix(PullConsumer) fix the namespace issue of pull consumer's consumerGroup
0bddfe50 test(PullConsumer) add seek to beigin/end unit test
a56bec81 feat(PullConsumer) support begin/end seek support for  pull consumer
c3b7d186 [maven-release-plugin] prepare for next development iteration
d1b4e47c [maven-release-plugin] prepare release rocketmq-all-4.6.0
 M pom.xml
./common/src/main/java/org/apache/rocketmq/common/UtilAll.java:425:        //10.0.0.0~10.255.255.255
./common/src/main/java/org/apache/rocketmq/common/UtilAll.java:426:        //172.16.0.0~172.31.255.255
./common/src/main/java/org/apache/rocketmq/common/UtilAll.java:427:        //192.168.0.0~192.168.255.255
./broker/src/main/java/org/apache/rocketmq/broker/processor/SendMessageProcessor.java:513:        if (requestHeader.getTopic().length() > Byte.MAX_VALUE) {
./broker/src/main/java/org/apache/rocketmq/broker/processor/AbstractSendMessageProcessor.java:145:        if (requestHeader.getTopic().length() > Byte.MAX_VALUE) {
./acl/src/main/java/org/apache/rocketmq/acl/plain/RemoteAddressStrategyFactory.java:179:                setValue(0, 255);
./acl/src/main/java/org/apache/rocketmq/acl/common/AclUtils.java:171:        return num >= 0 && num <= 255;
./acl/src/test/java/org/apache/rocketmq/acl/plain/RemoteAddressStrategyTest.java:261:        rangeNetaddressStrategyTest(remoteAddressStrategy, head, 0, 255, true);
./acl/src/test/java/org/apache/rocketmq/acl/plain/RemoteAddressStrategyTest.java:267:        plainAccessResource.setWhiteRemoteAddress("127.*.*.*");
./acl/src/test/java/org/apache/rocketmq/acl/plain/RemoteAddressStrategyTest.java:269:        rangeNetaddressStrategyTest(remoteAddressStrategy, head, 0, 255, true);
./acl/src/test/java/org/apache/rocketmq/acl/plain/RemoteAddressStrategyTest.java:271:        plainAccessResource.setWhiteRemoteAddress("127.1-150.*.*");
./acl/src/test/java/org/apache/rocketmq/acl/plain/RemoteAddressStrategyTest.java:324:                rangeNetaddressStrategyTest(remoteAddressStrategy, newHead, 0, 255, false);
./filter/src/test/java/org/apache/rocketmq/filter/BloomFilterTest.java:151:            String str = randomString((new Random(System.nanoTime())).nextInt(127) + 10);
./store/src/main/java/org/apache/rocketmq/store/DefaultMessageStore.java:380:        if (msg.getTopic().length() > Byte.MAX_VALUE) {
./store/src/main/java/org/apache/rocketmq/store/DefaultMessageStore.java:436:        if (messageExtBatch.getTopic().length() > Byte.MAX_VALUE) {
./client/src/main/java/org/apache/rocketmq/client/Validators.java:35:    public static final int CHARACTER_MAX_LENGTH = 255;
./client/src/main/java/org/apache/rocketmq/client/Validators.java:57:        if (group.length() > CHARACTER_MAX_LENGTH) {
./client/src/main/java/org/apache/rocketmq/client/Validators.java:58:            throw new MQClientException("the specified group is longer than group max length 255.", null);
./client/src/main/java/org/apache/rocketmq/client/Validators.java:120:        if (topic.length() > CHARACTER_MAX_LENGTH) {
./client/src/main/java/org/apache/rocketmq/client/Validators.java:121:            throw new MQClientException("The specified topic is longer than topic max length 255.", null);
./client/src/test/java/org/apache/rocketmq/client/ValidatorsTest.java:74:        String tooLongTopic = StringUtils.rightPad("TooLongTopic", Validators.CHARACTER_MAX_LENGTH + 1, "_");
./client/src/test/java/org/apache/rocketmq/client/ValidatorsTest.java:75:        assertThat(tooLongTopic.length()).isGreaterThan(Validators.CHARACTER_MAX_LENGTH);
./client/src/test/java/org/apache/rocketmq/client/ValidatorsTest.java:80:            assertThat(e).hasMessageStartingWith("The specified topic is longer than topic max length 255.");

~~~

#### 2. bash

~~~
grep -rnE "opic(Data|Bytes)?(\(\))?\.length|topicLength|topicLen|\(byte\) *topic" --include=*.java . | head -120
~~~

**Result 2**

~~~
exit code 0, 0.1s
./common/src/main/java/org/apache/rocketmq/common/message/MessageDecoder.java:125:        int topicLengthPosition = bodySizePosition + 4 + byteBuffer.getInt(bodySizePosition);
./common/src/main/java/org/apache/rocketmq/common/message/MessageDecoder.java:127:        byte topicLength = byteBuffer.get(topicLengthPosition);
./common/src/main/java/org/apache/rocketmq/common/message/MessageDecoder.java:129:        short propertiesLength = byteBuffer.getShort(topicLengthPosition + 1 + topicLength);
./common/src/main/java/org/apache/rocketmq/common/message/MessageDecoder.java:131:        byteBuffer.position(topicLengthPosition + 1 + topicLength + 2);
./common/src/main/java/org/apache/rocketmq/common/message/MessageDecoder.java:158:        byte topicLen = (byte) topics.length;
./common/src/main/java/org/apache/rocketmq/common/message/MessageDecoder.java:190:                + 1 + topicLen // 15 TOPIC
./common/src/main/java/org/apache/rocketmq/common/message/MessageDecoder.java:255:        byteBuffer.put(topicLen);
./common/src/main/java/org/apache/rocketmq/common/message/MessageDecoder.java:361:            byte topicLen = byteBuffer.get();
./common/src/main/java/org/apache/rocketmq/common/message/MessageDecoder.java:362:            byte[] topic = new byte[(int) topicLen];
./broker/src/main/java/org/apache/rocketmq/broker/processor/SendMessageProcessor.java:513:        if (requestHeader.getTopic().length() > Byte.MAX_VALUE) {
./broker/src/main/java/org/apache/rocketmq/broker/processor/SendMessageProcessor.java:515:            response.setRemark("message topic length too long " + requestHeader.getTopic().length());
./broker/src/main/java/org/apache/rocketmq/broker/processor/AbstractSendMessageProcessor.java:145:        if (requestHeader.getTopic().length() > Byte.MAX_VALUE) {
./broker/src/main/java/org/apache/rocketmq/broker/processor/AbstractSendMessageProcessor.java:146:            log.warn("putMessage message topic length too long {}", requestHeader.getTopic().length());
./example/src/main/java/org/apache/rocketmq/example/batch/SplitBatchProducer.java:71:            int tmpSize = message.getTopic().length() + message.getBody().length;
./store/src/main/java/org/apache/rocketmq/store/dledger/DLedgerCommitLog.java:648:            final int topicLength = topicData.length;
./store/src/main/java/org/apache/rocketmq/store/dledger/DLedgerCommitLog.java:652:            final int msgLen = calMsgLength(msgInner.getSysFlag(), bodyLength, topicLength, propertiesLength);
./store/src/main/java/org/apache/rocketmq/store/dledger/DLedgerCommitLog.java:699:            this.msgStoreItemMemory.put((byte) topicLength);
./store/src/main/java/org/apache/rocketmq/store/DefaultMessageStore.java:380:        if (msg.getTopic().length() > Byte.MAX_VALUE) {
./store/src/main/java/org/apache/rocketmq/store/DefaultMessageStore.java:381:            log.warn("putMessage message topic length too long " + msg.getTopic().length());
./store/src/main/java/org/apache/rocketmq/store/DefaultMessageStore.java:436:        if (messageExtBatch.getTopic().length() > Byte.MAX_VALUE) {
./store/src/main/java/org/apache/rocketmq/store/DefaultMessageStore.java:437:            log.warn("PutMessages topic length too long " + messageExtBatch.getTopic().length());
./store/src/main/java/org/apache/rocketmq/store/CommitLog.java:312:            byte topicLen = byteBuffer.get();
./store/src/main/java/org/apache/rocketmq/store/CommitLog.java:313:            byteBuffer.get(bytesContent, 0, topicLen);
./store/src/main/java/org/apache/rocketmq/store/CommitLog.java:314:            String topic = new String(bytesContent, 0, topicLen, MessageDecoder.CHARSET_UTF8);
./store/src/main/java/org/apache/rocketmq/store/CommitLog.java:354:            int readLength = calMsgLength(sysFlag, bodyLen, topicLen, propertiesLength);
./store/src/main/java/org/apache/rocketmq/store/CommitLog.java:362:                    "[BUG]read total count not equals msg total size. totalSize={}, readTotalCount={}, bodyLen={}, topicLen={}, propertiesLength={}",
./store/src/main/java/org/apache/rocketmq/store/CommitLog.java:363:                    totalSize, readLength, bodyLen, topicLen, propertiesLength);
./store/src/main/java/org/apache/rocketmq/store/CommitLog.java:387:    protected static int calMsgLength(int sysFlag, int bodyLength, int topicLength, int propertiesLength) {
./store/src/main/java/org/apache/rocketmq/store/CommitLog.java:405:            + 1 + topicLength //TOPIC
./store/src/main/java/org/apache/rocketmq/store/CommitLog.java:1298:            final int topicLength = topicData.length;
./store/src/main/java/org/apache/rocketmq/store/CommitLog.java:1302:            final int msgLen = calMsgLength(msgInner.getSysFlag(), bodyLength, topicLength, propertiesLength);
./store/src/main/java/org/apache/rocketmq/store/CommitLog.java:1363:            this.msgStoreItemMemory.put((byte) topicLength);
./store/src/main/java/org/apache/rocketmq/store/CommitLog.java:1535:                final int topicLength = topicData.length;
./store/src/main/java/org/apache/rocketmq/store/CommitLog.java:1537:                final int msgLen = calMsgLength(messageExtBatch.getSysFlag(), bodyLen, topicLength, propertiesLen);
./store/src/main/java/org/apache/rocketmq/store/CommitLog.java:1587:                this.msgBatchMemory.put((byte) topicLength);
./store/src/test/java/org/apache/rocketmq/store/BatchPutMessageTest.java:100:            final int topicLength = topicData.length;
./store/src/test/java/org/apache/rocketmq/store/BatchPutMessageTest.java:101:            msgLengthArr[j] = calMsgLength(msg.getBody().length, topicLength, propertiesLength) + msgLengthArr[j - 1];
./store/src/test/java/org/apache/rocketmq/store/BatchPutMessageTest.java:148:            final int topicLength = topicData.length;
./store/src/test/java/org/apache/rocketmq/store/BatchPutMessageTest.java:149:            msgLengthArr[j] = calIPv6HostMsgLength(msg.getBody().length, topicLength, propertiesLength) + msgLengthArr[j - 1];
./store/src/test/java/org/apache/rocketmq/store/BatchPutMessageTest.java:181:    private int calMsgLength(int bodyLength, int topicLength, int propertiesLength) {
./store/src/test/java/org/apache/rocketmq/store/BatchPutMessageTest.java:197:                + 1 + topicLength //TOPIC
./store/src/test/java/org/apache/rocketmq/store/BatchPutMessageTest.java:203:    private int calIPv6HostMsgLength(int bodyLength, int topicLength, int propertiesLength) {
./store/src/test/java/org/apache/rocketmq/store/BatchPutMessageTest.java:219:            + 1 + topicLength //TOPIC
./store/src/test/java/org/apache/rocketmq/store/DefaultMessageStoreTest.java:616:        int topicLenIndex = (int) offset + 84 + bodyLen + 4;
./store/src/test/java/org/apache/rocketmq/store/DefaultMessageStoreTest.java:617:        mappedByteBuffer.position(topicLenIndex);
./client/src/main/java/org/apache/rocketmq/client/Validators.java:120:        if (topic.length() > CHARACTER_MAX_LENGTH) {
./client/src/test/java/org/apache/rocketmq/client/ValidatorsTest.java:75:        assertThat(tooLongTopic.length()).isGreaterThan(Validators.CHARACTER_MAX_LENGTH);

~~~

#### 3. bash

~~~
cd store/src/main/java/org/apache/rocketmq/store; sed -n 365,480p DefaultMessageStore.java; echo =====; sed -n 225,420p CommitLog.java; echo =====; sed -n 1275,1320p CommitLog.java; sed -n 1355,1370p CommitLog.java; echo ====; sed -n 1485,1625p CommitLog.java; echo ===; sed -n 600,710p dledger/DLedgerCommitLog.java
~~~

**Result 3**

~~~
exit code 0, 0.2s

            return new PutMessageResult(PutMessageStatus.SERVICE_NOT_AVAILABLE, null);
        }

        if (!this.runningFlags.isWriteable()) {
            long value = this.printTimes.getAndIncrement();
            if ((value % 50000) == 0) {
                log.warn("message store is not writeable, so putMessage is forbidden " + this.runningFlags.getFlagBits());
            }

            return new PutMessageResult(PutMessageStatus.SERVICE_NOT_AVAILABLE, null);
        } else {
            this.printTimes.set(0);
        }

        if (msg.getTopic().length() > Byte.MAX_VALUE) {
            log.warn("putMessage message topic length too long " + msg.getTopic().length());
            return new PutMessageResult(PutMessageStatus.MESSAGE_ILLEGAL, null);
        }

        if (msg.getPropertiesString() != null && msg.getPropertiesString().length() > Short.MAX_VALUE) {
            log.warn("putMessage message properties length too long " + msg.getPropertiesString().length());
            return new PutMessageResult(PutMessageStatus.PROPERTIES_SIZE_EXCEEDED, null);
        }

        if (this.isOSPageCacheBusy()) {
            return new PutMessageResult(PutMessageStatus.OS_PAGECACHE_BUSY, null);
        }

        long beginTime = this.getSystemClock().now();
        PutMessageResult result = this.commitLog.putMessage(msg);

        long elapsedTime = this.getSystemClock().now() - beginTime;
        if (elapsedTime > 500) {
            log.warn("putMessage not in lock elapsed time(ms)={}, bodyLength={}", elapsedTime, msg.getBody().length);
        }
        this.storeStatsService.setPutMessageEntireTimeMax(elapsedTime);

        if (null == result || !result.isOk()) {
            this.storeStatsService.getPutMessageFailedTimes().incrementAndGet();
        }

        return result;
    }

    public PutMessageResult putMessages(MessageExtBatch messageExtBatch) {
        if (this.shutdown) {
            log.warn("DefaultMessageStore has shutdown, so putMessages is forbidden");
            return new PutMessageResult(PutMessageStatus.SERVICE_NOT_AVAILABLE, null);
        }

        if (BrokerRole.SLAVE == this.messageStoreConfig.getBrokerRole()) {
            long value = this.printTimes.getAndIncrement();
            if ((value % 50000) == 0) {
                log.warn("DefaultMessageStore is in slave mode, so putMessages is forbidden ");
            }

            return new PutMessageResult(PutMessageStatus.SERVICE_NOT_AVAILABLE, null);
        }

        if (!this.runningFlags.isWriteable()) {
            long value = this.printTimes.getAndIncrement();
            if ((value % 50000) == 0) {
                log.warn("DefaultMessageStore is not writable, so putMessages is forbidden " + this.runningFlags.getFlagBits());
            }

            return new PutMessageResult(PutMessageStatus.SERVICE_NOT_AVAILABLE, null);
        } else {
            this.printTimes.set(0);
        }

        if (messageExtBatch.getTopic().length() > Byte.MAX_VALUE) {
            log.warn("PutMessages topic length too long " + messageExtBatch.getTopic().length());
            return new PutMessageResult(PutMessageStatus.MESSAGE_ILLEGAL, null);
        }

        if (messageExtBatch.getBody().length > messageStoreConfig.getMaxMessageSize()) {
            log.warn("PutMessages body length too long " + messageExtBatch.getBody().length);
            return new PutMessageResult(PutMessageStatus.MESSAGE_ILLEGAL, null);
        }

        if (this.isOSPageCacheBusy()) {
            return new PutMessageResult(PutMessageStatus.OS_PAGECACHE_BUSY, null);
        }

        long beginTime = this.getSystemClock().now();
        PutMessageResult result = this.commitLog.putMessages(messageExtBatch);

        long elapsedTime = this.getSystemClock().now() - beginTime;
        if (elapsedTime > 500) {
            log.warn("not in lock elapsed time(ms)={}, bodyLength={}", elapsedTime, messageExtBatch.getBody().length);
        }
        this.storeStatsService.setPutMessageEntireTimeMax(elapsedTime);

        if (null == result || !result.isOk()) {
            this.storeStatsService.getPutMessageFailedTimes().incrementAndGet();
        }

        return result;
    }

    @Override
    public boolean isOSPageCacheBusy() {
        long begin = this.getCommitLog().getBeginTimeInLock();
        long diff = this.systemClock.now() - begin;

        return diff < 10000000
            && diff > this.messageStoreConfig.getOsPageCacheBusyTimeOutMills();
    }

    @Override
    public long lockTimeMills() {
        return this.commitLog.lockTimeMills();
    }

    public SystemClock getSystemClock() {
=====

    public DispatchRequest checkMessageAndReturnSize(java.nio.ByteBuffer byteBuffer, final boolean checkCRC) {
        return this.checkMessageAndReturnSize(byteBuffer, checkCRC, true);
    }

    private void doNothingForDeadCode(final Object obj) {
        if (obj != null) {
            log.debug(String.valueOf(obj.hashCode()));
        }
    }

    /**
     * check the message and returns the message size
     *
     * @return 0 Come the end of the file // >0 Normal messages // -1 Message checksum failure
     */
    public DispatchRequest checkMessageAndReturnSize(java.nio.ByteBuffer byteBuffer, final boolean checkCRC,
        final boolean readBody) {
        try {
            // 1 TOTAL SIZE
            int totalSize = byteBuffer.getInt();

            // 2 MAGIC CODE
            int magicCode = byteBuffer.getInt();
            switch (magicCode) {
                case MESSAGE_MAGIC_CODE:
                    break;
                case BLANK_MAGIC_CODE:
                    return new DispatchRequest(0, true /* success */);
                default:
                    log.warn("found a illegal magic code 0x" + Integer.toHexString(magicCode));
                    return new DispatchRequest(-1, false /* success */);
            }

            byte[] bytesContent = new byte[totalSize];

            int bodyCRC = byteBuffer.getI
...[10259 characters omitted]...
ageSysFlag.BORNHOST_V6_FLAG) == 0 ? 4 + 4 : 16 + 4;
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

                // Exceeds the maximum message
                if (msgLen > this.maxMessageSize) {
                    CommitLog.log.warn("message size exceeded, msg total size: " + msgLen + ", msg body size: " + bodyLen
                        + ", maxMessageSize: " + this.maxMessageSize);
                    throw new RuntimeException("message size exceeded");
                }

                totalMsgLen += msgLen;
                // Determines whether there is sufficient free space
                if (totalMsgLen > maxMessageSize) {
                    throw new RuntimeException("message size exceeded");
                }

                // 1 TOTALSIZE
                this.msgBatchMemory.putInt(msgLen);
                // 2 MAGICCODE
                this.msgBatchMemory.putInt(CommitLog.MESSAGE_MAGIC_CODE);
                // 3 BODYCRC
                this.msgBatchMemory.putInt(bodyCrc);
                // 4 QUEUEID
                this.msgBatchMemory.putInt(messageExtBatch.getQueueId());
                // 5 FLAG
                this.msgBatchMemory.putInt(flag);
                // 6 QUEUEOFFSET
                this.msgBatchMemory.putLong(0);
                // 7 PHYSICALOFFSET
                this.msgBatchMemory.putLong(0);
                // 8 SYSFLAG
                this.msgBatchMemory.putInt(messageExtBatch.getSysFlag());
                // 9 BORNTIMESTAMP
                this.msgBatchMemory.putLong(messageExtBatch.getBornTimestamp());
                // 10 BORNHOST
                this.resetByteBuffer(bornHostHolder, bornHostLength);
                this.msgBatchMemory.put(messageExtBatch.getBornHostBytes(bornHostHolder));
                // 11 STORETIMESTAMP
                this.msgBatchMemory.putLong(messageExtBatch.getStoreTimestamp());
                // 12 STOREHOSTADDRESS
                this.resetByteBuffer(storeHostHolder, storeHostLength);
                this.msgBatchMemory.put(messageExtBatch.getStoreHostBytes(storeHostHolder));
                // 13 RECONSUMETIMES
                this.msgBatchMemory.putInt(messageExtBatch.getReconsumeTimes());
                // 14 Prepared Transaction Offset, batch does not support transaction
                this.msgBatchMemory.putLong(0);
                // 15 BODY
                this.msgBatchMemory.putInt(bodyLen);
                if (bodyLen > 0)
                    this.msgBatchMemory.put(messagesByteBuff.array(), bodyPos, bodyLen);
                // 16 TOPIC
                this.msgBatchMemory.put((byte) topicLength);
                this.msgBatchMemory.put(topicData);
                // 17 PROPERTIES
                this.msgBatchMemory.putShort(propertiesLen);
                if (propertiesLen > 0)
                    this.msgBatchMemory.put(messagesByteBuff.array(), propertiesPos, propertiesLen);
            }
            msgBatchMemory.flip();
            return msgBatchMemory;
        }

        private void resetByteBuffer(final ByteBuffer byteBuffer, final int limit) {
            byteBuffer.flip();
            byteBuffer.limit(limit);
        }

    }
}
===

            int bornHostLength = (sysflag & MessageSysFlag.BORNHOST_V6_FLAG) == 0 ? 4 + 4 : 16 + 4;
            int storeHostLength = (sysflag & MessageSysFlag.STOREHOSTADDRESS_V6_FLAG) == 0 ? 4 + 4 : 16 + 4;
            ByteBuffer bornHostHolder = ByteBuffer.allocate(bornHostLength);
            ByteBuffer storeHostHolder = ByteBuffer.allocate(storeHostLength);

            // Record ConsumeQueue information
            keyBuilder.setLength(0);
            keyBuilder.append(msgInner.getTopic());
            keyBuilder.append('-');
            keyBuilder.append(msgInner.getQueueId());
            String key = keyBuilder.toString();

            Long queueOffset = DLedgerCommitLog.this.topicQueueTable.get(key);
            if (null == queueOffset) {
                queueOffset = 0L;
                DLedgerCommitLog.this.topicQueueTable.put(key, queueOffset);
            }

            // Transaction messages that require special handling
            final int tranType = MessageSysFlag.getTransactionValue(msgInner.getSysFlag());
            switch (tranType) {
                // Prepared and Rollback message is not consumed, will not enter the
                // consumer queuec
                case MessageSysFlag.TRANSACTION_PREPARED_TYPE:
                case MessageSysFlag.TRANSACTION_ROLLBACK_TYPE:
                    queueOffset = 0L;
                    break;
                case MessageSysFlag.TRANSACTION_NOT_TYPE:
                case MessageSysFlag.TRANSACTION_COMMIT_TYPE:
                default:
                    break;
            }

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

            // Exceeds the maximum message
            if (msgLen > this.maxMessageSize) {
                DLedgerCommitLog.log.warn("message size exceeded, msg total size: " + msgLen + ", msg body size: " + bodyLength
                    + ", maxMessageSize: " + this.maxMessageSize);
                return new EncodeResult(AppendMessageStatus.MESSAGE_SIZE_EXCEEDED, null, key);
            }
            // Initialization of storage space
            this.resetByteBuffer(msgStoreItemMemory, msgLen);
            // 1 TOTALSIZE
            this.msgStoreItemMemory.putInt(msgLen);
            // 2 MAGICCODE
            this.msgStoreItemMemory.putInt(DLedgerCommitLog.MESSAGE_MAGIC_CODE);
            // 3 BODYCRC
            this.msgStoreItemMemory.putInt(msgInner.getBodyCRC());
            // 4 QUEUEID
            this.msgStoreItemMemory.putInt(msgInner.getQueueId());
            // 5 FLAG
            this.msgStoreItemMemory.putInt(msgInner.getFlag());
            // 6 QUEUEOFFSET
            this.msgStoreItemMemory.putLong(queueOffset);
            // 7 PHYSICALOFFSET
            this.msgStoreItemMemory.putLong(wroteOffset);
            // 8 SYSFLAG
            this.msgStoreItemMemory.putInt(msgInner.getSysFlag());
            // 9 BORNTIMESTAMP
            this.msgStoreItemMemory.putLong(msgInner.getBornTimestamp());
            // 10 BORNHOST
            this.resetByteBuffer(bornHostHolder, bornHostLength);
            this.msgStoreItemMemory.put(msgInner.getBornHostBytes(bornHostHolder));
            // 11 STORETIMESTAMP
            this.msgStoreItemMemory.putLong(msgInner.getStoreTimestamp());
            // 12 STOREHOSTADDRESS
            this.resetByteBuffer(storeHostHolder, storeHostLength);
            this.msgStoreItemMemory.put(msgInner.getStoreHostBytes(storeHostHolder));
            //this.msgBatchMemory.put(msgInner.getStoreHostBytes());
            // 13 RECONSUMETIMES
            this.msgStoreItemMemory.putInt(msgInner.getReconsumeTimes());
            // 14 Prepared Transaction Offset
            this.msgStoreItemMemory.putLong(msgInner.getPreparedTransactionOffset());
            // 15 BODY
            this.msgStoreItemMemory.putInt(bodyLength);
            if (bodyLength > 0) {
                this.msgStoreItemMemory.put(msgInner.getBody());
            }
            // 16 TOPIC
            this.msgStoreItemMemory.put((byte) topicLength);
            this.msgStoreItemMemory.put(topicData);
            // 17 PROPERTIES
            this.msgStoreItemMemory.putShort((short) propertiesLength);
            if (propertiesLength > 0) {
                this.msgStoreItemMemory.put(propertiesData);
            }
            byte[] data = new byte[msgLen];
            this.msgStoreItemMemory.clear();
            this.msgStoreItemMemory.get(data);
            return new EncodeResult(AppendMessageStatus.PUT_OK, data, key);
        }

~~~

#### 4. bash

~~~
sed -n 35,460p common/src/main/java/org/apache/rocketmq/common/message/MessageDecoder.java
~~~

**Result 4**

~~~
exit code 0, 0.2s

    public final static Charset CHARSET_UTF8 = Charset.forName("UTF-8");
    public final static int MESSAGE_MAGIC_CODE_POSTION = 4;
    public final static int MESSAGE_FLAG_POSTION = 16;
    public final static int MESSAGE_PHYSIC_OFFSET_POSTION = 28;
    //    public final static int MESSAGE_STORE_TIMESTAMP_POSTION = 56;
    public final static int MESSAGE_MAGIC_CODE = -626843481;
    public static final char NAME_VALUE_SEPARATOR = 1;
    public static final char PROPERTY_SEPARATOR = 2;
    public static final int PHY_POS_POSITION = 4 + 4 + 4 + 4 + 4 + 8;
    public static final int SYSFLAG_POSITION = 4 + 4 + 4 + 4 + 4 + 8 + 8;
//    public static final int BODY_SIZE_POSITION = 4 // 1 TOTALSIZE
//        + 4 // 2 MAGICCODE
//        + 4 // 3 BODYCRC
//        + 4 // 4 QUEUEID
//        + 4 // 5 FLAG
//        + 8 // 6 QUEUEOFFSET
//        + 8 // 7 PHYSICALOFFSET
//        + 4 // 8 SYSFLAG
//        + 8 // 9 BORNTIMESTAMP
//        + 8 // 10 BORNHOST
//        + 8 // 11 STORETIMESTAMP
//        + 8 // 12 STOREHOSTADDRESS
//        + 4 // 13 RECONSUMETIMES
//        + 8; // 14 Prepared Transaction Offset

    public static String createMessageId(final ByteBuffer input, final ByteBuffer addr, final long offset) {
        input.flip();
        int msgIDLength = addr.limit() == 8 ? 16 : 28;
        input.limit(msgIDLength);

        input.put(addr);
        input.putLong(offset);

        return UtilAll.bytes2string(input.array());
    }

    public static String createMessageId(SocketAddress socketAddress, long transactionIdhashCode) {
        InetSocketAddress inetSocketAddress = (InetSocketAddress) socketAddress;
        int msgIDLength = inetSocketAddress.getAddress() instanceof Inet4Address ? 16 : 28;
        ByteBuffer byteBuffer = ByteBuffer.allocate(msgIDLength);
        byteBuffer.put(inetSocketAddress.getAddress().getAddress());
        byteBuffer.putInt(inetSocketAddress.getPort());
        byteBuffer.putLong(transactionIdhashCode);
        byteBuffer.flip();
        return UtilAll.bytes2string(byteBuffer.array());
    }

    public static MessageId decodeMessageId(final String msgId) throws UnknownHostException {
        SocketAddress address;
        long offset;
        int ipLength = msgId.length() == 32 ? 4 * 2 : 16 * 2;

        byte[] ip = UtilAll.string2bytes(msgId.substring(0, ipLength));
        byte[] port = UtilAll.string2bytes(msgId.substring(ipLength, ipLength + 8));
        ByteBuffer bb = ByteBuffer.wrap(port);
        int portInt = bb.getInt(0);
        address = new InetSocketAddress(InetAddress.getByAddress(ip), portInt);

        // offset
        byte[] data = UtilAll.string2bytes(msgId.substring(ipLength + 8, ipLength + 8 + 16));
        bb = ByteBuffer.wrap(data);
        offset = bb.getLong(0);

        return new MessageId(address, offset);
    }

    /**
     * Just decode properties from msg buffer.
     *
     * @param byteBuffer msg commit log buffer.
     */
    public static Map<String, String> decodeProperties(java.nio.ByteBuffer byteBuffer) {
        int sysFlag = byteBuffer.getInt(SYSFLAG_POSITION);
        int bornhostLength = (sysFlag & MessageSysFlag.BORNHOST_V6_FLAG) == 0 ? 8 : 20;
        int storehostAddressLength = (sysFlag & MessageSysFlag.STOREHOSTADDRESS_V6_FLAG) == 0 ? 8 : 20;
        int bodySizePosition = 4 // 1 TOTALSIZE
            + 4 // 2 MAGICCODE
            + 4 // 3 BODYCRC
            + 4 // 4 QUEUEID
            + 4 // 5 FLAG
            + 8 // 6 QUEUEOFFSET
            + 8 // 7 PHYSICALOFFSET
            + 4 // 8 SYSFLAG
            + 8 // 9 BORNTIMESTAMP
            + bornhostLength // 10 BORNHOST
            + 8 // 11 STORETIMESTAMP
            + storehostAddressLength // 12 STOREHOSTADDRESS
            + 4 // 13 RECONSUMETIMES
            + 8; // 14 Prepared Transaction Offset
        int topicLengthPosition = bodySizePosition + 4 + byteBuffer.getInt(bodySizePosition);

        byte topicLength = byteBuffer.get(topicLengthPosition);

        short propertiesLength = byteBuffer.getShort(topicLengthPosition + 1 + topicLength);

        byteBuffer.position(topicLengthPosition + 1 + topicLength + 2);

        if (propertiesLength > 0) {
            byte[] properties = new byte[propertiesLength];
            byteBuffer.get(properties);
            String propertiesString = new String(properties, CHARSET_UTF8);
            Map<String, String> map = string2messageProperties(propertiesString);
            return map;
        }
        return null;
    }

    public static MessageExt decode(java.nio.ByteBuffer byteBuffer) {
        return decode(byteBuffer, true, true, false);
    }

    public static MessageExt clientDecode(java.nio.ByteBuffer byteBuffer, final boolean readBody) {
        return decode(byteBuffer, readBody, true, true);
    }

    public static MessageExt decode(java.nio.ByteBuffer byteBuffer, final boolean readBody) {
        return decode(byteBuffer, readBody, true, false);
    }

    public static byte[] encode(MessageExt messageExt, boolean needCompress) throws Exception {
        byte[] body = messageExt.getBody();
        byte[] topics = messageExt.getTopic().getBytes(CHARSET_UTF8);
        byte topicLen = (byte) topics.length;
        String properties = messageProperties2String(messageExt.getProperties());
        byte[] propertiesBytes = properties.getBytes(CHARSET_UTF8);
        short propertiesLength = (short) propertiesBytes.length;
        int sysFlag = messageExt.getSysFlag();
        int bornhostLength = (sysFlag & MessageSysFlag.BORNHOST_V6_FLAG) == 0 ? 8 : 20;
        int storehostAddressLength = (sysFlag & MessageSysFlag.STOREHOSTADDRESS_V6_FLAG) == 0 ? 8 : 20;
        byte[] newBody = messageExt.getBody();
        if (needCompress && (sysFlag & MessageSysFlag.COMPRESSED_FLAG) == MessageSysFlag.COMPRESSED_FLAG) {
            newBody = UtilAll.compress(body, 5);
        }
        int bodyLength = newBody.length;
        int storeSize = messageExt.getStoreSize();
        ByteBuffer byteBuffer;

...[261 characters omitted]...
 4 // 5 FLAG
                + 8 // 6 QUEUEOFFSET
                + 8 // 7 PHYSICALOFFSET
                + 4 // 8 SYSFLAG
                + 8 // 9 BORNTIMESTAMP
                + bornhostLength // 10 BORNHOST
                + 8 // 11 STORETIMESTAMP
                + storehostAddressLength // 12 STOREHOSTADDRESS
                + 4 // 13 RECONSUMETIMES
                + 8 // 14 Prepared Transaction Offset
                + 4 + bodyLength // 14 BODY
                + 1 + topicLen // 15 TOPIC
                + 2 + propertiesLength // 16 propertiesLength
                + 0;
            byteBuffer = ByteBuffer.allocate(storeSize);
        }
        // 1 TOTALSIZE
        byteBuffer.putInt(storeSize);

        // 2 MAGICCODE
        byteBuffer.putInt(MESSAGE_MAGIC_CODE);

        // 3 BODYCRC
        int bodyCRC = messageExt.getBodyCRC();
        byteBuffer.putInt(bodyCRC);

        // 4 QUEUEID
        int queueId = messageExt.getQueueId();
        byteBuffer.putInt(queueId);

        // 5 FLAG
        int flag = messageExt.getFlag();
        byteBuffer.putInt(flag);

        // 6 QUEUEOFFSET
        long queueOffset = messageExt.getQueueOffset();
        byteBuffer.putLong(queueOffset);

        // 7 PHYSICALOFFSET
        long physicOffset = messageExt.getCommitLogOffset();
        byteBuffer.putLong(physicOffset);

        // 8 SYSFLAG
        byteBuffer.putInt(sysFlag);

        // 9 BORNTIMESTAMP
        long bornTimeStamp = messageExt.getBornTimestamp();
        byteBuffer.putLong(bornTimeStamp);

        // 10 BORNHOST
        InetSocketAddress bornHost = (InetSocketAddress) messageExt.getBornHost();
        byteBuffer.put(bornHost.getAddress().getAddress());
        byteBuffer.putInt(bornHost.getPort());

        // 11 STORETIMESTAMP
        long storeTimestamp = messageExt.getStoreTimestamp();
        byteBuffer.putLong(storeTimestamp);

        // 12 STOREHOST
        InetSocketAddress serverHost = (InetSocketAddress) messageExt.getStoreHost();
        byteBuffer.put(serverHost.getAddress().getAddress());
        byteBuffer.putInt(serverHost.getPort());

        // 13 RECONSUMETIMES
        int reconsumeTimes = messageExt.getReconsumeTimes();
        byteBuffer.putInt(reconsumeTimes);

        // 14 Prepared Transaction Offset
        long preparedTransactionOffset = messageExt.getPreparedTransactionOffset();
        byteBuffer.putLong(preparedTransactionOffset);

        // 15 BODY
        byteBuffer.putInt(bodyLength);
        byteBuffer.put(newBody);

        // 16 TOPIC
        byteBuffer.put(topicLen);
        byteBuffer.put(topics);

        // 17 properties
        byteBuffer.putShort(propertiesLength);
        byteBuffer.put(propertiesBytes);

        return byteBuffer.array();
    }

    public static MessageExt decode(
        java.nio.ByteBuffer byteBuffer, final boolean readBody, final boolean deCompressBody) {
        return decode(byteBuffer, readBody, deCompressBody, false);
    }

    public static MessageExt decode(
        java.nio.ByteBuffer byteBuffer, final boolean readBody, final boolean deCompressBody, final boolean isClient) {
        try {

            MessageExt msgExt;
            if (isClient) {
                msgExt = new MessageClientExt();
            } else {
                msgExt = new MessageExt();
            }

            // 1 TOTALSIZE
            int storeSize = byteBuffer.getInt();
            msgExt.setStoreSize(storeSize);

            // 2 MAGICCODE
            byteBuffer.getInt();

            // 3 BODYCRC
            int bodyCRC = byteBuffer.getInt();
            msgExt.setBodyCRC(bodyCRC);

            // 4 QUEUEID
            int queueId = byteBuffer.getInt();
            msgExt.setQueueId(queueId);

            // 5 FLAG
            int flag = byteBuffer.getInt();
            msgExt.setFlag(flag);

            // 6 QUEUEOFFSET
            long queueOffset = byteBuffer.getLong();
            msgExt.setQueueOffset(queueOffset);

            // 7 PHYSICALOFFSET
            long physicOffset = byteBuffer.getLong();
            msgExt.setCommitLogOffset(physicOffset);

            // 8 SYSFLAG
            int sysFlag = byteBuffer.getInt();
            msgExt.setSysFlag(sysFlag);

            // 9 BORNTIMESTAMP
            long bornTimeStamp = byteBuffer.getLong();
            msgExt.setBornTimestamp(bornTimeStamp);

            // 10 BORNHOST
            int bornhostIPLength = (sysFlag & MessageSysFlag.BORNHOST_V6_FLAG) == 0 ? 4 : 16;
            byte[] bornHost = new byte[bornhostIPLength];
            byteBuffer.get(bornHost, 0, bornhostIPLength);
            int port = byteBuffer.getInt();
            msgExt.setBornHost(new InetSocketAddress(InetAddress.getByAddress(bornHost), port));

            // 11 STORETIMESTAMP
            long storeTimestamp = byteBuffer.getLong();
            msgExt.setStoreTimestamp(storeTimestamp);

            // 12 STOREHOST
            int storehostIPLength = (sysFlag & MessageSysFlag.STOREHOSTADDRESS_V6_FLAG) == 0 ? 4 : 16;
            byte[] storeHost = new byte[storehostIPLength];
            byteBuffer.get(storeHost, 0, storehostIPLength);
            port = byteBuffer.getInt();
            msgExt.setStoreHost(new InetSocketAddress(InetAddress.getByAddress(storeHost), port));

            // 13 RECONSUMETIMES
            int reconsumeTimes = byteBuffer.getInt();
            msgExt.setReconsumeTimes(reconsumeTimes);

            // 14 Prepared Transaction Offset
            long preparedTransactionOffset = byteBuffer.getLong();
            msgExt.setPreparedTransactionOffset(preparedTransactionOffset);

            // 15 BODY
            int bodyLen = byteBuffer.getInt();
            if (bodyLen > 0) {
                if (readBody) {
                    byte[] body = new byte[bodyLen];
                    byteBuffer.get(body);

                    // uncompress body
                    if (deCompressBody && (sysFlag & MessageSysFlag.COMPRESSED_FLAG) == MessageSysFlag.COMPRESSED_FLAG) {
                        body = UtilAll.uncompress(body);
                    }

                    msgExt.setBody(body);
                } else {
                    byteBuffer.position(byteBuffer.position() + bodyLen);
                }
            }

            // 16 TOPIC
            byte topicLen = byteBuffer.get();
            byte[] topic = new byte[(int) topicLen];
            byteBuffer.get(topic);
            msgExt.setTopic(new String(topic, CHARSET_UTF8));

            // 17 properties
            short propertiesLength = byteBuffer.getShort();
            if (propertiesLength > 0) {
                byte[] properties = new byte[propertiesLength];
                byteBuffer.get(properties);
                String propertiesString = new String(properties, CHARSET_UTF8);
                Map<String, String> map = string2messageProperties(propertiesString);
                msgExt.setProperties(map);
            }

            int msgIDLength = storehostIPLength + 4 + 8;
            ByteBuffer byteBufferMsgId = ByteBuffer.allocate(msgIDLength);
            String msgId = createMessageId(byteBufferMsgId, msgExt.getStoreHostBytes(), msgExt.getCommitLogOffset());
            msgExt.setMsgId(msgId);

            if (isClient) {
                ((MessageClientExt) msgExt).setOffsetMsgId(msgId);
            }

            return msgExt;
        } catch (Exception e) {
            byteBuffer.position(byteBuffer.limit());
        }

        return null;
    }

    public static List<MessageExt> decodes(java.nio.ByteBuffer byteBuffer) {
        return decodes(byteBuffer, true);
    }

    public static List<MessageExt> decodes(java.nio.ByteBuffer byteBuffer, final boolean readBody) {
        List<MessageExt> msgExts = new ArrayList<MessageExt>();
        while (byteBuffer.hasRemaining()) {
            MessageExt msgExt = clientDecode(byteBuffer, readBody);
            if (null != msgExt) {
                msgExts.add(msgExt);
            } else {
                break;
            }
        }
        return msgExts;
    }

    public static String messageProperties2String(Map<String, String> properties) {
        StringBuilder sb = new StringBuilder();
        if (properties != null) {
            for (final Map.Entry<String, String> entry : properties.entrySet()) {
                final String name = entry.getKey();
                final String value = entry.getValue();

                sb.append(name);
                sb.append(NAME_VALUE_SEPARATOR);
                sb.append(value);
                sb.append(PROPERTY_SEPARATOR);
            }
        }
        return sb.toString();
    }

    public static Map<String, String> string2messageProperties(final String properties) {
        Map<String, String> map = new HashMap<String, String>();
        if (properties != null) {
            String[] items = properties.split(String.valueOf(PROPERTY_SEPARATOR));
            for (String i : items) {
                String[] nv = i.split(String.valueOf(NAME_VALUE_SEPARATOR));
                if (2 == nv.length) {
                    map.put(nv[0], nv[1]);
                }
            }
        }

        return map;
    }

    public static byte[] encodeMessage(Message message) {
        //only need flag, body, properties
        byte[] body = message.getBody();
        int bodyLen = body.length;
        String properties = messageProperties2String(message.getProperties());
        byte[] propertiesBytes = properties.getBytes(CHARSET_UTF8);
        //note properties length must not more than Short.MAX
        short propertiesLength = (short) propertiesBytes.length;
        int sysFlag = message.getFlag();
        int storeSize = 4 // 1 TOTALSIZE
            + 4 // 2 MAGICCOD
            + 4 // 3 BODYCRC
            + 4 // 4 FLAG
            + 4 + bodyLen // 4 BODY
            + 2 + propertiesLength;
        ByteBuffer byteBuffer = ByteBuffer.allocate(storeSize);
        // 1 TOTALSIZE
        byteBuffer.putInt(storeSize);

        // 2 MAGICCODE

~~~

#### 5. bash

~~~
sed -n 490,600p broker/src/main/java/org/apache/rocketmq/broker/processor/SendMessageProcessor.java; echo ====; sed -n 135,240p broker/src/main/java/org/apache/rocketmq/broker/processor/AbstractSendMessageProcessor.java; echo; sed -n 25,130p client/src/main/java/org/apache/rocketmq/client/Validators.java; git log --oneline -8 -S'Byte.MAX_VALUE' ; grep -rln "127\|255" docs | head; grep -rnE "bytebuffer\.get\(\)|[bB]uffer\.get\(\)|\.get\(\) *;" --include=*.java common/src/main broker/src/main store/src/main client/src/main tools/src/main | grep -i "byte" ; grep -rn "MESSAGE_ILLEGAL\|checkTopic(" --include=*.java . | head -40
~~~

**Result 5**

~~~
exit code 0, 0.5s

        log.debug("Receive SendMessage request command {}", request);

        final long startTimstamp = this.brokerController.getBrokerConfig().getStartAcceptSendRequestTimeStamp();
        if (this.brokerController.getMessageStore().now() < startTimstamp) {
            response.setCode(ResponseCode.SYSTEM_ERROR);
            response.setRemark(String.format("broker unable to service, until %s", UtilAll.timeMillisToHumanString2(startTimstamp)));
            return response;
        }

        response.setCode(-1);
        super.msgCheck(ctx, requestHeader, response);
        if (response.getCode() != -1) {
            return response;
        }

        int queueIdInt = requestHeader.getQueueId();
        TopicConfig topicConfig = this.brokerController.getTopicConfigManager().selectTopicConfig(requestHeader.getTopic());

        if (queueIdInt < 0) {
            queueIdInt = Math.abs(this.random.nextInt() % 99999999) % topicConfig.getWriteQueueNums();
        }

        if (requestHeader.getTopic().length() > Byte.MAX_VALUE) {
            response.setCode(ResponseCode.MESSAGE_ILLEGAL);
            response.setRemark("message topic length too long " + requestHeader.getTopic().length());
            return response;
        }

        if (requestHeader.getTopic() != null && requestHeader.getTopic().startsWith(MixAll.RETRY_GROUP_TOPIC_PREFIX)) {
            response.setCode(ResponseCode.MESSAGE_ILLEGAL);
            response.setRemark("batch request does not support retry group " + requestHeader.getTopic());
            return response;
        }
        MessageExtBatch messageExtBatch = new MessageExtBatch();
        messageExtBatch.setTopic(requestHeader.getTopic());
        messageExtBatch.setQueueId(queueIdInt);

        int sysFlag = requestHeader.getSysFlag();
        if (TopicFilterType.MULTI_TAG == topicConfig.getTopicFilterType()) {
            sysFlag |= MessageSysFlag.MULTI_TAGS_FLAG;
        }
        messageExtBatch.setSysFlag(sysFlag);

        messageExtBatch.setFlag(requestHeader.getFlag());
        MessageAccessor.setProperties(messageExtBatch, MessageDecoder.string2messageProperties(requestHeader.getProperties()));
        messageExtBatch.setBody(request.getBody());
        messageExtBatch.setBornTimestamp(requestHeader.getBornTimestamp());
        messageExtBatch.setBornHost(ctx.channel().remoteAddress());
        messageExtBatch.setStoreHost(this.getStoreHost());
        messageExtBatch.setReconsumeTimes(requestHeader.getReconsumeTimes() == null ? 0 : requestHeader.getReconsumeTimes());
        String clusterName = this.brokerController.getBrokerConfig().getBrokerClusterName();
        MessageAccessor.putProperty(messageExtBatch, MessageConst.PROPERTY_CLUSTER, clusterName);

        PutMessageResult putMessageResult = this.brokerController.getMessageStore().putMessages(messageExtBatch);

        return handlePutMessageResult(putMessageResult, response, request, messageExtBatch, responseHeader, sendMessageContext, ctx, queueIdInt);
    }

    public boolean hasConsumeMessageHook() {
        return consumeMessageHookList != null && !this.consumeMessageHookList.isEmpty();
    }

    public void executeConsumeMessageHookAfter(final ConsumeMessageContext context) {
        if (hasConsumeMessageHook()) {
            for (ConsumeMessageHook hook : this.consumeMessageHookList) {
                try {
                    hook.consumeMessageAfter(context);
                } catch (Throwable e) {
                    // Ignore
                }
            }
        }
    }

    public SocketAddress getStoreHost() {
        return storeHost;
    }

    private String diskUtil() {
        String storePathPhysic = this.brokerController.getMessageStoreConfig().getStorePathCommitLog();
        double physicRatio = UtilAll.getDiskPartitionSpaceUsedPercent(storePathPhysic);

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
    }
}
====
        return msgInner;
    }

    public SocketAddress getStoreHost() {
        return storeHost;
    }

    protected RemotingCommand msgContentCheck(final ChannelHandlerContext ctx,
        final SendMessageRequestHeader requestHeader, RemotingCommand request,
        final RemotingCommand response) {
        if (requestHeader.getTopic().length() > Byte.MAX_VALUE) {
            log.warn("putMessage message topic length too long {}", requestHeader.getTopic().length());
            response.setCode(ResponseCode.MESSAGE_ILLEGAL);
            return response;
        }
        if (requestHeader.getProperties() != null && requestHeader.getProperties().length() > Short.MAX_VALUE) {
            log.warn("putMessage message properties length too long {}", requestHeader.getProperties().length());
            response.setCode(ResponseCode.MESSAGE_ILLEGAL);
            return response;
        }
        if (request.getBody().length > DBMsgConstants.MAX_BODY_SIZE) {
            log.warn(" topic {}  msg body size {}  from {}", requestHeader.getTopic(),
                request.getBody().length, ChannelUtil.getRemoteIp(ctx.channel()));
            response.setRemark("msg body must be less 64KB");
            response.setCode(ResponseCode.MESSAGE_ILLEGAL);
            return response;
        }
        return response;
    }

    protected RemotingCommand msgCheck(final Cha
...[4196 characters omitted]...
n, String patternStr) {
        Pattern pattern = Pattern.compile(patternStr);
        Matcher matcher = pattern.matcher(origin);
        while (matcher.find()) {
            return matcher.group(0);
        }
        return null;
    }

    /**
     * Validate group
     */
    public static void checkGroup(String group) throws MQClientException {
        if (UtilAll.isBlank(group)) {
            throw new MQClientException("the specified group is blank", null);
        }

        if (group.length() > CHARACTER_MAX_LENGTH) {
            throw new MQClientException("the specified group is longer than group max length 255.", null);
        }

        if (!regularExpressionMatcher(group, PATTERN)) {
            throw new MQClientException(String.format(
                "the specified group[%s] contains illegal characters, allowing only %s", group,
                VALID_PATTERN_STR), null);
        }

    }

    /**
     * @return <tt>true</tt> if, and only if, the entire origin sequence matches this matcher's pattern
     */
    public static boolean regularExpressionMatcher(String origin, Pattern pattern) {
        if (pattern == null) {
            return true;
        }
        Matcher matcher = pattern.matcher(origin);
        return matcher.matches();
    }

    /**
     * Validate message
     */
    public static void checkMessage(Message msg, DefaultMQProducer defaultMQProducer)
        throws MQClientException {
        if (null == msg) {
            throw new MQClientException(ResponseCode.MESSAGE_ILLEGAL, "the message is null");
        }
        // topic
        Validators.checkTopic(msg.getTopic());

        // body
        if (null == msg.getBody()) {
            throw new MQClientException(ResponseCode.MESSAGE_ILLEGAL, "the message body is null");
        }

        if (0 == msg.getBody().length) {
            throw new MQClientException(ResponseCode.MESSAGE_ILLEGAL, "the message body length is zero");
        }

        if (msg.getBody().length > defaultMQProducer.getMaxMessageSize()) {
            throw new MQClientException(ResponseCode.MESSAGE_ILLEGAL,
                "the message body size over max value, MAX: " + defaultMQProducer.getMaxMessageSize());
        }
    }

    /**
     * Validate topic
     */
    public static void checkTopic(String topic) throws MQClientException {
        if (UtilAll.isBlank(topic)) {
            throw new MQClientException("The specified topic is blank", null);
        }

        if (!regularExpressionMatcher(topic, PATTERN)) {
            throw new MQClientException(String.format(
                "The specified topic[%s] contains illegal characters, allowing only %s", topic,
                VALID_PATTERN_STR), null);
        }

        if (topic.length() > CHARACTER_MAX_LENGTH) {
            throw new MQClientException("The specified topic is longer than topic max length 255.", null);
        }

        //whether the same with system reserved keyword
        if (topic.equals(MixAll.AUTO_CREATE_TOPIC_KEY_TOPIC)) {
            throw new MQClientException(
                String.format("The topic[%s] is conflict with AUTO_CREATE_TOPIC_KEY_TOPIC.", topic), null);
        }
    }
}
47fad3c1 ROCKETMQ-80 Add batch feature  closes apache/incubator-rocketmq#53
11653ce2 ROCKETMQ-80 Add batch feature  closes apache/incubator-rocketmq#53
66ca327a Finish code dump. Reviewed by @vongosling @stevenschew @vintagewang @lollipopjin
docs/en/Example_Orderly.md
docs/cn/dledger/quick_start.md
docs/cn/dledger/deploy_guide.md
docs/cn/RocketMQ_Example.md
docs/cn/image/rocketmq_design_10.png
docs/cn/image/rocketmq_design_12.png
docs/cn/client/java/API_Reference_DefaultMQProducer.md
common/src/main/java/org/apache/rocketmq/common/message/MessageDecoder.java:361:            byte topicLen = byteBuffer.get();
broker/src/main/java/org/apache/rocketmq/broker/BrokerController.java:640:                final long fallBehindBytes = next.getValue().getValue().get();
store/src/main/java/org/apache/rocketmq/store/CommitLog.java:312:            byte topicLen = byteBuffer.get();
./common/src/main/java/org/apache/rocketmq/common/protocol/ResponseCode.java:30:    public static final int MESSAGE_ILLEGAL = 13;
./broker/src/main/java/org/apache/rocketmq/broker/processor/ReplyMessageProcessor.java:256:            case MESSAGE_ILLEGAL:
./broker/src/main/java/org/apache/rocketmq/broker/processor/SendMessageProcessor.java:408:            case MESSAGE_ILLEGAL:
./broker/src/main/java/org/apache/rocketmq/broker/processor/SendMessageProcessor.java:410:                response.setCode(ResponseCode.MESSAGE_ILLEGAL);
./broker/src/main/java/org/apache/rocketmq/broker/processor/SendMessageProcessor.java:514:            response.setCode(ResponseCode.MESSAGE_ILLEGAL);
./broker/src/main/java/org/apache/rocketmq/broker/processor/SendMessageProcessor.java:520:            response.setCode(ResponseCode.MESSAGE_ILLEGAL);
./broker/src/main/java/org/apache/rocketmq/broker/processor/EndTransactionProcessor.java:236:                case MESSAGE_ILLEGAL:
./broker/src/main/java/org/apache/rocketmq/broker/processor/EndTransactionProcessor.java:238:                    response.setCode(ResponseCode.MESSAGE_ILLEGAL);
./broker/src/main/java/org/apache/rocketmq/broker/processor/AbstractSendMessageProcessor.java:147:            response.setCode(ResponseCode.MESSAGE_ILLEGAL);
./broker/src/main/java/org/apache/rocketmq/broker/processor/AbstractSendMessageProcessor.java:152:            response.setCode(ResponseCode.MESSAGE_ILLEGAL);
./broker/src/main/java/org/apache/rocketmq/broker/processor/AbstractSendMessageProcessor.java:159:            response.setCode(ResponseCode.MESSAGE_ILLEGAL);
./broker/src/test/java/org/apache/rocketmq/broker/processor/SendMessageProcessorTest.java:138:        when(messageStore.putMessage(any(MessageExtBrokerInner.class))).thenReturn(new PutMessageResult(PutMessageStatus.MESSAGE_ILLEGAL, new AppendMessageResult(AppendMessageStatus.UNKNOWN_ERROR)));
./broker/src/test/java/org/apache/rocketmq/broker/processor/SendMessageProcessorTest.java:139:        assertPutResult(ResponseCode.MESSAGE_ILLEGAL);
./broker/src/test/java/org/apache/rocketmq/broker/processor/SendMessageProcessorTest.java:163:        assertPutResult(ResponseCode.MESSAGE_ILLEGAL);
./openmessaging/src/main/java/io/openmessaging/rocketmq/producer/AbstractOMSProducer.java:123:                } else if (ResponseCode.MESSAGE_ILLEGAL == clientException.getResponseCode()) {
./store/src/main/java/org/apache/rocketmq/store/PutMessageStatus.java:26:    MESSAGE_ILLEGAL,
./store/src/main/java/org/apache/rocketmq/store/dledger/DLedgerCommitLog.java:411:                return new PutMessageResult(PutMessageStatus.MESSAGE_ILLEGAL, new AppendMessageResult(encodeResult.status));
./store/src/main/java/org/apache/rocketmq/store/dledger/DLedgerCommitLog.java:489:        return new PutMessageResult(PutMessageStatus.MESSAGE_ILLEGAL, null);
./store/src/main/java/org/apache/rocketmq/store/DefaultMessageStore.java:382:            return new PutMessageResult(PutMessageStatus.MESSAGE_ILLEGAL, null);
./store/src/main/java/org/apache/rocketmq/store/DefaultMessageStore.java:438:            return new PutMessageResult(PutMessageStatus.MESSAGE_ILLEGAL, null);
./store/src/main/java/org/apache/rocketmq/store/DefaultMessageStore.java:443:            return new PutMessageResult(PutMessageStatus.MESSAGE_ILLEGAL, null);
./store/src/main/java/org/apache/rocketmq/store/CommitLog.java:641:                    return new PutMessageResult(PutMessageStatus.MESSAGE_ILLEGAL, result);
./store/src/main/java/org/apache/rocketmq/store/CommitLog.java:739:            return new PutMessageResult(PutMessageStatus.MESSAGE_ILLEGAL, null);
./store/src/main/java/org/apache/rocketmq/store/CommitLog.java:742:            return new PutMessageResult(PutMessageStatus.MESSAGE_ILLEGAL, null);
./store/src/main/java/org/apache/rocketmq/store/CommitLog.java:801:                    return new PutMessageResult(PutMessageStatus.MESSAGE_ILLEGAL, result);
./client/src/main/java/org/apache/rocketmq/client/impl/producer/DefaultMQProducerImpl.java:423:        Validators.checkTopic(newTopic);
./client/src/main/java/org/apache/rocketmq/client/Validators.java:86:            throw new MQClientException(ResponseCode.MESSAGE_ILLEGAL, "the message is null");
./client/src/main/java/org/apache/rocketmq/client/Validators.java:89:        Validators.checkTopic(msg.getTopic());
./client/src/main/java/org/apache/rocketmq/client/Validators.java:93:            throw new MQClientException(ResponseCode.MESSAGE_ILLEGAL, "the message body is null");
./client/src/main/java/org/apache/rocketmq/client/Validators.java:97:            throw new MQClientException(ResponseCode.MESSAGE_ILLEGAL, "the message body length is zero");
./client/src/main/java/org/apache/rocketmq/client/Validators.java:101:            throw new MQClientException(ResponseCode.MESSAGE_ILLEGAL,
./client/src/main/java/org/apache/rocketmq/client/Validators.java:109:    public static void checkTopic(String topic) throws MQClientException {
./client/src/test/java/org/apache/rocketmq/client/ValidatorsTest.java:32:        Validators.checkTopic("Hello");
./client/src/test/java/org/apache/rocketmq/client/ValidatorsTest.java:33:        Validators.checkTopic("%RETRY%Hello");
./client/src/test/java/org/apache/rocketmq/client/ValidatorsTest.java:34:        Validators.checkTopic("_%RETRY%Hello");
./client/src/test/java/org/apache/rocketmq/client/ValidatorsTest.java:35:        Validators.checkTopic("-%RETRY%Hello");
./client/src/test/java/org/apache/rocketmq/client/ValidatorsTest.java:36:        Validators.checkTopic("223-%RETRY%Hello");
./client/src/test/java/org/apache/rocketmq/client/ValidatorsTest.java:43:            Validators.checkTopic(illegalTopic);
./client/src/test/java/org/apache/rocketmq/client/ValidatorsTest.java:54:            Validators.checkTopic(defaultTopic);
./client/src/test/java/org/apache/rocketmq/client/ValidatorsTest.java:65:            Validators.checkTopic(blankTopic);

~~~

#### 6. bash

~~~
cat store/src/test/java/org/apache/rocketmq/store/BatchPutMessageTest.java | sed -n 17,180p; cat store/src/test/java/org/apache/rocketmq/store/AppendCallbackTest.java | sed -n 40,150p; ls store/src/test/java/org/apache/rocketmq/store store/src/test/java/org/apache/rocketmq/store/dledger common/src/test/java/org/apache/rocketmq/common common/src/test/java/org/apache/rocketmq/common/message; sed -n 17,140p common/src/test/java/org/apache/rocketmq/common/message/MessageDecoderTest.java
~~~

**Result 6**

~~~
exit code 0, 0.2s

package org.apache.rocketmq.store;

import org.apache.rocketmq.common.BrokerConfig;
import org.apache.rocketmq.common.UtilAll;
import org.apache.rocketmq.common.message.Message;
import org.apache.rocketmq.common.message.MessageDecoder;
import org.apache.rocketmq.common.message.MessageExt;
import org.apache.rocketmq.common.message.MessageExtBatch;
import org.apache.rocketmq.common.sysflag.MessageSysFlag;
import org.apache.rocketmq.store.config.FlushDiskType;
import org.apache.rocketmq.store.config.MessageStoreConfig;
import org.apache.rocketmq.store.stats.BrokerStatsManager;
import org.junit.After;
import org.junit.Before;
import org.junit.Test;

import java.io.File;
import java.net.InetSocketAddress;
import java.nio.charset.Charset;
import java.util.ArrayList;
import java.util.List;
import java.util.Map;

import static org.assertj.core.api.Assertions.assertThat;
import static org.junit.Assert.assertTrue;

public class BatchPutMessageTest {

    private MessageStore messageStore;

    public static final char NAME_VALUE_SEPARATOR = 1;
    public static final char PROPERTY_SEPARATOR = 2;
    public final static Charset CHARSET_UTF8 = Charset.forName("UTF-8");

    @Before
    public void init() throws Exception {
        messageStore = buildMessageStore();
        boolean load = messageStore.load();
        assertTrue(load);
        messageStore.start();
    }

    @After
    public void destory() {
        messageStore.shutdown();
        messageStore.destroy();

        UtilAll.deleteFile(new File(System.getProperty("user.home") + File.separator + "putmessagesteststore"));
    }

    private MessageStore buildMessageStore() throws Exception {
        MessageStoreConfig messageStoreConfig = new MessageStoreConfig();
        messageStoreConfig.setMappedFileSizeCommitLog(1024 * 8);
        messageStoreConfig.setMappedFileSizeConsumeQueue(1024 * 4);
        messageStoreConfig.setMaxHashSlotNum(100);
        messageStoreConfig.setMaxIndexNum(100 * 10);
        messageStoreConfig.setFlushDiskType(FlushDiskType.SYNC_FLUSH);
        messageStoreConfig.setFlushIntervalConsumeQueue(1);
        messageStoreConfig.setStorePathRootDir(System.getProperty("user.home") + File.separator + "putmessagesteststore");
        messageStoreConfig.setStorePathCommitLog(System.getProperty("user.home") + File.separator + "putmessagesteststore" + File.separator + "commitlog");
        return new DefaultMessageStore(messageStoreConfig, new BrokerStatsManager("simpleTest"), new MyMessageArrivingListener(), new BrokerConfig());
    }

    @Test
    public void testPutMessages() throws Exception {
        List<Message> messages = new ArrayList<>();
        String topic = "batch-write-topic";
        int queue = 0;
        int[] msgLengthArr = new int[11];
        msgLengthArr[0] = 0;
        int j = 1;
        for (int i = 0; i < 10; i++) {
            Message msg = new Message();
            msg.setBody(("body" + i).getBytes());
            msg.setTopic(topic);
            msg.setTags("TAG1");
            msg.setKeys(String.valueOf(System.currentTimeMillis()));
            messages.add(msg);
            String properties = messageProperties2String(msg.getProperties());
            byte[] propertiesBytes = properties.getBytes(CHARSET_UTF8);
            short propertiesLength = (short) propertiesBytes.length;
            final byte[] topicData = msg.getTopic().getBytes(MessageDecoder.CHARSET_UTF8);
            final int topicLength = topicData.length;
            msgLengthArr[j] = calMsgLength(msg.getBody().length, topicLength, propertiesLength) + msgLengthArr[j - 1];
            j++;
        }
        byte[] batchMessageBody = MessageDecoder.encodeMessages(messages);
        MessageExtBatch messageExtBatch = new MessageExtBatch();
        messageExtBatch.setTopic(topic);
        messageExtBatch.setQueueId(queue);
        messageExtBatch.setBody(batchMessageBody);
        messageExtBatch.setBornTimestamp(System.currentTimeMillis());
        messageExtBatch.setStoreHost(new InetSocketAddress("127.0.0.1", 125));
        messageExtBatch.setBornHost(new InetSocketAddress("127.0.0.1", 126));

        PutMessageResult putMessageResult = messageStore.putMessages(messageExtBatch);
        assertThat(putMessageResult.isOk()).isTrue();

        Thread.sleep(3 * 1000);

        for (long i = 0; i < 10; i++) {
            MessageExt messageExt = messageStore.lookMessageByOffset(msgLengthArr[(int) i]);
            assertThat(messageExt).isNotNull();
            GetMessageResult result = messageStore.getMessage("batch_write_group", topic, queue, i, 1024 * 1024, null);
            assertThat(result).isNotNull();
            assertThat(result.getStatus()).isEqualTo(GetMessageStatus.FOUND);
            result.release();
        }

    }

    @Test
    public void testPutIPv6HostMessages() throws Exception {
        List<Message> messages = new ArrayList<>();
        String topic = "batch-write-topic";
        int queue = 0;
        int[] msgLengthArr = new int[11];
        msgLengthArr[0] = 0;
        int j = 1;
        for (int i = 0; i < 10; i++) {
            Message msg = new Message();
            msg.setBody(("body" + i).getBytes());
            msg.setTopic(topic);
            msg.setTags("TAG1");
            msg.setKeys(String.valueOf(System.currentTimeMillis()));
            messages.add(msg);
            String properties = messageProperties2String(msg.getProperties());
            byte[] propertiesBytes = properties.getBytes(CHARSET_UTF8);
            short propertiesLength = (short) propertiesBytes.length;
            final byte[] topicData = msg.getTopic().getBytes(MessageDecoder.CHARSET_UTF8);
            final int topicLength = topicData.length;
            msgLengthArr[j] = calIPv6HostMsgLength(msg.getBody().length, topicLength, propertiesLength) + msgLengthArr[j - 1];
            j++;
        }
        byte[] batchMessageBody = MessageDecoder.encodeMessages(messages);
        MessageExtBatch messageExtBatch = n
...[1968 characters omitted]...
eConfig.setStorePathCommitLog(System.getProperty("user.home") + File.separator + "unitteststore" + File.separator + "commitlog");
        //too much reference
        DefaultMessageStore messageStore = new DefaultMessageStore(messageStoreConfig, null, null, null);
        CommitLog commitLog = new CommitLog(messageStore);
        callback = commitLog.new DefaultAppendMessageCallback(1024);
    }

    @After
    public void destroy() {
        UtilAll.deleteFile(new File(System.getProperty("user.home") + File.separator + "unitteststore"));
    }

    @Test
    public void testAppendMessageBatchEndOfFile() throws Exception {
        List<Message> messages = new ArrayList<>();
        String topic = "test-topic";
        int queue = 0;
        for (int i = 0; i < 10; i++) {
            Message msg = new Message();
            msg.setBody("body".getBytes());
            msg.setTopic(topic);
            msg.setTags("abc");
            messages.add(msg);
        }
        MessageExtBatch messageExtBatch = new MessageExtBatch();
        messageExtBatch.setTopic(topic);
        messageExtBatch.setQueueId(queue);
        messageExtBatch.setBornTimestamp(System.currentTimeMillis());
        messageExtBatch.setBornHost(new InetSocketAddress("127.0.0.1", 123));
        messageExtBatch.setStoreHost(new InetSocketAddress("127.0.0.1", 124));
        messageExtBatch.setBody(MessageDecoder.encodeMessages(messages));

        messageExtBatch.setEncodedBuff(batchEncoder.encode(messageExtBatch));
        ByteBuffer buff = ByteBuffer.allocate(1024 * 10);
        //encounter end of file when append half of the data
        AppendMessageResult result = callback.doAppend(0, buff, 1000, messageExtBatch);
        assertEquals(AppendMessageStatus.END_OF_FILE, result.getStatus());
        assertEquals(0, result.getWroteOffset());
        assertEquals(0, result.getLogicsOffset());
        assertEquals(1000, result.getWroteBytes());
        assertEquals(8, buff.position()); //write blank size and magic value

        assertTrue(result.getMsgId().length() > 0); //should have already constructed some message ids
    }

    @Test
    public void testAppendIPv6HostMessageBatchEndOfFile() throws Exception {
        List<Message> messages = new ArrayList<>();
        String topic = "test-topic";
        int queue = 0;
        for (int i = 0; i < 10; i++) {
            Message msg = new Message();
            msg.setBody("body".getBytes());
            msg.setTopic(topic);
            msg.setTags("abc");
            messages.add(msg);
        }
        MessageExtBatch messageExtBatch = new MessageExtBatch();
        messageExtBatch.setTopic(topic);
        messageExtBatch.setQueueId(queue);
        messageExtBatch.setBornTimestamp(System.currentTimeMillis());
        messageExtBatch.setMsgId("24084004018081003FAA1DDE2B3F898A00002A9F0000000000000CA0");
        messageExtBatch.setSysFlag(0);
        messageExtBatch.setBornHostV6Flag();
        messageExtBatch.setStoreHostAddressV6Flag();
        messageExtBatch.setBornHost(new InetSocketAddress("1050:0000:0000:0000:0005:0600:300c:326b", 123));
        messageExtBatch.setStoreHost(new InetSocketAddress("::1", 124));
        messageExtBatch.setBody(MessageDecoder.encodeMessages(messages));

        messageExtBatch.setEncodedBuff(batchEncoder.encode(messageExtBatch));
        ByteBuffer buff = ByteBuffer.allocate(1024 * 10);
        //encounter end of file when append half of the data
        AppendMessageResult result = callback.doAppend(0, buff, 1000, messageExtBatch);
        assertEquals(AppendMessageStatus.END_OF_FILE, result.getStatus());
        assertEquals(0, result.getWroteOffset());
        assertEquals(0, result.getLogicsOffset());
        assertEquals(1000, result.getWroteBytes());
        assertEquals(8, buff.position()); //write blank size and magic value

        assertTrue(result.getMsgId().length() > 0); //should have already constructed some message ids
    }

    @Test
    public void testAppendMessageBatchSucc() throws Exception {
        List<Message> messages = new ArrayList<>();
        String topic = "test-topic";
        int queue = 0;
        for (int i = 0; i < 10; i++) {
            Message msg = new Message();
            msg.setBody("body".getBytes());
            msg.setTopic(topic);
            msg.setTags("abc");
            messages.add(msg);
        }
        MessageExtBatch messageExtBatch = new MessageExtBatch();
        messageExtBatch.setTopic(topic);
common/src/test/java/org/apache/rocketmq/common:
BrokerConfigTest.java
ConfigManagerTest.java
CountDownLatch2Test.java
DataVersionTest.java
MQVersionTest.java
MessageBatchTest.java
MessageEncodeDecodeTest.java
MixAllTest.java
RegisterBrokerBodyTest.java
RemotingUtilTest.java
ServiceThreadTest.java
UtilAllTest.java
admin
filter
message
protocol
stats
utils

common/src/test/java/org/apache/rocketmq/common/message:
MessageClientIDSetterTest.java
MessageDecoderTest.java
MessageTest.java

store/src/test/java/org/apache/rocketmq/store:
AppendCallbackTest.java
BatchPutMessageTest.java
ConsumeQueueExtTest.java
ConsumeQueueTest.java
DefaultMessageStoreCleanFilesTest.java
DefaultMessageStoreShutDownTest.java
DefaultMessageStoreTest.java
HATest.java
MappedFileQueueTest.java
MappedFileTest.java
StoreCheckpointTest.java
StoreStatsServiceTest.java
StoreTestBase.java
StoreTestUtil.java
dledger
ha
index
schedule

store/src/test/java/org/apache/rocketmq/store/dledger:
DLedgerCommitlogTest.java
MessageStoreTestBase.java
MixCommitlogTest.java

package org.apache.rocketmq.common.message;

import org.junit.Test;

import java.net.InetAddress;
import java.net.InetSocketAddress;
import java.net.UnknownHostException;
import java.nio.ByteBuffer;
import java.util.Map;

import static org.apache.rocketmq.common.message.MessageDecoder.createMessageId;
import static org.assertj.core.api.Assertions.assertThat;

public class MessageDecoderTest {

    @Test
    public void testDecodeProperties() {
        MessageExt messageExt = new MessageExt();

        messageExt.setMsgId("645100FA00002A9F000000489A3AA09E");
        messageExt.setTopic("abc");
        messageExt.setBody("hello!q!".getBytes());
        try {
            messageExt.setBornHost(new InetSocketAddress(InetAddress.getByName("127.0.0.1"), 0));
        } catch (UnknownHostException e) {
            e.printStackTrace();
            assertThat(Boolean.FALSE).isTrue();
        }
        messageExt.setBornTimestamp(System.currentTimeMillis());
        messageExt.setCommitLogOffset(123456);
        messageExt.setPreparedTransactionOffset(0);
        messageExt.setQueueId(0);
        messageExt.setQueueOffset(123);
        messageExt.setReconsumeTimes(0);
        try {
            messageExt.setStoreHost(new InetSocketAddress(InetAddress.getLocalHost(), 0));
        } catch (UnknownHostException e) {
            e.printStackTrace();
            assertThat(Boolean.FALSE).isTrue();
        }

        messageExt.putUserProperty("a", "123");
        messageExt.putUserProperty("b", "hello");
        messageExt.putUserProperty("c", "3.14");

        byte[] msgBytes = new byte[0];
        try {
            msgBytes = MessageDecoder.encode(messageExt, false);
        } catch (Exception e) {
            e.printStackTrace();
            assertThat(Boolean.FALSE).isTrue();
        }

        ByteBuffer byteBuffer = ByteBuffer.allocate(msgBytes.length);
        byteBuffer.put(msgBytes);

        Map<String, String> properties = MessageDecoder.decodeProperties(byteBuffer);

        assertThat(properties).isNotNull();
        assertThat("123").isEqualTo(properties.get("a"));
        assertThat("hello").isEqualTo(properties.get("b"));
        assertThat("3.14").isEqualTo(properties.get("c"));
    }

    @Test
    public void testDecodePropertiesOnIPv6Host() {
        MessageExt messageExt = new MessageExt();

        messageExt.setMsgId("24084004018081003FAA1DDE2B3F898A00002A9F0000000000000CA0");
        messageExt.setBornHostV6Flag();
        messageExt.setStoreHostAddressV6Flag();
        messageExt.setTopic("abc");
        messageExt.setBody("hello!q!".getBytes());
        try {
            messageExt.setBornHost(new InetSocketAddress(InetAddress.getByName("1050:0000:0000:0000:0005:0600:300c:326b"), 0));
        } catch (UnknownHostException e) {
            e.printStackTrace();
            assertThat(Boolean.FALSE).isTrue();
        }
        messageExt.setBornTimestamp(System.currentTimeMillis());
        messageExt.setCommitLogOffset(123456);
        messageExt.setPreparedTransactionOffset(0);
        messageExt.setQueueId(0);
        messageExt.setQueueOffset(123);
        messageExt.setReconsumeTimes(0);
        try {
            messageExt.setStoreHost(new InetSocketAddress(InetAddress.getByName("::1"), 0));
        } catch (UnknownHostException e) {
            e.printStackTrace();
            assertThat(Boolean.FALSE).isTrue();
        }

        messageExt.putUserProperty("a", "123");
        messageExt.putUserProperty("b", "hello");
        messageExt.putUserProperty("c", "3.14");

        byte[] msgBytes = new byte[0];
        try {
            msgBytes = MessageDecoder.encode(messageExt, false);
        } catch (Exception e) {
            e.printStackTrace();
            assertThat(Boolean.FALSE).isTrue();
        }

        ByteBuffer byteBuffer = ByteBuffer.allocate(msgBytes.length);
        byteBuffer.put(msgBytes);

        Map<String, String> properties = MessageDecoder.decodeProperties(byteBuffer);

        assertThat(properties).isNotNull();
        assertThat("123").isEqualTo(properties.get("a"));
        assertThat("hello").isEqualTo(properties.get("b"));
        assertThat("3.14").isEqualTo(properties.get("c"));
    }

    @Test
    public void testEncodeAndDecode() {
        MessageExt messageExt = new MessageExt();

        messageExt.setMsgId("645100FA00002A9F000000489A3AA09E");
        messageExt.setTopic("abc");
        messageExt.setBody("hello!q!".getBytes());
        try {

~~~

#### 7. bash

~~~
sed -n 17,330p broker/src/test/java/org/apache/rocketmq/broker/processor/SendMessageProcessorTest.java; sed -n 50,140p store/src/test/java/org/apache/rocketmq/store/DefaultMessageStoreTest.java; sed -n 17,140p store/src/test/java/org/apache/rocketmq/store/dledger/DLedgerCommitlogTest.java; sed -n 17,120p client/src/test/java/org/apache/rocketmq/client/ValidatorsTest.java
~~~

**Result 7**

~~~
exit code 0, 0.1s
package org.apache.rocketmq.broker.processor;

import io.netty.channel.Channel;
import io.netty.channel.ChannelHandlerContext;
import org.apache.rocketmq.broker.BrokerController;
import org.apache.rocketmq.broker.mqtrace.SendMessageContext;
import org.apache.rocketmq.broker.mqtrace.SendMessageHook;
import org.apache.rocketmq.broker.transaction.TransactionalMessageService;
import org.apache.rocketmq.common.BrokerConfig;
import org.apache.rocketmq.common.MixAll;
import org.apache.rocketmq.common.message.MessageConst;
import org.apache.rocketmq.common.message.MessageDecoder;
import org.apache.rocketmq.common.message.MessageExt;
import org.apache.rocketmq.common.protocol.RequestCode;
import org.apache.rocketmq.common.protocol.ResponseCode;
import org.apache.rocketmq.common.protocol.header.ConsumerSendMsgBackRequestHeader;
import org.apache.rocketmq.common.protocol.header.SendMessageRequestHeader;
import org.apache.rocketmq.common.sysflag.MessageSysFlag;
import org.apache.rocketmq.remoting.exception.RemotingCommandException;
import org.apache.rocketmq.remoting.netty.NettyClientConfig;
import org.apache.rocketmq.remoting.netty.NettyServerConfig;
import org.apache.rocketmq.remoting.protocol.RemotingCommand;
import org.apache.rocketmq.store.AppendMessageResult;
import org.apache.rocketmq.store.AppendMessageStatus;
import org.apache.rocketmq.store.MessageExtBrokerInner;
import org.apache.rocketmq.store.MessageStore;
import org.apache.rocketmq.store.PutMessageResult;
import org.apache.rocketmq.store.PutMessageStatus;
import org.apache.rocketmq.store.config.MessageStoreConfig;
import org.junit.Before;
import org.junit.Test;
import org.junit.runner.RunWith;
import org.mockito.Mock;
import org.mockito.Spy;
import org.mockito.invocation.InvocationOnMock;
import org.mockito.junit.MockitoJUnitRunner;
import org.mockito.stubbing.Answer;

import java.net.InetSocketAddress;
import java.util.ArrayList;
import java.util.List;
import java.util.Map;

import static org.assertj.core.api.Assertions.assertThat;
import static org.mockito.ArgumentMatchers.any;
import static org.mockito.ArgumentMatchers.anyLong;
import static org.mockito.Mockito.doAnswer;
import static org.mockito.Mockito.mock;
import static org.mockito.Mockito.when;

@RunWith(MockitoJUnitRunner.class)
public class SendMessageProcessorTest {
    private SendMessageProcessor sendMessageProcessor;
    @Mock
    private ChannelHandlerContext handlerContext;
    @Spy
    private BrokerController brokerController = new BrokerController(new BrokerConfig(), new NettyServerConfig(), new NettyClientConfig(), new MessageStoreConfig());
    @Mock
    private MessageStore messageStore;

    @Mock
    private TransactionalMessageService transactionMsgService;

    private String topic = "FooBar";
    private String group = "FooBarGroup";

    @Before
    public void init() {
        brokerController.setMessageStore(messageStore);
        when(messageStore.now()).thenReturn(System.currentTimeMillis());
        Channel mockChannel = mock(Channel.class);
        when(mockChannel.remoteAddress()).thenReturn(new InetSocketAddress(1024));
        when(handlerContext.channel()).thenReturn(mockChannel);
        when(messageStore.lookMessageByOffset(anyLong())).thenReturn(new MessageExt());
        sendMessageProcessor = new SendMessageProcessor(brokerController);
    }

    @Test
    public void testProcessRequest() throws RemotingCommandException {
        when(messageStore.putMessage(any(MessageExtBrokerInner.class))).thenReturn(new PutMessageResult(PutMessageStatus.PUT_OK, new AppendMessageResult(AppendMessageStatus.PUT_OK)));
        assertPutResult(ResponseCode.SUCCESS);
    }

    @Test
    public void testProcessRequest_WithHook() throws RemotingCommandException {
        when(messageStore.putMessage(any(MessageExtBrokerInner.class))).thenReturn(new PutMessageResult(PutMessageStatus.PUT_OK, new AppendMessageResult(AppendMessageStatus.PUT_OK)));
        List<SendMessageHook> sendMessageHookList = new ArrayList<>();
        final SendMessageContext[] sendMessageContext = new SendMessageContext[1];
        SendMessageHook sendMessageHook = new SendMessageHook() {
            @Override
            public String hookName() {
                return null;
            }

            @Override
            public void sendMessageBefore(SendMessageContext context) {
                sendMessageContext[0] = context;
            }

            @Override
            public void sendMessageAfter(SendMessageContext context) {

            }
        };
        sendMessageHookList.add(sendMessageHook);
        sendMessageProcessor.registerSendMessageHook(sendMessageHookList);
        assertPutResult(ResponseCode.SUCCESS);
        System.out.println(sendMessageContext[0]);
        assertThat(sendMessageContext[0]).isNotNull();
        assertThat(sendMessageContext[0].getTopic()).isEqualTo(topic);
        assertThat(sendMessageContext[0].getProducerGroup()).isEqualTo(group);
    }

    @Test
    public void testProcessRequest_FlushTimeOut() throws RemotingCommandException {
        when(messageStore.putMessage(any(MessageExtBrokerInner.class))).thenReturn(new PutMessageResult(PutMessageStatus.FLUSH_DISK_TIMEOUT, new AppendMessageResult(AppendMessageStatus.UNKNOWN_ERROR)));
        assertPutResult(ResponseCode.FLUSH_DISK_TIMEOUT);
    }

    @Test
    public void testProcessRequest_MessageIllegal() throws RemotingCommandException {
        when(messageStore.putMessage(any(MessageExtBrokerInner.class))).thenReturn(new PutMessageResult(PutMessageStatus.MESSAGE_ILLEGAL, new AppendMessageResult(AppendMessageStatus.UNKNOWN_ERROR)));
        assertPutResult(ResponseCode.MESSAGE_ILLEGAL);
    }

    @Test
    public void testProcessRequest_CreateMappedFileFailed() throws RemotingCommandException {
        when(messageStore.putMessage(any(MessageExtBrokerInner.class))).thenReturn(new PutMessageResult(PutMessageStatus.CREATE_MAPEDFILE_FAILED, new AppendMessageResult(AppendMessageStatus.UNKNOWN_
...[9177 characters omitted]...
1024 * 1024 * 10);
        messageStoreConfig.setMaxHashSlotNum(10000);
        messageStoreConfig.setMaxIndexNum(100 * 100);
        messageStoreConfig.setFlushDiskType(FlushDiskType.SYNC_FLUSH);
        messageStoreConfig.setFlushIntervalConsumeQueue(1);
        return new DefaultMessageStore(messageStoreConfig, new BrokerStatsManager("simpleTest"), new MyMessageArrivingListener(), new BrokerConfig());
    }

    @Test
    public void testWriteAndRead() {
        long ipv4HostMsgs = 10;
        long ipv6HostMsgs = 10;
        long totalMsgs = ipv4HostMsgs + ipv6HostMsgs;
        QUEUE_TOTAL = 1;
        MessageBody = StoreMessage.getBytes();
        for (long i = 0; i < ipv4HostMsgs; i++) {
            messageStore.putMessage(buildMessage());
        }

        for (long i = 0; i < ipv6HostMsgs; i++) {
            messageStore.putMessage(buildIPv6HostMessage());
        }

        StoreTestUtil.waitCommitLogReput((DefaultMessageStore) messageStore);

        for (long i = 0; i < totalMsgs; i++) {
            GetMessageResult result = messageStore.getMessage("GROUP_A", "TOPIC_A", 0, i, 1024 * 1024, null);
            assertThat(result).isNotNull();
            result.release();
        }
        verifyThatMasterIsFunctional(totalMsgs, messageStore);
package org.apache.rocketmq.store.dledger;

import io.openmessaging.storage.dledger.DLedgerServer;
import io.openmessaging.storage.dledger.store.file.DLedgerMmapFileStore;
import io.openmessaging.storage.dledger.store.file.MmapFileList;
import java.nio.ByteBuffer;
import java.util.ArrayList;
import java.util.List;
import java.util.UUID;
import org.apache.rocketmq.common.message.MessageDecoder;
import org.apache.rocketmq.common.message.MessageExt;
import org.apache.rocketmq.store.DefaultMessageStore;
import org.apache.rocketmq.store.GetMessageResult;
import org.apache.rocketmq.store.GetMessageStatus;
import org.apache.rocketmq.store.MessageExtBrokerInner;
import org.apache.rocketmq.store.PutMessageResult;
import org.apache.rocketmq.store.PutMessageStatus;
import org.junit.Assert;
import org.junit.Test;

public class DLedgerCommitlogTest extends MessageStoreTestBase {


    @Test
    public void testTruncateCQ() throws Exception {
        String base =  createBaseDir();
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
        String base =  createBaseDir();
        String peers = String.format("n0-localhost:%d", nextPort());
        String group = UUID.randomUUID().toString();
        String topic = UUID.randomUUID().toString();
        {
            DefaultMessageStore messageStore = createDledgerMessageStore(base, group, "n0", peers, null, false, 0);
            Thread.sleep(1000);
            doPutMessages(messageStore, topic, 0, 1000, 0);
            Thread.sleep(100);
            Assert.assertEquals(0, messageStore.getMinOffsetInQueue(topic, 0));
            Assert.assertEquals(1000, messageStore.getMaxOffsetInQueue(topic, 0));
            Assert.assertEquals(0, messageStore.dispatchBehindBytes());
            doGetMessages(messageStore, topic, 0, 1000, 0);
            messageStore.shutdown();
        }

        {
            //normal recover
            DefaultMessageStore messageStore = createDledgerMessageStore(base, group, "n0", peers, null, false, 0);
            Assert.assertEquals(0, messageStore.getMinOffsetInQueue(topic, 0));
            Assert.assertEquals(1000, messageStore.getMaxOffsetInQueue(topic, 0));
            Assert.assertEquals(0, messageStore.dispatchBehindBytes());
            doGetMessages(messageStore, topic, 0, 1000, 0);
            messageStore.shutdown();
        }

        {
            //abnormal recover
            DefaultMessageStore messageStore = createDledgerMessageStore(base, group, "n0", peers, null, true, 0);
            Assert.assertEquals(0, messageStore.getMinOffsetInQueue(topic, 0));
            Assert.assertEquals(1000, messageStore.getMaxOffsetInQueue(topic, 0));
            Assert.assertEquals(0, messageStore.dispatchBehindBytes());
            doGetMessages(messageStore, topic, 0, 1000, 0);
            messageStore.shutdown();
        }
    }



    @Test
    public void testPutAndGetMessage() throws Exception {
        String base =  createBaseDir();
        String peers = String.format("n0-localhost:%d", nextPort());

package org.apache.rocketmq.client;

import org.apache.commons.lang3.StringUtils;
import org.apache.rocketmq.client.exception.MQClientException;
import org.apache.rocketmq.common.MixAll;
import org.junit.Test;

import static org.assertj.core.api.Assertions.assertThat;
import static org.assertj.core.api.Fail.failBecauseExceptionWasNotThrown;

public class ValidatorsTest {

    @Test
    public void testCheckTopic_Success() throws MQClientException {
        Validators.checkTopic("Hello");
        Validators.checkTopic("%RETRY%Hello");
        Validators.checkTopic("_%RETRY%Hello");
        Validators.checkTopic("-%RETRY%Hello");
        Validators.checkTopic("223-%RETRY%Hello");
    }

    @Test
    public void testCheckTopic_HasIllegalCharacters() {
        String illegalTopic = "TOPIC&*^";
        try {
            Validators.checkTopic(illegalTopic);
            failBecauseExceptionWasNotThrown(MQClientException.class);
        } catch (MQClientException e) {
            assertThat(e).hasMessageStartingWith(String.format("The specified topic[%s] contains illegal characters, allowing only %s", illegalTopic, Validators.VALID_PATTERN_STR));
        }
    }

    @Test
    public void testCheckTopic_UseDefaultTopic() {
        String defaultTopic = MixAll.AUTO_CREATE_TOPIC_KEY_TOPIC;
        try {
            Validators.checkTopic(defaultTopic);
            failBecauseExceptionWasNotThrown(MQClientException.class);
        } catch (MQClientException e) {
            assertThat(e).hasMessageStartingWith(String.format("The topic[%s] is conflict with AUTO_CREATE_TOPIC_KEY_TOPIC.", defaultTopic));
        }
    }

    @Test
    public void testCheckTopic_BlankTopic() {
        String blankTopic = "";
        try {
            Validators.checkTopic(blankTopic);
            failBecauseExceptionWasNotThrown(MQClientException.class);
        } catch (MQClientException e) {
            assertThat(e).hasMessageStartingWith("The specified topic is blank");
        }
    }

    @Test
    public void testCheckTopic_TooLongTopic() {
        String tooLongTopic = StringUtils.rightPad("TooLongTopic", Validators.CHARACTER_MAX_LENGTH + 1, "_");
        assertThat(tooLongTopic.length()).isGreaterThan(Validators.CHARACTER_MAX_LENGTH);
        try {
            Validators.checkTopic(tooLongTopic);
            failBecauseExceptionWasNotThrown(MQClientException.class);
        } catch (MQClientException e) {
            assertThat(e).hasMessageStartingWith("The specified topic is longer than topic max length 255.");
        }
    }
}

~~~

#### 8. bash

~~~
sed -n 160,360p broker/src/test/java/org/apache/rocketmq/broker/processor/SendMessageProcessorTest.java; grep -rn "msgContentCheck" --include=*.java .; sed -n 160,215p broker/src/main/java/org/apache/rocketmq/broker/processor/AbstractSendMessageProcessor.java; grep -n "opic" broker/src/main/java/org/apache/rocketmq/broker/processor/AdminBrokerProcessor.java | sed -n 1,50p | grep -i "conflict\|length\|check"
~~~

**Result 8**

~~~
exit code 0, 0.2s
    @Test
    public void testProcessRequest_PropertiesTooLong() throws RemotingCommandException {
        when(messageStore.putMessage(any(MessageExtBrokerInner.class))).thenReturn(new PutMessageResult(PutMessageStatus.PROPERTIES_SIZE_EXCEEDED, new AppendMessageResult(AppendMessageStatus.UNKNOWN_ERROR)));
        assertPutResult(ResponseCode.MESSAGE_ILLEGAL);
    }

    @Test
    public void testProcessRequest_ServiceNotAvailable() throws RemotingCommandException {
        when(messageStore.putMessage(any(MessageExtBrokerInner.class))).thenReturn(new PutMessageResult(PutMessageStatus.SERVICE_NOT_AVAILABLE, new AppendMessageResult(AppendMessageStatus.UNKNOWN_ERROR)));
        assertPutResult(ResponseCode.SERVICE_NOT_AVAILABLE);
    }

    @Test
    public void testProcessRequest_SlaveNotAvailable() throws RemotingCommandException {
        when(messageStore.putMessage(any(MessageExtBrokerInner.class))).thenReturn(new PutMessageResult(PutMessageStatus.SLAVE_NOT_AVAILABLE, new AppendMessageResult(AppendMessageStatus.UNKNOWN_ERROR)));
        assertPutResult(ResponseCode.SLAVE_NOT_AVAILABLE);
    }

    @Test
    public void testProcessRequest_WithMsgBack() throws RemotingCommandException {
        when(messageStore.putMessage(any(MessageExtBrokerInner.class))).thenReturn(new PutMessageResult(PutMessageStatus.PUT_OK, new AppendMessageResult(AppendMessageStatus.PUT_OK)));
        final RemotingCommand request = createSendMsgBackCommand(RequestCode.CONSUMER_SEND_MSG_BACK);

        sendMessageProcessor = new SendMessageProcessor(brokerController);
        final RemotingCommand response = sendMessageProcessor.processRequest(handlerContext, request);
        assertThat(response).isNotNull();
        assertThat(response.getCode()).isEqualTo(ResponseCode.SUCCESS);
    }

    @Test
    public void testProcessRequest_Transaction() throws RemotingCommandException {
        brokerController.setTransactionalMessageService(transactionMsgService);
        when(brokerController.getTransactionalMessageService().prepareMessage(any(MessageExtBrokerInner.class))).thenReturn(new PutMessageResult(PutMessageStatus.PUT_OK, new AppendMessageResult(AppendMessageStatus.PUT_OK)));
        RemotingCommand request = createSendTransactionMsgCommand(RequestCode.SEND_MESSAGE);
        final RemotingCommand[] response = new RemotingCommand[1];
        doAnswer(new Answer() {
            @Override
            public Object answer(InvocationOnMock invocation) throws Throwable {
                response[0] = invocation.getArgument(0);
                return null;
            }
        }).when(handlerContext).writeAndFlush(any(Object.class));
        RemotingCommand responseToReturn = sendMessageProcessor.processRequest(handlerContext, request);
        if (responseToReturn != null) {
            assertThat(response[0]).isNull();
            response[0] = responseToReturn;
        }
        assertThat(response[0].getCode()).isEqualTo(ResponseCode.SUCCESS);

    }
    private RemotingCommand createSendTransactionMsgCommand(int requestCode) {
        SendMessageRequestHeader header = createSendMsgRequestHeader();
        int sysFlag = header.getSysFlag();
        Map<String, String> oriProps = MessageDecoder.string2messageProperties(header.getProperties());
        oriProps.put(MessageConst.PROPERTY_TRANSACTION_PREPARED, "true");
        header.setProperties(MessageDecoder.messageProperties2String(oriProps));
        sysFlag |= MessageSysFlag.TRANSACTION_PREPARED_TYPE;
        header.setSysFlag(sysFlag);
        RemotingCommand request = RemotingCommand.createRequestCommand(requestCode, header);
        request.setBody(new byte[] {'a'});
        request.makeCustomHeaderToNet();
        return request;
    }

    private SendMessageRequestHeader createSendMsgRequestHeader() {
        SendMessageRequestHeader requestHeader = new SendMessageRequestHeader();
        requestHeader.setProducerGroup(group);
        requestHeader.setTopic(topic);
        requestHeader.setDefaultTopic(MixAll.AUTO_CREATE_TOPIC_KEY_TOPIC);
        requestHeader.setDefaultTopicQueueNums(3);
        requestHeader.setQueueId(1);
        requestHeader.setSysFlag(0);
        requestHeader.setBornTimestamp(System.currentTimeMillis());
        requestHeader.setFlag(124);
        requestHeader.setReconsumeTimes(0);
        return requestHeader;
    }

    private RemotingCommand createSendMsgCommand(int requestCode) {
        SendMessageRequestHeader requestHeader = createSendMsgRequestHeader();

        RemotingCommand request = RemotingCommand.createRequestCommand(requestCode, requestHeader);
        request.setBody(new byte[] {'a'});
        request.makeCustomHeaderToNet();
        return request;
    }

    private RemotingCommand createSendMsgBackCommand(int requestCode) {
        ConsumerSendMsgBackRequestHeader requestHeader = new ConsumerSendMsgBackRequestHeader();

        requestHeader.setMaxReconsumeTimes(3);
        requestHeader.setDelayLevel(4);
        requestHeader.setGroup(group);
        requestHeader.setOffset(123L);

        RemotingCommand request = RemotingCommand.createRequestCommand(requestCode, requestHeader);
        request.makeCustomHeaderToNet();
        return request;
    }

    private void assertPutResult(int responseCode) throws RemotingCommandException {
        final RemotingCommand request = createSendMsgCommand(RequestCode.SEND_MESSAGE);
        final RemotingCommand[] response = new RemotingCommand[1];
        doAnswer(new Answer() {
            @Override
            public Object answer(InvocationOnMock invocation) throws Throwable {
                response[0] = invocation.getArgument(0);
                return null;
            }
        }).when(handlerContext).writeAndFlush(any(Object.class));
        RemotingCommand responseToReturn = sendMessageProcessor.processRequest(handlerContext, request);
        if (responseToReturn != null) {
            assertThat(response[0]).isNull();
            response[0] = responseToReturn;
        }
        assertThat(response[0].getCode()).isEqualTo(responseCode);
        assertThat(response[0].getOpaque()).isEqualTo(request.getOpaque());
    }
}./broker/src/main/java/org/apache/rocketmq/broker/processor/AbstractSendMessageProcessor.java:142:    protected RemotingCommand msgContentCheck(final ChannelHandlerContext ctx,
            return response;
        }
        return response;
    }

    protected RemotingCommand msgCheck(final ChannelHandlerContext ctx,
        final SendMessageRequestHeader requestHeader, final RemotingCommand response) {
        if (!PermName.isWriteable(this.brokerController.getBrokerConfig().getBrokerPermission())
            && this.brokerController.getTopicConfigManager().isOrderTopic(requestHeader.getTopic())) {
            response.setCode(ResponseCode.NO_PERMISSION);
            response.setRemark("the broker[" + this.brokerController.getBrokerConfig().getBrokerIP1()
                + "] sending message is forbidden");
            return response;
        }
        if (!this.brokerController.getTopicConfigManager().isTopicCanSendMessage(requestHeader.getTopic())) {
            String errorMsg = "the topic[" + requestHeader.getTopic() + "] is conflict with system reserved words.";
            log.warn(errorMsg);
            response.setCode(ResponseCode.SYSTEM_ERROR);
            response.setRemark(errorMsg);
            return response;
        }

        TopicConfig topicConfig =
            this.brokerController.getTopicConfigManager().selectTopicConfig(requestHeader.getTopic());
        if (null == topicConfig) {
            int topicSysFlag = 0;
            if (requestHeader.isUnitMode()) {
                if (requestHeader.getTopic().startsWith(MixAll.RETRY_GROUP_TOPIC_PREFIX)) {
                    topicSysFlag = TopicSysFlag.buildSysFlag(false, true);
                } else {
                    topicSysFlag = TopicSysFlag.buildSysFlag(true, false);
                }
            }

            log.warn("the topic {} not exist, producer: {}", requestHeader.getTopic(), ctx.channel().remoteAddress());
            topicConfig = this.brokerController.getTopicConfigManager().createTopicInSendMessageMethod(
                requestHeader.getTopic(),
                requestHeader.getDefaultTopic(),
                RemotingHelper.parseChannelRemoteAddr(ctx.channel()),
                requestHeader.getDefaultTopicQueueNums(), topicSysFlag);

            if (null == topicConfig) {
                if (requestHeader.getTopic().startsWith(MixAll.RETRY_GROUP_TOPIC_PREFIX)) {
                    topicConfig =
                        this.brokerController.getTopicConfigManager().createTopicInSendMessageBackMethod(
                            requestHeader.getTopic(), 1, PermName.PERM_WRITE | PermName.PERM_READ,
                            topicSysFlag);
                }
            }

            if (null == topicConfig) {
                response.setCode(ResponseCode.TOPIC_NOT_EXIST);
                response.setRemark("topic[" + requestHeader.getTopic() + "] not exist, apply first please!"
                    + FAQUrl.suggestTodo(FAQUrl.APPLY_TOPIC_URL));
                return response;
            }
254:            String errorMsg = "the topic[" + requestHeader.getTopic() + "] is conflict with system reserved words.";

~~~

#### 9. bash

~~~
grep -n "@Test\|public void\|private .*(\|^import\|^}" store/src/test/java/org/apache/rocketmq/store/DefaultMessageStoreTest.java; sed -n 480,720p store/src/test/java/org/apache/rocketmq/store/DefaultMessageStoreTest.java
~~~

**Result 9**

~~~
exit code 0, 0.1s
20:import java.io.File;
21:import java.io.RandomAccessFile;
22:import java.lang.reflect.InvocationTargetException;
23:import java.lang.reflect.Method;
24:import java.net.InetAddress;
25:import java.net.InetSocketAddress;
26:import java.net.SocketAddress;
27:import java.net.UnknownHostException;
28:import java.nio.ByteBuffer;
29:import java.nio.MappedByteBuffer;
30:import java.nio.channels.FileChannel;
31:import java.nio.channels.OverlappingFileLockException;
32:import java.util.Map;
33:import java.util.Random;
34:import java.util.concurrent.atomic.AtomicInteger;
35:import org.apache.rocketmq.common.BrokerConfig;
36:import org.apache.rocketmq.common.UtilAll;
37:import org.apache.rocketmq.common.message.MessageExt;
38:import org.apache.rocketmq.store.config.FlushDiskType;
39:import org.apache.rocketmq.store.config.MessageStoreConfig;
40:import org.apache.rocketmq.store.config.StorePathConfigHelper;
41:import org.apache.rocketmq.store.stats.BrokerStatsManager;
42:import org.junit.After;
43:import org.junit.Before;
44:import org.junit.Test;
45:import org.junit.runner.RunWith;
46:import org.mockito.junit.MockitoJUnitRunner;
48:import static org.assertj.core.api.Assertions.assertThat;
49:import static org.junit.Assert.assertTrue;
50:import static org.mockito.Mockito.mock;
56:    private AtomicInteger QueueId = new AtomicInteger(0);
63:    public void init() throws Exception {
73:    @Test(expected = OverlappingFileLockException.class)
74:    public void test_repeat_restart() throws Exception {
98:    public void destroy() {
107:    private MessageStore buildMessageStore() throws Exception {
118:    @Test
119:    public void testWriteAndRead() {
143:    @Test
144:    public void testLookMessageByOffset_OffsetIsFirst() {
159:    @Test
160:    public void testLookMessageByOffset_OffsetIsLast() {
173:    @Test
174:    public void testLookMessageByOffset_OffsetIsOutOfBound() {
186:    @Test
187:    public void testGetOffsetInQueueByTime() {
205:    @Test
206:    public void testGetOffsetInQueueByTime_TimestampIsSkewing() {
230:    @Test
231:    public void testGetOffsetInQueueByTime_TimestampSkewingIsLarge() {
256:    @Test
257:    public void testGetOffsetInQueueByTime_ConsumeQueueNotFound1() {
272:    @Test
273:    public void testGetOffsetInQueueByTime_ConsumeQueueNotFound2() {
287:    @Test
288:    public void testGetOffsetInQueueByTime_ConsumeQueueOffsetNotExist() {
303:    @Test
304:    public void testGetMessageStoreTimeStamp() {
320:    @Test
321:    public void testGetStoreTime_ParamIsNull() {
327:    @Test
328:    public void testGetStoreTime_EverythingIsOk() {
345:    @Test
346:    public void testGetStoreTime_PhyOffsetIsLessThanCommitLogMinOffset() {
362:    private DefaultMessageStore getDefaultMessageStore() {
366:    private AppendMessageResult[] putMessages(int totalCount, String topic, int queueId) {
370:    private AppendMessageResult[] putMessages(int totalCount, String topic, int queueId, boolean interval) {
392:    private long getMaxOffset(AppendMessageResult[] appendMessageResultArray) {
400:    private String buildMessageBodyByOffset(String message, long i) {
404:    private long getStoreTime(SelectMappedBufferResult result) {
414:    private MessageExtBrokerInner buildMessage(byte[] messageBody, String topic) {
429:    private MessageExtBrokerInner buildIPv6HostMessage(byte[] messageBody, String topic) {
458:    private MessageExtBrokerInner buildMessage() {
462:    private MessageExtBrokerInner buildIPv6HostMessage() {
466:    private void verifyThatMasterIsFunctional(long totalMsgs, MessageStore master) {
481:    @Test
482:    public void testPullSize() throws Exception {
510:    @Test
511:    public void testRecover() throws Exception {
608:    private void damageCommitlog(long offset) throws Exception {
630:        public void arriving(String topic, int queueId, long logicOffset, long tagsCode, long msgStoreTime,
634:}

    @Test
    public void testPullSize() throws Exception {
        String topic = "pullSizeTopic";

        for (int i = 0; i < 32; i++) {
            MessageExtBrokerInner messageExtBrokerInner = buildMessage();
            messageExtBrokerInner.setTopic(topic);
            messageExtBrokerInner.setQueueId(0);
            messageStore.putMessage(messageExtBrokerInner);
        }
        // wait for consume queue build
        // the sleep time should be great than consume queue flush interval
        //Thread.sleep(100);
        StoreTestUtil.waitCommitLogReput((DefaultMessageStore) messageStore);
        String group = "simple";
        GetMessageResult getMessageResult32 = messageStore.getMessage(group, topic, 0, 0, 32, null);
        assertThat(getMessageResult32.getMessageBufferList().size()).isEqualTo(32);
        getMessageResult32.release();

        GetMessageResult getMessageResult20 = messageStore.getMessage(group, topic, 0, 0, 20, null);
        assertThat(getMessageResult20.getMessageBufferList().size()).isEqualTo(20);

        getMessageResult20.release();
        GetMessageResult getMessageResult45 = messageStore.getMessage(group, topic, 0, 0, 10, null);
        assertThat(getMessageResult45.getMessageBufferList().size()).isEqualTo(10);
        getMessageResult45.release();

    }

    @Test
    public void testRecover() throws Exception {
        String topic = "recoverTopic";
        MessageBody = StoreMessage.getBytes();
        for (int i = 0; i < 100; i++) {
            MessageExtBrokerInner messageExtBrokerInner = buildMessage();
            messageExtBrokerInner.setTopic(topic);
            messageExtBrokerInner.setQueueId(0);
            messageStore.putMessage(messageExtBrokerInner);
        }

        // Thread.sleep(100);//wait for build consumer queue
        StoreTestUtil.waitCommitLogReput((DefaultMessageStore) messageStore);

        long maxPhyOffset = messageStore.getMaxPhyOffset();
        long maxCqOffset = messageStore.getMaxOffsetInQueue(topic, 0);

        //1.just reboot
        messageStore.shutdown();
        messageStore = buildMessageStore();
        boolean load = messageStore.load();
        assertTrue(load);
        messageStore.start();
        assertTrue(maxPhyOffset == messageStore.getMaxPhyOffset());
        assertTrue(maxCqOffset == messageStore.getMaxOffsetInQueue(topic, 0));

        //2.damage commitlog and reboot normal
        for (int i = 0; i < 100; i++) {
            MessageExtBrokerInner messageExtBrokerInner = buildMessage();
            messageExtBrokerInner.setTopic(topic);
            messageExtBrokerInner.setQueueId(0);
            messageStore.putMessage(messageExtBrokerInner);
        }
        //Thread.sleep(100);
        StoreTestUtil.waitCommitLogReput((DefaultMessageStore) messageStore);
        long secondLastPhyOffset = messageStore.getMaxPhyOffset();
        long secondLastCqOffset = messageStore.getMaxOffsetInQueue(topic, 0);

        MessageExtBrokerInner messageExtBrokerInner = buildMessage();
        messageExtBrokerInner.setTopic(topic);
        messageExtBrokerInner.setQueueId(0);
        messageStore.putMessage(messageExtBrokerInner);

        messageStore.shutdown();

        //damage last message
        damageCommitlog(secondLastPhyOffset);

        //reboot
        messageStore = buildMessageStore();
        load = messageStore.load();
        assertTrue(load);
        messageStore.start();
        assertTrue(secondLastPhyOffset == messageStore.getMaxPhyOffset());
        assertTrue(secondLastCqOffset == messageStore.getMaxOffsetInQueue(topic, 0));

        //3.damage commitlog and reboot abnormal
        for (int i = 0; i < 100; i++) {
            messageExtBrokerInner = buildMessage();
            messageExtBrokerInner.setTopic(topic);
            messageExtBrokerInner.setQueueId(0);
            messageStore.putMessage(messageExtBrokerInner);
        }
        //Thread.sleep(100);
        StoreTestUtil.waitCommitLogReput((DefaultMessageStore) messageStore);
        secondLastPhyOffset = messageStore.getMaxPhyOffset();
        secondLastCqOffset = messageStore.getMaxOffsetInQueue(topic, 0);

        messageExtBrokerInner = buildMessage();
        messageExtBrokerInner.setTopic(topic);
        messageExtBrokerInner.setQueueId(0);
        messageStore.putMessage(messageExtBrokerInner);
        messageStore.shutdown();

        //damage last message
        damageCommitlog(secondLastPhyOffset);
        //add abort file
        String fileName = StorePathConfigHelper.getAbortFile(((DefaultMessageStore) messageStore).getMessageStoreConfig().getStorePathRootDir());
        File file = new File(fileName);
        MappedFile.ensureDirOK(file.getParent());
        file.createNewFile();

        messageStore = buildMessageStore();
        load = messageStore.load();
        assertTrue(load);
        messageStore.start();
        assertTrue(secondLastPhyOffset == messageStore.getMaxPhyOffset());
        assertTrue(secondLastCqOffset == messageStore.getMaxOffsetInQueue(topic, 0));

        //message write again
        for (int i = 0; i < 100; i++) {
            messageExtBrokerInner = buildMessage();
            messageExtBrokerInner.setTopic(topic);
            messageExtBrokerInner.setQueueId(0);
            messageStore.putMessage(messageExtBrokerInner);
        }
    }

    private void damageCommitlog(long offset) throws Exception {
        MessageStoreConfig messageStoreConfig = new MessageStoreConfig();
        File file = new File(messageStoreConfig.getStorePathCommitLog() + File.separator + "00000000000000000000");

        FileChannel fileChannel = new RandomAccessFile(file, "rw").getChannel();
        MappedByteBuffer mappedByteBuffer = fileChannel.map(FileChannel.MapMode.READ_WRITE, 0, 1024 * 1024 * 10);

        int bodyLen = mappedByteBuffer.getInt((int) offset + 84);
        int topicLenIndex = (int) offset + 84 + bodyLen + 4;
        mappedByteBuffer.position(topicLenIndex);
        mappedByteBuffer.putInt(0);
        mappedByteBuffer.putInt(0);
        mappedByteBuffer.putInt(0);
        mappedByteBuffer.putInt(0);

        mappedByteBuffer.force();
        fileChannel.force(true);
        fileChannel.close();
    }

    private class MyMessageArrivingListener implements MessageArrivingListener {
        @Override
        public void arriving(String topic, int queueId, long logicOffset, long tagsCode, long msgStoreTime,
            byte[] filterBitMap, Map<String, String> properties) {
        }
    }
}

~~~

#### 10. bash

~~~
sed -n 130,250p common/src/test/java/org/apache/rocketmq/common/message/MessageDecoderTest.java; sed -n 130,200p store/src/test/java/org/apache/rocketmq/store/dledger/DLedgerCommitlogTest.java; sed -n 40,150p store/src/test/java/org/apache/rocketmq/store/dledger/MessageStoreTestBase.java
~~~

**Result 10**

~~~
exit code 0, 0.1s
        assertThat("3.14").isEqualTo(properties.get("c"));
    }

    @Test
    public void testEncodeAndDecode() {
        MessageExt messageExt = new MessageExt();

        messageExt.setMsgId("645100FA00002A9F000000489A3AA09E");
        messageExt.setTopic("abc");
        messageExt.setBody("hello!q!".getBytes());
        try {
            messageExt.setBornHost(new InetSocketAddress(InetAddress.getByName("127.0.0.1"), 0));
        } catch (UnknownHostException e) {
            e.printStackTrace();
            assertThat(Boolean.FALSE).isTrue();
        }
        messageExt.setBornTimestamp(System.currentTimeMillis());
        messageExt.setCommitLogOffset(123456);
        messageExt.setPreparedTransactionOffset(0);
        messageExt.setQueueId(1);
        messageExt.setQueueOffset(123);
        messageExt.setReconsumeTimes(0);
        try {
            messageExt.setStoreHost(new InetSocketAddress(InetAddress.getLocalHost(), 0));
        } catch (UnknownHostException e) {
            e.printStackTrace();
            assertThat(Boolean.FALSE).isTrue();
        }

        messageExt.putUserProperty("a", "123");
        messageExt.putUserProperty("b", "hello");
        messageExt.putUserProperty("c", "3.14");

        byte[] msgBytes = new byte[0];
        try {
            msgBytes = MessageDecoder.encode(messageExt, false);
        } catch (Exception e) {
            e.printStackTrace();
            assertThat(Boolean.FALSE).isTrue();
        }

        ByteBuffer byteBuffer = ByteBuffer.allocate(msgBytes.length);
        byteBuffer.put(msgBytes);

        byteBuffer.clear();
        MessageExt decodedMsg = MessageDecoder.decode(byteBuffer);

        assertThat(decodedMsg).isNotNull();
        assertThat(1).isEqualTo(decodedMsg.getQueueId());
        assertThat(123456L).isEqualTo(decodedMsg.getCommitLogOffset());
        assertThat("hello!q!".getBytes()).isEqualTo(decodedMsg.getBody());

        int msgIDLength = 4 + 4 + 8;
        ByteBuffer byteBufferMsgId = ByteBuffer.allocate(msgIDLength);
        String msgId = createMessageId(byteBufferMsgId, messageExt.getStoreHostBytes(), messageExt.getCommitLogOffset());
        assertThat(msgId).isEqualTo(decodedMsg.getMsgId());

        assertThat("abc").isEqualTo(decodedMsg.getTopic());
    }

    @Test
    public void testEncodeAndDecodeOnIPv6Host() {
        MessageExt messageExt = new MessageExt();

        messageExt.setMsgId("24084004018081003FAA1DDE2B3F898A00002A9F0000000000000CA0");
        messageExt.setBornHostV6Flag();
        messageExt.setStoreHostAddressV6Flag();
        messageExt.setTopic("abc");
        messageExt.setBody("hello!q!".getBytes());
        try {
            messageExt.setBornHost(new InetSocketAddress(InetAddress.getByName("1050:0000:0000:0000:0005:0600:300c:326b"), 0));
        } catch (UnknownHostException e) {
            e.printStackTrace();
            assertThat(Boolean.FALSE).isTrue();
        }
        messageExt.setBornTimestamp(System.currentTimeMillis());
        messageExt.setCommitLogOffset(123456);
        messageExt.setPreparedTransactionOffset(0);
        messageExt.setQueueId(1);
        messageExt.setQueueOffset(123);
        messageExt.setReconsumeTimes(0);
        try {
            messageExt.setStoreHost(new InetSocketAddress(InetAddress.getByName("::1"), 0));
        } catch (UnknownHostException e) {
            e.printStackTrace();
            assertThat(Boolean.FALSE).isTrue();
        }

        messageExt.putUserProperty("a", "123");
        messageExt.putUserProperty("b", "hello");
        messageExt.putUserProperty("c", "3.14");

        byte[] msgBytes = new byte[0];
        try {
            msgBytes = MessageDecoder.encode(messageExt, false);
        } catch (Exception e) {
            e.printStackTrace();
            assertThat(Boolean.FALSE).isTrue();
        }

        ByteBuffer byteBuffer = ByteBuffer.allocate(msgBytes.length);
        byteBuffer.put(msgBytes);

        byteBuffer.clear();
        MessageExt decodedMsg = MessageDecoder.decode(byteBuffer);

        assertThat(decodedMsg).isNotNull();
        assertThat(1).isEqualTo(decodedMsg.getQueueId());
        assertThat(123456L).isEqualTo(decodedMsg.getCommitLogOffset());
        assertThat("hello!q!".getBytes()).isEqualTo(decodedMsg.getBody());
        assertThat(48).isEqualTo(decodedMsg.getSysFlag());

        int msgIDLength = 16 + 4 + 8;
        ByteBuffer byteBufferMsgId = ByteBuffer.allocate(msgIDLength);
        String msgId = createMessageId(byteBufferMsgId, messageExt.getStoreHostBytes(), messageExt.getCommitLogOffset());
        assertThat(msgId).isEqualTo(decodedMsg.getMsgId());

        assertThat("abc").isEqualTo(decodedMsg.getTopic());
    }
}
            doGetMessages(messageStore, topic, 0, 1000, 0);
            messageStore.shutdown();
        }
    }



    @Test
    public void testPutAndGetMessage() throws Exception {
        String base =  createBaseDir();
        String peers = String.format("n0-localhost:%d", nextPort());
        String group = UUID.randomUUID().toString();
        DefaultMessageStore messageStore = createDledgerMessageStore(base, group, "n0", peers, null, false, 0);
        Thread.sleep(1000);
        String topic = UUID.randomUUID().toString();

        List<PutMessageResult> results = new ArrayList<>();
        for (int i = 0; i < 10; i++) {
            MessageExtBrokerInner msgInner =
                i < 5 ? buildMessage() : buildIPv6HostMessage();
            msgInner.setTopic(topic);
            msgInner.setQueueId(0);
            PutMessageResult putMessageResult = messageStore.putMessage(msgInner);
            results.add(putMessageResult);
            Assert.assertEquals(PutMessageStatus.PUT_OK, putMessageResult.getPutMessageStatus());
            Assert.assertEquals(i, putMessageResult.getAppendMessageResult().getLogicsOffset());
        }
        Thread.sleep(100);
        Assert.assertEquals(0, messageStore.getMinOffsetInQueue(topic, 0));
        Assert.assertEquals(10, messageStore.getMaxOffsetInQueue(topic, 0));
        Assert.assertEquals(0, messageStore.dispatchBehindBytes());
        GetMessageResult getMessageResult =  messageStore.getMessage("group", topic, 0, 0, 32, null);
        Assert.assertEquals(GetMessageStatus.FOUND, getMessageResult.getStatus());

        Assert.assertEquals(10, getMessageResult.getMessageBufferList().size());
        Assert.assertEquals(10, getMessageResult.getMessageMapedList().size());

        for (int i = 0; i < results.size(); i++) {
            ByteBuffer buffer = getMessageResult.getMessageBufferList().get(i);
            MessageExt messageExt = MessageDecoder.decode(buffer);
            Assert.assertEquals(i, messageExt.getQueueOffset());
            Assert.assertEquals(results.get(i).getAppendMessageResult().getMsgId(), messageExt.getMsgId());
            Assert.assertEquals(results.get(i).getAppendMessageResult().getWroteOffset(), messageExt.getCommitLogOffset());
        }
        messageStore.destroy();
        messageStore.shutdown();
    }


    @Test
    public void testCommittedPos() throws Exception {
        String peers = String.format("n0-localhost:%d;n1-localhost:%d", nextPort(), nextPort());
        String group = UUID.randomUUID().toString();
        DefaultMessageStore leaderStore = createDledgerMessageStore(createBaseDir(), group,"n0", peers, "n0", false, 0);

        String topic = UUID.randomUUID().toString();
        MessageExtBrokerInner msgInner =  buildMessage();
        msgInner.setTopic(topic);
        msgInner.setQueueId(0);
        PutMessageResult putMessageResult = leaderStore.putMessage(msgInner);
        Assert.assertEquals(PutMessageStatus.OS_PAGECACHE_BUSY, putMessageResult.getPutMessageStatus());

        Thread.sleep(1000);

        Assert.assertEquals(0, leaderStore.getCommitLog().getMaxOffset());
        Assert.assertEquals(0, leaderStore.getMaxOffsetInQueue(topic, 0));


        DefaultMessageStore followerStore = createDledgerMessageStore(createBaseDir(), group,"n1", peers, "n0", false, 0);
        Thread.sleep(2000);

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
        DefaultMessageStore defaultMessageStore = new DefaultMessageStore(storeConfig,  new BrokerStatsManager("DLedgerCommitlogTest"), (topic, queueId, logicOffset, tagsCode, msgStoreTime, filterBitMap, properties) -> {

        }, new BrokerConfig());
        DLedgerServer dLegerServer = ((DLedgerCommitLog) defaultMessageStore.getCommitLog()).getdLedgerServer();
        if (leaderId != null) {
            dLegerServer.getdLedgerConfig().setEnableLeaderElector(false);
            if (selfId.equals(leaderId)) {
                dLegerServer.getMemberState().changeToLeader(-1);
            } else {
                dLegerServer.getMemberState().changeToFollower(-1, leaderId);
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
        DefaultMessageStore defaultMessageStore = new DefaultMessageStore(storeConfig,  new BrokerStatsManager("CommitlogTest"), (topic, queueId, logicOffset, tagsCode, msgStoreTime, filterBitMap, properties) -> {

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

~~~

#### 11. bash

~~~
sed -n 300,385p store/src/main/java/org/apache/rocketmq/store/CommitLog.java; sed -n 175,225p store/src/test/java/org/apache/rocketmq/store/BatchPutMessageTest.java
~~~

**Result 11**

~~~
exit code 0, 0.1s
                    if (checkCRC) {
                        int crc = UtilAll.crc32(bytesContent, 0, bodyLen);
                        if (crc != bodyCRC) {
                            log.warn("CRC check failed. bodyCRC={}, currentCRC={}", crc, bodyCRC);
                            return new DispatchRequest(-1, false/* success */);
                        }
                    }
                } else {
                    byteBuffer.position(byteBuffer.position() + bodyLen);
                }
            }

            byte topicLen = byteBuffer.get();
            byteBuffer.get(bytesContent, 0, topicLen);
            String topic = new String(bytesContent, 0, topicLen, MessageDecoder.CHARSET_UTF8);

            long tagsCode = 0;
            String keys = "";
            String uniqKey = null;

            short propertiesLength = byteBuffer.getShort();
            Map<String, String> propertiesMap = null;
            if (propertiesLength > 0) {
                byteBuffer.get(bytesContent, 0, propertiesLength);
                String properties = new String(bytesContent, 0, propertiesLength, MessageDecoder.CHARSET_UTF8);
                propertiesMap = MessageDecoder.string2messageProperties(properties);

                keys = propertiesMap.get(MessageConst.PROPERTY_KEYS);

                uniqKey = propertiesMap.get(MessageConst.PROPERTY_UNIQ_CLIENT_MESSAGE_ID_KEYIDX);

                String tags = propertiesMap.get(MessageConst.PROPERTY_TAGS);
                if (tags != null && tags.length() > 0) {
                    tagsCode = MessageExtBrokerInner.tagsString2tagsCode(MessageExt.parseTopicFilterType(sysFlag), tags);
                }

                // Timing message processing
                {
                    String t = propertiesMap.get(MessageConst.PROPERTY_DELAY_TIME_LEVEL);
                    if (ScheduleMessageService.SCHEDULE_TOPIC.equals(topic) && t != null) {
                        int delayLevel = Integer.parseInt(t);

                        if (delayLevel > this.defaultMessageStore.getScheduleMessageService().getMaxDelayLevel()) {
                            delayLevel = this.defaultMessageStore.getScheduleMessageService().getMaxDelayLevel();
                        }

                        if (delayLevel > 0) {
                            tagsCode = this.defaultMessageStore.getScheduleMessageService().computeDeliverTimestamp(delayLevel,
                                storeTimestamp);
                        }
                    }
                }
            }

            int readLength = calMsgLength(sysFlag, bodyLen, topicLen, propertiesLength);
            if (totalSize != readLength) {
                doNothingForDeadCode(reconsumeTimes);
                doNothingForDeadCode(flag);
                doNothingForDeadCode(bornTimeStamp);
                doNothingForDeadCode(byteBuffer1);
                doNothingForDeadCode(byteBuffer2);
                log.error(
                    "[BUG]read total count not equals msg total size. totalSize={}, readTotalCount={}, bodyLen={}, topicLen={}, propertiesLength={}",
                    totalSize, readLength, bodyLen, topicLen, propertiesLength);
                return new DispatchRequest(totalSize, false/* success */);
            }

            return new DispatchRequest(
                topic,
                queueId,
                physicOffset,
                totalSize,
                tagsCode,
                storeTimestamp,
                queueOffset,
                keys,
                uniqKey,
                sysFlag,
                preparedTransactionOffset,
                propertiesMap
            );
        } catch (Exception e) {
        }

        return new DispatchRequest(-1, false /* success */);
    }
            assertThat(result.getStatus()).isEqualTo(GetMessageStatus.FOUND);
            result.release();
        }

    }

    private int calMsgLength(int bodyLength, int topicLength, int propertiesLength) {
        final int msgLen = 4 //TOTALSIZE
                + 4 //MAGICCODE
                + 4 //BODYCRC
                + 4 //QUEUEID
                + 4 //FLAG
                + 8 //QUEUEOFFSET
                + 8 //PHYSICALOFFSET
                + 4 //SYSFLAG
                + 8 //BORNTIMESTAMP
                + 8 //BORNHOST
                + 8 //STORETIMESTAMP
                + 8 //STOREHOSTADDRESS
                + 4 //RECONSUMETIMES
                + 8 //Prepared Transaction Offset
                + 4 + (bodyLength > 0 ? bodyLength : 0) //BODY
                + 1 + topicLength //TOPIC
                + 2 + (propertiesLength > 0 ? propertiesLength : 0) //propertiesLength
                + 0;
        return msgLen;
    }

    private int calIPv6HostMsgLength(int bodyLength, int topicLength, int propertiesLength) {
        final int msgLen = 4 //TOTALSIZE
            + 4 //MAGICCODE
            + 4 //BODYCRC
            + 4 //QUEUEID
            + 4 //FLAG
            + 8 //QUEUEOFFSET
            + 8 //PHYSICALOFFSET
            + 4 //SYSFLAG
            + 8 //BORNTIMESTAMP
            + 20 //BORNHOST
            + 8 //STORETIMESTAMP
            + 20 //STOREHOSTADDRESS
            + 4 //RECONSUMETIMES
            + 8 //Prepared Transaction Offset
            + 4 + (bodyLength > 0 ? bodyLength : 0) //BODY
            + 1 + topicLength //TOPIC
            + 2 + (propertiesLength > 0 ? propertiesLength : 0) //propertiesLength
            + 0;
        return msgLen;
    }

    public String messageProperties2String(Map<String, String> properties) {

~~~

#### 12. edit

~~~
{
 "path": "common/src/test/java/org/apache/rocketmq/common/message/MessageDecoderTest.java",
 "old": "    @Test\n    public void testEncodeAndDecodeOnIPv6Host() {",
 "new": "    @Test\n    public void testEncodeAndDecode_LongTopic() throws Exception {\n        for (int topicLength : new int[] {127, 128, 200, 255}) {\n            String topic = new String(new char[topicLength]).replace('\\0', 't');\n            MessageExt messageExt = new MessageExt();\n            messageExt.setTopic(topic);\n            messageExt.setBody(\"hello!q!\".getBytes());\n            messageExt.setBornHost(new InetSocketAddress(InetAddress.getByName(\"127.0.0.1\"), 0));\n            messageExt.setStoreHost(new InetSocketAddress(InetAddress.getByName(\"127.0.0.1\"), 0));\n            messageExt.setCommitLogOffset(123456);\n            messageExt.putUserProperty(\"a\", \"123\");\n\n            byte[] msgBytes = MessageDecoder.encode(messageExt, false);\n\n            Map<String, String> properties = MessageDecoder.decodeProperties(ByteBuffer.wrap(msgBytes));\n            assertThat(properties).isNotNull();\n            assertThat(properties.get(\"a\")).isEqualTo(\"123\");\n\n            MessageExt decodedMsg = MessageDecoder.decode(ByteBuffer.wrap(msgBytes));\n            assertThat(decodedMsg).isNotNull();\n            assertThat(decodedMsg.getTopic()).isEqualTo(topic);\n            assertThat(decodedMsg.getBody()).isEqualTo(\"hello!q!\".getBytes());\n            assertThat(decodedMsg.getUserProperty(\"a\")).isEqualTo(\"123\");\n        }\n    }\n\n    @Test\n    public void testEncodeAndDecodeOnIPv6Host() {"
}
~~~

**Result 12**

~~~
Edited common/src/test/java/org/apache/rocketmq/common/message/MessageDecoderTest.java (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 13. edit

~~~
{
 "path": "store/src/test/java/org/apache/rocketmq/store/DefaultMessageStoreTest.java",
 "old": "    @Test\n    public void testRecover() throws Exception {",
 "new": "    @Test\n    public void testPutMessage_LongTopic() throws Exception {\n        MessageBody = StoreMessage.getBytes();\n        int[] topicLengths = new int[] {127, 128, 255};\n        for (int topicLength : topicLengths) {\n            PutMessageResult result = messageStore.putMessage(buildMessage(MessageBody, buildTopic(topicLength)));\n            assertThat(result.getPutMessageStatus()).isEqualTo(PutMessageStatus.PUT_OK);\n        }\n        StoreTestUtil.waitCommitLogReput((DefaultMessageStore) messageStore);\n        verifyLongTopics(topicLengths);\n\n        long maxPhyOffset = messageStore.getMaxPhyOffset();\n        messageStore.shutdown();\n        messageStore = buildMessageStore();\n        assertTrue(messageStore.load());\n        messageStore.start();\n        assertThat(messageStore.getMaxPhyOffset()).isEqualTo(maxPhyOffset);\n        verifyLongTopics(topicLengths);\n    }\n\n    @Test\n    public void testPutMessage_TopicTooLong() {\n        PutMessageResult result = messageStore.putMessage(buildMessage(StoreMessage.getBytes(), buildTopic(256)));\n        assertThat(result.getPutMessageStatus()).isEqualTo(PutMessageStatus.MESSAGE_ILLEGAL);\n    }\n\n    private String buildTopic(int length) {\n        return new String(new char[length]).replace('\\0', 't');\n    }\n\n    private void verifyLongTopics(int[] topicLengths) {\n        for (int topicLength : topicLengths) {\n            String topic = buildTopic(topicLength);\n            int queueId = 0;\n            while (queueId < 100 && messageStore.getMaxOffsetInQueue(topic, queueId) == 0) {\n                queueId++;\n            }\n            GetMessageResult result = messageStore.getMessage(\"GROUP_A\", topic, queueId, 0, 32, null);\n            assertThat(result.getStatus()).isEqualTo(GetMessageStatus.FOUND);\n            assertThat(MessageDecoder.decode(result.getMessageBufferList().get(0)).getTopic()).isEqualTo(topic);\n            result.release();\n        }\n    }\n\n    @Test\n    public void testRecover() throws Exception {"
}
~~~

**Result 13**

~~~
Edited store/src/test/java/org/apache/rocketmq/store/DefaultMessageStoreTest.java (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 14. edit

~~~
{
 "path": "store/src/test/java/org/apache/rocketmq/store/DefaultMessageStoreTest.java",
 "old": "import org.apache.rocketmq.common.message.MessageExt;",
 "new": "import org.apache.rocketmq.common.message.MessageDecoder;\nimport org.apache.rocketmq.common.message.MessageExt;"
}
~~~

**Result 14**

~~~
Edited store/src/test/java/org/apache/rocketmq/store/DefaultMessageStoreTest.java (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 15. edit

~~~
{
 "path": "store/src/test/java/org/apache/rocketmq/store/BatchPutMessageTest.java",
 "old": "    private int calMsgLength(",
 "new": "    @Test\n    public void testPutMessages_LongTopic() throws Exception {\n        for (int topicLength : new int[] {127, 128, 255}) {\n            String topic = new String(new char[topicLength]).replace('\\0', 't');\n            assertThat(messageStore.putMessages(buildBatch(topic)).getPutMessageStatus()).isEqualTo(PutMessageStatus.PUT_OK);\n            StoreTestUtil.waitCommitLogReput((DefaultMessageStore) messageStore);\n\n            for (long i = 0; i < 3; i++) {\n                GetMessageResult result = messageStore.getMessage(\"batch_write_group\", topic, 0, i, 1024 * 1024, null);\n                assertThat(result.getStatus()).isEqualTo(GetMessageStatus.FOUND);\n                MessageExt messageExt = MessageDecoder.decode(result.getMessageBufferList().get(0));\n                assertThat(messageExt.getTopic()).isEqualTo(topic);\n                assertThat(messageExt.getBody()).isEqualTo((\"body\" + i).getBytes());\n                result.release();\n            }\n        }\n    }\n\n    @Test\n    public void testPutMessages_TopicTooLong() throws Exception {\n        String topic = new String(new char[256]).replace('\\0', 't');\n        assertThat(messageStore.putMessages(buildBatch(topic)).getPutMessageStatus()).isEqualTo(PutMessageStatus.MESSAGE_ILLEGAL);\n    }\n\n    private MessageExtBatch buildBatch(String topic) throws Exception {\n        List<Message> messages = new ArrayList<>();\n        for (int i = 0; i < 3; i++) {\n            messages.add(new Message(topic, \"TAG1\", (\"body\" + i).getBytes()));\n        }\n        MessageExtBatch messageExtBatch = new MessageExtBatch();\n        messageExtBatch.setTopic(topic);\n        messageExtBatch.setQueueId(0);\n        messageExtBatch.setBody(MessageDecoder.encodeMessages(messages));\n        messageExtBatch.setBornTimestamp(System.currentTimeMillis());\n        messageExtBatch.setStoreHost(new InetSocketAddress(\"127.0.0.1\", 125));\n        messageExtBatch.setBornHost(new InetSocketAddress(\"127.0.0.1\", 126));\n        return messageExtBatch;\n    }\n\n    private int calMsgLength("
}
~~~

**Result 15**

~~~
Edited store/src/test/java/org/apache/rocketmq/store/BatchPutMessageTest.java (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 16. edit

~~~
{
 "path": "store/src/test/java/org/apache/rocketmq/store/dledger/DLedgerCommitlogTest.java",
 "old": "    @Test\n    public void testCommittedPos() throws Exception {",
 "new": "    @Test\n    public void testPutAndGetMessage_LongTopic() throws Exception {\n        String peers = String.format(\"n0-localhost:%d\", nextPort());\n        DefaultMessageStore messageStore = createDledgerMessageStore(createBaseDir(), UUID.randomUUID().toString(), \"n0\", peers, null, false, 0);\n        Thread.sleep(1000);\n        for (int topicLength : new int[] {127, 128, 255}) {\n            String topic = new String(new char[topicLength]).replace('\\0', 't');\n            doPutMessages(messageStore, topic, 0, 10, 0);\n            Thread.sleep(200);\n            Assert.assertEquals(10, messageStore.getMaxOffsetInQueue(topic, 0));\n            doGetMessages(messageStore, topic, 0, 10, 0);\n        }\n        messageStore.destroy();\n        messageStore.shutdown();\n    }\n\n    @Test\n    public void testCommittedPos() throws Exception {"
}
~~~

**Result 16**

~~~
Edited store/src/test/java/org/apache/rocketmq/store/dledger/DLedgerCommitlogTest.java (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 17. edit

~~~
{
 "path": "broker/src/test/java/org/apache/rocketmq/broker/processor/SendMessageProcessorTest.java",
 "old": "    private RemotingCommand createSendTransactionMsgCommand(",
 "new": "\n    @Test\n    public void testProcessRequest_BatchTopicLength() throws Exception {\n        when(messageStore.putMessages(any(MessageExtBatch.class))).thenReturn(new PutMessageResult(PutMessageStatus.PUT_OK, new AppendMessageResult(AppendMessageStatus.PUT_OK)));\n        assertBatchPutResult(127, ResponseCode.SUCCESS);\n        assertBatchPutResult(128, ResponseCode.SUCCESS);\n        assertBatchPutResult(255, ResponseCode.SUCCESS);\n        assertBatchPutResult(256, ResponseCode.MESSAGE_ILLEGAL);\n    }\n\n    @Test\n    public void testMsgContentCheck_TopicLength() {\n        assertThat(msgContentCheck(127)).isEqualTo(ResponseCode.SUCCESS);\n        assertThat(msgContentCheck(128)).isEqualTo(ResponseCode.SUCCESS);\n        assertThat(msgContentCheck(255)).isEqualTo(ResponseCode.SUCCESS);\n        assertThat(msgContentCheck(256)).isEqualTo(ResponseCode.MESSAGE_ILLEGAL);\n    }\n\n    private int msgContentCheck(int topicLength) {\n        topic = new String(new char[topicLength]).replace('\\0', 't');\n        RemotingCommand request = createSendMsgCommand(RequestCode.SEND_MESSAGE);\n        RemotingCommand response = RemotingCommand.createResponseCommand(ResponseCode.SUCCESS, null);\n        return sendMessageProcessor.msgContentCheck(handlerContext, createSendMsgRequestHeader(), request, response).getCode();\n    }\n\n    private void assertBatchPutResult(int topicLength, int responseCode) throws RemotingCommandException {\n        topic = new String(new char[topicLength]).replace('\\0', 't');\n        brokerController.getTopicConfigManager().getTopicConfigTable().put(topic, new TopicConfig(topic));\n        SendMessageRequestHeader requestHeader = createSendMsgRequestHeader();\n        requestHeader.setBatch(true);\n        RemotingCommand request = RemotingCommand.createRequestCommand(RequestCode.SEND_MESSAGE, requestHeader);\n        request.setBody(new byte[] {'a'});\n        request.makeCustomHeaderToNet();\n        final RemotingCommand[] response = new RemotingCommand[1];\n        doAnswer(new Answer() {\n            @Override\n            public Object answer(InvocationOnMock invocation) throws Throwable {\n                response[0] = invocation.getArgument(0);\n                return null;\n            }\n        }).when(handlerContext).writeAndFlush(any(Object.class));\n        RemotingCommand responseToReturn = sendMessageProcessor.processRequest(handlerContext, request);\n        if (responseToReturn != null) {\n            response[0] = responseToReturn;\n        }\n        assertThat(response[0].getCode()).isEqualTo(responseCode);\n    }\n\n    private RemotingCommand createSendTransactionMsgCommand("
}
~~~

**Result 17**

~~~
Edited broker/src/test/java/org/apache/rocketmq/broker/processor/SendMessageProcessorTest.java (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 18. edit

~~~
{
 "path": "broker/src/test/java/org/apache/rocketmq/broker/processor/SendMessageProcessorTest.java",
 "old": "import org.apache.rocketmq.common.MixAll;\nimport org.apache.rocketmq.common.message.MessageConst;\nimport org.apache.rocketmq.common.message.MessageDecoder;\nimport org.apache.rocketmq.common.message.MessageExt;\n",
 "new": "import org.apache.rocketmq.common.MixAll;\nimport org.apache.rocketmq.common.TopicConfig;\nimport org.apache.rocketmq.common.message.MessageConst;\nimport org.apache.rocketmq.common.message.MessageDecoder;\nimport org.apache.rocketmq.common.message.MessageExt;\nimport org.apache.rocketmq.common.message.MessageExtBatch;\n"
}
~~~

**Result 18**

~~~
Edited broker/src/test/java/org/apache/rocketmq/broker/processor/SendMessageProcessorTest.java (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 19. edit

~~~
{
 "path": "client/src/test/java/org/apache/rocketmq/client/ValidatorsTest.java",
 "old": "        Validators.checkTopic(\"223-%RETRY%Hello\");\n",
 "new": "        Validators.checkTopic(\"223-%RETRY%Hello\");\n        Validators.checkTopic(StringUtils.rightPad(\"LongTopic\", 128, \"_\"));\n        Validators.checkTopic(StringUtils.rightPad(\"LongTopic\", 255, \"_\"));\n"
}
~~~

**Result 19**

~~~
Edited client/src/test/java/org/apache/rocketmq/client/ValidatorsTest.java (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 20. bash

~~~
{
 "command": "mvn -o -q -pl common,store,broker,client -am test -DfailIfNoTests=false -Dmaven.test.failure.ignore=true -Dtest='MessageDecoderTest,DefaultMessageStoreTest,BatchPutMessageTest,DLedgerCommitlogTest,SendMessageProcessorTest,ValidatorsTest' 2>&1 | grep -E \"Tests run|FAIL|ERROR|expected|Expect\" | head -60",
 "timeout_s": 1200
}
~~~

**Result 20**

~~~
exit code 0, 29.8s
Tests run: 3, Failures: 0, Errors: 1, Skipped: 1, Time elapsed: 0.327 sec <<< FAILURE! - in org.apache.rocketmq.common.message.MessageDecoderTest
testEncodeAndDecode_LongTopic(org.apache.rocketmq.common.message.MessageDecoderTest)  Time elapsed: 0.036 sec  <<< ERROR!
Tests run: 3, Failures: 0, Errors: 1, Skipped: 1
[ERROR] There are test failures.
ERROR StatusLogger No log4j2 configuration file found. Using default configuration: logging only errors to the console.
Tests run: 5, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.867 sec - in org.apache.rocketmq.client.ValidatorsTest
Tests run: 5, Failures: 0, Errors: 0, Skipped: 0
Tests run: 4, Failures: 1, Errors: 0, Skipped: 1, Time elapsed: 7.035 sec <<< FAILURE! - in org.apache.rocketmq.store.BatchPutMessageTest
testPutMessages_LongTopic(org.apache.rocketmq.store.BatchPutMessageTest)  Time elapsed: 1.151 sec  <<< FAILURE!
org.junit.ComparisonFailure: expected:<[PUT_OK]> but was:<[MESSAGE_ILLEGAL]>
Tests run: 1, Failures: 0, Errors: 0, Skipped: 1, Time elapsed: 0 sec - in org.apache.rocketmq.store.dledger.DLedgerCommitlogTest
Tests run: 1, Failures: 0, Errors: 0, Skipped: 1, Time elapsed: 0.361 sec - in org.apache.rocketmq.store.DefaultMessageStoreTest
  BatchPutMessageTest.testPutMessages_LongTopic:185 expected:<[PUT_OK]> but was:<[MESSAGE_ILLEGAL]>
Tests run: 6, Failures: 1, Errors: 0, Skipped: 3
[ERROR] There are test failures.
Tests run: 5, Failures: 1, Errors: 0, Skipped: 1, Time elapsed: 2.574 sec <<< FAILURE! - in org.apache.rocketmq.broker.processor.SendMessageProcessorTest
testProcessRequest_BatchTopicLength(org.apache.rocketmq.broker.processor.SendMessageProcessorTest)  Time elapsed: 0.011 sec  <<< FAILURE!
org.junit.ComparisonFailure: expected:<[0]> but was:<[13]>
  SendMessageProcessorTest.testProcessRequest_BatchTopicLength:217->assertBatchPutResult:257 expected:<[0]> but was:<[13]>
Tests run: 5, Failures: 1, Errors: 0, Skipped: 1
[ERROR] There are test failures.

~~~

**Solver note**

~~~
The issue's failures come from the 128–255 character topic length, which is stored in one byte and read as signed. Since raising the limit alone would leave those topics unreadable, I'm fixing the readers too.


~~~

#### 21. edit

~~~
{
 "path": "common/src/main/java/org/apache/rocketmq/common/message/MessageDecoder.java",
 "old": "    public final static int MESSAGE_MAGIC_CODE_POSTION = 4;",
 "new": "    /**\n     * The topic length is stored in a single byte, which must be read as an unsigned value.\n     */\n    public final static int TOPIC_MAX_LENGTH = 255;\n    public final static int MESSAGE_MAGIC_CODE_POSTION = 4;"
}
~~~

**Result 21**

~~~
Edited common/src/main/java/org/apache/rocketmq/common/message/MessageDecoder.java (1 replacement(s)).
~~~

#### 22. edit

~~~
{
 "path": "common/src/main/java/org/apache/rocketmq/common/message/MessageDecoder.java",
 "old": "        byte topicLength = byteBuffer.get(topicLengthPosition);",
 "new": "        int topicLength = byteBuffer.get(topicLengthPosition) & 0xFF;"
}
~~~

**Result 22**

~~~
Edited common/src/main/java/org/apache/rocketmq/common/message/MessageDecoder.java (1 replacement(s)).
~~~

#### 23. edit

~~~
{
 "path": "common/src/main/java/org/apache/rocketmq/common/message/MessageDecoder.java",
 "old": "        byte topicLen = (byte) topics.length;",
 "new": "        int topicLen = topics.length;"
}
~~~

**Result 23**

~~~
Edited common/src/main/java/org/apache/rocketmq/common/message/MessageDecoder.java (1 replacement(s)).
~~~

#### 24. edit

~~~
{
 "path": "common/src/main/java/org/apache/rocketmq/common/message/MessageDecoder.java",
 "old": "        byteBuffer.put(topicLen);",
 "new": "        byteBuffer.put((byte) topicLen);"
}
~~~

**Result 24**

~~~
Edited common/src/main/java/org/apache/rocketmq/common/message/MessageDecoder.java (1 replacement(s)).
~~~

#### 25. edit

~~~
{
 "path": "common/src/main/java/org/apache/rocketmq/common/message/MessageDecoder.java",
 "old": "            byte topicLen = byteBuffer.get();\n            byte[] topic = new byte[(int) topicLen];",
 "new": "            int topicLen = byteBuffer.get() & 0xFF;\n            byte[] topic = new byte[topicLen];"
}
~~~

**Result 25**

~~~
Edited common/src/main/java/org/apache/rocketmq/common/message/MessageDecoder.java (1 replacement(s)).
~~~

#### 26. edit

~~~
{
 "path": "store/src/main/java/org/apache/rocketmq/store/CommitLog.java",
 "old": "            byte topicLen = byteBuffer.get();",
 "new": "            int topicLen = byteBuffer.get() & 0xFF;"
}
~~~

**Result 26**

~~~
Edited store/src/main/java/org/apache/rocketmq/store/CommitLog.java (1 replacement(s)).
~~~

#### 27. edit

~~~
{
 "path": "store/src/main/java/org/apache/rocketmq/store/DefaultMessageStore.java",
 "old": "        if (msg.getTopic().length() > Byte.MAX_VALUE) {",
 "new": "        if (msg.getTopic().length() > MessageDecoder.TOPIC_MAX_LENGTH) {"
}
~~~

**Result 27**

~~~
Edited store/src/main/java/org/apache/rocketmq/store/DefaultMessageStore.java (1 replacement(s)).
~~~

#### 28. edit

~~~
{
 "path": "store/src/main/java/org/apache/rocketmq/store/DefaultMessageStore.java",
 "old": "        if (messageExtBatch.getTopic().length() > Byte.MAX_VALUE) {",
 "new": "        if (messageExtBatch.getTopic().length() > MessageDecoder.TOPIC_MAX_LENGTH) {"
}
~~~

**Result 28**

~~~
Edited store/src/main/java/org/apache/rocketmq/store/DefaultMessageStore.java (1 replacement(s)).
~~~

#### 29. edit

~~~
{
 "path": "broker/src/main/java/org/apache/rocketmq/broker/processor/SendMessageProcessor.java",
 "old": "        if (requestHeader.getTopic().length() > Byte.MAX_VALUE) {",
 "new": "        if (requestHeader.getTopic().length() > MessageDecoder.TOPIC_MAX_LENGTH) {"
}
~~~

**Result 29**

~~~
Edited broker/src/main/java/org/apache/rocketmq/broker/processor/SendMessageProcessor.java (1 replacement(s)).
~~~

#### 30. edit

~~~
{
 "path": "broker/src/main/java/org/apache/rocketmq/broker/processor/AbstractSendMessageProcessor.java",
 "old": "        if (requestHeader.getTopic().length() > Byte.MAX_VALUE) {",
 "new": "        if (requestHeader.getTopic().length() > MessageDecoder.TOPIC_MAX_LENGTH) {"
}
~~~

**Result 30**

~~~
Edited broker/src/main/java/org/apache/rocketmq/broker/processor/AbstractSendMessageProcessor.java (1 replacement(s)).
~~~

#### 31. bash

~~~
{
 "command": "grep -n \"import.*MessageDecoder\" store/src/main/java/org/apache/rocketmq/store/{DefaultMessageStore,CommitLog}.java broker/src/main/java/org/apache/rocketmq/broker/processor/{Abstract,}SendMessageProcessor.java\nmvn -o -q -pl common,store,broker,client -am test -DfailIfNoTests=false -Dmaven.test.failure.ignore=true 2>&1 | grep -E \"Tests run|FAIL|ERROR|expected|Expect|WARN.*java\" | head -150; git status --short",
 "timeout_s": 1800
}
~~~

**Result 31**

~~~
exit code 0, 269.9s
store/src/main/java/org/apache/rocketmq/store/DefaultMessageStore.java:47:import org.apache.rocketmq.common.message.MessageDecoder;
store/src/main/java/org/apache/rocketmq/store/CommitLog.java:33:import org.apache.rocketmq.common.message.MessageDecoder;
broker/src/main/java/org/apache/rocketmq/broker/processor/AbstractSendMessageProcessor.java:38:import org.apache.rocketmq.common.message.MessageDecoder;
broker/src/main/java/org/apache/rocketmq/broker/processor/SendMessageProcessor.java:37:import org.apache.rocketmq.common.message.MessageDecoder;
12:37:21.431 [main] ERROR o.a.r.logging.Slf4jLoggerFactoryTest - logback error message
12:37:21.431 [main] ERROR o.a.r.logging.Slf4jLoggerFactoryTest - error hahahah
2026-12-22 20:37:21 ERROR main - logback slf4j error Message
Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.489 sec - in org.apache.rocketmq.logging.Slf4jLoggerFactoryTest
Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 sec - in org.apache.rocketmq.logging.inner.LoggerRepositoryTest
2026-12-22 12:37:21,021 ERROR innerLogger - fileLogger error Message
2026-12-22 12:37:21,021 ERROR ConsoleLogger - console error Message
Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.01 sec - in org.apache.rocketmq.logging.inner.LoggerTest
Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0 sec - in org.apache.rocketmq.logging.inner.MessageFormatterTest
Tests run: 3, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.066 sec - in org.apache.rocketmq.logging.inner.LoggingBuilderTest
2026-12-22 12:37:21,021 ERROR fileLogger - fileLogger error Message
RocketMQLog:ERROR Attempted to append to closed appender named [null].
RocketMQLog:ERROR Attempted to append to closed appender named [null].
RocketMQLog: setFile called: /root/logs/rocketmq-test/simple.log, trueRocketMQLog: setFile endedRocketMQLog: setFile called: /root/logs/rocketmq-test/rolling_file.log, trueRocketMQLog: setFile endedTests run: 6, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.023 sec - in org.apache.rocketmq.logging.inner.AppenderTest
Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 sec - in org.apache.rocketmq.logging.inner.LevelTest
Tests run: 3, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.004 sec - in org.apache.rocketmq.logging.inner.LayoutTest
RocketMQLog:ERROR Attempted to append to closed appender named [null].
RocketMQLog:ERROR Attempted to append to closed appender named [null].
RocketMQLog:ERROR Attempted to append to closed appender named [null].
RocketMQLog:ERROR Attempted to append to closed appender named [null].
RocketMQLog:ERROR Attempted to append to closed appender named [null].
RocketMQLog:ERROR Attempted to append to closed appender named [null].
RocketMQLog:ERROR Attempted to append to closed appender named [null].
RocketMQLog:ERROR Attempted to append to closed appender named [null].
RocketMQLog:ERROR Attempted to append to closed appender named [null].
RocketMQLog:ERROR Attempted to append to closed appender named [null].
Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 sec - in org.apache.rocketmq.logging.InnerLoggerFactoryTest
RocketMQLog:ERROR Attempted to append to closed appender named [null].
RocketMQLog:ERROR Attempted to append to closed appender named [null].
RocketMQLog:ERROR Attempted to append to closed appender named [null].
RocketMQLog:ERROR Attempted to append to closed appender named [null].
RocketMQLog:ERROR Attempted to append to closed appender named [null].
Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 sec - in org.apache.rocketmq.logging.InternalLoggerTest
Tests run: 21, Failures: 0, Errors: 0, Skipped: 0
Tests run: 3, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 2.249 sec - in org.apache.rocketmq.remoting.RemotingServerTest
Tests run: 12, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 1.679 sec - in org.apache.rocketmq.remoting.TlsTest
Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.004 sec - in org.apache.rocketmq.remoting.netty.NettyRemotingClientTest
Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.024 sec - in org.apache.rocketmq.remoting.netty.FileRegionEncoderTest
Tests run: 4, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.571 sec - in org.apache.rocketmq.remoting.netty.NettyRemotingAbstractTest
Tests run: 11, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.027 sec - in org.apache.rocketmq.remoting.protocol.RemotingCommandTest
Tests run: 3, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.011 sec - in org.apache.rocketmq.remoting.protocol.RemotingSerializableTest
Tests run: 5, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.007 sec - in org.apache.rocketmq.remoting.protocol.RocketMQSerializableTest
Tests run: 40, Failures: 0, Errors: 0, Skipped: 0
Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.275 sec - in org.apache.rocketmq.common.message.MessageClientIDSetterTest
Tests run: 6, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.006 sec - in org.apache.rocketmq.common.message.MessageTest
Tests run: 5, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.024 sec - in org.apache.rocketmq.common.message.MessageDecoderTest
Tests run: 4, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.022 sec - in org.apache.rocketmq.common.MQVersionTest
Tests run: 8, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.027 sec - in org.apache.rocketmq.common.utils.IOTinyUtilsTest
Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.45 sec - in org.apache.rocketmq.common.RegisterBrokerBodyTest
Tests run: 3, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.01 sec - in org.apache.rocketmq.common.ConfigManagerTest
Tests run: 2, Failures: 1, Errors: 0, Skipped: 1, Time elapsed: 0.017 sec <<< FAILURE! - in org.apache.rocketmq.common.MixAllTest
testFile2String_WithChinese(org.apache.rocketmq.common.MixAllTest)  Time elapsed: 0.016 sec  <<< FAILURE!
org.junit.Compa
...[2813 characters omitted]...
ures: 0, Errors: 0, Skipped: 1, Time elapsed: 0 sec - in org.apache.rocketmq.common.protocol.NamespaceUtilTest
Tests run: 1, Failures: 0, Errors: 0, Skipped: 1, Time elapsed: 0 sec - in org.apache.rocketmq.common.protocol.GroupListTest
Tests run: 1, Failures: 0, Errors: 0, Skipped: 1, Time elapsed: 0 sec - in org.apache.rocketmq.common.UtilAllTest
Tests run: 1, Failures: 0, Errors: 0, Skipped: 1, Time elapsed: 0 sec - in org.apache.rocketmq.common.CountDownLatch2Test
Tests run: 1, Failures: 0, Errors: 0, Skipped: 1, Time elapsed: 0 sec - in org.apache.rocketmq.common.DataVersionTest
Tests run: 1, Failures: 0, Errors: 0, Skipped: 1, Time elapsed: 0.001 sec - in org.apache.rocketmq.common.ServiceThreadTest
Tests run: 1, Failures: 0, Errors: 0, Skipped: 1, Time elapsed: 0 sec - in org.apache.rocketmq.common.filter.FilterAPITest
Tests run: 1, Failures: 0, Errors: 0, Skipped: 1, Time elapsed: 0 sec - in org.apache.rocketmq.common.MessageEncodeDecodeTest
Tests run: 1, Failures: 0, Errors: 0, Skipped: 1, Time elapsed: 0 sec - in org.apache.rocketmq.common.admin.TopicStatsTableTest
Tests run: 1, Failures: 0, Errors: 0, Skipped: 1, Time elapsed: 0 sec - in org.apache.rocketmq.common.stats.StatsItemSetTest
  MixAllTest.testFile2String_WithChinese:82 expected:<"TestForMixAll_[??]"> but was:<"TestForMixAll_[??]">
Tests run: 60, Failures: 1, Errors: 0, Skipped: 31
[ERROR] There are test failures.
ERROR StatusLogger No log4j2 configuration file found. Using default configuration: logging only errors to the console.
Tests run: 4, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.765 sec - in org.apache.rocketmq.client.utils.MessageUtilsTest
Tests run: 3, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 1.28 sec - in org.apache.rocketmq.client.impl.consumer.RebalancePushImplTest
Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.011 sec - in org.apache.rocketmq.client.impl.consumer.DefaultMQPushConsumerImplTest
Tests run: 1, Failures: 0, Errors: 0, Skipped: 1, Time elapsed: 0.003 sec - in org.apache.rocketmq.client.impl.consumer.ConsumeMessageConcurrentlyServiceTest
Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.069 sec - in org.apache.rocketmq.client.impl.consumer.ConsumeMessageOrderlyServiceTest
Tests run: 3, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.109 sec - in org.apache.rocketmq.client.impl.consumer.ProcessQueueTest
Tests run: 4, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.779 sec - in org.apache.rocketmq.client.impl.factory.MQClientInstanceTest
Tests run: 13, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.083 sec - in org.apache.rocketmq.client.impl.MQClientAPIImplTest
Tests run: 4, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 1.442 sec - in org.apache.rocketmq.client.consumer.rebalance.AllocateMachineRoomNearByTest
Tests run: 7, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.079 sec - in org.apache.rocketmq.client.consumer.rebalance.AllocateMessageQueueConsitentHashTest
ERROR StatusLogger No log4j2 configuration file found. Using default configuration: logging only errors to the console.
ERROR StatusLogger Could not reconfigure JMX
Tests run: 4, Failures: 0, Errors: 2, Skipped: 1, Time elapsed: 5.018 sec <<< FAILURE! - in org.apache.rocketmq.client.consumer.DefaultMQPushConsumerTest
testCheckConfig(org.apache.rocketmq.client.consumer.DefaultMQPushConsumerTest)  Time elapsed: 0.1 sec  <<< ERROR!
testCheckConfig(org.apache.rocketmq.client.consumer.DefaultMQPushConsumerTest)  Time elapsed: 0.112 sec  <<< ERROR!
Tests run: 1, Failures: 0, Errors: 0, Skipped: 1, Time elapsed: 0.311 sec - in org.apache.rocketmq.client.consumer.DefaultMQPullConsumerTest
ERROR StatusLogger No log4j2 configuration file found. Using default configuration: logging only errors to the console.
ERROR StatusLogger Could not reconfigure JMX
Tests run: 1, Failures: 0, Errors: 0, Skipped: 1, Time elapsed: 0.773 sec - in org.apache.rocketmq.client.consumer.DefaultLitePullConsumerTest
Tests run: 1, Failures: 0, Errors: 1, Skipped: 0, Time elapsed: 0 sec <<< FAILURE! - in org.apache.rocketmq.client.consumer.store.RemoteBrokerOffsetStoreTest
org.apache.rocketmq.client.consumer.store.RemoteBrokerOffsetStoreTest  Time elapsed: 0 sec  <<< ERROR!
Tests run: 1, Failures: 0, Errors: 0, Skipped: 1, Time elapsed: 0 sec - in org.apache.rocketmq.client.consumer.store.LocalFileOffsetStoreTest
Tests run: 1, Failures: 0, Errors: 0, Skipped: 1, Time elapsed: 0 sec - in org.apache.rocketmq.client.ValidatorsTest
Tests run: 1, Failures: 0, Errors: 0, Skipped: 1, Time elapsed: 0 sec - in org.apache.rocketmq.client.common.ThreadLocalIndexTest
Tests run: 1, Failures: 0, Errors: 0, Skipped: 1, Time elapsed: 0 sec - in org.apache.rocketmq.client.latency.LatencyFaultToleranceImplTest
Tests run: 1, Failures: 0, Errors: 1, Skipped: 0, Time elapsed: 0 sec <<< FAILURE! - in org.apache.rocketmq.client.producer.DefaultMQProducerTest
org.apache.rocketmq.client.producer.DefaultMQProducerTest  Time elapsed: 0 sec  <<< ERROR!
Tests run: 1, Failures: 0, Errors: 0, Skipped: 1, Time elapsed: 0 sec - in org.apache.rocketmq.client.producer.RequestResponseFutureTest
Tests run: 1, Failures: 0, Errors: 0, Skipped: 1, Time elapsed: 0 sec - in org.apache.rocketmq.client.producer.selector.SelectMessageQueueByHashTest
Tests run: 1, Failures: 0, Errors: 0, Skipped: 1, Time elapsed: 0.304 sec - in org.apache.rocketmq.client.trace.DefaultMQConsumerWithTraceTest
Tests run: 1, Failures: 0, Errors: 0, Skipped: 1, Time elapsed: 0.001 sec - in org.apache.rocketmq.client.trace.DefaultMQProducerWithTraceTest
ERROR StatusLogger Unable to unregister MBeans
ERROR StatusLogger Unable to unregister MBeans
Tests run: 57, Failures: 0, Errors: 3, Skipped: 12
[ERROR] There are test failures.
Tests run: 4, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 11.155 sec - in org.apache.rocketmq.store.BatchPutMessageTest
Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 12.569 sec - in org.apache.rocketmq.store.schedule.ScheduleMessageServiceTest
Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 5.428 sec - in org.apache.rocketmq.store.ConsumeQueueTest
Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 28.538 sec - in org.apache.rocketmq.store.HATest
Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.139 sec - in org.apache.rocketmq.store.StoreCheckpointTest
Tests run: 4, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 14.817 sec - in org.apache.rocketmq.store.DefaultMessageStoreCleanFilesTest
Tests run: 4, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.104 sec - in org.apache.rocketmq.store.AppendCallbackTest
Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.007 sec - in org.apache.rocketmq.store.MappedFileTest
Tests run: 6, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 44.163 sec - in org.apache.rocketmq.store.dledger.DLedgerCommitlogTest
Tests run: 19, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 26.958 sec - in org.apache.rocketmq.store.DefaultMessageStoreTest
Tests run: 6, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 2.125 sec - in org.apache.rocketmq.store.ConsumeQueueExtTest
Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.044 sec - in org.apache.rocketmq.store.index.IndexFileTest
Tests run: 8, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.048 sec - in org.apache.rocketmq.store.MappedFileQueueTest
Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 1.391 sec - in org.apache.rocketmq.store.DefaultMessageStoreShutDownTest
Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.543 sec - in org.apache.rocketmq.store.ha.WaitNotifyObjectTest
Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.26 sec - in org.apache.rocketmq.store.StoreStatsServiceTest
Tests run: 64, Failures: 0, Errors: 0, Skipped: 0
Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.385 sec - in org.apache.rocketmq.filter.FilterSpiTest
Tests run: 6, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.038 sec - in org.apache.rocketmq.filter.BloomFilterTest
Tests run: 6, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.093 sec - in org.apache.rocketmq.filter.ParserTest
Tests run: 26, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.121 sec - in org.apache.rocketmq.filter.ExpressionTest
Tests run: 6, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.009 sec - in org.apache.rocketmq.filter.BitsArrayTest
Tests run: 46, Failures: 0, Errors: 0, Skipped: 0
12:40:21.922 [main] ERROR RocketmqRemoting - Failed field [topic] decoding
12:40:21.923 [main] ERROR RocketmqRemoting - Failed field [queueId] decoding
12:40:21.925 [main] ERROR RocketmqRemoting - Failed field [commitOffset] decoding
12:40:22.118 [main] ERROR RocketmqRemoting - Failed field [clientID] decoding
12:40:22.128 [main] ERROR RocketmqCommon - Users must ensure that the acl yaml config file has accounts node element
 M acl/src/test/resources/conf/plain_acl_delete.yml
 M acl/src/test/resources/conf/plain_acl_global_white_addrs.yml
 M acl/src/test/resources/conf/plain_acl_update_create.yml
 M broker/src/main/java/org/apache/rocketmq/broker/processor/AbstractSendMessageProcessor.java
 M broker/src/main/java/org/apache/rocketmq/broker/processor/SendMessageProcessor.java
 M broker/src/test/java/org/apache/rocketmq/broker/processor/SendMessageProcessorTest.java
 M client/src/test/java/org/apache/rocketmq/client/ValidatorsTest.java
 M common/src/main/java/org/apache/rocketmq/common/message/MessageDecoder.java
 M common/src/test/java/org/apache/rocketmq/common/message/MessageDecoderTest.java
 M pom.xml
 M store/src/main/java/org/apache/rocketmq/store/CommitLog.java
 M store/src/main/java/org/apache/rocketmq/store/DefaultMessageStore.java
 M store/src/test/java/org/apache/rocketmq/store/BatchPutMessageTest.java
 M store/src/test/java/org/apache/rocketmq/store/DefaultMessageStoreTest.java
 M store/src/test/java/org/apache/rocketmq/store/dledger/DLedgerCommitlogTest.java

~~~

**Solver note**

~~~
All store tests pass; the remaining failures are in MixAllTest and some client tests, which I'm checking against an untouched copy. I'll also restore the three ACL fixtures the test run rewrote.


~~~

#### 32. bash

~~~
{
 "command": "git checkout -- acl/src/test/resources\ngrep -n \"skipAfterFailure\" pom.xml; git diff pom.xml | head -40\nrm -rf /tmp/base /tmp/new; mkdir /tmp/base /tmp/new; git archive HEAD | tar x -C /tmp/base; cp pom.xml /tmp/base/pom.xml\ncp -r . /tmp/new/\nfor d in base new; do cd /tmp/$d; sed -i 's#<skipAfterFailureCount>.*</skipAfterFailureCount>##' pom.xml; echo \"== $d\"; JAVA_TOOL_OPTIONS=-Dfile.encoding=UTF-8 mvn -o -q -pl common,broker,client -am test -DfailIfNoTests=false -Dmaven.test.failure.ignore=true -Dtest='org.apache.rocketmq.common.**.*Test,org.apache.rocketmq.client.**.*Test,org.apache.rocketmq.broker.**.*Test' > /tmp/$d.log 2>&1; grep -E \"^Tests run:.*[0-9]$|<<< (FAIL|ERR)|COMPILATION\" /tmp/$d.log; done",
 "timeout_s": 1800
}
~~~

**Result 32**

~~~
exit code 0, 460.8s
323:                    <skipAfterFailureCount>1</skipAfterFailureCount>
diff --git a/pom.xml b/pom.xml
index f8a391b2..dfb03c28 100644
--- a/pom.xml
+++ b/pom.xml
@@ -324,7 +324,7 @@
                     <forkCount>1</forkCount>
                     <reuseForks>true</reuseForks>
                     <excludes>
-                        <exclude>**/IT*.java</exclude>
+<exclude>**/IT*.java</exclude><exclude>%regex[.*MixCommitlogTest.*]</exclude>
                     </excludes>
                 </configuration>
             </plugin>
== base
Tests run: 7, Failures: 1, Errors: 0, Skipped: 0, Time elapsed: 0.034 sec <<< FAILURE! - in org.apache.rocketmq.common.MixAllTest
testGetLocalhostByNetworkInterface(org.apache.rocketmq.common.MixAllTest)  Time elapsed: 0.019 sec  <<< FAILURE!
Tests run: 3, Failures: 1, Errors: 0, Skipped: 0, Time elapsed: 0.017 sec <<< FAILURE! - in org.apache.rocketmq.common.protocol.ClusterInfoTest
testRetrieveAllAddrByCluster(org.apache.rocketmq.common.protocol.ClusterInfoTest)  Time elapsed: 0.004 sec  <<< FAILURE!
Tests run: 111, Failures: 2, Errors: 0, Skipped: 0
Tests run: 101, Failures: 0, Errors: 0, Skipped: 1
Tests run: 90, Failures: 0, Errors: 0, Skipped: 0
== new
Tests run: 7, Failures: 1, Errors: 0, Skipped: 0, Time elapsed: 0.046 sec <<< FAILURE! - in org.apache.rocketmq.common.MixAllTest
testGetLocalhostByNetworkInterface(org.apache.rocketmq.common.MixAllTest)  Time elapsed: 0.028 sec  <<< FAILURE!
Tests run: 3, Failures: 1, Errors: 0, Skipped: 0, Time elapsed: 0.017 sec <<< FAILURE! - in org.apache.rocketmq.common.protocol.ClusterInfoTest
testRetrieveAllAddrByCluster(org.apache.rocketmq.common.protocol.ClusterInfoTest)  Time elapsed: 0.001 sec  <<< FAILURE!
Tests run: 112, Failures: 2, Errors: 0, Skipped: 0
Tests run: 15, Failures: 1, Errors: 0, Skipped: 0, Time elapsed: 25.892 sec <<< FAILURE! - in org.apache.rocketmq.client.consumer.DefaultLitePullConsumerTest
testSeek_SeekToBegin(org.apache.rocketmq.client.consumer.DefaultLitePullConsumerTest)  Time elapsed: 0.075 sec  <<< FAILURE!
Tests run: 101, Failures: 1, Errors: 0, Skipped: 1
Tests run: 92, Failures: 0, Errors: 0, Skipped: 0

~~~

**Solver note**

~~~
The same two environment failures appear on the untouched copy too. Testing `testSeek_SeekToBegin` on both copies now to see whether it's flaky.


~~~

#### 33. bash

~~~
{
 "command": "grep -A12 \"testSeek_SeekToBegin\" /tmp/new.log | head -20\nfor d in base new; do cd /tmp/$d; for i in 1 2 3 4 5 6; do echo \"== $d $i\"; mvn -o -q -pl client -am test -DfailIfNoTests=false -Dmaven.test.failure.ignore=true -Dtest=DefaultLitePullConsumerTest 2>&1 | grep -E \"^Tests run:.*[0-9]$|<<< (FAIL|ERR)\"; done; done\ncd /testbed; git status --short; git diff -- '*/src/main/*'",
 "timeout_s": 1800
}
~~~

**Result 33**

~~~
exit code 0, 511.5s
testSeek_SeekToBegin(org.apache.rocketmq.client.consumer.DefaultLitePullConsumerTest)  Time elapsed: 0.075 sec  <<< FAILURE!
java.lang.AssertionError: expected:<-1> but was:<0>
	at org.apache.rocketmq.client.consumer.DefaultLitePullConsumerTest.testSeek_SeekToBegin(DefaultLitePullConsumerTest.java:203)

Running org.apache.rocketmq.client.consumer.store.RemoteBrokerOffsetStoreTest
Tests run: 4, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.038 sec - in org.apache.rocketmq.client.consumer.store.RemoteBrokerOffsetStoreTest
Running org.apache.rocketmq.client.consumer.store.LocalFileOffsetStoreTest
Tests run: 3, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.096 sec - in org.apache.rocketmq.client.consumer.store.LocalFileOffsetStoreTest
Running org.apache.rocketmq.client.ValidatorsTest
Tests run: 5, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 sec - in org.apache.rocketmq.client.ValidatorsTest
Running org.apache.rocketmq.client.common.ThreadLocalIndexTest
Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0 sec - in org.apache.rocketmq.client.common.ThreadLocalIndexTest
Running org.apache.rocketmq.client.latency.LatencyFaultToleranceImplTest
Tests run: 4, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.074 sec - in org.apache.rocketmq.client.latency.LatencyFaultToleranceImplTest
Running org.apache.rocketmq.client.producer.DefaultMQProducerTest
--
  DefaultLitePullConsumerTest.testSeek_SeekToBegin:203 expected:<-1> but was:<0>

Tests run: 101, Failures: 1, Errors: 0, Skipped: 1

== base 1
Tests run: 15, Failures: 1, Errors: 0, Skipped: 0, Time elapsed: 35.799 sec <<< FAILURE! - in org.apache.rocketmq.client.consumer.DefaultLitePullConsumerTest
testSeek_SeekOffsetSuccess(org.apache.rocketmq.client.consumer.DefaultLitePullConsumerTest)  Time elapsed: 0.071 sec  <<< FAILURE!
Tests run: 15, Failures: 1, Errors: 0, Skipped: 0
== base 2
Tests run: 15, Failures: 1, Errors: 0, Skipped: 0, Time elapsed: 33.906 sec <<< FAILURE! - in org.apache.rocketmq.client.consumer.DefaultLitePullConsumerTest
testSeek_SeekToBegin(org.apache.rocketmq.client.consumer.DefaultLitePullConsumerTest)  Time elapsed: 0.836 sec  <<< FAILURE!
Tests run: 15, Failures: 1, Errors: 0, Skipped: 0
== base 3
Tests run: 15, Failures: 0, Errors: 0, Skipped: 0
== base 4
Tests run: 15, Failures: 0, Errors: 0, Skipped: 0
== base 5
Tests run: 15, Failures: 0, Errors: 0, Skipped: 0
== base 6
Tests run: 15, Failures: 1, Errors: 0, Skipped: 0, Time elapsed: 31.792 sec <<< FAILURE! - in org.apache.rocketmq.client.consumer.DefaultLitePullConsumerTest
testSeek_SeekOffsetSuccess(org.apache.rocketmq.client.consumer.DefaultLitePullConsumerTest)  Time elapsed: 0.11 sec  <<< FAILURE!
Tests run: 15, Failures: 1, Errors: 0, Skipped: 0
== new 1
Tests run: 15, Failures: 0, Errors: 0, Skipped: 0
== new 2
Tests run: 15, Failures: 0, Errors: 0, Skipped: 0
== new 3
Tests run: 15, Failures: 0, Errors: 0, Skipped: 0
== new 4
Tests run: 15, Failures: 0, Errors: 0, Skipped: 0
== new 5
Tests run: 15, Failures: 1, Errors: 0, Skipped: 0, Time elapsed: 26.509 sec <<< FAILURE! - in org.apache.rocketmq.client.consumer.DefaultLitePullConsumerTest
testSeek_SeekOffsetSuccess(org.apache.rocketmq.client.consumer.DefaultLitePullConsumerTest)  Time elapsed: 0.042 sec  <<< FAILURE!
Tests run: 15, Failures: 1, Errors: 0, Skipped: 0
== new 6
Tests run: 15, Failures: 0, Errors: 0, Skipped: 0
 M broker/src/main/java/org/apache/rocketmq/broker/processor/AbstractSendMessageProcessor.java
 M broker/src/main/java/org/apache/rocketmq/broker/processor/SendMessageProcessor.java
 M broker/src/test/java/org/apache/rocketmq/broker/processor/SendMessageProcessorTest.java
 M client/src/test/java/org/apache/rocketmq/client/ValidatorsTest.java
 M common/src/main/java/org/apache/rocketmq/common/message/MessageDecoder.java
 M common/src/test/java/org/apache/rocketmq/common/message/MessageDecoderTest.java
 M pom.xml
 M store/src/main/java/org/apache/rocketmq/store/CommitLog.java
 M store/src/main/java/org/apache/rocketmq/store/DefaultMessageStore.java
 M store/src/test/java/org/apache/rocketmq/store/BatchPutMessageTest.java
 M store/src/test/java/org/apache/rocketmq/store/DefaultMessageStoreTest.java
 M store/src/test/java/org/apache/rocketmq/store/dledger/DLedgerCommitlogTest.java
diff --git a/broker/src/main/java/org/apache/rocketmq/broker/processor/AbstractSendMessageProcessor.java b/broker/src/main/java/org/apache/rocketmq/broker/processor/AbstractSendMessageProcessor.java
index b0668d49..35356dea 100644
--- a/broker/src/main/java/org/apache/rocketmq/broker/processor/AbstractSendMessageProcessor.java
+++ b/broker/src/main/java/org/apache/rocketmq/broker/processor/AbstractSendMessageProcessor.java
@@ -142,7 +142,7 @@ public abstract class AbstractSendMessageProcessor implements NettyRequestProces
     protected RemotingCommand msgContentCheck(final ChannelHandlerContext ctx,
         final SendMessageRequestHeader requestHeader, RemotingCommand request,
         final RemotingCommand response) {
-        if (requestHeader.getTopic().length() > Byte.MAX_VALUE) {
+        if (requestHeader.getTopic().length() > MessageDecoder.TOPIC_MAX_LENGTH) {
             log.warn("putMessage message topic length too long {}", requestHeader.getTopic().length());
             response.setCode(ResponseCode.MESSAGE_ILLEGAL);
             return response;
diff --git a/broker/src/main/java/org/apache/rocketmq/broker/processor/SendMessageProcessor.java b/broker/src/main/java/org/apache/rocketmq/broker/processor/SendMessageProcessor.java
index 2589a754..c2ff1d03 100644
--- a/broker/src/main/java/org/apache/rocketmq/broker/processor/SendMessageProcessor.java
+++ b/broker/src/main/java/org/apache/rocketmq/broker/processor/SendMessageProcessor.java
@@ -510,7 +510,7 @@ public class SendMessageProcessor extends AbstractSendMessageProcessor implement
             queueIdInt = Math.abs(this.random.nextInt() % 99999999) % topicConfig.getWriteQueueNums();
         }

-        if (requestHeader.getTopic().length() > Byte.MAX_VALUE) {
+        if (requestHeader.getTopic().length() > MessageDecoder.TOPIC_MAX_LENGTH) {
             response.setCode(ResponseCode.MESSAGE_ILLEGAL);
             response.setRemark("message topic length too long " + requestHeader.getTopic().length());
             return response;
diff --git a/common/src/main/java/org/apache/rocketmq/common/message/MessageDecoder.java b/common/src/main/java/org/apache/rocketmq/common/message/MessageDecoder.java
index 54d5e6b6..c5efe2fe 100644
--- a/common/src/main/java/org/apache/rocketmq/common/message/MessageDecoder.java
+++ b/common/src/main/java/org/apache/rocketmq/common/message/MessageDecoder.java
@@ -34,6 +34,10 @@ public class MessageDecoder {
 //    public final static int MSG_ID_LENGTH = 8 + 8;

     public final static Charset CHARSET_UTF8 = Charset.forName("UTF-8");
+    /**
+     * The topic length is stored in a single byte, which must be read as an unsigned value.
+     */
+    public final static int TOPIC_MAX_LENGTH = 255;
     public final static int MESSAGE_MAGIC_CODE_POSTION = 4;
     public final static int MESSAGE_FLAG_POSTION = 16;
     public final static int MESSAGE_PHYSIC_OFFSET_POSTION = 28;
@@ -124,7 +128,7 @@ public class MessageDecoder {
             + 8; // 14 Prepared Transaction Offset
         int topicLengthPosition = bodySizePosition + 4 + byteBuffer.getInt(bodySizePosition);

-        byte topicLength = byteBuffer.get(topicLengthPosition);
+        int topicLength = byteBuffer.get(topicLengthPosition) & 0xFF;

         short propertiesLength = byteBuffer.getShort(topicLengthPosition + 1 + topicLength);

@@ -155,7 +159,7 @@ public class MessageDecoder {
     public static byte[] encode(MessageExt messageExt, boolean needCompress) throws Exception {
         byte[] body = messageExt.getBody();
         byte[] topics = messageExt.getTopic().getBytes(CHARSET_UTF8);
-        byte topicLen = (byte) topics.length;
+        int topicLen = topics.length;
         String properties = messageProperties2String(messageExt.getProperties());
         byte[] propertiesBytes = properties.getBytes(CHARSET_UTF8);
         short propertiesLength = (short) propertiesBytes.length;
@@ -252,7 +256,7 @@ public class MessageDecoder {
         byteBuffer.put(newBody);

         // 16 TOPIC
-        byteBuffer.put(topicLen);
+        byteBuffer.put((byte) topicLen);
         byteBuffer.put(topics);

         // 17 properties
@@ -358,8 +362,8 @@ public class MessageDecoder {
             }

             // 16 TOPIC
-            byte topicLen = byteBuffer.get();
-            byte[] topic = new byte[(int) topicLen];
+            int topicLen = byteBuffer.get() & 0xFF;
+            byte[] topic = new byte[topicLen];
             byteBuffer.get(topic);
             msgExt.setTopic(new String(topic, CHARSET_UTF8));

diff --git a/store/src/main/java/org/apache/rocketmq/store/CommitLog.java b/store/src/main/java/org/apache/rocketmq/store/CommitLog.java
index 3d89fe4c..9bc165a6 100644
--- a/store/src/main/java/org/apache/rocketmq/store/CommitLog.java
+++ b/store/src/main/java/org/apache/rocketmq/store/CommitLog.java
@@ -309,7 +309,7 @@ public class CommitLog {
                 }
             }

-            byte topicLen = byteBuffer.get();
+            int topicLen = byteBuffer.get() & 0xFF;
             byteBuffer.get(bytesContent, 0, topicLen);
             String topic = new String(bytesContent, 0, topicLen, MessageDecoder.CHARSET_UTF8);

diff --git a/store/src/main/java/org/apache/rocketmq/store/DefaultMessageStore.java b/store/src/main/java/org/apache/rocketmq/store/DefaultMessageStore.java
index d5ba5692..e4f5701f 100644
--- a/store/src/main/java/org/apache/rocketmq/store/DefaultMessageStore.java
+++ b/store/src/main/java/org/apache/rocketmq/store/DefaultMessageStore.java
@@ -377,7 +377,7 @@ public class DefaultMessageStore implements MessageStore {
             this.printTimes.set(0);
         }

-        if (msg.getTopic().length() > Byte.MAX_VALUE) {
+        if (msg.getTopic().length() > MessageDecoder.TOPIC_MAX_LENGTH) {
             log.warn("putMessage message topic length too long " + msg.getTopic().length());
             return new PutMessageResult(PutMessageStatus.MESSAGE_ILLEGAL, null);
         }
@@ -433,7 +433,7 @@ public class DefaultMessageStore implements MessageStore {
             this.printTimes.set(0);
         }

-        if (messageExtBatch.getTopic().length() > Byte.MAX_VALUE) {
+        if (messageExtBatch.getTopic().length() > MessageDecoder.TOPIC_MAX_LENGTH) {
             log.warn("PutMessages topic length too long " + messageExtBatch.getTopic().length());
             return new PutMessageResult(PutMessageStatus.MESSAGE_ILLEGAL, null);
         }

~~~

**Assistant**

~~~
Topics of 128–255 characters now work all the way through: the broker accepts and stores them, and they can be read back. Anything over 255 is still rejected with `MESSAGE_ILLEGAL`.

**What was wrong:** the client allowed topics up to 255 characters, but the broker and store rejected anything over 127. Raising the limit alone would have made things worse. The topic length is stored in one byte that the reading code treated as signed, so longer topics would have been stored but then been unreadable.

**The fix:**
- **Limit:** a new constant, `MessageDecoder.TOPIC_MAX_LENGTH = 255`, replaces `Byte.MAX_VALUE` in all four checks. Those are the three places named in the issue plus the batch version, `DefaultMessageStore#putMessages`.
- **Reading and writing:** `MessageDecoder` (encode, decode and `decodeProperties`) and `CommitLog#checkMessageAndReturnSize` now handle the length as 0–255. The storage format is the same, so existing data is unaffected.

**Tests:** I added cases at 127, 128, 255 and 256 characters for the decoder, single and batch storage, restart recovery, DLedger and the broker checks, and they all pass. The full store suite passes too. The other failures also occur without my change:
- `MixAllTest` and `ClusterInfoTest` each have one failing test.
- `DefaultLitePullConsumerTest` has seek tests that fail intermittently.

**Before you release:**
- **Upgrade order:** consumers and brokers on older versions, including slaves, still can't read topics longer than 127 characters. Upgrade them before using such names.
- **Non-ASCII topics:** the limit counts characters, but the stored length is in bytes. A non-ASCII topic from a client that skips the Java client's name check could still overflow it. That problem was there before, and I left it alone.
~~~

Session completed.
