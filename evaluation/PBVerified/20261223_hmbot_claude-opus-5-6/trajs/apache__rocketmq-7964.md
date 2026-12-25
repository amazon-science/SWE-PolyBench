# apache__rocketmq-7964

Local evaluation result: resolved.

Submitted patch SHA-256: `f4dd47e2c6c31b0e800415beea339c592eebc6a075979a694b8f0e0e89e075f8`

## Submitted run

Claude Code 2.1.355 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
cd /testbed; git log --oneline | head -3; git status --short; F=broker/src/main/java/org/apache/rocketmq/broker/processor/ConsumerManageProcessor.java; cat $F; cat broker/src/test/java/org/apache/rocketmq/broker/processor/ConsumerManageProcessorTest.java; git log --oneline -- $F | head
~~~

**Result 1**

~~~
exit code 0, 0.4s
b6efbb11c [ISSUE #7878] Fix query message offset return wrong offset with boundary type (#7962)
d1cc7428d [ISSUE #7955] Don't set default auth metadata provider (#7956)
402d31a1b [ISSUE #7951] return the full statsInfo when read and write queues are inconsistent
 M pom.xml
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
import java.util.List;
import org.apache.rocketmq.broker.BrokerController;
import org.apache.rocketmq.broker.client.ConsumerGroupInfo;
import org.apache.rocketmq.broker.offset.ConsumerOffsetManager;
import org.apache.rocketmq.common.constant.LoggerName;
import org.apache.rocketmq.logging.org.slf4j.Logger;
import org.apache.rocketmq.logging.org.slf4j.LoggerFactory;
import org.apache.rocketmq.remoting.common.RemotingHelper;
import org.apache.rocketmq.remoting.exception.RemotingCommandException;
import org.apache.rocketmq.remoting.netty.NettyRequestProcessor;
import org.apache.rocketmq.remoting.protocol.RemotingCommand;
import org.apache.rocketmq.remoting.protocol.RequestCode;
import org.apache.rocketmq.remoting.protocol.ResponseCode;
import org.apache.rocketmq.remoting.protocol.header.GetConsumerListByGroupRequestHeader;
import org.apache.rocketmq.remoting.protocol.header.GetConsumerListByGroupResponseBody;
import org.apache.rocketmq.remoting.protocol.header.GetConsumerListByGroupResponseHeader;
import org.apache.rocketmq.remoting.protocol.header.QueryConsumerOffsetRequestHeader;
import org.apache.rocketmq.remoting.protocol.header.QueryConsumerOffsetResponseHeader;
import org.apache.rocketmq.remoting.protocol.header.UpdateConsumerOffsetRequestHeader;
import org.apache.rocketmq.remoting.protocol.header.UpdateConsumerOffsetResponseHeader;
import org.apache.rocketmq.remoting.protocol.statictopic.LogicQueueMappingItem;
import org.apache.rocketmq.remoting.protocol.statictopic.TopicQueueMappingContext;
import org.apache.rocketmq.remoting.protocol.statictopic.TopicQueueMappingDetail;
import org.apache.rocketmq.remoting.protocol.statictopic.TopicQueueMappingUtils;
import org.apache.rocketmq.remoting.rpc.RpcClientUtils;
import org.apache.rocketmq.remoting.rpc.RpcRequest;
import org.apache.rocketmq.remoting.rpc.RpcResponse;

import static org.apache.rocketmq.remoting.protocol.RemotingCommand.buildErrorResponse;

public class ConsumerManageProcessor implements NettyRequestProcessor {
    private static final Logger LOGGER = LoggerFactory.getLogger(LoggerName.BROKER_LOGGER_NAME);
    private final BrokerController brokerController;

    public ConsumerManageProcessor(final BrokerController brokerController) {
        this.brokerController = brokerController;
    }

    @Override
    public RemotingCommand processRequest(ChannelHandlerContext ctx, RemotingCommand request)
        throws RemotingCommandException {
        switch (request.getCode()) {
            case RequestCode.GET_CONSUMER_LIST_BY_GROUP:
                return this.getConsumerListByGroup(ctx, request);
            case RequestCode.UPDATE_CONSUMER_OFFSET:
                return this.updateConsumerOffset(ctx, request);
            case RequestCode.QUERY_CONSUMER_OFFSET:
                return this.queryConsumerOffset(ctx, request);
            default:
                break;
        }
        return null;
    }

    @Override
    public boolean rejectRequest() {
        return false;
    }

    public RemotingCommand getConsumerListByGroup(ChannelHandlerContext ctx, RemotingCommand request)
        throws RemotingCommandException {
        final RemotingCommand response =
            RemotingCommand.createResponseCommand(GetConsumerListByGroupResponseHeader.class);
        final GetConsumerListByGroupRequestHeader requestHeader =
            (GetConsumerListByGroupRequestHeader) request
                .decodeCommandCustomHeader(GetConsumerListByGroupRequestHeader.class);

        ConsumerGroupInfo consumerGroupInfo =
            this.brokerController.getConsumerManager().getConsumerGroupInfo(
                requestHeader.getConsumerGroup());
        if (consumerGroupInfo != null) {
            List<String> clientIds = consumerGroupInfo.getAllClientId();
            if (!clientIds.isEmpty()) {
                GetConsumerListByGroupResponseBody body = new GetConsumerListByGroupResponseBody();
                body.setConsumerIdList(clientIds);
                response.setBody(body.encode());
                response.setCode(ResponseCode.SUCCESS);
                response.setRemark(null);
                return response;
            } else {
                LOGGER.warn("getAllClientId failed, {} {}", requestHeader.getConsumerGroup(),
                    RemotingHelper.parseChannelRemoteAddr(ctx.channel()));
            }
        } else {
            LOGGER.warn("getConsumerGroupInfo failed, {} {}", requestHeader.getConsumerGroup(),
                RemotingHelper.parseChannelRemoteAddr(ctx.channel()));
        }

        response.setCode(ResponseCode.SYSTEM_ERROR);
        response.setRemark("no consumer for this group, " + requestHeader.getConsumerGroup());
        return response;
    }

    public RemotingCommand rewriteRequestForStaticTopic(final UpdateConsumerOffsetRequestHeader requestH
...[7358 characters omitted]...
if (rpcResponse.getCode() == ResponseCode.SUCCESS) {
                        offset = ((QueryConsumerOffsetResponseHeader) rpcResponse.getHeader()).getOffset();
                        break;
                    } else if (rpcResponse.getCode() == ResponseCode.QUERY_NOT_FOUND) {
                        continue;
                    } else {
                        //this should not happen
                        throw new RuntimeException("Unknown response code " + rpcResponse.getCode());
                    }
                }
            }
            final RemotingCommand response = RemotingCommand.createResponseCommand(QueryConsumerOffsetResponseHeader.class);
            final QueryConsumerOffsetResponseHeader responseHeader = (QueryConsumerOffsetResponseHeader) response.readCustomHeader();
            if (offset >= 0) {
                responseHeader.setOffset(offset);
                response.setCode(ResponseCode.SUCCESS);
                response.setRemark(null);
            } else {
                response.setCode(ResponseCode.QUERY_NOT_FOUND);
                response.setRemark("Not found, maybe this group consumer boot first");
            }
            RemotingCommand rewriteResponseResult = rewriteResponseForStaticTopic(requestHeader, responseHeader, mappingContext, response.getCode());
            if (rewriteResponseResult != null) {
                return rewriteResponseResult;
            }
            return response;
        } catch (Throwable t) {
            return buildErrorResponse(ResponseCode.SYSTEM_ERROR, t.getMessage());
        }
    }

    public RemotingCommand rewriteResponseForStaticTopic(final QueryConsumerOffsetRequestHeader requestHeader,
        final QueryConsumerOffsetResponseHeader responseHeader,
        final TopicQueueMappingContext mappingContext, final int code) {
        try {
            if (mappingContext.getMappingDetail() == null) {
                return null;
            }
            if (code != ResponseCode.SUCCESS) {
                return null;
            }
            LogicQueueMappingItem item = mappingContext.getCurrentItem();
            responseHeader.setOffset(item.computeStaticQueueOffsetStrictly(responseHeader.getOffset()));
            //no need to construct new object
            return null;
        } catch (Throwable t) {
            return buildErrorResponse(ResponseCode.SYSTEM_ERROR, t.getMessage());
        }
    }

    private RemotingCommand queryConsumerOffset(ChannelHandlerContext ctx, RemotingCommand request)
        throws RemotingCommandException {
        final RemotingCommand response =
            RemotingCommand.createResponseCommand(QueryConsumerOffsetResponseHeader.class);
        final QueryConsumerOffsetResponseHeader responseHeader =
            (QueryConsumerOffsetResponseHeader) response.readCustomHeader();
        final QueryConsumerOffsetRequestHeader requestHeader =
            (QueryConsumerOffsetRequestHeader) request
                .decodeCommandCustomHeader(QueryConsumerOffsetRequestHeader.class);

        TopicQueueMappingContext mappingContext = this.brokerController.getTopicQueueMappingManager().buildTopicQueueMappingContext(requestHeader);
        RemotingCommand rewriteResult = rewriteRequestForStaticTopic(requestHeader, mappingContext);
        if (rewriteResult != null) {
            return rewriteResult;
        }

        long offset =
            this.brokerController.getConsumerOffsetManager().queryOffset(
                requestHeader.getConsumerGroup(), requestHeader.getTopic(), requestHeader.getQueueId());

        if (offset >= 0) {
            responseHeader.setOffset(offset);
            response.setCode(ResponseCode.SUCCESS);
            response.setRemark(null);
        } else {
            long minOffset =
                this.brokerController.getMessageStore().getMinOffsetInQueue(requestHeader.getTopic(),
                    requestHeader.getQueueId());
            if (requestHeader.getSetZeroIfNotFound() != null && Boolean.FALSE.equals(requestHeader.getSetZeroIfNotFound())) {
                response.setCode(ResponseCode.QUERY_NOT_FOUND);
                response.setRemark("Not found, do not set to zero, maybe this group boot first");
            } else if (minOffset <= 0
                && this.brokerController.getMessageStore().checkInMemByConsumeOffset(
                requestHeader.getTopic(), requestHeader.getQueueId(), 0, 1)) {
                responseHeader.setOffset(0L);
                response.setCode(ResponseCode.SUCCESS);
                response.setRemark(null);
            } else {
                response.setCode(ResponseCode.QUERY_NOT_FOUND);
                response.setRemark("Not found, V3_0_6_SNAPSHOT maybe this group consumer boot first");
            }
        }

        RemotingCommand rewriteResponseResult = rewriteResponseForStaticTopic(requestHeader, responseHeader, mappingContext, response.getCode());
        if (rewriteResponseResult != null) {
            return rewriteResponseResult;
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
package org.apache.rocketmq.broker.processor;

import io.netty.channel.ChannelHandlerContext;
import org.apache.rocketmq.broker.BrokerController;
import org.apache.rocketmq.broker.topic.TopicConfigManager;
import org.apache.rocketmq.common.BrokerConfig;
import org.apache.rocketmq.common.TopicConfig;
import org.apache.rocketmq.common.topic.TopicValidator;
import org.apache.rocketmq.remoting.netty.NettyClientConfig;
import org.apache.rocketmq.remoting.netty.NettyServerConfig;
import org.apache.rocketmq.remoting.protocol.RemotingCommand;
import org.apache.rocketmq.remoting.protocol.RequestCode;
import org.apache.rocketmq.remoting.protocol.ResponseCode;
import org.apache.rocketmq.remoting.protocol.header.SendMessageRequestHeader;
import org.apache.rocketmq.store.MessageStore;
import org.apache.rocketmq.store.config.MessageStoreConfig;
import org.junit.Before;
import org.junit.Test;
import org.junit.runner.RunWith;
import org.mockito.Mock;
import org.mockito.Spy;
import org.mockito.junit.MockitoJUnitRunner;

import static org.assertj.core.api.Assertions.assertThat;
import static org.mockito.Mockito.when;

@RunWith(MockitoJUnitRunner.class)
public class ConsumerManageProcessorTest {
    private ConsumerManageProcessor consumerManageProcessor;
    @Mock
    private ChannelHandlerContext handlerContext;
    @Spy
    private BrokerController brokerController = new BrokerController(new BrokerConfig(), new NettyServerConfig(), new NettyClientConfig(), new MessageStoreConfig());
    @Mock
    private MessageStore messageStore;

    private String topic = "FooBar";
    private String group = "FooBarGroup";

    @Before
    public void init() {
        brokerController.setMessageStore(messageStore);
        TopicConfigManager topicConfigManager = new TopicConfigManager(brokerController);
        topicConfigManager.getTopicConfigTable().put(topic, new TopicConfig(topic));
        when(brokerController.getTopicConfigManager()).thenReturn(topicConfigManager);
        consumerManageProcessor = new ConsumerManageProcessor(brokerController);
    }

    @Test
    public void testUpdateConsumerOffset_InvalidTopic() throws Exception {
        RemotingCommand request = createConsumerManageCommand(RequestCode.UPDATE_CONSUMER_OFFSET);
        request.addExtField("topic", "InvalidTopic");
        RemotingCommand response = consumerManageProcessor.processRequest(handlerContext, request);
        assertThat(response).isNotNull();
        assertThat(response.getCode()).isEqualTo(ResponseCode.TOPIC_NOT_EXIST);
    }

    private RemotingCommand createConsumerManageCommand(int requestCode) {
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

        RemotingCommand request = RemotingCommand.createRequestCommand(requestCode, requestHeader);
        request.setBody(new byte[] {'a'});
        request.makeCustomHeaderToNet();
        return request;
    }
}
b1d8d306a [ISSUE #7699] Add namespace v2 in client (#7700)
3949f6938 [ISSUE #5837] Deprecate MessageStore#checkInDiskByConsumeOffset (#5840)
d5e6fb663 Fix bug that make static topic ITs unable to pass (#5645)
a68078fef [ISSUE #5484] Replace logging module with the shaded logback (#5540)
506b563f5 Revert "[ISSUE #5484] Replace Logging Module with Shaded Logback (#5524)" (#5537)
809ff6b3e [ISSUE #5484] Replace Logging Module with Shaded Logback (#5524)
ec5d3236f invert dependency between remoting and common module (#5503)
d663bcf6a [ISSUE #5292] [RIP-48] Support reset offset in server-side to improve the success rate (#5293)
cf6ed4d57 bugfix: compatible rocketmq-mqtt save offset (#5208)
cad0cfcec feature(broker & acl & client):[RIP-32]Support Slave Acting Master mode (#3978)

~~~

#### 2. bash

~~~
cd /testbed; cat broker/src/main/java/org/apache/rocketmq/broker/subscription/SubscriptionGroupManager.java; grep -rn "UPDATE_CONSUMER_OFFSET\|SUBSCRIPTION_GROUP_NOT_EXIST\|containsSubscriptionGroup" --include=*.java . | grep -v "^./docs"; grep -rn "commitOffset(" --include=*.java broker/src
~~~

**Result 2**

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
package org.apache.rocketmq.broker.subscription;

import com.google.common.collect.ImmutableMap;
import java.util.HashMap;
import java.util.Iterator;
import java.util.Map;
import java.util.Map.Entry;
import java.util.concurrent.ConcurrentHashMap;
import java.util.concurrent.ConcurrentMap;
import org.apache.commons.lang3.StringUtils;
import org.apache.rocketmq.broker.BrokerController;
import org.apache.rocketmq.broker.BrokerPathConfigHelper;
import org.apache.rocketmq.client.Validators;
import org.apache.rocketmq.common.ConfigManager;
import org.apache.rocketmq.common.MixAll;
import org.apache.rocketmq.common.SubscriptionGroupAttributes;
import org.apache.rocketmq.common.attribute.AttributeUtil;
import org.apache.rocketmq.common.constant.LoggerName;
import org.apache.rocketmq.common.topic.TopicValidator;
import org.apache.rocketmq.logging.org.slf4j.Logger;
import org.apache.rocketmq.logging.org.slf4j.LoggerFactory;
import org.apache.rocketmq.remoting.protocol.DataVersion;
import org.apache.rocketmq.remoting.protocol.RemotingSerializable;
import org.apache.rocketmq.remoting.protocol.subscription.SubscriptionGroupConfig;

public class SubscriptionGroupManager extends ConfigManager {
    protected static final Logger log = LoggerFactory.getLogger(LoggerName.BROKER_LOGGER_NAME);

    protected ConcurrentMap<String, SubscriptionGroupConfig> subscriptionGroupTable =
        new ConcurrentHashMap<>(1024);

    private ConcurrentMap<String, ConcurrentMap<String, Integer>> forbiddenTable =
        new ConcurrentHashMap<>(4);

    private final DataVersion dataVersion = new DataVersion();
    protected transient BrokerController brokerController;

    public SubscriptionGroupManager() {
        this.init();
    }

    public SubscriptionGroupManager(BrokerController brokerController) {
        this(brokerController, true);
    }

    public SubscriptionGroupManager(BrokerController brokerController, boolean init) {
        this.brokerController = brokerController;
        if (init) {
            init();
        }
    }

    protected void init() {
        {
            SubscriptionGroupConfig subscriptionGroupConfig = new SubscriptionGroupConfig();
            subscriptionGroupConfig.setGroupName(MixAll.TOOLS_CONSUMER_GROUP);
            putSubscriptionGroupConfig(subscriptionGroupConfig);
        }

        {
            SubscriptionGroupConfig subscriptionGroupConfig = new SubscriptionGroupConfig();
            subscriptionGroupConfig.setGroupName(MixAll.FILTERSRV_CONSUMER_GROUP);
            putSubscriptionGroupConfig(subscriptionGroupConfig);
        }

        {
            SubscriptionGroupConfig subscriptionGroupConfig = new SubscriptionGroupConfig();
            subscriptionGroupConfig.setGroupName(MixAll.SELF_TEST_CONSUMER_GROUP);
            putSubscriptionGroupConfig(subscriptionGroupConfig);
        }

        {
            SubscriptionGroupConfig subscriptionGroupConfig = new SubscriptionGroupConfig();
            subscriptionGroupConfig.setGroupName(MixAll.ONS_HTTP_PROXY_GROUP);
            subscriptionGroupConfig.setConsumeBroadcastEnable(true);
            putSubscriptionGroupConfig(subscriptionGroupConfig);
        }

        {
            SubscriptionGroupConfig subscriptionGroupConfig = new SubscriptionGroupConfig();
            subscriptionGroupConfig.setGroupName(MixAll.CID_ONSAPI_PULL_GROUP);
            subscriptionGroupConfig.setConsumeBroadcastEnable(true);
            putSubscriptionGroupConfig(subscriptionGroupConfig);
        }

        {
            SubscriptionGroupConfig subscriptionGroupConfig = new SubscriptionGroupConfig();
            subscriptionGroupConfig.setGroupName(MixAll.CID_ONSAPI_PERMISSION_GROUP);
            subscriptionGroupConfig.setConsumeBroadcastEnable(true);
            putSubscriptionGroupConfig(subscriptionGroupConfig);
        }

        {
            SubscriptionGroupConfig subscriptionGroupConfig = new SubscriptionGroupConfig();
            subscriptionGroupConfig.setGroupName(MixAll.CID_ONSAPI_OWNER_GROUP);
            subscriptionGroupConfig.setConsumeBroadcastEnable(true);
            putSubscriptionGroupConfig(subscriptionGroupConfig);
        }

        {
            SubscriptionGroupConfig subscriptionGroupConfig = new SubscriptionGroupConfig();
            subscriptionGroupConfig.setGroupName(MixAll.CID_SYS_RMQ_TRANS);
            subscriptionGroupConfig.setConsumeBroadcastEnable(true);
            putSubscriptionGroupConfig(subscriptionGroupConfig);
        }
    }

    protected SubscriptionGroupConfig putSubscriptionGroupConfig(SubscriptionGroupConfig subscriptionGroupConfig) {
        return this.subscriptionGroupTable.put(subscriptionGroupConfig.getGroupName(), subscriptionGroupConfig);
    }

    protected SubscriptionGroupConfig putSubscriptionGroupConfigIfAbsent(SubscriptionGroupConfig subscriptionGroupConfig) {
        return this.subscriptionGroupTable.putIfAbsent(subscriptionGroupConfig.getGroupName(), subscriptionGroupConfig);
    }

    protected SubscriptionGroupConfig getSubscriptionGroupConfig(String groupName) {
        return this.subscriptionGroupTable.get(groupName);
    }

    protected SubscriptionGroupConfig removeSubscription
...[13371 characters omitted]...
e.setCode(ResponseCode.SUBSCRIPTION_GROUP_NOT_EXIST);
./broker/src/main/java/org/apache/rocketmq/broker/processor/PopMessageProcessor.java:284:                requestHeader.getConsumerGroup(), FAQUrl.suggestTodo(FAQUrl.SUBSCRIPTION_GROUP_NOT_EXIST)));
./broker/src/main/java/org/apache/rocketmq/broker/processor/ConsumerManageProcessor.java:64:            case RequestCode.UPDATE_CONSUMER_OFFSET:
./broker/src/main/java/org/apache/rocketmq/broker/processor/ConsumerManageProcessor.java:133:            RpcRequest rpcRequest = new RpcRequest(RequestCode.UPDATE_CONSUMER_OFFSET, requestHeader, null);
./broker/src/main/java/org/apache/rocketmq/broker/processor/NotificationProcessor.java:112:            response.setCode(ResponseCode.SUBSCRIPTION_GROUP_NOT_EXIST);
./broker/src/main/java/org/apache/rocketmq/broker/processor/NotificationProcessor.java:113:            response.setRemark(String.format("subscription group [%s] does not exist, %s", requestHeader.getConsumerGroup(), FAQUrl.suggestTodo(FAQUrl.SUBSCRIPTION_GROUP_NOT_EXIST)));
./broker/src/main/java/org/apache/rocketmq/broker/processor/AdminBrokerProcessor.java:1929:        if (!brokerController.getSubscriptionGroupManager().containsSubscriptionGroup(group)) {
./broker/src/main/java/org/apache/rocketmq/broker/processor/AdminBrokerProcessor.java:1930:            response.setCode(ResponseCode.SUBSCRIPTION_GROUP_NOT_EXIST);
./broker/src/main/java/org/apache/rocketmq/broker/BrokerController.java:1158:        this.remotingServer.registerProcessor(RequestCode.UPDATE_CONSUMER_OFFSET, consumerManageProcessor, this.consumerManageExecutor);
./broker/src/main/java/org/apache/rocketmq/broker/BrokerController.java:1162:        this.fastRemotingServer.registerProcessor(RequestCode.UPDATE_CONSUMER_OFFSET, consumerManageProcessor, this.consumerManageExecutor);
./broker/src/test/java/org/apache/rocketmq/broker/processor/ConsumerManageProcessorTest.java:67:        RemotingCommand request = createConsumerManageCommand(RequestCode.UPDATE_CONSUMER_OFFSET);
./auth/src/main/java/org/apache/rocketmq/auth/authorization/builder/DefaultAuthorizationContextBuilder.java:264:                case RequestCode.UPDATE_CONSUMER_OFFSET:
./auth/src/test/java/org/apache/rocketmq/auth/authorization/builder/DefaultAuthorizationContextBuilderTest.java:443:        request = RemotingCommand.createRequestCommand(RequestCode.UPDATE_CONSUMER_OFFSET, updateConsumerOffsetRequestHeader);
./acl/src/main/java/org/apache/rocketmq/acl/plain/PlainAccessResource.java:169:                case RequestCode.UPDATE_CONSUMER_OFFSET:
./acl/src/test/java/org/apache/rocketmq/acl/plain/PlainAccessValidatorTest.java:395:        RemotingCommand remotingCommand = RemotingCommand.createRequestCommand(RequestCode.UPDATE_CONSUMER_OFFSET, updateConsumerOffsetRequestHeader);
./client/src/main/java/org/apache/rocketmq/client/impl/mqclient/MQClientAPIExt.java:394:            RemotingCommand request = RemotingCommand.createRequestCommand(RequestCode.UPDATE_CONSUMER_OFFSET, header);
./client/src/main/java/org/apache/rocketmq/client/impl/MQClientAPIImpl.java:1461:        RemotingCommand request = RemotingCommand.createRequestCommand(RequestCode.UPDATE_CONSUMER_OFFSET, requestHeader);
./client/src/main/java/org/apache/rocketmq/client/impl/MQClientAPIImpl.java:1483:        RemotingCommand request = RemotingCommand.createRequestCommand(RequestCode.UPDATE_CONSUMER_OFFSET, requestHeader);
broker/src/main/java/org/apache/rocketmq/broker/transaction/queue/TransactionalMessageBridge.java:107:        this.brokerController.getConsumerOffsetManager().commitOffset(
broker/src/main/java/org/apache/rocketmq/broker/offset/BroadcastOffsetManager.java:173:                this.brokerController.getConsumerOffsetManager().commitOffset("BroadcastOffset",
broker/src/main/java/org/apache/rocketmq/broker/offset/LmqConsumerOffsetManager.java:69:    public void commitOffset(final String clientHost, final String group, final String topic, final int queueId,
broker/src/main/java/org/apache/rocketmq/broker/offset/LmqConsumerOffsetManager.java:72:            super.commitOffset(clientHost, group, topic, queueId, offset);
broker/src/main/java/org/apache/rocketmq/broker/offset/RocksDBLmqConsumerOffsetManager.java:64:    public void commitOffset(final String clientHost, final String group, final String topic, final int queueId,
broker/src/main/java/org/apache/rocketmq/broker/offset/RocksDBLmqConsumerOffsetManager.java:67:            super.commitOffset(clientHost, group, topic, queueId, offset);
broker/src/main/java/org/apache/rocketmq/broker/offset/ConsumerOffsetManager.java:195:    public void commitOffset(final String clientHost, final String group, final String topic, final int queueId,
broker/src/main/java/org/apache/rocketmq/broker/offset/ConsumerOffsetManager.java:199:        this.commitOffset(clientHost, key, queueId, offset);
broker/src/main/java/org/apache/rocketmq/broker/offset/ConsumerOffsetManager.java:202:    private void commitOffset(final String clientHost, final String key, final int queueId, final long offset) {
broker/src/main/java/org/apache/rocketmq/broker/processor/AckMessageProcessor.java:302:                    this.brokerController.getConsumerOffsetManager().commitOffset(channel.remoteAddress().toString(),
broker/src/main/java/org/apache/rocketmq/broker/processor/PullMessageProcessor.java:773:            this.brokerController.getConsumerOffsetManager().commitOffset(clientAddress, requestHeader.getConsumerGroup(),
broker/src/main/java/org/apache/rocketmq/broker/processor/PopMessageProcessor.java:577:                    this.brokerController.getConsumerOffsetManager().commitOffset(channel.remoteAddress().toString(), requestHeader.getConsumerGroup(), topic,
broker/src/main/java/org/apache/rocketmq/broker/processor/PopMessageProcessor.java:610:                        this.brokerController.getConsumerOffsetManager().commitOffset(channel.remoteAddress().toString(),
broker/src/main/java/org/apache/rocketmq/broker/processor/PopMessageProcessor.java:627://                this.brokerController.getConsumerOffsetManager().commitOffset(channel.remoteAddress().toString(), requestHeader.getConsumerGroup(), topic,
broker/src/main/java/org/apache/rocketmq/broker/processor/PopMessageProcessor.java:723:                this.brokerController.getConsumerOffsetManager().commitOffset(
broker/src/main/java/org/apache/rocketmq/broker/processor/PopMessageProcessor.java:785:                .commitOffset("ResetPopOffset", group, topic, queueId, resetOffset);
broker/src/main/java/org/apache/rocketmq/broker/processor/PopReviveService.java:151:            this.brokerController.getConsumerOffsetManager().commitOffset("initPopRetryOffset", consumerGroup, topic,
broker/src/main/java/org/apache/rocketmq/broker/processor/PopReviveService.java:189:            this.brokerController.getConsumerOffsetManager().commitOffset(PopAckConstants.LOCAL_HOST, PopAckConstants.REVIVE_GROUP, reviveTopic, queueId, pullResult.getNextBeginOffset() - 1);
broker/src/main/java/org/apache/rocketmq/broker/processor/PopReviveService.java:506:            this.brokerController.getConsumerOffsetManager().commitOffset(PopAckConstants.LOCAL_HOST, PopAckConstants.REVIVE_GROUP, reviveTopic, queueId, newOffset);
broker/src/main/java/org/apache/rocketmq/broker/processor/PopReviveService.java:565:                        brokerController.getConsumerOffsetManager().commitOffset(PopAckConstants.LOCAL_HOST, PopAckConstants.REVIVE_GROUP, reviveTopic, queueId, oldCK.getReviveOffset());
broker/src/main/java/org/apache/rocketmq/broker/processor/ConsumerManageProcessor.java:197:        this.brokerController.getConsumerOffsetManager().commitOffset(
broker/src/main/java/org/apache/rocketmq/broker/processor/AdminBrokerProcessor.java:1482:            this.brokerController.getConsumerOffsetManager().commitOffset(clientHost, groupName, topic, queueId, offset);
broker/src/main/java/org/apache/rocketmq/broker/processor/PopBufferMergeService.java:147:                    if (commitOffset(pointWrapper)) {
broker/src/main/java/org/apache/rocketmq/broker/processor/PopBufferMergeService.java:373:    private boolean commitOffset(final PopCheckPointWrapper wrapper) {
broker/src/main/java/org/apache/rocketmq/broker/processor/PopBufferMergeService.java:394:            brokerController.getConsumerOffsetManager().commitOffset(getServiceName(),
broker/src/test/java/org/apache/rocketmq/broker/offset/BroadcastOffsetManagerTest.java:75:        }).when(consumerOffsetManager).commitOffset(anyString(), anyString(), anyString(), anyInt(), anyLong());
broker/src/test/java/org/apache/rocketmq/broker/offset/LmqConsumerOffsetManagerTest.java:65:        lmqConsumerOffsetManager.commitOffset("127.0.0.1", lmqGroupName, lmqTopicName, 0, 10L);
broker/src/test/java/org/apache/rocketmq/broker/offset/LmqConsumerOffsetManagerTest.java:83:        lmqConsumerOffsetManager.commitOffset("127.0.0.1", lmqGroupName, lmqTopicName, 0, 10L);
broker/src/test/java/org/apache/rocketmq/broker/offset/LmqConsumerOffsetManagerTest.java:89:        lmqConsumerOffsetManager.commitOffset("127.0.0.1", lmqGroupName, lmqTopicName, 0, 10L);
broker/src/test/java/org/apache/rocketmq/broker/offset/LmqConsumerOffsetManagerTest.java:90:        lmqConsumerOffsetManager.commitOffset("127.0.0.1","GID_test1", "MqttTest",0, 10L);
broker/src/test/java/org/apache/rocketmq/broker/processor/PopReviveServiceTest.java:133:        doNothing().when(consumerOffsetManager).commitOffset(anyString(), anyString(), anyString(), anyInt(), commitOffsetCaptor.capture());
broker/src/test/java/org/apache/rocketmq/broker/processor/PopReviveServiceTest.java:170:        doNothing().when(consumerOffsetManager).commitOffset(anyString(), anyString(), anyString(), anyInt(), commitOffsetCaptor.capture());
broker/src/test/java/org/apache/rocketmq/broker/processor/PopReviveServiceTest.java:201:        doNothing().when(consumerOffsetManager).commitOffset(anyString(), anyString(), anyString(), anyInt(), commitOffsetCaptor.capture());

~~~

#### 3. view

~~~
{
 "path": "broker/src/main/java/org/apache/rocketmq/broker/processor/ConsumerManageProcessor.java",
 "start": 112,
 "end": 235
}
~~~

**Result 3**

~~~
broker/src/main/java/org/apache/rocketmq/broker/processor/ConsumerManageProcessor.java, lines 112-235 of 349
112
113	    public RemotingCommand rewriteRequestForStaticTopic(final UpdateConsumerOffsetRequestHeader requestHeader,
114	        final TopicQueueMappingContext mappingContext) {
115	        try {
116	            if (mappingContext.getMappingDetail() == null) {
117	                return null;
118	            }
119	            TopicQueueMappingDetail mappingDetail = mappingContext.getMappingDetail();
120	            if (!mappingContext.isLeader()) {
121	                return buildErrorResponse(ResponseCode.NOT_LEADER_FOR_QUEUE, String.format("%s-%d does not exit in request process of current broker %s", requestHeader.getTopic(), requestHeader.getQueueId(), mappingDetail.getBname()));
122	            }
123	            Long globalOffset = requestHeader.getCommitOffset();
124	            LogicQueueMappingItem mappingItem = TopicQueueMappingUtils.findLogicQueueMappingItem(mappingContext.getMappingItemList(), globalOffset, true);
125	            requestHeader.setQueueId(mappingItem.getQueueId());
126	            requestHeader.setLo(false);
127	            requestHeader.setBrokerName(mappingItem.getBname());
128	            requestHeader.setCommitOffset(mappingItem.computePhysicalQueueOffset(globalOffset));
129	            //leader, let it go, do not need to rewrite the response
130	            if (mappingDetail.getBname().equals(mappingItem.getBname())) {
131	                return null;
132	            }
133	            RpcRequest rpcRequest = new RpcRequest(RequestCode.UPDATE_CONSUMER_OFFSET, requestHeader, null);
134	            RpcResponse rpcResponse = this.brokerController.getBrokerOuterAPI().getRpcClient().invoke(rpcRequest, this.brokerController.getBrokerConfig().getForwardTimeout()).get();
135	            if (rpcResponse.getException() != null) {
136	                throw rpcResponse.getException();
137	            }
138	            return RpcClientUtils.createCommandForRpcResponse(rpcResponse);
139	        } catch (Throwable t) {
140	            return buildErrorResponse(ResponseCode.SYSTEM_ERROR, t.getMessage());
141	        }
142	    }
143
144	    private RemotingCommand updateConsumerOffset(ChannelHandlerContext ctx, RemotingCommand request)
145	        throws RemotingCommandException {
146
147	        final RemotingCommand response =
148	            RemotingCommand.createResponseCommand(UpdateConsumerOffsetResponseHeader.class);
149
150	        final UpdateConsumerOffsetRequestHeader requestHeader =
151	            (UpdateConsumerOffsetRequestHeader)
152	                request.decodeCommandCustomHeader(UpdateConsumerOffsetRequestHeader.class);
153
154	        TopicQueueMappingContext mappingContext =
155	            this.brokerController.getTopicQueueMappingManager().buildTopicQueueMappingContext(requestHeader);
156
157	        RemotingCommand rewriteResult = rewriteRequestForStaticTopic(requestHeader, mappingContext);
158	        if (rewriteResult != null) {
159	            return rewriteResult;
160	        }
161
162	        String topic = requestHeader.getTopic();
163	        String group = requestHeader.getConsumerGroup();
164	        Integer queueId = requestHeader.getQueueId();
165	        Long offset = requestHeader.getCommitOffset();
166
167	        if (!this.brokerController.getTopicConfigManager().containsTopic(requestHeader.getTopic())) {
168	            response.setCode(ResponseCode.TOPIC_NOT_EXIST);
169	            response.setRemark("Topic " + topic + " not exist!");
170	            return response;
171	        }
172
173	        if (queueId == null) {
174	            response.setCode(ResponseCode.SYSTEM_ERROR);
175	            response.setRemark("QueueId is null, topic is " + topic);
176	            return response;
177	        }
178
179	        if (offset == null) {
180	            response.setCode(ResponseCode.SYSTEM_ERROR);
181	            response.setRemark("Offset is null, topic is " + topic);
182	            return response;
183	        }
184
185	        ConsumerOffsetManager consumerOffsetManager = brokerController.getConsumerOffsetManager();
186	        if (this.brokerController.getBrokerConfig().isUseServerSideResetOffset()) {
187	            // Note, ignoring this update offset request
188	            if (consumerOffsetManager.hasOffsetReset(topic, group, queueId)) {
189	                response.setCode(ResponseCode.SUCCESS);
190	                response.setRemark("Offset has been previously reset");
191	                LOGGER.info("Update consumer offset is rejected because of previous offset-reset. Group={}, " +
192	                    "Topic={}, QueueId={}, Offset={}", group, topic, queueId, offset);
193	                return response;
194	            }
195	        }
196
197	        this.brokerController.getConsumerOffsetManager().commitOffset(
198	            RemotingHelper.parseChannelRemoteAddr(ctx.channel()), group, topic, queueId, offset);
199	        response.setCode(ResponseCode.SUCCESS);
200	        response.setRemark(null);
201	        return response;
202	    }
203
204	    public RemotingCommand rewriteRequestForStaticTopic(QueryConsumerOffsetRequestHeader requestHeader,
205	        TopicQueueMappingContext mappingContext) {
206	        try {
207	            if (mappingContext.getMappingDetail() == null) {
208	                return null;
209	            }
210	            TopicQueueMappingDetail mappingDetail = mappingContext.getMappingDetail();
211	            if (!mappingContext.isLeader()) {
212	                return buildErrorResponse(ResponseCode.NOT_LEADER_FOR_QUEUE, String.format("%s-%d does not exit in request process of current broker %s", requestHeader.getTopic(), requestHeader.getQueueId(), mappingDetail.getBname()));
213	            }
214	            List<LogicQueueMappingItem> mappingItemList = mappingContext.getMappingItemList();
215	            if (mappingItemList.size() == 1
216	                && mappingItemList.get(0).getLogicOffset() == 0) {
217	                //as physical, just let it go
218	                mappingContext.setCurrentItem(mappingItemList.get(0));
219	                requestHeader.setQueueId(mappingContext.getLeaderItem().getQueueId());
220	                return null;
221	            }
222	            //double read check
223	            List<LogicQueueMappingItem> itemList = mappingContext.getMappingItemList();
224	            //by default, it is -1
225	            long offset = -1;
226	            //double read, first from leader, then from second leader
227	            for (int i = itemList.size() - 1; i >= 0; i--) {
228	                LogicQueueMappingItem mappingItem = itemList.get(i);
229	                mappingContext.setCurrentItem(mappingItem);
230	                if (mappingItem.getBname().equals(mappingDetail.getBname())) {
231	                    offset = this.brokerController.getConsumerOffsetManager().queryOffset(requestHeader.getConsumerGroup(), requestHeader.getTopic(), mappingItem.getQueueId());
232	                    if (offset >= 0) {
233	                        break;
234	                    } else {
235	                        //not found
~~~

#### 4. bash

~~~
cd /testbed; sed -n 118,420p broker/src/main/java/org/apache/rocketmq/broker/subscription/SubscriptionGroupManager.java; cat broker/src/main/java/org/apache/rocketmq/broker/subscription/*Lmq*.java | grep -v '^ \*\|^import'
~~~

**Result 4**

~~~
exit code 0, 0.2s
            subscriptionGroupConfig.setGroupName(MixAll.CID_SYS_RMQ_TRANS);
            subscriptionGroupConfig.setConsumeBroadcastEnable(true);
            putSubscriptionGroupConfig(subscriptionGroupConfig);
        }
    }

    protected SubscriptionGroupConfig putSubscriptionGroupConfig(SubscriptionGroupConfig subscriptionGroupConfig) {
        return this.subscriptionGroupTable.put(subscriptionGroupConfig.getGroupName(), subscriptionGroupConfig);
    }

    protected SubscriptionGroupConfig putSubscriptionGroupConfigIfAbsent(SubscriptionGroupConfig subscriptionGroupConfig) {
        return this.subscriptionGroupTable.putIfAbsent(subscriptionGroupConfig.getGroupName(), subscriptionGroupConfig);
    }

    protected SubscriptionGroupConfig getSubscriptionGroupConfig(String groupName) {
        return this.subscriptionGroupTable.get(groupName);
    }

    protected SubscriptionGroupConfig removeSubscriptionGroupConfig(String groupName) {
        return this.subscriptionGroupTable.remove(groupName);
    }

    public void updateSubscriptionGroupConfig(final SubscriptionGroupConfig config) {
        Map<String, String> newAttributes = request(config);
        Map<String, String> currentAttributes = current(config.getGroupName());

        Map<String, String> finalAttributes = AttributeUtil.alterCurrentAttributes(
            this.subscriptionGroupTable.get(config.getGroupName()) == null,
            SubscriptionGroupAttributes.ALL,
            ImmutableMap.copyOf(currentAttributes),
            ImmutableMap.copyOf(newAttributes));

        config.setAttributes(finalAttributes);

        SubscriptionGroupConfig old = putSubscriptionGroupConfig(config);
        if (old != null) {
            log.info("update subscription group config, old: {} new: {}", old, config);
        } else {
            log.info("create new subscription group, {}", config);
        }

        long stateMachineVersion = brokerController.getMessageStore() != null ? brokerController.getMessageStore().getStateMachineVersion() : 0;
        dataVersion.nextVersion(stateMachineVersion);

        this.persist();
    }

    public void updateForbidden(String group, String topic, int forbiddenIndex, boolean setOrClear) {
        if (setOrClear) {
            setForbidden(group, topic, forbiddenIndex);
        } else {
            clearForbidden(group, topic, forbiddenIndex);
        }
    }

    /**
     * set the bit value to 1 at the specific index (from 0)
     *
     * @param group
     * @param topic
     * @param forbiddenIndex from 0
     */
    public void setForbidden(String group, String topic, int forbiddenIndex) {
        int topicForbidden = getForbidden(group, topic);
        topicForbidden |= 1 << forbiddenIndex;
        updateForbiddenValue(group, topic, topicForbidden);
    }

    /**
     * clear the bit value to 0 at the specific index (from 0)
     *
     * @param group
     * @param topic
     * @param forbiddenIndex from 0
     */
    public void clearForbidden(String group, String topic, int forbiddenIndex) {
        int topicForbidden = getForbidden(group, topic);
        topicForbidden &= ~(1 << forbiddenIndex);
        updateForbiddenValue(group, topic, topicForbidden);
    }

    public boolean getForbidden(String group, String topic, int forbiddenIndex) {
        int topicForbidden = getForbidden(group, topic);
        int bitForbidden = 1 << forbiddenIndex;
        return (topicForbidden & bitForbidden) == bitForbidden;
    }

    public int getForbidden(String group, String topic) {
        ConcurrentMap<String, Integer> topicForbiddens = this.forbiddenTable.get(group);
        if (topicForbiddens == null) {
            return 0;
        }
        Integer topicForbidden = topicForbiddens.get(topic);
        if (topicForbidden == null || topicForbidden < 0) {
            topicForbidden = 0;
        }
        return topicForbidden;
    }

    private void updateForbiddenValue(String group, String topic, Integer forbidden) {
        if (forbidden == null || forbidden <= 0) {
            this.forbiddenTable.remove(group);
            log.info("clear group forbidden, {}@{} ", group, topic);
            return;
        }

        ConcurrentMap<String, Integer> topicsPermMap = this.forbiddenTable.get(group);
        if (topicsPermMap == null) {
            this.forbiddenTable.putIfAbsent(group, new ConcurrentHashMap<>());
            topicsPermMap = this.forbiddenTable.get(group);
        }
        Integer old = topicsPermMap.put(topic, forbidden);
        if (old != null) {
            log.info("set group forbidden, {}@{} old: {} new: {}", group, topic, old, forbidden);
        } else {
            log.info("set group forbidden, {}@{} old: {} new: {}", group, topic, 0, forbidden);
        }

        long stateMachineVersion = brokerController.getMessageStore() != null ? brokerController.getMessageStore().getStateMachineVersion() : 0;
        dataVersion.nextVersion(stateMachineVersion);

        this.persist();
    }

    public void disableConsume(final String groupName) {
        SubscriptionGroupConfig old = getSubscriptionGroupConfig(groupName);
        if (old != null) {
            old.setConsumeEnable(false);
            long stateMachineVersion = brokerController.getMessageStore() != null ? brokerController.getMessageStore().getStateMachineVersion() : 0;
            dataVersion.nextVersion(stateMachineVersion);
        }
    }

    public SubscriptionGroupConfig findSubscriptionGroupConfig(final String group) {
        SubscriptionGroupConfig subscriptionGroupConfig = getSubscriptionGroupConfig(group);
        if (null == subscriptionGroupConfig) {
            if (brokerController.getBrokerConfig().isAutoCreateSubscriptionGroup() || MixAll.isSysConsumerGroup(group)) {
                if (group.length() > Validators.CHARACTER_MAX_LENGTH || TopicValidator.isTopicOrGroupIllegal(group)) {
                    return null;
                }
                subscriptionGroupConfig = new SubscriptionGroupConfig();
                subscriptionGroupConfig.setGroupName(group);
                SubscriptionGroupConfig preConfig = putSubscriptionGroupConfigIfAbsent(subscriptionGroupConfig);
                if (null == preConfig) {
                    log.info("auto create a subscription group, {}", subscriptionGroupConfig.toString());
                }
                long stateMachineVersion = brokerController.getMessageStore() != null ? brokerController.getMessageStore().getStateMachineVersion() : 0;
                dataVersion.nextVersion(stateMachineVersion);
                this.persist();
            }
        }

        return subscriptionGroupConfig;
    }

    @Override
    public String encode() {
        return this.encode(false);
    }

    @Override
    public String configFilePath() {
        return BrokerPathConfigHelper.getSubscriptionGroupPath(this.brokerController.getMessageStoreConfig()
            .getStorePathRootDir());
    }

    @Override
    public void decode(String jsonString) {
        if (jsonString != null) {
            SubscriptionGroupManager obj = RemotingSerializable.fromJson(jsonString, SubscriptionGroupManager.class);
            if (obj != null) {
                this.subscriptionGroupTable.putAll(obj.subscriptionGroupTable);
                if (obj.forbiddenTable != null) {
                    this.forbiddenTable.putAll(obj.forbiddenTable);
                }
                this.dataVersion.assignNewOne(obj.dataVersion);
                this.printLoadDataWhenFirstBoot(obj);
            }
        }
    }

    @Override
    public String encode(final boolean prettyFormat) {
        return RemotingSerializable.toJson(this, prettyFormat);
    }

    private void printLoadDataWhenFirstBoot(final SubscriptionGroupManager sgm) {
        Iterator<Entry<String, SubscriptionGroupConfig>> it = sgm.getSubscriptionGroupTable().entrySet().iterator();
        while (it.hasNext()) {
            Entry<String, SubscriptionGroupConfig> next = it.next();
            log.info("load exist subscription group, {}", next.getValue().toString());
        }
    }

    public ConcurrentMap<String, SubscriptionGroupConfig> getSubscriptionGroupTable() {
        return subscriptionGroupTable;
    }

    public ConcurrentMap<String, ConcurrentMap<String, Integer>> getForbiddenTable() {
        return forbiddenTable;
    }

    public void setForbiddenTable(
        ConcurrentMap<String, ConcurrentMap<String, Integer>> forbiddenTable) {
        this.forbiddenTable = forbiddenTable;
    }

    public DataVersion getDataVersion() {
        return dataVersion;
    }

    public void deleteSubscriptionGroupConfig(final String groupName) {
        SubscriptionGroupConfig old = removeSubscriptionGroupConfig(groupName);
        this.forbiddenTable.remove(groupName);
        if (old != null) {
            log.info("delete subscription group OK, subscription group:{}", old);
            long stateMachineVersion = brokerController.getMessageStore() != null ? brokerController.getMessageStore().getStateMachineVersion() : 0;
            dataVersion.nextVersion(stateMachineVersion);
            this.persist();
        } else {
            log.warn("delete subscription group failed, subscription groupName: {} not exist", groupName);
        }
    }


    public void setSubscriptionGroupTable(ConcurrentMap<String, SubscriptionGroupConfig> subscriptionGroupTable) {
        this.subscriptionGroupTable = subscriptionGroupTable;
    }

    public boolean containsSubscriptionGroup(String group) {
        if (StringUtils.isBlank(group)) {
            return false;
        }

        return subscriptionGroupTable.containsKey(group);
    }

    private Map<String, String> request(SubscriptionGroupConfig subscriptionGroupConfig) {
        return subscriptionGroupConfig.getAttributes() == null ? new HashMap<>() : subscriptionGroupConfig.getAttributes();
    }

    private Map<String, String> current(String groupName) {
        SubscriptionGroupConfig subscriptionGroupConfig = this.subscriptionGroupTable.get(groupName);
        if (subscriptionGroupConfig == null) {
            return new HashMap<>();
        } else {
            Map<String, String> attributes = subscriptionGroupConfig.getAttributes();
            if (attributes == null) {
                return new HashMap<>();
            } else {
                return attributes;
            }
        }
    }
}
/*
package org.apache.rocketmq.broker.subscription;


public class LmqSubscriptionGroupManager extends SubscriptionGroupManager {

    public LmqSubscriptionGroupManager(BrokerController brokerController) {
        super(brokerController);
    }

    @Override
    public SubscriptionGroupConfig findSubscriptionGroupConfig(final String group) {
        if (MixAll.isLmq(group)) {
            SubscriptionGroupConfig subscriptionGroupConfig = new SubscriptionGroupConfig();
            subscriptionGroupConfig.setGroupName(group);
            return subscriptionGroupConfig;
        }
        return super.findSubscriptionGroupConfig(group);
    }

    @Override
    public void updateSubscriptionGroupConfig(final SubscriptionGroupConfig config) {
        if (config == null || MixAll.isLmq(config.getGroupName())) {
            return;
        }
        super.updateSubscriptionGroupConfig(config);
    }
}
/*
package org.apache.rocketmq.broker.subscription;


public class RocksDBLmqSubscriptionGroupManager extends RocksDBSubscriptionGroupManager {

    public RocksDBLmqSubscriptionGroupManager(BrokerController brokerController) {
        super(brokerController);
    }

    @Override
    public SubscriptionGroupConfig findSubscriptionGroupConfig(final String group) {
        if (MixAll.isLmq(group)) {
            SubscriptionGroupConfig subscriptionGroupConfig = new SubscriptionGroupConfig();
            subscriptionGroupConfig.setGroupName(group);
            return subscriptionGroupConfig;
        }
        return super.findSubscriptionGroupConfig(group);
    }

    @Override
    public void updateSubscriptionGroupConfig(final SubscriptionGroupConfig config) {
        if (config == null || MixAll.isLmq(config.getGroupName())) {
            return;
        }
        super.updateSubscriptionGroupConfig(config);
    }
}

~~~

#### 5. bash

~~~
cd /testbed; grep -rln "containsSubscriptionGroup\|SUBSCRIPTION_GROUP_NOT_EXIST" --include=*.java .; sed -n 1900,1950p broker/src/main/java/org/apache/rocketmq/broker/processor/AdminBrokerProcessor.java; sed -n 1450,1490p broker/src/main/java/org/apache/rocketmq/broker/processor/AdminBrokerProcessor.java; grep -n "deleteSubscriptionGroup" -A35 broker/src/main/java/org/apache/rocketmq/broker/processor/AdminBrokerProcessor.java | tail -40; sed -n 740,790p broker/src/main/java/org/apache/rocketmq/broker/processor/PullMessageProcessor.java
~~~

**Result 5**

~~~
exit code 0, 0.4s
./proxy/src/main/java/org/apache/rocketmq/proxy/grpc/v2/common/ResponseBuilder.java
./remoting/src/main/java/org/apache/rocketmq/remoting/protocol/ResponseCode.java
./common/src/main/java/org/apache/rocketmq/common/help/FAQUrl.java
./broker/src/main/java/org/apache/rocketmq/broker/subscription/SubscriptionGroupManager.java
./broker/src/main/java/org/apache/rocketmq/broker/processor/SendMessageProcessor.java
./broker/src/main/java/org/apache/rocketmq/broker/processor/PeekMessageProcessor.java
./broker/src/main/java/org/apache/rocketmq/broker/processor/AbstractSendMessageProcessor.java
./broker/src/main/java/org/apache/rocketmq/broker/processor/PollingInfoProcessor.java
./broker/src/main/java/org/apache/rocketmq/broker/processor/PullMessageProcessor.java
./broker/src/main/java/org/apache/rocketmq/broker/processor/PopMessageProcessor.java
./broker/src/main/java/org/apache/rocketmq/broker/processor/NotificationProcessor.java
./broker/src/main/java/org/apache/rocketmq/broker/processor/AdminBrokerProcessor.java
     * @param topic     Required, not null.
     * @param group     Required, not null.
     * @param queueId   if target queue ID is negative, all message queues will be reset; otherwise, only the target queue
     *                  would get reset.
     * @param timestamp if timestamp is negative, offset would be reset to broker offset at the time being; otherwise,
     *                  binary search is performed to locate target offset.
     * @param offset    Target offset to reset to if target queue ID is properly provided.
     * @return Affected queues and their new offset
     */
    private RemotingCommand resetOffsetInner(String topic, String group, int queueId, long timestamp, Long offset) {
        RemotingCommand response = RemotingCommand.createResponseCommand(ResponseCode.SUCCESS, null);

        if (BrokerRole.SLAVE == brokerController.getMessageStoreConfig().getBrokerRole()) {
            response.setCode(ResponseCode.SYSTEM_ERROR);
            response.setRemark("Can not reset offset in slave broker");
            return response;
        }

        Map<Integer, Long> queueOffsetMap = new HashMap<>();

        // Reset offset for all queues belonging to the specified topic
        TopicConfig topicConfig = brokerController.getTopicConfigManager().getTopicConfigTable().get(topic);
        if (null == topicConfig) {
            response.setCode(ResponseCode.TOPIC_NOT_EXIST);
            response.setRemark("Topic " + topic + " does not exist");
            LOGGER.warn("Reset offset failed, topic does not exist. topic={}, group={}", topic, group);
            return response;
        }

        if (!brokerController.getSubscriptionGroupManager().containsSubscriptionGroup(group)) {
            response.setCode(ResponseCode.SUBSCRIPTION_GROUP_NOT_EXIST);
            response.setRemark("Group " + group + " does not exist");
            LOGGER.warn("Reset offset failed, group does not exist. topic={}, group={}", topic, group);
            return response;
        }

        if (queueId >= 0) {
            if (null != offset && -1 != offset) {
                long min = brokerController.getMessageStore().getMinOffsetInQueue(topic, queueId);
                long max = brokerController.getMessageStore().getMaxOffsetInQueue(topic, queueId);
                if (min >= 0 && offset < min || offset > max + 1) {
                    response.setCode(ResponseCode.SYSTEM_ERROR);
                    response.setRemark(
                        String.format("Target offset %d not in consume queue range [%d-%d]", offset, min, max));
                    return response;
                }
            } else {
                offset = searchOffsetByTimestamp(topic, queueId, timestamp);
            }
            queueOffsetMap.put(queueId, offset);
        } else {

    private RemotingCommand updateAndCreateSubscriptionGroup(ChannelHandlerContext ctx, RemotingCommand request)
        throws RemotingCommandException {
        final RemotingCommand response = RemotingCommand.createResponseCommand(null);

        LOGGER.info("AdminBrokerProcessor#updateAndCreateSubscriptionGroup called by {}",
            RemotingHelper.parseChannelRemoteAddr(ctx.channel()));

        SubscriptionGroupConfig config = RemotingSerializable.decode(request.getBody(), SubscriptionGroupConfig.class);
        if (config != null) {
            this.brokerController.getSubscriptionGroupManager().updateSubscriptionGroupConfig(config);
        }

        response.setCode(ResponseCode.SUCCESS);
        response.setRemark(null);
        return response;
    }

    private void initConsumerOffset(String clientHost, String groupName, int mode, TopicConfig topicConfig) {
        String topic = topicConfig.getTopicName();
        for (int queueId = 0; queueId < topicConfig.getReadQueueNums(); queueId++) {
            if (this.brokerController.getConsumerOffsetManager().queryOffset(groupName, topic, queueId) > -1) {
                continue;
            }
            long offset = 0;
            if (this.brokerController.getMessageStore().getConsumeQueue(topic, queueId) != null) {
                if (ConsumeInitMode.MAX == mode) {
                    offset = this.brokerController.getMessageStore().getMaxOffsetInQueue(topic, queueId);
                } else if (ConsumeInitMode.MIN == mode) {
                    offset = this.brokerController.getMessageStore().getMinOffsetInQueue(topic, queueId);
                }
            }
            this.brokerController.getConsumerOffsetManager().commitOffset(clientHost, groupName, topic, queueId, offset);
            LOGGER.info("AdminBrokerProcessor#initConsumerOffset: consumerGroup={}, topic={}, queueId={}, offset={}",
                groupName, topic, queueId, offset);
        }
    }

    private RemotingCommand getAllSubscriptionGroup(ChannelHandlerContext ctx,
        RemotingCommand request) throws RemotingCommandException {
        final RemotingCommand response = RemotingCommand.createResponseCommand(null);
1520-
1521:        LOGGER.info("AdminBrokerProcessor#deleteSubscriptionGroup, caller={}",
1522-            RemotingHelper.parseChannelRemoteAddr(ctx.channel()));
1523-
1524:        this.brokerController.getSubscriptionGroupManager().deleteSubscriptionGroupConfig(requestHeader.getGroupName());
1525-
1526-        if (requestHeader.isCleanOffset()) {
1527-            this.brokerController.getConsumerOffsetManager().removeOffset(requestHeader.getGroupName());
1528-            this.brokerController.getPopInflightMessageCounter().clearInFlightMessageNumByGroupName(requestHeader.getGroupName());
1529-        }
1530-
1531-        if (this.brokerController.getBrokerConfig().isAutoDeleteUnusedStats()) {
1532-            this.brokerController.getBrokerStatsManager().onGroupDeleted(requestHeader.getGroupName());
1533-        }
1534-        response.setCode(ResponseCode.SUCCESS);
1535-        response.setRemark(null);
1536-        return response;
1537-    }
1538-
1539-    private RemotingCommand getTopicStatsInfo(ChannelHandlerContext ctx,
1540-        RemotingCommand request) throws RemotingCommandException {
1541-        final RemotingCommand response = RemotingCommand.createResponseCommand(null);
1542-        final GetTopicStatsInfoRequestHeader requestHeader =
1543-            (GetTopicStatsInfoRequestHeader) request.decodeCommandCustomHeader(GetTopicStatsInfoRequestHeader.class);
1544-
1545-        final String topic = requestHeader.getTopic();
1546-        TopicConfig topicConfig = this.brokerController.getTopicConfigManager().selectTopicConfig(topic);
1547-        if (null == topicConfig) {
1548-            response.setCode(ResponseCode.TOPIC_NOT_EXIST);
1549-            response.setRemark("topic[" + topic + "] not exist");
1550-            return response;
1551-        }
1552-
1553-        TopicStatsTable topicStatsTable = new TopicStatsTable();
1554-
1555-        int maxQueueNums = Math.max(topicConfig.getWriteQueueNums(), topicConfig.getReadQueueNums());
1556-        for (int i = 0; i < maxQueueNums; i++) {
1557-            MessageQueue mq = new MessageQueue();
1558-            mq.setTopic(topic);
1559-            mq.setBrokerName(this.brokerController.getBrokerConfig().getBrokerName());
                case ResponseCode.PULL_OFFSET_MOVED:
                    context.setCommercialRcvStats(BrokerStatsManager.StatsType.RCV_EPOLLS);
                    context.setCommercialRcvTimes(1);
                    context.setCommercialOwner(owner);

                    context.setRcvStat(BrokerStatsManager.StatsType.RCV_EPOLLS);
                    context.setRcvMsgNum(0);
                    context.setRcvMsgSize(0);
                    context.setCommercialRcvMsgNum(0);
                    break;
                default:
                    assert false;
                    break;
            }

            for (ConsumeMessageHook hook : this.consumeMessageHookList) {
                try {
                    hook.consumeMessageBefore(context);
                } catch (Throwable ignored) {
                }
            }
        }
    }

    protected void tryCommitOffset(boolean brokerAllowSuspend, PullMessageRequestHeader requestHeader,
        long nextOffset, String clientAddress) {
        this.brokerController.getConsumerOffsetManager().commitPullOffset(clientAddress,
            requestHeader.getConsumerGroup(), requestHeader.getTopic(), requestHeader.getQueueId(), nextOffset);

        boolean storeOffsetEnable = brokerAllowSuspend;
        final boolean hasCommitOffsetFlag = PullSysFlag.hasCommitOffsetFlag(requestHeader.getSysFlag());
        storeOffsetEnable = storeOffsetEnable && hasCommitOffsetFlag;
        if (storeOffsetEnable) {
            this.brokerController.getConsumerOffsetManager().commitOffset(clientAddress, requestHeader.getConsumerGroup(),
                requestHeader.getTopic(), requestHeader.getQueueId(), requestHeader.getCommitOffset());
        }
    }

    public void executeRequestWhenWakeup(final Channel channel, final RemotingCommand request) {
        Runnable run = () -> {
            try {
                boolean brokerAllowFlowCtrSuspend = !(request.getExtFields() != null && request.getExtFields().containsKey(ColdDataPullRequestHoldService.NO_SUSPEND_KEY));
                final RemotingCommand response = PullMessageProcessor.this.processRequest(channel, request, false, brokerAllowFlowCtrSuspend);

                if (response != null) {
                    response.setOpaque(request.getOpaque());
                    response.markResponseType();
                    try {
                        NettyRemotingAbstract.writeResponse(channel, request, response, future -> {
                            if (!future.isSuccess()) {
                                LOGGER.error("processRequestWrapper response to {} failed", channel.remoteAddress(), future.cause());

~~~

#### 6. bash

~~~
cd /testbed; sed -n 1450,1500p client/src/main/java/org/apache/rocketmq/client/impl/MQClientAPIImpl.java; sed -n 385,420p client/src/main/java/org/apache/rocketmq/client/impl/mqclient/MQClientAPIExt.java; grep -rn "updateConsumerOffset\|UpdateConsumerOffset" --include=*.java . | grep -v import | cut -c1-230; git log --oneline -S"containsSubscriptionGroup" | cat
~~~

**Result 6**

~~~
exit code 0, 1.5s
                break;
        }

        throw new MQBrokerException(response.getCode(), response.getRemark(), addr);
    }

    public void updateConsumerOffset(
        final String addr,
        final UpdateConsumerOffsetRequestHeader requestHeader,
        final long timeoutMillis
    ) throws RemotingException, MQBrokerException, InterruptedException {
        RemotingCommand request = RemotingCommand.createRequestCommand(RequestCode.UPDATE_CONSUMER_OFFSET, requestHeader);

        RemotingCommand response = this.remotingClient.invokeSync(MixAll.brokerVIPChannel(this.clientConfig.isVipChannelEnabled(), addr),
            request, timeoutMillis);
        assert response != null;
        switch (response.getCode()) {
            case ResponseCode.SUCCESS: {
                return;
            }
            default:
                break;
        }

        throw new MQBrokerException(response.getCode(), response.getRemark(), addr);
    }

    public void updateConsumerOffsetOneway(
        final String addr,
        final UpdateConsumerOffsetRequestHeader requestHeader,
        final long timeoutMillis
    ) throws RemotingConnectException, RemotingTooMuchRequestException, RemotingTimeoutException, RemotingSendRequestException,
        InterruptedException {
        RemotingCommand request = RemotingCommand.createRequestCommand(RequestCode.UPDATE_CONSUMER_OFFSET, requestHeader);

        this.remotingClient.invokeOneway(MixAll.brokerVIPChannel(this.clientConfig.isVipChannelEnabled(), addr), request, timeoutMillis);
    }

    public int sendHeartbeat(
        final String addr,
        final HeartbeatData heartbeatData,
        final long timeoutMillis
    ) throws RemotingException, MQBrokerException, InterruptedException {
        RemotingCommand request = RemotingCommand.createRequestCommand(RequestCode.HEART_BEAT, new HeartbeatRequestHeader());
        request.setLanguage(clientConfig.getLanguage());
        request.setBody(heartbeatData.encode());
        RemotingCommand response = this.remotingClient.invokeSync(addr, request, timeoutMillis);
        assert response != null;
        switch (response.getCode()) {
            case ResponseCode.SUCCESS: {
                return response.getVersion();
    }

    public CompletableFuture<Void> updateConsumerOffsetOneWay(
        String brokerAddr,
        UpdateConsumerOffsetRequestHeader header,
        long timeoutMillis
    ) {
        CompletableFuture<Void> future = new CompletableFuture<>();
        try {
            RemotingCommand request = RemotingCommand.createRequestCommand(RequestCode.UPDATE_CONSUMER_OFFSET, header);
            this.getRemotingClient().invokeOneway(brokerAddr, request, timeoutMillis);
            future.complete(null);
        } catch (Throwable t) {
            future.completeExceptionally(t);
        }
        return future;
    }

    public CompletableFuture<List<String>> getConsumerListByGroupAsync(
        String brokerAddr,
        GetConsumerListByGroupRequestHeader requestHeader,
        long timeoutMillis
    ) {
        RemotingCommand request = RemotingCommand.createRequestCommand(RequestCode.GET_CONSUMER_LIST_BY_GROUP, requestHeader);

        CompletableFuture<List<String>> future = new CompletableFuture<>();
        try {
            this.getRemotingClient().invokeAsync(brokerAddr, request, timeoutMillis, new InvokeCallback() {
                @Override
                public void operationComplete(ResponseFuture responseFuture) {

                }

                @Override
                public void operationSucceed(RemotingCommand response) {
                    switch (response.getCode()) {
./proxy/src/main/java/org/apache/rocketmq/proxy/processor/MessagingProcessor.java:212:    CompletableFuture<Void> updateConsumerOffset(
./proxy/src/main/java/org/apache/rocketmq/proxy/processor/ConsumerProcessor.java:379:    public CompletableFuture<Void> updateConsumerOffset(ProxyContext ctx, MessageQueue messageQueue,
./proxy/src/main/java/org/apache/rocketmq/proxy/processor/ConsumerProcessor.java:385:            UpdateConsumerOffsetRequestHeader requestHeader = new UpdateConsumerOffsetRequestHeader();
./proxy/src/main/java/org/apache/rocketmq/proxy/processor/ConsumerProcessor.java:390:            future = serviceManager.getMessageService().updateConsumerOffset(ctx, addressableMessageQueue, requestHeader, timeoutMillis);
./proxy/src/main/java/org/apache/rocketmq/proxy/processor/DefaultMessagingProcessor.java:223:    public CompletableFuture<Void> updateConsumerOffset(ProxyContext ctx, MessageQueue messageQueue,
./proxy/src/main/java/org/apache/rocketmq/proxy/processor/DefaultMessagingProcessor.java:225:        return this.consumerProcessor.updateConsumerOffset(ctx, messageQueue, consumerGroup, commitOffset, timeoutMillis);
./proxy/src/main/java/org/apache/rocketmq/proxy/service/message/LocalMessageService.java:437:    public CompletableFuture<Void> updateConsumerOffset(ProxyContext ctx, AddressableMessageQueue messageQueue,
./proxy/src/main/java/org/apache/rocketmq/proxy/service/message/LocalMessageService.java:438:        UpdateConsumerOffsetRequestHeader requestHeader, long timeoutMillis) {
./proxy/src/main/java/org/apache/rocketmq/proxy/service/message/LocalMessageService.java:439:        throw new NotImplementedException("updateConsumerOffset is not implemented in LocalMessageService");
./proxy/src/main/java/org/apache/rocketmq/proxy/service/message/ClusterMessageService.java:175:    public CompletableFuture<Void> updateConsumerOffset(ProxyContext ctx, AddressableMessageQueue messageQueue,
./proxy/src/main/java/org/apache/rocketmq/proxy/service/message/ClusterMessageService.java:176:        UpdateConsumerOffsetRequestHeader requestHeader, long timeoutMillis) {
./proxy/src/main/java/org/apache/rocketmq/proxy/service/message/ClusterMessageService.java:177:        return this.mqClientAPIFactory.getClient().updateConsumerOffsetOneWay(
./proxy/src/main/java/org/apache/rocketmq/proxy/service/messa
...[768 characters omitted]...
ConsumerOffsetRequestHeader();
./tools/src/main/java/org/apache/rocketmq/tools/admin/DefaultMQAdminExtImpl.java:1726:        this.mqClientInstance.getMQClientAPIImpl().updateConsumerOffset(brokerAddr, requestHeader, timeoutMillis);
./tools/src/main/java/org/apache/rocketmq/tools/admin/DefaultMQAdminExtImpl.java:1783:        UpdateConsumerOffsetRequestHeader requestHeader = new UpdateConsumerOffsetRequestHeader();
./tools/src/main/java/org/apache/rocketmq/tools/admin/DefaultMQAdminExtImpl.java:1788:        this.mqClientInstance.getMQClientAPIImpl().updateConsumerOffset(brokerAddr, requestHeader, timeoutMillis);
./remoting/src/main/java/org/apache/rocketmq/remoting/protocol/header/UpdateConsumerOffsetResponseHeader.java:19: * $Id: UpdateConsumerOffsetResponseHeader.java 1835 2013-05-16 02:00:50Z [email removed] $
./remoting/src/main/java/org/apache/rocketmq/remoting/protocol/header/UpdateConsumerOffsetResponseHeader.java:26:public class UpdateConsumerOffsetResponseHeader implements CommandCustomHeader {
./remoting/src/main/java/org/apache/rocketmq/remoting/protocol/header/UpdateConsumerOffsetRequestHeader.java:19: * $Id: UpdateConsumerOffsetRequestHeader.java 1835 2013-05-16 02:00:50Z [email removed] $
./remoting/src/main/java/org/apache/rocketmq/remoting/protocol/header/UpdateConsumerOffsetRequestHeader.java:34:public class UpdateConsumerOffsetRequestHeader extends TopicQueueRequestHeader {
./remoting/src/main/java/org/apache/rocketmq/remoting/rpc/RpcClientImpl.java:105:                    rpcResponsePromise = handleUpdateConsumerOffset(addr, request, timeoutMs);
./remoting/src/main/java/org/apache/rocketmq/remoting/rpc/RpcClientImpl.java:247:    public Promise<RpcResponse> handleUpdateConsumerOffset(String addr, RpcRequest rpcRequest, long timeoutMillis) throws Exception {
./remoting/src/main/java/org/apache/rocketmq/remoting/rpc/RpcClientImpl.java:255:                UpdateConsumerOffsetResponseHeader responseHeader =
./remoting/src/main/java/org/apache/rocketmq/remoting/rpc/RpcClientImpl.java:256:                    (UpdateConsumerOffsetResponseHeader) responseCommand.decodeCommandCustomHeader(UpdateConsumerOffsetResponseHeader.class);
./broker/src/main/java/org/apache/rocketmq/broker/processor/ConsumerManageProcessor.java:65:                return this.updateConsumerOffset(ctx, request);
./broker/src/main/java/org/apache/rocketmq/broker/processor/ConsumerManageProcessor.java:113:    public RemotingCommand rewriteRequestForStaticTopic(final UpdateConsumerOffsetRequestHeader requestHeader,
./broker/src/main/java/org/apache/rocketmq/broker/processor/ConsumerManageProcessor.java:144:    private RemotingCommand updateConsumerOffset(ChannelHandlerContext ctx, RemotingCommand request)
./broker/src/main/java/org/apache/rocketmq/broker/processor/ConsumerManageProcessor.java:148:            RemotingCommand.createResponseCommand(UpdateConsumerOffsetResponseHeader.class);
./broker/src/main/java/org/apache/rocketmq/broker/processor/ConsumerManageProcessor.java:150:        final UpdateConsumerOffsetRequestHeader requestHeader =
./broker/src/main/java/org/apache/rocketmq/broker/processor/ConsumerManageProcessor.java:151:            (UpdateConsumerOffsetRequestHeader)
./broker/src/main/java/org/apache/rocketmq/broker/processor/ConsumerManageProcessor.java:152:                request.decodeCommandCustomHeader(UpdateConsumerOffsetRequestHeader.class);
./broker/src/test/java/org/apache/rocketmq/broker/processor/ConsumerManageProcessorTest.java:66:    public void testUpdateConsumerOffset_InvalidTopic() throws Exception {
./auth/src/main/java/org/apache/rocketmq/auth/authorization/builder/DefaultAuthorizationContextBuilder.java:265:                    final UpdateConsumerOffsetRequestHeader updateConsumerOffsetRequestHeader =
./auth/src/main/java/org/apache/rocketmq/auth/authorization/builder/DefaultAuthorizationContextBuilder.java:266:                        command.decodeCommandCustomHeader(UpdateConsumerOffsetRequestHeader.class);
./auth/src/main/java/org/apache/rocketmq/auth/authorization/builder/DefaultAuthorizationContextBuilder.java:267:                    if (!NamespaceUtil.isRetryTopic(updateConsumerOffsetRequestHeader.getTopic())) {
./auth/src/main/java/org/apache/rocketmq/auth/authorization/builder/DefaultAuthorizationContextBuilder.java:268:                        topic = Resource.ofTopic(updateConsumerOffsetRequestHeader.getTopic());
./auth/src/main/java/org/apache/rocketmq/auth/authorization/builder/DefaultAuthorizationContextBuilder.java:271:                    group = Resource.ofGroup(updateConsumerOffsetRequestHeader.getConsumerGroup());
./auth/src/test/java/org/apache/rocketmq/auth/authorization/builder/DefaultAuthorizationContextBuilderTest.java:440:        UpdateConsumerOffsetRequestHeader updateConsumerOffsetRequestHeader = new UpdateConsumerOffsetRequestHeade
./auth/src/test/java/org/apache/rocketmq/auth/authorization/builder/DefaultAuthorizationContextBuilderTest.java:441:        updateConsumerOffsetRequestHeader.setTopic("topic");
./auth/src/test/java/org/apache/rocketmq/auth/authorization/builder/DefaultAuthorizationContextBuilderTest.java:442:        updateConsumerOffsetRequestHeader.setConsumerGroup("group");
./auth/src/test/java/org/apache/rocketmq/auth/authorization/builder/DefaultAuthorizationContextBuilderTest.java:443:        request = RemotingCommand.createRequestCommand(RequestCode.UPDATE_CONSUMER_OFFSET, updateConsumerOffsetReq
./acl/src/main/java/org/apache/rocketmq/acl/plain/PlainAccessResource.java:170:                    final UpdateConsumerOffsetRequestHeader updateConsumerOffsetRequestHeader =
./acl/src/main/java/org/apache/rocketmq/acl/plain/PlainAccessResource.java:171:                        (UpdateConsumerOffsetRequestHeader) request
./acl/src/main/java/org/apache/rocketmq/acl/plain/PlainAccessResource.java:172:                            .decodeCommandCustomHeader(UpdateConsumerOffsetRequestHeader.class);
./acl/src/main/java/org/apache/rocketmq/acl/plain/PlainAccessResource.java:173:                    accessResource.addResourceAndPerm(getRetryTopic(updateConsumerOffsetRequestHeader.getConsumerGroup()), Permission.SUB);
./acl/src/main/java/org/apache/rocketmq/acl/plain/PlainAccessResource.java:174:                    accessResource.addResourceAndPerm(updateConsumerOffsetRequestHeader.getTopic(), Permission.SUB);
./acl/src/test/java/org/apache/rocketmq/acl/plain/PlainAccessValidatorTest.java:393:        UpdateConsumerOffsetRequestHeader updateConsumerOffsetRequestHeader = new UpdateConsumerOffsetRequestHeader();
./acl/src/test/java/org/apache/rocketmq/acl/plain/PlainAccessValidatorTest.java:394:        updateConsumerOffsetRequestHeader.setConsumerGroup("groupB");
./acl/src/test/java/org/apache/rocketmq/acl/plain/PlainAccessValidatorTest.java:395:        RemotingCommand remotingCommand = RemotingCommand.createRequestCommand(RequestCode.UPDATE_CONSUMER_OFFSET, updateConsumerOffsetRequestHead
./test/src/main/java/org/apache/rocketmq/test/lmq/benchmark/BenchLmqStore.java:279:                            UpdateConsumerOffsetRequestHeader updateHeader = new UpdateConsumerOffsetRequestHeader();
./test/src/main/java/org/apache/rocketmq/test/lmq/benchmark/BenchLmqStore.java:288:                                .getMQClientAPIImpl().updateConsumerOffset(brokerAddress, updateHeader, 1000);
./test/src/test/java/org/apache/rocketmq/test/lmq/TestBenchLmqStore.java:100:        verify(mqClientAPI, atLeastOnce()).updateConsumerOffset(anyString(), any(UpdateConsumerOffsetRequestHeader.class), anyLong());
./client/src/main/java/org/apache/rocketmq/client/impl/mqclient/MQClientAPIExt.java:387:    public CompletableFuture<Void> updateConsumerOffsetOneWay(
./client/src/main/java/org/apache/rocketmq/client/impl/mqclient/MQClientAPIExt.java:389:        UpdateConsumerOffsetRequestHeader header,
./client/src/main/java/org/apache/rocketmq/client/impl/MQClientAPIImpl.java:1456:    public void updateConsumerOffset(
./client/src/main/java/org/apache/rocketmq/client/impl/MQClientAPIImpl.java:1458:        final UpdateConsumerOffsetRequestHeader requestHeader,
./client/src/main/java/org/apache/rocketmq/client/impl/MQClientAPIImpl.java:1477:    public void updateConsumerOffsetOneway(
./client/src/main/java/org/apache/rocketmq/client/impl/MQClientAPIImpl.java:1479:        final UpdateConsumerOffsetRequestHeader requestHeader,
./client/src/main/java/org/apache/rocketmq/client/consumer/store/RemoteBrokerOffsetStore.java:216:            UpdateConsumerOffsetRequestHeader requestHeader = new UpdateConsumerOffsetRequestHeader();
./client/src/main/java/org/apache/rocketmq/client/consumer/store/RemoteBrokerOffsetStore.java:224:                this.mQClientFactory.getMQClientAPIImpl().updateConsumerOffsetOneway(
./client/src/main/java/org/apache/rocketmq/client/consumer/store/RemoteBrokerOffsetStore.java:227:                this.mQClientFactory.getMQClientAPIImpl().updateConsumerOffset(
./client/src/test/java/org/apache/rocketmq/client/impl/MQClientAPIImplTest.java:841:    public void testUpdateConsumerOffset() throws Exception {
./client/src/test/java/org/apache/rocketmq/client/impl/MQClientAPIImplTest.java:848:                    RemotingCommand.createResponseCommand(UpdateConsumerOffsetResponseHeader.class);
./client/src/test/java/org/apache/rocketmq/client/impl/MQClientAPIImplTest.java:856:        mqClientAPI.updateConsumerOffset(brokerAddr, new UpdateConsumerOffsetRequestHeader(), 1000);
./client/src/test/java/org/apache/rocketmq/client/consumer/store/RemoteBrokerOffsetStoreTest.java:145:                UpdateConsumerOffsetRequestHeader updateRequestHeader = mock.getArgument(1);
./client/src/test/java/org/apache/rocketmq/client/consumer/store/RemoteBrokerOffsetStoreTest.java:149:        }).when(mqClientAPI).updateConsumerOffsetOneway(any(String.class), any(UpdateConsumerOffsetRequestHeader.class), any(Lon
d663bcf6a [ISSUE #5292] [RIP-48] Support reset offset in server-side to improve the success rate (#5293)

~~~

**Solver note**

~~~
The topic check has to run before the group check, matching the existing invalid-topic test and `resetOffsetInner`, since LMQ groups aren't in the group table. I'm checking the LMQ, RocksDB and RPC siblings before writing tests.


~~~

#### 7. bash

~~~
cd /testbed; ls broker/src/test/java/org/apache/rocketmq/broker/{subscription,offset,topic}; cat broker/src/main/java/org/apache/rocketmq/broker/topic/LmqTopicConfigManager.java | sed -n 17,80p; sed -n 17,120p broker/src/main/java/org/apache/rocketmq/broker/subscription/RocksDBSubscriptionGroupManager.java; sed -n 17,30p broker/src/main/java/org/apache/rocketmq/broker/subscription/RocksDBLmqSubscriptionGroupManager.java;  sed -n 17,30p broker/src/main/java/org/apache/rocketmq/broker/subscription/LmqSubscriptionGroupManager.java; grep -n "containsTopic" -A8 broker/src/main/java/org/apache/rocketmq/broker/topic/*.java; grep -n "isLmq" -A4 common/src/main/java/org/apache/rocketmq/common/MixAll.java; sed -n 245,275p remoting/src/main/java/org/apache/rocketmq/remoting/rpc/RpcClientImpl.java; grep -n "LmqSubscriptionGroupManager\|LmqTopicConfigManager" -B3 broker/src/main/java/org/apache/rocketmq/broker/BrokerController.java
~~~

**Result 7**

~~~
exit code 0, 0.3s
broker/src/test/java/org/apache/rocketmq/broker/offset:
BroadcastOffsetManagerTest.java
BroadcastOffsetStoreTest.java
ConsumerOffsetManagerTest.java
ConsumerOrderInfoManagerLockFreeNotifyTest.java
ConsumerOrderInfoManagerTest.java
LmqConsumerOffsetManagerTest.java
RocksDBConsumerOffsetManagerTest.java

broker/src/test/java/org/apache/rocketmq/broker/subscription:
ForbiddenTest.java
SubscriptionGroupManagerTest.java

broker/src/test/java/org/apache/rocketmq/broker/topic:
RocksdbTopicConfigManagerTest.java
TopicConfigManagerTest.java
TopicQueueMappingManagerTest.java
package org.apache.rocketmq.broker.topic;

import org.apache.rocketmq.broker.BrokerController;
import org.apache.rocketmq.common.MixAll;
import org.apache.rocketmq.common.TopicConfig;
import org.apache.rocketmq.common.constant.PermName;

public class LmqTopicConfigManager extends TopicConfigManager {
    public LmqTopicConfigManager(BrokerController brokerController) {
        super(brokerController);
    }

    @Override
    public TopicConfig selectTopicConfig(final String topic) {
        if (MixAll.isLmq(topic)) {
            return simpleLmqTopicConfig(topic);
        }
        return super.selectTopicConfig(topic);
    }

    @Override
    public void updateTopicConfig(final TopicConfig topicConfig) {
        if (topicConfig == null || MixAll.isLmq(topicConfig.getTopicName())) {
            return;
        }
        super.updateTopicConfig(topicConfig);
    }

    private TopicConfig simpleLmqTopicConfig(String topic) {
        return new TopicConfig(topic, 1, 1, PermName.PERM_READ | PermName.PERM_WRITE);
    }

    @Override
    public boolean containsTopic(String topic) {
        if (MixAll.isLmq(topic)) {
            return true;
        }
        return super.containsTopic(topic);
    }

}
package org.apache.rocketmq.broker.subscription;

import java.io.File;

import org.apache.rocketmq.broker.BrokerController;
import org.apache.rocketmq.common.config.RocksDBConfigManager;
import org.apache.rocketmq.common.utils.DataConverter;
import org.apache.rocketmq.remoting.protocol.subscription.SubscriptionGroupConfig;

import com.alibaba.fastjson.JSON;
import com.alibaba.fastjson.serializer.SerializerFeature;

public class RocksDBSubscriptionGroupManager extends SubscriptionGroupManager {

    public RocksDBSubscriptionGroupManager(BrokerController brokerController) {
        super(brokerController, false);
        this.rocksDBConfigManager = new RocksDBConfigManager(brokerController.getMessageStoreConfig().getMemTableFlushIntervalMs());
    }

    @Override
    public boolean load() {
        if (!this.rocksDBConfigManager.load(configFilePath(), this::decode0)) {
            return false;
        }
        this.init();
        return true;
    }

    @Override
    public boolean stop() {
        return this.rocksDBConfigManager.stop();
    }

    @Override
    protected SubscriptionGroupConfig putSubscriptionGroupConfig(SubscriptionGroupConfig subscriptionGroupConfig) {
        String groupName = subscriptionGroupConfig.getGroupName();
        SubscriptionGroupConfig oldConfig = this.subscriptionGroupTable.put(groupName, subscriptionGroupConfig);

        try {
            byte[] keyBytes = groupName.getBytes(DataConverter.CHARSET_UTF8);
            byte[] valueBytes = JSON.toJSONBytes(subscriptionGroupConfig, SerializerFeature.BrowserCompatible);
            this.rocksDBConfigManager.put(keyBytes, keyBytes.length, valueBytes);
        } catch (Exception e) {
            log.error("kv put sub Failed, {}", subscriptionGroupConfig.toString());
        }
        return oldConfig;
    }

    @Override
    protected SubscriptionGroupConfig putSubscriptionGroupConfigIfAbsent(SubscriptionGroupConfig subscriptionGroupConfig) {
        String groupName = subscriptionGroupConfig.getGroupName();
        SubscriptionGroupConfig oldConfig = this.subscriptionGroupTable.putIfAbsent(groupName, subscriptionGroupConfig);
        if (oldConfig == null) {
            try {
                byte[] keyBytes = groupName.getBytes(DataConverter.CHARSET_UTF8);
                byte[] valueBytes = JSON.toJSONBytes(subscriptionGroupConfig, SerializerFeature.BrowserCompatible);
                this.rocksDBConfigManager.put(keyBytes, keyBytes.length, valueBytes);
            } catch (Exception e) {
                log.error("kv put sub Failed, {}", subscriptionGroupConfig.toString());
            }
        }
        return oldConfig;
    }

    @Override
    protected SubscriptionGroupConfig removeSubscriptionGroupConfig(String groupName) {
        SubscriptionGroupConfig subscriptionGroupConfig = this.subscriptionGroupTable.remove(groupName);
        try {
            this.rocksDBConfigManager.delete(groupName.getBytes(DataConverter.CHARSET_UTF8));
        } catch (Exception e) {
            log.error("kv delete sub Failed, {}", subscriptionGroupConfig.toString());
        }
        return subscriptionGroupConfig;
    }

    @Override
    protected void decode0(byte[] key, byte[] body) {
        String groupName = new String(key, DataConverter.CHARSET_UTF8);
        SubscriptionGroupConfig subscriptionGroupConfig = JSON.parseObject(body, SubscriptionGroupConfig.class);

        this.subscriptionGroupTable.put(groupName, subscriptionGroupConfig);
        log.info("load exist local sub, {}", subscriptionGroupConfig.toString());
    }

    @Override
    public synchronized void persist() {
        if (brokerController.getMessageStoreConfig().isRealTimePersistRocksDBConfig()) {
            this.rocksDBConfigManager.flushWAL();
        }
    }

    @Override
    public String configFilePath() {
        return this.brokerController.getMessageStoreConfig().getStorePathRootDir() + File.separator + "config" + File.separator + "subscriptionGroups" + File.separator;
    }
}
package org.apache.rocketmq.broker.subscription;

import org.apache.rocketmq.broker.BrokerController;
import org.apache.rocketmq.common.MixAll;
import org.apache.rocketmq.remoting.protocol.subscription.SubscriptionGroupConfig;

public class RocksDBLmqSubscriptionGroupManager extends RocksDBSubscriptionGroupManager {

    public RocksDBLmqSubscriptionGroupManager(BrokerController brokerController) {
        super(brokerController);
    }

    @Override
    public SubscriptionGroupConfig findSubscriptionGroupConfig(final String group) {
package org.apache.rocketmq.broker.subscription;

import org.apache.rocketmq.broker.BrokerController;
import org.apache.rocketmq.common.MixAll;
import org.apache.rocketmq.remoting.protocol.subscription.SubscriptionGroupConfig;

public class LmqSubscriptionGroupManager extends SubscriptionGroupManager {

    public LmqSubscriptionGroupManager(BrokerController brokerController) {
        super(brokerController);
    }

    @Override
    public SubscriptionGroupConfig findSubscriptionGroupConfig(final String group) {
broker/src/main/java/org/apache/rocketmq/broker/topic/LmqTopicConfigManager.java:50:    public boolean containsTopic(String topic) {
broker/src/main/java/org/apache/rocketmq/broker/topic/LmqTopicConfigManager.java-51-        if (MixAll.isLmq(topic)) {
broker/src/main/java/org/apache/rocketmq/broker/topic/LmqTopicConfigManager.java-52-            return true;
broker/src/main/java/org/apache/rocketmq/broker/topic/LmqTopicConfigManager.java-53-        }
broker/src/main/java/org/apache/rocketmq/broker/topic/LmqTopicConfigManager.java:54:        return super.containsTopic(topic);
broker/src/main/java/org/apache/rocketmq/broker/topic/LmqTopicConfigManager.java-55-    }
broker/src/main/java/org/apache/rocketmq/broker/topic/LmqTopicConfigManager.java-56-
broker/src/main/java/org/apache/rocketmq/broker/topic/LmqTopicConfigManager.java-57-}
--
broker/src/main/java/org/apache/rocketmq/broker/topic/RocksDBLmqTopicConfigManager.java:47:    public boolean containsTopic(String topic) {
broker/src/main/java/org/apache/rocketmq/broker/topic/RocksDBLmqTopicConfigManager.java-48-        if (MixAll.isLmq(topic)) {
broker/src/main/java/org/apache/rocketmq/broker/topic/RocksDBLmqTopicConfigManager.java-49-            return true;
broker/src/main/java/org/apache/rocketmq/broker/topic/RocksDBLmqTopicConfigManager.java-50-        }
broker/src/main/java/org/apache/rocketmq/broker/topic/RocksDBLmqTopicConfigManager.java:51:        return super.containsTopic(topic);
broker/src/main/java/org/apache/rocketmq/broker/topic/RocksDBLmqTopicConfigManager.java-52-    }
broker/src/main/java/org/apache/rocketmq/broker/topic/RocksDBLmqTopicConfigManager.java-53-
broker/src/main/java/org/apache/rocketmq/broker/topic/RocksDBLmqTopicConfigManager.java-54-    private TopicConfig simpleLmqTopicConfig(String topic) {
broker/src/main/java/org/apache/rocketmq/broker/topic/RocksDBLmqTopicConfigManager.java-55-        return new TopicConfig(topic, 1, 1, PermName.PERM_READ | PermName.PERM_WRITE);
broker/src/main/java/org/apache/rocketmq/broker/topic/RocksDBLmqTopicConfigManager.java-56-    }
broker/src/main/java/org/apache/rocketmq/broker/topic/RocksDBLmqTopicConfigManager.java-57-}
--
broker/src/main/java/org/apache/rocketmq/broker/topic/TopicConfigManager.java:686:    public boolean containsTopic(String topic) {
broker/src/main/java/org/apache/rocketmq/broker/topic/TopicConfigManager.java-687-        return topicConfigTable.containsKey(topic);
broker/src/main/java/org/apache/rocketmq/broker/topic/TopicConfigManager.java-688-    }
broker/src/main/java/org/apache/rocketmq/broker/topic/TopicConfigManager.java-689-
broker/src/main/java/org/apache/rocketmq/broker/topic/TopicConfigManager.java-690-
broker/src/main/java/org/apache/rocketmq/broker/topic/TopicConfigManager.java-691-}
501:    public static boolean isLmq(String lmqMetaData) {
502-        return lmqMetaData != null && lmqMetaData.startsWith(LMQ_PREFIX);
503-    }
504-
505-    public static String dealFilePath(String aclFilePath) {
    }

    public Promise<RpcResponse> handleUpdateConsumerOffset(String addr, RpcRequest rpcRequest, long timeoutMillis) throws Exception {
        final Promise<RpcResponse> rpcResponsePromise = createResponseFuture();

        RemotingCommand requestCommand = RpcClientUtils.createCommandForRpcRequest(rpcRequest);
        RemotingCommand responseCommand = this.remotingClient.invokeSync(addr, requestCommand, timeoutMillis);
        assert responseCommand != null;
        switch (responseCommand.getCode()) {
            case ResponseCode.SUCCESS: {
                UpdateConsumerOffsetResponseHeader responseHeader =
                    (UpdateConsumerOffsetResponseHeader) responseCommand.decodeCommandCustomHeader(UpdateConsumerOffsetResponseHeader.class);
                rpcResponsePromise.setSuccess(new RpcResponse(responseCommand.getCode(), responseHeader, responseCommand.getBody()));
                break;
            }
            default: {
                rpcResponsePromise.setSuccess(new RpcResponse(new RpcException(responseCommand.getCode(), "unknown remote error")));
            }
        }
        return rpcResponsePromise;
    }

    public Promise<RpcResponse> handleCommonBodyRequest(final String addr, RpcRequest rpcRequest, long timeoutMillis, Class bodyClass) throws Exception {
        final Promise<RpcResponse> rpcResponsePromise = createResponseFuture();
        RemotingCommand requestCommand = RpcClientUtils.createCommandForRpcRequest(rpcRequest);
        RemotingCommand responseCommand = this.remotingClient.invokeSync(addr, requestCommand, timeoutMillis);
        assert responseCommand != null;
        switch (responseCommand.getCode()) {
            case ResponseCode.SUCCESS: {
                rpcResponsePromise.setSuccess(new RpcResponse(ResponseCode.SUCCESS, null, RemotingSerializable.decode(responseCommand.getBody(), bodyClass)));
                break;
99-import org.apache.rocketmq.broker.processor.SendMessageProcessor;
100-import org.apache.rocketmq.broker.schedule.ScheduleMessageService;
101-import org.apache.rocketmq.broker.slave.SlaveSynchronize;
102:import org.apache.rocketmq.broker.subscription.LmqSubscriptionGroupManager;
103:import org.apache.rocketmq.broker.subscription.RocksDBLmqSubscriptionGroupManager;
104-import org.apache.rocketmq.broker.subscription.RocksDBSubscriptionGroupManager;
105-import org.apache.rocketmq.broker.subscription.SubscriptionGroupManager;
106:import org.apache.rocketmq.broker.topic.LmqTopicConfigManager;
107:import org.apache.rocketmq.broker.topic.RocksDBLmqTopicConfigManager;
--
336-        this.brokerStatsManager = messageStoreConfig.isEnableLmq() ? new LmqBrokerStatsManager(this.brokerConfig.getBrokerClusterName(), this.brokerConfig.isEnableDetailStat()) : new BrokerStatsManager(this.brokerConfig.getBrokerClusterName(), this.brokerConfig.isEnableDetailStat());
337-        this.broadcastOffsetManager = new BroadcastOffsetManager(this);
338-        if (this.messageStoreConfig.isEnableRocksDBStore()) {
339:            this.topicConfigManager = messageStoreConfig.isEnableLmq() ? new RocksDBLmqTopicConfigManager(this) : new RocksDBTopicConfigManager(this);
340:            this.subscriptionGroupManager = messageStoreConfig.isEnableLmq() ? new RocksDBLmqSubscriptionGroupManager(this) : new RocksDBSubscriptionGroupManager(this);
341-            this.consumerOffsetManager = messageStoreConfig.isEnableLmq() ? new RocksDBLmqConsumerOffsetManager(this) : new RocksDBConsumerOffsetManager(this);
342-        } else {
343:            this.topicConfigManager = messageStoreConfig.isEnableLmq() ? new LmqTopicConfigManager(this) : new TopicConfigManager(this);
344:            this.subscriptionGroupManager = messageStoreConfig.isEnableLmq() ? new LmqSubscriptionGroupManager(this) : new SubscriptionGroupManager(this);

~~~

#### 8. bash

~~~
cd /testbed; sed -n 17,110p broker/src/test/java/org/apache/rocketmq/broker/offset/LmqConsumerOffsetManagerTest.java; sed -n 17,130p broker/src/test/java/org/apache/rocketmq/broker/subscription/SubscriptionGroupManagerTest.java; sed -n 30,70p remoting/src/main/java/org/apache/rocketmq/remoting/protocol/header/UpdateConsumerOffsetRequestHeader.java; grep -rn "SUBSCRIPTION_GROUP_NOT_EXIST" broker/src/main proxy/src/main remoting/src/main | cut -c1-260
~~~

**Result 8**

~~~
exit code 0, 0.2s

package org.apache.rocketmq.broker.offset;

import java.io.File;
import java.util.Map;
import org.apache.rocketmq.broker.BrokerController;
import org.apache.rocketmq.broker.subscription.LmqSubscriptionGroupManager;
import org.apache.rocketmq.broker.topic.LmqTopicConfigManager;
import org.apache.rocketmq.common.BrokerConfig;
import org.apache.rocketmq.common.TopicConfig;
import org.apache.rocketmq.common.UtilAll;
import org.apache.rocketmq.remoting.netty.NettyClientConfig;
import org.apache.rocketmq.remoting.netty.NettyServerConfig;
import org.apache.rocketmq.remoting.protocol.subscription.SubscriptionGroupConfig;
import org.apache.rocketmq.store.config.MessageStoreConfig;
import org.junit.After;
import org.junit.Test;
import org.mockito.Spy;

import static org.assertj.core.api.Assertions.assertThat;

public class LmqConsumerOffsetManagerTest {

    @Spy
    private BrokerController brokerController = new BrokerController(new BrokerConfig(), new NettyServerConfig(),
        new NettyClientConfig(), new MessageStoreConfig());

    @Test
    public void testOffsetManage() {
        LmqConsumerOffsetManager lmqConsumerOffsetManager = new LmqConsumerOffsetManager(brokerController);
        LmqTopicConfigManager lmqTopicConfigManager = new LmqTopicConfigManager(brokerController);
        LmqSubscriptionGroupManager lmqSubscriptionGroupManager = new LmqSubscriptionGroupManager(brokerController);

        String lmqTopicName = "%LMQ%1111";
        TopicConfig topicConfig = new TopicConfig();
        topicConfig.setTopicName(lmqTopicName);
        lmqTopicConfigManager.updateTopicConfig(topicConfig);
        TopicConfig topicConfig1 = lmqTopicConfigManager.selectTopicConfig(lmqTopicName);
        assertThat(topicConfig1.getTopicName()).isEqualTo(topicConfig.getTopicName());

        String lmqGroupName = "%LMQ%GID_test";
        SubscriptionGroupConfig subscriptionGroupConfig = new SubscriptionGroupConfig();
        subscriptionGroupConfig.setGroupName(lmqGroupName);
        lmqSubscriptionGroupManager.updateSubscriptionGroupConfig(subscriptionGroupConfig);
        SubscriptionGroupConfig subscriptionGroupConfig1 = lmqSubscriptionGroupManager.findSubscriptionGroupConfig(
            lmqGroupName);
        assertThat(subscriptionGroupConfig1.getGroupName()).isEqualTo(subscriptionGroupConfig.getGroupName());

        lmqConsumerOffsetManager.commitOffset("127.0.0.1", lmqGroupName, lmqTopicName, 0, 10L);
        Map<Integer, Long> integerLongMap = lmqConsumerOffsetManager.queryOffset(lmqGroupName, lmqTopicName);
        assertThat(integerLongMap.get(0)).isEqualTo(10L);
        long offset = lmqConsumerOffsetManager.queryOffset(lmqGroupName, lmqTopicName, 0);
        assertThat(offset).isEqualTo(10L);

        long offset1 = lmqConsumerOffsetManager.queryOffset(lmqGroupName, lmqTopicName + "test", 0);
        assertThat(offset1).isEqualTo(-1L);
    }

    @Test
    public void testOffsetManage1() {
        LmqConsumerOffsetManager lmqConsumerOffsetManager = new LmqConsumerOffsetManager(brokerController);

        String lmqTopicName = "%LMQ%1111";

        String lmqGroupName = "%LMQ%GID_test";

        lmqConsumerOffsetManager.commitOffset("127.0.0.1", lmqGroupName, lmqTopicName, 0, 10L);

        lmqTopicName = "%LMQ%1222";

        lmqGroupName = "%LMQ%GID_test222";

        lmqConsumerOffsetManager.commitOffset("127.0.0.1", lmqGroupName, lmqTopicName, 0, 10L);
        lmqConsumerOffsetManager.commitOffset("127.0.0.1","GID_test1", "MqttTest",0, 10L);

        String json = lmqConsumerOffsetManager.encode(true);

        LmqConsumerOffsetManager lmqConsumerOffsetManager1 = new LmqConsumerOffsetManager(brokerController);

        lmqConsumerOffsetManager1.decode(json);

        assertThat(lmqConsumerOffsetManager1.getOffsetTable().size()).isEqualTo(1);
        assertThat(lmqConsumerOffsetManager1.getLmqOffsetTable().size()).isEqualTo(2);
    }

    @After
    public void destroy() {
        UtilAll.deleteFile(new File(new MessageStoreConfig().getStorePathRootDir()));
    }

}

package org.apache.rocketmq.broker.subscription;

import com.google.common.collect.ImmutableMap;
import java.util.Map;
import org.apache.rocketmq.broker.BrokerController;
import org.apache.rocketmq.common.MixAll;
import org.apache.rocketmq.common.SubscriptionGroupAttributes;
import org.apache.rocketmq.common.attribute.BooleanAttribute;
import org.apache.rocketmq.remoting.protocol.subscription.SubscriptionGroupConfig;
import org.apache.rocketmq.store.config.MessageStoreConfig;
import org.junit.After;
import org.junit.Before;
import org.junit.Test;
import org.junit.runner.RunWith;
import org.mockito.Mock;
import org.mockito.junit.MockitoJUnitRunner;

import static org.assertj.core.api.Assertions.assertThat;
import static org.assertj.core.api.Assertions.assertThatThrownBy;
import static org.mockito.Mockito.doNothing;
import static org.mockito.Mockito.spy;
import static org.mockito.Mockito.when;

@RunWith(MockitoJUnitRunner.class)
public class SubscriptionGroupManagerTest {
    private String group = "group";
    @Mock
    private BrokerController brokerControllerMock;
    private SubscriptionGroupManager subscriptionGroupManager;

    @Before
    public void before() {
        SubscriptionGroupAttributes.ALL.put("test", new BooleanAttribute(
            "test",
            false,
            false
        ));
        subscriptionGroupManager = spy(new SubscriptionGroupManager(brokerControllerMock));
        when(brokerControllerMock.getMessageStore()).thenReturn(null);
        doNothing().when(subscriptionGroupManager).persist();
    }

    @After
    public void destroy() {
        if (MixAll.isMac()) {
            return;
        }
        if (subscriptionGroupManager != null) {
            subscriptionGroupManager.stop();
        }
    }

    @Test
    public void testUpdateAndCreateSubscriptionGroupInRocksdb() {
        if (MixAll.isMac()) {
            return;
        }
        when(brokerControllerMock.getMessageStoreConfig()).thenReturn(new MessageStoreConfig());
        subscriptionGroupManager = spy(new RocksDBSubscriptionGroupManager(brokerControllerMock));
        subscriptionGroupManager.load();
        group += System.currentTimeMillis();
        updateSubscriptionGroupConfig();
    }

    @Test
    public void updateSubscriptionGroupConfig() {
        SubscriptionGroupConfig subscriptionGroupConfig = new SubscriptionGroupConfig();
        subscriptionGroupConfig.setGroupName(group);
        Map<String, String> attr = ImmutableMap.of("+test", "true");
        subscriptionGroupConfig.setAttributes(attr);
        subscriptionGroupManager.updateSubscriptionGroupConfig(subscriptionGroupConfig);
        SubscriptionGroupConfig result = subscriptionGroupManager.getSubscriptionGroupTable().get(group);
        assertThat(result).isNotNull();
        assertThat(result.getGroupName()).isEqualTo(group);
        assertThat(result.getAttributes().get("test")).isEqualTo("true");


        SubscriptionGroupConfig subscriptionGroupConfig1 = new SubscriptionGroupConfig();
        subscriptionGroupConfig1.setGroupName(group);
        Map<String, String> attrRemove = ImmutableMap.of("-test", "");
        subscriptionGroupConfig1.setAttributes(attrRemove);
        assertThatThrownBy(() -> subscriptionGroupManager.updateSubscriptionGroupConfig(subscriptionGroupConfig1))
            .isInstanceOf(RuntimeException.class).hasMessage("attempt to update an unchangeable attribute. key: test");
    }
}import org.apache.rocketmq.remoting.protocol.RequestCode;
import org.apache.rocketmq.remoting.rpc.TopicQueueRequestHeader;

@RocketMQAction(value = RequestCode.UPDATE_CONSUMER_OFFSET, action = Action.SUB)
public class UpdateConsumerOffsetRequestHeader extends TopicQueueRequestHeader {
    @CFNotNull
    @RocketMQResource(ResourceType.GROUP)
    private String consumerGroup;
    @CFNotNull
    @RocketMQResource(ResourceType.TOPIC)
    private String topic;
    @CFNotNull
    private Integer queueId;
    @CFNotNull
    private Long commitOffset;

    @Override
    public void checkFields() throws RemotingCommandException {
    }

    public String getConsumerGroup() {
        return consumerGroup;
    }

    public void setConsumerGroup(String consumerGroup) {
        this.consumerGroup = consumerGroup;
    }

    @Override
    public String getTopic() {
        return topic;
    }

    @Override
    public void setTopic(String topic) {
        this.topic = topic;
    }

    @Override
    public Integer getQueueId() {
        return queueId;
broker/src/main/java/org/apache/rocketmq/broker/processor/SendMessageProcessor.java:188:                response.setCode(ResponseCode.SUBSCRIPTION_GROUP_NOT_EXIST);
broker/src/main/java/org/apache/rocketmq/broker/processor/SendMessageProcessor.java:190:                    "subscription group not exist, " + groupName + " " + FAQUrl.suggestTodo(FAQUrl.SUBSCRIPTION_GROUP_NOT_EXIST));
broker/src/main/java/org/apache/rocketmq/broker/processor/PeekMessageProcessor.java:122:            response.setCode(ResponseCode.SUBSCRIPTION_GROUP_NOT_EXIST);
broker/src/main/java/org/apache/rocketmq/broker/processor/PeekMessageProcessor.java:123:            response.setRemark(String.format("subscription group [%s] does not exist, %s", requestHeader.getConsumerGroup(), FAQUrl.suggestTodo(FAQUrl.SUBSCRIPTION_GROUP_NO
broker/src/main/java/org/apache/rocketmq/broker/processor/AbstractSendMessageProcessor.java:113:            response.setCode(ResponseCode.SUBSCRIPTION_GROUP_NOT_EXIST);
broker/src/main/java/org/apache/rocketmq/broker/processor/AbstractSendMessageProcessor.java:115:                + FAQUrl.suggestTodo(FAQUrl.SUBSCRIPTION_GROUP_NOT_EXIST));
broker/src/main/java/org/apache/rocketmq/broker/processor/PollingInfoProcessor.java:98:            response.setCode(ResponseCode.SUBSCRIPTION_GROUP_NOT_EXIST);
broker/src/main/java/org/apache/rocketmq/broker/processor/PollingInfoProcessor.java:99:            response.setRemark(String.format("subscription group [%s] does not exist, %s", requestHeader.getConsumerGroup(), FAQUrl.suggestTodo(FAQUrl.SUBSCRIPTION_GROUP_NOT
broker/src/main/java/org/apache/rocketmq/broker/processor/PullMessageProcessor.java:332:            response.setCode(ResponseCode.SUBSCRIPTION_GROUP_NOT_EXIST);
broker/src/main/java/org/apache/rocketmq/broker/processor/PullMessageProcessor.java:333:            response.setRemark(String.format("subscription group [%s] does not exist, %s", requestHeader.getConsumerGroup(), FAQUrl.suggestTodo(FAQUrl.SUBSCRIPTION_GROUP_NO
broker/src/main/java/org/apache/rocketmq/broker/processor/PopMessageProcessor.java:282:            response.setCode(ResponseCode.SUBSCRIPTION_GROUP_NOT_EXIST);
broker/src/main/java/org/apache/rocketmq/broker/processor/PopMessageProcessor.java:284:                requestHeader.getConsumerGroup(), FAQUrl.suggestTodo(FAQUrl.SUBSCRIPTION_GROUP_NOT_EXIST)));
broker/src/main/java/org/apache/rocketmq/broker/processor/NotificationProcessor.java:112:            response.setCode(ResponseCode.SUBSCRIPTION_GROUP_NOT_EXIST);
broker/src/main/java/org/apache/rocketmq/broker/processor/NotificationProcessor.java:113:            response.setRemark(String.format("subscription group [%s] does not exist, %s", requestHeader.getConsumerGroup(), FAQUrl.suggestTodo(FAQUrl.SUBSCRIPTION_GROUP_N
broker/src/main/java/org/apache/rocketmq/broker/processor/AdminBrokerProcessor.java:1930:            response.setCode(ResponseCode.SUBSCRIPTION_GROUP_NOT_EXIST);
proxy/src/main/java/org/apache/rocketmq/proxy/grpc/v2/common/ResponseBuilder.java:50:        RESPONSE_CODE_MAPPING.put(ResponseCode.SUBSCRIPTION_GROUP_NOT_EXIST, Code.CONSUMER_GROUP_NOT_FOUND);
remoting/src/main/java/org/apache/rocketmq/remoting/protocol/ResponseCode.java:52:    public static final int SUBSCRIPTION_GROUP_NOT_EXIST = 26;

~~~

**Assistant**

~~~
Now the tests, before touching the source.
~~~

#### 9. edit

~~~
{
 "path": "broker/src/test/java/org/apache/rocketmq/broker/processor/ConsumerManageProcessorTest.java",
 "old": "    private RemotingCommand createConsumerManageCommand(",
 "new": "    @Test\n    public void testUpdateConsumerOffset_GroupNotExist() throws Exception {\n        RemotingCommand response = consumerManageProcessor.processRequest(handlerContext,\n            createUpdateConsumerOffsetCommand(\"NotExistGroup\", topic));\n        assertThat(response).isNotNull();\n        assertThat(response.getCode()).isEqualTo(ResponseCode.SUBSCRIPTION_GROUP_NOT_EXIST);\n        assertThat(response.getRemark()).contains(\"NotExistGroup\");\n        assertThat(brokerController.getConsumerOffsetManager().queryOffset(\"NotExistGroup\", topic, 0)).isEqualTo(-1L);\n    }\n\n    @Test\n    public void testUpdateConsumerOffset_GroupDeleted() throws Exception {\n        registerGroup(group);\n        RemotingCommand response = consumerManageProcessor.processRequest(handlerContext,\n            createUpdateConsumerOffsetCommand(group, topic));\n        assertThat(response.getCode()).isEqualTo(ResponseCode.SUCCESS);\n        assertThat(brokerController.getConsumerOffsetManager().queryOffset(group, topic, 0)).isEqualTo(10L);\n\n        brokerController.getSubscriptionGroupManager().getSubscriptionGroupTable().remove(group);\n        brokerController.getConsumerOffsetManager().removeOffset(group);\n\n        response = consumerManageProcessor.processRequest(handlerContext,\n            createUpdateConsumerOffsetCommand(group, topic));\n        assertThat(response.getCode()).isEqualTo(ResponseCode.SUBSCRIPTION_GROUP_NOT_EXIST);\n        assertThat(brokerController.getConsumerOffsetManager().queryOffset(group, topic, 0)).isEqualTo(-1L);\n        assertThat(brokerController.getConsumerOffsetManager().whichTopicByConsumer(group)).isEmpty();\n    }\n\n    @Test\n    public void testUpdateConsumerOffset_GroupMissing() throws Exception {\n        for (String missing : new String[] {null, \"\"}) {\n            RemotingCommand response = consumerManageProcessor.processRequest(handlerContext,\n                createUpdateConsumerOffsetCommand(missing, topic));\n            assertThat(response.getCode()).isEqualTo(ResponseCode.SUBSCRIPTION_GROUP_NOT_EXIST);\n        }\n    }\n\n    @Test\n    public void testUpdateConsumerOffset_LmqGroup() throws Exception {\n        String lmqGroup = MixAll.LMQ_PREFIX + \"GID_test\";\n        String lmqTopic = MixAll.LMQ_PREFIX + \"1111\";\n        when(brokerController.getTopicConfigManager()).thenReturn(new LmqTopicConfigManager(brokerController));\n        when(brokerController.getSubscriptionGroupManager()).thenReturn(new LmqSubscriptionGroupManager(brokerController));\n        when(brokerController.getConsumerOffsetManager()).thenReturn(new LmqConsumerOffsetManager(brokerController));\n\n        RemotingCommand response = consumerManageProcessor.processRequest(handlerContext,\n            createUpdateConsumerOffsetCommand(lmqGroup, lmqTopic));\n        assertThat(response.getCode()).isEqualTo(ResponseCode.SUCCESS);\n        assertThat(brokerController.getConsumerOffsetManager().queryOffset(lmqGroup, lmqTopic, 0)).isEqualTo(10L);\n\n        response = consumerManageProcessor.processRequest(handlerContext,\n            createUpdateConsumerOffsetCommand(\"NotExistGroup\", lmqTopic));\n        assertThat(response.getCode()).isEqualTo(ResponseCode.SUBSCRIPTION_GROUP_NOT_EXIST);\n    }\n\n    private void registerGroup(String groupName) {\n        SubscriptionGroupConfig config = new SubscriptionGroupConfig();\n        config.setGroupName(groupName);\n        brokerController.getSubscriptionGroupManager().getSubscriptionGroupTable().put(groupName, config);\n    }\n\n    private RemotingCommand createUpdateConsumerOffsetCommand(String groupName, String topicName) {\n        UpdateConsumerOffsetRequestHeader requestHeader = new UpdateConsumerOffsetRequestHeader();\n        requestHeader.setConsumerGroup(groupName);\n        requestHeader.setTopic(topicName);\n        requestHeader.setQueueId(0);\n        requestHeader.setCommitOffset(10L);\n        RemotingCommand request = RemotingCommand.createRequestCommand(RequestCode.UPDATE_CONSUMER_OFFSET, requestHeader);\n        request.makeCustomHeaderToNet();\n        return request;\n    }\n\n    private RemotingCommand createConsumerManageCommand("
}
~~~

**Result 9**

~~~
Edited broker/src/test/java/org/apache/rocketmq/broker/processor/ConsumerManageProcessorTest.java (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 10. edit

~~~
{
 "path": "broker/src/test/java/org/apache/rocketmq/broker/processor/ConsumerManageProcessorTest.java",
 "old": "import org.apache.rocketmq.broker.topic.TopicConfigManager;\nimport org.apache.rocketmq.common.BrokerConfig;\n",
 "new": "import org.apache.rocketmq.broker.offset.LmqConsumerOffsetManager;\nimport org.apache.rocketmq.broker.subscription.LmqSubscriptionGroupManager;\nimport org.apache.rocketmq.broker.topic.LmqTopicConfigManager;\nimport org.apache.rocketmq.broker.topic.TopicConfigManager;\nimport org.apache.rocketmq.common.BrokerConfig;\nimport org.apache.rocketmq.common.MixAll;\n"
}
~~~

**Result 10**

~~~
Edited broker/src/test/java/org/apache/rocketmq/broker/processor/ConsumerManageProcessorTest.java (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 11. edit

~~~
{
 "path": "broker/src/test/java/org/apache/rocketmq/broker/processor/ConsumerManageProcessorTest.java",
 "old": "import org.apache.rocketmq.remoting.protocol.header.SendMessageRequestHeader;\n",
 "new": "import org.apache.rocketmq.remoting.protocol.header.SendMessageRequestHeader;\nimport org.apache.rocketmq.remoting.protocol.header.UpdateConsumerOffsetRequestHeader;\nimport org.apache.rocketmq.remoting.protocol.subscription.SubscriptionGroupConfig;\n"
}
~~~

**Result 11**

~~~
Edited broker/src/test/java/org/apache/rocketmq/broker/processor/ConsumerManageProcessorTest.java (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 12. edit

~~~
{
 "path": "broker/src/test/java/org/apache/rocketmq/broker/subscription/SubscriptionGroupManagerTest.java",
 "old": "    @Test\n    public void updateSubscriptionGroupConfig() {",
 "new": "    @Test\n    public void testContainsSubscriptionGroup() {\n        String lmqGroup = MixAll.LMQ_PREFIX + \"GID_test\";\n        assertContainsSubscriptionGroup(subscriptionGroupManager);\n        assertThat(subscriptionGroupManager.containsSubscriptionGroup(lmqGroup)).isFalse();\n\n        SubscriptionGroupManager lmqManager = new LmqSubscriptionGroupManager(brokerControllerMock);\n        assertContainsSubscriptionGroup(lmqManager);\n        assertThat(lmqManager.containsSubscriptionGroup(lmqGroup)).isTrue();\n    }\n\n    @Test\n    public void testContainsSubscriptionGroupInRocksdb() {\n        if (MixAll.isMac()) {\n            return;\n        }\n        when(brokerControllerMock.getMessageStoreConfig()).thenReturn(new MessageStoreConfig());\n        SubscriptionGroupManager lmqManager = new RocksDBLmqSubscriptionGroupManager(brokerControllerMock);\n        assertContainsSubscriptionGroup(lmqManager);\n        assertThat(lmqManager.containsSubscriptionGroup(MixAll.LMQ_PREFIX + \"GID_test\")).isTrue();\n    }\n\n    private void assertContainsSubscriptionGroup(SubscriptionGroupManager manager) {\n        SubscriptionGroupConfig config = new SubscriptionGroupConfig();\n        config.setGroupName(group);\n        manager.getSubscriptionGroupTable().put(group, config);\n        assertThat(manager.containsSubscriptionGroup(group)).isTrue();\n        assertThat(manager.containsSubscriptionGroup(\"NotExistGroup\")).isFalse();\n        assertThat(manager.containsSubscriptionGroup(\"\")).isFalse();\n        assertThat(manager.containsSubscriptionGroup(null)).isFalse();\n    }\n\n    @Test\n    public void updateSubscriptionGroupConfig() {"
}
~~~

**Result 12**

~~~
Edited broker/src/test/java/org/apache/rocketmq/broker/subscription/SubscriptionGroupManagerTest.java (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 13. bash

~~~
{
 "command": "cd /testbed; mvn -o -q -pl broker -am -DfailIfNoTests=false -Dtest='ConsumerManageProcessorTest,SubscriptionGroupManagerTest' test 2>&1 | grep -v \"^\\s*at \" | tail -60",
 "timeout_s": 1200
}
~~~

**Result 13**

~~~
exit code 0, 316.9s
07:04:34,131 |-WARN in org.apache.rocketmq.logging.ch.qos.logback.core.ConsoleAppender[CONSOLE] - This appender no longer admits a layout as a sub-component, set an encoder instead.
07:04:34,131 |-WARN in org.apache.rocketmq.logging.ch.qos.logback.core.ConsoleAppender[CONSOLE] - To ensure compatibility, wrapping your layout in LayoutWrappingEncoder.
07:04:34,131 |-WARN in org.apache.rocketmq.logging.ch.qos.logback.core.ConsoleAppender[CONSOLE] - See also http://logback.qos.ch/codes.html#layoutInsteadOfEncoder for details
07:04:34,138 |-INFO in org.apache.rocketmq.logging.ch.qos.logback.classic.model.processor.LoggerModelHandler - Setting level of logger [org.apache.rocketmq] to ERROR
07:04:34,138 |-INFO in org.apache.rocketmq.logging.ch.qos.logback.classic.model.processor.LoggerModelHandler - Setting additivity of logger [org.apache.rocketmq] to false
07:04:34,138 |-INFO in org.apache.rocketmq.logging.ch.qos.logback.core.model.processor.AppenderRefModelHandler - Attaching appender named [CONSOLE] to Logger[org.apache.rocketmq]
07:04:34,140 |-INFO in org.apache.rocketmq.logging.ch.qos.logback.classic.model.processor.RootLoggerModelHandler - Setting level of ROOT logger to ERROR
07:04:34,140 |-INFO in org.apache.rocketmq.logging.ch.qos.logback.core.model.processor.AppenderRefModelHandler - Attaching appender named [CONSOLE] to Logger[ROOT]
07:04:34,140 |-INFO in org.apache.rocketmq.logging.ch.qos.logback.core.model.processor.DefaultProcessor@646c872a - End of configuration.
07:04:34,144 |-INFO in org.apache.rocketmq.common.logging.JoranConfiguratorExt@1d9bd4d6 - Registering current configuration as safe fallback point

Tests run: 2, Failures: 1, Errors: 0, Skipped: 1, Time elapsed: 9.313 sec <<< FAILURE! - in org.apache.rocketmq.broker.subscription.SubscriptionGroupManagerTest
testContainsSubscriptionGroup(org.apache.rocketmq.broker.subscription.SubscriptionGroupManagerTest)  Time elapsed: 8.293 sec  <<< FAILURE!
org.junit.ComparisonFailure:

Expecting value to be true but was false expected:<[tru]e> but was:<[fals]e>

Running org.apache.rocketmq.broker.processor.ConsumerManageProcessorTest
07:04:39,635 |-INFO in org.apache.rocketmq.logging.ch.qos.logback.classic.LoggerContext[default] - This is logback-classic version 1.3.5-rocketmq
07:04:39,680 |-INFO in org.apache.rocketmq.logging.ch.qos.logback.classic.LoggerContext[default] - Found resource [rmq.logback-test.xml] at [file:/testbed/broker/target/test-classes/rmq.logback-test.xml]
07:04:40,594 |-INFO in org.apache.rocketmq.logging.ch.qos.logback.core.model.processor.AppenderModelHandler - Processing appender named [CONSOLE]
07:04:40,594 |-INFO in org.apache.rocketmq.logging.ch.qos.logback.core.model.processor.AppenderModelHandler - About to instantiate appender of type [org.apache.rocketmq.logging.ch.qos.logback.core.ConsoleAppender]
07:04:40,738 |-WARN in org.apache.rocketmq.logging.ch.qos.logback.core.ConsoleAppender[CONSOLE] - This appender no longer admits a layout as a sub-component, set an encoder instead.
07:04:40,738 |-WARN in org.apache.rocketmq.logging.ch.qos.logback.core.ConsoleAppender[CONSOLE] - To ensure compatibility, wrapping your layout in LayoutWrappingEncoder.
07:04:40,738 |-WARN in org.apache.rocketmq.logging.ch.qos.logback.core.ConsoleAppender[CONSOLE] - See also http://logback.qos.ch/codes.html#layoutInsteadOfEncoder for details
07:04:40,740 |-INFO in org.apache.rocketmq.logging.ch.qos.logback.classic.model.processor.LoggerModelHandler - Setting level of logger [org.apache.rocketmq] to ERROR
07:04:40,740 |-INFO in org.apache.rocketmq.logging.ch.qos.logback.classic.model.processor.LoggerModelHandler - Setting additivity of logger [org.apache.rocketmq] to false
07:04:40,740 |-INFO in org.apache.rocketmq.logging.ch.qos.logback.core.model.processor.AppenderRefModelHandler - Attaching appender named [CONSOLE] to Logger[org.apache.rocketmq]
07:04:40,741 |-INFO in org.apache.rocketmq.logging.ch.qos.logback.classic.model.processor.RootLoggerModelHandler - Setting level of ROOT logger to ERROR
07:04:40,741 |-INFO in org.apache.rocketmq.logging.ch.qos.logback.core.model.processor.AppenderRefModelHandler - Attaching appender named [CONSOLE] to Logger[ROOT]
07:04:40,741 |-INFO in org.apache.rocketmq.logging.ch.qos.logback.core.model.processor.DefaultProcessor@6deee370 - End of configuration.
07:04:40,742 |-INFO in org.apache.rocketmq.common.logging.JoranConfiguratorExt@49c17ba4 - Registering current configuration as safe fallback point

Tests run: 2, Failures: 1, Errors: 0, Skipped: 1, Time elapsed: 9.689 sec <<< FAILURE! - in org.apache.rocketmq.broker.processor.ConsumerManageProcessorTest
testUpdateConsumerOffset_GroupNotExist(org.apache.rocketmq.broker.processor.ConsumerManageProcessorTest)  Time elapsed: 8.851 sec  <<< FAILURE!
org.junit.ComparisonFailure: expected:<[26]> but was:<[0]>


Results :

Failed tests:
  ConsumerManageProcessorTest.testUpdateConsumerOffset_GroupNotExist:85 expected:<[26]> but was:<[0]>
  SubscriptionGroupManagerTest.testContainsSubscriptionGroup:90
Expecting value to be true but was false expected:<[tru]e> but was:<[fals]e>

Tests run: 4, Failures: 2, Errors: 0, Skipped: 2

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
Both fail for the issue's reason (surefire stops at the first failure in each class). Now the fix.
~~~

#### 14. edit

~~~
{
 "path": "broker/src/main/java/org/apache/rocketmq/broker/processor/ConsumerManageProcessor.java",
 "old": "            response.setRemark(\"Topic \" + topic + \" not exist!\");\n            return response;\n        }\n\n        if (queueId == null) {",
 "new": "            response.setRemark(\"Topic \" + topic + \" not exist!\");\n            return response;\n        }\n\n        // Reject offsets of deleted groups, otherwise clients still online would leave dirty offsets behind\n        if (!this.brokerController.getSubscriptionGroupManager().containsSubscriptionGroup(group)) {\n            response.setCode(ResponseCode.SUBSCRIPTION_GROUP_NOT_EXIST);\n            response.setRemark(\"Group \" + group + \" not exist!\");\n            return response;\n        }\n\n        if (queueId == null) {"
}
~~~

**Result 14**

~~~
Edited broker/src/main/java/org/apache/rocketmq/broker/processor/ConsumerManageProcessor.java (1 replacement(s)).
~~~

#### 15. edit

~~~
{
 "path": "broker/src/main/java/org/apache/rocketmq/broker/subscription/LmqSubscriptionGroupManager.java",
 "old": "        super.updateSubscriptionGroupConfig(config);\n    }\n",
 "new": "        super.updateSubscriptionGroupConfig(config);\n    }\n\n    @Override\n    public boolean containsSubscriptionGroup(String group) {\n        if (MixAll.isLmq(group)) {\n            return true;\n        }\n        return super.containsSubscriptionGroup(group);\n    }\n"
}
~~~

**Result 15**

~~~
Edited broker/src/main/java/org/apache/rocketmq/broker/subscription/LmqSubscriptionGroupManager.java (1 replacement(s)).
~~~

#### 16. edit

~~~
{
 "path": "broker/src/main/java/org/apache/rocketmq/broker/subscription/RocksDBLmqSubscriptionGroupManager.java",
 "old": "        super.updateSubscriptionGroupConfig(config);\n    }\n",
 "new": "        super.updateSubscriptionGroupConfig(config);\n    }\n\n    @Override\n    public boolean containsSubscriptionGroup(String group) {\n        if (MixAll.isLmq(group)) {\n            return true;\n        }\n        return super.containsSubscriptionGroup(group);\n    }\n"
}
~~~

**Result 16**

~~~
Edited broker/src/main/java/org/apache/rocketmq/broker/subscription/RocksDBLmqSubscriptionGroupManager.java (1 replacement(s)).
~~~

#### 17. bash

~~~
{
 "command": "cd /testbed; mvn -o -q -pl broker -am -DfailIfNoTests=false -Dtest='ConsumerManageProcessorTest,SubscriptionGroupManagerTest,ForbiddenTest,AdminBrokerProcessorTest,Lmq*Test,PullMessageProcessorTest,*OffsetManagerTest' test 2>&1 | grep -E \"Tests run|FAIL|ERROR\\]|Failed|Test\\.\" | tail -40; git status --short; git diff pom.xml | head -30",
 "timeout_s": 1800
}
~~~

#### 18. bash

~~~
cd /testbed; grep -rnE "updateConsumeOffset|OffsetStore\(\)\.updateOffset|\.persist\(|resetOffsetByTimestampOld|cloneGroupOffset" --include=*.java test/src tools/src/main | cut -c1-200 | head -30
~~~

**Result 17**

~~~
exit code 0, 367.1s
	at org.apache.rocketmq.broker.processor.AdminBrokerProcessorTest.testUpdateAndCreateTopic(AdminBrokerProcessorTest.java:274)
	at org.apache.rocketmq.broker.processor.AdminBrokerProcessorTest.testUpdateAndCreateTopicInRocksdb(AdminBrokerProcessorTest.java:258)
07:11:02.429 [main] ERROR RocketmqRemoting - Failed field [defaultTopic] decoding
	at org.apache.rocketmq.broker.processor.AdminBrokerProcessorTest.testUpdateAndCreateTopic(AdminBrokerProcessorTest.java:279)
	at org.apache.rocketmq.broker.processor.AdminBrokerProcessorTest.testUpdateAndCreateTopicInRocksdb(AdminBrokerProcessorTest.java:258)
07:11:02.786 [main] ERROR RocketmqRemoting - Failed field [defaultTopic] decoding
	at org.apache.rocketmq.broker.processor.AdminBrokerProcessorTest.testUpdateAndCreateTopic(AdminBrokerProcessorTest.java:266)
07:11:02.789 [main] ERROR RocketmqRemoting - Failed field [defaultTopic] decoding
	at org.apache.rocketmq.broker.processor.AdminBrokerProcessorTest.testUpdateAndCreateTopic(AdminBrokerProcessorTest.java:266)
07:11:02.792 [main] ERROR RocketmqRemoting - Failed field [defaultTopic] decoding
	at org.apache.rocketmq.broker.processor.AdminBrokerProcessorTest.testUpdateAndCreateTopic(AdminBrokerProcessorTest.java:266)
07:11:02.794 [main] ERROR RocketmqRemoting - Failed field [defaultTopic] decoding
	at org.apache.rocketmq.broker.processor.AdminBrokerProcessorTest.testUpdateAndCreateTopic(AdminBrokerProcessorTest.java:266)
07:11:02.795 [main] ERROR RocketmqRemoting - Failed field [defaultTopic] decoding
	at org.apache.rocketmq.broker.processor.AdminBrokerProcessorTest.testUpdateAndCreateTopic(AdminBrokerProcessorTest.java:266)
07:11:02.796 [main] ERROR RocketmqRemoting - Failed field [defaultTopic] decoding
	at org.apache.rocketmq.broker.processor.AdminBrokerProcessorTest.testUpdateAndCreateTopic(AdminBrokerProcessorTest.java:266)
07:11:02.798 [main] ERROR RocketmqRemoting - Failed field [defaultTopic] decoding
	at org.apache.rocketmq.broker.processor.AdminBrokerProcessorTest.testUpdateAndCreateTopic(AdminBrokerProcessorTest.java:266)
07:11:02.800 [main] ERROR RocketmqRemoting - Failed field [defaultTopic] decoding
	at org.apache.rocketmq.broker.processor.AdminBrokerProcessorTest.testUpdateAndCreateTopic(AdminBrokerProcessorTest.java:274)
07:11:02.801 [main] ERROR RocketmqRemoting - Failed field [defaultTopic] decoding
	at org.apache.rocketmq.broker.processor.AdminBrokerProcessorTest.testUpdateAndCreateTopic(AdminBrokerProcessorTest.java:279)
	at org.apache.rocketmq.broker.processor.AdminBrokerProcessorTest.testDeleteUser(AdminBrokerProcessorTest.java:763)
Tests run: 44, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 11.786 sec - in org.apache.rocketmq.broker.processor.AdminBrokerProcessorTest
  ConsumerManageProcessorTest.testUpdateConsumerOffset_LmqGroup:121 ? UnfinishedStubbing
Tests run: 72, Failures: 0, Errors: 1, Skipped: 1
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
 M broker/src/main/java/org/apache/rocketmq/broker/processor/ConsumerManageProcessor.java
 M broker/src/main/java/org/apache/rocketmq/broker/subscription/LmqSubscriptionGroupManager.java
 M broker/src/main/java/org/apache/rocketmq/broker/subscription/RocksDBLmqSubscriptionGroupManager.java
 M broker/src/test/java/org/apache/rocketmq/broker/processor/ConsumerManageProcessorTest.java
 M broker/src/test/java/org/apache/rocketmq/broker/subscription/SubscriptionGroupManagerTest.java
 M pom.xml
diff --git a/pom.xml b/pom.xml
index 6307ae18f..8507c2e1a 100644
--- a/pom.xml
+++ b/pom.xml
@@ -394,7 +394,7 @@
                     <forkCount>1</forkCount>
                     <reuseForks>true</reuseForks>
                     <excludes>
-                        <exclude>**/IT*.java</exclude>
+<exclude>**/IT*.java</exclude><exclude>%regex[.*MixCommitlogTest.*]</exclude>
                     </excludes>
                 </configuration>
             </plugin>

~~~

**Result 18**

~~~
exit code 0, 0.4s
tools/src/main/java/org/apache/rocketmq/tools/command/offset/ResetOffsetByTimeOldCommand.java:42:            defaultMQAdminExt.resetOffsetByTimestampOld(consumerGroup, topic, timestamp, force);
tools/src/main/java/org/apache/rocketmq/tools/command/offset/SkipAccumulationSubCommand.java:82:                    List<RollbackStats> rollbackStatsList = defaultMQAdminExt.resetOffsetByTimestampOld(
tools/src/main/java/org/apache/rocketmq/tools/command/offset/CloneGroupOffsetCommand.java:36:        return "cloneGroupOffset";
tools/src/main/java/org/apache/rocketmq/tools/command/offset/CloneGroupOffsetCommand.java:92:                        defaultMQAdminExt.updateConsumeOffset(addr, destGroup, mq, offset);
tools/src/main/java/org/apache/rocketmq/tools/admin/DefaultMQAdminExtImpl.java:803:    public List<RollbackStats> resetOffsetByTimestampOld(String consumerGroup, String topic, long timestamp,
tools/src/main/java/org/apache/rocketmq/tools/admin/DefaultMQAdminExtImpl.java:814:                rollbackStatsList.addAll(resetOffsetByTimestampOld(addr, topicRouteMap.get(bd.getBrokerName()), consu
tools/src/main/java/org/apache/rocketmq/tools/admin/DefaultMQAdminExtImpl.java:820:    private List<RollbackStats> resetOffsetByTimestampOld(String brokerAddr, QueueData queueData, String consumerGrou
tools/src/main/java/org/apache/rocketmq/tools/admin/DefaultMQAdminExtImpl.java:865:                this.resetOffsetByTimestampOld(consumerGroup, topic, timestamp, true);
tools/src/main/java/org/apache/rocketmq/tools/admin/DefaultMQAdminExtImpl.java:907:                                        resetOffsetByTimestampOld(addr, topicRouteMap.get(bd.getBrokerName()), group,
tools/src/main/java/org/apache/rocketmq/tools/admin/DefaultMQAdminExtImpl.java:910:                                        logger.error(MessageFormat.format("resetOffsetByTimestampOld error. addr={0},
tools/src/main/java/org/apache/rocketmq/tools/admin/DefaultMQAdminExtImpl.java:1569:    public void cloneGroupOffset(String srcGroup, String destGroup, String topic,
tools/src/main/java/org/apache/rocketmq/tools/admin/DefaultMQAdminExtImpl.java:1577:                this.mqClientInstance.getMQClientAPIImpl().cloneGroupOffset(addr, srcGroup, destGroup, topic, isOffl
tools/src/main/java/org/apache/rocketmq/tools/admin/DefaultMQAdminExtImpl.java:1718:    public void updateConsumeOffset(String brokerAddr, String consumeGroup, MessageQueue mq,
tools/src/main/java/org/apache/rocketmq/tools/admin/MQAdminExt.java:222:    List<RollbackStats> resetOffsetByTimestampOld(String consumerGroup, String topic, long timestamp, boolean force)
tools/src/main/java/org/apache/rocketmq/tools/admin/MQAdminExt.java:297:    void cloneGroupOffset(String srcGroup, String destGroup, String topic, boolean isOffline) throws RemotingException,
tools/src/main/java/org/apache/rocketmq/tools/admin/MQAdminExt.java:330:    void updateConsumeOffset(String brokerAddr, String consumeGroup, MessageQueue mq,
tools/src/main/java/org/apache/rocketmq/tools/admin/DefaultMQAdminExt.java:445:    public List<RollbackStats> resetOffsetByTimestampOld(String consumerGroup, String topic, long timestamp,
tools/src/main/java/org/apache/rocketmq/tools/admin/DefaultMQAdminExt.java:448:        return defaultMQAdminExtImpl.resetOffsetByTimestampOld(consumerGroup, topic, timestamp, force);
tools/src/main/java/org/apache/rocketmq/tools/admin/DefaultMQAdminExt.java:600:    public void cloneGroupOffset(String srcGroup, String destGroup, String topic,
tools/src/main/java/org/apache/rocketmq/tools/admin/DefaultMQAdminExt.java:603:        this.defaultMQAdminExtImpl.cloneGroupOffset(srcGroup, destGroup, topic, isOffline);
tools/src/main/java/org/apache/rocketmq/tools/admin/DefaultMQAdminExt.java:692:    public void updateConsumeOffset(String brokerAddr, String consumeGroup, MessageQueue mq,
tools/src/main/java/org/apache/rocketmq/tools/admin/DefaultMQAdminExt.java:694:        this.defaultMQAdminExtImpl.updateConsumeOffset(brokerAddr, consumeGroup, mq, offset);

~~~

**Assistant**

~~~
The only error is in my test: it constructs managers, which call the spy, inside `when(...).thenReturn(...)`. I'll build them first and rerun.
~~~

#### 19. edit

~~~
{
 "path": "broker/src/test/java/org/apache/rocketmq/broker/processor/ConsumerManageProcessorTest.java",
 "old": "        when(brokerController.getTopicConfigManager()).thenReturn(new LmqTopicConfigManager(brokerController));\n        when(brokerController.getSubscriptionGroupManager()).thenReturn(new LmqSubscriptionGroupManager(brokerController));\n        when(brokerController.getConsumerOffsetManager()).thenReturn(new LmqConsumerOffsetManager(brokerController));\n",
 "new": "        LmqTopicConfigManager topicConfigManager = new LmqTopicConfigManager(brokerController);\n        LmqSubscriptionGroupManager subscriptionGroupManager = new LmqSubscriptionGroupManager(brokerController);\n        LmqConsumerOffsetManager consumerOffsetManager = new LmqConsumerOffsetManager(brokerController);\n        when(brokerController.getTopicConfigManager()).thenReturn(topicConfigManager);\n        when(brokerController.getSubscriptionGroupManager()).thenReturn(subscriptionGroupManager);\n        when(brokerController.getConsumerOffsetManager()).thenReturn(consumerOffsetManager);\n"
}
~~~

**Result 19**

~~~
Edited broker/src/test/java/org/apache/rocketmq/broker/processor/ConsumerManageProcessorTest.java (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 20. bash

~~~
{
 "command": "cd /testbed; mvn -o -pl broker -am -DfailIfNoTests=false -Dtest='ConsumerManageProcessorTest,SubscriptionGroupManagerTest,ForbiddenTest,AdminBrokerProcessorTest,Lmq*Test,PullMessageProcessorTest,*OffsetManagerTest' test 2>&1 | grep -E \"^Tests run|FAIL|^\\[ERROR\\]|Failed tests|BUILD|checkstyle.*WARN\" | tail -40",
 "timeout_s": 1800
}
~~~

**Result 20**

~~~
exit code 0, 355.9s
Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 13.364 sec - in org.apache.rocketmq.broker.offset.BroadcastOffsetManagerTest
Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 4.444 sec - in org.apache.rocketmq.broker.offset.LmqConsumerOffsetManagerTest
Tests run: 3, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 7.545 sec - in org.apache.rocketmq.broker.offset.ConsumerOffsetManagerTest
Tests run: 3, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 9.346 sec - in org.apache.rocketmq.broker.offset.RocksDBConsumerOffsetManagerTest
Tests run: 4, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 11.45 sec - in org.apache.rocketmq.broker.subscription.SubscriptionGroupManagerTest
Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 4.772 sec - in org.apache.rocketmq.broker.subscription.ForbiddenTest
Tests run: 5, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 8.919 sec - in org.apache.rocketmq.broker.processor.ConsumerManageProcessorTest
Tests run: 10, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 9.761 sec - in org.apache.rocketmq.broker.processor.PullMessageProcessorTest
Tests run: 44, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 12.522 sec - in org.apache.rocketmq.broker.processor.AdminBrokerProcessorTest
Tests run: 74, Failures: 0, Errors: 0, Skipped: 0
[INFO] BUILD SUCCESS

~~~

**Assistant**

~~~
`updateConsumerOffset` now returns `SUBSCRIPTION_GROUP_NOT_EXIST` when the consumer group doesn't exist on the broker, and it doesn't store the offset. A client still online after `deleteSubscriptionGroup` can no longer bring back dirty offsets through this command. The new tests and the related existing broker tests pass (74 in total); I didn't run the full test suite or the integration tests.

**Changes**
- **`ConsumerManageProcessor`**: the group check comes right after the topic check, so a missing topic is still reported as `TOPIC_NOT_EXIST` first. A missing or empty group name is also rejected.
- **`LmqSubscriptionGroupManager` and `RocksDBLmqSubscriptionGroupManager`**: `containsSubscriptionGroup` now returns true for `%LMQ%` groups. These groups are never stored in the group table, so the new check would otherwise have rejected every valid LMQ offset commit. The LMQ topic managers already treat topics this way.

The tests I added cover a group that never existed, a deleted group, a missing group name, and LMQ groups with both storage types.

**Behaviour to know about**
- **Admin tools:** tools that use this command, such as `cloneGroupOffset` with a destination group that doesn't exist yet, now get an error instead of silently writing offsets. The group has to be created first.
- **LMQ offset resets:** the admin offset reset uses the same group lookup, so it no longer rejects LMQ groups as non-existent.
- **Auto-created groups:** if `autoCreateSubscriptionGroup` is on, a client that is still online can recreate the deleted group by pulling messages, and its offsets are then accepted again.
- **Static topics:** if the commit is forwarded to another broker that lacks the group, the offset is still rejected. The client sees `SYSTEM_ERROR` though, because the existing forwarding code turns any remote error into that.
- **Other commit paths:** I only changed this command. For example, the ack path in `AckMessageProcessor` also commits offsets, and I left it as it was.
~~~

Session completed.
