# apache__rocketmq-7532

Local evaluation result: resolved.

Submitted patch SHA-256: `6fb0b82980294ab46a8f4aba9047551c84d379f42c0aac20eb9c26bf1065a811`

## Submitted run

Claude Code 2.1.354 · Claude Opus 5.6 · high effort

#### 1. bash (JSON string)

~~~
"cd /testbed; git log --oneline | head -3; git status --short | head; grep -rn \"PROPERTY_POP_CK\\b\\|PROPERTY_FIRST_POP_TIME\" --include=*.java . "
~~~

**Result 1**

~~~
exit code 0, 0.5s
46962c262 [ISSUE #7523] Message will flush timeout when transientStorePoolEnable=true and flushDiskType=SYNC_FLUSH (#7524)
26fa05014 [ISSUE #7501] The broker supports idempotence in creating topics (#7502)
48ef5ced4 [ISSUE #7505] Do not validate the length when deleting a topic
 M pom.xml
./proxy/src/main/java/org/apache/rocketmq/proxy/processor/ConsumerProcessor.java:156:                                String handleString = createHandle(messageExt.getProperty(MessageConst.PROPERTY_POP_CK), messageExt.getCommitLogOffset());
./proxy/src/main/java/org/apache/rocketmq/proxy/processor/ConsumerProcessor.java:162:                                MessageAccessor.putProperty(messageExt, MessageConst.PROPERTY_POP_CK, handleString);
./proxy/src/main/java/org/apache/rocketmq/proxy/grpc/v2/consumer/ReceiveMessageActivity.java:140:                                String receiptHandle = messageExt.getProperty(MessageConst.PROPERTY_POP_CK);
./proxy/src/main/java/org/apache/rocketmq/proxy/grpc/v2/consumer/ReceiveMessageResponseStreamWriter.java:115:        String handle = messageExt.getProperty(MessageConst.PROPERTY_POP_CK);
./proxy/src/main/java/org/apache/rocketmq/proxy/grpc/v2/common/GrpcConverter.java:226:        String handle = messageExt.getProperty(MessageConst.PROPERTY_POP_CK);
./proxy/src/main/java/org/apache/rocketmq/proxy/service/message/LocalMessageService.java:258:                        messageExt.getProperty(MessageConst.PROPERTY_POP_CK), messageExt.getQueueId());
./proxy/src/main/java/org/apache/rocketmq/proxy/service/message/LocalMessageService.java:274:                        messageExt.getProperties().put(MessageConst.PROPERTY_POP_CK, map.get(key) + MessageConst.KEY_SEPARATOR + messageExt.getQueueOffset());
./proxy/src/main/java/org/apache/rocketmq/proxy/service/message/LocalMessageService.java:276:                        if (messageExt.getProperty(MessageConst.PROPERTY_POP_CK) == null) {
./proxy/src/main/java/org/apache/rocketmq/proxy/service/message/LocalMessageService.java:284:                            messageExt.getProperties().put(MessageConst.PROPERTY_POP_CK,
./proxy/src/main/java/org/apache/rocketmq/proxy/service/message/LocalMessageService.java:296:                    messageExt.getProperties().computeIfAbsent(MessageConst.PROPERTY_FIRST_POP_TIME, k -> String.valueOf(responseHeader.getPopTime()));
./proxy/src/test/java/org/apache/rocketmq/proxy/processor/BaseProcessorTest.java:101:        MessageAccessor.putProperty(messageExt, MessageConst.PROPERTY_POP_CK,
./proxy/src/test/java/org/apache/rocketmq/proxy/processor/BaseProcessorTest.java:107:        String ckInfo = messageExt.getProperty(MessageConst.PROPERTY_POP_CK);
./proxy/src/test/java/org/apache/rocketmq/proxy/grpc/v2/consumer/ReceiveMessageResponseStreamWriterTest.java:153:        MessageAccessor.putProperty(messageExt, MessageConst.PROPERTY_POP_CK,
./common/src/main/java/org/apache/rocketmq/common/message/MessageConst.java:60:    public static final String PROPERTY_POP_CK = "POP_CK";
./common/src/main/java/org/apache/rocketmq/common/message/MessageConst.java:62:    public static final String PROPERTY_FIRST_POP_TIME = "1ST_POP_TIME";
./common/src/main/java/org/apache/rocketmq/common/message/MessageConst.java:131:        STRING_HASH_SET.add(PROPERTY_POP_CK);
./common/src/main/java/org/apache/rocketmq/common/message/MessageConst.java:133:        STRING_HASH_SET.add(PROPERTY_FIRST_POP_TIME);
./broker/src/main/java/org/apache/rocketmq/broker/processor/PopMessageProcessor.java:604:                                messageExt.getProperties().putIfAbsent(MessageConst.PROPERTY_POP_CK, ckInfo);
./broker/src/main/java/org/apache/rocketmq/broker/processor/PopReviveService.java:124:        if (messageExt.getReconsumeTimes() == 0 || msgInner.getProperties().get(MessageConst.PROPERTY_FIRST_POP_TIME) == null) {
./broker/src/main/java/org/apache/rocketmq/broker/processor/PopReviveService.java:125:            msgInner.getProperties().put(MessageConst.PROPERTY_FIRST_POP_TIME, String.valueOf(popCheckPoint.getPopTime()));
./test/src/test/java/org/apache/rocketmq/test/offset/OffsetResetForPopIT.java:105:                messageExt.getProperty(MessageConst.PROPERTY_POP_CK)).get();
./test/src/test/java/org/apache/rocketmq/test/smoke/NormalMessageSendAndRecvIT.java:104:            assertThat(msg.getProperty(MessageConst.PROPERTY_POP_CK)).isNull();
./test/src/test/java/org/apache/rocketmq/test/client/consumer/pop/BatchAckIT.java:133:                    extraInfoList.add(messageExt.getProperty(MessageConst.PROPERTY_POP_CK));
./test/src/test/java/org/apache/rocketmq/test/client/consumer/pop/BasePopOrderly.java:134:        return client.ackMessageAsync(brokerAddr, topic, group, messageExt.getProperty(MessageConst.PROPERTY_POP_CK));
./test/src/test/java/org/apache/rocketmq/test/client/consumer/pop/BasePopOrderly.java:140:            messageExt.getProperty(MessageConst.PROPERTY_POP_CK), invisibleTime);
./test/src/test/java/org/apache/rocketmq/test/client/consumer/pop/PopSubCheckIT.java:92:            assertThat(msg.getProperty(MessageConst.PROPERTY_POP_CK)).named("check pop meta").isNotEmpty();
./client/src/main/java/org/apache/rocketmq/client/impl/consumer/ConsumeMessagePopConcurrentlyService.java:294:        String extraInfo = msg.getProperty(MessageConst.PROPERTY_POP_CK);
./client/src/main/java/org/apache/rocketmq/client/impl/consumer/ConsumeMessagePopConcurrentlyService.java:358:                String extraInfo = msgs.get(0).getProperty(MessageConst.PROPERTY_POP_CK);
./client/src/main/java/org/apache/rocketmq/client/impl/consumer/DefaultMQPushConsumerImpl.java:782:        final String extraInfo = message.getProperty(MessageConst.PROPERTY_POP_CK);
./client/src/main/java/org/apache/rocketmq/client/impl/MQClientAPIImpl.java:1132:                    messageExt.getProperties().put(MessageConst.PROPERTY_POP_CK, map.get(key) + MessageConst.KEY_SEPARATOR + messageExt.getQueueOffset());
./client/src/main/java/org/apache/rocketmq/client/impl/MQClientAPIImpl.java:1134:                    if (messageExt.getProperty(MessageConst.PROPERTY_POP_CK) == null) {
./client/src/main/java/org/apache/rocketmq/client/impl/MQClientAPIImpl.java:1153:                            messageExt.getProperties().put(MessageConst.PROPERTY_POP_CK,
./client/src/main/java/org/apache/rocketmq/client/impl/MQClientAPIImpl.java:1165:                            messageExt.getProperties().put(MessageConst.PROPERTY_POP_CK,
./client/src/main/java/org/apache/rocketmq/client/impl/MQClientAPIImpl.java:1182:                    MessageConst.PROPERTY_FIRST_POP_TIME, k -> String.valueOf(responseHeader.getPopTime()));
./client/src/main/java/org/apache/rocketmq/client/impl/MQClientAPIImpl.java:1216:                messageExt.getProperty(MessageConst.PROPERTY_POP_CK), messageExt.getQueueId());

~~~

#### 2. bash

~~~
cd /testbed; grep -n "PopCk\|POP_CK\|clearProperty\|deleteProperty" -r --include=*.java . | grep -v "PROPERTY_POP_CK\b" | head -80
~~~

**Result 2**

~~~
exit code 0, 0.2s
./proxy/src/main/java/org/apache/rocketmq/proxy/processor/ProducerProcessor.java:187:                MessageAccessor.clearProperty(message, MessageConst.PROPERTY_RECONSUME_TIME);
./proxy/src/main/java/org/apache/rocketmq/proxy/processor/ProducerProcessor.java:193:                MessageAccessor.clearProperty(message, MessageConst.PROPERTY_MAX_RECONSUME_TIMES);
./proxy/src/main/java/org/apache/rocketmq/proxy/service/message/LocalMessageService.java:255:                    // Value of POP_CK is used to determine whether it is a pop retry,
./proxy/src/test/java/org/apache/rocketmq/proxy/config/InitConfigTest.java:48:        System.clearProperty(RMQ_PROXY_HOME);
./proxy/src/test/java/org/apache/rocketmq/proxy/ProxyStartupTest.java:135:        System.clearProperty(RMQ_PROXY_HOME);
./proxy/src/test/java/org/apache/rocketmq/proxy/ProxyStartupTest.java:136:        System.clearProperty(MixAll.NAMESRV_ADDR_PROPERTY);
./proxy/src/test/java/org/apache/rocketmq/proxy/ProxyStartupTest.java:137:        System.clearProperty(Configuration.CONFIG_PATH_PROPERTY);
./common/src/main/java/org/apache/rocketmq/common/message/MessageConst.java:61:    public static final String PROPERTY_POP_CK_OFFSET = "POP_CK_OFFSET";
./common/src/main/java/org/apache/rocketmq/common/message/MessageConst.java:132:        STRING_HASH_SET.add(PROPERTY_POP_CK_OFFSET);
./common/src/main/java/org/apache/rocketmq/common/message/MessageExt.java:273:            clearProperty(MessageConst.PROPERTY_TRANSIENT_TOPIC_CONFIG);
./common/src/main/java/org/apache/rocketmq/common/message/MessageExt.java:301:            clearProperty(MessageConst.PROPERTY_TRANSIENT_GROUP_CONFIG);
./common/src/main/java/org/apache/rocketmq/common/message/MessageExtBrokerInner.java:62:    public void deleteProperty(String name) {
./common/src/main/java/org/apache/rocketmq/common/message/MessageExtBrokerInner.java:63:        super.clearProperty(name);
./common/src/main/java/org/apache/rocketmq/common/message/Message.java:77:    void clearProperty(final String name) {
./common/src/main/java/org/apache/rocketmq/common/message/MessageAccessor.java:24:    public static void clearProperty(final Message msg, final String name) {
./common/src/main/java/org/apache/rocketmq/common/message/MessageAccessor.java:25:        msg.clearProperty(name);
./common/src/main/java/org/apache/rocketmq/common/BrokerConfig.java:431:    public int getPopCkStayBufferTime() {
./common/src/main/java/org/apache/rocketmq/common/BrokerConfig.java:435:    public void setPopCkStayBufferTime(int popCkStayBufferTime) {
./common/src/main/java/org/apache/rocketmq/common/BrokerConfig.java:439:    public int getPopCkStayBufferTimeOut() {
./common/src/main/java/org/apache/rocketmq/common/BrokerConfig.java:443:    public void setPopCkStayBufferTimeOut(int popCkStayBufferTimeOut) {
./common/src/main/java/org/apache/rocketmq/common/BrokerConfig.java:487:    public int getPopCkMaxBufferSize() {
./common/src/main/java/org/apache/rocketmq/common/BrokerConfig.java:491:    public void setPopCkMaxBufferSize(int popCkMaxBufferSize) {
./common/src/main/java/org/apache/rocketmq/common/BrokerConfig.java:495:    public int getPopCkOffsetMaxQueueSize() {
./common/src/main/java/org/apache/rocketmq/common/BrokerConfig.java:499:    public void setPopCkOffsetMaxQueueSize(int popCkOffsetMaxQueueSize) {
./common/src/test/java/org/apache/rocketmq/common/MessageExtBrokerInnerTest.java:30:        messageExtBrokerInner.deleteProperty("KeyA");
./common/src/test/java/org/apache/rocketmq/common/MessageExtBrokerInnerTest.java:35:        messageExtBrokerInner.deleteProperty("KeyA");
./common/src/test/java/org/apache/rocketmq/common/MessageExtBrokerInnerTest.java:40:        messageExtBrokerInner.deleteProperty("KeyA");
./common/src/test/java/org/apache/rocketmq/common/MessageExtBrokerInnerTest.java:45:        messageExtBrokerInner.deleteProperty("KeyA");
./common/src/test/java/org/apache/rocketmq/common/MessageExtBrokerInnerTest.java:50:        messageExtBrokerInner.deleteProperty("KeyA");
./common/src/test/java/org/apache/rocketmq/common/MessageExtBrokerInnerTest.java:55:        messageExtBrokerInner.deleteProperty("KeyA");
./common/src/test/java/org/apache/rocketmq/common/MessageExtBrokerInnerTest.java:60:        messageExtBrokerInner.deleteProperty("KeyA");
./common/src/test/java/org/apache/rocketmq/common/MessageExtBrokerInnerTest.java:65:        messageExtBrokerInner.deleteProperty("KeyA");
./common/src/test/java/org/apache/rocketmq/common/MessageExtBrokerInnerTest.java:70:        messageExtBrokerInner.deleteProperty("KeyA");
./common/src/test/java/org/apache/rocketmq/common/MessageExtBrokerInnerTest.java:75:        messageExtBrokerInner.deleteProperty("KeyA");
./common/src/test/java/org/apache/rocketmq/common/MessageExtBrokerInnerTest.java:80:        messageExtBrokerInner.deleteProperty("KeyA");
./common/src/test/java/org/apache/rocketmq/common/MessageExtBrokerInnerTest.java:85:        messageExtBrokerInner.deleteProperty("KeyA");
./common/src/test/java/org/apache/rocketmq/common/MessageExtBrokerInnerTest.java:90:        messageExtBrokerInner.deleteProperty("KeyA");
./broker/src/main/java/org/apache/rocketmq/broker/schedule/ScheduleMessageService.java:351:        MessageAccessor.clearProperty(msgInner, MessageConst.PROPERTY_DELAY_TIME_LEVEL);
./broker/src/main/java/org/apache/rocketmq/broker/schedule/ScheduleMessageService.java:352:        MessageAccessor.clearProperty(msgInner, MessageConst.PROPERTY_TIMER_DELIVER_MS);
./broker/src/main/java/org/apache/rocketmq/broker/schedule/ScheduleMessageService.java:353:        MessageAccessor.clearProperty(msgInner, MessageConst.PROPERTY_TIMER_DELAY_SEC);
./broker/src/main/java/org/apache/rocketmq/broker/transaction/queue/TransactionalMessageUtil.java:67:        MessageAccessor.clearProperty(msgInner, MessageConst.PROPERTY_TRANSACTION_PREPARED_QUEUE_OFFSET);
./broker/src/main/java/org/apache/rocketmq/broker/transaction/queue/TransactionalMessageUtil.java:68:        MessageAccessor.clearProperty(msgInner, MessageConst.PROPERTY_REAL_QUEUE_ID);
./broker/src/main/java/org/apache/rocketmq/broker/processor/EndTransactionProcessor.java:143:                    MessageAccessor.clearProperty(msgInner, MessageConst.PROPERTY_TRANSACTION_PREPARED);
./broker/src/main/java/org/apache/rocketmq/broker/processor/EndTransactionProcessor.java:252:        MessageAccessor.clearProperty(msgInner, MessageConst.PROPERTY_REAL_TOPIC);
./broker/src/main/java/org/apache/rocketmq/broker/processor/EndTransactionProcessor.java:253:        MessageAccessor.clearProperty(msgInner, MessageConst.PROPERTY_REAL_QUEUE_ID);
./broker/src/main/java/org/apache/rocketmq/broker/processor/PopBufferMergeService.java:154:                        > brokerController.getBrokerConfig().getPopCkStayBufferTime() * 2) {
./broker/src/main/java/org/apache/rocketmq/broker/processor/PopBufferMergeService.java:241:            if (point.getReviveTime() - now < brokerController.getBrokerConfig().getPopCkStayBufferTimeOut()) {
./broker/src/main/java/org/apache/rocketmq/broker/processor/PopBufferMergeService.java:246:            if (now - point.getPopTime() > brokerController.getBrokerConfig().getPopCkStayBufferTime()) {
./broker/src/main/java/org/apache/rocketmq/broker/processor/PopBufferMergeService.java:250:            if (now - point.getPopTime() > brokerController.getBrokerConfig().getPopCkStayBufferTime() * 2L) {
./broker/src/main/java/org/apache/rocketmq/broker/processor/PopBufferMergeService.java:323:        if (eclipse > brokerController.getBrokerConfig().getPopCkStayBufferTimeOut() - 1000) {
./broker/src/main/java/org/apache/rocketmq/broker/processor/PopBufferMergeService.java:420:        return queue.get().size() < brokerController.getBrokerConfig().getPopCkOffsetMaxQueueSize();
./broker/src/main/java/org/apache/rocketmq/broker/processor/PopBufferMergeService.java:485:        if (point.getReviveTime() - now < brokerController.getBrokerConfig().getPopCkStayBufferTimeOut() + 1500) {
./broker/src/main/java/org/apache/rocketmq/broker/processor/PopBufferMergeService.java:492:        if (this.counter.get() > brokerController.getBrokerConfig().getPopCkMaxBufferSize()) {
./broker/src/main/java/org/apache/rocketmq/broker/processor/PopBufferMergeService.java:542:            if (point.getReviveTime() - now < brokerController.getBrokerConfig().getPopCkStayBufferTimeOut() + 1500) {
./broker/src/main/java/org/apache/rocketmq/broker/processor/PopBufferMergeService.java:549:            if (now - point.getPopTime() > brokerController.getBrokerConfig().getPopCkStayBufferTime() - 1500) {
./broker/src/main/java/org/apache/rocketmq/broker/util/HookUtils.java:161:                MessageAccessor.clearProperty(msg, MessageConst.PROPERTY_TIMER_DELIVER_MS);
./broker/src/main/java/org/apache/rocketmq/broker/util/HookUtils.java:164:                MessageAccessor.clearProperty(msg, MessageConst.PROPERTY_TIMER_DELAY_SEC);
./broker/src/main/java/org/apache/rocketmq/broker/util/HookUtils.java:167:                MessageAccessor.clearProperty(msg, MessageConst.PROPERTY_TIMER_DELAY_MS);
./acl/src/test/java/org/apache/rocketmq/acl/plain/PlainAccessValidatorTest.java:1010:            System.clearProperty("rocketmq.acl.plain.file");
./test/src/test/java/org/apache/rocketmq/test/offset/OffsetResetForPopIT.java:201:        TimeUnit.MILLISECONDS.sleep(brokerController1.getBrokerConfig().getPopCkStayBufferTimeOut());
./store/src/main/java/org/apache/rocketmq/store/timer/TimerMessageStore.java:1139:            MessageAccessor.clearProperty(msgInner, MessageConst.PROPERTY_REAL_TOPIC);
./store/src/main/java/org/apache/rocketmq/store/timer/TimerMessageStore.java:1140:            MessageAccessor.clearProperty(msgInner, MessageConst.PROPERTY_REAL_QUEUE_ID);
./store/src/main/java/org/apache/rocketmq/store/CommitLog.java:906:            msg.deleteProperty(MessageConst.PROPERTY_CRC32);
./store/src/test/java/org/apache/rocketmq/store/MessageExtBrokerInnerTest.java:31:        messageExtBrokerInner.deleteProperty("KeyA");
./store/src/test/java/org/apache/rocketmq/store/MessageExtBrokerInnerTest.java:36:        messageExtBrokerInner.deleteProperty("KeyA");
./store/src/test/java/org/apache/rocketmq/store/MessageExtBrokerInnerTest.java:41:        messageExtBrokerInner.deleteProperty("KeyA");
./store/src/test/java/org/apache/rocketmq/store/MessageExtBrokerInnerTest.java:46:        messageExtBrokerInner.deleteProperty("KeyA");
./store/src/test/java/org/apache/rocketmq/store/MessageExtBrokerInnerTest.java:51:        messageExtBrokerInner.deleteProperty("KeyA");
./store/src/test/java/org/apache/rocketmq/store/MessageExtBrokerInnerTest.java:56:        messageExtBrokerInner.deleteProperty("KeyA");
./store/src/test/java/org/apache/rocketmq/store/MessageExtBrokerInnerTest.java:61:        messageExtBrokerInner.deleteProperty("KeyA");
./store/src/test/java/org/apache/rocketmq/store/MessageExtBrokerInnerTest.java:66:        messageExtBrokerInner.deleteProperty("KeyA");
./store/src/test/java/org/apache/rocketmq/store/MessageExtBrokerInnerTest.java:71:        messageExtBrokerInner.deleteProperty("KeyA");
./store/src/test/java/org/apache/rocketmq/store/MessageExtBrokerInnerTest.java:76:        messageExtBrokerInner.deleteProperty("KeyA");
./store/src/test/java/org/apache/rocketmq/store/MessageExtBrokerInnerTest.java:81:        messageExtBrokerInner.deleteProperty("KeyA");
./store/src/test/java/org/apache/rocketmq/store/MessageExtBrokerInnerTest.java:86:        messageExtBrokerInner.deleteProperty("KeyA");
./store/src/test/java/org/apache/rocketmq/store/MessageExtBrokerInnerTest.java:91:        messageExtBrokerInner.deleteProperty("KeyA");
./store/src/test/java/org/apache/rocketmq/store/MessageExtBrokerInnerTest.java:96:        messageExtBrokerInner.deleteProperty("__CRC32#");
./store/src/test/java/org/apache/rocketmq/store/MessageExtBrokerInnerTest.java:101:        messageExtBrokerInner.deleteProperty("__CRC32#");
./store/src/test/java/org/apache/rocketmq/store/queue/BatchConsumeMessageTest.java:124:        MessageAccessor.clearProperty(messageExtBrokerInner, MessageConst.PROPERTY_INNER_NUM);
./store/src/test/java/org/apache/rocketmq/store/queue/QueueTestBase.java:110:            MessageAccessor.clearProperty(msg, MessageConst.PROPERTY_INNER_NUM);

~~~

#### 3. bash

~~~
cd /testbed; git diff pom.xml; cat common/src/main/java/org/apache/rocketmq/common/message/MessageExtBrokerInner.java common/src/main/java/org/apache/rocketmq/common/utils/MessageUtils.java; sed -n 1060,1225p client/src/main/java/org/apache/rocketmq/client/impl/MQClientAPIImpl.java
~~~

**Result 3**

~~~
exit code 0, 0.2s
diff --git a/pom.xml b/pom.xml
index a3f7c2270..a1169abce 100644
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
package org.apache.rocketmq.common.message;

import java.nio.ByteBuffer;

import org.apache.rocketmq.common.TopicFilterType;

import static org.apache.rocketmq.common.message.MessageDecoder.NAME_VALUE_SEPARATOR;
import static org.apache.rocketmq.common.message.MessageDecoder.PROPERTY_SEPARATOR;

public class MessageExtBrokerInner extends MessageExt {
    private static final long serialVersionUID = 7256001576878700634L;
    private String propertiesString;
    private long tagsCode;

    private ByteBuffer encodedBuff;

    private MessageVersion version = MessageVersion.MESSAGE_VERSION_V1;

    public ByteBuffer getEncodedBuff() {
        return encodedBuff;
    }

    public void setEncodedBuff(ByteBuffer encodedBuff) {
        this.encodedBuff = encodedBuff;
    }

    public static long tagsString2tagsCode(final TopicFilterType filter, final String tags) {
        if (null == tags || tags.length() == 0) { return 0; }

        return tags.hashCode();
    }

    public static long tagsString2tagsCode(final String tags) {
        return tagsString2tagsCode(null, tags);
    }

    public String getPropertiesString() {
        return propertiesString;
    }

    public void setPropertiesString(String propertiesString) {
        this.propertiesString = propertiesString;
    }


    public void deleteProperty(String name) {
        super.clearProperty(name);
        if (propertiesString != null) {
            int idx0 = 0;
            int idx1;
            int idx2;
            idx1 = propertiesString.indexOf(name, idx0);
            if (idx1 != -1) {
                // cropping may be required
                StringBuilder stringBuilder = new StringBuilder(propertiesString.length());
                while (true) {
                    int startIdx = idx0;
                    while (true) {
                        idx1 = propertiesString.indexOf(name, startIdx);
                        if (idx1 == -1) {
                            break;
                        }
                        startIdx = idx1 + name.length();
                        if (idx1 == 0 || propertiesString.charAt(idx1 - 1) == PROPERTY_SEPARATOR) {
                            if (propertiesString.length() > idx1 + name.length()
                                && propertiesString.charAt(idx1 + name.length()) == NAME_VALUE_SEPARATOR) {
                                break;
                            }
                        }
                    }
                    if (idx1 == -1) {
                        // there are no characters that need to be skipped. Append all remaining characters.
                        stringBuilder.append(propertiesString, idx0, propertiesString.length());
                        break;
                    }
                    // there are characters that need to be cropped
                    stringBuilder.append(propertiesString, idx0, idx1);
                    // move idx2 to the end of the cropped character
                    idx2 = propertiesString.indexOf(PROPERTY_SEPARATOR, idx1 + name.length() + 1);
                    // all subsequent characters will be cropped
                    if (idx2 == -1) {
                        break;
                    }
                    idx0 = idx2 + 1;
                }
                this.setPropertiesString(stringBuilder.toString());
            }
        }
    }

    public long getTagsCode() {
        return tagsCode;
    }

    public void setTagsCode(long tagsCode) {
        this.tagsCode = tagsCode;
    }

    public MessageVersion getVersion() {
        return version;
    }

    public void setVersion(MessageVersion version) {
        this.version = version;
    }

    public void removeWaitStorePropertyString() {
        if (this.getProperties().containsKey(MessageConst.PROPERTY_WAIT_STORE_MSG_OK)) {
            // There is no need to store "WAIT=true", remove it from propertiesString to save 9 bytes for each message.
            // It works for most case. In some cases msgInner.setPropertiesString invoked later and replace it.
            String waitStoreMsgOKValue = this.getProperties().remove(MessageConst.PROPERTY_WAIT_STORE_MSG_OK);
            this.setPropertiesString(MessageDecoder.messageProperties2String(this.getProperties()));
            // Reput to properties, since msgInner.isWaitStoreMsgOK() will be invoked later
            this.getProperties().put(MessageConst.PROPERTY_WAIT_STORE_MSG_OK, waitStoreMsgOKValue);
        } else {
            this.setPropertiesString(MessageDecoder.messageProperties2String(this.getProperties()));
        }
    }
}
/*
 * Licensed to the Apache Software Foundation (ASF) under one or more
 * contributor license agreements.  See the NOTICE file distr
...[2041 characters omitted]...
  PullMessageResponseHeader responseHeader =
            (PullMessageResponseHeader) response.decodeCommandCustomHeader(PullMessageResponseHeader.class);

        return new PullResultExt(pullStatus, responseHeader.getNextBeginOffset(), responseHeader.getMinOffset(),
            responseHeader.getMaxOffset(), null, responseHeader.getSuggestWhichBrokerId(), response.getBody(), responseHeader.getOffsetDelta());
    }

    private PopResult processPopResponse(final String brokerName, final RemotingCommand response, String topic,
        CommandCustomHeader requestHeader) throws MQBrokerException, RemotingCommandException {
        PopStatus popStatus = PopStatus.NO_NEW_MSG;
        List<MessageExt> msgFoundList = null;
        switch (response.getCode()) {
            case ResponseCode.SUCCESS:
                popStatus = PopStatus.FOUND;
                ByteBuffer byteBuffer = ByteBuffer.wrap(response.getBody());
                msgFoundList = MessageDecoder.decodesBatch(
                    byteBuffer,
                    clientConfig.isDecodeReadBody(),
                    clientConfig.isDecodeDecompressBody(),
                    true);
                break;
            case ResponseCode.POLLING_FULL:
                popStatus = PopStatus.POLLING_FULL;
                break;
            case ResponseCode.POLLING_TIMEOUT:
                popStatus = PopStatus.POLLING_NOT_FOUND;
                break;
            case ResponseCode.PULL_NOT_FOUND:
                popStatus = PopStatus.POLLING_NOT_FOUND;
                break;
            default:
                throw new MQBrokerException(response.getCode(), response.getRemark());
        }

        PopResult popResult = new PopResult(popStatus, msgFoundList);
        PopMessageResponseHeader responseHeader = (PopMessageResponseHeader) response.decodeCommandCustomHeader(PopMessageResponseHeader.class);
        popResult.setRestNum(responseHeader.getRestNum());
        if (popStatus != PopStatus.FOUND) {
            return popResult;
        }
        // it is a pop command if pop time greater than 0, we should set the check point info to extraInfo field
        Map<String, Long> startOffsetInfo = null;
        Map<String, List<Long>> msgOffsetInfo = null;
        Map<String, Integer> orderCountInfo = null;
        if (requestHeader instanceof PopMessageRequestHeader) {
            popResult.setInvisibleTime(responseHeader.getInvisibleTime());
            popResult.setPopTime(responseHeader.getPopTime());
            startOffsetInfo = ExtraInfoUtil.parseStartOffsetInfo(responseHeader.getStartOffsetInfo());
            msgOffsetInfo = ExtraInfoUtil.parseMsgOffsetInfo(responseHeader.getMsgOffsetInfo());
            orderCountInfo = ExtraInfoUtil.parseOrderCountInfo(responseHeader.getOrderCountInfo());
        }
        Map<String/*topicMark@queueId*/, List<Long>/*msg queueOffset*/> sortMap
            = buildQueueOffsetSortedMap(topic, msgFoundList);
        Map<String, String> map = new HashMap<>(5);
        for (MessageExt messageExt : msgFoundList) {
            if (requestHeader instanceof PopMessageRequestHeader) {
                if (startOffsetInfo == null) {
                    // we should set the check point info to extraInfo field , if the command is popMsg
                    // find pop ck offset
                    String key = messageExt.getTopic() + messageExt.getQueueId();
                    if (!map.containsKey(messageExt.getTopic() + messageExt.getQueueId())) {
                        map.put(key, ExtraInfoUtil.buildExtraInfo(messageExt.getQueueOffset(), responseHeader.getPopTime(), responseHeader.getInvisibleTime(), responseHeader.getReviveQid(),
                            messageExt.getTopic(), brokerName, messageExt.getQueueId()));

                    }
                    messageExt.getProperties().put(MessageConst.PROPERTY_POP_CK, map.get(key) + MessageConst.KEY_SEPARATOR + messageExt.getQueueOffset());
                } else {
                    if (messageExt.getProperty(MessageConst.PROPERTY_POP_CK) == null) {
                        final String queueIdKey;
                        final String queueOffsetKey;
                        final int index;
                        final Long msgQueueOffset;
                        if (MixAll.isLmq(topic) && messageExt.getReconsumeTimes() == 0 && StringUtils.isNotEmpty(
                            messageExt.getProperty(MessageConst.PROPERTY_INNER_MULTI_DISPATCH))) {
                            // process LMQ, LMQ topic has only 1 queue, which queue id is 0
                            queueIdKey = ExtraInfoUtil.getStartOffsetInfoMapKey(topic, MixAll.LMQ_QUEUE_ID);
                            queueOffsetKey = ExtraInfoUtil.getQueueOffsetMapKey(topic, MixAll.LMQ_QUEUE_ID, Long.parseLong(
                                messageExt.getProperty(MessageConst.PROPERTY_INNER_MULTI_QUEUE_OFFSET)));
                            index = sortMap.get(queueIdKey).indexOf(
                                Long.parseLong(messageExt.getProperty(MessageConst.PROPERTY_INNER_MULTI_QUEUE_OFFSET)));
                            msgQueueOffset = msgOffsetInfo.get(queueIdKey).get(index);
                            if (msgQueueOffset != Long.parseLong(
                                messageExt.getProperty(MessageConst.PROPERTY_INNER_MULTI_QUEUE_OFFSET))) {
                                log.warn("Queue offset[%d] of msg is strange, not equal to the stored in msg, %s",
                                    msgQueueOffset, messageExt);
                            }
                            messageExt.getProperties().put(MessageConst.PROPERTY_POP_CK,
                                ExtraInfoUtil.buildExtraInfo(startOffsetInfo.get(queueIdKey), responseHeader.getPopTime(), responseHeader.getInvisibleTime(),
                                    responseHeader.getReviveQid(), topic, brokerName, 0, msgQueueOffset)
                            );
                        } else {
                            queueIdKey = ExtraInfoUtil.getStartOffsetInfoMapKey(messageExt.getTopic(), messageExt.getQueueId());
                            queueOffsetKey = ExtraInfoUtil.getQueueOffsetMapKey(messageExt.getTopic(), messageExt.getQueueId(), messageExt.getQueueOffset());
                            index = sortMap.get(queueIdKey).indexOf(messageExt.getQueueOffset());
                            msgQueueOffset = msgOffsetInfo.get(queueIdKey).get(index);
                            if (msgQueueOffset != messageExt.getQueueOffset()) {
                                log.warn("Queue offset[%d] of msg is strange, not equal to the stored in msg, %s", msgQueueOffset, messageExt);
                            }
                            messageExt.getProperties().put(MessageConst.PROPERTY_POP_CK,
                                ExtraInfoUtil.buildExtraInfo(startOffsetInfo.get(queueIdKey), responseHeader.getPopTime(), responseHeader.getInvisibleTime(),
                                    responseHeader.getReviveQid(), messageExt.getTopic(), brokerName, messageExt.getQueueId(), msgQueueOffset)
                            );
                        }
                        if (((PopMessageRequestHeader) requestHeader).isOrder() && orderCountInfo != null) {
                            Integer count = orderCountInfo.get(queueOffsetKey);
                            if (count == null) {
                                count = orderCountInfo.get(queueIdKey);
                            }
                            if (count != null && count > 0) {
                                messageExt.setReconsumeTimes(count);
                            }
                        }
                    }
                }
                messageExt.getProperties().computeIfAbsent(
                    MessageConst.PROPERTY_FIRST_POP_TIME, k -> String.valueOf(responseHeader.getPopTime()));
            }
            messageExt.setBrokerName(brokerName);
            messageExt.setTopic(NamespaceUtil.withoutNamespace(topic, this.clientConfig.getNamespace()));
        }
        return popResult;
    }

    /**
     * Build queue offset sorted map
     *
     * @param topic pop consumer topic
     * @param msgFoundList popped message list
     * @return sorted map, key is topicMark@queueId, value is sorted msg queueOffset list
     */
    private static Map<String, List<Long>> buildQueueOffsetSortedMap(String topic, List<MessageExt> msgFoundList) {
        Map<String/*topicMark@queueId*/, List<Long>/*msg queueOffset*/> sortMap = new HashMap<>(16);
        for (MessageExt messageExt : msgFoundList) {
            final String key;
            if (MixAll.isLmq(topic) && messageExt.getReconsumeTimes() == 0
                && StringUtils.isNotEmpty(messageExt.getProperty(MessageConst.PROPERTY_INNER_MULTI_DISPATCH))) {
                // process LMQ, LMQ topic has only 1 queue, which queue id is 0
                key = ExtraInfoUtil.getStartOffsetInfoMapKey(
                    messageExt.getProperty(MessageConst.PROPERTY_INNER_MULTI_DISPATCH), 0);
                if (!sortMap.containsKey(key)) {
                    sortMap.put(key, new ArrayList<>(4));
                }
                sortMap.get(key).add(
                    Long.parseLong(messageExt.getProperty(MessageConst.PROPERTY_INNER_MULTI_QUEUE_OFFSET)));
                continue;
            }
            // Value of POP_CK is used to determine whether it is a pop retry,
            // cause topic could be rewritten by broker.
            key = ExtraInfoUtil.getStartOffsetInfoMapKey(messageExt.getTopic(),
                messageExt.getProperty(MessageConst.PROPERTY_POP_CK), messageExt.getQueueId());
            if (!sortMap.containsKey(key)) {
                sortMap.put(key, new ArrayList<>(4));
            }
            sortMap.get(key).add(messageExt.getQueueOffset());
        }
        return sortMap;
    }

    public MessageExt viewMessage(final String addr, final long phyoffset, final long timeoutMillis)

~~~

#### 4. bash

~~~
cd /testbed; sed -n 17,720p broker/src/main/java/org/apache/rocketmq/broker/processor/SendMessageProcessor.java
~~~

**Result 4**

~~~
exit code 0, 0.2s
package org.apache.rocketmq.broker.processor;

import io.netty.channel.ChannelHandlerContext;
import io.opentelemetry.api.common.Attributes;
import java.nio.ByteBuffer;
import java.util.Map;
import java.util.Objects;
import java.util.Optional;
import java.util.concurrent.CompletableFuture;
import org.apache.commons.lang3.StringUtils;
import org.apache.rocketmq.broker.BrokerController;
import org.apache.rocketmq.broker.metrics.BrokerMetricsManager;
import org.apache.rocketmq.broker.mqtrace.SendMessageContext;
import org.apache.rocketmq.common.AbortProcessException;
import org.apache.rocketmq.common.MQVersion;
import org.apache.rocketmq.common.MixAll;
import org.apache.rocketmq.common.TopicConfig;
import org.apache.rocketmq.common.TopicFilterType;
import org.apache.rocketmq.common.UtilAll;
import org.apache.rocketmq.common.attribute.CleanupPolicy;
import org.apache.rocketmq.common.attribute.TopicMessageType;
import org.apache.rocketmq.common.constant.PermName;
import org.apache.rocketmq.common.help.FAQUrl;
import org.apache.rocketmq.common.message.MessageAccessor;
import org.apache.rocketmq.common.message.MessageClientIDSetter;
import org.apache.rocketmq.common.message.MessageConst;
import org.apache.rocketmq.common.message.MessageDecoder;
import org.apache.rocketmq.common.message.MessageExt;
import org.apache.rocketmq.common.message.MessageExtBatch;
import org.apache.rocketmq.common.message.MessageExtBrokerInner;
import org.apache.rocketmq.common.sysflag.MessageSysFlag;
import org.apache.rocketmq.common.topic.TopicValidator;
import org.apache.rocketmq.common.utils.CleanupPolicyUtils;
import org.apache.rocketmq.common.utils.QueueTypeUtils;
import org.apache.rocketmq.remoting.exception.RemotingCommandException;
import org.apache.rocketmq.remoting.netty.NettyRequestProcessor;
import org.apache.rocketmq.remoting.protocol.RemotingCommand;
import org.apache.rocketmq.remoting.protocol.RequestCode;
import org.apache.rocketmq.remoting.protocol.ResponseCode;
import org.apache.rocketmq.remoting.protocol.header.SendMessageRequestHeader;
import org.apache.rocketmq.remoting.protocol.header.SendMessageResponseHeader;
import org.apache.rocketmq.remoting.protocol.statictopic.LogicQueueMappingItem;
import org.apache.rocketmq.remoting.protocol.statictopic.TopicQueueMappingContext;
import org.apache.rocketmq.remoting.protocol.statictopic.TopicQueueMappingDetail;
import org.apache.rocketmq.remoting.protocol.subscription.SubscriptionGroupConfig;
import org.apache.rocketmq.store.AppendMessageResult;
import org.apache.rocketmq.store.DefaultMessageStore;
import org.apache.rocketmq.store.MessageStore;
import org.apache.rocketmq.store.PutMessageResult;
import org.apache.rocketmq.store.config.BrokerRole;
import org.apache.rocketmq.store.config.StorePathConfigHelper;
import org.apache.rocketmq.store.stats.BrokerStatsManager;

import static org.apache.rocketmq.broker.metrics.BrokerMetricsConstant.LABEL_CONSUMER_GROUP;
import static org.apache.rocketmq.broker.metrics.BrokerMetricsConstant.LABEL_IS_SYSTEM;
import static org.apache.rocketmq.broker.metrics.BrokerMetricsConstant.LABEL_MESSAGE_TYPE;
import static org.apache.rocketmq.broker.metrics.BrokerMetricsConstant.LABEL_TOPIC;
import static org.apache.rocketmq.remoting.protocol.RemotingCommand.buildErrorResponse;

public class SendMessageProcessor extends AbstractSendMessageProcessor implements NettyRequestProcessor {

    public SendMessageProcessor(final BrokerController brokerController) {
        super(brokerController);
    }

    @Override
    public RemotingCommand processRequest(ChannelHandlerContext ctx,
        RemotingCommand request) throws RemotingCommandException {
        SendMessageContext sendMessageContext;
        switch (request.getCode()) {
            case RequestCode.CONSUMER_SEND_MSG_BACK:
                return this.consumerSendMsgBack(ctx, request);
            default:
                SendMessageRequestHeader requestHeader = parseRequestHeader(request);
                if (requestHeader == null) {
                    return null;
                }
                TopicQueueMappingContext mappingContext = this.brokerController.getTopicQueueMappingManager().buildTopicQueueMappingContext(requestHeader, true);
                RemotingCommand rewriteResult = this.brokerController.getTopicQueueMappingManager().rewriteRequestForStaticTopic(requestHeader, mappingContext);
                if (rewriteResult != null) {
                    return rewriteResult;
                }
                sendMessageContext = buildMsgContext(ctx, requestHeader, request);
                try {
                    this.executeSendMessageHookBefore(sendMessageContext);
                } catch (AbortProcessException e) {
                    final RemotingCommand errorResponse = RemotingCommand.createResponseCommand(e.getResponseCode(), e.getErrorMessage());
                    errorResponse.setOpaque(request.getOpaque());
                    return errorResponse;
                }

                RemotingCommand response;
                if (requestHeader.isBatch()) {
                    response = this.sendBatchMessage(ctx, request, sendMessageContext, requestHeader, mappingContext,
                        (ctx1, response1) -> executeSendMessageHookAfter(response1, ctx1));
                } else {
                    response = this.sendMessage(ctx, request, sendMessageContext, requestHeader, mappingContext,
                        (ctx12, response12) -> executeSendMessageHookAfter(response12, ctx12));
                }

                return response;
        }
    }

    @Override
    public boolean rejectRequest() {
        if (!this.brokerController.getBrokerConfig().isEnableSlaveActingMaster() && this.brokerController.getMessageStoreConfig().getBrokerRole() == BrokerRole.SLAVE) {
            return true;
        }

        if (this.brokerController.getMessageStore().isOSPageCacheBusy() || this.brokerController.getMessageStore().isTransientStorePoolDeficient())
...[20283 characters omitted]...
tsManager.StatsType.SEND_SUCCESS);
                sendMessageContext.setCommercialSendMsgNum(commercialMsgNum);
                sendMessageContext.setAccountAuthType(authType);
                sendMessageContext.setAccountOwnerParent(ownerParent);
                sendMessageContext.setAccountOwnerSelf(ownerSelf);
                sendMessageContext.setSendMsgSize(wroteSize);
                sendMessageContext.setSendMsgNum(msgNum);
            }
            return null;
        } else {
            if (hasSendMessageHook()) {
                AppendMessageResult appendMessageResult = putMessageResult.getAppendMessageResult();

                // TODO process partial failures of batch message
                int wroteSize = request.getBody().length;
                int msgNum = Math.max(appendMessageResult != null ? appendMessageResult.getMsgNum() : 1, 1);
                int commercialMsgNum = (int) Math.ceil(wroteSize / (double) commercialSizePerMsg);

                sendMessageContext.setCommercialSendStats(BrokerStatsManager.StatsType.SEND_FAILURE);
                sendMessageContext.setCommercialSendTimes(commercialMsgNum);
                sendMessageContext.setCommercialSendSize(wroteSize);
                sendMessageContext.setCommercialOwner(owner);

                sendMessageContext.setSendStat(BrokerStatsManager.StatsType.SEND_FAILURE);
                sendMessageContext.setCommercialSendMsgNum(commercialMsgNum);
                sendMessageContext.setAccountAuthType(authType);
                sendMessageContext.setAccountOwnerParent(ownerParent);
                sendMessageContext.setAccountOwnerSelf(ownerSelf);
                sendMessageContext.setSendMsgSize(wroteSize);
                sendMessageContext.setSendMsgNum(msgNum);
            }
        }
        return response;
    }

    private RemotingCommand sendBatchMessage(final ChannelHandlerContext ctx,
        final RemotingCommand request,
        final SendMessageContext sendMessageContext,
        final SendMessageRequestHeader requestHeader,
        TopicQueueMappingContext mappingContext,
        final SendMessageCallback sendMessageCallback) {
        final RemotingCommand response = preSend(ctx, request, requestHeader);
        final SendMessageResponseHeader responseHeader = (SendMessageResponseHeader) response.readCustomHeader();

        if (response.getCode() != -1) {
            return response;
        }

        int queueIdInt = requestHeader.getQueueId();
        TopicConfig topicConfig = this.brokerController.getTopicConfigManager().selectTopicConfig(requestHeader.getTopic());

        if (queueIdInt < 0) {
            queueIdInt = randomQueueId(topicConfig.getWriteQueueNums());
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

        boolean isInnerBatch = false;

        if (QueueTypeUtils.isBatchCq(Optional.of(topicConfig)) && MessageClientIDSetter.getUniqID(messageExtBatch) != null) {
            // newly introduced inner-batch message
            messageExtBatch.setSysFlag(messageExtBatch.getSysFlag() | MessageSysFlag.NEED_UNWRAP_FLAG);
            messageExtBatch.setSysFlag(messageExtBatch.getSysFlag() | MessageSysFlag.INNER_BATCH_FLAG);
            messageExtBatch.setInnerBatch(true);

            int innerNum = MessageDecoder.countInnerMsgNum(ByteBuffer.wrap(messageExtBatch.getBody()));

            MessageAccessor.putProperty(messageExtBatch, MessageConst.PROPERTY_INNER_NUM, String.valueOf(innerNum));
            messageExtBatch.setPropertiesString(MessageDecoder.messageProperties2String(messageExtBatch.getProperties()));

            // tell the producer that it's an inner-batch message response.
            responseHeader.setBatchUniqId(MessageClientIDSetter.getUniqID(messageExtBatch));

            isInnerBatch = true;
        }

        long beginTimeMillis = this.brokerController.getMessageStore().now();

        if (this.brokerController.getBrokerConfig().isAsyncSendEnable()) {
            CompletableFuture<PutMessageResult> asyncPutMessageFuture;
            if (isInnerBatch) {
                asyncPutMessageFuture = this.brokerController.getMessageStore().asyncPutMessage(messageExtBatch);
            } else {
                asyncPutMessageFuture = this.brokerController.getMessageStore().asyncPutMessages(messageExtBatch);
            }
            final int finalQueueIdInt = queueIdInt;
            asyncPutMessageFuture.thenAcceptAsync(putMessageResult -> {
                RemotingCommand responseFuture =
                    handlePutMessageResult(putMessageResult, response, request, messageExtBatch, responseHeader,
                        sendMessageContext, ctx, finalQueueIdInt, beginTimeMillis, mappingContext, BrokerMetricsManager.getMessageType(requestHeader));
                if (responseFuture != null) {
                    doResponse(ctx, request, responseFuture);
                }
                sendMessageCallback.onComplete(sendMessageContext, response);
            }, this.brokerController.getSendMessageExecutor());
            // Returns null to release the send message thread
            return null;
        } else {
            PutMessageResult putMessageResult;
            if (isInnerBatch) {
                putMessageResult = this.brokerController.getMessageStore().putMessage(messageExtBatch);
            } else {
                putMessageResult = this.brokerController.getMessageStore().putMessages(messageExtBatch);
            }
            handlePutMessageResult(putMessageResult, response, request, messageExtBatch, responseHeader,
                sendMessageContext, ctx, queueIdInt, beginTimeMillis, mappingContext, BrokerMetricsManager.getMessageType(requestHeader));
            sendMessageCallback.onComplete(sendMessageContext, response);
            return response;
        }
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
        String[] paths = storePath.trim().split(MixAll.MULTI_PATH_SPLITTER);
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

    private RemotingCommand preSend(ChannelHandlerContext ctx, RemotingCommand request,
        SendMessageRequestHeader requestHeader) {
        final RemotingCommand response = RemotingCommand.createResponseCommand(SendMessageResponseHeader.class);

        response.setOpaque(request.getOpaque());

        response.addExtField(MessageConst.PROPERTY_MSG_REGION, this.brokerController.getBrokerConfig().getRegionId());
        response.addExtField(MessageConst.PROPERTY_TRACE_SWITCH, String.valueOf(this.brokerController.getBrokerConfig().isTraceOn()));

        LOGGER.debug("Receive SendMessage request command {}", request);

        final long startTimestamp = this.brokerController.getBrokerConfig().getStartAcceptSendRequestTimeStamp();

        if (this.brokerController.getMessageStore().now() < startTimestamp) {
            response.setCode(ResponseCode.SYSTEM_ERROR);
            response.setRemark(String.format("broker unable to service, until %s", UtilAll.timeMillisToHumanString2(startTimestamp)));
            return response;
        }

        response.setCode(-1);
        super.msgCheck(ctx, requestHeader, request, response);

        return response;
    }

}

~~~

#### 5. bash

~~~
cd /testbed; sed -n 215,310p proxy/src/main/java/org/apache/rocketmq/proxy/service/message/LocalMessageService.java; sed -n 480,640p broker/src/main/java/org/apache/rocketmq/broker/processor/PopMessageProcessor.java; sed -n 85,150p broker/src/main/java/org/apache/rocketmq/broker/processor/PopReviveService.java; cat common/src/test/java/org/apache/rocketmq/common/MessageExtBrokerInnerTest.java | sed -n 17,60p
~~~

**Result 5**

~~~
exit code 0, 0.2s
        }
        return future.thenApply(r -> {
            PopStatus popStatus;
            List<MessageExt> messageExtList = new ArrayList<>();
            switch (r.getCode()) {
                case ResponseCode.SUCCESS:
                    popStatus = PopStatus.FOUND;
                    ByteBuffer byteBuffer = ByteBuffer.wrap(r.getBody());
                    messageExtList = MessageDecoder.decodesBatch(
                        byteBuffer,
                        true,
                        false,
                        true
                    );
                    break;
                case ResponseCode.POLLING_FULL:
                    popStatus = PopStatus.POLLING_FULL;
                    break;
                case ResponseCode.POLLING_TIMEOUT:
                case ResponseCode.PULL_NOT_FOUND:
                    popStatus = PopStatus.POLLING_NOT_FOUND;
                    break;
                default:
                    throw new ProxyException(ProxyExceptionCode.INTERNAL_SERVER_ERROR, r.getRemark());
            }
            PopResult popResult = new PopResult(popStatus, messageExtList);
            PopMessageResponseHeader responseHeader = (PopMessageResponseHeader) r.readCustomHeader();

            if (popStatus == PopStatus.FOUND) {
                Map<String, Long> startOffsetInfo;
                Map<String, List<Long>> msgOffsetInfo;
                Map<String, Integer> orderCountInfo;
                popResult.setInvisibleTime(responseHeader.getInvisibleTime());
                popResult.setPopTime(responseHeader.getPopTime());
                startOffsetInfo = ExtraInfoUtil.parseStartOffsetInfo(responseHeader.getStartOffsetInfo());
                msgOffsetInfo = ExtraInfoUtil.parseMsgOffsetInfo(responseHeader.getMsgOffsetInfo());
                orderCountInfo = ExtraInfoUtil.parseOrderCountInfo(responseHeader.getOrderCountInfo());
                // <topicMark@queueId, msg queueOffset>
                Map<String, List<Long>> sortMap = new HashMap<>(16);
                for (MessageExt messageExt : messageExtList) {
                    // Value of POP_CK is used to determine whether it is a pop retry,
                    // cause topic could be rewritten by broker.
                    String key = ExtraInfoUtil.getStartOffsetInfoMapKey(messageExt.getTopic(),
                        messageExt.getProperty(MessageConst.PROPERTY_POP_CK), messageExt.getQueueId());
                    if (!sortMap.containsKey(key)) {
                        sortMap.put(key, new ArrayList<>(4));
                    }
                    sortMap.get(key).add(messageExt.getQueueOffset());
                }
                Map<String, String> map = new HashMap<>(5);
                for (MessageExt messageExt : messageExtList) {
                    if (startOffsetInfo == null) {
                        // we should set the check point info to extraInfo field , if the command is popMsg
                        // find pop ck offset
                        String key = messageExt.getTopic() + messageExt.getQueueId();
                        if (!map.containsKey(messageExt.getTopic() + messageExt.getQueueId())) {
                            map.put(key, ExtraInfoUtil.buildExtraInfo(messageExt.getQueueOffset(), responseHeader.getPopTime(), responseHeader.getInvisibleTime(), responseHeader.getReviveQid(),
                                messageExt.getTopic(), messageQueue.getBrokerName(), messageExt.getQueueId()));
                        }
                        messageExt.getProperties().put(MessageConst.PROPERTY_POP_CK, map.get(key) + MessageConst.KEY_SEPARATOR + messageExt.getQueueOffset());
                    } else {
                        if (messageExt.getProperty(MessageConst.PROPERTY_POP_CK) == null) {
                            String key = ExtraInfoUtil.getStartOffsetInfoMapKey(messageExt.getTopic(), messageExt.getQueueId());
                            int index = sortMap.get(key).indexOf(messageExt.getQueueOffset());
                            Long msgQueueOffset = msgOffsetInfo.get(key).get(index);
                            if (msgQueueOffset != messageExt.getQueueOffset()) {
                                log.warn("Queue offset [{}] of msg is strange, not equal to the stored in msg, {}", msgQueueOffset, messageExt);
                            }

                            messageExt.getProperties().put(MessageConst.PROPERTY_POP_CK,
                                ExtraInfoUtil.buildExtraInfo(startOffsetInfo.get(key), responseHeader.getPopTime(), responseHeader.getInvisibleTime(),
                                    responseHeader.getReviveQid(), messageExt.getTopic(), messageQueue.getBrokerName(), messageExt.getQueueId(), msgQueueOffset)
                            );
                            if (requestHeader.isOrder() && orderCountInfo != null) {
                                Integer count = orderCountInfo.get(key);
                                if (count != null && count > 0) {
                                    messageExt.setReconsumeTimes(count);
                                }
                            }
                        }
                    }
                    messageExt.getProperties().computeIfAbsent(MessageConst.PROPERTY_FIRST_POP_TIME, k -> String.valueOf(responseHeader.getPopTime()));
                    messageExt.setBrokerName(messageExt.getBrokerName());
                    messageExt.setTopic(messageQueue.getTopic());
                }
            }
            return popResult;
        });
    }

    @Override
    public CompletableFuture<AckResult> changeInvisibleTime(ProxyContext ctx, ReceiptHandle handle, String messageId,
        ChangeInvisibleTimeRequestHeader requestHeader, long timeoutMillis) {
        SimpleChannel channel = channelManager.createChannel(ctx);
        ChannelHandlerContext channelHandlerContext = channel.getChannelHandlerContext();
        RemotingCommand command = LocalRemotingCommand.createRequest
...[6543 characters omitted]...
SSAGE.equals(result.getStatus())
                    || GetMessageStatus.OFFSET_FOUND_NULL.equals(result.getStatus())
                    || GetMessageStatus.MESSAGE_WAS_REMOVING.equals(result.getStatus())
                    || GetMessageStatus.NO_MATCHED_LOGIC_QUEUE.equals(result.getStatus()))
                    && result.getNextBeginOffset() > -1) {
                    popBufferMergeService.addCkMock(requestHeader.getConsumerGroup(), topic, queueId, finalOffset,
                        requestHeader.getInvisibleTime(), popTime, reviveQid, result.getNextBeginOffset(), brokerController.getBrokerConfig().getBrokerName());
//                this.brokerController.getConsumerOffsetManager().commitOffset(channel.remoteAddress().toString(), requestHeader.getConsumerGroup(), topic,
//                        queueId, getMessageTmpResult.getNextBeginOffset());
                }

                atomicRestNum.set(result.getMaxOffset() - result.getNextBeginOffset() + atomicRestNum.get());
                String brokerName = brokerController.getBrokerConfig().getBrokerName();
                for (SelectMappedBufferResult mapedBuffer : result.getMessageMapedList()) {
                    // We should not recode buffer when popResponseReturnActualRetryTopic is true or topic is not retry topic
                    if (brokerController.getBrokerConfig().isPopResponseReturnActualRetryTopic() || !isRetry) {
                        getMessageResult.addMessage(mapedBuffer);
                    } else {
                        List<MessageExt> messageExtList = MessageDecoder.decodesBatch(mapedBuffer.getByteBuffer(),
                            true, false, true);
                        mapedBuffer.release();
                        for (MessageExt messageExt : messageExtList) {
                            try {
                                String ckInfo = ExtraInfoUtil.buildExtraInfo(finalOffset, popTime, requestHeader.getInvisibleTime(),
                                    reviveQid, messageExt.getTopic(), brokerName, messageExt.getQueueId(), messageExt.getQueueOffset());
                                messageExt.getProperties().putIfAbsent(MessageConst.PROPERTY_POP_CK, ckInfo);

                                // Set retry message topic to origin topic and clear message store size to recode
                                messageExt.setTopic(requestHeader.getTopic());
                                messageExt.setStoreSize(0);

                                byte[] encode = MessageDecoder.encode(messageExt, false);
                                ByteBuffer buffer = ByteBuffer.wrap(encode);
                                SelectMappedBufferResult tmpResult =
                                    new SelectMappedBufferResult(mapedBuffer.getStartOffset(), buffer, encode.length, null);
                                getMessageResult.addMessage(tmpResult);
                            } catch (Exception e) {
                                POP_LOGGER.error("Exception in recode retry message buffer, topic={}", topic, e);
                            }
                        }
                    }
                }
                this.brokerController.getPopInflightMessageCounter().incrementInFlightMessageNum(
                    topic,
                    requestHeader.getConsumerGroup(),
                    queueId,
                    result.getMessageCount()
                );
                return atomicRestNum.get();
            }).whenComplete((result, throwable) -> {
                if (throwable != null) {
                    POP_LOGGER.error("Pop message error, {}", lockKey, throwable);
                }
                queueLockManager.unLock(lockKey);
            });
    }

    private long getPopOffset(String topic, String group, int queueId, int initMode, boolean init, String lockKey,
        boolean checkResetOffset) {

        long offset = this.brokerController.getConsumerOffsetManager().queryOffset(group, topic, queueId);
        if (offset < 0) {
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
        if (putMessageResult.getAppendMessageResult() == null ||
            putMessageResult.getAppendMessageResult().getStatus() != AppendMessageStatus.PUT_OK) {
            POP_LOGGER.error("reviveQueueId={}, revive error, msg is: {}", queueId, msgInner);
            return false;
        }
        this.brokerController.getPopInflightMessageCounter().decrementInFlightMessageNum(popCheckPoint);
        this.brokerController.getBrokerStatsManager().incBrokerPutNums(popCheckPoint.getTopic(), 1);
        this.brokerController.getBrokerStatsManager().incTopicPutNums(msgInner.getTopic());
        this.brokerController.getBrokerStatsManager().incTopicPutSize(msgInner.getTopic(), putMessageResult.getAppendMessageResult().getWroteBytes());
        if (brokerController.getPopMessageProcessor() != null) {
            brokerController.getPopMessageProcessor().notifyMessageArriving(
                KeyBuilder.parseNormalTopic(popCheckPoint.getTopic(), popCheckPoint.getCId()),
                popCheckPoint.getCId(),
                -1
            );
package org.apache.rocketmq.common;

import org.apache.rocketmq.common.message.MessageExtBrokerInner;
import org.junit.Test;

import static org.assertj.core.api.Assertions.assertThat;

public class MessageExtBrokerInnerTest {
    @Test
    public void testDeleteProperty() {
        MessageExtBrokerInner messageExtBrokerInner = new MessageExtBrokerInner();
        String propertiesString = "";
        messageExtBrokerInner.setPropertiesString(propertiesString);
        messageExtBrokerInner.deleteProperty("KeyA");
        assertThat(messageExtBrokerInner.getPropertiesString()).isEqualTo("");

        propertiesString = "KeyA\u0001ValueA";
        messageExtBrokerInner.setPropertiesString(propertiesString);
        messageExtBrokerInner.deleteProperty("KeyA");
        assertThat(messageExtBrokerInner.getPropertiesString()).isEqualTo("");

        propertiesString = "KeyA\u0001ValueA\u0002";
        messageExtBrokerInner.setPropertiesString(propertiesString);
        messageExtBrokerInner.deleteProperty("KeyA");
        assertThat(messageExtBrokerInner.getPropertiesString()).isEqualTo("");

        propertiesString = "KeyA\u0001ValueA\u0002KeyA\u0001ValueA";
        messageExtBrokerInner.setPropertiesString(propertiesString);
        messageExtBrokerInner.deleteProperty("KeyA");
        assertThat(messageExtBrokerInner.getPropertiesString()).isEqualTo("");

        propertiesString = "KeyA\u0001ValueA\u0002KeyA\u0001ValueA\u0002";
        messageExtBrokerInner.setPropertiesString(propertiesString);
        messageExtBrokerInner.deleteProperty("KeyA");
        assertThat(messageExtBrokerInner.getPropertiesString()).isEqualTo("");

        propertiesString = "KeyB\u0001ValueB\u0002KeyA\u0001ValueA";
        messageExtBrokerInner.setPropertiesString(propertiesString);
        messageExtBrokerInner.deleteProperty("KeyA");
        assertThat(messageExtBrokerInner.getPropertiesString()).isEqualTo("KeyB\u0001ValueB\u0002");

        propertiesString = "KeyB\u0001ValueB\u0002KeyA\u0001ValueA\u0002";
        messageExtBrokerInner.setPropertiesString(propertiesString);
        messageExtBrokerInner.deleteProperty("KeyA");

~~~

#### 6. bash

~~~
cd /testbed; ls common/src/test/java/org/apache/rocketmq/common/utils common/src/test/java/org/apache/rocketmq/common/message; cat broker/src/test/java/org/apache/rocketmq/broker/processor/SendMessageProcessorTest.java; grep -rn "MessageUtils" --include=*.java . | head -20; grep -n "decodeMessages\|encodeMessage\|string2message\|messageProperties2String\|decodeProperties" -r --include=*.java common/src/main store/src/main broker/src/main
~~~

**Result 6**

~~~
exit code 0, 0.2s
common/src/test/java/org/apache/rocketmq/common/message:
MessageClientIDSetterTest.java
MessageDecoderTest.java
MessageTest.java

common/src/test/java/org/apache/rocketmq/common/utils:
ConcurrentHashMapUtilsTest.java
IOTinyUtilsTest.java
NameServerAddressUtilsTest.java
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
package org.apache.rocketmq.broker.processor;

import io.netty.channel.Channel;
import io.netty.channel.ChannelHandlerContext;
import java.net.InetSocketAddress;
import java.time.Duration;
import java.util.ArrayList;
import java.util.List;
import java.util.Map;
import java.util.concurrent.CompletableFuture;
import java.util.concurrent.Executors;
import org.apache.rocketmq.broker.BrokerController;
import org.apache.rocketmq.common.AbortProcessException;
import org.apache.rocketmq.broker.mqtrace.ConsumeMessageContext;
import org.apache.rocketmq.broker.mqtrace.ConsumeMessageHook;
import org.apache.rocketmq.broker.mqtrace.SendMessageContext;
import org.apache.rocketmq.broker.mqtrace.SendMessageHook;
import org.apache.rocketmq.broker.subscription.SubscriptionGroupManager;
import org.apache.rocketmq.broker.topic.TopicConfigManager;
import org.apache.rocketmq.broker.transaction.TransactionalMessageService;
import org.apache.rocketmq.common.BrokerConfig;
import org.apache.rocketmq.common.TopicConfig;
import org.apache.rocketmq.common.message.MessageConst;
import org.apache.rocketmq.common.message.MessageDecoder;
import org.apache.rocketmq.common.message.MessageExt;
import org.apache.rocketmq.common.message.MessageExtBrokerInner;
import org.apache.rocketmq.common.sysflag.MessageSysFlag;
import org.apache.rocketmq.common.topic.TopicValidator;
import org.apache.rocketmq.remoting.exception.RemotingCommandException;
import org.apache.rocketmq.remoting.netty.NettyClientConfig;
import org.apache.rocketmq.remoting.netty.NettyServerConfig;
import org.apache.rocketmq.remoting.protocol.RemotingCommand;
import org.apache.rocketmq.remoting.protocol.RequestCode;
import org.apache.rocketmq.remoting.protocol.ResponseCode;
import org.apache.rocketmq.remoting.protocol.header.ConsumerSendMsgBackRequestHeader;
import org.apache.rocketmq.remoting.protocol.header.SendMessageRequestHeader;
import org.apache.rocketmq.store.AppendMessageResult;
import org.apache.rocketmq.store.AppendMessageStatus;
import org.apache.rocketmq.store.MessageStore;
import org.apache.rocketmq.store.PutMessageResult;
import org.apache.rocketmq.store.PutMessageStatus;
import org.apache.rocketmq.store.config.MessageStoreConfig;
import org.junit.Before;
import org.junit.Test;
import org.junit.runner.RunWith;
import org.mockito.Mock;
import org.mockito.Spy;
import org.mockito.junit.MockitoJUnitRunner;

import static org.assertj.core.api.Assertions.assertThat;
import static org.awaitility.Awaitility.await;
import static org.mockito.ArgumentMatchers.any;
import static org.mockito.ArgumentMatchers.anyLong;
import static org.mockito.Mockito.doAnswer;
import static org.mockito.Mockito.when;

@RunWith(MockitoJUnitRunner.class)
public class SendMessageProcessorTest {
    private SendMessageProcessor sendMessageProcessor;
    @Mock
    private ChannelHandlerContext handlerContext;
    @Mock
    private Channel channel;
    @Spy
    private BrokerController brokerController = new BrokerController(new BrokerConfig(), new NettyServerConfig(),
        new NettyClientConfig(), new MessageStoreConfig());
    @Mock
    private MessageStore messageStore;

    @Mock
    private TransactionalMessageService transactionMsgService;

    private String topic = "FooBar";
    private String group = "FooBarGroup";

    @Before
    public void init() {
        brokerController.setMessageStore(messageStore);
        TopicConfigManager topicConfigManager = new TopicConfigManager(brokerController);
        topicConfigManager.getTopicConfigTable().put(topic, new TopicConfig(topic));
        SubscriptionGroupManager subscriptionGroupManager = new SubscriptionGroupManager(brokerController);
        when(brokerController.getSubscriptionGroupManager()).thenReturn(subscriptionGroupManager);
        when(brokerController.getTopicConfigManager()).thenReturn(topicConfigManager);
        when(brokerController.getPutMessageFutureExecutor()).thenReturn(Executors.newSingleThreadExecutor());
        when(messageStore.now()).thenReturn(System.currentTimeMillis());
        when(channel.remoteAddress()).thenReturn(new InetSocketAddress(1024));
        when(handlerContext.channel()).thenReturn(channel);
        when(messageStore.lookMessageByOffset(anyLong())).thenReturn(new MessageExt());
        sendMessageProcessor = new SendMessageProcessor(brokerController);
    }

    @Test
    public void testProcessRequest() throws Exception {
        when(messageStore.asyncPutMessage(any(MessageExtBrokerInner.class))).
            thenReturn(CompletableFuture.completedFuture(new PutMessageResult(PutMessageStatus.PUT_OK, new AppendMessageResult(AppendMessageStatus.PUT_OK))));
        assertPutResult(ResponseCode.SUCCESS);
    }

    @Test
    public void testProcessRequest_WithHook() throws Exception {
        when(messageStore.asyncPutMessage(any(MessageExtBrokerInner.class))).
            thenReturn(CompletableFuture.completedFuture(new PutMessageRe
...[13888 characters omitted]...
ommon/src/main/java/org/apache/rocketmq/common/message/MessageDecoder.java:200:        String properties = messageProperties2String(messageExt.getProperties());
common/src/main/java/org/apache/rocketmq/common/message/MessageDecoder.java:319:        String properties = messageProperties2String(messageExt.getProperties());
common/src/main/java/org/apache/rocketmq/common/message/MessageDecoder.java:544:                    Map<String, String> map = string2messageProperties(propertiesString);
common/src/main/java/org/apache/rocketmq/common/message/MessageDecoder.java:547:                    Map<String, String> map = string2messageProperties(propertiesString);
common/src/main/java/org/apache/rocketmq/common/message/MessageDecoder.java:603:    public static String messageProperties2String(Map<String, String> properties) {
common/src/main/java/org/apache/rocketmq/common/message/MessageDecoder.java:636:    public static Map<String, String> string2messageProperties(final String properties) {
common/src/main/java/org/apache/rocketmq/common/message/MessageDecoder.java:661:    public static byte[] encodeMessage(Message message) {
common/src/main/java/org/apache/rocketmq/common/message/MessageDecoder.java:665:        String properties = messageProperties2String(message.getProperties());
common/src/main/java/org/apache/rocketmq/common/message/MessageDecoder.java:727:        message.setProperties(string2messageProperties(new String(propertiesBytes, CHARSET_UTF8)));
common/src/main/java/org/apache/rocketmq/common/message/MessageDecoder.java:732:    public static byte[] encodeMessages(List<Message> messages) {
common/src/main/java/org/apache/rocketmq/common/message/MessageDecoder.java:737:            byte[] tmp = encodeMessage(message);
common/src/main/java/org/apache/rocketmq/common/message/MessageDecoder.java:750:    public static List<Message> decodeMessages(ByteBuffer byteBuffer) throws Exception {
common/src/main/java/org/apache/rocketmq/common/message/MessageDecoder.java:761:        List<Message> messages = MessageDecoder.decodeMessages(ByteBuffer.wrap(messageExt.getBody()));
store/src/main/java/org/apache/rocketmq/store/MessageExtEncoder.java:196:        String batchPropStr = MessageDecoder.messageProperties2String(messageExtBatch.getProperties());
store/src/main/java/org/apache/rocketmq/store/queue/BatchConsumeQueue.java:546:            msg.setPropertiesString(MessageDecoder.messageProperties2String(msg.getProperties()));
store/src/main/java/org/apache/rocketmq/store/timer/TimerMessageStore.java:1123:        msgInner.setPropertiesString(MessageDecoder.messageProperties2String(msgExt.getProperties()));
store/src/main/java/org/apache/rocketmq/store/CommitLog.java:513:                propertiesMap = MessageDecoder.string2messageProperties(properties);
broker/src/main/java/org/apache/rocketmq/broker/metrics/BrokerMetricsManager.java:203:        Map<String, String> properties = MessageDecoder.string2messageProperties(requestHeader.getProperties());
broker/src/main/java/org/apache/rocketmq/broker/schedule/ScheduleMessageService.java:342:        msgInner.setPropertiesString(MessageDecoder.messageProperties2String(msgExt.getProperties()));
broker/src/main/java/org/apache/rocketmq/broker/transaction/queue/TransactionalMessageUtil.java:69:        msgInner.setPropertiesString(MessageDecoder.messageProperties2String(msgInner.getProperties()));
broker/src/main/java/org/apache/rocketmq/broker/transaction/queue/TransactionalMessageBridge.java:231:        msgInner.setPropertiesString(MessageDecoder.messageProperties2String(msgInner.getProperties()));
broker/src/main/java/org/apache/rocketmq/broker/transaction/queue/TransactionalMessageBridge.java:270:        msgInner.setPropertiesString(MessageDecoder.messageProperties2String(msgInner.getProperties()));
broker/src/main/java/org/apache/rocketmq/broker/transaction/queue/TransactionalMessageBridge.java:285:        msgInner.setPropertiesString(MessageDecoder.messageProperties2String(msgExt.getProperties()));
broker/src/main/java/org/apache/rocketmq/broker/transaction/queue/TransactionalMessageBridge.java:302:        msgInner.setPropertiesString(MessageDecoder.messageProperties2String(message.getProperties()));
broker/src/main/java/org/apache/rocketmq/broker/transaction/queue/DefaultTransactionalMessageCheckListener.java:69:        inner.setPropertiesString(MessageDecoder.messageProperties2String(msgExt.getProperties()));
broker/src/main/java/org/apache/rocketmq/broker/processor/AckMessageProcessor.java:270:        msgInner.setPropertiesString(MessageDecoder.messageProperties2String(msgInner.getProperties()));
broker/src/main/java/org/apache/rocketmq/broker/processor/ReplyMessageProcessor.java:145:        MessageAccessor.setProperties(msgInner, MessageDecoder.string2messageProperties(requestHeader.getProperties()));
broker/src/main/java/org/apache/rocketmq/broker/processor/ReplyMessageProcessor.java:194:                replyMessageRequestHeader.setProperties(MessageDecoder.messageProperties2String(msg.getProperties()));
broker/src/main/java/org/apache/rocketmq/broker/processor/SendMessageProcessor.java:256:        Map<String, String> oriProps = MessageDecoder.string2messageProperties(requestHeader.getProperties());
broker/src/main/java/org/apache/rocketmq/broker/processor/SendMessageProcessor.java:289:        msgInner.setPropertiesString(MessageDecoder.messageProperties2String(msgInner.getProperties()));
broker/src/main/java/org/apache/rocketmq/broker/processor/SendMessageProcessor.java:291:        // Map<String, String> oriProps = MessageDecoder.string2messageProperties(requestHeader.getProperties());
broker/src/main/java/org/apache/rocketmq/broker/processor/SendMessageProcessor.java:563:        MessageAccessor.setProperties(messageExtBatch, MessageDecoder.string2messageProperties(requestHeader.getProperties()));
broker/src/main/java/org/apache/rocketmq/broker/processor/SendMessageProcessor.java:583:            messageExtBatch.setPropertiesString(MessageDecoder.messageProperties2String(messageExtBatch.getProperties()));
broker/src/main/java/org/apache/rocketmq/broker/processor/DefaultPullMessageResultHandler.java:281:            msgInner.setPropertiesString(MessageDecoder.messageProperties2String(msgInner.getProperties()));
broker/src/main/java/org/apache/rocketmq/broker/processor/EndTransactionProcessor.java:251:        msgInner.setPropertiesString(MessageDecoder.messageProperties2String(msgExt.getProperties()));
broker/src/main/java/org/apache/rocketmq/broker/processor/AbstractSendMessageProcessor.java:219:        msgInner.setPropertiesString(MessageDecoder.messageProperties2String(msgExt.getProperties()));
broker/src/main/java/org/apache/rocketmq/broker/processor/AbstractSendMessageProcessor.java:231:        msgInner.setPropertiesString(MessageDecoder.messageProperties2String(msgExt.getProperties()));
broker/src/main/java/org/apache/rocketmq/broker/processor/AbstractSendMessageProcessor.java:372:        Map<String, String> properties = MessageDecoder.string2messageProperties(requestHeader.getProperties());
broker/src/main/java/org/apache/rocketmq/broker/processor/AbstractSendMessageProcessor.java:376:        requestHeader.setProperties(MessageDecoder.messageProperties2String(properties));
broker/src/main/java/org/apache/rocketmq/broker/processor/AbstractSendMessageProcessor.java:412:            MessageDecoder.string2messageProperties(requestHeader.getProperties()));
broker/src/main/java/org/apache/rocketmq/broker/processor/PopMessageProcessor.java:696:        msgInner.setPropertiesString(MessageDecoder.messageProperties2String(msgInner.getProperties()));
broker/src/main/java/org/apache/rocketmq/broker/processor/ChangeInvisibleTimeProcessor.java:191:        msgInner.setPropertiesString(MessageDecoder.messageProperties2String(msgInner.getProperties()));
broker/src/main/java/org/apache/rocketmq/broker/processor/ChangeInvisibleTimeProcessor.java:227:        msgInner.setPropertiesString(MessageDecoder.messageProperties2String(msgInner.getProperties()));
broker/src/main/java/org/apache/rocketmq/broker/processor/PopReviveService.java:127:        msgInner.setPropertiesString(MessageDecoder.messageProperties2String(msgInner.getProperties()));
broker/src/main/java/org/apache/rocketmq/broker/processor/AdminBrokerProcessor.java:2617:        inner.setPropertiesString(MessageDecoder.messageProperties2String(msgExt.getProperties()));
broker/src/main/java/org/apache/rocketmq/broker/processor/PopBufferMergeService.java:645:        msgInner.setPropertiesString(MessageDecoder.messageProperties2String(msgInner.getProperties()));
broker/src/main/java/org/apache/rocketmq/broker/processor/PopBufferMergeService.java:685:        msgInner.setPropertiesString(MessageDecoder.messageProperties2String(msgInner.getProperties()));
broker/src/main/java/org/apache/rocketmq/broker/processor/PopBufferMergeService.java:717:        msgInner.setPropertiesString(MessageDecoder.messageProperties2String(msgInner.getProperties()));
broker/src/main/java/org/apache/rocketmq/broker/out/BrokerOuterAPI.java:1048:        requestHeader.setProperties(MessageDecoder.messageProperties2String(msg.getProperties()));
broker/src/main/java/org/apache/rocketmq/broker/filter/ExpressionForRetryMessageFilter.java:62:                tempProperties = MessageDecoder.decodeProperties(msgBuffer);
broker/src/main/java/org/apache/rocketmq/broker/filter/ExpressionForRetryMessageFilter.java:76:            tempProperties = MessageDecoder.decodeProperties(msgBuffer);
broker/src/main/java/org/apache/rocketmq/broker/filter/ExpressionMessageFilter.java:140:            tempProperties = MessageDecoder.decodeProperties(msgBuffer);
broker/src/main/java/org/apache/rocketmq/broker/util/HookUtils.java:213:            msg.setPropertiesString(MessageDecoder.messageProperties2String(msg.getProperties()));
broker/src/main/java/org/apache/rocketmq/broker/util/HookUtils.java:231:        msg.setPropertiesString(MessageDecoder.messageProperties2String(msg.getProperties()));

~~~

#### 7. bash

~~~
cd /testbed; sed -n 225,330p broker/src/main/java/org/apache/rocketmq/broker/processor/SendMessageProcessor.java; sed -n 17,80p common/src/main/java/org/apache/rocketmq/common/utils/MessageUtils.java; cat store/src/main/java/org/apache/rocketmq/store/MessageExtEncoder.java | sed -n 185,300p
~~~

**Result 7**

~~~
exit code 0, 0.2s
        msg.setSysFlag(sysFlag);
        return true;
    }

    public RemotingCommand sendMessage(final ChannelHandlerContext ctx,
        final RemotingCommand request,
        final SendMessageContext sendMessageContext,
        final SendMessageRequestHeader requestHeader,
        final TopicQueueMappingContext mappingContext,
        final SendMessageCallback sendMessageCallback) throws RemotingCommandException {

        final RemotingCommand response = preSend(ctx, request, requestHeader);
        if (response.getCode() != -1) {
            return response;
        }

        final SendMessageResponseHeader responseHeader = (SendMessageResponseHeader) response.readCustomHeader();

        final byte[] body = request.getBody();

        int queueIdInt = requestHeader.getQueueId();
        TopicConfig topicConfig = this.brokerController.getTopicConfigManager().selectTopicConfig(requestHeader.getTopic());

        if (queueIdInt < 0) {
            queueIdInt = randomQueueId(topicConfig.getWriteQueueNums());
        }

        MessageExtBrokerInner msgInner = new MessageExtBrokerInner();
        msgInner.setTopic(requestHeader.getTopic());
        msgInner.setQueueId(queueIdInt);

        Map<String, String> oriProps = MessageDecoder.string2messageProperties(requestHeader.getProperties());
        if (!handleRetryAndDLQ(requestHeader, response, request, msgInner, topicConfig, oriProps)) {
            return response;
        }

        msgInner.setBody(body);
        msgInner.setFlag(requestHeader.getFlag());

        String uniqKey = oriProps.get(MessageConst.PROPERTY_UNIQ_CLIENT_MESSAGE_ID_KEYIDX);
        if (uniqKey == null || uniqKey.length() <= 0) {
            uniqKey = MessageClientIDSetter.createUniqID();
            oriProps.put(MessageConst.PROPERTY_UNIQ_CLIENT_MESSAGE_ID_KEYIDX, uniqKey);
        }

        MessageAccessor.setProperties(msgInner, oriProps);

        CleanupPolicy cleanupPolicy = CleanupPolicyUtils.getDeletePolicy(Optional.of(topicConfig));
        if (Objects.equals(cleanupPolicy, CleanupPolicy.COMPACTION)) {
            if (StringUtils.isBlank(msgInner.getKeys())) {
                response.setCode(ResponseCode.MESSAGE_ILLEGAL);
                response.setRemark("Required message key is missing");
                return response;
            }
        }

        msgInner.setTagsCode(MessageExtBrokerInner.tagsString2tagsCode(topicConfig.getTopicFilterType(), msgInner.getTags()));
        msgInner.setBornTimestamp(requestHeader.getBornTimestamp());
        msgInner.setBornHost(ctx.channel().remoteAddress());
        msgInner.setStoreHost(this.getStoreHost());
        msgInner.setReconsumeTimes(requestHeader.getReconsumeTimes() == null ? 0 : requestHeader.getReconsumeTimes());
        String clusterName = this.brokerController.getBrokerConfig().getBrokerClusterName();
        MessageAccessor.putProperty(msgInner, MessageConst.PROPERTY_CLUSTER, clusterName);

        msgInner.setPropertiesString(MessageDecoder.messageProperties2String(msgInner.getProperties()));

        // Map<String, String> oriProps = MessageDecoder.string2messageProperties(requestHeader.getProperties());
        String traFlag = oriProps.get(MessageConst.PROPERTY_TRANSACTION_PREPARED);
        boolean sendTransactionPrepareMessage = false;
        if (Boolean.parseBoolean(traFlag)
            && !(msgInner.getReconsumeTimes() > 0 && msgInner.getDelayTimeLevel() > 0)) { //For client under version 4.6.1
            if (this.brokerController.getBrokerConfig().isRejectTransactionMessage()) {
                response.setCode(ResponseCode.NO_PERMISSION);
                response.setRemark(
                    "the broker[" + this.brokerController.getBrokerConfig().getBrokerIP1()
                        + "] sending transaction message is forbidden");
                return response;
            }
            sendTransactionPrepareMessage = true;
        }

        long beginTimeMillis = this.brokerController.getMessageStore().now();

        if (brokerController.getBrokerConfig().isAsyncSendEnable()) {
            CompletableFuture<PutMessageResult> asyncPutMessageFuture;
            if (sendTransactionPrepareMessage) {
                asyncPutMessageFuture = this.brokerController.getTransactionalMessageService().asyncPrepareMessage(msgInner);
            } else {
                asyncPutMessageFuture = this.brokerController.getMessageStore().asyncPutMessage(msgInner);
            }

            final int finalQueueIdInt = queueIdInt;
            final MessageExtBrokerInner finalMsgInner = msgInner;
            asyncPutMessageFuture.thenAcceptAsync(putMessageResult -> {
                RemotingCommand responseFuture =
                    handlePutMessageResult(putMessageResult, response, request, finalMsgInner, responseHeader, sendMessageContext,
                        ctx, finalQueueIdInt, beginTimeMillis, mappingContext, BrokerMetricsManager.getMessageType(requestHeader));
                if (responseFuture != null) {
                    doResponse(ctx, request, responseFuture);
                }
                sendMessageCallback.onComplete(sendMessageContext, response);
            }, this.brokerController.getPutMessageFutureExecutor());
            // Returns null to release the send message thread
            return null;
        } else {
            PutMessageResult putMessageResult = null;
package org.apache.rocketmq.common.utils;

import java.nio.charset.StandardCharsets;
import java.util.Collection;
import java.util.HashSet;
import java.util.Set;

import com.google.common.hash.Hashing;
import org.apache.rocketmq.common.message.MessageConst;
import org.apache.rocketmq.common.message.MessageExt;

public class MessageUtils {

    public static int getShardingKeyIndex(String shardingKey, int indexSize) {
        return Math.abs(Hashing.murmur3_32().hashBytes(shardingKey.getBytes(StandardCharsets.UTF_8)).asInt() % indexSize);
    }

    public static int getShardingKeyIndexByMsg(MessageExt msg, int indexSize) {
        String shardingKey = msg.getProperty(MessageConst.PROPERTY_SHARDING_KEY);
        if (shardingKey == null) {
            shardingKey = "";
        }

        return getShardingKeyIndex(shardingKey, indexSize);
    }

    public static Set<Integer> getShardingKeyIndexes(Collection<MessageExt> msgs, int indexSize) {
        Set<Integer> indexSet = new HashSet<>(indexSize);
        for (MessageExt msg : msgs) {
            indexSet.add(getShardingKeyIndexByMsg(msg, indexSize));
        }
        return indexSet;
    }
}
        this.byteBuf.clear();

        ByteBuffer messagesByteBuff = messageExtBatch.wrap();

        int totalLength = messagesByteBuff.limit();
        if (totalLength > this.maxMessageBodySize) {
            CommitLog.log.warn("message body size exceeded, msg body size: " + totalLength + ", maxMessageSize: " + this.maxMessageBodySize);
            throw new RuntimeException("message body size exceeded");
        }

        // properties from MessageExtBatch
        String batchPropStr = MessageDecoder.messageProperties2String(messageExtBatch.getProperties());
        final byte[] batchPropData = batchPropStr.getBytes(MessageDecoder.CHARSET_UTF8);
        int batchPropDataLen = batchPropData.length;
        if (batchPropDataLen > Short.MAX_VALUE) {
            CommitLog.log.warn("Properties size of messageExtBatch exceeded, properties size: {}, maxSize: {}.", batchPropDataLen, Short.MAX_VALUE);
            throw new RuntimeException("Properties size of messageExtBatch exceeded!");
        }
        final short batchPropLen = (short) batchPropDataLen;

        int batchSize = 0;
        while (messagesByteBuff.hasRemaining()) {
            batchSize++;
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
            boolean needAppendLastPropertySeparator = propertiesLen > 0 && batchPropLen > 0
                && messagesByteBuff.get(messagesByteBuff.position() - 1) != MessageDecoder.PROPERTY_SEPARATOR;

            final byte[] topicData = messageExtBatch.getTopic().getBytes(MessageDecoder.CHARSET_UTF8);

            final int topicLength = topicData.length;
            int totalPropLen = needAppendLastPropertySeparator ?
                propertiesLen + batchPropLen + 1 : propertiesLen + batchPropLen;

            // properties need to add crc32
            totalPropLen += crc32ReservedLength;
            final int msgLen = calMsgLength(
                messageExtBatch.getVersion(), messageExtBatch.getSysFlag(), bodyLen, topicLength, totalPropLen);

            // 1 TOTALSIZE
            this.byteBuf.writeInt(msgLen);
            // 2 MAGICCODE
            this.byteBuf.writeInt(messageExtBatch.getVersion().getMagicCode());
            // 3 BODYCRC
            this.byteBuf.writeInt(bodyCrc);
            // 4 QUEUEID
            this.byteBuf.writeInt(messageExtBatch.getQueueId());
            // 5 FLAG
            this.byteBuf.writeInt(flag);
            // 6 QUEUEOFFSET
            this.byteBuf.writeLong(0);
            // 7 PHYSICALOFFSET
            this.byteBuf.writeLong(0);
            // 8 SYSFLAG
            this.byteBuf.writeInt(messageExtBatch.getSysFlag());
            // 9 BORNTIMESTAMP
            this.byteBuf.writeLong(messageExtBatch.getBornTimestamp());

            // 10 BORNHOST
            ByteBuffer bornHostBytes = messageExtBatch.getBornHostBytes();
            this.byteBuf.writeBytes(bornHostBytes.array());

            // 11 STORETIMESTAMP
            this.byteBuf.writeLong(messageExtBatch.getStoreTimestamp());

            // 12 STOREHOSTADDRESS
            ByteBuffer storeHostBytes = messageExtBatch.getStoreHostBytes();
            this.byteBuf.writeBytes(storeHostBytes.array());

            // 13 RECONSUMETIMES
            this.byteBuf.writeInt(messageExtBatch.getReconsumeTimes());
            // 14 Prepared Transaction Offset, batch does not support transaction
            this.byteBuf.writeLong(0);
            // 15 BODY
            this.byteBuf.writeInt(bodyLen);
            if (bodyLen > 0)
                this.byteBuf.writeBytes(messagesByteBuff.array(), bodyPos, bodyLen);

            // 16 TOPIC
            if (MessageVersion.MESSAGE_VERSION_V2.equals(messageExtBatch.getVersion())) {
                this.byteBuf.writeShort((short) topicLength);
            } else {
                this.byteBuf.writeByte((byte) topicLength);
            }
            this.byteBuf.writeBytes(topicData);

            // 17 PROPERTIES
            this.byteBuf.writeShort((short) totalPropLen);
            if (propertiesLen > 0) {
                this.byteBuf.writeBytes(messagesByteBuff.array(), propertiesPos, propertiesLen);
            }
            if (batchPropLen > 0) {
                if (needAppendLastPropertySeparator) {
                    this.byteBuf.writeByte((byte) MessageDecoder.PROPERTY_SEPARATOR);
                }
                this.byteBuf.writeBytes(batchPropData, 0, batchPropLen);
            }
            this.byteBuf.writerIndex(this.byteBuf.writerIndex() + crc32ReservedLength);
        }
        putMessageContext.setBatchSize(batchSize);
        putMessageContext.setPhyPos(new long[batchSize]);

~~~

#### 8. bash

~~~
cd /testbed; sed -n 595,790p common/src/main/java/org/apache/rocketmq/common/message/MessageDecoder.java; grep -n "deleteProperty" -B8 -A8 store/src/main/java/org/apache/rocketmq/store/CommitLog.java
~~~

**Result 8**

~~~
exit code 0, 0.2s
                msgExts.add(msgExt);
            } else {
                break;
            }
        }
        return msgExts;
    }

    public static String messageProperties2String(Map<String, String> properties) {
        if (properties == null) {
            return "";
        }
        int len = 0;
        for (final Map.Entry<String, String> entry : properties.entrySet()) {
            final String name = entry.getKey();
            final String value = entry.getValue();
            if (value == null) {
                continue;
            }
            if (name != null) {
                len += name.length();
            }
            len += value.length();
            len += 2; // separator
        }
        StringBuilder sb = new StringBuilder(len);
        for (final Map.Entry<String, String> entry : properties.entrySet()) {
            final String name = entry.getKey();
            final String value = entry.getValue();

            if (value == null) {
                continue;
            }
            sb.append(name);
            sb.append(NAME_VALUE_SEPARATOR);
            sb.append(value);
            sb.append(PROPERTY_SEPARATOR);
        }
        return sb.toString();
    }

    public static Map<String, String> string2messageProperties(final String properties) {
        Map<String, String> map = new HashMap<>(128);
        if (properties != null) {
            int len = properties.length();
            int index = 0;
            while (index < len) {
                int newIndex = properties.indexOf(PROPERTY_SEPARATOR, index);
                if (newIndex < 0) {
                    newIndex = len;
                }
                if (newIndex - index >= 3) {
                    int kvSepIndex = properties.indexOf(NAME_VALUE_SEPARATOR, index);
                    if (kvSepIndex > index && kvSepIndex < newIndex - 1) {
                        String k = properties.substring(index, kvSepIndex);
                        String v = properties.substring(kvSepIndex + 1, newIndex);
                        map.put(k, v);
                    }
                }
                index = newIndex + 1;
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
        byteBuffer.putInt(0);

        // 3 BODYCRC
        byteBuffer.putInt(0);

        // 4 FLAG
        int flag = message.getFlag();
        byteBuffer.putInt(flag);

        // 5 BODY
        byteBuffer.putInt(bodyLen);
        byteBuffer.put(body);

        // 6 properties
        byteBuffer.putShort(propertiesLength);
        byteBuffer.put(propertiesBytes);

        return byteBuffer.array();
    }

    public static Message decodeMessage(ByteBuffer byteBuffer) throws Exception {
        Message message = new Message();

        // 1 TOTALSIZE
        byteBuffer.getInt();

        // 2 MAGICCODE
        byteBuffer.getInt();

        // 3 BODYCRC
        byteBuffer.getInt();

        // 4 FLAG
        int flag = byteBuffer.getInt();
        message.setFlag(flag);

        // 5 BODY
        int bodyLen = byteBuffer.getInt();
        byte[] body = new byte[bodyLen];
        byteBuffer.get(body);
        message.setBody(body);

        // 6 properties
        short propertiesLen = byteBuffer.getShort();
        byte[] propertiesBytes = new byte[propertiesLen];
        byteBuffer.get(propertiesBytes);
        message.setProperties(string2messageProperties(new String(propertiesBytes, CHARSET_UTF8)));

        return message;
    }

    public static byte[] encodeMessages(List<Message> messages) {
        //TO DO refactor, accumulate in one buffer, avoid copies
        List<byte[]> encodedMessages = new ArrayList<>(messages.size());
        int allSize = 0;
        for (Message message : messages) {
            byte[] tmp = encodeMessage(message);
            encodedMessages.add(tmp);
            allSize += tmp.length;
        }
        byte[] allBytes = new byte[allSize];
        int pos = 0;
        for (byte[] bytes : encodedMessages) {
            System.arraycopy(bytes, 0, allBytes, pos, bytes.length);
            pos += bytes.length;
        }
        return allBytes;
    }

    public static List<Message> decodeMessages(ByteBuffer byteBuffer) throws Exception {
        //TO DO add a callback for processing,  avoid creating lists
        List<Message> msgs = new ArrayList<>();
        while (byteBuffer.hasRemaining()) {
            Message msg = decodeMessage(byteBuffer);
            msgs.add(msg);
        }
        return msgs;
    }

    public static void decodeMessage(MessageExt messageExt, List<MessageExt> list) throws Exception {
        List<Message> messages = MessageDecoder.decodeMessages(ByteBuffer.wrap(messageExt.getBody()));
        for (int i = 0; i < messages.size(); i++) {
            Message message = messages.get(i);
            MessageClientExt messageClientExt = new MessageClientExt();
            messageClientExt.setTopic(messageExt.getTopic());
            messageClientExt.setQueueOffset(messageExt.getQueueOffset() + i);
            messageClientExt.setQueueId(messageExt.getQueueId());
            messageClientExt.setFlag(message.getFlag());
            MessageAccessor.setProperties(messageClientExt, message.getProperties());
            messageClientExt.setBody(message.getBody());
            messageClientExt.setStoreHost(messageExt.getStoreHost());
            messageClientExt.setBornHost(messageExt.getBornHost());
            messageClientExt.setBornTimestamp(messageExt.getBornTimestamp());
            messageClientExt.setStoreTimestamp(messageExt.getStoreTimestamp());
            messageClientExt.setSysFlag(messageExt.getSysFlag());
            messageClientExt.setCommitLogOffset(messageExt.getCommitLogOffset());
            messageClientExt.setWaitStoreMsgOK(messageExt.isWaitStoreMsgOK());
            list.add(messageClientExt);
        }
    }

    public static int countInnerMsgNum(ByteBuffer buffer) {
        int count = 0;
        while (buffer.hasRemaining()) {
            count++;
            int currPos = buffer.position();
            int size = buffer.getInt();
            buffer.position(currPos + size);
        }
        return count;
898-        // Set the storage time
899-        if (!defaultMessageStore.getMessageStoreConfig().isDuplicationEnable()) {
900-            msg.setStoreTimestamp(System.currentTimeMillis());
901-        }
902-        // Set the message body CRC (consider the most appropriate setting on the client)
903-        msg.setBodyCRC(UtilAll.crc32(msg.getBody()));
904-        if (enabledAppendPropCRC) {
905-            // delete crc32 properties if exist
906:            msg.deleteProperty(MessageConst.PROPERTY_CRC32);
907-        }
908-        // Back to Results
909-        AppendMessageResult result = null;
910-
911-        StoreStatsService storeStatsService = this.defaultMessageStore.getStoreStatsService();
912-
913-        String topic = msg.getTopic();
914-        msg.setVersion(MessageVersion.MESSAGE_VERSION_V1);

~~~

#### 9. bash

~~~
cd /testbed; sed -n 105,420p broker/src/test/java/org/apache/rocketmq/broker/processor/SendMessageProcessorTest.java
~~~

**Result 9**

~~~
exit code 0, 0.2s
        sendMessageProcessor = new SendMessageProcessor(brokerController);
    }

    @Test
    public void testProcessRequest() throws Exception {
        when(messageStore.asyncPutMessage(any(MessageExtBrokerInner.class))).
            thenReturn(CompletableFuture.completedFuture(new PutMessageResult(PutMessageStatus.PUT_OK, new AppendMessageResult(AppendMessageStatus.PUT_OK))));
        assertPutResult(ResponseCode.SUCCESS);
    }

    @Test
    public void testProcessRequest_WithHook() throws Exception {
        when(messageStore.asyncPutMessage(any(MessageExtBrokerInner.class))).
            thenReturn(CompletableFuture.completedFuture(new PutMessageResult(PutMessageStatus.PUT_OK, new AppendMessageResult(AppendMessageStatus.PUT_OK))));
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
        assertThat(sendMessageContext[0]).isNotNull();
        assertThat(sendMessageContext[0].getTopic()).isEqualTo(topic);
        assertThat(sendMessageContext[0].getProducerGroup()).isEqualTo(group);
    }

    @Test
    public void testProcessRequest_FlushTimeOut() throws Exception {
        when(messageStore.asyncPutMessage(any(MessageExtBrokerInner.class))).
            thenReturn(CompletableFuture.completedFuture(new PutMessageResult(PutMessageStatus.FLUSH_DISK_TIMEOUT, new AppendMessageResult(AppendMessageStatus.UNKNOWN_ERROR))));
        assertPutResult(ResponseCode.FLUSH_DISK_TIMEOUT);
    }

    @Test
    public void testProcessRequest_MessageIllegal() throws Exception {
        when(messageStore.asyncPutMessage(any(MessageExtBrokerInner.class))).
            thenReturn(CompletableFuture.completedFuture(new PutMessageResult(PutMessageStatus.MESSAGE_ILLEGAL, new AppendMessageResult(AppendMessageStatus.UNKNOWN_ERROR))));
        assertPutResult(ResponseCode.MESSAGE_ILLEGAL);
    }

    @Test
    public void testProcessRequest_CreateMappedFileFailed() throws Exception {
        when(messageStore.asyncPutMessage(any(MessageExtBrokerInner.class))).
            thenReturn(CompletableFuture.completedFuture(new PutMessageResult(PutMessageStatus.CREATE_MAPPED_FILE_FAILED, new AppendMessageResult(AppendMessageStatus.UNKNOWN_ERROR))));
        assertPutResult(ResponseCode.SYSTEM_ERROR);
    }

    @Test
    public void testProcessRequest_FlushSlaveTimeout() throws Exception {
        when(messageStore.asyncPutMessage(any(MessageExtBrokerInner.class))).
            thenReturn(CompletableFuture.completedFuture(new PutMessageResult(PutMessageStatus.FLUSH_SLAVE_TIMEOUT, new AppendMessageResult(AppendMessageStatus.UNKNOWN_ERROR))));
        assertPutResult(ResponseCode.FLUSH_SLAVE_TIMEOUT);
    }

    @Test
    public void testProcessRequest_PageCacheBusy() throws Exception {
        when(messageStore.asyncPutMessage(any(MessageExtBrokerInner.class))).
            thenReturn(CompletableFuture.completedFuture(new PutMessageResult(PutMessageStatus.OS_PAGE_CACHE_BUSY, new AppendMessageResult(AppendMessageStatus.UNKNOWN_ERROR))));
        assertPutResult(ResponseCode.SYSTEM_ERROR);
    }

    @Test
    public void testProcessRequest_PropertiesTooLong() throws Exception {
        when(messageStore.asyncPutMessage(any(MessageExtBrokerInner.class))).
            thenReturn(CompletableFuture.completedFuture(new PutMessageResult(PutMessageStatus.PROPERTIES_SIZE_EXCEEDED, new AppendMessageResult(AppendMessageStatus.UNKNOWN_ERROR))));
        assertPutResult(ResponseCode.MESSAGE_ILLEGAL);
    }

    @Test
    public void testProcessRequest_ServiceNotAvailable() throws Exception {
        when(messageStore.asyncPutMessage(any(MessageExtBrokerInner.class))).
            thenReturn(CompletableFuture.completedFuture(new PutMessageResult(PutMessageStatus.SERVICE_NOT_AVAILABLE, new AppendMessageResult(AppendMessageStatus.UNKNOWN_ERROR))));
        assertPutResult(ResponseCode.SERVICE_NOT_AVAILABLE);
    }

    @Test
    public void testProcessRequest_SlaveNotAvailable() throws Exception {
        when(messageStore.asyncPutMessage(any(MessageExtBrokerInner.class))).
            thenReturn(CompletableFuture.completedFuture(new PutMessageResult(PutMessageStatus.SLAVE_NOT_AVAILABLE, new AppendMessageResult(AppendMessageStatus.UNKNOWN_ERROR))));
        assertPutResult(ResponseCode.SLAVE_NOT_AVAILABLE);
    }

    @Test
    public void testProcessRequest_WithMsgBack() throws Exception {
        when(messageStore.putMessage(any(MessageExtBrokerInner.class))).
            thenReturn(new PutMessageResult(PutMessageStatus.PUT_OK, new AppendMessageResult(AppendMessageStatus.PUT_OK)));
        final RemotingCommand request = createSendMsgBackCommand(RequestCode.CONSUMER_SEND_MSG_BACK);

        sendMessageProcessor = new SendMessageProcessor(brokerController);
        final RemotingCommand response = sendMessageProcessor.processRequest(handlerContext, request);
        assertThat(response).isNotNull();
        assertThat(response.getCode()).isEqualTo(ResponseCode.SUCCESS);
    }

    @Test
    public void testProcessRequest_Transaction() throws RemotingCommandException {
        brokerController.setTransactionalMessageService(transactionMsgService);
        when(brokerController.getTransactionalMessageService().asyncPrepareMessage(any(MessageExtBrokerInner.class)))
            .thenReturn(CompletableFuture.completedFuture(new PutMessageResult(PutMessageStatus.PUT_OK, new AppendMessageResult(AppendMessageStatus.PUT_OK))));
        RemotingCommand request = createSendTransactionMsgCommand(RequestCode.SEND_MESSAGE);
        final RemotingCommand[] response = new RemotingCommand[1];
        doAnswer(invocation -> {
            response[0] = invocation.getArgument(0);
            return null;
        }).when(channel).writeAndFlush(any(Object.class));
        await().atMost(Duration.ofSeconds(10)).until(() -> {
            RemotingCommand responseToReturn = sendMessageProcessor.processRequest(handlerContext, request);
            if (responseToReturn != null) {
                assertThat(response[0]).isNull();
                response[0] = responseToReturn;
            }

            if (response[0] == null) {
                return false;
            }
            assertThat(response[0].getCode()).isEqualTo(ResponseCode.SUCCESS);
            assertThat(response[0].getOpaque()).isEqualTo(request.getOpaque());
            return true;
        });
    }

    @Test
    public void testProcessRequest_WithAbortProcessSendMessageBeforeHook() throws Exception {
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
                throw new AbortProcessException(ResponseCode.FLOW_CONTROL, "flow control test");
            }

            @Override
            public void sendMessageAfter(SendMessageContext context) {

            }
        };
        sendMessageHookList.add(sendMessageHook);
        sendMessageProcessor.registerSendMessageHook(sendMessageHookList);
        assertPutResult(ResponseCode.FLOW_CONTROL);
        assertThat(sendMessageContext[0]).isNotNull();
        assertThat(sendMessageContext[0].getTopic()).isEqualTo(topic);
        assertThat(sendMessageContext[0].getProducerGroup()).isEqualTo(group);
    }

    @Test
    public void testProcessRequest_WithMsgBackWithConsumeMessageAfterHook() throws Exception {
        when(messageStore.putMessage(any(MessageExtBrokerInner.class))).
            thenReturn(new PutMessageResult(PutMessageStatus.PUT_OK, new AppendMessageResult(AppendMessageStatus.PUT_OK)));
        final RemotingCommand request = createSendMsgBackCommand(RequestCode.CONSUMER_SEND_MSG_BACK);

        sendMessageProcessor = new SendMessageProcessor(brokerController);
        List<ConsumeMessageHook> consumeMessageHookList = new ArrayList<>();
        final ConsumeMessageContext[] messageContext = new ConsumeMessageContext[1];
        ConsumeMessageHook consumeMessageHook = new ConsumeMessageHook() {
            @Override
            public String hookName() {
                return "TestHook";
            }

            @Override
            public void consumeMessageBefore(ConsumeMessageContext context) {

            }

            @Override
            public void consumeMessageAfter(ConsumeMessageContext context) {
                messageContext[0] = context;
                throw new AbortProcessException(ResponseCode.FLOW_CONTROL, "flow control test");
            }
        };
        consumeMessageHookList.add(consumeMessageHook);
        sendMessageProcessor.registerConsumeMessageHook(consumeMessageHookList);
        final RemotingCommand response = sendMessageProcessor.processRequest(handlerContext, request);
        assertThat(response).isNotNull();
        assertThat(response.getCode()).isEqualTo(ResponseCode.SUCCESS);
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
        requestHeader.setDefaultTopic(TopicValidator.AUTO_CREATE_TOPIC_KEY_TOPIC);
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

    /**
     * We will explain the logic of this method so you can get a better feeling of how to use it: This method assumes
     * that if responseToReturn is not null, then there would be an error, which means the writeAndFlush are never
     * reached. If responseToReturn is null, means everything ok, so writeAndFlush should record the actual response.
     *
     * @param responseCode
     * @throws RemotingCommandException
     */
    private void assertPutResult(int responseCode) throws RemotingCommandException {
        final RemotingCommand request = createSendMsgCommand(RequestCode.SEND_MESSAGE);
        final RemotingCommand[] response = new RemotingCommand[1];
        doAnswer(invocation -> {
            response[0] = invocation.getArgument(0);
            return null;
        }).when(channel).writeAndFlush(any(Object.class));
        await().atMost(Duration.ofSeconds(10)).until(() -> {
            RemotingCommand responseToReturn = sendMessageProcessor.processRequest(handlerContext, request);
            if (responseToReturn != null) {
                assertThat(response[0]).isNull();
                response[0] = responseToReturn;
            }

            if (response[0] == null) {
                return false;
            }
            assertThat(response[0].getCode()).isEqualTo(responseCode);
            assertThat(response[0].getOpaque()).isEqualTo(request.getOpaque());
            return true;
        });
    }
}

~~~

#### 10. bash

~~~
cd /testbed; sed -n 355,470p broker/src/main/java/org/apache/rocketmq/broker/processor/AbstractSendMessageProcessor.java; sed -n 595,625p broker/src/main/java/org/apache/rocketmq/broker/processor/AbstractSendMessageProcessor.java; ls test/src/test/java/org/apache/rocketmq/test/client/consumer/pop/; grep -rn "deleteProperty" --include=*.java . | cut -d: -f1 | sort | uniq -c; grep -n "PROPERTY_POP_CK\|clearReserved" -r docs | head
~~~

**Result 10**

~~~
exit code 0, 0.3s
        SendMessageContext sendMessageContext;
        sendMessageContext = new SendMessageContext();
        sendMessageContext.setNamespace(namespace);
        sendMessageContext.setProducerGroup(requestHeader.getProducerGroup());
        sendMessageContext.setTopic(requestHeader.getTopic());
        sendMessageContext.setBodyLength(request.getBody().length);
        sendMessageContext.setMsgProps(requestHeader.getProperties());
        sendMessageContext.setBornHost(RemotingHelper.parseChannelRemoteAddr(ctx.channel()));
        sendMessageContext.setBrokerAddr(this.brokerController.getBrokerAddr());
        sendMessageContext.setQueueId(requestHeader.getQueueId());
        sendMessageContext.setBrokerRegionId(this.brokerController.getBrokerConfig().getRegionId());
        sendMessageContext.setBornTimeStamp(requestHeader.getBornTimestamp());
        sendMessageContext.setRequestTimeStamp(System.currentTimeMillis());

        String owner = request.getExtFields().get(BrokerStatsManager.COMMERCIAL_OWNER);
        sendMessageContext.setCommercialOwner(owner);

        Map<String, String> properties = MessageDecoder.string2messageProperties(requestHeader.getProperties());
        String uniqueKey = properties.get(MessageConst.PROPERTY_UNIQ_CLIENT_MESSAGE_ID_KEYIDX);
        properties.put(MessageConst.PROPERTY_MSG_REGION, this.brokerController.getBrokerConfig().getRegionId());
        properties.put(MessageConst.PROPERTY_TRACE_SWITCH, String.valueOf(this.brokerController.getBrokerConfig().isTraceOn()));
        requestHeader.setProperties(MessageDecoder.messageProperties2String(properties));

        if (uniqueKey == null) {
            uniqueKey = "";
        }
        sendMessageContext.setMsgUniqueKey(uniqueKey);

        if (properties.containsKey(MessageConst.PROPERTY_SHARDING_KEY)) {
            sendMessageContext.setMsgType(MessageType.Order_Msg);
        } else {
            sendMessageContext.setMsgType(MessageType.Normal_Msg);
        }
        return sendMessageContext;
    }

    public boolean hasSendMessageHook() {
        return sendMessageHookList != null && !this.sendMessageHookList.isEmpty();
    }

    protected MessageExtBrokerInner buildInnerMsg(final ChannelHandlerContext ctx,
        final SendMessageRequestHeader requestHeader, final byte[] body, TopicConfig topicConfig) {
        int queueIdInt = requestHeader.getQueueId();
        if (queueIdInt < 0) {
            queueIdInt = randomQueueId(topicConfig.getWriteQueueNums());
        }
        int sysFlag = requestHeader.getSysFlag();

        if (TopicFilterType.MULTI_TAG == topicConfig.getTopicFilterType()) {
            sysFlag |= MessageSysFlag.MULTI_TAGS_FLAG;
        }

        MessageExtBrokerInner msgInner = new MessageExtBrokerInner();
        msgInner.setTopic(requestHeader.getTopic());
        msgInner.setBody(body);
        msgInner.setFlag(requestHeader.getFlag());
        MessageAccessor.setProperties(msgInner,
            MessageDecoder.string2messageProperties(requestHeader.getProperties()));
        msgInner.setPropertiesString(requestHeader.getProperties());
        msgInner.setTagsCode(MessageExtBrokerInner.tagsString2tagsCode(topicConfig.getTopicFilterType(),
            msgInner.getTags()));

        msgInner.setQueueId(queueIdInt);
        msgInner.setSysFlag(sysFlag);
        msgInner.setBornTimestamp(requestHeader.getBornTimestamp());
        msgInner.setBornHost(ctx.channel().remoteAddress());
        msgInner.setStoreHost(this.getStoreHost());
        msgInner.setReconsumeTimes(requestHeader.getReconsumeTimes() == null ? 0 : requestHeader
            .getReconsumeTimes());
        return msgInner;
    }

    public SocketAddress getStoreHost() {
        return brokerController.getStoreHost();
    }

    protected RemotingCommand msgContentCheck(final ChannelHandlerContext ctx,
        final SendMessageRequestHeader requestHeader, RemotingCommand request,
        final RemotingCommand response) {
        String topic = requestHeader.getTopic();
        if (topic.length() > Byte.MAX_VALUE) {
            LOGGER.warn("msgContentCheck: message topic length is too long, topic={}, topic length={}, threshold={}",
                topic, topic.length(), Byte.MAX_VALUE);
            response.setCode(ResponseCode.MESSAGE_ILLEGAL);
            return response;
        }
        if (requestHeader.getProperties() != null && requestHeader.getProperties().length() > Short.MAX_VALUE) {
            LOGGER.warn(
                "msgContentCheck: message properties length is too long, topic={}, properties length={}, threshold={}",
                topic, requestHeader.getProperties().length(), Short.MAX_VALUE);
            response.setCode(ResponseCode.MESSAGE_ILLEGAL);
            return response;
        }
        if (request.getBody().length > DBMsgConstants.MAX_BODY_SIZE) {
            LOGGER.warn(
                "msgContentCheck: message body size exceeds the threshold, topic={}, body size={}, threshold={}bytes",
                topic, request.getBody().length, DBMsgConstants.MAX_BODY_SIZE);
            response.setRemark("msg body must be less 64KB");
            response.setCode(ResponseCode.MESSAGE_ILLEGAL);
            return response;
        }
        return response;
    }

    protected RemotingCommand msgCheck(final ChannelHandlerContext ctx,
        final SendMessageRequestHeader requestHeader, final RemotingCommand request,
        final RemotingCommand response) {
        if (!PermName.isWriteable(this.brokerController.getBrokerConfig().getBrokerPermission())
            && this.brokerController.getTopicConfigManager().isOrderTopic(requestHeader.getTopic())) {
            response.setCode(ResponseCode.NO_PERMISSION);
            response.setRemark("the broker[" + this.brokerController.getBrokerConfig().getBrokerIP1()
                + "] sending message is forbidden");
            return response;
        }

        TopicValidator.ValidateTopicResult result = TopicValidator.validateTopic(requestHeader.getTopic());
BasePop.java
BasePopNormally.java
BasePopOrderly.java
BatchAckIT.java
NotificationIT.java
PopBigMessageIT.java
PopOrderlyIT.java
PopSubCheckIT.java
      1 ./common/src/main/java/org/apache/rocketmq/common/message/MessageExtBrokerInner.java
     13 ./common/src/test/java/org/apache/rocketmq/common/MessageExtBrokerInnerTest.java
      1 ./store/src/main/java/org/apache/rocketmq/store/CommitLog.java
     15 ./store/src/test/java/org/apache/rocketmq/store/MessageExtBrokerInnerTest.java

~~~

**Solver note**

~~~
The stale POP_CK rides along with forwarded messages and must be dropped on send, including inside each message of a batch; I'm writing tests first.


~~~

#### 11. create

~~~
{
 "path": "common/src/test/java/org/apache/rocketmq/common/utils/MessageUtilsTest.java",
 "content": "/*\n * Licensed to the Apache Software Foundation (ASF) under one or more\n * contributor license agreements.  See the NOTICE file distributed with\n * this work for additional information regarding copyright ownership.\n * The ASF licenses this file to You under the Apache License, Version 2.0\n * (the \"License\"); you may not use this file except in compliance with\n * the License.  You may obtain a copy of the License at\n *\n *     http://www.apache.org/licenses/LICENSE-2.0\n *\n * Unless required by applicable law or agreed to in writing, software\n * distributed under the License is distributed on an \"AS IS\" BASIS,\n * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.\n * See the License for the specific language governing permissions and\n * limitations under the License.\n */\npackage org.apache.rocketmq.common.utils;\n\nimport java.nio.ByteBuffer;\nimport java.nio.charset.StandardCharsets;\nimport java.util.Arrays;\nimport java.util.List;\nimport org.apache.rocketmq.common.message.Message;\nimport org.apache.rocketmq.common.message.MessageAccessor;\nimport org.apache.rocketmq.common.message.MessageDecoder;\nimport org.junit.Test;\n\nimport static org.assertj.core.api.Assertions.assertThat;\n\npublic class MessageUtilsTest {\n\n    @Test\n    public void testDeleteProperty() {\n        assertThat(MessageUtils.deleteProperty(null, \"KeyA\")).isNull();\n        assertThat(MessageUtils.deleteProperty(\"\", \"KeyA\")).isEqualTo(\"\");\n        assertThat(MessageUtils.deleteProperty(\"KeyA\\u0001ValueA\", \"KeyA\")).isEqualTo(\"\");\n        assertThat(MessageUtils.deleteProperty(\"KeyA\\u0001ValueA\\u0002KeyB\\u0001ValueB\\u0002KeyA\\u0001ValueA\", \"KeyA\"))\n            .isEqualTo(\"KeyB\\u0001ValueB\\u0002\");\n        // only an exact name matches, neither a longer name nor a value\n        assertThat(MessageUtils.deleteProperty(\"KeyA_X\\u0001ValueA\\u0002XKeyA\\u0001KeyA\\u0002\", \"KeyA\"))\n            .isEqualTo(\"KeyA_X\\u0001ValueA\\u0002XKeyA\\u0001KeyA\\u0002\");\n    }\n\n    @Test\n    public void testDeleteBatchProperty() throws Exception {\n        Message first = message(\"first\", \"KeyA\", \"ValueA\", \"KeyB\", \"\\u503c\");\n        Message second = message(\"second\", \"KeyA_X\", \"KeyA\");\n        Message third = message(\"\", \"KeyA\", \"ValueA\");\n        byte[] body = MessageDecoder.encodeMessages(Arrays.asList(first, second, third));\n\n        byte[] result = MessageUtils.deleteBatchProperty(body, \"KeyA\");\n\n        assertThat(MessageDecoder.countInnerMsgNum(ByteBuffer.wrap(result))).isEqualTo(3);\n        List<Message> messages = MessageDecoder.decodeMessages(ByteBuffer.wrap(result));\n        assertThat(messages).hasSize(3);\n        assertThat(messages.get(0).getProperty(\"KeyA\")).isNull();\n        assertThat(messages.get(0).getProperty(\"KeyB\")).isEqualTo(\"\\u503c\");\n        assertThat(messages.get(0).getBody()).isEqualTo(first.getBody());\n        assertThat(messages.get(0).getFlag()).isEqualTo(7);\n        assertThat(messages.get(1).getProperty(\"KeyA_X\")).isEqualTo(\"KeyA\");\n        assertThat(messages.get(1).getBody()).isEqualTo(second.getBody());\n        assertThat(messages.get(2).getProperty(\"KeyA\")).isNull();\n        assertThat(messages.get(2).getBody()).isEmpty();\n    }\n\n    @Test\n    public void testDeleteBatchProperty_Absent() {\n        byte[] body = MessageDecoder.encodeMessages(Arrays.asList(message(\"a\"), message(\"b\", \"KeyB\", \"KeyA\")));\n        assertThat(MessageUtils.deleteBatchProperty(body, \"KeyA\")).isSameAs(body);\n        byte[] empty = new byte[0];\n        assertThat(MessageUtils.deleteBatchProperty(empty, \"KeyA\")).isSameAs(empty);\n    }\n\n    private Message message(String body, String... properties) {\n        Message message = new Message(\"topic\", body.getBytes(StandardCharsets.UTF_8));\n        message.setFlag(7);\n        for (int i = 0; i < properties.length; i += 2) {\n            MessageAccessor.putProperty(message, properties[i], properties[i + 1]);\n        }\n        return message;\n    }\n}\n"
}
~~~

**Result 11**

~~~
Created common/src/test/java/org/apache/rocketmq/common/utils/MessageUtilsTest.java. (A test file: usable by your checks, left out of the patch.)
~~~

#### 12. edit

~~~
{
 "path": "broker/src/test/java/org/apache/rocketmq/broker/processor/SendMessageProcessorTest.java",
 "old": "    private RemotingCommand createSendTransactionMsgCommand(int requestCode) {",
 "new": "    @Test\n    public void testProcessRequest_ClearPopCk() throws Exception {\n        when(messageStore.asyncPutMessage(any(MessageExtBrokerInner.class))).\n            thenReturn(CompletableFuture.completedFuture(new PutMessageResult(PutMessageStatus.PUT_OK, new AppendMessageResult(AppendMessageStatus.PUT_OK))));\n        SendMessageRequestHeader header = createSendMsgRequestHeader();\n        header.setProperties(MessageDecoder.messageProperties2String(createForwardedProperties()));\n        RemotingCommand request = RemotingCommand.createRequestCommand(RequestCode.SEND_MESSAGE, header);\n        request.setBody(new byte[] {'a'});\n        request.makeCustomHeaderToNet();\n\n        sendMessageProcessor.processRequest(handlerContext, request);\n\n        ArgumentCaptor<MessageExtBrokerInner> captor = ArgumentCaptor.forClass(MessageExtBrokerInner.class);\n        verify(messageStore).asyncPutMessage(captor.capture());\n        assertPopCkCleared(captor.getValue().getProperties());\n        assertPopCkCleared(MessageDecoder.string2messageProperties(captor.getValue().getPropertiesString()));\n    }\n\n    @Test\n    public void testProcessRequest_ClearPopCk_Transaction() throws Exception {\n        brokerController.setTransactionalMessageService(transactionMsgService);\n        when(transactionMsgService.asyncPrepareMessage(any(MessageExtBrokerInner.class))).\n            thenReturn(CompletableFuture.completedFuture(new PutMessageResult(PutMessageStatus.PUT_OK, new AppendMessageResult(AppendMessageStatus.PUT_OK))));\n        SendMessageRequestHeader header = createSendMsgRequestHeader();\n        Map<String, String> properties = createForwardedProperties();\n        properties.put(MessageConst.PROPERTY_TRANSACTION_PREPARED, \"true\");\n        header.setProperties(MessageDecoder.messageProperties2String(properties));\n        RemotingCommand request = RemotingCommand.createRequestCommand(RequestCode.SEND_MESSAGE, header);\n        request.setBody(new byte[] {'a'});\n        request.makeCustomHeaderToNet();\n\n        sendMessageProcessor.processRequest(handlerContext, request);\n\n        ArgumentCaptor<MessageExtBrokerInner> captor = ArgumentCaptor.forClass(MessageExtBrokerInner.class);\n        verify(transactionMsgService).asyncPrepareMessage(captor.capture());\n        assertPopCkCleared(MessageDecoder.string2messageProperties(captor.getValue().getPropertiesString()));\n    }\n\n    @Test\n    public void testProcessRequest_ClearPopCk_Batch() throws Exception {\n        when(brokerController.getSendMessageExecutor()).thenReturn(Executors.newSingleThreadExecutor());\n        when(messageStore.asyncPutMessages(any(MessageExtBatch.class))).\n            thenReturn(CompletableFuture.completedFuture(new PutMessageResult(PutMessageStatus.PUT_OK, new AppendMessageResult(AppendMessageStatus.PUT_OK))));\n\n        sendMessageProcessor.processRequest(handlerContext, createSendBatchMsgCommand());\n\n        ArgumentCaptor<MessageExtBatch> captor = ArgumentCaptor.forClass(MessageExtBatch.class);\n        verify(messageStore).asyncPutMessages(captor.capture());\n        assertBatchPopCkCleared(captor.getValue());\n    }\n\n    @Test\n    public void testProcessRequest_ClearPopCk_InnerBatch() throws Exception {\n        TopicConfig topicConfig = brokerController.getTopicConfigManager().getTopicConfigTable().get(topic);\n        topicConfig.getAttributes().put(TopicAttributes.QUEUE_TYPE_ATTRIBUTE.getName(), CQType.BatchCQ.toString());\n        when(brokerController.getSendMessageExecutor()).thenReturn(Executors.newSingleThreadExecutor());\n        when(messageStore.asyncPutMessage(any(MessageExtBrokerInner.class))).\n            thenReturn(CompletableFuture.completedFuture(new PutMessageResult(PutMessageStatus.PUT_OK, new AppendMessageResult(AppendMessageStatus.PUT_OK))));\n\n        sendMessageProcessor.processRequest(handlerContext, createSendBatchMsgCommand());\n\n        ArgumentCaptor<MessageExtBrokerInner> captor = ArgumentCaptor.forClass(MessageExtBrokerInner.class);\n        verify(messageStore).asyncPutMessage(captor.capture());\n        assertBatchPopCkCleared(captor.getValue());\n        assertPopCkCleared(MessageDecoder.string2messageProperties(captor.getValue().getPropertiesString()));\n    }\n\n    private Map<String, String> createForwardedProperties() {\n        Map<String, String> properties = new HashMap<>();\n        properties.put(MessageConst.PROPERTY_POP_CK, \"0 1700000000000 60000 0 0 brokerA 0 0\");\n        properties.put(MessageConst.PROPERTY_UNIQ_CLIENT_MESSAGE_ID_KEYIDX, \"uniqId\");\n        properties.put(\"userKey\", MessageConst.PROPERTY_POP_CK);\n        return properties;\n    }\n\n    private RemotingCommand createSendBatchMsgCommand() {\n        List<Message> messages = new ArrayList<>();\n        for (int i = 0; i < 2; i++) {\n            Message message = new Message(topic, new byte[] {'a', (byte) i});\n            MessageAccessor.setProperties(message, createForwardedProperties());\n            messages.add(message);\n        }\n        SendMessageRequestHeader header = createSendMsgRequestHeader();\n        header.setBatch(true);\n        header.setProperties(MessageDecoder.messageProperties2String(createForwardedProperties()));\n        RemotingCommand request = RemotingCommand.createRequestCommand(RequestCode.SEND_BATCH_MESSAGE,\n            SendMessageRequestHeaderV2.createSendMessageRequestHeaderV2(header));\n        request.setBody(MessageDecoder.encodeMessages(messages));\n        request.makeCustomHeaderToNet();\n        return request;\n    }\n\n    private void assertBatchPopCkCleared(MessageExt batch) throws Exception {\n        assertPopCkCleared(batch.getProperties());\n        List<Message> messages = MessageDecoder.decodeMessages(ByteBuffer.wrap(batch.getBody()));\n        assertThat(messages).hasSize(2);\n        for (int i = 0; i < 2; i++) {\n            assertPopCkCleared(messages.get(i).getProperties());\n            assertThat(messages.get(i).getBody()).isEqualTo(new byte[] {'a', (byte) i});\n        }\n    }\n\n    private void assertPopCkCleared(Map<String, String> properties) {\n        assertThat(properties).doesNotContainKey(MessageConst.PROPERTY_POP_CK);\n        assertThat(properties).containsEntry(MessageConst.PROPERTY_UNIQ_CLIENT_MESSAGE_ID_KEYIDX, \"uniqId\");\n        assertThat(properties).containsEntry(\"userKey\", MessageConst.PROPERTY_POP_CK);\n    }\n\n    private RemotingCommand createSendTransactionMsgCommand(int requestCode) {"
}
~~~

**Result 12**

~~~
Edited broker/src/test/java/org/apache/rocketmq/broker/processor/SendMessageProcessorTest.java (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 13. edit

~~~
{
 "path": "broker/src/test/java/org/apache/rocketmq/broker/processor/SendMessageProcessorTest.java",
 "old": "import java.time.Duration;\nimport java.util.ArrayList;\n",
 "new": "import java.nio.ByteBuffer;\nimport java.time.Duration;\nimport java.util.ArrayList;\nimport java.util.HashMap;\n"
}
~~~

**Result 13**

~~~
Edited broker/src/test/java/org/apache/rocketmq/broker/processor/SendMessageProcessorTest.java (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 14. edit

~~~
{
 "path": "broker/src/test/java/org/apache/rocketmq/broker/processor/SendMessageProcessorTest.java",
 "old": "import org.apache.rocketmq.common.TopicConfig;\nimport org.apache.rocketmq.common.message.MessageConst;\nimport org.apache.rocketmq.common.message.MessageDecoder;\nimport org.apache.rocketmq.common.message.MessageExt;\n",
 "new": "import org.apache.rocketmq.common.TopicAttributes;\nimport org.apache.rocketmq.common.TopicConfig;\nimport org.apache.rocketmq.common.attribute.CQType;\nimport org.apache.rocketmq.common.message.Message;\nimport org.apache.rocketmq.common.message.MessageAccessor;\nimport org.apache.rocketmq.common.message.MessageConst;\nimport org.apache.rocketmq.common.message.MessageDecoder;\nimport org.apache.rocketmq.common.message.MessageExt;\nimport org.apache.rocketmq.common.message.MessageExtBatch;\n"
}
~~~

**Result 14**

~~~
Edited broker/src/test/java/org/apache/rocketmq/broker/processor/SendMessageProcessorTest.java (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 15. edit

~~~
{
 "path": "broker/src/test/java/org/apache/rocketmq/broker/processor/SendMessageProcessorTest.java",
 "old": "import org.apache.rocketmq.remoting.protocol.header.SendMessageRequestHeader;\n",
 "new": "import org.apache.rocketmq.remoting.protocol.header.SendMessageRequestHeader;\nimport org.apache.rocketmq.remoting.protocol.header.SendMessageRequestHeaderV2;\n"
}
~~~

**Result 15**

~~~
Edited broker/src/test/java/org/apache/rocketmq/broker/processor/SendMessageProcessorTest.java (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 16. edit

~~~
{
 "path": "broker/src/test/java/org/apache/rocketmq/broker/processor/SendMessageProcessorTest.java",
 "old": "import org.mockito.Mock;\n",
 "new": "import org.mockito.ArgumentCaptor;\nimport org.mockito.Mock;\n"
}
~~~

**Result 16**

~~~
Edited broker/src/test/java/org/apache/rocketmq/broker/processor/SendMessageProcessorTest.java (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 17. edit

~~~
{
 "path": "broker/src/test/java/org/apache/rocketmq/broker/processor/SendMessageProcessorTest.java",
 "old": "import static org.mockito.Mockito.doAnswer;\n",
 "new": "import static org.mockito.Mockito.doAnswer;\nimport static org.mockito.Mockito.verify;\n"
}
~~~

**Result 17**

~~~
Edited broker/src/test/java/org/apache/rocketmq/broker/processor/SendMessageProcessorTest.java (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 18. bash

~~~
{
 "command": "cd /testbed; mv common/src/test/java/org/apache/rocketmq/common/utils/MessageUtilsTest.java /tmp/; mvn -o -q -pl broker -am -DfailIfNoTests=false -Dtest=SendMessageProcessorTest test 2>&1 | tail -60; mv /tmp/MessageUtilsTest.java common/src/test/java/org/apache/rocketmq/common/utils/; git status --short",
 "timeout_s": 1500
}
~~~

**Result 18**

~~~
exit code 0, 127.7s
	at java.util.concurrent.CompletableFuture.uniAccept(CompletableFuture.java:670)
	at java.util.concurrent.CompletableFuture$UniAccept.tryFire(CompletableFuture.java:646)
	at java.util.concurrent.CompletableFuture$Completion.run(CompletableFuture.java:456)
	at java.util.concurrent.ThreadPoolExecutor.runWorker(ThreadPoolExecutor.java:1149)
	at java.util.concurrent.ThreadPoolExecutor$Worker.run(ThreadPoolExecutor.java:624)
	at java.lang.Thread.run(Thread.java:750)
02:47:20.036 [pool-4-thread-1] ERROR RocketmqRemoting - RemotingCommand [code=10, language=JAVA, version=0, opaque=8, flag(B)=0, remark=null, extFields={queueId=1, producerGroup=FooBarGroup, flag=124, sysFlag=0, reconsumeTimes=0, batch=false, topic=FooBar, unitMode=false, bornTimestamp=1797907639797, defaultTopic=TBW102, defaultTopicQueueNums=3}, serializeTypeCurrentRPC=JSON]
02:47:20.036 [pool-4-thread-1] ERROR RocketmqRemoting - RemotingCommand [code=1, language=JAVA, version=0, opaque=8, flag(B)=1, remark=[PC_SYNCHRONIZED]broker busy, start flow control for a while, extFields={TRACE_ON=true, MSG_REGION=DefaultRegion}, serializeTypeCurrentRPC=JSON]
02:47:20.101 [pool-6-thread-1] ERROR RocketmqRemoting - process request over, but response failed
java.lang.NullPointerException: null
	at org.apache.rocketmq.remoting.netty.NettyRemotingAbstract.writeResponse(NettyRemotingAbstract.java:226)
	at org.apache.rocketmq.remoting.netty.NettyRemotingAbstract.writeResponse(NettyRemotingAbstract.java:206)
	at org.apache.rocketmq.broker.processor.AbstractSendMessageProcessor.doResponse(AbstractSendMessageProcessor.java:541)
	at org.apache.rocketmq.broker.processor.SendMessageProcessor.handlePutMessageResult(SendMessageProcessor.java:468)
	at org.apache.rocketmq.broker.processor.SendMessageProcessor.lambda$sendBatchMessage$3(SendMessageProcessor.java:603)
	at java.util.concurrent.CompletableFuture.uniAccept(CompletableFuture.java:670)
	at java.util.concurrent.CompletableFuture$UniAccept.tryFire(CompletableFuture.java:646)
	at java.util.concurrent.CompletableFuture$Completion.run(CompletableFuture.java:456)
	at java.util.concurrent.ThreadPoolExecutor.runWorker(ThreadPoolExecutor.java:1149)
	at java.util.concurrent.ThreadPoolExecutor$Worker.run(ThreadPoolExecutor.java:624)
	at java.lang.Thread.run(Thread.java:750)
02:47:20.103 [pool-6-thread-1] ERROR RocketmqRemoting - RemotingCommand [code=320, language=JAVA, version=0, opaque=11, flag(B)=0, remark=null, extFields={a=FooBarGroup, b=FooBar, c=TBW102, d=3, e=1, f=0, g=1797907640064, h=124, i=POP_CK0 1700000000000 60000 0 0 brokerA 0 0UNIQ_KEYuniqIduserKeyPOP_CK, j=0, k=false, m=true}, serializeTypeCurrentRPC=JSON]
02:47:20.103 [pool-6-thread-1] ERROR RocketmqRemoting - RemotingCommand [code=0, language=JAVA, version=0, opaque=11, flag(B)=1, remark=null, extFields={TRACE_ON=true, MSG_REGION=DefaultRegion}, serializeTypeCurrentRPC=JSON]
Tests run: 6, Failures: 1, Errors: 0, Skipped: 1, Time elapsed: 5.195 sec <<< FAILURE! - in org.apache.rocketmq.broker.processor.SendMessageProcessorTest
testProcessRequest_ClearPopCk_Batch(org.apache.rocketmq.broker.processor.SendMessageProcessorTest)  Time elapsed: 0.121 sec  <<< FAILURE!
java.lang.AssertionError:

Expecting actual:
  {"CLUSTER"="DefaultCluster", "MSG_REGION"="DefaultRegion", "POP_CK"="0 1700000000000 60000 0 0 brokerA 0 0", "TRACE_ON"="true", "UNIQ_KEY"="uniqId", "userKey"="POP_CK"}
not to contain key:
  "POP_CK"
	at org.apache.rocketmq.broker.processor.SendMessageProcessorTest.assertPopCkCleared(SendMessageProcessorTest.java:415)
	at org.apache.rocketmq.broker.processor.SendMessageProcessorTest.assertBatchPopCkCleared(SendMessageProcessorTest.java:405)
	at org.apache.rocketmq.broker.processor.SendMessageProcessorTest.testProcessRequest_ClearPopCk_Batch(SendMessageProcessorTest.java:360)


Results :

Failed tests:
  SendMessageProcessorTest.testProcessRequest_ClearPopCk_Batch:360->assertBatchPopCkCleared:405->assertPopCkCleared:415
Expecting actual:
  {"CLUSTER"="DefaultCluster", "MSG_REGION"="DefaultRegion", "POP_CK"="0 1700000000000 60000 0 0 brokerA 0 0", "TRACE_ON"="true", "UNIQ_KEY"="uniqId", "userKey"="POP_CK"}
not to contain key:
  "POP_CK"

Tests run: 6, Failures: 1, Errors: 0, Skipped: 1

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
 M broker/src/test/java/org/apache/rocketmq/broker/processor/SendMessageProcessorTest.java
 M pom.xml
?? common/src/test/java/org/apache/rocketmq/common/utils/MessageUtilsTest.java

~~~

**Assistant**

~~~
The batch case fails for the issue's reason. The other three new cases were cut off because this build skips tests after the first failure. Now the fix.
~~~

#### 19. bash

~~~
cd /testbed; python3 - <<'E'
s=open('common/src/main/java/org/apache/rocketmq/common/message/MessageExtBrokerInner.java').read()
a=s.index('        if (propertiesString != null) {\n            int idx0'); b=s.index('    public long getTagsCode')
print(repr(s[a-80:a])); print(s[a:b][-200:])
E
grep -n "byte\[\] getBody\|parseRequestHeader" -r broker/src/main/java/org/apache/rocketmq/broker/processor/*.java
~~~

**Result 19**

~~~
exit code 0, 0.3s
'   public void deleteProperty(String name) {\n        super.clearProperty(name);\n'
                 break;
                    }
                    idx0 = idx2 + 1;
                }
                this.setPropertiesString(stringBuilder.toString());
            }
        }
    }


broker/src/main/java/org/apache/rocketmq/broker/processor/AbstractSendMessageProcessor.java:558:    protected SendMessageRequestHeader parseRequestHeader(RemotingCommand request) throws RemotingCommandException {
broker/src/main/java/org/apache/rocketmq/broker/processor/AbstractSendMessageProcessor.java:559:        return SendMessageRequestHeader.parseRequestHeader(request);
broker/src/main/java/org/apache/rocketmq/broker/processor/ReplyMessageProcessor.java:68:        SendMessageRequestHeader requestHeader = parseRequestHeader(request);
broker/src/main/java/org/apache/rocketmq/broker/processor/ReplyMessageProcessor.java:83:    protected SendMessageRequestHeader parseRequestHeader(RemotingCommand request) throws RemotingCommandException {
broker/src/main/java/org/apache/rocketmq/broker/processor/SendMessageProcessor.java:90:                SendMessageRequestHeader requestHeader = parseRequestHeader(request);

~~~

#### 20. edit

~~~
{
 "path": "common/src/main/java/org/apache/rocketmq/common/message/MessageExtBrokerInner.java",
 "old": "        if (propertiesString != null) {\n            int idx0 = 0;\n            int idx1;\n            int idx2;\n            idx1 = propertiesString.indexOf(name, idx0);\n            if (idx1 != -1) {\n                // cropping may be required\n                StringBuilder stringBuilder = new StringBuilder(propertiesString.length());\n                while (true) {\n                    int startIdx = idx0;\n                    while (true) {\n                        idx1 = propertiesString.indexOf(name, startIdx);\n                        if (idx1 == -1) {\n                            break;\n                        }\n                        startIdx = idx1 + name.length();\n                        if (idx1 == 0 || propertiesString.charAt(idx1 - 1) == PROPERTY_SEPARATOR) {\n                            if (propertiesString.length() > idx1 + name.length()\n                                && propertiesString.charAt(idx1 + name.length()) == NAME_VALUE_SEPARATOR) {\n                                break;\n                            }\n                        }\n                    }\n                    if (idx1 == -1) {\n                        // there are no characters that need to be skipped. Append all remaining characters.\n                        stringBuilder.append(propertiesString, idx0, propertiesString.length());\n                        break;\n                    }\n                    // there are characters that need to be cropped\n                    stringBuilder.append(propertiesString, idx0, idx1);\n                    // move idx2 to the end of the cropped character\n                    idx2 = propertiesString.indexOf(PROPERTY_SEPARATOR, idx1 + name.length() + 1);\n                    // all subsequent characters will be cropped\n                    if (idx2 == -1) {\n                        break;\n                    }\n                    idx0 = idx2 + 1;\n                }\n                this.setPropertiesString(stringBuilder.toString());\n            }\n        }\n    }",
 "new": "        this.setPropertiesString(MessageUtils.deleteProperty(propertiesString, name));\n    }"
}
~~~

**Result 20**

~~~
Edited common/src/main/java/org/apache/rocketmq/common/message/MessageExtBrokerInner.java (1 replacement(s)).
~~~

#### 21. edit

~~~
{
 "path": "common/src/main/java/org/apache/rocketmq/common/message/MessageExtBrokerInner.java",
 "old": "import org.apache.rocketmq.common.TopicFilterType;\n\nimport static org.apache.rocketmq.common.message.MessageDecoder.NAME_VALUE_SEPARATOR;\nimport static org.apache.rocketmq.common.message.MessageDecoder.PROPERTY_SEPARATOR;\n",
 "new": "import org.apache.rocketmq.common.TopicFilterType;\nimport org.apache.rocketmq.common.utils.MessageUtils;\n"
}
~~~

**Result 21**

~~~
Edited common/src/main/java/org/apache/rocketmq/common/message/MessageExtBrokerInner.java (1 replacement(s)).
~~~

#### 22. edit

~~~
{
 "path": "common/src/main/java/org/apache/rocketmq/common/utils/MessageUtils.java",
 "old": "        return indexSet;\n    }\n",
 "new": "        return indexSet;\n    }\n\n    /**\n     * Delete every occurrence of a property from an encoded properties string.\n     *\n     * @param propertiesString encoded properties, may be null\n     * @param name name of the property to delete\n     * @return the properties string without the property\n     */\n    public static String deleteProperty(final String propertiesString, final String name) {\n        if (propertiesString == null || !propertiesString.contains(name)) {\n            return propertiesString;\n        }\n        // cropping may be required\n        StringBuilder stringBuilder = new StringBuilder(propertiesString.length());\n        int idx0 = 0;\n        while (true) {\n            int idx1;\n            int startIdx = idx0;\n            while (true) {\n                idx1 = propertiesString.indexOf(name, startIdx);\n                if (idx1 == -1) {\n                    break;\n                }\n                startIdx = idx1 + name.length();\n                if (idx1 == 0 || propertiesString.charAt(idx1 - 1) == PROPERTY_SEPARATOR) {\n                    if (propertiesString.length() > idx1 + name.length()\n                        && propertiesString.charAt(idx1 + name.length()) == NAME_VALUE_SEPARATOR) {\n                        break;\n                    }\n                }\n            }\n            if (idx1 == -1) {\n                // there are no characters that need to be skipped. Append all remaining characters.\n                stringBuilder.append(propertiesString, idx0, propertiesString.length());\n                break;\n            }\n            // there are characters that need to be cropped\n            stringBuilder.append(propertiesString, idx0, idx1);\n            // move idx2 to the end of the cropped character\n            int idx2 = propertiesString.indexOf(PROPERTY_SEPARATOR, idx1 + name.length() + 1);\n            // all subsequent characters will be cropped\n            if (idx2 == -1) {\n                break;\n            }\n            idx0 = idx2 + 1;\n        }\n        return stringBuilder.toString();\n    }\n\n    /**\n     * Delete a property from each message of a batch body encoded by\n     * {@link MessageDecoder#encodeMessages(java.util.List)}.\n     *\n     * @param batchBody encoded messages\n     * @param name name of the property to delete\n     * @return the same array if no message has the property, otherwise a new body without it\n     */\n    public static byte[] deleteBatchProperty(final byte[] batchBody, final String name) {\n        ByteBuffer source = ByteBuffer.wrap(batchBody);\n        // allocated when the first message to change is found\n        ByteBuffer target = null;\n        // start of the bytes which are not copied to target yet\n        int copiedPos = 0;\n        while (source.hasRemaining()) {\n            int messagePos = source.position();\n            // 1 TOTALSIZE\n            int totalSize = source.getInt();\n            // 2 MAGICCODE, 3 BODYCRC, 4 FLAG\n            source.position(source.position() + 4 + 4 + 4);\n            // 5 BODY\n            int bodyLen = source.getInt();\n            source.position(source.position() + bodyLen);\n            // 6 properties\n            int propertiesLenPos = source.position();\n            short propertiesLen = source.getShort();\n            int propertiesPos = source.position();\n            source.position(propertiesPos + propertiesLen);\n\n            String properties = new String(batchBody, propertiesPos, propertiesLen, MessageDecoder.CHARSET_UTF8);\n            String newProperties = deleteProperty(properties, name);\n            if (newProperties.length() == properties.length()) {\n                continue;\n            }\n\n            if (target == null) {\n                target = ByteBuffer.allocate(batchBody.length);\n            }\n            byte[] newPropertiesBytes = newProperties.getBytes(MessageDecoder.CHARSET_UTF8);\n            // unchanged messages before this one\n            target.put(batchBody, copiedPos, messagePos - copiedPos);\n            target.putInt(totalSize - propertiesLen + newPropertiesBytes.length);\n            target.put(batchBody, messagePos + 4, propertiesLenPos - messagePos - 4);\n            target.putShort((short) newPropertiesBytes.length);\n            target.put(newPropertiesBytes);\n            copiedPos = source.position();\n        }\n        if (target == null) {\n            return batchBody;\n        }\n        target.put(batchBody, copiedPos, batchBody.length - copiedPos);\n        return Arrays.copyOf(target.array(), target.position());\n    }\n"
}
~~~

**Result 22**

~~~
Edited common/src/main/java/org/apache/rocketmq/common/utils/MessageUtils.java (1 replacement(s)).
~~~

#### 23. edit

~~~
{
 "path": "common/src/main/java/org/apache/rocketmq/common/utils/MessageUtils.java",
 "old": "import java.nio.charset.StandardCharsets;\nimport java.util.Collection;\nimport java.util.HashSet;\nimport java.util.Set;\n\nimport com.google.common.hash.Hashing;\nimport org.apache.rocketmq.common.message.MessageConst;\nimport org.apache.rocketmq.common.message.MessageExt;\n",
 "new": "import java.nio.ByteBuffer;\nimport java.nio.charset.StandardCharsets;\nimport java.util.Arrays;\nimport java.util.Collection;\nimport java.util.HashSet;\nimport java.util.Set;\n\nimport com.google.common.hash.Hashing;\nimport org.apache.rocketmq.common.message.MessageConst;\nimport org.apache.rocketmq.common.message.MessageDecoder;\nimport org.apache.rocketmq.common.message.MessageExt;\n\nimport static org.apache.rocketmq.common.message.MessageDecoder.NAME_VALUE_SEPARATOR;\nimport static org.apache.rocketmq.common.message.MessageDecoder.PROPERTY_SEPARATOR;\n"
}
~~~

**Result 23**

~~~
Edited common/src/main/java/org/apache/rocketmq/common/utils/MessageUtils.java (1 replacement(s)).
~~~

#### 24. edit

~~~
{
 "path": "broker/src/main/java/org/apache/rocketmq/broker/processor/SendMessageProcessor.java",
 "old": "                RemotingCommand response;\n                if (requestHeader.isBatch()) {",
 "new": "                clearReservedProperties(requestHeader);\n\n                RemotingCommand response;\n                if (requestHeader.isBatch()) {"
}
~~~

**Result 24**

~~~
Edited broker/src/main/java/org/apache/rocketmq/broker/processor/SendMessageProcessor.java (1 replacement(s)).
~~~

#### 25. edit

~~~
{
 "path": "broker/src/main/java/org/apache/rocketmq/broker/processor/SendMessageProcessor.java",
 "old": "        messageExtBatch.setBody(request.getBody());",
 "new": "        // each message in the batch carries its own properties in the body\n        messageExtBatch.setBody(MessageUtils.deleteBatchProperty(request.getBody(), MessageConst.PROPERTY_POP_CK));"
}
~~~

**Result 25**

~~~
Edited broker/src/main/java/org/apache/rocketmq/broker/processor/SendMessageProcessor.java (1 replacement(s)).
~~~

#### 26. edit

~~~
{
 "path": "broker/src/main/java/org/apache/rocketmq/broker/processor/SendMessageProcessor.java",
 "old": "    private String diskUtil() {",
 "new": "    /**\n     * POP_CK is only valid for the pop which produced it. If a popped message is sent again as is, the old value must\n     * not be stored, otherwise it will be taken as the check point of the next pop.\n     */\n    private void clearReservedProperties(SendMessageRequestHeader requestHeader) {\n        requestHeader.setProperties(\n            MessageUtils.deleteProperty(requestHeader.getProperties(), MessageConst.PROPERTY_POP_CK));\n    }\n\n    private String diskUtil() {"
}
~~~

**Result 26**

~~~
Edited broker/src/main/java/org/apache/rocketmq/broker/processor/SendMessageProcessor.java (1 replacement(s)).
~~~

#### 27. edit

~~~
{
 "path": "broker/src/main/java/org/apache/rocketmq/broker/processor/SendMessageProcessor.java",
 "old": "import org.apache.rocketmq.common.utils.CleanupPolicyUtils;\n",
 "new": "import org.apache.rocketmq.common.utils.CleanupPolicyUtils;\nimport org.apache.rocketmq.common.utils.MessageUtils;\n"
}
~~~

**Result 27**

~~~
Edited broker/src/main/java/org/apache/rocketmq/broker/processor/SendMessageProcessor.java (1 replacement(s)).
~~~

#### 28. bash

~~~
{
 "command": "cd /testbed; mvn -o -q -pl broker -am -DfailIfNoTests=false -Dtest='SendMessageProcessorTest,MessageUtilsTest,MessageExtBrokerInnerTest,MessageDecoderTest,BatchPutMessageTest,ReplyMessageProcessorTest,PopMessageProcessorTest,AppendPropCRCTest,PopReviveServiceTest' test > /tmp/o 2>&1; echo $?; grep -n \"Tests run\\|FAIL\\|BUILD\\|ERROR\\] \\|WARN.*java\" /tmp/o | tail -40; git status --short; git diff -- common/src/main broker/src/main | head -150",
 "timeout_s": 1500
}
~~~

**Result 28**

~~~
exit code 0, 261.5s
0
22:Tests run: 7, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 1.008 sec - in org.apache.rocketmq.common.message.MessageDecoderTest
24:Tests run: 3, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.029 sec - in org.apache.rocketmq.common.utils.MessageUtilsTest
26:Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0 sec - in org.apache.rocketmq.common.MessageExtBrokerInnerTest
30:Tests run: 11, Failures: 0, Errors: 0, Skipped: 0
54:Tests run: 4, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 1.455 sec - in org.apache.rocketmq.client.utils.MessageUtilsTest
58:Tests run: 4, Failures: 0, Errors: 0, Skipped: 0
81:Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 11.276 sec - in org.apache.rocketmq.store.BatchPutMessageTest
83:Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.015 sec - in org.apache.rocketmq.store.AppendPropCRCTest
85:Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.034 sec - in org.apache.rocketmq.store.MessageExtBrokerInnerTest
89:Tests run: 5, Failures: 0, Errors: 0, Skipped: 0
119:Tests run: 5, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 12.258 sec - in org.apache.rocketmq.broker.processor.PopMessageProcessorTest
136:Tests run: 3, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 12.98 sec - in org.apache.rocketmq.broker.processor.PopReviveServiceTest
554:Tests run: 18, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 13.776 sec - in org.apache.rocketmq.broker.processor.SendMessageProcessorTest
571:Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 10.935 sec - in org.apache.rocketmq.broker.processor.ReplyMessageProcessorTest
575:Tests run: 27, Failures: 0, Errors: 0, Skipped: 0
 M broker/src/main/java/org/apache/rocketmq/broker/processor/SendMessageProcessor.java
 M broker/src/test/java/org/apache/rocketmq/broker/processor/SendMessageProcessorTest.java
 M common/src/main/java/org/apache/rocketmq/common/message/MessageExtBrokerInner.java
 M common/src/main/java/org/apache/rocketmq/common/utils/MessageUtils.java
 M pom.xml
?? common/src/test/java/org/apache/rocketmq/common/utils/MessageUtilsTest.java
diff --git a/broker/src/main/java/org/apache/rocketmq/broker/processor/SendMessageProcessor.java b/broker/src/main/java/org/apache/rocketmq/broker/processor/SendMessageProcessor.java
index 9625689a8..41e20397d 100644
--- a/broker/src/main/java/org/apache/rocketmq/broker/processor/SendMessageProcessor.java
+++ b/broker/src/main/java/org/apache/rocketmq/broker/processor/SendMessageProcessor.java
@@ -47,6 +47,7 @@ import org.apache.rocketmq.common.message.MessageExtBrokerInner;
 import org.apache.rocketmq.common.sysflag.MessageSysFlag;
 import org.apache.rocketmq.common.topic.TopicValidator;
 import org.apache.rocketmq.common.utils.CleanupPolicyUtils;
+import org.apache.rocketmq.common.utils.MessageUtils;
 import org.apache.rocketmq.common.utils.QueueTypeUtils;
 import org.apache.rocketmq.remoting.exception.RemotingCommandException;
 import org.apache.rocketmq.remoting.netty.NettyRequestProcessor;
@@ -105,6 +106,8 @@ public class SendMessageProcessor extends AbstractSendMessageProcessor implement
                     return errorResponse;
                 }

+                clearReservedProperties(requestHeader);
+
                 RemotingCommand response;
                 if (requestHeader.isBatch()) {
                     response = this.sendBatchMessage(ctx, request, sendMessageContext, requestHeader, mappingContext,
@@ -561,7 +564,8 @@ public class SendMessageProcessor extends AbstractSendMessageProcessor implement

         messageExtBatch.setFlag(requestHeader.getFlag());
         MessageAccessor.setProperties(messageExtBatch, MessageDecoder.string2messageProperties(requestHeader.getProperties()));
-        messageExtBatch.setBody(request.getBody());
+        // each message in the batch carries its own properties in the body
+        messageExtBatch.setBody(MessageUtils.deleteBatchProperty(request.getBody(), MessageConst.PROPERTY_POP_CK));
         messageExtBatch.setBornTimestamp(requestHeader.getBornTimestamp());
         messageExtBatch.setBornHost(ctx.channel().remoteAddress());
         messageExtBatch.setStoreHost(this.getStoreHost());
@@ -623,6 +627,15 @@ public class SendMessageProcessor extends AbstractSendMessageProcessor implement
         }
     }

+    /**
+     * POP_CK is only valid for the pop which produced it. If a popped message is sent again as is, the old value must
+     * not be stored, otherwise it will be taken as the check point of the next pop.
+     */
+    private void clearReservedProperties(SendMessageRequestHeader requestHeader) {
+        requestHeader.setProperties(
+            MessageUtils.deleteProperty(requestHeader.getProperties(), MessageConst.PROPERTY_POP_CK));
+    }
+
     private String diskUtil() {
         double physicRatio = 100;
         String storePath;
diff --git a/common/src/main/java/org/apache/rocketmq/common/message/MessageExtBrokerInner.java b/common/src/main/java/org/apache/rocketmq/common/message/MessageExtBrokerInner.java
index 4e5d3419a..eccd76485 100644
--- a/common/src/main/java/org/apache/rocketmq/common/message/MessageExtBrokerInner.java
+++ b/common/src/main/java/org/apache/rocketmq/common/message/MessageExtBrokerInner.java
@@ -19,9 +19,7 @@ package org.apache.rocketmq.common.message;
 import java.nio.ByteBuffer;

 import org.apache.rocketmq.common.TopicFilterType;
-
-import static org.apache.rocketmq.common.message.MessageDecoder.NAME_VALUE_SEPARATOR;
-import static org.apache.rocketmq.common.message.MessageDecoder.PROPERTY_SEPARATOR;
+import org.apache.rocketmq.common.utils.MessageUtils;

 public class MessageExtBrokerInner extends MessageExt {
     private static final long serialVersionUID = 7256001576878700634L;
@@ -61,47 +59,7 @@ public class MessageExtBrokerInner extends MessageExt {

     public void deleteProperty(String name) {
         super.clearProperty(name);
-        if (propertiesString != null) {
-            int idx0 = 0;
-            int idx1;
-            int idx2;
-            idx1 = propertiesString.indexOf(name, idx0);
-            if (idx1 != -1) {
-                // cropping may be required
-                StringBuilder stringBuilder = new StringBuilder(propertiesString.length());
-                while (true) {
-                    int startIdx = idx0;
-                    while (true) {
-                        idx1 = propertiesString.indexOf(name, startIdx);
-                        if (idx1 == -1) {
-                            break;
-                        }
-                        startIdx = idx1 + name.length();
-                        if (idx1 == 0 || propertiesString.charAt(idx1 - 1) == PROPERTY_SEPARATOR) {
-                            if (propertiesString.length() > idx1 + name.length()
-                                && propertiesString.charAt(idx1 + name.length()) == NAME_VALUE_SEPARATOR) {
-                                break;
-                            }
-                        }
-                    }
-                    if (idx1 == -1) {
-                        // there are no characters that need to be skipped. Append all remaining characters.
-                        stringBuilder.append(propertiesString, idx0, propertiesString.length());
-                        break;
-                    }
-                    // there are characters that need to be cropped
-                    stringBuilder.append(propertiesString, idx0, idx1);
-                    // move idx2 to the end of the cropped character
-                    idx2 = propertiesString.indexOf(PROPERTY_SEPARATOR, idx1 + name.length() + 1);
-                    // all subsequent characters will be cropped
-                    if (idx2 == -1) {
-                        break;
-                    }
-                    idx0 = idx2 + 1;
-                }
-                this.setPropertiesString(stringBuilder.toString());
-            }
-        }
+        this.setPropertiesString(MessageUtils.deleteProperty(propertiesString, name));
     }

     public long getTagsCode() {
diff --git a/common/src/main/java/org/apache/rocketmq/common/utils/MessageUtils.java b/common/src/main/java/org/apache/rocketmq/common/utils/MessageUtils.java
index 4d6a150ad..bbf5d9796 100644
--- a/common/src/main/java/org/apache/rocketmq/common/utils/MessageUtils.java
+++ b/common/src/main/java/org/apache/rocketmq/common/utils/MessageUtils.java
@@ -16,15 +16,21 @@
  */
 package org.apache.rocketmq.common.utils;

+import java.nio.ByteBuffer;
 import java.nio.charset.StandardCharsets;
+import java.util.Arrays;
 import java.util.Collection;
 import java.util.HashSet;
 import java.util.Set;

 import com.google.common.hash.Hashing;
 import org.apache.rocketmq.common.message.MessageConst;
+import org.apache.rocketmq.common.message.MessageDecoder;
 import org.apache.rocketmq.common.message.MessageExt;

+import static org.apache.rocketmq.common.message.MessageDecoder.NAME_VALUE_SEPARATOR;
+import static org.apache.rocketmq.common.message.MessageDecoder.PROPERTY_SEPARATOR;
+
 public class MessageUtils {

     public static int getShardingKeyIndex(String shardingKey, int indexSize) {
@@ -47,4 +53,106 @@ public class MessageUtils {
         }
         return indexSet;
     }
+
+    /**
+     * Delete every occurrence of a property from an encoded properties string.
+     *
+     * @param propertiesString encoded properties, may be null
+     * @param name name of the property to delete
+     * @return the properties string without the property
+     */
+    public static String deleteProperty(final String propertiesString, final String name) {

~~~

**Assistant**

~~~
One hardening change: decode the per-message property bytes as ISO-8859-1. That is lossless for any bytes and the separators are ASCII, so other properties are copied through byte for byte.
~~~

#### 29. edit

~~~
{
 "path": "common/src/main/java/org/apache/rocketmq/common/utils/MessageUtils.java",
 "old": "            String properties = new String(batchBody, propertiesPos, propertiesLen, MessageDecoder.CHARSET_UTF8);",
 "new": "            // ISO_8859_1 maps bytes one to one, so the other properties are kept as they are\n            String properties = new String(batchBody, propertiesPos, propertiesLen, StandardCharsets.ISO_8859_1);"
}
~~~

**Result 29**

~~~
Edited common/src/main/java/org/apache/rocketmq/common/utils/MessageUtils.java (1 replacement(s)).
~~~

#### 30. edit

~~~
{
 "path": "common/src/main/java/org/apache/rocketmq/common/utils/MessageUtils.java",
 "old": "newProperties.getBytes(MessageDecoder.CHARSET_UTF8);",
 "new": "newProperties.getBytes(StandardCharsets.ISO_8859_1);"
}
~~~

**Result 30**

~~~
Edited common/src/main/java/org/apache/rocketmq/common/utils/MessageUtils.java (1 replacement(s)).
~~~

#### 31. edit

~~~
{
 "path": "common/src/main/java/org/apache/rocketmq/common/utils/MessageUtils.java",
 "old": "     * @param batchBody encoded messages\n     * @param name name of the property to delete",
 "new": "     * @param batchBody encoded messages\n     * @param name name of the property to delete, ASCII only"
}
~~~

**Result 31**

~~~
Edited common/src/main/java/org/apache/rocketmq/common/utils/MessageUtils.java (1 replacement(s)).
~~~

#### 32. bash

~~~
{
 "command": "cd /testbed; grep -rln \"setBatch(true)\\|SEND_BATCH_MESSAGE\" --include=*Test.java --include=*IT.java .; mvn -o -q -pl broker,proxy -am -DfailIfNoTests=false -Dtest='SendMessageProcessorTest,MessageUtilsTest,MessageExtBrokerInnerTest,LocalMessageServiceTest,ProducerProcessorTest,AppendPropCRCTest' test > /tmp/o 2>&1; echo $?; grep -n \"Tests run\\|FAIL\\|ERROR\\] \" /tmp/o | tail -30\nls ~/.m2/repository/org/apache/maven/plugins | grep -i checkstyle; git status --short",
 "timeout_s": 1500
}
~~~

**Result 32**

~~~
exit code 0, 405.2s
./broker/src/test/java/org/apache/rocketmq/broker/processor/SendMessageProcessorTest.java
0
7:Tests run: 3, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 1.056 sec - in org.apache.rocketmq.common.utils.MessageUtilsTest
9:Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 sec - in org.apache.rocketmq.common.MessageExtBrokerInnerTest
13:Tests run: 4, Failures: 0, Errors: 0, Skipped: 0
37:Tests run: 4, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 3.224 sec - in org.apache.rocketmq.client.utils.MessageUtilsTest
41:Tests run: 4, Failures: 0, Errors: 0, Skipped: 0
64:Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 2.478 sec - in org.apache.rocketmq.store.AppendPropCRCTest
66:Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.321 sec - in org.apache.rocketmq.store.MessageExtBrokerInnerTest
70:Tests run: 3, Failures: 0, Errors: 0, Skipped: 0
483:Tests run: 18, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 13.692 sec - in org.apache.rocketmq.broker.processor.SendMessageProcessorTest
487:Tests run: 18, Failures: 0, Errors: 0, Skipped: 0
510:Tests run: 3, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 13.047 sec - in org.apache.rocketmq.proxy.processor.ProducerProcessorTest
547:Tests run: 10, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 3.286 sec - in org.apache.rocketmq.proxy.service.message.LocalMessageServiceTest
551:Tests run: 13, Failures: 0, Errors: 0, Skipped: 0
maven-checkstyle-plugin
 M broker/src/main/java/org/apache/rocketmq/broker/processor/SendMessageProcessor.java
 M broker/src/test/java/org/apache/rocketmq/broker/processor/SendMessageProcessorTest.java
 M common/src/main/java/org/apache/rocketmq/common/message/MessageExtBrokerInner.java
 M common/src/main/java/org/apache/rocketmq/common/utils/MessageUtils.java
 M pom.xml
?? common/src/test/java/org/apache/rocketmq/common/utils/MessageUtilsTest.java

~~~

**Assistant**

~~~
Messages popped from one broker and forwarded as is to another now get a correct PopCk when popped again. The new tests and the related existing ones in `common`, `store`, `broker` and `proxy` pass. I didn't run the full test suite or reproduce the issue with two live brokers.

**Cause:** a popped message carries a `POP_CK` property. When it was forwarded, the second broker stored that old value with the message. On the next pop, a new `POP_CK` is only created if none is present, so the first broker's value was used.

**Fix:** the broker now removes `POP_CK` from every message it accepts through a normal send.
- **Single and transactional sends:** `SendMessageProcessor` removes it from the request's properties, after the send hooks have run.
- **Batch sends:** each message in a batch carries its own properties inside the body, so these are cleaned too. Batches without `POP_CK` are passed through untouched.
- **Shared code:** I moved the existing property-removal logic from `MessageExtBrokerInner` into `MessageUtils.deleteProperty`, and added `MessageUtils.deleteBatchProperty` for batches.

**Tests:** I added cases for single, transactional, batch and inner-batch sends to `SendMessageProcessorTest`, plus a new `MessageUtilsTest`. Before the fix, the batch case failed for the reason in the issue. The other three new broker cases didn't run then, because the build stops after the first failure.

**Things to know:**
- **Already stored messages:** any message forwarded before this fix keeps its old `POP_CK`.
- **First pop time:** a forwarded message still keeps its original `1ST_POP_TIME`. I left it because brokers also send retry messages to each other this way and need that value.
~~~

Session completed.
