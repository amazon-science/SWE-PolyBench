# apache__rocketmq-5062

Local evaluation result: resolved.

Submitted patch SHA-256: `e1e0087ac9f68b2f2acd261b1101f513ba93d7183fec92ec0331ddaba74f4d1b`

## Submitted run

Claude Code 2.1.355 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
cd /testbed; git status --short | head; git log --oneline | head -5; grep -rln "EscapeBridge\|TransactionalMessageBridge\|TransactionalMessageServiceImpl\|EndTransactionProcessor\|isEnableSlaveActingMaster\|TransactionalMessageCheckService" --include=*.java . ; cat broker/src/main/java/org/apache/rocketmq/broker/failover/EscapeBridge.java
~~~

**Result 1**

~~~
exit code 0, 0.8s
 M pom.xml
613d483a1 fix-ysc：修复文件预热 (#4903)
d40765db4 [ISSUE #5138] Do not throw exception in order producer demo (#5185)
acf4d8b2b [ISSUE #5051]Remove GroupCommitService#run synchronized code chunk (#5052)
adb83ca09 [ISSUE #5179] Math.abs() method call redundant, judgment and repeated assignment   (#5181)
a06a7d073 fix NPE in AclUtils#combineBytes (#5178)
./common/src/main/java/org/apache/rocketmq/common/BrokerConfig.java
./proxy/src/main/java/org/apache/rocketmq/proxy/service/message/LocalMessageService.java
./proxy/src/test/java/org/apache/rocketmq/proxy/service/message/LocalMessageServiceTest.java
./container/src/main/java/org/apache/rocketmq/container/InnerBrokerController.java
./container/src/test/java/org/apache/rocketmq/container/BrokerPreOnlineTest.java
./broker/src/main/java/org/apache/rocketmq/broker/schedule/ScheduleMessageService.java
./broker/src/main/java/org/apache/rocketmq/broker/transaction/queue/TransactionalMessageServiceImpl.java
./broker/src/main/java/org/apache/rocketmq/broker/transaction/queue/TransactionalMessageBridge.java
./broker/src/main/java/org/apache/rocketmq/broker/transaction/TransactionalMessageCheckService.java
./broker/src/main/java/org/apache/rocketmq/broker/failover/EscapeBridge.java
./broker/src/main/java/org/apache/rocketmq/broker/processor/AckMessageProcessor.java
./broker/src/main/java/org/apache/rocketmq/broker/processor/SendMessageProcessor.java
./broker/src/main/java/org/apache/rocketmq/broker/processor/EndTransactionProcessor.java
./broker/src/main/java/org/apache/rocketmq/broker/processor/ChangeInvisibleTimeProcessor.java
./broker/src/main/java/org/apache/rocketmq/broker/processor/PopReviveService.java
./broker/src/main/java/org/apache/rocketmq/broker/processor/PopBufferMergeService.java
./broker/src/main/java/org/apache/rocketmq/broker/BrokerController.java
./broker/src/main/java/org/apache/rocketmq/broker/topic/TopicRouteInfoManager.java
./broker/src/test/java/org/apache/rocketmq/broker/schedule/ScheduleMessageServiceTest.java
./broker/src/test/java/org/apache/rocketmq/broker/transaction/queue/TransactionalMessageBridgeTest.java
./broker/src/test/java/org/apache/rocketmq/broker/transaction/queue/TransactionalMessageServiceImplTest.java
./broker/src/test/java/org/apache/rocketmq/broker/failover/EscapeBridgeTest.java
./broker/src/test/java/org/apache/rocketmq/broker/processor/EndTransactionProcessorTest.java
./broker/src/test/java/org/apache/rocketmq/broker/processor/AckMessageProcessorTest.java
./broker/src/test/java/org/apache/rocketmq/broker/processor/ChangeInvisibleTimeProcessorTest.java
./broker/src/test/java/org/apache/rocketmq/broker/util/TransactionalMessageServiceImpl.java
./store/src/main/java/org/apache/rocketmq/store/timer/TimerMessageStore.java
./store/src/main/java/org/apache/rocketmq/store/CommitLog.java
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

package org.apache.rocketmq.broker.failover;

import java.nio.ByteBuffer;
import java.util.ArrayList;
import java.util.List;
import java.util.concurrent.BlockingQueue;
import java.util.concurrent.CompletableFuture;
import java.util.concurrent.ExecutorService;

import java.util.concurrent.LinkedBlockingQueue;
import java.util.concurrent.ThreadPoolExecutor;
import java.util.concurrent.TimeUnit;
import org.apache.commons.lang3.StringUtils;
import org.apache.rocketmq.broker.BrokerController;
import org.apache.rocketmq.client.consumer.PullResult;
import org.apache.rocketmq.client.consumer.PullStatus;
import org.apache.rocketmq.client.exception.MQBrokerException;
import org.apache.rocketmq.client.impl.producer.TopicPublishInfo;
import org.apache.rocketmq.client.producer.SendResult;
import org.apache.rocketmq.client.producer.SendStatus;
import org.apache.rocketmq.common.MixAll;
import org.apache.rocketmq.common.ThreadFactoryImpl;
import org.apache.rocketmq.common.constant.LoggerName;
import org.apache.rocketmq.common.message.MessageConst;
import org.apache.rocketmq.common.message.MessageDecoder;
import org.apache.rocketmq.common.message.MessageExt;
import org.apache.rocketmq.common.message.MessageExtBrokerInner;
import org.apache.rocketmq.common.message.MessageQueue;
import org.apache.rocketmq.logging.InternalLogger;
import org.apache.rocketmq.logging.InternalLoggerFactory;
import org.apache.rocketmq.remoting.exception.RemotingException;
import org.apache.rocketmq.store.GetMessageResult;
import org.apache.rocketmq.store.MessageStore;
import org.apache.rocketmq.store.PutMessageResult;
import org.apache.rocketmq.store.PutMessageStatus;

public class EscapeBridge {
    protected static final InternalLogger LOG = InternalLoggerFactory.getLogger(LoggerName.BROKER_LOGGER_NAME);
    private static final long SEND_TIMEOUT = 3000L;
    private static final long DEFAULT_PULL_TIMEOUT_MILLIS = 1000 * 10L;
    private final String innerProducerGroupName;
    private final String innerConsumerGroupName;

    private final BrokerController brokerController;

    private ExecutorService defaultAsyncSenderExecutor;

    public EscapeBridge(BrokerController brokerController) {
        this.brokerController = brokerController;
        this.innerProducerGroupName = "InnerProducerGroup_" + brokerController.getBrokerConfig().getBrokerName() + "_" + brokerController.g
...[4121 characters omitted]...
ker exception, MsgId: %s, RT: %sms, Broker: %s",
                messageExt.getMsgId(), System.currentTimeMillis() - beginTimestamp, mqSelected), e);
        } catch (InterruptedException e) {
            LOG.error(String.format("putMessageToRemoteBroker interrupted, MsgId: %s, RT: %sms, Broker: %s",
                messageExt.getMsgId(), System.currentTimeMillis() - beginTimestamp, mqSelected), e);
            Thread.currentThread().interrupt();
        }

        return null;
    }

    public CompletableFuture<PutMessageResult> asyncPutMessage(MessageExtBrokerInner messageExt) {
        BrokerController masterBroker = this.brokerController.peekMasterBroker();
        if (masterBroker != null) {
            return masterBroker.getMessageStore().asyncPutMessage(messageExt);
        } else if (this.brokerController.getBrokerConfig().isEnableSlaveActingMaster()
            && this.brokerController.getBrokerConfig().isEnableRemoteEscape()) {
            try {
                messageExt.setWaitStoreMsgOK(false);

                final TopicPublishInfo topicPublishInfo = this.brokerController.getTopicRouteInfoManager().tryToFindTopicPublishInfo(messageExt.getTopic());
                final String producerGroup = getProducerGroup(messageExt);

                final MessageQueue mqSelected = topicPublishInfo.selectOneMessageQueue();
                messageExt.setQueueId(mqSelected.getQueueId());

                final String brokerNameToSend = mqSelected.getBrokerName();
                final String brokerAddrToSend = this.brokerController.getTopicRouteInfoManager().findBrokerAddressInPublish(brokerNameToSend);
                final CompletableFuture<SendResult> future = this.brokerController.getBrokerOuterAPI().sendMessageToSpecificBrokerAsync(brokerAddrToSend,
                    brokerNameToSend, messageExt,
                    producerGroup, SEND_TIMEOUT);

                return future.exceptionally(throwable -> null)
                    .thenApplyAsync(sendResult -> transformSendResult2PutResult(sendResult), this.defaultAsyncSenderExecutor)
                    .exceptionally(throwable -> transformSendResult2PutResult(null));

            } catch (Exception e) {
                LOG.error("sendMessageInFailover to remote failed", e);
                return CompletableFuture.completedFuture(new PutMessageResult(PutMessageStatus.PUT_TO_REMOTE_BROKER_FAIL, null, true));
            }
        } else {
            LOG.warn("Put message failed, enableSlaveActingMaster={}, enableRemoteEscape={}.",
                this.brokerController.getBrokerConfig().isEnableSlaveActingMaster(), this.brokerController.getBrokerConfig().isEnableRemoteEscape());
            return CompletableFuture.completedFuture(new PutMessageResult(PutMessageStatus.SERVICE_NOT_AVAILABLE, null));
        }
    }


    private String getProducerGroup(MessageExtBrokerInner messageExt) {
        if (null == messageExt) {
            return this.innerProducerGroupName;
        }
        String producerGroup = messageExt.getProperty(MessageConst.PROPERTY_PRODUCER_GROUP);
        if (StringUtils.isEmpty(producerGroup)) {
            producerGroup = this.innerProducerGroupName;
        }
        return producerGroup;
    }


    public PutMessageResult putMessageToSpecificQueue(MessageExtBrokerInner messageExt) {
        BrokerController masterBroker = this.brokerController.peekMasterBroker();
        if (masterBroker != null) {
            return masterBroker.getMessageStore().putMessage(messageExt);
        } else if (this.brokerController.getBrokerConfig().isEnableSlaveActingMaster()
            && this.brokerController.getBrokerConfig().isEnableRemoteEscape()) {
            try {
                messageExt.setWaitStoreMsgOK(false);

                final TopicPublishInfo topicPublishInfo = this.brokerController.getTopicRouteInfoManager().tryToFindTopicPublishInfo(messageExt.getTopic());
                List<MessageQueue> mqs = topicPublishInfo.getMessageQueueList();

                if (null == mqs || mqs.isEmpty()) {
                    return new PutMessageResult(PutMessageStatus.PUT_TO_REMOTE_BROKER_FAIL, null, true);
                }

                String id = messageExt.getTopic() + messageExt.getStoreHost();
                final int index = Math.floorMod(id.hashCode(), mqs.size());

                MessageQueue mq = mqs.get(index);
                messageExt.setQueueId(mq.getQueueId());

                String brokerNameToSend = mq.getBrokerName();
                String brokerAddrToSend = this.brokerController.getTopicRouteInfoManager().findBrokerAddressInPublish(brokerNameToSend);
                final SendResult sendResult = this.brokerController.getBrokerOuterAPI().sendMessageToSpecificBroker(
                    brokerAddrToSend, brokerNameToSend,
                    messageExt, this.getProducerGroup(messageExt), SEND_TIMEOUT);

                return transformSendResult2PutResult(sendResult);
            } catch (Exception e) {
                LOG.error("sendMessageInFailover to remote failed", e);
                return new PutMessageResult(PutMessageStatus.PUT_TO_REMOTE_BROKER_FAIL, null, true);
            }
        } else {
            LOG.warn("Put message to specific queue failed, enableSlaveActingMaster={}, enableRemoteEscape={}.",
                this.brokerController.getBrokerConfig().isEnableSlaveActingMaster(), this.brokerController.getBrokerConfig().isEnableRemoteEscape());
            return new PutMessageResult(PutMessageStatus.SERVICE_NOT_AVAILABLE, null);
        }
    }

    private PutMessageResult transformSendResult2PutResult(SendResult sendResult) {
        if (sendResult == null) {
            return new PutMessageResult(PutMessageStatus.PUT_TO_REMOTE_BROKER_FAIL, null, true);
        }
        switch (sendResult.getSendStatus()) {
            case SEND_OK:
                return new PutMessageResult(PutMessageStatus.PUT_OK, null, true);
            case SLAVE_NOT_AVAILABLE:
                return new PutMessageResult(PutMessageStatus.SLAVE_NOT_AVAILABLE, null, true);
            case FLUSH_DISK_TIMEOUT:
                return new PutMessageResult(PutMessageStatus.FLUSH_DISK_TIMEOUT, null, true);
            case FLUSH_SLAVE_TIMEOUT:
                return new PutMessageResult(PutMessageStatus.FLUSH_SLAVE_TIMEOUT, null, true);
            default:
                return new PutMessageResult(PutMessageStatus.PUT_TO_REMOTE_BROKER_FAIL, null, true);
        }
    }

    public MessageExt getMessage(String topic, long offset, int queueId, String brokerName) {
        MessageStore messageStore = brokerController.getMessageStoreByBrokerName(brokerName);
        if (messageStore != null) {
            final GetMessageResult getMessageTmpResult = messageStore.getMessage(innerConsumerGroupName, topic, queueId, offset, 1, null);
            if (getMessageTmpResult == null) {
                LOG.warn("getMessageResult is null , innerConsumerGroupName {}, topic {}, offset {}, queueId {}", innerConsumerGroupName, topic, offset, queueId);
                return null;
            }
            List<MessageExt> list = decodeMsgList(getMessageTmpResult);
            if (list == null || list.isEmpty()) {
                LOG.warn("Can not get msg , topic {}, offset {}, queueId {}, result is {}", topic, offset, queueId, getMessageTmpResult);
                return null;
            } else {
                return list.get(0);
            }
        } else {
            return getMessageFromRemote(topic, offset, queueId, brokerName);
        }
    }

    protected List<MessageExt> decodeMsgList(GetMessageResult getMessageResult) {
        List<MessageExt> foundList = new ArrayList<>();
        try {
            List<ByteBuffer> messageBufferList = getMessageResult.getMessageBufferList();
            if (messageBufferList != null) {
                for (int i = 0; i < messageBufferList.size(); i++) {
                    ByteBuffer bb = messageBufferList.get(i);
                    if (bb == null) {
                        LOG.error("bb is null {}", getMessageResult);
                        continue;
                    }
                    MessageExt msgExt = MessageDecoder.decode(bb);
                    if (msgExt == null) {
                        LOG.error("decode msgExt is null {}", getMessageResult);
                        continue;
                    }
                    // use CQ offset, not offset in Message
                    msgExt.setQueueOffset(getMessageResult.getMessageQueueOffset().get(i));
                    foundList.add(msgExt);
                }
            }
        } finally {
            getMessageResult.release();
        }

        return foundList;
    }

    protected MessageExt getMessageFromRemote(String topic, long offset, int queueId, String brokerName) {
        try {
            String brokerAddr = this.brokerController.getTopicRouteInfoManager().findBrokerAddressInSubscribe(brokerName, MixAll.MASTER_ID, false);
            if (null == brokerAddr) {
                this.brokerController.getTopicRouteInfoManager().updateTopicRouteInfoFromNameServer(topic, true, false);
                brokerAddr = this.brokerController.getTopicRouteInfoManager().findBrokerAddressInSubscribe(brokerName, MixAll.MASTER_ID, false);

                if (null == brokerAddr) {
                    LOG.warn("can't find broker address for topic {}", topic);
                    return null;
                }
            }

            PullResult pullResult = this.brokerController.getBrokerOuterAPI().pullMessageFromSpecificBroker(brokerName,
                brokerAddr, this.innerConsumerGroupName, topic, queueId, offset, 1, DEFAULT_PULL_TIMEOUT_MILLIS);

            if (pullResult.getPullStatus().equals(PullStatus.FOUND)) {
                return pullResult.getMsgFoundList().get(0);
            }
        } catch (Exception e) {
            LOG.error("Get message from remote failed.", e);
        }

        return null;
    }

}

~~~

#### 2. bash

~~~
cd /testbed/broker/src/main/java/org/apache/rocketmq/broker; cat transaction/queue/TransactionalMessageServiceImpl.java transaction/queue/TransactionalMessageBridge.java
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
package org.apache.rocketmq.broker.transaction.queue;

import org.apache.rocketmq.broker.transaction.AbstractTransactionalMessageCheckListener;
import org.apache.rocketmq.broker.transaction.OperationResult;
import org.apache.rocketmq.broker.transaction.TransactionalMessageService;
import org.apache.rocketmq.client.consumer.PullResult;
import org.apache.rocketmq.client.consumer.PullStatus;
import org.apache.rocketmq.common.constant.LoggerName;
import org.apache.rocketmq.common.message.MessageConst;
import org.apache.rocketmq.common.message.MessageExt;
import org.apache.rocketmq.common.message.MessageQueue;
import org.apache.rocketmq.common.protocol.ResponseCode;
import org.apache.rocketmq.common.protocol.header.EndTransactionRequestHeader;
import org.apache.rocketmq.common.topic.TopicValidator;
import org.apache.rocketmq.logging.InternalLogger;
import org.apache.rocketmq.logging.InternalLoggerFactory;
import org.apache.rocketmq.common.message.MessageExtBrokerInner;
import org.apache.rocketmq.store.PutMessageResult;
import org.apache.rocketmq.store.PutMessageStatus;

import java.util.ArrayList;
import java.util.Collections;
import java.util.Date;
import java.util.HashMap;
import java.util.List;
import java.util.Set;
import java.util.concurrent.CompletableFuture;
import java.util.concurrent.ConcurrentHashMap;

public class TransactionalMessageServiceImpl implements TransactionalMessageService {
    private static final InternalLogger log = InternalLoggerFactory.getLogger(LoggerName.TRANSACTION_LOGGER_NAME);

    private TransactionalMessageBridge transactionalMessageBridge;

    private static final int PULL_MSG_RETRY_NUMBER = 1;

    private static final int MAX_PROCESS_TIME_LIMIT = 60000;

    private static final int MAX_RETRY_COUNT_WHEN_HALF_NULL = 1;

    public TransactionalMessageServiceImpl(TransactionalMessageBridge transactionBridge) {
        this.transactionalMessageBridge = transactionBridge;
    }

    private ConcurrentHashMap<MessageQueue, MessageQueue> opQueueMap = new ConcurrentHashMap<>();

    @Override
    public CompletableFuture<PutMessageResult> asyncPrepareMessage(MessageExtBrokerInner messageInner) {
        return transactionalMessageBridge.asyncPutHalfMessage(messageInner);
    }

    @Override
    public PutMessageResult prepareMessage(MessageExtBrokerInner messageInner) {
        return transactionalMessageBridge.putHalfMessage(messageInner);
    }

    private boolean needDiscard(MessageExt msgExt, int transactionCheckMax) {
        String checkTimes = msgExt.getProperty(MessageConst.PROPERTY_TRANSACTION_CHECK_TIMES);
        int checkTime = 1;
        if (null != checkTimes) {
            checkTime = getInt(checkTimes);
            if (checkTime >= transactionCheckMax) {
                return true;
            } else {
                checkTime++;
            }
        }
        msgExt.putUserProperty(MessageConst.PROPERTY_TRANSACTION_CHECK_TIMES, String.valueOf(checkTime));
        return false;
    }

    private boolean needSkip(MessageExt msgExt) {
        long valueOfCurrentMinusBorn = System.currentTimeMillis() - msgExt.getBornTimestamp();
        if (valueOfCurrentMinusBorn
            > transactionalMessageBridge.getBrokerController().getMessageStoreConfig().getFileReservedTime()
            * 3600L * 1000) {
            log.info("Half message exceed file reserved time ,so skip it.messageId {},bornTime {}",
                msgExt.getMsgId(), msgExt.getBornTimestamp());
            return true;
        }
        return false;
    }

    private boolean putBackHalfMsgQueue(MessageExt msgExt, long offset) {
        PutMessageResult putMessageResult = putBackToHalfQueueReturnResult(msgExt);
        if (putMessageResult != null
            && putMessageResult.getPutMessageStatus() == PutMessageStatus.PUT_OK) {
            msgExt.setQueueOffset(
                putMessageResult.getAppendMessageResult().getLogicsOffset());
            msgExt.setCommitLogOffset(
                putMessageResult.getAppendMessageResult().getWroteOffset());
            msgExt.setMsgId(putMessageResult.getAppendMessageResult().getMsgId());
            log.debug(
                "Send check message, the offset={} restored in queueOffset={} "
                    + "commitLogOffset={} "
                    + "newMsgId={} realMsgId={} topic={}",
                offset, msgExt.getQueueOffset(), msgExt.getCommitLogOffset(), msgExt.getMsgId(),
                msgExt.getUserProperty(MessageConst.PROPERTY_UNIQ_CLIENT_MESSAGE_ID_KEYIDX),
                msgExt.getTopic());
            return true;
        } else {
            log.error(
                "PutBackToHalfQueueReturnResult write failed, topic: {}, queueId: {}, "
                    + "msgId: {}",
                msgExt.getTopic(), msgExt.getQueueId(), msgExt.getMsgId());
            return false;
        }
    }

    @Override
    public void check(long transactionTimeout, int transactionCheckMax,
        AbstractTransactionalMessageCheckListener listener) {
        try {
            String topic = TopicValidator.RMQ_SYS_TRANS_HALF_TOPIC;
            Set<MessageQueue> msgQueues = transactionalMessageBridge.fetchMessageQueues(topic);

...[22635 characters omitted]...
rokerController.getBrokerStatsManager().incBrokerGetNums(getMessageResult.getMessageCount());
                    if (foundList == null || foundList.size() == 0) {
                        break;
                    }
                    this.brokerController.getBrokerStatsManager().recordDiskFallBehindTime(group, topic, queueId,
                        this.brokerController.getMessageStore().now() - foundList.get(foundList.size() - 1)
                            .getStoreTimestamp());
                    break;
                case NO_MATCHED_MESSAGE:
                    pullStatus = PullStatus.NO_MATCHED_MSG;
                    LOGGER.warn("No matched message. GetMessageStatus={}, topic={}, groupId={}, requestOffset={}",
                        getMessageResult.getStatus(), topic, group, offset);
                    break;
                case NO_MESSAGE_IN_QUEUE:
                case OFFSET_OVERFLOW_ONE:
                    pullStatus = PullStatus.NO_NEW_MSG;
                    LOGGER.warn("No new message. GetMessageStatus={}, topic={}, groupId={}, requestOffset={}",
                        getMessageResult.getStatus(), topic, group, offset);
                    break;
                case MESSAGE_WAS_REMOVING:
                case NO_MATCHED_LOGIC_QUEUE:
                case OFFSET_FOUND_NULL:
                case OFFSET_OVERFLOW_BADLY:
                case OFFSET_TOO_SMALL:
                    pullStatus = PullStatus.OFFSET_ILLEGAL;
                    LOGGER.warn("Offset illegal. GetMessageStatus={}, topic={}, groupId={}, requestOffset={}",
                        getMessageResult.getStatus(), topic, group, offset);
                    break;
                default:
                    assert false;
                    break;
            }

            return new PullResult(pullStatus, getMessageResult.getNextBeginOffset(), getMessageResult.getMinOffset(),
                getMessageResult.getMaxOffset(), foundList);

        } else {
            LOGGER.error("Get message from store return null. topic={}, groupId={}, requestOffset={}", topic, group,
                offset);
            return null;
        }
    }

    private List<MessageExt> decodeMsgList(GetMessageResult getMessageResult) {
        List<MessageExt> foundList = new ArrayList<>();
        try {
            List<ByteBuffer> messageBufferList = getMessageResult.getMessageBufferList();
            for (ByteBuffer bb : messageBufferList) {
                MessageExt msgExt = MessageDecoder.decode(bb, true, false);
                if (msgExt != null) {
                    foundList.add(msgExt);
                }
            }

        } finally {
            getMessageResult.release();
        }

        return foundList;
    }

    public PutMessageResult putHalfMessage(MessageExtBrokerInner messageInner) {
        return store.putMessage(parseHalfMessageInner(messageInner));
    }

    public CompletableFuture<PutMessageResult> asyncPutHalfMessage(MessageExtBrokerInner messageInner) {
        return store.asyncPutMessage(parseHalfMessageInner(messageInner));
    }

    private MessageExtBrokerInner parseHalfMessageInner(MessageExtBrokerInner msgInner) {
        MessageAccessor.putProperty(msgInner, MessageConst.PROPERTY_REAL_TOPIC, msgInner.getTopic());
        MessageAccessor.putProperty(msgInner, MessageConst.PROPERTY_REAL_QUEUE_ID,
            String.valueOf(msgInner.getQueueId()));
        msgInner.setSysFlag(
            MessageSysFlag.resetTransactionValue(msgInner.getSysFlag(), MessageSysFlag.TRANSACTION_NOT_TYPE));
        msgInner.setTopic(TransactionalMessageUtil.buildHalfTopic());
        msgInner.setQueueId(0);
        msgInner.setPropertiesString(MessageDecoder.messageProperties2String(msgInner.getProperties()));
        return msgInner;
    }

    public boolean putOpMessage(MessageExt messageExt, String opType) {
        MessageQueue messageQueue = new MessageQueue(messageExt.getTopic(),
            this.brokerController.getBrokerConfig().getBrokerName(), messageExt.getQueueId());
        if (TransactionalMessageUtil.REMOVETAG.equals(opType)) {
            return addRemoveTagInTransactionOp(messageExt, messageQueue);
        }
        return true;
    }

    public PutMessageResult putMessageReturnResult(MessageExtBrokerInner messageInner) {
        LOGGER.debug("[BUG-TO-FIX] Thread:{} msgID:{}", Thread.currentThread().getName(), messageInner.getMsgId());
        return store.putMessage(messageInner);
    }

    public boolean putMessage(MessageExtBrokerInner messageInner) {
        PutMessageResult putMessageResult = store.putMessage(messageInner);
        if (putMessageResult != null
            && putMessageResult.getPutMessageStatus() == PutMessageStatus.PUT_OK) {
            return true;
        } else {
            LOGGER.error("Put message failed, topic: {}, queueId: {}, msgId: {}",
                messageInner.getTopic(), messageInner.getQueueId(), messageInner.getMsgId());
            return false;
        }
    }

    public MessageExtBrokerInner renewImmunityHalfMessageInner(MessageExt msgExt) {
        MessageExtBrokerInner msgInner = renewHalfMessageInner(msgExt);
        String queueOffsetFromPrepare = msgExt.getUserProperty(MessageConst.PROPERTY_TRANSACTION_PREPARED_QUEUE_OFFSET);
        if (null != queueOffsetFromPrepare) {
            MessageAccessor.putProperty(msgInner, MessageConst.PROPERTY_TRANSACTION_PREPARED_QUEUE_OFFSET,
                String.valueOf(queueOffsetFromPrepare));
        } else {
            MessageAccessor.putProperty(msgInner, MessageConst.PROPERTY_TRANSACTION_PREPARED_QUEUE_OFFSET,
                String.valueOf(msgExt.getQueueOffset()));
        }

        msgInner.setPropertiesString(MessageDecoder.messageProperties2String(msgInner.getProperties()));

        return msgInner;
    }

    public MessageExtBrokerInner renewHalfMessageInner(MessageExt msgExt) {
        MessageExtBrokerInner msgInner = new MessageExtBrokerInner();
        msgInner.setTopic(msgExt.getTopic());
        msgInner.setBody(msgExt.getBody());
        msgInner.setQueueId(msgExt.getQueueId());
        msgInner.setMsgId(msgExt.getMsgId());
        msgInner.setSysFlag(msgExt.getSysFlag());
        msgInner.setTags(msgExt.getTags());
        msgInner.setTagsCode(MessageExtBrokerInner.tagsString2tagsCode(msgInner.getTags()));
        MessageAccessor.setProperties(msgInner, msgExt.getProperties());
        msgInner.setPropertiesString(MessageDecoder.messageProperties2String(msgExt.getProperties()));
        msgInner.setBornTimestamp(msgExt.getBornTimestamp());
        msgInner.setBornHost(msgExt.getBornHost());
        msgInner.setStoreHost(msgExt.getStoreHost());
        msgInner.setWaitStoreMsgOK(false);
        return msgInner;
    }

    private MessageExtBrokerInner makeOpMessageInner(Message message, MessageQueue messageQueue) {
        MessageExtBrokerInner msgInner = new MessageExtBrokerInner();
        msgInner.setTopic(message.getTopic());
        msgInner.setBody(message.getBody());
        msgInner.setQueueId(messageQueue.getQueueId());
        msgInner.setTags(message.getTags());
        msgInner.setTagsCode(MessageExtBrokerInner.tagsString2tagsCode(msgInner.getTags()));
        msgInner.setSysFlag(0);
        MessageAccessor.setProperties(msgInner, message.getProperties());
        msgInner.setPropertiesString(MessageDecoder.messageProperties2String(message.getProperties()));
        msgInner.setBornTimestamp(System.currentTimeMillis());
        msgInner.setBornHost(this.storeHost);
        msgInner.setStoreHost(this.storeHost);
        msgInner.setWaitStoreMsgOK(false);
        MessageClientIDSetter.setUniqID(msgInner);
        return msgInner;
    }

    private TopicConfig selectTopicConfig(String topic) {
        TopicConfig topicConfig = brokerController.getTopicConfigManager().selectTopicConfig(topic);
        if (topicConfig == null) {
            topicConfig = this.brokerController.getTopicConfigManager().createTopicInSendMessageBackMethod(
                topic, 1, PermName.PERM_WRITE | PermName.PERM_READ, 0);
        }
        return topicConfig;
    }

    /**
     * Use this function while transaction msg is committed or rollback write a flag 'd' to operation queue for the
     * msg's offset
     *
     * @param prepareMessage Half message
     * @param messageQueue Half message queue
     * @return This method will always return true.
     */
    private boolean addRemoveTagInTransactionOp(MessageExt prepareMessage, MessageQueue messageQueue) {
        Message message = new Message(TransactionalMessageUtil.buildOpTopic(), TransactionalMessageUtil.REMOVETAG,
            String.valueOf(prepareMessage.getQueueOffset()).getBytes(TransactionalMessageUtil.CHARSET));
        writeOp(message, messageQueue);
        return true;
    }

    private void writeOp(Message message, MessageQueue mq) {
        MessageQueue opQueue;
        if (opQueueMap.containsKey(mq)) {
            opQueue = opQueueMap.get(mq);
        } else {
            opQueue = getOpQueueByHalf(mq);
            MessageQueue oldQueue = opQueueMap.putIfAbsent(mq, opQueue);
            if (oldQueue != null) {
                opQueue = oldQueue;
            }
        }
        if (opQueue == null) {
            opQueue = new MessageQueue(TransactionalMessageUtil.buildOpTopic(), mq.getBrokerName(), mq.getQueueId());
        }
        putMessage(makeOpMessageInner(message, opQueue));
    }

    private MessageQueue getOpQueueByHalf(MessageQueue halfMQ) {
        MessageQueue opQueue = new MessageQueue();
        opQueue.setTopic(TransactionalMessageUtil.buildOpTopic());
        opQueue.setBrokerName(halfMQ.getBrokerName());
        opQueue.setQueueId(halfMQ.getQueueId());
        return opQueue;
    }

    public MessageExt lookMessageByOffset(final long commitLogOffset) {
        return this.store.lookMessageByOffset(commitLogOffset);
    }

    public BrokerController getBrokerController() {
        return brokerController;
    }
}

~~~

#### 3. bash

~~~
cd /testbed/broker/src/main/java/org/apache/rocketmq/broker; cat processor/EndTransactionProcessor.java transaction/TransactionalMessageCheckService.java transaction/TransactionalMessageService.java; ls -R transaction /testbed/broker/src/test/java/org/apache/rocketmq/broker/{transaction,failover}
~~~

**Result 3**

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
package org.apache.rocketmq.broker.processor;

import io.netty.channel.ChannelHandlerContext;
import org.apache.rocketmq.broker.BrokerController;
import org.apache.rocketmq.broker.transaction.OperationResult;
import org.apache.rocketmq.common.TopicFilterType;
import org.apache.rocketmq.common.constant.LoggerName;
import org.apache.rocketmq.common.message.MessageAccessor;
import org.apache.rocketmq.common.message.MessageConst;
import org.apache.rocketmq.common.message.MessageDecoder;
import org.apache.rocketmq.common.message.MessageExt;
import org.apache.rocketmq.common.protocol.ResponseCode;
import org.apache.rocketmq.common.protocol.header.EndTransactionRequestHeader;
import org.apache.rocketmq.common.sysflag.MessageSysFlag;
import org.apache.rocketmq.logging.InternalLogger;
import org.apache.rocketmq.logging.InternalLoggerFactory;
import org.apache.rocketmq.remoting.common.RemotingHelper;
import org.apache.rocketmq.remoting.exception.RemotingCommandException;
import org.apache.rocketmq.remoting.netty.NettyRequestProcessor;
import org.apache.rocketmq.remoting.protocol.RemotingCommand;
import org.apache.rocketmq.common.message.MessageExtBrokerInner;
import org.apache.rocketmq.store.PutMessageResult;
import org.apache.rocketmq.store.config.BrokerRole;

/**
 * EndTransaction processor: process commit and rollback message
 */
public class EndTransactionProcessor implements NettyRequestProcessor {
    private static final InternalLogger LOGGER = InternalLoggerFactory.getLogger(LoggerName.TRANSACTION_LOGGER_NAME);
    private final BrokerController brokerController;

    public EndTransactionProcessor(final BrokerController brokerController) {
        this.brokerController = brokerController;
    }

    @Override
    public RemotingCommand processRequest(ChannelHandlerContext ctx, RemotingCommand request) throws
        RemotingCommandException {
        final RemotingCommand response = RemotingCommand.createResponseCommand(null);
        final EndTransactionRequestHeader requestHeader =
            (EndTransactionRequestHeader) request.decodeCommandCustomHeader(EndTransactionRequestHeader.class);
        LOGGER.debug("Transaction request:{}", requestHeader);
        if (BrokerRole.SLAVE == brokerController.getMessageStoreConfig().getBrokerRole()) {
            response.setCode(ResponseCode.SLAVE_NOT_AVAILABLE);
            LOGGER.warn("Message store is slave mode, so end transaction is forbidden. ");
            return response;
        }

        if (requestHeader.getFromTransactionCheck()) {
            switch (requestHeader.getCommitOrRollback()) {
                case MessageSysFlag.TRANSACTION_NOT_TYPE: {
                    LOGGER.warn("Check producer[{}] transaction state, but it's pending status."
                            + "RequestHeader: {} Remark: {}",
                        RemotingHelper.parseChannelRemoteAddr(ctx.channel()),
                        requestHeader.toString(),
                        request.getRemark());
                    return null;
                }

                case MessageSysFlag.TRANSACTION_COMMIT_TYPE: {
                    LOGGER.warn("Check producer[{}] transaction state, the producer commit the message."
                            + "RequestHeader: {} Remark: {}",
                        RemotingHelper.parseChannelRemoteAddr(ctx.channel()),
                        requestHeader.toString(),
                        request.getRemark());

                    break;
                }

                case MessageSysFlag.TRANSACTION_ROLLBACK_TYPE: {
                    LOGGER.warn("Check producer[{}] transaction state, the producer rollback the message."
                            + "RequestHeader: {} Remark: {}",
                        RemotingHelper.parseChannelRemoteAddr(ctx.channel()),
                        requestHeader.toString(),
                        request.getRemark());
                    break;
                }
                default:
                    return null;
            }
        } else {
            switch (requestHeader.getCommitOrRollback()) {
                case MessageSysFlag.TRANSACTION_NOT_TYPE: {
                    LOGGER.warn("The producer[{}] end transaction in sending message,  and it's pending status."
                            + "RequestHeader: {} Remark: {}",
                        RemotingHelper.parseChannelRemoteAddr(ctx.channel()),
                        requestHeader.toString(),
                        request.getRemark());
                    return null;
                }

                case MessageSysFlag.TRANSACTION_COMMIT_TYPE: {
                    break;
                }

                case MessageSysFlag.TRANSACTION_ROLLBACK_TYPE: {
                    LOGGER.warn("The producer[{}] end transaction in sending message, rollback the message."
                            + "RequestHeader: {} Remark: {}",
                        RemotingHelper.parseChannelRemoteAddr(ctx.channel()),
                        requestHeader.toString(),
                        request.getRemark());
                    break;
                }
                default:
                    return null;
            }
        }

...[6653 characters omitted]...
s.brokerController.getMessageStoreConfig().getMaxMessageSize()));
                    break;
                case SERVICE_NOT_AVAILABLE:
                    response.setCode(ResponseCode.SERVICE_NOT_AVAILABLE);
                    response.setRemark("Service not available now.");
                    break;
                case OS_PAGE_CACHE_BUSY:
                    response.setCode(ResponseCode.SYSTEM_ERROR);
                    response.setRemark("OS page cache busy, please try another machine");
                    break;
                case WHEEL_TIMER_MSG_ILLEGAL:
                    response.setCode(ResponseCode.MESSAGE_ILLEGAL);
                    response.setRemark(String.format("timer message illegal, the delay time should not be bigger than the max delay %dms; or if set del msg, the delay time should be bigger than the current time",
                        this.brokerController.getMessageStoreConfig().getTimerMaxDelaySec() * 1000));
                    break;
                case WHEEL_TIMER_FLOW_CONTROL:
                    response.setCode(ResponseCode.SYSTEM_ERROR);
                    response.setRemark(String.format("timer message is under flow control, max num limit is %d or the current value is greater than %d and less than %d, trigger random flow control",
                        this.brokerController.getMessageStoreConfig().getTimerCongestNumEachSlot() * 2L, this.brokerController.getMessageStoreConfig().getTimerCongestNumEachSlot(), this.brokerController.getMessageStoreConfig().getTimerCongestNumEachSlot() * 2L));
                    break;
                case WHEEL_TIMER_NOT_ENABLE:
                    response.setCode(ResponseCode.SYSTEM_ERROR);
                    response.setRemark(String.format("accurate timer message is not enabled, timerWheelEnable is %s",
                        this.brokerController.getMessageStoreConfig().isTimerWheelEnable()));
                case UNKNOWN_ERROR:
                    response.setCode(ResponseCode.SYSTEM_ERROR);
                    response.setRemark("UNKNOWN_ERROR");
                    break;
                case IN_SYNC_REPLICAS_NOT_ENOUGH:
                    response.setCode(ResponseCode.SYSTEM_ERROR);
                    response.setRemark("in-sync replicas not enough");
                    break;
                case PUT_TO_REMOTE_BROKER_FAIL:
                    response.setCode(ResponseCode.SYSTEM_ERROR);
                    response.setRemark("put to remote broker fail");
                    break;
                default:
                    response.setCode(ResponseCode.SYSTEM_ERROR);
                    response.setRemark("UNKNOWN_ERROR DEFAULT");
                    break;
            }
            return response;
        } else {
            response.setCode(ResponseCode.SYSTEM_ERROR);
            response.setRemark("store putMessage return null");
        }
        return response;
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
package org.apache.rocketmq.broker.transaction;

import org.apache.rocketmq.broker.BrokerController;
import org.apache.rocketmq.common.ServiceThread;
import org.apache.rocketmq.common.constant.LoggerName;
import org.apache.rocketmq.logging.InternalLogger;
import org.apache.rocketmq.logging.InternalLoggerFactory;

public class TransactionalMessageCheckService extends ServiceThread {
    private static final InternalLogger log = InternalLoggerFactory.getLogger(LoggerName.TRANSACTION_LOGGER_NAME);

    private BrokerController brokerController;

    public TransactionalMessageCheckService(BrokerController brokerController) {
        this.brokerController = brokerController;
    }

    @Override
    public String getServiceName() {
        if (brokerController != null && brokerController.getBrokerConfig().isInBrokerContainer()) {
            return brokerController.getBrokerIdentity().getLoggerIdentifier() + TransactionalMessageCheckService.class.getSimpleName();
        }
        return TransactionalMessageCheckService.class.getSimpleName();
    }

    @Override
    public void run() {
        log.info("Start transaction check service thread!");
        while (!this.isStopped()) {
            long checkInterval = brokerController.getBrokerConfig().getTransactionCheckInterval();
            this.waitForRunning(checkInterval);
        }
        log.info("End transaction check service thread!");
    }

    @Override
    protected void onWaitEnd() {
        long timeout = brokerController.getBrokerConfig().getTransactionTimeOut();
        int checkMax = brokerController.getBrokerConfig().getTransactionCheckMax();
        long begin = System.currentTimeMillis();
        log.info("Begin to check prepare message, begin time:{}", begin);
        this.brokerController.getTransactionalMessageService().check(timeout, checkMax, this.brokerController.getTransactionalMessageCheckListener());
        log.info("End to check prepare message, consumed time:{}", System.currentTimeMillis() - begin);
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
package org.apache.rocketmq.broker.transaction;

import org.apache.rocketmq.common.message.MessageExt;
import org.apache.rocketmq.common.protocol.header.EndTransactionRequestHeader;
import org.apache.rocketmq.common.message.MessageExtBrokerInner;
import org.apache.rocketmq.store.PutMessageResult;
import java.util.concurrent.CompletableFuture;

public interface TransactionalMessageService {

    /**
     * Process prepare message, in common, we should put this message to storage service.
     *
     * @param messageInner Prepare(Half) message.
     * @return Prepare message storage result.
     */
    PutMessageResult prepareMessage(MessageExtBrokerInner messageInner);

    /**
     * Process prepare message in async manner, we should put this message to storage service
     *
     * @param messageInner Prepare(Half) message.
     * @return CompletableFuture of put result, will be completed at put success(flush and replica done)
     */
    CompletableFuture<PutMessageResult> asyncPrepareMessage(MessageExtBrokerInner messageInner);

    /**
     * Delete prepare message when this message has been committed or rolled back.
     *
     * @param messageExt
     */
    boolean deletePrepareMessage(MessageExt messageExt);

    /**
     * Invoked to process commit prepare message.
     *
     * @param requestHeader Commit message request header.
     * @return Operate result contains prepare message and relative error code.
     */
    OperationResult commitMessage(EndTransactionRequestHeader requestHeader);

    /**
     * Invoked to roll back prepare message.
     *
     * @param requestHeader Prepare message request header.
     * @return Operate result contains prepare message and relative error code.
     */
    OperationResult rollbackMessage(EndTransactionRequestHeader requestHeader);

    /**
     * Traverse uncommitted/unroll back half message and send check back request to producer to obtain transaction
     * status.
     *
     * @param transactionTimeout The minimum time of the transactional message to be checked firstly, one message only
     * exceed this time interval that can be checked.
     * @param transactionCheckMax The maximum number of times the message was checked, if exceed this value, this
     * message will be discarded.
     * @param listener When the message is considered to be checked or discarded, the relative method of this class will
     * be invoked.
     */
    void check(long transactionTimeout, int transactionCheckMax, AbstractTransactionalMessageCheckListener listener);

    /**
     * Open transaction service.
     *
     * @return If open success, return true.
     */
    boolean open();

    /**
     * Close transaction service.
     */
    void close();
}
/testbed/broker/src/test/java/org/apache/rocketmq/broker/failover:
EscapeBridgeTest.java

/testbed/broker/src/test/java/org/apache/rocketmq/broker/transaction:
queue

/testbed/broker/src/test/java/org/apache/rocketmq/broker/transaction/queue:
DefaultTransactionalMessageCheckListenerTest.java
TransactionalMessageBridgeTest.java
TransactionalMessageServiceImplTest.java

transaction:
AbstractTransactionalMessageCheckListener.java
OperationResult.java
TransactionalMessageCheckService.java
TransactionalMessageService.java
queue

transaction/queue:
DefaultTransactionalMessageCheckListener.java
GetResult.java
TransactionalMessageBridge.java
TransactionalMessageServiceImpl.java
TransactionalMessageUtil.java

~~~

#### 4. bash

~~~
cd /testbed/broker/src/main/java/org/apache/rocketmq/broker; sed -n 60,165p failover/EscapeBridge.java; echo =======; sed -n 125,330p transaction/queue/TransactionalMessageServiceImpl.java
~~~

**Result 4**

~~~
exit code 0, 0.2s

    private final BrokerController brokerController;

    private ExecutorService defaultAsyncSenderExecutor;

    public EscapeBridge(BrokerController brokerController) {
        this.brokerController = brokerController;
        this.innerProducerGroupName = "InnerProducerGroup_" + brokerController.getBrokerConfig().getBrokerName() + "_" + brokerController.getBrokerConfig().getBrokerId();
        this.innerConsumerGroupName = "InnerConsumerGroup_" + brokerController.getBrokerConfig().getBrokerName() + "_" + brokerController.getBrokerConfig().getBrokerId();
    }

    public void start() throws Exception {
        if (brokerController.getBrokerConfig().isEnableSlaveActingMaster() && brokerController.getBrokerConfig().isEnableRemoteEscape()) {
            final BlockingQueue<Runnable> asyncSenderThreadPoolQueue = new LinkedBlockingQueue<>(50000);
            this.defaultAsyncSenderExecutor = new ThreadPoolExecutor(
                Runtime.getRuntime().availableProcessors(),
                Runtime.getRuntime().availableProcessors(),
                1000 * 60,
                TimeUnit.MILLISECONDS,
                asyncSenderThreadPoolQueue,
                new ThreadFactoryImpl("AsyncEscapeBridgeExecutor_", this.brokerController.getBrokerIdentity())
            );
            LOG.info("init executor for escaping messages asynchronously success.");
        }
    }

    public void shutdown() {
        if (null != this.defaultAsyncSenderExecutor) {
            this.defaultAsyncSenderExecutor.shutdown();
        }
    }

    public PutMessageResult putMessage(MessageExtBrokerInner messageExt) {
        BrokerController masterBroker = this.brokerController.peekMasterBroker();
        if (masterBroker != null) {
            return masterBroker.getMessageStore().putMessage(messageExt);
        } else if (this.brokerController.getBrokerConfig().isEnableSlaveActingMaster()
            && this.brokerController.getBrokerConfig().isEnableRemoteEscape()) {

            try {
                messageExt.setWaitStoreMsgOK(false);
                final SendResult sendResult = putMessageToRemoteBroker(messageExt);
                return transformSendResult2PutResult(sendResult);
            } catch (Exception e) {
                LOG.error("sendMessageInFailover to remote failed", e);
                return new PutMessageResult(PutMessageStatus.PUT_TO_REMOTE_BROKER_FAIL, null, true);
            }
        } else {
            LOG.warn("Put message failed, enableSlaveActingMaster={}, enableRemoteEscape={}.",
                this.brokerController.getBrokerConfig().isEnableSlaveActingMaster(), this.brokerController.getBrokerConfig().isEnableRemoteEscape());
            return new PutMessageResult(PutMessageStatus.SERVICE_NOT_AVAILABLE, null);
        }
    }

    private SendResult putMessageToRemoteBroker(MessageExtBrokerInner messageExt) {
        final TopicPublishInfo topicPublishInfo = this.brokerController.getTopicRouteInfoManager().tryToFindTopicPublishInfo(messageExt.getTopic());
        if (null == topicPublishInfo || !topicPublishInfo.ok()) {
            LOG.warn("putMessageToRemoteBroker: no route info of topic {} when escaping message, msgId={}",
                messageExt.getTopic(), messageExt.getMsgId());
            return null;
        }

        final MessageQueue mqSelected = topicPublishInfo.selectOneMessageQueue();
        messageExt.setQueueId(mqSelected.getQueueId());

        final String brokerNameToSend = mqSelected.getBrokerName();
        final String brokerAddrToSend = this.brokerController.getTopicRouteInfoManager().findBrokerAddressInPublish(brokerNameToSend);

        final long beginTimestamp = System.currentTimeMillis();
        try {
            final SendResult sendResult = this.brokerController.getBrokerOuterAPI().sendMessageToSpecificBroker(
                brokerAddrToSend, brokerNameToSend,
                messageExt, this.getProducerGroup(messageExt), SEND_TIMEOUT);
            if (null != sendResult && SendStatus.SEND_OK.equals(sendResult.getSendStatus())) {
                return sendResult;
            } else {
                LOG.error("Escaping failed! cost {}ms, Topic: {}, MsgId: {}, Broker: {}",
                    System.currentTimeMillis() - beginTimestamp, messageExt.getTopic(),
                    messageExt.getMsgId(), brokerNameToSend);
            }
        } catch (RemotingException | MQBrokerException e) {
            LOG.error(String.format("putMessageToRemoteBroker exception, MsgId: %s, RT: %sms, Broker: %s",
                messageExt.getMsgId(), System.currentTimeMillis() - beginTimestamp, mqSelected), e);
        } catch (InterruptedException e) {
            LOG.error(String.format("putMessageToRemoteBroker interrupted, MsgId: %s, RT: %sms, Broker: %s",
                messageExt.getMsgId(), System.currentTimeMillis() - beginTimestamp, mqSelected), e);
            Thread.currentThread().interrupt();
        }

        return null;
    }

    public CompletableFuture<PutMessageResult> asyncPutMessage(MessageExtBrokerInner messageExt) {
        BrokerController masterBroker = this.brokerController.peekMasterBroker();
        if (masterBroker != null) {
            return masterBroker.getMessageStore().asyncPutMessage(messageExt);
        } else if (this.brokerController.getBrokerConfig().isEnableSlaveActingMaster()
            && this.brokerController.getBrokerConfig().isEnableRemoteEscape()) {
            try {
                messageExt.setWaitStoreMsgOK(false);

                final TopicPublishInfo topicPublishInfo = this.brokerController.getTopicRouteInfoManager().tryToFindTopicPublishInfo(messageExt.getTopic());
                final String producerGroup = getProducerGroup(messageExt);

                final MessageQueue mqSelected = topicPublishInfo.selectOneMessageQueue();
                messageExt.setQueueId(mqSelected.getQueueId());
 =======

    @Override
    public void check(long transactionTimeout, int transactionCheckMax,
        A
...[877 characters omitted]...
e queue={} msgOffset={} opOffset={}", messageQueue, halfOffset, opOffset);
                if (halfOffset < 0 || opOffset < 0) {
                    log.error("MessageQueue: {} illegal offset read: {}, op offset: {},skip this queue", messageQueue,
                        halfOffset, opOffset);
                    continue;
                }

                List<Long> doneOpOffset = new ArrayList<>();
                HashMap<Long, Long> removeMap = new HashMap<>();
                PullResult pullResult = fillOpRemoveMap(removeMap, opQueue, opOffset, halfOffset, doneOpOffset);
                if (null == pullResult) {
                    log.error("The queue={} check msgOffset={} with opOffset={} failed, pullResult is null",
                        messageQueue, halfOffset, opOffset);
                    continue;
                }
                // single thread
                int getMessageNullCount = 1;
                long newOffset = halfOffset;
                long i = halfOffset;
                while (true) {
                    if (System.currentTimeMillis() - startTime > MAX_PROCESS_TIME_LIMIT) {
                        log.info("Queue={} process time reach max={}", messageQueue, MAX_PROCESS_TIME_LIMIT);
                        break;
                    }
                    if (removeMap.containsKey(i)) {
                        log.debug("Half offset {} has been committed/rolled back", i);
                        Long removedOpOffset = removeMap.remove(i);
                        doneOpOffset.add(removedOpOffset);
                    } else {
                        GetResult getResult = getHalfMsg(messageQueue, i);
                        MessageExt msgExt = getResult.getMsg();
                        if (msgExt == null) {
                            if (getMessageNullCount++ > MAX_RETRY_COUNT_WHEN_HALF_NULL) {
                                break;
                            }
                            if (getResult.getPullResult().getPullStatus() == PullStatus.NO_NEW_MSG) {
                                log.debug("No new msg, the miss offset={} in={}, continue check={}, pull result={}", i,
                                    messageQueue, getMessageNullCount, getResult.getPullResult());
                                break;
                            } else {
                                log.info("Illegal offset, the miss offset={} in={}, continue check={}, pull result={}",
                                    i, messageQueue, getMessageNullCount, getResult.getPullResult());
                                i = getResult.getPullResult().getNextBeginOffset();
                                newOffset = i;
                                continue;
                            }
                        }

                        if (needDiscard(msgExt, transactionCheckMax) || needSkip(msgExt)) {
                            listener.resolveDiscardMsg(msgExt);
                            newOffset = i + 1;
                            i++;
                            continue;
                        }
                        if (msgExt.getStoreTimestamp() >= startTime) {
                            log.debug("Fresh stored. the miss offset={}, check it later, store={}", i,
                                new Date(msgExt.getStoreTimestamp()));
                            break;
                        }

                        long valueOfCurrentMinusBorn = System.currentTimeMillis() - msgExt.getBornTimestamp();
                        long checkImmunityTime = transactionTimeout;
                        String checkImmunityTimeStr = msgExt.getUserProperty(MessageConst.PROPERTY_CHECK_IMMUNITY_TIME_IN_SECONDS);
                        if (null != checkImmunityTimeStr) {
                            checkImmunityTime = getImmunityTime(checkImmunityTimeStr, transactionTimeout);
                            if (valueOfCurrentMinusBorn < checkImmunityTime) {
                                if (checkPrepareQueueOffset(removeMap, doneOpOffset, msgExt)) {
                                    newOffset = i + 1;
                                    i++;
                                    continue;
                                }
                            }
                        } else {
                            if (0 <= valueOfCurrentMinusBorn && valueOfCurrentMinusBorn < checkImmunityTime) {
                                log.debug("New arrived, the miss offset={}, check it later checkImmunity={}, born={}", i,
                                    checkImmunityTime, new Date(msgExt.getBornTimestamp()));
                                break;
                            }
                        }
                        List<MessageExt> opMsg = pullResult.getMsgFoundList();
                        boolean isNeedCheck = opMsg == null && valueOfCurrentMinusBorn > checkImmunityTime
                            || opMsg != null && opMsg.get(opMsg.size() - 1).getBornTimestamp() - startTime > transactionTimeout
                            || valueOfCurrentMinusBorn <= -1;

                        if (isNeedCheck) {
                            if (!putBackHalfMsgQueue(msgExt, i)) {
                                continue;
                            }
                            listener.resolveHalfMsg(msgExt);
                        } else {
                            pullResult = fillOpRemoveMap(removeMap, opQueue, pullResult.getNextBeginOffset(), halfOffset, doneOpOffset);
                            log.debug("The miss offset:{} in messageQueue:{} need to get more opMsg, result is:{}", i,
                                messageQueue, pullResult);
                            continue;
                        }
                    }
                    newOffset = i + 1;
                    i++;
                }
                if (newOffset != halfOffset) {
                    transactionalMessageBridge.updateConsumeOffset(messageQueue, newOffset);
                }
                long newOpOffset = calculateOpOffset(doneOpOffset, opOffset);
                if (newOpOffset != opOffset) {
                    transactionalMessageBridge.updateConsumeOffset(opQueue, newOpOffset);
                }
            }
        } catch (Throwable e) {
            log.error("Check error", e);
        }

    }

    private long getImmunityTime(String checkImmunityTimeStr, long transactionTimeout) {
        long checkImmunityTime;

        checkImmunityTime = getLong(checkImmunityTimeStr);
        if (-1 == checkImmunityTime) {
            checkImmunityTime = transactionTimeout;
        } else {
            checkImmunityTime *= 1000;
        }
        return checkImmunityTime;
    }

    /**
     * Read op message, parse op message, and fill removeMap
     *
     * @param removeMap Half message to be remove, key:halfOffset, value: opOffset.
     * @param opQueue Op message queue.
     * @param pullOffsetOfOp The begin offset of op message queue.
     * @param miniOffset The current minimum offset of half message queue.
     * @param doneOpOffset Stored op messages that have been processed.
     * @return Op message result.
     */
    private PullResult fillOpRemoveMap(HashMap<Long, Long> removeMap,
        MessageQueue opQueue, long pullOffsetOfOp, long miniOffset, List<Long> doneOpOffset) {
        PullResult pullResult = pullOpMsg(opQueue, pullOffsetOfOp, 32);
        if (null == pullResult) {
            return null;
        }
        if (pullResult.getPullStatus() == PullStatus.OFFSET_ILLEGAL
            || pullResult.getPullStatus() == PullStatus.NO_MATCHED_MSG) {
            log.warn("The miss op offset={} in queue={} is illegal, pullResult={}", pullOffsetOfOp, opQueue,
                pullResult);
            transactionalMessageBridge.updateConsumeOffset(opQueue, pullResult.getNextBeginOffset());
            return pullResult;
        } else if (pullResult.getPullStatus() == PullStatus.NO_NEW_MSG) {
            log.warn("The miss op offset={} in queue={} is NO_NEW_MSG, pullResult={}", pullOffsetOfOp, opQueue,
                pullResult);
            return pullResult;
        }
        List<MessageExt> opMsg = pullResult.getMsgFoundList();
        if (opMsg == null) {
            log.warn("The miss op offset={} in queue={} is empty, pullResult={}", pullOffsetOfOp, opQueue, pullResult);
            return pullResult;
        }
        for (MessageExt opMessageExt : opMsg) {
            Long queueOffset = getLong(new String(opMessageExt.getBody(), TransactionalMessageUtil.CHARSET));
            log.debug("Topic: {} tags: {}, OpOffset: {}, HalfOffset: {}", opMessageExt.getTopic(),
                opMessageExt.getTags(), opMessageExt.getQueueOffset(), queueOffset);
            if (TransactionalMessageUtil.REMOVETAG.equals(opMessageExt.getTags())) {
                if (queueOffset < miniOffset) {
                    doneOpOffset.add(opMessageExt.getQueueOffset());
                } else {
                    removeMap.put(queueOffset, opMessageExt.getQueueOffset());
                }
            } else {
                log.error("Found a illegal tag in opMessageExt= {} ", opMessageExt);
            }
        }
        log.debug("Remove map: {}", removeMap);
        log.debug("Done op list: {}", doneOpOffset);
        return pullResult;
    }

    /**
     * If return true, skip this msg
     *
     * @param removeMap Op message map to determine whether a half message was responded by producer.
     * @param doneOpOffset Op Message which has been checked.
     * @param msgExt Half message
     * @return Return true if put success, otherwise return false.
     */
    private boolean checkPrepareQueueOffset(HashMap<Long, Long> removeMap, List<Long> doneOpOffset,
        MessageExt msgExt) {
        String prepareQueueOffsetStr = msgExt.getUserProperty(MessageConst.PROPERTY_TRANSACTION_PREPARED_QUEUE_OFFSET);
        if (null == prepareQueueOffsetStr) {
            return putImmunityMsgBackToHalfQueue(msgExt);

~~~

#### 5. bash

~~~
cd /testbed/broker/src/main/java/org/apache/rocketmq/broker; sed -n 330,620p transaction/queue/TransactionalMessageServiceImpl.java
~~~

**Result 5**

~~~
exit code 0, 0.2s
            return putImmunityMsgBackToHalfQueue(msgExt);
        } else {
            long prepareQueueOffset = getLong(prepareQueueOffsetStr);
            if (-1 == prepareQueueOffset) {
                return false;
            } else {
                if (removeMap.containsKey(prepareQueueOffset)) {
                    long tmpOpOffset = removeMap.remove(prepareQueueOffset);
                    doneOpOffset.add(tmpOpOffset);
                    return true;
                } else {
                    return putImmunityMsgBackToHalfQueue(msgExt);
                }
            }
        }
    }

    /**
     * Write messageExt to Half topic again
     *
     * @param messageExt Message will be write back to queue
     * @return Put result can used to determine the specific results of storage.
     */
    private PutMessageResult putBackToHalfQueueReturnResult(MessageExt messageExt) {
        PutMessageResult putMessageResult = null;
        try {
            MessageExtBrokerInner msgInner = transactionalMessageBridge.renewHalfMessageInner(messageExt);
            putMessageResult = transactionalMessageBridge.putMessageReturnResult(msgInner);
        } catch (Exception e) {
            log.warn("PutBackToHalfQueueReturnResult error", e);
        }
        return putMessageResult;
    }

    private boolean putImmunityMsgBackToHalfQueue(MessageExt messageExt) {
        MessageExtBrokerInner msgInner = transactionalMessageBridge.renewImmunityHalfMessageInner(messageExt);
        return transactionalMessageBridge.putMessage(msgInner);
    }

    /**
     * Read half message from Half Topic
     *
     * @param mq Target message queue, in this method, it means the half message queue.
     * @param offset Offset in the message queue.
     * @param nums Pull message number.
     * @return Messages pulled from half message queue.
     */
    private PullResult pullHalfMsg(MessageQueue mq, long offset, int nums) {
        return transactionalMessageBridge.getHalfMessage(mq.getQueueId(), offset, nums);
    }

    /**
     * Read op message from Op Topic
     *
     * @param mq Target Message Queue
     * @param offset Offset in the message queue
     * @param nums Pull message number
     * @return Messages pulled from operate message queue.
     */
    private PullResult pullOpMsg(MessageQueue mq, long offset, int nums) {
        return transactionalMessageBridge.getOpMessage(mq.getQueueId(), offset, nums);
    }

    private Long getLong(String s) {
        long v = -1;
        try {
            v = Long.parseLong(s);
        } catch (Exception e) {
            log.error("GetLong error", e);
        }
        return v;

    }

    private Integer getInt(String s) {
        int v = -1;
        try {
            v = Integer.parseInt(s);
        } catch (Exception e) {
            log.error("GetInt error", e);
        }
        return v;

    }

    private long calculateOpOffset(List<Long> doneOffset, long oldOffset) {
        Collections.sort(doneOffset);
        long newOffset = oldOffset;
        for (int i = 0; i < doneOffset.size(); i++) {
            if (doneOffset.get(i) == newOffset) {
                newOffset++;
            } else {
                break;
            }
        }
        return newOffset;

    }

    private MessageQueue getOpQueue(MessageQueue messageQueue) {
        MessageQueue opQueue = opQueueMap.get(messageQueue);
        if (opQueue == null) {
            opQueue = new MessageQueue(TransactionalMessageUtil.buildOpTopic(), messageQueue.getBrokerName(),
                messageQueue.getQueueId());
            opQueueMap.put(messageQueue, opQueue);
        }
        return opQueue;

    }

    private GetResult getHalfMsg(MessageQueue messageQueue, long offset) {
        GetResult getResult = new GetResult();

        PullResult result = pullHalfMsg(messageQueue, offset, PULL_MSG_RETRY_NUMBER);
        getResult.setPullResult(result);
        List<MessageExt> messageExts = result.getMsgFoundList();
        if (messageExts == null) {
            return getResult;
        }
        getResult.setMsg(messageExts.get(0));
        return getResult;
    }

    private OperationResult getHalfMessageByOffset(long commitLogOffset) {
        OperationResult response = new OperationResult();
        MessageExt messageExt = this.transactionalMessageBridge.lookMessageByOffset(commitLogOffset);
        if (messageExt != null) {
            response.setPrepareMessage(messageExt);
            response.setResponseCode(ResponseCode.SUCCESS);
        } else {
            response.setResponseCode(ResponseCode.SYSTEM_ERROR);
            response.setResponseRemark("Find prepared transaction message failed");
        }
        return response;
    }

    @Override
    public boolean deletePrepareMessage(MessageExt msgExt) {
        if (this.transactionalMessageBridge.putOpMessage(msgExt, TransactionalMessageUtil.REMOVETAG)) {
            log.debug("Transaction op message write successfully. messageId={}, queueId={} msgExt:{}", msgExt.getMsgId(), msgExt.getQueueId(), msgExt);
            return true;
        } else {
            log.error("Transaction op message write failed. messageId is {}, queueId is {}", msgExt.getMsgId(), msgExt.getQueueId());
            return false;
        }
    }

    @Override
    public OperationResult commitMessage(EndTransactionRequestHeader requestHeader) {
        return getHalfMessageByOffset(requestHeader.getCommitLogOffset());
    }

    @Override
    public OperationResult rollbackMessage(EndTransactionRequestHeader requestHeader) {
        return getHalfMessageByOffset(requestHeader.getCommitLogOffset());
    }

    @Override
    public boolean open() {
        return true;
    }

    @Override
    public void close() {

    }

}

~~~

#### 6. bash

~~~
cd /testbed/broker/src/main/java/org/apache/rocketmq/broker; sed -n 17,140p transaction/queue/TransactionalMessageBridge.java; echo ======; sed -n 120,235p processor/EndTransactionProcessor.java; tail -n +17 transaction/queue/TransactionalMessageUtil.java
~~~

**Result 6**

~~~
exit code 0, 0.2s
package org.apache.rocketmq.broker.transaction.queue;

import org.apache.rocketmq.broker.BrokerController;
import org.apache.rocketmq.client.consumer.PullResult;
import org.apache.rocketmq.client.consumer.PullStatus;
import org.apache.rocketmq.common.TopicConfig;
import org.apache.rocketmq.common.constant.LoggerName;
import org.apache.rocketmq.common.constant.PermName;
import org.apache.rocketmq.common.message.Message;
import org.apache.rocketmq.common.message.MessageAccessor;
import org.apache.rocketmq.common.message.MessageClientIDSetter;
import org.apache.rocketmq.common.message.MessageConst;
import org.apache.rocketmq.common.message.MessageDecoder;
import org.apache.rocketmq.common.message.MessageExt;
import org.apache.rocketmq.common.message.MessageQueue;
import org.apache.rocketmq.common.protocol.heartbeat.SubscriptionData;
import org.apache.rocketmq.common.sysflag.MessageSysFlag;
import org.apache.rocketmq.logging.InnerLoggerFactory;
import org.apache.rocketmq.logging.InternalLogger;
import org.apache.rocketmq.remoting.common.RemotingHelper;
import org.apache.rocketmq.store.GetMessageResult;
import org.apache.rocketmq.common.message.MessageExtBrokerInner;
import org.apache.rocketmq.store.MessageStore;
import org.apache.rocketmq.store.PutMessageResult;
import org.apache.rocketmq.store.PutMessageStatus;

import java.net.InetSocketAddress;
import java.net.SocketAddress;
import java.nio.ByteBuffer;
import java.util.ArrayList;
import java.util.HashSet;
import java.util.List;
import java.util.Set;
import java.util.concurrent.CompletableFuture;
import java.util.concurrent.ConcurrentHashMap;

public class TransactionalMessageBridge {
    private static final InternalLogger LOGGER = InnerLoggerFactory.getLogger(LoggerName.TRANSACTION_LOGGER_NAME);

    private final ConcurrentHashMap<MessageQueue, MessageQueue> opQueueMap = new ConcurrentHashMap<>();
    private final BrokerController brokerController;
    private final MessageStore store;
    private final SocketAddress storeHost;

    public TransactionalMessageBridge(BrokerController brokerController, MessageStore store) {
        try {
            this.brokerController = brokerController;
            this.store = store;
            this.storeHost =
                new InetSocketAddress(brokerController.getBrokerConfig().getBrokerIP1(),
                    brokerController.getNettyServerConfig().getListenPort());
        } catch (Exception e) {
            LOGGER.error("Init TransactionBridge error", e);
            throw new RuntimeException(e);
        }

    }

    public long fetchConsumeOffset(MessageQueue mq) {
        long offset = brokerController.getConsumerOffsetManager().queryOffset(TransactionalMessageUtil.buildConsumerGroup(),
            mq.getTopic(), mq.getQueueId());
        if (offset == -1) {
            offset = store.getMinOffsetInQueue(mq.getTopic(), mq.getQueueId());
        }
        return offset;
    }

    public Set<MessageQueue> fetchMessageQueues(String topic) {
        Set<MessageQueue> mqSet = new HashSet<>();
        TopicConfig topicConfig = selectTopicConfig(topic);
        if (topicConfig != null && topicConfig.getReadQueueNums() > 0) {
            for (int i = 0; i < topicConfig.getReadQueueNums(); i++) {
                MessageQueue mq = new MessageQueue();
                mq.setTopic(topic);
                mq.setBrokerName(brokerController.getBrokerConfig().getBrokerName());
                mq.setQueueId(i);
                mqSet.add(mq);
            }
        }
        return mqSet;
    }

    public void updateConsumeOffset(MessageQueue mq, long offset) {
        this.brokerController.getConsumerOffsetManager().commitOffset(
            RemotingHelper.parseSocketAddressAddr(this.storeHost), TransactionalMessageUtil.buildConsumerGroup(), mq.getTopic(),
            mq.getQueueId(), offset);
    }

    public PullResult getHalfMessage(int queueId, long offset, int nums) {
        String group = TransactionalMessageUtil.buildConsumerGroup();
        String topic = TransactionalMessageUtil.buildHalfTopic();
        SubscriptionData sub = new SubscriptionData(topic, "*");
        return getMessage(group, topic, queueId, offset, nums, sub);
    }

    public PullResult getOpMessage(int queueId, long offset, int nums) {
        String group = TransactionalMessageUtil.buildConsumerGroup();
        String topic = TransactionalMessageUtil.buildOpTopic();
        SubscriptionData sub = new SubscriptionData(topic, "*");
        return getMessage(group, topic, queueId, offset, nums, sub);
    }

    private PullResult getMessage(String group, String topic, int queueId, long offset, int nums,
        SubscriptionData sub) {
        GetMessageResult getMessageResult = store.getMessage(group, topic, queueId, offset, nums, null);

        if (getMessageResult != null) {
            PullStatus pullStatus = PullStatus.NO_NEW_MSG;
            List<MessageExt> foundList = null;
            switch (getMessageResult.getStatus()) {
                case FOUND:
                    pullStatus = PullStatus.FOUND;
                    foundList = decodeMsgList(getMessageResult);
                    this.brokerController.getBrokerStatsManager().incGroupGetNums(group, topic,
                        getMessageResult.getMessageCount());
                    this.brokerController.getBrokerStatsManager().incGroupGetSize(group, topic,
                        getMessageResult.getBufferTotalSize());
                    this.brokerController.getBrokerStatsManager().incBrokerGetNums(getMessageResult.getMessageCount());
                    if (foundList == null || foundList.size() == 0) {
                        break;
                    }
                    this.brokerController.getBrokerStatsManager().recordDiskFallBehindTime(group, topic, queueId,
                        this.brokerController.getMessageStore().now() - foundList.get(foundList.size() - 1)
                            .getStoreTimestamp());
======
                default:
                    return null;
            }
        }
        OperationResult result = new OperationResult();
        if (MessageSysFlag.TRANSACTION_COMMIT_TYPE == requestHeader.getCommitOrRollback()) {
            result = this.brokerController.getTransactionalMessageService().commitMessage(requestHeader);
            if (result.getResponseCode() == ResponseCode.SUCCESS) {
                RemotingCommand res = checkPrepareMessage(result.getPrepareMessage(), requestHeader);
                if (res.getCode() == ResponseCode.SUCCESS) {
                    MessageExtBrokerInner msgInner = endMessageTransaction(result.getPrepareMessage());
                    msgInner.setSysFlag(MessageSysFlag.resetTransactionValue(msgInner.getSysFlag(), requestHeader.getCommitOrRollback()));
                    msgInner.setQueueOffset(requestHeader.getTranStateTableOffset());
                    msgInner.setPreparedTransactionOffset(requestHeader.getCommitLogOffset());
                    msgInner.setStoreTimestamp(result.getPrepareMessage().getStoreTimestamp());
                    MessageAccessor.clearProperty(msgInner, MessageConst.PROPERTY_TRANSACTION_PREPARED);
                    RemotingCommand sendResult = sendFinalMessage(msgInner);
                    if (sendResult.getCode() == ResponseCode.SUCCESS) {
                        this.brokerController.getTransactionalMessageService().deletePrepareMessage(result.getPrepareMessage());
                    }
                    return sendResult;
                }
                return res;
            }
        } else if (MessageSysFlag.TRANSACTION_ROLLBACK_TYPE == requestHeader.getCommitOrRollback()) {
            result = this.brokerController.getTransactionalMessageService().rollbackMessage(requestHeader);
            if (result.getResponseCode() == ResponseCode.SUCCESS) {
                RemotingCommand res = checkPrepareMessage(result.getPrepareMessage(), requestHeader);
                if (res.getCode() == ResponseCode.SUCCESS) {
                    this.brokerController.getTransactionalMessageService().deletePrepareMessage(result.getPrepareMessage());
                }
                return res;
            }
        }
        response.setCode(result.getResponseCode());
        response.setRemark(result.getResponseRemark());
        return response;
    }

    @Override
    public boolean rejectRequest() {
        return false;
    }

    private RemotingCommand checkPrepareMessage(MessageExt msgExt, EndTransactionRequestHeader requestHeader) {
        final RemotingCommand response = RemotingCommand.createResponseCommand(null);
        if (msgExt != null) {
            final String pgroupRead = msgExt.getProperty(MessageConst.PROPERTY_PRODUCER_GROUP);
            if (!pgroupRead.equals(requestHeader.getProducerGroup())) {
                response.setCode(ResponseCode.SYSTEM_ERROR);
                response.setRemark("The producer group wrong");
                return response;
            }

            if (msgExt.getQueueOffset() != requestHeader.getTranStateTableOffset()) {
                response.setCode(ResponseCode.SYSTEM_ERROR);
                response.setRemark("The transaction state table offset wrong");
                return response;
            }

            if (msgExt.getCommitLogOffset() != requestHeader.getCommitLogOffset()) {
                response.setCode(ResponseCode.SYSTEM_ERROR);
                response.setRemark("The commit log offset wrong");
                return response;
            }
        } else {
            response.setCode(ResponseCode.SYSTEM_ERROR);
            response.setRemark("Find prepared transaction message failed");
            return response;
        }
        response.setCode(ResponseCode.SUCCESS);
        return response;
    }

    private MessageExtBrokerInner endMessageTransaction(MessageExt msgExt) {
        MessageExtBrokerInner msgInner = new MessageExtBrokerInner();
        msgInner.setTopic(msgExt.getUserProperty(MessageConst.PROPERTY_REAL_TOPIC));
        msgInner.setQueueId(Integer.parseInt(msgExt.getUserProperty(MessageConst.PROPERTY_REAL_QUEUE_ID)));
        msgInner.setBody(msgExt.getBody());
        msgInner.setFlag(msgExt.getFlag());
        msgInner.setBornTimestamp(msgExt.getBornTimestamp());
        msgInner.setBornHost(msgExt.getBornHost());
        msgInner.setStoreHost(msgExt.getStoreHost());
        msgInner.setReconsumeTimes(msgExt.getReconsumeTimes());
        msgInner.setWaitStoreMsgOK(false);
        msgInner.setTransactionId(msgExt.getUserProperty(MessageConst.PROPERTY_UNIQ_CLIENT_MESSAGE_ID_KEYIDX));
        msgInner.setSysFlag(msgExt.getSysFlag());
        TopicFilterType topicFilterType =
            (msgInner.getSysFlag() & MessageSysFlag.MULTI_TAGS_FLAG) == MessageSysFlag.MULTI_TAGS_FLAG ? TopicFilterType.MULTI_TAG
                : TopicFilterType.SINGLE_TAG;
        long tagsCodeValue = MessageExtBrokerInner.tagsString2tagsCode(topicFilterType, msgInner.getTags());
        msgInner.setTagsCode(tagsCodeValue);
        MessageAccessor.setProperties(msgInner, msgExt.getProperties());
        msgInner.setPropertiesString(MessageDecoder.messageProperties2String(msgExt.getProperties()));
        MessageAccessor.clearProperty(msgInner, MessageConst.PROPERTY_REAL_TOPIC);
        MessageAccessor.clearProperty(msgInner, MessageConst.PROPERTY_REAL_QUEUE_ID);
        return msgInner;
    }

    private RemotingCommand sendFinalMessage(MessageExtBrokerInner msgInner) {
        final RemotingCommand response = RemotingCommand.createResponseCommand(null);
        final PutMessageResult putMessageResult = this.brokerController.getMessageStore().putMessage(msgInner);
        if (putMessageResult != null) {
            switch (putMessageResult.getPutMessageStatus()) {
                // Success
                case PUT_OK:
                case FLUSH_DISK_TIMEOUT:
                case FLUSH_SLAVE_TIMEOUT:
                case SLAVE_NOT_AVAILABLE:
                    response.setCode(ResponseCode.SUCCESS);
                    response.setRemark(null);
                    break;
                // Failed
                case CREATE_MAPPED_FILE_FAILED:
                    response.setCode(ResponseCode.SYSTEM_ERROR);
                    response.setRemark("Create mapped file failed.");
package org.apache.rocketmq.broker.transaction.queue;

import org.apache.rocketmq.common.MixAll;
import org.apache.rocketmq.common.topic.TopicValidator;

import java.nio.charset.Charset;
import java.nio.charset.StandardCharsets;

public class TransactionalMessageUtil {
    public static final String REMOVETAG = "d";
    public static final Charset CHARSET = StandardCharsets.UTF_8;

    public static String buildOpTopic() {
        return TopicValidator.RMQ_SYS_TRANS_OP_HALF_TOPIC;
    }

    public static String buildHalfTopic() {
        return TopicValidator.RMQ_SYS_TRANS_HALF_TOPIC;
    }

    public static String buildConsumerGroup() {
        return MixAll.CID_SYS_RMQ_TRANS;
    }

}

~~~

#### 7. bash

~~~
cd /testbed; grep -rn -i "slaveActingMaster\|RemoteEscape\|peekMasterBroker\|startProcessorByHa\|transactionalMessageCheckService\|changeSpecialServiceStatus\|changeTransactionCheck\|isSpecialServiceRunning\|isStartService\|shouldStartTime" --include=*.java . | grep -v "^./broker/src/main/java/org/apache/rocketmq/broker/failover"; ls docs/cn docs/en | grep -i -n "slave\|master"; git diff pom.xml
~~~

**Result 7**

~~~
exit code 0, 0.4s
./common/src/main/java/org/apache/rocketmq/common/BrokerConfig.java:194:     * enableSlaveActingMaster is true
./common/src/main/java/org/apache/rocketmq/common/BrokerConfig.java:279:     * when enableSlaveActingMaster is true
./common/src/main/java/org/apache/rocketmq/common/BrokerConfig.java:281:    private boolean enableSlaveActingMaster = false;
./common/src/main/java/org/apache/rocketmq/common/BrokerConfig.java:283:    private boolean enableRemoteEscape = false;
./common/src/main/java/org/apache/rocketmq/common/BrokerConfig.java:1179:    public boolean isEnableSlaveActingMaster() {
./common/src/main/java/org/apache/rocketmq/common/BrokerConfig.java:1180:        return enableSlaveActingMaster;
./common/src/main/java/org/apache/rocketmq/common/BrokerConfig.java:1183:    public void setEnableSlaveActingMaster(boolean enableSlaveActingMaster) {
./common/src/main/java/org/apache/rocketmq/common/BrokerConfig.java:1184:        this.enableSlaveActingMaster = enableSlaveActingMaster;
./common/src/main/java/org/apache/rocketmq/common/BrokerConfig.java:1187:    public boolean isEnableRemoteEscape() {
./common/src/main/java/org/apache/rocketmq/common/BrokerConfig.java:1188:        return enableRemoteEscape;
./common/src/main/java/org/apache/rocketmq/common/BrokerConfig.java:1191:    public void setEnableRemoteEscape(boolean enableRemoteEscape) {
./common/src/main/java/org/apache/rocketmq/common/BrokerConfig.java:1192:        this.enableRemoteEscape = enableRemoteEscape;
./container/src/main/java/org/apache/rocketmq/container/IBrokerContainer.java:106:    BrokerController peekMasterBroker();
./container/src/main/java/org/apache/rocketmq/container/BrokerContainer.java:378:                BrokerController masterBroker = this.peekMasterBroker();
./container/src/main/java/org/apache/rocketmq/container/BrokerContainer.java:410:        BrokerController nextMasterBroker = this.peekMasterBroker();
./container/src/main/java/org/apache/rocketmq/container/BrokerContainer.java:457:    public BrokerController peekMasterBroker() {
./container/src/main/java/org/apache/rocketmq/container/InnerBrokerController.java:57:        this.shouldStartTime = System.currentTimeMillis() + messageStoreConfig.getDisappearTimeAfterStart();
./container/src/main/java/org/apache/rocketmq/container/InnerBrokerController.java:59:        if (messageStoreConfig.getTotalReplicas() > 1 && this.brokerConfig.isEnableSlaveActingMaster()) {
./container/src/main/java/org/apache/rocketmq/container/InnerBrokerController.java:66:            changeSpecialServiceStatus(this.brokerConfig.getBrokerId() == MixAll.MASTER_ID);
./container/src/main/java/org/apache/rocketmq/container/InnerBrokerController.java:74:                    if (System.currentTimeMillis() < shouldStartTime) {
./container/src/main/java/org/apache/rocketmq/container/InnerBrokerController.java:75:                        BrokerController.LOG.info("Register to namesrv after {}", shouldStartTime);
./container/src/main/java/org/apache/rocketmq/container/InnerBrokerController.java:89:        if (this.brokerConfig.isEnableSlaveActingMaster()) {
./container/src/main/java/org/apache/rocketmq/container/InnerBrokerController.java:179:    public BrokerController peekMasterBroker() {
./container/src/main/java/org/apache/rocketmq/container/InnerBrokerController.java:183:        return this.brokerContainer.peekMasterBroker();
./container/src/test/java/org/apache/rocketmq/container/BrokerContainerTest.java:79:        brokerController.getBrokerConfig().setEnableSlaveActingMaster(true);
./container/src/test/java/org/apache/rocketmq/container/BrokerContainerTest.java:111:        brokerController.getBrokerConfig().setEnableSlaveActingMaster(true);
./container/src/test/java/org/apache/rocketmq/container/BrokerPreOnlineTest.java:28:import org.apache.rocketmq.broker.transaction.TransactionalMessageCheckService;
./container/src/test/java/org/apache/rocketmq/container/BrokerPreOnlineTest.java:82:        innerBrokerController.setTransactionalMessageCheckService(new TransactionalMessageCheckService(innerBrokerController));
./broker/src/main/java/org/apache/rocketmq/broker/transaction/TransactionalMessageCheckService.java:25:public class TransactionalMessageCheckService extends ServiceThread {
./broker/src/main/java/org/apache/rocketmq/broker/transaction/TransactionalMessageCheckService.java:30:    public TransactionalMessageCheckService(BrokerController brokerController) {
./broker/src/main/java/org/apache/rocketmq/broker/transaction/TransactionalMessageCheckService.java:37:            return brokerController.getBrokerIdentity().getLoggerIdentifier() + TransactionalMessageCheckService.class.getSimpleName();
./broker/src/main/java/org/apache/rocketmq/broker/transaction/TransactionalMessageCheckService.java:39:        return TransactionalMessageCheckService.class.getSimpleName();
./broker/src/main/java/org/apache/rocketmq/broker/processor/SendMessageProcessor.java:115:        if (!this.brokerController.getBrokerConfig().isEnableSlaveActingMaster() && this.brokerController.getMessageStoreConfig().getBrokerRole() == BrokerRole.SLAVE) {
./broker/src/main/java/org/apache/rocketmq/broker/processor/AbstractSendMessageProcessor.java:92:        final BrokerController masterBroker = this.brokerController.peekMasterBroker();
./broker/src/main/java/org/apache/rocketmq/broker/processor/PopReviveService.java:426:                if (System.currentTimeMillis() < brokerController.getShouldStartTime()) {
./broker/src/main/java/org/apache/rocketmq/broker/processor/PopReviveService.java:427:                    POP_LOGGER.info("PopReviveService Ready to run after {}", brokerController.getShouldStartTime());
./broker/src/main/java/org/apache/rocketmq/broker/processor/AdminBrokerProcessor.java:2110:        runtimeInfo.put("brokerActive", String.valueOf(this.brokerController.isSpecialServiceRunning()));
./broker/src/main/java/org/apache/rocketmq/broker/processor/PopBufferMergeService.java:70:        if (this.brokerController.getBr
...[5064 characters omitted]...
MessageCheckService;
./broker/src/main/java/org/apache/rocketmq/broker/BrokerController.java:2125:    public void setTransactionalMessageCheckService(
./broker/src/main/java/org/apache/rocketmq/broker/BrokerController.java:2126:        TransactionalMessageCheckService transactionalMessageCheckService) {
./broker/src/main/java/org/apache/rocketmq/broker/BrokerController.java:2127:        this.transactionalMessageCheckService = transactionalMessageCheckService;
./broker/src/main/java/org/apache/rocketmq/broker/BrokerController.java:2192:    public BrokerController peekMasterBroker() {
./broker/src/main/java/org/apache/rocketmq/broker/BrokerController.java:2212:    public long getShouldStartTime() {
./broker/src/main/java/org/apache/rocketmq/broker/BrokerController.java:2213:        return shouldStartTime;
./broker/src/main/java/org/apache/rocketmq/broker/controller/ReplicasManager.java:197:                this.brokerController.changeSpecialServiceStatus(true);
./broker/src/main/java/org/apache/rocketmq/broker/controller/ReplicasManager.java:228:                this.brokerController.changeSpecialServiceStatus(false);
./broker/src/test/java/org/apache/rocketmq/broker/schedule/ScheduleMessageServiceTest.java:130:        Mockito.when(brokerController.peekMasterBroker()).thenReturn(brokerController);
./broker/src/test/java/org/apache/rocketmq/broker/failover/EscapeBridgeTest.java:82:        brokerConfig.setEnableSlaveActingMaster(true);
./broker/src/test/java/org/apache/rocketmq/broker/failover/EscapeBridgeTest.java:83:        brokerConfig.setEnableRemoteEscape(true);
./broker/src/test/java/org/apache/rocketmq/broker/failover/EscapeBridgeTest.java:107:        when(brokerController.peekMasterBroker()).thenReturn(brokerController);
./broker/src/test/java/org/apache/rocketmq/broker/failover/EscapeBridgeTest.java:110:        when(brokerController.peekMasterBroker()).thenReturn(null);
./broker/src/test/java/org/apache/rocketmq/broker/failover/EscapeBridgeTest.java:123:        when(brokerController.peekMasterBroker()).thenReturn(brokerController);
./broker/src/test/java/org/apache/rocketmq/broker/failover/EscapeBridgeTest.java:126:        when(brokerController.peekMasterBroker()).thenReturn(null);
./broker/src/test/java/org/apache/rocketmq/broker/failover/EscapeBridgeTest.java:138:        when(brokerController.peekMasterBroker()).thenReturn(brokerController);
./broker/src/test/java/org/apache/rocketmq/broker/failover/EscapeBridgeTest.java:144:        when(brokerController.peekMasterBroker()).thenReturn(brokerController);
./test/src/test/java/org/apache/rocketmq/test/container/PopSlaveActingMasterIT.java:59:public class PopSlaveActingMasterIT extends ContainerIntegrationTestBase {
./test/src/test/java/org/apache/rocketmq/test/container/PopSlaveActingMasterIT.java:60:    private static final String CONSUME_GROUP = PopSlaveActingMasterIT.class.getSimpleName() + "_Consumer";
./test/src/test/java/org/apache/rocketmq/test/container/PopSlaveActingMasterIT.java:67:    public PopSlaveActingMasterIT() {
./test/src/test/java/org/apache/rocketmq/test/container/PopSlaveActingMasterIT.java:87:        producer = createProducer(PopSlaveActingMasterIT.class.getSimpleName() + "_PRODUCER");
./test/src/test/java/org/apache/rocketmq/test/container/PopSlaveActingMasterIT.java:100:        String topic = PopSlaveActingMasterIT.class.getSimpleName() + random.nextInt(65535);
./test/src/test/java/org/apache/rocketmq/test/container/PopSlaveActingMasterIT.java:171:        String topic = PopSlaveActingMasterIT.class.getSimpleName() + random.nextInt(65535);
./test/src/test/java/org/apache/rocketmq/test/container/PopSlaveActingMasterIT.java:261:        String topic = PopSlaveActingMasterIT.class.getSimpleName() + random.nextInt(65535);
./test/src/test/java/org/apache/rocketmq/test/container/PopSlaveActingMasterIT.java:353:        String topic = PopSlaveActingMasterIT.class.getSimpleName() + random.nextInt(65535);
./test/src/test/java/org/apache/rocketmq/test/container/PopSlaveActingMasterIT.java:453:        String topic = PopSlaveActingMasterIT.class.getSimpleName() + random.nextInt(65535);
./test/src/test/java/org/apache/rocketmq/test/container/ContainerIntegrationTestBase.java:352:        brokerConfig.setEnableSlaveActingMaster(brokerGroupConfig.enableSlaveActingMaster);
./test/src/test/java/org/apache/rocketmq/test/container/ContainerIntegrationTestBase.java:353:        brokerConfig.setEnableRemoteEscape(brokerGroupConfig.enableRemoteEscape);
./test/src/test/java/org/apache/rocketmq/test/container/ContainerIntegrationTestBase.java:434:        slaveBrokerConfig.setEnableSlaveActingMaster(true);
./test/src/test/java/org/apache/rocketmq/test/container/ContainerIntegrationTestBase.java:435:        slaveBrokerConfig.setEnableRemoteEscape(true);
./test/src/test/java/org/apache/rocketmq/test/container/ContainerIntegrationTestBase.java:590:        boolean enableSlaveActingMaster = true;
./test/src/test/java/org/apache/rocketmq/test/container/ContainerIntegrationTestBase.java:591:        boolean enableRemoteEscape = true;
./test/src/test/java/org/apache/rocketmq/test/container/ContainerIntegrationTestBase.java:598:            final boolean autoReplicas, boolean enableSlaveActingMaster, boolean slaveReadEnable) {
./test/src/test/java/org/apache/rocketmq/test/container/ContainerIntegrationTestBase.java:603:            this.enableSlaveActingMaster = enableSlaveActingMaster;
./test/src/test/java/org/apache/rocketmq/test/container/ScheduleSlaveActingMasterIT.java:44:public class ScheduleSlaveActingMasterIT extends ContainerIntegrationTestBase {
./test/src/test/java/org/apache/rocketmq/test/container/ScheduleSlaveActingMasterIT.java:46:    private static final String CONSUME_GROUP = ScheduleSlaveActingMasterIT.class.getSimpleName() + "_Consumer";
./test/src/test/java/org/apache/rocketmq/test/container/ScheduleSlaveActingMasterIT.java:69:        producer = createProducer(ScheduleSlaveActingMasterIT.class.getSimpleName() + "_PRODUCER");
./test/src/test/java/org/apache/rocketmq/test/container/ScheduleSlaveActingMasterIT.java:82:        String topic = ScheduleSlaveActingMasterIT.class.getSimpleName() + random.nextInt(65535);
./test/src/test/java/org/apache/rocketmq/test/container/ScheduleSlaveActingMasterIT.java:141:        String topic = ScheduleSlaveActingMasterIT.class.getSimpleName() + random.nextInt(65535);
./test/src/test/java/org/apache/rocketmq/test/container/ScheduleSlaveActingMasterIT.java:201:        String topic = ScheduleSlaveActingMasterIT.class.getSimpleName() + random.nextInt(65535);
./test/src/test/java/org/apache/rocketmq/test/container/ScheduleSlaveActingMasterIT.java:283:        String topic = ScheduleSlaveActingMasterIT.class.getSimpleName() + random.nextInt(65535);
./store/src/main/java/org/apache/rocketmq/store/timer/TimerMessageStore.java:140:    private long shouldStartTime;
./store/src/main/java/org/apache/rocketmq/store/timer/TimerMessageStore.java:142:    // True if current store is master or current brokerId is equal to the minimum brokerId of the replica group in slaveActingMaster mode.
./store/src/main/java/org/apache/rocketmq/store/timer/TimerMessageStore.java:424:        this.shouldStartTime = storeConfig.getDisappearTimeAfterStart() + System.currentTimeMillis();
./store/src/main/java/org/apache/rocketmq/store/timer/TimerMessageStore.java:1356:                    if (System.currentTimeMillis() < shouldStartTime) {
./store/src/main/java/org/apache/rocketmq/store/timer/TimerMessageStore.java:1357:                        TimerMessageStore.LOGGER.info("TimerDequeueGetService ready to run after {}.", shouldStartTime);
./store/src/main/java/org/apache/rocketmq/store/CommitLog.java:827:        } else if (needHandleHA && this.defaultMessageStore.getBrokerConfig().isEnableSlaveActingMaster()) {
./store/src/main/java/org/apache/rocketmq/store/CommitLog.java:983:        } else if (needHandleHA && this.defaultMessageStore.getBrokerConfig().isEnableSlaveActingMaster()) {
./store/src/test/java/org/apache/rocketmq/store/DefaultMessageStoreTest.java:761:        ((DefaultMessageStore) this.messageStore).getBrokerConfig().setEnableSlaveActingMaster(true);
./store/src/test/java/org/apache/rocketmq/store/DefaultMessageStoreTest.java:767:        ((DefaultMessageStore) this.messageStore).getBrokerConfig().setEnableSlaveActingMaster(false);
./store/src/test/java/org/apache/rocketmq/store/DefaultMessageStoreTest.java:777:        ((DefaultMessageStore) this.messageStore).getBrokerConfig().setEnableSlaveActingMaster(true);
./store/src/test/java/org/apache/rocketmq/store/DefaultMessageStoreTest.java:783:        ((DefaultMessageStore) this.messageStore).getBrokerConfig().setEnableSlaveActingMaster(false);
./store/src/test/java/org/apache/rocketmq/store/HATest.java:162:    public void testSemiSyncReplicaWhenSlaveActingMaster() throws Exception {
./store/src/test/java/org/apache/rocketmq/store/HATest.java:166:        ((DefaultMessageStore) messageStore).getBrokerConfig().setEnableSlaveActingMaster(true);
./store/src/test/java/org/apache/rocketmq/store/HATest.java:194:        ((DefaultMessageStore) messageStore).getBrokerConfig().setEnableSlaveActingMaster(false);
./store/src/test/java/org/apache/rocketmq/store/HATest.java:202:        ((DefaultMessageStore) messageStore).getBrokerConfig().setEnableSlaveActingMaster(true);
./store/src/test/java/org/apache/rocketmq/store/HATest.java:231:        ((DefaultMessageStore) messageStore).getBrokerConfig().setEnableSlaveActingMaster(false);
14:SlaveActingMasterMode.md
diff --git a/pom.xml b/pom.xml
index c82e89b7f..5861b9ba4 100644
--- a/pom.xml
+++ b/pom.xml
@@ -378,7 +378,7 @@
                     <forkCount>1</forkCount>
                     <reuseForks>true</reuseForks>
                     <excludes>
-                        <exclude>**/IT*.java</exclude>
+<exclude>**/IT*.java</exclude><exclude>%regex[.*MixCommitlogTest.*]</exclude>
                     </excludes>
                 </configuration>
             </plugin>

~~~

#### 8. bash

~~~
cd /testbed/broker/src/test/java/org/apache/rocketmq/broker; tail -n +17 failover/EscapeBridgeTest.java
~~~

**Result 8**

~~~
exit code 0, 0.1s

package org.apache.rocketmq.broker.failover;

import java.nio.ByteBuffer;
import java.nio.charset.StandardCharsets;
import org.apache.rocketmq.broker.BrokerController;
import org.apache.rocketmq.client.producer.DefaultMQProducer;
import org.apache.rocketmq.common.BrokerConfig;
import org.apache.rocketmq.common.message.MessageExtBrokerInner;
import org.apache.rocketmq.store.DefaultMessageStore;
import org.apache.rocketmq.store.GetMessageResult;
import org.apache.rocketmq.store.PutMessageResult;
import org.apache.rocketmq.store.PutMessageStatus;
import org.apache.rocketmq.store.SelectMappedBufferResult;
import org.apache.rocketmq.store.logfile.DefaultMappedFile;
import org.apache.rocketmq.store.logfile.MappedFile;
import org.assertj.core.api.Assertions;
import org.junit.After;
import org.junit.Before;
import org.junit.Test;
import org.junit.runner.RunWith;
import org.mockito.Mock;
import org.mockito.junit.MockitoJUnitRunner;

import static org.mockito.ArgumentMatchers.any;
import static org.mockito.Mockito.when;

@RunWith(MockitoJUnitRunner.class)
public class EscapeBridgeTest {

    private EscapeBridge escapeBridge;

    @Mock
    private BrokerController brokerController;

    @Mock
    private MessageExtBrokerInner messageExtBrokerInner;

    private BrokerConfig brokerConfig;

    @Mock
    private DefaultMessageStore defaultMessageStore;

    private GetMessageResult getMessageResult;

    @Mock
    private DefaultMQProducer defaultMQProducer;

    private static final String BROKER_NAME = "broker_a";

    private static final String TEST_TOPIC = "TEST_TOPIC";

    private static final int DEFAULT_QUEUE_ID = 0;


    @Before
    public void before() throws Exception {
        brokerConfig = new BrokerConfig();
        getMessageResult = new GetMessageResult();
        brokerConfig.setBrokerName(BROKER_NAME);
        when(brokerController.getBrokerConfig()).thenReturn(brokerConfig);

        escapeBridge = new EscapeBridge(brokerController);
        messageExtBrokerInner = new MessageExtBrokerInner();
        when(brokerController.getMessageStore()).thenReturn(defaultMessageStore);
        brokerConfig.setEnableSlaveActingMaster(true);
        brokerConfig.setEnableRemoteEscape(true);
        escapeBridge.start();
        defaultMQProducer.start();
    }

    @After
    public void after() {
        escapeBridge.shutdown();
        brokerController.shutdown();
        defaultMQProducer.shutdown();
    }

    @Test
    public void putMessageTest() {
        messageExtBrokerInner.setTopic(TEST_TOPIC);
        messageExtBrokerInner.setQueueId(DEFAULT_QUEUE_ID);
        messageExtBrokerInner.setBody("Hello World".getBytes(StandardCharsets.UTF_8));
        // masterBroker is null
        final PutMessageResult result1 = escapeBridge.putMessage(messageExtBrokerInner);
        assert result1 != null;
        assert PutMessageStatus.PUT_TO_REMOTE_BROKER_FAIL.equals(result1.getPutMessageStatus());

        // masterBroker is not null
        messageExtBrokerInner.setBody("Hello World2".getBytes(StandardCharsets.UTF_8));
        when(brokerController.peekMasterBroker()).thenReturn(brokerController);
        Assertions.assertThatCode(() -> escapeBridge.putMessage(messageExtBrokerInner)).doesNotThrowAnyException();

        when(brokerController.peekMasterBroker()).thenReturn(null);
        final PutMessageResult result3 = escapeBridge.putMessage(messageExtBrokerInner);
        assert result3 != null;
        assert PutMessageStatus.PUT_TO_REMOTE_BROKER_FAIL.equals(result3.getPutMessageStatus());
    }

    @Test
    public void asyncPutMessageTest() {

        // masterBroker is null
        Assertions.assertThatCode(() -> escapeBridge.asyncPutMessage(messageExtBrokerInner)).doesNotThrowAnyException();

        // masterBroker is not null
        when(brokerController.peekMasterBroker()).thenReturn(brokerController);
        Assertions.assertThatCode(() -> escapeBridge.asyncPutMessage(messageExtBrokerInner)).doesNotThrowAnyException();

        when(brokerController.peekMasterBroker()).thenReturn(null);
        Assertions.assertThatCode(() -> escapeBridge.asyncPutMessage(messageExtBrokerInner)).doesNotThrowAnyException();
    }

    @Test
    public void putMessageToSpecificQueueTest() {
        // masterBroker is null
        final PutMessageResult result1 = escapeBridge.putMessageToSpecificQueue(messageExtBrokerInner);
        assert result1 != null;
        assert PutMessageStatus.PUT_TO_REMOTE_BROKER_FAIL.equals(result1.getPutMessageStatus());

        // masterBroker is not null
        when(brokerController.peekMasterBroker()).thenReturn(brokerController);
        Assertions.assertThatCode(() -> escapeBridge.putMessageToSpecificQueue(messageExtBrokerInner)).doesNotThrowAnyException();
    }

    @Test
    public void getMessageTest() {
        when(brokerController.peekMasterBroker()).thenReturn(brokerController);
        when(brokerController.getMessageStoreByBrokerName(any())).thenReturn(defaultMessageStore);
        Assertions.assertThatCode(() -> escapeBridge.putMessage(messageExtBrokerInner)).doesNotThrowAnyException();

        Assertions.assertThatCode(() -> escapeBridge.getMessage(TEST_TOPIC, 0, DEFAULT_QUEUE_ID, BROKER_NAME)).doesNotThrowAnyException();
    }

    @Test
    public void getMessageFromRemoteTest() {
        Assertions.assertThatCode(() -> escapeBridge.getMessageFromRemote(TEST_TOPIC, 1, DEFAULT_QUEUE_ID, BROKER_NAME)).doesNotThrowAnyException();
    }

    @Test
    public void decodeMsgListTest() {
        ByteBuffer byteBuffer = ByteBuffer.allocate(10);
        MappedFile mappedFile = new DefaultMappedFile();
        SelectMappedBufferResult result = new SelectMappedBufferResult(0, byteBuffer, 10, mappedFile);

        getMessageResult.addMessage(result);
        Assertions.assertThatCode(() -> escapeBridge.decodeMsgList(getMessageResult)).doesNotThrowAnyException();
    }

}

~~~

#### 9. bash

~~~
cd /testbed/broker/src/test/java/org/apache/rocketmq/broker; tail -n +60 transaction/queue/TransactionalMessageServiceImplTest.java; tail -n +55 transaction/queue/TransactionalMessageBridgeTest.java
~~~

**Result 9**

~~~
exit code 0, 0.2s
import static org.mockito.ArgumentMatchers.anyString;
import static org.mockito.Mockito.doAnswer;
import static org.mockito.Mockito.when;

@RunWith(MockitoJUnitRunner.class)
public class TransactionalMessageServiceImplTest {

    private TransactionalMessageService queueTransactionMsgService;

    @Mock
    private TransactionalMessageBridge bridge;

    @Spy
    private BrokerController brokerController = new BrokerController(new BrokerConfig(), new NettyServerConfig(),
        new NettyClientConfig(), new MessageStoreConfig());

    @Mock
    private AbstractTransactionalMessageCheckListener listener;

    @Before
    public void init() {
        listener.setBrokerController(brokerController);
        queueTransactionMsgService = new TransactionalMessageServiceImpl(bridge);
        brokerController.getMessageStoreConfig().setFileReservedTime(3);
    }

    @Test
    public void testPrepareMessage() {
        MessageExtBrokerInner inner = createMessageBrokerInner();
        when(bridge.putHalfMessage(any(MessageExtBrokerInner.class))).thenReturn(new PutMessageResult
            (PutMessageStatus.PUT_OK, new AppendMessageResult(AppendMessageStatus.PUT_OK)));
        PutMessageResult result = queueTransactionMsgService.prepareMessage(inner);
        assert result.isOk();
    }

    @Test
    public void testCommitMessage() {
        when(bridge.lookMessageByOffset(anyLong())).thenReturn(createMessageBrokerInner());
        OperationResult result = queueTransactionMsgService.commitMessage(createEndTransactionRequestHeader(MessageSysFlag.TRANSACTION_COMMIT_TYPE));
        assertThat(result.getResponseCode()).isEqualTo(ResponseCode.SUCCESS);
    }

    @Test
    public void testRollbackMessage() {
        when(bridge.lookMessageByOffset(anyLong())).thenReturn(createMessageBrokerInner());
        OperationResult result = queueTransactionMsgService.commitMessage(createEndTransactionRequestHeader(MessageSysFlag.TRANSACTION_ROLLBACK_TYPE));
        assertThat(result.getResponseCode()).isEqualTo(ResponseCode.SUCCESS);
    }

    @Test
    public void testCheck_withDiscard() {
        when(bridge.fetchMessageQueues(TopicValidator.RMQ_SYS_TRANS_HALF_TOPIC)).thenReturn(createMessageQueueSet(TopicValidator.RMQ_SYS_TRANS_HALF_TOPIC));
        when(bridge.getHalfMessage(0, 0, 1)).thenReturn(createDiscardPullResult(TopicValidator.RMQ_SYS_TRANS_HALF_TOPIC, 5, "hellp", 1));
        when(bridge.getHalfMessage(0, 1, 1)).thenReturn(createPullResult(TopicValidator.RMQ_SYS_TRANS_HALF_TOPIC, 6, "hellp", 0));
        when(bridge.getOpMessage(anyInt(), anyLong(), anyInt())).thenReturn(createOpPulResult(TopicValidator.RMQ_SYS_TRANS_OP_HALF_TOPIC, 1, "10", 1));
        long timeOut = this.brokerController.getBrokerConfig().getTransactionTimeOut();
        int checkMax = this.brokerController.getBrokerConfig().getTransactionCheckMax();
        final AtomicInteger checkMessage = new AtomicInteger(0);
        doAnswer(new Answer() {
            @Override
            public Object answer(InvocationOnMock invocation) {
                checkMessage.addAndGet(1);
                return null;
            }
        }).when(listener).resolveDiscardMsg(any(MessageExt.class));
        queueTransactionMsgService.check(timeOut, checkMax, listener);
        assertThat(checkMessage.get()).isEqualTo(1);
    }

    @Test
    public void testCheck_withCheck() {
        when(bridge.fetchMessageQueues(TopicValidator.RMQ_SYS_TRANS_HALF_TOPIC)).thenReturn(createMessageQueueSet(TopicValidator.RMQ_SYS_TRANS_HALF_TOPIC));
        when(bridge.getHalfMessage(0, 0, 1)).thenReturn(createPullResult(TopicValidator.RMQ_SYS_TRANS_HALF_TOPIC, 5, "hello", 1));
        when(bridge.getHalfMessage(0, 1, 1)).thenReturn(createPullResult(TopicValidator.RMQ_SYS_TRANS_HALF_TOPIC, 6, "hellp", 0));
        when(bridge.getOpMessage(anyInt(), anyLong(), anyInt())).thenReturn(createPullResult(TopicValidator.RMQ_SYS_TRANS_OP_HALF_TOPIC, 1, "5", 0));
        when(bridge.getBrokerController()).thenReturn(this.brokerController);
        when(bridge.renewHalfMessageInner(any(MessageExtBrokerInner.class))).thenReturn(createMessageBrokerInner());
        when(bridge.putMessageReturnResult(any(MessageExtBrokerInner.class))).thenReturn(new PutMessageResult
            (PutMessageStatus.PUT_OK, new AppendMessageResult(AppendMessageStatus.PUT_OK)));
        long timeOut = this.brokerController.getBrokerConfig().getTransactionTimeOut();
        final int checkMax = this.brokerController.getBrokerConfig().getTransactionCheckMax();
        final AtomicInteger checkMessage = new AtomicInteger(0);
        doAnswer(new Answer() {
            @Override
            public Object answer(InvocationOnMock invocation) {
                checkMessage.addAndGet(1);
                return checkMessage;
            }
        }).when(listener).resolveHalfMsg(any(MessageExt.class));
        queueTransactionMsgService.check(timeOut, checkMax, listener);
        assertThat(checkMessage.get()).isEqualTo(1);
    }

    @Test
    public void testDeletePrepareMessage() {
        when(bridge.putOpMessage(any(MessageExt.class), anyString())).thenReturn(true);
        boolean res = queueTransactionMsgService.deletePrepareMessage(createMessageBrokerInner());
        assertThat(res).isTrue();
    }

    @Test
    public void testOpen() {
        boolean isOpen = queueTransactionMsgService.open();
        assertThat(isOpen).isTrue();
    }

    private PullResult createDiscardPullResult(String topic, long queueOffset, String body, int size) {
        PullResult result = createPullResult(topic, queueOffset, body, size);
        List<MessageExt> msgs = result.getMsgFoundList();
        for (MessageExt msg : msgs) {
            msg.putUserProperty(MessageConst.PROPERTY_TRANSACTION_CHECK_TIMES, "100000");
        }
        return result;
    }

    private PullResult createPullResult(String topic, long queueOffset, String body, int size) {
        PullResult result = null;
        if (0 == size) {

...[139 characters omitted]...
tatus.FOUND, 1, 0, 1,
                getMessageList(queueOffset, topic, body, 1));
            return result;
        }
        return result;
    }

    private PullResult createOpPulResult(String topic, long queueOffset, String body, int size) {
        PullResult result = createPullResult(topic, queueOffset, body, size);
        List<MessageExt> msgs = result.getMsgFoundList();
        for (MessageExt msg : msgs) {
            msg.setTags(TransactionalMessageUtil.REMOVETAG);
        }
        return result;
    }

    private PullResult createImmunityPulResult(String topic, long queueOffset, String body, int size) {
        PullResult result = createPullResult(topic, queueOffset, body, size);
        List<MessageExt> msgs = result.getMsgFoundList();
        for (MessageExt msg : msgs) {
            msg.putUserProperty(MessageConst.PROPERTY_CHECK_IMMUNITY_TIME_IN_SECONDS, "0");
        }
        return result;
    }

    private List<MessageExt> getMessageList(long queueOffset, String topic, String body, int size) {
        List<MessageExt> msgs = new ArrayList<>();
        for (int i = 0; i < size; i++) {
            MessageExt messageExt = createMessageBrokerInner(queueOffset, topic, body);
            msgs.add(messageExt);
        }
        return msgs;
    }

    private Set<MessageQueue> createMessageQueueSet(String topic) {
        Set<MessageQueue> messageQueues = new HashSet<>();
        MessageQueue messageQueue = new MessageQueue(topic, "DefaultCluster", 0);
        messageQueues.add(messageQueue);
        return messageQueues;
    }

    private EndTransactionRequestHeader createEndTransactionRequestHeader(int status) {
        EndTransactionRequestHeader header = new EndTransactionRequestHeader();
        header.setCommitLogOffset(123456789L);
        header.setCommitOrRollback(status);
        header.setMsgId("12345678");
        header.setTransactionId("123");
        header.setProducerGroup("testTransactionGroup");
        header.setTranStateTableOffset(1234L);
        return header;
    }

    private MessageExtBrokerInner createMessageBrokerInner(long queueOffset, String topic, String body) {
        MessageExtBrokerInner inner = new MessageExtBrokerInner();
        inner.setBornTimestamp(System.currentTimeMillis() - 80000);
        inner.setTransactionId("123456123");
        inner.setTopic(topic);
        inner.setQueueOffset(queueOffset);
        inner.setBody(body.getBytes());
        inner.setMsgId("123456123");
        inner.setQueueId(0);
        inner.setTopic("hello");
        return inner;
    }

    private MessageExtBrokerInner createMessageBrokerInner() {
        return createMessageBrokerInner(1, "testTopic", "hello world");
    }
}
import static org.mockito.ArgumentMatchers.anyLong;
import static org.mockito.ArgumentMatchers.anyString;
import static org.mockito.Mockito.when;

@RunWith(MockitoJUnitRunner.class)
public class TransactionalMessageBridgeTest {

    private TransactionalMessageBridge transactionBridge;

    @Spy
    private BrokerController brokerController = new BrokerController(new BrokerConfig(), new NettyServerConfig(),
        new NettyClientConfig(), new MessageStoreConfig());

    @Mock
    private MessageStore messageStore;

    @Before
    public void init() {
        brokerController.setMessageStore(messageStore);
        transactionBridge = new TransactionalMessageBridge(brokerController, messageStore);
    }

    @Test
    public void testPutOpMessage() {
        boolean isSuccess = transactionBridge.putOpMessage(createMessageBrokerInner(), TransactionalMessageUtil.REMOVETAG);
        assertThat(isSuccess).isTrue();
    }

    @Test
    public void testPutHalfMessage() {
        when(messageStore.putMessage(any(MessageExtBrokerInner.class))).thenReturn(new PutMessageResult
            (PutMessageStatus.PUT_OK, new AppendMessageResult(AppendMessageStatus.PUT_OK)));
        PutMessageResult result = transactionBridge.putHalfMessage(createMessageBrokerInner());
        assertThat(result.getPutMessageStatus()).isEqualTo(PutMessageStatus.PUT_OK);
    }

    @Test
    public void testAsyncPutHalfMessage() throws Exception {
        when(messageStore.asyncPutMessage(any(MessageExtBrokerInner.class)))
                .thenReturn(CompletableFuture.completedFuture(new PutMessageResult(PutMessageStatus.PUT_OK, new AppendMessageResult(AppendMessageStatus.PUT_OK))));
        CompletableFuture<PutMessageResult> result = transactionBridge.asyncPutHalfMessage(createMessageBrokerInner());
        assertThat(result.get().getPutMessageStatus()).isEqualTo(PutMessageStatus.PUT_OK);
    }

    @Test
    public void testFetchMessageQueues() {
        Set<MessageQueue> messageQueues = transactionBridge.fetchMessageQueues(TopicValidator.RMQ_SYS_TRANS_HALF_TOPIC);
        assertThat(messageQueues.size()).isEqualTo(1);
    }

    @Test
    public void testFetchConsumeOffset() {
        MessageQueue mq = new MessageQueue(TransactionalMessageUtil.buildOpTopic(), this.brokerController.getBrokerConfig().getBrokerName(),
            0);
        long offset = transactionBridge.fetchConsumeOffset(mq);
        assertThat(offset).isGreaterThan(-1);
    }

    @Test
    public void updateConsumeOffset() {
        MessageQueue mq = new MessageQueue(TransactionalMessageUtil.buildOpTopic(), this.brokerController.getBrokerConfig().getBrokerName(),
            0);
        transactionBridge.updateConsumeOffset(mq, 0);
    }

    @Test
    public void testGetHalfMessage() {
        when(messageStore.getMessage(anyString(), anyString(), anyInt(), anyLong(), anyInt(),  ArgumentMatchers.nullable(MessageFilter.class))).thenReturn(createGetMessageResult(GetMessageStatus.NO_MESSAGE_IN_QUEUE));
        PullResult result = transactionBridge.getHalfMessage(0, 0, 1);
        assertThat(result.getPullStatus()).isEqualTo(PullStatus.NO_NEW_MSG);
    }

    @Test
    public void testGetOpMessage() {
        when(messageStore.getMessage(anyString(), anyString(), anyInt(), anyLong(), anyInt(),  ArgumentMatchers.nullable(MessageFilter.class))).thenReturn(createGetMessageResult(GetMessageStatus.NO_MESSAGE_IN_QUEUE));
        PullResult result = transactionBridge.getOpMessage(0, 0, 1);
        assertThat(result.getPullStatus()).isEqualTo(PullStatus.NO_NEW_MSG);
    }

    @Test
    public void testPutMessageReturnResult() {
        when(messageStore.putMessage(any(MessageExtBrokerInner.class))).thenReturn(new PutMessageResult
            (PutMessageStatus.PUT_OK, new AppendMessageResult(AppendMessageStatus.PUT_OK)));
        PutMessageResult result = transactionBridge.putMessageReturnResult(createMessageBrokerInner());
        assertThat(result.getPutMessageStatus()).isEqualTo(PutMessageStatus.PUT_OK);
    }

    @Test
    public void testPutMessage() {
        when(messageStore.putMessage(any(MessageExtBrokerInner.class))).thenReturn(new PutMessageResult
            (PutMessageStatus.PUT_OK, new AppendMessageResult(AppendMessageStatus.PUT_OK)));
        Boolean success = transactionBridge.putMessage(createMessageBrokerInner());
        assertThat(success).isEqualTo(true);
    }

    @Test
    public void testRenewImmunityHalfMessageInner() {
        MessageExt messageExt = createMessageBrokerInner();
        final String offset = "123456789";
        MessageExtBrokerInner msgInner = transactionBridge.renewImmunityHalfMessageInner(messageExt);
        MessageAccessor.putProperty(msgInner, MessageConst.PROPERTY_TRANSACTION_PREPARED_QUEUE_OFFSET,offset);
        assertThat(msgInner).isNotNull();
        Map<String,String> properties = msgInner.getProperties();
        assertThat(properties).isNotNull();
        String resOffset = properties.get(MessageConst.PROPERTY_TRANSACTION_PREPARED_QUEUE_OFFSET);
        assertThat(resOffset).isEqualTo(offset);
    }


    @Test
    public void testRenewHalfMessageInner() {
        MessageExt messageExt = new MessageExt();
        long bornTimeStamp = messageExt.getBornTimestamp();
        MessageExt messageExtRes = transactionBridge.renewHalfMessageInner(messageExt);
        assertThat( messageExtRes.getBornTimestamp()).isEqualTo(bornTimeStamp);
    }

    @Test
    public void testLookMessageByOffset(){
        when(messageStore.lookMessageByOffset(anyLong())).thenReturn(new MessageExt());
        MessageExt messageExt = transactionBridge.lookMessageByOffset(123);
        assertThat(messageExt).isNotNull();
    }

    @Test
    public void testGetHalfMessageStatusFound() {
        when(messageStore
                .getMessage(anyString(), anyString(), anyInt(), anyLong(), anyInt(), ArgumentMatchers.nullable(MessageFilter.class)))
                .thenReturn(createGetMessageResult(GetMessageStatus.FOUND));
        PullResult result = transactionBridge.getHalfMessage(0, 0, 1);
        assertThat(result.getPullStatus()).isEqualTo(PullStatus.FOUND);
    }

    @Test
    public void testGetHalfMessageNull() {
        when(messageStore
                .getMessage(anyString(), anyString(), anyInt(), anyLong(), anyInt(), ArgumentMatchers.nullable(MessageFilter.class)))
                .thenReturn(null);
        PullResult result = transactionBridge.getHalfMessage(0, 0, 1);
        assertThat(result).isNull();
    }

    private GetMessageResult createGetMessageResult(GetMessageStatus status) {
        GetMessageResult getMessageResult = new GetMessageResult();
        getMessageResult.setStatus(status);
        getMessageResult.setMinOffset(100);
        getMessageResult.setMaxOffset(1024);
        getMessageResult.setNextBeginOffset(516);
        return getMessageResult;
    }

    private MessageExtBrokerInner createMessageBrokerInner() {
        MessageExtBrokerInner inner = new MessageExtBrokerInner();
        inner.setTransactionId("12342123444");
        inner.setBornTimestamp(System.currentTimeMillis());
        inner.setBody("prepare".getBytes());
        inner.setMsgId("123456-123");
        inner.setQueueId(0);
        inner.setTopic("hello");
        return inner;
    }
}

~~~

#### 10. bash

~~~
cd /testbed/broker/src/main/java/org/apache/rocketmq/broker; grep -n -i "changeSpecialServiceStatus\|minBrokerIdInGroup\|transactionalMessageCheckService\|escapeBridge\|initialTransaction" BrokerController.java; grep -n "changeSpecialServiceStatus(\|changeTransactionCheckServiceStatus\|public synchronized void change\|private void onMasterO\|void startService\|public BrokerController peekMaster\|void updateMinBroker" BrokerController.java | cut -d: -f1 | while read l; do echo "--- $l"; done; awk '/void changeSpecialServiceStatus/,0' BrokerController.java | head -120
~~~

**Result 10**

~~~
exit code 0, 0.5s
55:import org.apache.rocketmq.broker.failover.EscapeBridge;
99:import org.apache.rocketmq.broker.transaction.TransactionalMessageCheckService;
244:    protected TransactionalMessageCheckService transactionalMessageCheckService;
253:    protected EscapeBridge escapeBridge;
258:    protected volatile long minBrokerIdInGroup = 0;
386:        this.escapeBridge = new EscapeBridge(this);
742:                    this.timerMessageStore.registerEscapeBridgeHook(msg -> escapeBridge.putMessage(msg));
779:            initialTransaction();
888:    private void initialTransaction() {
900:        this.transactionalMessageCheckService = new TransactionalMessageCheckService(this);
1347:        if (this.transactionalMessageCheckService != null) {
1348:            this.transactionalMessageCheckService.shutdown(false);
1355:        if (this.escapeBridge != null) {
1356:            escapeBridge.shutdown();
1493:        if (this.escapeBridge != null) {
1494:            this.escapeBridge.start();
1524:            changeSpecialServiceStatus(this.brokerConfig.getBrokerId() == MixAll.MASTER_ID);
1799:        this.minBrokerIdInGroup = minBrokerId;
1802:        this.changeSpecialServiceStatus(this.brokerConfig.getBrokerId() == minBrokerId);
1811:        this.changeSpecialServiceStatus(this.brokerConfig.getBrokerId() == MixAll.MASTER_ID);
1820:        this.changeSpecialServiceStatus(false);
1876:            this.minBrokerIdInGroup, this.minBrokerAddrInGroup, minBrokerId, minBrokerAddr);
1878:        this.minBrokerIdInGroup = minBrokerId;
1881:        this.changeSpecialServiceStatus(this.brokerConfig.getBrokerId() == this.minBrokerIdInGroup);
1894:        if (this.minBrokerIdInGroup == MixAll.MASTER_ID) {
1903:                    if (minBrokerId != this.minBrokerIdInGroup) {
1905:                        if (minBrokerId > this.minBrokerIdInGroup) {
1923:                        if (minBrokerId != this.minBrokerIdInGroup) {
1937:    public void changeSpecialServiceStatus(boolean shouldStart) {
1959:                this.transactionalMessageCheckService.start();
1961:                this.transactionalMessageCheckService.shutdown(true);
2121:    public TransactionalMessageCheckService getTransactionalMessageCheckService() {
2122:        return transactionalMessageCheckService;
2125:    public void setTransactionalMessageCheckService(
2126:        TransactionalMessageCheckService transactionalMessageCheckService) {
2127:        this.transactionalMessageCheckService = transactionalMessageCheckService;
2188:    public long getMinBrokerIdInGroup() {
2208:    public EscapeBridge getEscapeBridge() {
2209:        return escapeBridge;
--- 1524
--- 1796
--- 1802
--- 1808
--- 1811
--- 1820
--- 1831
--- 1843
--- 1881
--- 1899
--- 1917
--- 1937
--- 1947
--- 1955
--- 1967
--- 2192
    public void changeSpecialServiceStatus(boolean shouldStart) {

        for (BrokerAttachedPlugin brokerAttachedPlugin : brokerAttachedPlugins) {
            if (brokerAttachedPlugin != null) {
                brokerAttachedPlugin.statusChanged(shouldStart);
            }
        }

        changeScheduleServiceStatus(shouldStart);

        changeTransactionCheckServiceStatus(shouldStart);

        if (this.ackMessageProcessor != null) {
            LOG.info("Set PopReviveService Status to {}", shouldStart);
            this.ackMessageProcessor.setPopReviveServiceStatus(shouldStart);
        }
    }

    private synchronized void changeTransactionCheckServiceStatus(boolean shouldStart) {
        if (isTransactionCheckServiceStart != shouldStart) {
            LOG.info("TransactionCheckService status changed to {}", shouldStart);
            if (shouldStart) {
                this.transactionalMessageCheckService.start();
            } else {
                this.transactionalMessageCheckService.shutdown(true);
            }
            isTransactionCheckServiceStart = shouldStart;
        }
    }

    public synchronized void changeScheduleServiceStatus(boolean shouldStart) {
        if (isScheduleServiceStart != shouldStart) {
            LOG.info("ScheduleServiceStatus changed to {}", shouldStart);
            if (shouldStart) {
                this.scheduleMessageService.start();
            } else {
                this.scheduleMessageService.stop();
            }
            isScheduleServiceStart = shouldStart;

            if (timerMessageStore != null) {
                timerMessageStore.setShouldRunningDequeue(shouldStart);
            }
        }
    }

    public MessageStore getMessageStoreByBrokerName(String brokerName) {
        if (this.brokerConfig.getBrokerName().equals(brokerName)) {
            return this.getMessageStore();
        }
        return null;
    }

    public BrokerIdentity getBrokerIdentity() {
        if (messageStoreConfig.isEnableDLegerCommitLog()) {
            return new BrokerIdentity(
                brokerConfig.getBrokerClusterName(), brokerConfig.getBrokerName(),
                Integer.parseInt(messageStoreConfig.getdLegerSelfId().substring(1)), brokerConfig.isInBrokerContainer());
        } else {
            return new BrokerIdentity(
                brokerConfig.getBrokerClusterName(), brokerConfig.getBrokerName(),
                brokerConfig.getBrokerId(), brokerConfig.isInBrokerContainer());
        }
    }

    public TopicConfigManager getTopicConfigManager() {
        return topicConfigManager;
    }

    public void setTopicConfigManager(TopicConfigManager topicConfigManager) {
        this.topicConfigManager = topicConfigManager;
    }

    public TopicQueueMappingManager getTopicQueueMappingManager() {
        return topicQueueMappingManager;
    }

    public String getHAServerAddr() {
        return this.brokerConfig.getBrokerIP2() + ":" + this.messageStoreConfig.getHaListenPort();
    }

    public RebalanceLockManager getRebalanceLockManager() {
        return rebalanceLockManager;
    }

    public SlaveSynchronize getSlaveSynchronize() {
        return slaveSynchronize;
    }

    public ScheduledExecutorService getScheduledExecutorService() {
        return scheduledExecutorService;
    }

    public ExecutorService getPullMessageExecutor() {
        return pullMessageExecutor;
    }

    public ExecutorService getPutMessageFutureExecutor() {
        return putMessageFutureExecutor;
    }

    public void setPullMessageExecutor(ExecutorService pullMessageExecutor) {
        this.pullMessageExecutor = pullMessageExecutor;
    }

    public BlockingQueue<Runnable> getSendThreadPoolQueue() {
        return sendThreadPoolQueue;
    }

    public BlockingQueue<Runnable> getAckThreadPoolQueue() {
        return ackThreadPoolQueue;
    }

    public FilterServerManager getFilterServerManager() {
        return filterServerManager;
    }

    public BrokerStatsManager getBrokerStatsManager() {
        return brokerStatsManager;
    }

~~~

#### 11. bash

~~~
cd /testbed/broker/src/main/java/org/apache/rocketmq/broker; grep -n "sendMessageToSpecificBroker" out/BrokerOuterAPI.java; awk '/public SendResult sendMessageToSpecificBroker/,0' out/BrokerOuterAPI.java | head -190; sed -n 2150,2225p BrokerController.java; sed -n 2160,2205p BrokerController.java >/dev/null
~~~

**Result 11**

~~~
exit code 0, 0.4s
876:    public SendResult sendMessageToSpecificBroker(String brokerAddr, final String brokerName,
885:    public CompletableFuture<SendResult> sendMessageToSpecificBrokerAsync(String brokerAddr, final String brokerName,
901:                        LOGGER.error("processSendResponse in sendMessageToSpecificBrokerAsync failed, msgId=" + msgId, e);
910:            LOGGER.error("invokeAsync failed in sendMessageToSpecificBrokerAsync, msgId=" + msgId, t);
    public SendResult sendMessageToSpecificBroker(String brokerAddr, final String brokerName,
                                                  final MessageExt msg, String group,
                                                  long timeoutMillis) throws RemotingException, MQBrokerException, InterruptedException {

        RemotingCommand request = buildSendMessageRequest(msg, group);
        RemotingCommand response = this.remotingClient.invokeSync(brokerAddr, request, timeoutMillis);
        return this.processSendResponse(brokerName, msg, response);
    }

    public CompletableFuture<SendResult> sendMessageToSpecificBrokerAsync(String brokerAddr, final String brokerName,
                                                                          final MessageExt msg, String group,
                                                                          long timeoutMillis) {
        RemotingCommand request = buildSendMessageRequest(msg, group);

        CompletableFuture<SendResult> cf = new CompletableFuture<>();
        final String msgId = msg.getMsgId();
        try {
            this.remotingClient.invokeAsync(brokerAddr, request, timeoutMillis, responseFuture -> {
                RemotingCommand response = responseFuture.getResponseCommand();
                if (null != response) {
                    SendResult sendResult = null;
                    try {
                        sendResult = this.processSendResponse(brokerName, msg, response);
                        cf.complete(sendResult);
                    } catch (MQBrokerException | RemotingCommandException e) {
                        LOGGER.error("processSendResponse in sendMessageToSpecificBrokerAsync failed, msgId=" + msgId, e);
                        cf.completeExceptionally(e);
                    }
                } else {
                    cf.complete(null);
                }

            });
        } catch (Throwable t) {
            LOGGER.error("invokeAsync failed in sendMessageToSpecificBrokerAsync, msgId=" + msgId, t);
            cf.completeExceptionally(t);
        }
        return cf;
    }

    private static RemotingCommand buildSendMessageRequest(MessageExt msg, String group) {
        SendMessageRequestHeaderV2 requestHeaderV2 = buildSendMessageRequestHeaderV2(msg, group);
        RemotingCommand request = RemotingCommand.createRequestCommand(RequestCode.SEND_MESSAGE_V2, requestHeaderV2);

        request.setBody(msg.getBody());
        return request;
    }

    private static SendMessageRequestHeaderV2 buildSendMessageRequestHeaderV2(MessageExt msg, String group) {
        SendMessageRequestHeader requestHeader = new SendMessageRequestHeader();
        requestHeader.setProducerGroup(group);
        requestHeader.setTopic(msg.getTopic());
        requestHeader.setDefaultTopic(TopicValidator.AUTO_CREATE_TOPIC_KEY_TOPIC);
        requestHeader.setDefaultTopicQueueNums(8);
        requestHeader.setQueueId(msg.getQueueId());
        requestHeader.setSysFlag(msg.getSysFlag());
        requestHeader.setBornTimestamp(msg.getBornTimestamp());
        requestHeader.setFlag(msg.getFlag());
        requestHeader.setProperties(MessageDecoder.messageProperties2String(msg.getProperties()));
        requestHeader.setReconsumeTimes(msg.getReconsumeTimes());
        requestHeader.setBatch(false);

        SendMessageRequestHeaderV2 requestHeaderV2 = SendMessageRequestHeaderV2.createSendMessageRequestHeaderV2(requestHeader);
        return requestHeaderV2;
    }

    private SendResult processSendResponse(
            final String brokerName,
            final Message msg,
            final RemotingCommand response
    ) throws MQBrokerException, RemotingCommandException {
        switch (response.getCode()) {
            case ResponseCode.FLUSH_DISK_TIMEOUT:
            case ResponseCode.FLUSH_SLAVE_TIMEOUT:
            case ResponseCode.SLAVE_NOT_AVAILABLE:
            case ResponseCode.SUCCESS: {
                SendStatus sendStatus = SendStatus.SEND_OK;
                switch (response.getCode()) {
                    case ResponseCode.FLUSH_DISK_TIMEOUT:
                        sendStatus = SendStatus.FLUSH_DISK_TIMEOUT;
                        break;
                    case ResponseCode.FLUSH_SLAVE_TIMEOUT:
                        sendStatus = SendStatus.FLUSH_SLAVE_TIMEOUT;
                        break;
                    case ResponseCode.SLAVE_NOT_AVAILABLE:
                        sendStatus = SendStatus.SLAVE_NOT_AVAILABLE;
                        break;
                    case ResponseCode.SUCCESS:
                        sendStatus = SendStatus.SEND_OK;
                        break;
                    default:
                        assert false;
                        break;
                }

                SendMessageResponseHeader responseHeader =
                        (SendMessageResponseHeader) response.decodeCommandCustomHeader(SendMessageResponseHeader.class);

                //If namespace not null , reset Topic without namespace.
                String topic = msg.getTopic();

                MessageQueue messageQueue = new MessageQueue(topic, brokerName, responseHeader.getQueueId());

                String uniqMsgId = MessageClientIDSetter.getUniqID(msg);
                if (msg instanceof MessageBatch) {
                    StringBuilder sb = new StringBuilder();
                    for (Message message : (MessageBatch) msg) {
                        sb.append(sb.length() == 0 ? "" : ",").append(MessageClientIDSetter.getUniqID(message));
                    }
                    uniqMsgId = sb.toString();
                }
                SendResult sendResult = new SendResult(sendStatus,
                        uniqMsgId,
                        responseHeader.getMsgId(), messageQueue, responseHeader.getQueueOffset());
                sendResult.setTransactionId(responseHeader.getTransactionId());
                String regionId = response.getExtFields().get(MessageConst.PROPERTY_MSG_REGION);
                String traceOn = response.getExtFields().get(MessageConst.PROPERTY_TRACE_SWITCH);
                if (regionId == null || regionId.isEmpty()) {
                    regionId = MixAll.DEFAULT_TRACE_REGION_ID;
                }
                if (traceOn != null && traceOn.equals("false")) {
                    sendResult.setTraceOn(false);
                } else {
                    sendResult.setTraceOn(true);
                }
                sendResult.setRegionId(regionId);
                return sendResult;
            }
            default:
                break;
        }

        throw new MQBrokerException(response.getCode(), response.getRemark());
    }

    public BrokerFixedThreadPoolExecutor getBrokerOuterExecutor() {
        return brokerOuterExecutor;
    }

    public TopicRouteData getTopicRouteInfoFromNameServer(final String topic, final long timeoutMillis)
            throws RemotingException, MQBrokerException, InterruptedException {
        return getTopicRouteInfoFromNameServer(topic, timeoutMillis, true);
    }

    public TopicRouteData getTopicRouteInfoFromNameServer(final String topic, final long timeoutMillis,
                                                          boolean allowTopicNotExist) throws MQBrokerException, InterruptedException, RemotingTimeoutException, RemotingSendRequestException, RemotingConnectException {
        GetRouteInfoRequestHeader requestHeader = new GetRouteInfoRequestHeader();
        requestHeader.setTopic(topic);

        RemotingCommand request = RemotingCommand.createRequestCommand(RequestCode.GET_ROUTEINFO_BY_TOPIC, requestHeader);

        RemotingCommand response = this.remotingClient.invokeSync(null, request, timeoutMillis);
        assert response != null;
        switch (response.getCode()) {
            case ResponseCode.TOPIC_NOT_EXIST: {
                if (allowTopicNotExist) {
                    LOGGER.warn("get Topic [{}] RouteInfoFromNameServer is not exist value", topic);
                }

                break;
            }
            case ResponseCode.SUCCESS: {
                byte[] body = response.getBody();
                if (body != null) {
                    return TopicRouteData.decode(body, TopicRouteData.class);
                }
            }
            default:
                break;
        }

        throw new MQBrokerException(response.getCode(), response.getRemark());
    }

    public ClusterInfo getBrokerClusterInfo() throws InterruptedException, RemotingTimeoutException, RemotingSendRequestException, RemotingConnectException, MQBrokerException {
        RemotingCommand request = RemotingCommand.createRequestCommand(RequestCode.GET_BROKER_CLUSTER_INFO, null);
        RemotingCommand response = this.remotingClient.invokeSync(null, request, 3_000);
        assert response != null;
        switch (response.getCode()) {
            case ResponseCode.SUCCESS: {
                return ClusterInfo.decode(response.getBody(), ClusterInfo.class);
            }
            default:
                break;
        }

        throw new MQBrokerException(response.getCode(), response.getRemark());
    }

    public void forwardRequest(String brokerAddr, RemotingCommand request, long timeoutMillis,
    }

    public Map<Class, AccessValidator> getAccessValidatorMap() {
        return accessValidatorMap;
    }

    public ExecutorService getSendMessageExecutor() {
        return sendMessageExecutor;
    }

    public SendMessageProcessor getSendMessageProcessor() {
        return sendMessageProcessor;
    }

    public QueryAssignmentProcessor getQueryAssignmentProcessor() {
        return queryAssignmentProcessor;
    }

    public TopicQueueMappingCleanService getTopicQueueMappingCleanService() {
        return topicQueueMappingCleanService;
    }

    public ExecutorService getAdminBrokerExecutor() {
        return adminBrokerExecutor;
    }

    public BlockingQueue<Runnable> getLitePullThreadPoolQueue() {
        return litePullThreadPoolQueue;
    }

    public ShutdownHook getShutdownHook() {
        return shutdownHook;
    }

    public void setShutdownHook(ShutdownHook shutdownHook) {
        this.shutdownHook = shutdownHook;
    }

    public long getMinBrokerIdInGroup() {
        return this.brokerConfig.getBrokerId();
    }

    public BrokerController peekMasterBroker() {
        return brokerConfig.getBrokerId() == MixAll.MASTER_ID ? this : null;
    }

    public BrokerMemberGroup getBrokerMemberGroup() {
        return this.brokerMemberGroup;
    }

    public int getListenPort() {
        return this.nettyServerConfig.getListenPort();
    }

    public List<BrokerAttachedPlugin> getBrokerAttachedPlugins() {
        return brokerAttachedPlugins;
    }

    public EscapeBridge getEscapeBridge() {
        return escapeBridge;
    }

    public long getShouldStartTime() {
        return shouldStartTime;
    }

    public BrokerPreOnlineService getBrokerPreOnlineService() {
        return brokerPreOnlineService;
    }

    public EndTransactionProcessor getEndTransactionProcessor() {
        return endTransactionProcessor;
    }

    public boolean isScheduleServiceStart() {
        return isScheduleServiceStart;

~~~

#### 12. bash

~~~
cd /testbed; cat container/src/main/java/org/apache/rocketmq/container/InnerBrokerController.java | sed -n 45,200p; cat docs/cn/SlaveActingMasterMode.md docs/en/SlaveActingMasterMode.md 2>/dev/null| grep -v "^$" | head -220
~~~

**Result 12**

~~~
exit code 0, 0.3s
    protected void initializeRemotingServer() {
        this.remotingServer = this.brokerContainer.getRemotingServer().newRemotingServer(brokerConfig.getListenPort());
        this.fastRemotingServer = this.brokerContainer.getRemotingServer().newRemotingServer(brokerConfig.getListenPort() - 2);
    }

    @Override
    protected void initializeScheduledTasks() {
        initializeBrokerScheduledTasks();
    }

    @Override
    public void start() throws Exception {
        this.shouldStartTime = System.currentTimeMillis() + messageStoreConfig.getDisappearTimeAfterStart();

        if (messageStoreConfig.getTotalReplicas() > 1 && this.brokerConfig.isEnableSlaveActingMaster()) {
            isIsolated = true;
        }

        startBasicService();

        if (!isIsolated && !this.messageStoreConfig.isEnableDLegerCommitLog() && !this.messageStoreConfig.isDuplicationEnable()) {
            changeSpecialServiceStatus(this.brokerConfig.getBrokerId() == MixAll.MASTER_ID);
            this.registerBrokerAll(true, false, true);
        }

        scheduledFutures.add(this.scheduledExecutorService.scheduleAtFixedRate(new AbstractBrokerRunnable(this.getBrokerIdentity()) {
            @Override
            public void run2() {
                try {
                    if (System.currentTimeMillis() < shouldStartTime) {
                        BrokerController.LOG.info("Register to namesrv after {}", shouldStartTime);
                        return;
                    }
                    if (isIsolated) {
                        BrokerController.LOG.info("Skip register for broker is isolated");
                        return;
                    }
                    InnerBrokerController.this.registerBrokerAll(true, false, brokerConfig.isForceRegister());
                } catch (Throwable e) {
                    BrokerController.LOG.error("registerBrokerAll Exception", e);
                }
            }
        }, 1000 * 10, Math.max(10000, Math.min(brokerConfig.getRegisterNameServerPeriod(), 60000)), TimeUnit.MILLISECONDS));

        if (this.brokerConfig.isEnableSlaveActingMaster()) {
            scheduleSendHeartbeat();

            scheduledFutures.add(this.syncBrokerMemberGroupExecutorService.scheduleAtFixedRate(new AbstractBrokerRunnable(this.getBrokerIdentity()) {
                @Override
                public void run2() {
                    try {
                        InnerBrokerController.this.syncBrokerMemberGroup();
                    } catch (Throwable e) {
                        BrokerController.LOG.error("sync BrokerMemberGroup error. ", e);
                    }
                }
            }, 1000, this.brokerConfig.getSyncBrokerMemberGroupPeriod(), TimeUnit.MILLISECONDS));
        }

        if (this.brokerConfig.isEnableControllerMode()) {
            scheduleSendHeartbeat();
        }

        if (brokerConfig.isSkipPreOnline()) {
            startServiceWithoutCondition();
        }
    }

    @Override
    public void shutdown() {

        shutdownBasicService();

        for (ScheduledFuture<?> scheduledFuture : scheduledFutures) {
            scheduledFuture.cancel(true);
        }

        if (this.remotingServer != null) {
            this.brokerContainer.getRemotingServer().removeRemotingServer(brokerConfig.getListenPort());
        }

        if (this.fastRemotingServer != null) {
            this.brokerContainer.getRemotingServer().removeRemotingServer(brokerConfig.getListenPort() - 2);
        }
    }

    @Override
    public String getBrokerAddr() {
        return this.brokerConfig.getBrokerIP1() + ":" + this.brokerConfig.getListenPort();
    }

    @Override
    public String getHAServerAddr() {
        return this.brokerConfig.getBrokerIP2() + ":" + this.messageStoreConfig.getHaListenPort();
    }

    @Override
    public long getMinBrokerIdInGroup() {
        return this.minBrokerIdInGroup;
    }

    @Override
    public int getListenPort() {
        return this.brokerConfig.getListenPort();
    }

    public BrokerOuterAPI getBrokerOuterAPI() {
        return brokerContainer.getBrokerOuterAPI();
    }

    public BrokerContainer getBrokerContainer() {
        return this.brokerContainer;
    }

    public NettyServerConfig getNettyServerConfig() {
        return brokerContainer.getNettyServerConfig();
    }

    public NettyClientConfig getNettyClientConfig() {
        return brokerContainer.getNettyClientConfig();
    }

    public MessageStore getMessageStoreByBrokerName(String brokerName) {
        if (this.brokerConfig.getBrokerName().equals(brokerName)) {
            return this.getMessageStore();
        }
        BrokerController brokerController = this.brokerContainer.findBrokerControllerByBrokerName(brokerName);
        if (brokerController != null) {
            return brokerController.getMessageStore();
        }
        return null;
    }

    @Override
    public BrokerController peekMasterBroker() {
        if (brokerConfig.getBrokerId() == MixAll.MASTER_ID) {
            return this;
        }
        return this.brokerContainer.peekMasterBroker();
    }
}
# Slave Acting Master模式
## 背景
![](https://s4.ax1x.com/2022/02/05/HnW3CQ.png)
上图为当前RocketMQ Master-Slave冷备部署，在该部署方式下，即使一个Master掉线，发送端仍然可以向其他Master发送消息，对于消费端而言，若开启备读，Consumer会自动重连到对应的Slave机器，不会出现消费停滞的情况。但也存在以下问题：
1. 一些仅限于在Master上进行的操作将无法进行，包括且不限于：
- searchOffset
- maxOffset
- minOffset
- earliestMsgStoreTime
- endTransaction
所有锁MQ相关操作，包括lock，unlock，lockBatch，unlockAll
具体影响为：
- 客户端无法获取位于该副本组的mq的锁，故当本地锁过期后，将无法消费该组的顺序消息
- 客户端无法主动结束处于半状态的事务消息，只能等待broker回查事务状态
- Admin tools或控制中依赖查询offset及earliestMsgStoreTime等操作在该组上无法生效
2. 故障Broker组上的二级消息消费将会中断，该类消息特点依赖Master Broker上的线程扫描CommitLog上的特殊Topic，并将满足要求的消息投放回CommitLog，如果Master Broker下线，会出现二级消息的消费延迟或丢失。具体会影响到当前版本的延迟消息消费、事务消息消费、Pop消费。
3. 没有元数据的反向同步。Master重新被人工拉起后，容易造成元数据的回退，如Master上线后将落后的消费位点同步给备，该组broker的消费位点回退，造成大量消费重复。
![](https://s4.ax1x.com/2022/02/05/HnWwUU.png)
上图为DLedger（Raft）架构，其可以通过选主一定程度上规避上述存在的问题，但可以看到DLedger模式下当前需要强制三副本及以上。
提出一个新的方案，Slave代理Master模式，作为Master-Slave部署模式的升级。在原先Master-Slave部署模式下，通过备代理主、轻量级心跳、副本组信息获取、broker预上线机制、二级消息逃逸等方式，当同组Master发生故障时，Slave将承担更加重要的作用，包括：
- 当Master下线后，该组中brokerId最小的Slave会承担备读 以及 一些 客户端和管控会访问 但却只能在Master节点上完成的任务。包括且不限于searchOffset、maxOffset、minOffset、earliestMsgStoreTime、endTransaction以及所有锁MQ相关操作lock，unlock，lockBatch，unlockAll。
- 当Master下线后，故障Broker组上的二级消息消费将不会中断，由该组中该组中brokerId最小的Slave承担起该任务，定时消息、Pop消息、事务消息等仍然可以正常运行。
- 当Master下线后，在Slave代理Master一段时间主后，然后当Master再次上线后，通过预上线机制，Master会自动完成元数据的反向同步后再上线，不会出现元数据回退，造成消息大量重复消费或二级消息大量重放。
## 架构
### 备代理主
Master下线后Slave能正常消费，且在不修改客户端代码情况下完成只能在Master完成的操作源自于Namesrv对“代理”Master的支持。此处“代理”Master指的是，当副本组处于无主状态时，Namesrv将把brokerId最小的存活Slave视为“代理”Master，具体表现为在构建TopicRouteData时，将该Slave的brokerId替换为0，并将brokerPermission修改为4（Read-Only），从而使得该Slave在客户端视图中充当只读模式的Master的角色。
此外，当Master下线后，brokerId最小的Slave会承担起二级消息的扫描和重新投递功能，这也是“代理”的一部分。
```java
//改变二级消息扫描状态
public void changeSpecialServiceStatus(boolean shouldStart) {
	……
    //改变延迟消息服务的状态
    changeScheduleServiceStatus(shouldStart);
    //改变事务消息服务的状态
    changeTransactionCheckServiceStatus(shouldStart);
    //改变Pop消息服务状态
    if (this.ackMessageProcessor != null) {
        LOG.info("Set PopReviveService Status to {}", shouldStart);
        this.ackMessageProcessor.setPopReviveServiceStatus(shouldStart);
    }
}
```
### 轻量级心跳
如上文所述，brokerId最小的存活Slave在Master故障后开启自动代理Master模式，因此需要一种机制，这个机制需要保证：
1. Nameserver能及时发现broker上下线并完成路由替换以及下线broker的路由剔除。
2. Broker能及时感知到同组Broker的上下线情况。
针对1，Nameserver原本就存在判活机制，定时会扫描不活跃的broker使其下线，而原本broker与nameserver的“心跳”则依赖于registerBroker操作，而这个操作涉及到topic信息上报，过于“重”，而且注册间隔过于长，因此需要一个轻量级的心跳机制，RoccketMQ 5.0在nameserver和broker间新增BrokerHeartbeat请求，broker会定时向nameserver发送心跳，若nameserver定时任务扫描发现超过心跳超时时间仍未收到该broker的心跳，将unregister该broker。registerBroker时会完成心跳超时时间的设置，并且注册时如果发现broker组内最小brokerId发生变化，将反向通知该组所有broker，并在路由获取时将最小brokerId的Slave路由替换使其充当只读模式的Master的角色
针对2，通过两个机制来及时感知同组broker上下线情况，1是上文中介绍的当nameserver发现该broker组内最小brokerId发生变化，反向通知该组所有broker。2是broker自身会有定时任务，向nameserver同步本broker组存活broker的信息，RoccketMQ 5.0会新增GetBrokerMemberGroup请求来完成该工作。
Slave Broker发现自己是该组中最小的brokerId，将会开启代理模式，而一旦Master Broker重新上线，Slave Broker同样会通过Nameserver反向通知或自身定时任务同步同组broker的信息感知到，并自动结束代理模式。
### 二级消息逃逸
代理模式开启后，brokerId最小的Slave会承担起二级消息的扫描和重新投递功能。
二级消息一般分为两个阶段，发送或者消费时会发送到一个特殊topic中，后台会有线程会扫描，最终的满足要求的消息会被重新投递到Commitlog中。我们可以让brokerId最小的Slave进行扫描，但如果扫描之后的消息重新投递到本Commitlog，那将会破坏Slave不可写的语义，造成Commitlog分叉。因此RoccketMQ 5.0提出一种逃逸机制，将重放的二级消息远程或本地投放到其他Master的Commitlog中。
- 远程逃逸
![](https://s4.ax1x.com/2022/02/05/HnWWVK.png)
如上图所示，假设Region A发生故障，Region B中的节点2将会承担二级消息的扫描任务，同时将最终的满足要求的消息通过EscapeBridge远程发送到当前Broker集群中仍然存活的Master上。
- 本地逃逸
![](https://s4.ax1x.com/2022/02/05/HnWfUO.png)
本地逃逸需要在BrokerContainer下进行，如果BrokerContainer中存在存活的Master，会优先向同进程的Master Commitlog中逃逸，避免远程RPC。
#### 各类二级消息变化
**延迟消息**
Slave代理Master时，ScheduleMessageService将启动，时间到期的延迟消息将通过EscapeBridge优先往本地Master逃逸，若没有则向远程的Master逃逸。该broker上存量的时间未到期的消息将会被逃逸到存活的其他Master上，数据量上如果该broker上有大量的延迟消息未到期，远程逃逸会造成集群内部会有较大数据流转，但基本可控。
**POP消息**
1. CK/ACK拼key的时候增加brokerName属性。这样每个broker能在扫描自身commitlog的revive topic时抵消其他broker的CK/ACK消息。
2. Slave上的CK/ACK消息将被逃逸到其他指定的Master A上（需要同一个Master，否则CK/ACK无法抵消，造成消息重复），Master A扫描自身Commitlog revive消息并进行抵消，若超时，则将根据CK消息中的信息向Slave拉取消息（若本地有则拉取本地，否则远程拉取），然后投放到本地的retry topic中。
数据量上，如果是远程投递或拉取，且有消费者大量通过Pop消费存量的Slave消息，并且长时间不ACK，则在集群内部会有较大数据流转。
### 预上线机制
![](https://s4.ax1x.com/2022/02/05/HnW5Pe.png)
当Master Broker下线后，Slave Broker将承担备读的作用，并对二级消息进行代理，因此Slave Broker中的部分元数据包括消费位点、定时消息进度等会比下线的Master Broker更加超前。如果Master Broker重新上线，Slave Broker元数据将被Master Broker覆盖，该组Broker元数据将发生回退，可能造成大量消息重复。因此，需要一套预上线机制来完成元数据的反向同步。
需要为consumerOffset和delayOffset等元数据增加版本号（DataVersion）的概念，并且为了防止版本号更新太频繁，增加更新步长的概念，比如对于消费位点来说，默认每更新位点超过500次，版本号增加到下一个版本。
如上图所示，Master Broker启动前会进行预上线，再预上线之前，对外不可见（Broker会有isIsolated标记自己的状态，当其为true时，不会像nameserver注册和发送心跳），因此也不会对外提供服务，二级消息的扫描流程也不会进行启动，具体预上线机制如下：
1. Master Broker向NameServer获取Slave Broker地址（GetBrokerMemberGroup请求），但不注册
2. Master Broker向Slave Broker发送自己的状态信息和地址
3. Slave Broker得到Master Broker地址后和状态信息后，建立HA连接，并完成握手，进入Transfer状态
4. Master Broker再完成握手后，反向获取备的元数据，包括消费位点、定时消息进度等，根据版本号决定是否更新。
5. Master Broker对broker组内所有Slave Broker都完成1-4步操作后，正式上线，向NameServer注册，正式对外提供服务。
### 锁Quorum
当Slave代理Master时，外部看到的是“只读”的Master，因此顺序消息仍然可以对队列上锁，消费不会中断。但当真的Master重新上线后，在一定的时间差内可能会造成多个consumer锁定同一个队列，比如一个consumer仍然锁着代理的备某一个队列，一个consumer锁刚上线的主的同一队列，造成顺序消息的乱序和重复。
因此在lock操作时要求，需锁broker副本组的大多数成员（quorum原则）均成功才算锁成功。但两副本下达不到quorum的原则，所以提供了lockInStrictMode参数，表示消费端消费顺序消息锁队列时是否使用严格模式。严格模式即对单个队列而言，需锁副本组的大多数成员（quorum原则）均成功才算锁成功，非严格模式即锁任意一副本成功就算锁成功，该参数默认为false。当对消息顺序性高于可用性时，需将该参数设置为false。
## 配置更新
Nameserver
- scanNotActiveBrokerInterval：扫描不活跃broker间隔，每次扫描将判断broker心跳是否超时，默认5s。
- supportActingMaster：nameserver端是否支持Slave代理Master模式，开启后，副本组在无master状态下，brokerId==1的slave将在TopicRoute中被替换成master（即brokerId=0），并以只读模式对客户端提供服务，默认为false。
Broker
- enableSlaveActingMaster：broker端开启slave代理master模式总开关，默认为false。
- enableRemoteEscape：是否允许远程逃逸，默认为false。
- brokerHeartbeatInterval：broker向nameserver发送心跳间隔（不同于注册间隔），默认1s。
- brokerNotActiveTimeoutMillis：broker不活跃超时时间，超过此时间nameserver仍未收到broker心跳，则判定broker下线，默认10s。
- sendHeartbeatTimeoutMillis：broker发送心跳请求超时时间，默认1s。
- lockInStrictMode：消费端消费顺序消息锁队列时是否使用严格模式，默认为false，上文已介绍。
- skipPreOnline：broker跳过预上线流程，默认为false。
- compatibleWithOldNameSrv：是否以兼容模式访问旧nameserver，默认为true。
## 兼容性方案
新版nameserver和旧版broker：新版nameserver可以完全兼容旧版broker，无兼容问题。
旧版nameserver和新版Broker：新版Broker开启Slave代理Master，会向Nameserver发送 BROKER_HEARTBEAT以及GET_BROKER_MEMBER_GROUP请求，但由于旧版本nameserver无法处理这些请求。因此需要在brokerConfig中配置compatibleWithOldNameSrv=true，开启对旧版nameserver的兼容模式，在该模式下，broker的一些新增RPC将通过复用原有RequestCode实现，具体为：
新增轻量级心跳将通过复用QUERY_DATA_VERSION实现
新增获取BrokerMemberGroup数据将通过复用GET_ROUTEINFO_BY_TOPIC实现，具体实现方式是每个broker都会新增rmq_sys_{brokerName}的系统topic，通过获取该系统topic的路由来获取该副本组的存活信息。
但旧版nameserver无法提供代理功能，Slave代理Master的功能将无法生效，但不影响其他功能。
客户端对新旧版本的nameserver和broker均无兼容性问题。
参考文档：[原RIP](https://github.com/apache/rocketmq/wiki/RIP-32-Slave-Acting-Master-Mode)

~~~

#### 13. bash

~~~
cd /testbed/broker/src/main/java/org/apache/rocketmq/broker; sed -n 105,330p processor/SendMessageProcessor.java
~~~

**Result 13**

~~~
exit code 0, 0.2s
                    response = this.sendMessage(ctx, request, traceContext, requestHeader, mappingContext,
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

        if (this.brokerController.getMessageStore().isOSPageCacheBusy() || this.brokerController.getMessageStore().isTransientStorePoolDeficient()) {
            return true;
        }

        return false;
    }

    /**
     * If the response is not null, it meets some errors
     *
     * @return
     */

    private RemotingCommand rewriteResponseForStaticTopic(SendMessageResponseHeader responseHeader,
        TopicQueueMappingContext mappingContext) {
        try {
            if (mappingContext.getMappingDetail() == null) {
                return null;
            }
            TopicQueueMappingDetail mappingDetail = mappingContext.getMappingDetail();

            LogicQueueMappingItem mappingItem = mappingContext.getLeaderItem();
            if (mappingItem == null) {
                return buildErrorResponse(ResponseCode.NOT_LEADER_FOR_QUEUE, String.format("%s-%d does not exit in request process of current broker %s", mappingContext.getTopic(), mappingContext.getGlobalId(), mappingDetail.getBname()));
            }
            //no need to care the broker name
            long staticLogicOffset = mappingItem.computeStaticQueueOffsetLoosely(responseHeader.getQueueOffset());
            if (staticLogicOffset < 0) {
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
        if (null != newTopic && newTopic.startsWith(MixAll.RETRY_GROUP_TOPIC_PREFIX)) {
            String groupName = newTopic.substring(MixAll.RETRY_GROUP_TOPIC_PREFIX.length());
            SubscriptionGroupConfig subscriptionGroupConfig =
                this.brokerController.getSubscriptionGroupManager().findSubscriptionGroupConfig(groupName);
            if (null == subscriptionGroupConfig) {
                response.setCode(ResponseCode.SUBSCRIPTION_GROUP_NOT_EXIST);
                response.setRemark(
                    "subscription group not exist, " + groupName + " " + FAQUrl.suggestTodo(FAQUrl.SUBSCRIPTION_GROUP_NOT_EXIST));
                return false;
            }

            int maxReconsumeTimes = subscriptionGroupConfig.getRetryMaxTimes();
            if (request.getVersion() >= MQVersion.Version.V3_4_9.ordinal() && requestHeader.getMaxReconsumeTimes() != null) {
                maxReconsumeTimes = requestHeader.getMaxReconsumeTimes();
            }
            int reconsumeTimes = requestHeader.getReconsumeTimes() == null ? 0 : requestHeader.getReconsumeTimes();
            // Using '>' instead of '>=' to compatible with the case that reconsumeTimes here are increased by client.
            if (reconsumeTimes > maxReconsumeTimes) {
                properties.put(MessageConst.PROPERTY_DELAY_TIME_LEVEL, "-1");
                newTopic = MixAll.getDLQTopic(groupName);
                int queueIdInt = randomQueueId(DLQ_NUMS_PER_GROUP);
                topicConfig = this.brokerController.getTopicConfigManager().createTopicInSendMessageBackMethod(newTopic,
                    DLQ_NUMS_PER_GROUP,
                    PermName.PERM_WRITE | PermName.PERM_READ, 0
                );
                msg.setTopic(newTopic);
                msg.setQueueId(queueIdInt);
                msg.setDelayTimeLevel(0);
                if (null == topicConfig) {
                    response.setCode(ResponseCode.SYSTEM_ERROR);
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
                        ctx, finalQueueIdInt, beginTimeMillis, mappingContext);
                if (responseFuture != null) {
                    doResponse(ctx, request, responseFuture);
                }
                sendMessageCallback.onComplete(sendMessageContext, response);
            }, this.brokerController.getPutMessageFutureExecutor());
            // Returns null to release the send message thread
            return null;
        } else {
            PutMessageResult putMessageResult = null;
            if (sendTransactionPrepareMessage) {
                putMessageResult = this.brokerController.getTransactionalMessageService().prepareMessage(msgInner);
            } else {
                putMessageResult = this.brokerController.getMessageStore().putMessage(msgInner);
            }
            handlePutMessageResult(putMessageResult, response, request, msgInner, responseHeader, sendMessageContext, ctx, queueIdInt, beginTimeMillis, mappingContext);
            sendMessageCallback.onComplete(sendMessageContext, response);
            return response;
        }
    }

    private RemotingCommand handlePutMessageResult(PutMessageResult putMessageResult, RemotingCommand response,
        RemotingCommand request, MessageExt msg,
        SendMessageResponseHeader responseHeader, SendMessageContext sendMessageContext, ChannelHandlerContext ctx,
        int queueIdInt, long beginTimeMillis, TopicQueueMappingContext mappingContext) {
        if (putMessageResult == null) {
            response.setCode(ResponseCode.SYSTEM_ERROR);
            response.setRemark("store putMessage return null");
            return response;
        }
        boolean sendOK = false;

        switch (putMessageResult.getPutMessageStatus()) {
            // Success
            case PUT_OK:
                sendOK = true;
                response.setCode(ResponseCode.SUCCESS);
                break;
            case FLUSH_DISK_TIMEOUT:
                response.setCode(ResponseCode.FLUSH_DISK_TIMEOUT);
                sendOK = true;
                break;
            case FLUSH_SLAVE_TIMEOUT:

~~~

#### 14. bash

~~~
cd /testbed; sed -n 55,140p broker/src/test/java/org/apache/rocketmq/broker/processor/EndTransactionProcessorTest.java; sed -n 40,140p test/src/test/java/org/apache/rocketmq/test/container/ScheduleSlaveActingMasterIT.java; ls test/src/test/java/org/apache/rocketmq/test/container; cat store/src/main/java/org/apache/rocketmq/store/PutMessageResult.java | sed -n 20,80p; git log --oneline -8 -- broker/src/main/java/org/apache/rocketmq/broker/failover/EscapeBridge.java broker/src/main/java/org/apache/rocketmq/broker/transaction
~~~

**Result 14**

~~~
exit code 0, 0.4s

    private EndTransactionProcessor endTransactionProcessor;

    @Mock
    private ChannelHandlerContext handlerContext;

    @Spy
    private BrokerController
        brokerController = new BrokerController(new BrokerConfig(), new NettyServerConfig(), new NettyClientConfig(),
        new MessageStoreConfig());

    @Mock
    private MessageStore messageStore;

    @Mock
    private TransactionalMessageService transactionMsgService;

    @Before
    public void init() {
        brokerController.setMessageStore(messageStore);
        brokerController.setTransactionalMessageService(transactionMsgService);
        endTransactionProcessor = new EndTransactionProcessor(brokerController);
    }

    private OperationResult createResponse(int status){
        OperationResult response = new OperationResult();
        response.setPrepareMessage(createDefaultMessageExt());
        response.setResponseCode(status);
        response.setResponseRemark(null);
        return response;
    }

    @Test
    public void testProcessRequest() throws RemotingCommandException {
        when(transactionMsgService.commitMessage(any(EndTransactionRequestHeader.class))).thenReturn(createResponse(ResponseCode.SUCCESS));
        when(messageStore.putMessage(any(MessageExtBrokerInner.class))).thenReturn(new PutMessageResult
            (PutMessageStatus.PUT_OK, new AppendMessageResult(AppendMessageStatus.PUT_OK)));
        RemotingCommand request = createEndTransactionMsgCommand(MessageSysFlag.TRANSACTION_COMMIT_TYPE, false);
        RemotingCommand response = endTransactionProcessor.processRequest(handlerContext, request);
        assertThat(response.getCode()).isEqualTo(ResponseCode.SUCCESS);
    }

    @Test
    public void testProcessRequest_CheckMessage() throws RemotingCommandException {
        when(transactionMsgService.commitMessage(any(EndTransactionRequestHeader.class))).thenReturn(createResponse(ResponseCode.SUCCESS));
        when(messageStore.putMessage(any(MessageExtBrokerInner.class))).thenReturn(new PutMessageResult
            (PutMessageStatus.PUT_OK, new AppendMessageResult(AppendMessageStatus.PUT_OK)));
        RemotingCommand request = createEndTransactionMsgCommand(MessageSysFlag.TRANSACTION_COMMIT_TYPE, true);
        RemotingCommand response = endTransactionProcessor.processRequest(handlerContext, request);
        assertThat(response.getCode()).isEqualTo(ResponseCode.SUCCESS);
    }

    @Test
    public void testProcessRequest_NotType() throws RemotingCommandException {
        RemotingCommand request = createEndTransactionMsgCommand(MessageSysFlag.TRANSACTION_NOT_TYPE, true);
        RemotingCommand response = endTransactionProcessor.processRequest(handlerContext, request);
        assertThat(response).isNull();
    }

    @Test
    public void testProcessRequest_RollBack() throws RemotingCommandException {
        when(transactionMsgService.rollbackMessage(any(EndTransactionRequestHeader.class))).thenReturn(createResponse(ResponseCode.SUCCESS));
        RemotingCommand request = createEndTransactionMsgCommand(MessageSysFlag.TRANSACTION_ROLLBACK_TYPE, true);
        RemotingCommand response = endTransactionProcessor.processRequest(handlerContext, request);
        assertThat(response.getCode()).isEqualTo(ResponseCode.SUCCESS);
    }

    private MessageExt createDefaultMessageExt() {
        MessageExt messageExt = new MessageExt();
        messageExt.setMsgId("12345678");
        messageExt.setQueueId(0);
        messageExt.setCommitLogOffset(123456789L);
        messageExt.setQueueOffset(1234);
        MessageAccessor.putProperty(messageExt, MessageConst.PROPERTY_REAL_QUEUE_ID, "0");
        MessageAccessor.putProperty(messageExt, MessageConst.PROPERTY_TRANSACTION_PREPARED, "true");
        MessageAccessor.putProperty(messageExt, MessageConst.PROPERTY_PRODUCER_GROUP, "testTransactionGroup");
        return messageExt;
    }

    private EndTransactionRequestHeader createEndTransactionRequestHeader(int status, boolean isCheckMsg) {
        EndTransactionRequestHeader header = new EndTransactionRequestHeader();
        header.setCommitLogOffset(123456789L);
        header.setFromTransactionCheck(isCheckMsg);
        header.setCommitOrRollback(status);
        header.setMsgId("12345678");
        header.setTransactionId("123");
import static org.awaitility.Awaitility.await;

//The test is correct, but it takes too much time and not core functions, so it is ignored for the time being
@Ignore
public class ScheduleSlaveActingMasterIT extends ContainerIntegrationTestBase {

    private static final String CONSUME_GROUP = ScheduleSlaveActingMasterIT.class.getSimpleName() + "_Consumer";
    private final static int MESSAGE_COUNT = 32;
    private final static Random random = new Random();
    private static DefaultMQProducer producer;
    private final static String MESSAGE_STRING = RandomStringUtils.random(1024);
    private static byte[] MESSAGE_BODY;

    static {
        try {
            MESSAGE_BODY = MESSAGE_STRING.getBytes(RemotingHelper.DEFAULT_CHARSET);
        } catch (UnsupportedEncodingException e) {
            e.printStackTrace();
        }
    }

    void createTopic(String topic) {
        createTopicTo(master1With3Replicas, topic, 1, 1);
        createTopicTo(master2With3Replicas, topic, 1, 1);
        createTopicTo(master3With3Replicas, topic, 1, 1);
    }

    @BeforeClass
    public static void beforeClass() throws Throwable {
        producer = createProducer(ScheduleSlaveActingMasterIT.class.getSimpleName() + "_PRODUCER");
        producer.setSendMsgTimeout(5000);
        producer.start();
    }

    @AfterClass
    public static void afterClass() throws Exception {
        producer.shutdown();
    }

    @Test
    public void testLocalActing_delayMsg() throws Exception {
        awaitUntilSlaveOK();
        String topic = ScheduleSlaveActingMasterIT.class.getSimpleName() + random.nextInt(65535);
        createTopic(topic);
        DefaultMQPushConsumer pushConsumer = createPushConsumer(CONSUME_GROUP);
        pushConsumer.subscribe(topic, "*");
        AtomicInteger receivedMsgCount = new AtomicInteger(0);
        AtomicInteger inTimeMsgCount = new AtomicInteger(0);
        pushConsumer.registerMessageListener((MessageListenerConcurrently) (msgs, context) -> {
            long period = System.currentTimeMillis() - msgs.get(0).getBornTimestamp();
            if (Math.abs(period - 30000) <= 4000) {
                inTimeMsgCount.addAndGet(msgs.size());
            }
            receivedMsgCount.addAndGet(msgs.size());
            msgs.forEach(x -> System.out.printf(x + "%n"));
            return ConsumeConcurrentlyStatus.CONSUME_SUCCESS;
        });
        pushConsumer.start();

        MessageQueue messageQueue = new MessageQueue(topic, master1With3Replicas.getBrokerConfig().getBrokerName(), 0);
        int sendSuccess = 0;
        for (int i = 0; i < MESSAGE_COUNT; i++) {
            Message msg = new Message(topic, MESSAGE_BODY);
            msg.setDelayTimeLevel(4);
            SendResult sendResult = producer.send(msg, messageQueue);
            if (sendResult.getSendStatus() == SendStatus.SEND_OK) {
                sendSuccess++;
            }
        }
        final int finalSendSuccess = sendSuccess;
        await().atMost(Duration.ofMinutes(1)).until(() -> finalSendSuccess >= MESSAGE_COUNT);
        System.out.printf("send success%n");

        isolateBroker(master1With3Replicas);
        brokerContainer1.removeBroker(new BrokerIdentity(
            master1With3Replicas.getBrokerConfig().getBrokerClusterName(),
            master1With3Replicas.getBrokerConfig().getBrokerName(),
            master1With3Replicas.getBrokerConfig().getBrokerId()));

        System.out.printf("Remove master1%n");

        await().atMost(Duration.ofMinutes(1)).until(() -> receivedMsgCount.get() >= MESSAGE_COUNT && inTimeMsgCount.get() >= MESSAGE_COUNT * 0.95);

        System.out.printf("consumer received %d msg, %d in time%n", receivedMsgCount.get(), inTimeMsgCount.get());

        pushConsumer.shutdown();

        //Add back master
        master1With3Replicas = brokerContainer1.addBroker(master1With3Replicas.getBrokerConfig(), master1With3Replicas.getMessageStoreConfig());
        master1With3Replicas.start();
        cancelIsolatedBroker(master1With3Replicas);
        System.out.printf("Add back master1%n");

        awaitUntilSlaveOK();
        // sleep a while to recover
        Thread.sleep(30000);
    }

    @Test
    public void testLocalActing_timerMsg() throws Exception {
        awaitUntilSlaveOK();
AddAndRemoveBrokerIT.java
BrokerFailoverIT.java
BrokerMemberGroupIT.java
ContainerIntegrationTestBase.java
GetMaxOffsetFromSlaveIT.java
GetMetadataReverseIT.java
PopSlaveActingMasterIT.java
PullMultipleReplicasIT.java
PushMultipleReplicasIT.java
RebalanceLockOnSlaveIT.java
ScheduleSlaveActingMasterIT.java
ScheduledMessageIT.java
SendMultipleReplicasIT.java
SlaveBrokerIT.java
SyncConsumerOffsetIT.java
    private PutMessageStatus putMessageStatus;
    private AppendMessageResult appendMessageResult;
    private boolean remotePut = false;

    public PutMessageResult(PutMessageStatus putMessageStatus, AppendMessageResult appendMessageResult) {
        this.putMessageStatus = putMessageStatus;
        this.appendMessageResult = appendMessageResult;
    }

    public PutMessageResult(PutMessageStatus putMessageStatus, AppendMessageResult appendMessageResult,
        boolean remotePut) {
        this.putMessageStatus = putMessageStatus;
        this.appendMessageResult = appendMessageResult;
        this.remotePut = remotePut;
    }

    public boolean isOk() {
        if (remotePut) {
            return putMessageStatus == PutMessageStatus.PUT_OK || putMessageStatus == PutMessageStatus.FLUSH_DISK_TIMEOUT
                || putMessageStatus == PutMessageStatus.FLUSH_SLAVE_TIMEOUT || putMessageStatus == PutMessageStatus.SLAVE_NOT_AVAILABLE;
        } else {
            return this.appendMessageResult != null && this.appendMessageResult.isOk();
        }

    }

    public AppendMessageResult getAppendMessageResult() {
        return appendMessageResult;
    }

    public void setAppendMessageResult(AppendMessageResult appendMessageResult) {
        this.appendMessageResult = appendMessageResult;
    }

    public PutMessageStatus getPutMessageStatus() {
        return putMessageStatus;
    }

    public void setPutMessageStatus(PutMessageStatus putMessageStatus) {
        this.putMessageStatus = putMessageStatus;
    }

    public boolean isRemotePut() {
        return remotePut;
    }

    public void setRemotePut(boolean remotePut) {
        this.remotePut = remotePut;
    }

    @Override
    public String toString() {
        return "PutMessageResult [putMessageStatus=" + putMessageStatus + ", appendMessageResult="
            + appendMessageResult + ", remotePut=" + remotePut + "]";
    }

}
c185c60b0 [ISSUE #5108] Bump checkstyle to 3.2.0 (#5109)
f1f8bcbc8 [ISSUE#4936] Fix invalid log output after the master and slave broker are started on the empty disk in controller mode
4661e58eb [ISSUE #4934] Checking for violations as part of build (#4935)
f23fdbe01 Replace findbugs by spotbugs (#4931)
10d291846 [ISSUE #4832] Remove innerProducer and innerConsumer in EscapeBridge (#4834)
87918f13a [ISSUE #4167] Add unit test (EscapeBridgeTest、FilterServerManagerTest、PullRequestHoldServiceTest ) (#4722)
b875b3309 [ISSUE #4709] fix method is on the same line as @Override annotation (#4717)
736409bd3 [ISSUE #4708] Fix potential NPE in EscapeBridge

~~~

#### 15. bash

~~~
cd /testbed/broker/src/test/java/org/apache/rocketmq/broker; sed -n 17,64p transaction/queue/TransactionalMessageServiceImplTest.java; echo ----; sed -n 17,60p transaction/queue/TransactionalMessageBridgeTest.java; echo ----; sed -n 17,56p processor/EndTransactionProcessorTest.java; sed -n 25,60p /testbed/client/src/main/java/org/apache/rocketmq/client/impl/producer/TopicPublishInfo.java; grep -n "tagsString2tagsCode" -A8 /testbed/common/src/main/java/org/apache/rocketmq/common/message/MessageExtBrokerInner.java; grep -n "static void\|static int\|static boolean" /testbed/common/src/main/java/org/apache/rocketmq/common/message/MessageAccessor.java /testbed/common/src/main/java/org/apache/rocketmq/common/sysflag/MessageSysFlag.java; grep -n "setBrokerId\|setBrokerRole" -A3 /testbed/common/src/main/java/org/apache/rocketmq/common/BrokerConfig.java; grep -n "endTransaction\|事务" /testbed/docs/cn/SlaveActingMasterMode.md; ls /testbed/docs/*/ | grep -i acting
~~~

#### 16. bash

~~~
{
 "command": "cd /testbed; (time mvn -o -q -pl broker -am -DfailIfNoTests=false -Dtest='EscapeBridgeTest,TransactionalMessage*Test,EndTransactionProcessorTest' test) 2>&1 | tail -40; git status --short | head",
 "timeout_s": 1500
}
~~~

**Result 15**

~~~
exit code 0, 0.9s
package org.apache.rocketmq.broker.transaction.queue;

import org.apache.rocketmq.broker.BrokerController;
import org.apache.rocketmq.broker.transaction.AbstractTransactionalMessageCheckListener;
import org.apache.rocketmq.broker.transaction.OperationResult;
import org.apache.rocketmq.broker.transaction.TransactionalMessageService;
import org.apache.rocketmq.client.consumer.PullResult;
import org.apache.rocketmq.client.consumer.PullStatus;
import org.apache.rocketmq.common.BrokerConfig;
import org.apache.rocketmq.common.message.MessageConst;
import org.apache.rocketmq.common.message.MessageExt;
import org.apache.rocketmq.common.message.MessageQueue;
import org.apache.rocketmq.common.protocol.ResponseCode;
import org.apache.rocketmq.common.protocol.header.EndTransactionRequestHeader;
import org.apache.rocketmq.common.sysflag.MessageSysFlag;
import org.apache.rocketmq.common.topic.TopicValidator;
import org.apache.rocketmq.remoting.netty.NettyClientConfig;
import org.apache.rocketmq.remoting.netty.NettyServerConfig;
import org.apache.rocketmq.store.AppendMessageResult;
import org.apache.rocketmq.store.AppendMessageStatus;
import org.apache.rocketmq.common.message.MessageExtBrokerInner;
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

import java.util.ArrayList;
import java.util.HashSet;
import java.util.List;
import java.util.Set;
import java.util.concurrent.atomic.AtomicInteger;

import static org.assertj.core.api.Assertions.assertThat;
import static org.mockito.ArgumentMatchers.any;
import static org.mockito.ArgumentMatchers.anyInt;
import static org.mockito.ArgumentMatchers.anyLong;
import static org.mockito.ArgumentMatchers.anyString;
import static org.mockito.Mockito.doAnswer;
import static org.mockito.Mockito.when;

@RunWith(MockitoJUnitRunner.class)
----
package org.apache.rocketmq.broker.transaction.queue;

import org.apache.rocketmq.broker.BrokerController;
import org.apache.rocketmq.client.consumer.PullResult;
import org.apache.rocketmq.client.consumer.PullStatus;
import org.apache.rocketmq.common.BrokerConfig;
import org.apache.rocketmq.common.message.MessageAccessor;
import org.apache.rocketmq.common.message.MessageConst;
import org.apache.rocketmq.common.message.MessageExt;
import org.apache.rocketmq.common.message.MessageQueue;
import org.apache.rocketmq.common.topic.TopicValidator;
import org.apache.rocketmq.remoting.netty.NettyClientConfig;
import org.apache.rocketmq.remoting.netty.NettyServerConfig;
import org.apache.rocketmq.store.AppendMessageResult;
import org.apache.rocketmq.store.AppendMessageStatus;
import org.apache.rocketmq.store.GetMessageResult;
import org.apache.rocketmq.store.GetMessageStatus;
import org.apache.rocketmq.common.message.MessageExtBrokerInner;
import org.apache.rocketmq.store.MessageFilter;
import org.apache.rocketmq.store.MessageStore;
import org.apache.rocketmq.store.PutMessageResult;
import org.apache.rocketmq.store.PutMessageStatus;
import org.apache.rocketmq.store.config.MessageStoreConfig;
import org.junit.Before;
import org.junit.Test;
import org.junit.runner.RunWith;
import org.mockito.ArgumentMatchers;
import org.mockito.Mock;
import org.mockito.Spy;
import org.mockito.junit.MockitoJUnitRunner;

import java.util.Map;
import java.util.Set;
import java.util.concurrent.CompletableFuture;

import static org.assertj.core.api.Assertions.assertThat;
import static org.mockito.ArgumentMatchers.any;
import static org.mockito.ArgumentMatchers.anyInt;
import static org.mockito.ArgumentMatchers.anyLong;
import static org.mockito.ArgumentMatchers.anyString;
import static org.mockito.Mockito.when;

@RunWith(MockitoJUnitRunner.class)
public class TransactionalMessageBridgeTest {
----
package org.apache.rocketmq.broker.processor;

import io.netty.channel.ChannelHandlerContext;
import org.apache.rocketmq.broker.BrokerController;
import org.apache.rocketmq.broker.transaction.OperationResult;
import org.apache.rocketmq.broker.transaction.TransactionalMessageService;
import org.apache.rocketmq.common.BrokerConfig;
import org.apache.rocketmq.common.message.MessageAccessor;
import org.apache.rocketmq.common.message.MessageConst;
import org.apache.rocketmq.common.message.MessageExt;
import org.apache.rocketmq.common.protocol.RequestCode;
import org.apache.rocketmq.common.protocol.ResponseCode;
import org.apache.rocketmq.common.protocol.header.EndTransactionRequestHeader;
import org.apache.rocketmq.common.sysflag.MessageSysFlag;
import org.apache.rocketmq.remoting.exception.RemotingCommandException;
import org.apache.rocketmq.remoting.netty.NettyClientConfig;
import org.apache.rocketmq.remoting.netty.NettyServerConfig;
import org.apache.rocketmq.remoting.protocol.RemotingCommand;
import org.apache.rocketmq.store.AppendMessageResult;
import org.apache.rocketmq.store.AppendMessageStatus;
import org.apache.rocketmq.common.message.MessageExtBrokerInner;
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
import static org.mockito.ArgumentMatchers.any;
import static org.mockito.Mockito.when;

@RunWith(MockitoJUnitRunner.class)
public class EndTransactionProcessorTest {

    private EndTransactionProcessor endTransactionProcessor;

public class TopicPublishInfo {
    private boolean orderTopic = false;
    private boolean haveTopicRouterInfo = false;
    private List<MessageQueue> messageQueueList = new ArrayList<MessageQueue>();
    private volatile ThreadLocalIndex sendWhichQueue = new ThreadLocalIndex();
    private TopicRouteData topicRouteData;

    public boolean isOrderTopic() {
        return orderTopic;
    }

    public void setOrderTopic(boolean orderTopic) {
        this.orderTopic = orderTopic;
    }

    public boolean ok() {
        return null != this.messageQueueList && !this.messageQueueList.isEmpty();
    }

    public List<MessageQueue> getMessageQueueList() {
        return messageQueueList;
    }

    public void setMessageQueueList(List<MessageQueue> messageQueueList) {
        this.messageQueueList = messageQueueList;
    }

    public ThreadLocalIndex getSendWhichQueue() {
        return sendWhichQueue;
    }

    public void setSendWhichQueue(ThreadLocalIndex sendWhichQueue) {
        this.sendWhichQueue = sendWhichQueue;
    }

38:    public static long tagsString2tagsCode(final TopicFilterType filter, final String tags) {
39-        if (null == tags || tags.length() == 0) { return 0; }
40-
41-        return tags.hashCode();
42-    }
43-
44:    public static long tagsString2tagsCode(final String tags) {
45:        return tagsString2tagsCode(null, tags);
46-    }
47-
48-    public String getPropertiesString() {
49-        return propertiesString;
50-    }
51-
52-    public void setPropertiesString(String propertiesString) {
53-        this.propertiesString = propertiesString;
/testbed/common/src/main/java/org/apache/rocketmq/common/message/MessageAccessor.java:24:    public static void clearProperty(final Message msg, final String name) {
/testbed/common/src/main/java/org/apache/rocketmq/common/message/MessageAccessor.java:28:    public static void setProperties(final Message msg, Map<String, String> properties) {
/testbed/common/src/main/java/org/apache/rocketmq/common/message/MessageAccessor.java:32:    public static void setTransferFlag(final Message msg, String unit) {
/testbed/common/src/main/java/org/apache/rocketmq/common/message/MessageAccessor.java:36:    public static void putProperty(final Message msg, final String name, final String value) {
/testbed/common/src/main/java/org/apache/rocketmq/common/message/MessageAccessor.java:44:    public static void setCorrectionFlag(final Message msg, String unit) {
/testbed/common/src/main/java/org/apache/rocketmq/common/message/MessageAccessor.java:52:    public static void setOriginMessageId(final Message msg, String originMessageId) {
/testbed/common/src/main/java/org/apache/rocketmq/common/message/MessageAccessor.java:60:    public static void setMQ2Flag(final Message msg, String flag) {
/testbed/common/src/main/java/org/apache/rocketmq/common/message/MessageAccessor.java:68:    public static void setReconsumeTime(final Message msg, String reconsumeTimes) {
/testbed/common/src/main/java/org/apache/rocketmq/common/message/MessageAccessor.java:76:    public static void setMaxReconsumeTimes(final Message msg, String maxReconsumeTimes) {
/testbed/common/src/main/java/org/apache/rocketmq/common/message/MessageAccessor.java:84:    public static void setConsumeStartTimeStamp(final Message msg, String propertyConsumeStartTimeStamp) {
/testbed/common/src/main/java/org/apache/rocketmq/common/sysflag/MessageSysFlag.java:33:    public final static int COMPRESSED_FLAG = 0x1;
/testbed/common/src/main/java/org/apache/rocketmq/common/sysflag/MessageSysFlag.java:34:    public final static int MULTI_TAGS_FLAG = 0x1 << 1;
/testbed/common/src/main/java/org/apache/rocketmq/common/sysflag/MessageSysFlag.java:35:    public final static int TRANSACTION_NOT_TYPE = 0;
/testbed/common/src/main/java/org/apache/rocketmq/common/sysflag/MessageSysFlag.java:36:    public final static int TRANSACTION_PREPARED_TYPE = 0x1 << 2;
/testbed/common/src/main/java/org/apache/rocketmq/common/sysflag/MessageSysFlag.java:37:    public final static int TRANSACTION_COMMIT_TYPE = 0x2 << 2;
/testbed/common/src/main/java/org/apache/rocketmq/common/sysflag/MessageSysFlag.java:38:    public final static int TRANSACTION_ROLLBACK_TYPE = 0x3 << 2;
/testbed/common/src/main/java/org/apache/rocketmq/common/sysflag/MessageSysFlag.java:39:    public final static int BORNHOST_V6_FLAG = 0x1 << 4;
/testbed/common/src/main/java/org/apache/rocketmq/common/sysflag/MessageSysFlag.java:40:    public final static int STOREHOSTADDRESS_V6_FLAG = 0x1 << 5;
/testbed/common/src/main/java/org/apache/rocketmq/common/sysflag/MessageSysFlag.java:42:    public final static int NEED_UNWRAP_FLAG = 0x1 << 6;
/testbed/common/src/main/java/org/apache/rocketmq/common/sysflag/MessageSysFlag.java:43:    public final static int INNER_BATCH_FLAG = 0x1 << 7;
/testbed/common/src/main/java/org/apache/rocketmq/common/sysflag/MessageSysFlag.java:46:    public final static int COMPRESSION_LZ4_TYPE = 0x1 << 8;
/testbed/common/src/main/java/org/apache/rocketmq/common/sysflag/MessageSysFlag.java:47:    public final static int COMPRESSION_ZSTD_TYPE = 0x2 << 8;
/testbed/common/src/main/java/org/apache/rocketmq/common/sysflag/MessageSysFlag.java:48:    public final static int COMPRESSION_ZLIB_TYPE = 0x3 << 8;
/testbed/common/src/main/java/org/apache/rocketmq/common/sysflag/MessageSysFlag.java:49:    public final static int COMPRESSION_TYPE_COMPARATOR = 0x7 << 8;
/testbed/common/src/main/java/org/apache/rocketmq/common/sysflag/MessageSysFlag.java:51:    public static int getTransactionValue(final int flag) {
/testbed/common/src/main/java/org/apache/rocketmq/common/sysflag/MessageSysFlag.java:55:    public static int resetTransactionValue(final int flag, final int type) {
/testbed/common/src/main/java/org/apache/rocketmq/common/sysflag/MessageSysFlag.java:59:    public static int clearCompressedFlag(final int flag) {
/testbed/common/src/main/java/org/apache/rocketmq/common/sysflag/MessageSysFlag.java:68:    public static boolean check(int flag, int expectedFlag) {
15:- endTransaction
21:- 客户端无法主动结束处于半状态的事务消息，只能等待broker回查事务状态
24:2. 故障Broker组上的二级消息消费将会中断，该类消息特点依赖Master Broker上的线程扫描CommitLog上的特殊Topic，并将满足要求的消息投放回CommitLog，如果Master Broker下线，会出现二级消息的消费延迟或丢失。具体会影响到当前版本的延迟消息消费、事务消息消费、Pop消费。
34:- 当Master下线后，该组中brokerId最小的Slave会承担备读 以及 一些 客户端和管控会访问 但却只能在Master节点上完成的任务。包括且不限于searchOffset、maxOffset、minOffset、earliestMsgStoreTime、endTransaction以及所有锁MQ相关操作lock，unlock，lockBatch，unlockAll。
35:- 当Master下线后，故障Broker组上的二级消息消费将不会中断，由该组中该组中brokerId最小的Slave承担起该任务，定时消息、Pop消息、事务消息等仍然可以正常运行。
54:    //改变事务消息服务的状态
SlaveActingMasterMode.md

~~~

**Result 16**

~~~
exit code 0, 475.9s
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
Running org.apache.rocketmq.broker.transaction.queue.TransactionalMessageServiceImplTest
Tests run: 7, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 7.372 sec - in org.apache.rocketmq.broker.transaction.queue.TransactionalMessageServiceImplTest
Running org.apache.rocketmq.broker.transaction.queue.TransactionalMessageBridgeTest
Tests run: 15, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 5.403 sec - in org.apache.rocketmq.broker.transaction.queue.TransactionalMessageBridgeTest
Running org.apache.rocketmq.broker.failover.EscapeBridgeTest
Tests run: 6, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 6.597 sec - in org.apache.rocketmq.broker.failover.EscapeBridgeTest
Running org.apache.rocketmq.broker.processor.EndTransactionProcessorTest
Tests run: 4, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 6.083 sec - in org.apache.rocketmq.broker.processor.EndTransactionProcessorTest

Results :

Tests run: 32, Failures: 0, Errors: 0, Skipped: 0


real	7m55.295s
user	12m45.157s
sys	0m46.299s
 M pom.xml

~~~

**Assistant**

~~~
Maven takes about 8 minutes per run, so I'll use javac and JUnit directly while iterating. Tests come first.
~~~

#### 17. create

~~~
{
 "path": "/testbed/broker/src/test/java/org/apache/rocketmq/broker/transaction/queue/TransactionalMessageUtilTest.java",
 "content": "/*\n * Licensed to the Apache Software Foundation (ASF) under one or more\n * contributor license agreements.  See the NOTICE file distributed with\n * this work for additional information regarding copyright ownership.\n * The ASF licenses this file to You under the Apache License, Version 2.0\n * (the \"License\"); you may not use this file except in compliance with\n * the License.  You may obtain a copy of the License at\n *\n *     http://www.apache.org/licenses/LICENSE-2.0\n *\n * Unless required by applicable law or agreed to in writing, software\n * distributed under the License is distributed on an \"AS IS\" BASIS,\n * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.\n * See the License for the specific language governing permissions and\n * limitations under the License.\n */\npackage org.apache.rocketmq.broker.transaction.queue;\n\nimport org.apache.rocketmq.common.message.MessageAccessor;\nimport org.apache.rocketmq.common.message.MessageConst;\nimport org.apache.rocketmq.common.message.MessageDecoder;\nimport org.apache.rocketmq.common.message.MessageExt;\nimport org.apache.rocketmq.common.message.MessageExtBrokerInner;\nimport org.apache.rocketmq.common.sysflag.MessageSysFlag;\nimport org.junit.Test;\n\nimport static org.assertj.core.api.Assertions.assertThat;\n\npublic class TransactionalMessageUtilTest {\n\n    @Test\n    public void testBuildTransactionalMessageFromHalfMessage() {\n        MessageExt half = createHalfMessage();\n        MessageAccessor.putProperty(half, MessageConst.PROPERTY_REAL_QUEUE_ID, \"3\");\n        MessageAccessor.putProperty(half, MessageConst.PROPERTY_TRANSACTION_PREPARED_QUEUE_OFFSET, \"100\");\n\n        MessageExtBrokerInner real = TransactionalMessageUtil.buildTransactionalMessageFromHalfMessage(half);\n\n        assertThat(real.getTopic()).isEqualTo(\"real-topic\");\n        assertThat(real.getQueueId()).isEqualTo(3);\n        assertThat(real.getBody()).isEqualTo(half.getBody());\n        assertThat(real.getFlag()).isEqualTo(7);\n        assertThat(real.getMsgId()).isEqualTo(\"msgId\");\n        assertThat(real.getTransactionId()).isEqualTo(\"tranId\");\n        assertThat(real.getBornTimestamp()).isEqualTo(half.getBornTimestamp());\n        assertThat(real.getTags()).isEqualTo(\"tagA\");\n        assertThat(real.getTagsCode()).isEqualTo(MessageExtBrokerInner.tagsString2tagsCode(\"tagA\"));\n        assertThat(real.getProperty(MessageConst.PROPERTY_PRODUCER_GROUP)).isEqualTo(\"producer-group\");\n        assertThat(real.getProperty(MessageConst.PROPERTY_TRANSACTION_PREPARED)).isEqualTo(\"true\");\n        assertThat(MessageSysFlag.getTransactionValue(real.getSysFlag())).isEqualTo(MessageSysFlag.TRANSACTION_PREPARED_TYPE);\n        assertThat(real.getSysFlag() & MessageSysFlag.COMPRESSED_FLAG).isEqualTo(MessageSysFlag.COMPRESSED_FLAG);\n\n        // properties that only make sense inside the half topic\n        assertThat(real.getProperty(MessageConst.PROPERTY_REAL_QUEUE_ID)).isNull();\n        assertThat(real.getProperty(MessageConst.PROPERTY_TRANSACTION_PREPARED_QUEUE_OFFSET)).isNull();\n        assertThat(MessageDecoder.string2messageProperties(real.getPropertiesString()))\n            .containsEntry(MessageConst.PROPERTY_TRANSACTION_PREPARED, \"true\")\n            .doesNotContainKey(MessageConst.PROPERTY_REAL_QUEUE_ID)\n            .doesNotContainKey(MessageConst.PROPERTY_TRANSACTION_PREPARED_QUEUE_OFFSET);\n    }\n\n    @Test\n    public void testBuildTransactionalMessageFromHalfMessage_halfMessageUntouched() {\n        MessageExt half = createHalfMessage();\n        MessageAccessor.putProperty(half, MessageConst.PROPERTY_REAL_QUEUE_ID, \"3\");\n\n        TransactionalMessageUtil.buildTransactionalMessageFromHalfMessage(half);\n\n        assertThat(half.getTopic()).isEqualTo(TransactionalMessageUtil.buildHalfTopic());\n        assertThat(half.getProperty(MessageConst.PROPERTY_REAL_TOPIC)).isEqualTo(\"real-topic\");\n        assertThat(half.getProperty(MessageConst.PROPERTY_REAL_QUEUE_ID)).isEqualTo(\"3\");\n    }\n\n    @Test\n    public void testBuildTransactionalMessageFromHalfMessage_withoutRealQueueId() {\n        MessageExtBrokerInner real = TransactionalMessageUtil.buildTransactionalMessageFromHalfMessage(createHalfMessage());\n        assertThat(real.getTopic()).isEqualTo(\"real-topic\");\n        assertThat(real.getQueueId()).isEqualTo(0);\n    }\n\n    private MessageExt createHalfMessage() {\n        MessageExt half = new MessageExt();\n        half.setTopic(TransactionalMessageUtil.buildHalfTopic());\n        half.setQueueId(0);\n        half.setBody(\"body\".getBytes());\n        half.setFlag(7);\n        half.setMsgId(\"msgId\");\n        half.setBornTimestamp(System.currentTimeMillis() - 1000);\n        half.setSysFlag(MessageSysFlag.COMPRESSED_FLAG);\n        half.setTags(\"tagA\");\n        MessageAccessor.putProperty(half, MessageConst.PROPERTY_REAL_TOPIC, \"real-topic\");\n        MessageAccessor.putProperty(half, MessageConst.PROPERTY_UNIQ_CLIENT_MESSAGE_ID_KEYIDX, \"tranId\");\n        MessageAccessor.putProperty(half, MessageConst.PROPERTY_PRODUCER_GROUP, \"producer-group\");\n        return half;\n    }\n}\n"
}
~~~

**Result 17**

~~~
Created /testbed/broker/src/test/java/org/apache/rocketmq/broker/transaction/queue/TransactionalMessageUtilTest.java. (A test file: usable by your checks, left out of the patch.)
~~~

#### 18. bash

~~~
cd /testbed; ls broker/target | head -30; for m in common remoting store client logging srvutil acl filter tieredstore; do ls -d $m/target/classes; done; cat broker/pom.xml | grep artifactId; ls ~/.m2/repository/org/apache/rocketmq 2>/dev/null; sed -n 25,75p broker/src/main/java/org/apache/rocketmq/broker/topic/TopicRouteInfoManager.java | head -5; java -version 2>&1 | head -1
~~~

**Result 18**

~~~
exit code 0, 0.7s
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
rocketmq-broker-5.0.1-SNAPSHOT-sources.jar
rocketmq-broker-5.0.1-SNAPSHOT.jar
site
spotbugs-suppressions.xml
spotbugsXml.xml
surefire-reports
test-classes
common/target/classes
remoting/target/classes
store/target/classes
client/target/classes
logging/target/classes
srvutil/target/classes
acl/target/classes
filter/target/classes
ls: cannot access 'tieredstore/target/classes': No such file or directory
        <artifactId>rocketmq-all</artifactId>
    <artifactId>rocketmq-broker</artifactId>
            <artifactId>rocketmq-common</artifactId>
            <artifactId>rocketmq-store</artifactId>
            <artifactId>rocketmq-remoting</artifactId>
            <artifactId>rocketmq-client</artifactId>
            <artifactId>rocketmq-srvutil</artifactId>
            <artifactId>rocketmq-filter</artifactId>
            <artifactId>rocketmq-acl</artifactId>
            <artifactId>commons-io</artifactId>
            <artifactId>logback-classic</artifactId>
            <artifactId>fastjson</artifactId>
            <artifactId>javassist</artifactId>
            <artifactId>slf4j-api</artifactId>
            <artifactId>bcpkix-jdk15on</artifactId>
            <artifactId>concurrentlinkedhashmap-lru</artifactId>
                <artifactId>maven-surefire-plugin</artifactId>
rocketmq-acl
rocketmq-all
rocketmq-broker
rocketmq-client
rocketmq-common
rocketmq-container
rocketmq-controller
rocketmq-distribution
rocketmq-example
rocketmq-filter
rocketmq-logging
rocketmq-namesrv
rocketmq-openmessaging
rocketmq-proto
rocketmq-proxy
rocketmq-remoting
rocketmq-srvutil
rocketmq-store
rocketmq-test
rocketmq-tools
import org.apache.rocketmq.common.MixAll;
import org.apache.rocketmq.common.constant.LoggerName;
import org.apache.rocketmq.common.message.MessageQueue;
import org.apache.rocketmq.common.protocol.NamespaceUtil;
import org.apache.rocketmq.common.protocol.ResponseCode;
openjdk version "1.8.0_462"

~~~

#### 19. edit

~~~
{
 "path": "/testbed/broker/src/test/java/org/apache/rocketmq/broker/processor/EndTransactionProcessorTest.java",
 "old": "    private MessageExt createDefaultMessageExt() {",
 "new": "    @Test\n    public void testProcessRequest_SlaveActingMaster() throws RemotingCommandException {\n        brokerController.getBrokerConfig().setEnableSlaveActingMaster(true);\n        brokerController.getBrokerConfig().setBrokerId(1);\n        brokerController.getMessageStoreConfig().setBrokerRole(BrokerRole.SLAVE);\n        for (int type : new int[] {MessageSysFlag.TRANSACTION_COMMIT_TYPE, MessageSysFlag.TRANSACTION_ROLLBACK_TYPE}) {\n            for (boolean fromCheck : new boolean[] {true, false}) {\n                RemotingCommand request = createEndTransactionMsgCommand(type, fromCheck);\n                RemotingCommand response = endTransactionProcessor.processRequest(handlerContext, request);\n                assertThat(response.getCode()).isEqualTo(ResponseCode.SLAVE_NOT_AVAILABLE);\n            }\n        }\n        verifyNoInteractions(transactionMsgService, messageStore);\n    }\n\n    private MessageExt createDefaultMessageExt() {"
}
~~~

**Result 19**

~~~
Edited /testbed/broker/src/test/java/org/apache/rocketmq/broker/processor/EndTransactionProcessorTest.java (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 20. edit

~~~
{
 "path": "/testbed/broker/src/test/java/org/apache/rocketmq/broker/processor/EndTransactionProcessorTest.java",
 "old": "import static org.mockito.Mockito.when;",
 "new": "import static org.mockito.Mockito.verifyNoInteractions;\nimport static org.mockito.Mockito.when;"
}
~~~

**Result 20**

~~~
Edited /testbed/broker/src/test/java/org/apache/rocketmq/broker/processor/EndTransactionProcessorTest.java (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 21. edit

~~~
{
 "path": "/testbed/broker/src/test/java/org/apache/rocketmq/broker/processor/EndTransactionProcessorTest.java",
 "old": "import org.apache.rocketmq.store.config.MessageStoreConfig;",
 "new": "import org.apache.rocketmq.store.config.BrokerRole;\nimport org.apache.rocketmq.store.config.MessageStoreConfig;"
}
~~~

**Result 21**

~~~
Edited /testbed/broker/src/test/java/org/apache/rocketmq/broker/processor/EndTransactionProcessorTest.java (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 22. edit

~~~
{
 "path": "/testbed/broker/src/test/java/org/apache/rocketmq/broker/failover/EscapeBridgeTest.java",
 "old": "    @Test\n    public void getMessageTest() {",
 "new": "    @Test\n    public void putHalfMessageToLocalMasterTest() {\n        when(brokerController.peekMasterBroker()).thenReturn(brokerController);\n        final PutMessageResult ok = new PutMessageResult(PutMessageStatus.PUT_OK, new AppendMessageResult(AppendMessageStatus.PUT_OK));\n        when(defaultMessageStore.putMessage(any())).thenReturn(ok);\n        when(defaultMessageStore.asyncPutMessage(any())).thenReturn(CompletableFuture.completedFuture(ok));\n\n        final MessageExtBrokerInner half = createHalfMessage();\n        Assertions.assertThat(escapeBridge.putMessage(half).isOk()).isTrue();\n        Assertions.assertThat(escapeBridge.putMessageToSpecificQueue(half).isOk()).isTrue();\n        Assertions.assertThat(escapeBridge.asyncPutMessage(half).join().isOk()).isTrue();\n\n        // a local master takes the half message as it is\n        verify(defaultMessageStore, times(2)).putMessage(half);\n        verify(defaultMessageStore).asyncPutMessage(half);\n        Assertions.assertThat(half.getTopic()).isEqualTo(TransactionalMessageUtil.buildHalfTopic());\n        Assertions.assertThat(half.getQueueId()).isEqualTo(0);\n        Assertions.assertThat(half.getProperty(MessageConst.PROPERTY_REAL_TOPIC)).isEqualTo(TEST_TOPIC);\n    }\n\n    @Test\n    public void putHalfMessageToRemoteMasterTest() throws Exception {\n        mockRemoteMaster();\n\n        Assertions.assertThat(escapeBridge.putMessage(createHalfMessage()).isOk()).isTrue();\n        Assertions.assertThat(escapeBridge.putMessageToSpecificQueue(createHalfMessage()).isOk()).isTrue();\n        Assertions.assertThat(escapeBridge.asyncPutMessage(createHalfMessage()).join().isOk()).isTrue();\n\n        final ArgumentCaptor<MessageExt> captor = ArgumentCaptor.forClass(MessageExt.class);\n        verify(brokerOuterAPI, times(2)).sendMessageToSpecificBroker(eq(REMOTE_ADDR), eq(REMOTE_BROKER_NAME), captor.capture(), eq(\"PG\"), anyLong());\n        verify(brokerOuterAPI).sendMessageToSpecificBrokerAsync(eq(REMOTE_ADDR), eq(REMOTE_BROKER_NAME), captor.capture(), eq(\"PG\"), anyLong());\n        Assertions.assertThat(captor.getAllValues()).hasSize(3);\n        for (MessageExt sent : captor.getAllValues()) {\n            Assertions.assertThat(sent.getTopic()).isEqualTo(TEST_TOPIC);\n            Assertions.assertThat(sent.getQueueId()).isEqualTo(REMOTE_QUEUE_ID);\n            Assertions.assertThat(sent.getProperty(MessageConst.PROPERTY_TRANSACTION_PREPARED)).isEqualTo(\"true\");\n            Assertions.assertThat(MessageSysFlag.getTransactionValue(sent.getSysFlag())).isEqualTo(MessageSysFlag.TRANSACTION_PREPARED_TYPE);\n        }\n    }\n\n    @Test\n    public void putNormalMessageToRemoteMasterTest() throws Exception {\n        mockRemoteMaster();\n        messageExtBrokerInner.setTopic(TEST_TOPIC);\n        messageExtBrokerInner.setBody(\"Hello World\".getBytes(StandardCharsets.UTF_8));\n\n        Assertions.assertThat(escapeBridge.putMessage(messageExtBrokerInner).isOk()).isTrue();\n\n        verify(brokerOuterAPI).sendMessageToSpecificBroker(eq(REMOTE_ADDR), eq(REMOTE_BROKER_NAME), same(messageExtBrokerInner), any(), anyLong());\n        Assertions.assertThat(messageExtBrokerInner.getProperty(MessageConst.PROPERTY_TRANSACTION_PREPARED)).isNull();\n        Assertions.assertThat(messageExtBrokerInner.getSysFlag()).isEqualTo(0);\n    }\n\n    @Test\n    public void putHalfMessageRemoteEscapeDisabledTest() {\n        brokerConfig.setEnableRemoteEscape(false);\n        Assertions.assertThat(escapeBridge.putMessage(createHalfMessage()).getPutMessageStatus())\n            .isEqualTo(PutMessageStatus.SERVICE_NOT_AVAILABLE);\n    }\n\n    private void mockRemoteMaster() throws Exception {\n        final TopicPublishInfo publishInfo = new TopicPublishInfo();\n        publishInfo.getMessageQueueList().add(new MessageQueue(TEST_TOPIC, REMOTE_BROKER_NAME, REMOTE_QUEUE_ID));\n        final SendResult sendResult = new SendResult();\n        sendResult.setSendStatus(SendStatus.SEND_OK);\n\n        when(brokerController.getTopicRouteInfoManager()).thenReturn(topicRouteInfoManager);\n        when(brokerController.getBrokerOuterAPI()).thenReturn(brokerOuterAPI);\n        lenient().when(topicRouteInfoManager.tryToFindTopicPublishInfo(TEST_TOPIC)).thenReturn(publishInfo);\n        lenient().when(topicRouteInfoManager.findBrokerAddressInPublish(REMOTE_BROKER_NAME)).thenReturn(REMOTE_ADDR);\n        lenient().when(brokerOuterAPI.sendMessageToSpecificBroker(any(), any(), any(), any(), anyLong())).thenReturn(sendResult);\n        lenient().when(brokerOuterAPI.sendMessageToSpecificBrokerAsync(any(), any(), any(), any(), anyLong()))\n            .thenReturn(CompletableFuture.completedFuture(sendResult));\n    }\n\n    private MessageExtBrokerInner createHalfMessage() {\n        final MessageExtBrokerInner half = new MessageExtBrokerInner();\n        half.setTopic(TransactionalMessageUtil.buildHalfTopic());\n        half.setQueueId(0);\n        half.setBody(\"Hello World\".getBytes(StandardCharsets.UTF_8));\n        MessageAccessor.putProperty(half, MessageConst.PROPERTY_REAL_TOPIC, TEST_TOPIC);\n        MessageAccessor.putProperty(half, MessageConst.PROPERTY_REAL_QUEUE_ID, \"1\");\n        MessageAccessor.putProperty(half, MessageConst.PROPERTY_PRODUCER_GROUP, \"PG\");\n        return half;\n    }\n\n    @Test\n    public void getMessageTest() {"
}
~~~

**Result 22**

~~~
Edited /testbed/broker/src/test/java/org/apache/rocketmq/broker/failover/EscapeBridgeTest.java (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 23. edit

~~~
{
 "path": "/testbed/broker/src/test/java/org/apache/rocketmq/broker/failover/EscapeBridgeTest.java",
 "old": "    private static final int DEFAULT_QUEUE_ID = 0;\n",
 "new": "    private static final int DEFAULT_QUEUE_ID = 0;\n\n    private static final String REMOTE_BROKER_NAME = \"broker_b\";\n\n    private static final String REMOTE_ADDR = \"127.0.0.1:10911\";\n\n    private static final int REMOTE_QUEUE_ID = 5;\n\n    @Mock\n    private TopicRouteInfoManager topicRouteInfoManager;\n\n    @Mock\n    private BrokerOuterAPI brokerOuterAPI;\n"
}
~~~

**Result 23**

~~~
Edited /testbed/broker/src/test/java/org/apache/rocketmq/broker/failover/EscapeBridgeTest.java (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 24. edit

~~~
{
 "path": "/testbed/broker/src/test/java/org/apache/rocketmq/broker/failover/EscapeBridgeTest.java",
 "old": "import org.apache.rocketmq.broker.BrokerController;\nimport org.apache.rocketmq.client.producer.DefaultMQProducer;\nimport org.apache.rocketmq.common.BrokerConfig;\nimport org.apache.rocketmq.common.message.MessageExtBrokerInner;\nimport org.apache.rocketmq.store.DefaultMessageStore;",
 "new": "import java.util.concurrent.CompletableFuture;\nimport org.apache.rocketmq.broker.BrokerController;\nimport org.apache.rocketmq.broker.out.BrokerOuterAPI;\nimport org.apache.rocketmq.broker.topic.TopicRouteInfoManager;\nimport org.apache.rocketmq.broker.transaction.queue.TransactionalMessageUtil;\nimport org.apache.rocketmq.client.impl.producer.TopicPublishInfo;\nimport org.apache.rocketmq.client.producer.DefaultMQProducer;\nimport org.apache.rocketmq.client.producer.SendResult;\nimport org.apache.rocketmq.client.producer.SendStatus;\nimport org.apache.rocketmq.common.BrokerConfig;\nimport org.apache.rocketmq.common.message.MessageAccessor;\nimport org.apache.rocketmq.common.message.MessageConst;\nimport org.apache.rocketmq.common.message.MessageExt;\nimport org.apache.rocketmq.common.message.MessageExtBrokerInner;\nimport org.apache.rocketmq.common.message.MessageQueue;\nimport org.apache.rocketmq.common.sysflag.MessageSysFlag;\nimport org.apache.rocketmq.store.AppendMessageResult;\nimport org.apache.rocketmq.store.AppendMessageStatus;\nimport org.apache.rocketmq.store.DefaultMessageStore;"
}
~~~

**Result 24**

~~~
Edited /testbed/broker/src/test/java/org/apache/rocketmq/broker/failover/EscapeBridgeTest.java (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 25. edit

~~~
{
 "path": "/testbed/broker/src/test/java/org/apache/rocketmq/broker/failover/EscapeBridgeTest.java",
 "old": "import org.mockito.Mock;\nimport org.mockito.junit.MockitoJUnitRunner;\n\nimport static org.mockito.ArgumentMatchers.any;\nimport static org.mockito.Mockito.when;",
 "new": "import org.mockito.ArgumentCaptor;\nimport org.mockito.Mock;\nimport org.mockito.junit.MockitoJUnitRunner;\n\nimport static org.mockito.ArgumentMatchers.any;\nimport static org.mockito.ArgumentMatchers.anyLong;\nimport static org.mockito.ArgumentMatchers.eq;\nimport static org.mockito.ArgumentMatchers.same;\nimport static org.mockito.Mockito.lenient;\nimport static org.mockito.Mockito.times;\nimport static org.mockito.Mockito.verify;\nimport static org.mockito.Mockito.when;"
}
~~~

**Result 25**

~~~
Edited /testbed/broker/src/test/java/org/apache/rocketmq/broker/failover/EscapeBridgeTest.java (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 26. edit

~~~
{
 "path": "/testbed/broker/src/test/java/org/apache/rocketmq/broker/transaction/queue/TransactionalMessageBridgeTest.java",
 "old": "    private GetMessageResult createGetMessageResult(",
 "new": "    @Test\n    public void testRenewHalfMessageInnerKeepsFlag() {\n        MessageExt messageExt = createMessageBrokerInner();\n        messageExt.setFlag(7);\n        assertThat(transactionBridge.renewHalfMessageInner(messageExt).getFlag()).isEqualTo(7);\n    }\n\n    @Test\n    public void testEscapeMessage() {\n        EscapeBridge escapeBridge = mock(EscapeBridge.class);\n        when(brokerController.getEscapeBridge()).thenReturn(escapeBridge);\n        when(escapeBridge.putMessage(any(MessageExtBrokerInner.class)))\n            .thenReturn(new PutMessageResult(PutMessageStatus.PUT_OK, null, true))\n            .thenReturn(new PutMessageResult(PutMessageStatus.PUT_OK, new AppendMessageResult(AppendMessageStatus.PUT_OK)))\n            .thenReturn(new PutMessageResult(PutMessageStatus.PUT_TO_REMOTE_BROKER_FAIL, null, true))\n            .thenReturn(new PutMessageResult(PutMessageStatus.SERVICE_NOT_AVAILABLE, null))\n            .thenReturn(null);\n\n        assertThat(transactionBridge.escapeMessage(createMessageBrokerInner())).isTrue();\n        assertThat(transactionBridge.escapeMessage(createMessageBrokerInner())).isTrue();\n        assertThat(transactionBridge.escapeMessage(createMessageBrokerInner())).isFalse();\n        assertThat(transactionBridge.escapeMessage(createMessageBrokerInner())).isFalse();\n        assertThat(transactionBridge.escapeMessage(createMessageBrokerInner())).isFalse();\n        // the store of a slave is read-only\n        verify(messageStore, never()).putMessage(any(MessageExtBrokerInner.class));\n    }\n\n    @Test\n    public void testEscapeMessageDropsPreparedQueueOffset() {\n        EscapeBridge escapeBridge = mock(EscapeBridge.class);\n        when(brokerController.getEscapeBridge()).thenReturn(escapeBridge);\n        MessageExtBrokerInner half = createMessageBrokerInner();\n        MessageAccessor.putProperty(half, MessageConst.PROPERTY_REAL_TOPIC, \"real\");\n        // refers to the half queue of this broker, it would point to an unrelated message on another one\n        MessageAccessor.putProperty(half, MessageConst.PROPERTY_TRANSACTION_PREPARED_QUEUE_OFFSET, \"10\");\n        half.setPropertiesString(MessageDecoder.messageProperties2String(half.getProperties()));\n\n        transactionBridge.escapeMessage(half);\n\n        ArgumentCaptor<MessageExtBrokerInner> captor = ArgumentCaptor.forClass(MessageExtBrokerInner.class);\n        verify(escapeBridge).putMessage(captor.capture());\n        assertThat(MessageDecoder.string2messageProperties(captor.getValue().getPropertiesString()))\n            .containsEntry(MessageConst.PROPERTY_REAL_TOPIC, \"real\")\n            .doesNotContainKey(MessageConst.PROPERTY_TRANSACTION_PREPARED_QUEUE_OFFSET);\n    }\n\n    private GetMessageResult createGetMessageResult("
}
~~~

**Result 26**

~~~
Edited /testbed/broker/src/test/java/org/apache/rocketmq/broker/transaction/queue/TransactionalMessageBridgeTest.java (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 27. edit

~~~
{
 "path": "/testbed/broker/src/test/java/org/apache/rocketmq/broker/transaction/queue/TransactionalMessageBridgeTest.java",
 "old": "import static org.mockito.Mockito.when;",
 "new": "import static org.mockito.Mockito.mock;\nimport static org.mockito.Mockito.never;\nimport static org.mockito.Mockito.verify;\nimport static org.mockito.Mockito.when;"
}
~~~

**Result 27**

~~~
Edited /testbed/broker/src/test/java/org/apache/rocketmq/broker/transaction/queue/TransactionalMessageBridgeTest.java (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 28. edit

~~~
{
 "path": "/testbed/broker/src/test/java/org/apache/rocketmq/broker/transaction/queue/TransactionalMessageBridgeTest.java",
 "old": "import org.mockito.ArgumentMatchers;",
 "new": "import org.mockito.ArgumentCaptor;\nimport org.mockito.ArgumentMatchers;"
}
~~~

**Result 28**

~~~
Edited /testbed/broker/src/test/java/org/apache/rocketmq/broker/transaction/queue/TransactionalMessageBridgeTest.java (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 29. edit

~~~
{
 "path": "/testbed/broker/src/test/java/org/apache/rocketmq/broker/transaction/queue/TransactionalMessageBridgeTest.java",
 "old": "import org.apache.rocketmq.common.message.MessageConst;",
 "new": "import org.apache.rocketmq.common.message.MessageConst;\nimport org.apache.rocketmq.common.message.MessageDecoder;"
}
~~~

**Result 29**

~~~
Edited /testbed/broker/src/test/java/org/apache/rocketmq/broker/transaction/queue/TransactionalMessageBridgeTest.java (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 30. edit

~~~
{
 "path": "/testbed/broker/src/test/java/org/apache/rocketmq/broker/transaction/queue/TransactionalMessageBridgeTest.java",
 "old": "import org.apache.rocketmq.broker.BrokerController;",
 "new": "import org.apache.rocketmq.broker.BrokerController;\nimport org.apache.rocketmq.broker.failover.EscapeBridge;"
}
~~~

**Result 30**

~~~
Edited /testbed/broker/src/test/java/org/apache/rocketmq/broker/transaction/queue/TransactionalMessageBridgeTest.java (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 31. edit

~~~
{
 "path": "/testbed/broker/src/test/java/org/apache/rocketmq/broker/transaction/queue/TransactionalMessageServiceImplTest.java",
 "old": "    @Test\n    public void testDeletePrepareMessage() {",
 "new": "    @Test\n    public void testCheck_slaveActingMasterEscapes() {\n        actAsMaster();\n        mockHalfQueue(createPullResult(TopicValidator.RMQ_SYS_TRANS_HALF_TOPIC, 0, \"half\", 1));\n        when(bridge.getOpMessage(anyInt(), anyLong(), anyInt())).thenReturn(noNewMsg());\n        when(bridge.escapeMessage(any(MessageExtBrokerInner.class))).thenReturn(true);\n\n        check();\n\n        verify(bridge, times(1)).escapeMessage(any(MessageExtBrokerInner.class));\n        verifyNothingWrittenOrChecked();\n        verify(bridge).updateConsumeOffset(HALF_QUEUE, 1);\n    }\n\n    @Test\n    public void testCheck_slaveActingMasterEscapesInsteadOfDiscard() {\n        actAsMaster();\n        mockHalfQueue(createDiscardPullResult(TopicValidator.RMQ_SYS_TRANS_HALF_TOPIC, 0, \"half\", 1));\n        when(bridge.getOpMessage(anyInt(), anyLong(), anyInt())).thenReturn(noNewMsg());\n        when(bridge.escapeMessage(any(MessageExtBrokerInner.class))).thenReturn(true);\n\n        check();\n\n        verify(bridge, times(1)).escapeMessage(any(MessageExtBrokerInner.class));\n        verifyNothingWrittenOrChecked();\n    }\n\n    @Test\n    public void testCheck_slaveActingMasterEscapesWithinImmunityTime() {\n        actAsMaster();\n        PullResult half = createPullResult(TopicValidator.RMQ_SYS_TRANS_HALF_TOPIC, 0, \"half\", 1);\n        half.getMsgFoundList().get(0).putUserProperty(MessageConst.PROPERTY_CHECK_IMMUNITY_TIME_IN_SECONDS, \"3600\");\n        mockHalfQueue(half);\n        when(bridge.getOpMessage(anyInt(), anyLong(), anyInt())).thenReturn(noNewMsg());\n        when(bridge.escapeMessage(any(MessageExtBrokerInner.class))).thenReturn(true);\n\n        check();\n\n        verify(bridge, times(1)).escapeMessage(any(MessageExtBrokerInner.class));\n        verifyNothingWrittenOrChecked();\n    }\n\n    @Test\n    public void testCheck_slaveActingMasterRetriesFailedEscape() {\n        actAsMaster();\n        mockHalfQueue(createPullResult(TopicValidator.RMQ_SYS_TRANS_HALF_TOPIC, 0, \"half\", 1));\n        when(bridge.getOpMessage(anyInt(), anyLong(), anyInt())).thenReturn(noNewMsg());\n        when(bridge.escapeMessage(any(MessageExtBrokerInner.class))).thenReturn(false).thenReturn(true);\n\n        check();\n\n        verify(bridge, times(2)).escapeMessage(any(MessageExtBrokerInner.class));\n        verify(bridge).updateConsumeOffset(HALF_QUEUE, 1);\n    }\n\n    @Test\n    public void testCheck_slaveActingMasterKeepsMessageWhenEscapeFails() {\n        actAsMaster();\n        when(bridge.fetchMessageQueues(TopicValidator.RMQ_SYS_TRANS_HALF_TOPIC)).thenReturn(createMessageQueueSet(TopicValidator.RMQ_SYS_TRANS_HALF_TOPIC));\n        when(bridge.getHalfMessage(0, 0, 1)).thenReturn(createPullResult(TopicValidator.RMQ_SYS_TRANS_HALF_TOPIC, 0, \"half\", 1));\n        when(bridge.renewHalfMessageInner(any(MessageExt.class))).thenReturn(createMessageBrokerInner());\n        when(bridge.getOpMessage(anyInt(), anyLong(), anyInt())).thenReturn(noNewMsg());\n        when(bridge.escapeMessage(any(MessageExtBrokerInner.class))).thenReturn(false);\n\n        check();\n\n        verifyNothingWrittenOrChecked();\n        verify(bridge, never()).updateConsumeOffset(any(MessageQueue.class), anyLong());\n    }\n\n    @Test\n    public void testCheck_slaveActingMasterSkipsFinishedMessage() {\n        actAsMaster();\n        when(bridge.fetchMessageQueues(TopicValidator.RMQ_SYS_TRANS_HALF_TOPIC)).thenReturn(createMessageQueueSet(TopicValidator.RMQ_SYS_TRANS_HALF_TOPIC));\n        when(bridge.getHalfMessage(0, 0, 1)).thenReturn(createPullResult(TopicValidator.RMQ_SYS_TRANS_HALF_TOPIC, 0, \"half\", 1));\n        when(bridge.getHalfMessage(0, 1, 1)).thenReturn(noNewMsg());\n        // the op message of half message 0 is not in the first batch of op messages\n        when(bridge.getOpMessage(0, 0, 32)).thenReturn(createOpPulResult(TopicValidator.RMQ_SYS_TRANS_OP_HALF_TOPIC, 0, \"9\", 1));\n        PullResult second = createOpPulResult(TopicValidator.RMQ_SYS_TRANS_OP_HALF_TOPIC, 1, \"0\", 1);\n        when(bridge.getOpMessage(0, 1, 32)).thenReturn(new PullResult(PullStatus.FOUND, 2, 0, 2, second.getMsgFoundList()));\n        when(bridge.getOpMessage(0, 2, 32)).thenReturn(noNewMsg());\n\n        check();\n\n        verify(bridge, never()).escapeMessage(any());\n        verifyNothingWrittenOrChecked();\n        verify(bridge).updateConsumeOffset(HALF_QUEUE, 1);\n    }\n\n    @Test\n    public void testCheck_notActingMasterDoesNotEscape() {\n        // enabled, but this broker is the real master\n        brokerController.getBrokerConfig().setEnableSlaveActingMaster(true);\n        testCheck_withCheck();\n        // slave, but the mode is disabled\n        brokerController.getBrokerConfig().setEnableSlaveActingMaster(false);\n        brokerController.getBrokerConfig().setBrokerId(1);\n        brokerController.getMessageStoreConfig().setBrokerRole(BrokerRole.SLAVE);\n        testCheck_withCheck();\n        // enabled, but another slave has a smaller broker id\n        brokerController.getBrokerConfig().setEnableSlaveActingMaster(true);\n        brokerController.getBrokerConfig().setBrokerId(2);\n        when(brokerController.getMinBrokerIdInGroup()).thenReturn(1L);\n        testCheck_withCheck();\n        verify(bridge, never()).escapeMessage(any());\n    }\n\n    private void actAsMaster() {\n        brokerController.getBrokerConfig().setEnableSlaveActingMaster(true);\n        brokerController.getBrokerConfig().setBrokerId(1);\n        brokerController.getMessageStoreConfig().setBrokerRole(BrokerRole.SLAVE);\n        when(bridge.getBrokerController()).thenReturn(brokerController);\n    }\n\n    private void mockHalfQueue(PullResult first) {\n        when(bridge.fetchMessageQueues(TopicValidator.RMQ_SYS_TRANS_HALF_TOPIC)).thenReturn(createMessageQueueSet(TopicValidator.RMQ_SYS_TRANS_HALF_TOPIC));\n        when(bridge.getHalfMessage(0, 0, 1)).thenReturn(first);\n        when(bridge.getHalfMessage(0, 1, 1)).thenReturn(noNewMsg());\n        when(bridge.renewHalfMessageInner(any(MessageExt.class))).thenReturn(createMessageBrokerInner());\n    }\n\n    private PullResult noNewMsg() {\n        return new PullResult(PullStatus.NO_NEW_MSG, 1, 0, 1, null);\n    }\n\n    private void check() {\n        queueTransactionMsgService.check(brokerController.getBrokerConfig().getTransactionTimeOut(),\n            brokerController.getBrokerConfig().getTransactionCheckMax(), listener);\n    }\n\n    private void verifyNothingWrittenOrChecked() {\n        verify(bridge, never()).putMessage(any());\n        verify(bridge, never()).putMessageReturnResult(any());\n        verify(listener, never()).resolveHalfMsg(any());\n        verify(listener, never()).resolveDiscardMsg(any());\n    }\n\n    @Test\n    public void testDeletePrepareMessage() {"
}
~~~

**Result 31**

~~~
Edited /testbed/broker/src/test/java/org/apache/rocketmq/broker/transaction/queue/TransactionalMessageServiceImplTest.java (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 32. edit

~~~
{
 "path": "/testbed/broker/src/test/java/org/apache/rocketmq/broker/transaction/queue/TransactionalMessageServiceImplTest.java",
 "old": "    private TransactionalMessageService queueTransactionMsgService;\n",
 "new": "    private static final MessageQueue HALF_QUEUE = new MessageQueue(TopicValidator.RMQ_SYS_TRANS_HALF_TOPIC, \"DefaultCluster\", 0);\n\n    private TransactionalMessageService queueTransactionMsgService;\n"
}
~~~

**Result 32**

~~~
Edited /testbed/broker/src/test/java/org/apache/rocketmq/broker/transaction/queue/TransactionalMessageServiceImplTest.java (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 33. edit

~~~
{
 "path": "/testbed/broker/src/test/java/org/apache/rocketmq/broker/transaction/queue/TransactionalMessageServiceImplTest.java",
 "old": "import static org.mockito.Mockito.when;",
 "new": "import static org.mockito.Mockito.never;\nimport static org.mockito.Mockito.times;\nimport static org.mockito.Mockito.verify;\nimport static org.mockito.Mockito.when;"
}
~~~

**Result 33**

~~~
Edited /testbed/broker/src/test/java/org/apache/rocketmq/broker/transaction/queue/TransactionalMessageServiceImplTest.java (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 34. edit

~~~
{
 "path": "/testbed/broker/src/test/java/org/apache/rocketmq/broker/transaction/queue/TransactionalMessageServiceImplTest.java",
 "old": "import org.apache.rocketmq.store.config.MessageStoreConfig;",
 "new": "import org.apache.rocketmq.store.config.BrokerRole;\nimport org.apache.rocketmq.store.config.MessageStoreConfig;"
}
~~~

**Result 34**

~~~
Edited /testbed/broker/src/test/java/org/apache/rocketmq/broker/transaction/queue/TransactionalMessageServiceImplTest.java (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 35. bash

~~~
{
 "command": "cd /testbed; mkdir -p /tmp/rt; f=$(ls broker/target/surefire-reports/TEST-*EscapeBridgeTest.xml); python3 - \"$f\" <<'E'\nimport re,sys,html\ns=open(sys.argv[1]).read()\nm=re.search(r'name=\"surefire.test.class.path\" value=\"([^\"]*)\"',s) or re.search(r'name=\"java.class.path\" value=\"([^\"]*)\"',s)\nopen('/tmp/rt/cp','w').write(html.unescape(m.group(1)))\nE\ntr ':' '\\n' </tmp/rt/cp | head -40 | cut -c1-140; git check-ignore broker/target\ncat > /tmp/rt/run.sh <<'E'\n# usage: run.sh \"<test sources>\" classes...\ncd /testbed/broker\nrm -rf /tmp/rt/main /tmp/rt/test; mkdir -p /tmp/rt/main /tmp/rt/test\nCP=$(cat /tmp/rt/cp)\njavac -nowarn -encoding UTF-8 -cp \"$CP\" -d /tmp/rt/main $(find src/main/java -name '*.java') 2>&1 | grep -v \"^Note\\|warning\" \njavac -nowarn -encoding UTF-8 -cp \"/tmp/rt/main:$CP\" -d /tmp/rt/test $1 2>&1 | grep -v \"^Note\\|warning\"\nshift\njava -cp \"/tmp/rt/test:/tmp/rt/main:$CP\" org.junit.runner.JUnitCore \"$@\" 2>&1 | grep -v \"^\tat \\(sun\\|java\\|org.junit\\|org.mockito\\)\" | grep -v DEBUG | tail -90\nE\nT=src/test/java/org/apache/rocketmq/broker; P=org.apache.rocketmq.broker\nbash /tmp/rt/run.sh \"$T/failover/EscapeBridgeTest.java $T/processor/EndTransactionProcessorTest.java\" $P.failover.EscapeBridgeTest $P.processor.EndTransactionProcessorTest",
 "timeout_s": 600
}
~~~

**Result 35**

~~~
exit code 0, 20.7s
/usr/local/apache-maven-3.9.11/boot/plexus-classworlds-2.9.0.jar
broker/target
src/main/java/org/apache/rocketmq/broker/schedule/ScheduleMessageService.java:37: error: package org.apache.rocketmq.common does not exist
import org.apache.rocketmq.common.ConfigManager;
                                 ^
src/main/java/org/apache/rocketmq/broker/schedule/ScheduleMessageService.java:38: error: package org.apache.rocketmq.common does not exist
import org.apache.rocketmq.common.DataVersion;
                                 ^
src/main/java/org/apache/rocketmq/broker/schedule/ScheduleMessageService.java:39: error: package org.apache.rocketmq.common does not exist
import org.apache.rocketmq.common.MixAll;
                                 ^
src/main/java/org/apache/rocketmq/broker/schedule/ScheduleMessageService.java:40: error: package org.apache.rocketmq.common does not exist
import org.apache.rocketmq.common.ThreadFactoryImpl;
                                 ^
src/main/java/org/apache/rocketmq/broker/schedule/ScheduleMessageService.java:41: error: package org.apache.rocketmq.common does not exist
import org.apache.rocketmq.common.TopicFilterType;
                                 ^
src/main/java/org/apache/rocketmq/broker/schedule/ScheduleMessageService.java:42: error: package org.apache.rocketmq.common.constant does not exist
import org.apache.rocketmq.common.constant.LoggerName;
                                          ^
src/main/java/org/apache/rocketmq/broker/schedule/ScheduleMessageService.java:43: error: package org.apache.rocketmq.common.message does not exist
import org.apache.rocketmq.common.message.MessageExtBrokerInner;
                                         ^
src/main/java/org/apache/rocketmq/broker/schedule/ScheduleMessageService.java:44: error: package org.apache.rocketmq.common.topic does not exist
import org.apache.rocketmq.common.topic.TopicValidator;
                                       ^
src/main/java/org/apache/rocketmq/broker/schedule/ScheduleMessageService.java:45: error: package org.apache.rocketmq.common.utils does not exist
import org.apache.rocketmq.common.utils.ThreadUtils;
                                       ^
src/main/java/org/apache/rocketmq/broker/schedule/ScheduleMessageService.java:46: error: package org.apache.rocketmq.logging does not exist
import org.apache.rocketmq.logging.InternalLogger;
                                  ^
src/main/java/org/apache/rocketmq/broker/schedule/ScheduleMessageService.java:47: error: package org.apache.rocketmq.logging does not exist
import org.apache.rocketmq.logging.InternalLoggerFactory;
                                  ^
src/main/java/org/apache/rocketmq/broker/schedule/ScheduleMessageService.java:48: error: package org.apache.rocketmq.common.message does not exist
import org.apache.rocketmq.common.message.MessageAccessor;
                                         ^
src/main/java/org/apache/rocketmq/broker/schedule/ScheduleMessageService.java:49: error: package org.apache.rocketmq.common.message does not exist
import org.apache.rocketmq.common.message.MessageConst;
                                         ^
src/main/java/org/apache/rocketmq/broker/schedule/ScheduleMessageService.java:50: error: package org.apache.rocketmq.common.message does not exist
import org.apache.rocketmq.common.message.MessageDecoder;
                                         ^
src/main/java/org/apache/rocketmq/broker/schedule/ScheduleMessageService.java:51: error: package org.apache.rocketmq.common.message does not exist
import org.apache.rocketmq.common.message.MessageExt;
                                         ^
src/main/java/org/apache/rocketmq/broker/schedule/ScheduleMessageService.java:52: error: package org.apache.rocketmq.common.running does not exist
import org.apache.rocketmq.common.running.RunningStats;
                                         ^
src/main/java/org/apache/rocketmq/broker/schedule/ScheduleMessageService.java:53: error: package org.apache.rocketmq.store does not exist
import org.apache.rocketmq.store.PutMessageResult;
                                ^
src/main/java/org/apache/rocketmq/broker/schedule/ScheduleMessageService.java:54: error: package org.apache.rocketmq.store does not exist
import org.apache.rocketmq.store.PutMessageStatus;
                                ^
src/main/java/org/apache/rocketmq/broker/schedule/ScheduleMessageService.java:55: error: package org.apache.rocketmq.store.config does not exist
import org.apache.rocketmq.store.config.StorePathConfigHelper;
                                       ^
src/main/java/org/apache/rocketmq/broker/schedule/ScheduleMessageService.java:56: error: package org.apache.rocketmq.store.queue does not exist
import org.apache.rocketmq.store.queue.ConsumeQueueInterface;
                                      ^
src/main/java/org/apache/rocketmq/broker/schedule/ScheduleMessageService.java:57: error: package org.apache.rocketmq.store.queue does not exist
import org.apache.rocketmq.store.queue.CqUnit;
                                      ^
src/main/java/org/apache/rocketmq/broker/schedule/ScheduleMessageService.java:58: error: package org.apache.rocketmq.store.queue does not exist
import org.apache.rocketmq.store.queue.ReferredIterator;
                                      ^
src/main/java/org/apache/rocketmq/broker/schedule/ScheduleMessageService.java:60: error: cannot find symbol
public class ScheduleMessageService extends ConfigManager {
                                            ^
  symbol: class ConfigManager
src/main/java/org/apache/rocketmq/broker/schedule/ScheduleMessageService.java:61: error: cannot find symbol
    private static final InternalLogger log = InternalLoggerFactory.getLogger(LoggerName.STORE_LOGGER_NAME);
                         ^
  symbol:   class InternalLogger
  location: class ScheduleMessageService
src/main/java/org/apache/rocketmq/broker/schedule/ScheduleMessageService.java:77: error: cannot find symbol
    private DataVersion dataVersion = new DataVer
...[29817 characters omitted]...
e BrokerOuterAPI brokerOuterAPI;
            ^
  symbol:   class BrokerOuterAPI
  location: class EscapeBridgeTest
src/test/java/org/apache/rocketmq/broker/failover/EscapeBridgeTest.java:250: error: cannot find symbol
    private MessageExtBrokerInner createHalfMessage() {
            ^
  symbol:   class MessageExtBrokerInner
  location: class EscapeBridgeTest
src/test/java/org/apache/rocketmq/broker/processor/EndTransactionProcessorTest.java:19: error: package io.netty.channel does not exist
import io.netty.channel.ChannelHandlerContext;
                       ^
src/test/java/org/apache/rocketmq/broker/processor/EndTransactionProcessorTest.java:20: error: cannot find symbol
import org.apache.rocketmq.broker.BrokerController;
                                 ^
  symbol:   class BrokerController
  location: package org.apache.rocketmq.broker
src/test/java/org/apache/rocketmq/broker/processor/EndTransactionProcessorTest.java:21: error: package org.apache.rocketmq.broker.transaction does not exist
import org.apache.rocketmq.broker.transaction.OperationResult;
                                             ^
src/test/java/org/apache/rocketmq/broker/processor/EndTransactionProcessorTest.java:22: error: package org.apache.rocketmq.broker.transaction does not exist
import org.apache.rocketmq.broker.transaction.TransactionalMessageService;
                                             ^
src/test/java/org/apache/rocketmq/broker/processor/EndTransactionProcessorTest.java:23: error: package org.apache.rocketmq.common does not exist
import org.apache.rocketmq.common.BrokerConfig;
                                 ^
src/test/java/org/apache/rocketmq/broker/processor/EndTransactionProcessorTest.java:24: error: package org.apache.rocketmq.common.message does not exist
import org.apache.rocketmq.common.message.MessageAccessor;
                                         ^
src/test/java/org/apache/rocketmq/broker/processor/EndTransactionProcessorTest.java:25: error: package org.apache.rocketmq.common.message does not exist
import org.apache.rocketmq.common.message.MessageConst;
                                         ^
src/test/java/org/apache/rocketmq/broker/processor/EndTransactionProcessorTest.java:26: error: package org.apache.rocketmq.common.message does not exist
import org.apache.rocketmq.common.message.MessageExt;
                                         ^
src/test/java/org/apache/rocketmq/broker/processor/EndTransactionProcessorTest.java:27: error: package org.apache.rocketmq.common.protocol does not exist
import org.apache.rocketmq.common.protocol.RequestCode;
                                          ^
src/test/java/org/apache/rocketmq/broker/processor/EndTransactionProcessorTest.java:28: error: package org.apache.rocketmq.common.protocol does not exist
import org.apache.rocketmq.common.protocol.ResponseCode;
                                          ^
src/test/java/org/apache/rocketmq/broker/processor/EndTransactionProcessorTest.java:29: error: package org.apache.rocketmq.common.protocol.header does not exist
import org.apache.rocketmq.common.protocol.header.EndTransactionRequestHeader;
                                                 ^
src/test/java/org/apache/rocketmq/broker/processor/EndTransactionProcessorTest.java:30: error: package org.apache.rocketmq.common.sysflag does not exist
import org.apache.rocketmq.common.sysflag.MessageSysFlag;
                                         ^
src/test/java/org/apache/rocketmq/broker/processor/EndTransactionProcessorTest.java:31: error: package org.apache.rocketmq.remoting.exception does not exist
import org.apache.rocketmq.remoting.exception.RemotingCommandException;
                                             ^
src/test/java/org/apache/rocketmq/broker/processor/EndTransactionProcessorTest.java:32: error: package org.apache.rocketmq.remoting.netty does not exist
import org.apache.rocketmq.remoting.netty.NettyClientConfig;
                                         ^
src/test/java/org/apache/rocketmq/broker/processor/EndTransactionProcessorTest.java:33: error: package org.apache.rocketmq.remoting.netty does not exist
import org.apache.rocketmq.remoting.netty.NettyServerConfig;
                                         ^
src/test/java/org/apache/rocketmq/broker/processor/EndTransactionProcessorTest.java:34: error: package org.apache.rocketmq.remoting.protocol does not exist
import org.apache.rocketmq.remoting.protocol.RemotingCommand;
                                            ^
src/test/java/org/apache/rocketmq/broker/processor/EndTransactionProcessorTest.java:35: error: package org.apache.rocketmq.store does not exist
import org.apache.rocketmq.store.AppendMessageResult;
                                ^
src/test/java/org/apache/rocketmq/broker/processor/EndTransactionProcessorTest.java:36: error: package org.apache.rocketmq.store does not exist
import org.apache.rocketmq.store.AppendMessageStatus;
                                ^
src/test/java/org/apache/rocketmq/broker/processor/EndTransactionProcessorTest.java:37: error: package org.apache.rocketmq.common.message does not exist
import org.apache.rocketmq.common.message.MessageExtBrokerInner;
                                         ^
src/test/java/org/apache/rocketmq/broker/processor/EndTransactionProcessorTest.java:38: error: package org.apache.rocketmq.store does not exist
import org.apache.rocketmq.store.MessageStore;
                                ^
src/test/java/org/apache/rocketmq/broker/processor/EndTransactionProcessorTest.java:39: error: package org.apache.rocketmq.store does not exist
import org.apache.rocketmq.store.PutMessageResult;
                                ^
src/test/java/org/apache/rocketmq/broker/processor/EndTransactionProcessorTest.java:40: error: package org.apache.rocketmq.store does not exist
import org.apache.rocketmq.store.PutMessageStatus;
                                ^
src/test/java/org/apache/rocketmq/broker/processor/EndTransactionProcessorTest.java:41: error: package org.apache.rocketmq.store.config does not exist
import org.apache.rocketmq.store.config.BrokerRole;
                                       ^
src/test/java/org/apache/rocketmq/broker/processor/EndTransactionProcessorTest.java:42: error: package org.apache.rocketmq.store.config does not exist
import org.apache.rocketmq.store.config.MessageStoreConfig;
                                       ^
src/test/java/org/apache/rocketmq/broker/processor/EndTransactionProcessorTest.java:43: error: package org.junit does not exist
import org.junit.Before;
                ^
src/test/java/org/apache/rocketmq/broker/processor/EndTransactionProcessorTest.java:44: error: package org.junit does not exist
import org.junit.Test;
                ^
src/test/java/org/apache/rocketmq/broker/processor/EndTransactionProcessorTest.java:45: error: package org.junit.runner does not exist
import org.junit.runner.RunWith;
                       ^
src/test/java/org/apache/rocketmq/broker/processor/EndTransactionProcessorTest.java:46: error: package org.mockito does not exist
import org.mockito.Mock;
                  ^
src/test/java/org/apache/rocketmq/broker/processor/EndTransactionProcessorTest.java:47: error: package org.mockito does not exist
import org.mockito.Spy;
                  ^
src/test/java/org/apache/rocketmq/broker/processor/EndTransactionProcessorTest.java:48: error: package org.mockito.junit does not exist
import org.mockito.junit.MockitoJUnitRunner;
                        ^
src/test/java/org/apache/rocketmq/broker/processor/EndTransactionProcessorTest.java:50: error: package org.assertj.core.api does not exist
import static org.assertj.core.api.Assertions.assertThat;
                                  ^
src/test/java/org/apache/rocketmq/broker/processor/EndTransactionProcessorTest.java:50: error: static import only from classes and interfaces
import static org.assertj.core.api.Assertions.assertThat;
^
src/test/java/org/apache/rocketmq/broker/processor/EndTransactionProcessorTest.java:51: error: package org.mockito does not exist
import static org.mockito.ArgumentMatchers.any;
                         ^
src/test/java/org/apache/rocketmq/broker/processor/EndTransactionProcessorTest.java:51: error: static import only from classes and interfaces
import static org.mockito.ArgumentMatchers.any;
^
src/test/java/org/apache/rocketmq/broker/processor/EndTransactionProcessorTest.java:52: error: package org.mockito does not exist
import static org.mockito.Mockito.verifyNoInteractions;
                         ^
src/test/java/org/apache/rocketmq/broker/processor/EndTransactionProcessorTest.java:52: error: static import only from classes and interfaces
import static org.mockito.Mockito.verifyNoInteractions;
^
src/test/java/org/apache/rocketmq/broker/processor/EndTransactionProcessorTest.java:53: error: package org.mockito does not exist
import static org.mockito.Mockito.when;
                         ^
src/test/java/org/apache/rocketmq/broker/processor/EndTransactionProcessorTest.java:53: error: static import only from classes and interfaces
import static org.mockito.Mockito.when;
^
src/test/java/org/apache/rocketmq/broker/processor/EndTransactionProcessorTest.java:55: error: cannot find symbol
@RunWith(MockitoJUnitRunner.class)
 ^
  symbol: class RunWith
src/test/java/org/apache/rocketmq/broker/processor/EndTransactionProcessorTest.java:58: error: cannot find symbol
    private EndTransactionProcessor endTransactionProcessor;
            ^
  symbol:   class EndTransactionProcessor
  location: class EndTransactionProcessorTest
src/test/java/org/apache/rocketmq/broker/processor/EndTransactionProcessorTest.java:61: error: cannot find symbol
    private ChannelHandlerContext handlerContext;
            ^
  symbol:   class ChannelHandlerContext
  location: class EndTransactionProcessorTest
100 errors
only showing the first 100 errors, of 306 total; use -Xmaxerrs if you would like to see more
Error: Could not find or load main class org.junit.runner.JUnitCore

~~~

#### 36. bash

~~~
cd /testbed; ls ~/.m2/repository/org/apache/maven/plugins | tr '\n' ' '; ls ~/.m2/repository/org/{mockito/mockito-core,mockito/mockito-inline,junit,assertj/assertj-core,powermock} ~/.m2/repository/{junit/junit,io/netty/netty-all,net/bytebuddy/byte-buddy,com/alibaba/fastjson,org/objenesis/objenesis,org/hamcrest/hamcrest-core,com/google/guava/guava,org/slf4j/slf4j-api,ch/qos/logback/logback-classic,org/apache/commons/commons-lang3} 2>&1; grep -n "mockito\|<version>\|\.version>" pom.xml | head -90
~~~

**Result 36**

~~~
exit code 0, 0.3s
maven-checkstyle-plugin maven-clean-plugin maven-compiler-plugin maven-enforcer-plugin maven-install-plugin maven-jar-plugin maven-plugins maven-remote-resources-plugin maven-resources-plugin maven-site-plugin maven-source-plugin maven-surefire-plugin ls: cannot access '/root/.m2/repository/org/mockito/mockito-inline': No such file or directory
ls: cannot access '/root/.m2/repository/org/powermock': No such file or directory
/root/.m2/repository/ch/qos/logback/logback-classic:
1.2.10

/root/.m2/repository/com/alibaba/fastjson:
1.2.69_noneautotype

/root/.m2/repository/com/google/guava/guava:
16.0.1
31.0.1-jre

/root/.m2/repository/io/netty/netty-all:
4.1.65.Final

/root/.m2/repository/junit/junit:
3.8.1
3.8.2
4.11
4.12
4.13.2
4.8.2

/root/.m2/repository/net/bytebuddy/byte-buddy:
1.11.0

/root/.m2/repository/org/apache/commons/commons-lang3:
3.1
3.11
3.12.0
3.4
3.5
3.7
3.8.1

/root/.m2/repository/org/assertj/assertj-core:
3.22.0

/root/.m2/repository/org/hamcrest/hamcrest-core:
1.3

/root/.m2/repository/org/junit:
junit-bom

/root/.m2/repository/org/mockito/mockito-core:
3.10.0

/root/.m2/repository/org/objenesis/objenesis:
3.2

/root/.m2/repository/org/slf4j/slf4j-api:
1.5.6
1.7.32
1.7.5
1.7.7
1.8.0-beta4
2.0.0-alpha1
24:        <version>18</version>
32:    <version>5.0.1-SNAPSHOT</version>
103:        <slf4j.version>1.7.7</slf4j.version>
104:        <logback.version>1.2.10</logback.version>
105:        <commons-cli.version>1.4</commons-cli.version>
106:        <netty.version>4.1.65.Final</netty.version>
107:        <bcpkix-jdk15on.version>1.69</bcpkix-jdk15on.version>
108:        <fastjson.version>1.2.69_noneautotype</fastjson.version>
109:        <javassist.version>3.20.0-GA</javassist.version>
110:        <jna.version>4.2.2</jna.version>
111:        <commons-lang3.version>3.12.0</commons-lang3.version>
112:        <commons-io.version>2.7</commons-io.version>
113:        <guava.version>31.0.1-jre</guava.version>
114:        <openmessaging.version>0.3.1-alpha</openmessaging.version>
115:        <log4j.version>1.2.17</log4j.version>
116:        <snakeyaml.version>1.31</snakeyaml.version>
117:        <commons-codec.version>1.13</commons-codec.version>
118:        <logging-log4j.version>2.17.1</logging-log4j.version>
119:        <commons-validator.version>1.7</commons-validator.version>
120:        <zstd-jni.version>1.5.2-2</zstd-jni.version>
121:        <lz4-java.version>1.8.0</lz4-java.version>
122:        <opentracing.version>0.33.0</opentracing.version>
123:        <jaeger.version>1.6.0</jaeger.version>
124:        <dleger.version>0.3.1</dleger.version>
125:        <annotations-api.version>6.0.53</annotations-api.version>
126:        <extra-enforcer-rules.version>1.0-beta-4</extra-enforcer-rules.version>
127:        <concurrentlinkedhashmap-lru.version>1.4.2</concurrentlinkedhashmap-lru.version>
128:        <rocketmq-proto.version>2.0.0</rocketmq-proto.version>
129:        <grpc.version>1.45.0</grpc.version>
130:        <protobuf.version>3.20.1</protobuf.version>
131:        <disruptor.version>1.2.10</disruptor.version>
132:        <org.relection.version>0.9.11</org.relection.version>
133:        <caffeine.version>2.9.3</caffeine.version>
134:        <spring.version>5.3.23</spring.version>
137:        <junit.version>4.13.2</junit.version>
138:        <assertj-core.version>3.22.0</assertj-core.version>
139:        <mockito-core.version>3.10.0</mockito-core.version>
140:        <awaitility.version>4.1.0</awaitility.version>
141:        <truth.version>0.30</truth.version>
144:        <versions-maven-plugin.version>2.2</versions-maven-plugin.version>
145:        <dependency-mediator-maven-plugin.version>1.0.2</dependency-mediator-maven-plugin.version>
146:        <clirr-maven-plugin.version>2.7</clirr-maven-plugin.version>
147:        <maven-enforcer-plugin.version>1.4.1</maven-enforcer-plugin.version>
148:        <maven-compiler-plugin.version>3.5.1</maven-compiler-plugin.version>
149:        <maven-source-plugin.version>3.0.1</maven-source-plugin.version>
150:        <maven-help-plugin.version>2.2</maven-help-plugin.version>
151:        <maven-checkstyle-plugin.version>3.2.0</maven-checkstyle-plugin.version>
152:        <apache-rat-plugin.version>0.12</apache-rat-plugin.version>
153:        <maven-resources-plugin.version>3.0.2</maven-resources-plugin.version>
154:        <coveralls-maven-plugin.version>4.3.0</coveralls-maven-plugin.version>
155:        <jacoco-maven-plugin.version>0.8.5</jacoco-maven-plugin.version>
156:        <maven-surefire-plugin.version>2.19.1</maven-surefire-plugin.version>
157:        <sonar-maven-plugin.version>3.0.2</sonar-maven-plugin.version>
158:        <spotbugs-plugin.version>4.2.2</spotbugs-plugin.version>
159:        <maven-assembly-plugin.version>3.0.0</maven-assembly-plugin.version>
160:        <maven-javadoc-plugin.version>2.10.4</maven-javadoc-plugin.version>
161:        <maven-failsafe-plugin.version>2.19.1</maven-failsafe-plugin.version>
195:                <version>${versions-maven-plugin.version}</version>
200:                <version>${dependency-mediator-maven-plugin.version}</version>
205:                <version>${clirr-maven-plugin.version}</version>
209:                <version>${maven-enforcer-plugin.version}</version>
229:                        <version>${extra-enforcer-rules.version}</version>
235:                <version>${maven-compiler-plugin.version}</version>
246:                <version>${maven-source-plugin.version}</version>
258:                <version>${maven-help-plugin.version}</version>
271:                <version>${maven-checkstyle-plugin.version}</version>
292:                <version>${apache-rat-plugin.version}</version>
316:                <version>${maven-resources-plugin.version}</version>
325:                <version>${coveralls-maven-plugin.version}</version>
330:                <version>${jacoco-maven-plugin.version}</version>
375:                <version>${maven-surefire-plugin.version}</version>
388:                <version>${sonar-maven-plugin.version}</version>
393:                <version>${spotbugs-plugin.version}</version>
418:                    <version>${maven-assembly-plugin.version}</version>
435:                        <version>${maven-javadoc-plugin.version}</version>
446:                        <version>${maven-javadoc-plugin.version}</version>
466:                        <version>1.6</version>
486:                        <version>${maven-failsafe-plugin.version}</version>
519:                <version>${project.version}</version>
524:                <version>${rocketmq-proto.version}</version>
543:                <version>${project.version}</version>
548:                <version>${project.version}</version>
553:                <version>${project.version}</version>
558:                <version>${project.version}</version>
563:                <version>${project.version}</version>
568:                <version>${project.version}</version>
573:                <version>${project.version}</version>
578:                <version>${project.version}</version>
583:                <version>${project.version}</version>
588:                <version>${project.version}</version>

~~~

**Assistant**

~~~
Pinned versions are known, so I'll assemble the classpath from them.
~~~

#### 37. bash

~~~
{
 "command": "cd /testbed; python3 - <<'E'\nimport os,glob\nr=os.path.expanduser('~/.m2/repository/')\nw=\"\"\"org/slf4j/slf4j-api/1.7.7 ch/qos/logback/logback-classic/1.2.10 ch/qos/logback/logback-core/1.2.10 commons-cli/commons-cli/1.4 io/netty/netty-all/4.1.65.Final org/bouncycastle/bcpkix-jdk15on/1.69 org/bouncycastle/bcprov-jdk15on/1.69 org/bouncycastle/bcutil-jdk15on/1.69 com/alibaba/fastjson/1.2.69_noneautotype org/javassist/javassist/3.20.0-GA net/java/dev/jna/jna/4.2.2 org/apache/commons/commons-lang3/3.12.0 commons-io/commons-io/2.7 com/google/guava/guava/31.0.1-jre com/google/guava/failureaccess/1.0.1 org/yaml/snakeyaml/1.31 commons-codec/commons-codec/1.13 commons-validator/commons-validator/1.7 com/github/luben/zstd-jni/1.5.2-2 org/lz4/lz4-java/1.8.0 io/opentracing/opentracing-api/0.33.0 io/openmessaging/storage/dledger/0.3.1 com/googlecode/concurrentlinkedhashmap/concurrentlinkedhashmap-lru/1.4.2 junit/junit/4.13.2 org/hamcrest/hamcrest-core/1.3 org/assertj/assertj-core/3.22.0 org/mockito/mockito-core/3.10.0 net/bytebuddy/byte-buddy/1.11.0 net/bytebuddy/byte-buddy-agent/1.11.0 org/objenesis/objenesis/3.2 org/awaitility/awaitility/4.1.0 commons-collections/commons-collections/3.2.2\"\"\".split()\ncp=[f'/testbed/{m}/target/classes' for m in 'common remoting store client logging srvutil acl filter'.split()]\nfor x in w:\n    j=[f for f in glob.glob(r+x+'/*.jar') if 'sources' not in f]\n    if j: cp+=j\n    else: print('missing',x)\nopen('/tmp/rt/cp','w').write(':'.join(cp))\nE\nT=src/test/java/org/apache/rocketmq/broker; P=org.apache.rocketmq.broker\n# TransactionalMessageUtil.buildHalfTopic exists already: these two classes compile against the unchanged source\nbash /tmp/rt/run.sh \"$T/failover/EscapeBridgeTest.java $T/processor/EndTransactionProcessorTest.java\" $P.failover.EscapeBridgeTest $P.processor.EndTransactionProcessorTest | cut -c1-220 | tail -60",
 "timeout_s": 600
}
~~~

**Result 37**

~~~
exit code 0, 25.3s
            ^
  symbol:   class TransactionalMessageService
  location: class EndTransactionProcessorTest
src/test/java/org/apache/rocketmq/broker/processor/EndTransactionProcessorTest.java:81: error: cannot find symbol
    private OperationResult createResponse(int status){
            ^
  symbol:   class OperationResult
  location: class EndTransactionProcessorTest
src/test/java/org/apache/rocketmq/broker/failover/EscapeBridgeTest.java:112: error: cannot find symbol
        escapeBridge = new EscapeBridge(brokerController);
                           ^
  symbol:   class EscapeBridge
  location: class EscapeBridgeTest
src/test/java/org/apache/rocketmq/broker/failover/EscapeBridgeTest.java:190: error: cannot find symbol
        Assertions.assertThat(half.getTopic()).isEqualTo(TransactionalMessageUtil.buildHalfTopic());
                                                         ^
  symbol:   variable TransactionalMessageUtil
  location: class EscapeBridgeTest
src/test/java/org/apache/rocketmq/broker/failover/EscapeBridgeTest.java:252: error: cannot find symbol
        half.setTopic(TransactionalMessageUtil.buildHalfTopic());
                      ^
  symbol:   variable TransactionalMessageUtil
  location: class EscapeBridgeTest
src/test/java/org/apache/rocketmq/broker/processor/EndTransactionProcessorTest.java:65: error: cannot find symbol
        brokerController = new BrokerController(new BrokerConfig(), new NettyServerConfig(), new NettyClientConfig(),
                               ^
  symbol:   class BrokerController
  location: class EndTransactionProcessorTest
src/test/java/org/apache/rocketmq/broker/processor/EndTransactionProcessorTest.java:78: error: cannot find symbol
        endTransactionProcessor = new EndTransactionProcessor(brokerController);
                                      ^
  symbol:   class EndTransactionProcessor
  location: class EndTransactionProcessorTest
src/test/java/org/apache/rocketmq/broker/processor/EndTransactionProcessorTest.java:82: error: cannot find symbol
        OperationResult response = new OperationResult();
        ^
  symbol:   class OperationResult
  location: class EndTransactionProcessorTest
src/test/java/org/apache/rocketmq/broker/processor/EndTransactionProcessorTest.java:82: error: cannot find symbol
        OperationResult response = new OperationResult();
                                       ^
  symbol:   class OperationResult
  location: class EndTransactionProcessorTest
22 errors
JUnit version 4.13.2
.E.E
Time: 0.007
There were 2 failures:
1) initializationError(org.junit.runner.JUnitCommandLineParseResult)
java.lang.IllegalArgumentException: Could not find class [org.apache.rocketmq.broker.failover.EscapeBridgeTest]
Caused by: java.lang.ClassNotFoundException: org.apache.rocketmq.broker.failover.EscapeBridgeTest
	... 4 more
2) initializationError(org.junit.runner.JUnitCommandLineParseResult)
java.lang.IllegalArgumentException: Could not find class [org.apache.rocketmq.broker.processor.EndTransactionProcessorTest]
Caused by: java.lang.ClassNotFoundException: org.apache.rocketmq.broker.processor.EndTransactionProcessorTest
	... 4 more

FAILURES!!!
Tests run: 2,  Failures: 2


~~~

#### 38. bash

~~~
cd /testbed/broker; mkdir -p /tmp/rt/x; javac -nowarn -encoding UTF-8 -cp "$(cat /tmp/rt/cp)" -d /tmp/rt/x $(find src/main/java -name '*.java') 2>&1 | grep -A3 "error:" | head -20; find ~/.m2 -name "*annotations-api*.jar" -o -name "annotations-api*.jar" -o -name "jsr305*.jar"|head; ls /testbed/common/target/classes | head -3
~~~

**Result 38**

~~~
exit code 0, 14.3s
src/main/java/org/apache/rocketmq/broker/BrokerController.java:923: error: cannot access GeneratedMessageV3
                    validator.validate(validator.parse(request, remoteAddr));
                                                ^
  class file for com.google.protobuf.GeneratedMessageV3 not found
/root/.m2/repository/com/google/code/findbugs/jsr305/2.0.1/jsr305-2.0.1.jar
/root/.m2/repository/com/google/code/findbugs/jsr305/3.0.2/jsr305-3.0.2.jar
/root/.m2/repository/org/apache/tomcat/tomcat-annotations-api/8.5.46/tomcat-annotations-api-8.5.46.jar
/root/.m2/repository/org/apache/tomcat/annotations-api/6.0.53/annotations-api-6.0.53.jar
META-INF
org

~~~

#### 39. bash

~~~
{
 "command": "cd /testbed; R=~/.m2/repository; printf \":%s\" $R/com/google/protobuf/protobuf-java/3.20.1/*.jar $(ls $R/org/apache/rocketmq/rocketmq-proto/2.0.0/*.jar) >> /tmp/rt/cp\nT=src/test/java/org/apache/rocketmq/broker; P=org.apache.rocketmq.broker\nbash /tmp/rt/run.sh \"$T/failover/EscapeBridgeTest.java $T/processor/EndTransactionProcessorTest.java\" $P.failover.EscapeBridgeTest $P.processor.EndTransactionProcessorTest | cut -c1-220 | tail -60",
 "timeout_s": 600
}
~~~

**Result 39**

~~~
exit code 0, 33.7s
JUnit version 4.13.2
Exception in thread "main" java.lang.UnsupportedClassVersionError: org/apache/rocketmq/broker/failover/EscapeBridgeTest has been compiled by a more recent version of the Java Runtime (class file version 61.0), this versi

~~~

#### 40. bash

~~~
{
 "command": "cd /testbed; sed -i 's/javac -nowarn/javac -source 8 -target 8 -nowarn/' /tmp/rt/run.sh\nT=src/test/java/org/apache/rocketmq/broker; P=org.apache.rocketmq.broker\nbash /tmp/rt/run.sh \"$T/failover/EscapeBridgeTest.java $T/processor/EndTransactionProcessorTest.java\" $P.failover.EscapeBridgeTest $P.processor.EndTransactionProcessorTest | cut -c1-220 | tail -60",
 "timeout_s": 600
}
~~~

**Result 40**

~~~
exit code 0, 34.8s
[MockitoHint]  ...args ok? -> at org.apache.rocketmq.broker.failover.EscapeBridge.putMessageToRemoteBroker(EscapeBridge.java:115)

.11:32:11.192 [main] INFO RocketmqBroker - init executor for escaping messages asynchronously success.
11:32:11.194 [main] ERROR RocketmqBroker - sendMessageInFailover to remote failed
java.lang.NullPointerException: null
	at org.apache.rocketmq.broker.failover.EscapeBridge.asyncPutMessage(EscapeBridge.java:161)
	at org.apache.rocketmq.broker.failover.EscapeBridgeTest.lambda$asyncPutMessageTest$1(EscapeBridgeTest.java:153)
	at org.assertj.core.api.ThrowableAssert.catchThrowable(ThrowableAssert.java:63)
	at org.assertj.core.api.AssertionsForClassTypes.catchThrowable(AssertionsForClassTypes.java:878)
	at org.assertj.core.api.AssertionsForClassTypes.assertThatCode(AssertionsForClassTypes.java:849)
	at org.assertj.core.api.Assertions.assertThatCode(Assertions.java:1258)
	at org.apache.rocketmq.broker.failover.EscapeBridgeTest.asyncPutMessageTest(EscapeBridgeTest.java:153)
11:32:11.197 [main] ERROR RocketmqBroker - sendMessageInFailover to remote failed
java.lang.NullPointerException: null
	at org.apache.rocketmq.broker.failover.EscapeBridge.asyncPutMessage(EscapeBridge.java:161)
	at org.apache.rocketmq.broker.failover.EscapeBridgeTest.lambda$asyncPutMessageTest$3(EscapeBridgeTest.java:160)
	at org.assertj.core.api.ThrowableAssert.catchThrowable(ThrowableAssert.java:63)
	at org.assertj.core.api.AssertionsForClassTypes.catchThrowable(AssertionsForClassTypes.java:878)
	at org.assertj.core.api.AssertionsForClassTypes.assertThatCode(AssertionsForClassTypes.java:849)
	at org.assertj.core.api.Assertions.assertThatCode(Assertions.java:1258)
	at org.apache.rocketmq.broker.failover.EscapeBridgeTest.asyncPutMessageTest(EscapeBridgeTest.java:160)
.11:32:11.200 [main] INFO RocketmqBroker - init executor for escaping messages asynchronously success.
11:32:11.200 [main] ERROR RocketmqBroker - sendMessageInFailover to remote failed
java.lang.NullPointerException: null
	at org.apache.rocketmq.broker.failover.EscapeBridge.putMessageToRemoteBroker(EscapeBridge.java:115)
	at org.apache.rocketmq.broker.failover.EscapeBridge.putMessage(EscapeBridge.java:101)
	at org.apache.rocketmq.broker.failover.EscapeBridgeTest.putMessageTest(EscapeBridgeTest.java:134)
11:32:11.202 [main] ERROR RocketmqBroker - sendMessageInFailover to remote failed
java.lang.NullPointerException: null
	at org.apache.rocketmq.broker.failover.EscapeBridge.putMessageToRemoteBroker(EscapeBridge.java:115)
	at org.apache.rocketmq.broker.failover.EscapeBridge.putMessage(EscapeBridge.java:101)
	at org.apache.rocketmq.broker.failover.EscapeBridgeTest.putMessageTest(EscapeBridgeTest.java:144)
11:32:11.497 [main] INFO io.netty.channel.nio.NioEventLoop - instrumented a special java.util.Set into: sun.nio.ch.EPollSelectorImpl@40f8f5a8
11:32:11.511 [main] INFO RocketmqBroker - Replace, key: listenPort, value: 6888 -> 0
11:32:11.800 [main] WARN RocketmqTransaction - Message store is slave mode, so end transaction is forbidden.
11:32:11.801 [main] WARN RocketmqTransaction - Message store is slave mode, so end transaction is forbidden.
11:32:11.801 [main] WARN RocketmqTransaction - Message store is slave mode, so end transaction is forbidden.
11:32:11.801 [main] WARN RocketmqTransaction - Message store is slave mode, so end transaction is forbidden.
.11:32:11.822 [main] INFO io.netty.channel.nio.NioEventLoop - instrumented a special java.util.Set into: sun.nio.ch.EPollSelectorImpl@2f37f1f9
11:32:11.823 [main] INFO RocketmqBroker - Replace, key: listenPort, value: 6888 -> 0
11:32:11.828 [main] WARN RocketmqTransaction - Check producer[] transaction state, the producer commit the message.RequestHeader: EndTransactionRequestHeader{producerGroup=testTransactionGroup, tranStateTableOffset=1234,
.11:32:11.840 [main] INFO io.netty.channel.nio.NioEventLoop - instrumented a special java.util.Set into: sun.nio.ch.EPollSelectorImpl@76563d26
11:32:11.841 [main] INFO RocketmqBroker - Replace, key: listenPort, value: 6888 -> 0
.11:32:11.884 [main] INFO io.netty.channel.nio.NioEventLoop - instrumented a special java.util.Set into: sun.nio.ch.EPollSelectorImpl@38d17d80
11:32:11.885 [main] INFO RocketmqBroker - Replace, key: listenPort, value: 6888 -> 0
11:32:11.889 [main] WARN RocketmqTransaction - Check producer[] transaction state, the producer rollback the message.RequestHeader: EndTransactionRequestHeader{producerGroup=testTransactionGroup, tranStateTableOffset=123
.11:32:11.900 [main] INFO io.netty.channel.nio.NioEventLoop - instrumented a special java.util.Set into: sun.nio.ch.EPollSelectorImpl@262816a8
11:32:11.901 [main] INFO RocketmqBroker - Replace, key: listenPort, value: 6888 -> 0
11:32:11.905 [main] WARN RocketmqTransaction - Check producer[] transaction state, but it's pending status.RequestHeader: EndTransactionRequestHeader{producerGroup=testTransactionGroup, tranStateTableOffset=1234, commitL

Time: 6.09
There was 1 failure:
1) putHalfMessageToRemoteMasterTest(org.apache.rocketmq.broker.failover.EscapeBridgeTest)
org.junit.ComparisonFailure:
Expecting value to be true but was false expected:<[tru]e> but was:<[fals]e>
	at org.apache.rocketmq.broker.failover.EscapeBridgeTest.putHalfMessageToRemoteMasterTest(EscapeBridgeTest.java:199)

FAILURES!!!
Tests run: 15,  Failures: 1


~~~

**Assistant**

~~~
The baseline is as expected. End-transaction denial already holds for slaves, and the remote half-message case fails. Now the source.
~~~

#### 41. bash

~~~
cat > /tmp/rt/noop <<'E'
E
cd /testbed; grep -n "import static\|^import java" broker/src/main/java/org/apache/rocketmq/broker/transaction/queue/*.java | head -20; sed -n 128,150p broker/src/main/java/org/apache/rocketmq/broker/transaction/queue/TransactionalMessageServiceImpl.java; sed -n 40,80p docs/cn/SlaveActingMasterMode.md >/dev/null; grep -n "二级消息变化" -A 14 docs/cn/SlaveActingMasterMode.md
~~~

**Result 41**

~~~
exit code 0, 0.4s
broker/src/main/java/org/apache/rocketmq/broker/transaction/queue/DefaultTransactionalMessageCheckListener.java:33:import java.util.concurrent.ThreadLocalRandom;
broker/src/main/java/org/apache/rocketmq/broker/transaction/queue/TransactionalMessageBridge.java:43:import java.net.InetSocketAddress;
broker/src/main/java/org/apache/rocketmq/broker/transaction/queue/TransactionalMessageBridge.java:44:import java.net.SocketAddress;
broker/src/main/java/org/apache/rocketmq/broker/transaction/queue/TransactionalMessageBridge.java:45:import java.nio.ByteBuffer;
broker/src/main/java/org/apache/rocketmq/broker/transaction/queue/TransactionalMessageBridge.java:46:import java.util.ArrayList;
broker/src/main/java/org/apache/rocketmq/broker/transaction/queue/TransactionalMessageBridge.java:47:import java.util.HashSet;
broker/src/main/java/org/apache/rocketmq/broker/transaction/queue/TransactionalMessageBridge.java:48:import java.util.List;
broker/src/main/java/org/apache/rocketmq/broker/transaction/queue/TransactionalMessageBridge.java:49:import java.util.Set;
broker/src/main/java/org/apache/rocketmq/broker/transaction/queue/TransactionalMessageBridge.java:50:import java.util.concurrent.CompletableFuture;
broker/src/main/java/org/apache/rocketmq/broker/transaction/queue/TransactionalMessageBridge.java:51:import java.util.concurrent.ConcurrentHashMap;
broker/src/main/java/org/apache/rocketmq/broker/transaction/queue/TransactionalMessageServiceImpl.java:37:import java.util.ArrayList;
broker/src/main/java/org/apache/rocketmq/broker/transaction/queue/TransactionalMessageServiceImpl.java:38:import java.util.Collections;
broker/src/main/java/org/apache/rocketmq/broker/transaction/queue/TransactionalMessageServiceImpl.java:39:import java.util.Date;
broker/src/main/java/org/apache/rocketmq/broker/transaction/queue/TransactionalMessageServiceImpl.java:40:import java.util.HashMap;
broker/src/main/java/org/apache/rocketmq/broker/transaction/queue/TransactionalMessageServiceImpl.java:41:import java.util.List;
broker/src/main/java/org/apache/rocketmq/broker/transaction/queue/TransactionalMessageServiceImpl.java:42:import java.util.Set;
broker/src/main/java/org/apache/rocketmq/broker/transaction/queue/TransactionalMessageServiceImpl.java:43:import java.util.concurrent.CompletableFuture;
broker/src/main/java/org/apache/rocketmq/broker/transaction/queue/TransactionalMessageServiceImpl.java:44:import java.util.concurrent.ConcurrentHashMap;
broker/src/main/java/org/apache/rocketmq/broker/transaction/queue/TransactionalMessageUtil.java:22:import java.nio.charset.Charset;
broker/src/main/java/org/apache/rocketmq/broker/transaction/queue/TransactionalMessageUtil.java:23:import java.nio.charset.StandardCharsets;
        AbstractTransactionalMessageCheckListener listener) {
        try {
            String topic = TopicValidator.RMQ_SYS_TRANS_HALF_TOPIC;
            Set<MessageQueue> msgQueues = transactionalMessageBridge.fetchMessageQueues(topic);
            if (msgQueues == null || msgQueues.size() == 0) {
                log.warn("The queue of topic is empty :" + topic);
                return;
            }
            log.debug("Check topic={}, queues={}", topic, msgQueues);
            for (MessageQueue messageQueue : msgQueues) {
                long startTime = System.currentTimeMillis();
                MessageQueue opQueue = getOpQueue(messageQueue);
                long halfOffset = transactionalMessageBridge.fetchConsumeOffset(messageQueue);
                long opOffset = transactionalMessageBridge.fetchConsumeOffset(opQueue);
                log.info("Before check, the queue={} msgOffset={} opOffset={}", messageQueue, halfOffset, opOffset);
                if (halfOffset < 0 || opOffset < 0) {
                    log.error("MessageQueue: {} illegal offset read: {}, op offset: {},skip this queue", messageQueue,
                        halfOffset, opOffset);
                    continue;
                }

                List<Long> doneOpOffset = new ArrayList<>();
                HashMap<Long, Long> removeMap = new HashMap<>();
97:#### 各类二级消息变化
98-
99-**延迟消息**
100-
101-Slave代理Master时，ScheduleMessageService将启动，时间到期的延迟消息将通过EscapeBridge优先往本地Master逃逸，若没有则向远程的Master逃逸。该broker上存量的时间未到期的消息将会被逃逸到存活的其他Master上，数据量上如果该broker上有大量的延迟消息未到期，远程逃逸会造成集群内部会有较大数据流转，但基本可控。
102-
103-
104-**POP消息**
105-
106-1. CK/ACK拼key的时候增加brokerName属性。这样每个broker能在扫描自身commitlog的revive topic时抵消其他broker的CK/ACK消息。
107-
108-2. Slave上的CK/ACK消息将被逃逸到其他指定的Master A上（需要同一个Master，否则CK/ACK无法抵消，造成消息重复），Master A扫描自身Commitlog revive消息并进行抵消，若超时，则将根据CK消息中的信息向Slave拉取消息（若本地有则拉取本地，否则远程拉取），然后投放到本地的retry topic中。
109-
110-数据量上，如果是远程投递或拉取，且有消费者大量通过Pop消费存量的Slave消息，并且长时间不ACK，则在集群内部会有较大数据流转。
111-

~~~

#### 42. edit

~~~
{
 "path": "/testbed/broker/src/main/java/org/apache/rocketmq/broker/transaction/queue/TransactionalMessageUtil.java",
 "old": "    public static String buildConsumerGroup() {\n        return MixAll.CID_SYS_RMQ_TRANS;\n    }\n",
 "new": "    public static String buildConsumerGroup() {\n        return MixAll.CID_SYS_RMQ_TRANS;\n    }\n\n    /**\n     * Restore the transactional message originally sent by the producer from its half message, so that it can be sent to\n     * another broker as a normal transactional message. The half message is left unchanged.\n     *\n     * @param halfMessage Message stored in the half topic\n     * @return Prepared message of the real topic\n     */\n    public static MessageExtBrokerInner buildTransactionalMessageFromHalfMessage(MessageExt halfMessage) {\n        MessageExtBrokerInner msgInner = new MessageExtBrokerInner();\n        MessageAccessor.setProperties(msgInner, new HashMap<>(halfMessage.getProperties()));\n        MessageAccessor.putProperty(msgInner, MessageConst.PROPERTY_TRANSACTION_PREPARED, \"true\");\n        MessageAccessor.clearProperty(msgInner, MessageConst.PROPERTY_REAL_TOPIC);\n        MessageAccessor.clearProperty(msgInner, MessageConst.PROPERTY_REAL_QUEUE_ID);\n        MessageAccessor.clearProperty(msgInner, MessageConst.PROPERTY_TRANSACTION_PREPARED_QUEUE_OFFSET);\n        msgInner.setWaitStoreMsgOK(false);\n        msgInner.setPropertiesString(MessageDecoder.messageProperties2String(msgInner.getProperties()));\n\n        msgInner.setTopic(halfMessage.getProperty(MessageConst.PROPERTY_REAL_TOPIC));\n        String realQueueId = halfMessage.getProperty(MessageConst.PROPERTY_REAL_QUEUE_ID);\n        if (StringUtils.isNumeric(realQueueId)) {\n            msgInner.setQueueId(Integer.parseInt(realQueueId));\n        }\n        msgInner.setMsgId(halfMessage.getMsgId());\n        msgInner.setTransactionId(halfMessage.getProperty(MessageConst.PROPERTY_UNIQ_CLIENT_MESSAGE_ID_KEYIDX));\n        msgInner.setBody(halfMessage.getBody());\n        msgInner.setFlag(halfMessage.getFlag());\n        msgInner.setSysFlag(MessageSysFlag.resetTransactionValue(halfMessage.getSysFlag(), MessageSysFlag.TRANSACTION_PREPARED_TYPE));\n        msgInner.setTagsCode(MessageExtBrokerInner.tagsString2tagsCode(msgInner.getTags()));\n        msgInner.setBornTimestamp(halfMessage.getBornTimestamp());\n        msgInner.setBornHost(halfMessage.getBornHost());\n        msgInner.setStoreHost(halfMessage.getStoreHost());\n        msgInner.setReconsumeTimes(halfMessage.getReconsumeTimes());\n        return msgInner;\n    }\n"
}
~~~

**Result 42**

~~~
Edited /testbed/broker/src/main/java/org/apache/rocketmq/broker/transaction/queue/TransactionalMessageUtil.java (1 replacement(s)).
~~~

#### 43. edit

~~~
{
 "path": "/testbed/broker/src/main/java/org/apache/rocketmq/broker/transaction/queue/TransactionalMessageUtil.java",
 "old": "import org.apache.rocketmq.common.MixAll;\nimport org.apache.rocketmq.common.topic.TopicValidator;\n\nimport java.nio.charset.Charset;\nimport java.nio.charset.StandardCharsets;\n",
 "new": "import org.apache.commons.lang3.StringUtils;\nimport org.apache.rocketmq.common.MixAll;\nimport org.apache.rocketmq.common.message.MessageAccessor;\nimport org.apache.rocketmq.common.message.MessageConst;\nimport org.apache.rocketmq.common.message.MessageDecoder;\nimport org.apache.rocketmq.common.message.MessageExt;\nimport org.apache.rocketmq.common.message.MessageExtBrokerInner;\nimport org.apache.rocketmq.common.sysflag.MessageSysFlag;\nimport org.apache.rocketmq.common.topic.TopicValidator;\n\nimport java.nio.charset.Charset;\nimport java.nio.charset.StandardCharsets;\nimport java.util.HashMap;\n"
}
~~~

**Result 43**

~~~
Edited /testbed/broker/src/main/java/org/apache/rocketmq/broker/transaction/queue/TransactionalMessageUtil.java (1 replacement(s)).
~~~

#### 44. edit

~~~
{
 "path": "/testbed/broker/src/main/java/org/apache/rocketmq/broker/transaction/queue/TransactionalMessageBridge.java",
 "old": "    public MessageExtBrokerInner renewImmunityHalfMessageInner(",
 "new": "    /**\n     * Hand a half message over to an available master, used when this broker is a slave acting as master.\n     *\n     * @param messageInner Half message\n     * @return true if a master has taken over the message\n     */\n    public boolean escapeMessage(MessageExtBrokerInner messageInner) {\n        // The offset refers to the half queue of this broker and is meaningless to any other broker.\n        MessageAccessor.clearProperty(messageInner, MessageConst.PROPERTY_TRANSACTION_PREPARED_QUEUE_OFFSET);\n        messageInner.setPropertiesString(MessageDecoder.messageProperties2String(messageInner.getProperties()));\n\n        PutMessageResult putMessageResult = this.brokerController.getEscapeBridge().putMessage(messageInner);\n        if (putMessageResult != null && putMessageResult.isOk()) {\n            return true;\n        } else {\n            LOGGER.error(\"Escaping message failed, topic: {}, queueId: {}, msgId: {}, result: {}\",\n                messageInner.getTopic(), messageInner.getQueueId(), messageInner.getMsgId(), putMessageResult);\n            return false;\n        }\n    }\n\n    public MessageExtBrokerInner renewImmunityHalfMessageInner("
}
~~~

**Result 44**

~~~
Edited /testbed/broker/src/main/java/org/apache/rocketmq/broker/transaction/queue/TransactionalMessageBridge.java (1 replacement(s)).
~~~

#### 45. edit

~~~
{
 "path": "/testbed/broker/src/main/java/org/apache/rocketmq/broker/transaction/queue/TransactionalMessageBridge.java",
 "old": "        msgInner.setMsgId(msgExt.getMsgId());\n        msgInner.setSysFlag(msgExt.getSysFlag());",
 "new": "        msgInner.setMsgId(msgExt.getMsgId());\n        msgInner.setFlag(msgExt.getFlag());\n        msgInner.setSysFlag(msgExt.getSysFlag());"
}
~~~

**Result 45**

~~~
Edited /testbed/broker/src/main/java/org/apache/rocketmq/broker/transaction/queue/TransactionalMessageBridge.java (1 replacement(s)).
~~~

#### 46. edit

~~~
{
 "path": "/testbed/broker/src/main/java/org/apache/rocketmq/broker/transaction/queue/TransactionalMessageServiceImpl.java",
 "old": "                        if (needDiscard(msgExt, transactionCheckMax) || needSkip(msgExt)) {",
 "new": "                        if (isSlaveActingMaster()) {\n                            // This broker is read-only: leave the whole checking process to an available master.\n                            // Read all the op messages first, in order not to escape a finished half message.\n                            pullResult = fillAllOpRemoveMap(removeMap, opQueue, pullResult, halfOffset, doneOpOffset);\n                            if (pullResult == null) {\n                                log.error(\"The queue={} failed to read op messages from queue={}, escape it later\",\n                                    messageQueue, opQueue);\n                                break;\n                            }\n                            if (removeMap.containsKey(i)) {\n                                continue;\n                            }\n                            if (!escapeHalfMsg(msgExt)) {\n                                log.warn(\"Escape half message failed, retry it in next check, offset={} in={}, msgId={}, realMsgId={}\",\n                                    i, messageQueue, msgExt.getMsgId(),\n                                    msgExt.getUserProperty(MessageConst.PROPERTY_UNIQ_CLIENT_MESSAGE_ID_KEYIDX));\n                                break;\n                            }\n                            newOffset = i + 1;\n                            i++;\n                            continue;\n                        }\n\n                        if (needDiscard(msgExt, transactionCheckMax) || needSkip(msgExt)) {"
}
~~~

**Result 46**

~~~
Edited /testbed/broker/src/main/java/org/apache/rocketmq/broker/transaction/queue/TransactionalMessageServiceImpl.java (1 replacement(s)).
~~~

#### 47. edit

~~~
{
 "path": "/testbed/broker/src/main/java/org/apache/rocketmq/broker/transaction/queue/TransactionalMessageServiceImpl.java",
 "old": "    private long getImmunityTime(",
 "new": "    private boolean isSlaveActingMaster() {\n        BrokerController brokerController = transactionalMessageBridge.getBrokerController();\n        return brokerController != null\n            && brokerController.getBrokerConfig().isEnableSlaveActingMaster()\n            && BrokerRole.SLAVE == brokerController.getMessageStoreConfig().getBrokerRole()\n            && brokerController.getBrokerConfig().getBrokerId() == brokerController.getMinBrokerIdInGroup();\n    }\n\n    private boolean escapeHalfMsg(MessageExt msgExt) {\n        for (int i = 0; i < MAX_ESCAPE_TIMES; i++) {\n            if (transactionalMessageBridge.escapeMessage(transactionalMessageBridge.renewHalfMessageInner(msgExt))) {\n                return true;\n            }\n        }\n        return false;\n    }\n\n    /**\n     * Continue to read op messages until the end of the op queue, and fill removeMap\n     *\n     * @param lastPullResult The result of the last read of the op queue.\n     * @return The result of the final read, null if reading failed.\n     */\n    private PullResult fillAllOpRemoveMap(HashMap<Long, Long> removeMap, MessageQueue opQueue,\n        PullResult lastPullResult, long miniOffset, List<Long> doneOpOffset) {\n        PullResult pullResult = lastPullResult;\n        while (pullResult != null && pullResult.getPullStatus() == PullStatus.FOUND) {\n            long nextOffset = pullResult.getNextBeginOffset();\n            pullResult = fillOpRemoveMap(removeMap, opQueue, nextOffset, miniOffset, doneOpOffset);\n            if (pullResult != null && pullResult.getNextBeginOffset() <= nextOffset) {\n                break;\n            }\n        }\n        return pullResult;\n    }\n\n    private long getImmunityTime("
}
~~~

**Result 47**

~~~
Edited /testbed/broker/src/main/java/org/apache/rocketmq/broker/transaction/queue/TransactionalMessageServiceImpl.java (1 replacement(s)).
~~~

#### 48. edit

~~~
{
 "path": "/testbed/broker/src/main/java/org/apache/rocketmq/broker/transaction/queue/TransactionalMessageServiceImpl.java",
 "old": "    private static final int MAX_RETRY_COUNT_WHEN_HALF_NULL = 1;\n",
 "new": "    private static final int MAX_RETRY_COUNT_WHEN_HALF_NULL = 1;\n\n    private static final int MAX_ESCAPE_TIMES = 3;\n"
}
~~~

**Result 48**

~~~
Edited /testbed/broker/src/main/java/org/apache/rocketmq/broker/transaction/queue/TransactionalMessageServiceImpl.java (1 replacement(s)).
~~~

#### 49. edit

~~~
{
 "path": "/testbed/broker/src/main/java/org/apache/rocketmq/broker/transaction/queue/TransactionalMessageServiceImpl.java",
 "old": "import org.apache.rocketmq.store.PutMessageStatus;\n",
 "new": "import org.apache.rocketmq.store.PutMessageStatus;\nimport org.apache.rocketmq.store.config.BrokerRole;\n"
}
~~~

**Result 49**

~~~
Edited /testbed/broker/src/main/java/org/apache/rocketmq/broker/transaction/queue/TransactionalMessageServiceImpl.java (1 replacement(s)).
~~~

#### 50. edit

~~~
{
 "path": "/testbed/broker/src/main/java/org/apache/rocketmq/broker/transaction/queue/TransactionalMessageServiceImpl.java",
 "old": "import org.apache.rocketmq.broker.transaction.AbstractTransactionalMessageCheckListener;",
 "new": "import org.apache.rocketmq.broker.BrokerController;\nimport org.apache.rocketmq.broker.transaction.AbstractTransactionalMessageCheckListener;"
}
~~~

**Result 50**

~~~
Edited /testbed/broker/src/main/java/org/apache/rocketmq/broker/transaction/queue/TransactionalMessageServiceImpl.java (1 replacement(s)).
~~~

#### 51. edit

~~~
{
 "path": "/testbed/broker/src/main/java/org/apache/rocketmq/broker/failover/EscapeBridge.java",
 "old": "    private SendResult putMessageToRemoteBroker(MessageExtBrokerInner messageExt) {\n        final TopicPublishInfo",
 "new": "    /**\n     * Sending messages to a system topic of another broker is forbidden, so a half message has to be restored to the\n     * original transactional message. Other messages are sent as they are.\n     */\n    private MessageExtBrokerInner toRemoteMessage(MessageExtBrokerInner messageExt) {\n        if (TransactionalMessageUtil.buildHalfTopic().equals(messageExt.getTopic())) {\n            return TransactionalMessageUtil.buildTransactionalMessageFromHalfMessage(messageExt);\n        }\n        messageExt.setWaitStoreMsgOK(false);\n        return messageExt;\n    }\n\n    private SendResult putMessageToRemoteBroker(MessageExtBrokerInner messageExt) {\n        final TopicPublishInfo"
}
~~~

**Result 51**

~~~
Edited /testbed/broker/src/main/java/org/apache/rocketmq/broker/failover/EscapeBridge.java (1 replacement(s)).
~~~

#### 52. edit

~~~
{
 "path": "/testbed/broker/src/main/java/org/apache/rocketmq/broker/failover/EscapeBridge.java",
 "old": "                messageExt.setWaitStoreMsgOK(false);\n                final SendResult sendResult = putMessageToRemoteBroker(messageExt);",
 "new": "                final SendResult sendResult = putMessageToRemoteBroker(toRemoteMessage(messageExt));"
}
~~~

**Result 52**

~~~
Edited /testbed/broker/src/main/java/org/apache/rocketmq/broker/failover/EscapeBridge.java (1 replacement(s)).
~~~

#### 53. edit

~~~
{
 "path": "/testbed/broker/src/main/java/org/apache/rocketmq/broker/failover/EscapeBridge.java",
 "old": "                messageExt.setWaitStoreMsgOK(false);\n\n                final TopicPublishInfo topicPublishInfo = this.brokerController.getTopicRouteInfoManager().tryToFindTopicPublishInfo(messageExt.getTopic());\n                final String producerGroup = getProducerGroup(messageExt);\n\n                final MessageQueue mqSelected = topicPublishInfo.selectOneMessageQueue();\n                messageExt.setQueueId(mqSelected.getQueueId());",
 "new": "                final MessageExtBrokerInner messageToSend = toRemoteMessage(messageExt);\n\n                final TopicPublishInfo topicPublishInfo = this.brokerController.getTopicRouteInfoManager().tryToFindTopicPublishInfo(messageToSend.getTopic());\n                final String producerGroup = getProducerGroup(messageToSend);\n\n                final MessageQueue mqSelected = topicPublishInfo.selectOneMessageQueue();\n                messageToSend.setQueueId(mqSelected.getQueueId());"
}
~~~

**Result 53**

~~~
Edited /testbed/broker/src/main/java/org/apache/rocketmq/broker/failover/EscapeBridge.java (1 replacement(s)).
~~~

#### 54. edit

~~~
{
 "path": "/testbed/broker/src/main/java/org/apache/rocketmq/broker/failover/EscapeBridge.java",
 "old": "                    brokerNameToSend, messageExt,\n                    producerGroup, SEND_TIMEOUT);",
 "new": "                    brokerNameToSend, messageToSend,\n                    producerGroup, SEND_TIMEOUT);"
}
~~~

**Result 54**

~~~
Edited /testbed/broker/src/main/java/org/apache/rocketmq/broker/failover/EscapeBridge.java (1 replacement(s)).
~~~

#### 55. edit

~~~
{
 "path": "/testbed/broker/src/main/java/org/apache/rocketmq/broker/failover/EscapeBridge.java",
 "old": "                messageExt.setWaitStoreMsgOK(false);\n\n                final TopicPublishInfo topicPublishInfo = this.brokerController.getTopicRouteInfoManager().tryToFindTopicPublishInfo(messageExt.getTopic());\n                List<MessageQueue> mqs",
 "new": "                final MessageExtBrokerInner messageToSend = toRemoteMessage(messageExt);\n\n                final TopicPublishInfo topicPublishInfo = this.brokerController.getTopicRouteInfoManager().tryToFindTopicPublishInfo(messageToSend.getTopic());\n                List<MessageQueue> mqs"
}
~~~

**Result 55**

~~~
Edited /testbed/broker/src/main/java/org/apache/rocketmq/broker/failover/EscapeBridge.java (1 replacement(s)).
~~~

#### 56. edit

~~~
{
 "path": "/testbed/broker/src/main/java/org/apache/rocketmq/broker/failover/EscapeBridge.java",
 "old": "                String id = messageExt.getTopic() + messageExt.getStoreHost();",
 "new": "                String id = messageToSend.getTopic() + messageToSend.getStoreHost();"
}
~~~

**Result 56**

~~~
Edited /testbed/broker/src/main/java/org/apache/rocketmq/broker/failover/EscapeBridge.java (1 replacement(s)).
~~~

#### 57. edit

~~~
{
 "path": "/testbed/broker/src/main/java/org/apache/rocketmq/broker/failover/EscapeBridge.java",
 "old": "                messageExt.setQueueId(mq.getQueueId());",
 "new": "                messageToSend.setQueueId(mq.getQueueId());"
}
~~~

**Result 57**

~~~
Edited /testbed/broker/src/main/java/org/apache/rocketmq/broker/failover/EscapeBridge.java (1 replacement(s)).
~~~

#### 58. edit

~~~
{
 "path": "/testbed/broker/src/main/java/org/apache/rocketmq/broker/failover/EscapeBridge.java",
 "old": "                    brokerAddrToSend, brokerNameToSend,\n                    messageExt, this.getProducerGroup(messageExt), SEND_TIMEOUT);\n\n                return",
 "new": "                    brokerAddrToSend, brokerNameToSend,\n                    messageToSend, this.getProducerGroup(messageToSend), SEND_TIMEOUT);\n\n                return"
}
~~~

**Result 58**

~~~
Edited /testbed/broker/src/main/java/org/apache/rocketmq/broker/failover/EscapeBridge.java (1 replacement(s)).
~~~

#### 59. edit

~~~
{
 "path": "/testbed/broker/src/main/java/org/apache/rocketmq/broker/failover/EscapeBridge.java",
 "old": "import org.apache.rocketmq.broker.BrokerController;\n",
 "new": "import org.apache.rocketmq.broker.BrokerController;\nimport org.apache.rocketmq.broker.transaction.queue.TransactionalMessageUtil;\n"
}
~~~

**Result 59**

~~~
Edited /testbed/broker/src/main/java/org/apache/rocketmq/broker/failover/EscapeBridge.java (1 replacement(s)).
~~~

#### 60. edit

~~~
{
 "path": "/testbed/docs/cn/SlaveActingMasterMode.md",
 "old": "数据量上，如果是远程投递或拉取，且有消费者大量通过Pop消费存量的Slave消息，并且长时间不ACK，则在集群内部会有较大数据流转。\n",
 "new": "数据量上，如果是远程投递或拉取，且有消费者大量通过Pop消费存量的Slave消息，并且长时间不ACK，则在集群内部会有较大数据流转。\n\n\n**事务消息**\n\n1. Slave代理Master时仍然保持只读语义，不会写入新的half消息和op消息，因此会拒绝EndTransaction请求（包括commit和rollback）。\n\n2. Slave上的TransactionalMessageCheckService将启动，但并不回查事务状态，而是将尚未结束的half消息逃逸到存活的Master上，由该Master完成后续的回查流程。若存在本地Master，则直接将half消息追加到其half topic中；若逃逸到远程Master，由于禁止向系统topic发送消息，会先将half消息还原为原始的事务消息再发送。逃逸失败的half消息会保留消费位点，等待下一次检查时重试。\n"
}
~~~

**Result 60**

~~~
Edited /testbed/docs/cn/SlaveActingMasterMode.md (1 replacement(s)).
~~~

#### 61. edit

~~~
{
 "path": "/testbed/docs/cn/SlaveActingMasterMode.md",
 "old": "包括且不限于searchOffset、maxOffset、minOffset、earliestMsgStoreTime、endTransaction以及所有锁MQ",
 "new": "包括且不限于searchOffset、maxOffset、minOffset、earliestMsgStoreTime以及所有锁MQ"
}
~~~

**Result 61**

~~~
Edited /testbed/docs/cn/SlaveActingMasterMode.md (1 replacement(s)).
~~~

#### 62. bash

~~~
{
 "command": "cd /testbed; T=src/test/java/org/apache/rocketmq/broker; P=org.apache.rocketmq.broker\nbash /tmp/rt/run.sh \"$T/failover/EscapeBridgeTest.java $T/processor/EndTransactionProcessorTest.java $(cd broker; ls $T/transaction/queue/*.java)\" $P.failover.EscapeBridgeTest $P.processor.EndTransactionProcessorTest $P.transaction.queue.{TransactionalMessageUtilTest,TransactionalMessageBridgeTest,TransactionalMessageServiceImplTest,DefaultTransactionalMessageCheckListenerTest} | cut -c1-200 | sed -n '/^Time/,$p;/error:/p'",
 "timeout_s": 900
}
~~~

**Result 62**

~~~
exit code 0, 37.9s
Time: 8.044

OK (54 tests)


~~~

**Assistant**

~~~
The targeted tests pass. Now the whole broker module and the container test through Maven, which also runs checkstyle and spotbugs.
~~~

#### 63. bash

~~~
{
 "command": "cd /testbed; (mvn -o -q -pl broker,container -am -DfailIfNoTests=false -Dtest='org.apache.rocketmq.broker.**.*Test,BrokerPreOnlineTest' test) > /tmp/rt/mvn.log 2>&1; echo rc=$?; grep -E \"Tests run:.*(Fail|Err)|FAIL|ERROR\\]|BUILD|WARN.*\\.java\" /tmp/rt/mvn.log | grep -v \"Failures: 0, Errors: 0\" | head -30; grep \"^Tests run\" /tmp/rt/mvn.log | grep -v \"Time elapsed\"; git status --short; git diff broker/src/main",
 "timeout_s": 3000
}
~~~

**Result 63**

~~~
exit code 0, 869.9s
rc=1
Tests run: 3, Failures: 1, Errors: 0, Skipped: 1, Time elapsed: 15.101 sec <<< FAILURE! - in org.apache.rocketmq.broker.BrokerOuterAPITest
test_register_timeout(org.apache.rocketmq.broker.BrokerOuterAPITest)  Time elapsed: 3.253 sec  <<< FAILURE!
Tests run: 204, Failures: 1, Errors: 0, Skipped: 1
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
Tests run: 204, Failures: 1, Errors: 0, Skipped: 1
 M broker/src/main/java/org/apache/rocketmq/broker/failover/EscapeBridge.java
 M broker/src/main/java/org/apache/rocketmq/broker/transaction/queue/TransactionalMessageBridge.java
 M broker/src/main/java/org/apache/rocketmq/broker/transaction/queue/TransactionalMessageServiceImpl.java
 M broker/src/main/java/org/apache/rocketmq/broker/transaction/queue/TransactionalMessageUtil.java
 M broker/src/test/java/org/apache/rocketmq/broker/failover/EscapeBridgeTest.java
 M broker/src/test/java/org/apache/rocketmq/broker/processor/EndTransactionProcessorTest.java
 M broker/src/test/java/org/apache/rocketmq/broker/transaction/queue/TransactionalMessageBridgeTest.java
 M broker/src/test/java/org/apache/rocketmq/broker/transaction/queue/TransactionalMessageServiceImplTest.java
 M docs/cn/SlaveActingMasterMode.md
 M pom.xml
?? broker/src/test/java/org/apache/rocketmq/broker/transaction/queue/TransactionalMessageUtilTest.java
diff --git a/broker/src/main/java/org/apache/rocketmq/broker/failover/EscapeBridge.java b/broker/src/main/java/org/apache/rocketmq/broker/failover/EscapeBridge.java
index 25d449170..e61838bcc 100644
--- a/broker/src/main/java/org/apache/rocketmq/broker/failover/EscapeBridge.java
+++ b/broker/src/main/java/org/apache/rocketmq/broker/failover/EscapeBridge.java
@@ -29,6 +29,7 @@ import java.util.concurrent.ThreadPoolExecutor;
 import java.util.concurrent.TimeUnit;
 import org.apache.commons.lang3.StringUtils;
 import org.apache.rocketmq.broker.BrokerController;
+import org.apache.rocketmq.broker.transaction.queue.TransactionalMessageUtil;
 import org.apache.rocketmq.client.consumer.PullResult;
 import org.apache.rocketmq.client.consumer.PullStatus;
 import org.apache.rocketmq.client.exception.MQBrokerException;
@@ -97,8 +98,7 @@ public class EscapeBridge {
             && this.brokerController.getBrokerConfig().isEnableRemoteEscape()) {

             try {
-                messageExt.setWaitStoreMsgOK(false);
-                final SendResult sendResult = putMessageToRemoteBroker(messageExt);
+                final SendResult sendResult = putMessageToRemoteBroker(toRemoteMessage(messageExt));
                 return transformSendResult2PutResult(sendResult);
             } catch (Exception e) {
                 LOG.error("sendMessageInFailover to remote failed", e);
@@ -111,6 +111,18 @@ public class EscapeBridge {
         }
     }

+    /**
+     * Sending messages to a system topic of another broker is forbidden, so a half message has to be restored to the
+     * original transactional message. Other messages are sent as they are.
+     */
+    private MessageExtBrokerInner toRemoteMessage(MessageExtBrokerInner messageExt) {
+        if (TransactionalMessageUtil.buildHalfTopic().equals(messageExt.getTopic())) {
+            return TransactionalMessageUtil.buildTransactionalMessageFromHalfMessage(messageExt);
+        }
+        messageExt.setWaitStoreMsgOK(false);
+        return messageExt;
+    }
+
     private SendResult putMessageToRemoteBroker(MessageExtBrokerInner messageExt) {
         final TopicPublishInfo topicPublishInfo = this.brokerController.getTopicRouteInfoManager().tryToFindTopicPublishInfo(messageExt.getTopic());
         if (null == topicPublishInfo || !topicPublishInfo.ok()) {
@@ -156,18 +168,18 @@ public class EscapeBridge {
         } else if (this.brokerController.getBrokerConfig().isEnableSlaveActingMaster()
             && this.brokerController.getBrokerConfig().isEnableRemoteEscape()) {
             try {
-                messageExt.setWaitStoreMsgOK(false);
+                final MessageExtBrokerInner messageToSend = toRemoteMessage(messageExt);

-                final TopicPublishInfo topicPublishInfo = this.brokerController.getTopicRouteInfoManager().tryToFindTopicPublishInfo(messageExt.getTopic());
-                final String producerGroup = getProducerGroup(messageExt);
+                final TopicPublishInfo topicPublishInfo = this.brokerController.getTopicRouteInfoManager().tryToFindTopicPublishInfo(messageToSend.getTopic());
+                final String producerGroup = getProducerGroup(messageToSend);

                 final MessageQueue mqSelected = topicPublishInfo.selectOneMessageQueue();
-                messageExt.setQueueId(mqSelected.getQueueId());
+                messageToSend.setQueueId(mqSelected.getQueueId());

                 final String brokerNameToSend = mqSelected.getBrokerName();
                 final String brokerAddrToSend = this.brokerController.getTopicRouteInfoManager().findBrokerAddressInPublish(brokerNameToSend);
                 final CompletableFuture<SendResult> future = this.brokerController.getBrokerOuterAPI().sendMessageToSpecificBrokerAsync(brokerAddrToSend,
-                    brokerNameToSend, messageExt,
+                    brokerNameToSend, messageToSend,
                     producerGr
...[3421 characters omitted]...
utMessageResult != null && putMessageResult.isOk()) {
+            return true;
+        } else {
+            LOGGER.error("Escaping message failed, topic: {}, queueId: {}, msgId: {}, result: {}",
+                messageInner.getTopic(), messageInner.getQueueId(), messageInner.getMsgId(), putMessageResult);
+            return false;
+        }
+    }
+
     public MessageExtBrokerInner renewImmunityHalfMessageInner(MessageExt msgExt) {
         MessageExtBrokerInner msgInner = renewHalfMessageInner(msgExt);
         String queueOffsetFromPrepare = msgExt.getUserProperty(MessageConst.PROPERTY_TRANSACTION_PREPARED_QUEUE_OFFSET);
@@ -260,6 +281,7 @@ public class TransactionalMessageBridge {
         msgInner.setBody(msgExt.getBody());
         msgInner.setQueueId(msgExt.getQueueId());
         msgInner.setMsgId(msgExt.getMsgId());
+        msgInner.setFlag(msgExt.getFlag());
         msgInner.setSysFlag(msgExt.getSysFlag());
         msgInner.setTags(msgExt.getTags());
         msgInner.setTagsCode(MessageExtBrokerInner.tagsString2tagsCode(msgInner.getTags()));
diff --git a/broker/src/main/java/org/apache/rocketmq/broker/transaction/queue/TransactionalMessageServiceImpl.java b/broker/src/main/java/org/apache/rocketmq/broker/transaction/queue/TransactionalMessageServiceImpl.java
index 63b188e64..b1ea8e47f 100644
--- a/broker/src/main/java/org/apache/rocketmq/broker/transaction/queue/TransactionalMessageServiceImpl.java
+++ b/broker/src/main/java/org/apache/rocketmq/broker/transaction/queue/TransactionalMessageServiceImpl.java
@@ -16,6 +16,7 @@
  */
 package org.apache.rocketmq.broker.transaction.queue;

+import org.apache.rocketmq.broker.BrokerController;
 import org.apache.rocketmq.broker.transaction.AbstractTransactionalMessageCheckListener;
 import org.apache.rocketmq.broker.transaction.OperationResult;
 import org.apache.rocketmq.broker.transaction.TransactionalMessageService;
@@ -33,6 +34,7 @@ import org.apache.rocketmq.logging.InternalLoggerFactory;
 import org.apache.rocketmq.common.message.MessageExtBrokerInner;
 import org.apache.rocketmq.store.PutMessageResult;
 import org.apache.rocketmq.store.PutMessageStatus;
+import org.apache.rocketmq.store.config.BrokerRole;

 import java.util.ArrayList;
 import java.util.Collections;
@@ -54,6 +56,8 @@ public class TransactionalMessageServiceImpl implements TransactionalMessageServ

     private static final int MAX_RETRY_COUNT_WHEN_HALF_NULL = 1;

+    private static final int MAX_ESCAPE_TIMES = 3;
+
     public TransactionalMessageServiceImpl(TransactionalMessageBridge transactionBridge) {
         this.transactionalMessageBridge = transactionBridge;
     }
@@ -187,6 +191,29 @@ public class TransactionalMessageServiceImpl implements TransactionalMessageServ
                             }
                         }

+                        if (isSlaveActingMaster()) {
+                            // This broker is read-only: leave the whole checking process to an available master.
+                            // Read all the op messages first, in order not to escape a finished half message.
+                            pullResult = fillAllOpRemoveMap(removeMap, opQueue, pullResult, halfOffset, doneOpOffset);
+                            if (pullResult == null) {
+                                log.error("The queue={} failed to read op messages from queue={}, escape it later",
+                                    messageQueue, opQueue);
+                                break;
+                            }
+                            if (removeMap.containsKey(i)) {
+                                continue;
+                            }
+                            if (!escapeHalfMsg(msgExt)) {
+                                log.warn("Escape half message failed, retry it in next check, offset={} in={}, msgId={}, realMsgId={}",
+                                    i, messageQueue, msgExt.getMsgId(),
+                                    msgExt.getUserProperty(MessageConst.PROPERTY_UNIQ_CLIENT_MESSAGE_ID_KEYIDX));
+                                break;
+                            }
+                            newOffset = i + 1;
+                            i++;
+                            continue;
+                        }
+
                         if (needDiscard(msgExt, transactionCheckMax) || needSkip(msgExt)) {
                             listener.resolveDiscardMsg(msgExt);
                             newOffset = i + 1;
@@ -252,6 +279,42 @@ public class TransactionalMessageServiceImpl implements TransactionalMessageServ

     }

+    private boolean isSlaveActingMaster() {
+        BrokerController brokerController = transactionalMessageBridge.getBrokerController();
+        return brokerController != null
+            && brokerController.getBrokerConfig().isEnableSlaveActingMaster()
+            && BrokerRole.SLAVE == brokerController.getMessageStoreConfig().getBrokerRole()
+            && brokerController.getBrokerConfig().getBrokerId() == brokerController.getMinBrokerIdInGroup();
+    }
+
+    private boolean escapeHalfMsg(MessageExt msgExt) {
+        for (int i = 0; i < MAX_ESCAPE_TIMES; i++) {
+            if (transactionalMessageBridge.escapeMessage(transactionalMessageBridge.renewHalfMessageInner(msgExt))) {
+                return true;
+            }
+        }
+        return false;
+    }
+
+    /**
+     * Continue to read op messages until the end of the op queue, and fill removeMap
+     *
+     * @param lastPullResult The result of the last read of the op queue.
+     * @return The result of the final read, null if reading failed.
+     */
+    private PullResult fillAllOpRemoveMap(HashMap<Long, Long> removeMap, MessageQueue opQueue,
+        PullResult lastPullResult, long miniOffset, List<Long> doneOpOffset) {
+        PullResult pullResult = lastPullResult;
+        while (pullResult != null && pullResult.getPullStatus() == PullStatus.FOUND) {
+            long nextOffset = pullResult.getNextBeginOffset();
+            pullResult = fillOpRemoveMap(removeMap, opQueue, nextOffset, miniOffset, doneOpOffset);
+            if (pullResult != null && pullResult.getNextBeginOffset() <= nextOffset) {
+                break;
+            }
+        }
+        return pullResult;
+    }
+
     private long getImmunityTime(String checkImmunityTimeStr, long transactionTimeout) {
         long checkImmunityTime;

diff --git a/broker/src/main/java/org/apache/rocketmq/broker/transaction/queue/TransactionalMessageUtil.java b/broker/src/main/java/org/apache/rocketmq/broker/transaction/queue/TransactionalMessageUtil.java
index 03855221a..4a1eed262 100644
--- a/broker/src/main/java/org/apache/rocketmq/broker/transaction/queue/TransactionalMessageUtil.java
+++ b/broker/src/main/java/org/apache/rocketmq/broker/transaction/queue/TransactionalMessageUtil.java
@@ -16,11 +16,19 @@
  */
 package org.apache.rocketmq.broker.transaction.queue;

+import org.apache.commons.lang3.StringUtils;
 import org.apache.rocketmq.common.MixAll;
+import org.apache.rocketmq.common.message.MessageAccessor;
+import org.apache.rocketmq.common.message.MessageConst;
+import org.apache.rocketmq.common.message.MessageDecoder;
+import org.apache.rocketmq.common.message.MessageExt;
+import org.apache.rocketmq.common.message.MessageExtBrokerInner;
+import org.apache.rocketmq.common.sysflag.MessageSysFlag;
 import org.apache.rocketmq.common.topic.TopicValidator;

 import java.nio.charset.Charset;
 import java.nio.charset.StandardCharsets;
+import java.util.HashMap;

 public class TransactionalMessageUtil {
     public static final String REMOVETAG = "d";
@@ -38,4 +46,39 @@ public class TransactionalMessageUtil {
         return MixAll.CID_SYS_RMQ_TRANS;
     }

+    /**
+     * Restore the transactional message originally sent by the producer from its half message, so that it can be sent to
+     * another broker as a normal transactional message. The half message is left unchanged.
+     *
+     * @param halfMessage Message stored in the half topic
+     * @return Prepared message of the real topic
+     */
+    public static MessageExtBrokerInner buildTransactionalMessageFromHalfMessage(MessageExt halfMessage) {
+        MessageExtBrokerInner msgInner = new MessageExtBrokerInner();
+        MessageAccessor.setProperties(msgInner, new HashMap<>(halfMessage.getProperties()));
+        MessageAccessor.putProperty(msgInner, MessageConst.PROPERTY_TRANSACTION_PREPARED, "true");
+        MessageAccessor.clearProperty(msgInner, MessageConst.PROPERTY_REAL_TOPIC);
+        MessageAccessor.clearProperty(msgInner, MessageConst.PROPERTY_REAL_QUEUE_ID);
+        MessageAccessor.clearProperty(msgInner, MessageConst.PROPERTY_TRANSACTION_PREPARED_QUEUE_OFFSET);
+        msgInner.setWaitStoreMsgOK(false);
+        msgInner.setPropertiesString(MessageDecoder.messageProperties2String(msgInner.getProperties()));
+
+        msgInner.setTopic(halfMessage.getProperty(MessageConst.PROPERTY_REAL_TOPIC));
+        String realQueueId = halfMessage.getProperty(MessageConst.PROPERTY_REAL_QUEUE_ID);
+        if (StringUtils.isNumeric(realQueueId)) {
+            msgInner.setQueueId(Integer.parseInt(realQueueId));
+        }
+        msgInner.setMsgId(halfMessage.getMsgId());
+        msgInner.setTransactionId(halfMessage.getProperty(MessageConst.PROPERTY_UNIQ_CLIENT_MESSAGE_ID_KEYIDX));
+        msgInner.setBody(halfMessage.getBody());
+        msgInner.setFlag(halfMessage.getFlag());
+        msgInner.setSysFlag(MessageSysFlag.resetTransactionValue(halfMessage.getSysFlag(), MessageSysFlag.TRANSACTION_PREPARED_TYPE));
+        msgInner.setTagsCode(MessageExtBrokerInner.tagsString2tagsCode(msgInner.getTags()));
+        msgInner.setBornTimestamp(halfMessage.getBornTimestamp());
+        msgInner.setBornHost(halfMessage.getBornHost());
+        msgInner.setStoreHost(halfMessage.getStoreHost());
+        msgInner.setReconsumeTimes(halfMessage.getReconsumeTimes());
+        return msgInner;
+    }
+
 }

~~~

**Solver note**

~~~
Only BrokerOuterAPITest.test_register_timeout fails, and it looks timing-based. I'm checking it against the unmodified broker jar and then running the container test Maven skipped.


~~~

#### 64. bash

~~~
{
 "command": "cd /testbed; R=~/.m2/repository; CP=$(cat /tmp/rt/cp); OLD=$(ls $R/org/apache/rocketmq/rocketmq-broker/5.0.1-SNAPSHOT/*SNAPSHOT.jar); echo $OLD; unzip -l $OLD | grep -c TransactionalMessageUtil\ngrep -A8 \"test_register_timeout\" /tmp/rt/mvn.log | head -14\nfor i in 1 2 3; do for v in broker/target/classes $OLD; do echo \"== $v\"; java -cp \"broker/target/test-classes:$v:$CP\" org.junit.runner.JUnitCore org.apache.rocketmq.broker.BrokerOuterAPITest 2>&1 | grep -E \"^OK|^Tests run|^[0-9]\\)\"; done; done\nmkdir -p /tmp/rt/c /tmp/rt/ct; C=\"broker/target/classes:$CP\"\njavac -source 8 -target 8 -nowarn -encoding UTF-8 -cp \"$C\" -d /tmp/rt/c $(find container/src/main/java -name '*.java') 2>&1 | grep error:\njavac -source 8 -target 8 -nowarn -encoding UTF-8 -cp \"/tmp/rt/c:$C\" -d /tmp/rt/ct $(find container/src/test/java -name '*.java') 2>&1 | grep error:\njava -cp \"/tmp/rt/ct:/tmp/rt/c:$C\" org.junit.runner.JUnitCore org.apache.rocketmq.container.BrokerPreOnlineTest org.apache.rocketmq.container.BrokerContainerTest 2>&1 | grep -E \"^OK|^Tests run|^[0-9]\\)\" -A3",
 "timeout_s": 900
}
~~~

**Result 64**

~~~
exit code 0, 95.0s
/root/.m2/repository/org/apache/rocketmq/rocketmq-broker/5.0.1-SNAPSHOT/rocketmq-broker-5.0.1-SNAPSHOT.jar
1
test_register_timeout(org.apache.rocketmq.broker.BrokerOuterAPITest)  Time elapsed: 3.253 sec  <<< FAILURE!
java.lang.AssertionError: expected:<2> but was:<1>
	at org.apache.rocketmq.broker.BrokerOuterAPITest.test_register_timeout(BrokerOuterAPITest.java:207)

Running org.apache.rocketmq.broker.transaction.queue.DefaultTransactionalMessageCheckListenerTest
Tests run: 4, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 14.793 sec - in org.apache.rocketmq.broker.transaction.queue.DefaultTransactionalMessageCheckListenerTest
Running org.apache.rocketmq.broker.transaction.queue.TransactionalMessageServiceImplTest
Tests run: 14, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 11.61 sec - in org.apache.rocketmq.broker.transaction.queue.TransactionalMessageServiceImplTest
Running org.apache.rocketmq.broker.transaction.queue.TransactionalMessageBridgeTest
Tests run: 18, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 11.822 sec - in org.apache.rocketmq.broker.transaction.queue.TransactionalMessageBridgeTest
Running org.apache.rocketmq.broker.transaction.queue.TransactionalMessageUtilTest
--
  BrokerOuterAPITest.test_register_timeout:207 expected:<2> but was:<1>

== broker/target/classes
OK (5 tests)
== /root/.m2/repository/org/apache/rocketmq/rocketmq-broker/5.0.1-SNAPSHOT/rocketmq-broker-5.0.1-SNAPSHOT.jar
OK (5 tests)
== broker/target/classes
1) test_register_timeout(org.apache.rocketmq.broker.BrokerOuterAPITest)
Tests run: 5,  Failures: 1
== /root/.m2/repository/org/apache/rocketmq/rocketmq-broker/5.0.1-SNAPSHOT/rocketmq-broker-5.0.1-SNAPSHOT.jar
OK (5 tests)
== broker/target/classes
OK (5 tests)
== /root/.m2/repository/org/apache/rocketmq/rocketmq-broker/5.0.1-SNAPSHOT/rocketmq-broker-5.0.1-SNAPSHOT.jar
OK (5 tests)
OK (10 tests)


~~~

**Assistant**

~~~
It's intermittent on my build, but I haven't seen it fail on the old jar yet. More runs will show whether it's flaky there too.
~~~

#### 65. bash

~~~
{
 "command": "cd /testbed; CP=$(cat /tmp/rt/cp); OLD=$(ls ~/.m2/repository/org/apache/rocketmq/rocketmq-broker/5.0.1-SNAPSHOT/*SNAPSHOT.jar)\nsed -n 165,210p broker/src/test/java/org/apache/rocketmq/broker/BrokerOuterAPITest.java\nfor v in broker/target/classes $OLD; do f=0; for i in $(seq 1 12); do java -cp \"broker/target/test-classes:$v:$CP\" org.junit.runner.JUnitCore org.apache.rocketmq.broker.BrokerOuterAPITest 2>&1 | grep -q \"^OK\" || f=$((f+1)); done; echo \"$v failed $f/12\"; done; git status --short",
 "timeout_s": 1200
}
~~~

**Result 65**

~~~
exit code 0, 189.4s
        });
        List<RegisterBrokerResult> registerBrokerResultList = brokerOuterAPI.registerBrokerAll(clusterName, brokerAddr,
            brokerName,
            brokerId,
            "hasServerAddr",
            topicConfigSerializeWrapper,
            Lists.newArrayList(),
            false,
            timeOut,
            false,
            true,
            new BrokerIdentity());

        assertTrue(registerBrokerResultList.size() > 0);
    }

    @Test
    public void test_register_timeout() throws Exception {
        init();
        brokerOuterAPI.start();

        final RemotingCommand response = RemotingCommand.createResponseCommand(RegisterBrokerResponseHeader.class);
        response.setCode(ResponseCode.SUCCESS);
        response.setRemark(null);

        TopicConfigSerializeWrapper topicConfigSerializeWrapper = new TopicConfigSerializeWrapper();

        when(nettyRemotingClient.getAvailableNameSrvList()).thenReturn(Lists.asList(nameserver1, nameserver2, new String[] {nameserver3}));
        final ArgumentCaptor<Long> timeoutMillisCaptor = ArgumentCaptor.forClass(Long.class);
        final ArgumentCaptor<String> namesrvCaptor = ArgumentCaptor.forClass(String.class);
        when(nettyRemotingClient.invokeSync(namesrvCaptor.capture(), any(RemotingCommand.class),
            timeoutMillisCaptor.capture())).thenAnswer((Answer<RemotingCommand>) invocation -> {
            final String namesrv = namesrvCaptor.getValue();
            if (nameserver1.equals(namesrv) || nameserver2.equals(namesrv)) {
                return response;
            }
            long delayTimeMillis = 1000;
            TimeUnit.MILLISECONDS.sleep(timeoutMillisCaptor.getValue() + delayTimeMillis);
            return response;
        });
        List<RegisterBrokerResult> registerBrokerResultList = brokerOuterAPI.registerBrokerAll(clusterName, brokerAddr, brokerName, brokerId, "hasServerAddr", topicConfigSerializeWrapper, Lists.<String>newArrayList(), false, timeOut, false, true, new BrokerIdentity());

        assertEquals(2, registerBrokerResultList.size());
    }

    @Test
broker/target/classes failed 2/12
/root/.m2/repository/org/apache/rocketmq/rocketmq-broker/5.0.1-SNAPSHOT/rocketmq-broker-5.0.1-SNAPSHOT.jar failed 2/12
 M broker/src/main/java/org/apache/rocketmq/broker/failover/EscapeBridge.java
 M broker/src/main/java/org/apache/rocketmq/broker/transaction/queue/TransactionalMessageBridge.java
 M broker/src/main/java/org/apache/rocketmq/broker/transaction/queue/TransactionalMessageServiceImpl.java
 M broker/src/main/java/org/apache/rocketmq/broker/transaction/queue/TransactionalMessageUtil.java
 M broker/src/test/java/org/apache/rocketmq/broker/failover/EscapeBridgeTest.java
 M broker/src/test/java/org/apache/rocketmq/broker/processor/EndTransactionProcessorTest.java
 M broker/src/test/java/org/apache/rocketmq/broker/transaction/queue/TransactionalMessageBridgeTest.java
 M broker/src/test/java/org/apache/rocketmq/broker/transaction/queue/TransactionalMessageServiceImplTest.java
 M docs/cn/SlaveActingMasterMode.md
 M pom.xml
?? broker/src/test/java/org/apache/rocketmq/broker/transaction/queue/TransactionalMessageUtilTest.java

~~~

**Assistant**

~~~
A slave acting as master now hands its unfinished half messages to an available master instead of checking them itself, and it writes nothing locally.

**Test results**
- In the full broker module run, 203 of 204 tests passed or were skipped. The one failure is `BrokerOuterAPITest.test_register_timeout`. It is flaky and unrelated: it failed 2 of 12 runs both with my change and on the unmodified jar.
- The two container test classes I ran, `BrokerPreOnlineTest` and `BrokerContainerTest`, pass.
- I tested with mocks only. I have not run a real failover between brokers.

**What changed**
- **Checking (`TransactionalMessageServiceImpl.check`)**: an acting slave escapes each half message before any of the discard, waiting-period or put-back steps, since those all write locally. It first reads the rest of the commit/rollback records, so already finished transactions are not escaped.
- **Local or remote master (`EscapeBridge`)**: a local master gets the half message appended as is. For a remote master it is first restored to the original transactional message. This applies to all three put methods.
- **Property cleanup**: escaping drops the property that points to an offset in the slave's own half queue. On another broker it could match an unrelated message.
- **Message flag**: re-created half messages now keep the message flag, which was being lost before. This also applies on normal masters.
- **EndTransaction**: slaves already rejected commit and rollback, so I only added a test for it.
- **Docs**: I updated `docs/cn/SlaveActingMasterMode.md`, which wrongly said an acting slave handles `endTransaction`.

**Behaviour to know about**
- **Failed escapes**: if an escape fails three times, the slave stops there, keeps its position and retries at the next check. No message is lost, but one that can never be delivered (for example, its topic has no route) holds up those behind it until it can be sent or the master returns.
- **Configuration**: without a local master, `enableRemoteEscape` must be on. Otherwise half messages stay on the slave.

I also added tests for these cases, including checks that a real master or a non-acting slave behaves as before.
~~~

Session completed.
