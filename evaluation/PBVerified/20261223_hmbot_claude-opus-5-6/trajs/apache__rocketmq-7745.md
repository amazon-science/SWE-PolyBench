# apache__rocketmq-7745

Local evaluation result: resolved.

Submitted patch SHA-256: `9441a85344e8ecd0a1535e0c9a059d54a57dc886484c1c07f1c13ea8434f2f5f`

## Submitted run

Claude Code 2.1.355 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
git log --oneline | head -3; git status --short | head; grep -rln "OffsetStore\b" --include=*.java . | head -80; grep -rn "OFFSET_ILLEGAL" --include=*.java client | head -20; cat client/src/main/java/org/apache/rocketmq/client/consumer/store/*.java | grep -v '^ \*'
~~~

**Result 1**

~~~
exit code 0, 0.5s
a79b52991 Bump guava version from 31.1-jre to 32.0.1-jre (#7688)
a53a9f024 Remove getBrokerClusterAclConfig from admin and server (#7653)
20b838838 Add validation in broker/namesrv configure updating command (#7649)
 M pom.xml
./example/src/main/java/org/apache/rocketmq/example/simple/PullConsumer.java
./client/src/main/java/org/apache/rocketmq/client/impl/consumer/ConsumeMessageOrderlyService.java
./client/src/main/java/org/apache/rocketmq/client/impl/consumer/RebalancePullImpl.java
./client/src/main/java/org/apache/rocketmq/client/impl/consumer/DefaultMQPushConsumerImpl.java
./client/src/main/java/org/apache/rocketmq/client/impl/consumer/DefaultLitePullConsumerImpl.java
./client/src/main/java/org/apache/rocketmq/client/impl/consumer/DefaultMQPullConsumerImpl.java
./client/src/main/java/org/apache/rocketmq/client/impl/consumer/ConsumeMessageConcurrentlyService.java
./client/src/main/java/org/apache/rocketmq/client/impl/consumer/RebalanceLitePullImpl.java
./client/src/main/java/org/apache/rocketmq/client/impl/consumer/RebalancePushImpl.java
./client/src/main/java/org/apache/rocketmq/client/impl/factory/MQClientInstance.java
./client/src/main/java/org/apache/rocketmq/client/consumer/DefaultLitePullConsumer.java
./client/src/main/java/org/apache/rocketmq/client/consumer/DefaultMQPullConsumer.java
./client/src/main/java/org/apache/rocketmq/client/consumer/DefaultMQPushConsumer.java
./client/src/main/java/org/apache/rocketmq/client/consumer/store/RemoteBrokerOffsetStore.java
./client/src/main/java/org/apache/rocketmq/client/consumer/store/OffsetStore.java
./client/src/main/java/org/apache/rocketmq/client/consumer/store/LocalFileOffsetStore.java
./client/src/main/java/org/apache/rocketmq/client/MQHelper.java
./client/src/test/java/org/apache/rocketmq/client/impl/consumer/RebalancePushImplTest.java
./client/src/test/java/org/apache/rocketmq/client/impl/consumer/RebalanceLitePullImplTest.java
./client/src/test/java/org/apache/rocketmq/client/consumer/DefaultLitePullConsumerTest.java
./client/src/test/java/org/apache/rocketmq/client/consumer/DefaultMQPullConsumerTest.java
./client/src/test/java/org/apache/rocketmq/client/consumer/DefaultMQPushConsumerTest.java
./client/src/test/java/org/apache/rocketmq/client/consumer/store/RemoteBrokerOffsetStoreTest.java
./client/src/test/java/org/apache/rocketmq/client/consumer/store/LocalFileOffsetStoreTest.java
./client/src/test/java/org/apache/rocketmq/client/trace/DefaultMQLitePullConsumerWithTraceTest.java
./client/src/test/java/org/apache/rocketmq/client/trace/DefaultMQConsumerWithOpenTracingTest.java
client/src/main/java/org/apache/rocketmq/client/impl/consumer/DefaultMQPushConsumerImpl.java:371:                        case OFFSET_ILLEGAL:
client/src/main/java/org/apache/rocketmq/client/impl/consumer/DefaultLitePullConsumerImpl.java:959:                        case OFFSET_ILLEGAL:
client/src/main/java/org/apache/rocketmq/client/impl/MQClientAPIImpl.java:772:                pullStatus = PullStatus.OFFSET_ILLEGAL;
client/src/main/java/org/apache/rocketmq/client/consumer/PullStatus.java:35:    OFFSET_ILLEGAL
/*
package org.apache.rocketmq.client.consumer.store;

import java.io.File;
import java.io.IOException;
import java.util.HashMap;
import java.util.Map;
import java.util.Map.Entry;
import java.util.Set;
import java.util.concurrent.ConcurrentHashMap;
import java.util.concurrent.ConcurrentMap;
import java.util.concurrent.atomic.AtomicLong;
import org.apache.rocketmq.client.exception.MQBrokerException;
import org.apache.rocketmq.client.exception.MQClientException;
import org.apache.rocketmq.client.impl.factory.MQClientInstance;
import org.apache.rocketmq.client.log.ClientLogger;
import org.apache.rocketmq.common.MixAll;
import org.apache.rocketmq.common.UtilAll;
import org.apache.rocketmq.common.help.FAQUrl;
import org.apache.rocketmq.logging.InternalLogger;
import org.apache.rocketmq.common.message.MessageQueue;
import org.apache.rocketmq.remoting.exception.RemotingException;

/**
public class LocalFileOffsetStore implements OffsetStore {
    public final static String LOCAL_OFFSET_STORE_DIR = System.getProperty(
        "rocketmq.client.localOffsetStoreDir",
        System.getProperty("user.home") + File.separator + ".rocketmq_offsets");
    private final static InternalLogger log = ClientLogger.getLog();
    private final MQClientInstance mQClientFactory;
    private final String groupName;
    private final String storePath;
    private ConcurrentMap<MessageQueue, AtomicLong> offsetTable =
        new ConcurrentHashMap<MessageQueue, AtomicLong>();

    public LocalFileOffsetStore(MQClientInstance mQClientFactory, String groupName) {
        this.mQClientFactory = mQClientFactory;
        this.groupName = groupName;
        this.storePath = LOCAL_OFFSET_STORE_DIR + File.separator +
            this.mQClientFactory.getClientId() + File.separator +
            this.groupName + File.separator +
            "offsets.json";
    }

    @Override
    public void load() throws MQClientException {
        OffsetSerializeWrapper offsetSerializeWrapper = this.readLocalOffset();
        if (offsetSerializeWrapper != null && offsetSerializeWrapper.getOffsetTable() != null) {
            offsetTable.putAll(offsetSerializeWrapper.getOffsetTable());

            for (Entry<MessageQueue, AtomicLong> mqEntry : offsetSerializeWrapper.getOffsetTable().entrySet()) {
                AtomicLong offset = mqEntry.getValue();
                log.info("load consumer's offset, {} {} {}",
                        this.groupName,
                        mqEntry.getKey(),
                        offset.get());
            }
        }
    }

    @Override
    public void updateOffset(MessageQueue mq, long offset, boolean increaseOnly) {
        if (mq != null) {
            AtomicLong offsetOld = this.offsetTable.get(mq);
            if (null == offsetOld) {
                offsetOld = this.offsetTable.putIfAbsent(mq, new AtomicLong(offset));
            }

            if (null != off
...[7421 characters omitted]...
on,
        MQBrokerException, InterruptedException, MQClientException;
}
/*
package org.apache.rocketmq.client.consumer.store;

public enum ReadOffsetType {
    /**
     * From memory
     */
    READ_FROM_MEMORY,
    /**
     * From storage
     */
    READ_FROM_STORE,
    /**
     * From memory,then from storage
     */
    MEMORY_FIRST_THEN_STORE;
}
/*
package org.apache.rocketmq.client.consumer.store;

import java.util.HashMap;
import java.util.HashSet;
import java.util.Map;
import java.util.Set;
import java.util.concurrent.ConcurrentHashMap;
import java.util.concurrent.ConcurrentMap;
import java.util.concurrent.atomic.AtomicLong;
import org.apache.rocketmq.client.exception.MQBrokerException;
import org.apache.rocketmq.client.exception.MQClientException;
import org.apache.rocketmq.client.impl.FindBrokerResult;
import org.apache.rocketmq.client.impl.factory.MQClientInstance;
import org.apache.rocketmq.client.log.ClientLogger;
import org.apache.rocketmq.common.MixAll;
import org.apache.rocketmq.common.UtilAll;
import org.apache.rocketmq.logging.InternalLogger;
import org.apache.rocketmq.common.message.MessageQueue;
import org.apache.rocketmq.common.protocol.header.QueryConsumerOffsetRequestHeader;
import org.apache.rocketmq.common.protocol.header.UpdateConsumerOffsetRequestHeader;
import org.apache.rocketmq.remoting.exception.RemotingException;

/**
public class RemoteBrokerOffsetStore implements OffsetStore {
    private final static InternalLogger log = ClientLogger.getLog();
    private final MQClientInstance mQClientFactory;
    private final String groupName;
    private ConcurrentMap<MessageQueue, AtomicLong> offsetTable =
        new ConcurrentHashMap<MessageQueue, AtomicLong>();

    public RemoteBrokerOffsetStore(MQClientInstance mQClientFactory, String groupName) {
        this.mQClientFactory = mQClientFactory;
        this.groupName = groupName;
    }

    @Override
    public void load() {
    }

    @Override
    public void updateOffset(MessageQueue mq, long offset, boolean increaseOnly) {
        if (mq != null) {
            AtomicLong offsetOld = this.offsetTable.get(mq);
            if (null == offsetOld) {
                offsetOld = this.offsetTable.putIfAbsent(mq, new AtomicLong(offset));
            }

            if (null != offsetOld) {
                if (increaseOnly) {
                    MixAll.compareAndIncreaseOnly(offsetOld, offset);
                } else {
                    offsetOld.set(offset);
                }
            }
        }
    }

    @Override
    public long readOffset(final MessageQueue mq, final ReadOffsetType type) {
        if (mq != null) {
            switch (type) {
                case MEMORY_FIRST_THEN_STORE:
                case READ_FROM_MEMORY: {
                    AtomicLong offset = this.offsetTable.get(mq);
                    if (offset != null) {
                        return offset.get();
                    } else if (ReadOffsetType.READ_FROM_MEMORY == type) {
                        return -1;
                    }
                }
                case READ_FROM_STORE: {
                    try {
                        long brokerOffset = this.fetchConsumeOffsetFromBroker(mq);
                        AtomicLong offset = new AtomicLong(brokerOffset);
                        this.updateOffset(mq, offset.get(), false);
                        return brokerOffset;
                    }
                    // No offset in broker
                    catch (MQBrokerException e) {
                        return -1;
                    }
                    //Other exceptions
                    catch (Exception e) {
                        log.warn("fetchConsumeOffsetFromBroker exception, " + mq, e);
                        return -2;
                    }
                }
                default:
                    break;
            }
        }

        return -1;
    }

    @Override
    public void persistAll(Set<MessageQueue> mqs) {
        if (null == mqs || mqs.isEmpty())
            return;

        final HashSet<MessageQueue> unusedMQ = new HashSet<MessageQueue>();

        for (Map.Entry<MessageQueue, AtomicLong> entry : this.offsetTable.entrySet()) {
            MessageQueue mq = entry.getKey();
            AtomicLong offset = entry.getValue();
            if (offset != null) {
                if (mqs.contains(mq)) {
                    try {
                        this.updateConsumeOffsetToBroker(mq, offset.get());
                        log.info("[persistAll] Group: {} ClientId: {} updateConsumeOffsetToBroker {} {}",
                            this.groupName,
                            this.mQClientFactory.getClientId(),
                            mq,
                            offset.get());
                    } catch (Exception e) {
                        log.error("updateConsumeOffsetToBroker exception, " + mq.toString(), e);
                    }
                } else {
                    unusedMQ.add(mq);
                }
            }
        }

        if (!unusedMQ.isEmpty()) {
            for (MessageQueue mq : unusedMQ) {
                this.offsetTable.remove(mq);
                log.info("remove unused mq, {}, {}", mq, this.groupName);
            }
        }
    }

    @Override
    public void persist(MessageQueue mq) {
        AtomicLong offset = this.offsetTable.get(mq);
        if (offset != null) {
            try {
                this.updateConsumeOffsetToBroker(mq, offset.get());
                log.info("[persist] Group: {} ClientId: {} updateConsumeOffsetToBroker {} {}",
                    this.groupName,
                    this.mQClientFactory.getClientId(),
                    mq,
                    offset.get());
            } catch (Exception e) {
                log.error("updateConsumeOffsetToBroker exception, " + mq.toString(), e);
            }
        }
    }

    public void removeOffset(MessageQueue mq) {
        if (mq != null) {
            this.offsetTable.remove(mq);
            log.info("remove unnecessary messageQueue offset. group={}, mq={}, offsetTableSize={}", this.groupName, mq,
                offsetTable.size());
        }
    }

    @Override
    public Map<MessageQueue, Long> cloneOffsetTable(String topic) {
        Map<MessageQueue, Long> cloneOffsetTable = new HashMap<MessageQueue, Long>(this.offsetTable.size(), 1);
        for (Map.Entry<MessageQueue, AtomicLong> entry : this.offsetTable.entrySet()) {
            MessageQueue mq = entry.getKey();
            if (!UtilAll.isBlank(topic) && !topic.equals(mq.getTopic())) {
                continue;
            }
            cloneOffsetTable.put(mq, entry.getValue().get());
        }
        return cloneOffsetTable;
    }

    /**
     * Update the Consumer Offset in one way, once the Master is off, updated to Slave, here need to be optimized.
     */
    private void updateConsumeOffsetToBroker(MessageQueue mq, long offset) throws RemotingException,
        MQBrokerException, InterruptedException, MQClientException {
        updateConsumeOffsetToBroker(mq, offset, true);
    }

    /**
     * Update the Consumer Offset synchronously, once the Master is off, updated to Slave, here need to be optimized.
     */
    @Override
    public void updateConsumeOffsetToBroker(MessageQueue mq, long offset, boolean isOneway) throws RemotingException,
        MQBrokerException, InterruptedException, MQClientException {
        FindBrokerResult findBrokerResult = this.mQClientFactory.findBrokerAddressInSubscribe(mq.getBrokerName(), MixAll.MASTER_ID, true);
        if (null == findBrokerResult) {
            this.mQClientFactory.updateTopicRouteInfoFromNameServer(mq.getTopic());
            findBrokerResult = this.mQClientFactory.findBrokerAddressInSubscribe(mq.getBrokerName(), MixAll.MASTER_ID, false);
        }

        if (findBrokerResult != null) {
            UpdateConsumerOffsetRequestHeader requestHeader = new UpdateConsumerOffsetRequestHeader();
            requestHeader.setTopic(mq.getTopic());
            requestHeader.setConsumerGroup(this.groupName);
            requestHeader.setQueueId(mq.getQueueId());
            requestHeader.setCommitOffset(offset);
            requestHeader.setBname(mq.getBrokerName());

            if (isOneway) {
                this.mQClientFactory.getMQClientAPIImpl().updateConsumerOffsetOneway(
                    findBrokerResult.getBrokerAddr(), requestHeader, 1000 * 5);
            } else {
                this.mQClientFactory.getMQClientAPIImpl().updateConsumerOffset(
                    findBrokerResult.getBrokerAddr(), requestHeader, 1000 * 5);
            }
        } else {
            throw new MQClientException("The broker[" + mq.getBrokerName() + "] not exist", null);
        }
    }

    private long fetchConsumeOffsetFromBroker(MessageQueue mq) throws RemotingException, MQBrokerException,
        InterruptedException, MQClientException {
        FindBrokerResult findBrokerResult = this.mQClientFactory.findBrokerAddressInSubscribe(mq.getBrokerName(), MixAll.MASTER_ID, true);
        if (null == findBrokerResult) {

            this.mQClientFactory.updateTopicRouteInfoFromNameServer(mq.getTopic());
            findBrokerResult = this.mQClientFactory.findBrokerAddressInSubscribe(mq.getBrokerName(), MixAll.MASTER_ID, false);
        }

        if (findBrokerResult != null) {
            QueryConsumerOffsetRequestHeader requestHeader = new QueryConsumerOffsetRequestHeader();
            requestHeader.setTopic(mq.getTopic());
            requestHeader.setConsumerGroup(this.groupName);
            requestHeader.setQueueId(mq.getQueueId());
            requestHeader.setBname(mq.getBrokerName());

            return this.mQClientFactory.getMQClientAPIImpl().queryConsumerOffset(
                findBrokerResult.getBrokerAddr(), requestHeader, 1000 * 5);
        } else {
            throw new MQClientException("The broker[" + mq.getBrokerName() + "] not exist", null);
        }
    }
}

~~~

#### 2. bash

~~~
cat client/src/main/java/org/apache/rocketmq/client/impl/consumer/RebalancePushImpl.java client/src/test/java/org/apache/rocketmq/client/impl/consumer/RebalancePushImplTest.java client/src/test/java/org/apache/rocketmq/client/consumer/store/LocalFileOffsetStoreTest.java; grep -n -B5 -A45 "case OFFSET_ILLEGAL" client/src/main/java/org/apache/rocketmq/client/impl/consumer/DefaultMQPushConsumerImpl.java
~~~

**Result 2**

~~~
exit code 0, 0.2s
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
package org.apache.rocketmq.client.impl.consumer;

import java.util.List;
import java.util.Set;
import java.util.concurrent.TimeUnit;
import org.apache.rocketmq.client.consumer.AllocateMessageQueueStrategy;
import org.apache.rocketmq.client.consumer.store.OffsetStore;
import org.apache.rocketmq.client.consumer.store.ReadOffsetType;
import org.apache.rocketmq.client.exception.MQClientException;
import org.apache.rocketmq.client.impl.factory.MQClientInstance;
import org.apache.rocketmq.common.MixAll;
import org.apache.rocketmq.common.UtilAll;
import org.apache.rocketmq.common.consumer.ConsumeFromWhere;
import org.apache.rocketmq.common.message.MessageQueue;
import org.apache.rocketmq.common.protocol.heartbeat.ConsumeType;
import org.apache.rocketmq.common.protocol.heartbeat.MessageModel;
import org.apache.rocketmq.common.protocol.heartbeat.SubscriptionData;

public class RebalancePushImpl extends RebalanceImpl {
    private final static long UNLOCK_DELAY_TIME_MILLS = Long.parseLong(System.getProperty("rocketmq.client.unlockDelayTimeMills", "20000"));
    private final DefaultMQPushConsumerImpl defaultMQPushConsumerImpl;

    public RebalancePushImpl(DefaultMQPushConsumerImpl defaultMQPushConsumerImpl) {
        this(null, null, null, null, defaultMQPushConsumerImpl);
    }

    public RebalancePushImpl(String consumerGroup, MessageModel messageModel,
        AllocateMessageQueueStrategy allocateMessageQueueStrategy,
        MQClientInstance mQClientFactory, DefaultMQPushConsumerImpl defaultMQPushConsumerImpl) {
        super(consumerGroup, messageModel, allocateMessageQueueStrategy, mQClientFactory);
        this.defaultMQPushConsumerImpl = defaultMQPushConsumerImpl;
    }

    @Override
    public void messageQueueChanged(String topic, Set<MessageQueue> mqAll, Set<MessageQueue> mqDivided) {
        /**
         * When rebalance result changed, should update subscription's version to notify broker.
         * Fix: inconsistency subscription may lead to consumer miss messages.
         */
        SubscriptionData subscriptionData = this.subscriptionInner.get(topic);
        long newVersion = System.currentTimeMillis();
        log.info("{} Rebalance changed, also update version: {}, {}", topic, subscriptionData.getSubVersion(), newVersion);
        subscriptionData.setSubVersion(newVersion);

        int currentQueueCount = this.processQueueTable.size();
        if (currentQueueCount != 0) {
            int pullThresholdForTopic = this.defaultMQPushConsumerImpl.getDefaultMQPushConsumer().getPullThresholdForTopic();
            if (pullThresholdForTopic != -1) {
                int newVal = Math.max(1, pullThresholdForTopic / currentQueueCount);
                log.info("The pullThresholdForQueue is changed from {} to {}",
                    this.defaultMQPushConsumerImpl.getDefaultMQPushConsumer().getPullThresholdForQueue(), newVal);
                this.defaultMQPushConsumerImpl.getDefaultMQPushConsumer().setPullThresholdForQueue(newVal);
            }

            int pullThresholdSizeForTopic = this.defaultMQPushConsumerImpl.getDefaultMQPushConsumer().getPullThresholdSizeForTopic();
            if (pullThresholdSizeForTopic != -1) {
                int newVal = Math.max(1, pullThresholdSizeForTopic / currentQueueCount);
                log.info("The pullThresholdSizeForQueue is changed from {} to {}",
                    this.defaultMQPushConsumerImpl.getDefaultMQPushConsumer().getPullThresholdSizeForQueue(), newVal);
                this.defaultMQPushConsumerImpl.getDefaultMQPushConsumer().setPullThresholdSizeForQueue(newVal);
            }
        }

        // notify broker
        this.getmQClientFactory().sendHeartbeatToAllBrokerWithLock();
    }

    @Override
    public boolean removeUnnecessaryMessageQueue(MessageQueue mq, ProcessQueue pq) {
        this.defaultMQPushConsumerImpl.getOffsetStore().persist(mq);
        this.defaultMQPushConsumerImpl.getOffsetStore().removeOffset(mq);
        if (this.defaultMQPushConsumerImpl.isConsumeOrderly()
            && MessageModel.CLUSTERING.equals(this.defaultMQPushConsumerImpl.messageModel())) {
            try {
                if (pq.getConsumeLock().tryLock(1000, TimeUnit.MILLISECONDS)) {
                    try {
                        return this.unlockDelay(mq, pq);
                    } finally {
                        pq.getConsumeLock().unlock();
                    }
                } else {
                    log.warn("[WRONG]mq is consuming, so can not unlock it, {}. maybe hanged for a while, {}",
                        mq,
                        pq.getTryUnlockTimes());

                    pq.incTryUnlockTimes();
                }
            } catch (Exception e) {
                log.error("removeUnnecessaryMessageQueue Exception", e);
            }

            return false;
        }
        return true;
    }

    private boolean unlockDelay(final MessageQueue mq, final ProcessQueue pq) {

        if (pq.hasTempMessage()) {
            log.info("[{}]unlockDelay, begin {} ", mq.hashCode(), mq);
            this.defaultMQPushConsumerImpl.getmQClientFactory().getScheduledExecutorService().schedule(new Runnable() {

...[14290 characters omitted]...
qualTo("512");
        assertThat(defaultMQPushConsumer.consumerRunningInfo().getProperties().get("pullThresholdSizeForTopic")).isEqualTo("1024");
        assertThat(defaultMQPushConsumer.consumerRunningInfo().getProperties().get("pullThresholdForTopic")).isEqualTo("1024");

        // Change message queue allocate result
        allocateResultSet.add(new MessageQueue(topic, "BrokerA", 2));
        doRebalanceForcibly(rebalancePush, allocateResultSet);
        assertThat(defaultMQPushConsumer.consumerRunningInfo().getProperties().get("pullThresholdSizeForQueue")).isEqualTo("341");
        assertThat(defaultMQPushConsumer.consumerRunningInfo().getProperties().get("pullThresholdForQueue")).isEqualTo("341");
        assertThat(defaultMQPushConsumer.consumerRunningInfo().getProperties().get("pullThresholdSizeForTopic")).isEqualTo("1024");
        assertThat(defaultMQPushConsumer.consumerRunningInfo().getProperties().get("pullThresholdForTopic")).isEqualTo("1024");
    }

    @Test
    public void testComputePullFromWhereWithException_ne_minus1() throws MQClientException {
        for (ConsumeFromWhere where : new ConsumeFromWhere[]{
                ConsumeFromWhere.CONSUME_FROM_LAST_OFFSET,
                ConsumeFromWhere.CONSUME_FROM_FIRST_OFFSET,
                ConsumeFromWhere.CONSUME_FROM_TIMESTAMP}) {
            consumer.setConsumeFromWhere(where);

            when(offsetStore.readOffset(any(MessageQueue.class), any(ReadOffsetType.class))).thenReturn(0L);
            assertEquals(0, rebalanceImpl.computePullFromWhereWithException(mq));

            when(offsetStore.readOffset(any(MessageQueue.class), any(ReadOffsetType.class))).thenReturn(-2L);
            assertEquals(-1, rebalanceImpl.computePullFromWhereWithException(mq));
        }
    }

    @Test
    public void testComputePullFromWhereWithException_eq_minus1_last() throws MQClientException {
        when(offsetStore.readOffset(any(MessageQueue.class), any(ReadOffsetType.class))).thenReturn(-1L);
        consumer.setConsumeFromWhere(ConsumeFromWhere.CONSUME_FROM_LAST_OFFSET);
        when(admin.maxOffset(any(MessageQueue.class))).thenReturn(12345L);

        assertEquals(12345L, rebalanceImpl.computePullFromWhereWithException(mq));

        assertEquals(0L, rebalanceImpl.computePullFromWhereWithException(retryMq));
    }

    @Test
    public void testComputePullFromWhereWithException_eq_minus1_first() throws MQClientException {
        when(offsetStore.readOffset(any(MessageQueue.class), any(ReadOffsetType.class))).thenReturn(-1L);
        consumer.setConsumeFromWhere(ConsumeFromWhere.CONSUME_FROM_FIRST_OFFSET);
        assertEquals(0, rebalanceImpl.computePullFromWhereWithException(mq));
    }

    @Test
    public void testComputePullFromWhereWithException_eq_minus1_timestamp() throws MQClientException {
        when(offsetStore.readOffset(any(MessageQueue.class), any(ReadOffsetType.class))).thenReturn(-1L);
        consumer.setConsumeFromWhere(ConsumeFromWhere.CONSUME_FROM_TIMESTAMP);
        when(admin.searchOffset(any(MessageQueue.class), anyLong())).thenReturn(12345L);
        when(admin.maxOffset(any(MessageQueue.class))).thenReturn(23456L);

        assertEquals(12345L, rebalanceImpl.computePullFromWhereWithException(mq));

        assertEquals(23456L, rebalanceImpl.computePullFromWhereWithException(retryMq));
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
package org.apache.rocketmq.client.consumer.store;

import java.io.File;
import java.util.Collections;
import java.util.HashSet;
import java.util.Map;

import org.apache.rocketmq.client.ClientConfig;
import org.apache.rocketmq.client.impl.factory.MQClientInstance;
import org.apache.rocketmq.common.message.MessageQueue;
import org.junit.Before;
import org.junit.Test;
import org.junit.runner.RunWith;
import org.mockito.Mock;
import org.mockito.junit.MockitoJUnitRunner;

import static org.assertj.core.api.Assertions.assertThat;
import static org.mockito.Mockito.when;

@RunWith(MockitoJUnitRunner.class)
public class LocalFileOffsetStoreTest {
    @Mock
    private MQClientInstance mQClientFactory;
    private String group = "FooBarGroup";
    private String topic = "FooBar";
    private String brokerName = "DefaultBrokerName";

    @Before
    public void init() {
        System.setProperty("rocketmq.client.localOffsetStoreDir", System.getProperty("java.io.tmpdir") + File.separator + ".rocketmq_offsets");
        String clientId = new ClientConfig().buildMQClientId() + "#TestNamespace" + System.currentTimeMillis();
        when(mQClientFactory.getClientId()).thenReturn(clientId);
    }

    @Test
    public void testUpdateOffset() throws Exception {
        OffsetStore offsetStore = new LocalFileOffsetStore(mQClientFactory, group);
        MessageQueue messageQueue = new MessageQueue(topic, brokerName, 1);
        offsetStore.updateOffset(messageQueue, 1024, false);

        assertThat(offsetStore.readOffset(messageQueue, ReadOffsetType.READ_FROM_MEMORY)).isEqualTo(1024);

        offsetStore.updateOffset(messageQueue, 1023, false);
        assertThat(offsetStore.readOffset(messageQueue, ReadOffsetType.READ_FROM_MEMORY)).isEqualTo(1023);

        offsetStore.updateOffset(messageQueue, 1022, true);
        assertThat(offsetStore.readOffset(messageQueue, ReadOffsetType.READ_FROM_MEMORY)).isEqualTo(1023);
    }

    @Test
    public void testReadOffset_FromStore() throws Exception {
        OffsetStore offsetStore = new LocalFileOffsetStore(mQClientFactory, group);
        MessageQueue messageQueue = new MessageQueue(topic, brokerName, 2);

        offsetStore.updateOffset(messageQueue, 1024, false);
        assertThat(offsetStore.readOffset(messageQueue, ReadOffsetType.READ_FROM_STORE)).isEqualTo(-1);

        offsetStore.persistAll(new HashSet<MessageQueue>(Collections.singletonList(messageQueue)));
        assertThat(offsetStore.readOffset(messageQueue, ReadOffsetType.READ_FROM_STORE)).isEqualTo(1024);
    }

    @Test
    public void testCloneOffset() throws Exception {
        OffsetStore offsetStore = new LocalFileOffsetStore(mQClientFactory, group);
        MessageQueue messageQueue = new MessageQueue(topic, brokerName, 3);
        offsetStore.updateOffset(messageQueue, 1024, false);
        Map<MessageQueue, Long> cloneOffsetTable = offsetStore.cloneOffsetTable(topic);

        assertThat(cloneOffsetTable.size()).isEqualTo(1);
        assertThat(cloneOffsetTable.get(messageQueue)).isEqualTo(1024);
    }
}366-
367-                            DefaultMQPushConsumerImpl.this.correctTagsOffset(pullRequest);
368-
369-                            DefaultMQPushConsumerImpl.this.executePullRequestImmediately(pullRequest);
370-                            break;
371:                        case OFFSET_ILLEGAL:
372-                            log.warn("the pull request offset illegal, {} {}",
373-                                pullRequest.toString(), pullResult.toString());
374-                            pullRequest.setNextOffset(pullResult.getNextBeginOffset());
375-
376-                            pullRequest.getProcessQueue().setDropped(true);
377-                            DefaultMQPushConsumerImpl.this.executeTaskLater(new Runnable() {
378-
379-                                @Override
380-                                public void run() {
381-                                    try {
382-                                        DefaultMQPushConsumerImpl.this.offsetStore.updateOffset(pullRequest.getMessageQueue(),
383-                                            pullRequest.getNextOffset(), false);
384-
385-                                        DefaultMQPushConsumerImpl.this.offsetStore.persist(pullRequest.getMessageQueue());
386-
387-                                        DefaultMQPushConsumerImpl.this.rebalanceImpl.removeProcessQueue(pullRequest.getMessageQueue());
388-
389-                                        log.warn("fix the pull request offset, {}", pullRequest);
390-                                    } catch (Throwable e) {
391-                                        log.error("executeTaskLater Exception", e);
392-                                    }
393-                                }
394-                            }, 10000);
395-                            break;
396-                        default:
397-                            break;
398-                    }
399-                }
400-            }
401-
402-            @Override
403-            public void onException(Throwable e) {
404-                if (!pullRequest.getMessageQueue().getTopic().startsWith(MixAll.RETRY_GROUP_TOPIC_PREFIX)) {
405-                    log.warn("execute the pull request exception", e);
406-                }
407-
408-                if (e instanceof MQBrokerException && ((MQBrokerException) e).getResponseCode() == ResponseCode.FLOW_CONTROL) {
409-                    DefaultMQPushConsumerImpl.this.executePullRequestLater(pullRequest, PULL_TIME_DELAY_MILLS_WHEN_BROKER_FLOW_CONTROL);
410-                } else {
411-                    DefaultMQPushConsumerImpl.this.executePullRequestLater(pullRequest, pullTimeDelayMillsWhenException);
412-                }
413-            }
414-        };
415-
416-        boolean commitOffsetEnable = false;

~~~

#### 3. bash

~~~
sed -n 85,260p client/src/main/java/org/apache/rocketmq/client/consumer/store/LocalFileOffsetStore.java; sed -n 20,90p client/src/main/java/org/apache/rocketmq/client/consumer/store/OffsetStore.java; sed -n 17,60p client/src/main/java/org/apache/rocketmq/client/consumer/store/OffsetSerializeWrapper.java
~~~

**Result 3**

~~~
exit code 0, 0.2s

            if (null != offsetOld) {
                if (increaseOnly) {
                    MixAll.compareAndIncreaseOnly(offsetOld, offset);
                } else {
                    offsetOld.set(offset);
                }
            }
        }
    }

    @Override
    public long readOffset(final MessageQueue mq, final ReadOffsetType type) {
        if (mq != null) {
            switch (type) {
                case MEMORY_FIRST_THEN_STORE:
                case READ_FROM_MEMORY: {
                    AtomicLong offset = this.offsetTable.get(mq);
                    if (offset != null) {
                        return offset.get();
                    } else if (ReadOffsetType.READ_FROM_MEMORY == type) {
                        return -1;
                    }
                }
                case READ_FROM_STORE: {
                    OffsetSerializeWrapper offsetSerializeWrapper;
                    try {
                        offsetSerializeWrapper = this.readLocalOffset();
                    } catch (MQClientException e) {
                        return -1;
                    }
                    if (offsetSerializeWrapper != null && offsetSerializeWrapper.getOffsetTable() != null) {
                        AtomicLong offset = offsetSerializeWrapper.getOffsetTable().get(mq);
                        if (offset != null) {
                            this.updateOffset(mq, offset.get(), false);
                            return offset.get();
                        }
                    }
                }
                default:
                    break;
            }
        }

        return -1;
    }

    @Override
    public void persistAll(Set<MessageQueue> mqs) {
        if (null == mqs || mqs.isEmpty())
            return;

        OffsetSerializeWrapper offsetSerializeWrapper = new OffsetSerializeWrapper();
        for (Map.Entry<MessageQueue, AtomicLong> entry : this.offsetTable.entrySet()) {
            if (mqs.contains(entry.getKey())) {
                AtomicLong offset = entry.getValue();
                offsetSerializeWrapper.getOffsetTable().put(entry.getKey(), offset);
            }
        }

        String jsonString = offsetSerializeWrapper.toJson(true);
        if (jsonString != null) {
            try {
                MixAll.string2File(jsonString, this.storePath);
            } catch (IOException e) {
                log.error("persistAll consumer offset Exception, " + this.storePath, e);
            }
        }
    }

    @Override
    public void persist(MessageQueue mq) {
    }

    @Override
    public void removeOffset(MessageQueue mq) {

    }

    @Override
    public void updateConsumeOffsetToBroker(final MessageQueue mq, final long offset, final boolean isOneway)
        throws RemotingException, MQBrokerException, InterruptedException, MQClientException {

    }

    @Override
    public Map<MessageQueue, Long> cloneOffsetTable(String topic) {
        Map<MessageQueue, Long> cloneOffsetTable = new HashMap<MessageQueue, Long>(this.offsetTable.size(), 1);
        for (Map.Entry<MessageQueue, AtomicLong> entry : this.offsetTable.entrySet()) {
            MessageQueue mq = entry.getKey();
            if (!UtilAll.isBlank(topic) && !topic.equals(mq.getTopic())) {
                continue;
            }
            cloneOffsetTable.put(mq, entry.getValue().get());

        }
        return cloneOffsetTable;
    }

    private OffsetSerializeWrapper readLocalOffset() throws MQClientException {
        String content = null;
        try {
            content = MixAll.file2String(this.storePath);
        } catch (IOException e) {
            log.warn("Load local offset store file exception", e);
        }
        if (null == content || content.length() == 0) {
            return this.readLocalOffsetBak();
        } else {
            OffsetSerializeWrapper offsetSerializeWrapper = null;
            try {
                offsetSerializeWrapper =
                    OffsetSerializeWrapper.fromJson(content, OffsetSerializeWrapper.class);
            } catch (Exception e) {
                log.warn("readLocalOffset Exception, and try to correct", e);
                return this.readLocalOffsetBak();
            }

            return offsetSerializeWrapper;
        }
    }

    private OffsetSerializeWrapper readLocalOffsetBak() throws MQClientException {
        String content = null;
        try {
            content = MixAll.file2String(this.storePath + ".bak");
        } catch (IOException e) {
            log.warn("Load local offset store bak file exception", e);
        }
        if (content != null && content.length() > 0) {
            OffsetSerializeWrapper offsetSerializeWrapper = null;
            try {
                offsetSerializeWrapper =
                    OffsetSerializeWrapper.fromJson(content, OffsetSerializeWrapper.class);
            } catch (Exception e) {
                log.warn("readLocalOffset Exception", e);
                throw new MQClientException("readLocalOffset Exception, maybe fastjson version too low"
                    + FAQUrl.suggestTodo(FAQUrl.LOAD_JSON_EXCEPTION),
                    e);
            }
            return offsetSerializeWrapper;
        }

        return null;
    }
}
import java.util.Set;
import org.apache.rocketmq.client.exception.MQBrokerException;
import org.apache.rocketmq.client.exception.MQClientException;
import org.apache.rocketmq.common.message.MessageQueue;
import org.apache.rocketmq.remoting.exception.RemotingException;

/**
 * Offset store interface
 */
public interface OffsetStore {
    /**
     * Load
     */
    void load() throws MQClientException;

    /**
     * Update the offset,store it in memory
     */
    void updateOffset(final MessageQueue mq, final long offset, final boolean increaseOnly);

    /**
     * Get offset from local storage
     *
     * @return The fetched offset
     */
    long readOffset(final MessageQueue mq, final ReadOffsetType type);

    /**
     * Persist all offsets,may be in local storage or remote name server
     */
    void persistAll(final Set<MessageQueue> mqs);

    /**
     * Persist the offset,may be in local storage or remote name server
     */
    void persist(final MessageQueue mq);

    /**
     * Remove offset
     */
    void removeOffset(MessageQueue mq);

    /**
     * @return The cloned offset table of given topic
     */
    Map<MessageQueue, Long> cloneOffsetTable(String topic);

    /**
     * @param mq
     * @param offset
     * @param isOneway
     */
    void updateConsumeOffsetToBroker(MessageQueue mq, long offset, boolean isOneway) throws RemotingException,
        MQBrokerException, InterruptedException, MQClientException;
}
package org.apache.rocketmq.client.consumer.store;

import java.util.concurrent.ConcurrentHashMap;
import java.util.concurrent.ConcurrentMap;
import java.util.concurrent.atomic.AtomicLong;
import org.apache.rocketmq.common.message.MessageQueue;
import org.apache.rocketmq.remoting.protocol.RemotingSerializable;

/**
 * Wrapper class for offset serialization
 */
public class OffsetSerializeWrapper extends RemotingSerializable {
    private ConcurrentMap<MessageQueue, AtomicLong> offsetTable =
        new ConcurrentHashMap<MessageQueue, AtomicLong>();

    public ConcurrentMap<MessageQueue, AtomicLong> getOffsetTable() {
        return offsetTable;
    }

    public void setOffsetTable(ConcurrentMap<MessageQueue, AtomicLong> offsetTable) {
        this.offsetTable = offsetTable;
    }
}

~~~

#### 4. bash

~~~
cd client; sed -n 140,270p src/main/java/org/apache/rocketmq/client/impl/consumer/RebalancePushImpl.java; grep -rnE "\.(persist|persistAll|removeOffset)\(" src/main src/test ; grep -n -A22 "removeProcessQueue\b" src/main/java/org/apache/rocketmq/client/impl/consumer/RebalanceImpl.java; git log --oneline -8 -- src/main/java/org/apache/rocketmq/client/consumer/store src/test/java/org/apache/rocketmq/client/consumer/store
~~~

**Result 4**

~~~
exit code 0, 0.3s
    @Deprecated
    @Override
    public long computePullFromWhere(MessageQueue mq) {
        long result = -1L;
        try {
            result = computePullFromWhereWithException(mq);
        } catch (MQClientException e) {
            log.warn("Compute consume offset exception, mq={}", mq);
        }
        return result;
    }

    @Override
    public long computePullFromWhereWithException(MessageQueue mq) throws MQClientException {
        long result = -1;
        final ConsumeFromWhere consumeFromWhere = this.defaultMQPushConsumerImpl.getDefaultMQPushConsumer().getConsumeFromWhere();
        final OffsetStore offsetStore = this.defaultMQPushConsumerImpl.getOffsetStore();
        switch (consumeFromWhere) {
            case CONSUME_FROM_LAST_OFFSET_AND_FROM_MIN_WHEN_BOOT_FIRST:
            case CONSUME_FROM_MIN_OFFSET:
            case CONSUME_FROM_MAX_OFFSET:
            case CONSUME_FROM_LAST_OFFSET: {
                long lastOffset = offsetStore.readOffset(mq, ReadOffsetType.READ_FROM_STORE);
                if (lastOffset >= 0) {
                    result = lastOffset;
                }
                // First start,no offset
                else if (-1 == lastOffset) {
                    if (mq.getTopic().startsWith(MixAll.RETRY_GROUP_TOPIC_PREFIX)) {
                        result = 0L;
                    } else {
                        try {
                            result = this.mQClientFactory.getMQAdminImpl().maxOffset(mq);
                        } catch (MQClientException e) {
                            log.warn("Compute consume offset from last offset exception, mq={}, exception={}", mq, e);
                            throw e;
                        }
                    }
                } else {
                    result = -1;
                }
                break;
            }
            case CONSUME_FROM_FIRST_OFFSET: {
                long lastOffset = offsetStore.readOffset(mq, ReadOffsetType.READ_FROM_STORE);
                if (lastOffset >= 0) {
                    result = lastOffset;
                } else if (-1 == lastOffset) {
                    result = 0L;
                } else {
                    result = -1;
                }
                break;
            }
            case CONSUME_FROM_TIMESTAMP: {
                long lastOffset = offsetStore.readOffset(mq, ReadOffsetType.READ_FROM_STORE);
                if (lastOffset >= 0) {
                    result = lastOffset;
                } else if (-1 == lastOffset) {
                    if (mq.getTopic().startsWith(MixAll.RETRY_GROUP_TOPIC_PREFIX)) {
                        try {
                            result = this.mQClientFactory.getMQAdminImpl().maxOffset(mq);
                        } catch (MQClientException e) {
                            log.warn("Compute consume offset from last offset exception, mq={}, exception={}", mq, e);
                            throw e;
                        }
                    } else {
                        try {
                            long timestamp = UtilAll.parseDate(this.defaultMQPushConsumerImpl.getDefaultMQPushConsumer().getConsumeTimestamp(),
                                UtilAll.YYYYMMDDHHMMSS).getTime();
                            result = this.mQClientFactory.getMQAdminImpl().searchOffset(mq, timestamp);
                        } catch (MQClientException e) {
                            log.warn("Compute consume offset from last offset exception, mq={}, exception={}", mq, e);
                            throw e;
                        }
                    }
                } else {
                    result = -1;
                }
                break;
            }

            default:
                break;
        }

        return result;
    }

    @Override
    public void dispatchPullRequest(List<PullRequest> pullRequestList) {
        for (PullRequest pullRequest : pullRequestList) {
            this.defaultMQPushConsumerImpl.executePullRequestImmediately(pullRequest);
            log.info("doRebalance, {}, add a new pull request {}", consumerGroup, pullRequest);
        }
    }
}
src/main/java/org/apache/rocketmq/client/impl/consumer/RebalancePullImpl.java:57:        this.defaultMQPullConsumerImpl.getOffsetStore().persist(mq);
src/main/java/org/apache/rocketmq/client/impl/consumer/RebalancePullImpl.java:58:        this.defaultMQPullConsumerImpl.getOffsetStore().removeOffset(mq);
src/main/java/org/apache/rocketmq/client/impl/consumer/RebalancePullImpl.java:69:        this.defaultMQPullConsumerImpl.getOffsetStore().removeOffset(mq);
src/main/java/org/apache/rocketmq/client/impl/consumer/DefaultMQPushConsumerImpl.java:385:                                        DefaultMQPushConsumerImpl.this.offsetStore.persist(pullRequest.getMessageQueue());
src/main/java/org/apache/rocketmq/client/impl/consumer/DefaultMQPushConsumerImpl.java:1029:            this.offsetStore.persistAll(mqs);
src/main/java/org/apache/rocketmq/client/impl/consumer/DefaultLitePullConsumerImpl.java:739:            this.offsetStore.persistAll(messageQueues.keySet());
src/main/java/org/apache/rocketmq/client/impl/consumer/DefaultLitePullConsumerImpl.java:761:            this.offsetStore.persistAll(messageQueues);
src/main/java/org/apache/rocketmq/client/impl/consumer/DefaultLitePullConsumerImpl.java:1128:            this.offsetStore.persistAll(mqs);
src/main/java/org/apache/rocketmq/client/impl/consumer/DefaultMQPullConsumerImpl.java:396:            this.offsetStore.persistAll(mqs);
src/main/java/org/apache/rocketmq/client/impl/consumer/RebalanceLitePullImpl.java:62:        this.litePullConsumerImpl.getOffsetStore().persist(mq);
src/main/java/org/apache/rocketmq/client/impl/consumer/RebalanceLitePullImpl.java:63:        this.litePullConsumerImpl.getOffsetStore().removeOffset(mq);
src/main/java/org/apache/rocketmq/client/impl/consumer/RebalanceLitePullImpl.java:74:        this.litePullConsumerImpl.getOffsetStore().removeOffset(mq);
src/main/java/org/apache/rocketmq/client/impl/consumer/RebalancePushImpl.java:86:        this.defaultMQPushConsumerImpl.getOffsetStore().persist(mq);
src/main/java/org/apache/rocketmq/client/impl/consumer/RebalancePushImpl.java:87:        this.defaultMQPushConsumerImpl.getOffsetStore().removeOffset(mq);
src/main/java/org/apache/rocketmq/client/impl/consumer/RebalancePushImpl.java:137:        this.defaultMQPushConsumerImpl.getOffsetStore().removeOffset(mq);
src/main/java/org/apache/rocketmq/client/consumer/DefaultMQPullConsumer.java:457:        this.getOffsetStore().persist(queueWithNamespace(mq));
src/main/java/org/apache/rocketmq/client/MQHelper.java:78:                consumer.getDefaultMQPullConsumerImpl().getOffsetStore().persistAll(mqs);
src/test/java/org/apache/rocketmq/client/consumer/store/RemoteBrokerOffsetStoreTest.java:112:        offsetStore.persist(messageQueue);
src/test/java/org/apache/rocketmq/client/consumer/store/RemoteBrokerOffsetStoreTest.java:116:        offsetStore.persist(messageQueue);
src/test/java/org/apache/rocketmq/client/consumer/store/RemoteBrokerOffsetStoreTest.java:120:        offsetStore.persist(messageQueue);
src/test/java/org/apache/rocketmq/client/consumer/store/RemoteBrokerOffsetStoreTest.java:124:        offsetStore.persistAll(new HashSet<MessageQueue>(Collections.singletonList(messageQueue)));
src/test/java/org/apache/rocketmq/client/consumer/store/RemoteBrokerOffsetStoreTest.java:136:        offsetStore.removeOffset(messageQueue);
src/test/java/org/apache/rocketmq/client/consumer/store/LocalFileOffsetStoreTest.java:74:        offsetStore.persistAll(new HashSet<MessageQueue>(Collections.singletonList(messageQueue)));
434:    public void removeProcessQueue(final MessageQueue mq) {
435-        ProcessQueue prev = this.processQueueTable.remove(mq);
436-        if (prev != null) {
437-            boolean droped = prev.isDropped();
438-            prev.setDropped(true);
439-            this.removeUnnecessaryMessageQueue(mq, prev);
440-            log.info("Fix Offset, {}, remove unnecessary mq, {} Droped: {}", consumerGroup, mq, droped);
441-        }
442-    }
443-
444-    public ConcurrentMap<MessageQueue, ProcessQueue> getProcessQueueTable() {
445-        return processQueueTable;
446-    }
447-
448-    public ConcurrentMap<String, Set<MessageQueue>> getTopicSubscribeInfoTable() {
449-        return topicSubscribeInfoTable;
450-    }
451-
452-    public String getConsumerGroup() {
453-        return consumerGroup;
454-    }
455-
456-    public void setConsumerGroup(String consumerGroup) {
2371a2923 [ISSUE #3905] Support bname in protocol for 4.9.x client (#5161)
455ac6d5a [ISSUE #4327] Init collection size (#4214)
1e314f410 [ISSUE #3593] entrySet() replace keySet() (#3595)
e2a4b3778 fix(client): fetch and commit offset use master broker firstly
e23f58605 [ISSUE#2233] Enhancement MQBrokerException include broker information(such as broker ip) for troubleshooting
4a4a464b2 Polish lite pull consumer and fix bug (#1402)
83098eb60 Polish lite pull consumer (#1349)
46f91479d [ROCKETMQ-359] Replace slf4j api used in RocketMQ with InternalLogger (#221)

~~~

#### 5. bash

~~~
cd client; sed -n 17,200p src/test/java/org/apache/rocketmq/client/consumer/store/RemoteBrokerOffsetStoreTest.java; grep -n -A45 "public static.*string2File\b\|public static.*string2FileNotSafe\|public static String file2String(final" ../common/src/main/java/org/apache/rocketmq/common/MixAll.java; git diff | head -40
~~~

**Result 5**

~~~
exit code 0, 0.3s
package org.apache.rocketmq.client.consumer.store;

import java.util.Collections;
import java.util.HashSet;
import org.apache.rocketmq.client.ClientConfig;
import org.apache.rocketmq.client.exception.MQBrokerException;
import org.apache.rocketmq.client.impl.FindBrokerResult;
import org.apache.rocketmq.client.impl.MQClientAPIImpl;
import org.apache.rocketmq.client.impl.factory.MQClientInstance;
import org.apache.rocketmq.common.MixAll;
import org.apache.rocketmq.common.message.MessageQueue;
import org.apache.rocketmq.common.protocol.header.QueryConsumerOffsetRequestHeader;
import org.apache.rocketmq.common.protocol.header.UpdateConsumerOffsetRequestHeader;
import org.apache.rocketmq.remoting.exception.RemotingException;
import org.junit.Before;
import org.junit.Test;
import org.junit.runner.RunWith;
import org.mockito.Mock;
import org.mockito.invocation.InvocationOnMock;
import org.mockito.junit.MockitoJUnitRunner;
import org.mockito.stubbing.Answer;

import static org.assertj.core.api.Assertions.assertThat;
import static org.mockito.ArgumentMatchers.any;
import static org.mockito.ArgumentMatchers.anyLong;
import static org.mockito.ArgumentMatchers.anyString;
import static org.mockito.Mockito.doAnswer;
import static org.mockito.Mockito.doThrow;
import static org.mockito.Mockito.when;

@RunWith(MockitoJUnitRunner.class)
public class RemoteBrokerOffsetStoreTest {
    @Mock
    private MQClientInstance mQClientFactory;
    @Mock
    private MQClientAPIImpl mqClientAPI;
    private String group = "FooBarGroup";
    private String topic = "FooBar";
    private String brokerName = "DefaultBrokerName";

    @Before
    public void init() {
        System.setProperty("rocketmq.client.localOffsetStoreDir", System.getProperty("java.io.tmpdir") + ".rocketmq_offsets");
        String clientId = new ClientConfig().buildMQClientId() + "#TestNamespace" + System.currentTimeMillis();
        when(mQClientFactory.getClientId()).thenReturn(clientId);
        when(mQClientFactory.findBrokerAddressInSubscribe(brokerName, MixAll.MASTER_ID, false)).thenReturn(new FindBrokerResult("127.0.0.1", false));
        when(mQClientFactory.getMQClientAPIImpl()).thenReturn(mqClientAPI);
    }

    @Test
    public void testUpdateOffset() throws Exception {
        OffsetStore offsetStore = new RemoteBrokerOffsetStore(mQClientFactory, group);
        MessageQueue messageQueue = new MessageQueue(topic, brokerName, 1);

        offsetStore.updateOffset(messageQueue, 1024, false);
        assertThat(offsetStore.readOffset(messageQueue, ReadOffsetType.READ_FROM_MEMORY)).isEqualTo(1024);

        offsetStore.updateOffset(messageQueue, 1023, false);
        assertThat(offsetStore.readOffset(messageQueue, ReadOffsetType.READ_FROM_MEMORY)).isEqualTo(1023);

        offsetStore.updateOffset(messageQueue, 1022, true);
        assertThat(offsetStore.readOffset(messageQueue, ReadOffsetType.READ_FROM_MEMORY)).isEqualTo(1023);
    }

    @Test
    public void testReadOffset_WithException() throws Exception {
        OffsetStore offsetStore = new RemoteBrokerOffsetStore(mQClientFactory, group);
        MessageQueue messageQueue = new MessageQueue(topic, brokerName, 2);

        offsetStore.updateOffset(messageQueue, 1024, false);

        doThrow(new MQBrokerException(-1, "", null))
            .when(mqClientAPI).queryConsumerOffset(anyString(), any(QueryConsumerOffsetRequestHeader.class), anyLong());
        assertThat(offsetStore.readOffset(messageQueue, ReadOffsetType.READ_FROM_STORE)).isEqualTo(-1);

        doThrow(new RemotingException("", null))
            .when(mqClientAPI).queryConsumerOffset(anyString(), any(QueryConsumerOffsetRequestHeader.class), anyLong());
        assertThat(offsetStore.readOffset(messageQueue, ReadOffsetType.READ_FROM_STORE)).isEqualTo(-2);
    }

    @Test
    public void testReadOffset_Success() throws Exception {
        OffsetStore offsetStore = new RemoteBrokerOffsetStore(mQClientFactory, group);
        final MessageQueue messageQueue = new MessageQueue(topic, brokerName, 3);

        doAnswer(new Answer() {
            @Override
            public Object answer(InvocationOnMock mock) throws Throwable {
                UpdateConsumerOffsetRequestHeader updateRequestHeader = mock.getArgument(1);
                when(mqClientAPI.queryConsumerOffset(anyString(), any(QueryConsumerOffsetRequestHeader.class), anyLong())).thenReturn(updateRequestHeader.getCommitOffset());
                return null;
            }
        }).when(mqClientAPI).updateConsumerOffsetOneway(any(String.class), any(UpdateConsumerOffsetRequestHeader.class), any(Long.class));

        offsetStore.updateOffset(messageQueue, 1024, false);
        offsetStore.persist(messageQueue);
        assertThat(offsetStore.readOffset(messageQueue, ReadOffsetType.READ_FROM_STORE)).isEqualTo(1024);

        offsetStore.updateOffset(messageQueue, 1023, false);
        offsetStore.persist(messageQueue);
        assertThat(offsetStore.readOffset(messageQueue, ReadOffsetType.READ_FROM_STORE)).isEqualTo(1023);

        offsetStore.updateOffset(messageQueue, 1022, true);
        offsetStore.persist(messageQueue);
        assertThat(offsetStore.readOffset(messageQueue, ReadOffsetType.READ_FROM_STORE)).isEqualTo(1023);

        offsetStore.updateOffset(messageQueue, 1025, false);
        offsetStore.persistAll(new HashSet<MessageQueue>(Collections.singletonList(messageQueue)));
        assertThat(offsetStore.readOffset(messageQueue, ReadOffsetType.READ_FROM_STORE)).isEqualTo(1025);
    }

    @Test
    public void testRemoveOffset() throws Exception {
        OffsetStore offsetStore = new RemoteBrokerOffsetStore(mQClientFactory, group);
        final MessageQueue messageQueue = new MessageQueue(topic, brokerName, 4);

        offsetStore.updateOffset(messageQueue, 1024, false);
        assertThat(offsetStore.readOffset(messageQueue, ReadOffsetType.READ_FROM_MEMORY)).isEqualTo(1024);

        offsetStore.removeOffset(messageQueue);
        assertThat(offsetStore.readOffset(messageQueue, ReadOffsetType.READ_FROM_MEMORY)).isEqualTo(-1);
    }
}146:    public static void string2File(final String str, final String fileName) throws IOException {
147-
148-        String tmpFile = fileName + ".tmp";
149-        string2FileNotSafe(str, tmpFile);
150-
151-        String bakFile = fileName + ".bak";
152-        String prevContent = file2String(fileName);
153-        if (prevContent != null) {
154-            string2FileNotSafe(prevContent, bakFile);
155-        }
156-
157-        File file = new File(fileName);
158-        file.delete();
159-
160-        file = new File(tmpFile);
161-        file.renameTo(new File(fileName));
162-    }
163-
164:    public static void string2FileNotSafe(final String str, final String fileName) throws IOException {
165-        File file = new File(fileName);
166-        File fileParent = file.getParentFile();
167-        if (fileParent != null) {
168-            fileParent.mkdirs();
169-        }
170-        FileWriter fileWriter = null;
171-
172-        try {
173-            fileWriter = new FileWriter(file);
174-            fileWriter.write(str);
175-        } catch (IOException e) {
176-            throw e;
177-        } finally {
178-            if (fileWriter != null) {
179-                fileWriter.close();
180-            }
181-        }
182-    }
183-
184:    public static String file2String(final String fileName) throws IOException {
185-        File file = new File(fileName);
186-        return file2String(file);
187-    }
188-
189:    public static String file2String(final File file) throws IOException {
190-        if (file.exists()) {
191-            byte[] data = new byte[(int) file.length()];
192-            boolean result;
193-
194-            FileInputStream inputStream = null;
195-            try {
196-                inputStream = new FileInputStream(file);
197-                int len = inputStream.read(data);
198-                result = len == data.length;
199-            } finally {
200-                if (inputStream != null) {
201-                    inputStream.close();
202-                }
203-            }
204-
205-            if (result) {
206-                return new String(data);
207-            }
208-        }
209-        return null;
210-    }
211-
212:    public static String file2String(final URL url) {
213-        InputStream in = null;
214-        try {
215-            URLConnection urlConnection = url.openConnection();
216-            urlConnection.setUseCaches(false);
217-            in = urlConnection.getInputStream();
218-            int len = in.available();
219-            byte[] data = new byte[len];
220-            in.read(data, 0, len);
221-            return new String(data, StandardCharsets.UTF_8);
222-        } catch (Exception ignored) {
223-        } finally {
224-            if (null != in) {
225-                try {
226-                    in.close();
227-                } catch (IOException ignored) {
228-                }
229-            }
230-        }
231-
232-        return null;
233-    }
234-
235-    public static void printObjectProperties(final InternalLogger logger, final Object object) {
236-        printObjectProperties(logger, object, false);
237-    }
238-
239-    public static void printObjectProperties(final InternalLogger logger, final Object object,
240-        final boolean onlyImportantField) {
241-        Field[] fields = object.getClass().getDeclaredFields();
242-        for (Field field : fields) {
243-            if (!Modifier.isStatic(field.getModifiers())) {
244-                String name = field.getName();
245-                if (!name.startsWith("this")) {
246-                    if (onlyImportantField) {
247-                        Annotation annotation = field.getAnnotation(ImportantField.class);
248-                        if (null == annotation) {
249-                            continue;
250-                        }
251-                    }
252-
253-                    Object value = null;
254-                    try {
255-                        field.setAccessible(true);
256-                        value = field.get(object);
257-                        if (null == value) {
diff --git a/pom.xml b/pom.xml
index b99cbc605..c3f174fb8 100644
--- a/pom.xml
+++ b/pom.xml
@@ -355,7 +355,7 @@
                     <forkCount>1</forkCount>
                     <reuseForks>true</reuseForks>
                     <excludes>
-                        <exclude>**/IT*.java</exclude>
+<exclude>**/IT*.java</exclude><exclude>%regex[.*MixCommitlogTest.*]</exclude>
                     </excludes>
                 </configuration>
             </plugin>

~~~

#### 6. bash

~~~
cd client; grep -n -B3 -A25 "removeOffset\|persist" src/main/java/org/apache/rocketmq/client/impl/consumer/RebalancePullImpl.java src/main/java/org/apache/rocketmq/client/impl/consumer/RebalanceLitePullImpl.java; sed -n 930,985p src/main/java/org/apache/rocketmq/client/impl/consumer/DefaultLitePullConsumerImpl.java; grep -n -A60 "void resetOffset" src/main/java/org/apache/rocketmq/client/impl/factory/MQClientInstance.java
~~~

**Result 6**

~~~
exit code 0, 0.3s
src/main/java/org/apache/rocketmq/client/impl/consumer/RebalancePullImpl.java-54-
src/main/java/org/apache/rocketmq/client/impl/consumer/RebalancePullImpl.java-55-    @Override
src/main/java/org/apache/rocketmq/client/impl/consumer/RebalancePullImpl.java-56-    public boolean removeUnnecessaryMessageQueue(MessageQueue mq, ProcessQueue pq) {
src/main/java/org/apache/rocketmq/client/impl/consumer/RebalancePullImpl.java:57:        this.defaultMQPullConsumerImpl.getOffsetStore().persist(mq);
src/main/java/org/apache/rocketmq/client/impl/consumer/RebalancePullImpl.java:58:        this.defaultMQPullConsumerImpl.getOffsetStore().removeOffset(mq);
src/main/java/org/apache/rocketmq/client/impl/consumer/RebalancePullImpl.java-59-        return true;
src/main/java/org/apache/rocketmq/client/impl/consumer/RebalancePullImpl.java-60-    }
src/main/java/org/apache/rocketmq/client/impl/consumer/RebalancePullImpl.java-61-
src/main/java/org/apache/rocketmq/client/impl/consumer/RebalancePullImpl.java-62-    @Override
src/main/java/org/apache/rocketmq/client/impl/consumer/RebalancePullImpl.java-63-    public ConsumeType consumeType() {
src/main/java/org/apache/rocketmq/client/impl/consumer/RebalancePullImpl.java-64-        return ConsumeType.CONSUME_ACTIVELY;
src/main/java/org/apache/rocketmq/client/impl/consumer/RebalancePullImpl.java-65-    }
src/main/java/org/apache/rocketmq/client/impl/consumer/RebalancePullImpl.java-66-
src/main/java/org/apache/rocketmq/client/impl/consumer/RebalancePullImpl.java-67-    @Override
src/main/java/org/apache/rocketmq/client/impl/consumer/RebalancePullImpl.java-68-    public void removeDirtyOffset(final MessageQueue mq) {
src/main/java/org/apache/rocketmq/client/impl/consumer/RebalancePullImpl.java:69:        this.defaultMQPullConsumerImpl.getOffsetStore().removeOffset(mq);
src/main/java/org/apache/rocketmq/client/impl/consumer/RebalancePullImpl.java-70-    }
src/main/java/org/apache/rocketmq/client/impl/consumer/RebalancePullImpl.java-71-
src/main/java/org/apache/rocketmq/client/impl/consumer/RebalancePullImpl.java-72-    @Deprecated
src/main/java/org/apache/rocketmq/client/impl/consumer/RebalancePullImpl.java-73-    @Override
src/main/java/org/apache/rocketmq/client/impl/consumer/RebalancePullImpl.java-74-    public long computePullFromWhere(MessageQueue mq) {
src/main/java/org/apache/rocketmq/client/impl/consumer/RebalancePullImpl.java-75-        return 0;
src/main/java/org/apache/rocketmq/client/impl/consumer/RebalancePullImpl.java-76-    }
src/main/java/org/apache/rocketmq/client/impl/consumer/RebalancePullImpl.java-77-
src/main/java/org/apache/rocketmq/client/impl/consumer/RebalancePullImpl.java-78-    @Override
src/main/java/org/apache/rocketmq/client/impl/consumer/RebalancePullImpl.java-79-    public long computePullFromWhereWithException(MessageQueue mq) throws MQClientException {
src/main/java/org/apache/rocketmq/client/impl/consumer/RebalancePullImpl.java-80-        return 0;
src/main/java/org/apache/rocketmq/client/impl/consumer/RebalancePullImpl.java-81-    }
src/main/java/org/apache/rocketmq/client/impl/consumer/RebalancePullImpl.java-82-
src/main/java/org/apache/rocketmq/client/impl/consumer/RebalancePullImpl.java-83-    @Override
src/main/java/org/apache/rocketmq/client/impl/consumer/RebalancePullImpl.java-84-    public void dispatchPullRequest(List<PullRequest> pullRequestList) {
src/main/java/org/apache/rocketmq/client/impl/consumer/RebalancePullImpl.java-85-    }
src/main/java/org/apache/rocketmq/client/impl/consumer/RebalancePullImpl.java-86-}
--
src/main/java/org/apache/rocketmq/client/impl/consumer/RebalanceLitePullImpl.java-59-
src/main/java/org/apache/rocketmq/client/impl/consumer/RebalanceLitePullImpl.java-60-    @Override
src/main/java/org/apache/rocketmq/client/impl/consumer/RebalanceLitePullImpl.java-61-    public boolean removeUnnecessaryMessageQueue(MessageQueue mq, ProcessQueue pq) {
src/main/java/org/apache/rocketmq/client/impl/consumer/RebalanceLitePullImpl.java:62:        this.litePullConsumerImpl.getOffsetStore().persist(mq);
src/main/java/org/apache/rocketmq/client/impl/consumer/RebalanceLitePullImpl.java:63:        this.litePullConsumerImpl.getOffsetStore().removeOffset(mq);
src/main/java/org/apache/rocketmq/client/impl/consumer/RebalanceLitePullImpl.java-64-        return true;
src/main/java/org/apache/rocketmq/client/impl/consumer/RebalanceLitePullImpl.java-65-    }
src/main/java/org/apache/rocketmq/client/impl/consumer/RebalanceLitePullImpl.java-66-
src/main/java/org/apache/rocketmq/client/impl/consumer/RebalanceLitePullImpl.java-67-    @Override
src/main/java/org/apache/rocketmq/client/impl/consumer/RebalanceLitePullImpl.java-68-    public ConsumeType consumeType() {
src/main/java/org/apache/rocketmq/client/impl/consumer/RebalanceLitePullImpl.java-69-        return ConsumeType.CONSUME_ACTIVELY;
src/main/java/org/apache/rocketmq/client/impl/consumer/RebalanceLitePullImpl.java-70-    }
src/main/java/org/apache/rocketmq/client/impl/consumer/RebalanceLitePullImpl.java-71-
src/main/java/org/apache/rocketmq/client/impl/consumer/RebalanceLitePullImpl.java-72-    @Override
src/main/java/org/apache/rocketmq/client/impl/consumer/RebalanceLitePullImpl.java-73-    public void removeDirtyOffset(final MessageQueue mq) {
src/main/java/org/apache/rocketmq/client/impl/consumer/RebalanceLitePullImpl.java:74:        this.litePullConsumerImpl.getOffsetStore().removeOffset(mq);
src/main/java/org/apache/rocketmq/client/impl/consumer/RebalanceLitePullImpl.java-75-    }
src/main/java/org/apache/rocketmq/client/impl/consumer/RebalanceLitePullImpl.java-76-
src/main/java/org/apache/rocketmq/client/impl/consumer/RebalanceLitePullImpl.java-77-    @Deprecated
src/main/java/org/apache/rocketmq/client/impl/consumer/RebalanceLitePullImpl.java-78-    @Override
src/main/java/org/apache/rocketmq/client/impl/consumer/RebalanceLitePullImpl.java-79-    public long computePullFromWhere(MessageQueue mq) {
src/main/java/org/apache/rocketmq/client/impl/consumer/RebalanceLitePullImpl.java-80-        long result = -1L;
src/main/java/org/apache/rocketmq/client/impl/consumer/RebalanceLitePullImpl.java-81-        try {
src/main/java/org/apache/rocketmq/client/impl/consumer/RebalanceLitePullImpl.java-82-            result = computePullFromWhereWithException(mq);
src/main/java/org/apache/rocketmq/client/impl/consumer/RebalanceLitePullImpl.java-83-        } catch (MQClientException e) {
src/main/java/org/apache/rocketmq/client/impl/consumer/RebalanceLitePullImpl.java-84-            log.warn("Compute consume offset exception, mq={}", mq);
src/main/java/org/apache/rocketmq/client/impl/consumer/RebalanceLitePullImpl.java-85-        }
src/main/java/org/apache/rocketmq/client/impl/consumer/RebalanceLitePullImpl.java-86-        return result;
src/main/java/org/apache/rocketmq/client/impl/consumer/RebalanceLitePullImpl.java-87-    }
src/main/java/org/apache/rocketmq/client/impl/consumer/RebalanceLitePullImpl.java-88-
src/main/java/org/apache/rocketmq/client/impl/consumer/RebalanceLitePullImpl.java-89-    @Override
src/main/java/org/apache/rocketmq/client/impl/consumer/RebalanceLitePullImpl.java-90-    public long computePullFromWhereWithException(MessageQueue mq) throws MQClientException {
src/main/java/org/apache/rocketmq/client/impl/consumer/RebalanceLitePullImpl.java-91-        ConsumeFromWhere consumeFromWhere = litePullConsumerImpl.getDefaultLitePullConsumer().getConsumeFromWhere();
src/main/java/org/apache/rocketmq/client/impl/consumer/RebalanceLitePullImpl.java-92-        long result = -1;
src/main/java/org/apache/rocketmq/client/impl/consumer/RebalanceLitePullImpl.java-93-        switch (consumeFromWhere) {
src/main/java/org/apache/rocketmq/client/impl/consumer/RebalanceLitePullImpl.java-94-            case CONSUME_FROM_LAST_OFFSET: {
src/main/java/org/apache/rocketmq/client/impl/consumer/RebalanceLitePullImpl.java-95-                long lastOffset = litePullConsumerImpl.getOffsetStore().readOffset(mq, ReadOffsetType.MEMORY_FIRST_THEN_STORE);
src/main/java/org/apache/rocketmq/client/impl/consumer/RebalanceLitePullImpl.java-96-                if (lastOffset >= 0) {
src/main/java/org/apache/rocketmq/client/impl/consumer/RebalanceLitePullImpl.java-97-                    result = lastOffset;
src/main/java/org/apache/rocketmq/client/impl/consumer/RebalanceLitePullImpl.java-98-                } else if (-1 == lastOffset) {
src/main/java/org/apache/rocketmq/client/impl/consumer/RebalanceLitePullImpl.java-99-                    if (mq.getTopic().startsWith(MixAll.RETRY_GROUP_TOPIC_PREFIX)) { // First start, no offset
                if (this.isCancelled() || processQueue.isDropped()) {
                    return;
                }
                long pullDelayTimeMills = 0;
                try {
                    SubscriptionData subscriptionData;
                    String topic = this.messageQueue.getTopic();
                    if (subscriptionType == SubscriptionType.SUBSCRIBE) {
                        subscriptionData = rebalanceImpl.getSubscriptionInner().get(topic);
                    } else {
                        String subExpression4Assign = topicToSubExpression.get(topic);
                        subExpression4Assign = subExpression4Assign == null ? SubscriptionData.SUB_ALL : subExpression4Assign;
                        subscriptionData = FilterAPI.buildSubscriptionData(topic, subExpression4Assign);
                    }

                    PullResult pullResult = pull(messageQueue, subscriptionData, offset, defaultLitePullConsumer.getPullBatchSize());
                    if (this.isCancelled() || processQueue.isDropped()) {
                        return;
                    }
                    switch (pullResult.getPullStatus()) {
                        case FOUND:
                            final Object objLock = messageQueueLock.fetchLockObject(messageQueue);
                            synchronized (objLock) {
                                if (pullResult.getMsgFoundList() != null && !pullResult.getMsgFoundList().isEmpty() && assignedMessageQueue.getSeekOffset(messageQueue) == -1) {
                                    processQueue.putMessage(pullResult.getMsgFoundList());
                                    submitConsumeRequest(new ConsumeRequest(pullResult.getMsgFoundList(), messageQueue, processQueue));
                                }
                            }
                            break;
                        case OFFSET_ILLEGAL:
                            log.warn("The pull request offset illegal, {}", pullResult.toString());
                            break;
                        default:
                            break;
                    }
                    updatePullOffset(messageQueue, pullResult.getNextBeginOffset(), processQueue);
                } catch (InterruptedException interruptedException) {
                    log.warn("Polling thread was interrupted.", interruptedException);
                } catch (Throwable e) {
                    if (e instanceof MQBrokerException && ((MQBrokerException) e).getResponseCode() == ResponseCode.FLOW_CONTROL) {
                        pullDelayTimeMills = PULL_TIME_DELAY_MILLS_WHEN_BROKER_FLOW_CONTROL;
                    } else {
                        pullDelayTimeMills = pullTimeDelayMillsWhenException;
                    }
                    log.error("An error occurred in pull message process.", e);
                }

                if (!this.isCancelled()) {
                    scheduledThreadPoolExecutor.schedule(this, pullDelayTimeMills, TimeUnit.MILLISECONDS);
                } else {
                    log.warn("The Pull Task is cancelled after doPullTask, {}", messageQueue);
                }
            }
        }

        public boolean isCancelled() {
1061:    public synchronized void resetOffset(String topic, String group, Map<MessageQueue, Long> offsetTable) {
1062-        DefaultMQPushConsumerImpl consumer = null;
1063-        try {
1064-            MQConsumerInner impl = this.consumerTable.get(group);
1065-            if (impl != null && impl instanceof DefaultMQPushConsumerImpl) {
1066-                consumer = (DefaultMQPushConsumerImpl) impl;
1067-            } else {
1068-                log.info("[reset-offset] consumer dose not exist. group={}", group);
1069-                return;
1070-            }
1071-            consumer.suspend();
1072-
1073-            ConcurrentMap<MessageQueue, ProcessQueue> processQueueTable = consumer.getRebalanceImpl().getProcessQueueTable();
1074-            for (Map.Entry<MessageQueue, ProcessQueue> entry : processQueueTable.entrySet()) {
1075-                MessageQueue mq = entry.getKey();
1076-                if (topic.equals(mq.getTopic()) && offsetTable.containsKey(mq)) {
1077-                    ProcessQueue pq = entry.getValue();
1078-                    pq.setDropped(true);
1079-                    pq.clear();
1080-                }
1081-            }
1082-
1083-            try {
1084-                TimeUnit.SECONDS.sleep(10);
1085-            } catch (InterruptedException e) {
1086-            }
1087-
1088-            Iterator<MessageQueue> iterator = processQueueTable.keySet().iterator();
1089-            while (iterator.hasNext()) {
1090-                MessageQueue mq = iterator.next();
1091-                Long offset = offsetTable.get(mq);
1092-                if (topic.equals(mq.getTopic()) && offset != null) {
1093-                    try {
1094-                        consumer.updateConsumeOffset(mq, offset);
1095-                        consumer.getRebalanceImpl().removeUnnecessaryMessageQueue(mq, processQueueTable.get(mq));
1096-                        iterator.remove();
1097-                    } catch (Exception e) {
1098-                        log.warn("reset offset failed. group={}, {}", group, mq, e);
1099-                    }
1100-                }
1101-            }
1102-        } finally {
1103-            if (consumer != null) {
1104-                consumer.resume();
1105-            }
1106-        }
1107-    }
1108-
1109-    public Map<MessageQueue, Long> getConsumerStatus(String topic, String group) {
1110-        MQConsumerInner impl = this.consumerTable.get(group);
1111-        if (impl != null && impl instanceof DefaultMQPushConsumerImpl) {
1112-            DefaultMQPushConsumerImpl consumer = (DefaultMQPushConsumerImpl) impl;
1113-            return consumer.getOffsetStore().cloneOffsetTable(topic);
1114-        } else if (impl != null && impl instanceof DefaultMQPullConsumerImpl) {
1115-            DefaultMQPullConsumerImpl consumer = (DefaultMQPullConsumerImpl) impl;
1116-            return consumer.getOffsetStore().cloneOffsetTable(topic);
1117-        } else {
1118-            return Collections.EMPTY_MAP;
1119-        }
1120-    }
1121-

~~~

**Solver note**

~~~
The empty `persist` and `removeOffset` in LocalFileOffsetStore are the cause, and `persistAll` would erase the corrected offset at the next rebalance even once `persist` works. I'm writing the tests first.


~~~

#### 7. bash

~~~
cd client; sed -n 17,125p src/test/java/org/apache/rocketmq/client/impl/consumer/RebalancePushImplTest.java; grep -n -A75 "private boolean updateProcessQueueTableInRebalance" src/main/java/org/apache/rocketmq/client/impl/consumer/RebalanceImpl.java; tail -c 20 src/test/java/org/apache/rocketmq/client/consumer/store/LocalFileOffsetStoreTest.java | od -c
~~~

**Result 7**

~~~
exit code 0, 0.4s
package org.apache.rocketmq.client.impl.consumer;

import java.util.Collections;
import java.util.HashSet;
import java.util.Set;

import org.apache.rocketmq.client.consumer.DefaultMQPushConsumer;
import org.apache.rocketmq.client.consumer.rebalance.AllocateMessageQueueAveragely;
import org.apache.rocketmq.client.consumer.store.OffsetStore;
import org.apache.rocketmq.client.consumer.store.ReadOffsetType;
import org.apache.rocketmq.client.exception.MQClientException;
import org.apache.rocketmq.client.impl.MQAdminImpl;
import org.apache.rocketmq.client.impl.factory.MQClientInstance;
import org.apache.rocketmq.common.MixAll;
import org.apache.rocketmq.common.consumer.ConsumeFromWhere;
import org.apache.rocketmq.common.message.MessageQueue;
import org.apache.rocketmq.common.protocol.heartbeat.MessageModel;
import org.apache.rocketmq.common.protocol.heartbeat.SubscriptionData;
import org.junit.Test;
import org.junit.runner.RunWith;
import org.mockito.Mock;
import org.mockito.Spy;
import org.mockito.invocation.InvocationOnMock;
import org.mockito.junit.MockitoJUnitRunner;
import org.mockito.stubbing.Answer;

import static org.assertj.core.api.Assertions.assertThat;
import static org.junit.Assert.assertEquals;
import static org.mockito.ArgumentMatchers.any;
import static org.mockito.ArgumentMatchers.anyLong;
import static org.mockito.ArgumentMatchers.anyString;
import static org.mockito.Mockito.doAnswer;
import static org.mockito.Mockito.mock;
import static org.mockito.Mockito.when;

@RunWith(MockitoJUnitRunner.class)
public class RebalancePushImplTest {
    @Spy
    private DefaultMQPushConsumerImpl defaultMQPushConsumer = new DefaultMQPushConsumerImpl(new DefaultMQPushConsumer("RebalancePushImplTest"), null);
    @Mock
    private MQClientInstance mqClientInstance;
    private OffsetStore offsetStore = mock(OffsetStore.class);
    private String consumerGroup = "CID_RebalancePushImplTest";
    private String topic = "TopicA";
    private MessageQueue mq = new MessageQueue("topic1", "broker1", 0);
    private MessageQueue retryMq = new MessageQueue(MixAll.RETRY_GROUP_TOPIC_PREFIX + "group", "broker1", 0);
    private DefaultMQPushConsumerImpl consumerImpl = mock(DefaultMQPushConsumerImpl.class);
    private RebalancePushImpl rebalanceImpl = new RebalancePushImpl(consumerImpl);
    private DefaultMQPushConsumer consumer = new DefaultMQPushConsumer();
    private MQClientInstance client = mock(MQClientInstance.class);
    private MQAdminImpl admin = mock(MQAdminImpl.class);

    public RebalancePushImplTest() {
        when(consumerImpl.getDefaultMQPushConsumer()).thenReturn(consumer);
        when(consumerImpl.getOffsetStore()).thenReturn(offsetStore);
        rebalanceImpl.setmQClientFactory(client);
        when(client.getMQAdminImpl()).thenReturn(admin);
    }

    @Test
    public void testMessageQueueChanged_CountThreshold() {
        RebalancePushImpl rebalancePush = new RebalancePushImpl(consumerGroup, MessageModel.CLUSTERING,
            new AllocateMessageQueueAveragely(), mqClientInstance, defaultMQPushConsumer);
        init(rebalancePush);

        // Just set pullThresholdForQueue
        defaultMQPushConsumer.getDefaultMQPushConsumer().setPullThresholdForQueue(1024);
        Set<MessageQueue> allocateResultSet = new HashSet<MessageQueue>();
        allocateResultSet.add(new MessageQueue(topic, "BrokerA", 0));
        allocateResultSet.add(new MessageQueue(topic, "BrokerA", 1));
        doRebalanceForcibly(rebalancePush, allocateResultSet);
        assertThat(defaultMQPushConsumer.getDefaultMQPushConsumer().getPullThresholdForQueue()).isEqualTo(1024);

        // Set pullThresholdForTopic
        defaultMQPushConsumer.getDefaultMQPushConsumer().setPullThresholdForTopic(1024);
        doRebalanceForcibly(rebalancePush, allocateResultSet);
        assertThat(defaultMQPushConsumer.getDefaultMQPushConsumer().getPullThresholdForQueue()).isEqualTo(512);

        // Change message queue allocate result
        allocateResultSet.add(new MessageQueue(topic, "BrokerA", 2));
        doRebalanceForcibly(rebalancePush, allocateResultSet);
        assertThat(defaultMQPushConsumer.getDefaultMQPushConsumer().getPullThresholdForQueue()).isEqualTo(341);
    }

    private void doRebalanceForcibly(RebalancePushImpl rebalancePush, Set<MessageQueue> allocateResultSet) {
        rebalancePush.topicSubscribeInfoTable.put(topic, allocateResultSet);
        rebalancePush.doRebalance(false);
        rebalancePush.messageQueueChanged(topic, allocateResultSet, allocateResultSet);
    }

    private void init(final RebalancePushImpl rebalancePush) {
        rebalancePush.getSubscriptionInner().putIfAbsent(topic, new SubscriptionData());

        rebalancePush.subscriptionInner.putIfAbsent(topic, new SubscriptionData());

        when(mqClientInstance.findConsumerIdList(anyString(), anyString())).thenReturn(Collections.singletonList(consumerGroup));
        when(mqClientInstance.getClientId()).thenReturn(consumerGroup);
        when(defaultMQPushConsumer.getOffsetStore()).thenReturn(offsetStore);

        doAnswer(new Answer() {
            @Override
            public Object answer(final InvocationOnMock invocation) throws Throwable {
                return null;
            }
        }).when(defaultMQPushConsumer).executePullRequestImmediately(any(PullRequest.class));
    }

    @Test
    public void testMessageQueueChanged_SizeThreshold() {
329:    private boolean updateProcessQueueTableInRebalance(final String topic, final Set<MessageQueue> mqSet,
330-        final boolean isOrder) {
331-        boolean changed = false;
332-
333-        Iterator<Entry<MessageQueue, ProcessQueue>> it = this.processQueueTable.entrySet().iterator();
334-        while (it.hasNext()) {
335-            Entry<MessageQueue, ProcessQueue> next = it.next();
336-            MessageQueue mq = next.getKey();
337-            ProcessQueue pq = next.getValue();
338-
339-            if (mq.getTopic().equals(topic)) {
340-                if (!mqSet.contains(mq)) {
341-                    pq.setDropped(true);
342-                    if (this.removeUnnecessaryMessageQueue(mq, pq)) {
343-                        it.remove();
344-                        changed = true;
345-                        log.info("doRebalance, {}, remove unnecessary mq, {}", consumerGroup, mq);
346-                    }
347-                } else if (pq.isPullExpired()) {
348-                    switch (this.consumeType()) {
349-                        case CONSUME_ACTIVELY:
350-                            break;
351-                        case CONSUME_PASSIVELY:
352-                            pq.setDropped(true);
353-                            if (this.removeUnnecessaryMessageQueue(mq, pq)) {
354-                                it.remove();
355-                                changed = true;
356-                                log.error("[BUG]doRebalance, {}, remove unnecessary mq, {}, because pull is pause, so try to fixed it",
357-                                    consumerGroup, mq);
358-                            }
359-                            break;
360-                        default:
361-                            break;
362-                    }
363-                }
364-            }
365-        }
366-
367-        List<PullRequest> pullRequestList = new ArrayList<PullRequest>();
368-        for (MessageQueue mq : mqSet) {
369-            if (!this.processQueueTable.containsKey(mq)) {
370-                if (isOrder && !this.lock(mq)) {
371-                    log.warn("doRebalance, {}, add a new mq failed, {}, because lock failed", consumerGroup, mq);
372-                    continue;
373-                }
374-
375-                this.removeDirtyOffset(mq);
376-                ProcessQueue pq = new ProcessQueue();
377-                pq.setLocked(true);
378-
379-                long nextOffset = -1L;
380-                try {
381-                    nextOffset = this.computePullFromWhereWithException(mq);
382-                } catch (Exception e) {
383-                    log.info("doRebalance, {}, compute offset failed, {}", consumerGroup, mq);
384-                    continue;
385-                }
386-
387-                if (nextOffset >= 0) {
388-                    ProcessQueue pre = this.processQueueTable.putIfAbsent(mq, pq);
389-                    if (pre != null) {
390-                        log.info("doRebalance, {}, mq already exists, {}", consumerGroup, mq);
391-                    } else {
392-                        log.info("doRebalance, {}, add a new mq, {}", consumerGroup, mq);
393-                        PullRequest pullRequest = new PullRequest();
394-                        pullRequest.setConsumerGroup(consumerGroup);
395-                        pullRequest.setNextOffset(nextOffset);
396-                        pullRequest.setMessageQueue(mq);
397-                        pullRequest.setProcessQueue(pq);
398-                        pullRequestList.add(pullRequest);
399-                        changed = true;
400-                    }
401-                } else {
402-                    log.warn("doRebalance, {}, add new mq failed, {}", consumerGroup, mq);
403-                }
404-            }
0000000   u   a   l   T   o   (   1   0   2   4   )   ;  \n
0000020       }  \n   }
0000024

~~~

#### 8. edit

~~~
{
 "path": "client/src/test/java/org/apache/rocketmq/client/consumer/store/LocalFileOffsetStoreTest.java",
 "old": "    @Test\n    public void testCloneOffset() throws Exception {",
 "new": "    @Test\n    public void testPersist() throws Exception {\n        OffsetStore offsetStore = new LocalFileOffsetStore(mQClientFactory, group);\n        MessageQueue messageQueue = new MessageQueue(topic, brokerName, 4);\n        MessageQueue otherQueue = new MessageQueue(topic, brokerName, 5);\n\n        offsetStore.updateOffset(messageQueue, 1024, false);\n        offsetStore.updateOffset(otherQueue, 2048, false);\n        offsetStore.persist(messageQueue);\n        assertThat(offsetStore.readOffset(messageQueue, ReadOffsetType.READ_FROM_STORE)).isEqualTo(1024);\n        assertThat(offsetStore.readOffset(otherQueue, ReadOffsetType.READ_FROM_STORE)).isEqualTo(-1);\n\n        offsetStore.persist(otherQueue);\n        assertThat(offsetStore.readOffset(messageQueue, ReadOffsetType.READ_FROM_STORE)).isEqualTo(1024);\n        assertThat(offsetStore.readOffset(otherQueue, ReadOffsetType.READ_FROM_STORE)).isEqualTo(2048);\n\n        offsetStore.updateOffset(messageQueue, 1023, false);\n        offsetStore.persist(messageQueue);\n        assertThat(offsetStore.readOffset(messageQueue, ReadOffsetType.READ_FROM_STORE)).isEqualTo(1023);\n\n        OffsetStore restarted = new LocalFileOffsetStore(mQClientFactory, group);\n        restarted.load();\n        assertThat(restarted.readOffset(messageQueue, ReadOffsetType.READ_FROM_MEMORY)).isEqualTo(1023);\n        assertThat(restarted.readOffset(otherQueue, ReadOffsetType.READ_FROM_MEMORY)).isEqualTo(2048);\n    }\n\n    @Test\n    public void testPersist_UnknownQueue() throws Exception {\n        OffsetStore offsetStore = new LocalFileOffsetStore(mQClientFactory, group);\n        MessageQueue messageQueue = new MessageQueue(topic, brokerName, 6);\n\n        offsetStore.persist(messageQueue);\n        offsetStore.persist(null);\n        assertThat(offsetStore.readOffset(messageQueue, ReadOffsetType.READ_FROM_STORE)).isEqualTo(-1);\n    }\n\n    @Test\n    public void testPersistAll_KeepsOffsetsOfOtherQueues() throws Exception {\n        OffsetStore offsetStore = new LocalFileOffsetStore(mQClientFactory, group);\n        MessageQueue messageQueue = new MessageQueue(topic, brokerName, 7);\n        MessageQueue otherQueue = new MessageQueue(topic, brokerName, 8);\n\n        offsetStore.updateOffset(messageQueue, 1024, false);\n        offsetStore.persist(messageQueue);\n        offsetStore.removeOffset(messageQueue);\n\n        offsetStore.updateOffset(otherQueue, 2048, false);\n        offsetStore.persistAll(new HashSet<MessageQueue>(Collections.singletonList(otherQueue)));\n\n        assertThat(offsetStore.readOffset(messageQueue, ReadOffsetType.READ_FROM_STORE)).isEqualTo(1024);\n        assertThat(offsetStore.readOffset(otherQueue, ReadOffsetType.READ_FROM_STORE)).isEqualTo(2048);\n    }\n\n    @Test\n    public void testPersist_OverwritesCorruptedFile() throws Exception {\n        String storePath = LocalFileOffsetStore.LOCAL_OFFSET_STORE_DIR + File.separator + mQClientFactory.getClientId()\n            + File.separator + group + File.separator + \"offsets.json\";\n        OffsetStore offsetStore = new LocalFileOffsetStore(mQClientFactory, group);\n        MessageQueue messageQueue = new MessageQueue(topic, brokerName, 9);\n        offsetStore.updateOffset(messageQueue, 1024, false);\n\n        MixAll.string2FileNotSafe(\"{broken\", storePath);\n        MixAll.string2FileNotSafe(\"{broken\", storePath + \".bak\");\n        offsetStore.persist(messageQueue);\n        assertThat(offsetStore.readOffset(messageQueue, ReadOffsetType.READ_FROM_STORE)).isEqualTo(1024);\n\n        offsetStore.updateOffset(messageQueue, 1025, false);\n        MixAll.string2FileNotSafe(\"{broken\", storePath);\n        MixAll.string2FileNotSafe(\"{broken\", storePath + \".bak\");\n        offsetStore.persistAll(new HashSet<MessageQueue>(Collections.singletonList(messageQueue)));\n        assertThat(offsetStore.readOffset(messageQueue, ReadOffsetType.READ_FROM_STORE)).isEqualTo(1025);\n    }\n\n    @Test\n    public void testRemoveOffset() throws Exception {\n        OffsetStore offsetStore = new LocalFileOffsetStore(mQClientFactory, group);\n        MessageQueue messageQueue = new MessageQueue(topic, brokerName, 10);\n\n        offsetStore.updateOffset(messageQueue, 1024, false);\n        offsetStore.persist(messageQueue);\n        offsetStore.removeOffset(null);\n        assertThat(offsetStore.readOffset(messageQueue, ReadOffsetType.READ_FROM_MEMORY)).isEqualTo(1024);\n\n        offsetStore.removeOffset(messageQueue);\n        assertThat(offsetStore.readOffset(messageQueue, ReadOffsetType.READ_FROM_MEMORY)).isEqualTo(-1);\n        assertThat(offsetStore.readOffset(messageQueue, ReadOffsetType.MEMORY_FIRST_THEN_STORE)).isEqualTo(1024);\n    }\n\n    @Test\n    public void testCloneOffset() throws Exception {"
}
~~~

**Result 8**

~~~
Edited client/src/test/java/org/apache/rocketmq/client/consumer/store/LocalFileOffsetStoreTest.java (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 9. edit

~~~
{
 "path": "client/src/test/java/org/apache/rocketmq/client/consumer/store/LocalFileOffsetStoreTest.java",
 "old": "import org.apache.rocketmq.common.message.MessageQueue;\n",
 "new": "import org.apache.rocketmq.common.MixAll;\nimport org.apache.rocketmq.common.message.MessageQueue;\n"
}
~~~

**Result 9**

~~~
Edited client/src/test/java/org/apache/rocketmq/client/consumer/store/LocalFileOffsetStoreTest.java (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 10. edit

~~~
{
 "path": "client/src/test/java/org/apache/rocketmq/client/impl/consumer/RebalancePushImplTest.java",
 "old": "        assertEquals(23456L, rebalanceImpl.computePullFromWhereWithException(retryMq));\n    }\n\n}",
 "new": "        assertEquals(23456L, rebalanceImpl.computePullFromWhereWithException(retryMq));\n    }\n\n    @Test\n    public void testFixIllegalOffset_Broadcasting() throws MQClientException {\n        when(client.getClientId()).thenReturn(\"RebalancePushImplTest#\" + System.nanoTime());\n        OffsetStore localStore = new LocalFileOffsetStore(client, consumerGroup);\n        when(consumerImpl.getOffsetStore()).thenReturn(localStore);\n        MessageQueue otherMq = new MessageQueue(\"topic1\", \"broker1\", 1);\n        long fixedOffset = 100L;\n\n        for (ConsumeFromWhere where : new ConsumeFromWhere[]{\n                ConsumeFromWhere.CONSUME_FROM_LAST_OFFSET,\n                ConsumeFromWhere.CONSUME_FROM_FIRST_OFFSET,\n                ConsumeFromWhere.CONSUME_FROM_TIMESTAMP}) {\n            consumer.setConsumeFromWhere(where);\n            rebalanceImpl.getProcessQueueTable().put(mq, new ProcessQueue());\n            fixedOffset++;\n\n            // What the pull callback does on OFFSET_ILLEGAL\n            localStore.updateOffset(mq, fixedOffset, false);\n            localStore.persist(mq);\n            rebalanceImpl.removeProcessQueue(mq);\n\n            // The periodic persist runs before the next rebalance\n            localStore.updateOffset(otherMq, 5L, false);\n            localStore.persistAll(Collections.singleton(otherMq));\n\n            rebalanceImpl.removeDirtyOffset(mq);\n            assertEquals(fixedOffset, rebalanceImpl.computePullFromWhereWithException(mq));\n        }\n    }\n\n}"
}
~~~

**Result 10**

~~~
Edited client/src/test/java/org/apache/rocketmq/client/impl/consumer/RebalancePushImplTest.java (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 11. edit

~~~
{
 "path": "client/src/test/java/org/apache/rocketmq/client/impl/consumer/RebalancePushImplTest.java",
 "old": "import org.apache.rocketmq.client.consumer.store.OffsetStore;\n",
 "new": "import org.apache.rocketmq.client.consumer.store.LocalFileOffsetStore;\nimport org.apache.rocketmq.client.consumer.store.OffsetStore;\n"
}
~~~

**Result 11**

~~~
Edited client/src/test/java/org/apache/rocketmq/client/impl/consumer/RebalancePushImplTest.java (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 12. bash

~~~
{
 "command": "mvn -o -q -pl client -am -DfailIfNoTests=false -Dtest='LocalFileOffsetStoreTest,RebalancePushImplTest' test 2>&1 | grep -v \"^\\s*at \" | tail -60",
 "timeout_s": 900
}
~~~

**Result 12**

~~~
exit code 0, 26.3s

-------------------------------------------------------
 T E S T S
-------------------------------------------------------
Running org.apache.rocketmq.client.impl.consumer.RebalancePushImplTest
Tests run: 2, Failures: 1, Errors: 0, Skipped: 1, Time elapsed: 4.661 sec <<< FAILURE! - in org.apache.rocketmq.client.impl.consumer.RebalancePushImplTest
testFixIllegalOffset_Broadcasting(org.apache.rocketmq.client.impl.consumer.RebalancePushImplTest)  Time elapsed: 3.993 sec  <<< FAILURE!
java.lang.AssertionError: expected:<101> but was:<0>

Running org.apache.rocketmq.client.consumer.store.LocalFileOffsetStoreTest
Tests run: 1, Failures: 0, Errors: 0, Skipped: 1, Time elapsed: 0 sec - in org.apache.rocketmq.client.consumer.store.LocalFileOffsetStoreTest

Results :

Failed tests:
  RebalancePushImplTest.testFixIllegalOffset_Broadcasting:258 expected:<101> but was:<0>

Tests run: 3, Failures: 1, Errors: 0, Skipped: 2

[ERROR] Failed to execute goal org.apache.maven.plugins:maven-surefire-plugin:2.19.1:test (default-test) on project rocketmq-client: There are test failures.
[ERROR]
[ERROR] Please refer to /testbed/client/target/surefire-reports for the individual test results.
[ERROR] -> [Help 1]
[ERROR]
[ERROR] To see the full stack trace of the errors, re-run Maven with the -e switch.
[ERROR] Re-run Maven using the -X switch to enable full debug logging.
[ERROR]
[ERROR] For more information about the errors and possible solutions, please read the following articles:
[ERROR] [Help 1] http://cwiki.apache.org/confluence/display/MAVEN/MojoFailureException
[ERROR]
[ERROR] After correcting the problems, you can resume the build with the command
[ERROR]   mvn <args> -rf :rocketmq-client

~~~

**Assistant**

~~~
The test fails the way the issue describes: the stored offset is lost and the consumer starts again from 0. Now the fix.
~~~

#### 13. edit

~~~
{
 "path": "client/src/main/java/org/apache/rocketmq/client/consumer/store/LocalFileOffsetStore.java",
 "old": "    public void persistAll(Set<MessageQueue> mqs) {\n        if (null == mqs || mqs.isEmpty())\n            return;\n\n        OffsetSerializeWrapper offsetSerializeWrapper = new OffsetSerializeWrapper();\n        for (Map.Entry<MessageQueue, AtomicLong> entry : this.offsetTable.entrySet()) {\n            if (mqs.contains(entry.getKey())) {\n                AtomicLong offset = entry.getValue();\n                offsetSerializeWrapper.getOffsetTable().put(entry.getKey(), offset);\n            }\n        }\n\n        String jsonString = offsetSerializeWrapper.toJson(true);\n        if (jsonString != null) {\n            try {\n                MixAll.string2File(jsonString, this.storePath);\n            } catch (IOException e) {\n                log.error(\"persistAll consumer offset Exception, \" + this.storePath, e);\n            }\n        }\n    }\n\n    @Override\n    public void persist(MessageQueue mq) {\n    }\n\n    @Override\n    public void removeOffset(MessageQueue mq) {\n\n    }\n",
 "new": "    public synchronized void persistAll(Set<MessageQueue> mqs) {\n        if (null == mqs || mqs.isEmpty())\n            return;\n\n        Map<MessageQueue, AtomicLong> offsets = new HashMap<MessageQueue, AtomicLong>();\n        for (Map.Entry<MessageQueue, AtomicLong> entry : this.offsetTable.entrySet()) {\n            if (mqs.contains(entry.getKey())) {\n                offsets.put(entry.getKey(), entry.getValue());\n            }\n        }\n        this.mergeToLocalFile(offsets);\n    }\n\n    @Override\n    public synchronized void persist(MessageQueue mq) {\n        if (mq != null) {\n            AtomicLong offset = this.offsetTable.get(mq);\n            if (offset != null) {\n                this.mergeToLocalFile(Collections.singletonMap(mq, offset));\n            }\n        }\n    }\n\n    /**\n     * Remove the offset from memory only, the persisted one is kept so that it can be read again from the store.\n     */\n    @Override\n    public void removeOffset(MessageQueue mq) {\n        if (mq != null) {\n            this.offsetTable.remove(mq);\n            log.info(\"remove unnecessary messageQueue offset. group={}, mq={}, offsetTableSize={}\", this.groupName, mq,\n                offsetTable.size());\n        }\n    }\n\n    /**\n     * Write the given offsets to the local file and keep the persisted offsets of all other queues. Callers must hold\n     * the lock of this store, because the file is read, modified and written back.\n     */\n    private void mergeToLocalFile(Map<MessageQueue, AtomicLong> offsets) {\n        OffsetSerializeWrapper offsetSerializeWrapper = new OffsetSerializeWrapper();\n        try {\n            OffsetSerializeWrapper persisted = this.readLocalOffset();\n            if (persisted != null && persisted.getOffsetTable() != null) {\n                offsetSerializeWrapper.getOffsetTable().putAll(persisted.getOffsetTable());\n            }\n        } catch (MQClientException e) {\n            log.warn(\"local offset file is unreadable and will be overwritten, \" + this.storePath, e);\n        }\n        offsetSerializeWrapper.getOffsetTable().putAll(offsets);\n\n        String jsonString = offsetSerializeWrapper.toJson(true);\n        if (jsonString != null) {\n            try {\n                MixAll.string2File(jsonString, this.storePath);\n            } catch (IOException e) {\n                log.error(\"persist consumer offset Exception, \" + this.storePath, e);\n            }\n        }\n    }\n"
}
~~~

**Result 13**

~~~
Edited client/src/main/java/org/apache/rocketmq/client/consumer/store/LocalFileOffsetStore.java (1 replacement(s)).
~~~

#### 14. edit

~~~
{
 "path": "client/src/main/java/org/apache/rocketmq/client/consumer/store/LocalFileOffsetStore.java",
 "old": "import java.util.HashMap;\n",
 "new": "import java.util.Collections;\nimport java.util.HashMap;\n"
}
~~~

**Result 14**

~~~
Edited client/src/main/java/org/apache/rocketmq/client/consumer/store/LocalFileOffsetStore.java (1 replacement(s)).
~~~

#### 15. bash

~~~
{
 "command": "mvn -o -q -pl client -am -DfailIfNoTests=false -Dtest='org.apache.rocketmq.client.**.*Test' test 2>&1 | grep -v \"^\\s*at \" | tail -70; git status --short",
 "timeout_s": 1500
}
~~~

**Result 15**

~~~
exit code 0, 97.0s
Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.015 sec - in org.apache.rocketmq.client.consumer.rebalance.AllocateMessageQueueByConfigTest
Running org.apache.rocketmq.client.consumer.rebalance.AllocateMessageQueueByMachineRoomTest
Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0 sec - in org.apache.rocketmq.client.consumer.rebalance.AllocateMessageQueueByMachineRoomTest
Running org.apache.rocketmq.client.consumer.rebalance.AllocateMachineRoomNearByTest
Tests run: 4, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 1.714 sec - in org.apache.rocketmq.client.consumer.rebalance.AllocateMachineRoomNearByTest
Running org.apache.rocketmq.client.consumer.rebalance.AllocateMessageQueueAveragelyByCircleTest
Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.01 sec - in org.apache.rocketmq.client.consumer.rebalance.AllocateMessageQueueAveragelyByCircleTest
Running org.apache.rocketmq.client.consumer.rebalance.AllocateMessageQueueConsitentHashTest
Tests run: 7, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.213 sec - in org.apache.rocketmq.client.consumer.rebalance.AllocateMessageQueueConsitentHashTest
Running org.apache.rocketmq.client.consumer.rebalance.AllocateMessageQueueAveragelyTest
Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.021 sec - in org.apache.rocketmq.client.consumer.rebalance.AllocateMessageQueueAveragelyTest
Running org.apache.rocketmq.client.consumer.DefaultMQPushConsumerTest
Tests run: 6, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 2.544 sec - in org.apache.rocketmq.client.consumer.DefaultMQPushConsumerTest
Running org.apache.rocketmq.client.consumer.DefaultMQPullConsumerTest
Tests run: 4, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.501 sec - in org.apache.rocketmq.client.consumer.DefaultMQPullConsumerTest
Running org.apache.rocketmq.client.consumer.DefaultLitePullConsumerTest
Tests run: 24, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 32.769 sec - in org.apache.rocketmq.client.consumer.DefaultLitePullConsumerTest
Running org.apache.rocketmq.client.consumer.store.RemoteBrokerOffsetStoreTest
Tests run: 4, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.172 sec - in org.apache.rocketmq.client.consumer.store.RemoteBrokerOffsetStoreTest
Running org.apache.rocketmq.client.consumer.store.LocalFileOffsetStoreTest
Tests run: 8, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.119 sec - in org.apache.rocketmq.client.consumer.store.LocalFileOffsetStoreTest
Running org.apache.rocketmq.client.ValidatorsTest
Tests run: 7, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.081 sec - in org.apache.rocketmq.client.ValidatorsTest
Running org.apache.rocketmq.client.common.ThreadLocalIndexTest
Tests run: 3, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 sec - in org.apache.rocketmq.client.common.ThreadLocalIndexTest
Running org.apache.rocketmq.client.latency.LatencyFaultToleranceImplTest
Tests run: 4, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.058 sec - in org.apache.rocketmq.client.latency.LatencyFaultToleranceImplTest
Running org.apache.rocketmq.client.producer.DefaultMQProducerTest
org.apache.rocketmq.client.exception.MQClientException: message's topic not equal mq's topic
For more information, please visit the url, http://rocketmq.apache.org/docs/faq/
org.apache.rocketmq.client.exception.MQClientException: The specified topic is blank
For more information, please visit the url, http://rocketmq.apache.org/docs/faq/
org.apache.rocketmq.client.exception.MQClientException: The specified topic is blank
For more information, please visit the url, http://rocketmq.apache.org/docs/faq/
org.apache.rocketmq.client.exception.MQClientException: message's topic not equal mq's topic
For more information, please visit the url, http://rocketmq.apache.org/docs/faq/
org.apache.rocketmq.client.exception.MQClientException: The specified topic is blank
For more information, please visit the url, http://rocketmq.apache.org/docs/faq/
org.apache.rocketmq.client.exception.MQClientException: select message queue return null.
For more information, please visit the url, http://rocketmq.apache.org/docs/faq/
Tests run: 15, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 20.087 sec - in org.apache.rocketmq.client.producer.DefaultMQProducerTest
Running org.apache.rocketmq.client.producer.RequestResponseFutureTest
Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0 sec - in org.apache.rocketmq.client.producer.RequestResponseFutureTest
Running org.apache.rocketmq.client.producer.selector.SelectMessageQueueByHashTest
Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 sec - in org.apache.rocketmq.client.producer.selector.SelectMessageQueueByHashTest
Running org.apache.rocketmq.client.producer.selector.SelectMessageQueueRetryTest
Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.006 sec - in org.apache.rocketmq.client.producer.selector.SelectMessageQueueRetryTest
Running org.apache.rocketmq.client.trace.TransactionMQProducerWithOpenTracingTest
Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.157 sec - in org.apache.rocketmq.client.trace.TransactionMQProducerWithOpenTracingTest
Running org.apache.rocketmq.client.trace.TraceDataEncoderTest
Tests run: 8, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.055 sec - in org.apache.rocketmq.client.trace.TraceDataEncoderTest
Running org.apache.rocketmq.client.trace.TraceViewTest
Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0 sec - in org.apache.rocketmq.client.trace.TraceViewTest
Running org.apache.rocketmq.client.trace.TransactionMQProducerWithTraceTest
Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.599 sec - in org.apache.rocketmq.client.trace.TransactionMQProducerWithTraceTest
Running org.apache.rocketmq.client.trace.DefaultMQConsumerWithTraceTest
Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 1.43 sec - in org.apache.rocketmq.client.trace.DefaultMQConsumerWithTraceTest
Running org.apache.rocketmq.client.trace.DefaultMQLitePullConsumerWithTraceTest
Tests run: 3, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 2.286 sec - in org.apache.rocketmq.client.trace.DefaultMQLitePullConsumerWithTraceTest
Running org.apache.rocketmq.client.trace.DefaultMQProducerWithOpenTracingTest
Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.061 sec - in org.apache.rocketmq.client.trace.DefaultMQProducerWithOpenTracingTest
Running org.apache.rocketmq.client.trace.DefaultMQProducerWithTraceTest
Tests run: 3, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 6.624 sec - in org.apache.rocketmq.client.trace.DefaultMQProducerWithTraceTest
Running org.apache.rocketmq.client.trace.DefaultMQConsumerWithOpenTracingTest
Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 1.297 sec - in org.apache.rocketmq.client.trace.DefaultMQConsumerWithOpenTracingTest

Results :

Tests run: 159, Failures: 0, Errors: 0, Skipped: 0

 M client/src/main/java/org/apache/rocketmq/client/consumer/store/LocalFileOffsetStore.java
 M client/src/test/java/org/apache/rocketmq/client/consumer/store/LocalFileOffsetStoreTest.java
 M client/src/test/java/org/apache/rocketmq/client/impl/consumer/RebalancePushImplTest.java
 M pom.xml

~~~

**Assistant**

~~~
A broadcasting `DefaultMQPushConsumer` now recovers from `OFFSET_ILLEGAL`: the corrected offset is saved to the local file, and the next rebalance starts from it. All 159 client module tests pass, including the new ones. I tested the recovery with unit tests only, not against a running broker.

**Cause:** the issue's analysis is right. On `OFFSET_ILLEGAL` the consumer updates the offset, persists it, drops the process queue, and then rereads the offset from the store. In broadcasting mode the store is `LocalFileOffsetStore`, where `persist()` did nothing, so the reread always returned -1.

There was also a second problem. The periodic `persistAll()` rewrote the whole file with only the currently assigned queues, so it could have wiped the corrected offset before the next rebalance.

**Fix (only `LocalFileOffsetStore.java`):**
- **`persist(mq)`** writes that queue's offset to the file and keeps the other queues' entries.
- **`persistAll(mqs)`** now merges into the file in the same way instead of replacing it. Both methods are synchronized because they read, change and rewrite the same file.
- **`removeOffset(mq)`** was also empty. It now clears the in-memory offset only, as `RemoteBrokerOffsetStore` does.
- If the file and its backup are both unreadable, they are still overwritten, as before.

**Side effects:**
- Entries for queues that are no longer assigned now stay in `offsets.json` instead of disappearing at the next periodic save.
- Broadcasting pull consumers use the same store, so an offset set in memory before a queue's first rebalance is now cleared by that rebalance unless it was persisted. Clustering mode already works this way.

**Tests:** I added cases to `LocalFileOffsetStoreTest` for persisting, merging, removal, unknown or null queues and corrupted files. A new case in `RebalancePushImplTest` replays the issue's sequence for the first, last and timestamp start positions. It failed before the fix, restarting from 0 instead of the corrected offset.
~~~

Session completed.
