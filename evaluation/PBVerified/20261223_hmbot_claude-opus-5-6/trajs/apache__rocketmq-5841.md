# apache__rocketmq-5841

Local evaluation result: resolved.

Submitted patch SHA-256: `0cf4c7bb988826247d1d98478c256b780a203033c9612e1f71154bf14297eb3f`

## Submitted run

Claude Code 2.1.355 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
cd /testbed; git log --oneline | head -3; git status --short; grep -rn "ILLEGAL_POLLING_TIME\|ILLEGAL_PILLING" --include=*.java --include=*.md . ; grep -rn "getClientVersion\|CLIENT_VERSION" --include=*.java proxy | head -40; cat proxy/src/main/java/org/apache/rocketmq/proxy/grpc/v2/consumer/ReceiveMessageActivity.java
~~~

**Result 1**

~~~
exit code 0, 1.1s
98ebcef71 [ISSUE #5704] Optimize nameserver start when enableControllerInNamesrv of NamesrvConfig is false (#5707)
574472163 fix codecov url in README (#5833)
5f8ea7f22 Remove bazel-compile from required status checks (#5765)
 M pom.xml
./proxy/src/main/java/org/apache/rocketmq/proxy/grpc/v2/consumer/ReceiveMessageActivity.java:88:                    writer.writeAndComplete(ctx, Code.ILLEGAL_POLLING_TIME, "The deadline time remaining is not enough" +
proxy/src/main/java/org/apache/rocketmq/proxy/common/ContextVariable.java:26:    public static final String CLIENT_VERSION = "client-version";
proxy/src/main/java/org/apache/rocketmq/proxy/common/ProxyContext.java:99:        this.withVal(ContextVariable.CLIENT_VERSION, clientVersion);
proxy/src/main/java/org/apache/rocketmq/proxy/common/ProxyContext.java:103:    public String getClientVersion() {
proxy/src/main/java/org/apache/rocketmq/proxy/common/ProxyContext.java:104:        return this.getVal(ContextVariable.CLIENT_VERSION);
proxy/src/main/java/org/apache/rocketmq/proxy/grpc/interceptor/AuthenticationInterceptor.java:62:                            .clientVersion(InterceptorConstants.METADATA.get(Context.current()).get(InterceptorConstants.CLIENT_VERSION))
proxy/src/main/java/org/apache/rocketmq/proxy/grpc/interceptor/InterceptorConstants.java:53:    public static final Metadata.Key<String> CLIENT_VERSION
proxy/src/main/java/org/apache/rocketmq/proxy/grpc/v2/GrpcMessagingApplication.java:175:            .setClientVersion(getDefaultStringMetadataInfo(headers, InterceptorConstants.CLIENT_VERSION))
proxy/src/main/java/org/apache/rocketmq/proxy/grpc/v2/client/ClientActivity.java:288:        ClientChannelInfo clientChannelInfo = new ClientChannelInfo(channel, clientId, languageCode, parseClientVersion(ctx.getClientVersion()));
proxy/src/main/java/org/apache/rocketmq/proxy/grpc/v2/client/ClientActivity.java:303:        ClientChannelInfo clientChannelInfo = new ClientChannelInfo(channel, clientId, languageCode, parseClientVersion(ctx.getClientVersion()));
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
package org.apache.rocketmq.proxy.grpc.v2.consumer;

import apache.rocketmq.v2.Code;
import apache.rocketmq.v2.FilterExpression;
import apache.rocketmq.v2.ReceiveMessageRequest;
import apache.rocketmq.v2.ReceiveMessageResponse;
import apache.rocketmq.v2.Settings;
import apache.rocketmq.v2.Subscription;
import com.google.protobuf.util.Durations;
import io.grpc.stub.StreamObserver;
import java.util.List;
import org.apache.commons.lang3.StringUtils;
import org.apache.rocketmq.client.consumer.PopStatus;
import org.apache.rocketmq.common.constant.ConsumeInitMode;
import org.apache.rocketmq.common.message.MessageConst;
import org.apache.rocketmq.common.message.MessageExt;
import org.apache.rocketmq.proxy.common.MessageReceiptHandle;
import org.apache.rocketmq.proxy.common.ProxyContext;
import org.apache.rocketmq.proxy.config.ConfigurationManager;
import org.apache.rocketmq.proxy.config.ProxyConfig;
import org.apache.rocketmq.proxy.grpc.v2.AbstractMessingActivity;
import org.apache.rocketmq.proxy.grpc.v2.channel.GrpcChannelManager;
import org.apache.rocketmq.proxy.grpc.v2.common.GrpcClientSettingsManager;
import org.apache.rocketmq.proxy.grpc.v2.common.GrpcConverter;
import org.apache.rocketmq.proxy.processor.MessagingProcessor;
import org.apache.rocketmq.proxy.processor.QueueSelector;
import org.apache.rocketmq.proxy.processor.ReceiptHandleProcessor;
import org.apache.rocketmq.proxy.service.route.AddressableMessageQueue;
import org.apache.rocketmq.proxy.service.route.MessageQueueSelector;
import org.apache.rocketmq.proxy.service.route.MessageQueueView;
import org.apache.rocketmq.remoting.protocol.filter.FilterAPI;
import org.apache.rocketmq.remoting.protocol.heartbeat.SubscriptionData;

public class ReceiveMessageActivity extends AbstractMessingActivity {
    protected ReceiptHandleProcessor receiptHandleProcessor;

    public ReceiveMessageActivity(MessagingProcessor messagingProcessor, ReceiptHandleProcessor receiptHandleProcessor,
        GrpcClientSettingsManager grpcClientSettingsManager, GrpcChannelManager grpcChannelManager) {
        super(messagingProcessor, grpcClientSettingsManager, grpcChannelManager);
        this.receiptHandleProcessor = receiptHandleProcessor;
    }

    public void receiveMessage(ProxyContext ctx, ReceiveMessageRequest request,
        StreamObserver<ReceiveMessageResponse> responseObserver) {
        ReceiveMessageResponseStreamWriter writer = createWriter(ctx, responseObserver);

        try {
            Settings settings = this.grpcClientSettingsManager.getClientSettings(ctx);
            Subscription subscription = settings.getSubscription();
            boolean fifo = subscription.getFifo();
            int maxAttempts = settings.getBackoffPolicy().getMaxAttempts();
            ProxyConfig config = ConfigurationManager.getProxyConfig();

            Long timeRemaining = ctx.getRemainingMs();
            long pollingTime;
            if (request.hasLongPollingTimeout()) {
                pollingTime = Durations.toMillis(request.getLongPollingTimeout());
            } else {
                pollingTime = timeRemaining - Durations.toMillis(settings.getRequestTimeout()) / 2;
            }
            if (pollingTime < config.getGrpcClientConsumerMinLongPollingTimeoutMillis()) {
                pollingTime = config.getGrpcClientConsumerMinLongPollingTimeoutMillis();
            }
            if (pollingTime > config.getGrpcClientConsumerMaxLongPollingTimeoutMillis()) {
                pollingTime = config.getGrpcClientConsumerMaxLongPollingTimeoutMillis();
            }

            if (pollingTime > timeRemaining) {
                if (timeRemaining >= config.getGrpcClientConsumerMinLongPollingTimeoutMillis()) {
                    pollingTime = timeRemaining;
                } else {
                    writer.writeAndComplete(ctx, Code.ILLEGAL_POLLING_TIME, "The deadline time remaining is not enough" +
                        " for polling, please check network condition");
                    return;
                }
            }

            validateTopicAndConsumerGroup(request.getMessageQueue().getTopic(), request.getGroup());
            String topic = GrpcConverter.getInstance().wrapResourceWithNamespace(request.getMessageQueue().getTopic());
            String group = GrpcConverter.getInstance().wrapResourceWithNamespace(request.getGroup());

            long actualInvisibleTime = Durations.toMillis(request.getInvisibleDuration());
            ProxyConfig proxyConfig = ConfigurationManager.getProxyConfig();
            if (proxyConfig.isEnableProxyAutoRenew() && request.getAutoRenew()) {
                actualInvisibleTime = proxyConfig.getRenewSliceTimeMillis();
            } else {
                validateInvisibleTime(actualInvisibleTime,
                    ConfigurationManager.getProxyConfig().getMinInvisibleTimeMillsForRecv());
            }

            FilterExpression filterExpression = request.getFilterExpression();
            SubscriptionData subscriptionData;
            try {
                subscriptionData = FilterAPI.build(topic, filterExpression.getExpression(),
                    GrpcConverter.getInstance().buildExpressionType(filterExpression.getType()));
            } catch (Exception e) {
                writer.writeAndComplete(ctx, Code.ILLEGAL_FILTER_EXPRESSION, e.getMessage());
                return;
            }

            this.messagingProcessor.popMessage(
                    ctx,
                    new ReceiveMessageQueueSelector(
                        request.getMessageQueue().getBroker().getName()
                    ),
                    group,
                    topic,
                    request.getBatchSize(),
                    actualInvisibleTime,
                    pollingTime,
                    ConsumeInitMode.MAX,
                    subscriptionData,
                    fifo,
                    new PopMessageResultFilterImpl(maxAttempts),
                    timeRemaining
                ).thenAccept(popResult -> {
                    if (proxyConfig.isEnableProxyAutoRenew() && request.getAutoRenew()) {
                        if (PopStatus.FOUND.equals(popResult.getPopStatus())) {
                            List<MessageExt> messageExtList = popResult.getMsgFoundList();
                            for (MessageExt messageExt : messageExtList) {
                                String receiptHandle = messageExt.getProperty(MessageConst.PROPERTY_POP_CK);
                                if (receiptHandle != null) {
                                    MessageReceiptHandle messageReceiptHandle =
                                        new MessageReceiptHandle(group, topic, messageExt.getQueueId(), receiptHandle, messageExt.getMsgId(),
                                            messageExt.getQueueOffset(), messageExt.getReconsumeTimes());
                                    receiptHandleProcessor.addReceiptHandle(grpcChannelManager.getChannel(ctx.getClientID()), group, messageExt.getMsgId(), receiptHandle, messageReceiptHandle);
                                }
                            }
                        }
                    }
                    writer.writeAndComplete(ctx, request, popResult);
                })
                .exceptionally(t -> {
                    writer.writeAndComplete(ctx, request, t);
                    return null;
                });
        } catch (Throwable t) {
            writer.writeAndComplete(ctx, request, t);
        }
    }

    protected ReceiveMessageResponseStreamWriter createWriter(ProxyContext ctx,
        StreamObserver<ReceiveMessageResponse> responseObserver) {
        return new ReceiveMessageResponseStreamWriter(
            this.messagingProcessor,
            responseObserver
        );
    }

    protected static class ReceiveMessageQueueSelector implements QueueSelector {

        private final String brokerName;

        public ReceiveMessageQueueSelector(String brokerName) {
            this.brokerName = brokerName;
        }

        @Override
        public AddressableMessageQueue select(ProxyContext ctx, MessageQueueView messageQueueView) {
            try {
                AddressableMessageQueue addressableMessageQueue = null;
                MessageQueueSelector messageQueueSelector = messageQueueView.getReadSelector();

                if (StringUtils.isNotBlank(brokerName)) {
                    addressableMessageQueue = messageQueueSelector.getQueueByBrokerName(brokerName);
                }

                if (addressableMessageQueue == null) {
                    addressableMessageQueue = messageQueueSelector.selectOne(true);
                }
                return addressableMessageQueue;
            } catch (Throwable t) {
                return null;
            }
        }
    }
}

~~~

#### 2. bash

~~~
cd /testbed; cat proxy/src/test/java/org/apache/rocketmq/proxy/grpc/v2/consumer/ReceiveMessageActivityTest.java proxy/src/test/java/org/apache/rocketmq/proxy/grpc/v2/BaseActivityTest.java; cat proxy/src/main/java/org/apache/rocketmq/proxy/common/ProxyContext.java; git log --oneline -8 -- proxy/src/main/java/org/apache/rocketmq/proxy/grpc/v2/consumer/ReceiveMessageActivity.java
~~~

**Result 2**

~~~
exit code 0, 0.3s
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

package org.apache.rocketmq.proxy.grpc.v2.consumer;

import apache.rocketmq.v2.Code;
import apache.rocketmq.v2.FilterExpression;
import apache.rocketmq.v2.FilterType;
import apache.rocketmq.v2.MessageQueue;
import apache.rocketmq.v2.ReceiveMessageRequest;
import apache.rocketmq.v2.ReceiveMessageResponse;
import apache.rocketmq.v2.Resource;
import apache.rocketmq.v2.Settings;
import com.google.protobuf.util.Durations;
import io.grpc.stub.ServerCallStreamObserver;
import io.grpc.stub.StreamObserver;
import java.util.ArrayList;
import java.util.Collections;
import java.util.HashMap;
import java.util.List;
import java.util.concurrent.CompletableFuture;
import org.apache.rocketmq.client.consumer.PopResult;
import org.apache.rocketmq.client.consumer.PopStatus;
import org.apache.rocketmq.common.MixAll;
import org.apache.rocketmq.common.constant.PermName;
import org.apache.rocketmq.proxy.common.ProxyContext;
import org.apache.rocketmq.proxy.config.ConfigurationManager;
import org.apache.rocketmq.proxy.grpc.v2.BaseActivityTest;
import org.apache.rocketmq.proxy.service.route.AddressableMessageQueue;
import org.apache.rocketmq.proxy.service.route.MessageQueueView;
import org.apache.rocketmq.remoting.protocol.route.BrokerData;
import org.apache.rocketmq.remoting.protocol.route.QueueData;
import org.apache.rocketmq.remoting.protocol.route.TopicRouteData;
import org.junit.Before;
import org.junit.Test;
import org.mockito.ArgumentCaptor;

import static org.junit.Assert.assertEquals;
import static org.junit.Assert.assertNotEquals;
import static org.mockito.ArgumentMatchers.any;
import static org.mockito.ArgumentMatchers.anyBoolean;
import static org.mockito.ArgumentMatchers.anyInt;
import static org.mockito.ArgumentMatchers.anyLong;
import static org.mockito.ArgumentMatchers.anyString;
import static org.mockito.Mockito.doNothing;
import static org.mockito.Mockito.mock;
import static org.mockito.Mockito.when;

public class ReceiveMessageActivityTest extends BaseActivityTest {

    protected static final String BROKER_NAME = "broker";
    protected static final String CLUSTER_NAME = "cluster";
    protected static final String BROKER_ADDR = "127.0.0.1:10911";
    private static final String TOPIC = "topic";
    private static final String CONSUMER_GROUP = "consumerGroup";
    private ReceiveMessageActivity receiveMessageActivity;

    @Before
    public void before() throws Throwable {
        super.before();
        ConfigurationManager.getProxyConfig().setGrpcClientConsumerMinLongPollingTimeoutMillis(0);
        this.receiveMessageActivity = new ReceiveMessageActivity(messagingProcessor, receiptHandleProcessor,
            grpcClientSettingsManager, grpcChannelManager);
    }

    @Test
    public void testReceiveMessagePollingTime() {
        StreamObserver<ReceiveMessageResponse> receiveStreamObserver = mock(ServerCallStreamObserver.class);
        ArgumentCaptor<ReceiveMessageResponse> responseArgumentCaptor = ArgumentCaptor.forClass(ReceiveMessageResponse.class);
        doNothing().when(receiveStreamObserver).onNext(responseArgumentCaptor.capture());

        ArgumentCaptor<Long> pollTimeCaptor = ArgumentCaptor.forClass(Long.class);
        when(this.grpcClientSettingsManager.getClientSettings(any())).thenReturn(Settings.newBuilder()
            .setRequestTimeout(Durations.fromSeconds(3))
            .build());
        when(this.messagingProcessor.popMessage(any(), any(), anyString(), anyString(), anyInt(), anyLong(),
            pollTimeCaptor.capture(), anyInt(), any(), anyBoolean(), any(), anyLong()))
            .thenReturn(CompletableFuture.completedFuture(new PopResult(PopStatus.NO_NEW_MSG, Collections.emptyList())));


        ProxyContext context = createContext();
        context.setRemainingMs(1L);
        this.receiveMessageActivity.receiveMessage(
            context,
            ReceiveMessageRequest.newBuilder()
                .setGroup(Resource.newBuilder().setName(CONSUMER_GROUP).build())
                .setMessageQueue(MessageQueue.newBuilder().setTopic(Resource.newBuilder().setName(TOPIC).build()).build())
                .setAutoRenew(true)
                .setFilterExpression(FilterExpression.newBuilder()
                    .setType(FilterType.TAG)
                    .setExpression("*")
                    .build())
                .build(),
            receiveStreamObserver
        );

        assertEquals(Code.MESSAGE_NOT_FOUND, getResponseCodeFromReceiveMessageResponseList(responseArgumentCaptor.getAllValues()));
        assertEquals(0L, pollTimeCaptor.getValue().longValue());
    }

    @Test
    public void testReceiveMessageIllegalFilter() {
        StreamObserver<ReceiveMessageResponse> receiveStreamObserver = mock(ServerCallStreamObserver.class);
        ArgumentCaptor<ReceiveMessageResponse> responseArgumentCaptor = ArgumentCaptor.forClass(ReceiveMessageResponse.class);
        doNothing().when(receiveStreamObserver).onNext(responseArgumentCaptor.capture());

        when(this.grpcClientSettingsManager.getClientSettings(any())).thenReturn(Settings.newBuilder().getDefaultInstanceForType());

        this.receiveMessageActivity.receiveMessage(
            createContext(),

...[5906 characters omitted]...
rokerAddrs = new HashMap<>();
            brokerAddrs.put(MixAll.MASTER_ID, BROKER_ADDR);
            brokerData.setBrokerAddrs(brokerAddrs);
            brokerDatas.add(brokerData);
        }
        topicRouteData.setBrokerDatas(brokerDatas);

        MessageQueueView messageQueueView = new MessageQueueView(TOPIC, topicRouteData);
        ReceiveMessageActivity.ReceiveMessageQueueSelector selector = new ReceiveMessageActivity.ReceiveMessageQueueSelector("");

        AddressableMessageQueue firstSelect = selector.select(ProxyContext.create(), messageQueueView);
        AddressableMessageQueue secondSelect = selector.select(ProxyContext.create(), messageQueueView);
        AddressableMessageQueue thirdSelect = selector.select(ProxyContext.create(), messageQueueView);

        assertEquals(firstSelect, thirdSelect);
        assertNotEquals(firstSelect, secondSelect);

        for (int i = 0; i < 2; i++) {
            ReceiveMessageActivity.ReceiveMessageQueueSelector selectorBrokerName =
                new ReceiveMessageActivity.ReceiveMessageQueueSelector(BROKER_NAME + i);
            assertEquals(BROKER_NAME + i, selectorBrokerName.select(ProxyContext.create(), messageQueueView).getBrokerName());
        }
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

package org.apache.rocketmq.proxy.grpc.v2;

import io.grpc.Metadata;
import java.time.Duration;
import java.util.Random;
import java.util.UUID;
import org.apache.rocketmq.proxy.common.ContextVariable;
import org.apache.rocketmq.proxy.common.ProxyContext;
import org.apache.rocketmq.proxy.config.InitConfigTest;
import org.apache.rocketmq.proxy.grpc.interceptor.InterceptorConstants;
import org.apache.rocketmq.proxy.grpc.v2.channel.GrpcChannelManager;
import org.apache.rocketmq.proxy.grpc.v2.common.GrpcClientSettingsManager;
import org.apache.rocketmq.proxy.processor.MessagingProcessor;
import org.apache.rocketmq.proxy.processor.ReceiptHandleProcessor;
import org.apache.rocketmq.proxy.service.metadata.MetadataService;
import org.apache.rocketmq.proxy.service.relay.ProxyRelayService;
import org.apache.rocketmq.remoting.protocol.header.ExtraInfoUtil;
import org.junit.Ignore;
import org.junit.runner.RunWith;
import org.mockito.junit.MockitoJUnitRunner;

import static org.mockito.Mockito.mock;
import static org.mockito.Mockito.when;

@Ignore
@RunWith(MockitoJUnitRunner.Silent.class)
public class BaseActivityTest extends InitConfigTest {
    protected static final Random RANDOM = new Random();
    protected MessagingProcessor messagingProcessor;
    protected GrpcClientSettingsManager grpcClientSettingsManager;
    protected GrpcChannelManager grpcChannelManager;
    protected ProxyRelayService proxyRelayService;
    protected ReceiptHandleProcessor receiptHandleProcessor;
    protected MetadataService metadataService;

    protected static final String REMOTE_ADDR = "192.168.0.1:8080";
    protected static final String LOCAL_ADDR = "127.0.0.1:8080";
    protected Metadata metadata = new Metadata();

    protected static final String CLIENT_ID = "client-id" + UUID.randomUUID();
    protected static final String JAVA = "JAVA";

    public void before() throws Throwable {
        super.before();
        messagingProcessor = mock(MessagingProcessor.class);
        grpcClientSettingsManager = mock(GrpcClientSettingsManager.class);
        proxyRelayService = mock(ProxyRelayService.class);
        receiptHandleProcessor = mock(ReceiptHandleProcessor.class);
        metadataService = mock(MetadataService.class);

        metadata.put(InterceptorConstants.CLIENT_ID, CLIENT_ID);
        metadata.put(InterceptorConstants.LANGUAGE, JAVA);
        metadata.put(InterceptorConstants.REMOTE_ADDRESS, REMOTE_ADDR);
        metadata.put(InterceptorConstants.LOCAL_ADDRESS, LOCAL_ADDR);
        when(messagingProcessor.getProxyRelayService()).thenReturn(proxyRelayService);
        when(messagingProcessor.getMetadataService()).thenReturn(metadataService);
        grpcChannelManager = new GrpcChannelManager(messagingProcessor.getProxyRelayService(), grpcClientSettingsManager);
    }

    protected ProxyContext createContext() {
        return ProxyContext.create()
            .withVal(ContextVariable.CLIENT_ID, CLIENT_ID)
            .withVal(ContextVariable.LANGUAGE, JAVA)
            .withVal(ContextVariable.REMOTE_ADDRESS, REMOTE_ADDR)
            .withVal(ContextVariable.LOCAL_ADDRESS, LOCAL_ADDR)
            .withVal(ContextVariable.REMAINING_MS, Duration.ofSeconds(10).toMillis());
    }

    protected static String buildReceiptHandle(String topic, long popTime, long invisibleTime) {
        return ExtraInfoUtil.buildExtraInfo(
            RANDOM.nextInt(Integer.MAX_VALUE),
            popTime,
            invisibleTime,
            0,
            topic,
            "brokerName",
            RANDOM.nextInt(8),
            RANDOM.nextInt(Integer.MAX_VALUE)
        );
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

package org.apache.rocketmq.proxy.common;

import io.netty.channel.Channel;
import java.util.HashMap;
import java.util.Map;

public class ProxyContext {
    public static final String INNER_ACTION_PREFIX = "Inner";
    private final Map<String, Object> value = new HashMap<>();

    public static ProxyContext create() {
        return new ProxyContext();
    }

    public static ProxyContext createForInner(String actionName) {
        return create().setAction(INNER_ACTION_PREFIX + actionName);
    }

    public static ProxyContext createForInner(Class<?> clazz) {
        return createForInner(clazz.getSimpleName());
    }

    public Map<String, Object> getValue() {
        return this.value;
    }

    public ProxyContext withVal(String key, Object val) {
        this.value.put(key, val);
        return this;
    }

    public <T> T getVal(String key) {
        return (T) this.value.get(key);
    }

    public ProxyContext setLocalAddress(String localAddress) {
        this.withVal(ContextVariable.LOCAL_ADDRESS, localAddress);
        return this;
    }

    public String getLocalAddress() {
        return this.getVal(ContextVariable.LOCAL_ADDRESS);
    }

    public ProxyContext setRemoteAddress(String remoteAddress) {
        this.withVal(ContextVariable.REMOTE_ADDRESS, remoteAddress);
        return this;
    }

    public String getRemoteAddress() {
        return this.getVal(ContextVariable.REMOTE_ADDRESS);
    }

    public ProxyContext setClientID(String clientID) {
        this.withVal(ContextVariable.CLIENT_ID, clientID);
        return this;
    }

    public String getClientID() {
        return this.getVal(ContextVariable.CLIENT_ID);
    }

    public ProxyContext setChannel(Channel channel) {
        this.withVal(ContextVariable.CHANNEL, channel);
        return this;
    }

    public Channel getChannel() {
        return this.getVal(ContextVariable.CHANNEL);
    }

    public ProxyContext setLanguage(String language) {
        this.withVal(ContextVariable.LANGUAGE, language);
        return this;
    }

    public String getLanguage() {
        return this.getVal(ContextVariable.LANGUAGE);
    }

    public ProxyContext setClientVersion(String clientVersion) {
        this.withVal(ContextVariable.CLIENT_VERSION, clientVersion);
        return this;
    }

    public String getClientVersion() {
        return this.getVal(ContextVariable.CLIENT_VERSION);
    }

    public ProxyContext setRemainingMs(Long remainingMs) {
        this.withVal(ContextVariable.REMAINING_MS, remainingMs);
        return this;
    }

    public Long getRemainingMs() {
        return this.getVal(ContextVariable.REMAINING_MS);
    }

    public ProxyContext setAction(String action) {
        this.withVal(ContextVariable.ACTION, action);
        return this;
    }

    public String getAction() {
        return this.getVal(ContextVariable.ACTION);
    }

}
83c4a8f3f Support long polling in rocketmq proxy in the protocol (#5788)
ec5d3236f invert dependency between remoting and common module (#5503)
be1b7d2a2 [ISSUE #5313] Optimize ReceiptHandleProcessor and GrpcChannelManager (#5275)
cafb31961 [ISSUE #4938, ISSUE #4939] fix the concurrency problems when renew and ack/changeInvisibleTime at the same time; retry renew for a limited times when some error occurred (#4940)
2ac15dd8b change poll time calculate method; init PopMessageResultFilter by maxAttempts directly
ef718d222 [ISSUE #3949] parameter validate
b6a70e298 [ISSUE #3949] add parameter validator
9d4a13686 [ISSUE #3949] for checkstyle

~~~

#### 3. bash

~~~
cd /testbed; git diff; grep -n "parseClientVersion" -A14 proxy/src/main/java/org/apache/rocketmq/proxy/grpc/v2/client/ClientActivity.java | tail -30; cat proxy/pom.xml | sed -n 20,140p; grep -rln "ComparableVersion\|compareVersion\|VersionUtil" --include=*.java .; grep -n "rocketmq-proto" -A2 pom.xml; ls ~/.m2/repository/org/apache/rocketmq/rocketmq-proto; grep -n "ComparableVersion\|maven-artifact" -r --include=pom.xml --include=BUILD.bazel --include=WORKSPACE . ; ls ~/.m2/repository/org/apache/maven/maven-artifact
~~~

**Result 3**

~~~
exit code 0, 0.7s
diff --git a/pom.xml b/pom.xml
index 040f8c5b6..b16d89bfa 100644
--- a/pom.xml
+++ b/pom.xml
@@ -384,7 +384,7 @@
                     <forkCount>1</forkCount>
                     <reuseForks>true</reuseForks>
                     <excludes>
-                        <exclude>**/IT*.java</exclude>
+<exclude>**/IT*.java</exclude><exclude>%regex[.*MixCommitlogTest.*]</exclude>
                     </excludes>
                 </configuration>
             </plugin>
303:        ClientChannelInfo clientChannelInfo = new ClientChannelInfo(channel, clientId, languageCode, parseClientVersion(ctx.getClientVersion()));
304-
305-        this.messagingProcessor.registerConsumer(
306-            ctx,
307-            consumerGroup,
308-            clientChannelInfo,
309-            this.buildConsumeType(clientType),
310-            MessageModel.CLUSTERING,
311-            ConsumeFromWhere.CONSUME_FROM_LAST_OFFSET,
312-            this.buildSubscriptionDataSet(subscriptionEntryList),
313-            updateSubscription
314-        );
315-        return channel;
316-    }
317-
318:    private int parseClientVersion(String clientVersionStr) {
319-        int clientVersion = MQVersion.CURRENT_VERSION;
320-        if (!StringUtils.isEmpty(clientVersionStr)) {
321-            try {
322-                String tmp = StringUtils.upperCase(clientVersionStr);
323-                clientVersion = MQVersion.Version.valueOf(tmp).ordinal();
324-            } catch (Exception ignored) {
325-            }
326-        }
327-        return clientVersion;
328-    }
329-
330-    protected void reportThreadStackTrace(ProxyContext ctx, Status status, ThreadStackTrace request) {
331-        String nonce = request.getNonce();
332-        String threadStack = request.getThreadStackTrace();
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/xsd/maven-4.0.0.xsd">
    <parent>
        <artifactId>rocketmq-all</artifactId>
        <groupId>org.apache.rocketmq</groupId>
        <version>5.0.1-SNAPSHOT</version>
    </parent>

    <modelVersion>4.0.0</modelVersion>
    <packaging>jar</packaging>
    <artifactId>rocketmq-proxy</artifactId>
    <name>rocketmq-proxy ${project.version}</name>

    <properties>
        <maven.compiler.source>8</maven.compiler.source>
        <maven.compiler.target>8</maven.compiler.target>
        <project.root>${basedir}/..</project.root>
    </properties>

    <dependencies>
        <dependency>
            <groupId>org.apache.rocketmq</groupId>
            <artifactId>rocketmq-proto</artifactId>
        </dependency>
        <dependency>
            <groupId>org.apache.rocketmq</groupId>
            <artifactId>rocketmq-broker</artifactId>
        </dependency>
        <dependency>
            <groupId>org.apache.rocketmq</groupId>
            <artifactId>rocketmq-common</artifactId>
        </dependency>
        <dependency>
            <groupId>org.apache.rocketmq</groupId>
            <artifactId>rocketmq-client</artifactId>
        </dependency>
        <dependency>
            <groupId>io.grpc</groupId>
            <artifactId>grpc-netty-shaded</artifactId>
        </dependency>
        <dependency>
            <groupId>io.grpc</groupId>
            <artifactId>grpc-protobuf</artifactId>
        </dependency>
        <dependency>
            <groupId>io.grpc</groupId>
            <artifactId>grpc-stub</artifactId>
        </dependency>
        <dependency>
            <groupId>io.grpc</groupId>
            <artifactId>grpc-services</artifactId>
        </dependency>
        <dependency>
            <groupId>com.google.protobuf</groupId>
            <artifactId>protobuf-java-util</artifactId>
        </dependency>
        <dependency>
            <groupId>org.apache.commons</groupId>
            <artifactId>commons-lang3</artifactId>
        </dependency>
        <dependency>
            <groupId>io.github.aliyunmq</groupId>
            <artifactId>rocketmq-slf4j-api</artifactId>
        </dependency>
        <dependency>
            <groupId>io.github.aliyunmq</groupId>
            <artifactId>rocketmq-logback-classic</artifactId>
        </dependency>
        <dependency>
            <groupId>com.github.ben-manes.caffeine</groupId>
            <artifactId>caffeine</artifactId>
            <exclusions>
                <exclusion>
                    <groupId>org.checkerframework</groupId>
                    <artifactId>checker-qual</artifactId>
                </exclusion>
            </exclusions>
        </dependency>
        <dependency>
            <groupId>io.netty</groupId>
            <artifactId>netty-tcnative-boringssl-static</artifactId>
        </dependency>
        <dependency>
            <groupId>org.springframework</groupId>
            <artifactId>spring-core</artifactId>
            <scope>test</scope>
        </dependency>
    </dependencies>
</project>130:        <rocketmq-proto.version>2.0.2</rocketmq-proto.version>
131-        <grpc.version>1.50.0</grpc.version>
132-        <protobuf.version>3.20.1</protobuf.version>
--
604:                <artifactId>rocketmq-proto</artifactId>
605:                <version>${rocketmq-proto.version}</version>
606-                <exclusions>
607-                    <exclusion>
2.0.2
2.0.10
2.0.2
2.0.6
2.0.8
2.2.1
3.0
3.1.0
3.2.5
3.5.2

~~~

#### 4. bash

~~~
cd /testbed; git show 83c4a8f3f --stat; git show 83c4a8f3f -- '*.xml' '*.bazel' WORKSPACE | head -60; sed -n 120,185p proxy/src/test/java/org/apache/rocketmq/proxy/grpc/v2/consumer/ReceiveMessageActivityTest.java; grep -rn "Code\.BAD_REQUEST\|Code\.UNRECOGNIZED" --include=*.java proxy | head; grep -n "CLIENT_VERSION\|getDefaultStringMetadataInfo" -A4 proxy/src/main/java/org/apache/rocketmq/proxy/grpc/interceptor/InterceptorConstants.java proxy/src/main/java/org/apache/rocketmq/proxy/grpc/v2/GrpcMessagingApplication.java; ls proxy/src/main/java/org/apache/rocketmq/proxy/grpc/v2/common proxy/src/test/java/org/apache/rocketmq/proxy/grpc/v2/common
cd /tmp; for j in $(find ~/.m2 -name 'rocketmq-proto*.jar'); do echo $j; javap -cp $j -constants apache.rocketmq.v2.Code | grep "int .*_VALUE"; done
~~~

**Result 4**

~~~
exit code 0, 2.7s
commit 83c4a8f3f0284135d999c39a9fdc580b3d76d80e
Author: [author removed]
Date:   Fri Dec 30 22:31:01 2022 +0800

    Support long polling in rocketmq proxy in the protocol (#5788)

    * Add long polling

    * Change rocketmq-proto version to 2.0.2

    * fix checkstyle

    * Fix rocketmq-proto version

    Signed-off-by: Li Zhanhui <[email removed]>

    * Change pollTime to timeRemaining

    * fix test

    Signed-off-by: Li Zhanhui <[email removed]>
    Co-authored-by: Li Zhanhui <[email removed]>

 WORKSPACE                                          |  2 +-
 pom.xml                                            |  2 +-
 .../apache/rocketmq/proxy/config/ProxyConfig.java  | 19 +++--
 .../grpc/v2/common/GrpcClientSettingsManager.java  |  2 +-
 .../grpc/v2/consumer/ReceiveMessageActivity.java   | 81 +++++++++++++---------
 .../v2/consumer/ReceiveMessageActivityTest.java    |  2 +
 .../apache/rocketmq/test/grpc/v2/GrpcBaseIT.java   |  1 +
 7 files changed, 68 insertions(+), 41 deletions(-)
commit 83c4a8f3f0284135d999c39a9fdc580b3d76d80e
Author: [author removed]
Date:   Fri Dec 30 22:31:01 2022 +0800

    Support long polling in rocketmq proxy in the protocol (#5788)

    * Add long polling

    * Change rocketmq-proto version to 2.0.2

    * fix checkstyle

    * Fix rocketmq-proto version

    Signed-off-by: Li Zhanhui <[email removed]>

    * Change pollTime to timeRemaining

    * fix test

    Signed-off-by: Li Zhanhui <[email removed]>
    Co-authored-by: Li Zhanhui <[email removed]>

diff --git a/WORKSPACE b/WORKSPACE
index 394f8766e..267959878 100644
--- a/WORKSPACE
+++ b/WORKSPACE
@@ -67,7 +67,7 @@ maven_install(
         "org.bouncycastle:bcpkix-jdk15on:1.69",
         "com.google.code.gson:gson:2.8.9",
         "com.googlecode.concurrentlinkedhashmap:concurrentlinkedhashmap-lru:1.4.2",
-        "org.apache.rocketmq:rocketmq-proto:2.0.1",
+        "org.apache.rocketmq:rocketmq-proto:2.0.2",
         "com.google.protobuf:protobuf-java:3.20.1",
         "com.google.protobuf:protobuf-java-util:3.20.1",
         "com.conversantmedia:disruptor:1.2.10",
diff --git a/pom.xml b/pom.xml
index e4324a5b0..040f8c5b6 100644
--- a/pom.xml
+++ b/pom.xml
@@ -127,7 +127,7 @@
         <annotations-api.version>6.0.53</annotations-api.version>
         <extra-enforcer-rules.version>1.0-beta-4</extra-enforcer-rules.version>
         <concurrentlinkedhashmap-lru.version>1.4.2</concurrentlinkedhashmap-lru.version>
-        <rocketmq-proto.version>2.0.1</rocketmq-proto.version>
+        <rocketmq-proto.version>2.0.2</rocketmq-proto.version>
         <grpc.version>1.50.0</grpc.version>
         <protobuf.version>3.20.1</protobuf.version>
         <disruptor.version>1.2.10</disruptor.version>

        when(this.grpcClientSettingsManager.getClientSettings(any())).thenReturn(Settings.newBuilder().getDefaultInstanceForType());

        this.receiveMessageActivity.receiveMessage(
            createContext(),
            ReceiveMessageRequest.newBuilder()
                .setGroup(Resource.newBuilder().setName(CONSUMER_GROUP).build())
                .setMessageQueue(MessageQueue.newBuilder().setTopic(Resource.newBuilder().setName(TOPIC).build()).build())
                .setAutoRenew(true)
                .setFilterExpression(FilterExpression.newBuilder()
                    .setType(FilterType.SQL)
                    .setExpression("")
                    .build())
                .build(),
            receiveStreamObserver
        );

        assertEquals(Code.ILLEGAL_FILTER_EXPRESSION, getResponseCodeFromReceiveMessageResponseList(responseArgumentCaptor.getAllValues()));
    }

    @Test
    public void testReceiveMessageIllegalInvisibleTimeTooSmall() {
        StreamObserver<ReceiveMessageResponse> receiveStreamObserver = mock(ServerCallStreamObserver.class);
        ArgumentCaptor<ReceiveMessageResponse> responseArgumentCaptor = ArgumentCaptor.forClass(ReceiveMessageResponse.class);
        doNothing().when(receiveStreamObserver).onNext(responseArgumentCaptor.capture());

        when(this.grpcClientSettingsManager.getClientSettings(any())).thenReturn(Settings.newBuilder().getDefaultInstanceForType());

        this.receiveMessageActivity.receiveMessage(
            createContext(),
            ReceiveMessageRequest.newBuilder()
                .setGroup(Resource.newBuilder().setName(CONSUMER_GROUP).build())
                .setMessageQueue(MessageQueue.newBuilder().setTopic(Resource.newBuilder().setName(TOPIC).build()).build())
                .setAutoRenew(false)
                .setInvisibleDuration(Durations.fromSeconds(0))
                .build(),
            receiveStreamObserver
        );

        assertEquals(Code.ILLEGAL_INVISIBLE_TIME, getResponseCodeFromReceiveMessageResponseList(responseArgumentCaptor.getAllValues()));
    }

    @Test
    public void testReceiveMessageIllegalInvisibleTimeTooLarge() {
        StreamObserver<ReceiveMessageResponse> receiveStreamObserver = mock(ServerCallStreamObserver.class);
        ArgumentCaptor<ReceiveMessageResponse> responseArgumentCaptor = ArgumentCaptor.forClass(ReceiveMessageResponse.class);
        doNothing().when(receiveStreamObserver).onNext(responseArgumentCaptor.capture());

        when(this.grpcClientSettingsManager.getClientSettings(any())).thenReturn(Settings.newBuilder().getDefaultInstanceForType());

        this.receiveMessageActivity.receiveMessage(
            createContext(),
            ReceiveMessageRequest.newBuilder()
                .setGroup(Resource.newBuilder().setName(CONSUMER_GROUP).build())
                .setMessageQueue(MessageQueue.newBuilder().setTopic(Resource.newBuilder().setName(TOPIC).build()).build())
                .setAutoRenew(false)
                .setInvisibleDuration(Durations.fromDays(7))
                .build(),
            receiveStreamObserver
        );

        assertEquals(Code.ILLEGAL_INVISIBLE_TIME, getResponseCodeFromReceiveMessageResponseList(responseArgumentCaptor.getAllValues()));
    }


    @Test
proxy/src/main/java/org/apache/rocketmq/proxy/grpc/v2/common/GrpcProxyException.java:33:        CODE_MAPPING.put(ProxyExceptionCode.INVALID_BROKER_NAME, Code.BAD_REQUEST);
proxy/src/main/java/org/apache/rocketmq/proxy/grpc/v2/producer/SendMessageActivity.java:190:            throw new GrpcProxyException(Code.BAD_REQUEST, "the max transaction recovery time of message is too large, max is " + maxTransactionRecoverySecond);
proxy/src/main/java/org/apache/rocketmq/proxy/grpc/v2/client/ClientActivity.java:96:                    .setStatus(ResponseBuilder.getInstance().buildStatus(Code.UNRECOGNIZED_CLIENT_TYPE, "cannot find client settings for this client"))
proxy/src/main/java/org/apache/rocketmq/proxy/grpc/v2/client/ClientActivity.java:117:                        .setStatus(ResponseBuilder.getInstance().buildStatus(Code.UNRECOGNIZED_CLIENT_TYPE, clientSettings.getClientType().name()))
proxy/src/main/java/org/apache/rocketmq/proxy/grpc/v2/client/ClientActivity.java:164:                        .setStatus(ResponseBuilder.getInstance().buildStatus(Code.UNRECOGNIZED_CLIENT_TYPE, clientSettings.getClientType().name()))
proxy/src/main/java/org/apache/rocketmq/proxy/grpc/v2/client/ClientActivity.java:223:                proxyException.getCode().getNumber() >= Code.BAD_REQUEST_VALUE) {
proxy/src/test/java/org/apache/rocketmq/proxy/grpc/v2/producer/SendMessageActivityTest.java:840:                assertEquals(Code.BAD_REQUEST, e.getCode());
proxy/src/main/java/org/apache/rocketmq/proxy/grpc/interceptor/InterceptorConstants.java:53:    public static final Metadata.Key<String> CLIENT_VERSION
proxy/src/main/java/org/apache/rocketmq/proxy/grpc/interceptor/InterceptorConstants.java-54-        = Metadata.Key.of("x-mq-client-version", Metadata.ASCII_STRING_MARSHALLER);
proxy/src/main/java/org/apache/rocketmq/proxy/grpc/interceptor/InterceptorConstants.java-55-
proxy/src/main/java/org/apache/rocketmq/proxy/grpc/interceptor/InterceptorConstants.java-56-    public static final Metadata.Key<String> PROTOCOL_VERSION
proxy/src/main/java/org/apache/rocketmq/proxy/grpc/interceptor/InterceptorConstants.java-57-        = Metadata.Key.of("x-mq-protocol", Metadata.ASCII_STRING_MARSHALLER);
--
proxy/src/main/java/org/apache/rocketmq/proxy/grpc/v2/GrpcMessagingApplication.java:171:            .setLocalAddress(getDefaultStringMetadataInfo(headers, InterceptorConstants.LOCAL_ADDRESS))
proxy/src/main/java/org/apache/rocketmq/proxy/grpc/v2/GrpcMessagingApplication.java:172:            .setRemoteAddress(getDefaultStringMetadataInfo(headers, InterceptorConstants.REMOTE_ADDRESS))
proxy/src/main/java/org/apache/rocketmq/proxy/grpc/v2/GrpcMessagingApplication.java:173:            .setClientID(getDefaultStringMetadataInfo(headers, InterceptorConstants.CLIENT_ID))
proxy/src/main/java/org/apache/rocketmq/proxy/grpc/v2/GrpcMessagingApplication.java:174:            .setLanguage(getDefaultStringMetadataInfo(headers, InterceptorConstants.LANGUAGE))
proxy/src/main/java/org/apache/rocketmq/proxy/grpc/v2/GrpcMessagingApplication.java:175:            .setClientVersion(getDefaultStringMetadataInfo(headers, InterceptorConstants.CLIENT_VERSION))
proxy/src/main/java/org/apache/rocketmq/proxy/grpc/v2/GrpcMessagingApplication.java:176:            .setAction(getDefaultStringMetadataInfo(headers, InterceptorConstants.RPC_NAME));
proxy/src/main/java/org/apache/rocketmq/proxy/grpc/v2/GrpcMessagingApplication.java-177-        if (ctx.getDeadline() != null) {
proxy/src/main/java/org/apache/rocketmq/proxy/grpc/v2/GrpcMessagingApplication.java-178-            context.setRemainingMs(ctx.getDeadline().timeRemaining(TimeUnit.MILLISECONDS));
proxy/src/main/java/org/apache/rocketmq/proxy/grpc/v2/GrpcMessagingApplication.java-179-        }
proxy/src/main/java/org/apache/rocketmq/proxy/grpc/v2/GrpcMessagingApplication.java-180-        return context;
--
proxy/src/main/java/org/apache/rocketmq/proxy/grpc/v2/GrpcMessagingApplication.java:189:    protected String getDefaultStringMetadataInfo(Metadata headers, Metadata.Key<String> key) {
proxy/src/main/java/org/apache/rocketmq/proxy/grpc/v2/GrpcMessagingApplication.java-190-        return StringUtils.defaultString(headers.get(key));
proxy/src/main/java/org/apache/rocketmq/proxy/grpc/v2/GrpcMessagingApplication.java-191-    }
proxy/src/main/java/org/apache/rocketmq/proxy/grpc/v2/GrpcMessagingApplication.java-192-
proxy/src/main/java/org/apache/rocketmq/proxy/grpc/v2/GrpcMessagingApplication.java-193-    @Override
proxy/src/main/java/org/apache/rocketmq/proxy/grpc/v2/common:
GrpcClientSettingsManager.java
GrpcConverter.java
GrpcProxyException.java
GrpcValidator.java
ResponseBuilder.java
ResponseWriter.java

proxy/src/test/java/org/apache/rocketmq/proxy/grpc/v2/common:
GrpcClientSettingsManagerTest.java
GrpcConverterTest.java
GrpcValidatorTest.java
/root/.m2/repository/org/apache/rocketmq/rocketmq-proto/2.0.2/rocketmq-proto-2.0.2.jar
  public static final int CODE_UNSPECIFIED_VALUE = 0;
  public static final int OK_VALUE = 20000;
  public static final int MULTIPLE_RESULTS_VALUE = 30000;
  public static final int BAD_REQUEST_VALUE = 40000;
  public static final int ILLEGAL_ACCESS_POINT_VALUE = 40001;
  public static final int ILLEGAL_TOPIC_VALUE = 40002;
  public static final int ILLEGAL_CONSUMER_GROUP_VALUE = 40003;
  public static final int ILLEGAL_MESSAGE_TAG_VALUE = 40004;
  public static final int ILLEGAL_MESSAGE_KEY_VALUE = 40005;
  public static final int ILLEGAL_MESSAGE_GROUP_VALUE = 40006;
  public static final int ILLEGAL_MESSAGE_PROPERTY_KEY_VALUE = 40007;
  public static final int INVALID_TRANSACTION_ID_VALUE = 40008;
  public static final int ILLEGAL_MESSAGE_ID_VALUE = 40009;
  public static final int ILLEGAL_FILTER_EXPRESSION_VALUE = 40010;
  public static final int ILLEGAL_INVISIBLE_TIME_VALUE = 40011;
  public static final int ILLEGAL_DELIVERY_TIME_VALUE = 40012;
  public static final int INVALID_RECEIPT_HANDLE_VALUE = 40013;
  public static final int MESSAGE_PROPERTY_CONFLICT_WITH_TYPE_VALUE = 40014;
  public static final int UNRECOGNIZED_CLIENT_TYPE_VALUE = 40015;
  public static final int MESSAGE_CORRUPTED_VALUE = 40016;
  public static final int CLIENT_ID_REQUIRED_VALUE = 40017;
  public static final int ILLEGAL_POLLING_TIME_VALUE = 40018;
  public static final int UNAUTHORIZED_VALUE = 40100;
  public static final int PAYMENT_REQUIRED_VALUE = 40200;
  public static final int FORBIDDEN_VALUE = 40300;
  public static final int NOT_FOUND_VALUE = 40400;
  public static final int MESSAGE_NOT_FOUND_VALUE = 40401;
  public static final int TOPIC_NOT_FOUND_VALUE = 40402;
  public static final int CONSUMER_GROUP_NOT_FOUND_VALUE = 40403;
  public static final int REQUEST_TIMEOUT_VALUE = 40800;
  public static final int PAYLOAD_TOO_LARGE_VALUE = 41300;
  public static final int MESSAGE_BODY_TOO_LARGE_VALUE = 41301;
  public static final int PRECONDITION_FAILED_VALUE = 42800;
  public static final int TOO_MANY_REQUESTS_VALUE = 42900;
  public static final int REQUEST_HEADER_FIELDS_TOO_LARGE_VALUE = 43100;
  public static final int MESSAGE_PROPERTIES_TOO_LARGE_VALUE = 43101;
  public static final int INTERNAL_ERROR_VALUE = 50000;
  public static final int INTERNAL_SERVER_ERROR_VALUE = 50001;
  public static final int HA_NOT_AVAILABLE_VALUE = 50002;
  public static final int NOT_IMPLEMENTED_VALUE = 50100;
  public static final int PROXY_TIMEOUT_VALUE = 50400;
  public static final int MASTER_PERSISTENCE_TIMEOUT_VALUE = 50401;
  public static final int SLAVE_PERSISTENCE_TIMEOUT_VALUE = 50402;
  public static final int UNSUPPORTED_VALUE = 50500;
  public static final int VERSION_UNSUPPORTED_VALUE = 50501;
  public static final int VERIFY_FIFO_MESSAGE_UNSUPPORTED_VALUE = 50502;
  public static final int FAILED_TO_CONSUME_MESSAGE_VALUE = 60000;

~~~

**Assistant**

~~~
The proxy sends `ILLEGAL_POLLING_TIME` in only one place. Older clients should get the generic 400xx code, `BAD_REQUEST`, which they already know. I'm writing the tests first.
~~~

#### 5. edit

~~~
{
 "path": "/testbed/proxy/src/test/java/org/apache/rocketmq/proxy/grpc/v2/consumer/ReceiveMessageActivityTest.java",
 "old": "    @Test\n    public void testReceiveMessageIllegalFilter() {",
 "new": "    @Test\n    public void testReceiveMessageIllegalPollingTimeWithOldClient() {\n        assertEquals(Code.BAD_REQUEST, receiveWithIllegalPollingTime(\"5.0.2\"));\n        assertEquals(Code.BAD_REQUEST, receiveWithIllegalPollingTime(\"5.0.2-SNAPSHOT\"));\n        assertEquals(Code.BAD_REQUEST, receiveWithIllegalPollingTime(\"5.0.0\"));\n        assertEquals(Code.BAD_REQUEST, receiveWithIllegalPollingTime(\"5.0\"));\n        assertEquals(Code.BAD_REQUEST, receiveWithIllegalPollingTime(\"4.9.4\"));\n    }\n\n    @Test\n    public void testReceiveMessageIllegalPollingTimeWithNewClient() {\n        assertEquals(Code.ILLEGAL_POLLING_TIME, receiveWithIllegalPollingTime(\"5.0.3\"));\n        assertEquals(Code.ILLEGAL_POLLING_TIME, receiveWithIllegalPollingTime(\"5.0.4\"));\n        assertEquals(Code.ILLEGAL_POLLING_TIME, receiveWithIllegalPollingTime(\"5.0.10\"));\n        assertEquals(Code.ILLEGAL_POLLING_TIME, receiveWithIllegalPollingTime(\"5.1\"));\n        assertEquals(Code.ILLEGAL_POLLING_TIME, receiveWithIllegalPollingTime(\"5.1.0-SNAPSHOT\"));\n        assertEquals(Code.ILLEGAL_POLLING_TIME, receiveWithIllegalPollingTime(\"10.0.0\"));\n    }\n\n    @Test\n    public void testReceiveMessageIllegalPollingTimeWithUnknownClientVersion() {\n        assertEquals(Code.BAD_REQUEST, receiveWithIllegalPollingTime(null));\n        assertEquals(Code.BAD_REQUEST, receiveWithIllegalPollingTime(\"\"));\n        assertEquals(Code.BAD_REQUEST, receiveWithIllegalPollingTime(\"unknown\"));\n        assertEquals(Code.BAD_REQUEST, receiveWithIllegalPollingTime(\"99999999999999999999.0.0\"));\n    }\n\n    private Code receiveWithIllegalPollingTime(String clientVersion) {\n        StreamObserver<ReceiveMessageResponse> receiveStreamObserver = mock(ServerCallStreamObserver.class);\n        ArgumentCaptor<ReceiveMessageResponse> responseArgumentCaptor = ArgumentCaptor.forClass(ReceiveMessageResponse.class);\n        doNothing().when(receiveStreamObserver).onNext(responseArgumentCaptor.capture());\n\n        when(this.grpcClientSettingsManager.getClientSettings(any())).thenReturn(Settings.newBuilder().getDefaultInstanceForType());\n\n        ProxyContext context = createContext();\n        context.setClientVersion(clientVersion);\n        context.setRemainingMs(-1L);\n        this.receiveMessageActivity.receiveMessage(\n            context,\n            ReceiveMessageRequest.newBuilder()\n                .setGroup(Resource.newBuilder().setName(CONSUMER_GROUP).build())\n                .setMessageQueue(MessageQueue.newBuilder().setTopic(Resource.newBuilder().setName(TOPIC).build()).build())\n                .setAutoRenew(true)\n                .setFilterExpression(FilterExpression.newBuilder()\n                    .setType(FilterType.TAG)\n                    .setExpression(\"*\")\n                    .build())\n                .build(),\n            receiveStreamObserver\n        );\n\n        return getResponseCodeFromReceiveMessageResponseList(responseArgumentCaptor.getAllValues());\n    }\n\n    @Test\n    public void testReceiveMessageIllegalFilter() {"
}
~~~

**Result 5**

~~~
Edited /testbed/proxy/src/test/java/org/apache/rocketmq/proxy/grpc/v2/consumer/ReceiveMessageActivityTest.java (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 6. bash

~~~
{
 "command": "cd /testbed; mvn -o -q -pl proxy -am test -DfailIfNoTests=false -Dtest=ReceiveMessageActivityTest 2>&1 | tail -50",
 "timeout_s": 1500
}
~~~

**Result 6**

~~~
exit code 0, 255.3s
     [java] JVM args ignored when same JVM is used.
     [java] JVM args ignored when same JVM is used.
     [java] JVM args ignored when same JVM is used.
     [java] JVM args ignored when same JVM is used.
     [java] JVM args ignored when same JVM is used.
     [java] JVM args ignored when same JVM is used.
     [java] JVM args ignored when same JVM is used.
     [java] JVM args ignored when same JVM is used.
     [java] JVM args ignored when same JVM is used.
[ERROR] Failed to execute goal org.apache.maven.plugins:maven-surefire-plugin:2.19.1:test (default-test) on project rocketmq-proxy: Unable to generate classpath: org.apache.maven.artifact.resolver.MultipleArtifactsNotFoundException: Missing:
[ERROR] ----------
[ERROR] 1) org.apache.maven.surefire:surefire-junit4:jar:2.19.1
[ERROR]
[ERROR]   Try downloading the file manually from the project website.
[ERROR]
[ERROR]   Then, install it using the command:
[ERROR]       mvn install:install-file -DgroupId=org.apache.maven.surefire -DartifactId=surefire-junit4 -Dversion=2.19.1 -Dpackaging=jar -Dfile=/path/to/file
[ERROR]
[ERROR]   Alternatively, if you host your own repository you can deploy the file there:
[ERROR]       mvn deploy:deploy-file -DgroupId=org.apache.maven.surefire -DartifactId=surefire-junit4 -Dversion=2.19.1 -Dpackaging=jar -Dfile=/path/to/file -Durl=[url] -DrepositoryId=[id]
[ERROR]
[ERROR]   Path to dependency:
[ERROR]   	1) dummy:dummy:jar:1.0
[ERROR]   	2) org.apache.maven.surefire:surefire-junit4:jar:2.19.1
[ERROR]
[ERROR] ----------
[ERROR] 1 required artifact is missing.
[ERROR]
[ERROR] for artifact:
[ERROR]   dummy:dummy:jar:1.0
[ERROR]
[ERROR] from the specified remote repositories:
[ERROR]   central (https://repo.maven.apache.org/maven2, releases=true, snapshots=false)
[ERROR]
[ERROR] -> [Help 1]
[ERROR]
[ERROR] To see the full stack trace of the errors, re-run Maven with the -e switch.
[ERROR] Re-run Maven using the -X switch to enable full debug logging.
[ERROR]
[ERROR] For more information about the errors and possible solutions, please read the following articles:
[ERROR] [Help 1] http://cwiki.apache.org/confluence/display/MAVEN/MojoExecutionException
[ERROR]
[ERROR] After correcting the problems, you can resume the build with the command
[ERROR]   mvn <args> -rf :rocketmq-proxy

~~~

**Assistant**

~~~
Everything compiled, but the surefire provider is missing offline, so I'll run JUnit directly.
~~~

#### 7. bash

~~~
{
 "command": "cd /testbed; git status --short; (mvn -o -X -pl proxy -am test-compile 2>&1 > /tmp/mvn.log); grep -n \"\\[DEBUG\\]   (f) classpathElements\" /tmp/mvn.log | tail -1 | sed 's/.*= \\[//; s/\\]$//; s/, /:/g' > /tmp/cp.txt; wc -c /tmp/cp.txt; tr ':' '\\n' </tmp/cp.txt | head -12\ncd proxy; java -cp \"$(cat /tmp/cp.txt)\" org.junit.runner.JUnitCore org.apache.rocketmq.proxy.grpc.v2.consumer.ReceiveMessageActivityTest 2>&1 | grep -v \"^\\s*at \\(org.junit\\|sun\\|java\\)\" | tail -40",
 "timeout_s": 1500
}
~~~

**Result 7**

~~~
exit code 0, 248.2s
 M pom.xml
 M proxy/src/test/java/org/apache/rocketmq/proxy/grpc/v2/consumer/ReceiveMessageActivityTest.java
8213 /tmp/cp.txt
/testbed/proxy/target/test-classes
/testbed/proxy/target/classes
/root/.m2/repository/org/apache/rocketmq/rocketmq-proto/2.0.2/rocketmq-proto-2.0.2.jar
/root/.m2/repository/org/apache/tomcat/annotations-api/6.0.53/annotations-api-6.0.53.jar
/testbed/broker/target/classes
/testbed/remoting/target/classes
/testbed/store/target/classes
/root/.m2/repository/io/openmessaging/storage/dledger/0.3.1/dledger-0.3.1.jar
/root/.m2/repository/net/java/dev/jna/jna/4.2.2/jna-4.2.2.jar
/root/.m2/repository/com/conversantmedia/disruptor/1.2.10/disruptor-1.2.10.jar
/testbed/srvutil/target/classes
/root/.m2/repository/commons-cli/commons-cli/1.5.0/commons-cli-1.5.0.jar
JUnit version 4.13.2
.06:57:31,032 |-INFO in org.apache.rocketmq.logging.ch.qos.logback.classic.LoggerContext[default] - This is logback-classic version 1.3.4-rocketmq
06:57:31,045 |-INFO in org.apache.rocketmq.logging.ch.qos.logback.classic.LoggerContext[default] - Found resource [rmq.logback-test.xml] at [file:/testbed/proxy/target/test-classes/rmq.logback-test.xml]
06:57:31,200 |-INFO in org.apache.rocketmq.logging.ch.qos.logback.core.model.processor.AppenderModelHandler - Processing appender named [CONSOLE]
06:57:31,200 |-INFO in org.apache.rocketmq.logging.ch.qos.logback.core.model.processor.AppenderModelHandler - About to instantiate appender of type [org.apache.rocketmq.logging.ch.qos.logback.core.ConsoleAppender]
06:57:31,248 |-WARN in org.apache.rocketmq.logging.ch.qos.logback.core.ConsoleAppender[CONSOLE] - This appender no longer admits a layout as a sub-component, set an encoder instead.
06:57:31,248 |-WARN in org.apache.rocketmq.logging.ch.qos.logback.core.ConsoleAppender[CONSOLE] - To ensure compatibility, wrapping your layout in LayoutWrappingEncoder.
06:57:31,248 |-WARN in org.apache.rocketmq.logging.ch.qos.logback.core.ConsoleAppender[CONSOLE] - See also http://logback.qos.ch/codes.html#layoutInsteadOfEncoder for details
06:57:31,249 |-INFO in org.apache.rocketmq.logging.ch.qos.logback.classic.model.processor.LoggerModelHandler - Setting level of logger [org.apache.rocketmq] to ERROR
06:57:31,249 |-INFO in org.apache.rocketmq.logging.ch.qos.logback.classic.model.processor.LoggerModelHandler - Setting additivity of logger [org.apache.rocketmq] to false
06:57:31,249 |-INFO in org.apache.rocketmq.logging.ch.qos.logback.core.model.processor.AppenderRefModelHandler - Attaching appender named [CONSOLE] to Logger[org.apache.rocketmq]
06:57:31,250 |-INFO in org.apache.rocketmq.logging.ch.qos.logback.classic.model.processor.RootLoggerModelHandler - Setting level of ROOT logger to ERROR
06:57:31,250 |-INFO in org.apache.rocketmq.logging.ch.qos.logback.core.model.processor.AppenderRefModelHandler - Attaching appender named [CONSOLE] to Logger[ROOT]
06:57:31,250 |-INFO in org.apache.rocketmq.logging.ch.qos.logback.core.model.processor.DefaultProcessor@7d4f9aae - End of configuration.
06:57:31,250 |-INFO in org.apache.rocketmq.common.logging.JoranConfiguratorExt@72e5a8e - Registering current configuration as safe fallback point

...E.E....
Time: 3.414
There were 2 failures:
1) testReceiveMessageIllegalPollingTimeWithUnknownClientVersion(org.apache.rocketmq.proxy.grpc.v2.consumer.ReceiveMessageActivityTest)
java.lang.AssertionError: expected:<BAD_REQUEST> but was:<ILLEGAL_POLLING_TIME>
	at org.apache.rocketmq.proxy.grpc.v2.consumer.ReceiveMessageActivityTest.testReceiveMessageIllegalPollingTimeWithUnknownClientVersion(ReceiveMessageActivityTest.java:136)
2) testReceiveMessageIllegalPollingTimeWithOldClient(org.apache.rocketmq.proxy.grpc.v2.consumer.ReceiveMessageActivityTest)
java.lang.AssertionError: expected:<BAD_REQUEST> but was:<ILLEGAL_POLLING_TIME>
	at org.apache.rocketmq.proxy.grpc.v2.consumer.ReceiveMessageActivityTest.testReceiveMessageIllegalPollingTimeWithOldClient(ReceiveMessageActivityTest.java:117)

FAILURES!!!
Tests run: 9,  Failures: 2


~~~

**Assistant**

~~~
The old-client and unknown-version tests fail for the reason in the issue. Now the fix.
~~~

#### 8. edit

~~~
{
 "path": "/testbed/proxy/src/main/java/org/apache/rocketmq/proxy/grpc/v2/consumer/ReceiveMessageActivity.java",
 "old": "                    writer.writeAndComplete(ctx, Code.ILLEGAL_POLLING_TIME, \"The deadline",
 "new": "                    Code code = supportIllegalPollingTimeCode(ctx.getClientVersion()) ?\n                        Code.ILLEGAL_POLLING_TIME : Code.BAD_REQUEST;\n                    writer.writeAndComplete(ctx, code, \"The deadline"
}
~~~

**Result 8**

~~~
Edited /testbed/proxy/src/main/java/org/apache/rocketmq/proxy/grpc/v2/consumer/ReceiveMessageActivity.java (1 replacement(s)).
~~~

#### 9. edit

~~~
{
 "path": "/testbed/proxy/src/main/java/org/apache/rocketmq/proxy/grpc/v2/consumer/ReceiveMessageActivity.java",
 "old": "    protected ReceiveMessageResponseStreamWriter createWriter(",
 "new": "    /**\n     * {@link Code#ILLEGAL_POLLING_TIME} is only known by clients since\n     * {@link #ILLEGAL_POLLING_TIME_INTRODUCED_CLIENT_VERSION}. A client whose version is missing or can not be parsed\n     * is treated as one that does not know it.\n     */\n    private static boolean supportIllegalPollingTimeCode(String clientVersion) {\n        if (clientVersion == null) {\n            return false;\n        }\n        Matcher matcher = CLIENT_VERSION_PATTERN.matcher(clientVersion);\n        if (!matcher.lookingAt()) {\n            return false;\n        }\n        for (int i = 0; i < ILLEGAL_POLLING_TIME_INTRODUCED_CLIENT_VERSION.length; i++) {\n            String part = matcher.group(i + 1);\n            int number = part == null ? 0 : Integer.parseInt(part);\n            if (number != ILLEGAL_POLLING_TIME_INTRODUCED_CLIENT_VERSION[i]) {\n                return number > ILLEGAL_POLLING_TIME_INTRODUCED_CLIENT_VERSION[i];\n            }\n        }\n        return true;\n    }\n\n    protected ReceiveMessageResponseStreamWriter createWriter("
}
~~~

**Result 9**

~~~
Edited /testbed/proxy/src/main/java/org/apache/rocketmq/proxy/grpc/v2/consumer/ReceiveMessageActivity.java (1 replacement(s)).
~~~

#### 10. edit

~~~
{
 "path": "/testbed/proxy/src/main/java/org/apache/rocketmq/proxy/grpc/v2/consumer/ReceiveMessageActivity.java",
 "old": "    protected ReceiptHandleProcessor receiptHandleProcessor;\n\n    public",
 "new": "    /**\n     * The first client version, 5.0.3, that integrates a rocketmq-proto containing {@link Code#ILLEGAL_POLLING_TIME}.\n     */\n    private static final int[] ILLEGAL_POLLING_TIME_INTRODUCED_CLIENT_VERSION = {5, 0, 3};\n    /**\n     * Matches the leading major[.minor[.patch]] of a version, any qualifier such as -SNAPSHOT is ignored.\n     */\n    private static final Pattern CLIENT_VERSION_PATTERN =\n        Pattern.compile(\"(\\\\d{1,9})(?:\\\\.(\\\\d{1,9}))?(?:\\\\.(\\\\d{1,9}))?(?!\\\\d)\");\n\n    protected ReceiptHandleProcessor receiptHandleProcessor;\n\n    public"
}
~~~

**Result 10**

~~~
Edited /testbed/proxy/src/main/java/org/apache/rocketmq/proxy/grpc/v2/consumer/ReceiveMessageActivity.java (1 replacement(s)).
~~~

#### 11. edit

~~~
{
 "path": "/testbed/proxy/src/main/java/org/apache/rocketmq/proxy/grpc/v2/consumer/ReceiveMessageActivity.java",
 "old": "import java.util.List;\n",
 "new": "import java.util.List;\nimport java.util.regex.Matcher;\nimport java.util.regex.Pattern;\n"
}
~~~

**Result 11**

~~~
Edited /testbed/proxy/src/main/java/org/apache/rocketmq/proxy/grpc/v2/consumer/ReceiveMessageActivity.java (1 replacement(s)).
~~~

#### 12. bash

~~~
{
 "command": "cd /testbed/proxy; CP=\"$(cat /tmp/cp.txt)\"; javac -nowarn -source 8 -target 8 -encoding UTF-8 -cp \"$CP\" -d target/classes src/main/java/org/apache/rocketmq/proxy/grpc/v2/consumer/ReceiveMessageActivity.java 2>&1 | tail\nT=$(cd src/test/java; find org/apache/rocketmq/proxy/grpc -name '*Test.java' ! -name 'Base*' | sed 's/\\.java//; s#/#.#g')\njava -cp \"$CP\" org.junit.runner.JUnitCore $T 2>&1 | grep -v \"^\\s*at \\|logback\" | tail -30\ncd ..; mvn -o -q -pl proxy checkstyle:check@validate 2>&1 | tail -8; git status --short",
 "timeout_s": 900
}
~~~

**Result 12**

~~~
exit code 0, 19.4s
JUnit version 4.13.2
06:57:54,412 |-INFO in org.apache.rocketmq.common.logging.JoranConfiguratorExt@1c33c17b - Registering current configuration as safe fallback point

............06:57:58.348 [main] ERROR RocketmqProxy - err when write receive message response
java.lang.RuntimeException: null
...........................................
Time: 8.067

OK (56 tests)

 M pom.xml
 M proxy/src/main/java/org/apache/rocketmq/proxy/grpc/v2/consumer/ReceiveMessageActivity.java
 M proxy/src/test/java/org/apache/rocketmq/proxy/grpc/v2/consumer/ReceiveMessageActivityTest.java

~~~

**Assistant**

~~~
The proxy no longer sends `ILLEGAL_POLLING_TIME` to gRPC clients older than 5.0.3; they now get `BAD_REQUEST`. That is the generic code of the same 400xx family, and older clients already know it.

- **Where:** the fix is in `ReceiveMessageActivity`, the only place the proxy sends this code. The error message is unchanged.
- **5.0.3 and later:** these clients still receive `ILLEGAL_POLLING_TIME`.
- **Missing or unreadable version:** if the client sends no version, or one that can't be parsed, it is treated as an old client and gets `BAD_REQUEST`.
- **Version comparison:** versions are compared as numbers, so `5.0.10` and `10.0.0` count as newer than `5.0.3`. Suffixes such as `-SNAPSHOT` are ignored, so `5.0.3-SNAPSHOT` counts as `5.0.3`.

I added tests to `ReceiveMessageActivityTest` for old, new and unknown client versions. The old and unknown cases failed before the fix. All 56 of the proxy's gRPC unit tests now pass, and checkstyle is clean. I ran JUnit directly because Maven's test runner plugin isn't available offline, and I didn't run the rest of the proxy tests or other modules.

`pom.xml` already had an uncommitted change when I started, and I left it alone.
~~~

Session completed.
