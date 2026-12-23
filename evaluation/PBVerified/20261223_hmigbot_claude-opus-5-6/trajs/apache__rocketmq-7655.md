# apache__rocketmq-7655

Local evaluation result: resolved.

Submitted patch SHA-256: `5f24fa5583afc3434bf38cec9d9109e155e156ceb7232b50d484a235b6e3721a`

## Submitted run

Claude Code 2.1.354 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
cd /testbed; git log --oneline | head -3; git status --short; grep -rlE "KeyBuilder|PopRetryTopic|parseNormalTopic" --include=*.java --include=*.bazel --include=*.md . ; cat common/src/main/java/org/apache/rocketmq/common/KeyBuilder.java; find . -name "KeyBuilder*"; grep -rnE "KeyBuilder\.|RetryTopicV|retrieveMessageFromPopRetry|fromPopRetry" --include=*.java .
~~~

**Result 1**

~~~
exit code 0, 0.6s
a376fbcdb [ISSUE #7634] Introduce controllableOffset to prevent unnecessary suspension when OFFSET_ILLEGAL (#7635)
f7a6d0b73 Bump grpc from 1.50.0 to 1.53.0 (#7633)
9a5690b91 Bump snakeyaml from 1.32 to 2.0 (#7632)
 M pom.xml
./proxy/src/test/java/org/apache/rocketmq/proxy/processor/ProducerProcessorTest.java
./proxy/src/test/java/org/apache/rocketmq/proxy/processor/ConsumerProcessorTest.java
./tools/src/main/java/org/apache/rocketmq/tools/command/consumer/ConsumerProgressSubCommand.java
./tools/src/main/java/org/apache/rocketmq/tools/monitor/MonitorService.java
./tools/src/main/java/org/apache/rocketmq/tools/admin/DefaultMQAdminExtImpl.java
./remoting/src/main/java/org/apache/rocketmq/remoting/protocol/header/ExtraInfoUtil.java
./common/src/main/java/org/apache/rocketmq/common/KeyBuilder.java
./common/src/main/java/org/apache/rocketmq/common/consumer/ReceiptHandle.java
./common/src/main/java/org/apache/rocketmq/common/BrokerConfig.java
./common/src/test/java/org/apache/rocketmq/common/KeyBuilderTest.java
./broker/src/main/java/org/apache/rocketmq/broker/metrics/ConsumerLagCalculator.java
./broker/src/main/java/org/apache/rocketmq/broker/longpolling/PopLongPollingService.java
./broker/src/main/java/org/apache/rocketmq/broker/processor/AckMessageProcessor.java
./broker/src/main/java/org/apache/rocketmq/broker/processor/SendMessageProcessor.java
./broker/src/main/java/org/apache/rocketmq/broker/processor/PeekMessageProcessor.java
./broker/src/main/java/org/apache/rocketmq/broker/processor/PollingInfoProcessor.java
./broker/src/main/java/org/apache/rocketmq/broker/processor/PopMessageProcessor.java
./broker/src/main/java/org/apache/rocketmq/broker/processor/PopReviveService.java
./broker/src/main/java/org/apache/rocketmq/broker/processor/NotificationProcessor.java
./broker/src/main/java/org/apache/rocketmq/broker/processor/AdminBrokerProcessor.java
./broker/src/main/java/org/apache/rocketmq/broker/processor/PopBufferMergeService.java
./broker/src/main/java/org/apache/rocketmq/broker/filter/ExpressionForRetryMessageFilter.java
./broker/src/test/java/org/apache/rocketmq/broker/processor/AdminBrokerProcessorTest.java
./acl/src/main/java/org/apache/rocketmq/acl/plain/PlainAccessResource.java
./test/src/test/java/org/apache/rocketmq/test/container/PopSlaveActingMasterIT.java
./store/src/main/java/org/apache/rocketmq/store/MessageExtEncoder.java
./store/src/main/java/org/apache/rocketmq/store/CommitLog.java
./client/src/main/java/org/apache/rocketmq/client/impl/consumer/RebalanceImpl.java
./client/src/main/java/org/apache/rocketmq/client/impl/consumer/DefaultMQPushConsumerImpl.java
./client/src/main/java/org/apache/rocketmq/client/impl/consumer/ConsumeMessageConcurrentlyService.java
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
package org.apache.rocketmq.common;

public class KeyBuilder {
    public static final int POP_ORDER_REVIVE_QUEUE = 999;
    private static final String POP_RETRY_SEPARATOR_V1 = "_";
    private static final String POP_RETRY_SEPARATOR_V2 = ":";

    public static String buildPopRetryTopic(String topic, String cid) {
        return MixAll.RETRY_GROUP_TOPIC_PREFIX + cid + POP_RETRY_SEPARATOR_V2 + topic;
    }

    public static String buildPopRetryTopicV1(String topic, String cid) {
        return MixAll.RETRY_GROUP_TOPIC_PREFIX + cid + POP_RETRY_SEPARATOR_V1 + topic;
    }

    public static String parseNormalTopic(String topic, String cid) {
        if (topic.startsWith(MixAll.RETRY_GROUP_TOPIC_PREFIX)) {
            if (topic.startsWith(MixAll.RETRY_GROUP_TOPIC_PREFIX + cid + POP_RETRY_SEPARATOR_V2)) {
                return topic.substring((MixAll.RETRY_GROUP_TOPIC_PREFIX + cid + POP_RETRY_SEPARATOR_V2).length());
            }
            return topic.substring((MixAll.RETRY_GROUP_TOPIC_PREFIX + cid + POP_RETRY_SEPARATOR_V1).length());
        } else {
            return topic;
        }
    }

    public static String parseNormalTopic(String retryTopic) {
        if (isPopRetryTopicV2(retryTopic)) {
            String[] result = retryTopic.split(POP_RETRY_SEPARATOR_V2);
            if (result.length == 2) {
                return result[1];
            }
        }
        return retryTopic;
    }

    public static String parseGroup(String retryTopic) {
        if (isPopRetryTopicV2(retryTopic)) {
            String[] result = retryTopic.split(POP_RETRY_SEPARATOR_V2);
            if (result.length == 2) {
                return result[0].substring(MixAll.RETRY_GROUP_TOPIC_PREFIX.length());
            }
        }
        return retryTopic.substring(MixAll.RETRY_GROUP_TOPIC_PREFIX.length());
    }

    public static String buildPollingKey(String topic, String cid, int queueId) {
        return topic + PopAckConstants.SPLIT + cid + PopAckConstants.SPLIT + queueId;
    }

    public static boolean isPopRetryTopicV2(String retryTopic) {
        return retryTopic.startsWith(MixAll.RETRY_GROUP_TOPIC_PREFIX) && retryTopic.contains(POP_RETRY_SEPARATOR_V2);
    }
}
./common/src/main/java/org/apache/rocketmq/common/KeyBuilder.java
./common/src/test/java/org/apache/rocketmq/common/KeyBuilderTest.java
./common/target/classes/org/apache/rocketmq/common/KeyBuilder.class
./common/target/test-classes/org/apache/rocketmq/common/KeyBuilderTest.c
...[5321 characters omitted]...
ildPopRetryTopic(topic, group);
./common/src/test/java/org/apache/rocketmq/common/KeyBuilderTest.java:61:        assertThat(KeyBuilder.isPopRetryTopicV2(popRetryTopic)).isEqualTo(true);
./common/src/test/java/org/apache/rocketmq/common/KeyBuilderTest.java:62:        String popRetryTopicV1 = KeyBuilder.buildPopRetryTopicV1(topic, group);
./common/src/test/java/org/apache/rocketmq/common/KeyBuilderTest.java:63:        assertThat(KeyBuilder.isPopRetryTopicV2(popRetryTopicV1)).isEqualTo(false);
./broker/src/main/java/org/apache/rocketmq/broker/metrics/ConsumerLagCalculator.java:179:                    String retryTopic = KeyBuilder.buildPopRetryTopic(topic, group);
./broker/src/main/java/org/apache/rocketmq/broker/metrics/ConsumerLagCalculator.java:188:                    if (brokerConfig.isRetrieveMessageFromPopRetryTopicV1()) {
./broker/src/main/java/org/apache/rocketmq/broker/metrics/ConsumerLagCalculator.java:189:                        String retryTopicV1 = KeyBuilder.buildPopRetryTopicV1(topic, group);
./broker/src/main/java/org/apache/rocketmq/broker/longpolling/PopLongPollingService.java:149:        if (KeyBuilder.isPopRetryTopicV2(topic)) {
./broker/src/main/java/org/apache/rocketmq/broker/longpolling/PopLongPollingService.java:150:            notifyTopic = KeyBuilder.parseNormalTopic(topic);
./broker/src/main/java/org/apache/rocketmq/broker/longpolling/PopLongPollingService.java:171:        ConcurrentSkipListSet<PopRequest> remotingCommands = pollingMap.get(KeyBuilder.buildPollingKey(topic, cid, queueId));
./broker/src/main/java/org/apache/rocketmq/broker/longpolling/PopLongPollingService.java:255:        String key = KeyBuilder.buildPollingKey(requestHeader.getTopic(), requestHeader.getConsumerGroup(),
./broker/src/main/java/org/apache/rocketmq/broker/processor/AckMessageProcessor.java:189:            if (rqId == KeyBuilder.POP_ORDER_REVIVE_QUEUE) {
./broker/src/main/java/org/apache/rocketmq/broker/processor/AckMessageProcessor.java:224:                if (rqId == KeyBuilder.POP_ORDER_REVIVE_QUEUE) {
./broker/src/main/java/org/apache/rocketmq/broker/processor/AckMessageProcessor.java:230:            if (rqId == KeyBuilder.POP_ORDER_REVIVE_QUEUE || batchAckMsg.getAckOffsetList().isEmpty()) {
./broker/src/main/java/org/apache/rocketmq/broker/processor/SendMessageProcessor.java:182:            String groupName = KeyBuilder.parseGroup(newTopic);
./broker/src/main/java/org/apache/rocketmq/broker/processor/PeekMessageProcessor.java:137:            TopicConfig retryTopicConfig = this.brokerController.getTopicConfigManager().selectTopicConfig(KeyBuilder.buildPopRetryTopic(requestHeader.getTopic(), requestHeader.getConsumerGroup()));
./broker/src/main/java/org/apache/rocketmq/broker/processor/PeekMessageProcessor.java:157:            TopicConfig retryTopicConfig = this.brokerController.getTopicConfigManager().selectTopicConfig(KeyBuilder.buildPopRetryTopic(requestHeader.getTopic(), requestHeader.getConsumerGroup()));
./broker/src/main/java/org/apache/rocketmq/broker/processor/PeekMessageProcessor.java:229:        String topic = isRetry ? KeyBuilder.buildPopRetryTopic(requestHeader.getTopic(), requestHeader.getConsumerGroup()) : requestHeader.getTopic();
./broker/src/main/java/org/apache/rocketmq/broker/processor/PollingInfoProcessor.java:108:        String key = KeyBuilder.buildPollingKey(requestHeader.getTopic(), requestHeader.getConsumerGroup(), requestHeader.getQueueId());
./broker/src/main/java/org/apache/rocketmq/broker/processor/PopMessageProcessor.java:299:                String retryTopic = KeyBuilder.buildPopRetryTopic(requestHeader.getTopic(), requestHeader.getConsumerGroup());
./broker/src/main/java/org/apache/rocketmq/broker/processor/PopMessageProcessor.java:333:                String retryTopic = KeyBuilder.buildPopRetryTopic(requestHeader.getTopic(), requestHeader.getConsumerGroup());
./broker/src/main/java/org/apache/rocketmq/broker/processor/PopMessageProcessor.java:345:            reviveQid = KeyBuilder.POP_ORDER_REVIVE_QUEUE;
./broker/src/main/java/org/apache/rocketmq/broker/processor/PopMessageProcessor.java:359:                this.brokerController.getTopicConfigManager().selectTopicConfig(KeyBuilder.buildPopRetryTopic(requestHeader.getTopic(), requestHeader.getConsumerGroup()));
./broker/src/main/java/org/apache/rocketmq/broker/processor/PopMessageProcessor.java:367:            if (brokerController.getBrokerConfig().isRetrieveMessageFromPopRetryTopicV1()) {
./broker/src/main/java/org/apache/rocketmq/broker/processor/PopMessageProcessor.java:369:                    this.brokerController.getTopicConfigManager().selectTopicConfig(KeyBuilder.buildPopRetryTopicV1(requestHeader.getTopic(), requestHeader.getConsumerGroup()));
./broker/src/main/java/org/apache/rocketmq/broker/processor/PopMessageProcessor.java:394:                this.brokerController.getTopicConfigManager().selectTopicConfig(KeyBuilder.buildPopRetryTopic(requestHeader.getTopic(), requestHeader.getConsumerGroup()));
./broker/src/main/java/org/apache/rocketmq/broker/processor/PopMessageProcessor.java:402:            if (brokerController.getBrokerConfig().isRetrieveMessageFromPopRetryTopicV1()) {
./broker/src/main/java/org/apache/rocketmq/broker/processor/PopMessageProcessor.java:404:                    this.brokerController.getTopicConfigManager().selectTopicConfig(KeyBuilder.buildPopRetryTopicV1(requestHeader.getTopic(), requestHeader.getConsumerGroup()));
./broker/src/main/java/org/apache/rocketmq/broker/processor/PopMessageProcessor.java:496:        String topic = isRetry ? KeyBuilder.buildPopRetryTopic(requestHeader.getTopic(),
./broker/src/main/java/org/apache/rocketmq/broker/processor/PopReviveService.java:106:            msgInner.setTopic(KeyBuilder.buildPopRetryTopic(popCheckPoint.getTopic(), popCheckPoint.getCId()));
./broker/src/main/java/org/apache/rocketmq/broker/processor/PopReviveService.java:475:            String normalTopic = KeyBuilder.parseNormalTopic(popCheckPoint.getTopic(), popCheckPoint.getCId());
./broker/src/main/java/org/apache/rocketmq/broker/processor/NotificationProcessor.java:125:            TopicConfig retryTopicConfig = this.brokerController.getTopicConfigManager().selectTopicConfig(KeyBuilder.buildPopRetryTopic(requestHeader.getTopic(), requestHeader.getConsumerGroup()));
./broker/src/main/java/org/apache/rocketmq/broker/processor/NotificationProcessor.java:153:                    this.brokerController.getTopicConfigManager().selectTopicConfig(KeyBuilder.buildPopRetryTopic(requestHeader.getTopic(), requestHeader.getConsumerGroup()));
./broker/src/main/java/org/apache/rocketmq/broker/processor/NotificationProcessor.java:182:        String topic = isRetry ? KeyBuilder.buildPopRetryTopic(requestHeader.getTopic(), requestHeader.getConsumerGroup()) : requestHeader.getTopic();
./broker/src/main/java/org/apache/rocketmq/broker/processor/AdminBrokerProcessor.java:558:                final String popRetryTopic = KeyBuilder.buildPopRetryTopic(topic, group);
./broker/src/main/java/org/apache/rocketmq/broker/processor/AdminBrokerProcessor.java:562:                final String popRetryTopicV1 = KeyBuilder.buildPopRetryTopicV1(topic, group);
./broker/src/main/java/org/apache/rocketmq/broker/processor/AdminBrokerProcessor.java:563:                if (brokerController.getTopicConfigManager().selectTopicConfig(popRetryTopicV1) != null) {
./broker/src/main/java/org/apache/rocketmq/broker/processor/AdminBrokerProcessor.java:564:                    deleteTopicInBroker(popRetryTopicV1);
./broker/src/main/java/org/apache/rocketmq/broker/processor/PopBufferMergeService.java:183:        return getLatestOffset(KeyBuilder.buildPollingKey(topic, group, queueId));
./broker/src/main/java/org/apache/rocketmq/broker/filter/ExpressionForRetryMessageFilter.java:66:            String group = KeyBuilder.parseGroup(subscriptionData.getTopic());
./broker/src/test/java/org/apache/rocketmq/broker/processor/AdminBrokerProcessorTest.java:286:        topicConfigTable.put(KeyBuilder.buildPopRetryTopic(topic, "cid1"), new TopicConfig());
./broker/src/test/java/org/apache/rocketmq/broker/processor/AdminBrokerProcessorTest.java:289:        topicConfigTable.put(KeyBuilder.buildPopRetryTopic(anotherTopic, "cid2"), new TopicConfig());
./broker/src/test/java/org/apache/rocketmq/broker/processor/AdminBrokerProcessorTest.java:304:        verify(topicConfigManager).deleteTopicConfig(KeyBuilder.buildPopRetryTopic(topic, "cid1"));
./acl/src/main/java/org/apache/rocketmq/acl/plain/PlainAccessResource.java:345:        return KeyBuilder.parseGroup(retryTopic);
./test/src/test/java/org/apache/rocketmq/test/container/PopSlaveActingMasterIT.java:90:        String retryTopic = KeyBuilder.buildPopRetryTopic(topic, CONSUME_GROUP);
./test/src/test/java/org/apache/rocketmq/test/container/PopSlaveActingMasterIT.java:154:        String retryTopic = KeyBuilder.buildPopRetryTopic(topic, CONSUME_GROUP);
./test/src/test/java/org/apache/rocketmq/test/container/PopSlaveActingMasterIT.java:234:        String retryTopic = KeyBuilder.buildPopRetryTopic(topic, CONSUME_GROUP);
./test/src/test/java/org/apache/rocketmq/test/container/PopSlaveActingMasterIT.java:315:        String retryTopic = KeyBuilder.buildPopRetryTopic(topic, CONSUME_GROUP);
./test/src/test/java/org/apache/rocketmq/test/container/PopSlaveActingMasterIT.java:402:        String retryTopic = KeyBuilder.buildPopRetryTopic(topic, CONSUME_GROUP);
./client/src/main/java/org/apache/rocketmq/client/impl/consumer/RebalanceImpl.java:578:                    final String retryTopic = KeyBuilder.buildPopRetryTopic(topic, getConsumerGroup());
./client/src/main/java/org/apache/rocketmq/client/impl/consumer/RebalanceImpl.java:588:                    final String retryTopic = KeyBuilder.buildPopRetryTopic(topic, getConsumerGroup());
./client/src/main/java/org/apache/rocketmq/client/impl/consumer/DefaultMQPushConsumerImpl.java:1523:                String normalTopic = KeyBuilder.parseNormalTopic(msg.getTopic(), consumerGroup);

~~~

#### 2. bash

~~~
cd /testbed; grep -rnE "RETRY_GROUP_TOPIC_PREFIX" --include=*.java . | grep -v import; cat common/src/main/java/org/apache/rocketmq/common/topic/TopicValidator.java | head -150
~~~

**Result 2**

~~~
exit code 0, 0.2s
./proxy/src/main/java/org/apache/rocketmq/proxy/processor/ProducerProcessor.java:183:        if (requestHeader.getTopic().startsWith(MixAll.RETRY_GROUP_TOPIC_PREFIX)) {
./proxy/src/test/java/org/apache/rocketmq/proxy/processor/ConsumerProcessorTest.java:159:        ReceiptHandle handle = create(createMessageExt(MixAll.RETRY_GROUP_TOPIC_PREFIX + TOPIC, "", 0, 3000));
./proxy/src/test/java/org/apache/rocketmq/proxy/processor/ConsumerProcessorTest.java:282:        ReceiptHandle handle = create(createMessageExt(MixAll.RETRY_GROUP_TOPIC_PREFIX + TOPIC, "", 0, 3000));
./tools/src/main/java/org/apache/rocketmq/tools/command/consumer/DeleteSubscriptionGroupCommand.java:100:                    adminExt.deleteTopic(MixAll.RETRY_GROUP_TOPIC_PREFIX + groupName, clusterName);
./tools/src/main/java/org/apache/rocketmq/tools/command/consumer/ConsumerProgressSubCommand.java:215:                    if (topic.startsWith(MixAll.RETRY_GROUP_TOPIC_PREFIX)) {
./tools/src/main/java/org/apache/rocketmq/tools/command/topic/TopicListSubCommand.java:78:                    if (topic.startsWith(MixAll.RETRY_GROUP_TOPIC_PREFIX)
./tools/src/main/java/org/apache/rocketmq/tools/command/stats/StatsAllSubCommand.java:188:                if (topic.startsWith(MixAll.RETRY_GROUP_TOPIC_PREFIX) || topic.startsWith(MixAll.DLQ_GROUP_TOPIC_PREFIX)) {
./tools/src/main/java/org/apache/rocketmq/tools/monitor/MonitorService.java:175:            if (topic.startsWith(MixAll.RETRY_GROUP_TOPIC_PREFIX)) {
./tools/src/main/java/org/apache/rocketmq/tools/admin/DefaultMQAdminExtImpl.java:1298:        String topic = MixAll.RETRY_GROUP_TOPIC_PREFIX + consumerGroup;
./tools/src/main/java/org/apache/rocketmq/tools/admin/DefaultMQAdminExtImpl.java:1665:                    MixAll.RETRY_GROUP_TOPIC_PREFIX, MixAll.DLQ_GROUP_TOPIC_PREFIX)) {
./remoting/src/main/java/org/apache/rocketmq/remoting/protocol/NamespaceUtil.java:26:    public static final int RETRY_PREFIX_LENGTH = MixAll.RETRY_GROUP_TOPIC_PREFIX.length();
./remoting/src/main/java/org/apache/rocketmq/remoting/protocol/NamespaceUtil.java:44:            stringBuilder.append(MixAll.RETRY_GROUP_TOPIC_PREFIX);
./remoting/src/main/java/org/apache/rocketmq/remoting/protocol/NamespaceUtil.java:97:            stringBuilder.append(MixAll.RETRY_GROUP_TOPIC_PREFIX);
./remoting/src/main/java/org/apache/rocketmq/remoting/protocol/NamespaceUtil.java:124:            .append(MixAll.RETRY_GROUP_TOPIC_PREFIX)
./remoting/src/main/java/org/apache/rocketmq/remoting/protocol/NamespaceUtil.java:167:        return StringUtils.isNotBlank(resource) && resource.startsWith(MixAll.RETRY_GROUP_TOPIC_PREFIX);
./remoting/src/main/java/org/apache/rocketmq/remoting/protocol/header/ExtraInfoUtil.java:112:        if (topic.startsWith(MixAll.RETRY_GROUP_TOPIC_PREFIX)) {
./remoting/src/main/java/org/apache/rocketmq/remoting/protocol/header/ExtraInfoUtil.java:122:        if (topic.startsWith(MixAll.RETRY_GROUP_TOPIC_PREFIX)) {
./remoting/src/main/java/org/apache/rocketmq/remoting/protocol/header/ExtraInfoUtil.java:282:        return (topic.startsWith(MixAll.RETRY_GROUP_TOPIC_PREFIX) ? RETRY_TOPIC : NORMAL_TOPIC) + "@" + key;
./remoting/src/main/java/org/apache/rocketmq/remoting/protocol/header/ExtraInfoUtil.java:286:        return ((topic.startsWith(MixAll.RETRY_GROUP_TOPIC_PREFIX) || popCk != null) ? RETRY_TOPIC : NORMAL_TOPIC) + "@" + key;
./remoting/src/main/java/org/apache/rocketmq/remoting/protocol/header/ExtraInfoUtil.java:294:        return (topic.startsWith(MixAll.RETRY_GROUP_TOPIC_PREFIX) ? RETRY_TOPIC : NORMAL_TOPIC) + "@" + getQueueOffsetKeyValueKey(queueId, queueOffset);
./remoting/src/test/java/org/apache/rocketmq/remoting/protocol/NamespaceUtilTest.java:36:    private static final String RETRY_TOPIC = MixAll.RETRY_GROUP_TOPIC_PREFIX + GROUP_ID;
./remoting/src/test/java/org/apache/rocketmq/remoting/protocol/NamespaceUtilTest.java:38:        MixAll.RETRY_GROUP_TOPIC_PREFIX + INSTANCE_ID + NamespaceUtil.NAMESPACE_SEPARATOR + GROUP_ID;
./common/src/main/java/org/apache/rocketmq/common/message/MessageBatch.java:51:            if (message.getTopic().startsWith(MixAll.RETRY_GROUP_TOPIC_PREFIX)) {
./common/src/main/java/org/apache/rocketmq/common/KeyBuilder.java:25:        return MixAll.RETRY_GROUP_TOPIC_PREFIX + cid + POP_RETRY_SEPARATOR_V2 + topic;
./common/src/main/java/org/apache/rocketmq/common/KeyBuilder.java:29:        return MixAll.RETRY_GROUP_TOPIC_PREFIX + cid + POP_RETRY_SEPARATOR_V1 + topic;
./common/src/main/java/org/apache/rocketmq/common/KeyBuilder.java:33:        if (topic.startsWith(MixAll.RETRY_GROUP_TOPIC_PREFIX)) {
./common/src/main/java/org/apache/rocketmq/common/KeyBuilder.java:34:            if (topic.startsWith(MixAll.RETRY_GROUP_TOPIC_PREFIX + cid + POP_RETRY_SEPARATOR_V2)) {
./common/src/main/java/org/apache/rocketmq/common/KeyBuilder.java:35:                return topic.substring((MixAll.RETRY_GROUP_TOPIC_PREFIX + cid + POP_RETRY_SEPARATOR_V2).length());
./common/src/main/java/org/apache/rocketmq/common/KeyBuilder.java:37:            return topic.substring((MixAll.RETRY_GROUP_TOPIC_PREFIX + cid + POP_RETRY_SEPARATOR_V1).length());
./common/src/main/java/org/apache/rocketmq/common/KeyBuilder.java:57:                return result[0].substring(MixAll.RETRY_GROUP_TOPIC_PREFIX.length());
./common/src/main/java/org/apache/rocketmq/common/KeyBuilder.java:60:        return retryTopic.substring(MixAll.RETRY_GROUP_TOPIC_PREFIX.length());
./common/src/main/java/org/apache/rocketmq/common/KeyBuilder.java:68:        return retryTopic.startsWith(MixAll.RETRY_GROUP_TOPIC_PREFIX) && retryTopic.contains(POP_RETRY_SEPARATOR_V2);
./common/src/main/java/org/apache/rocketmq/common/MixAll.java:92:    public static final String RETRY_GROUP_TOPIC_PREFIX = "%RETRY%";
./common/src/main/java/org/apache/rocketmq/common/MixAll.java:149:        return RETRY_GROUP_TOPIC_PREFIX + consumerGroup;
./common/src/test/java/org/apache/rocketmq/common/MessageBatchTest.java:68:        messages.get(1).setTopic(MixAll.RETRY_GROUP_TOPIC_PREF
...[3522 characters omitted]...
andomStringUtils.randomAlphabetic(256 - MixAll.RETRY_GROUP_TOPIC_PREFIX.length()).toUpperCase());
./acl/src/main/java/org/apache/rocketmq/acl/plain/PlainAccessResource.java:327:        return null != topic && topic.startsWith(MixAll.RETRY_GROUP_TOPIC_PREFIX);
./store/src/main/java/org/apache/rocketmq/store/queue/MultiDispatchUtils.java:41:            && !topic.startsWith(MixAll.RETRY_GROUP_TOPIC_PREFIX)
./store/src/main/java/org/apache/rocketmq/store/DefaultMessageStore.java:2894:            if (prop == null || dispatchRequest.getTopic().startsWith(MixAll.RETRY_GROUP_TOPIC_PREFIX)) {
./store/src/main/java/org/apache/rocketmq/store/CommitLog.java:2237:        return StringUtils.isNoneBlank(msg.getProperty(MessageConst.PROPERTY_INNER_MULTI_DISPATCH)) && !msg.getTopic().startsWith(MixAll.RETRY_GROUP_TOPIC_PREFIX);
./client/src/main/java/org/apache/rocketmq/client/impl/consumer/RebalanceImpl.java:250:                    if (!topic.startsWith(MixAll.RETRY_GROUP_TOPIC_PREFIX)) {
./client/src/main/java/org/apache/rocketmq/client/impl/consumer/RebalanceImpl.java:322:                    if (!topic.startsWith(MixAll.RETRY_GROUP_TOPIC_PREFIX)) {
./client/src/main/java/org/apache/rocketmq/client/impl/consumer/RebalanceImpl.java:573:        if (!topic.startsWith(MixAll.RETRY_GROUP_TOPIC_PREFIX)) {
./client/src/main/java/org/apache/rocketmq/client/impl/consumer/DefaultMQPushConsumerImpl.java:435:                if (!pullRequest.getMessageQueue().getTopic().startsWith(MixAll.RETRY_GROUP_TOPIC_PREFIX)) {
./client/src/main/java/org/apache/rocketmq/client/impl/consumer/DefaultMQPushConsumerImpl.java:589:                if (!popRequest.getMessageQueue().getTopic().startsWith(MixAll.RETRY_GROUP_TOPIC_PREFIX)) {
./client/src/main/java/org/apache/rocketmq/client/impl/consumer/DefaultMQPushConsumerImpl.java:1520:        String popRetryPrefix = MixAll.RETRY_GROUP_TOPIC_PREFIX + consumerGroup + "_";
./client/src/main/java/org/apache/rocketmq/client/impl/consumer/RebalanceLitePullImpl.java:99:                    if (mq.getTopic().startsWith(MixAll.RETRY_GROUP_TOPIC_PREFIX)) { // First start, no offset
./client/src/main/java/org/apache/rocketmq/client/impl/consumer/RebalanceLitePullImpl.java:130:                    if (mq.getTopic().startsWith(MixAll.RETRY_GROUP_TOPIC_PREFIX)) {
./client/src/main/java/org/apache/rocketmq/client/impl/consumer/RebalancePushImpl.java:187:                    if (mq.getTopic().startsWith(MixAll.RETRY_GROUP_TOPIC_PREFIX)) {
./client/src/main/java/org/apache/rocketmq/client/impl/consumer/RebalancePushImpl.java:221:                    if (mq.getTopic().startsWith(MixAll.RETRY_GROUP_TOPIC_PREFIX)) {
./client/src/main/java/org/apache/rocketmq/client/impl/factory/MQClientInstance.java:785:                    if (!topic.startsWith(MixAll.RETRY_GROUP_TOPIC_PREFIX) && !topic.equals(TopicValidator.AUTO_CREATE_TOPIC_KEY_TOPIC)) {
./client/src/main/java/org/apache/rocketmq/client/impl/MQClientAPIImpl.java:2666:                            if (topic.startsWith(MixAll.RETRY_GROUP_TOPIC_PREFIX)) {
./client/src/main/java/org/apache/rocketmq/client/impl/MQClientAPIImpl.java:2696:                            if (topic.startsWith(MixAll.RETRY_GROUP_TOPIC_PREFIX)) {
./client/src/main/java/org/apache/rocketmq/client/impl/MQClientAPIImpl.java:2725:                            if (topic.startsWith(MixAll.RETRY_GROUP_TOPIC_PREFIX)) {
./client/src/main/java/org/apache/rocketmq/client/impl/producer/DefaultMQProducerImpl.java:956:                if (requestHeader.getTopic().startsWith(MixAll.RETRY_GROUP_TOPIC_PREFIX)) {
./client/src/main/java/org/apache/rocketmq/client/producer/DefaultMQProducer.java:417:        if (msg.getTopic().startsWith(MixAll.RETRY_GROUP_TOPIC_PREFIX)) {
./client/src/test/java/org/apache/rocketmq/client/impl/consumer/RebalancePushImplTest.java:58:    private MessageQueue retryMq = new MessageQueue(MixAll.RETRY_GROUP_TOPIC_PREFIX + "group", "broker1", 0);
./client/src/test/java/org/apache/rocketmq/client/impl/consumer/RebalanceLitePullImplTest.java:38:    private MessageQueue retryMq = new MessageQueue(MixAll.RETRY_GROUP_TOPIC_PREFIX + "group", "broker1", 0);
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
package org.apache.rocketmq.common.topic;

import java.util.HashSet;
import java.util.Set;
import org.apache.rocketmq.common.UtilAll;

public class TopicValidator {

    public static final String AUTO_CREATE_TOPIC_KEY_TOPIC = "TBW102"; // Will be created at broker when isAutoCreateTopicEnable
    public static final String RMQ_SYS_SCHEDULE_TOPIC = "SCHEDULE_TOPIC_XXXX";
    public static final String RMQ_SYS_BENCHMARK_TOPIC = "BenchmarkTest";
    public static final String RMQ_SYS_TRANS_HALF_TOPIC = "RMQ_SYS_TRANS_HALF_TOPIC";
    public static final String RMQ_SYS_TRACE_TOPIC = "RMQ_SYS_TRACE_TOPIC";
    public static final String RMQ_SYS_TRANS_OP_HALF_TOPIC = "RMQ_SYS_TRANS_OP_HALF_TOPIC";
    public static final String RMQ_SYS_TRANS_CHECK_MAX_TIME_TOPIC = "TRANS_CHECK_MAX_TIME_TOPIC";
    public static final String RMQ_SYS_SELF_TEST_TOPIC = "SELF_TEST_TOPIC";
    public static final String RMQ_SYS_OFFSET_MOVED_EVENT = "OFFSET_MOVED_EVENT";
    public static final String RMQ_SYS_ROCKSDB_OFFSET_TOPIC = "CHECKPOINT_TOPIC";

    public static final String SYSTEM_TOPIC_PREFIX = "rmq_sys_";
    public static final String SYNC_BROKER_MEMBER_GROUP_PREFIX = SYSTEM_TOPIC_PREFIX + "SYNC_BROKER_MEMBER_";

    public static final boolean[] VALID_CHAR_BIT_MAP = new boolean[128];
    private static final int TOPIC_MAX_LENGTH = 127;

    private static final Set<String> SYSTEM_TOPIC_SET = new HashSet<>();

    /**
     * Topics'set which client can not send msg!
     */
    private static final Set<String> NOT_ALLOWED_SEND_TOPIC_SET = new HashSet<>();

    static {
        SYSTEM_TOPIC_SET.add(AUTO_CREATE_TOPIC_KEY_TOPIC);
        SYSTEM_TOPIC_SET.add(RMQ_SYS_SCHEDULE_TOPIC);
        SYSTEM_TOPIC_SET.add(RMQ_SYS_BENCHMARK_TOPIC);
        SYSTEM_TOPIC_SET.add(RMQ_SYS_TRANS_HALF_TOPIC);
        SYSTEM_TOPIC_SET.add(RMQ_SYS_TRACE_TOPIC);
        SYSTEM_TOPIC_SET.add(RMQ_SYS_TRANS_OP_HALF_TOPIC);
        SYSTEM_TOPIC_SET.add(RMQ_SYS_TRANS_CHECK_MAX_TIME_TOPIC);
        SYSTEM_TOPIC_SET.add(RMQ_SYS_SELF_TEST_TOPIC);
        SYSTEM_TOPIC_SET.add(RMQ_SYS_OFFSET_MOVED_EVENT);
        SYSTEM_TOPIC_SET.add(RMQ_SYS_ROCKSDB_OFFSET_TOPIC);

        NOT_ALLOWED_SEND_TOPIC_SET.add(RMQ_SYS_SCHEDULE_TOPIC);
        NOT_ALLOWED_SEND_TOPIC_SET.add(RMQ_SYS_TRANS_HALF_TOPIC);
        NOT_ALLOWED_SEND_TOPIC_SET.add(RMQ_SYS_TRANS_OP_HALF_TOPIC);
        NOT_ALLOWED_SEND_TOPIC_SET.add(RMQ_SYS_TRANS_CHECK_MAX_TIME_TOPIC);
        NOT_ALLOWED_SEND_TOPIC_SET.add(RMQ_SYS_SELF_TEST_TOPIC);
        NOT_ALLOWED_SEND_TOPIC_SET.add(RMQ_SYS_OFFSET_MOVED_EVENT);

        // regex: ^[%|a-zA-Z0-9_-]+$
        // %
        VALID_CHAR_BIT_MAP['%'] = true;
        // -
        VALID_CHAR_BIT_MAP['-'] = true;
        // _
        VALID_CHAR_BIT_MAP['_'] = true;
        // |
        VALID_CHAR_BIT_MAP['|'] = true;
        for (int i = 0; i < VALID_CHAR_BIT_MAP.length; i++) {
            if (i >= '0' && i <= '9') {
                // 0-9
                VALID_CHAR_BIT_MAP[i] = true;
            } else if (i >= 'A' && i <= 'Z') {
                // A-Z
                VALID_CHAR_BIT_MAP[i] = true;
            } else if (i >= 'a' && i <= 'z') {
                // a-z
                VALID_CHAR_BIT_MAP[i] = true;
            }
        }
    }

    public static boolean isTopicOrGroupIllegal(String str) {
        int strLen = str.length();
        int len = VALID_CHAR_BIT_MAP.length;
        boolean[] bitMap = VALID_CHAR_BIT_MAP;
        for (int i = 0; i < strLen; i++) {
            char ch = str.charAt(i);
            if (ch >= len || !bitMap[ch]) {
                return true;
            }
        }
        return false;
    }

    public static ValidateTopicResult validateTopic(String topic) {

        if (UtilAll.isBlank(topic)) {
            return new ValidateTopicResult(false, "The specified topic is blank.");
        }

        if (isTopicOrGroupIllegal(topic)) {
            return new ValidateTopicResult(false, "The specified topic contains illegal characters, allowing only ^[%|a-zA-Z0-9_-]+$");
        }

        if (topic.length() > TOPIC_MAX_LENGTH) {
            return new ValidateTopicResult(false, "The specified topic is longer than topic max length.");
        }

        return new ValidateTopicResult(true, "");
    }

    public static class ValidateTopicResult {
        private final boolean valid;
        private final String remark;

        public ValidateTopicResult(boolean valid, String remark) {
            this.valid = valid;
            this.remark = remark;
        }

        public boolean isValid() {
            return valid;
        }

        public String getRemark() {
            return remark;
        }
    }

    public static boolean isSystemTopic(String topic) {
        return SYSTEM_TOPIC_SET.contains(topic) || topic.startsWith(SYSTEM_TOPIC_PREFIX);
    }

    public static boolean isNotAllowedSendTopic(String topic) {
        return NOT_ALLOWED_SEND_TOPIC_SET.contains(topic);
    }

    public static void addSystemTopic(String systemTopic) {
        SYSTEM_TOPIC_SET.add(systemTopic);
    }


~~~

**Assistant**

~~~
The repo already has a partial v2, using `:` as the separator. I'll check its history, its tests and every place it's used.
~~~

#### 3. bash

~~~
cd /testbed; git diff pom.xml | head -40; git log --format='%h %ad %s' -- common/src/main/java/org/apache/rocketmq/common/KeyBuilder.java common/src/test/java/org/apache/rocketmq/common/KeyBuilderTest.java; for c in $(git log --format=%h -3 -- common/src/main/java/org/apache/rocketmq/common/KeyBuilder.java); do git show --stat $c | head -60; done; sed -n 17,80p common/src/test/java/org/apache/rocketmq/common/KeyBuilderTest.java
~~~

**Result 3**

~~~
exit code 0, 0.4s
diff --git a/pom.xml b/pom.xml
index 57fb1b408..743794689 100644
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
5b43387be Thu Nov 23 14:53:48 2023 +0800 [ISSUE #7543] Retry topic v2 in pop (#7544)
467b38277 Mon Mar 14 14:05:05 2022 +0800 feature(namesrv&common):[RIP-29]Optimize RocketMQ NameServer (#3974)
86bea21b4 Tue Mar 9 11:04:46 2021 +0800 [RIP-19] Pop Consuming (common)
commit 5b43387be33506e4c19df4783724d06b1dfdc062
Author: [author removed]
Date:   Thu Nov 23 14:53:48 2023 +0800

    [ISSUE #7543] Retry topic v2 in pop (#7544)

    * Implement pop retry topic v2

    * Use pop retry topic v2 to notify the origin topic

    * add parse group

    * retry topic v2 compatibility

     * calculate consumer lag

     * delete retry topic

 .../rocketmq/acl/plain/PlainAccessResource.java    |  3 +-
 .../filter/ExpressionForRetryMessageFilter.java    |  3 +-
 .../longpolling/NotifyMessageArrivingListener.java |  3 +-
 .../broker/longpolling/PopLongPollingService.java  | 10 ++++
 .../broker/metrics/ConsumerLagCalculator.java      | 11 ++++
 .../broker/processor/AdminBrokerProcessor.java     |  4 ++
 .../broker/processor/NotificationProcessor.java    |  2 +-
 .../broker/processor/PopMessageProcessor.java      | 24 +++++++-
 .../broker/processor/PopReviveService.java         |  9 ---
 .../broker/processor/SendMessageProcessor.java     |  3 +-
 .../org/apache/rocketmq/common/BrokerConfig.java   | 10 ++++
 .../org/apache/rocketmq/common/KeyBuilder.java     | 37 ++++++++++--
 .../org/apache/rocketmq/common/KeyBuilderTest.java | 65 ++++++++++++++++++++++
 .../consumer/ConsumerProgressSubCommand.java       |  3 +-
 .../rocketmq/tools/monitor/MonitorService.java     |  3 +-
 15 files changed, 168 insertions(+), 22 deletions(-)
commit 467b382777e1da8f9ecd54a2ee26aac474337708
Author: [author removed]
Date:   Mon Mar 14 14:05:05 2022 +0800

    feature(namesrv&common):[RIP-29]Optimize RocketMQ NameServer (#3974)

 .../rocketmq/common/AbstractBrokerRunnable.java    |   42 +
 .../org/apache/rocketmq/common/BrokerConfig.java   |  404 +++++--
 .../org/apache/rocketmq/common/BrokerIdentity.java |  149 +++
 .../org/apache/rocketmq/common/BrokerSyncInfo.java |   70 ++
 .../org/apache/rocketmq/common/Configuration.java  |   41 +
 .../org/apache/rocketmq/common/DataVersion.java    |   49 +-
 .../org/apache/rocketmq/common/KeyBuilder.java     |    4 +
 .../org/apache/rocketmq/common/LockCallback.java   |   26 +
 .../java/org/apache/rocketmq/common/MixAll.java    |    4 +
 .../apache/rocketmq/common/PopAckConstants.java    |    9 +
 .../org/apache/rocketmq/common/ServiceThread.java  |    8 +-
 .../apache/rocketmq/common/ThreadFactoryImpl.java  |   13 +
 .../org/apache/rocketmq/common/TopicConfig.java    |   61 +-
 .../org/apache/rocketmq/common/UnlockCallback.java |   23 +
 .../java/org/apache/rocketmq/common/UtilAll.java   |  108 +-
 .../rocketmq/common/constant/LoggerName.java       |    7 +-
 .../apache/rocketmq/common/constant/PermName.java  |   18 +-
 .../rocketmq/common/future/FutureTaskExt.java      |   39 +
 .../rocketmq/common/message/MessageConst.java      |   26 +-
 .../rocketmq/common/message/MessageDecoder.java    |  156 ++-
 .../apache/rocketmq/common/message/MessageExt.java |   55 +
 .../rocketmq/common/message/MessageExtBatch.java   |   51 +
 .../common/message/MessageExtBrokerInner.java      |   63 ++
 .../rocketmq/common/message/MessageType.java       |   28 +-
 .../rocketmq/common/message/MessageVersion.java    |   70 ++
 .../common/namesrv/DefaultTopAddressing.java       |  165 +++
 .../common/namesrv/NameServerUpdateCallback.java   |   21 +
 .../rocketmq/common/namesrv/NamesrvConfig.java     |  117 +++
 .../rocketmq/common/namesrv/TopAddressing.java     |   88 +-
 .../rocketmq/common/protocol/ForbiddenType.java    |   48 +
 .../rocketmq/common/protocol/RequestCode.java      |   34 +
 .../rocketmq/common/protocol/ResponseCode.java     |    7 +-
 .../common/protocol/body/BrokerMemberGroup.java    |   90 ++
 .../protocol/body/CheckClientRequestBody.java      |    9 +
 .../rocketmq/common/protocol/body/ClusterInfo.java |   14 +-
 .../body/ConsumerOffsetSerializeWrapper.java       |   10 +
 .../common/protocol/body/ConsumerRunningInfo.java  |   31 +-
 .../body/GetBrokerMemberGroupResponseBody.java     |   33 +
 .../protocol/body/GetRemoteClientConfigBody.java   |   34 +
 .../common/protocol/body/HARuntimeInfo.java        |  188 ++++
 .../common/protocol/body/LockBatchRequestBody.java |    9 +
 .../body/QuerySubscriptionResponseBody.java        |   52 +
 .../protocol/body/UnlockBatchRequestBody.java      |    9 +
 .../protocol/header/AddBrokerRequestHeader.java    |   40 +
 .../ConsumeMessageDirectlyResultRequestHeader.java |   30 +
 .../DeleteSubscriptionGroupRequestHeader.java      |   10 +-
 .../header/ExchangeHAInfoRequestHeader.java        |   62 ++
 .../header/ExchangeHAInfoResponseHeader.java       |   62 ++
 .../header/GetBrokerMemberGroupRequestHeader.java  |   51 +
 .../protocol/header/GetMaxOffsetRequestHeader.java |   17 +
 .../GetSubscriptionGroupConfigRequestHeader.java   |   49 +
 .../header/InitConsumerOffsetRequestHeader.java    |   48 +
 .../protocol/header/NotificationRequestHeader.java |   84 ++
 .../header/NotificationResponseHeader.java         |   40 +
commit 86bea21b4dc701e6cba5977b09e6f4e874494d19
Author: [author removed]
Date:   Tue Mar 9 11:04:46 2021 +0800

    [RIP-19] Pop Consuming (common)

 .../org/apache/rocketmq/common/BrokerConfig.java   | 154 ++++++++++++
 .../org/apache/rocketmq/common/KeyBuilder.java     |  37 +++
 .../apache/rocketmq/common/PopAckConstants.java    |  35 +++
 .../rocketmq/common/constant/ConsumeInitMode.java  |  22 ++
 .../rocketmq/common/constant/LoggerName.java       |   1 +
 .../rocketmq/common/message/MessageConst.java      |   4 +
 .../rocketmq/common/message/MessageDecoder.java    |   2 +-
 .../common/message/MessageQueueAssignment.java     |  83 +++++++
 .../common/message/MessageRequestMode.java         |  43 ++++
 .../rocketmq/common/protocol/RequestCode.java      |   7 +
 .../rocketmq/common/protocol/ResponseCode.java     |   3 +
 .../common/protocol/body/ConsumerRunningInfo.java  |  32 +++
 .../common/protocol/body/PopProcessQueueInfo.java  |  59 +++++
 .../protocol/body/QueryAssignmentRequestBody.java  |  74 ++++++
 .../protocol/body/QueryAssignmentResponseBody.java |  36 +++
 .../body/SetMessageRequestModeRequestBody.java     |  70 ++++++
 .../protocol/header/AckMessageRequestHeader.java   |  85 +++++++
 .../header/ChangeInvisibleTimeRequestHeader.java   |  97 ++++++++
 .../header/ChangeInvisibleTimeResponseHeader.java  |  61 +++++
 .../common/protocol/header/ExtraInfoUtil.java      | 258 +++++++++++++++++++++
 .../protocol/header/PopMessageRequestHeader.java   | 155 +++++++++++++
 .../protocol/header/PopMessageResponseHeader.java  | 102 ++++++++
 .../rocketmq/common/utils/DataConverter.java       |  42 ++++
 23 files changed, 1461 insertions(+), 1 deletion(-)

package org.apache.rocketmq.common;

import org.junit.Test;

import static org.assertj.core.api.Assertions.assertThat;

public class KeyBuilderTest {
    String topic = "test-topic";
    String group = "test-group";

    @Test
    public void buildPopRetryTopic() {
        assertThat(KeyBuilder.buildPopRetryTopic(topic, group)).isEqualTo(MixAll.RETRY_GROUP_TOPIC_PREFIX + group + ":" + topic);
    }

    @Test
    public void buildPopRetryTopicV1() {
        assertThat(KeyBuilder.buildPopRetryTopicV1(topic, group)).isEqualTo(MixAll.RETRY_GROUP_TOPIC_PREFIX + group + "_" + topic);
    }

    @Test
    public void parseNormalTopic() {
        String popRetryTopic = KeyBuilder.buildPopRetryTopic(topic, group);
        assertThat(KeyBuilder.parseNormalTopic(popRetryTopic, group)).isEqualTo(topic);
        String popRetryTopicV1 = KeyBuilder.buildPopRetryTopicV1(topic, group);
        assertThat(KeyBuilder.parseNormalTopic(popRetryTopicV1, group)).isEqualTo(topic);
    }

    @Test
    public void testParseNormalTopic() {
        String popRetryTopic = KeyBuilder.buildPopRetryTopic(topic, group);
        assertThat(KeyBuilder.parseNormalTopic(popRetryTopic)).isEqualTo(topic);
    }

    @Test
    public void parseGroup() {
        String popRetryTopic = KeyBuilder.buildPopRetryTopic(topic, group);
        assertThat(KeyBuilder.parseGroup(popRetryTopic)).isEqualTo(group);
    }

    @Test
    public void isPopRetryTopicV2() {
        String popRetryTopic = KeyBuilder.buildPopRetryTopic(topic, group);
        assertThat(KeyBuilder.isPopRetryTopicV2(popRetryTopic)).isEqualTo(true);
        String popRetryTopicV1 = KeyBuilder.buildPopRetryTopicV1(topic, group);
        assertThat(KeyBuilder.isPopRetryTopicV2(popRetryTopicV1)).isEqualTo(false);
    }
}
~~~

#### 4. bash

~~~
cd /testbed; grep -rnE "KeyBuilder\.|etryTopicV" --include=*.java proxy tools remoting store common client acl | cut -c1-260; sed -n 1505,1545p client/src/main/java/org/apache/rocketmq/client/impl/consumer/DefaultMQPushConsumerImpl.java; sed -n 565,605p client/src/main/java/org/apache/rocketmq/client/impl/consumer/RebalanceImpl.java; sed -n 315,350p acl/src/main/java/org/apache/rocketmq/acl/plain/PlainAccessResource.java
~~~

**Result 4**

~~~
exit code 0, 0.3s
proxy/src/test/java/org/apache/rocketmq/proxy/processor/ProducerProcessorTest.java:188:        MessageExt messageExt = createMessageExt(KeyBuilder.buildPopRetryTopic(TOPIC, CONSUMER_GROUP), "", 16, 3000);
proxy/src/test/java/org/apache/rocketmq/proxy/processor/ConsumerProcessorTest.java:172:        assertEquals(KeyBuilder.buildPopRetryTopic(TOPIC, CONSUMER_GROUP), requestHeaderArgumentCaptor.getValue().getTopic());
proxy/src/test/java/org/apache/rocketmq/proxy/processor/ConsumerProcessorTest.java:295:        assertEquals(KeyBuilder.buildPopRetryTopic(TOPIC, CONSUMER_GROUP), requestHeaderArgumentCaptor.getValue().getTopic());
tools/src/main/java/org/apache/rocketmq/tools/command/consumer/ConsumerProgressSubCommand.java:216:                        String consumerGroup = KeyBuilder.parseGroup(topic);
tools/src/main/java/org/apache/rocketmq/tools/monitor/MonitorService.java:176:                String consumerGroup = KeyBuilder.parseGroup(topic);
tools/src/main/java/org/apache/rocketmq/tools/admin/DefaultMQAdminExtImpl.java:425:            routeTopics.add(KeyBuilder.buildPopRetryTopic(topic, consumerGroup));
tools/src/main/java/org/apache/rocketmq/tools/admin/DefaultMQAdminExtImpl.java:512:                    routeTopics.add(KeyBuilder.buildPopRetryTopic(topic, consumerGroup));
remoting/src/main/java/org/apache/rocketmq/remoting/protocol/header/ExtraInfoUtil.java:72:            return KeyBuilder.buildPopRetryTopic(topic, cid);
remoting/src/main/java/org/apache/rocketmq/remoting/protocol/header/ExtraInfoUtil.java:79:        return isRetry ? KeyBuilder.buildPopRetryTopic(topic, cid) : topic;
remoting/src/main/java/org/apache/rocketmq/remoting/protocol/header/ExtraInfoUtil.java:298:        return ExtraInfoUtil.getReviveQid(extraInfo) == KeyBuilder.POP_ORDER_REVIVE_QUEUE;
common/src/main/java/org/apache/rocketmq/common/KeyBuilder.java:28:    public static String buildPopRetryTopicV1(String topic, String cid) {
common/src/main/java/org/apache/rocketmq/common/KeyBuilder.java:44:        if (isPopRetryTopicV2(retryTopic)) {
common/src/main/java/org/apache/rocketmq/common/KeyBuilder.java:54:        if (isPopRetryTopicV2(retryTopic)) {
common/src/main/java/org/apache/rocketmq/common/KeyBuilder.java:67:    public static boolean isPopRetryTopicV2(String retryTopic) {
common/src/main/java/org/apache/rocketmq/common/consumer/ReceiptHandle.java:228:            return KeyBuilder.buildPopRetryTopic(topic, groupName);
common/src/main/java/org/apache/rocketmq/common/BrokerConfig.java:227:    private boolean retrieveMessageFromPopRetryTopicV1 = true;
common/src/main/java/org/apache/rocketmq/common/BrokerConfig.java:1304:    public boolean isRetrieveMessageFromPopRetryTopicV1() {
common/src/main/java/org/apache/rocketmq/common/BrokerConfig.java:1305:        return retrieveMessageFromPopRetryTopicV1;
common/src/main/java/org/apache/rocketmq/common/BrokerConfig.java:1308:    public void setRetrieveMessageFromPopRetryTopicV1(boolean retrieveMessageFromPopRetryTopicV1) {
common/src/main/java/org/apache/rocketmq/common/BrokerConfig.java:1309:        this.retrieveMessageFromPopRetryTopicV1 = retrieveMessageFromPopRetryTopicV1;
common/src/test/java/org/apache/rocketmq/common/KeyBuilderTest.java:30:        assertThat(KeyBuilder.buildPopRetryTopic(topic, group)).isEqualTo(MixAll.RETRY_GROUP_TOPIC_PREFIX + group + ":" + topic);
common/src/test/java/org/apache/rocketmq/common/KeyBuilderTest.java:34:    public void buildPopRetryTopicV1() {
common/src/test/java/org/apache/rocketmq/common/KeyBuilderTest.java:35:        assertThat(KeyBuilder.buildPopRetryTopicV1(topic, group)).isEqualTo(MixAll.RETRY_GROUP_TOPIC_PREFIX + group + "_" + topic);
common/src/test/java/org/apache/rocketmq/common/KeyBuilderTest.java:40:        String popRetryTopic = KeyBuilder.buildPopRetryTopic(topic, group);
common/src/test/java/org/apache/rocketmq/common/KeyBuilderTest.java:41:        assertThat(KeyBuilder.parseNormalTopic(popRetryTopic, group)).isEqualTo(topic);
common/src/test/java/org/apache/rocketmq/common/KeyBuilderTest.java:42:        String popRetryTopicV1 = KeyBuilder.buildPopRetryTopicV1(topic, group);
common/src/test/java/org/apache/rocketmq/common/KeyBuilderTest.java:43:        assertThat(KeyBuilder.parseNormalTopic(popRetryTopicV1, group)).isEqualTo(topic);
common/src/test/java/org/apache/rocketmq/common/KeyBuilderTest.java:48:        String popRetryTopic = KeyBuilder.buildPopRetryTopic(topic, group);
common/src/test/java/org/apache/rocketmq/common/KeyBuilderTest.java:49:        assertThat(KeyBuilder.parseNormalTopic(popRetryTopic)).isEqualTo(topic);
common/src/test/java/org/apache/rocketmq/common/KeyBuilderTest.java:54:        String popRetryTopic = KeyBuilder.buildPopRetryTopic(topic, group);
common/src/test/java/org/apache/rocketmq/common/KeyBuilderTest.java:55:        assertThat(KeyBuilder.parseGroup(popRetryTopic)).isEqualTo(group);
common/src/test/java/org/apache/rocketmq/common/KeyBuilderTest.java:59:    public void isPopRetryTopicV2() {
common/src/test/java/org/apache/rocketmq/common/KeyBuilderTest.java:60:        String popRetryTopic = KeyBuilder.buildPopRetryTopic(topic, group);
common/src/test/java/org/apache/rocketmq/common/KeyBuilderTest.java:61:        assertThat(KeyBuilder.isPopRetryTopicV2(popRetryTopic)).isEqualTo(true);
common/src/test/java/org/apache/rocketmq/common/KeyBuilderTest.java:62:        String popRetryTopicV1 = KeyBuilder.buildPopRetryTopicV1(topic, group);
common/src/test/java/org/apache/rocketmq/common/KeyBuilderTest.java:63:        assertThat(KeyBuilder.isPopRetryTopicV2(popRetryTopicV1)).isEqualTo(false);
client/src/main/java/org/apache/rocketmq/client/impl/consumer/RebalanceImpl.java:578:                    final String retryTopic = KeyBuilder.buildPopRetryTopic(topic, getConsumerGroup());
client/src/main/java/org/apache/rocketmq/client/impl/consumer/RebalanceImpl.java:588:                    final String retryTopic = KeyBuilder.buildPopRetryTopic(topic, getConsumerGroup());
client/src/main/java/org/apache/rocketmq/client/impl/consumer/DefaultMQPushConsumerImpl.java:1523:                String normalTopic = KeyBuilder.parseNormalTopic(msg.getTopic(), consumerGroup);
acl/src/main/java/org/apache/rocketmq/acl/plain/PlainAccessResource.java:345:        return KeyBuilder.parseGroup(retryTopic);
    }

    public List<QueueTimeSpan> queryConsumeTimeSpan(final String topic)
        throws RemotingException, MQClientException, InterruptedException, MQBrokerException {
        List<QueueTimeSpan> queueTimeSpan = new ArrayList<>();
        TopicRouteData routeData = this.mQClientFactory.getMQClientAPIImpl().getTopicRouteInfoFromNameServer(topic, 3000);
        for (BrokerData brokerData : routeData.getBrokerDatas()) {
            String addr = brokerData.selectBrokerAddr();
            queueTimeSpan.addAll(this.mQClientFactory.getMQClientAPIImpl().queryConsumeTimeSpan(addr, topic, groupName(), 3000));
        }

        return queueTimeSpan;
    }

    public void tryResetPopRetryTopic(final List<MessageExt> msgs, String consumerGroup) {
        String popRetryPrefix = MixAll.RETRY_GROUP_TOPIC_PREFIX + consumerGroup + "_";
        for (MessageExt msg : msgs) {
            if (msg.getTopic().startsWith(popRetryPrefix)) {
                String normalTopic = KeyBuilder.parseNormalTopic(msg.getTopic(), consumerGroup);
                if (normalTopic != null && !normalTopic.isEmpty()) {
                    msg.setTopic(normalTopic);
                }
            }
        }
    }


    public void resetRetryAndNamespace(final List<MessageExt> msgs, String consumerGroup) {
        final String groupTopic = MixAll.getRetryTopic(consumerGroup);
        for (MessageExt msg : msgs) {
            String retryTopic = msg.getProperty(MessageConst.PROPERTY_RETRY_TOPIC);
            if (retryTopic != null && groupTopic.equals(msg.getTopic())) {
                msg.setTopic(retryTopic);
            }

            if (StringUtils.isNotEmpty(this.defaultMQPushConsumer.getNamespace())) {
                msg.setTopic(NamespaceUtil.withoutNamespace(msg.getTopic(), this.defaultMQPushConsumer.getNamespace()));
            }
        }
    }

            }
            if (MessageRequestMode.POP == assignment.getMode()) {
                mq2PopAssignment.put(messageQueue, assignment);
            } else {
                mq2PushAssignment.put(messageQueue, assignment);
            }
        }

        if (!topic.startsWith(MixAll.RETRY_GROUP_TOPIC_PREFIX)) {
            if (mq2PopAssignment.isEmpty() && !mq2PushAssignment.isEmpty()) {
                //pop switch to push
                //subscribe pop retry topic
                try {
                    final String retryTopic = KeyBuilder.buildPopRetryTopic(topic, getConsumerGroup());
                    SubscriptionData subscriptionData = FilterAPI.buildSubscriptionData(retryTopic, SubscriptionData.SUB_ALL);
                    getSubscriptionInner().put(retryTopic, subscriptionData);
                } catch (Exception ignored) {
                }

            } else if (!mq2PopAssignment.isEmpty() && mq2PushAssignment.isEmpty()) {
                //push switch to pop
                //unsubscribe pop retry topic
                try {
                    final String retryTopic = KeyBuilder.buildPopRetryTopic(topic, getConsumerGroup());
                    getSubscriptionInner().remove(retryTopic);
                } catch (Exception ignored) {
                }

            }
        }

        {
            // drop process queues no longer belong me
            HashMap<MessageQueue, ProcessQueue> removeQueueMap = new HashMap<>(this.processQueueTable.size());
            Iterator<Entry<MessageQueue, ProcessQueue>> it = this.processQueueTable.entrySet().iterator();
            while (it.hasNext()) {
                Entry<MessageQueue, ProcessQueue> next = it.next();
                MessageQueue mq = next.getKey();
                ProcessQueue pq = next.getValue();

                if (mq.getTopic().equals(topic)) {

        plainAccessResource.setDefaultGroupPerm(Permission.parsePermFromString(plainAccessConfig.getDefaultGroupPerm()));
        plainAccessResource.setDefaultTopicPerm(Permission.parsePermFromString(plainAccessConfig.getDefaultTopicPerm()));

        Permission.parseResourcePerms(plainAccessResource, false, plainAccessConfig.getGroupPerms());
        Permission.parseResourcePerms(plainAccessResource, true, plainAccessConfig.getTopicPerms());

        plainAccessResource.setRemoteAddressStrategy(remoteAddressStrategy);
        return plainAccessResource;
    }

    public static boolean isRetryTopic(String topic) {
        return null != topic && topic.startsWith(MixAll.RETRY_GROUP_TOPIC_PREFIX);
    }

    public static String printStr(String resource, boolean isGroup) {
        if (resource == null) {
            return null;
        }
        if (isGroup) {
            return String.format("%s:%s", "group", getGroupFromRetryTopic(resource));
        } else {
            return String.format("%s:%s", "topic", resource);
        }
    }

    public static String getGroupFromRetryTopic(String retryTopic) {
        if (retryTopic == null) {
            return null;
        }
        return KeyBuilder.parseGroup(retryTopic);
    }

    public static String getRetryTopic(String group) {
        if (group == null) {
            return null;

~~~

#### 5. bash

~~~
cd /testbed/broker/src/main/java/org/apache/rocketmq/broker; sed -n 110,210p processor/NotificationProcessor.java; echo =====PEEK; sed -n 120,260p processor/PeekMessageProcessor.java; echo ====POP; sed -n 280,425p processor/PopMessageProcessor.java; sed -n 480,520p processor/PopMessageProcessor.java
~~~

**Result 5**

~~~
exit code 0, 0.2s
        if (null == subscriptionGroupConfig) {
            response.setCode(ResponseCode.SUBSCRIPTION_GROUP_NOT_EXIST);
            response.setRemark(String.format("subscription group [%s] does not exist, %s", requestHeader.getConsumerGroup(), FAQUrl.suggestTodo(FAQUrl.SUBSCRIPTION_GROUP_NOT_EXIST)));
            return response;
        }

        if (!subscriptionGroupConfig.isConsumeEnable()) {
            response.setCode(ResponseCode.NO_PERMISSION);
            response.setRemark("subscription group no permission, " + requestHeader.getConsumerGroup());
            return response;
        }
        int randomQ = random.nextInt(100);
        boolean hasMsg = false;
        boolean needRetry = randomQ % 5 == 0;
        if (needRetry) {
            TopicConfig retryTopicConfig = this.brokerController.getTopicConfigManager().selectTopicConfig(KeyBuilder.buildPopRetryTopic(requestHeader.getTopic(), requestHeader.getConsumerGroup()));
            if (retryTopicConfig != null) {
                for (int i = 0; i < retryTopicConfig.getReadQueueNums(); i++) {
                    int queueId = (randomQ + i) % retryTopicConfig.getReadQueueNums();
                    hasMsg = hasMsgFromQueue(true, requestHeader, queueId);
                    if (hasMsg) {
                        break;
                    }
                }
            }
        }
        if (!hasMsg) {
            if (requestHeader.getQueueId() < 0) {
                // read all queue
                for (int i = 0; i < topicConfig.getReadQueueNums(); i++) {
                    int queueId = (randomQ + i) % topicConfig.getReadQueueNums();
                    hasMsg = hasMsgFromQueue(false, requestHeader, queueId);
                    if (hasMsg) {
                        break;
                    }
                }
            } else {
                int queueId = requestHeader.getQueueId();
                hasMsg = hasMsgFromQueue(false, requestHeader, queueId);
            }
            // if it doesn't have message, fetch retry again
            if (!needRetry && !hasMsg) {
                TopicConfig retryTopicConfig =
                    this.brokerController.getTopicConfigManager().selectTopicConfig(KeyBuilder.buildPopRetryTopic(requestHeader.getTopic(), requestHeader.getConsumerGroup()));
                if (retryTopicConfig != null) {
                    for (int i = 0; i < retryTopicConfig.getReadQueueNums(); i++) {
                        int queueId = (randomQ + i) % retryTopicConfig.getReadQueueNums();
                        hasMsg = hasMsgFromQueue(true, requestHeader, queueId);
                        if (hasMsg) {
                            break;
                        }
                    }
                }
            }
        }

        if (!hasMsg) {
            if (popLongPollingService.polling(ctx, request, new PollingHeader(requestHeader)) == PollingResult.POLLING_SUC) {
                return null;
            }
        }
        response.setCode(ResponseCode.SUCCESS);
        responseHeader.setHasMsg(hasMsg);
        return response;
    }

    private boolean hasMsgFromQueue(boolean isRetry, NotificationRequestHeader requestHeader, int queueId) {
        if (Boolean.TRUE.equals(requestHeader.getOrder())) {
            if (this.brokerController.getConsumerOrderInfoManager().checkBlock(requestHeader.getAttemptId(), requestHeader.getTopic(), requestHeader.getConsumerGroup(), queueId, 0)) {
                return false;
            }
        }
        String topic = isRetry ? KeyBuilder.buildPopRetryTopic(requestHeader.getTopic(), requestHeader.getConsumerGroup()) : requestHeader.getTopic();
        long offset = getPopOffset(topic, requestHeader.getConsumerGroup(), queueId);
        long restNum = this.brokerController.getMessageStore().getMaxOffsetInQueue(topic, queueId) - offset;
        return restNum > 0;
    }

    private long getPopOffset(String topic, String cid, int queueId) {
        long offset = this.brokerController.getConsumerOffsetManager().queryOffset(cid, topic, queueId);
        if (offset < 0) {
            offset = this.brokerController.getMessageStore().getMinOffsetInQueue(topic, queueId);
        }
        long bufferOffset = this.brokerController.getPopMessageProcessor().getPopBufferMergeService()
            .getLatestOffset(topic, cid, queueId);
        if (bufferOffset < 0) {
            return offset;
        } else {
            return bufferOffset > offset ? bufferOffset : offset;
        }
    }

    public PopLongPollingService getPopLongPollingService() {
        return popLongPollingService;
    }
}
=====PEEK
            response.setCode(ResponseCode.SUBSCRIPTION_GROUP_NOT_EXIST);
            response.setRemark(String.format("subscription group [%s] does not exist, %s", requestHeader.getConsumerGroup(), FAQUrl.suggestTodo(FAQUrl.SUBSCRIPTION_GROUP_NOT_EXIST)));
            return response;
        }

        if (!subscriptionGroupConfig.isConsumeEnable()) {
            response.setCode(ResponseCode.NO_PERMISSION);
            response.setRemark("subscription group no permission, " + requestHeader.getConsumerGroup());
            return response;
        }
        int randomQ = random.nextInt(100);
        int reviveQid = randomQ % this.brokerController.getBrokerConfig().getReviveQueueNum();
        GetMessageResult getMessageResult = new GetMessageResult(requestHeader.getMaxMsgNums());
        boolean needRetry = randomQ % 5 == 0;
        long popTime = System.currentTimeMillis();
        long restNum = 0;
        if (needRetry) {
            TopicConfig retryTopicConfig = this.brokerController.getTopicConfigManager().selectTopicConfig(KeyBuilder.buildPopRetryTopic(requestHeader.getTopic(), requestHeader.getConsumerGroup()));
            if (retryTopicConfig != null) {
                for (int i = 0; i < retryTopicConfig.getReadQueueNums(); i++) {
                    int queueId = (randomQ + i) % retryTopicConfig.getReadQueueNums();
                    restNum
...[9623 characters omitted]...
rn("Parse the consumer's subscription[{}] failed, group: {}",
                            requestHeader.getExp(), requestHeader.getConsumerGroup());
                        response.setCode(ResponseCode.SUBSCRIPTION_PARSE_FAILED);
                        response.setRemark("parse the consumer's subscription failed");
                        return response;
                    }
                }
                messageFilter = new ExpressionMessageFilter(subscriptionData, consumerFilterData,
                    brokerController.getConsumerFilterManager());
            } catch (Exception e) {
                POP_LOGGER.warn("Parse the consumer's subscription[{}] error, group: {}", requestHeader.getExp(),
                    requestHeader.getConsumerGroup());
                response.setCode(ResponseCode.SUBSCRIPTION_PARSE_FAILED);
                response.setRemark("parse the consumer's subscription failed");
                return response;
            }
        } else {
            try {
                SubscriptionData subscriptionData = FilterAPI.build(requestHeader.getTopic(), "*", ExpressionType.TAG);
                brokerController.getConsumerManager().compensateSubscribeData(requestHeader.getConsumerGroup(),
                    requestHeader.getTopic(), subscriptionData);

                String retryTopic = KeyBuilder.buildPopRetryTopic(requestHeader.getTopic(), requestHeader.getConsumerGroup());
                SubscriptionData retrySubscriptionData = FilterAPI.build(retryTopic, "*", ExpressionType.TAG);
                brokerController.getConsumerManager().compensateSubscribeData(requestHeader.getConsumerGroup(),
                    retryTopic, retrySubscriptionData);
            } catch (Exception e) {
                POP_LOGGER.warn("Build default subscription error, group: {}", requestHeader.getConsumerGroup());
            }
        }

        int randomQ = random.nextInt(100);
        int reviveQid;
        if (requestHeader.isOrder()) {
            reviveQid = KeyBuilder.POP_ORDER_REVIVE_QUEUE;
        } else {
            reviveQid = (int) Math.abs(ckMessageNumber.getAndIncrement() % this.brokerController.getBrokerConfig().getReviveQueueNum());
        }

        GetMessageResult getMessageResult = new GetMessageResult(requestHeader.getMaxMsgNums());
        ExpressionMessageFilter finalMessageFilter = messageFilter;
        StringBuilder finalOrderCountInfo = orderCountInfo;

        boolean needRetry = randomQ % 5 == 0;
        long popTime = System.currentTimeMillis();
        CompletableFuture<Long> getMessageFuture = CompletableFuture.completedFuture(0L);
        if (needRetry && !requestHeader.isOrder()) {
            TopicConfig retryTopicConfig =
                this.brokerController.getTopicConfigManager().selectTopicConfig(KeyBuilder.buildPopRetryTopic(requestHeader.getTopic(), requestHeader.getConsumerGroup()));
            if (retryTopicConfig != null) {
                for (int i = 0; i < retryTopicConfig.getReadQueueNums(); i++) {
                    int queueId = (randomQ + i) % retryTopicConfig.getReadQueueNums();
                    getMessageFuture = getMessageFuture.thenCompose(restNum -> popMsgFromQueue(requestHeader.getAttemptId(), true, getMessageResult, requestHeader, queueId, restNum, reviveQid, channel, popTime, finalMessageFilter,
                        startOffsetInfo, msgOffsetInfo, finalOrderCountInfo));
                }
            }
            if (brokerController.getBrokerConfig().isRetrieveMessageFromPopRetryTopicV1()) {
                TopicConfig retryTopicConfigV1 =
                    this.brokerController.getTopicConfigManager().selectTopicConfig(KeyBuilder.buildPopRetryTopicV1(requestHeader.getTopic(), requestHeader.getConsumerGroup()));
                if (retryTopicConfigV1 != null) {
                    for (int i = 0; i < retryTopicConfigV1.getReadQueueNums(); i++) {
                        int queueId = (randomQ + i) % retryTopicConfigV1.getReadQueueNums();
                        getMessageFuture = getMessageFuture.thenCompose(restNum -> popMsgFromQueue(requestHeader.getAttemptId(), true, getMessageResult, requestHeader, queueId, restNum, reviveQid, channel, popTime, finalMessageFilter,
                            startOffsetInfo, msgOffsetInfo, finalOrderCountInfo));
                    }
                }
            }
        }
        if (requestHeader.getQueueId() < 0) {
            // read all queue
            for (int i = 0; i < topicConfig.getReadQueueNums(); i++) {
                int queueId = (randomQ + i) % topicConfig.getReadQueueNums();
                getMessageFuture = getMessageFuture.thenCompose(restNum -> popMsgFromQueue(requestHeader.getAttemptId(), false, getMessageResult, requestHeader, queueId, restNum, reviveQid, channel, popTime, finalMessageFilter,
                    startOffsetInfo, msgOffsetInfo, finalOrderCountInfo));
            }
        } else {
            int queueId = requestHeader.getQueueId();
            getMessageFuture = getMessageFuture.thenCompose(restNum -> popMsgFromQueue(requestHeader.getAttemptId(), false, getMessageResult, requestHeader, queueId, restNum, reviveQid, channel, popTime, finalMessageFilter,
                startOffsetInfo, msgOffsetInfo, finalOrderCountInfo));
        }
        // if not full , fetch retry again
        if (!needRetry && getMessageResult.getMessageMapedList().size() < requestHeader.getMaxMsgNums() && !requestHeader.isOrder()) {
            TopicConfig retryTopicConfig =
                this.brokerController.getTopicConfigManager().selectTopicConfig(KeyBuilder.buildPopRetryTopic(requestHeader.getTopic(), requestHeader.getConsumerGroup()));
            if (retryTopicConfig != null) {
                for (int i = 0; i < retryTopicConfig.getReadQueueNums(); i++) {
                    int queueId = (randomQ + i) % retryTopicConfig.getReadQueueNums();
                    getMessageFuture = getMessageFuture.thenCompose(restNum -> popMsgFromQueue(requestHeader.getAttemptId(), true, getMessageResult, requestHeader, queueId, restNum, reviveQid, channel, popTime, finalMessageFilter,
                        startOffsetInfo, msgOffsetInfo, finalOrderCountInfo));
                }
            }
            if (brokerController.getBrokerConfig().isRetrieveMessageFromPopRetryTopicV1()) {
                TopicConfig retryTopicConfigV1 =
                    this.brokerController.getTopicConfigManager().selectTopicConfig(KeyBuilder.buildPopRetryTopicV1(requestHeader.getTopic(), requestHeader.getConsumerGroup()));
                if (retryTopicConfigV1 != null) {
                    for (int i = 0; i < retryTopicConfigV1.getReadQueueNums(); i++) {
                        int queueId = (randomQ + i) % retryTopicConfigV1.getReadQueueNums();
                        getMessageFuture = getMessageFuture.thenCompose(restNum -> popMsgFromQueue(requestHeader.getAttemptId(), true, getMessageResult, requestHeader, queueId, restNum, reviveQid, channel, popTime, finalMessageFilter,
                            startOffsetInfo, msgOffsetInfo, finalOrderCountInfo));
                    }
                }
            }
        }

        final RemotingCommand finalResponse = response;
        getMessageFuture.thenApply(restNum -> {
            if (!getMessageResult.getMessageBufferList().isEmpty()) {
                finalResponse.setCode(ResponseCode.SUCCESS);
                getMessageResult.setStatus(GetMessageStatus.FOUND);
                if (restNum > 0) {
                    // all queue pop can not notify specified queue pop, and vice versa
                    popLongPollingService.notifyMessageArriving(requestHeader.getTopic(), requestHeader.getConsumerGroup(),
                        requestHeader.getQueueId());
                }
            } else {

                        return null;
                    }
                    break;
                default:
                    return finalResponse;
            }
            return finalResponse;
        }).thenAccept(result -> NettyRemotingAbstract.writeResponse(channel, request, result));
        return null;
    }

    private CompletableFuture<Long> popMsgFromQueue(String attemptId, boolean isRetry, GetMessageResult getMessageResult,
        PopMessageRequestHeader requestHeader, int queueId, long restNum, int reviveQid,
        Channel channel, long popTime, ExpressionMessageFilter messageFilter, StringBuilder startOffsetInfo,
        StringBuilder msgOffsetInfo, StringBuilder orderCountInfo) {
        String topic = isRetry ? KeyBuilder.buildPopRetryTopic(requestHeader.getTopic(),
            requestHeader.getConsumerGroup()) : requestHeader.getTopic();
        String lockKey =
            topic + PopAckConstants.SPLIT + requestHeader.getConsumerGroup() + PopAckConstants.SPLIT + queueId;
        boolean isOrder = requestHeader.isOrder();
        long offset = getPopOffset(topic, requestHeader.getConsumerGroup(), queueId, requestHeader.getInitMode(),
            false, lockKey, false);
        CompletableFuture<Long> future = new CompletableFuture<>();
        if (!queueLockManager.tryLock(lockKey)) {
            restNum = this.brokerController.getMessageStore().getMaxOffsetInQueue(topic, queueId) - offset + restNum;
            future.complete(restNum);
            return future;
        }

        try {
            future.whenComplete((result, throwable) -> queueLockManager.unLock(lockKey));
            offset = getPopOffset(topic, requestHeader.getConsumerGroup(), queueId, requestHeader.getInitMode(),
                true, lockKey, true);
            if (isOrder && brokerController.getConsumerOrderInfoManager().checkBlock(attemptId, topic,
                requestHeader.getConsumerGroup(), queueId, requestHeader.getInvisibleTime())) {
                future.complete(this.brokerController.getMessageStore().getMaxOffsetInQueue(topic, queueId) - offset + restNum);
                return future;
            }

            if (isOrder) {

~~~

#### 6. bash

~~~
cd /testbed/broker/src/main/java/org/apache/rocketmq/broker; sed -n 165,215p metrics/ConsumerLagCalculator.java; echo ===LP; sed -n 135,200p longpolling/PopLongPollingService.java; echo ===SEND; sed -n 165,235p processor/SendMessageProcessor.java; echo ===ADMIN; sed -n 535,585p processor/AdminBrokerProcessor.java; echo ===REV; sed -n 85,135p processor/PopReviveService.java; sed -n 460,500p processor/PopReviveService.java; echo ==FILTER; sed -n 45,110p filter/ExpressionForRetryMessageFilter.java
~~~

**Result 6**

~~~
exit code 0, 0.2s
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
                    if (brokerConfig.isRetrieveMessageFromPopRetryTopicV1()) {
                        String retryTopicV1 = KeyBuilder.buildPopRetryTopicV1(topic, group);
                        TopicConfig retryTopicConfigV1 = topicConfigManager.selectTopicConfig(retryTopicV1);
                        if (retryTopicConfigV1 != null) {
                            int retryTopicPerm = retryTopicConfigV1.getPerm() & brokerConfig.getBrokerPermission();
                            if (PermName.isReadable(retryTopicPerm) || PermName.isWriteable(retryTopicPerm)) {
                                consumer.accept(new ProcessGroupInfo(group, topic, true, retryTopicV1));
                                continue;
                            }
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
===LP
        try {
            for (Map.Entry<String, ConcurrentSkipListSet<PopRequest>> entry : pollingMap.entrySet()) {
                ConcurrentSkipListSet<PopRequest> popQ = entry.getValue();
                PopRequest first;
                while ((first = popQ.pollFirst()) != null) {
                    wakeUp(first);
                }
            }
        } catch (Throwable e) {
        }
    }

    public void notifyMessageArrivingWithRetryTopic(final String topic, final int queueId) {
        String notifyTopic;
        if (KeyBuilder.isPopRetryTopicV2(topic)) {
            notifyTopic = KeyBuilder.parseNormalTopic(topic);
        } else {
            notifyTopic = topic;
        }
        notifyMessageArriving(notifyTopic, queueId);
    }

    public void notifyMessageArriving(final String topic, final int queueId) {
        ConcurrentHashMap<String, Byte> cids = topicCidMap.get(topic);
        if (cids == null) {
            return;
        }
        for (Map.Entry<String, Byte> cid : cids.entrySet()) {
            if (queueId >= 0) {
                notifyMessageArriving(topic, cid.getKey(), -1);
            }
            notifyMessageArriving(topic, cid.getKey(), queueId);
        }
    }

    public boolean notifyMessageArriving(final String topic, final String cid, final int queueId) {
        ConcurrentSkipListSet<PopRequest> remotingCommands = pollingMap.get(KeyBuilder.buildPollingKey(topic, cid, queueId));
        if (remotingCommands == null || remotingCommands.isEmpty()) {
            return false;
        }
        PopRequest popRequest = remotingCommands.pollFirst();
        //clean inactive channel
        while (popRequest != null && !popRequest.getChannel().isActive()) {
            totalPollingNum.decrementAndGet();
            popRequest = remotingCommands.pollFirst();
        }

        if (popRequest == null) {
            return false;
        }
        totalPollingNum.decrementAndGet();
        if (brokerController.getBrokerConfig().isEnablePopLog()) {
            POP_LOGGER.info("lock release , new msg arrive , wakeUp : {}", popRequest);
        }
        return wakeUp(popRequest);
    }

    public boolean wakeUp(final PopRequest request) {
        if (request == null || !request.complete()) {
            return false;
        }
        if (!request.getCtx().channel().isActive()) {
            return false;
        }
        Runnable run = () -> {
            try {
===SEND
                //if the logic offset is -1, just let it go
                //maybe we need a dynamic config
                //return buildErrorResponse(ResponseCode.NOT_LEADER_FOR_QUEUE, String.format("%s-%d convert offset error in current broker %s", mappingContext.getTopic(), mappingContext.getGlobalId(), mappingDetail.getBname()));
            }
            responseHeader.setQueueId(mappingContext.getGlobalId());
            responseHeader.setQueueOffset(staticLogicOffset);
        } catch (Throwable t) {
            return buildErrorResponse(ResponseCode.SYSTEM_ERROR, t.getMessage());
        }
        return null;
    }

    private boolean handleRetryAndDLQ(SendMessageRequestHeader requestHeader, RemotingCommand response,
        RemotingCommand request,
        MessageExt msg, TopicConfig topicConfig, Map<String, String> properties) {
        String newTopic = requestHeader.getTopic();
        if (null != newTopic && newTopic.startsWith(MixAll.RETRY_GROUP_TOP
...[2738 characters omitted]...
sponse.setCode(ResponseCode.SYSTEM_ERROR);
                    response.setRemark("topic[" + newTopic + "] not exist");
                    return false;
                }
            }
        }
        int sysFlag = requestHeader.getSysFlag();
        if (TopicFilterType.MULTI_TAG == topicConfig.getTopicFilterType()) {
            sysFlag |= MessageSysFlag.MULTI_TAGS_FLAG;
        }
        msg.setSysFlag(sysFlag);
===ADMIN
        LOGGER.info("AdminBrokerProcessor#deleteTopic: broker receive request to delete topic={}, caller={}",
            requestHeader.getTopic(), RemotingHelper.parseChannelRemoteAddr(ctx.channel()));

        String topic = requestHeader.getTopic();

        if (UtilAll.isBlank(topic)) {
            response.setCode(ResponseCode.SYSTEM_ERROR);
            response.setRemark("The specified topic is blank.");
            return response;
        }

        if (brokerController.getBrokerConfig().isValidateSystemTopicWhenUpdateTopic()) {
            if (TopicValidator.isSystemTopic(topic)) {
                response.setCode(ResponseCode.SYSTEM_ERROR);
                response.setRemark("The topic[" + topic + "] is conflict with system topic.");
                return response;
            }
        }

        final Set<String> groups = this.brokerController.getConsumerOffsetManager().whichGroupByTopic(topic);
        // delete pop retry topics first
        try {
            for (String group : groups) {
                final String popRetryTopic = KeyBuilder.buildPopRetryTopic(topic, group);
                if (brokerController.getTopicConfigManager().selectTopicConfig(popRetryTopic) != null) {
                    deleteTopicInBroker(popRetryTopic);
                }
                final String popRetryTopicV1 = KeyBuilder.buildPopRetryTopicV1(topic, group);
                if (brokerController.getTopicConfigManager().selectTopicConfig(popRetryTopicV1) != null) {
                    deleteTopicInBroker(popRetryTopicV1);
                }
            }
            // delete topic
            deleteTopicInBroker(topic);
        } catch (Throwable t) {
            return buildErrorResponse(ResponseCode.SYSTEM_ERROR, t.getMessage());
        }
        response.setCode(ResponseCode.SUCCESS);
        response.setRemark(null);
        return response;
    }

    private void deleteTopicInBroker(String topic) {
        this.brokerController.getTopicConfigManager().deleteTopicConfig(topic);
        this.brokerController.getTopicQueueMappingManager().delete(topic);
        this.brokerController.getConsumerOffsetManager().cleanOffsetByTopic(topic);
        this.brokerController.getPopInflightMessageCounter().clearInFlightMessageNumByTopicName(topic);
        this.brokerController.getMessageStore().deleteTopics(Sets.newHashSet(topic));
    }

    private synchronized RemotingCommand updateAndCreateAccessConfig(ChannelHandlerContext ctx,
===REV
        if (brokerController != null && brokerController.getBrokerConfig().isInBrokerContainer()) {
            return brokerController.getBrokerIdentity().getIdentifier() + "PopReviveService_" + this.queueId;
        }
        return "PopReviveService_" + this.queueId;
    }

    public int getQueueId() {
        return queueId;
    }

    public void setShouldRunPopRevive(final boolean shouldRunPopRevive) {
        this.shouldRunPopRevive = shouldRunPopRevive;
    }

    public boolean isShouldRunPopRevive() {
        return shouldRunPopRevive;
    }

    private boolean reviveRetry(PopCheckPoint popCheckPoint, MessageExt messageExt) {
        MessageExtBrokerInner msgInner = new MessageExtBrokerInner();
        if (!popCheckPoint.getTopic().startsWith(MixAll.RETRY_GROUP_TOPIC_PREFIX)) {
            msgInner.setTopic(KeyBuilder.buildPopRetryTopic(popCheckPoint.getTopic(), popCheckPoint.getCId()));
        } else {
            msgInner.setTopic(popCheckPoint.getTopic());
        }
        msgInner.setBody(messageExt.getBody());
        msgInner.setQueueId(0);
        if (messageExt.getTags() != null) {
            msgInner.setTags(messageExt.getTags());
        } else {
            MessageAccessor.setProperties(msgInner, new HashMap<>());
        }
        msgInner.setBornTimestamp(messageExt.getBornTimestamp());
        msgInner.setFlag(messageExt.getFlag());
        msgInner.setSysFlag(messageExt.getSysFlag());
        msgInner.setBornHost(brokerController.getStoreHost());
        msgInner.setStoreHost(brokerController.getStoreHost());
        msgInner.setReconsumeTimes(messageExt.getReconsumeTimes() + 1);
        msgInner.getProperties().putAll(messageExt.getProperties());
        if (messageExt.getReconsumeTimes() == 0 || msgInner.getProperties().get(MessageConst.PROPERTY_FIRST_POP_TIME) == null) {
            msgInner.getProperties().put(MessageConst.PROPERTY_FIRST_POP_TIME, String.valueOf(popCheckPoint.getPopTime()));
        }
        msgInner.setPropertiesString(MessageDecoder.messageProperties2String(msgInner.getProperties()));
        addRetryTopicIfNoExit(msgInner.getTopic(), popCheckPoint.getCId());
        PutMessageResult putMessageResult = brokerController.getEscapeBridge().putMessageToSpecificQueue(msgInner);
        PopMetricsManager.incPopReviveRetryMessageCount(popCheckPoint, putMessageResult.getPutMessageStatus());
        if (brokerController.getBrokerConfig().isEnablePopLog()) {
            POP_LOGGER.info("reviveQueueId={},retry msg, ck={}, msg queueId {}, offset {}, reviveDelay={}, result is {} ",
                queueId, popCheckPoint, messageExt.getQueueId(), messageExt.getQueueOffset(),
                (System.currentTimeMillis() - popCheckPoint.getReviveTime()) / 1000, putMessageResult);
        }
        if (sortList.size() != 0) {
            POP_LOGGER.info("reviveQueueId={}, 1st ck, startOffset={}, reviveOffset={}; last ck, startOffset={}, reviveOffset={}", queueId, sortList.get(0).getStartOffset(),
                sortList.get(0).getReviveOffset(), sortList.get(sortList.size() - 1).getStartOffset(), sortList.get(sortList.size() - 1).getReviveOffset());
        }
        long newOffset = consumeReviveObj.oldOffset;
        for (PopCheckPoint popCheckPoint : sortList) {
            if (!shouldRunPopRevive) {
                POP_LOGGER.info("slave skip ck process, revive topic={}, reviveQueueId={}", reviveTopic, queueId);
                break;
            }
            if (consumeReviveObj.endTime - popCheckPoint.getReviveTime() <= (PopAckConstants.ackTimeInterval + PopAckConstants.SECOND)) {
                break;
            }

            // check normal topic, skip ck , if normal topic is not exist
            String normalTopic = KeyBuilder.parseNormalTopic(popCheckPoint.getTopic(), popCheckPoint.getCId());
            if (brokerController.getTopicConfigManager().selectTopicConfig(normalTopic) == null) {
                POP_LOGGER.warn("reviveQueueId={}, can not get normal topic {}, then continue", queueId, popCheckPoint.getTopic());
                newOffset = popCheckPoint.getReviveOffset();
                continue;
            }
            if (null == brokerController.getSubscriptionGroupManager().findSubscriptionGroupConfig(popCheckPoint.getCId())) {
                POP_LOGGER.warn("reviveQueueId={}, can not get cid {}, then continue", queueId, popCheckPoint.getCId());
                newOffset = popCheckPoint.getReviveOffset();
                continue;
            }

            while (inflightReviveRequestMap.size() > 3) {
                waitForRunning(100);
                Pair<Long, Boolean> pair = inflightReviveRequestMap.firstEntry().getValue();
                if (!pair.getObject2() && System.currentTimeMillis() - pair.getObject1() > 1000 * 30) {
                    PopCheckPoint oldCK = inflightReviveRequestMap.firstKey();
                    rePutCK(oldCK, pair);
                    inflightReviveRequestMap.remove(oldCK);
                }
            }

            reviveMsgFromCk(popCheckPoint);

            newOffset = popCheckPoint.getReviveOffset();
        }
==FILTER
        if (subscriptionData.isClassFilterMode()) {
            return true;
        }

        if (ExpressionType.isTagType(subscriptionData.getExpressionType())) {
            return true;
        }

        boolean isRetryTopic = subscriptionData.getTopic().startsWith(MixAll.RETRY_GROUP_TOPIC_PREFIX);

        ConsumerFilterData realFilterData = this.consumerFilterData;
        Map<String, String> tempProperties = properties;
        boolean decoded = false;
        if (isRetryTopic) {
            // retry topic, use original filter data.
            // poor performance to support retry filter.
            if (tempProperties == null && msgBuffer != null) {
                decoded = true;
                tempProperties = MessageDecoder.decodeProperties(msgBuffer);
            }
            String realTopic = tempProperties.get(MessageConst.PROPERTY_RETRY_TOPIC);
            String group = KeyBuilder.parseGroup(subscriptionData.getTopic());
            realFilterData = this.consumerFilterManager.get(realTopic, group);
        }

        // no expression
        if (realFilterData == null || realFilterData.getExpression() == null
            || realFilterData.getCompiledExpression() == null) {
            return true;
        }

        if (!decoded && tempProperties == null && msgBuffer != null) {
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

~~~

#### 7. bash

~~~
cd /testbed; grep -rnE "RETRY%|\"%RETRY|isTopicOrGroupIllegal|validateTopic\(|split\(\":\"|\"\\\\\\\\\+\"|POP_RETRY" --include=*.java . | grep -v "/target/" | cut -c1-240; grep -rn "RETRY%" --include=*.md docs | cut -c1-250 | head -20
~~~

**Result 7**

~~~
exit code 0, 0.3s
./proxy/src/main/java/org/apache/rocketmq/proxy/metrics/ProxyMetricsManager.java:151:                String[] split = item.split(":");
./proxy/src/main/java/org/apache/rocketmq/proxy/metrics/ProxyMetricsManager.java:191:                    String[] split = item.split(":");
./proxy/src/main/java/org/apache/rocketmq/proxy/grpc/v2/transaction/EndTransactionActivity.java:46:            validateTopic(request.getTopic());
./proxy/src/main/java/org/apache/rocketmq/proxy/grpc/v2/route/RouteActivity.java:66:            validateTopic(request.getTopic());
./proxy/src/main/java/org/apache/rocketmq/proxy/grpc/v2/common/GrpcClientSettingsManager.java:119:                final String[] split = metricCollectorAddress.split(":");
./proxy/src/main/java/org/apache/rocketmq/proxy/grpc/v2/common/GrpcValidator.java:50:    public void validateTopic(Resource topic) {
./proxy/src/main/java/org/apache/rocketmq/proxy/grpc/v2/common/GrpcValidator.java:51:        validateTopic(GrpcConverter.getInstance().wrapResourceWithNamespace(topic));
./proxy/src/main/java/org/apache/rocketmq/proxy/grpc/v2/common/GrpcValidator.java:54:    public void validateTopic(String topicName) {
./proxy/src/main/java/org/apache/rocketmq/proxy/grpc/v2/common/GrpcValidator.java:81:        validateTopic(topic);
./proxy/src/main/java/org/apache/rocketmq/proxy/grpc/v2/producer/SendMessageActivity.java:78:            validateTopic(topic);
./proxy/src/main/java/org/apache/rocketmq/proxy/grpc/v2/AbstractMessingActivity.java:41:    protected void validateTopic(Resource topic) {
./proxy/src/main/java/org/apache/rocketmq/proxy/grpc/v2/AbstractMessingActivity.java:42:        GrpcValidator.getInstance().validateTopic(topic);
./proxy/src/main/java/org/apache/rocketmq/proxy/grpc/v2/client/ClientActivity.java:243:                    validateTopic(topic);
./proxy/src/main/java/org/apache/rocketmq/proxy/service/channel/SimpleChannel.java:91:        String[] segments = address.split(":");
./proxy/src/main/java/org/apache/rocketmq/proxy/service/route/MessageQueueSelector.java:97:                String[] item = broker.split(":");
./proxy/src/test/java/org/apache/rocketmq/proxy/grpc/v2/common/GrpcValidatorTest.java:36:        assertThrows(GrpcProxyException.class, () -> grpcValidator.validateTopic(""));
./proxy/src/test/java/org/apache/rocketmq/proxy/grpc/v2/common/GrpcValidatorTest.java:37:        assertThrows(GrpcProxyException.class, () -> grpcValidator.validateTopic("rmq_sys_xxxx"));
./proxy/src/test/java/org/apache/rocketmq/proxy/grpc/v2/common/GrpcValidatorTest.java:38:        grpcValidator.validateTopic("topicName");
./proxy/src/test/java/org/apache/rocketmq/proxy/grpc/v2/AbstractMessingActivityTest.java:54:        assertThrows(GrpcProxyException.class, () -> messingActivity.validateTopic(Resource.newBuilder().build()));
./proxy/src/test/java/org/apache/rocketmq/proxy/grpc/v2/AbstractMessingActivityTest.java:55:        assertThrows(GrpcProxyException.class, () -> messingActivity.validateTopic(Resource.newBuilder().setName(TopicValidator.RMQ_SYS_TRACE_TOPIC)
./proxy/src/test/java/org/apache/rocketmq/proxy/grpc/v2/AbstractMessingActivityTest.java:56:        assertThrows(GrpcProxyException.class, () -> messingActivity.validateTopic(Resource.newBuilder().setName("@").build()));
./proxy/src/test/java/org/apache/rocketmq/proxy/grpc/v2/AbstractMessingActivityTest.java:57:        assertThrows(GrpcProxyException.class, () -> messingActivity.validateTopic(Resource.newBuilder().setName(createString(128)).build()));
./proxy/src/test/java/org/apache/rocketmq/proxy/grpc/v2/AbstractMessingActivityTest.java:58:        messingActivity.validateTopic(Resource.newBuilder().setName(createString(127)).build());
./tools/src/main/java/org/apache/rocketmq/tools/command/container/RemoveBrokerSubCommand.java:61:            String[] brokerIdentities = commandLine.getOptionValue('b').trim().split(":");
./tools/src/main/java/org/apache/rocketmq/tools/admin/DefaultMQAdminExtImpl.java:1022:                    String[] items = oldOrderConf.split(":");
./tools/src/main/java/org/apache/rocketmq/tools/admin/DefaultMQAdminExtImpl.java:1026:            String[] items = value.split(":");
./remoting/src/main/java/org/apache/rocketmq/remoting/netty/NettyRemotingClient.java:356:        return address.split(":");
./remoting/src/main/java/org/apache/rocketmq/remoting/protocol/NamespaceUtil.java:32:     * (2) %RETRY%MQ_INST_XX%GID_XXX --> %RETRY%GID_XXX
./remoting/src/main/java/org/apache/rocketmq/remoting/protocol/NamespaceUtil.java:64:     * (3) (%RETRY%MQ_INST_XX1%GID_XXX1, MQ_INST_XX1) --> %RETRY%GID_XXX1
./remoting/src/main/java/org/apache/rocketmq/remoting/protocol/NamespaceUtil.java:65:     * (4) (%RETRY%MQ_INST_XX2%GID_XXX2, MQ_INST_XX3) --> %RETRY%MQ_INST_XX2%GID_XXX2
./remoting/src/main/java/org/apache/rocketmq/remoting/common/RemotingHelper.java:251:        String[] addressSplits = address.split(":");
./container/src/main/java/org/apache/rocketmq/container/BrokerContainerStartup.java:123:            return brokerConfigList.split(":");
./common/src/main/java/org/apache/rocketmq/common/KeyBuilder.java:21:    private static final String POP_RETRY_SEPARATOR_V1 = "_";
./common/src/main/java/org/apache/rocketmq/common/KeyBuilder.java:22:    private static final String POP_RETRY_SEPARATOR_V2 = ":";
./common/src/main/java/org/apache/rocketmq/common/KeyBuilder.java:25:        return MixAll.RETRY_GROUP_TOPIC_PREFIX + cid + POP_RETRY_SEPARATOR_V2 + topic;
./common/src/main/java/org/apache/rocketmq/common/KeyBuilder.java:29:        return MixAll.RETRY_GROUP_TOPIC_PREFIX + cid + POP_RETRY_SEPARATOR_V1 + topic;
./common/src/main/java/org/apache/rocketmq/common/KeyBuilder.java:34:            if (topic.startsWith(MixAll.RETRY_GROUP_TOPIC_PREFIX + cid + POP_RETRY_SEPARATOR_V2)) {
./common/src/main/java/org/apache/rocketmq/common/KeyBuilder.java:35:                return topic.substring((MixAll.RETRY_GROUP_TOPIC_PREFIX + cid + POP_RETRY_SEPARATOR_V2).length());
./common/src/main/java/org/apache/rocketmq/common/KeyBuilder.java:37:            return topic.substring((MixAll.RETRY_GROUP_TOPIC_PREFIX + cid + POP_RETRY_SEPARATOR_V1).length());
./common/src/main/java/org/apache/rocketmq/common/KeyBuilder.java:45:            String[] result = retryTopic.split(POP_RETRY_SEPARATOR_V2);
./common/src/main/java/org/apache/rocketmq/common/KeyBuilder.java:55:            String[] result = retryTopic.split(POP_RETRY_SEPARATOR_V2);
./common/src/main/java/org/apache/rocketmq/common/KeyBuilder.java:68:        return retryTopic.startsWith(MixAll.RETRY_GROUP_TOPIC_PREFIX) && retryTopic.contains(POP_RETRY_SEPARATOR_V2);
./common/src/main/java/org/apache/rocketmq/common/MixAll.java:92:    public static final String RETRY_GROUP_TOPIC_PREFIX = "%RETRY%";
./common/src/main/java/org/apache/rocketmq/common/topic/TopicValidator.java:91:    public static boolean isTopicOrGroupIllegal(String str) {
./common/src/main/java/org/apache/rocketmq/common/topic/TopicValidator.java:104:    public static ValidateTopicResult validateTopic(String topic) {
./common/src/main/java/org/apache/rocketmq/common/topic/TopicValidator.java:110:        if (isTopicOrGroupIllegal(topic)) {
./common/src/test/java/org/apache/rocketmq/common/topic/TopicValidatorTest.java:27:        TopicValidator.ValidateTopicResult res = TopicValidator.validateTopic("");
./common/src/test/java/org/apache/rocketmq/common/topic/TopicValidatorTest.java:31:        res = TopicValidator.validateTopic("../TopicTest");
./common/src/test/java/org/apache/rocketmq/common/topic/TopicValidatorTest.java:35:        res = TopicValidator.validateTopic(generateString(128));
./common/src/test/java/org/apache/rocketmq/common/topic/TopicValidatorTest.java:42:        TopicValidator.ValidateTopicResult res = TopicValidator.validateTopic("TestTopic");
./broker/src/main/java/org/apache/rocketmq/broker/metrics/BrokerMetricsManager.java:258:                String[] split = item.split(":");
./broker/src/main/java/org/apache/rocketmq/broker/metrics/BrokerMetricsManager.java:297:                    String[] split = item.split(":");
./broker/src/main/java/org/apache/rocketmq/broker/subscription/SubscriptionGroupManager.java:255:                if (group.length() > Validators.CHARACTER_MAX_LENGTH || TopicValidator.isTopicOrGroupIllegal(group)) {
./broker/src/main/java/org/apache/rocketmq/broker/processor/AbstractSendMessageProcessor.java:470:        TopicValidator.ValidateTopicResult result = TopicValidator.validateTopic(requestHeader.getTopic());
./broker/src/main/java/org/apache/rocketmq/broker/processor/AdminBrokerProcessor.java:423:        TopicValidator.ValidateTopicResult result = TopicValidator.validateTopic(topic);
./broker/src/main/java/org/apache/rocketmq/broker/processor/AdminBrokerProcessor.java:489:        TopicValidator.ValidateTopicResult result = TopicValidator.validateTopic(topic);
./controller/src/main/java/org/apache/rocketmq/controller/metrics/ControllerMetricsManager.java:299:                String[] pair = label.split(":");
./controller/src/main/java/org/apache/rocketmq/controller/metrics/ControllerMetricsManager.java:334:                    String[] pair = header.split(":");
./test/src/main/java/org/apache/rocketmq/test/schema/SchemaTools.java:238:                String[] items = line.split(":");
./client/src/main/java/org/apache/rocketmq/client/impl/factory/MQClientInstance.java:225:                String[] item = broker.split(":");
./client/src/main/java/org/apache/rocketmq/client/Validators.java:33:import static org.apache.rocketmq.common.topic.TopicValidator.isTopicOrGroupIllegal;
./client/src/main/java/org/apache/rocketmq/client/Validators.java:55:        if (isTopicOrGroupIllegal(group)) {
./client/src/main/java/org/apache/rocketmq/client/Validators.java:101:        if (isTopicOrGroupIllegal(topic)) {
./client/src/test/java/org/apache/rocketmq/client/ValidatorsTest.java:48:        Validators.checkTopic("%RETRY%Hello");
./client/src/test/java/org/apache/rocketmq/client/ValidatorsTest.java:49:        Validators.checkTopic("_%RETRY%Hello");
./client/src/test/java/org/apache/rocketmq/client/ValidatorsTest.java:50:        Validators.checkTopic("-%RETRY%Hello");
./client/src/test/java/org/apache/rocketmq/client/ValidatorsTest.java:51:        Validators.checkTopic("223-%RETRY%Hello");
docs/en/Feature.md:58:RocketMQ will set up a retry queue named “%RETRY%+consumerGroup” for each consumer group(Note that the retry queue for this topic is for consumer groups, not for each topic) to temporarily save messages cannot be consumed by
docs/cn/features.md:55:RocketMQ会为每个消费组都设置一个Topic名称为“%RETRY%+consumerGroup”的重试队列（这里需要注意的是，这个Topic的重试队列是针对消费组，而不是针对每个Topic设置的），用于暂

~~~

**Solver note**

~~~
The separator is `:` rather than the `+` the issue asks for, and that clashes with `String.split`'s regex handling. `tryResetPopRetryTopic` also hardcodes the v1 `_`, so I'm checking the nearby tests and any other hardcoded separators next.


~~~

#### 8. bash

~~~
cd /testbed; grep -rnE "'\+'|\"\+\"|URLEncoder|URLDecoder|[gG]roup(Name)?(\(\))? \+ \"[_:]\"|[cC]id \+ \"[_:]\"" --include=*.java . | cut -c1-220; echo; grep -rnE "tryResetPopRetryTopic|parseGroup|getGroupFromRetryTopic|notifyMessageArrivingWithRetryTopic" --include=*.java . | cut -c1-220; sed -n 17,130p client/src/test/java/org/apache/rocketmq/client/impl/consumer/DefaultMQPushConsumerImplTest.java; sed -n 215,235p common/src/main/java/org/apache/rocketmq/common/consumer/ReceiptHandle.java; git tag --contains 5b43387be; ls broker/src/test/java/org/apache/rocketmq/broker/longpolling; grep -n "etryTopic" acl/src/test/java/org/apache/rocketmq/acl/plain/*.java
~~~

**Result 8**

~~~
exit code 0, 0.4s
./common/src/main/java/org/apache/rocketmq/common/utils/HttpTinyClient.java:24:import java.net.URLEncoder;
./common/src/main/java/org/apache/rocketmq/common/utils/HttpTinyClient.java:71:            sb.append(URLEncoder.encode(iter.next(), encoding));
./common/src/main/java/org/apache/rocketmq/common/attribute/AttributeUtil.java:50:                if (key.startsWith("+")) {
./common/src/main/java/org/apache/rocketmq/common/attribute/AttributeUtil.java:56:                if (key.startsWith("+")) {
./common/src/main/java/org/apache/rocketmq/common/attribute/AttributeUtil.java:101:        if (kvAttribute.contains("+")) {
./common/src/main/java/org/apache/rocketmq/common/attribute/AttributeParser.java:31:    public static final String ATTR_ADD_PLUS_SIGN = "+";
./common/src/test/java/org/apache/rocketmq/common/attribute/AttributeParserTest.java:38:        Assert.assertThrows(RuntimeException.class, () -> AttributeParser.parseToMap("+"));
./common/src/test/java/org/apache/rocketmq/common/KeyBuilderTest.java:30:        assertThat(KeyBuilder.buildPopRetryTopic(topic, group)).isEqualTo(MixAll.RETRY_GROUP_TOPIC_PREFIX + group + ":" + topic);
./common/src/test/java/org/apache/rocketmq/common/KeyBuilderTest.java:35:        assertThat(KeyBuilder.buildPopRetryTopicV1(topic, group)).isEqualTo(MixAll.RETRY_GROUP_TOPIC_PREFIX + group + "_" + topic);
./broker/src/test/java/org/apache/rocketmq/broker/topic/TopicConfigManagerTest.java:78:        attributes.put("+" + unsupportedKey, "value1");
./broker/src/test/java/org/apache/rocketmq/broker/topic/TopicConfigManagerTest.java:130:        attributes.put("+" + TopicAttributes.QUEUE_TYPE_ATTRIBUTE.getName(), "wrong-value");
./broker/src/test/java/org/apache/rocketmq/broker/topic/TopicConfigManagerTest.java:178:        attributes.put("+" + duplicatedKey, "11");
./broker/src/test/java/org/apache/rocketmq/broker/topic/TopicConfigManagerTest.java:298:        attributes.put("+" + unchangeable, "true");
./broker/src/test/java/org/apache/rocketmq/broker/topic/RocksdbTopicConfigManagerTest.java:98:        attributes.put("+" + unsupportedKey, "value1");
./broker/src/test/java/org/apache/rocketmq/broker/topic/RocksdbTopicConfigManagerTest.java:165:        attributes.put("+" + TopicAttributes.QUEUE_TYPE_ATTRIBUTE.getName(), "wrong-value");
./broker/src/test/java/org/apache/rocketmq/broker/topic/RocksdbTopicConfigManagerTest.java:229:        attributes.put("+" + duplicatedKey, "11");
./broker/src/test/java/org/apache/rocketmq/broker/topic/RocksdbTopicConfigManagerTest.java:348:        attributes.put("+" + unchangeable, "true");
./filter/src/main/java/org/apache/rocketmq/filter/expression/UnaryExpression.java:275:     * addition is represented by "+"
./filter/src/main/java/org/apache/rocketmq/filter/expression/BinaryExpression.java:71:     * represented by "+"
./test/src/test/java/org/apache/rocketmq/test/base/IntegrationTestBase.java:178:            attributes.put("+" + TopicAttributes.QUEUE_TYPE_ATTRIBUTE.getName(), cqType.toString());
./test/src/test/java/org/apache/rocketmq/test/base/IntegrationTestBase.java:181:            attributes.put("+" + TopicAttributes.TOPIC_MESSAGE_TYPE_ATTRIBUTE.getName(), topicMessageType.toString());
./client/src/main/java/org/apache/rocketmq/client/impl/consumer/DefaultMQPushConsumerImpl.java:1520:        String popRetryPrefix = MixAll.RETRY_GROUP_TOPIC_PREFIX + consumerGroup + "_";

./tools/src/main/java/org/apache/rocketmq/tools/command/consumer/ConsumerProgressSubCommand.java:216:                        String consumerGroup = KeyBuilder.parseGroup(topic);
./tools/src/main/java/org/apache/rocketmq/tools/monitor/MonitorService.java:176:                String consumerGroup = KeyBuilder.parseGroup(topic);
./common/src/main/java/org/apache/rocketmq/common/KeyBuilder.java:53:    public static String parseGroup(String retryTopic) {
./common/src/test/java/org/apache/rocketmq/common/KeyBuilderTest.java:53:    public void parseGroup() {
./common/src/test/java/org/apache/rocketmq/common/KeyBuilderTest.java:55:        assertThat(KeyBuilder.parseGroup(popRetryTopic)).isEqualTo(group);
./broker/src/main/java/org/apache/rocketmq/broker/longpolling/PopLongPollingService.java:147:    public void notifyMessageArrivingWithRetryTopic(final String topic, final int queueId) {
./broker/src/main/java/org/apache/rocketmq/broker/processor/SendMessageProcessor.java:182:            String groupName = KeyBuilder.parseGroup(newTopic);
./broker/src/main/java/org/apache/rocketmq/broker/processor/PopMessageProcessor.java:188:        popLongPollingService.notifyMessageArrivingWithRetryTopic(topic, queueId);
./broker/src/main/java/org/apache/rocketmq/broker/processor/NotificationProcessor.java:61:        popLongPollingService.notifyMessageArrivingWithRetryTopic(topic, queueId);
./broker/src/main/java/org/apache/rocketmq/broker/filter/ExpressionForRetryMessageFilter.java:66:            String group = KeyBuilder.parseGroup(subscriptionData.getTopic());
./acl/src/main/java/org/apache/rocketmq/acl/plain/PlainAccessResource.java:335:            return String.format("%s:%s", "group", getGroupFromRetryTopic(resource));
./acl/src/main/java/org/apache/rocketmq/acl/plain/PlainAccessResource.java:341:    public static String getGroupFromRetryTopic(String retryTopic) {
./acl/src/main/java/org/apache/rocketmq/acl/plain/PlainAccessResource.java:345:        return KeyBuilder.parseGroup(retryTopic);
./client/src/main/java/org/apache/rocketmq/client/impl/consumer/DefaultMQPushConsumerImpl.java:1519:    public void tryResetPopRetryTopic(final List<MessageExt> msgs, String consumerGroup) {
./client/src/main/java/org/apache/rocketmq/client/impl/consumer/ConsumeMessageConcurrentlyService.java:387:            defaultMQPushConsumerImpl.tryResetPopRetryTopic(msgs, consumerGroup);

package org.apache.rocketmq.client.impl.consumer;

import java.util.List;
import org.apache.rocketmq.client.consumer.DefaultMQPushConsumer;
import org.apache.rocketmq.client.consumer.listener.ConsumeConcurrentlyContext;
import org.apache.rocketmq.client.consumer.listener.ConsumeConcurrentlyStatus;
import org.apache.rocketmq.client.consumer.listener.MessageListenerConcurrently;
import org.apache.rocketmq.client.exception.MQClientException;
import org.apache.rocketmq.client.hook.ConsumeMessageContext;
import org.apache.rocketmq.client.hook.ConsumeMessageHook;
import org.apache.rocketmq.client.hook.FilterMessageContext;
import org.apache.rocketmq.client.hook.FilterMessageHook;
import org.apache.rocketmq.common.message.MessageExt;
import org.junit.Ignore;
import org.junit.Rule;
import org.junit.Test;
import org.junit.rules.ExpectedException;
import org.junit.runner.RunWith;
import org.mockito.Mock;
import org.mockito.junit.MockitoJUnitRunner;

import static org.assertj.core.api.Assertions.assertThat;
import static org.mockito.Mockito.when;

@RunWith(MockitoJUnitRunner.class)
public class DefaultMQPushConsumerImplTest {
    @Mock
    private DefaultMQPushConsumer defaultMQPushConsumer;

    @Rule
    public ExpectedException thrown = ExpectedException.none();


    @Test
    public void checkConfigTest() throws MQClientException {

        //test type
        thrown.expect(MQClientException.class);

        //test message
        thrown.expectMessage("consumeThreadMin (10) is larger than consumeThreadMax (9)");

        DefaultMQPushConsumer consumer = new DefaultMQPushConsumer("test_consumer_group");

        consumer.setConsumeThreadMin(10);
        consumer.setConsumeThreadMax(9);

        consumer.registerMessageListener(new MessageListenerConcurrently() {
            public ConsumeConcurrentlyStatus consumeMessage(List<MessageExt> msgs,
                ConsumeConcurrentlyContext context) {
                return ConsumeConcurrentlyStatus.CONSUME_SUCCESS;
            }
        });

        DefaultMQPushConsumerImpl defaultMQPushConsumerImpl = new DefaultMQPushConsumerImpl(consumer, null);
        defaultMQPushConsumerImpl.start();
    }

    @Test
    public void testHook() throws Exception {
        DefaultMQPushConsumerImpl defaultMQPushConsumerImpl = new DefaultMQPushConsumerImpl(defaultMQPushConsumer, null);
        defaultMQPushConsumerImpl.registerConsumeMessageHook(new ConsumeMessageHook() {
            @Override
            public String hookName() {
                return "consumerHook";
            }

            @Override
            public void consumeMessageBefore(ConsumeMessageContext context) {
                assertThat(context).isNotNull();
            }

            @Override
            public void consumeMessageAfter(ConsumeMessageContext context) {
                assertThat(context).isNotNull();
            }
        });
        defaultMQPushConsumerImpl.registerFilterMessageHook(new FilterMessageHook() {
            @Override
            public String hookName() {
                return "filterHook";
            }

            @Override
            public void filterMessage(FilterMessageContext context) {
                assertThat(context).isNotNull();
            }
        });
        defaultMQPushConsumerImpl.executeHookBefore(new ConsumeMessageContext());
        defaultMQPushConsumerImpl.executeHookAfter(new ConsumeMessageContext());
    }

    @Ignore
    @Test
    public void testPush() throws Exception {
        when(defaultMQPushConsumer.getMessageListener()).thenReturn(new MessageListenerConcurrently() {
            @Override
            public ConsumeConcurrentlyStatus consumeMessage(List<MessageExt> msgs,
                ConsumeConcurrentlyContext context) {
                assertThat(msgs).size().isGreaterThan(0);
                assertThat(context).isNotNull();
                return ConsumeConcurrentlyStatus.CONSUME_SUCCESS;
            }
        });
        DefaultMQPushConsumerImpl defaultMQPushConsumerImpl = new DefaultMQPushConsumerImpl(defaultMQPushConsumer, null);
        try {
            defaultMQPushConsumerImpl.start();
        } finally {
            defaultMQPushConsumerImpl.shutdown();
        }
    }
}
        return commitLogOffset;
    }

    public String getReceiptHandle() {
        return this.receiptHandle;
    }

    public boolean isRetryTopic() {
        return RETRY_TOPIC.equals(topicType);
    }

    public String getRealTopic(String topic, String groupName) {
        if (isRetryTopic()) {
            return KeyBuilder.buildPopRetryTopic(topic, groupName);
        }
        return topic;
    }
}
PullRequestHoldServiceTest.java
acl/src/test/java/org/apache/rocketmq/acl/plain/PlainAccessValidatorTest.java:155:    public void validateSendMessageToRetryTopicTest() {
acl/src/test/java/org/apache/rocketmq/acl/plain/PlainAccessValidatorTest.java:157:        messageRequestHeader.setTopic(MixAll.getRetryTopic("groupB"));
acl/src/test/java/org/apache/rocketmq/acl/plain/PlainAccessValidatorTest.java:197:    public void validateSendMessageV2ToRetryTopicTest() {
acl/src/test/java/org/apache/rocketmq/acl/plain/PlainAccessValidatorTest.java:199:        messageRequestHeader.setTopic(MixAll.getRetryTopic("groupC"));
acl/src/test/java/org/apache/rocketmq/acl/plain/PlainPermissionManagerTest.java:90:        painAccessResource.addResourceAndPerm(PlainAccessResource.getRetryTopic("groupA"), Permission.PUB);
acl/src/test/java/org/apache/rocketmq/acl/plain/PlainPermissionManagerTest.java:91:        painAccessResource.addResourceAndPerm(PlainAccessResource.getRetryTopic("groupB"), Permission.SUB);
acl/src/test/java/org/apache/rocketmq/acl/plain/PlainPermissionManagerTest.java:92:        painAccessResource.addResourceAndPerm(PlainAccessResource.getRetryTopic("groupC"), Permission.ANY);
acl/src/test/java/org/apache/rocketmq/acl/plain/PlainPermissionManagerTest.java:93:        painAccessResource.addResourceAndPerm(PlainAccessResource.getRetryTopic("groupD"), Permission.DENY);
acl/src/test/java/org/apache/rocketmq/acl/plain/PlainPermissionManagerTest.java:130:        Assert.assertEquals(resourcePermMap.get(PlainAccessResource.getRetryTopic("groupA")).byteValue(), Permission.DENY);
acl/src/test/java/org/apache/rocketmq/acl/plain/PlainPermissionManagerTest.java:131:        Assert.assertEquals(resourcePermMap.get(PlainAccessResource.getRetryTopic("groupB")).byteValue(), Permission.PUB | Permission.SUB);
acl/src/test/java/org/apache/rocketmq/acl/plain/PlainPermissionManagerTest.java:132:        Assert.assertEquals(resourcePermMap.get(PlainAccessResource.getRetryTopic("groupC")).byteValue(), Permission.PUB);

~~~

**Assistant**

~~~
Tests first: the issue's examples, the regex-sensitive parsing, and the client reset for both formats.
~~~

#### 9. edit

~~~
{
 "path": "common/src/test/java/org/apache/rocketmq/common/KeyBuilderTest.java",
 "old": "group + \":\" + topic);\n    }\n",
 "new": "group + \"+\" + topic);\n        assertThat(KeyBuilder.buildPopRetryTopic(\"topic\", \"group\")).isEqualTo(\"%RETRY%group+topic\");\n    }\n\n    @Test\n    public void buildPopRetryTopicWithoutConflict() {\n        // the same v1 retry topic is shared by different (group, topic) pairs\n        assertThat(KeyBuilder.buildPopRetryTopicV1(\"topic\", \"group_a\")).isEqualTo(\"%RETRY%group_a_topic\");\n        assertThat(KeyBuilder.buildPopRetryTopicV1(\"a_topic\", \"group\")).isEqualTo(\"%RETRY%group_a_topic\");\n\n        String retryTopic1 = KeyBuilder.buildPopRetryTopic(\"topic\", \"group_a\");\n        String retryTopic2 = KeyBuilder.buildPopRetryTopic(\"a_topic\", \"group\");\n        assertThat(retryTopic1).isEqualTo(\"%RETRY%group_a+topic\");\n        assertThat(retryTopic2).isEqualTo(\"%RETRY%group+a_topic\");\n\n        assertThat(KeyBuilder.parseGroup(retryTopic1)).isEqualTo(\"group_a\");\n        assertThat(KeyBuilder.parseNormalTopic(retryTopic1)).isEqualTo(\"topic\");\n        assertThat(KeyBuilder.parseGroup(retryTopic2)).isEqualTo(\"group\");\n        assertThat(KeyBuilder.parseNormalTopic(retryTopic2)).isEqualTo(\"a_topic\");\n    }\n\n    @Test\n    public void popRetrySeparatorIsIllegalInTopicAndGroup() {\n        assertThat(TopicValidator.isTopicOrGroupIllegal(\"+\")).isTrue();\n    }\n\n    @Test\n    public void parseTopicWhichIsNotPopRetryTopicV2() {\n        assertThat(KeyBuilder.parseNormalTopic(topic)).isEqualTo(topic);\n        assertThat(KeyBuilder.parseNormalTopic(topic, group)).isEqualTo(topic);\n        String retryTopic = MixAll.getRetryTopic(group);\n        assertThat(KeyBuilder.isPopRetryTopicV2(retryTopic)).isFalse();\n        assertThat(KeyBuilder.parseNormalTopic(retryTopic)).isEqualTo(retryTopic);\n        assertThat(KeyBuilder.parseGroup(retryTopic)).isEqualTo(group);\n    }\n"
}
~~~

**Result 9**

~~~
Edited common/src/test/java/org/apache/rocketmq/common/KeyBuilderTest.java (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 10. edit

~~~
{
 "path": "common/src/test/java/org/apache/rocketmq/common/KeyBuilderTest.java",
 "old": "import org.junit.Test;\n",
 "new": "import org.apache.rocketmq.common.topic.TopicValidator;\nimport org.junit.Test;\n"
}
~~~

**Result 10**

~~~
Edited common/src/test/java/org/apache/rocketmq/common/KeyBuilderTest.java (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 11. edit

~~~
{
 "path": "client/src/test/java/org/apache/rocketmq/client/impl/consumer/DefaultMQPushConsumerImplTest.java",
 "old": "    @Ignore\n    @Test\n    public void testPush()",
 "new": "    @Test\n    public void testTryResetPopRetryTopic() {\n        DefaultMQPushConsumerImpl defaultMQPushConsumerImpl = new DefaultMQPushConsumerImpl(defaultMQPushConsumer, null);\n        String[][] topics = {\n            // original topic, expected topic\n            {KeyBuilder.buildPopRetryTopic(\"a_topic\", \"group\"), \"a_topic\"},\n            {KeyBuilder.buildPopRetryTopicV1(\"a_topic\", \"group\"), \"a_topic\"},\n            {KeyBuilder.buildPopRetryTopic(\"topic\", \"other\"), KeyBuilder.buildPopRetryTopic(\"topic\", \"other\")},\n            {MixAll.getRetryTopic(\"group\"), MixAll.getRetryTopic(\"group\")},\n            {\"topic\", \"topic\"},\n        };\n        for (String[] topic : topics) {\n            MessageExt msg = new MessageExt();\n            msg.setTopic(topic[0]);\n            defaultMQPushConsumerImpl.tryResetPopRetryTopic(Collections.singletonList(msg), \"group\");\n            assertThat(msg.getTopic()).isEqualTo(topic[1]);\n        }\n    }\n\n    @Ignore\n    @Test\n    public void testPush()"
}
~~~

**Result 11**

~~~
Edited client/src/test/java/org/apache/rocketmq/client/impl/consumer/DefaultMQPushConsumerImplTest.java (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 12. edit

~~~
{
 "path": "client/src/test/java/org/apache/rocketmq/client/impl/consumer/DefaultMQPushConsumerImplTest.java",
 "old": "import java.util.List;\n",
 "new": "import java.util.Collections;\nimport java.util.List;\n"
}
~~~

**Result 12**

~~~
Edited client/src/test/java/org/apache/rocketmq/client/impl/consumer/DefaultMQPushConsumerImplTest.java (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 13. edit

~~~
{
 "path": "client/src/test/java/org/apache/rocketmq/client/impl/consumer/DefaultMQPushConsumerImplTest.java",
 "old": "import org.apache.rocketmq.common.message.MessageExt;\n",
 "new": "import org.apache.rocketmq.common.KeyBuilder;\nimport org.apache.rocketmq.common.MixAll;\nimport org.apache.rocketmq.common.message.MessageExt;\n"
}
~~~

**Result 13**

~~~
Edited client/src/test/java/org/apache/rocketmq/client/impl/consumer/DefaultMQPushConsumerImplTest.java (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 14. bash

~~~
{
 "command": "cd /testbed; mvn -o -q -pl client -am -DfailIfNoTests=false -Dmaven.test.failure.ignore=true -Dtest='KeyBuilderTest,DefaultMQPushConsumerImplTest' test 2>&1 | grep -vE \"^\\s+at \" | tail -50",
 "timeout_s": 900
}
~~~

**Result 14**

~~~
exit code 0, 63.9s
org.junit.ComparisonFailure: expected:<"%RETRY%group_a[+]topic"> but was:<"%RETRY%group_a[:]topic">


Results :

Failed tests:
  KeyBuilderTest.buildPopRetryTopicWithoutConflict:43 expected:<"%RETRY%group_a[+]topic"> but was:<"%RETRY%group_a[:]topic">

Tests run: 3, Failures: 1, Errors: 0, Skipped: 1

[ERROR] There are test failures.

Please refer to /testbed/common/target/surefire-reports for the individual test results.
     [java] JVM args ignored when same JVM is used.
     [java] JVM args ignored when same JVM is used.

-------------------------------------------------------
 T E S T S
-------------------------------------------------------
Running org.apache.rocketmq.client.impl.consumer.DefaultMQPushConsumerImplTest
06:04:24,482 |-INFO in org.apache.rocketmq.logging.ch.qos.logback.classic.LoggerContext[default] - This is logback-classic version 1.3.5-rocketmq
06:04:24,495 |-INFO in org.apache.rocketmq.logging.ch.qos.logback.classic.LoggerContext[default] - Found resource [rmq.logback-test.xml] at [file:/testbed/client/target/test-classes/rmq.logback-test.xml]
06:04:24,754 |-INFO in org.apache.rocketmq.logging.ch.qos.logback.core.model.processor.AppenderModelHandler - Processing appender named [CONSOLE]
06:04:24,754 |-INFO in org.apache.rocketmq.logging.ch.qos.logback.core.model.processor.AppenderModelHandler - About to instantiate appender of type [org.apache.rocketmq.logging.ch.qos.logback.core.ConsoleAppender]
06:04:24,907 |-WARN in org.apache.rocketmq.logging.ch.qos.logback.core.ConsoleAppender[CONSOLE] - This appender no longer admits a layout as a sub-component, set an encoder instead.
06:04:24,907 |-WARN in org.apache.rocketmq.logging.ch.qos.logback.core.ConsoleAppender[CONSOLE] - To ensure compatibility, wrapping your layout in LayoutWrappingEncoder.
06:04:24,907 |-WARN in org.apache.rocketmq.logging.ch.qos.logback.core.ConsoleAppender[CONSOLE] - See also http://logback.qos.ch/codes.html#layoutInsteadOfEncoder for details
06:04:24,909 |-INFO in org.apache.rocketmq.logging.ch.qos.logback.classic.model.processor.LoggerModelHandler - Setting level of logger [org.apache.rocketmq] to ERROR
06:04:24,909 |-INFO in org.apache.rocketmq.logging.ch.qos.logback.classic.model.processor.LoggerModelHandler - Setting additivity of logger [org.apache.rocketmq] to false
06:04:24,909 |-INFO in org.apache.rocketmq.logging.ch.qos.logback.core.model.processor.AppenderRefModelHandler - Attaching appender named [CONSOLE] to Logger[org.apache.rocketmq]
06:04:24,909 |-INFO in org.apache.rocketmq.logging.ch.qos.logback.classic.model.processor.RootLoggerModelHandler - Setting level of ROOT logger to ERROR
06:04:24,909 |-INFO in org.apache.rocketmq.logging.ch.qos.logback.core.model.processor.AppenderRefModelHandler - Attaching appender named [CONSOLE] to Logger[ROOT]
06:04:24,909 |-INFO in org.apache.rocketmq.logging.ch.qos.logback.core.model.processor.DefaultProcessor@4c2bea52 - End of configuration.
06:04:24,910 |-INFO in org.apache.rocketmq.common.logging.JoranConfiguratorExt@11015ca0 - Registering current configuration as safe fallback point

Tests run: 4, Failures: 1, Errors: 0, Skipped: 2, Time elapsed: 3.094 sec <<< FAILURE! - in org.apache.rocketmq.client.impl.consumer.DefaultMQPushConsumerImplTest
testTryResetPopRetryTopic(org.apache.rocketmq.client.impl.consumer.DefaultMQPushConsumerImplTest)  Time elapsed: 0.045 sec  <<< FAILURE!
org.junit.ComparisonFailure: expected:<"[]a_topic"> but was:<"[%RETRY%group:]a_topic">


Results :

Failed tests:
  DefaultMQPushConsumerImplTest.testTryResetPopRetryTopic:128 expected:<"[]a_topic"> but was:<"[%RETRY%group:]a_topic">

Tests run: 4, Failures: 1, Errors: 0, Skipped: 2

[ERROR] There are test failures.

Please refer to /testbed/client/target/surefire-reports for the individual test results.

~~~

**Assistant**

~~~
Both fail for the reasons I expected (the rest were skipped because the build stops after the first failure). Now the fix.
~~~

#### 15. edit

~~~
{
 "path": "common/src/main/java/org/apache/rocketmq/common/KeyBuilder.java",
 "old": "    private static final String POP_RETRY_SEPARATOR_V2 = \":\";\n",
 "new": "    /**\n     * \"+\" is illegal in both topic and group, so the group and topic can be parsed from the retry topic.\n     */\n    private static final String POP_RETRY_SEPARATOR_V2 = \"+\";\n    private static final String POP_RETRY_REGEX_SEPARATOR_V2 = \"\\\\+\";\n"
}
~~~

**Result 15**

~~~
Edited common/src/main/java/org/apache/rocketmq/common/KeyBuilder.java (1 replacement(s)).
~~~

#### 16. edit

~~~
{
 "path": "common/src/main/java/org/apache/rocketmq/common/KeyBuilder.java",
 "old": "retryTopic.split(POP_RETRY_SEPARATOR_V2)",
 "new": "retryTopic.split(POP_RETRY_REGEX_SEPARATOR_V2)",
 "replace_all": true
}
~~~

**Result 16**

~~~
Edited common/src/main/java/org/apache/rocketmq/common/KeyBuilder.java (2 replacement(s)).
~~~

#### 17. edit

~~~
{
 "path": "client/src/main/java/org/apache/rocketmq/client/impl/consumer/DefaultMQPushConsumerImpl.java",
 "old": "        String popRetryPrefix = MixAll.RETRY_GROUP_TOPIC_PREFIX + consumerGroup + \"_\";\n        for (MessageExt msg : msgs) {\n            if (msg.getTopic().startsWith(popRetryPrefix)) {",
 "new": "        String popRetryPrefix = KeyBuilder.buildPopRetryTopic(\"\", consumerGroup);\n        String popRetryPrefixV1 = KeyBuilder.buildPopRetryTopicV1(\"\", consumerGroup);\n        for (MessageExt msg : msgs) {\n            if (msg.getTopic().startsWith(popRetryPrefix) || msg.getTopic().startsWith(popRetryPrefixV1)) {"
}
~~~

**Result 17**

~~~
Edited client/src/main/java/org/apache/rocketmq/client/impl/consumer/DefaultMQPushConsumerImpl.java (1 replacement(s)).
~~~

#### 18. bash

~~~
{
 "command": "cd /testbed; mvn -o -q -pl client,broker,acl,proxy -am -DfailIfNoTests=false -Dmaven.test.failure.ignore=true -Dtest='KeyBuilderTest,ReceiptHandleTest,TopicValidatorTest,ExtraInfoUtil*,DefaultMQPushConsumer*Test,ConsumeMessage*Test,Rebalance*Test,Pop*Test,Ack*Test,ChangeInvisible*Test,Notification*Test,Peek*Test,AdminBrokerProcessorTest,SendMessageProcessorTest,PlainAccess*Test,ConsumerProcessorTest,ProducerProcessorTest' test 2>&1 | grep -E \"Tests run|FAIL|ERROR|expected\" | tail -60; git status --short; git diff -- '*/src/main/*'",
 "timeout_s": 1800
}
~~~

**Result 18**

~~~
exit code 0, 293.1s
Tests run: 14, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 7.027 sec - in org.apache.rocketmq.broker.processor.SendMessageProcessorTest
06:08:35,291 |-INFO in org.apache.rocketmq.logging.ch.qos.logback.classic.model.processor.LoggerModelHandler - Setting level of logger [org.apache.rocketmq] to ERROR
06:08:35,292 |-INFO in org.apache.rocketmq.logging.ch.qos.logback.classic.model.processor.RootLoggerModelHandler - Setting level of ROOT logger to ERROR
Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 4.326 sec - in org.apache.rocketmq.broker.processor.ChangeInvisibleTimeProcessorTest
06:08:40,890 |-INFO in org.apache.rocketmq.logging.ch.qos.logback.classic.model.processor.LoggerModelHandler - Setting level of logger [org.apache.rocketmq] to ERROR
06:08:40,892 |-INFO in org.apache.rocketmq.logging.ch.qos.logback.classic.model.processor.RootLoggerModelHandler - Setting level of ROOT logger to ERROR
Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 5.223 sec - in org.apache.rocketmq.broker.processor.PopBufferMergeServiceTest
06:08:49,077 |-INFO in org.apache.rocketmq.logging.ch.qos.logback.classic.model.processor.LoggerModelHandler - Setting level of logger [org.apache.rocketmq] to ERROR
06:08:49,077 |-INFO in org.apache.rocketmq.logging.ch.qos.logback.classic.model.processor.RootLoggerModelHandler - Setting level of ROOT logger to ERROR
Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 2.721 sec - in org.apache.rocketmq.broker.processor.PopInflightMessageCounterTest
06:08:51,545 |-INFO in org.apache.rocketmq.logging.ch.qos.logback.classic.model.processor.LoggerModelHandler - Setting level of logger [org.apache.rocketmq] to ERROR
06:08:51,546 |-INFO in org.apache.rocketmq.logging.ch.qos.logback.classic.model.processor.RootLoggerModelHandler - Setting level of ROOT logger to ERROR
06:08:55.676 [main] ERROR RocketmqRemoting - Failed field [defaultTopic] decoding
06:08:55.690 [main] ERROR RocketmqRemoting - Failed field [defaultTopic] decoding
06:08:55.695 [main] ERROR RocketmqRemoting - Failed field [defaultTopic] decoding
06:08:55.696 [main] ERROR RocketmqRemoting - Failed field [defaultTopic] decoding
06:08:55.697 [main] ERROR RocketmqRemoting - Failed field [defaultTopic] decoding
06:08:55.699 [main] ERROR RocketmqRemoting - Failed field [defaultTopic] decoding
06:08:55.700 [main] ERROR RocketmqRemoting - Failed field [defaultTopic] decoding
06:08:55.701 [main] ERROR RocketmqRemoting - Failed field [defaultTopic] decoding
06:08:55.705 [main] ERROR RocketmqRemoting - Failed field [defaultTopic] decoding
06:08:55.982 [main] ERROR RocketmqRemoting - Failed field [defaultTopic] decoding
06:08:55.983 [main] ERROR RocketmqRemoting - Failed field [defaultTopic] decoding
06:08:55.985 [main] ERROR RocketmqRemoting - Failed field [defaultTopic] decoding
06:08:55.986 [main] ERROR RocketmqRemoting - Failed field [defaultTopic] decoding
06:08:55.987 [main] ERROR RocketmqRemoting - Failed field [defaultTopic] decoding
06:08:55.988 [main] ERROR RocketmqRemoting - Failed field [defaultTopic] decoding
06:08:55.989 [main] ERROR RocketmqRemoting - Failed field [defaultTopic] decoding
06:08:55.990 [main] ERROR RocketmqRemoting - Failed field [defaultTopic] decoding
06:08:55.991 [main] ERROR RocketmqRemoting - Failed field [defaultTopic] decoding
06:08:56.109 [main] ERROR RocketmqBroker - Exception was thrown when putting message back to RMQ_SYS_TRANS_HALF_TOPIC.
06:08:56.110 [main] ERROR RocketmqStore - this file[REF:0] null have not shutdown, stop unmapping.
06:08:56.548 [main] ERROR RocketmqBroker - No topic in this broker, client: /127.0.0.1:12345 topic: aaaaaaa
06:08:56.791 [main] ERROR RocketmqBroker - No topic in this broker, client: /127.0.0.1:12345 topic: aaaaaaa
06:08:56.803 [main] ERROR io.netty.util.HashedWheelTimer - You are creating too many HashedWheelTimer instances. HashedWheelTimer is a shared resource that must be reused across the JVM, so that only a few instances are created.
Tests run: 34, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 6.391 sec - in org.apache.rocketmq.broker.processor.AdminBrokerProcessorTest
06:08:59,114 |-INFO in org.apache.rocketmq.logging.ch.qos.logback.classic.model.processor.LoggerModelHandler - Setting level of logger [org.apache.rocketmq] to ERROR
06:08:59,115 |-INFO in org.apache.rocketmq.logging.ch.qos.logback.classic.model.processor.RootLoggerModelHandler - Setting level of ROOT logger to ERROR
06:09:01.691 [main] ERROR RocketmqRemoting - Failed field [consumerGroup] decoding
06:09:01.698 [main] ERROR RocketmqRemoting - Failed field [extraInfo] decoding
06:09:01.766 [main] ERROR RocketmqRemoting - Failed field [consumerGroup] decoding
06:09:01.767 [main] ERROR RocketmqRemoting - Failed field [extraInfo] decoding
06:09:01.789 [main] ERROR RocketmqRemoting - Failed field [consumerGroup] decoding
06:09:01.790 [main] ERROR RocketmqRemoting - Failed field [extraInfo] decoding
06:09:01.794 [main] ERROR RocketmqRemoting - Failed field [consumerGroup] decoding
06:09:01.794 [main] ERROR RocketmqRemoting - Failed field [extraInfo] decoding
06:09:01.809 [main] ERROR RocketmqRemoting - Failed field [consumerGroup] decoding
06:09:01.809 [main] ERROR RocketmqRemoting - Failed field [extraInfo] decoding
06:09:01.815 [main] ERROR RocketmqPop - The topic wrongTopic not exist, consumer:
06:09:02.069 [main] ERROR RocketmqPop - AckMessageProcessor failed to process RequestCode: 10, consumer:
Tests run: 8, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 3.891 sec - in org.apache.rocketmq.broker.processor.AckMessageProcessorTest
Tests run: 68, Failures: 0, Errors: 0, Skipped: 0
06:09:22,710 |-INFO in org.apache.rocketmq.logging.ch.qos.logback.classic.model.processor.LoggerModelHandler - Setting level of logger [org.apache.rocketmq] to ERROR
06:09:22,711 |-INFO in org.apache.rocketmq.logging.ch.qos.logback.classic.model.processor.RootLoggerModelHandler - Setting level of ROOT logger to ERROR
06:09:27.271 [main] ERROR RocketmqProxy - LockBatchMQ failed
Tests run: 8, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 8.136 sec - in org.apache.rocketmq.proxy.processor.ConsumerProcessorTest
Tests run: 3, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.582 sec - in org.apache.rocketmq.proxy.processor.ProducerProcessorTest
Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 1.272 sec - in org.apache.rocketmq.proxy.grpc.v2.consumer.AckMessageActivityTest
Tests run: 5, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.063 sec - in org.apache.rocketmq.proxy.grpc.v2.consumer.ChangeInvisibleDurationActivityTest
Tests run: 18, Failures: 0, Errors: 0, Skipped: 0
 M client/src/main/java/org/apache/rocketmq/client/impl/consumer/DefaultMQPushConsumerImpl.java
 M client/src/test/java/org/apache/rocketmq/client/impl/consumer/DefaultMQPushConsumerImplTest.java
 M common/src/main/java/org/apache/rocketmq/common/KeyBuilder.java
 M common/src/test/java/org/apache/rocketmq/common/KeyBuilderTest.java
 M pom.xml
diff --git a/client/src/main/java/org/apache/rocketmq/client/impl/consumer/DefaultMQPushConsumerImpl.java b/client/src/main/java/org/apache/rocketmq/client/impl/consumer/DefaultMQPushConsumerImpl.java
index d2a362ba5..45d381a84 100644
--- a/client/src/main/java/org/apache/rocketmq/client/impl/consumer/DefaultMQPushConsumerImpl.java
+++ b/client/src/main/java/org/apache/rocketmq/client/impl/consumer/DefaultMQPushConsumerImpl.java
@@ -1517,9 +1517,10 @@ public class DefaultMQPushConsumerImpl implements MQConsumerInner {
     }

     public void tryResetPopRetryTopic(final List<MessageExt> msgs, String consumerGroup) {
-        String popRetryPrefix = MixAll.RETRY_GROUP_TOPIC_PREFIX + consumerGroup + "_";
+        String popRetryPrefix = KeyBuilder.buildPopRetryTopic("", consumerGroup);
+        String popRetryPrefixV1 = KeyBuilder.buildPopRetryTopicV1("", consumerGroup);
         for (MessageExt msg : msgs) {
-            if (msg.getTopic().startsWith(popRetryPrefix)) {
+            if (msg.getTopic().startsWith(popRetryPrefix) || msg.getTopic().startsWith(popRetryPrefixV1)) {
                 String normalTopic = KeyBuilder.parseNormalTopic(msg.getTopic(), consumerGroup);
                 if (normalTopic != null && !normalTopic.isEmpty()) {
                     msg.setTopic(normalTopic);
diff --git a/common/src/main/java/org/apache/rocketmq/common/KeyBuilder.java b/common/src/main/java/org/apache/rocketmq/common/KeyBuilder.java
index f2a8c4089..055b1b180 100644
--- a/common/src/main/java/org/apache/rocketmq/common/KeyBuilder.java
+++ b/common/src/main/java/org/apache/rocketmq/common/KeyBuilder.java
@@ -19,7 +19,11 @@ package org.apache.rocketmq.common;
 public class KeyBuilder {
     public static final int POP_ORDER_REVIVE_QUEUE = 999;
     private static final String POP_RETRY_SEPARATOR_V1 = "_";
-    private static final String POP_RETRY_SEPARATOR_V2 = ":";
+    /**
+     * "+" is illegal in both topic and group, so the group and topic can be parsed from the retry topic.
+     */
+    private static final String POP_RETRY_SEPARATOR_V2 = "+";
+    private static final String POP_RETRY_REGEX_SEPARATOR_V2 = "\\+";

     public static String buildPopRetryTopic(String topic, String cid) {
         return MixAll.RETRY_GROUP_TOPIC_PREFIX + cid + POP_RETRY_SEPARATOR_V2 + topic;
@@ -42,7 +46,7 @@ public class KeyBuilder {

     public static String parseNormalTopic(String retryTopic) {
         if (isPopRetryTopicV2(retryTopic)) {
-            String[] result = retryTopic.split(POP_RETRY_SEPARATOR_V2);
+            String[] result = retryTopic.split(POP_RETRY_REGEX_SEPARATOR_V2);
             if (result.length == 2) {
                 return result[1];
             }
@@ -52,7 +56,7 @@ public class KeyBuilder {

     public static String parseGroup(String retryTopic) {
         if (isPopRetryTopicV2(retryTopic)) {
-            String[] result = retryTopic.split(POP_RETRY_SEPARATOR_V2);
+            String[] result = retryTopic.split(POP_RETRY_REGEX_SEPARATOR_V2);
             if (result.length == 2) {
                 return result[0].substring(MixAll.RETRY_GROUP_TOPIC_PREFIX.length());
             }

~~~

**Assistant**

~~~
The output for `common`, `client` and `acl` got cut off, so I'll check their reports directly.
~~~

#### 19. bash

~~~
cd /testbed; for m in common remoting client acl broker proxy; do find $m/target/surefire-reports -name "*.txt" -mmin -15 | xargs -r grep -h "Tests run" | awk -v m=$m -F'[:,]' '{r+=$2;f+=$4;e+=$6;s+=$8} END{print m,"run",r,"fail",f,"err",e,"skip",s}'; done; grep -h "Tests run" {common,client}/target/surefire-reports/*{KeyBuilder,PushConsumerImpl}Test.txt
~~~

**Result 19**

~~~
exit code 2, 0.4s
common run 16 fail 0 err 0 skip 0
remoting run 2 fail 0 err 0 skip 0
client run 26 fail 0 err 0 skip 1
acl run 37 fail 0 err 0 skip 0
broker run 68 fail 0 err 0 skip 0
proxy run 18 fail 0 err 0 skip 0
Tests run: 9, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 1.156 sec - in org.apache.rocketmq.common.KeyBuilderTest
/usr/bin/grep: common/target/surefire-reports/*PushConsumerImplTest.txt: No such file or directory
/usr/bin/grep: client/target/surefire-reports/*KeyBuilderTest.txt: No such file or directory
Tests run: 4, Failures: 0, Errors: 0, Skipped: 1, Time elapsed: 0.483 sec - in org.apache.rocketmq.client.impl.consumer.DefaultMQPushConsumerImplTest

~~~

**Assistant**

~~~
Pop retry topics now use the format from the issue, `%RETRY%group+topic`. `group_a` with `topic` and `group` with `a_topic` no longer produce the same name, and both parts can be read back from it. The related test classes I ran in `common`, `remoting`, `client`, `acl`, `broker` and `proxy` pass; I didn't run the full suite or the integration tests.

An earlier commit (#7544) had already added most of v2, but with `:` as the separator.

**Changes**
- **`KeyBuilder`**: the v2 separator is now `+`, escaped where names are split because `+` is special in a regex. Everything that builds or parses these names through `KeyBuilder` picks this up, and the v1 `_` format is unchanged.
- **`DefaultMQPushConsumerImpl.tryResetPopRetryTopic`**: it only recognised the old `_` format, so v2 retry messages would have reached listeners under the retry topic name. It now restores the original topic for both formats.

**Before you merge**
- **Existing test to update:** `KeyBuilderTest.buildPopRetryTopic` expected `:`, which contradicts the issue. I changed it to `+` and added tests for the issue's examples, for parsing, and for the consumer reset. Test files aren't part of the patch, so the original version of that test will fail until it's updated.
- **Existing `:` topics:** the code no longer recognises retry topics created by a build that includes #7544. No tag in this checkout contains that commit, so it looks unreleased.
- **Leftover v1 messages (not fixed):** with `retrieveMessageFromPopRetryTopicV1` on, `PopMessageProcessor` finds the old v1 topic, but `popMsgFromQueue` then reads from the v2 one. Messages still in v1 retry topics therefore look like they won't be consumed after an upgrade. This was already there; fixing it means the pop/ack data has to record which format was used, so I'd handle it separately.
~~~

Session completed.
