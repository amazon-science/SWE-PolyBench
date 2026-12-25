# apache__rocketmq-7563

Local evaluation result: unresolved.

Submitted patch SHA-256: `d5a4312b82eb2995921ea39abd7a28c557640cd5445e88ab95d39e47f0aac014`

## Submitted run

Claude Code 2.1.354 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
cd /testbed; git log --oneline | head -5; git status --short | head; grep -rniE "estimateMessageCount|estimate" --include=*.java -l . ; grep -n "etConsumeStats\|getConsumerRunning\|ESTIMATE\|ConsumerLag" -r --include=*.java broker/src/main | head -50
~~~

#### 2. bash

~~~
cd /testbed; cat broker/src/main/java/org/apache/rocketmq/broker/metrics/ConsumerLagCalculator.java
~~~

**Result 1**

~~~
exit code 0, 0.5s
4791d9a1f [ISSUE #5923] Revert "Fix tiered store README.md error about Configuration (#7436)" (#7557)
1be5ebc73 [ISSUE #7551] Reuse helper methods from Netty to free direct byte buffer (#7550)
15d32db03 [ISSUE #7547] Let consumer be aware of message queue assignment change (#7548)
27759f355 Fix unstable UtilAllTest#testCalculateFileSizeInPath on Windows (#7419)
70dc93abb Fix tiered store README.md error about Configuration (#7436)
 M pom.xml
./tieredstore/src/main/java/org/apache/rocketmq/tieredstore/metrics/TieredStoreMetricsManager.java
./tieredstore/src/main/java/org/apache/rocketmq/tieredstore/file/CompositeFlatFile.java
./tieredstore/src/test/java/org/apache/rocketmq/tieredstore/TieredMessageFetcherTest.java
./common/src/main/java/org/apache/rocketmq/common/config/AbstractRocksDBStorage.java
./common/src/main/java/org/apache/rocketmq/common/BrokerConfig.java
./broker/src/main/java/org/apache/rocketmq/broker/metrics/ConsumerLagCalculator.java
./test/src/test/java/org/apache/rocketmq/test/offset/LagCalculationIT.java
./store/src/main/java/org/apache/rocketmq/store/MessageStore.java
./store/src/main/java/org/apache/rocketmq/store/RocksDBMessageStore.java
./store/src/main/java/org/apache/rocketmq/store/config/MessageStoreConfig.java
./store/src/main/java/org/apache/rocketmq/store/plugin/AbstractPluginMessageStore.java
./store/src/main/java/org/apache/rocketmq/store/ConsumeQueue.java
./store/src/main/java/org/apache/rocketmq/store/queue/BatchConsumeQueue.java
./store/src/main/java/org/apache/rocketmq/store/queue/ConsumeQueueInterface.java
./store/src/main/java/org/apache/rocketmq/store/queue/RocksDBConsumeQueue.java
./store/src/main/java/org/apache/rocketmq/store/DefaultMessageStore.java
./store/src/test/java/org/apache/rocketmq/store/queue/BatchConsumeMessageTest.java
./store/src/test/java/org/apache/rocketmq/store/queue/ConsumeQueueTest.java
broker/src/main/java/org/apache/rocketmq/broker/metrics/BrokerMetricsManager.java:112:    private final ConsumerLagCalculator consumerLagCalculator;
broker/src/main/java/org/apache/rocketmq/broker/metrics/BrokerMetricsManager.java:155:        this.consumerLagCalculator = new ConsumerLagCalculator(brokerController);
broker/src/main/java/org/apache/rocketmq/broker/metrics/BrokerMetricsManager.java:169:    private Attributes buildLagAttributes(ConsumerLagCalculator.BaseCalculateResult result) {
broker/src/main/java/org/apache/rocketmq/broker/metrics/ConsumerLagCalculator.java:51:public class ConsumerLagCalculator {
broker/src/main/java/org/apache/rocketmq/broker/metrics/ConsumerLagCalculator.java:64:    public ConsumerLagCalculator(BrokerController brokerController) {
broker/src/main/java/org/apache/rocketmq/broker/metrics/ConsumerLagCalculator.java:203:            Pair<Long, Long> lag = getConsumerLagStats(info.group, info.topic, info.isPop);
broker/src/main/java/org/apache/rocketmq/broker/metrics/ConsumerLagCalculator.java:211:                Pair<Long, Long> retryLag = getConsumerLagStats(info.group, info.retryTopic, true);
broker/src/main/java/org/apache/rocketmq/broker/metrics/ConsumerLagCalculator.java:263:    public Pair<Long, Long> getConsumerLagStats(String group, String topic, boolean isPop) {
broker/src/main/java/org/apache/rocketmq/broker/metrics/ConsumerLagCalculator.java:274:                Pair<Long, Long> pair = getConsumerLagStats(group, topic, queueId, isPop);
broker/src/main/java/org/apache/rocketmq/broker/metrics/ConsumerLagCalculator.java:289:    public Pair<Long, Long> getConsumerLagStats(String group, String topic, int queueId, boolean isPop) {
broker/src/main/java/org/apache/rocketmq/broker/processor/AdminBrokerProcessor.java:133:import org.apache.rocketmq.remoting.protocol.header.GetConsumeStatsInBrokerHeader;
broker/src/main/java/org/apache/rocketmq/broker/processor/AdminBrokerProcessor.java:134:import org.apache.rocketmq.remoting.protocol.header.GetConsumeStatsRequestHeader;
broker/src/main/java/org/apache/rocketmq/broker/processor/AdminBrokerProcessor.java:256:                return this.getConsumeStats(ctx, request);
broker/src/main/java/org/apache/rocketmq/broker/processor/AdminBrokerProcessor.java:284:                return this.getConsumerRunningInfo(ctx, request);
broker/src/main/java/org/apache/rocketmq/broker/processor/AdminBrokerProcessor.java:1625:    private RemotingCommand getConsumeStats(ChannelHandlerContext ctx,
broker/src/main/java/org/apache/rocketmq/broker/processor/AdminBrokerProcessor.java:1628:        final GetConsumeStatsRequestHeader requestHeader =
broker/src/main/java/org/apache/rocketmq/broker/processor/AdminBrokerProcessor.java:1629:            (GetConsumeStatsRequestHeader) request.decodeCommandCustomHeader(GetConsumeStatsRequestHeader.class);
broker/src/main/java/org/apache/rocketmq/broker/processor/AdminBrokerProcessor.java:1643:                LOGGER.warn("AdminBrokerProcessor#getConsumeStats: topic config does not exist, topic={}", topic);
broker/src/main/java/org/apache/rocketmq/broker/processor/AdminBrokerProcessor.java:1656:                        "AdminBrokerProcessor#getConsumeStats: topic does not exist in consumer group's subscription, "
broker/src/main/java/org/apache/rocketmq/broker/processor/AdminBrokerProcessor.java:2101:    private RemotingCommand getConsumerRunningInfo(ChannelHandlerContext ctx,
broker/src/main/java/org/apache/rocketmq/broker/processor/AdminBrokerProcessor.java:2273:        GetConsumeStatsInBrokerHeader requestHeader =
broker/src/main/java/org/apache/rocketmq/broker/processor/AdminBrokerProcessor.java:2274:            (GetConsumeStatsInBrokerHeader) request.decodeCommandCustomHeader(GetConsumeStatsInBrokerHeader.class);
broker/src/main/java/org/apache/rocketmq/broker/processor/AdminBrokerProcessor.java:2355:        consumeStats.setConsumeStatsList(brokerConsumeStatsList);

~~~

**Result 2**

~~~
exit code 0, 0.1s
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
package org.apache.rocketmq.broker.metrics;

import java.util.Map;
import java.util.Set;
import java.util.function.Consumer;
import java.util.stream.Collectors;
import org.apache.rocketmq.broker.BrokerController;
import org.apache.rocketmq.broker.client.ConsumerGroupInfo;
import org.apache.rocketmq.broker.client.ConsumerManager;
import org.apache.rocketmq.broker.filter.ConsumerFilterData;
import org.apache.rocketmq.broker.filter.ConsumerFilterManager;
import org.apache.rocketmq.broker.filter.ExpressionMessageFilter;
import org.apache.rocketmq.broker.offset.ConsumerOffsetManager;
import org.apache.rocketmq.broker.processor.PopBufferMergeService;
import org.apache.rocketmq.broker.processor.PopInflightMessageCounter;
import org.apache.rocketmq.broker.subscription.SubscriptionGroupManager;
import org.apache.rocketmq.broker.topic.TopicConfigManager;
import org.apache.rocketmq.common.BrokerConfig;
import org.apache.rocketmq.common.KeyBuilder;
import org.apache.rocketmq.common.MixAll;
import org.apache.rocketmq.common.Pair;
import org.apache.rocketmq.common.TopicConfig;
import org.apache.rocketmq.common.constant.LoggerName;
import org.apache.rocketmq.common.constant.PermName;
import org.apache.rocketmq.common.filter.ExpressionType;
import org.apache.rocketmq.logging.org.slf4j.Logger;
import org.apache.rocketmq.logging.org.slf4j.LoggerFactory;
import org.apache.rocketmq.remoting.protocol.heartbeat.ConsumeType;
import org.apache.rocketmq.remoting.protocol.heartbeat.SubscriptionData;
import org.apache.rocketmq.remoting.protocol.subscription.SimpleSubscriptionData;
import org.apache.rocketmq.remoting.protocol.subscription.SubscriptionGroupConfig;
import org.apache.rocketmq.store.DefaultMessageFilter;
import org.apache.rocketmq.store.MessageStore;

public class ConsumerLagCalculator {
    private final BrokerConfig brokerConfig;
    private final TopicConfigManager topicConfigManager;
    private final ConsumerManager consumerManager;
    private final ConsumerOffsetManager offsetManager;
    private final ConsumerFilterManager consumerFilterManager;
    private final SubscriptionGroupManager subscriptionGroupManager;
    private final MessageStore messageStore;
    private final PopBufferMergeService popBufferMergeService;
    private final PopInflightMessageCounter popInflightMessageCounter;

    private static final Logger LOGGER = LoggerFactory.getLogger(LoggerName.BROKER_LOGGER_NAME);

    public ConsumerLagCalculator(BrokerController brokerController) {
        this.brokerConfig = brokerController.getBrokerConfig();
        this.topicConfigManager = brokerController.getTopicConfigManager();
        this.consumerManager = brokerController.getConsumerManager();
        this.offsetManager = brokerController.getConsumerOffsetManager();
        this.consumerFilterManager = brokerController.getConsumerFilterManager();
        this.subscriptionGroupManager = brokerController.getSubscriptionGroupManager();
        this.messageStore = brokerController.getMessageStore();
        this.popBufferMergeService = brokerController.getPopMessageProcessor().getPopBufferMergeService();
        this.popInflightMessageCounter = brokerController.getPopInflightMessageCounter();
    }

    private static class ProcessGroupInfo {
        public String group;
        public String topic;
        public boolean isPop;
        public String retryTopic;

        public ProcessGroupInfo(String group, String topic, boolean isPop,
            String retryTopic) {
            this.group = group;
            this.topic = topic;
            this.isPop = isPop;
            this.retryTopic = retryTopic;
        }
    }

    public static class BaseCalculateResult {
        public String group;
        public String topic;
        public boolean isRetry;

        public BaseCalculateResult(String group, String topic, boolean isRetry) {
            this.group = group;
            this.topic = topic;
            this.isRetry = isRetry;
        }
    }

    public static class CalculateLagResult extends BaseCalculateResult {
        public long lag;
        public long earliestUnconsumedTimestamp;

        public CalculateLagResult(String group, String topic, boolean isRetry) {
            super(group, topic, isRetry);
        }
    }

    public static class CalculateInflightResult extends BaseCalculateResult {
        public long inFlight;
        public long earliestUnPulledTimestamp;

        public CalculateInflightResult(String group, String topic, boolean isRetry) {
            super(group, topic, isRetry);
        }
    }

    public static class CalculateAvailableResult extends BaseCalculateResult {
        public long available;

        public CalculateAvailableResult(String group, String topic, boolean isRetry) {
            super(group, topic, isRetry);
        }
    }

    private void processAllGroup(Consumer<ProcessGroupInfo> consumer) {
        for (Map.Entry<String, SubscriptionGroupConfig> subscriptionEntry :
            subscriptionGroupManager.getSubscriptionGroupTable().entrySet()) {

            String group = subscriptionEntry.getKey();
            ConsumerGroupInfo consumerGroupInfo = consumerManager.getConsumerGroupInfo(gr
...[4653 characters omitted]...
UnPulledTimestamp = retryInFlight.getObject2();
                }
                inflightRecorder.accept(result);
            }
        });
    }

    public void calculateAvailable(Consumer<CalculateAvailableResult> availableRecorder) {
        processAllGroup(info -> {
            CalculateAvailableResult result = new CalculateAvailableResult(info.group, info.topic, false);

            result.available = getAvailableMsgCount(info.group, info.topic, info.isPop);
            availableRecorder.accept(result);

            if (info.isPop) {
                long retryAvailable = getAvailableMsgCount(info.group, info.retryTopic, true);

                result = new CalculateAvailableResult(info.group, info.topic, true);
                result.available = retryAvailable;
                availableRecorder.accept(result);
            }
        });
    }

    public Pair<Long, Long> getConsumerLagStats(String group, String topic, boolean isPop) {
        long total = 0L;
        long earliestUnconsumedTimestamp = Long.MAX_VALUE;

        if (group == null || topic == null) {
            return new Pair<>(total, earliestUnconsumedTimestamp);
        }

        TopicConfig topicConfig = topicConfigManager.selectTopicConfig(topic);
        if (topicConfig != null) {
            for (int queueId = 0; queueId < topicConfig.getWriteQueueNums(); queueId++) {
                Pair<Long, Long> pair = getConsumerLagStats(group, topic, queueId, isPop);
                total += pair.getObject1();
                earliestUnconsumedTimestamp = Math.min(earliestUnconsumedTimestamp, pair.getObject2());
            }
        } else {
            LOGGER.warn("failed to get config of topic {}", topic);
        }

        if (earliestUnconsumedTimestamp < 0 || earliestUnconsumedTimestamp == Long.MAX_VALUE) {
            earliestUnconsumedTimestamp = 0L;
        }

        return new Pair<>(total, earliestUnconsumedTimestamp);
    }

    public Pair<Long, Long> getConsumerLagStats(String group, String topic, int queueId, boolean isPop) {
        long brokerOffset = messageStore.getMaxOffsetInQueue(topic, queueId);
        if (brokerOffset < 0) {
            brokerOffset = 0;
        }

        if (isPop) {
            long pullOffset = popBufferMergeService.getLatestOffset(topic, group, queueId);
            if (pullOffset < 0) {
                pullOffset = offsetManager.queryOffset(group, topic, queueId);
            }
            if (pullOffset < 0) {
                pullOffset = brokerOffset;
            }
            long inFlightNum = popInflightMessageCounter.getGroupPopInFlightMessageNum(topic, group, queueId);
            long lag = calculateMessageCount(group, topic, queueId, pullOffset, brokerOffset) + inFlightNum;
            long consumerOffset = pullOffset - inFlightNum;
            long consumerStoreTimeStamp = getStoreTimeStamp(topic, queueId, consumerOffset);
            return new Pair<>(lag, consumerStoreTimeStamp);
        }

        long consumerOffset = offsetManager.queryOffset(group, topic, queueId);
        if (consumerOffset < 0) {
            consumerOffset = brokerOffset;
        }

        long lag = calculateMessageCount(group, topic, queueId, consumerOffset, brokerOffset);
        long consumerStoreTimeStamp = getStoreTimeStamp(topic, queueId, consumerOffset);
        return new Pair<>(lag, consumerStoreTimeStamp);
    }

    public Pair<Long, Long> getInFlightMsgStats(String group, String topic, boolean isPop) {
        long total = 0L;
        long earliestUnPulledTimestamp = Long.MAX_VALUE;

        if (group == null || topic == null) {
            return new Pair<>(total, earliestUnPulledTimestamp);
        }

        TopicConfig topicConfig = topicConfigManager.selectTopicConfig(topic);
        if (topicConfig != null) {
            for (int queueId = 0; queueId < topicConfig.getWriteQueueNums(); queueId++) {
                Pair<Long, Long> pair = getInFlightMsgStats(group, topic, queueId, isPop);
                total += pair.getObject1();
                earliestUnPulledTimestamp = Math.min(earliestUnPulledTimestamp, pair.getObject2());
            }
        } else {
            LOGGER.warn("failed to get config of topic {}", topic);
        }

        if (earliestUnPulledTimestamp < 0 || earliestUnPulledTimestamp == Long.MAX_VALUE) {
            earliestUnPulledTimestamp = 0L;
        }

        return new Pair<>(total, earliestUnPulledTimestamp);
    }

    public Pair<Long, Long> getInFlightMsgStats(String group, String topic, int queueId, boolean isPop) {
        if (isPop) {
            long inflight = popInflightMessageCounter.getGroupPopInFlightMessageNum(topic, group, queueId);
            long pullOffset = popBufferMergeService.getLatestOffset(topic, group, queueId);
            if (pullOffset < 0) {
                pullOffset = offsetManager.queryOffset(group, topic, queueId);
            }
            if (pullOffset < 0) {
                pullOffset = messageStore.getMaxOffsetInQueue(topic, queueId);
            }
            long pullStoreTimeStamp = getStoreTimeStamp(topic, queueId, pullOffset);
            return new Pair<>(inflight, pullStoreTimeStamp);
        }

        long pullOffset = offsetManager.queryPullOffset(group, topic, queueId);
        if (pullOffset < 0) {
            pullOffset = 0;
        }

        long commitOffset = offsetManager.queryOffset(group, topic, queueId);
        if (commitOffset < 0) {
            commitOffset = pullOffset;
        }

        long inflight = calculateMessageCount(group, topic, queueId, commitOffset, pullOffset);
        long pullStoreTimeStamp = getStoreTimeStamp(topic, queueId, pullOffset);
        return new Pair<>(inflight, pullStoreTimeStamp);
    }

    public long getAvailableMsgCount(String group, String topic, boolean isPop) {
        long total = 0L;

        if (group == null || topic == null) {
            return total;
        }

        TopicConfig topicConfig = topicConfigManager.selectTopicConfig(topic);
        if (topicConfig != null) {
            for (int queueId = 0; queueId < topicConfig.getWriteQueueNums(); queueId++) {
                total += getAvailableMsgCount(group, topic, queueId, isPop);
            }
        } else {
            LOGGER.warn("failed to get config of topic {}", topic);
        }

        return total;
    }

    public long getAvailableMsgCount(String group, String topic, int queueId, boolean isPop) {
        long brokerOffset = messageStore.getMaxOffsetInQueue(topic, queueId);
        if (brokerOffset < 0) {
            brokerOffset = 0;
        }

        long pullOffset;
        if (isPop) {
            pullOffset = popBufferMergeService.getLatestOffset(topic, group, queueId);
            if (pullOffset < 0) {
                pullOffset = offsetManager.queryOffset(group, topic, queueId);
            }
            if (pullOffset < 0) {
                pullOffset = brokerOffset;
            }
        } else {
            pullOffset = offsetManager.queryPullOffset(group, topic, queueId);
        }
        if (pullOffset < 0) {
            pullOffset = brokerOffset;
        }

        return calculateMessageCount(group, topic, queueId, pullOffset, brokerOffset);
    }

    public long getStoreTimeStamp(String topic, int queueId, long offset) {
        long storeTimeStamp = Long.MAX_VALUE;
        if (offset >= 0) {
            storeTimeStamp = messageStore.getMessageStoreTimeStamp(topic, queueId, offset);
            storeTimeStamp = storeTimeStamp > 0 ? storeTimeStamp : Long.MAX_VALUE;
        }
        return storeTimeStamp;
    }

    public long calculateMessageCount(String group, String topic, int queueId, long from, long to) {
        long count = to - from;

        if (brokerConfig.isEstimateAccumulation() && to > from) {
            SubscriptionData subscriptionData = null;
            if (brokerConfig.isUseStaticSubscription()) {
                SubscriptionGroupConfig subscriptionGroupConfig = subscriptionGroupManager.findSubscriptionGroupConfig(group);
                if (subscriptionGroupConfig != null) {
                    for (SimpleSubscriptionData simpleSubscriptionData : subscriptionGroupConfig.getSubscriptionDataSet()) {
                        if (topic.equals(simpleSubscriptionData.getTopic())) {
                            subscriptionData = new SubscriptionData();
                            subscriptionData.setTopic(simpleSubscriptionData.getTopic());
                            subscriptionData.setExpressionType(simpleSubscriptionData.getExpressionType());
                            subscriptionData.setSubString(simpleSubscriptionData.getExpression());
                            break;
                        }
                    }
                }
            } else {
                ConsumerGroupInfo consumerGroupInfo = consumerManager.getConsumerGroupInfo(group, true);
                if (consumerGroupInfo != null) {
                    subscriptionData = consumerGroupInfo.findSubscriptionData(topic);
                }
            }

            if (null != subscriptionData) {
                if (ExpressionType.TAG.equalsIgnoreCase(subscriptionData.getExpressionType())
                    && !SubscriptionData.SUB_ALL.equals(subscriptionData.getSubString())) {
                    count = messageStore.estimateMessageCount(topic, queueId, from, to,
                        new DefaultMessageFilter(subscriptionData));
                } else if (ExpressionType.SQL92.equalsIgnoreCase(subscriptionData.getExpressionType())) {
                    ConsumerFilterData consumerFilterData = consumerFilterManager.get(topic, group);
                    count = messageStore.estimateMessageCount(topic, queueId, from, to,
                        new ExpressionMessageFilter(subscriptionData,
                            consumerFilterData,
                            consumerFilterManager));
                }
            }

        }
        return count < 0 ? 0 : count;
    }
}

~~~

#### 3. bash

~~~
cd /testbed; sed -n 120,262p broker/src/main/java/org/apache/rocketmq/broker/metrics/ConsumerLagCalculator.java; grep -rn "ConsumerLagCalculator\|estimateMessageCount" --include=*.java . | grep -v "^./broker/src/main/java/org/apache/rocketmq/broker/metrics/ConsumerLag"; git log --oneline -- broker/src/main/java/org/apache/rocketmq/broker/metrics/ConsumerLagCalculator.java; grep -n -i "sample\|estimate" -r --include=*.java common/src/main/java/org/apache/rocketmq/common/BrokerConfig.java store/src/main
~~~

**Result 3**

~~~
exit code 0, 0.3s

    public static class CalculateAvailableResult extends BaseCalculateResult {
        public long available;

        public CalculateAvailableResult(String group, String topic, boolean isRetry) {
            super(group, topic, isRetry);
        }
    }

    private void processAllGroup(Consumer<ProcessGroupInfo> consumer) {
        for (Map.Entry<String, SubscriptionGroupConfig> subscriptionEntry :
            subscriptionGroupManager.getSubscriptionGroupTable().entrySet()) {

            String group = subscriptionEntry.getKey();
            ConsumerGroupInfo consumerGroupInfo = consumerManager.getConsumerGroupInfo(group, true);
            boolean isPop = false;
            if (consumerGroupInfo != null) {
                isPop = consumerGroupInfo.getConsumeType() == ConsumeType.CONSUME_POP;
            }
            Set<String> topics;
            if (brokerConfig.isUseStaticSubscription()) {
                SubscriptionGroupConfig subscriptionGroupConfig = subscriptionEntry.getValue();
                if (subscriptionGroupConfig.getSubscriptionDataSet() == null ||
                    subscriptionGroupConfig.getSubscriptionDataSet().isEmpty()) {
                    continue;
                }
                topics = subscriptionGroupConfig.getSubscriptionDataSet()
                    .stream()
                    .map(SimpleSubscriptionData::getTopic)
                    .collect(Collectors.toSet());
            } else {
                if (consumerGroupInfo == null) {
                    continue;
                }
                topics = consumerGroupInfo.getSubscribeTopics();
            }

            if (null == topics || topics.isEmpty()) {
                continue;
            }
            for (String topic : topics) {
                // skip retry topic
                if (topic.startsWith(MixAll.RETRY_GROUP_TOPIC_PREFIX)) {
                    continue;
                }

                TopicConfig topicConfig = topicConfigManager.selectTopicConfig(topic);
                if (topicConfig == null) {
                    continue;
                }

                // skip no perm topic
                int topicPerm = topicConfig.getPerm() & brokerConfig.getBrokerPermission();
                if (!PermName.isReadable(topicPerm) && !PermName.isWriteable(topicPerm)) {
                    continue;
                }

                if (isPop) {
                    String retryTopic = KeyBuilder.buildPopRetryTopic(topic, group);
                    TopicConfig retryTopicConfig = topicConfigManager.selectTopicConfig(retryTopic);
                    if (retryTopicConfig != null) {
                        int retryTopicPerm = retryTopicConfig.getPerm() & brokerConfig.getBrokerPermission();
                        if (PermName.isReadable(retryTopicPerm) || PermName.isWriteable(retryTopicPerm)) {
                            consumer.accept(new ProcessGroupInfo(group, topic, true, retryTopic));
                            continue;
                        }
                    }
                    consumer.accept(new ProcessGroupInfo(group, topic, true, null));
                } else {
                    consumer.accept(new ProcessGroupInfo(group, topic, false, null));
                }
            }
        }
    }

    public void calculateLag(Consumer<CalculateLagResult> lagRecorder) {
        processAllGroup(info -> {
            if (info.group == null || info.topic == null) {
                return;
            }

            CalculateLagResult result = new CalculateLagResult(info.group, info.topic, false);

            Pair<Long, Long> lag = getConsumerLagStats(info.group, info.topic, info.isPop);
            if (lag != null) {
                result.lag = lag.getObject1();
                result.earliestUnconsumedTimestamp = lag.getObject2();
            }
            lagRecorder.accept(result);

            if (info.isPop) {
                Pair<Long, Long> retryLag = getConsumerLagStats(info.group, info.retryTopic, true);

                result = new CalculateLagResult(info.group, info.topic, true);
                if (retryLag != null) {
                    result.lag = retryLag.getObject1();
                    result.earliestUnconsumedTimestamp = retryLag.getObject2();
                }
                lagRecorder.accept(result);
            }
        });
    }

    public void calculateInflight(Consumer<CalculateInflightResult> inflightRecorder) {
        processAllGroup(info -> {
            CalculateInflightResult result = new CalculateInflightResult(info.group, info.topic, false);
            Pair<Long, Long> inFlight = getInFlightMsgStats(info.group, info.topic, info.isPop);
            if (inFlight != null) {
                result.inFlight = inFlight.getObject1();
                result.earliestUnPulledTimestamp = inFlight.getObject2();
            }
            inflightRecorder.accept(result);

            if (info.isPop) {
                Pair<Long, Long> retryInFlight = getInFlightMsgStats(info.group, info.retryTopic, true);

                result = new CalculateInflightResult(info.group, info.topic, true);
                if (retryInFlight != null) {
                    result.inFlight = retryInFlight.getObject1();
                    result.earliestUnPulledTimestamp = retryInFlight.getObject2();
                }
                inflightRecorder.accept(result);
            }
        });
    }

    public void calculateAvailable(Consumer<CalculateAvailableResult> availableRecorder) {
        processAllGroup(info -> {
            CalculateAvailableResult result = new CalculateAvailableResult(info.group, info.topic, false);

            result.available = getAvailableMsgCount(info.group, info.topic, info.isPop);
            availableRecorder.accept(result);

            if (info.isPop) {
                long retryAvailable = getAvailableMsgCount(info.group, info.retryTopic, true);

                result = new CalculateAvailableResult(info.group, info.top
...[4973 characters omitted]...
            estimation = consumeQueue.estimateMessageCount(100, 1000, filter);
./store/src/test/java/org/apache/rocketmq/store/queue/ConsumeQueueTest.java:251:            long estimation = cq.estimateMessageCount(0, 199, filter);
./store/src/test/java/org/apache/rocketmq/store/queue/ConsumeQueueTest.java:255:            estimation = cq.estimateMessageCount(0, 1000, filter);
./store/src/test/java/org/apache/rocketmq/store/queue/ConsumeQueueTest.java:257:            estimation = cq.estimateMessageCount(1000, 10000, filter);
./store/src/test/java/org/apache/rocketmq/store/queue/ConsumeQueueTest.java:259:            estimation = cq.estimateMessageCount(100, 0, filter);
./store/src/test/java/org/apache/rocketmq/store/queue/ConsumeQueueTest.java:298:            long estimation = cq.estimateMessageCount(100, 150, filter);
652f5bbba [ISSUE #6627] Fix ConsumerLagCalculator NPE if group or topic is null (#6632)
af6a95f4c [ISSUE #6627] Fix ConsumerLagCalculator#processAllGroup retry topic NPE (#6628)
1986c6bdf [ISSUE #6207] Use static subscription to calculate consumer lag and latency
81e3648e3 Introduce retry topic and lag estimation for lag calculation. (#5702)
a68078fef [ISSUE #5484] Replace logging module with the shaded logback (#5540)
506b563f5 Revert "[ISSUE #5484] Replace Logging Module with Shaded Logback (#5524)" (#5537)
809ff6b3e [ISSUE #5484] Replace Logging Module with Shaded Logback (#5524)
ec5d3236f invert dependency between remoting and common module (#5503)
a5b40fba1 add client connection and consume lag metrics (#5505)
common/src/main/java/org/apache/rocketmq/common/BrokerConfig.java:372:     * Estimate accumulation or not when subscription filter type is tag and is not SUB_ALL.
common/src/main/java/org/apache/rocketmq/common/BrokerConfig.java:374:    private boolean estimateAccumulation = true;
common/src/main/java/org/apache/rocketmq/common/BrokerConfig.java:1663:    public boolean isEstimateAccumulation() {
common/src/main/java/org/apache/rocketmq/common/BrokerConfig.java:1664:        return estimateAccumulation;
common/src/main/java/org/apache/rocketmq/common/BrokerConfig.java:1667:    public void setEstimateAccumulation(boolean estimateAccumulation) {
common/src/main/java/org/apache/rocketmq/common/BrokerConfig.java:1668:        this.estimateAccumulation = estimateAccumulation;
store/src/main/java/org/apache/rocketmq/store/MessageStore.java:957:     * Estimate number of messages, within [from, to], which match given filter
store/src/main/java/org/apache/rocketmq/store/MessageStore.java:964:     * @return Estimate number of messages matching given filter.
store/src/main/java/org/apache/rocketmq/store/MessageStore.java:966:    long estimateMessageCount(String topic, int queueId, long from, long to, MessageFilter filter);
store/src/main/java/org/apache/rocketmq/store/RocksDBMessageStore.java:165:    public long estimateMessageCount(String topic, int queueId, long from, long to, MessageFilter filter) {
store/src/main/java/org/apache/rocketmq/store/config/MessageStoreConfig.java:383:     * Number of records to scan before starting to estimate.
store/src/main/java/org/apache/rocketmq/store/config/MessageStoreConfig.java:388:     * Number of matched records before starting to estimate.
store/src/main/java/org/apache/rocketmq/store/config/MessageStoreConfig.java:390:    private int sampleCountThreshold = 5000;
store/src/main/java/org/apache/rocketmq/store/config/MessageStoreConfig.java:396:    private int sampleSteps = 32;
store/src/main/java/org/apache/rocketmq/store/config/MessageStoreConfig.java:1689:    public int getSampleCountThreshold() {
store/src/main/java/org/apache/rocketmq/store/config/MessageStoreConfig.java:1690:        return sampleCountThreshold;
store/src/main/java/org/apache/rocketmq/store/config/MessageStoreConfig.java:1693:    public void setSampleCountThreshold(int sampleCountThreshold) {
store/src/main/java/org/apache/rocketmq/store/config/MessageStoreConfig.java:1694:        this.sampleCountThreshold = sampleCountThreshold;
store/src/main/java/org/apache/rocketmq/store/config/MessageStoreConfig.java:1721:    public int getSampleSteps() {
store/src/main/java/org/apache/rocketmq/store/config/MessageStoreConfig.java:1722:        return sampleSteps;
store/src/main/java/org/apache/rocketmq/store/config/MessageStoreConfig.java:1725:    public void setSampleSteps(int sampleSteps) {
store/src/main/java/org/apache/rocketmq/store/config/MessageStoreConfig.java:1726:        this.sampleSteps = sampleSteps;
store/src/main/java/org/apache/rocketmq/store/plugin/AbstractPluginMessageStore.java:636:    public long estimateMessageCount(String topic, int queueId, long from, long to, MessageFilter filter) {
store/src/main/java/org/apache/rocketmq/store/plugin/AbstractPluginMessageStore.java:637:        return next.estimateMessageCount(topic, queueId, from, to, filter);
store/src/main/java/org/apache/rocketmq/store/ConsumeQueue.java:1111:    public long estimateMessageCount(long from, long to, MessageFilter filter) {
store/src/main/java/org/apache/rocketmq/store/ConsumeQueue.java:1119:        boolean sample = false;
store/src/main/java/org/apache/rocketmq/store/ConsumeQueue.java:1166:                            sample = true;
store/src/main/java/org/apache/rocketmq/store/ConsumeQueue.java:1170:                        if (match > messageStore.getMessageStoreConfig().getSampleCountThreshold()) {
store/src/main/java/org/apache/rocketmq/store/ConsumeQueue.java:1171:                            sample = true;
store/src/main/java/org/apache/rocketmq/store/ConsumeQueue.java:1180:            if (sample) {
store/src/main/java/org/apache/rocketmq/store/ConsumeQueue.java:1186:        if (sample) {
store/src/main/java/org/apache/rocketmq/store/ConsumeQueue.java:1193:        log.debug("Result={}, raw={}, match={}, sample={}", result, raw, match, sample);
store/src/main/java/org/apache/rocketmq/store/queue/BatchConsumeQueue.java:1076:    public long estimateMessageCount(long from, long to, MessageFilter filter) {
store/src/main/java/org/apache/rocketmq/store/queue/BatchConsumeQueue.java:1095:        boolean sample = false;
store/src/main/java/org/apache/rocketmq/store/queue/BatchConsumeQueue.java:1143:                            sample = true;
store/src/main/java/org/apache/rocketmq/store/queue/BatchConsumeQueue.java:1147:                        if (matchCqUnitCount > messageStore.getMessageStoreConfig().getSampleCountThreshold()) {
store/src/main/java/org/apache/rocketmq/store/queue/BatchConsumeQueue.java:1148:                            sample = true;
store/src/main/java/org/apache/rocketmq/store/queue/BatchConsumeQueue.java:1157:            if (sample) {
store/src/main/java/org/apache/rocketmq/store/queue/BatchConsumeQueue.java:1163:        if (sample) {
store/src/main/java/org/apache/rocketmq/store/queue/BatchConsumeQueue.java:1170:        log.debug("Result={}, raw={}, match={}, sample={}", result, raw, match, sample);
store/src/main/java/org/apache/rocketmq/store/queue/ConsumeQueueInterface.java:193:     * Estimate number of records matching given filter.
store/src/main/java/org/apache/rocketmq/store/queue/ConsumeQueueInterface.java:200:    long estimateMessageCount(long from, long to, MessageFilter filter);
store/src/main/java/org/apache/rocketmq/store/queue/RocksDBConsumeQueue.java:225:    public long estimateMessageCount(long from, long to, MessageFilter filter) {
store/src/main/java/org/apache/rocketmq/store/DefaultMessageStore.java:865:                            boolean isInMem = estimateInMemByCommitOffset(offsetPy, maxOffsetPy);
store/src/main/java/org/apache/rocketmq/store/DefaultMessageStore.java:1499:                return !estimateInMemByCommitOffset(offsetPy, maxOffsetPy);
store/src/main/java/org/apache/rocketmq/store/DefaultMessageStore.java:1708:    private boolean estimateInMemByCommitOffset(long offsetPy, long maxOffsetPy) {
store/src/main/java/org/apache/rocketmq/store/DefaultMessageStore.java:1730:     * The ratio val is estimated by the experiment and experience
store/src/main/java/org/apache/rocketmq/store/DefaultMessageStore.java:3273:    public long estimateMessageCount(String topic, int queueId, long from, long to, MessageFilter filter) {
store/src/main/java/org/apache/rocketmq/store/DefaultMessageStore.java:3299:        long msgCount = consumeQueue.estimateMessageCount(from, to, filter);
store/src/main/java/org/apache/rocketmq/store/CommitLog.java:2248:        private int sampleSteps = 32;
store/src/main/java/org/apache/rocketmq/store/CommitLog.java:2251:            sampleSteps = defaultMessageStore.getMessageStoreConfig().getSampleSteps();
store/src/main/java/org/apache/rocketmq/store/CommitLog.java:2252:            if (sampleSteps <= 0) {
store/src/main/java/org/apache/rocketmq/store/CommitLog.java:2253:                sampleSteps = 32;
store/src/main/java/org/apache/rocketmq/store/CommitLog.java:2296:            if (pageSize <= 0 || sampleSteps <= 0) {
store/src/main/java/org/apache/rocketmq/store/CommitLog.java:2316:            int realIndex = pos / pageSize / sampleSteps;
store/src/main/java/org/apache/rocketmq/store/CommitLog.java:2329:                    if (sampleSteps > 1) {
store/src/main/java/org/apache/rocketmq/store/CommitLog.java:2330:                        pageCacheTable = sampling(pageCacheTable, sampleSteps);
store/src/main/java/org/apache/rocketmq/store/CommitLog.java:2349:        private byte[] sampling(byte[] pageCacheTable, int sampleStep) {
store/src/main/java/org/apache/rocketmq/store/CommitLog.java:2350:            byte[] sample = new byte[(pageCacheTable.length + sampleStep - 1) / sampleStep];
store/src/main/java/org/apache/rocketmq/store/CommitLog.java:2351:            for (int i = 0, j = 0; i < pageCacheTable.length && j < sample.length; i += sampleStep) {
store/src/main/java/org/apache/rocketmq/store/CommitLog.java:2352:                sample[j++] = pageCacheTable[i];
store/src/main/java/org/apache/rocketmq/store/CommitLog.java:2354:            return sample;

~~~

#### 4. bash

~~~
cd /testbed; cat store/src/main/java/org/apache/rocketmq/store/DefaultMessageFilter.java | sed -n 17,80p; f=store/src/main/java/org/apache/rocketmq/store/ConsumeQueue.java; n=$(grep -n "long estimateMessageCount" $f|cut -d: -f1); sed -n "$((n-5)),$((n+110))p" $f; f=store/src/main/java/org/apache/rocketmq/store/DefaultMessageStore.java;  grep -n -A25 "long estimateMessageCount" $f; f=store/src/main/java/org/apache/rocketmq/store/queue/BatchConsumeQueue.java; grep -n -A75 "long estimateMessageCount" $f
~~~

**Result 4**

~~~
exit code 0, 0.2s
package org.apache.rocketmq.store;

import java.nio.ByteBuffer;
import java.util.Map;
import org.apache.rocketmq.remoting.protocol.heartbeat.SubscriptionData;

public class DefaultMessageFilter implements MessageFilter {

    private SubscriptionData subscriptionData;

    public DefaultMessageFilter(final SubscriptionData subscriptionData) {
        this.subscriptionData = subscriptionData;
    }

    @Override
    public boolean isMatchedByConsumeQueue(Long tagsCode, ConsumeQueueExt.CqExtUnit cqExtUnit) {
        if (null == tagsCode || null == subscriptionData) {
            return true;
        }

        if (subscriptionData.isClassFilterMode()) {
            return true;
        }

        return subscriptionData.getSubString().equals(SubscriptionData.SUB_ALL)
            || subscriptionData.getCodeSet().contains(tagsCode.intValue());
    }

    @Override
    public boolean isMatchedByCommitLog(ByteBuffer msgBuffer, Map<String, String> properties) {
        return true;
    }
}
    public void cleanSwappedMap(long forceCleanSwapIntervalMs) {
        mappedFileQueue.cleanSwappedMap(forceCleanSwapIntervalMs);
    }

    @Override
    public long estimateMessageCount(long from, long to, MessageFilter filter) {
        long physicalOffsetFrom = from * CQ_STORE_UNIT_SIZE;
        long physicalOffsetTo = to * CQ_STORE_UNIT_SIZE;
        List<MappedFile> mappedFiles = mappedFileQueue.range(physicalOffsetFrom, physicalOffsetTo);
        if (mappedFiles.isEmpty()) {
            return -1;
        }

        boolean sample = false;
        long match = 0;
        long raw = 0;

        for (MappedFile mappedFile : mappedFiles) {
            int start = 0;
            int len = mappedFile.getFileSize();

            // calculate start and len for first segment and last segment to reduce scanning
            // first file segment
            if (mappedFile.getFileFromOffset() <= physicalOffsetFrom) {
                start = (int) (physicalOffsetFrom - mappedFile.getFileFromOffset());
                if (mappedFile.getFileFromOffset() + mappedFile.getFileSize() >= physicalOffsetTo) {
                    // current mapped file covers search range completely.
                    len = (int) (physicalOffsetTo - physicalOffsetFrom);
                } else {
                    len = mappedFile.getFileSize() - start;
                }
            }

            // last file segment
            if (0 == start && mappedFile.getFileFromOffset() + mappedFile.getFileSize() > physicalOffsetTo) {
                len = (int) (physicalOffsetTo - mappedFile.getFileFromOffset());
            }

            // select partial data to scan
            SelectMappedBufferResult slice = mappedFile.selectMappedBuffer(start, len);
            if (null != slice) {
                try {
                    ByteBuffer buffer = slice.getByteBuffer();
                    int current = 0;
                    while (current < len) {
                        // skip physicalOffset and message length fields.
                        buffer.position(current + MSG_TAG_OFFSET_INDEX);
                        long tagCode = buffer.getLong();
                        ConsumeQueueExt.CqExtUnit ext = null;
                        if (isExtWriteEnable()) {
                            ext = consumeQueueExt.get(tagCode);
                            tagCode = ext.getTagsCode();
                        }
                        if (filter.isMatchedByConsumeQueue(tagCode, ext)) {
                            match++;
                        }
                        raw++;
                        current += CQ_STORE_UNIT_SIZE;

                        if (raw >= messageStore.getMessageStoreConfig().getMaxConsumeQueueScan()) {
                            sample = true;
                            break;
                        }

                        if (match > messageStore.getMessageStoreConfig().getSampleCountThreshold()) {
                            sample = true;
                            break;
                        }
                    }
                } finally {
                    slice.release();
                }
            }
            // we have scanned enough entries, now is the time to return an educated guess.
            if (sample) {
                break;
            }
        }

        long result = match;
        if (sample) {
            if (0 == raw) {
                log.error("[BUG]. Raw should NOT be 0");
                return 0;
            }
            result = (long) (match * (to - from) * 1.0 / raw);
        }
        log.debug("Result={}, raw={}, match={}, sample={}", result, raw, match, sample);
        return result;
    }
}
3273:    public long estimateMessageCount(String topic, int queueId, long from, long to, MessageFilter filter) {
3274-        if (from < 0) {
3275-            from = 0;
3276-        }
3277-
3278-        if (from >= to) {
3279-            return 0;
3280-        }
3281-
3282-        if (null == filter) {
3283-            return to - from;
3284-        }
3285-
3286-        ConsumeQueueInterface consumeQueue = findConsumeQueue(topic, queueId);
3287-        if (null == consumeQueue) {
3288-            return 0;
3289-        }
3290-
3291-        // correct the "from" argument to min offset in queue if it is too small
3292-        long minOffset = consumeQueue.getMinOffsetInQueue();
3293-        if (from < minOffset) {
3294-            long diff = to - from;
3295-            from = minOffset;
3296-            to = from + diff;
3297-        }
3298-
1076:    public long estimateMessageCount(long from, long to, MessageFilter filter) {
1077-        // transfer message offset to physical offset
1078-        SelectMappedBufferResult firstMappedFileBuffer = getBatchMsgIndexBuffer(from);
1079-        if (firstMappedFileBuffer == null) {
1080-            return -1;
1081-        }
1082-        long physicalOffsetFrom = firstMappedFileBuffer.getStartOffset();
1083-
1084-        SelectMappedBufferResult lastMappedFileBuffer = getBatchMsgIndexBuffer(to);
1085-        if (lastMappedFileBuffer == null) {
1086-            return -1;
1087-        }
1088-        long physicalOffsetTo = lastMappedFileBuffer.getStartOffset();
1089-
1090-        List<MappedFile> mappedFiles = mappedFileQueue.range(physicalOffsetFrom, physicalOffsetTo);
1091-        if (mappedFiles.isEmpty()) {
1092-            return -1;
1093-        }
1094-
1095-        boolean sample = false;
1096-        long match = 0;
1097-        long matchCqUnitCount = 0;
1098-        long raw = 0;
1099-        long scanCqUnitCount = 0;
1100-
1101-        for (MappedFile mappedFile : mappedFiles) {
1102-            int start = 0;
1103-            int len = mappedFile.getFileSize();
1104-
1105-            // calculate start and len for first segment and last segment to reduce scanning
1106-            // first file segment
1107-            if (mappedFile.getFileFromOffset() <= physicalOffsetFrom) {
1108-                start = (int) (physicalOffsetFrom - mappedFile.getFileFromOffset());
1109-                if (mappedFile.getFileFromOffset() + mappedFile.getFileSize() >= physicalOffsetTo) {
1110-                    // current mapped file covers search range completely.
1111-                    len = (int) (physicalOffsetTo - physicalOffsetFrom);
1112-                } else {
1113-                    len = mappedFile.getFileSize() - start;
1114-                }
1115-            }
1116-
1117-            // last file segment
1118-            if (0 == start && mappedFile.getFileFromOffset() + mappedFile.getFileSize() > physicalOffsetTo) {
1119-                len = (int) (physicalOffsetTo - mappedFile.getFileFromOffset());
1120-            }
1121-
1122-            // select partial data to scan
1123-            SelectMappedBufferResult slice = mappedFile.selectMappedBuffer(start, len);
1124-            if (null != slice) {
1125-                try {
1126-                    ByteBuffer buffer = slice.getByteBuffer();
1127-                    int current = 0;
1128-                    while (current < len) {
1129-                        // skip physicalOffset and message length fields.
1130-                        buffer.position(current + MSG_TAG_OFFSET_INDEX);
1131-                        long tagCode = buffer.getLong();
1132-                        buffer.position(current + MSG_BATCH_SIZE_INDEX);
1133-                        long batchSize = buffer.getShort();
1134-                        if (filter.isMatchedByConsumeQueue(tagCode, null)) {
1135-                            match += batchSize;
1136-                            matchCqUnitCount++;
1137-                        }
1138-                        raw += batchSize;
1139-                        scanCqUnitCount++;
1140-                        current += CQ_STORE_UNIT_SIZE;
1141-
1142-                        if (scanCqUnitCount >= messageStore.getMessageStoreConfig().getMaxConsumeQueueScan()) {
1143-                            sample = true;
1144-                            break;
1145-                        }
1146-
1147-                        if (matchCqUnitCount > messageStore.getMessageStoreConfig().getSampleCountThreshold()) {
1148-                            sample = true;
1149-                            break;
1150-                        }
1151-                    }

~~~

#### 5. bash

~~~
cd /testbed; cat store/src/test/java/org/apache/rocketmq/store/queue/ConsumeQueueTest.java | sed -n 17,420p
~~~

**Result 5**

~~~
exit code 0, 0.2s
package org.apache.rocketmq.store.queue;

import java.io.File;
import java.nio.ByteBuffer;
import java.util.Map;
import java.util.UUID;
import java.util.concurrent.ConcurrentHashMap;
import org.apache.rocketmq.common.BrokerConfig;
import org.apache.rocketmq.common.UtilAll;
import org.apache.rocketmq.common.attribute.CQType;
import org.apache.rocketmq.common.message.MessageDecoder;
import org.apache.rocketmq.common.message.MessageExtBrokerInner;
import org.apache.rocketmq.store.ConsumeQueueExt;
import org.apache.rocketmq.store.DefaultMessageStore;
import org.apache.rocketmq.store.DispatchRequest;
import org.apache.rocketmq.store.MessageFilter;
import org.apache.rocketmq.store.MessageStore;
import org.apache.rocketmq.store.config.MessageStoreConfig;
import org.apache.rocketmq.store.stats.BrokerStatsManager;
import org.junit.Assert;
import org.junit.Test;

import static java.util.concurrent.TimeUnit.SECONDS;
import static org.assertj.core.api.Assertions.assertThat;
import static org.assertj.core.api.Assertions.fail;
import static org.awaitility.Awaitility.await;

public class ConsumeQueueTest extends QueueTestBase {

    private static final String TOPIC = "StoreTest";
    private static final int QUEUE_ID = 0;
    private static final String STORE_PATH = "." + File.separator + "unit_test_store";
    private static final int COMMIT_LOG_FILE_SIZE = 1024 * 8;
    private static final int CQ_FILE_SIZE = 10 * 20;
    private static final int CQ_EXT_FILE_SIZE = 10 * (ConsumeQueueExt.CqExtUnit.MIN_EXT_UNIT_SIZE + 64);

    public MessageStoreConfig buildStoreConfig(int commitLogFileSize, int cqFileSize,
        boolean enableCqExt, int cqExtFileSize) {
        MessageStoreConfig messageStoreConfig = new MessageStoreConfig();
        messageStoreConfig.setMappedFileSizeCommitLog(commitLogFileSize);
        messageStoreConfig.setMappedFileSizeConsumeQueue(cqFileSize);
        messageStoreConfig.setMappedFileSizeConsumeQueueExt(cqExtFileSize);
        messageStoreConfig.setMessageIndexEnable(false);
        messageStoreConfig.setEnableConsumeQueueExt(enableCqExt);

        messageStoreConfig.setStorePathRootDir(STORE_PATH);
        messageStoreConfig.setStorePathCommitLog(STORE_PATH + File.separator + "commitlog");

        return messageStoreConfig;
    }

    protected DefaultMessageStore gen() throws Exception {
        MessageStoreConfig messageStoreConfig = buildStoreConfig(
            COMMIT_LOG_FILE_SIZE, CQ_FILE_SIZE, true, CQ_EXT_FILE_SIZE
        );

        BrokerConfig brokerConfig = new BrokerConfig();

        DefaultMessageStore master = new DefaultMessageStore(
            messageStoreConfig, new BrokerStatsManager(brokerConfig),
            (topic, queueId, logicOffset, tagsCode, msgStoreTime, filterBitMap, properties) -> {
            }, brokerConfig, new ConcurrentHashMap<>());

        assertThat(master.load()).isTrue();

        master.start();

        return master;
    }

    protected void putMsg(DefaultMessageStore messageStore) throws Exception {
        int totalMsgs = 200;
        for (int i = 0; i < totalMsgs; i++) {
            MessageExtBrokerInner message = buildMessage();
            message.setQueueId(0);
            switch (i % 3) {
                case 0:
                    message.setTags("TagA");
                    break;

                case 1:
                    message.setTags("TagB");
                    break;

                case 2:
                    message.setTags("TagC");
                    break;
            }
            message.setTagsCode(message.getTags().hashCode());
            message.setPropertiesString(MessageDecoder.messageProperties2String(message.getProperties()));
            messageStore.putMessage(message);
        }
        await().atMost(5, SECONDS).until(fullyDispatched(messageStore));
    }

    @Test
    public void testIterator() throws Exception {
        final int msgNum = 100;
        final int msgSize = 1000;
        MessageStore messageStore =  createMessageStore(null, true, null);
        messageStore.load();
        String topic = UUID.randomUUID().toString();
        //The initial min max offset, before and after the creation of consume queue
        Assert.assertEquals(0, messageStore.getMaxOffsetInQueue(topic, 0));
        Assert.assertEquals(0, messageStore.getMinOffsetInQueue(topic, 0));

        ConsumeQueueInterface consumeQueue = messageStore.getConsumeQueue(topic, 0);
        Assert.assertEquals(CQType.SimpleCQ, consumeQueue.getCQType());
        Assert.assertEquals(0, consumeQueue.getMaxOffsetInQueue());
        Assert.assertEquals(0, consumeQueue.getMinOffsetInQueue());
        Assert.assertEquals(0, messageStore.getMaxOffsetInQueue(topic, 0));
        Assert.assertEquals(0, messageStore.getMinOffsetInQueue(topic, 0));
        for (int i = 0; i < msgNum; i++) {
            DispatchRequest request = new DispatchRequest(consumeQueue.getTopic(), consumeQueue.getQueueId(), i * msgSize, msgSize, i,
                System.currentTimeMillis(), i, null, null, 0, 0, null);
            request.setBitMap(new byte[10]);
            messageStore.getQueueStore().putMessagePositionInfoWrapper(consumeQueue, request);
        }
        Assert.assertEquals(0, consumeQueue.getMinLogicOffset());
        Assert.assertEquals(0, consumeQueue.getMinOffsetInQueue());
        Assert.assertEquals(msgNum, consumeQueue.getMaxOffsetInQueue());
        Assert.assertEquals(msgNum, consumeQueue.getMessageTotalInQueue());
        //TO DO Should test it
        //Assert.assertEquals(100 * 100, consumeQueue.getMaxPhysicOffset());


        Assert.assertNull(consumeQueue.iterateFrom(-1));
        Assert.assertNull(consumeQueue.iterateFrom(msgNum));

        {
            CqUnit first = consumeQueue.getEarliestUnit();
            Assert.assertNotNull(first);
            Assert.assertEquals(0, first.getQueueOffset());
            Assert.assertEquals(msgSize, first.getSize());
            Assert.assertTrue(first.isTagsCodeValid());
        }
        {
            CqUnit last = consumeQueue.getLatestUnit();
            Assert.assertNotNull(last);
            Assert.assertEquals(msgNum - 1, last.getQueueOffset());
            Assert.assertEquals(msgSize, last.getSize());
            Assert.assertTrue(last.isTagsCodeValid());
        }

        for (int i = 0; i < msgNum; i++) {
            ReferredIterator<CqUnit> iterator = consumeQueue.iterateFrom(i);
            Assert.assertNotNull(iterator);
            long queueOffset = i;
            while (iterator.hasNext()) {
                CqUnit cqUnit =  iterator.next();
                Assert.assertEquals(queueOffset, cqUnit.getQueueOffset());
                Assert.assertEquals(queueOffset * msgSize, cqUnit.getPos());
                Assert.assertEquals(msgSize, cqUnit.getSize());
                Assert.assertTrue(cqUnit.isTagsCodeValid());
                Assert.assertEquals(queueOffset, cqUnit.getTagsCode());
                Assert.assertEquals(queueOffset, cqUnit.getValidTagsCodeAsLong().longValue());
                Assert.assertEquals(1, cqUnit.getBatchNum());
                Assert.assertNotNull(cqUnit.getCqExtUnit());
                ConsumeQueueExt.CqExtUnit cqExtUnit =  cqUnit.getCqExtUnit();
                Assert.assertEquals(queueOffset, cqExtUnit.getTagsCode());
                Assert.assertArrayEquals(new byte[10], cqExtUnit.getFilterBitMap());
                queueOffset++;
            }
            Assert.assertEquals(msgNum, queueOffset);
        }
        messageStore.getQueueStore().destroy(consumeQueue);
    }

    @Test
    public void testEstimateMessageCountInEmptyConsumeQueue() {
        DefaultMessageStore master = null;
        try {
            master = gen();
            ConsumeQueueInterface consumeQueue = master.findConsumeQueue(TOPIC, QUEUE_ID);
            MessageFilter filter = new MessageFilter() {
                @Override
                public boolean isMatchedByConsumeQueue(Long tagsCode, ConsumeQueueExt.CqExtUnit cqExtUnit) {
                    return tagsCode == "TagA".hashCode();
                }

                @Override
                public boolean isMatchedByCommitLog(ByteBuffer msgBuffer, Map<String, String> properties) {
                    return false;
                }
            };
            long estimation = consumeQueue.estimateMessageCount(0, 0, filter);
            Assert.assertEquals(-1, estimation);

            // test for illegal offset
            estimation = consumeQueue.estimateMessageCount(0, 100, filter);
            Assert.assertEquals(-1, estimation);
            estimation = consumeQueue.estimateMessageCount(100, 1000, filter);
            Assert.assertEquals(-1, estimation);
        } catch (Exception e) {
            e.printStackTrace();
            assertThat(Boolean.FALSE).isTrue();
        } finally {
            if (master != null) {
                master.shutdown();
                master.destroy();
            }
            UtilAll.deleteFile(new File(STORE_PATH));
        }
    }

    @Test
    public void testEstimateMessageCount() {
        DefaultMessageStore messageStore = null;
        try {
            messageStore = gen();
        } catch (Exception e) {
            e.printStackTrace();
            assertThat(Boolean.FALSE).isTrue();
        }

        try {
            try {
                putMsg(messageStore);
            } catch (Exception e) {
                fail("Failed to put message", e);
            }

            ConsumeQueueInterface cq = messageStore.findConsumeQueue(TOPIC, QUEUE_ID);
            MessageFilter filter = new MessageFilter() {
                @Override
                public boolean isMatchedByConsumeQueue(Long tagsCode, ConsumeQueueExt.CqExtUnit cqExtUnit) {
                    return tagsCode == "TagA".hashCode();
                }

                @Override
                public boolean isMatchedByCommitLog(ByteBuffer msgBuffer, Map<String, String> properties) {
                    return false;
                }
            };
            long estimation = cq.estimateMessageCount(0, 199, filter);
            Assert.assertEquals(67, estimation);

            // test for illegal offset
            estimation = cq.estimateMessageCount(0, 1000, filter);
            Assert.assertEquals(67, estimation);
            estimation = cq.estimateMessageCount(1000, 10000, filter);
            Assert.assertEquals(-1, estimation);
            estimation = cq.estimateMessageCount(100, 0, filter);
            Assert.assertEquals(-1, estimation);
        } finally {
            messageStore.shutdown();
            messageStore.destroy();
            UtilAll.deleteFile(new File(STORE_PATH));
        }
    }

    @Test
    public void testEstimateMessageCountSample() {
        DefaultMessageStore messageStore = null;
        try {
            messageStore = gen();
        } catch (Exception e) {
            e.printStackTrace();
            assertThat(Boolean.FALSE).isTrue();
        }

        try {
            try {
                putMsg(messageStore);
            } catch (Exception e) {
                fail("Failed to put message", e);
            }
            messageStore.getMessageStoreConfig().setSampleCountThreshold(10);
            messageStore.getMessageStoreConfig().setMaxConsumeQueueScan(20);
            ConsumeQueueInterface cq = messageStore.findConsumeQueue(TOPIC, QUEUE_ID);
            MessageFilter filter = new MessageFilter() {
                @Override
                public boolean isMatchedByConsumeQueue(Long tagsCode, ConsumeQueueExt.CqExtUnit cqExtUnit) {
                    return tagsCode == "TagA".hashCode();
                }

                @Override
                public boolean isMatchedByCommitLog(ByteBuffer msgBuffer, Map<String, String> properties) {
                    return false;
                }
            };
            long estimation = cq.estimateMessageCount(100, 150, filter);
            Assert.assertEquals(15, estimation);
        } finally {
            messageStore.shutdown();
            messageStore.destroy();
            UtilAll.deleteFile(new File(STORE_PATH));
        }
    }
}

~~~

#### 6. bash

~~~
cd /testbed; sed -n 17,400p test/src/test/java/org/apache/rocketmq/test/offset/LagCalculationIT.java; ls broker/src/test/java/org/apache/rocketmq/broker/metrics; sed -n 1625,1730p broker/src/main/java/org/apache/rocketmq/broker/processor/AdminBrokerProcessor.java
~~~

**Result 6**

~~~
exit code 0, 0.2s

package org.apache.rocketmq.test.offset;

import java.util.Collections;
import java.util.List;
import java.util.Map;
import java.util.concurrent.TimeUnit;
import org.apache.rocketmq.broker.BrokerController;
import org.apache.rocketmq.broker.filter.ConsumerFilterData;
import org.apache.rocketmq.broker.filter.ExpressionMessageFilter;
import org.apache.rocketmq.client.consumer.MessageSelector;
import org.apache.rocketmq.common.Pair;
import org.apache.rocketmq.common.message.Message;
import org.apache.rocketmq.common.message.MessageQueue;
import org.apache.rocketmq.logging.org.slf4j.Logger;
import org.apache.rocketmq.logging.org.slf4j.LoggerFactory;
import org.apache.rocketmq.remoting.protocol.admin.ConsumeStats;
import org.apache.rocketmq.remoting.protocol.admin.OffsetWrapper;
import org.apache.rocketmq.remoting.protocol.filter.FilterAPI;
import org.apache.rocketmq.remoting.protocol.heartbeat.SubscriptionData;
import org.apache.rocketmq.store.DefaultMessageFilter;
import org.apache.rocketmq.test.base.BaseConf;
import org.apache.rocketmq.test.client.rmq.RMQNormalConsumer;
import org.apache.rocketmq.test.client.rmq.RMQNormalProducer;
import org.apache.rocketmq.test.client.rmq.RMQSqlConsumer;
import org.apache.rocketmq.test.factory.ConsumerFactory;
import org.apache.rocketmq.test.listener.rmq.concurrent.RMQBlockListener;
import org.apache.rocketmq.test.message.MessageQueueMsg;
import org.apache.rocketmq.test.util.MQAdminTestUtils;
import org.junit.After;
import org.junit.Before;
import org.junit.FixMethodOrder;
import org.junit.Test;
import org.junit.runners.MethodSorters;

import static org.awaitility.Awaitility.await;
import static org.junit.Assert.assertEquals;

@FixMethodOrder(MethodSorters.NAME_ASCENDING)
public class LagCalculationIT extends BaseConf {
    private static final Logger LOGGER = LoggerFactory.getLogger(LagCalculationIT.class);
    private RMQNormalProducer producer = null;
    private RMQNormalConsumer consumer = null;
    private String topic = null;
    private RMQBlockListener blockListener = null;

    @Before
    public void setUp() {
        topic = initTopic();
        LOGGER.info(String.format("use topic: %s;", topic));
        for (BrokerController controller : brokerControllerList) {
            controller.getBrokerConfig().setLongPollingEnable(false);
            controller.getBrokerConfig().setShortPollingTimeMills(500);
            controller.getBrokerConfig().setEstimateAccumulation(true);
        }
        producer = getProducer(NAMESRV_ADDR, topic);
        blockListener = new RMQBlockListener(false);
        consumer = getConsumer(NAMESRV_ADDR, topic, "*", blockListener);
    }

    @After
    public void tearDown() {
        shutdown();
    }

    private Pair<Long, Long> getLag(List<MessageQueue> mqs) {
        long lag = 0;
        long pullLag = 0;
        for (BrokerController controller : brokerControllerList) {
            ConsumeStats consumeStats = MQAdminTestUtils.examineConsumeStats(controller.getBrokerAddr(), topic, consumer.getConsumerGroup());
            Map<MessageQueue, OffsetWrapper> offsetTable = consumeStats.getOffsetTable();
            for (MessageQueue mq : mqs) {
                if (mq.getBrokerName().equals(controller.getBrokerConfig().getBrokerName())) {
                    long brokerOffset = controller.getMessageStore().getMaxOffsetInQueue(topic, mq.getQueueId());

                    long consumerOffset = controller.getConsumerOffsetManager().queryOffset(consumer.getConsumerGroup(),
                        topic, mq.getQueueId());
                    long pullOffset =
                        controller.getConsumerOffsetManager().queryPullOffset(consumer.getConsumerGroup(),
                            topic, mq.getQueueId());
                    OffsetWrapper offsetWrapper = offsetTable.get(mq);
                    assertEquals(brokerOffset, offsetWrapper.getBrokerOffset());
                    if (offsetWrapper.getConsumerOffset() != consumerOffset || offsetWrapper.getPullOffset() != pullOffset) {
                        return new Pair<>(-1L, -1L);
                    }
                    lag += brokerOffset - consumerOffset;
                    pullLag += brokerOffset - pullOffset;
                }
            }
        }
        return new Pair<>(lag, pullLag);
    }

    public void waitForFullyDispatched() {
        await().atMost(5, TimeUnit.SECONDS).until(() -> {
            for (BrokerController controller : brokerControllerList) {
                if (controller.getMessageStore().dispatchBehindBytes() != 0) {
                    return false;
                }
            }
            return true;
        });
    }

    @Test
    public void testCalculateLag() {
        int msgSize = 10;
        List<MessageQueue> mqs = producer.getMessageQueue();
        MessageQueueMsg mqMsgs = new MessageQueueMsg(mqs, msgSize);

        producer.send(mqMsgs.getMsgsWithMQ());
        waitForFullyDispatched();
        consumer.getListener().waitForMessageConsume(producer.getAllMsgBody(), CONSUME_TIME);
        consumer.getConsumer().getDefaultMQPushConsumerImpl().persistConsumerOffset();

        // wait for consume all msgs
        await().atMost(5, TimeUnit.SECONDS).until(() -> {
            Pair<Long, Long> lag = getLag(mqs);
            return lag.getObject1() == 0 && lag.getObject2() == 0;
        });

        blockListener.setBlock(true);
        consumer.clearMsg();
        producer.clearMsg();
        producer.send(mqMsgs.getMsgsWithMQ());
        waitForFullyDispatched();

        // wait for pull all msgs
        await().atMost(5, TimeUnit.SECONDS).until(() -> {
            Pair<Long, Long> lag = getLag(mqs);
            return lag.getObject1() == producer.getAllMsgBody().size() && lag.getObject2() == 0;
        });

        blockListener.setBlock(false);
        consumer.getListener().waitForMessageConsume(producer.getAllMsgBody(), CONSUME_TIME);
        consumer.shutdown();
        producer.clearMsg();
        producer.send(mqMsgs.getMsgsWithMQ());
        waitForFullyDispatched();

        Pair<Long, Long> lag = getLag(mqs);
        assertEquals(producer.getAllMsgBody().size(), (long) lag.getObject1());
        assertEquals(producer.getAllMsgBody().size(), (long) lag.getObject2());
    }

    @Test
    public void testEstimateLag() throws Exception {
        int msgNoTagSize = 80;
        int msgWithTagSize = 20;
        int repeat = 2;
        String tag = "TAG_FOR_TEST_ESTIMATE";
        String sql = "TAGS = 'TAG_FOR_TEST_ESTIMATE' And value < " + repeat / 2;
        MessageSelector selector = MessageSelector.bySql(sql);
        RMQBlockListener sqlListener = new RMQBlockListener(true);
        RMQSqlConsumer sqlConsumer = ConsumerFactory.getRMQSqlConsumer(NAMESRV_ADDR, initConsumerGroup(), topic, selector, sqlListener);
        RMQBlockListener tagListener = new RMQBlockListener(true);
        RMQNormalConsumer tagConsumer = getConsumer(NAMESRV_ADDR, topic, tag, tagListener);
        // wait for building filter data
        await().atMost(5, TimeUnit.SECONDS).until(() -> sqlListener.isBlocked() && tagListener.isBlocked());

        List<MessageQueue> mqs = producer.getMessageQueue();
        for (int i = 0; i < repeat; i++) {
            MessageQueueMsg mqMsgs = new MessageQueueMsg(mqs, msgNoTagSize);
            Map<MessageQueue, List<Object>> msgMap = mqMsgs.getMsgsWithMQ();
            mqMsgs = new MessageQueueMsg(mqs, msgWithTagSize, tag);
            Map<MessageQueue, List<Object>> msgWithTagMap = mqMsgs.getMsgsWithMQ();
            int finalI = i;
            msgMap.forEach((mq, msgList) -> {
                List<Object> msgWithTagList = msgWithTagMap.get(mq);
                for (Object o : msgWithTagList) {
                    ((Message) o).putUserProperty("value", String.valueOf(finalI));
                }
                msgList.addAll(msgWithTagList);
                Collections.shuffle(msgList);
            });
            producer.send(msgMap);
        }

        // test lag estimation for tag consumer
        for (BrokerController controller : brokerControllerList) {
            for (MessageQueue mq : mqs) {
                if (mq.getBrokerName().equals(controller.getBrokerConfig().getBrokerName())) {
                    long brokerOffset = controller.getMessageStore().getMaxOffsetInQueue(topic, mq.getQueueId());
                    long estimateMessageCount = controller.getMessageStore()
                        .estimateMessageCount(topic, mq.getQueueId(), 0, brokerOffset,
                            new DefaultMessageFilter(FilterAPI.buildSubscriptionData(topic, tag)));
                    assertEquals(repeat * msgWithTagSize, estimateMessageCount);
                }
            }
        }

        // test lag estimation for sql consumer
        for (BrokerController controller : brokerControllerList) {
            for (MessageQueue mq : mqs) {
                if (mq.getBrokerName().equals(controller.getBrokerConfig().getBrokerName())) {
                    long brokerOffset = controller.getMessageStore().getMaxOffsetInQueue(topic, mq.getQueueId());
                    SubscriptionData subscriptionData = controller.getConsumerManager().findSubscriptionData(sqlConsumer.getConsumerGroup(), topic);
                    ConsumerFilterData consumerFilterData = controller.getConsumerFilterManager().get(topic, sqlConsumer.getConsumerGroup());
                    long estimateMessageCount = controller.getMessageStore()
                        .estimateMessageCount(topic, mq.getQueueId(), 0, brokerOffset,
                            new ExpressionMessageFilter(subscriptionData, consumerFilterData, controller.getConsumerFilterManager()));
                    assertEquals(repeat / 2 * msgWithTagSize, estimateMessageCount);
                }
            }
        }

        sqlConsumer.shutdown();
        tagConsumer.shutdown();
    }
}
BrokerMetricsManagerTest.java
    private RemotingCommand getConsumeStats(ChannelHandlerContext ctx,
        RemotingCommand request) throws RemotingCommandException {
        final RemotingCommand response = RemotingCommand.createResponseCommand(null);
        final GetConsumeStatsRequestHeader requestHeader =
            (GetConsumeStatsRequestHeader) request.decodeCommandCustomHeader(GetConsumeStatsRequestHeader.class);

        ConsumeStats consumeStats = new ConsumeStats();

        Set<String> topics = new HashSet<>();
        if (UtilAll.isBlank(requestHeader.getTopic())) {
            topics = this.brokerController.getConsumerOffsetManager().whichTopicByConsumer(requestHeader.getConsumerGroup());
        } else {
            topics.add(requestHeader.getTopic());
        }

        for (String topic : topics) {
            TopicConfig topicConfig = this.brokerController.getTopicConfigManager().selectTopicConfig(topic);
            if (null == topicConfig) {
                LOGGER.warn("AdminBrokerProcessor#getConsumeStats: topic config does not exist, topic={}", topic);
                continue;
            }

            TopicQueueMappingDetail mappingDetail = this.brokerController.getTopicQueueMappingManager().getTopicQueueMapping(topic);

            {
                SubscriptionData findSubscriptionData =
                    this.brokerController.getConsumerManager().findSubscriptionData(requestHeader.getConsumerGroup(), topic);

                if (null == findSubscriptionData
                    && this.brokerController.getConsumerManager().findSubscriptionDataCount(requestHeader.getConsumerGroup()) > 0) {
                    LOGGER.warn(
                        "AdminBrokerProcessor#getConsumeStats: topic does not exist in consumer group's subscription, "
                            + "topic={}, consumer group={}", topic, requestHeader.getConsumerGroup());
                    continue;
                }
            }

            for (int i = 0; i < topicConfig.getReadQueueNums(); i++) {
                MessageQueue mq = new MessageQueue();
                mq.setTopic(topic);
                mq.setBrokerName(this.brokerController.getBrokerConfig().getBrokerName());
                mq.setQueueId(i);

                OffsetWrapper offsetWrapper = new OffsetWrapper();

                long brokerOffset = this.brokerController.getMessageStore().getMaxOffsetInQueue(topic, i);
                if (brokerOffset < 0) {
                    brokerOffset = 0;
                }

                long consumerOffset = this.brokerController.getConsumerOffsetManager().queryOffset(
                    requestHeader.getConsumerGroup(), topic, i);

                // the consumerOffset cannot be zero for static topic because of the "double read check" strategy
                // just remain the logic for dynamic topic
                // maybe we should remove it in the future
                if (mappingDetail == null) {
                    if (consumerOffset < 0) {
                        consumerOffset = 0;
                    }
                }

                long pullOffset = this.brokerController.getConsumerOffsetManager().queryPullOffset(
                    requestHeader.getConsumerGroup(), topic, i);

                offsetWrapper.setBrokerOffset(brokerOffset);
                offsetWrapper.setConsumerOffset(consumerOffset);
                offsetWrapper.setPullOffset(Math.max(consumerOffset, pullOffset));

                long timeOffset = consumerOffset - 1;
                if (timeOffset >= 0) {
                    long lastTimestamp = this.brokerController.getMessageStore().getMessageStoreTimeStamp(topic, i, timeOffset);
                    if (lastTimestamp > 0) {
                        offsetWrapper.setLastTimestamp(lastTimestamp);
                    }
                }

                consumeStats.getOffsetTable().put(mq, offsetWrapper);
            }

            double consumeTps = this.brokerController.getBrokerStatsManager().tpsGroupGetNums(requestHeader.getConsumerGroup(), topic);

            consumeTps += consumeStats.getConsumeTps();
            consumeStats.setConsumeTps(consumeTps);
        }

        byte[] body = consumeStats.encode();
        response.setBody(body);
        response.setCode(ResponseCode.SUCCESS);
        response.setRemark(null);
        return response;
    }

    private RemotingCommand getAllConsumerOffset(ChannelHandlerContext ctx, RemotingCommand request) {
        final RemotingCommand response = RemotingCommand.createResponseCommand(null);

        String content = this.brokerController.getConsumerOffsetManager().encode();
        if (content != null && content.length() > 0) {
            try {
                response.setBody(content.getBytes(MixAll.DEFAULT_CHARSET));
            } catch (UnsupportedEncodingException e) {
                LOGGER.error("get all consumer offset from master error.", e);

                response.setCode(ResponseCode.SYSTEM_ERROR);
                response.setRemark("UnsupportedEncodingException " + e.getMessage());
                return response;

~~~

#### 7. bash

~~~
cd /testbed; F=$(find . -name "FilterAPI*.java"); echo $F; for f in $F; do sed -n 17,200p $f; done; sed -n 17,100p $(find . -name SimpleSubscriptionData.java); grep -rn "FilterAPI\.\|SimpleSubscriptionData(" --include=*.java . | grep -v import
~~~

**Result 7**

~~~
exit code 0, 0.3s
./remoting/src/main/java/org/apache/rocketmq/remoting/protocol/filter/FilterAPI.java ./remoting/src/test/java/org/apache/rocketmq/remoting/protocol/filter/FilterAPITest.java
package org.apache.rocketmq.remoting.protocol.filter;

import org.apache.commons.lang3.StringUtils;
import org.apache.rocketmq.common.filter.ExpressionType;
import org.apache.rocketmq.remoting.protocol.heartbeat.SubscriptionData;

import java.util.Arrays;

public class FilterAPI {

    public static SubscriptionData buildSubscriptionData(String topic, String subString) throws Exception {
        final SubscriptionData subscriptionData = new SubscriptionData();
        subscriptionData.setTopic(topic);
        subscriptionData.setSubString(subString);

        if (StringUtils.isEmpty(subString) || subString.equals(SubscriptionData.SUB_ALL)) {
            subscriptionData.setSubString(SubscriptionData.SUB_ALL);
            return subscriptionData;
        }
        String[] tags = subString.split("\\|\\|");
        if (tags.length > 0) {
            Arrays.stream(tags).map(String::trim).filter(tag -> !tag.isEmpty()).forEach(tag -> {
                subscriptionData.getTagsSet().add(tag);
                subscriptionData.getCodeSet().add(tag.hashCode());
            });
        } else {
            throw new Exception("subString split error");
        }

        return subscriptionData;
    }

    public static SubscriptionData build(final String topic, final String subString,
        final String type) throws Exception {
        if (ExpressionType.TAG.equals(type) || type == null) {
            return buildSubscriptionData(topic, subString);
        }

        if (StringUtils.isEmpty(subString)) {
            throw new IllegalArgumentException("Expression can't be null! " + type);
        }

        SubscriptionData subscriptionData = new SubscriptionData();
        subscriptionData.setTopic(topic);
        subscriptionData.setSubString(subString);
        subscriptionData.setExpressionType(type);

        return subscriptionData;
    }
}

package org.apache.rocketmq.remoting.protocol.filter;

import java.util.HashSet;
import java.util.Set;
import org.apache.rocketmq.common.filter.ExpressionType;
import org.apache.rocketmq.remoting.protocol.heartbeat.SubscriptionData;
import org.junit.Test;

import static org.assertj.core.api.Assertions.assertThat;

public class FilterAPITest {
    private String topic = "FooBar";
    private String group = "FooBarGroup";
    private String subString = "TAG1 || Tag2 || tag3";

    @Test
    public void testBuildSubscriptionData() throws Exception {
        SubscriptionData subscriptionData =
                FilterAPI.buildSubscriptionData(topic, subString);
        assertThat(subscriptionData.getTopic()).isEqualTo(topic);
        assertThat(subscriptionData.getSubString()).isEqualTo(subString);
        String[] tags = subString.split("\\|\\|");
        Set<String> tagSet = new HashSet<>();
        for (String tag : tags) {
            tagSet.add(tag.trim());
        }
        assertThat(subscriptionData.getTagsSet()).isEqualTo(tagSet);
    }

    @Test
    public void testBuildTagSome() {
        try {
            SubscriptionData subscriptionData = FilterAPI.build(
                    "TOPIC", "A || B", ExpressionType.TAG
            );

            assertThat(subscriptionData).isNotNull();
            assertThat(subscriptionData.getTopic()).isEqualTo("TOPIC");
            assertThat(subscriptionData.getSubString()).isEqualTo("A || B");
            assertThat(ExpressionType.isTagType(subscriptionData.getExpressionType())).isTrue();

            assertThat(subscriptionData.getTagsSet()).isNotNull();
            assertThat(subscriptionData.getTagsSet()).containsExactlyInAnyOrder("A", "B");
        } catch (Exception e) {
            e.printStackTrace();
            assertThat(Boolean.FALSE).isTrue();
        }
    }

    @Test
    public void testBuildSQL() {
        try {
            SubscriptionData subscriptionData = FilterAPI.build(
                    "TOPIC", "a is not null", ExpressionType.SQL92
            );

            assertThat(subscriptionData).isNotNull();
            assertThat(subscriptionData.getTopic()).isEqualTo("TOPIC");
            assertThat(subscriptionData.getExpressionType()).isEqualTo(ExpressionType.SQL92);
        } catch (Exception e) {
            e.printStackTrace();
            assertThat(Boolean.FALSE).isTrue();
        }
    }

    @Test(expected = IllegalArgumentException.class)
    public void testBuildSQLWithNullSubString() throws Exception {
        FilterAPI.build("TOPIC", null, ExpressionType.SQL92);
    }
}

package org.apache.rocketmq.remoting.protocol.subscription;

import com.google.common.base.MoreObjects;
import java.util.Objects;

public class SimpleSubscriptionData {
    private String topic;
    private String expressionType;
    private String expression;
    private long version;

    public SimpleSubscriptionData(String topic, String expressionType, String expression, long version) {
        this.topic = topic;
        this.expressionType = expressionType;
        this.expression = expression;
        this.version = version;
    }

    public String getTopic() {
        return topic;
    }

    public void setTopic(String topic) {
        this.topic = topic;
    }

    public String getExpressionType() {
        return expressionType;
    }

    public void setExpressionType(String expressionType) {
        this.expressionType = expressionType;
    }

    public String getExpression() {
        return expression;
    }

    public void setExpression(String expression) {
        this.expression = expression;
    }

    public long getVersion() {
        return version;
    }

    public void setVersion(long version) {
        this.version = version;
    }

    @Override public boolean equals(Object o) {
        if (this == o) {
            return true;
        }
        if (o == null || getClass() != o.getClass()) {
            return false;
        }
        SimpleSubscriptionData that = (SimpleSubscriptionData) o;
        return version == that.version && Objects.equals(topic, that.topic);
    }

    @Override public int hashCode() {
        return Objects.hash(topic, version);
    }

    @Override public String toString() {
        return MoreObjects.toStringHelper(this)
            .add("topic", topic)
            .add("expressionType", expressionType)
            .add("expression", expression)
            .add("version", version)
            .toString();
    }
}
./proxy/src/main/java/org/apache/rocketmq/proxy/grpc/v2/consumer/ReceiveMessageActivity.java:112:                subscriptionData = FilterAPI.build(topic, filterExpression.getExpression(),
./proxy/src/main/java/org/apache/rocketmq/proxy/grpc/v2/client/ClientActivity.java:410:            return FilterAPI.build(topicName, expression, expressionType);
./proxy/src/test/java/org/apache/rocketmq/proxy/remoting/channel/RemotingChannelTest.java:67:        this.subscriptionData.add(FilterAPI.buildSubscriptionData("topic", "subTag"));
./proxy/src/test/java/org/apache/rocketmq/proxy/processor/ConsumerProcessorTest.java:127:            FilterAPI.build(TOPIC, tag, ExpressionType.TAG),
./proxy/src/test/java/org/apache/rocketmq/proxy/common/utils/FilterUtilTest.java:29:        SubscriptionData subscriptionData = FilterAPI.buildSubscriptionData("", "tagA");
./proxy/src/test/java/org/apache/rocketmq/proxy/common/utils/FilterUtilTest.java:35:        SubscriptionData subscriptionData = FilterAPI.buildSubscriptionData("", "tagA");
./proxy/src/test/java/org/apache/rocketmq/proxy/common/utils/FilterUtilTest.java:41:        SubscriptionData subscriptionData = FilterAPI.buildSubscriptionData("", "*");
./proxy/src/test/java/org/apache/rocketmq/proxy/common/utils/FilterUtilTest.java:47:        SubscriptionData subscriptionData = FilterAPI.buildSubscriptionData("", "tagA");
./proxy/src/test/java/org/apache/rocketmq/proxy/service/sysmessage/HeartbeatSyncerTest.java:184:            Sets.newHashSet(FilterAPI.buildSubscriptionData("topic", "tag"))
./proxy/src/test/java/org/apache/rocketmq/proxy/service/sysmessage/HeartbeatSyncerTest.java:226:        subscriptionDataSet.add(FilterAPI.buildSubscriptionData("topic", "tagSub"));
./proxy/src/test/java/org/apache/rocketmq/proxy/service/sysmessage/HeartbeatSyncerTest.java:228:        subscriptionDataSet2.add(FilterAPI.buildSubscriptionData("topic2", "tagSub2"));
./remoting/src/main/java/org/apache/rocketmq/remoting/protocol/subscription/SimpleSubscriptionData.java:29:    public SimpleSubscriptionData(String topic, String expressionType, String expression, long version) {
./remoting/src/test/java/org/apache/rocketmq/remoting/protocol/filter/FilterAPITest.java:36:                FilterAPI.buildSubscriptionData(topic, subString);
./remoting/src/test/java/org/apache/rocketmq/remoting/protocol/filter/FilterAPITest.java:50:            SubscriptionData subscriptionData = FilterAPI.build(
./remoting/src/test/java/org/apache/rocketmq/remoting/protocol/filter/FilterAPITest.java:70:            SubscriptionData subscriptionData = FilterAPI.build(
./remoting/src/test/java/org/apache/rocketmq/remoting/protocol/filter/FilterAPITest.java:85:        FilterAPI.build("TOPIC", null, ExpressionType.SQL92);
./broker/src/main/java/org/apache/rocketmq/broker/processor/PullMessageProcessor.java:394:                subscriptionData = FilterAPI.build(
./broker/src/main/java/org/apache/rocketmq/broker/processor/PopMessageProcessor.java:295:                SubscriptionData subscriptionData = FilterAPI.build(requestHeader.getTopic(), requestHeader.getExp(), requestHeader.getExpType());
./broker/src/main/java/org/apache/rocketmq/broker/processor/PopMessageProcessor.java:300:                SubscriptionData retrySubscriptionData = FilterAPI.build(retryTopic, SubscriptionData.SUB_ALL, requestHeader.getExpType());
./broker/src/main/java/org/apache/rocketmq/broker/processor/PopMessageProcessor.java:329:                SubscriptionData subscriptionData = FilterAPI.build(requestHeader.getTopic(), "*", ExpressionType.TAG);
./broker/src/main/java/org/apache/rocketmq/broker/processor/PopMessageProcessor.java:334:                SubscriptionData retrySubscriptionData = FilterAPI.build(retryTopic, "*", ExpressionType.TAG);
./broker/src/test/java/org/apache/rocketmq/broker/filter/ConsumerFilterManagerTest.java:156:                    FilterAPI.build(
./test/src/test/java/org/apache/rocketmq/test/offset/LagCalculationIT.java:202:                            new DefaultMessageFilter(FilterAPI.buildSubscriptionData(topic, tag)));
./client/src/main/java/org/apache/rocketmq/client/impl/consumer/RebalanceImpl.java:579:                    SubscriptionData subscriptionData = FilterAPI.buildSubscriptionData(retryTopic, SubscriptionData.SUB_ALL);
./client/src/main/java/org/apache/rocketmq/client/impl/consumer/DefaultMQPushConsumerImpl.java:1190:                    SubscriptionData subscriptionData = FilterAPI.buildSubscriptionData(topic, subString);
./client/src/main/java/org/apache/rocketmq/client/impl/consumer/DefaultMQPushConsumerImpl.java:1204:                    SubscriptionData subscriptionData = FilterAPI.buildSubscriptionData(retryTopic, SubscriptionData.SUB_ALL);
./client/src/main/java/org/apache/rocketmq/client/impl/consumer/DefaultMQPushConsumerImpl.java:1238:            SubscriptionData subscriptionData = FilterAPI.buildSubscriptionData(topic, subExpression);
./client/src/main/java/org/apache/rocketmq/client/impl/consumer/DefaultMQPushConsumerImpl.java:1250:            SubscriptionData subscriptionData = FilterAPI.buildSubscriptionData(topic, SubscriptionData.SUB_ALL);
./client/src/main/java/org/apache/rocketmq/client/impl/consumer/DefaultMQPushConsumerImpl.java:1271:            SubscriptionData subscriptionData = FilterAPI.build(topic,
./client/src/main/java/org/apache/rocketmq/client/impl/consumer/DefaultLitePullConsumerImpl.java:496:            SubscriptionData subscriptionData = FilterAPI.buildSubscriptionData(topic, subExpression);
./client/src/main/java/org/apache/rocketmq/client/impl/consumer/DefaultLitePullConsumerImpl.java:523:            SubscriptionData subscriptionData = FilterAPI.buildSubscriptionData(topic, subExpression);
./client/src/main/java/org/apache/rocketmq/client/impl/consumer/DefaultLitePullConsumerImpl.java:546:            SubscriptionData subscriptionData = FilterAPI.build(topic,
./client/src/main/java/org/apache/rocketmq/client/impl/consumer/DefaultLitePullConsumerImpl.java:963:                        subscriptionData = FilterAPI.buildSubscriptionData(topic, subExpression4Assign);
./client/src/main/java/org/apache/rocketmq/client/impl/consumer/DefaultMQPullConsumerImpl.java:208:            return FilterAPI.buildSubscriptionData(mq.getTopic(), subExpression);
./client/src/main/java/org/apache/rocketmq/client/impl/consumer/DefaultMQPullConsumerImpl.java:222:            return FilterAPI.build(mq.getTopic(),
./client/src/main/java/org/apache/rocketmq/client/impl/consumer/DefaultMQPullConsumerImpl.java:304:                SubscriptionData subscriptionData = FilterAPI.buildSubscriptionData(topic, SubscriptionData.SUB_ALL);
./client/src/main/java/org/apache/rocketmq/client/impl/consumer/DefaultMQPullConsumerImpl.java:367:                        ms = FilterAPI.buildSubscriptionData(t, SubscriptionData.SUB_ALL);
./client/src/main/java/org/apache/rocketmq/client/impl/consumer/DefaultMQPullConsumerImpl.java:785:                    SubscriptionData subscriptionData = FilterAPI.buildSubscriptionData(topic, SubscriptionData.SUB_ALL);

~~~

#### 8. bash

~~~
cd /testbed; sed -n 35,175p broker/src/main/java/org/apache/rocketmq/broker/filter/ExpressionMessageFilter.java; sed -n 60,330p broker/src/main/java/org/apache/rocketmq/broker/filter/ConsumerFilterManager.java
~~~

**Result 8**

~~~
exit code 0, 0.1s
    protected static final Logger log = LoggerFactory.getLogger(LoggerName.FILTER_LOGGER_NAME);

    protected final SubscriptionData subscriptionData;
    protected final ConsumerFilterData consumerFilterData;
    protected final ConsumerFilterManager consumerFilterManager;
    protected final boolean bloomDataValid;

    public ExpressionMessageFilter(SubscriptionData subscriptionData, ConsumerFilterData consumerFilterData,
        ConsumerFilterManager consumerFilterManager) {
        this.subscriptionData = subscriptionData;
        this.consumerFilterData = consumerFilterData;
        this.consumerFilterManager = consumerFilterManager;
        if (consumerFilterData == null) {
            bloomDataValid = false;
            return;
        }
        BloomFilter bloomFilter = this.consumerFilterManager.getBloomFilter();
        if (bloomFilter != null && bloomFilter.isValid(consumerFilterData.getBloomFilterData())) {
            bloomDataValid = true;
        } else {
            bloomDataValid = false;
        }
    }

    @Override
    public boolean isMatchedByConsumeQueue(Long tagsCode, ConsumeQueueExt.CqExtUnit cqExtUnit) {
        if (null == subscriptionData) {
            return true;
        }

        if (subscriptionData.isClassFilterMode()) {
            return true;
        }

        // by tags code.
        if (ExpressionType.isTagType(subscriptionData.getExpressionType())) {

            if (tagsCode == null) {
                return true;
            }

            if (subscriptionData.getSubString().equals(SubscriptionData.SUB_ALL)) {
                return true;
            }

            return subscriptionData.getCodeSet().contains(tagsCode.intValue());
        } else {
            // no expression or no bloom
            if (consumerFilterData == null || consumerFilterData.getExpression() == null
                || consumerFilterData.getCompiledExpression() == null || consumerFilterData.getBloomFilterData() == null) {
                return true;
            }

            // message is before consumer
            if (cqExtUnit == null || !consumerFilterData.isMsgInLive(cqExtUnit.getMsgStoreTime())) {
                log.debug("Pull matched because not in live: {}, {}", consumerFilterData, cqExtUnit);
                return true;
            }

            byte[] filterBitMap = cqExtUnit.getFilterBitMap();
            BloomFilter bloomFilter = this.consumerFilterManager.getBloomFilter();
            if (filterBitMap == null || !this.bloomDataValid
                || filterBitMap.length * Byte.SIZE != consumerFilterData.getBloomFilterData().getBitNum()) {
                return true;
            }

            BitsArray bitsArray = null;
            try {
                bitsArray = BitsArray.create(filterBitMap);
                boolean ret = bloomFilter.isHit(consumerFilterData.getBloomFilterData(), bitsArray);
                log.debug("Pull {} by bit map:{}, {}, {}", ret, consumerFilterData, bitsArray, cqExtUnit);
                return ret;
            } catch (Throwable e) {
                log.error("bloom filter error, sub=" + subscriptionData
                    + ", filter=" + consumerFilterData + ", bitMap=" + bitsArray, e);
            }
        }

        return true;
    }

    @Override
    public boolean isMatchedByCommitLog(ByteBuffer msgBuffer, Map<String, String> properties) {
        if (subscriptionData == null) {
            return true;
        }

        if (subscriptionData.isClassFilterMode()) {
            return true;
        }

        if (ExpressionType.isTagType(subscriptionData.getExpressionType())) {
            return true;
        }

        ConsumerFilterData realFilterData = this.consumerFilterData;
        Map<String, String> tempProperties = properties;

        // no expression
        if (realFilterData == null || realFilterData.getExpression() == null
            || realFilterData.getCompiledExpression() == null) {
            return true;
        }

        if (tempProperties == null && msgBuffer != null) {
            tempProperties = MessageDecoder.decodeProperties(msgBuffer);
        }

        Object ret = null;
        try {
            MessageEvaluationContext context = new MessageEvaluationContext(tempProperties);

            ret = realFilterData.getCompiledExpression().evaluate(context);
        } catch (Throwable e) {
            log.error("Message Filter error, " + realFilterData + ", " + tempProperties, e);
        }

        log.debug("Pull eval result: {}, {}, {}", ret, realFilterData, tempProperties);

        if (ret == null || !(ret instanceof Boolean)) {
            return false;
        }

        return (Boolean) ret;
    }

}
    public ConsumerFilterManager(BrokerController brokerController) {
        this.brokerController = brokerController;
        this.bloomFilter = BloomFilter.createByFn(
            brokerController.getBrokerConfig().getMaxErrorRateOfBloomFilter(),
            brokerController.getBrokerConfig().getExpectConsumerNumUseFilter()
        );
        // then set bit map length of store config.
        brokerController.getMessageStoreConfig().setBitMapLengthConsumeQueueExt(
            this.bloomFilter.getM()
        );
    }

    /**
     * Build consumer filter data.Be care, bloom filter data is not included.
     *
     * @return maybe null
     */
    public static ConsumerFilterData build(final String topic, final String consumerGroup,
        final String expression, final String type,
        final long clientVersion) {
        if (ExpressionType.isTagType(type)) {
            return null;
        }

        ConsumerFilterData consumerFilterData = new ConsumerFilterData();
        consumerFilterData.setTopic(topic);
        consumerFilterData.setConsumerGroup(consumerGroup);
        consumerFilterData.setBornTime(System.currentTimeMillis());
        consumerFilterData.setDeadTime(0);
        consumerFilterData.setExpression(expression);
        consumerFilterData.setExpressionType(type);
        consumerFilterData.setClientVersion(clientVersion);
        try {
            consumerFilterData.setCompiledExpression(
                FilterFactory.INSTANCE.get(type).compile(expression)
            );
        } catch (Throwable e) {
            log.error("parse error: expr={}, topic={}, group={}, error={}", expression, topic, consumerGroup, e.getMessage());
            return null;
        }

        return consumerFilterData;
    }

    public void register(final String consumerGroup, final Collection<SubscriptionData> subList) {
        for (SubscriptionData subscriptionData : subList) {
            register(
                subscriptionData.getTopic(),
                consumerGroup,
                subscriptionData.getSubString(),
                subscriptionData.getExpressionType(),
                subscriptionData.getSubVersion()
            );
        }

        // make illegal topic dead.
        Collection<ConsumerFilterData> groupFilterData = getByGroup(consumerGroup);

        Iterator<ConsumerFilterData> iterator = groupFilterData.iterator();
        while (iterator.hasNext()) {
            ConsumerFilterData filterData = iterator.next();

            boolean exist = false;
            for (SubscriptionData subscriptionData : subList) {
                if (subscriptionData.getTopic().equals(filterData.getTopic())) {
                    exist = true;
                    break;
                }
            }

            if (!exist && !filterData.isDead()) {
                filterData.setDeadTime(System.currentTimeMillis());
                log.info("Consumer filter changed: {}, make illegal topic dead:{}", consumerGroup, filterData);
            }
        }
    }

    public boolean register(final String topic, final String consumerGroup, final String expression,
        final String type, final long clientVersion) {
        if (ExpressionType.isTagType(type)) {
            return false;
        }

        if (expression == null || expression.length() == 0) {
            return false;
        }

        FilterDataMapByTopic filterDataMapByTopic = this.filterDataByTopic.get(topic);

        if (filterDataMapByTopic == null) {
            FilterDataMapByTopic temp = new FilterDataMapByTopic(topic);
            FilterDataMapByTopic prev = this.filterDataByTopic.putIfAbsent(topic, temp);
            filterDataMapByTopic = prev != null ? prev : temp;
        }

        BloomFilterData bloomFilterData = bloomFilter.generate(consumerGroup + "#" + topic);

        return filterDataMapByTopic.register(consumerGroup, expression, type, bloomFilterData, clientVersion);
    }

    public void unRegister(final String consumerGroup) {
        for (Entry<String, FilterDataMapByTopic> entry : filterDataByTopic.entrySet()) {
            entry.getValue().unRegister(consumerGroup);
        }
    }

    public ConsumerFilterData get(final String topic, final String consumerGroup) {
        if (!this.filterDataByTopic.containsKey(topic)) {
            return null;
        }
        if (this.filterDataByTopic.get(topic).getGroupFilterData().isEmpty()) {
            return null;
        }

        return this.filterDataByTopic.get(topic).getGroupFilterData().get(consumerGroup);
    }

    public Collection<ConsumerFilterData> getByGroup(final String consumerGroup) {
        Collection<ConsumerFilterData> ret = new HashSet<>();

        Iterator<FilterDataMapByTopic> topicIterator = this.filterDataByTopic.values().iterator();
        while (topicIterator.hasNext()) {
            FilterDataMapByTopic filterDataMapByTopic = topicIterator.next();

            Iterator<ConsumerFilterData> filterDataIterator = filterDataMapByTopic.getGroupFilterData().values().iterator();

            while (filterDataIterator.hasNext()) {
                ConsumerFilterData filterData = filterDataIterator.next();

                if (filterData.getConsumerGroup().equals(consumerGroup)) {
                    ret.add(filterData);
                }
            }
        }

        return ret;
    }

    public final Collection<ConsumerFilterData> get(final String topic) {
        if (!this.filterDataByTopic.containsKey(topic)) {
            return null;
        }
        if (this.filterDataByTopic.get(topic).getGroupFilterData().isEmpty()) {
            return null;
        }

        return this.filterDataByTopic.get(topic).getGroupFilterData().values();
    }

    public BloomFilter getBloomFilter() {
        return bloomFilter;
    }

    @Override
    public String encode() {
        return encode(false);
    }

    @Override
    public String configFilePath() {
        if (this.brokerController != null) {
            return BrokerPathConfigHelper.getConsumerFilterPath(
                this.brokerController.getMessageStoreConfig().getStorePathRootDir()
            );
        }
        return BrokerPathConfigHelper.getConsumerFilterPath("./unit_test");
    }

    @Override
    public void decode(final String jsonString) {
        ConsumerFilterManager load = RemotingSerializable.fromJson(jsonString, ConsumerFilterManager.class);
        if (load != null && load.filterDataByTopic != null) {
            boolean bloomChanged = false;
            for (Entry<String, FilterDataMapByTopic> entry : load.filterDataByTopic.entrySet()) {
                FilterDataMapByTopic dataMapByTopic = entry.getValue();
                if (dataMapByTopic == null) {
                    continue;
                }

                for (Entry<String, ConsumerFilterData> groupEntry : dataMapByTopic.getGroupFilterData().entrySet()) {

                    ConsumerFilterData filterData = groupEntry.getValue();

                    if (filterData == null) {
                        continue;
                    }

                    try {
                        filterData.setCompiledExpression(
                                FilterFactory.INSTANCE.get(filterData.getExpressionType()).compile(filterData.getExpression())
                        );
                    } catch (Exception e) {
                        log.error("load filter data error, " + filterData, e);
                    }

                    // check whether bloom filter is changed
                    // if changed, ignore the bit map calculated before.
                    if (!this.bloomFilter.isValid(filterData.getBloomFilterData())) {
                        bloomChanged = true;
                        log.info("Bloom filter is changed!So ignore all filter data persisted! {}, {}", this.bloomFilter, filterData.getBloomFilterData());
                        break;
                    }

                    log.info("load exist consumer filter data: {}", filterData);

                    if (filterData.getDeadTime() == 0) {
                        // we think all consumers are dead when load
                        long deadTime = System.currentTimeMillis() - 30 * 1000;
                        filterData.setDeadTime(
                                deadTime <= filterData.getBornTime() ? filterData.getBornTime() : deadTime
                        );
                    }
                }
            }

            if (!bloomChanged) {
                this.filterDataByTopic = load.filterDataByTopic;
            }
        }
    }

    @Override
    public String encode(final boolean prettyFormat) {
        // clean
        {
            clean();
        }
        return RemotingSerializable.toJson(this, prettyFormat);
    }

    public void clean() {
        Iterator<Map.Entry<String, FilterDataMapByTopic>> topicIterator = this.filterDataByTopic.entrySet().iterator();
        while (topicIterator.hasNext()) {
            Map.Entry<String, FilterDataMapByTopic> filterDataMapByTopic = topicIterator.next();

            Iterator<Map.Entry<String, ConsumerFilterData>> filterDataIterator
                = filterDataMapByTopic.getValue().getGroupFilterData().entrySet().iterator();

            while (filterDataIterator.hasNext()) {
                Map.Entry<String, ConsumerFilterData> filterDataByGroup = filterDataIterator.next();

                ConsumerFilterData filterData = filterDataByGroup.getValue();
                if (filterData.howLongAfterDeath() >= (this.brokerController == null ? MS_24_HOUR : this.brokerController.getBrokerConfig().getFilterDataCleanTimeSpan())) {
                    log.info("Remove filter consumer {}, died too long!", filterDataByGroup.getValue());
                    filterDataIterator.remove();
                }
            }

            if (filterDataMapByTopic.getValue().getGroupFilterData().isEmpty()) {
                log.info("Topic has no consumer, remove it! {}", filterDataMapByTopic.getKey());
                topicIterator.remove();
            }
        }
    }

    public ConcurrentMap<String, FilterDataMapByTopic> getFilterDataByTopic() {
        return filterDataByTopic;
    }

    public void setFilterDataByTopic(final ConcurrentHashMap<String, FilterDataMapByTopic> filterDataByTopic) {
        this.filterDataByTopic = filterDataByTopic;
    }

    public static class FilterDataMapByTopic {

        private ConcurrentMap<String/*consumer group*/, ConsumerFilterData>
            groupFilterData = new ConcurrentHashMap<>();

        private String topic;

        public FilterDataMapByTopic() {

~~~

#### 9. bash

~~~
cd /testbed; grep -rn "new SubscriptionData()\|isUseStaticSubscription" --include=*.java . | grep -v src/test; sed -n 17,110p $(find . -name SubscriptionData.java); sed -n 17,90p broker/src/test/java/org/apache/rocketmq/broker/metrics/BrokerMetricsManagerTest.java; git diff --stat; git log -3 --format=%h -- broker/src/test/java/org/apache/rocketmq/broker/metrics
~~~

**Result 9**

~~~
exit code 0, 0.3s
./remoting/src/main/java/org/apache/rocketmq/remoting/protocol/filter/FilterAPI.java:28:        final SubscriptionData subscriptionData = new SubscriptionData();
./remoting/src/main/java/org/apache/rocketmq/remoting/protocol/filter/FilterAPI.java:59:        SubscriptionData subscriptionData = new SubscriptionData();
./common/src/main/java/org/apache/rocketmq/common/BrokerConfig.java:1703:    public boolean isUseStaticSubscription() {
./broker/src/main/java/org/apache/rocketmq/broker/metrics/ConsumerLagCalculator.java:140:            if (brokerConfig.isUseStaticSubscription()) {
./broker/src/main/java/org/apache/rocketmq/broker/metrics/ConsumerLagCalculator.java:433:            if (brokerConfig.isUseStaticSubscription()) {
./broker/src/main/java/org/apache/rocketmq/broker/metrics/ConsumerLagCalculator.java:438:                            subscriptionData = new SubscriptionData();
./store/src/main/java/org/apache/rocketmq/store/kv/MessageFetcher.java:108:        SubscriptionData subscriptionData = new SubscriptionData();

/**
 * $Id: SubscriptionData.java 1835 2013-05-16 02:00:50Z [email removed] $
 */
package org.apache.rocketmq.remoting.protocol.heartbeat;

import com.alibaba.fastjson.annotation.JSONField;
import java.util.HashSet;
import java.util.Set;
import org.apache.rocketmq.common.filter.ExpressionType;

public class SubscriptionData implements Comparable<SubscriptionData> {
    public final static String SUB_ALL = "*";
    private boolean classFilterMode = false;
    private String topic;
    private String subString;
    private Set<String> tagsSet = new HashSet<>();
    private Set<Integer> codeSet = new HashSet<>();
    private long subVersion = System.currentTimeMillis();
    private String expressionType = ExpressionType.TAG;

    @JSONField(serialize = false)
    private String filterClassSource;

    public SubscriptionData() {

    }

    public SubscriptionData(String topic, String subString) {
        super();
        this.topic = topic;
        this.subString = subString;
    }

    public String getFilterClassSource() {
        return filterClassSource;
    }

    public void setFilterClassSource(String filterClassSource) {
        this.filterClassSource = filterClassSource;
    }

    public String getTopic() {
        return topic;
    }

    public void setTopic(String topic) {
        this.topic = topic;
    }

    public String getSubString() {
        return subString;
    }

    public void setSubString(String subString) {
        this.subString = subString;
    }

    public Set<String> getTagsSet() {
        return tagsSet;
    }

    public void setTagsSet(Set<String> tagsSet) {
        this.tagsSet = tagsSet;
    }

    public long getSubVersion() {
        return subVersion;
    }

    public void setSubVersion(long subVersion) {
        this.subVersion = subVersion;
    }

    public Set<Integer> getCodeSet() {
        return codeSet;
    }

    public void setCodeSet(Set<Integer> codeSet) {
        this.codeSet = codeSet;
    }

    public boolean isClassFilterMode() {
        return classFilterMode;
    }

    public void setClassFilterMode(boolean classFilterMode) {
        this.classFilterMode = classFilterMode;
    }

    public String getExpressionType() {
        return expressionType;
    }


package org.apache.rocketmq.broker.metrics;

import io.opentelemetry.api.common.AttributeKey;
import io.opentelemetry.api.common.Attributes;
import io.opentelemetry.api.common.AttributesBuilder;
import org.junit.Test;

import static org.assertj.core.api.Assertions.assertThat;

public class BrokerMetricsManagerTest {

    @Test
    public void testNewAttributesBuilder() {
        Attributes attributes = BrokerMetricsManager.newAttributesBuilder().put("a", "b")
            .build();
        assertThat(attributes.get(AttributeKey.stringKey("a"))).isEqualTo("b");
    }

    @Test
    public void testCustomizedAttributesBuilder() {
        BrokerMetricsManager.attributesBuilderSupplier = () -> new AttributesBuilder() {
            private AttributesBuilder attributesBuilder = Attributes.builder();
            @Override
            public Attributes build() {
                return attributesBuilder.put("customized", "value").build();
            }

            @Override
            public <T> AttributesBuilder put(AttributeKey<Long> key, int value) {
                attributesBuilder.put(key, value);
                return this;
            }

            @Override
            public <T> AttributesBuilder put(AttributeKey<T> key, T value) {
                attributesBuilder.put(key, value);
                return this;
            }

            @Override
            public AttributesBuilder putAll(Attributes attributes) {
                attributesBuilder.putAll(attributes);
                return this;
            }
        };
        Attributes attributes = BrokerMetricsManager.newAttributesBuilder().put("a", "b")
            .build();
        assertThat(attributes.get(AttributeKey.stringKey("a"))).isEqualTo("b");
        assertThat(attributes.get(AttributeKey.stringKey("customized"))).isEqualTo("value");
    }
} pom.xml | 2 +-
 1 file changed, 1 insertion(+), 1 deletion(-)
2246c3253

~~~

**Assistant**

~~~
The static-subscription path builds a `SubscriptionData` with an empty `codeSet`, so no tag matches. I'll check the other estimators on this path before settling on that as the cause.
~~~

#### 10. bash

~~~
cd /testbed; grep -n -B3 -A45 "getBatchMsgIndexBuffer(final long\|getBatchMsgIndexBuffer(long" store/src/main/java/org/apache/rocketmq/store/queue/BatchConsumeQueue.java; grep -n -A60 "stimateMessageCount" store/src/test/java/org/apache/rocketmq/store/queue/BatchConsumeMessageTest.java; sed -n 215,235p store/src/main/java/org/apache/rocketmq/store/queue/RocksDBConsumeQueue.java; sed -n 155,175p store/src/main/java/org/apache/rocketmq/store/RocksDBMessageStore.java; sed -n 3286,3305p store/src/main/java/org/apache/rocketmq/store/DefaultMessageStore.java; grep -n -A35 "List<MappedFile> range" store/src/main/java/org/apache/rocketmq/store/MappedFileQueue.java
~~~

**Result 10**

~~~
exit code 0, 0.2s
645-     * @param msgOffset
646-     * @return SelectMappedBufferResult
647-     */
648:    public SelectMappedBufferResult getBatchMsgIndexBuffer(final long msgOffset) {
649-        if (msgOffset >= maxOffsetInQueue) {
650-            return null;
651-        }
652-        MappedFile targetBcq;
653-        BatchOffsetIndex targetMinOffset;
654-
655-        // first check the last bcq file
656-        MappedFile lastBcq = mappedFileQueue.getLastMappedFile();
657-        BatchOffsetIndex minForLastBcq = getMinMsgOffset(lastBcq, false, false);
658-        if (null != minForLastBcq && minForLastBcq.getMsgOffset() <= msgOffset) {
659-            // found, it's the last bcq.
660-            targetBcq = lastBcq;
661-            targetMinOffset = minForLastBcq;
662-        } else {
663-            boolean searchBcqByCacheEnable = this.messageStore.getMessageStoreConfig().isSearchBcqByCacheEnable();
664-            if (searchBcqByCacheEnable) {
665-                // it's not the last BCQ file, so search it through cache.
666-                targetBcq = this.searchOffsetFromCache(msgOffset);
667-                // not found in cache
668-                if (targetBcq == null) {
669-                    MappedFile firstBcq = mappedFileQueue.getFirstMappedFile();
670-                    BatchOffsetIndex minForFirstBcq = getMinMsgOffset(firstBcq, false, false);
671-                    if (minForFirstBcq != null && minForFirstBcq.getMsgOffset() <= msgOffset && msgOffset < minForLastBcq.getMsgOffset()) {
672-                        // old search logic
673-                        targetBcq = this.searchOffsetFromFiles(msgOffset);
674-                    }
675-                    log.warn("cache is not working on BCQ [Topic: {}, QueueId: {}] for msgOffset: {}, targetBcq: {}", this.topic, this.queueId, msgOffset, targetBcq);
676-                }
677-            } else {
678-                // old search logic
679-                targetBcq = this.searchOffsetFromFiles(msgOffset);
680-            }
681-
682-            if (targetBcq == null) {
683-                return null;
684-            }
685-
686-            targetMinOffset = getMinMsgOffset(targetBcq, false, false);
687-        }
688-
689-        BatchOffsetIndex targetMaxOffset = getMaxMsgOffset(targetBcq, false, false);
690-        if (null == targetMinOffset || null == targetMaxOffset) {
691-            return null;
692-        }
693-
504:    public void testEstimateMessageCountInEmptyConsumeQueue() {
505-        String topic = UUID.randomUUID().toString();
506-        ConsumeQueueInterface consumeQueue = messageStore.findConsumeQueue(topic, 0);
507-        MessageFilter filter = new MessageFilter() {
508-            @Override
509-            public boolean isMatchedByConsumeQueue(Long tagsCode, ConsumeQueueExt.CqExtUnit cqExtUnit) {
510-                return tagsCode == "TagA".hashCode();
511-            }
512-
513-            @Override
514-            public boolean isMatchedByCommitLog(ByteBuffer msgBuffer, Map<String, String> properties) {
515-                return false;
516-            }
517-        };
518:        long estimation = consumeQueue.estimateMessageCount(0, 0, filter);
519-        Assert.assertEquals(-1, estimation);
520-
521-        // test for illegal offset
522:        estimation = consumeQueue.estimateMessageCount(0, 100, filter);
523-        Assert.assertEquals(-1, estimation);
524:        estimation = consumeQueue.estimateMessageCount(100, 1000, filter);
525-        Assert.assertEquals(-1, estimation);
526-    }
527-
528-    @Test
529:    public void testEstimateMessageCount() {
530-        String topic = UUID.randomUUID().toString();
531-        putMsg(topic);
532-        ConsumeQueueInterface cq = messageStore.findConsumeQueue(topic, 0);
533-        MessageFilter filter = new MessageFilter() {
534-            @Override
535-            public boolean isMatchedByConsumeQueue(Long tagsCode, ConsumeQueueExt.CqExtUnit cqExtUnit) {
536-                return tagsCode == "TagA".hashCode();
537-            }
538-
539-            @Override
540-            public boolean isMatchedByCommitLog(ByteBuffer msgBuffer, Map<String, String> properties) {
541-                return false;
542-            }
543-        };
544:        long estimation = cq.estimateMessageCount(0, 2999, filter);
545-        Assert.assertEquals(1000, estimation);
546-
547-        // test for illegal offset
548:        estimation = cq.estimateMessageCount(0, Long.MAX_VALUE, filter);
549-        Assert.assertEquals(-1, estimation);
550:        estimation = cq.estimateMessageCount(100000, 1000000, filter);
551-        Assert.assertEquals(-1, estimation);
552:        estimation = cq.estimateMessageCount(100, 0, filter);
553-        Assert.assertEquals(-1, estimation);
554-    }
555-
556-    @Test
557:    public void testEstimateMessageCountSample() {
558-        String topic = UUID.randomUUID().toString();
559-        putMsg(topic);
560-        messageStore.getMessageStoreConfig().setSampleCountThreshold(10);
561-        messageStore.getMessageStoreConfig().setMaxConsumeQueueScan(20);
562-        ConsumeQueueInterface cq = messageStore.findConsumeQueue(topic, 0);
563-        MessageFilter filter = new MessageFilter() {
564-            @Override
565-            public boolean isMatchedByConsumeQueue(Long tagsCode, ConsumeQueueExt.CqExtUnit cqExtUnit) {
566-                return tagsCode == "TagA".hashCode();
567-            }
568-
569-            @Override
570-            public boolean isMatchedByCommitLog(ByteBuffer msgBuffer, Map<String, String> properties) {
571-                return false;
572-            }
573-        };
574:        long estimation = cq.estimateMessageCount(1000, 2000, filter);
575-        Assert.assertEquals(300, estimation);
576-    }
577-}
        msg.setQueueOffset(queueOffset);
    }

    @Override
    public void increaseQueueOffset(QueueOffsetOperator queueOffsetOperator, MessageExtBrokerInner msg, short messageNum) {
        String topicQueueKey = getTopic() + "-" + getQueueId();
        queueOffsetOperator.increaseQueueOffset(topicQueueKey, messageNum);
    }

    @Override
    public long estimateMessageCount(long from, long to, MessageFilter filter) {
        // todo
        return 0;
    }

    @Override
    public long getMinOffsetInQueue() {
        return this.messageStore.getMinOffsetInQueue(this.topic, this.queueId);
    }

    private int pullNum(long cqOffset, long maxCqOffset) {
        /**
         * There is no need to correct min offset of consume queue, we already fix this problem.
         *  @see org.apache.rocketmq.store.queue.RocksDBConsumeQueueOffsetTable#getMinCqOffset
         */
        public void run() {

        }
    }

    @Override
    public long estimateMessageCount(String topic, int queueId, long from, long to, MessageFilter filter) {
        // todo
        return 0;
    }
}
        ConsumeQueueInterface consumeQueue = findConsumeQueue(topic, queueId);
        if (null == consumeQueue) {
            return 0;
        }

        // correct the "from" argument to min offset in queue if it is too small
        long minOffset = consumeQueue.getMinOffsetInQueue();
        if (from < minOffset) {
            long diff = to - from;
            from = minOffset;
            to = from + diff;
        }

        long msgCount = consumeQueue.estimateMessageCount(from, to, filter);
        return msgCount == -1 ? to - from : msgCount;
    }

    @Override
    public List<Pair<InstrumentSelector, ViewBuilder>> getMetricsView() {
        return DefaultStoreMetricsManager.getMetricsView();
890:    public List<MappedFile> range(final long from, final long to) {
891-        Object[] mfs = copyMappedFiles(0);
892-        if (null == mfs) {
893-            return new ArrayList<>();
894-        }
895-
896-        List<MappedFile> result = new ArrayList<>();
897-        for (Object mf : mfs) {
898-            MappedFile mappedFile = (MappedFile) mf;
899-            if (mappedFile.getFileFromOffset() + mappedFile.getFileSize() <= from) {
900-                continue;
901-            }
902-
903-            if (to <= mappedFile.getFileFromOffset()) {
904-                break;
905-            }
906-            result.add(mappedFile);
907-        }
908-
909-        return result;
910-    }
911-}

~~~

#### 11. bash

~~~
cd /testbed; git log -S"new DefaultMessageFilter(subscriptionData)" --stat --oneline -- broker/src/main | head -40; git show 1986c6bdf --stat | head -30; git log -3 --stat --oneline -- test/src/test/java/org/apache/rocketmq/test/offset/LagCalculationIT.java; sed -n 25,140p common/src/main/java/org/apache/rocketmq/common/filter/ExpressionType.java; ls ~/.m2/repository/org/apache/rocketmq 2>/dev/null; ls broker/target store/target | head -30
~~~

**Result 11**

~~~
exit code 0, 0.4s
81e3648e3 Introduce retry topic and lag estimation for lag calculation. (#5702)
 .../broker/metrics/ConsumerLagCalculator.java      | 188 ++++++++++++++++-----
 1 file changed, 143 insertions(+), 45 deletions(-)
commit 1986c6bdf9e724cd6a8c5f4f7f68f97e68257fc1
Author: [author removed]
Date:   Wed Mar 8 15:47:20 2023 +0800

    [ISSUE #6207] Use static subscription to calculate consumer lag and latency

    * Fix retryTopicPerm in ConsumerLagCalculator

    * [ISSUE #6206] Use static subscription to calculate consumer lag and latency

    * Add version for SimpleSubscriptionData

    * Fix hashcode and equals for SubscriptionGroupConfig

    * remove brokerId in equal and hashcode method

    * Add getter setter for version

    * fix consumerGroupInfo and getSubscriptionDataSet npe

 .../broker/metrics/ConsumerLagCalculator.java      | 92 ++++++++++++++--------
 .../org/apache/rocketmq/common/BrokerConfig.java   | 10 +++
 .../subscription/SimpleSubscriptionData.java       | 91 +++++++++++++++++++++
 .../subscription/SubscriptionGroupConfig.java      | 47 +++++++----
 4 files changed, 192 insertions(+), 48 deletions(-)
774bc6752 optimize LagCalculationIT
 .../rocketmq/test/offset/LagCalculationIT.java     | 50 ++++++++++++++--------
 1 file changed, 32 insertions(+), 18 deletions(-)
d3de48c80 [ISSUE #5605]Introduce tag estimation for lag calculation (#5606)
 .../rocketmq/test/offset/LagCalculationIT.java     | 212 +++++++++++++++++++++
 1 file changed, 212 insertions(+)
     * <li>{@code AND, OR, NOT, BETWEEN, IN, TRUE, FALSE, IS, NULL}</li>
     * </ul>
     * <p/>
     * <ul>
     * Data type:
     * <li>Boolean, like: TRUE, FALSE</li>
     * <li>String, like: 'abc'</li>
     * <li>Decimal, like: 123</li>
     * <li>Float number, like: 3.1415</li>
     * </ul>
     * <p/>
     * <ul>
     * Grammar:
     * <li>{@code AND, OR}</li>
     * <li>{@code >, >=, <, <=, =}</li>
     * <li>{@code BETWEEN A AND B}, equals to {@code >=A AND <=B}</li>
     * <li>{@code NOT BETWEEN A AND B}, equals to {@code >B OR <A}</li>
     * <li>{@code IN ('a', 'b')}, equals to {@code ='a' OR ='b'}, this operation only support String type.</li>
     * <li>{@code IS NULL}, {@code IS NOT NULL}, check parameter whether is null, or not.</li>
     * <li>{@code =TRUE}, {@code =FALSE}, check parameter whether is true, or false.</li>
     * </ul>
     * <p/>
     * <p>
     * Example:
     * (a > 10 AND a < 100) OR (b IS NOT NULL AND b=TRUE)
     * </p>
     */
    public static final String SQL92 = "SQL92";

    /**
     * Only support or operation such as
     * "tag1 || tag2 || tag3", <br>
     * If null or * expression,meaning subscribe all.
     */
    public static final String TAG = "TAG";

    public static boolean isTagType(String type) {
        if (type == null || "".equals(type) || TAG.equals(type)) {
            return true;
        }
        return false;
    }
}
rocketmq-proto
rocketmq-rocksdb
broker/target:
checkstyle-cachefile
checkstyle-checker.xml
checkstyle-result.xml
classes
generated-sources
generated-test-sources
jacoco.exec
maven-archiver
maven-shared-archive-resources
maven-status
rocketmq-broker-5.1.5-SNAPSHOT-sources.jar
rocketmq-broker-5.1.5-SNAPSHOT.jar
site
spotbugs-suppressions.xml
spotbugsXml.xml
surefire-reports
test-classes

store/target:
checkstyle-cachefile
checkstyle-checker.xml
checkstyle-result.xml
classes
generated-sources
generated-test-sources
maven-archiver
maven-shared-archive-resources
maven-status
rocketmq-store-5.1.5-SNAPSHOT-sources.jar

~~~

**Solver note**

~~~
The store's estimators are fine for this issue; the bug is in ConsumerLagCalculator, which hand-builds SubscriptionData under static subscription without filling codeSet, unlike FilterAPI.build. I'm writing the tests first.


~~~

#### 12. create

~~~
{
 "path": "/testbed/broker/src/test/java/org/apache/rocketmq/broker/metrics/ConsumerLagCalculatorTest.java",
 "content": "/*\n * Licensed to the Apache Software Foundation (ASF) under one or more\n * contributor license agreements.  See the NOTICE file distributed with\n * this work for additional information regarding copyright ownership.\n * The ASF licenses this file to You under the Apache License, Version 2.0\n * (the \"License\"); you may not use this file except in compliance with\n * the License.  You may obtain a copy of the License at\n *\n *     http://www.apache.org/licenses/LICENSE-2.0\n *\n * Unless required by applicable law or agreed to in writing, software\n * distributed under the License is distributed on an \"AS IS\" BASIS,\n * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.\n * See the License for the specific language governing permissions and\n * limitations under the License.\n */\npackage org.apache.rocketmq.broker.metrics;\n\nimport java.util.Collections;\nimport org.apache.rocketmq.broker.BrokerController;\nimport org.apache.rocketmq.broker.client.ConsumerGroupInfo;\nimport org.apache.rocketmq.broker.client.ConsumerManager;\nimport org.apache.rocketmq.broker.filter.ConsumerFilterManager;\nimport org.apache.rocketmq.broker.offset.ConsumerOffsetManager;\nimport org.apache.rocketmq.broker.processor.PopBufferMergeService;\nimport org.apache.rocketmq.broker.processor.PopInflightMessageCounter;\nimport org.apache.rocketmq.broker.processor.PopMessageProcessor;\nimport org.apache.rocketmq.broker.subscription.SubscriptionGroupManager;\nimport org.apache.rocketmq.broker.topic.TopicConfigManager;\nimport org.apache.rocketmq.common.BrokerConfig;\nimport org.apache.rocketmq.common.filter.ExpressionType;\nimport org.apache.rocketmq.remoting.protocol.filter.FilterAPI;\nimport org.apache.rocketmq.remoting.protocol.subscription.SimpleSubscriptionData;\nimport org.apache.rocketmq.remoting.protocol.subscription.SubscriptionGroupConfig;\nimport org.apache.rocketmq.store.MessageFilter;\nimport org.apache.rocketmq.store.MessageStore;\nimport org.junit.Before;\nimport org.junit.Test;\nimport org.junit.runner.RunWith;\nimport org.mockito.Mock;\nimport org.mockito.junit.MockitoJUnitRunner;\n\nimport static org.assertj.core.api.Assertions.assertThat;\nimport static org.mockito.ArgumentMatchers.any;\nimport static org.mockito.ArgumentMatchers.anyBoolean;\nimport static org.mockito.ArgumentMatchers.anyInt;\nimport static org.mockito.ArgumentMatchers.anyLong;\nimport static org.mockito.ArgumentMatchers.anyString;\nimport static org.mockito.Mockito.when;\n\n@RunWith(MockitoJUnitRunner.Silent.class)\npublic class ConsumerLagCalculatorTest {\n    private static final String GROUP = \"group\";\n    private static final String TOPIC = \"topic\";\n    private static final int QUEUE_ID = 0;\n    private static final long MAX_OFFSET = 30;\n    private static final String[] TAGS = {\"TagA\", \"TagB\", \"TagC\"};\n\n    @Mock\n    private BrokerController brokerController;\n    @Mock\n    private TopicConfigManager topicConfigManager;\n    @Mock\n    private ConsumerManager consumerManager;\n    @Mock\n    private ConsumerOffsetManager consumerOffsetManager;\n    @Mock\n    private ConsumerFilterManager consumerFilterManager;\n    @Mock\n    private SubscriptionGroupManager subscriptionGroupManager;\n    @Mock\n    private MessageStore messageStore;\n    @Mock\n    private PopMessageProcessor popMessageProcessor;\n    @Mock\n    private PopBufferMergeService popBufferMergeService;\n    @Mock\n    private PopInflightMessageCounter popInflightMessageCounter;\n    @Mock\n    private ConsumerGroupInfo consumerGroupInfo;\n\n    private final BrokerConfig brokerConfig = new BrokerConfig();\n    private ConsumerLagCalculator calculator;\n\n    @Before\n    public void setUp() {\n        when(brokerController.getBrokerConfig()).thenReturn(brokerConfig);\n        when(brokerController.getTopicConfigManager()).thenReturn(topicConfigManager);\n        when(brokerController.getConsumerManager()).thenReturn(consumerManager);\n        when(brokerController.getConsumerOffsetManager()).thenReturn(consumerOffsetManager);\n        when(brokerController.getConsumerFilterManager()).thenReturn(consumerFilterManager);\n        when(brokerController.getSubscriptionGroupManager()).thenReturn(subscriptionGroupManager);\n        when(brokerController.getMessageStore()).thenReturn(messageStore);\n        when(brokerController.getPopMessageProcessor()).thenReturn(popMessageProcessor);\n        when(popMessageProcessor.getPopBufferMergeService()).thenReturn(popBufferMergeService);\n        when(brokerController.getPopInflightMessageCounter()).thenReturn(popInflightMessageCounter);\n\n        // the message at offset i carries TAGS[i % 3], nothing is consumed and everything is pulled\n        when(messageStore.getMaxOffsetInQueue(TOPIC, QUEUE_ID)).thenReturn(MAX_OFFSET);\n        when(messageStore.estimateMessageCount(anyString(), anyInt(), anyLong(), anyLong(), any()))\n            .thenAnswer(invocation -> {\n                long from = invocation.getArgument(2);\n                long to = invocation.getArgument(3);\n                MessageFilter filter = invocation.getArgument(4);\n                long match = 0;\n                for (long i = from; i < to; i++) {\n                    if (filter.isMatchedByConsumeQueue((long) TAGS[(int) (i % TAGS.length)].hashCode(), null)) {\n                        match++;\n                    }\n                }\n                return match;\n            });\n        when(popBufferMergeService.getLatestOffset(TOPIC, GROUP, QUEUE_ID)).thenReturn(-1L);\n        when(consumerManager.getConsumerGroupInfo(anyString(), anyBoolean())).thenReturn(consumerGroupInfo);\n\n        calculator = new ConsumerLagCalculator(brokerController);\n    }\n\n    private void staticSubscription(String topic, String type, String expression) {\n        brokerConfig.setUseStaticSubscription(true);\n        SubscriptionGroupConfig groupConfig = new SubscriptionGroupConfig();\n        groupConfig.setGroupName(GROUP);\n        groupConfig.setSubscriptionDataSet(\n            Collections.singleton(new SimpleSubscriptionData(topic, type, expression, 1)));\n        when(subscriptionGroupManager.findSubscriptionGroupConfig(GROUP)).thenReturn(groupConfig);\n    }\n\n    private long count() {\n        return calculator.calculateMessageCount(GROUP, TOPIC, QUEUE_ID, 0, MAX_OFFSET);\n    }\n\n    @Test\n    public void testStaticSubscriptionSingleTag() {\n        staticSubscription(TOPIC, ExpressionType.TAG, \"TagA\");\n        assertThat(count()).isEqualTo(10);\n    }\n\n    @Test\n    public void testStaticSubscriptionMultipleTags() {\n        staticSubscription(TOPIC, ExpressionType.TAG, \"TagA || TagB\");\n        assertThat(count()).isEqualTo(20);\n    }\n\n    @Test\n    public void testStaticSubscriptionUnmatchedTag() {\n        staticSubscription(TOPIC, ExpressionType.TAG, \"TagD\");\n        assertThat(count()).isEqualTo(0);\n    }\n\n    @Test\n    public void testStaticSubscriptionDefaultType() {\n        staticSubscription(TOPIC, null, \"TagA\");\n        assertThat(count()).isEqualTo(10);\n    }\n\n    @Test\n    public void testStaticSubscriptionSubAll() {\n        for (String expression : new String[] {\"*\", \"\", null}) {\n            staticSubscription(TOPIC, ExpressionType.TAG, expression);\n            assertThat(count()).isEqualTo(MAX_OFFSET);\n        }\n    }\n\n    @Test\n    public void testStaticSubscriptionSql() {\n        // no filter data is registered, so nothing can be filtered out\n        staticSubscription(TOPIC, ExpressionType.SQL92, \"a is not null\");\n        assertThat(count()).isEqualTo(MAX_OFFSET);\n    }\n\n    @Test\n    public void testStaticSubscriptionIllegalExpression() {\n        staticSubscription(TOPIC, ExpressionType.SQL92, null);\n        assertThat(count()).isEqualTo(MAX_OFFSET);\n        staticSubscription(TOPIC, ExpressionType.TAG, \"||\");\n        assertThat(count()).isEqualTo(MAX_OFFSET);\n    }\n\n    @Test\n    public void testStaticSubscriptionOtherTopic() {\n        staticSubscription(\"otherTopic\", ExpressionType.TAG, \"TagA\");\n        assertThat(count()).isEqualTo(MAX_OFFSET);\n    }\n\n    @Test\n    public void testEstimateAccumulationDisabled() {\n        brokerConfig.setEstimateAccumulation(false);\n        staticSubscription(TOPIC, ExpressionType.TAG, \"TagA\");\n        assertThat(count()).isEqualTo(MAX_OFFSET);\n    }\n\n    @Test\n    public void testOnlineSubscription() throws Exception {\n        when(consumerGroupInfo.findSubscriptionData(TOPIC))\n            .thenReturn(FilterAPI.buildSubscriptionData(TOPIC, \"TagA || TagB\"));\n        assertThat(count()).isEqualTo(20);\n    }\n\n    @Test\n    public void testLagInflightAndAvailableWithStaticSubscription() {\n        staticSubscription(TOPIC, ExpressionType.TAG, \"TagA\");\n        when(consumerOffsetManager.queryOffset(GROUP, TOPIC, QUEUE_ID)).thenReturn(0L);\n        when(consumerOffsetManager.queryPullOffset(GROUP, TOPIC, QUEUE_ID)).thenReturn(15L);\n\n        assertThat(calculator.getConsumerLagStats(GROUP, TOPIC, QUEUE_ID, false).getObject1()).isEqualTo(10);\n        assertThat(calculator.getInFlightMsgStats(GROUP, TOPIC, QUEUE_ID, false).getObject1()).isEqualTo(5);\n        assertThat(calculator.getAvailableMsgCount(GROUP, TOPIC, QUEUE_ID, false)).isEqualTo(5);\n\n        assertThat(calculator.getConsumerLagStats(GROUP, TOPIC, QUEUE_ID, true).getObject1()).isEqualTo(10);\n        assertThat(calculator.getAvailableMsgCount(GROUP, TOPIC, QUEUE_ID, true)).isEqualTo(10);\n    }\n}\n"
}
~~~

**Result 12**

~~~
Created /testbed/broker/src/test/java/org/apache/rocketmq/broker/metrics/ConsumerLagCalculatorTest.java. (A test file: usable by your checks, left out of the patch.)
~~~

#### 13. bash

~~~
{
 "command": "cd /testbed; mvn -o -q -pl broker -am -DfailIfNoTests=false -Dtest=ConsumerLagCalculatorTest test 2>&1 | tail -60",
 "timeout_s": 900
}
~~~

**Result 13**

~~~
exit code 0, 233.4s
     [java] JVM args ignored when same JVM is used.
     [java] JVM args ignored when same JVM is used.
     [java] JVM args ignored when same JVM is used.
     [java] JVM args ignored when same JVM is used.
     [java] JVM args ignored when same JVM is used.
     [java] JVM args ignored when same JVM is used.
     [java] JVM args ignored when same JVM is used.
     [java] JVM args ignored when same JVM is used.
     [java] JVM args ignored when same JVM is used.

-------------------------------------------------------
 T E S T S
-------------------------------------------------------
Running org.apache.rocketmq.broker.metrics.ConsumerLagCalculatorTest
01:14:05,762 |-INFO in org.apache.rocketmq.logging.ch.qos.logback.classic.LoggerContext[default] - This is logback-classic version 1.3.5-rocketmq
01:14:05,808 |-INFO in org.apache.rocketmq.logging.ch.qos.logback.classic.LoggerContext[default] - Found resource [rmq.logback-test.xml] at [file:/testbed/broker/target/test-classes/rmq.logback-test.xml]
01:14:06,421 |-INFO in org.apache.rocketmq.logging.ch.qos.logback.core.model.processor.AppenderModelHandler - Processing appender named [CONSOLE]
01:14:06,421 |-INFO in org.apache.rocketmq.logging.ch.qos.logback.core.model.processor.AppenderModelHandler - About to instantiate appender of type [org.apache.rocketmq.logging.ch.qos.logback.core.ConsoleAppender]
01:14:06,622 |-WARN in org.apache.rocketmq.logging.ch.qos.logback.core.ConsoleAppender[CONSOLE] - This appender no longer admits a layout as a sub-component, set an encoder instead.
01:14:06,622 |-WARN in org.apache.rocketmq.logging.ch.qos.logback.core.ConsoleAppender[CONSOLE] - To ensure compatibility, wrapping your layout in LayoutWrappingEncoder.
01:14:06,622 |-WARN in org.apache.rocketmq.logging.ch.qos.logback.core.ConsoleAppender[CONSOLE] - See also http://logback.qos.ch/codes.html#layoutInsteadOfEncoder for details
01:14:06,627 |-INFO in org.apache.rocketmq.logging.ch.qos.logback.classic.model.processor.LoggerModelHandler - Setting level of logger [org.apache.rocketmq] to ERROR
01:14:06,627 |-INFO in org.apache.rocketmq.logging.ch.qos.logback.classic.model.processor.LoggerModelHandler - Setting additivity of logger [org.apache.rocketmq] to false
01:14:06,627 |-INFO in org.apache.rocketmq.logging.ch.qos.logback.core.model.processor.AppenderRefModelHandler - Attaching appender named [CONSOLE] to Logger[org.apache.rocketmq]
01:14:06,631 |-INFO in org.apache.rocketmq.logging.ch.qos.logback.classic.model.processor.RootLoggerModelHandler - Setting level of ROOT logger to ERROR
01:14:06,631 |-INFO in org.apache.rocketmq.logging.ch.qos.logback.core.model.processor.AppenderRefModelHandler - Attaching appender named [CONSOLE] to Logger[ROOT]
01:14:06,631 |-INFO in org.apache.rocketmq.logging.ch.qos.logback.core.model.processor.DefaultProcessor@c755b2 - End of configuration.
01:14:06,632 |-INFO in org.apache.rocketmq.common.logging.JoranConfiguratorExt@3bd2af5b - Registering current configuration as safe fallback point

Tests run: 2, Failures: 1, Errors: 0, Skipped: 1, Time elapsed: 5.861 sec <<< FAILURE! - in org.apache.rocketmq.broker.metrics.ConsumerLagCalculatorTest
testStaticSubscriptionSingleTag(org.apache.rocketmq.broker.metrics.ConsumerLagCalculatorTest)  Time elapsed: 5.214 sec  <<< FAILURE!
org.junit.ComparisonFailure: expected:<[1]0L> but was:<[]0L>
	at org.apache.rocketmq.broker.metrics.ConsumerLagCalculatorTest.testStaticSubscriptionSingleTag(ConsumerLagCalculatorTest.java:135)


Results :

Failed tests:
  ConsumerLagCalculatorTest.testStaticSubscriptionSingleTag:135 expected:<[1]0L> but was:<[]0L>

Tests run: 2, Failures: 1, Errors: 0, Skipped: 1

[ERROR] Failed to execute goal org.apache.maven.plugins:maven-surefire-plugin:2.19.1:test (default-test) on project rocketmq-broker: There are test failures.
[ERROR]
[ERROR] Please refer to /testbed/broker/target/surefire-reports for the individual test results.
[ERROR] -> [Help 1]
[ERROR]
[ERROR] To see the full stack trace of the errors, re-run Maven with the -e switch.
[ERROR] Re-run Maven using the -X switch to enable full debug logging.
[ERROR]
[ERROR] For more information about the errors and possible solutions, please read the following articles:
[ERROR] [Help 1] http://cwiki.apache.org/confluence/display/MAVEN/MojoFailureException
[ERROR]
[ERROR] After correcting the problems, you can resume the build with the command
[ERROR]   mvn <args> -rf :rocketmq-broker

~~~

**Assistant**

~~~
The test reproduces the bug: the lag is reported as 0 where 10 is expected. Now the fix, using the same builder as the pull, pop and client paths.
~~~

#### 14. edit

~~~
{
 "path": "/testbed/broker/src/main/java/org/apache/rocketmq/broker/metrics/ConsumerLagCalculator.java",
 "old": "                            subscriptionData = new SubscriptionData();\n                            subscriptionData.setTopic(simpleSubscriptionData.getTopic());\n                            subscriptionData.setExpressionType(simpleSubscriptionData.getExpressionType());\n                            subscriptionData.setSubString(simpleSubscriptionData.getExpression());\n                            break;",
 "new": "                            try {\n                                subscriptionData = FilterAPI.build(simpleSubscriptionData.getTopic(),\n                                    simpleSubscriptionData.getExpression(), simpleSubscriptionData.getExpressionType());\n                            } catch (Exception e) {\n                                LOGGER.error(\"failed to build subscription data, group={}, topic={}, subscription={}\",\n                                    group, topic, simpleSubscriptionData, e);\n                            }\n                            break;"
}
~~~

**Result 14**

~~~
Edited /testbed/broker/src/main/java/org/apache/rocketmq/broker/metrics/ConsumerLagCalculator.java (1 replacement(s)).
~~~

#### 15. edit

~~~
{
 "path": "/testbed/broker/src/main/java/org/apache/rocketmq/broker/metrics/ConsumerLagCalculator.java",
 "old": "import org.apache.rocketmq.remoting.protocol.heartbeat.ConsumeType;",
 "new": "import org.apache.rocketmq.remoting.protocol.filter.FilterAPI;\nimport org.apache.rocketmq.remoting.protocol.heartbeat.ConsumeType;"
}
~~~

**Result 15**

~~~
Edited /testbed/broker/src/main/java/org/apache/rocketmq/broker/metrics/ConsumerLagCalculator.java (1 replacement(s)).
~~~

#### 16. bash

~~~
{
 "command": "cd /testbed; mvn -o -q -pl broker,store,remoting -am -DfailIfNoTests=false -Dtest='ConsumerLagCalculatorTest,BrokerMetricsManagerTest,ConsumeQueueTest,BatchConsumeMessageTest,FilterAPITest,ConsumerFilterManagerTest' test 2>&1 | grep -E \"Tests run|FAIL|ERROR|WARN.*java|expected\" | tail -40; git status --short",
 "timeout_s": 1500
}
~~~

**Result 16**

~~~
exit code 0, 294.3s
Tests run: 4, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 1.213 sec - in org.apache.rocketmq.remoting.protocol.filter.FilterAPITest
Tests run: 4, Failures: 0, Errors: 0, Skipped: 0
01:16:25,326 |-INFO in org.apache.rocketmq.logging.ch.qos.logback.classic.model.processor.LoggerModelHandler - Setting level of logger [org.apache.rocketmq] to ERROR
01:16:25,331 |-INFO in org.apache.rocketmq.logging.ch.qos.logback.classic.model.processor.RootLoggerModelHandler - Setting level of ROOT logger to ERROR
Tests run: 5, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 21.03 sec - in org.apache.rocketmq.store.ConsumeQueueTest
Tests run: 4, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 11.151 sec - in org.apache.rocketmq.store.queue.ConsumeQueueTest
Tests run: 12, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 39.075 sec - in org.apache.rocketmq.store.queue.BatchConsumeMessageTest
Tests run: 21, Failures: 0, Errors: 0, Skipped: 0
01:19:01,399 |-INFO in org.apache.rocketmq.logging.ch.qos.logback.classic.model.processor.LoggerModelHandler - Setting level of logger [org.apache.rocketmq] to ERROR
01:19:01,400 |-INFO in org.apache.rocketmq.logging.ch.qos.logback.classic.model.processor.RootLoggerModelHandler - Setting level of ROOT logger to ERROR
Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 1.705 sec - in org.apache.rocketmq.broker.metrics.BrokerMetricsManagerTest
01:19:04,953 |-INFO in org.apache.rocketmq.logging.ch.qos.logback.classic.model.processor.LoggerModelHandler - Setting level of logger [org.apache.rocketmq] to ERROR
01:19:04,954 |-INFO in org.apache.rocketmq.logging.ch.qos.logback.classic.model.processor.RootLoggerModelHandler - Setting level of ROOT logger to ERROR
01:19:08.902 [main] ERROR RocketmqBroker - failed to build subscription data, group=group, topic=topic, subscription=SimpleSubscriptionData{topic=topic, expressionType=SQL92, expression=null, version=1}
01:19:08.911 [main] ERROR RocketmqBroker - failed to build subscription data, group=group, topic=topic, subscription=SimpleSubscriptionData{topic=topic, expressionType=TAG, expression=||, version=1}
Tests run: 11, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 6.061 sec - in org.apache.rocketmq.broker.metrics.ConsumerLagCalculatorTest
01:19:11,575 |-INFO in org.apache.rocketmq.logging.ch.qos.logback.classic.model.processor.LoggerModelHandler - Setting level of logger [org.apache.rocketmq] to ERROR
01:19:11,576 |-INFO in org.apache.rocketmq.logging.ch.qos.logback.classic.model.processor.RootLoggerModelHandler - Setting level of ROOT logger to ERROR
01:19:11.875 [main] ERROR RocketmqFilter - parse error: expr=a between 10,20, topic=topic9, group=CID_9, error=org.apache.rocketmq.filter.parser.ParseException: Encountered " "," ", "" at line 1, column 13.
Tests run: 9, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 2.183 sec - in org.apache.rocketmq.broker.filter.ConsumerFilterManagerTest
Tests run: 22, Failures: 0, Errors: 0, Skipped: 0
 M broker/src/main/java/org/apache/rocketmq/broker/metrics/ConsumerLagCalculator.java
 M pom.xml
?? broker/src/test/java/org/apache/rocketmq/broker/metrics/ConsumerLagCalculatorTest.java

~~~

**Assistant**

~~~
I fixed a bug that made consumer group accumulation come out as 0, but only for one setup: `useStaticSubscription` on and a tag filter such as `TagA || TagB`. The issue doesn't say what configuration it was seen with, so I'm inferring this is the reported case.

**Cause:** `ConsumerLagCalculator` built the subscription by hand from the group's static config and never filled in the tag hash codes used for filtering. No message ever matched, so lag, in-flight and available counts were all estimated as 0.

**Fix:** it now builds the subscription with `FilterAPI.build`, as the pull and pop paths do. This changes two edge cases:
- **No expression type or no tag expression:** a missing type is treated as a tag filter, and a missing or empty tag expression means "all messages".
- **Invalid expression:** the error is logged and the full unfiltered count is used.

**Tests:** I added `ConsumerLagCalculatorTest` with 11 cases, covering single, multiple and unmatched tags, SQL filters, consumers that are online, and estimation switched off. The single-tag case failed with 0 instead of 10 before the fix. All 11 now pass, along with the existing related tests in `broker`, `store` and `remoting` that I ran. I did not run the full test suite or the `LagCalculationIT` integration test.

I left these other sources of inaccurate counts alone:
- **RocksDB store:** its message count estimate is an unfinished `todo` that always returns 0, so groups with tag or SQL filters will still show no accumulation there.
- **Batch consume queues:** when counting up to the newest message, the filter is ignored and the full count is returned. The existing tests expect this fallback for out-of-range offsets.
- **Groups with no committed offset:** the metrics count these as fully caught up, while the admin `consumerProgress` command counts from offset 0, so the two can still differ.
~~~

Session completed.
