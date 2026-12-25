# apache__rocketmq-7823

Local evaluation result: unresolved.

Submitted patch SHA-256: `3c81a1aa6619f810cd7005c804bf1a91d300b49e8635de5d5f18a22eeac21211`

## Submitted run

Claude Code 2.1.355 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
cd /testbed; git log --oneline | head -3; git status --short; grep -rn "getHostAndPort\|HostAndPort" --include=*.java . | head -60; grep -rnE 'split\(":"\)|indexOf\(":"\)|indexOf\(.:.\)|IndexOf\(":"\)' --include=*.java . | head -80
~~~

**Result 1**

~~~
exit code 0, 0.7s
f525a34f6 [ISSUE #7813] setStartDetectorEnable Not effective
d38558800 [ISSUE #7740] Optimize LocalFileOffsetStore
d9526e7ab [ISSUE #7812] Remove reachable flag in brokers' available judgement.
 M pom.xml
./proxy/src/main/java/org/apache/rocketmq/proxy/remoting/activity/GetTopicRouteActivity.java:21:import com.google.common.net.HostAndPort;
./proxy/src/main/java/org/apache/rocketmq/proxy/remoting/activity/GetTopicRouteActivity.java:53:        addressList.add(new Address(Address.AddressScheme.IPv4, HostAndPort.fromParts(proxyConfig.getRemotingAccessAddr(), proxyConfig.getRemotingListenPort())));
./proxy/src/main/java/org/apache/rocketmq/proxy/processor/MessagingProcessor.java:61:        List<Address> requestHostAndPortList,
./proxy/src/main/java/org/apache/rocketmq/proxy/processor/DefaultMessagingProcessor.java:137:    public ProxyTopicRouteData getTopicRouteDataForProxy(ProxyContext ctx, List<Address> requestHostAndPortList,
./proxy/src/main/java/org/apache/rocketmq/proxy/processor/DefaultMessagingProcessor.java:139:        return this.serviceManager.getTopicRouteService().getTopicRouteForProxy(ctx, requestHostAndPortList, topicName);
./proxy/src/main/java/org/apache/rocketmq/proxy/common/Address.java:19:import com.google.common.net.HostAndPort;
./proxy/src/main/java/org/apache/rocketmq/proxy/common/Address.java:32:    private HostAndPort hostAndPort;
./proxy/src/main/java/org/apache/rocketmq/proxy/common/Address.java:34:    public Address(AddressScheme addressScheme, HostAndPort hostAndPort) {
./proxy/src/main/java/org/apache/rocketmq/proxy/common/Address.java:47:    public HostAndPort getHostAndPort() {
./proxy/src/main/java/org/apache/rocketmq/proxy/common/Address.java:51:    public void setHostAndPort(HostAndPort hostAndPort) {
./proxy/src/main/java/org/apache/rocketmq/proxy/grpc/interceptor/HeaderInterceptor.java:20:import com.google.common.net.HostAndPort;
./proxy/src/main/java/org/apache/rocketmq/proxy/grpc/interceptor/HeaderInterceptor.java:68:            return HostAndPort.fromParts(
./proxy/src/main/java/org/apache/rocketmq/proxy/grpc/v2/route/RouteActivity.java:33:import com.google.common.net.HostAndPort;
./proxy/src/main/java/org/apache/rocketmq/proxy/grpc/v2/route/RouteActivity.java:199:                HostAndPort.fromParts(address.getHost(), port)));
./proxy/src/main/java/org/apache/rocketmq/proxy/grpc/v2/route/RouteActivity.java:219:                        .setHost(address.getHostAndPort().getHost())
./proxy/src/main/java/org/apache/rocketmq/proxy/grpc/v2/route/RouteActivity.java:220:                        .setPort(address.getHostAndPort().getPort())
./proxy/src/main/java/org/apache/rocketmq/proxy/service/route/ClusterTopicRouteService.java:39:    public ProxyTopicRouteData getTopicRouteForProxy(ProxyContext ctx, List<Address> requestHostAndPortList,
./proxy/src/main/java/org/apache/rocketmq/proxy/service/route/ClusterTopicRouteService.java:51:                proxyBrokerData.getBrokerAddrs().put(brokerId, requestHostAndPortList);
./proxy/src/main/java/org/apache/rocketmq/proxy/service/route/ProxyTopicRouteData.java:67:                    buildBrokerAddress.put(k, v.get(0).getHostAndPort().toString());
./proxy/src/main/java/org/apache/rocketmq/proxy/service/route/LocalTopicRouteService.java:20:import com.google.common.net.HostAndPort;
./proxy/src/main/java/org/apache/rocketmq/proxy/service/route/LocalTopicRouteService.java:61:    public ProxyTopicRouteData getTopicRouteForProxy(ProxyContext ctx, List<Address> requestHostAndPortList,
./proxy/src/main/java/org/apache/rocketmq/proxy/service/route/LocalTopicRouteService.java:75:                HostAndPort brokerHostAndPort = HostAndPort.fromString(brokerAddr);
./proxy/src/main/java/org/apache/rocketmq/proxy/service/route/LocalTopicRouteService.java:76:                HostAndPort grpcHostAndPort = HostAndPort.fromParts(brokerHostAndPort.getHost(), grpcPort);
./proxy/src/main/java/org/apache/rocketmq/proxy/service/route/LocalTopicRouteService.java:78:                proxyBrokerData.getBrokerAddrs().put(brokerId, Lists.newArrayList(new Address(Address.AddressScheme.IPv4, grpcHostAndPort)));
./proxy/src/main/java/org/apache/rocketmq/proxy/service/route/TopicRouteService.java:198:    public abstract ProxyTopicRouteData getTopicRouteForProxy(ProxyContext ctx, List<Address> requestHostAndPortList,
./proxy/src/test/java/org/apache/rocketmq/proxy/grpc/v2/route/RouteActivityTest.java:33:import com.google.common.net.HostAndPort;
./proxy/src/test/java/org/apache/rocketmq/proxy/grpc/v2/route/RouteActivityTest.java:84:            HostAndPort.fromParts("127.0.0.1", 8080)));
./proxy/src/test/java/org/apache/rocketmq/proxy/grpc/v2/route/RouteActivityTest.java:87:            HostAndPort.fromParts("127.0.0.2", 8080)));
./proxy/src/test/java/org/apache/rocketmq/proxy/service/route/ClusterTopicRouteServiceTest.java:23:import com.google.common.net.HostAndPort;
./proxy/src/test/java/org/apache/rocketmq/proxy/service/route/ClusterTopicRouteServiceTest.java:122:        List<Address> addressList = Lists.newArrayList(new Address(Address.AddressScheme.IPv4, HostAndPort.fromParts("127.0.0.1", 8888)));
./proxy/src/test/java/org/apache/rocketmq/proxy/service/route/LocalTopicRouteServiceTest.java:20:import com.google.common.net.HostAndPort;
./proxy/src/test/java/org/apache/rocketmq/proxy/service/route/LocalTopicRouteServiceTest.java:100:            Lists.newArrayList(new Address(Address.AddressScheme.IPv4, HostAndPort.fromParts(
./proxy/src/test/java/org/apache/rocketmq/proxy/service/route/LocalTopicRouteServiceTest.java:101:                HostAndPort.fromString(BROKER_ADDR).getHost(),
./remoting/src/main/java/org/apache/rocketmq/remoting/netty/NettyRemotingClient.java:274:        String[] hostAndPort = this.getHostAndPort(addr);
./remoting/src/main/java/org/apache/rocketmq/remoting/netty/NettyRemotingClient.java:331:                        String[] hostAndPort = getHostAndPort(proxy.getAddr());
./remoting/src/main/java/org/apache/rocketmq/remoting/netty/NettyRemotingClient.java:355:    private String[] getHostAndPort(String address) {
./remoting/src/main/java/org/apache/rocketmq/remoting/netty/NettyRemotingClient.java:701:                    String[] hostAndPort = getHostAndPort(addr);
./remoting/src/main/java/org/apache/rocketmq/remoting/netty/NettyRemotingClient.java:1017:                        String[] hostAndPort = getHostAndPort(channelAddress);
./proxy/src/main/java/org/apache/rocketmq/proxy/metrics/ProxyMetricsManager.java:151:                String[] split = item.split(":");
./proxy/src/main/java/org/apache/rocketmq/proxy/metrics/ProxyMetricsManager.java:191:                    String[] split = item.split(":");
./proxy/src/main/java/org/apache/rocketmq/proxy/grpc/v2/common/GrpcClientSettingsManager.java:118:                final String[] split = metricCollectorAddress.split(":");
./proxy/src/main/java/org/apache/rocketmq/proxy/service/channel/SimpleChannel.java:91:        String[] segments = address.split(":");
./proxy/src/main/java/org/apache/rocketmq/proxy/service/route/MessageQueueSelector.java:97:                String[] item = broker.split(":");
./tools/src/main/java/org/apache/rocketmq/tools/command/container/RemoveBrokerSubCommand.java:61:            String[] brokerIdentities = commandLine.getOptionValue('b').trim().split(":");
./tools/src/main/java/org/apache/rocketmq/tools/admin/DefaultMQAdminExtImpl.java:1022:                    String[] items = oldOrderConf.split(":");
./tools/src/main/java/org/apache/rocketmq/tools/admin/DefaultMQAdminExtImpl.java:1026:            String[] items = value.split(":");
./remoting/src/main/java/org/apache/rocketmq/remoting/netty/NettyRemotingClient.java:356:        return address.split(":");
./remoting/src/main/java/org/apache/rocketmq/remoting/common/RemotingHelper.java:98:        int split = addr.lastIndexOf(":");
./remoting/src/main/java/org/apache/rocketmq/remoting/common/RemotingHelper.java:251:        String[] addressSplits = address.split(":");
./container/src/main/java/org/apache/rocketmq/container/BrokerContainerStartup.java:123:            return brokerConfigList.split(":");
./common/src/main/java/org/apache/rocketmq/common/utils/NetworkUtil.java:149:        int split = addr.lastIndexOf(":");
./common/src/main/java/org/apache/rocketmq/common/MixAll.java:144:        if (wsDomainName.indexOf(":") > 0) {
./common/src/main/java/org/apache/rocketmq/common/MixAll.java:168:            int split = brokerAddr.lastIndexOf(":");
./broker/src/main/java/org/apache/rocketmq/broker/metrics/BrokerMetricsManager.java:269:                String[] split = item.split(":");
./broker/src/main/java/org/apache/rocketmq/broker/metrics/BrokerMetricsManager.java:308:                    String[] split = item.split(":");
./broker/src/main/java/org/apache/rocketmq/broker/out/BrokerOuterAPI.java:202:            int index = domain.indexOf(":");
./acl/src/main/java/org/apache/rocketmq/acl/common/AclUtils.java:82:                    if (minus <= netAddress.lastIndexOf(":")) {
./acl/src/main/java/org/apache/rocketmq/acl/common/AclUtils.java:86:                    if (minus <= netAddress.lastIndexOf(":", netAddress.lastIndexOf(":") - 1)) {
./acl/src/main/java/org/apache/rocketmq/acl/common/AclUtils.java:156:        return netAddress.indexOf(':') > -1;
./controller/src/main/java/org/apache/rocketmq/controller/metrics/ControllerMetricsManager.java:306:                String[] pair = label.split(":");
./controller/src/main/java/org/apache/rocketmq/controller/metrics/ControllerMetricsManager.java:341:                    String[] pair = header.split(":");
./controller/src/main/java/org/apache/rocketmq/controller/impl/JRaftController.java:111:        nettyServerConfig.setListenPort(Integer.parseInt(this.peerIdToAddr.get(serverId).split(":")[1]));
./test/src/main/java/org/apache/rocketmq/test/schema/SchemaTools.java:238:                String[] items = line.split(":");
./client/src/main/java/org/apache/rocketmq/client/impl/factory/MQClientInstance.java:230:                String[] item = broker.split(":");

~~~

#### 2. bash

~~~
cd /testbed; cat remoting/src/main/java/org/apache/rocketmq/remoting/common/RemotingHelper.java remoting/src/main/java/org/apache/rocketmq/remoting/common/NetworkUtil.java; ls remoting/src/test/java/org/apache/rocketmq/remoting/* ; cat remoting/src/test/java/org/apache/rocketmq/remoting/netty/NettyRemotingClientTest.java
~~~

**Result 2**

~~~
exit code 0, 0.3s
cat: remoting/src/main/java/org/apache/rocketmq/remoting/common/NetworkUtil.java: No such file or directory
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
package org.apache.rocketmq.remoting.common;

import io.netty.channel.Channel;
import io.netty.channel.ChannelFuture;
import io.netty.channel.ChannelFutureListener;
import io.netty.util.Attribute;
import io.netty.util.AttributeKey;
import org.apache.commons.lang3.StringUtils;
import org.apache.rocketmq.common.constant.LoggerName;
import org.apache.rocketmq.common.utils.NetworkUtil;
import org.apache.rocketmq.logging.org.slf4j.Logger;
import org.apache.rocketmq.logging.org.slf4j.LoggerFactory;
import org.apache.rocketmq.remoting.exception.RemotingCommandException;
import org.apache.rocketmq.remoting.exception.RemotingConnectException;
import org.apache.rocketmq.remoting.exception.RemotingSendRequestException;
import org.apache.rocketmq.remoting.exception.RemotingTimeoutException;
import org.apache.rocketmq.remoting.netty.AttributeKeys;
import org.apache.rocketmq.remoting.netty.NettySystemConfig;
import org.apache.rocketmq.remoting.protocol.RemotingCommand;
import org.apache.rocketmq.remoting.protocol.RequestCode;
import org.apache.rocketmq.remoting.protocol.ResponseCode;

import java.io.IOException;
import java.lang.reflect.Field;
import java.net.InetSocketAddress;
import java.net.SocketAddress;
import java.nio.ByteBuffer;
import java.nio.channels.SocketChannel;
import java.util.HashMap;
import java.util.Map;

public class RemotingHelper {
    public static final String DEFAULT_CHARSET = "UTF-8";
    public static final String DEFAULT_CIDR_ALL = "0.0.0.0/0";

    private static final Logger log = LoggerFactory.getLogger(LoggerName.ROCKETMQ_REMOTING_NAME);

    public static final Map<Integer, String> REQUEST_CODE_MAP = new HashMap<Integer, String>() {
        {
            try {
                Field[] f = RequestCode.class.getFields();
                for (Field field : f) {
                    if (field.getType() == int.class) {
                        put((int) field.get(null), field.getName().toLowerCase());
                    }
                }
            } catch (IllegalAccessException ignore) {
            }
        }
    };

    public static final Map<Integer, String> RESPONSE_CODE_MAP = new HashMap<Integer, String>() {
        {
            try {
                Field[] f = ResponseCode.class.getFields();
                for (Field field : f) {
                    if (field.getType() == int.class) {
                        put((int) field.get(null), field.getName().toLowerCase());
                    }
                }
            } catch (IllegalAccessException ignore) {
            }
        }
    };

    public static <T> T getAttributeValue(AttributeKey<T> key, final Channel channel) {
        if (channel.hasAttr(key)) {
            Attribute<T> attribute = channel.attr(key);
            return attribute.get();
        }
        return null;
    }

    public static <T> void setPropertyToAttr(final Channel channel, AttributeKey<T> attributeKey, T value) {
        if (channel == null) {
            return;
        }
        channel.attr(attributeKey).set(value);
    }

    public static SocketAddress string2SocketAddress(final String addr) {
        int split = addr.lastIndexOf(":");
        String host = addr.substring(0, split);
        String port = addr.substring(split + 1);
        InetSocketAddress isa = new InetSocketAddress(host, Integer.parseInt(port));
        return isa;
    }

    public static RemotingCommand invokeSync(final String addr, final RemotingCommand request,
        final long timeoutMillis) throws InterruptedException, RemotingConnectException,
        RemotingSendRequestException, RemotingTimeoutException, RemotingCommandException {
        long beginTime = System.currentTimeMillis();
        SocketAddress socketAddress = NetworkUtil.string2SocketAddress(addr);
        SocketChannel socketChannel = connect(socketAddress);
        if (socketChannel != null) {
            boolean sendRequestOK = false;

            try {

                socketChannel.configureBlocking(true);

                //bugfix  http://bugs.sun.com/bugdatabase/view_bug.do?bug_id=4614802
                socketChannel.socket().setSoTimeout((int) timeoutMillis);

                ByteBuffer byteBufferRequest = request.encode();
                while (byteBufferRequest.hasRemaining()) {
                    int length = socketChannel.write(byteBufferRequest);
                    if (length > 0) {
                        if (byteBufferRequest.hasRemaining()) {
                            if ((System.currentTimeMillis() - beginTime) > timeoutMillis) {

                                throw new RemotingSendRequestException(addr);
                            }
                        }
                    } else {
                        throw new RemotingSendRequestException(addr);
                    }

                    Thread.sleep(1);
                }

                sendRequestOK = true;

                ByteBuffer byteBufferSize = ByteBuffer.allocate(4);
                while (byteBufferSize.hasRemaining()) {
                    int length = socketChannel.read(byteBufferSize);

...[12709 characters omitted]...
nd> future0 = new CompletableFuture<>();
        future0.completeExceptionally(new RemotingSendRequestException(null));
        doReturn(future0).when(remotingClient).invoke(anyString(), any(RemotingCommand.class), anyLong());

        CompletableFuture<RemotingCommand> future = remotingClient.invoke("0.0.0.0", request, 1000);
        Throwable thrown = catchThrowable(future::get);
        assertThat(thrown.getCause()).isInstanceOf(RemotingSendRequestException.class);
    }

    @Test
    public void testRemotingTimeoutException() throws Exception {
        RemotingCommand request = RemotingCommand.createRequestCommand(RequestCode.PULL_MESSAGE, null);

        RemotingCommand response = RemotingCommand.createResponseCommand(null);
        response.setCode(ResponseCode.SUCCESS);
        CompletableFuture<RemotingCommand> future0 = new CompletableFuture<>();
        future0.completeExceptionally(new RemotingTimeoutException(""));
        doReturn(future0).when(remotingClient).invoke(anyString(), any(RemotingCommand.class), anyLong());

        CompletableFuture<RemotingCommand> future = remotingClient.invoke("0.0.0.0", request, 1000);
        Throwable thrown = catchThrowable(future::get);
        assertThat(thrown.getCause()).isInstanceOf(RemotingTimeoutException.class);
    }

    @Test
    public void testRemotingException() throws Exception {
        RemotingCommand request = RemotingCommand.createRequestCommand(RequestCode.PULL_MESSAGE, null);

        CompletableFuture<RemotingCommand> future0 = new CompletableFuture<>();
        future0.completeExceptionally(new RemotingException(""));
        doReturn(future0).when(remotingClient).invoke(anyString(), any(RemotingCommand.class), anyLong());

        CompletableFuture<RemotingCommand> future = remotingClient.invoke("0.0.0.0", request, 1000);
        Throwable thrown = catchThrowable(future::get);
        assertThat(thrown.getCause()).isInstanceOf(RemotingException.class);
    }

    @Test
    public void testInvokeOnewayException() throws Exception {
        String addr = "0.0.0.0";
        try {
            remotingClient.invokeOneway(addr, null, 1000);
        } catch (RemotingConnectException e) {
            assertThat(e.getMessage()).contains(addr);
        }
    }

    @Test
    public void testInvoke0() throws ExecutionException, InterruptedException {
        RemotingCommand request = RemotingCommand.createRequestCommand(RequestCode.PULL_MESSAGE, null);
        RemotingCommand response = RemotingCommand.createResponseCommand(null);
        response.setCode(ResponseCode.SUCCESS);
        Channel channel = new MockChannel() {
            @Override
            public ChannelFuture writeAndFlush(Object msg) {
                ResponseFuture responseFuture = remotingClient.responseTable.get(request.getOpaque());
                responseFuture.setResponseCommand(response);
                responseFuture.executeInvokeCallback();
                return super.writeAndFlush(msg);
            }
        };
        CompletableFuture<ResponseFuture> future = remotingClient.invoke0(channel, request, 1000L);
        assertThat(future.get().getResponseCommand()).isEqualTo(response);
    }

    @Test
    public void testInvoke0WithException() {
        RemotingCommand request = RemotingCommand.createRequestCommand(RequestCode.PULL_MESSAGE, null);
        RemotingCommand response = RemotingCommand.createResponseCommand(null);
        response.setCode(ResponseCode.SUCCESS);
        Channel channel = new MockChannel() {
            @Override
            public ChannelFuture writeAndFlush(Object msg) {
                ResponseFuture responseFuture = remotingClient.responseTable.get(request.getOpaque());
                responseFuture.executeInvokeCallback();
                return super.writeAndFlush(msg);
            }
        };
        CompletableFuture<ResponseFuture> future = remotingClient.invoke0(channel, request, 1000L);
        assertThatThrownBy(future::get).getCause().isInstanceOf(RemotingException.class);
    }

    @Test
    public void testInvokeSync() throws RemotingSendRequestException, RemotingTimeoutException, InterruptedException {
        remotingClient.registerRPCHook(rpcHookMock);

        Channel channel = new LocalChannel();
        RemotingCommand request = RemotingCommand.createRequestCommand(RequestCode.PULL_MESSAGE, null);
        RemotingCommand response = RemotingCommand.createResponseCommand(null);
        response.setCode(ResponseCode.SUCCESS);
        ResponseFuture responseFuture = new ResponseFuture(channel, request.getOpaque(), request, 1000, new InvokeCallback() {
            @Override
            public void operationComplete(ResponseFuture responseFuture) {

            }
        }, new SemaphoreReleaseOnlyOnce(new Semaphore(1)));
        responseFuture.setResponseCommand(response);
        CompletableFuture<ResponseFuture> future = new CompletableFuture<>();
        future.complete(responseFuture);

        doReturn(future).when(remotingClient).invoke0(any(Channel.class), any(RemotingCommand.class), anyLong());
        RemotingCommand actual = remotingClient.invokeSyncImpl(channel, request, 1000);
        assertThat(actual).isEqualTo(response);

        verify(rpcHookMock).doBeforeRequest(anyString(), eq(request));
        verify(rpcHookMock).doAfterResponse(anyString(), eq(request), eq(response));
    }

    @Test
    public void testInvokeAsync() {
        remotingClient.registerRPCHook(rpcHookMock);
        Channel channel = new LocalChannel();
        RemotingCommand request = RemotingCommand.createRequestCommand(RequestCode.PULL_MESSAGE, null);
        RemotingCommand response = RemotingCommand.createResponseCommand(null);
        response.setCode(ResponseCode.SUCCESS);
        ResponseFuture responseFuture = new ResponseFuture(channel, request.getOpaque(), request, 1000, new InvokeCallback() {
            @Override
            public void operationComplete(ResponseFuture responseFuture) {

            }
        }, new SemaphoreReleaseOnlyOnce(new Semaphore(1)));
        responseFuture.setResponseCommand(response);
        CompletableFuture<ResponseFuture> future = new CompletableFuture<>();
        future.complete(responseFuture);

        doReturn(future).when(remotingClient).invoke0(any(Channel.class), any(RemotingCommand.class), anyLong());

        InvokeCallback callback = mock(InvokeCallback.class);
        remotingClient.invokeAsyncImpl(channel, request, 1000, callback);
        verify(callback, times(1)).operationSucceed(eq(response));
        verify(callback, times(1)).operationComplete(eq(responseFuture));
        verify(callback, never()).operationFail(any());

        verify(rpcHookMock).doBeforeRequest(anyString(), eq(request));
        verify(rpcHookMock).doAfterResponse(anyString(), eq(request), eq(response));
    }

    @Test
    public void testInvokeAsyncFail() {
        remotingClient.registerRPCHook(rpcHookMock);
        RemotingCommand request = RemotingCommand.createRequestCommand(RequestCode.PULL_MESSAGE, null);

        Channel channel = new LocalChannel();
        CompletableFuture<ResponseFuture> future = new CompletableFuture<>();
        future.completeExceptionally(new RemotingException(null));

        doReturn(future).when(remotingClient).invoke0(any(Channel.class), any(RemotingCommand.class), anyLong());

        InvokeCallback callback = mock(InvokeCallback.class);
        remotingClient.invokeAsyncImpl(channel, request, 1000, callback);
        verify(callback, never()).operationSucceed(any());
        verify(callback, times(1)).operationComplete(any());
        verify(callback, times(1)).operationFail(any());

        verify(rpcHookMock).doBeforeRequest(anyString(), eq(request));
        verify(rpcHookMock, never()).doAfterResponse(anyString(), eq(request), any());
    }

    @Test
    public void testInvokeImpl() throws ExecutionException, InterruptedException {
        remotingClient.registerRPCHook(rpcHookMock);
        Channel channel = new LocalChannel();
        RemotingCommand request = RemotingCommand.createRequestCommand(RequestCode.PULL_MESSAGE, null);
        RemotingCommand response = RemotingCommand.createResponseCommand(null);
        response.setCode(ResponseCode.SUCCESS);
        ResponseFuture responseFuture = new ResponseFuture(channel, request.getOpaque(), request, 1000, new InvokeCallback() {
            @Override
            public void operationComplete(ResponseFuture responseFuture) {

            }
        }, new SemaphoreReleaseOnlyOnce(new Semaphore(1)));
        responseFuture.setResponseCommand(response);
        CompletableFuture<ResponseFuture> future = new CompletableFuture<>();
        future.complete(responseFuture);

        doReturn(future).when(remotingClient).invoke0(any(Channel.class), any(RemotingCommand.class), anyLong());

        CompletableFuture<ResponseFuture> future0 = remotingClient.invokeImpl(channel, request, 1000);
        assertThat(future0.get()).isEqualTo(responseFuture);

        verify(rpcHookMock).doBeforeRequest(anyString(), eq(request));
        verify(rpcHookMock).doAfterResponse(anyString(), eq(request), eq(response));
    }

    @Test
    public void testInvokeImplFail() {
        remotingClient.registerRPCHook(rpcHookMock);
        RemotingCommand request = RemotingCommand.createRequestCommand(RequestCode.PULL_MESSAGE, null);

        Channel channel = new LocalChannel();
        CompletableFuture<ResponseFuture> future = new CompletableFuture<>();
        future.completeExceptionally(new RemotingException(null));

        doReturn(future).when(remotingClient).invoke0(any(Channel.class), any(RemotingCommand.class), anyLong());

        assertThatThrownBy(() -> remotingClient.invokeImpl(channel, request, 1000).get()).getCause().isInstanceOf(RemotingException.class);

        verify(rpcHookMock).doBeforeRequest(anyString(), eq(request));
        verify(rpcHookMock, never()).doAfterResponse(anyString(), eq(request), any());
    }
}

~~~

#### 3. bash

~~~
cd /testbed; sed -n 185,340p remoting/src/main/java/org/apache/rocketmq/remoting/common/RemotingHelper.java; grep -rn "getHostAndPort\|parseHostFromAddress\|parseSocketAddress\|HostAndPort\|string2SocketAddress\|normalizeHostAddress\|convert2IpString\|socketAddress2String" --include=*.java . | grep -v "^./proxy.*HostAndPort"
~~~

**Result 3**

~~~
exit code 0, 0.4s
            } finally {
                try {
                    socketChannel.close();
                } catch (IOException e) {
                    e.printStackTrace();
                }
            }
        } else {
            throw new RemotingConnectException(addr);
        }
    }

    public static String parseChannelRemoteAddr(final Channel channel) {
        if (null == channel) {
            return "";
        }
        String addr = getProxyProtocolAddress(channel);
        if (StringUtils.isNotBlank(addr)) {
            return addr;
        }
        Attribute<String> att = channel.attr(AttributeKeys.REMOTE_ADDR_KEY);
        if (att == null) {
            // mocked in unit test
            return parseChannelRemoteAddr0(channel);
        }
        addr = att.get();
        if (addr == null) {
            addr = parseChannelRemoteAddr0(channel);
            att.set(addr);
        }
        return addr;
    }

    private static String getProxyProtocolAddress(Channel channel) {
        if (!channel.hasAttr(AttributeKeys.PROXY_PROTOCOL_ADDR)) {
            return null;
        }
        String proxyProtocolAddr = getAttributeValue(AttributeKeys.PROXY_PROTOCOL_ADDR, channel);
        String proxyProtocolPort = getAttributeValue(AttributeKeys.PROXY_PROTOCOL_PORT, channel);
        if (StringUtils.isBlank(proxyProtocolAddr) || proxyProtocolPort == null) {
            return null;
        }
        return proxyProtocolAddr + ":" + proxyProtocolPort;
    }

    private static String parseChannelRemoteAddr0(final Channel channel) {
        SocketAddress remote = channel.remoteAddress();
        final String addr = remote != null ? remote.toString() : "";

        if (addr.length() > 0) {
            int index = addr.lastIndexOf("/");
            if (index >= 0) {
                return addr.substring(index + 1);
            }

            return addr;
        }

        return "";
    }

    public static String parseHostFromAddress(String address) {
        if (address == null) {
            return "";
        }

        String[] addressSplits = address.split(":");
        if (addressSplits.length < 1) {
            return "";
        }

        return addressSplits[0];
    }

    public static String parseSocketAddressAddr(SocketAddress socketAddress) {
        if (socketAddress != null) {
            // Default toString of InetSocketAddress is "hostName/IP:port"
            final String addr = socketAddress.toString();
            int index = addr.lastIndexOf("/");
            return (index != -1) ? addr.substring(index + 1) : addr;
        }
        return "";
    }

    public static Integer parseSocketAddressPort(SocketAddress socketAddress) {
        if (socketAddress instanceof InetSocketAddress) {
            return ((InetSocketAddress) socketAddress).getPort();
        }
        return -1;
    }

    public static int ipToInt(String ip) {
        String[] ips = ip.split("\\.");
        return (Integer.parseInt(ips[0]) << 24)
            | (Integer.parseInt(ips[1]) << 16)
            | (Integer.parseInt(ips[2]) << 8)
            | Integer.parseInt(ips[3]);
    }

    public static boolean ipInCIDR(String ip, String cidr) {
        int ipAddr = ipToInt(ip);
        String[] cidrArr = cidr.split("/");
        int netId = Integer.parseInt(cidrArr[1]);
        int mask = 0xFFFFFFFF << (32 - netId);
        int cidrIpAddr = ipToInt(cidrArr[0]);

        return (ipAddr & mask) == (cidrIpAddr & mask);
    }

    public static SocketChannel connect(SocketAddress remote) {
        return connect(remote, 1000 * 5);
    }

    public static SocketChannel connect(SocketAddress remote, final int timeoutMillis) {
        SocketChannel sc = null;
        try {
            sc = SocketChannel.open();
            sc.configureBlocking(true);
            sc.socket().setSoLinger(false, -1);
            sc.socket().setTcpNoDelay(true);
            if (NettySystemConfig.socketSndbufSize > 0) {
                sc.socket().setReceiveBufferSize(NettySystemConfig.socketSndbufSize);
            }
            if (NettySystemConfig.socketRcvbufSize > 0) {
                sc.socket().setSendBufferSize(NettySystemConfig.socketRcvbufSize);
            }
            sc.socket().connect(remote, timeoutMillis);
            sc.configureBlocking(false);
            return sc;
        } catch (Exception e) {
            if (sc != null) {
                try {
                    sc.close();
                } catch (IOException e1) {
                    e1.printStackTrace();
                }
            }
        }

        return null;
    }

    public static void closeChannel(Channel channel) {
        final String addrRemote = RemotingHelper.parseChannelRemoteAddr(channel);
        if ("".equals(addrRemote)) {
            channel.close();
        } else {
            channel.close().addListener(new ChannelFutureListener() {
                @Override
                public void operationComplete(ChannelFuture future) throws Exception {
                    log.info("closeChannel: close the connection to remote address[{}] result: {}", addrRemote,
                        future.isSuccess());
                }
            });
        }
    }
./proxy/src/main/java/org/apache/rocketmq/proxy/remoting/channel/RemotingChannel.java:74:            NetworkUtil.socketAddress2String(parent.remoteAddress()),
./proxy/src/main/java/org/apache/rocketmq/proxy/remoting/channel/RemotingChannel.java:75:            NetworkUtil.socketAddress2String(parent.localAddress()));
./proxy/src/main/java/org/apache/rocketmq/proxy/remoting/channel/RemotingChannel.java:78:        this.remoteAddress = NetworkUtil.socketAddress2String(parent.remoteAddress());
./proxy/src/main/java/org/apache/rocketmq/proxy/remoting/channel/RemotingChannel.java:79:        this.localAddress = NetworkUtil.socketAddress2String(parent.localAddress());
./proxy/src/main/java/org/apache/rocketmq/proxy/remoting/activity/AbstractRemotingActivity.java:130:            .se
...[3635 characters omitted]...
annelTest.java:111:        consumeMessageDirectlyMessageExt.setBornHost(NetworkUtil.string2SocketAddress("127.0.0.2:8888"));
./proxy/src/test/java/org/apache/rocketmq/proxy/service/relay/ProxyChannelTest.java:112:        consumeMessageDirectlyMessageExt.setStoreHost(NetworkUtil.string2SocketAddress("127.0.0.1:10911"));
./tools/src/main/java/org/apache/rocketmq/tools/command/message/QueryMsgByUniqueKeySubCommand.java:93:        System.out.printf(strFormat, "Born Host:", RemotingHelper.parseSocketAddressAddr(msg.getBornHost()));
./tools/src/main/java/org/apache/rocketmq/tools/command/message/QueryMsgByUniqueKeySubCommand.java:94:        System.out.printf(strFormat, "Store Host:", RemotingHelper.parseSocketAddressAddr(msg.getStoreHost()));
./tools/src/main/java/org/apache/rocketmq/tools/command/message/QueryMsgByIdSubCommand.java:122:            RemotingHelper.parseSocketAddressAddr(msg.getBornHost())
./tools/src/main/java/org/apache/rocketmq/tools/command/message/QueryMsgByIdSubCommand.java:127:            RemotingHelper.parseSocketAddressAddr(msg.getStoreHost())
./tools/src/main/java/org/apache/rocketmq/tools/admin/DefaultMQAdminExtImpl.java:1317:        return this.mqClientInstance.getMQClientAPIImpl().consumeMessageDirectly(NetworkUtil.socketAddress2String(msg.getStoreHost()), consumerGroup, clientId, msg.getTopic(), msgId, timeoutMillis);
./tools/src/main/java/org/apache/rocketmq/tools/admin/DefaultMQAdminExtImpl.java:1326:            return this.mqClientInstance.getMQClientAPIImpl().consumeMessageDirectly(NetworkUtil.socketAddress2String(msg.getStoreHost()), consumerGroup, clientId, topic, msgId, timeoutMillis);
./tools/src/main/java/org/apache/rocketmq/tools/admin/DefaultMQAdminExtImpl.java:1329:            return this.mqClientInstance.getMQClientAPIImpl().consumeMessageDirectly(NetworkUtil.socketAddress2String(msg.getStoreHost()), consumerGroup, clientId, topic, msgClient.getOffsetMsgId(), timeoutMillis);
./tools/src/main/java/org/apache/rocketmq/tools/admin/DefaultMQAdminExtImpl.java:1531:                    String addr = NetworkUtil.convert2IpString(brokerData.getBrokerAddrs().get(MixAll.MASTER_ID));
./tools/src/main/java/org/apache/rocketmq/tools/admin/DefaultMQAdminExtImpl.java:1532:                    if (NetworkUtil.socketAddress2String(msg.getStoreHost()).equals(addr)) {
./tools/src/main/java/org/apache/rocketmq/tools/admin/DefaultMQAdminExtImpl.java:1562:                        if (addr.equals(NetworkUtil.socketAddress2String(msg.getStoreHost()))) {
./tools/src/main/java/org/apache/rocketmq/tools/admin/DefaultMQAdminExtImpl.java:1766:        return this.mqClientInstance.getMQClientAPIImpl().resumeCheckHalfMessage(NetworkUtil.socketAddress2String(msg.getStoreHost()), msgId, timeoutMillis);
./tools/src/main/java/org/apache/rocketmq/tools/admin/DefaultMQAdminExtImpl.java:1774:            return this.mqClientInstance.getMQClientAPIImpl().resumeCheckHalfMessage(NetworkUtil.socketAddress2String(msg.getStoreHost()), msgId, timeoutMillis);
./tools/src/main/java/org/apache/rocketmq/tools/admin/DefaultMQAdminExtImpl.java:1777:            return this.mqClientInstance.getMQClientAPIImpl().resumeCheckHalfMessage(NetworkUtil.socketAddress2String(msg.getStoreHost()), msgClient.getOffsetMsgId(), timeoutMillis);
./remoting/src/main/java/org/apache/rocketmq/remoting/netty/NettyRemotingServer.java:552:            int localPort = RemotingHelper.parseSocketAddressPort(ctx.channel().localAddress());
./remoting/src/main/java/org/apache/rocketmq/remoting/netty/NettyRemotingClient.java:274:        String[] hostAndPort = this.getHostAndPort(addr);
./remoting/src/main/java/org/apache/rocketmq/remoting/netty/NettyRemotingClient.java:331:                        String[] hostAndPort = getHostAndPort(proxy.getAddr());
./remoting/src/main/java/org/apache/rocketmq/remoting/netty/NettyRemotingClient.java:355:    private String[] getHostAndPort(String address) {
./remoting/src/main/java/org/apache/rocketmq/remoting/netty/NettyRemotingClient.java:701:                    String[] hostAndPort = getHostAndPort(addr);
./remoting/src/main/java/org/apache/rocketmq/remoting/netty/NettyRemotingClient.java:1017:                        String[] hostAndPort = getHostAndPort(channelAddress);
./remoting/src/main/java/org/apache/rocketmq/remoting/netty/NettyRemotingClient.java:1098:            final String local = localAddress == null ? "UNKNOWN" : RemotingHelper.parseSocketAddressAddr(localAddress);
./remoting/src/main/java/org/apache/rocketmq/remoting/netty/NettyRemotingClient.java:1099:            final String remote = remoteAddress == null ? "UNKNOWN" : RemotingHelper.parseSocketAddressAddr(remoteAddress);
./remoting/src/main/java/org/apache/rocketmq/remoting/common/RemotingHelper.java:97:    public static SocketAddress string2SocketAddress(final String addr) {
./remoting/src/main/java/org/apache/rocketmq/remoting/common/RemotingHelper.java:109:        SocketAddress socketAddress = NetworkUtil.string2SocketAddress(addr);
./remoting/src/main/java/org/apache/rocketmq/remoting/common/RemotingHelper.java:246:    public static String parseHostFromAddress(String address) {
./remoting/src/main/java/org/apache/rocketmq/remoting/common/RemotingHelper.java:259:    public static String parseSocketAddressAddr(SocketAddress socketAddress) {
./remoting/src/main/java/org/apache/rocketmq/remoting/common/RemotingHelper.java:269:    public static Integer parseSocketAddressPort(SocketAddress socketAddress) {
./remoting/src/test/java/org/apache/rocketmq/remoting/ProxyProtocolTest.java:110:            socket.connect(NetworkUtil.string2SocketAddress(addr));
./remoting/src/test/java/org/apache/rocketmq/remoting/SubRemotingServerTest.java:61:                request.setRemark(String.valueOf(RemotingHelper.parseSocketAddressPort(ctx.channel().localAddress())));
./remoting/src/test/java/org/apache/rocketmq/remoting/TlsTest.java:382:            socket.connect(NetworkUtil.string2SocketAddress(addr));
./container/src/main/java/org/apache/rocketmq/container/BrokerContainerStartup.java:299:                        NetworkUtil.string2SocketAddress(addr);
./common/src/main/java/org/apache/rocketmq/common/utils/NetworkUtil.java:108:                            ipv6Result.add(normalizeHostAddress(address));
./common/src/main/java/org/apache/rocketmq/common/utils/NetworkUtil.java:110:                            ipv4Result.add(normalizeHostAddress(address));
./common/src/main/java/org/apache/rocketmq/common/utils/NetworkUtil.java:132:            return normalizeHostAddress(localHost);
./common/src/main/java/org/apache/rocketmq/common/utils/NetworkUtil.java:140:    public static String normalizeHostAddress(final InetAddress localHost) {
./common/src/main/java/org/apache/rocketmq/common/utils/NetworkUtil.java:148:    public static SocketAddress string2SocketAddress(final String addr) {
./common/src/main/java/org/apache/rocketmq/common/utils/NetworkUtil.java:156:    public static String socketAddress2String(final SocketAddress addr) {
./common/src/main/java/org/apache/rocketmq/common/utils/NetworkUtil.java:165:    public static String convert2IpString(final String addr) {
./common/src/main/java/org/apache/rocketmq/common/utils/NetworkUtil.java:166:        return socketAddress2String(string2SocketAddress(addr));
./common/src/test/java/org/apache/rocketmq/common/NetworkUtilTest.java:34:        String result = NetworkUtil.convert2IpString("127.0.0.1:9876");
./common/src/test/java/org/apache/rocketmq/common/NetworkUtilTest.java:40:        String result = NetworkUtil.convert2IpString("localhost:9876");
./broker/src/main/java/org/apache/rocketmq/broker/transaction/queue/TransactionalMessageBridge.java:108:            RemotingHelper.parseSocketAddressAddr(this.storeHost), TransactionalMessageUtil.buildConsumerGroup(), mq.getTopic(),
./broker/src/main/java/org/apache/rocketmq/broker/processor/DefaultPullMessageResultHandler.java:286:            msgInner.setBornHost(NetworkUtil.string2SocketAddress(this.brokerController.getBrokerAddr()));
./broker/src/main/java/org/apache/rocketmq/broker/BrokerStartup.java:130:                    NetworkUtil.string2SocketAddress(addr);
./broker/src/main/java/org/apache/rocketmq/broker/BrokerPreOnlineService.java:88:            new HAConnectionStateNotificationRequest(HAConnectionState.TRANSFER, RemotingHelper.parseHostFromAddress(brokerAddr), true);
./broker/src/test/java/org/apache/rocketmq/broker/processor/PopReviveServiceTest.java:65:    private static final SocketAddress STORE_HOST = NetworkUtil.string2SocketAddress("127.0.0.1:8080");
./acl/src/main/java/org/apache/rocketmq/acl/plain/PlainAccessResource.java:203:            accessResource.setWhiteRemoteAddress(RemotingHelper.parseHostFromAddress(remoteAddress));
./store/src/main/java/org/apache/rocketmq/store/ha/autoswitch/AutoSwitchHAClient.java:345:                SocketAddress socketAddress = NetworkUtil.string2SocketAddress(addr);
./store/src/main/java/org/apache/rocketmq/store/ha/DefaultHAClient.java:255:                SocketAddress socketAddress = NetworkUtil.string2SocketAddress(addr);
./client/src/main/java/org/apache/rocketmq/client/impl/consumer/DefaultMQPushConsumerImpl.java:761:                    : RemotingHelper.parseSocketAddressAddr(msg.getStoreHost());
./client/src/main/java/org/apache/rocketmq/client/impl/consumer/DefaultMQPullConsumerImpl.java:628:                : RemotingHelper.parseSocketAddressAddr(msg.getStoreHost());
./client/src/main/java/org/apache/rocketmq/client/impl/ClientRemotingProcessor.java:241:                msg.setBornHost(NetworkUtil.string2SocketAddress(requestHeader.getBornHost()));
./client/src/main/java/org/apache/rocketmq/client/impl/ClientRemotingProcessor.java:245:                msg.setStoreHost(NetworkUtil.string2SocketAddress(requestHeader.getStoreHost()));
./client/src/main/java/org/apache/rocketmq/client/impl/MQAdminImpl.java:273:        return this.mQClientFactory.getMQClientAPIImpl().viewMessage(NetworkUtil.socketAddress2String(messageId.getAddress()),

~~~

#### 4. bash

~~~
cd /testbed; F=remoting/src/main/java/org/apache/rocketmq/remoting/netty/NettyRemotingClient.java; sed -n 255,440p $F; sed -n 660,760p $F; sed -n 995,1050p $F; git diff; sed -n 60,260p common/src/main/java/org/apache/rocketmq/common/utils/NetworkUtil.java
~~~

**Result 4**

~~~
exit code 0, 0.4s
        TimerTask timerTaskScanAvailableNameSrv = new TimerTask() {
            @Override
            public void run(Timeout timeout) {
                try {
                    NettyRemotingClient.this.scanAvailableNameSrv();
                } catch (Exception e) {
                    LOGGER.error("scanAvailableNameSrv exception", e);
                } finally {
                    timer.newTimeout(this, connectTimeoutMillis, TimeUnit.MILLISECONDS);
                }
            }
        };
        this.timer.newTimeout(timerTaskScanAvailableNameSrv, 0, TimeUnit.MILLISECONDS);
    }

    private Map.Entry<String, SocksProxyConfig> getProxy(String addr) {
        if (StringUtils.isBlank(addr) || !addr.contains(":")) {
            return null;
        }
        String[] hostAndPort = this.getHostAndPort(addr);
        for (Map.Entry<String, SocksProxyConfig> entry : proxyMap.entrySet()) {
            String cidr = entry.getKey();
            if (RemotingHelper.DEFAULT_CIDR_ALL.equals(cidr) || RemotingHelper.ipInCIDR(hostAndPort[0], cidr)) {
                return entry;
            }
        }
        return null;
    }

    private Bootstrap fetchBootstrap(String addr) {
        Map.Entry<String, SocksProxyConfig> proxyEntry = getProxy(addr);
        if (proxyEntry == null) {
            return bootstrap;
        }

        String cidr = proxyEntry.getKey();
        SocksProxyConfig socksProxyConfig = proxyEntry.getValue();

        LOGGER.info("Netty fetch bootstrap, addr: {}, cidr: {}, proxy: {}",
            addr, cidr, socksProxyConfig != null ? socksProxyConfig.getAddr() : "");

        Bootstrap bootstrapWithProxy = bootstrapMap.get(cidr);
        if (bootstrapWithProxy == null) {
            bootstrapWithProxy = createBootstrap(socksProxyConfig);
            Bootstrap old = bootstrapMap.putIfAbsent(cidr, bootstrapWithProxy);
            if (old != null) {
                bootstrapWithProxy = old;
            }
        }
        return bootstrapWithProxy;
    }

    private Bootstrap createBootstrap(final SocksProxyConfig proxy) {
        Bootstrap bootstrap = new Bootstrap();
        bootstrap.group(this.eventLoopGroupWorker).channel(NioSocketChannel.class)
            .option(ChannelOption.TCP_NODELAY, true)
            .option(ChannelOption.SO_KEEPALIVE, false)
            .option(ChannelOption.CONNECT_TIMEOUT_MILLIS, nettyClientConfig.getConnectTimeoutMillis())
            .option(ChannelOption.SO_SNDBUF, nettyClientConfig.getClientSocketSndBufSize())
            .option(ChannelOption.SO_RCVBUF, nettyClientConfig.getClientSocketRcvBufSize())
            .handler(new ChannelInitializer<SocketChannel>() {
                @Override
                public void initChannel(SocketChannel ch) {
                    ChannelPipeline pipeline = ch.pipeline();
                    if (nettyClientConfig.isUseTLS()) {
                        if (null != sslContext) {
                            pipeline.addFirst(defaultEventExecutorGroup,
                                "sslHandler", sslContext.newHandler(ch.alloc()));
                            LOGGER.info("Prepend SSL handler");
                        } else {
                            LOGGER.warn("Connections are insecure as SSLContext is null!");
                        }
                    }

                    // Netty Socks5 Proxy
                    if (proxy != null) {
                        String[] hostAndPort = getHostAndPort(proxy.getAddr());
                        pipeline.addFirst(new Socks5ProxyHandler(
                            new InetSocketAddress(hostAndPort[0], Integer.parseInt(hostAndPort[1])),
                            proxy.getUsername(), proxy.getPassword()));
                    }

                    pipeline.addLast(
                        nettyClientConfig.isDisableNettyWorkerGroup() ? null : defaultEventExecutorGroup,
                        new NettyEncoder(),
                        new NettyDecoder(),
                        new IdleStateHandler(0, 0, nettyClientConfig.getClientChannelMaxIdleTimeSeconds()),
                        new NettyConnectManageHandler(),
                        new NettyClientHandler());
                }
            });

        // Support Netty Socks5 Proxy
        if (proxy != null) {
            bootstrap.resolver(NoopAddressResolverGroup.INSTANCE);
        }
        return bootstrap;
    }

    // Do not use RemotingUtil, it will directly resolve the domain
    private String[] getHostAndPort(String address) {
        return address.split(":");
    }

    @Override
    public void shutdown() {
        try {
            this.timer.stop();

            for (String addr : this.channelTables.keySet()) {
                this.channelTables.get(addr).close();
            }

            this.channelWrapperTables.clear();
            this.channelTables.clear();

            this.eventLoopGroupWorker.shutdownGracefully();

            if (this.nettyEventExecutor != null) {
                this.nettyEventExecutor.shutdown();
            }

            if (this.defaultEventExecutorGroup != null) {
                this.defaultEventExecutorGroup.shutdownGracefully();
            }
        } catch (Exception e) {
            LOGGER.error("NettyRemotingClient shutdown exception, ", e);
        }

        if (this.publicExecutor != null) {
            try {
                this.publicExecutor.shutdown();
            } catch (Exception e) {
                LOGGER.error("NettyRemotingServer shutdown exception, ", e);
            }
        }

        if (this.scanExecutor != null) {
            try {
                this.scanExecutor.shutdown();
            } catch (Exception e) {
                LOGGER.error("NettyRemotingServer shutdown exception, ", e);
            }
        }
    }

    public void closeChannel(final String addr, final Channel channel) {
        if (null == channel) {
            return;
        }

        final String addrRemote = null == addr ? RemotingHelper.pa
...[3277 characters omitted]...
teNewConnection = true;
                }

                if (createNewConnection) {
                    String[] hostAndPort = getHostAndPort(addr);
                    ChannelFuture channelFuture = fetchBootstrap(addr)
                        .connect(hostAndPort[0], Integer.parseInt(hostAndPort[1]));
                    LOGGER.info("createChannel: begin to connect remote host[{}] asynchronously", addr);
                    cw = new ChannelWrapper(addr, channelFuture);
                    this.channelTables.put(addr, cw);
                    this.channelWrapperTables.put(channelFuture.channel(), cw);
                }
            } catch (Exception e) {
                LOGGER.error("createChannel: create channel exception", e);
            } finally {
                this.lockChannelTables.unlock();
            }
        } else {
            LOGGER.warn("createChannel: try to lock channel table, but timeout, {}ms", LOCK_TIMEOUT_MILLIS);
        }

        if (cw != null) {
            return waitChannelFuture(addr, cw);
        }

        return null;
    }

    private Channel waitChannelFuture(String addr, ChannelWrapper cw) {
        ChannelFuture channelFuture = cw.getChannelFuture();
        if (channelFuture.awaitUninterruptibly(this.nettyClientConfig.getConnectTimeoutMillis())) {
            if (cw.isOK()) {
                LOGGER.info("createChannel: connect remote host[{}] success, {}", addr, channelFuture.toString());
                return cw.getChannel();
            } else {
                LOGGER.warn("createChannel: connect remote host[{}] failed, {}", addr, channelFuture.toString());
            }
        } else {
            LOGGER.warn("createChannel: connect remote host[{}] timeout {}ms, {}", addr, this.nettyClientConfig.getConnectTimeoutMillis(),
                channelFuture.toString());
        }
        return null;
    }

    @Override
    public void invokeAsync(String addr, RemotingCommand request, long timeoutMillis, InvokeCallback invokeCallback)
        throws InterruptedException, RemotingConnectException, RemotingTooMuchRequestException, RemotingTimeoutException,
        RemotingSendRequestException {
        long beginStartTime = System.currentTimeMillis();
        final Channel channel = this.getAndCreateChannel(addr);
        String channelRemoteAddr = RemotingHelper.parseChannelRemoteAddr(channel);
        if (channel != null && channel.isActive()) {
            long costTime = System.currentTimeMillis() - beginStartTime;
            if (timeoutMillis < costTime) {
                throw new RemotingTooMuchRequestException("invokeAsync call the addr[" + channelRemoteAddr + "] timeout");
            }
            this.invokeAsyncImpl(channel, request, timeoutMillis - costTime, new InvokeCallbackWrapper(invokeCallback, addr));
        } else {
            this.closeChannel(addr, channel);
            throw new RemotingConnectException(addr);
        }
    }

    @Override
            } finally {
                lock.readLock().unlock();
            }
        }

        public long getLastResponseTime() {
            return this.lastResponseTime;
        }

        public void updateLastResponseTime() {
            this.lastResponseTime = System.currentTimeMillis();
        }

        public String getChannelAddress() {
            return channelAddress;
        }

        public boolean reconnect() {
            if (lock.writeLock().tryLock()) {
                try {
                    if (lastReconnectTimestamp == 0L || System.currentTimeMillis() - lastReconnectTimestamp > Duration.ofSeconds(nettyClientConfig.getMaxReconnectIntervalTimeSeconds()).toMillis()) {
                        channelToClose = channelFuture;
                        String[] hostAndPort = getHostAndPort(channelAddress);
                        channelFuture = fetchBootstrap(channelAddress)
                            .connect(hostAndPort[0], Integer.parseInt(hostAndPort[1]));
                        lastReconnectTimestamp = System.currentTimeMillis();
                        return true;
                    }
                } finally {
                    lock.writeLock().unlock();
                }
            }
            return false;
        }

        public boolean tryClose(Channel channel) {
            try {
                lock.readLock().lock();
                if (channelFuture != null) {
                    if (channelFuture.channel().equals(channel)) {
                        return true;
                    }
                }
            } finally {
                lock.readLock().unlock();
            }
            return false;
        }

        public void close() {
            try {
                lock.writeLock().lock();
                if (channelFuture != null) {
                    closeChannel(channelFuture.channel());
                }
                if (channelToClose != null) {
diff --git a/pom.xml b/pom.xml
index 342671712..5f2d045a4 100644
--- a/pom.xml
+++ b/pom.xml
@@ -391,7 +391,7 @@
                     <forkCount>1</forkCount>
                     <reuseForks>true</reuseForks>
                     <excludes>
-                        <exclude>**/IT*.java</exclude>
+<exclude>**/IT*.java</exclude><exclude>%regex[.*MixCommitlogTest.*]</exclude>
                     </excludes>
                 </configuration>
             </plugin>
            try {
                final Class<?> providerClazz = Class.forName("sun.nio.ch.EPollSelectorProvider");
                if (providerClazz != null) {
                    try {
                        final Method method = providerClazz.getMethod("provider");
                        if (method != null) {
                            final SelectorProvider selectorProvider = (SelectorProvider) method.invoke(null);
                            if (selectorProvider != null) {
                                result = selectorProvider.openSelector();
                            }
                        }
                    } catch (final Exception e) {
                        log.warn("Open ePoll Selector for linux platform exception", e);
                    }
                }
            } catch (final Exception e) {
                // ignore
            }
        }

        if (result == null) {
            result = Selector.open();
        }

        return result;
    }

    public static boolean isLinuxPlatform() {
        return isLinuxPlatform;
    }

    public static String getLocalAddress() {
        try {
            // Traversal Network interface to get the first non-loopback and non-private address
            Enumeration<NetworkInterface> enumeration = NetworkInterface.getNetworkInterfaces();
            ArrayList<String> ipv4Result = new ArrayList<>();
            ArrayList<String> ipv6Result = new ArrayList<>();
            while (enumeration.hasMoreElements()) {
                final NetworkInterface nif = enumeration.nextElement();
                if (isBridge(nif) || nif.isVirtual() || nif.isPointToPoint() || !nif.isUp()) {
                    continue;
                }

                final Enumeration<InetAddress> en = nif.getInetAddresses();
                while (en.hasMoreElements()) {
                    final InetAddress address = en.nextElement();
                    if (!address.isLoopbackAddress()) {
                        if (address instanceof Inet6Address) {
                            ipv6Result.add(normalizeHostAddress(address));
                        } else {
                            ipv4Result.add(normalizeHostAddress(address));
                        }
                    }
                }
            }

            // prefer ipv4
            if (!ipv4Result.isEmpty()) {
                for (String ip : ipv4Result) {
                    if (ip.startsWith("127.0") || ip.startsWith("192.168") || ip.startsWith("0.")) {
                        continue;
                    }

                    return ip;
                }

                return ipv4Result.get(ipv4Result.size() - 1);
            } else if (!ipv6Result.isEmpty()) {
                return ipv6Result.get(0);
            }
            //If failed to find,fall back to localhost
            final InetAddress localHost = InetAddress.getLocalHost();
            return normalizeHostAddress(localHost);
        } catch (Exception e) {
            log.error("Failed to obtain local address", e);
        }

        return null;
    }

    public static String normalizeHostAddress(final InetAddress localHost) {
        if (localHost instanceof Inet6Address) {
            return "[" + localHost.getHostAddress() + "]";
        } else {
            return localHost.getHostAddress();
        }
    }

    public static SocketAddress string2SocketAddress(final String addr) {
        int split = addr.lastIndexOf(":");
        String host = addr.substring(0, split);
        String port = addr.substring(split + 1);
        InetSocketAddress isa = new InetSocketAddress(host, Integer.parseInt(port));
        return isa;
    }

    public static String socketAddress2String(final SocketAddress addr) {
        StringBuilder sb = new StringBuilder();
        InetSocketAddress inetSocketAddress = (InetSocketAddress) addr;
        sb.append(inetSocketAddress.getAddress().getHostAddress());
        sb.append(":");
        sb.append(inetSocketAddress.getPort());
        return sb.toString();
    }

    public static String convert2IpString(final String addr) {
        return socketAddress2String(string2SocketAddress(addr));
    }

    private static boolean isBridge(NetworkInterface networkInterface) {
        try {
            if (isLinuxPlatform()) {
                String interfaceName = networkInterface.getName();
                File file = new File("/sys/class/net/" + interfaceName + "/bridge");
                return file.exists();
            }
        } catch (SecurityException e) {
            //Ignore
        }
        return false;
    }
}

~~~

#### 5. bash

~~~
cd /testbed; ls remoting/src/test/java/org/apache/rocketmq/remoting/* common/src/test/java/org/apache/rocketmq/common/utils; sed -n 17,110p remoting/src/test/java/org/apache/rocketmq/remoting/netty/NettyRemotingClientTest.java; cat remoting/src/test/java/org/apache/rocketmq/remoting/ProxyProtocolTest.java | sed -n 40,140p; git log --oneline -i --grep=ipv6 | head; sed -n 130,185p common/src/main/java/org/apache/rocketmq/common/MixAll.java; sed -n 185,250p broker/src/main/java/org/apache/rocketmq/broker/out/BrokerOuterAPI.java; sed -n 75,125p proxy/src/main/java/org/apache/rocketmq/proxy/service/channel/SimpleChannel.java; sed -n 100,115p controller/src/main/java/org/apache/rocketmq/controller/impl/JRaftController.java;cat common/src/test/java/org/apache/rocketmq/common/utils/NetworkUtilTest.java common/src/test/java/org/apache/rocketmq/common/NetworkUtilTest.java | sed -n 17,100p
~~~

**Result 5**

~~~
exit code 0, 0.5s
remoting/src/test/java/org/apache/rocketmq/remoting/ProxyProtocolTest.java
remoting/src/test/java/org/apache/rocketmq/remoting/RemotingServerTest.java
remoting/src/test/java/org/apache/rocketmq/remoting/SubRemotingServerTest.java
remoting/src/test/java/org/apache/rocketmq/remoting/TlsTest.java

common/src/test/java/org/apache/rocketmq/common/utils:
ConcurrentHashMapUtilsTest.java
IOTinyUtilsTest.java
NameServerAddressUtilsTest.java

remoting/src/test/java/org/apache/rocketmq/remoting/netty:
FileRegionEncoderTest.java
MockChannel.java
MockChannelPromise.java
NettyClientConfigTest.java
NettyRemotingAbstractTest.java
NettyRemotingClientTest.java
NettyRemotingServerTest.java
NettyServerConfigTest.java
RemotingCodeDistributionHandlerTest.java

remoting/src/test/java/org/apache/rocketmq/remoting/protocol:
CheckpointFileTest.java
ClusterInfoTest.java
ConsumeStatusTest.java
DataVersionTest.java
GroupListTest.java
LanguageCodeTest.java
NamespaceUtilTest.java
QueryConsumeTimeSpanBodyTest.java
RegisterBrokerBodyTest.java
RemotingCommandTest.java
RemotingSerializableTest.java
RequestSourceTest.java
RequestTypeTest.java
RocketMQSerializableTest.java
admin
body
filter
header
heartbeat
route
statictopic
subscription
topic

remoting/src/test/java/org/apache/rocketmq/remoting/rpc:
RpcRequestHeaderTest.java
package org.apache.rocketmq.remoting.netty;

import io.netty.channel.Channel;
import io.netty.channel.ChannelFuture;
import io.netty.channel.local.LocalChannel;
import java.util.concurrent.CompletableFuture;
import java.util.concurrent.ExecutionException;
import java.util.concurrent.ExecutorService;
import java.util.concurrent.Executors;
import java.util.concurrent.Semaphore;
import org.apache.rocketmq.remoting.InvokeCallback;
import org.apache.rocketmq.remoting.RPCHook;
import org.apache.rocketmq.remoting.common.SemaphoreReleaseOnlyOnce;
import org.apache.rocketmq.remoting.exception.RemotingConnectException;
import org.apache.rocketmq.remoting.exception.RemotingException;
import org.apache.rocketmq.remoting.exception.RemotingSendRequestException;
import org.apache.rocketmq.remoting.exception.RemotingTimeoutException;
import org.apache.rocketmq.remoting.protocol.RemotingCommand;
import org.apache.rocketmq.remoting.protocol.RequestCode;
import org.apache.rocketmq.remoting.protocol.ResponseCode;
import org.junit.Test;
import org.junit.runner.RunWith;
import org.mockito.Mock;
import org.mockito.Spy;
import org.mockito.junit.MockitoJUnitRunner;

import static org.assertj.core.api.Assertions.assertThat;
import static org.assertj.core.api.Assertions.assertThatThrownBy;
import static org.assertj.core.api.AssertionsForClassTypes.catchThrowable;
import static org.mockito.ArgumentMatchers.any;
import static org.mockito.ArgumentMatchers.anyLong;
import static org.mockito.ArgumentMatchers.anyString;
import static org.mockito.ArgumentMatchers.eq;
import static org.mockito.Mockito.doReturn;
import static org.mockito.Mockito.mock;
import static org.mockito.Mockito.never;
import static org.mockito.Mockito.times;
import static org.mockito.Mockito.verify;

@RunWith(MockitoJUnitRunner.class)
public class NettyRemotingClientTest {
    @Spy
    private NettyRemotingClient remotingClient = new NettyRemotingClient(new NettyClientConfig());
    @Mock
    private RPCHook rpcHookMock;

    @Test
    public void testSetCallbackExecutor() {
        ExecutorService customized = Executors.newCachedThreadPool();
        remotingClient.setCallbackExecutor(customized);
        assertThat(remotingClient.getCallbackExecutor()).isEqualTo(customized);
    }

    @Test
    public void testInvokeResponse() throws Exception {
        RemotingCommand request = RemotingCommand.createRequestCommand(RequestCode.PULL_MESSAGE, null);

        RemotingCommand response = RemotingCommand.createResponseCommand(null);
        response.setCode(ResponseCode.SUCCESS);
        ResponseFuture responseFuture = new ResponseFuture(null, request.getOpaque(), 3 * 1000, null, null);
        responseFuture.setResponseCommand(response);
        CompletableFuture<RemotingCommand> future0 = new CompletableFuture<>();
        future0.complete(responseFuture.getResponseCommand());
        doReturn(future0).when(remotingClient).invoke(anyString(), any(RemotingCommand.class), anyLong());

        CompletableFuture<RemotingCommand> future = remotingClient.invoke("0.0.0.0", request, 1000);
        RemotingCommand actual = future.get();
        assertThat(actual).isEqualTo(response);
    }

    @Test
    public void testRemotingSendRequestException() throws Exception {
        RemotingCommand request = RemotingCommand.createRequestCommand(RequestCode.PULL_MESSAGE, null);

        RemotingCommand response = RemotingCommand.createResponseCommand(null);
        response.setCode(ResponseCode.SUCCESS);
        CompletableFuture<RemotingCommand> future0 = new CompletableFuture<>();
        future0.completeExceptionally(new RemotingSendRequestException(null));
        doReturn(future0).when(remotingClient).invoke(anyString(), any(RemotingCommand.class), anyLong());

        CompletableFuture<RemotingCommand> future = remotingClient.invoke("0.0.0.0", request, 1000);
        Throwable thrown = catchThrowable(future::get);
        assertThat(thrown.getCause()).isInstanceOf(RemotingSendRequestException.class);
    }

    @Test
    public void testRemotingTimeoutException() throws Exception {
        RemotingCommand request = RemotingCommand.createRequestCommand(RequestCode.PULL_MESSAGE, null);

        RemotingCommand response = RemotingCommand.createResponseCommand(null);
        response.setCode(ResponseCode.SUCCESS);
        CompletableFuture<RemotingCommand> future0 = new CompletableFuture<>();
        future0.completeExceptionally(new RemotingTimeoutException(""));
        doReturn(future0).when(remotingClient).invoke(anyString(), any(RemotingCommand.class), anyLong());
import java.net.Socket;
import java.time.Duration;
import java.util.concurrent.TimeUnit;

import static org.ass
...[1455 characters omitted]...
xyMessage(RemotingClient remotingClient) throws Exception {
        Method getAndCreateChannel = NettyRemotingClient.class.getDeclaredMethod("getAndCreateChannel", String.class);
        getAndCreateChannel.setAccessible(true);
        NettyRemotingClient nettyRemotingClient = (NettyRemotingClient) remotingClient;
        Channel channel = (Channel) getAndCreateChannel.invoke(nettyRemotingClient, getServerAddress());
        HAProxyMessage message = new HAProxyMessage(HAProxyProtocolVersion.V2, HAProxyCommand.PROXY,
                HAProxyProxiedProtocol.TCP4, "127.0.0.1", "127.0.0.2", 8000, 9000);

        ByteBuf byteBuf = Unpooled.directBuffer();
        Method encode = HAProxyMessageEncoder.class.getDeclaredMethod("encodeV2", HAProxyMessage.class, ByteBuf.class);
        encode.setAccessible(true);
        encode.invoke(HAProxyMessageEncoder.INSTANCE, message, byteBuf);
        channel.writeAndFlush(byteBuf).sync();
    }

    private static RemotingCommand createRequest() {
        RequestHeader requestHeader = new RequestHeader();
        requestHeader.setCount(1);
        requestHeader.setMessageTitle("Welcome");
        return RemotingCommand.createRequestCommand(0, requestHeader);
    }


    private String getServerAddress() {
        return "localhost:" + remotingServer.localListenPort();
    }

    private boolean isHostConnectable(String addr) {
        try (Socket socket = new Socket()) {
            socket.connect(NetworkUtil.string2SocketAddress(addr));
            return true;
        } catch (IOException ignored) {
        }
        return false;
    }
}
032577255 [ISSUE #2883] [Part E] Improve produce performance in M/S mode.  (#2889)
34b902fe9 Merge pull request #1563 from duhenglucky/ipv6_fix
dee6c7ba4 fix(UtilAll) exclude local link ipv6 address
ccf87ed81 Merge pull request #1413 from apache/IPV6
c7c9601d3 [RIP-15]Add Ipv6 support for RocketMQ (#1352)
    public static boolean isUnix() {
        return OS.indexOf("nix") >= 0
                || OS.indexOf("nux") >= 0
                || OS.indexOf("aix") > 0;
    }

    public static boolean isSolaris() {
        return OS.indexOf("sunos") >= 0;
    }

    public static String getWSAddr() {
        String wsDomainName = System.getProperty("rocketmq.namesrv.domain", DEFAULT_NAMESRV_ADDR_LOOKUP);
        String wsDomainSubgroup = System.getProperty("rocketmq.namesrv.domain.subgroup", "nsaddr");
        String wsAddr = "http://" + wsDomainName + ":8080/rocketmq/" + wsDomainSubgroup;
        if (wsDomainName.indexOf(":") > 0) {
            wsAddr = "http://" + wsDomainName + "/rocketmq/" + wsDomainSubgroup;
        }
        return wsAddr;
    }

    public static String getRetryTopic(final String consumerGroup) {
        return RETRY_GROUP_TOPIC_PREFIX + consumerGroup;
    }

    public static String getReplyTopic(final String clusterName) {
        return clusterName + "_" + REPLY_TOPIC_POSTFIX;
    }

    public static boolean isSysConsumerGroup(final String consumerGroup) {
        return consumerGroup.startsWith(CID_RMQ_SYS_PREFIX);
    }

    public static String getDLQTopic(final String consumerGroup) {
        return DLQ_GROUP_TOPIC_PREFIX + consumerGroup;
    }

    public static String brokerVIPChannel(final boolean isChange, final String brokerAddr) {
        if (isChange) {
            int split = brokerAddr.lastIndexOf(":");
            String ip = brokerAddr.substring(0, split);
            String port = brokerAddr.substring(split + 1);
            String brokerAddrNew = ip + ":" + (Integer.parseInt(port) - 2);
            return brokerAddrNew;
        } else {
            return brokerAddr;
        }
    }

    public static long getPID() {
        String processName = java.lang.management.ManagementFactory.getRuntimeMXBean().getName();
        if (StringUtils.isNotEmpty(processName)) {
            try {
                return Long.parseLong(processName.split("@")[0]);
            } catch (Exception e) {
                return 0;
            }
                if (!addrs.equals(this.nameSrvAddr)) {
                    LOGGER.info("name server address changed, old: {} new: {}", this.nameSrvAddr, addrs);
                    this.updateNameServerAddressList(addrs);
                    this.nameSrvAddr = addrs;
                    return nameSrvAddr;
                }
            }
        } catch (Exception e) {
            LOGGER.error("fetchNameServerAddr Exception", e);
        }
        return nameSrvAddr;
    }

    public List<String> dnsLookupAddressByDomain(String domain) {
        List<String> addressList = new ArrayList<>();
        try {
            java.security.Security.setProperty("networkaddress.cache.ttl", "10");
            int index = domain.indexOf(":");
            String portStr = domain.substring(index);
            String domainStr = domain.substring(0, index);
            InetAddress[] addresses = InetAddress.getAllByName(domainStr);
            for (InetAddress address : addresses) {
                addressList.add(address.getHostAddress() + portStr);
            }
            LOGGER.info("dns lookup address by domain success, domain={}, result={}", domain, addressList);
        } catch (Exception e) {
            LOGGER.error("dns lookup address by domain error, domain={}", domain, e);
        }
        return addressList;
    }

    public boolean checkAddressReachable(String address) {
        return this.remotingClient.isAddressReachable(address);
    }

    public void updateNameServerAddressList(final String addrs) {
        String[] addrArray = addrs.split(";");
        List<String> lst = new ArrayList<String>(Arrays.asList(addrArray));
        this.remotingClient.updateNameServerAddressList(lst);
    }

    public void updateNameServerAddressListByDnsLookup(final String domain) {
        List<String> lst = this.dnsLookupAddressByDomain(domain);
        this.remotingClient.updateNameServerAddressList(lst);
    }

    public BrokerMemberGroup syncBrokerMemberGroup(String clusterName, String brokerName)
        throws InterruptedException, RemotingTimeoutException, RemotingSendRequestException, RemotingConnectException {
        return syncBrokerMemberGroup(clusterName, brokerName, false);
    }

    public BrokerMemberGroup syncBrokerMemberGroup(String clusterName, String brokerName,
        boolean isCompatibleWithOldNameSrv)
        throws InterruptedException, RemotingTimeoutException, RemotingSendRequestException, RemotingConnectException {
        if (isCompatibleWithOldNameSrv) {
            return getBrokerMemberGroupCompatible(clusterName, brokerName);
        } else {
            return getBrokerMemberGroup(clusterName, brokerName);
        }
    }

    public BrokerMemberGroup getBrokerMemberGroup(String clusterName, String brokerName)
        throws InterruptedException, RemotingTimeoutException, RemotingSendRequestException, RemotingConnectException {
        BrokerMemberGroup brokerMemberGroup = new BrokerMemberGroup(clusterName, brokerName);

        GetBrokerMemberGroupRequestHeader requestHeader = new GetBrokerMemberGroupRequestHeader();

    @Override
    protected AbstractUnsafe newUnsafe() {
        return null;
    }

    @Override
    protected boolean isCompatible(EventLoop loop) {
        return false;
    }

    private static SocketAddress parseSocketAddress(String address) {
        if (Strings.isNullOrEmpty(address)) {
            return null;
        }

        String[] segments = address.split(":");
        if (2 == segments.length) {
            return new InetSocketAddress(segments[0], Integer.parseInt(segments[1]));
        }

        return null;
    }

    @Override
    protected SocketAddress localAddress0() {
        return parseSocketAddress(localAddress);
    }

    @Override
    public SocketAddress localAddress() {
        return localAddress0();
    }

    @Override
    public SocketAddress remoteAddress() {
        return remoteAddress0();
    }

    @Override
    protected SocketAddress remoteAddress0() {
        return parseSocketAddress(remoteAddress);
    }

    @Override
    protected void doBind(SocketAddress localAddress) throws Exception {

    }

    @Override
    protected void doDisconnect() throws Exception {
        this.stateMachine = new JRaftControllerStateMachine(controllerConfig, new NodeId(controllerConfig.getJraftConfig().getjRaftGroupId(), serverId));
        this.stateMachine.registerOnLeaderStart(this::onLeaderStart);
        this.stateMachine.registerOnLeaderStop(this::onLeaderStop);
        nodeOptions.setFsm(this.stateMachine);

        this.raftGroupService = new RaftGroupService(controllerConfig.getJraftConfig().getjRaftGroupId(), serverId, nodeOptions);

        this.peerIdToAddr = new HashMap<>();
        initPeerIdMap();

        NettyServerConfig nettyServerConfig = new NettyServerConfig();
        nettyServerConfig.setListenPort(Integer.parseInt(this.peerIdToAddr.get(serverId).split(":")[1]));
        remotingServer = new NettyRemotingServer(nettyServerConfig, channelEventListener);
    }

    private void initPeerIdMap() {
cat: common/src/test/java/org/apache/rocketmq/common/utils/NetworkUtilTest.java: No such file or directory
package org.apache.rocketmq.common;

import org.apache.rocketmq.common.utils.NetworkUtil;
import org.junit.Test;

import static org.assertj.core.api.Assertions.assertThat;

public class NetworkUtilTest {
    @Test
    public void testGetLocalAddress() {
        String localAddress = NetworkUtil.getLocalAddress();
        assertThat(localAddress).isNotNull();
        assertThat(localAddress.length()).isGreaterThan(0);
    }

    @Test
    public void testConvert2IpStringWithIp() {
        String result = NetworkUtil.convert2IpString("127.0.0.1:9876");
        assertThat(result).isEqualTo("127.0.0.1:9876");
    }

    @Test
    public void testConvert2IpStringWithHost() {
        String result = NetworkUtil.convert2IpString("localhost:9876");
        assertThat(result).isEqualTo("127.0.0.1:9876");
    }
}

~~~

#### 6. bash

~~~
cd /testbed; grep -rn "ipInCIDR\|ipToInt\|parseHostFromAddress\|dnsLookupAddressByDomain\|socksProxyConfig" --include=*.java . ; sed -n 60,110p broker/src/main/java/org/apache/rocketmq/broker/BrokerPreOnlineService.java; grep -rn "getRemoteAddress\b\|remoteAddress()" --include=*.java store/src/main/java/org/apache/rocketmq/store/ha | head -20; sed -n 150,215p acl/src/main/java/org/apache/rocketmq/acl/plain/PlainAccessResource.java; sed -n 95,150p proxy/src/main/java/org/apache/rocketmq/proxy/service/channel/SimpleChannel.java; sed -n 105,140p proxy/src/main/java/org/apache/rocketmq/proxy/grpc/v2/common/GrpcClientSettingsManager.java; sed -n 112,135p controller/src/main/java/org/apache/rocketmq/controller/impl/JRaftController.java; ls remoting/src/test/java/org/apache/rocketmq/remoting/common; ls proxy/src/test/java/org/apache/rocketmq/proxy/service/channel; ls ~/.m2/repository/io/netty | head -40; cat remoting/pom.xml | grep artifactId
~~~

**Result 6**

~~~
exit code 0, 1.4s
./remoting/src/main/java/org/apache/rocketmq/remoting/netty/NettyClientConfig.java:48:    private String socksProxyConfig = "{}";
./remoting/src/main/java/org/apache/rocketmq/remoting/netty/NettyClientConfig.java:215:        return socksProxyConfig;
./remoting/src/main/java/org/apache/rocketmq/remoting/netty/NettyClientConfig.java:218:    public void setSocksProxyConfig(String socksProxyConfig) {
./remoting/src/main/java/org/apache/rocketmq/remoting/netty/NettyClientConfig.java:219:        this.socksProxyConfig = socksProxyConfig;
./remoting/src/main/java/org/apache/rocketmq/remoting/netty/NettyRemotingClient.java:277:            if (RemotingHelper.DEFAULT_CIDR_ALL.equals(cidr) || RemotingHelper.ipInCIDR(hostAndPort[0], cidr)) {
./remoting/src/main/java/org/apache/rocketmq/remoting/netty/NettyRemotingClient.java:291:        SocksProxyConfig socksProxyConfig = proxyEntry.getValue();
./remoting/src/main/java/org/apache/rocketmq/remoting/netty/NettyRemotingClient.java:294:            addr, cidr, socksProxyConfig != null ? socksProxyConfig.getAddr() : "");
./remoting/src/main/java/org/apache/rocketmq/remoting/netty/NettyRemotingClient.java:298:            bootstrapWithProxy = createBootstrap(socksProxyConfig);
./remoting/src/main/java/org/apache/rocketmq/remoting/common/RemotingHelper.java:246:    public static String parseHostFromAddress(String address) {
./remoting/src/main/java/org/apache/rocketmq/remoting/common/RemotingHelper.java:276:    public static int ipToInt(String ip) {
./remoting/src/main/java/org/apache/rocketmq/remoting/common/RemotingHelper.java:284:    public static boolean ipInCIDR(String ip, String cidr) {
./remoting/src/main/java/org/apache/rocketmq/remoting/common/RemotingHelper.java:285:        int ipAddr = ipToInt(ip);
./remoting/src/main/java/org/apache/rocketmq/remoting/common/RemotingHelper.java:289:        int cidrIpAddr = ipToInt(cidrArr[0]);
./broker/src/main/java/org/apache/rocketmq/broker/out/BrokerOuterAPI.java:198:    public List<String> dnsLookupAddressByDomain(String domain) {
./broker/src/main/java/org/apache/rocketmq/broker/out/BrokerOuterAPI.java:227:        List<String> lst = this.dnsLookupAddressByDomain(domain);
./broker/src/main/java/org/apache/rocketmq/broker/controller/ReplicasManager.java:806:            this.controllerAddresses = brokerOuterAPI.dnsLookupAddressByDomain(this.brokerConfig.getControllerAddr());
./broker/src/main/java/org/apache/rocketmq/broker/BrokerPreOnlineService.java:88:            new HAConnectionStateNotificationRequest(HAConnectionState.TRANSFER, RemotingHelper.parseHostFromAddress(brokerAddr), true);
./broker/src/test/java/org/apache/rocketmq/broker/BrokerOuterAPITest.java:242:        Method method = clazz.getDeclaredMethod("dnsLookupAddressByDomain", String.class);
./acl/src/main/java/org/apache/rocketmq/acl/plain/PlainAccessResource.java:203:            accessResource.setWhiteRemoteAddress(RemotingHelper.parseHostFromAddress(remoteAddress));
./client/src/main/java/org/apache/rocketmq/client/ClientConfig.java:76:    private String socksProxyConfig = System.getProperty(SOCKS_PROXY_CONFIG, "{}");
./client/src/main/java/org/apache/rocketmq/client/ClientConfig.java:204:        this.socksProxyConfig = cc.socksProxyConfig;
./client/src/main/java/org/apache/rocketmq/client/ClientConfig.java:234:        cc.socksProxyConfig = socksProxyConfig;
./client/src/main/java/org/apache/rocketmq/client/ClientConfig.java:341:        return socksProxyConfig;
./client/src/main/java/org/apache/rocketmq/client/ClientConfig.java:344:    public void setSocksProxyConfig(String socksProxyConfig) {
./client/src/main/java/org/apache/rocketmq/client/ClientConfig.java:345:        this.socksProxyConfig = socksProxyConfig;
./client/src/main/java/org/apache/rocketmq/client/ClientConfig.java:499:            ", socksProxyConfig='" + socksProxyConfig + '\'' +

    @Override
    public void run() {
        LOGGER.info(this.getServiceName() + " service started");

        while (!this.isStopped()) {
            if (!this.brokerController.isIsolated()) {
                LOGGER.info("broker {} is online", this.brokerController.getBrokerConfig().getCanonicalName());
                break;
            }
            try {
                boolean isSuccess = this.prepareForBrokerOnline();
                if (!isSuccess) {
                    this.waitForRunning(1000);
                } else {
                    break;
                }
            } catch (Exception e) {
                LOGGER.error("Broker preOnline error, ", e);
            }
        }

        LOGGER.info(this.getServiceName() + " service end");
    }

    CompletableFuture<Boolean> waitForHaHandshakeComplete(String brokerAddr) {
        LOGGER.info("wait for handshake completion with {}", brokerAddr);
        HAConnectionStateNotificationRequest request =
            new HAConnectionStateNotificationRequest(HAConnectionState.TRANSFER, RemotingHelper.parseHostFromAddress(brokerAddr), true);
        if (this.brokerController.getMessageStore().getHaService() != null) {
            this.brokerController.getMessageStore().getHaService().putGroupConnectionStateRequest(request);
        } else {
            LOGGER.error("HAService is null, maybe broker config is wrong. For example, duplicationEnable is true");
            request.getRequestFuture().complete(false);
        }
        return request.getRequestFuture();
    }

    private boolean futureWaitAction(boolean result, BrokerMemberGroup brokerMemberGroup) {
        if (!result) {
            LOGGER.error("wait for handshake completion failed, HA connection lost");
            return false;
        }
        if (this.brokerController.getBrokerConfig().getBrokerId() != MixAll.MASTER_ID) {
            LOGGER.info("slave preOnline complete, start service");
            long minBrokerId = getMinBrokerId(brokerMemberGroup.getBrokerAddrs());
            this.brokerController.startService(minBrokerId, brokerMemberGroup.getBrokerAddrs().get(minBrokerId));
        }
        return true;
    }

store/src/main/java/org/apache/rocketmq/store/ha/HAConnectionStateNotificationService.java:114:            remoteAddress = ((InetSocketAddress) connection.getSocketChannel().getRemoteAddress())
                    for (ConsumerData data : heartbeatData.getConsumerDataSet()) {
                        accessResource.addResourceAndPerm(getRetryTopic(data.getGroupName()), Permission.SUB);
                        for (SubscriptionData subscriptionData : data.getSubscriptionDataSet()) {
                            accessResource.addResourceAndPerm(subscriptionData.getTopic(), Permission.SUB);
                        }
                    }
                    break;
                case RequestCode.UNREGISTER_CLIENT:
                    final UnregisterClientRequestHeader unregisterClientRequestHeader =
                        (UnregisterClientRequestHeader) request
                            .decodeCommandCustomHeader(UnregisterClientRequestHeader.class);
                    accessResource.addResourceAndPerm(getRetryTopic(unregisterClientRequestHeader.getConsumerGroup()), Permission.SUB);
                    break;
                case RequestCode.GET_CONSUMER_LIST_BY_GROUP:
                    final GetConsumerListByGroupRequestHeader getConsumerListByGroupRequestHeader =
                        (GetConsumerListByGroupRequestHeader) request
                            .decodeCommandCustomHeader(GetConsumerListByGroupRequestHeader.class);
                    accessResource.addResourceAndPerm(getRetryTopic(getConsumerListByGroupRequestHeader.getConsumerGroup()), Permission.SUB);
                    break;
                case RequestCode.UPDATE_CONSUMER_OFFSET:
                    final UpdateConsumerOffsetRequestHeader updateConsumerOffsetRequestHeader =
                        (UpdateConsumerOffsetRequestHeader) request
                            .decodeCommandCustomHeader(UpdateConsumerOffsetRequestHeader.class);
                    accessResource.addResourceAndPerm(getRetryTopic(updateConsumerOffsetRequestHeader.getConsumerGroup()), Permission.SUB);
                    accessResource.addResourceAndPerm(updateConsumerOffsetRequestHeader.getTopic(), Permission.SUB);
                    break;
                default:
                    break;

            }
        } catch (Throwable t) {
            throw new AclException(t.getMessage(), t);
        }

        // Content
        SortedMap<String, String> map = new TreeMap<>();
        for (Map.Entry<String, String> entry : request.getExtFields().entrySet()) {
            if (request.getVersion() <= MQVersion.Version.V4_9_3.ordinal() &&
                    MixAll.UNIQUE_MSG_QUERY_FLAG.equals(entry.getKey())) {
                continue;
            }
            if (!SessionCredentials.SIGNATURE.equals(entry.getKey())) {
                map.put(entry.getKey(), entry.getValue());
            }
        }
        accessResource.setContent(AclUtils.combineRequestContent(request, map));
        return accessResource;
    }

    public static PlainAccessResource parse(GeneratedMessageV3 messageV3, AuthenticationHeader header) {
        PlainAccessResource accessResource = new PlainAccessResource();
        String remoteAddress = header.getRemoteAddress();
        if (remoteAddress != null && remoteAddress.contains(":")) {
            accessResource.setWhiteRemoteAddress(RemotingHelper.parseHostFromAddress(remoteAddress));
        } else {
            accessResource.setWhiteRemoteAddress(remoteAddress);
        }
        try {
            AuthorizationHeader authorizationHeader = new AuthorizationHeader(header.getAuthorization());
            accessResource.setAccessKey(authorizationHeader.getAccessKey());
            accessResource.setSignature(authorizationHeader.getSignature());
        } catch (DecoderException e) {
            throw new AclException(e.getMessage(), e);
        }
        accessResource.setSecretToken(header.getSessionToken());
        accessResource.setRequestCode(header.getRequestCode());

        return null;
    }

    @Override
    protected SocketAddress localAddress0() {
        return parseSocketAddress(localAddress);
    }

    @Override
    public SocketAddress localAddress() {
        return localAddress0();
    }

    @Override
    public SocketAddress remoteAddress() {
        return remoteAddress0();
    }

    @Override
    protected SocketAddress remoteAddress0() {
        return parseSocketAddress(remoteAddress);
    }

    @Override
    protected void doBind(SocketAddress localAddress) throws Exception {

    }

    @Override
    protected void doDisconnect() throws Exception {

    }

    @Override
    public ChannelFuture close() {
        DefaultChannelPromise promise = new DefaultChannelPromise(this, GlobalEventExecutor.INSTANCE);
        promise.setSuccess();
        return promise;
    }

    @Override
    protected void doClose() throws Exception {

    }

    @Override
    protected void doBeginRead() throws Exception {

    }

    @Override
    protected void doWrite(ChannelOutboundBuffer in) throws Exception {

    }


        return mergeSubscriptionData(settings, config);
    }

    protected Settings mergeMetric(Settings settings) {
        // Construct metric according to the proxy config
        final ProxyConfig proxyConfig = ConfigurationManager.getProxyConfig();
        final MetricCollectorMode metricCollectorMode =
            MetricCollectorMode.getEnumByString(proxyConfig.getMetricCollectorMode());
        final String metricCollectorAddress = proxyConfig.getMetricCollectorAddress();
        final Metric.Builder metricBuilder = Metric.newBuilder();
        switch (metricCollectorMode) {
            case ON:
                final String[] split = metricCollectorAddress.split(":");
                final String host = split[0];
                final int port = Integer.parseInt(split[1]);
                Address address = Address.newBuilder().setHost(host).setPort(port).build();
                final Endpoints endpoints = Endpoints.newBuilder().setScheme(AddressScheme.IPv4)
                    .addAddresses(address).build();
                metricBuilder.setOn(true).setEndpoints(endpoints);
                break;
            case PROXY:
                metricBuilder.setOn(true).setEndpoints(settings.getAccessPoint());
                break;
            case OFF:
            default:
                metricBuilder.setOn(false);
                break;
        }
        Metric metric = metricBuilder.build();
        return settings.toBuilder().setMetric(metric).build();
    }

    protected static Settings mergeSubscriptionData(Settings settings, SubscriptionGroupConfig groupConfig) {
        Settings.Builder resultSettingsBuilder = settings.toBuilder();
        ProxyConfig config = ConfigurationManager.getProxyConfig();
        remotingServer = new NettyRemotingServer(nettyServerConfig, channelEventListener);
    }

    private void initPeerIdMap() {
        String[] peers = this.controllerConfig.getJraftConfig().getjRaftInitConf().split(",");
        String[] rpcAddrs = this.controllerConfig.getJraftConfig().getjRaftControllerRPCAddr().split(",");
        for (int i = 0; i < peers.length; i++) {
            PeerId peerId = new PeerId();
            if (!peerId.parse(peers[i])) {
                throw new IllegalArgumentException("Fail to parse peerId:" + peers[i]);
            }
            this.peerIdToAddr.put(peerId, rpcAddrs[i]);
        }
    }

    @Override
    public void startup() {
        this.remotingServer.start();
        this.node = this.raftGroupService.start();
        log.info("Controller {} started.", node.getNodeId());
    }

    @Override
    public void shutdown() {
ls: cannot access 'remoting/src/test/java/org/apache/rocketmq/remoting/common': No such file or directory
ls: cannot access 'proxy/src/test/java/org/apache/rocketmq/proxy/service/channel': No such file or directory
netty-all
netty-bom
netty-parent
netty-tcnative-boringssl-static
netty-tcnative-classes
netty-tcnative-parent
        <artifactId>rocketmq-all</artifactId>
    <artifactId>rocketmq-remoting</artifactId>
            <artifactId>rocketmq-common</artifactId>
            <artifactId>commons-lang3</artifactId>
            <artifactId>gson</artifactId>

~~~

#### 7. bash

~~~
cd /testbed; grep -n "isAddressReachable" -A25 remoting/src/main/java/org/apache/rocketmq/remoting/netty/NettyRemotingClient.java | head -60; grep -n "proxyMap" remoting/src/main/java/org/apache/rocketmq/remoting/netty/NettyRemotingClient.java; grep -rn "RemoteAddr\|remoteAddr" --include=*.java acl/src/main broker/src/main/java/org/apache/rocketmq/broker/processor/HAConn* store/src/main/java/org/apache/rocketmq/store/ha | head -40; grep -n "Ipv6\|IPv6\|IPV6" -r --include=*.java acl common store/src/main | head -40; grep -rn "dnsLookup" --include=*.java broker/src/test | head; java -version 2>&1; cat /proc/net/if_inet6
~~~

**Result 7**

~~~
exit code 0, 1.3s
865:    public boolean isAddressReachable(String addr) {
866-        if (addr == null || addr.isEmpty()) {
867-            return false;
868-        }
869-        try {
870-            Channel channel = getAndCreateChannel(addr);
871-            return channel != null && channel.isActive();
872-        } catch (Exception e) {
873-            LOGGER.warn("Get and create channel of {} failed", addr, e);
874-            return false;
875-        }
876-    }
877-
878-    @Override
879-    public List<String> getNameServerAddressList() {
880-        return this.namesrvAddrList.get();
881-    }
882-
883-    @Override
884-    public List<String> getAvailableNameSrvList() {
885-        return new ArrayList<>(this.availableNamesrvAddrMap.keySet());
886-    }
887-
888-    @Override
889-    public ChannelEventListener getChannelEventListener() {
890-        return channelEventListener;
102:    private final Map<String /* cidr */, SocksProxyConfig /* proxy */> proxyMap = new HashMap<>();
184:            proxyMap.putAll(sockProxyMap);
275:        for (Map.Entry<String, SocksProxyConfig> entry : proxyMap.entrySet()) {
acl/src/main/java/org/apache/rocketmq/acl/plain/RemoteAddressStrategyFactory.java:29:public class RemoteAddressStrategyFactory {
acl/src/main/java/org/apache/rocketmq/acl/plain/RemoteAddressStrategyFactory.java:33:    public static final NullRemoteAddressStrategy NULL_NET_ADDRESS_STRATEGY = new NullRemoteAddressStrategy();
acl/src/main/java/org/apache/rocketmq/acl/plain/RemoteAddressStrategyFactory.java:35:    public static final BlankRemoteAddressStrategy BLANK_NET_ADDRESS_STRATEGY = new BlankRemoteAddressStrategy();
acl/src/main/java/org/apache/rocketmq/acl/plain/RemoteAddressStrategyFactory.java:37:    public RemoteAddressStrategy getRemoteAddressStrategy(PlainAccessResource plainAccessResource) {
acl/src/main/java/org/apache/rocketmq/acl/plain/RemoteAddressStrategyFactory.java:38:        return getRemoteAddressStrategy(plainAccessResource.getWhiteRemoteAddress());
acl/src/main/java/org/apache/rocketmq/acl/plain/RemoteAddressStrategyFactory.java:41:    public RemoteAddressStrategy getRemoteAddressStrategy(String remoteAddr) {
acl/src/main/java/org/apache/rocketmq/acl/plain/RemoteAddressStrategyFactory.java:42:        if (StringUtils.isBlank(remoteAddr)) {
acl/src/main/java/org/apache/rocketmq/acl/plain/RemoteAddressStrategyFactory.java:45:        if ("*".equals(remoteAddr) || "*.*.*.*".equals(remoteAddr) || "*:*:*:*:*:*:*:*".equals(remoteAddr)) {
acl/src/main/java/org/apache/rocketmq/acl/plain/RemoteAddressStrategyFactory.java:48:        if (remoteAddr.endsWith("}")) {
acl/src/main/java/org/apache/rocketmq/acl/plain/RemoteAddressStrategyFactory.java:49:            if (AclUtils.isColon(remoteAddr)) {
acl/src/main/java/org/apache/rocketmq/acl/plain/RemoteAddressStrategyFactory.java:50:                String[] strArray = StringUtils.split(remoteAddr, ":");
acl/src/main/java/org/apache/rocketmq/acl/plain/RemoteAddressStrategyFactory.java:53:                    throw new AclException(String.format("MultipleRemoteAddressStrategy netAddress examine scope Exception netAddress: %s", remoteAddr));
acl/src/main/java/org/apache/rocketmq/acl/plain/RemoteAddressStrategyFactory.java:55:                return new MultipleRemoteAddressStrategy(AclUtils.getAddresses(remoteAddr, last));
acl/src/main/java/org/apache/rocketmq/acl/plain/RemoteAddressStrategyFactory.java:57:                String[] strArray = StringUtils.split(remoteAddr, ".");
acl/src/main/java/org/apache/rocketmq/acl/plain/RemoteAddressStrategyFactory.java:60:                    throw new AclException(String.format("MultipleRemoteAddressStrategy has got a/some wrong format IP(s): %s ", remoteAddr));
acl/src/main/java/org/apache/rocketmq/acl/plain/RemoteAddressStrategyFactory.java:64:                    throw new AclException(String.format("MultipleRemoteAddressStrategy netAddress examine scope Exception netAddress: %s", remoteAddr));
acl/src/main/java/org/apache/rocketmq/acl/plain/RemoteAddressStrategyFactory.java:66:                return new MultipleRemoteAddressStrategy(AclUtils.getAddresses(remoteAddr, lastStr));
acl/src/main/java/org/apache/rocketmq/acl/plain/RemoteAddressStrategyFactory.java:68:        } else if (AclUtils.isComma(remoteAddr)) {
acl/src/main/java/org/apache/rocketmq/acl/plain/RemoteAddressStrategyFactory.java:69:            return new MultipleRemoteAddressStrategy(StringUtils.split(remoteAddr, ","));
acl/src/main/java/org/apache/rocketmq/acl/plain/RemoteAddressStrategyFactory.java:70:        } else if (AclUtils.isAsterisk(remoteAddr) || AclUtils.isMinus(remoteAddr)) {
acl/src/main/java/org/apache/rocketmq/acl/plain/RemoteAddressStrategyFactory.java:71:            return new RangeRemoteAddressStrategy(remoteAddr);
acl/src/main/java/org/apache/rocketmq/acl/plain/RemoteAddressStrategyFactory.java:73:        return new OneRemoteAddressStrategy(remoteAddr);
acl/src/main/java/org/apache/rocketmq/acl/plain/RemoteAddressStrategyFactory.java:77:    public static class NullRemoteAddressStrategy implements RemoteAddressStrategy {
acl/src/main/java/org/apache/rocketmq/acl/plain/RemoteAddressStrategyFactory.java:85:    public static class BlankRemoteAddressStrategy implements RemoteAddressStrategy {
acl/src/main/java/org/apache/rocketmq/acl/plain/RemoteAddressStrategyFactory.java:93:    public static class MultipleRemoteAddressStrategy implements RemoteAddressStrategy {
acl/src/main/java/org/apache/rocketmq/acl/plain/RemoteAddressStrategyFactory.java:97:        public MultipleRemoteAddressStrategy(String[] strArray) {
acl/src/main/java/org/apache/rocketmq/acl/plain/RemoteAddressStrategyFactory.java:113:            String whiteRemoteAddress = plainAccessResource.getWhiteRemoteAddress();
acl/src/main/java/org/apache/rocketmq/acl/plain/RemoteAddressStrategyFactory.java:114:            if (validator.isValidInet6Address(whiteRemoteAddress)) {
acl/src/main/java/org/apache/rocketmq/acl/plain/RemoteAddressStrategyFactory.java:115:                whiteRemoteAddress = AclUtils.expandIP(whiteRemoteAddress, 8);
acl/src/main/java/org/apache/rocketmq/acl/plain/RemoteAddressStrategyFactory.java:117:            return multipleSet.contains(whiteRemoteAddress);
acl/src/main/java/org/apache/rocketmq/acl/plain/RemoteAddressStrategyFactory.java:122:    public static class OneRemoteAddressStrategy implements RemoteAddressStrategy {
acl/src/main/java/org/apache/rocketmq/acl/plain/RemoteAddressStrategyFactory.java:126:        public OneRemoteAddressStrategy(String netAddress) {
acl/src/main/java/org/apache/rocketmq/acl/plain/RemoteAddressStrategyFactory.java:138:            String writeRemoteAddress = AclUtils.expandIP(plainAccessResource.getWhiteRemoteAddress(), 8).toUpperCase();
acl/src/main/java/org/apache/rocketmq/acl/plain/RemoteAddressStrategyFactory.java:139:            return AclUtils.expandIP(netAddress, 8).toUpperCase().equals(writeRemoteAddress);
acl/src/main/java/org/apache/rocketmq/acl/plain/RemoteAddressStrategyFactory.java:144:    public static class RangeRemoteAddressStrategy implements RemoteAddressStrategy {
acl/src/main/java/org/apache/rocketmq/acl/plain/RemoteAddressStrategyFactory.java:154:        public RangeRemoteAddressStrategy(String remoteAddr) {
acl/src/main/java/org/apache/rocketmq/acl/plain/RemoteAddressStrategyFactory.java:156:            if (AclUtils.isColon(remoteAddr)) {
acl/src/main/java/org/apache/rocketmq/acl/plain/RemoteAddressStrategyFactory.java:157:                AclUtils.IPv6AddressCheck(remoteAddr);
acl/src/main/java/org/apache/rocketmq/acl/plain/RemoteAddressStrategyFactory.java:158:                String[] strArray = StringUtils.split(remoteAddr, ":");
acl/src/main/java/org/apache/rocketmq/acl/plain/RemoteAddressStrategyFactory.java:161:                        AclUtils.verify(remoteAddr, index - 1);
acl/src/main/java/org/apache/rocketmq/acl/plain/RemoteAddressStrategyFactory.java:155://            IPv6 Address
acl/src/main/java/org/apache/rocketmq/acl/plain/RemoteAddressStrategyFactory.java:157:                AclUtils.IPv6AddressCheck(remoteAddr);
acl/src/main/java/org/apache/rocketmq/acl/plain/RemoteAddressStrategyFactory.java:215:                if (!(AclUtils.isIPv6Scope(end) && AclUtils.isIPv6Scope(start) && start <= end)) {
acl/src/main/java/org/apache/rocketmq/acl/common/AclUtils.java:70:    public static void IPv6AddressCheck(String netAddress) {
acl/src/main/java/org/apache/rocketmq/acl/common/AclUtils.java:131://        IPv6 Address
acl/src/main/java/org/apache/rocketmq/acl/common/AclUtils.java:135:            return isIPv6Scope(strArray, index);
acl/src/main/java/org/apache/rocketmq/acl/common/AclUtils.java:180:    public static boolean isIPv6Scope(String[] num, int index) {
acl/src/main/java/org/apache/rocketmq/acl/common/AclUtils.java:188:            if (!isIPv6Scope(value)) {
acl/src/main/java/org/apache/rocketmq/acl/common/AclUtils.java:195:    public static boolean isIPv6Scope(int num) {
acl/src/test/java/org/apache/rocketmq/acl/plain/RemoteAddressStrategyTest.java:75://        IPv6 test
acl/src/test/java/org/apache/rocketmq/acl/plain/RemoteAddressStrategyTest.java:145://        Ipv6 test
acl/src/test/java/org/apache/rocketmq/acl/plain/RemoteAddressStrategyTest.java:186:        multipleIPv6NetAddressStrategyTest(remoteAddressStrategy);
acl/src/test/java/org/apache/rocketmq/acl/plain/RemoteAddressStrategyTest.java:190:        multipleIPv6NetAddressStrategyTest(remoteAddressStrategy);
acl/src/test/java/org/apache/rocketmq/acl/plain/RemoteAddressStrategyTest.java:237:    private void multipleIPv6NetAddressStrategyTest(RemoteAddressStrategy remoteAddressStrategy) {
acl/src/test/java/org/apache/rocketmq/acl/plain/RemoteAddressStrategyTest.java:285://        IPv6 test
acl/src/test/java/org/apache/rocketmq/acl/plain/RemoteAddressStrategyTest.java:290:        rangeIPv6NetAddressStrategyTest(remoteAddressStrategy, head, "1", "200", true);
acl/src/test/java/org/apache/rocketmq/acl/plain/RemoteAddressStrategyTest.java:294:        rangeIPv6NetAddressStrategyTest(remoteAddressStrategy, head, "0", "ffff", true);
acl/src/test/java/org/apache/rocketmq/acl/plain/RemoteAddressStrategyTest.java:298:        rangeIPv6NetAddressStrategyTest(remoteAddressStrategy, head, "0", "ffff", false);
acl/src/test/java/org/apache/rocketmq/acl/plain/RemoteAddressStrategyTest.java:303:        rangeIPv6NetAddressStrategyTest(remoteAddressStrategy, head, "0", "ffff", true);
acl/src/test/java/org/apache/rocketmq/acl/plain/RemoteAddressStrategyTest.java:308:        rangeIPv6NetAddressStrategyTest(remoteAddressStrategy, head, "0", "ffff", false);
acl/src/test/java/org/apache/rocketmq/acl/plain/RemoteAddressStrategyTest.java:339:    private void rangeIPv6NetAddressStrategyTest(RemoteAddressStrategy remoteAddressStrategy, String head, String start,
acl/src/test/java/org/apache/rocketmq/acl/common/AclUtilsTest.java:52:        // IPv6 test
acl/src/test/java/org/apache/rocketmq/acl/common/AclUtilsTest.java:55:        List<String> newIPv6AddressList = new ArrayList<>();
acl/src/test/java/org/apache/rocketmq/acl/common/AclUtilsTest.java:56:        Collections.addAll(newIPv6AddressList, ipv6AddressArray);
acl/src/test/java/org/apache/rocketmq/acl/common/AclUtilsTest.java:63:        Assert.assertEquals(newIPv6AddressList, ipv6AddressList);
acl/src/test/java/org/apache/rocketmq/acl/common/AclUtilsTest.java:95:        // IPv6 test
acl/src/test/java/org/apache/rocketmq/acl/common/AclUtilsTest.java:97:        isScope = AclUtils.isIPv6Scope(address, 8);
acl/src/test/java/org/apache/rocketmq/acl/common/AclUtilsTest.java:99:        isScope = AclUtils.isIPv6Scope(address, 4);
acl/src/test/java/org/apache/rocketmq/acl/common/AclUtilsTest.java:103:        isScope = AclUtils.isIPv6Scope(address, 8);
acl/src/test/java/org/apache/rocketmq/acl/common/AclUtilsTest.java:105:        isScope = AclUtils.isIPv6Scope(address, 4);
acl/src/test/java/org/apache/rocketmq/acl/common/AclUtilsTest.java:109:        isScope = AclUtils.isIPv6Scope(address, 8);
acl/src/test/java/org/apache/rocketmq/acl/common/AclUtilsTest.java:111:        isScope = AclUtils.isIPv6Scope(address, 4);
acl/src/test/java/org/apache/rocketmq/acl/common/AclUtilsTest.java:138:        // IPv6 test
acl/src/test/java/org/apache/rocketmq/acl/common/AclUtilsTest.java:142:            isScope = AclUtils.isIPv6Scope(i);
acl/src/test/java/org/apache/rocketmq/acl/common/AclUtilsTest.java:145:        isScope = AclUtils.isIPv6Scope(-1);
acl/src/test/java/org/apache/rocketmq/acl/common/AclUtilsTest.java:147:        isScope = AclUtils.isIPv6Scope(max + 1);
common/src/main/java/org/apache/rocketmq/common/message/MessageClientIDSetter.java:93:            return UtilAll.ipToIPv6Str(ipBytes);
common/src/main/java/org/apache/rocketmq/common/UtilAll.java:575:        return validator.isValidInet6Address(ipToIPv6Str(ip));
common/src/main/java/org/apache/rocketmq/common/UtilAll.java:587:    public static String ipToIPv6Str(byte[] ip) {
common/src/test/java/org/apache/rocketmq/common/message/MessageClientIDSetterTest.java:50:        String ipStr = (4 == ip.length) ? UtilAll.ipToIPv4Str(ip) : UtilAll.ipToIPv6Str(ip);
broker/src/test/java/org/apache/rocketmq/broker/BrokerOuterAPITest.java:242:        Method method = clazz.getDeclaredMethod("dnsLookupAddressByDomain", String.class);
openjdk version "1.8.0_462"
OpenJDK Runtime Environment Corretto-8.462.08.1 (build 1.8.0_462-b08)
OpenJDK 64-Bit Server VM Corretto-8.462.08.1 (build 25.462-b08, mixed mode)
00000000000000000000000000000001 01 80 10 80       lo

~~~

#### 8. bash

~~~
cd /testbed; sed -n 60,150p store/src/main/java/org/apache/rocketmq/store/ha/HAConnectionStateNotificationService.java; grep -rn "getRemoteAddr()" --include=*.java store/src | head; sed -n 55,100p acl/src/main/java/org/apache/rocketmq/acl/plain/PlainAccessResource.java; sed -n 230,265p broker/src/test/java/org/apache/rocketmq/broker/BrokerOuterAPITest.java; sed -n 165,200p remoting/src/main/java/org/apache/rocketmq/remoting/netty/NettyRemotingClient.java; sed -n 40,125p remoting/src/test/java/org/apache/rocketmq/remoting/RemotingServerTest.java; grep -n "bind" remoting/src/main/java/org/apache/rocketmq/remoting/netty/NettyRemotingServer.java; sed -n 55,75p proxy/src/main/java/org/apache/rocketmq/proxy/service/channel/SimpleChannel.java; grep -rn "extends SimpleChannel\|new SimpleChannel\|createChannel(" --include=*.java proxy/src | head -20; sed -n 55,85p proxy/src/main/java/org/apache/rocketmq/proxy/grpc/interceptor/HeaderInterceptor.java; ls remoting/target common/target | head; ls remoting/BUILD.bazel
~~~

**Result 8**

~~~
exit code 0, 0.6s
        lastCheckTimeStamp = System.currentTimeMillis();
    }

    private synchronized void doWaitConnectionState() {
        if (this.request == null || this.request.getRequestFuture().isDone()) {
            return;
        }

        if (this.defaultMessageStore.getMessageStoreConfig().getBrokerRole() == BrokerRole.SLAVE) {
            if (haService.getHAClient().getCurrentState() == this.request.getExpectState()) {
                this.request.getRequestFuture().complete(true);
                this.request = null;
            } else if (haService.getHAClient().getCurrentState() == HAConnectionState.READY) {
                if ((System.currentTimeMillis() - lastCheckTimeStamp) > CONNECTION_ESTABLISH_TIMEOUT) {
                    LOGGER.error("Wait HA connection establish with {} timeout", this.request.getRemoteAddr());
                    this.request.getRequestFuture().complete(false);
                    this.request = null;
                }
            } else {
                lastCheckTimeStamp = System.currentTimeMillis();
            }
        } else {
            boolean connectionFound = false;
            for (HAConnection connection : haService.getConnectionList()) {
                if (checkConnectionStateAndNotify(connection)) {
                    connectionFound = true;
                }
            }

            if (connectionFound) {
                lastCheckTimeStamp = System.currentTimeMillis();
            }

            if (!connectionFound && (System.currentTimeMillis() - lastCheckTimeStamp) > CONNECTION_ESTABLISH_TIMEOUT) {
                LOGGER.error("Wait HA connection establish with {} timeout", this.request.getRemoteAddr());
                this.request.getRequestFuture().complete(false);
                this.request = null;
            }
        }
    }

    /**
     * Check if connection matched and notify request.
     *
     * @param connection connection to check.
     * @return if connection remote address match request.
     */
    public synchronized boolean checkConnectionStateAndNotify(HAConnection connection) {
        if (this.request == null || connection == null) {
            return false;
        }

        String remoteAddress;
        try {
            remoteAddress = ((InetSocketAddress) connection.getSocketChannel().getRemoteAddress())
                .getAddress().getHostAddress();
            if (remoteAddress.equals(request.getRemoteAddr())) {
                HAConnectionState connState = connection.getCurrentState();

                if (connState == this.request.getExpectState()) {
                    this.request.getRequestFuture().complete(true);
                    this.request = null;
                } else if (this.request.isNotifyWhenShutdown() && connState == HAConnectionState.SHUTDOWN) {
                    this.request.getRequestFuture().complete(false);
                    this.request = null;
                }
                return true;
            }
        } catch (Exception e) {
            LOGGER.error("Check connection address exception: {}", e);
        }

        return false;
    }

    @Override
    public void run() {
        LOGGER.info(this.getServiceName() + " service started");

        while (!this.isStopped()) {
            try {
                this.waitForRunning(1000);
                this.doWaitConnectionState();
            } catch (Exception e) {
                LOGGER.warn(this.getServiceName() + " service has exception. ", e);
            }
        }

        LOGGER.info(this.getServiceName() + " service end");
    }
}
store/src/main/java/org/apache/rocketmq/store/ha/HAConnectionStateNotificationRequest.java:38:    public String getRemoteAddr() {
store/src/main/java/org/apache/rocketmq/store/ha/HAConnectionStateNotificationService.java:74:                    LOGGER.error("Wait HA connection establish with {} timeout", this.request.getRemoteAddr());
store/src/main/java/org/apache/rocketmq/store/ha/HAConnectionStateNotificationService.java:94:                LOGGER.error("Wait HA connection establish with {} timeout", this.request.getRemoteAddr());
store/src/main/java/org/apache/rocketmq/store/ha/HAConnectionStateNotificationService.java:116:            if (remoteAddress.equals(request.getRemoteAddr())) {
import org.apache.rocketmq.remoting.common.RemotingHelper;
import org.apache.rocketmq.remoting.protocol.NamespaceUtil;
import org.apache.rocketmq.remoting.protocol.RemotingCommand;
import org.apache.rocketmq.remoting.protocol.RequestCode;
import org.apache.rocketmq.remoting.protocol.ResponseCode;
import org.apache.rocketmq.remoting.protocol.header.GetConsumerListByGroupRequestHeader;
import org.apache.rocketmq.remoting.protocol.header.UnregisterClientRequestHeader;
import org.apache.rocketmq.remoting.protocol.header.UpdateConsumerOffsetRequestHeader;
import org.apache.rocketmq.remoting.protocol.heartbeat.ConsumerData;
import org.apache.rocketmq.remoting.protocol.heartbeat.HeartbeatData;
import org.apache.rocketmq.remoting.protocol.heartbeat.SubscriptionData;

public class PlainAccessResource implements AccessResource {

    // Identify the user
    private String accessKey;

    private String secretKey;

    private String whiteRemoteAddress;

    private boolean admin;

    private byte defaultTopicPerm = 1;

    private byte defaultGroupPerm = 1;

    private Map<String, Byte> resourcePermMap;

    private RemoteAddressStrategy remoteAddressStrategy;

    private int requestCode;

    // The content to calculate the content
    private byte[] content;

    private String signature;

    private String secretToken;

    private String recognition;

    public PlainAccessResource() {
    }

    public static PlainAccessResource parse(RemotingCommand request, String remoteAddr) {
        final QueryDataVersionResponseHeader responseHeader = (QueryDataVersionResponseHeader) response.readCustomHeader();
        response.setCode(ResponseCode.SUCCESS);
        response.setRemark(null);
        res
...[1837 characters omitted]...
roup(this.eventLoopGroupWorker).channel(NioSocketChannel.class)
            .option(ChannelOption.TCP_NODELAY, true)
            .option(ChannelOption.SO_KEEPALIVE, false)
            .option(ChannelOption.CONNECT_TIMEOUT_MILLIS, nettyClientConfig.getConnectTimeoutMillis())
            .handler(new ChannelInitializer<SocketChannel>() {
                @Override

import static org.assertj.core.api.Assertions.assertThat;
import static org.junit.Assert.assertNotNull;

public class RemotingServerTest {
    private static RemotingServer remotingServer;
    private static RemotingClient remotingClient;

    public static RemotingServer createRemotingServer() throws InterruptedException {
        NettyServerConfig config = new NettyServerConfig();
        RemotingServer remotingServer = new NettyRemotingServer(config);
        remotingServer.registerProcessor(0, new NettyRequestProcessor() {
            @Override
            public RemotingCommand processRequest(ChannelHandlerContext ctx, RemotingCommand request) {
                request.setRemark("Hi " + ctx.channel().remoteAddress());
                return request;
            }

            @Override
            public boolean rejectRequest() {
                return false;
            }
        }, Executors.newCachedThreadPool());

        remotingServer.start();

        return remotingServer;
    }

    public static RemotingClient createRemotingClient() {
        return createRemotingClient(new NettyClientConfig());
    }

    public static RemotingClient createRemotingClient(NettyClientConfig nettyClientConfig) {
        RemotingClient client = new NettyRemotingClient(nettyClientConfig);
        client.start();
        return client;
    }

    @BeforeClass
    public static void setup() throws InterruptedException {
        remotingServer = createRemotingServer();
        remotingClient = createRemotingClient();
    }

    @AfterClass
    public static void destroy() {
        remotingClient.shutdown();
        remotingServer.shutdown();
    }

    @Test
    public void testInvokeSync() throws InterruptedException, RemotingConnectException,
        RemotingSendRequestException, RemotingTimeoutException {
        RequestHeader requestHeader = new RequestHeader();
        requestHeader.setCount(1);
        requestHeader.setMessageTitle("Welcome");
        RemotingCommand request = RemotingCommand.createRequestCommand(0, requestHeader);
        RemotingCommand response = remotingClient.invokeSync("localhost:" + remotingServer.localListenPort(), request, 1000 * 3);
        assertNotNull(response);
        assertThat(response.getLanguage()).isEqualTo(LanguageCode.JAVA);
        assertThat(response.getExtFields()).hasSize(2);

    }

    @Test
    public void testInvokeOneway() throws InterruptedException, RemotingConnectException,
        RemotingTimeoutException, RemotingTooMuchRequestException, RemotingSendRequestException {

        RemotingCommand request = RemotingCommand.createRequestCommand(0, null);
        request.setRemark("messi");
        remotingClient.invokeOneway("localhost:" + remotingServer.localListenPort(), request, 1000 * 3);
    }

    @Test
    public void testInvokeAsync() throws InterruptedException, RemotingConnectException,
        RemotingTimeoutException, RemotingTooMuchRequestException, RemotingSendRequestException {

        final CountDownLatch latch = new CountDownLatch(1);
        RemotingCommand request = RemotingCommand.createRequestCommand(0, null);
        request.setRemark("messi");
        remotingClient.invokeAsync("localhost:" + remotingServer.localListenPort(), request, 1000 * 3, new InvokeCallback() {
            @Override
            public void operationComplete(ResponseFuture responseFuture) {

            }
225:            ChannelFuture sync = serverBootstrap.bind().sync();
234:            throw new IllegalStateException(String.format("Failed to bind to %s:%d", nettyServerConfig.getBindAddress(),
651:     * The NettyRemotingServer supports bind multiple ports, each port bound by a SubRemotingServer. The
732:                this.serverChannel = NettyRemotingServer.this.serverBootstrap.bind(listenPort).sync().channel();
738:                throw new RuntimeException("this.subRemotingServer.serverBootstrap.bind().sync() InterruptedException", e);
     *
     * @param parent        the parent of this channel. {@code null} if there's no parent.
     * @param remoteAddress Remote address
     * @param localAddress  Local address
     */
    public SimpleChannel(Channel parent, String remoteAddress, String localAddress) {
        this(parent, null, remoteAddress, localAddress);
    }

    public SimpleChannel(Channel parent, ChannelId id, String remoteAddress, String localAddress) {
        super(parent, id);
        lastAccessTime = System.currentTimeMillis();
        this.remoteAddress = remoteAddress;
        this.localAddress = localAddress;
        this.channelHandlerContext = new SimpleChannelHandlerContext(this);
    }

    public SimpleChannel(String remoteAddress, String localAddress) {
        this(null, remoteAddress, localAddress);
    }

proxy/src/main/java/org/apache/rocketmq/proxy/remoting/channel/RemotingChannelManager.java:62:        return createChannel(channel, buildProducerKey(group), clientId, Collections.emptySet());
proxy/src/main/java/org/apache/rocketmq/proxy/remoting/channel/RemotingChannelManager.java:66:        return createChannel(channel, buildConsumerKey(group), clientId, subscriptionData);
proxy/src/main/java/org/apache/rocketmq/proxy/remoting/channel/RemotingChannelManager.java:69:    protected RemotingChannel createChannel(Channel channel, String group, String clientId, Set<SubscriptionData> subscriptionData) {
proxy/src/main/java/org/apache/rocketmq/proxy/processor/channel/RemoteChannel.java:25:public class RemoteChannel extends SimpleChannel implements ChannelExtendAttributeGetter {
proxy/src/main/java/org/apache/rocketmq/proxy/grpc/v2/channel/GrpcChannelManager.java:63:    public GrpcClientChannel createChannel(ProxyContext ctx, String clientId) {
proxy/src/main/java/org/apache/rocketmq/proxy/grpc/v2/client/ClientActivity.java:286:        GrpcClientChannel channel = this.grpcChannelManager.createChannel(ctx, clientId);
proxy/src/main/java/org/apache/rocketmq/proxy/grpc/v2/client/ClientActivity.java:302:        GrpcClientChannel channel = this.grpcChannelManager.createChannel(ctx, clientId);
proxy/src/main/java/org/apache/rocketmq/proxy/service/message/LocalMessageService.java:163:        SimpleChannel channel = channelManager.createChannel(ctx);
proxy/src/main/java/org/apache/rocketmq/proxy/service/message/LocalMessageService.java:182:        SimpleChannel channel = channelManager.createChannel(ctx);
proxy/src/main/java/org/apache/rocketmq/proxy/service/message/LocalMessageService.java:307:        SimpleChannel channel = channelManager.createChannel(ctx);
proxy/src/main/java/org/apache/rocketmq/proxy/service/message/LocalMessageService.java:346:        SimpleChannel channel = channelManager.createChannel(ctx);
proxy/src/main/java/org/apache/rocketmq/proxy/service/message/LocalMessageService.java:372:        SimpleChannel channel = channelManager.createChannel(ctx);
proxy/src/main/java/org/apache/rocketmq/proxy/service/channel/ChannelManager.java:35:    public SimpleChannel createChannel(ProxyContext context) {
proxy/src/main/java/org/apache/rocketmq/proxy/service/channel/ChannelManager.java:73:        return new SimpleChannel(context.getRemoteAddress(), context.getLocalAddress());
proxy/src/main/java/org/apache/rocketmq/proxy/service/channel/InvocationChannel.java:28:public class InvocationChannel extends SimpleChannel {
proxy/src/main/java/org/apache/rocketmq/proxy/service/channel/SimpleChannel.java:69:        this.channelHandlerContext = new SimpleChannelHandlerContext(this);
proxy/src/main/java/org/apache/rocketmq/proxy/service/relay/ProxyChannel.java:50:public abstract class ProxyChannel extends SimpleChannel {
proxy/src/main/java/org/apache/rocketmq/proxy/service/relay/LocalProxyRelayService.java:58:                SimpleChannel simpleChannel = new SimpleChannel(context.getRemoteAddress(), context.getLocalAddress());
proxy/src/main/java/org/apache/rocketmq/proxy/service/relay/LocalProxyRelayService.java:82:                SimpleChannel simpleChannel = new SimpleChannel(context.getRemoteAddress(), context.getLocalAddress());
proxy/src/test/java/org/apache/rocketmq/proxy/remoting/channel/RemotingChannelManagerTest.java:134:    private class MockChannel extends SimpleChannel {
            }
            Metadata.Key<String> headerKey
                    = Metadata.Key.of(key.toString(), Metadata.ASCII_STRING_MARSHALLER);
            String headerValue = String.valueOf(call.getAttributes().get(key));
            headers.put(headerKey, headerValue);
        }

        return next.startCall(call, headers);
    }

    private String parseSocketAddress(SocketAddress socketAddress) {
        if (socketAddress instanceof InetSocketAddress) {
            InetSocketAddress inetSocketAddress = (InetSocketAddress) socketAddress;
            return HostAndPort.fromParts(
                inetSocketAddress.getAddress()
                    .getHostAddress(),
                inetSocketAddress.getPort()
            ).toString();
        }

        return "";
    }

    private String getProxyProtocolAddress(Attributes attributes) {
        String proxyProtocolAddr = attributes.get(AttributeKeys.PROXY_PROTOCOL_ADDR);
        String proxyProtocolPort = attributes.get(AttributeKeys.PROXY_PROTOCOL_PORT);
        if (StringUtils.isBlank(proxyProtocolAddr) || StringUtils.isBlank(proxyProtocolPort)) {
            return null;
        }
        return proxyProtocolAddr + ":" + proxyProtocolPort;
    }
common/target:
checkstyle-cachefile
checkstyle-checker.xml
checkstyle-result.xml
classes
generated-sources
generated-test-sources
maven-archiver
maven-shared-archive-resources
maven-status
remoting/BUILD.bazel

~~~

#### 9. bash

~~~
{
 "command": "cd /testbed; (time mvn -o -q -pl remoting -am -DfailIfNoTests=false -Dtest='NettyRemotingClientTest' test) 2>&1 | tail -30",
 "timeout_s": 900
}
~~~

**Result 9**

~~~
exit code 0, 367.3s
	at org.junit.runners.BlockJUnit4ClassRunner.runChild(BlockJUnit4ClassRunner.java:103)
	at org.junit.runners.BlockJUnit4ClassRunner.runChild(BlockJUnit4ClassRunner.java:63)
	at org.junit.runners.ParentRunner$4.run(ParentRunner.java:331)
	at org.junit.runners.ParentRunner$1.schedule(ParentRunner.java:79)
	at org.junit.runners.ParentRunner.runChildren(ParentRunner.java:329)
	at org.junit.runners.ParentRunner.access$100(ParentRunner.java:66)
	at org.junit.runners.ParentRunner$2.evaluate(ParentRunner.java:293)
	at org.junit.runners.ParentRunner$3.evaluate(ParentRunner.java:306)
	at org.junit.runners.ParentRunner.run(ParentRunner.java:413)
	at org.mockito.internal.runners.DefaultInternalRunner$1.run(DefaultInternalRunner.java:100)
	at org.mockito.internal.runners.DefaultInternalRunner.run(DefaultInternalRunner.java:107)
	at org.mockito.internal.runners.StrictRunner.run(StrictRunner.java:41)
	at org.mockito.junit.MockitoJUnitRunner.run(MockitoJUnitRunner.java:163)
	at org.apache.maven.surefire.junit4.JUnit4Provider.execute(JUnit4Provider.java:367)
	at org.apache.maven.surefire.junit4.JUnit4Provider.executeWithRerun(JUnit4Provider.java:274)
	at org.apache.maven.surefire.junit4.JUnit4Provider.executeTestSet(JUnit4Provider.java:238)
	at org.apache.maven.surefire.junit4.JUnit4Provider.invoke(JUnit4Provider.java:161)
	at org.apache.maven.surefire.booter.ForkedBooter.invokeProviderInSameClassLoader(ForkedBooter.java:290)
	at org.apache.maven.surefire.booter.ForkedBooter.runSuitesInProcess(ForkedBooter.java:242)
	at org.apache.maven.surefire.booter.ForkedBooter.main(ForkedBooter.java:121)
Tests run: 13, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 14.246 sec - in org.apache.rocketmq.remoting.netty.NettyRemotingClientTest

Results :

Tests run: 13, Failures: 0, Errors: 0, Skipped: 0


real	6m6.516s
user	6m26.285s
sys	0m49.037s

~~~

#### 10. bash

~~~
cd /testbed; sed -n 99,112p acl/src/main/java/org/apache/rocketmq/acl/plain/PlainAccessResource.java; sed -n 230,262p broker/src/test/java/org/apache/rocketmq/broker/BrokerOuterAPITest.java; grep -n "expandIP" -A35 acl/src/main/java/org/apache/rocketmq/acl/common/AclUtils.java; grep -n "isValidInet6\|commons-validator" -r --include=*.java --include=pom.xml . | head; sed -n 178,250p remoting/src/main/java/org/apache/rocketmq/remoting/netty/NettyRemotingServer.java | grep -n -i "local\|bind"; grep -rn "RemotingHelper" --include=*Test.java -l . | head; git status --short; ls remoting/target acl/target broker/target proxy/target
~~~

**Result 10**

~~~
exit code 0, 3.8s

    public static PlainAccessResource parse(RemotingCommand request, String remoteAddr) {
        PlainAccessResource accessResource = new PlainAccessResource();
        if (remoteAddr != null && remoteAddr.contains(":")) {
            accessResource.setWhiteRemoteAddress(remoteAddr.substring(0, remoteAddr.lastIndexOf(':')));
        } else {
            accessResource.setWhiteRemoteAddress(remoteAddr);
        }

        accessResource.setRequestCode(request.getCode());

        if (request.getExtFields() == null) {
            // If request's extFields is null,then return accessResource directly(users can use whiteAddress pattern)
            // The following logic codes depend on the request's extFields not to be null.
        final QueryDataVersionResponseHeader responseHeader = (QueryDataVersionResponseHeader) response.readCustomHeader();
        response.setCode(ResponseCode.SUCCESS);
        response.setRemark(null);
        responseHeader.setChanged(changed);
        return response;
    }

    @Test
    public void testLookupAddressByDomain() throws Exception {
        init();
        brokerOuterAPI.start();
        Class<BrokerOuterAPI> clazz = BrokerOuterAPI.class;
        Method method = clazz.getDeclaredMethod("dnsLookupAddressByDomain", String.class);
        method.setAccessible(true);
        List<String> addressList = (List<String>) method.invoke(brokerOuterAPI, "localhost:6789");
        AtomicBoolean result = new AtomicBoolean(false);
        addressList.forEach(s -> {
            if (s.contains("127.0.0.1:6789")) {
                result.set(true);
            }
        });
        Assert.assertTrue(result.get());
    }
}
111:        return expandIP(subAddress, part);
112-    }
113-
114-    public static void verify(String netAddress, int index) {
115-        if (!AclUtils.isScope(netAddress, index)) {
116-            throw new AclException(String.format("NetAddress examine scope Exception netAddress is %s", netAddress));
117-        }
118-    }
119-
120-    public static String[] getAddresses(String netAddress, String partialAddress) {
121-        String[] parAddStrArray = StringUtils.split(partialAddress.substring(1, partialAddress.length() - 1), ",");
122-        String address = netAddress.substring(0, netAddress.indexOf("{"));
123-        String[] addressStrArray = new String[parAddStrArray.length];
124-        for (int i = 0; i < parAddStrArray.length; i++) {
125-            addressStrArray[i] = address + parAddStrArray[i];
126-        }
127-        return addressStrArray;
128-    }
129-
130-    public static boolean isScope(String netAddress, int index) {
131-//        IPv6 Address
132-        if (isColon(netAddress)) {
133:            netAddress = expandIP(netAddress, 8);
134-            String[] strArray = StringUtils.split(netAddress, ":");
135-            return isIPv6Scope(strArray, index);
136-        }
137-
138-        String[] strArray = StringUtils.split(netAddress, ".");
139-        if (strArray.length != 4) {
140-            return false;
141-        }
142-        return isScope(strArray, index);
143-
144-    }
145-
146-    public static boolean isScope(String[] num, int index) {
147-        for (int i = 0; i < index; i++) {
148-            if (!isScope(num[i])) {
149-                return false;
150-            }
151-        }
152-        return true;
153-    }
154-
155-    public static boolean isColon(String netAddress) {
156-        return netAddress.indexOf(':') > -1;
157-    }
158-
159-    public static boolean isScope(String num) {
160-        return isScope(Integer.parseInt(num.trim()));
161-    }
162-
163-    public static boolean isScope(int num) {
164-        return num >= 0 && num <= 255;
165-    }
166-
167-    public static boolean isAsterisk(String asterisk) {
168-        return asterisk.indexOf('*') > -1;
--
201:    public static String expandIP(String netAddress, int part) {
202-        netAddress = netAddress.toUpperCase();
203-        // expand netAddress
204-        int separatorCount = StringUtils.countMatches(netAddress, ":");
205-        int padCount = part - separatorCount;
206-        if (padCount > 0) {
207-            StringBuilder padStr = new StringBuilder(":");
208-            for (int i = 0; i < padCount; i++) {
209-                padStr.append(":");
210-            }
211-            netAddress = StringUtils.replace(netAddress, "::", padStr.toString());
212-        }
213-
214-        // pad netAddress
215-        String[] strArray = StringUtils.splitPreserveAllTokens(netAddress, ":");
216-        for (int i = 0; i < strArray.length; i++) {
217-            if (strArray[i].length() < 4) {
218-                strArray[i] = StringUtils.leftPad(strArray[i], 4, '0');
219-            }
220-        }
221-
222-        // output
223-        StringBuilder sb = new StringBuilder();
224-        for (int i = 0; i < strArray.length; i++) {
225-            sb.append(strArray[i]);
226-            if (i != strArray.length - 1) {
227-                sb.append(":");
228-            }
229-        }
230-        return sb.toString();
231-    }
232-
233-    public static <T> T getYamlDataObject(String path, Class<T> clazz) {
234-        try (FileInputStream fis = new FileInputStream(path)) {
235-            return getYamlDataObject(fis, clazz);
236-        } catch (FileNotFoundException ignore) {
./common/src/main/java/org/apache/rocketmq/common/UtilAll.java:575:        return validator.isValidInet6Address(ipToIPv6Str(ip));
./common/pom.xml:48:            <groupId>commons-validator</groupId>
./common/pom.xml:49:            <artifactId>commons-validator</artifactId>
./acl/src/main/java/org/apache/rocketmq/acl/plain/RemoteAddressStrategyFactory.java:102:                } else if (validator.isValidInet6Address(netAddress)) {
./acl/src/main/java/org/apache/rocketmq/acl/plain/RemoteAddressStrategyFactory.java:114:            if (validator.isValidInet6Address(whiteRemoteAddress)) {
./acl/src/main/java/org/apache/rocketmq/acl/plain/RemoteAddressStrategyFactory.java:129:            if (!(validator.isValidInet4Address(netAddress) || validator.isValidInet6Address(
./acl/src/main/java/org/apache/rocketmq/acl/plain/RemoteAddressStrategyFactory.java:244:            } else if (validator.isValidInet6Address(netAddress)) {
./acl/pom.xml:63:            <groupId>commons-validator</groupId>
./acl/pom.xml:64:            <artifactId>commons-validator</artifactId>
./pom.xml:119:        <commons-validator.version>1.7</commons-validator.version>
36:            .localAddress(new InetSocketAddress(this.nettyServerConfig.getBindAddress(),
48:            ChannelFuture sync = serverBootstrap.bind().sync();
49:            InetSocketAddress addr = (InetSocketAddress) sync.channel().localAddress();
53:            log.info("RemotingServer started, listening {}:{}", this.nettyServerConfig.getBindAddress(),
57:            throw new IllegalStateException(String.format("Failed to bind to %s:%d", nettyServerConfig.getBindAddress(),
./remoting/src/test/java/org/apache/rocketmq/remoting/SubRemotingServerTest.java
./proxy/src/test/java/org/apache/rocketmq/proxy/remoting/activity/AbstractRemotingActivityTest.java
 M pom.xml
acl/target:
checkstyle-cachefile
checkstyle-checker.xml
checkstyle-result.xml
classes
generated-sources
generated-test-sources
maven-archiver
maven-shared-archive-resources
maven-status
rocketmq-acl-5.1.5-SNAPSHOT-sources.jar
rocketmq-acl-5.1.5-SNAPSHOT.jar
spotbugs-suppressions.xml
spotbugsXml.xml
test-classes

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

proxy/target:
checkstyle-cachefile
checkstyle-checker.xml
checkstyle-result.xml
classes
generated-sources
generated-test-sources
maven-archiver
maven-shared-archive-resources
maven-status
rocketmq-proxy-5.1.5-SNAPSHOT-sources.jar
rocketmq-proxy-5.1.5-SNAPSHOT.jar
spotbugs-suppressions.xml
spotbugsXml.xml
test-classes

remoting/target:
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
rocketmq-remoting-5.1.5-SNAPSHOT-sources.jar
rocketmq-remoting-5.1.5-SNAPSHOT.jar
site
spotbugs-suppressions.xml
spotbugsXml.xml
surefire-reports
test-classes

~~~

#### 11. bash

~~~
cd /testbed; sed -n 17,40p remoting/src/test/java/org/apache/rocketmq/remoting/RemotingServerTest.java; sed -n 125,175p remoting/src/test/java/org/apache/rocketmq/remoting/RemotingServerTest.java; sed -n 17,75p broker/src/test/java/org/apache/rocketmq/broker/BrokerOuterAPITest.java | grep -n "RunWith\|import static"; sed -n 17,50p broker/src/main/java/org/apache/rocketmq/broker/out/BrokerOuterAPI.java; grep -n "NetworkUtil\|InetAddress" broker/src/main/java/org/apache/rocketmq/broker/out/BrokerOuterAPI.java; sed -n 17,40p proxy/src/main/java/org/apache/rocketmq/proxy/service/channel/SimpleChannel.java; grep -n "Address;$" -A2 proxy/src/main/java/org/apache/rocketmq/proxy/service/channel/SimpleChannel.java;  grep -n "remoting" proxy/BUILD.bazel proxy/pom.xml; ls ~/.m2/repository/io/netty/netty-all; ls controller/src/test/java/org/apache/rocketmq/controller/impl
~~~

**Result 11**

~~~
exit code 0, 1.0s

package org.apache.rocketmq.remoting;

import io.netty.channel.ChannelHandlerContext;
import java.util.concurrent.CountDownLatch;
import java.util.concurrent.Executors;
import org.apache.rocketmq.remoting.annotation.CFNullable;
import org.apache.rocketmq.remoting.exception.RemotingCommandException;
import org.apache.rocketmq.remoting.exception.RemotingConnectException;
import org.apache.rocketmq.remoting.exception.RemotingSendRequestException;
import org.apache.rocketmq.remoting.exception.RemotingTimeoutException;
import org.apache.rocketmq.remoting.exception.RemotingTooMuchRequestException;
import org.apache.rocketmq.remoting.netty.NettyClientConfig;
import org.apache.rocketmq.remoting.netty.NettyRemotingClient;
import org.apache.rocketmq.remoting.netty.NettyRemotingServer;
import org.apache.rocketmq.remoting.netty.NettyRequestProcessor;
import org.apache.rocketmq.remoting.netty.NettyServerConfig;
import org.apache.rocketmq.remoting.netty.ResponseFuture;
import org.apache.rocketmq.remoting.protocol.LanguageCode;
import org.apache.rocketmq.remoting.protocol.RemotingCommand;
import org.junit.AfterClass;
import org.junit.BeforeClass;
import org.junit.Test;

            }

            @Override
            public void operationSucceed(RemotingCommand response) {
                latch.countDown();
                assertThat(response.getLanguage()).isEqualTo(LanguageCode.JAVA);
                assertThat(response.getExtFields()).hasSize(2);
            }

            @Override
            public void operationFail(Throwable throwable) {

            }
        });
        latch.await();
    }
}

class RequestHeader implements CommandCustomHeader {
    @CFNullable
    private Integer count;

    @CFNullable
    private String messageTitle;

    @Override
    public void checkFields() throws RemotingCommandException {
    }

    public Integer getCount() {
        return count;
    }

    public void setCount(Integer count) {
        this.count = count;
    }

    public String getMessageTitle() {
        return messageTitle;
    }

    public void setMessageTitle(String messageTitle) {
        this.messageTitle = messageTitle;
    }
}

37:import org.junit.runner.RunWith;
46:import static org.junit.Assert.assertEquals;
47:import static org.junit.Assert.assertFalse;
48:import static org.junit.Assert.assertTrue;
49:import static org.mockito.ArgumentMatchers.any;
50:import static org.mockito.ArgumentMatchers.anyLong;
51:import static org.mockito.ArgumentMatchers.anyString;
52:import static org.mockito.ArgumentMatchers.argThat;
53:import static org.mockito.ArgumentMatchers.isNull;
54:import static org.mockito.AdditionalMatchers.or;
55:import static org.mockito.Mockito.when;
57:@RunWith(MockitoJUnitRunner.class)
package org.apache.rocketmq.broker.out;

import java.io.UnsupportedEncodingException;
import java.net.InetAddress;
import java.nio.ByteBuffer;
import java.util.ArrayList;
import java.util.Arrays;
import java.util.List;
import java.util.Set;
import java.util.concurrent.ArrayBlockingQueue;
import java.util.concurrent.CompletableFuture;
import java.util.concurrent.CopyOnWriteArrayList;
import java.util.concurrent.CountDownLatch;
import java.util.concurrent.ExecutorService;
import java.util.concurrent.TimeUnit;
import org.apache.commons.lang3.StringUtils;
import org.apache.rocketmq.client.consumer.PullResult;
import org.apache.rocketmq.client.consumer.PullStatus;
import org.apache.rocketmq.client.exception.MQBrokerException;
import org.apache.rocketmq.client.impl.consumer.PullResultExt;
import org.apache.rocketmq.client.producer.SendResult;
import org.apache.rocketmq.client.producer.SendStatus;
import org.apache.rocketmq.common.AbstractBrokerRunnable;
import org.apache.rocketmq.common.BrokerIdentity;
import org.apache.rocketmq.common.LockCallback;
import org.apache.rocketmq.common.MixAll;
import org.apache.rocketmq.common.Pair;
import org.apache.rocketmq.common.ThreadFactoryImpl;
import org.apache.rocketmq.common.TopicConfig;
import org.apache.rocketmq.common.UnlockCallback;
import org.apache.rocketmq.common.UtilAll;
import org.apache.rocketmq.common.constant.LoggerName;
import org.apache.rocketmq.common.filter.ExpressionType;
import org.apache.rocketmq.common.message.Message;
20:import java.net.InetAddress;
205:            InetAddress[] addresses = InetAddress.getAllByName(domainStr);
206:            for (InetAddress address : addresses) {

package org.apache.rocketmq.proxy.service.channel;

import com.google.common.base.Strings;
import io.netty.channel.AbstractChannel;
import io.netty.channel.Channel;
import io.netty.channel.ChannelConfig;
import io.netty.channel.ChannelFuture;
import io.netty.channel.ChannelHandlerContext;
import io.netty.channel.ChannelId;
import io.netty.channel.ChannelMetadata;
import io.netty.channel.ChannelOutboundBuffer;
import io.netty.channel.DefaultChannelPromise;
import io.netty.channel.EventLoop;
import io.netty.util.concurrent.GlobalEventExecutor;
import java.net.InetSocketAddress;
import java.net.SocketAddress;
import org.apache.rocketmq.common.constant.LoggerName;
import org.apache.rocketmq.logging.org.slf4j.Logger;
import org.apache.rocketmq.logging.org.slf4j.LoggerFactory;

/**
 * SimpleChannel is used to handle writeAndFlush situation in processor
 *
32:import java.net.InetSocketAddress;
33:import java.net.SocketAddress;
34-import org.apache.rocketmq.common.constant.LoggerName;
35-import org.apache.rocketmq.logging.org.slf4j.Logger;
--
47:    protected final String remoteAddress;
48:    protected final String localAddress;
49-
50-    protected long lastAccessTime;
--
67:        this.remoteAddress = remoteAddress;
68:        this.localAddress = localAddress;
69-        this.channelHandlerContext = new SimpleChannelHandlerContext(this);
70-    }
--
200:        return remoteAddress;
201-    }
202-
--
204:        return localAddress;
205-    }
206-
proxy/BUILD.bazel:28:        "//remoting",
proxy/BUILD.bazel:87:        "//remoting",
4.1.65.Final
DLedgerControllerTest.java
DefaultBrokerHeartbeatManagerTest.java
manager

~~~

**Assistant**

~~~
Tests first.
~~~

#### 12. create

~~~
{
 "path": "/testbed/remoting/src/test/java/org/apache/rocketmq/remoting/common/RemotingHelperTest.java",
 "content": "/*\n * Licensed to the Apache Software Foundation (ASF) under one or more\n * contributor license agreements.  See the NOTICE file distributed with\n * this work for additional information regarding copyright ownership.\n * The ASF licenses this file to You under the Apache License, Version 2.0\n * (the \"License\"); you may not use this file except in compliance with\n * the License.  You may obtain a copy of the License at\n *\n *     http://www.apache.org/licenses/LICENSE-2.0\n *\n * Unless required by applicable law or agreed to in writing, software\n * distributed under the License is distributed on an \"AS IS\" BASIS,\n * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.\n * See the License for the specific language governing permissions and\n * limitations under the License.\n */\npackage org.apache.rocketmq.remoting.common;\n\nimport org.junit.Test;\n\nimport static org.assertj.core.api.Assertions.assertThat;\n\npublic class RemotingHelperTest {\n\n    @Test\n    public void testParseHostFromAddress() {\n        assertThat(RemotingHelper.parseHostFromAddress(null)).isEqualTo(\"\");\n        assertThat(RemotingHelper.parseHostFromAddress(\"\")).isEqualTo(\"\");\n        assertThat(RemotingHelper.parseHostFromAddress(\"127.0.0.1\")).isEqualTo(\"127.0.0.1\");\n        assertThat(RemotingHelper.parseHostFromAddress(\"127.0.0.1:10911\")).isEqualTo(\"127.0.0.1\");\n        assertThat(RemotingHelper.parseHostFromAddress(\"localhost:10911\")).isEqualTo(\"localhost\");\n    }\n\n    @Test\n    public void testParseHostFromIpv6Address() {\n        assertThat(RemotingHelper.parseHostFromAddress(\"[::1]:10911\")).isEqualTo(\"::1\");\n        assertThat(RemotingHelper.parseHostFromAddress(\"[2001:db8::1]:10911\")).isEqualTo(\"2001:db8::1\");\n        assertThat(RemotingHelper.parseHostFromAddress(\"[2001:db8::1]\")).isEqualTo(\"2001:db8::1\");\n        // InetSocketAddress#toString has no brackets on JDK 8\n        assertThat(RemotingHelper.parseHostFromAddress(\"0:0:0:0:0:0:0:1:10911\")).isEqualTo(\"0:0:0:0:0:0:0:1\");\n    }\n\n    @Test\n    public void testIpInCIDR() {\n        assertThat(RemotingHelper.ipInCIDR(\"192.168.1.10\", \"192.168.1.0/24\")).isTrue();\n        assertThat(RemotingHelper.ipInCIDR(\"192.168.2.10\", \"192.168.1.0/24\")).isFalse();\n    }\n\n    @Test\n    public void testIpv6InCIDR() {\n        assertThat(RemotingHelper.ipInCIDR(\"2001:db8::1\", \"2001:db8::/32\")).isTrue();\n        assertThat(RemotingHelper.ipInCIDR(\"[2001:db8::1]\", \"2001:db8::/32\")).isTrue();\n        assertThat(RemotingHelper.ipInCIDR(\"2001:db9::1\", \"2001:db8::/32\")).isFalse();\n        assertThat(RemotingHelper.ipInCIDR(\"::1\", \"::1/128\")).isTrue();\n        assertThat(RemotingHelper.ipInCIDR(\"::2\", \"::1/128\")).isFalse();\n        assertThat(RemotingHelper.ipInCIDR(\"2001:db8::1\", \"::/0\")).isTrue();\n        // different address families never match\n        assertThat(RemotingHelper.ipInCIDR(\"::1\", \"10.0.0.0/8\")).isFalse();\n        assertThat(RemotingHelper.ipInCIDR(\"10.0.0.1\", \"2001:db8::/32\")).isFalse();\n    }\n}\n"
}
~~~

**Result 12**

~~~
Created /testbed/remoting/src/test/java/org/apache/rocketmq/remoting/common/RemotingHelperTest.java. (A test file: usable by your checks, left out of the patch.)
~~~

#### 13. edit

~~~
{
 "path": "/testbed/remoting/src/test/java/org/apache/rocketmq/remoting/RemotingServerTest.java",
 "old": "        latch.await();\n    }\n}\n",
 "new": "        latch.await();\n    }\n\n    @Test\n    public void testInvokeSyncWithIpv6Address() throws Exception {\n        assumeIpv6Loopback();\n        for (String host : new String[] {\"[::1]\", \"::1\", \"[0:0:0:0:0:0:0:1]\", \"0:0:0:0:0:0:0:1\"}) {\n            invokeSyncAndCheck(remotingClient, host + \":\" + remotingServer.localListenPort());\n        }\n        assertThat(remotingClient.isAddressReachable(\"[::1]:\" + remotingServer.localListenPort())).isTrue();\n    }\n\n    @Test\n    public void testInvokeSyncWithIpv6AddressAndUnmatchedProxy() throws Exception {\n        assumeIpv6Loopback();\n        NettyClientConfig config = new NettyClientConfig();\n        config.setSocksProxyConfig(\"{\\\"10.0.0.0/8\\\":{\\\"addr\\\":\\\"127.0.0.1:1\\\"},\\\"2001:db8::/32\\\":{\\\"addr\\\":\\\"[::1]:1\\\"}}\");\n        RemotingClient client = createRemotingClient(config);\n        try {\n            invokeSyncAndCheck(client, \"[::1]:\" + remotingServer.localListenPort());\n            invokeSyncAndCheck(client, \"127.0.0.1:\" + remotingServer.localListenPort());\n        } finally {\n            client.shutdown();\n        }\n    }\n\n    private static void invokeSyncAndCheck(RemotingClient client, String addr) throws Exception {\n        RemotingCommand response = client.invokeSync(addr, RemotingCommand.createRequestCommand(0, null), 1000 * 3);\n        assertNotNull(response);\n        assertThat(response.getRemark()).startsWith(\"Hi \");\n    }\n\n    private static void assumeIpv6Loopback() {\n        try (Socket socket = new Socket()) {\n            socket.connect(new InetSocketAddress(\"::1\", remotingServer.localListenPort()), 1000);\n        } catch (IOException e) {\n            Assume.assumeNoException(\"IPv6 is not available\", e);\n        }\n    }\n}\n"
}
~~~

**Result 13**

~~~
Edited /testbed/remoting/src/test/java/org/apache/rocketmq/remoting/RemotingServerTest.java (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 14. edit

~~~
{
 "path": "/testbed/remoting/src/test/java/org/apache/rocketmq/remoting/RemotingServerTest.java",
 "old": "import java.util.concurrent.CountDownLatch;",
 "new": "import java.io.IOException;\nimport java.net.InetSocketAddress;\nimport java.net.Socket;\nimport java.util.concurrent.CountDownLatch;"
}
~~~

**Result 14**

~~~
Edited /testbed/remoting/src/test/java/org/apache/rocketmq/remoting/RemotingServerTest.java (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 15. edit

~~~
{
 "path": "/testbed/remoting/src/test/java/org/apache/rocketmq/remoting/RemotingServerTest.java",
 "old": "import org.junit.AfterClass;\n",
 "new": "import org.junit.AfterClass;\nimport org.junit.Assume;\n"
}
~~~

**Result 15**

~~~
Edited /testbed/remoting/src/test/java/org/apache/rocketmq/remoting/RemotingServerTest.java (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 16. create

~~~
{
 "path": "/testbed/proxy/src/test/java/org/apache/rocketmq/proxy/service/channel/SimpleChannelTest.java",
 "content": "/*\n * Licensed to the Apache Software Foundation (ASF) under one or more\n * contributor license agreements.  See the NOTICE file distributed with\n * this work for additional information regarding copyright ownership.\n * The ASF licenses this file to You under the Apache License, Version 2.0\n * (the \"License\"); you may not use this file except in compliance with\n * the License.  You may obtain a copy of the License at\n *\n *     http://www.apache.org/licenses/LICENSE-2.0\n *\n * Unless required by applicable law or agreed to in writing, software\n * distributed under the License is distributed on an \"AS IS\" BASIS,\n * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.\n * See the License for the specific language governing permissions and\n * limitations under the License.\n */\npackage org.apache.rocketmq.proxy.service.channel;\n\nimport java.net.InetSocketAddress;\nimport org.junit.Test;\n\nimport static org.assertj.core.api.Assertions.assertThat;\n\npublic class SimpleChannelTest {\n\n    @Test\n    public void testParseAddress() {\n        SimpleChannel channel = new SimpleChannel(\"127.0.0.1:8080\", \"127.0.0.2:8081\");\n        assertThat(channel.remoteAddress()).isEqualTo(new InetSocketAddress(\"127.0.0.1\", 8080));\n        assertThat(channel.localAddress()).isEqualTo(new InetSocketAddress(\"127.0.0.2\", 8081));\n    }\n\n    @Test\n    public void testParseIpv6Address() {\n        SimpleChannel channel = new SimpleChannel(\"[2001:db8::1]:8080\", \"0:0:0:0:0:0:0:1:8081\");\n        assertThat(channel.remoteAddress()).isEqualTo(new InetSocketAddress(\"2001:db8::1\", 8080));\n        assertThat(channel.localAddress()).isEqualTo(new InetSocketAddress(\"::1\", 8081));\n    }\n\n    @Test\n    public void testParseInvalidAddress() {\n        SimpleChannel channel = new SimpleChannel(\"\", null);\n        assertThat(channel.remoteAddress()).isNull();\n        assertThat(channel.localAddress()).isNull();\n        channel = new SimpleChannel(\"127.0.0.1\", \"127.0.0.1:\");\n        assertThat(channel.remoteAddress()).isNull();\n        assertThat(channel.localAddress()).isNull();\n    }\n}\n"
}
~~~

**Result 16**

~~~
Created /testbed/proxy/src/test/java/org/apache/rocketmq/proxy/service/channel/SimpleChannelTest.java. (A test file: usable by your checks, left out of the patch.)
~~~

#### 17. edit

~~~
{
 "path": "/testbed/broker/src/test/java/org/apache/rocketmq/broker/BrokerOuterAPITest.java",
 "old": "        Assert.assertTrue(result.get());\n    }\n}",
 "new": "        Assert.assertTrue(result.get());\n    }\n\n    @Test\n    public void testLookupAddressByIpv6Domain() {\n        init();\n        assertEquals(Collections.singletonList(\"[0:0:0:0:0:0:0:1]:6789\"), brokerOuterAPI.dnsLookupAddressByDomain(\"[::1]:6789\"));\n    }\n}"
}
~~~

**Result 17**

~~~
Edited /testbed/broker/src/test/java/org/apache/rocketmq/broker/BrokerOuterAPITest.java (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 18. bash

~~~
{
 "command": "cd /testbed; grep -n \"import java.util\" broker/src/test/java/org/apache/rocketmq/broker/BrokerOuterAPITest.java\ncat > /tmp/run.sh <<'E'\n# usage: run.sh mod \"tests\"\ncd /testbed; m=$1; shift\nrm -rf /tmp/out; mkdir -p /tmp/out\nCP=$(for x in remoting common acl store broker proxy controller client container srvutil filter tieredstore namesrv; do echo -n $x/target/classes:; done)$(find ~/.m2 -name '*.jar' | grep -v \"rocketmq-5\\|maven\\|plexus\\|surefire\\|checkstyle\\|spotbugs\\|bazel\\|/rocketmq/rocketmq-[a-z-]*/5\" | grep -v \"/org/apache/rocketmq/rocketmq-\\(all\\|remoting\\|common\\|acl\\|store\\|broker\\|proxy\\|client\\)/\" | tr '\\n' ':')\necho \"$CP\" > /tmp/cp\nSRC=\"$(git diff --name-only; git ls-files -o --exclude-standard)\"\nMAIN=$(echo \"$SRC\" | grep 'src/main.*java$')\nTEST=$(echo \"$SRC\" | grep \"^$m/src/test.*java$\")\njavac -nowarn -d /tmp/out -cp \"$CP\" $MAIN $TEST 2>&1 | grep -v \"^Note\\|warning\" \ncd $m; java -cp \"/tmp/out:target/test-classes:$(echo $CP | sed 's#\\(^\\|:\\)\\([a-z]*/target\\)#\\1/testbed/\\2#g')\" org.junit.runner.JUnitCore \"$@\" 2>&1 | grep -v \"^\\s*at \\(org.junit\\|sun\\|java\\)\" | tail -70 | cut -c1-300\nE\nbash /tmp/run.sh remoting org.apache.rocketmq.remoting.common.RemotingHelperTest org.apache.rocketmq.remoting.RemotingServerTest",
 "timeout_s": 300
}
~~~

**Result 18**

~~~
exit code 0, 14.0s
26:import java.util.Collections;
27:import java.util.HashMap;
28:import java.util.List;
29:import java.util.concurrent.TimeUnit;
30:import java.util.concurrent.atomic.AtomicBoolean;
JUnit version 3.8.1
Exception in thread "main" java.lang.UnsupportedClassVersionError: org/apache/rocketmq/remoting/common/RemotingHelperTest has been compiled by a more recent version of the Java Runtime (class file version 61.0), this version of the Java Runtime only recognizes class file versions up to 52.0

~~~

**Assistant**

~~~
Mixed JDKs; use the class target of the JRE and the real JUnit 4.
~~~

#### 19. bash

~~~
{
 "command": "sed -i 's/javac -nowarn/javac -source 8 -target 8 -nowarn/; s#maven\\\\|plexus#maven\\\\|/junit/junit/3\\\\|plexus#' /tmp/run.sh; cd /testbed; find ~/.m2 -name 'junit-4*.jar'\nbash /tmp/run.sh remoting org.apache.rocketmq.remoting.common.RemotingHelperTest org.apache.rocketmq.remoting.RemotingServerTest\nbash /tmp/run.sh proxy org.apache.rocketmq.proxy.service.channel.SimpleChannelTest\nbash /tmp/run.sh broker org.apache.rocketmq.broker.BrokerOuterAPITest",
 "timeout_s": 400
}
~~~

**Result 19**

~~~
exit code 0, 82.2s
/root/.m2/repository/junit/junit/4.12/junit-4.12.jar
/root/.m2/repository/junit/junit/4.11/junit-4.11.jar
/root/.m2/repository/junit/junit/4.8.2/junit-4.8.2.jar
/root/.m2/repository/junit/junit/4.13.2/junit-4.13.2.jar
JUnit version 4.12
.08:10:24,695 |-INFO in org.apache.rocketmq.logging.ch.qos.logback.classic.LoggerContext[default] - This is logback-classic version 1.3.5-rocketmq
08:10:24,757 |-INFO in org.apache.rocketmq.logging.ch.qos.logback.classic.LoggerContext[default] - Found resource [rmq.logback-test.xml] at [file:/testbed/remoting/target/test-classes/rmq.logback-test.xml]
08:10:26,244 |-INFO in org.apache.rocketmq.logging.ch.qos.logback.core.model.processor.AppenderModelHandler - Processing appender named [CONSOLE]
08:10:26,244 |-INFO in org.apache.rocketmq.logging.ch.qos.logback.core.model.processor.AppenderModelHandler - About to instantiate appender of type [org.apache.rocketmq.logging.ch.qos.logback.core.ConsoleAppender]
08:10:26,716 |-WARN in org.apache.rocketmq.logging.ch.qos.logback.core.ConsoleAppender[CONSOLE] - This appender no longer admits a layout as a sub-component, set an encoder instead.
08:10:26,716 |-WARN in org.apache.rocketmq.logging.ch.qos.logback.core.ConsoleAppender[CONSOLE] - To ensure compatibility, wrapping your layout in LayoutWrappingEncoder.
08:10:26,716 |-WARN in org.apache.rocketmq.logging.ch.qos.logback.core.ConsoleAppender[CONSOLE] - See also http://logback.qos.ch/codes.html#layoutInsteadOfEncoder for details
08:10:26,727 |-INFO in org.apache.rocketmq.logging.ch.qos.logback.classic.model.processor.LoggerModelHandler - Setting level of logger [org.apache.rocketmq] to ERROR
08:10:26,727 |-INFO in org.apache.rocketmq.logging.ch.qos.logback.classic.model.processor.LoggerModelHandler - Setting additivity of logger [org.apache.rocketmq] to false
08:10:26,727 |-INFO in org.apache.rocketmq.logging.ch.qos.logback.core.model.processor.AppenderRefModelHandler - Attaching appender named [CONSOLE] to Logger[org.apache.rocketmq]
08:10:26,730 |-INFO in org.apache.rocketmq.logging.ch.qos.logback.classic.model.processor.RootLoggerModelHandler - Setting level of ROOT logger to ERROR
08:10:26,730 |-INFO in org.apache.rocketmq.logging.ch.qos.logback.core.model.processor.AppenderRefModelHandler - Attaching appender named [CONSOLE] to Logger[ROOT]
08:10:26,730 |-INFO in org.apache.rocketmq.logging.ch.qos.logback.core.model.processor.DefaultProcessor@5e82df6a - End of configuration.
08:10:26,734 |-INFO in org.apache.rocketmq.common.logging.JoranConfiguratorExt@3f197a46 - Registering current configuration as safe fallback point

.E..E.08:10:34.468 [main] ERROR RocketmqRemoting - createChannel: create channel exception
java.lang.NumberFormatException: For input string: ""
	at org.apache.rocketmq.remoting.netty.NettyRemotingClient.createChannel(NettyRemotingClient.java:703)
	at org.apache.rocketmq.remoting.netty.NettyRemotingClient.getAndCreateChannel(NettyRemotingClient.java:625)
	at org.apache.rocketmq.remoting.netty.NettyRemotingClient.invokeSync(NettyRemotingClient.java:540)
	at org.apache.rocketmq.remoting.RemotingServerTest.invokeSyncAndCheck(RemotingServerTest.java:170)
	at org.apache.rocketmq.remoting.RemotingServerTest.testInvokeSyncWithIpv6Address(RemotingServerTest.java:150)
E..08:10:36.770 [main] ERROR RocketmqRemoting - createChannel: create channel exception
java.lang.NumberFormatException: For input string: "["
	at org.apache.rocketmq.remoting.common.RemotingHelper.ipToInt(RemotingHelper.java:278)
	at org.apache.rocketmq.remoting.common.RemotingHelper.ipInCIDR(RemotingHelper.java:285)
	at org.apache.rocketmq.remoting.netty.NettyRemotingClient.getProxy(NettyRemotingClient.java:277)
	at org.apache.rocketmq.remoting.netty.NettyRemotingClient.fetchBootstrap(NettyRemotingClient.java:285)
	at org.apache.rocketmq.remoting.netty.NettyRemotingClient.createChannel(NettyRemotingClient.java:702)
	at org.apache.rocketmq.remoting.netty.NettyRemotingClient.getAndCreateChannel(NettyRemotingClient.java:625)
	at org.apache.rocketmq.remoting.netty.NettyRemotingClient.invokeSync(NettyRemotingClient.java:540)
	at org.apache.rocketmq.remoting.RemotingServerTest.invokeSyncAndCheck(RemotingServerTest.java:170)
	at org.apache.rocketmq.remoting.RemotingServerTest.testInvokeSyncWithIpv6AddressAndUnmatchedProxy(RemotingServerTest.java:162)
E..
Time: 15.961
There were 4 failures:
1) testParseHostFromIpv6Address(org.apache.rocketmq.remoting.common.RemotingHelperTest)
org.junit.ComparisonFailure: expected:<"[::1]"> but was:<"[[]">
	at org.apache.rocketmq.remoting.common.RemotingHelperTest.testParseHostFromIpv6Address(RemotingHelperTest.java:36)
2) testIpv6InCIDR(org.apache.rocketmq.remoting.common.RemotingHelperTest)
java.lang.NumberFormatException: For input string: "2001:db8::1"
	at org.apache.rocketmq.remoting.common.RemotingHelper.ipToInt(RemotingHelper.java:278)
	at org.apache.rocketmq.remoting.common.RemotingHelper.ipInCIDR(RemotingHelper.java:285)
	at org.apache.rocketmq.remoting.common.RemotingHelperTest.testIpv6InCIDR(RemotingHelperTest.java:51)
3) testInvokeSyncWithIpv6Address(org.apache.rocketmq.remoting.RemotingServerTest)
org.apache.rocketmq.remoting.exception.RemotingConnectException: connect to [::1]:36259 failed
	at org.apache.rocketmq.remoting.netty.NettyRemotingClient.invokeSync(NettyRemotingClient.java:569)
	at org.apache.rocketmq.remoting.RemotingServerTest.invokeSyncAndCheck(RemotingServerTest.java:170)
	at org.apache.rocketmq.remoting.RemotingServerTest.testInvokeSyncWithIpv6Address(RemotingServerTest.java:150)
4) testInvokeSyncWithIpv6AddressAndUnmatchedProxy(org.apache.rocketmq.remoting.RemotingServerTest)
org.apache.rocketmq.remoting.exception.RemotingConnectException: connect to [::1]:36259 failed
	at org.apache.rocketmq.remoting.netty.NettyRemotingClient.invokeSync(NettyRemotingClient.java:569)
	at org.apache.rocketmq.remoting.RemotingServerTest.invokeSyncAndCheck(RemotingServerTest.java:170)
	at org.apache.rocketmq.remoting.RemotingServerTest.testInvokeSyncWithIpv6AddressAndUnmatchedProxy(RemotingServerTest.java:162)

FAILURES!!!
Tests run: 9,  Failures: 4

JUnit version 4.12
.08:10:54,557 |-INFO in org.apache.rocketmq.logging.ch.qos.logback.classic.LoggerContext[default] - This is logback-classic version 1.3.5-rocketmq
08:10:54,612 |-INFO in org.apache.rocketmq.logging.ch.qos.logback.classic.LoggerContext[default] - Found resource [rmq.logback-test.xml] at [file:/testbed/proxy/target/test-classes/rmq.logback-test.xml]
08:10:56,912 |-INFO in org.apache.rocketmq.logging.ch.qos.logback.core.model.processor.AppenderModelHandler - Processing appender named [CONSOLE]
08:10:56,912 |-INFO in org.apache.rocketmq.logging.ch.qos.logback.core.model.processor.AppenderModelHandler - About to instantiate appender of type [org.apache.rocketmq.logging.ch.qos.logback.core.ConsoleAppender]
08:10:57,051 |-WARN in org.apache.rocketmq.logging.ch.qos.logback.core.ConsoleAppender[CONSOLE] - This appender no longer admits a layout as a sub-component, set an encoder instead.
08:10:57,051 |-WARN in org.apache.rocketmq.logging.ch.qos.logback.core.ConsoleAppender[CONSOLE] - To ensure compatibility, wrapping your layout in LayoutWrappingEncoder.
08:10:57,051 |-WARN in org.apache.rocketmq.logging.ch.qos.logback.core.ConsoleAppender[CONSOLE] - See also http://logback.qos.ch/codes.html#layoutInsteadOfEncoder for details
08:10:57,060 |-INFO in org.apache.rocketmq.logging.ch.qos.logback.classic.model.processor.LoggerModelHandler - Setting level of logger [org.apache.rocketmq] to ERROR
08:10:57,060 |-INFO in org.apache.rocketmq.logging.ch.qos.logback.classic.model.processor.LoggerModelHandler - Setting additivity of logger [org.apache.rocketmq] to false
08:10:57,061 |-INFO in org.apache.rocketmq.logging.ch.qos.logback.core.model.processor.AppenderRefModelHandler - Attaching appender named [CONSOLE] to Logger[org.apache.rocketmq]
08:10:57,066 |-INFO in org.apache.rocketmq.logging.ch.qos.logback.classic.model.processor.RootLoggerModelHandler - Setting level of ROOT logger to ERROR
08:10:57,066 |-INFO in org.apache.rocketmq.logging.ch.qos.logback.core.model.processor.AppenderRefModelHandler - Attaching appender named [CONSOLE] to Logger[ROOT]
08:10:57,066 |-INFO in org.apache.rocketmq.logging.ch.qos.logback.core.model.processor.DefaultProcessor@f5ac9e4 - End of configuration.
08:10:57,072 |-INFO in org.apache.rocketmq.common.logging.JoranConfiguratorExt@123ef382 - Registering current configuration as safe fallback point

.E.
Time: 4.768
There was 1 failure:
1) testParseIpv6Address(org.apache.rocketmq.proxy.service.channel.SimpleChannelTest)
org.junit.ComparisonFailure: expected:</2001:db8:0:0:0:0:0:1:8080> but was:<null>
	at org.apache.rocketmq.proxy.service.channel.SimpleChannelTest.testParseIpv6Address(SimpleChannelTest.java:36)

FAILURES!!!
Tests run: 3,  Failures: 1

broker/src/test/java/org/apache/rocketmq/broker/BrokerOuterAPITest.java:256: error: unreported exception Exception; must be caught or declared to be thrown
        init();
            ^
1 error
JUnit version 4.12
08:11:20,052 |-INFO in org.apache.rocketmq.logging.ch.qos.logback.classic.LoggerContext[default] - This is logback-classic version 1.3.5-rocketmq
08:11:20,159 |-INFO in org.apache.rocketmq.logging.ch.qos.logback.classic.LoggerContext[default] - Found resource [rmq.logback-test.xml] at [file:/testbed/broker/target/test-classes/rmq.logback-test.xml]
08:11:21,423 |-INFO in org.apache.rocketmq.logging.ch.qos.logback.core.model.processor.AppenderModelHandler - Processing appender named [CONSOLE]
08:11:21,423 |-INFO in org.apache.rocketmq.logging.ch.qos.logback.core.model.processor.AppenderModelHandler - About to instantiate appender of type [org.apache.rocketmq.logging.ch.qos.logback.core.ConsoleAppender]
08:11:21,733 |-WARN in org.apache.rocketmq.logging.ch.qos.logback.core.ConsoleAppender[CONSOLE] - This appender no longer admits a layout as a sub-component, set an encoder instead.
08:11:21,733 |-WARN in org.apache.rocketmq.logging.ch.qos.logback.core.ConsoleAppender[CONSOLE] - To ensure compatibility, wrapping your layout in LayoutWrappingEncoder.
08:11:21,733 |-WARN in org.apache.rocketmq.logging.ch.qos.logback.core.ConsoleAppender[CONSOLE] - See also http://logback.qos.ch/codes.html#layoutInsteadOfEncoder for details
08:11:21,737 |-INFO in org.apache.rocketmq.logging.ch.qos.logback.classic.model.processor.LoggerModelHandler - Setting level of logger [org.apache.rocketmq] to ERROR
08:11:21,737 |-INFO in org.apache.rocketmq.logging.ch.qos.logback.classic.model.processor.LoggerModelHandler - Setting additivity of logger [org.apache.rocketmq] to false
08:11:21,738 |-INFO in org.apache.rocketmq.logging.ch.qos.logback.core.model.processor.AppenderRefModelHandler - Attaching appender named [CONSOLE] to Logger[org.apache.rocketmq]
08:11:21,740 |-INFO in org.apache.rocketmq.logging.ch.qos.logback.classic.model.processor.RootLoggerModelHandler - Setting level of ROOT logger to ERROR
08:11:21,740 |-INFO in org.apache.rocketmq.logging.ch.qos.logback.core.model.processor.AppenderRefModelHandler - Attaching appender named [CONSOLE] to Logger[ROOT]
08:11:21,740 |-INFO in org.apache.rocketmq.logging.ch.qos.logback.core.model.processor.DefaultProcessor@38c6f217 - End of configuration.
08:11:21,741 |-INFO in org.apache.rocketmq.common.logging.JoranConfiguratorExt@478190fc - Registering current configuration as safe fallback point

...08:11:30.839 [brokerOutApi_thread_3] ERROR RocketmqBroker - Failed to register current broker to name server. TargetHost=127.0.0.3
org.apache.rocketmq.remoting.exception.RemotingTimeoutException: null
...
Time: 15.629

OK (6 tests)


~~~

**Assistant**

~~~
The failures match the issue. Now the fix, using one shared splitter.
~~~

#### 20. edit

~~~
{
 "path": "/testbed/remoting/src/main/java/org/apache/rocketmq/remoting/common/RemotingHelper.java",
 "old": "        String[] addressSplits = address.split(\":\");\n        if (addressSplits.length < 1) {\n            return \"\";\n        }\n\n        return addressSplits[0];\n    }\n",
 "new": "        return splitHostAndPort(address)[0];\n    }\n\n    /**\n     * Split an address into host and port without resolving the host. The port is whatever follows the last colon, so\n     * IPv6 addresses are supported both with brackets (\"[::1]:9876\") and without (\"0:0:0:0:0:0:0:1:9876\"). The brackets\n     * are not part of the returned host.\n     *\n     * @param address address in the form of host:port\n     * @return {host, port}, or {host} if the address has no port\n     */\n    public static String[] splitHostAndPort(String address) {\n        int split = address.endsWith(\"]\") ? -1 : address.lastIndexOf(\":\");\n        String host = split < 0 ? address : address.substring(0, split);\n        String port = split < 0 ? \"\" : address.substring(split + 1);\n        if (host.startsWith(\"[\") && host.endsWith(\"]\")) {\n            host = host.substring(1, host.length() - 1);\n        }\n        return port.isEmpty() ? new String[] {host} : new String[] {host, port};\n    }\n"
}
~~~

**Result 20**

~~~
Edited /testbed/remoting/src/main/java/org/apache/rocketmq/remoting/common/RemotingHelper.java (1 replacement(s)).
~~~

#### 21. edit

~~~
{
 "path": "/testbed/remoting/src/main/java/org/apache/rocketmq/remoting/common/RemotingHelper.java",
 "old": "    public static boolean ipInCIDR(String ip, String cidr) {\n        int ipAddr = ipToInt(ip);\n        String[] cidrArr = cidr.split(\"/\");\n        int netId = Integer.parseInt(cidrArr[1]);\n",
 "new": "    public static boolean ipInCIDR(String ip, String cidr) {\n        String[] cidrArr = cidr.split(\"/\");\n        int netId = Integer.parseInt(cidrArr[1]);\n        if (ip.contains(\":\") || cidrArr[0].contains(\":\")) {\n            return ipv6InCIDR(ip, cidrArr[0], netId);\n        }\n\n        int ipAddr = ipToInt(ip);\n"
}
~~~

**Result 21**

~~~
Edited /testbed/remoting/src/main/java/org/apache/rocketmq/remoting/common/RemotingHelper.java (1 replacement(s)).
~~~

#### 22. edit

~~~
{
 "path": "/testbed/remoting/src/main/java/org/apache/rocketmq/remoting/common/RemotingHelper.java",
 "old": "        return (ipAddr & mask) == (cidrIpAddr & mask);\n    }\n",
 "new": "        return (ipAddr & mask) == (cidrIpAddr & mask);\n    }\n\n    private static boolean ipv6InCIDR(String ip, String cidrIp, int netId) {\n        byte[] ipBytes = NetUtil.createByteArrayFromIpAddressString(ip);\n        byte[] cidrIpBytes = NetUtil.createByteArrayFromIpAddressString(cidrIp);\n        // A domain name or an address of the other family is never in the range\n        if (ipBytes == null || cidrIpBytes == null || ipBytes.length != cidrIpBytes.length) {\n            return false;\n        }\n        BigInteger diff = new BigInteger(1, ipBytes).xor(new BigInteger(1, cidrIpBytes));\n        return diff.shiftRight(ipBytes.length * Byte.SIZE - netId).signum() == 0;\n    }\n"
}
~~~

**Result 22**

~~~
Edited /testbed/remoting/src/main/java/org/apache/rocketmq/remoting/common/RemotingHelper.java (1 replacement(s)).
~~~

#### 23. edit

~~~
{
 "path": "/testbed/remoting/src/main/java/org/apache/rocketmq/remoting/common/RemotingHelper.java",
 "old": "import io.netty.util.AttributeKey;\n",
 "new": "import io.netty.util.AttributeKey;\nimport io.netty.util.NetUtil;\n"
}
~~~

#### 24. edit

~~~
{
 "path": "/testbed/remoting/src/main/java/org/apache/rocketmq/remoting/common/RemotingHelper.java",
 "old": "import java.lang.reflect.Field;\n",
 "new": "import java.lang.reflect.Field;\nimport java.math.BigInteger;\n"
}
~~~

**Result 23**

~~~
Edited /testbed/remoting/src/main/java/org/apache/rocketmq/remoting/common/RemotingHelper.java (1 replacement(s)).
~~~

#### 25. edit

~~~
{
 "path": "/testbed/remoting/src/main/java/org/apache/rocketmq/remoting/netty/NettyRemotingClient.java",
 "old": "        return address.split(\":\");",
 "new": "        return RemotingHelper.splitHostAndPort(address);"
}
~~~

**Result 24**

~~~
Edited /testbed/remoting/src/main/java/org/apache/rocketmq/remoting/common/RemotingHelper.java (1 replacement(s)).
~~~

#### 26. edit

~~~
{
 "path": "/testbed/proxy/src/main/java/org/apache/rocketmq/proxy/service/channel/SimpleChannel.java",
 "old": "address.split(\":\");",
 "new": "RemotingHelper.splitHostAndPort(address);"
}
~~~

**Result 25**

~~~
Edited /testbed/remoting/src/main/java/org/apache/rocketmq/remoting/netty/NettyRemotingClient.java (1 replacement(s)).
~~~

**Result 26**

~~~
Edited /testbed/proxy/src/main/java/org/apache/rocketmq/proxy/service/channel/SimpleChannel.java (1 replacement(s)).
~~~

#### 27. edit

~~~
{
 "path": "/testbed/proxy/src/main/java/org/apache/rocketmq/proxy/service/channel/SimpleChannel.java",
 "old": "import org.apache.rocketmq.logging.org.slf4j.LoggerFactory;\n",
 "new": "import org.apache.rocketmq.logging.org.slf4j.LoggerFactory;\nimport org.apache.rocketmq.remoting.common.RemotingHelper;\n"
}
~~~

**Result 27**

~~~
Edited /testbed/proxy/src/main/java/org/apache/rocketmq/proxy/service/channel/SimpleChannel.java (1 replacement(s)).
~~~

#### 28. edit

~~~
{
 "path": "/testbed/broker/src/main/java/org/apache/rocketmq/broker/out/BrokerOuterAPI.java",
 "old": "            int index = domain.indexOf(\":\");",
 "new": "            int index = domain.lastIndexOf(\":\");"
}
~~~

**Result 28**

~~~
Edited /testbed/broker/src/main/java/org/apache/rocketmq/broker/out/BrokerOuterAPI.java (1 replacement(s)).
~~~

#### 29. edit

~~~
{
 "path": "/testbed/broker/src/main/java/org/apache/rocketmq/broker/out/BrokerOuterAPI.java",
 "old": "                addressList.add(address.getHostAddress() + portStr);",
 "new": "                addressList.add(NetworkUtil.normalizeHostAddress(address) + portStr);"
}
~~~

**Result 29**

~~~
Edited /testbed/broker/src/main/java/org/apache/rocketmq/broker/out/BrokerOuterAPI.java (1 replacement(s)).
~~~

#### 30. edit

~~~
{
 "path": "/testbed/controller/src/main/java/org/apache/rocketmq/controller/impl/JRaftController.java",
 "old": "        nettyServerConfig.setListenPort(Integer.parseInt(this.peerIdToAddr.get(serverId).split(\":\")[1]));",
 "new": "        nettyServerConfig.setListenPort(Integer.parseInt(RemotingHelper.splitHostAndPort(this.peerIdToAddr.get(serverId))[1]));"
}
~~~

**Result 30**

~~~
Edited /testbed/controller/src/main/java/org/apache/rocketmq/controller/impl/JRaftController.java (1 replacement(s)).
~~~

#### 31. edit

~~~
{
 "path": "/testbed/broker/src/test/java/org/apache/rocketmq/broker/BrokerOuterAPITest.java",
 "old": "    public void testLookupAddressByIpv6Domain() {",
 "new": "    public void testLookupAddressByIpv6Domain() throws Exception {"
}
~~~

**Result 31**

~~~
Edited /testbed/broker/src/test/java/org/apache/rocketmq/broker/BrokerOuterAPITest.java (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 32. bash

~~~
cd /testbed; grep -n "^import org.apache.rocketmq.\(common.u\|common.t\|common.s\|common.n\|filter\|logging\)" broker/src/main/java/org/apache/rocketmq/broker/out/BrokerOuterAPI.java; grep -n "^import org.apache.rocketmq" controller/src/main/java/org/apache/rocketmq/controller/impl/JRaftController.java
~~~

**Result 32**

~~~
exit code 0, 0.4s
58:import org.apache.rocketmq.common.namesrv.DefaultTopAddressing;
59:import org.apache.rocketmq.common.namesrv.TopAddressing;
60:import org.apache.rocketmq.common.sysflag.PullSysFlag;
61:import org.apache.rocketmq.common.topic.TopicValidator;
62:import org.apache.rocketmq.common.utils.ThreadUtils;
63:import org.apache.rocketmq.logging.org.slf4j.Logger;
64:import org.apache.rocketmq.logging.org.slf4j.LoggerFactory;
28:import org.apache.rocketmq.common.ControllerConfig;
29:import org.apache.rocketmq.common.constant.LoggerName;
30:import org.apache.rocketmq.controller.Controller;
31:import org.apache.rocketmq.controller.helper.BrokerLifecycleListener;
32:import org.apache.rocketmq.controller.impl.closure.ControllerClosure;
33:import org.apache.rocketmq.controller.impl.task.BrokerCloseChannelRequest;
34:import org.apache.rocketmq.controller.impl.task.CheckNotActiveBrokerRequest;
35:import org.apache.rocketmq.controller.impl.task.GetBrokerLiveInfoRequest;
36:import org.apache.rocketmq.controller.impl.task.GetSyncStateDataRequest;
37:import org.apache.rocketmq.controller.impl.task.RaftBrokerHeartBeatEventRequest;
38:import org.apache.rocketmq.remoting.ChannelEventListener;
39:import org.apache.rocketmq.remoting.CommandCustomHeader;
40:import org.apache.rocketmq.remoting.RemotingServer;
41:import org.apache.rocketmq.remoting.netty.NettyRemotingServer;
42:import org.apache.rocketmq.remoting.netty.NettyServerConfig;
43:import org.apache.rocketmq.remoting.protocol.RemotingCommand;
44:import org.apache.rocketmq.remoting.protocol.RemotingSerializable;
45:import org.apache.rocketmq.remoting.protocol.RequestCode;
46:import org.apache.rocketmq.remoting.protocol.ResponseCode;
47:import org.apache.rocketmq.remoting.protocol.body.SyncStateSet;
48:import org.apache.rocketmq.remoting.protocol.header.controller.AlterSyncStateSetRequestHeader;
49:import org.apache.rocketmq.remoting.protocol.header.controller.ElectMasterRequestHeader;
50:import org.apache.rocketmq.remoting.protocol.header.controller.GetMetaDataResponseHeader;
51:import org.apache.rocketmq.remoting.protocol.header.controller.GetReplicaInfoRequestHeader;
52:import org.apache.rocketmq.remoting.protocol.header.controller.admin.CleanControllerBrokerDataRequestHeader;
53:import org.apache.rocketmq.remoting.protocol.header.controller.register.ApplyBrokerIdRequestHeader;
54:import org.apache.rocketmq.remoting.protocol.header.controller.register.GetNextBrokerIdRequestHeader;
55:import org.apache.rocketmq.remoting.protocol.header.controller.register.RegisterBrokerToControllerRequestHeader;

~~~

#### 33. edit

~~~
{
 "path": "/testbed/broker/src/main/java/org/apache/rocketmq/broker/out/BrokerOuterAPI.java",
 "old": "import org.apache.rocketmq.common.utils.ThreadUtils;\n",
 "new": "import org.apache.rocketmq.common.utils.NetworkUtil;\nimport org.apache.rocketmq.common.utils.ThreadUtils;\n"
}
~~~

**Result 33**

~~~
Edited /testbed/broker/src/main/java/org/apache/rocketmq/broker/out/BrokerOuterAPI.java (1 replacement(s)).
~~~

#### 34. edit

~~~
{
 "path": "/testbed/controller/src/main/java/org/apache/rocketmq/controller/impl/JRaftController.java",
 "old": "import org.apache.rocketmq.remoting.netty.NettyRemotingServer;\n",
 "new": "import org.apache.rocketmq.remoting.common.RemotingHelper;\nimport org.apache.rocketmq.remoting.netty.NettyRemotingServer;\n"
}
~~~

**Result 34**

~~~
Edited /testbed/controller/src/main/java/org/apache/rocketmq/controller/impl/JRaftController.java (1 replacement(s)).
~~~

#### 35. bash

~~~
{
 "command": "cd /testbed; sed -i 's/tail -70/grep -v \"|-\" | tail -30/' /tmp/run.sh\nP=org.apache.rocketmq\nbash /tmp/run.sh remoting $P.remoting.common.RemotingHelperTest $P.remoting.RemotingServerTest $P.remoting.netty.NettyRemotingClientTest $P.remoting.ProxyProtocolTest $P.remoting.SubRemotingServerTest $P.remoting.TlsTest\nbash /tmp/run.sh proxy $P.proxy.service.channel.SimpleChannelTest $P.proxy.remoting.channel.RemotingChannelManagerTest $P.proxy.service.relay.ProxyChannelTest $P.proxy.remoting.activity.AbstractRemotingActivityTest\nbash /tmp/run.sh broker $P.broker.BrokerOuterAPITest\nbash /tmp/run.sh acl $P.acl.plain.PlainAccessValidatorTest $P.acl.plain.RemoteAddressStrategyTest\ngit diff -- '*/src/main/*'; git status --short",
 "timeout_s": 900
}
~~~

**Result 35**

~~~
exit code 0, 278.0s
	org.junit.runners.ParentRunner$1.schedule(ParentRunner.java:71)
	org.junit.runners.ParentRunner.runChildren(ParentRunner.java:288)
	org.junit.runners.ParentRunner.access$000(ParentRunner.java:58)
	org.junit.runners.ParentRunner$2.evaluate(ParentRunner.java:268)
	org.junit.runners.ParentRunner.run(ParentRunner.java:363)
	org.junit.runner.JUnitCore.run(JUnitCore.java:137)
	org.junit.runner.JUnitCore.run(JUnitCore.java:115)
	org.junit.runner.JUnitCore.runMain(JUnitCore.java:77)
	org.junit.runner.JUnitCore.main(JUnitCore.java:36)
...........
Time: 64.75
There was 1 failure:
1) testProxyProtocol(org.apache.rocketmq.remoting.ProxyProtocolTest)
org.apache.rocketmq.remoting.exception.RemotingSendRequestException: send request to <localhost/127.0.0.1:45539> failed
	at org.apache.rocketmq.remoting.netty.NettyRemotingAbstract.invokeSyncImpl(NettyRemotingAbstract.java:491)
	at org.apache.rocketmq.remoting.netty.NettyRemotingClient.invokeSync(NettyRemotingClient.java:550)
	at org.apache.rocketmq.remoting.ProxyProtocolTest.requestThenAssertResponse(ProxyProtocolTest.java:74)
	at org.apache.rocketmq.remoting.ProxyProtocolTest.testProxyProtocol(ProxyProtocolTest.java:70)
	at org.mockito.internal.runners.DefaultInternalRunner$1$1.evaluate(DefaultInternalRunner.java:55)
	at org.mockito.internal.runners.DefaultInternalRunner$1.run(DefaultInternalRunner.java:100)
	at org.mockito.internal.runners.DefaultInternalRunner.run(DefaultInternalRunner.java:107)
	at org.mockito.internal.runners.StrictRunner.run(StrictRunner.java:41)
	at org.mockito.junit.MockitoJUnitRunner.run(MockitoJUnitRunner.java:163)
Caused by: org.apache.rocketmq.remoting.exception.RemotingSendRequestException: send request to <localhost/127.0.0.1:45539> failed
	at org.apache.rocketmq.remoting.netty.ResponseFuture.executeInvokeCallback(ResponseFuture.java:70)
	at org.apache.rocketmq.remoting.netty.NettyRemotingAbstract.lambda$executeInvokeCallback$2(NettyRemotingAbstract.java:402)

FAILURES!!!
Tests run: 37,  Failures: 1

JUnit version 4.12

................
Time: 13.435

OK (17 tests)

JUnit version 4.12

...08:15:03.526 [brokerOutApi_thread_3] ERROR RocketmqBroker - Failed to register current broker to name server. TargetHost=127.0.0.3
org.apache.rocketmq.remoting.exception.RemotingTimeoutException: null
....
Time: 16.145

OK (7 tests)

java.nio.file.NoSuchFileException: /tmp/4ad45381_e7c8_4e96_a790_462d498751ba/conf/plain_acl.yml
	at org.apache.rocketmq.acl.plain.PlainPermissionManager.assureAclConfigFilesExist(PlainPermissionManager.java:198)
	at org.apache.rocketmq.acl.plain.PlainPermissionManager.load(PlainPermissionManager.java:122)
	at org.apache.rocketmq.acl.plain.PlainPermissionManager$1.onFileNumChanged(PlainPermissionManager.java:560)
	at org.apache.rocketmq.srvutil.AclFileWatchService.run(AclFileWatchService.java:121)
.08:16:41.662 [main] ERROR RocketmqRemoting - Failed field [clientID] decoding
org.apache.rocketmq.remoting.exception.RemotingCommandException: the custom field <clientID> is null
	at org.apache.rocketmq.remoting.protocol.RemotingCommand.decodeCommandCustomHeaderDirectly(RemotingCommand.java:307)
	at org.apache.rocketmq.remoting.protocol.RemotingCommand.decodeCommandCustomHeader(RemotingCommand.java:272)
	at org.apache.rocketmq.remoting.protocol.RemotingCommand.decodeCommandCustomHeader(RemotingCommand.java:264)
	at org.apache.rocketmq.acl.plain.PlainAccessResource.parse(PlainAccessResource.java:160)
	at org.apache.rocketmq.acl.plain.PlainAccessValidator.parse(PlainAccessValidator.java:40)
	at org.apache.rocketmq.acl.plain.PlainAccessValidatorTest.validateUnRegisterClientTest(PlainAccessValidatorTest.java:362)
.08:16:41.680 [AclFileWatchService] ERROR RocketmqCommon - Error in creating /tmp/c1e58702_82a5_4647_adea_1e6f003ffa38/conf/plain_acl.yml
java.nio.file.NoSuchFileException: /tmp/c1e58702_82a5_4647_adea_1e6f003ffa38/conf/plain_acl.yml
	at org.apache.rocketmq.acl.plain.PlainPermissionManager.assureAclConfigFilesExist(PlainPermissionManager.java:198)
	at org.apache.rocketmq.acl.plain.PlainPermissionManager.load(PlainPermissionManager.java:122)
	at org.apache.rocketmq.acl.plain.PlainPermissionManager$1.onFileNumChanged(PlainPermissionManager.java:560)
	at org.apache.rocketmq.srvutil.AclFileWatchService.run(AclFileWatchService.java:121)
08:16:41.682 [AclFileWatchService] ERROR RocketmqCommon - Error in creating /tmp/c1e58702_82a5_4647_adea_1e6f003ffa38/conf/plain_acl.yml
java.nio.file.NoSuchFileException: /tmp/c1e58702_82a5_4647_adea_1e6f003ffa38/conf/plain_acl.yml
	at org.apache.rocketmq.acl.plain.PlainPermissionManager.assureAclConfigFilesExist(PlainPermissionManager.java:198)
	at org.apache.rocketmq.acl.plain.PlainPermissionManager.load(PlainPermissionManager.java:122)
	at org.apache.rocketmq.acl.plain.PlainPermissionManager$1.onFileNumChanged(PlainPermissionManager.java:560)
	at org.apache.rocketmq.srvutil.AclFileWatchService.run(AclFileWatchService.java:121)
.............
Time: 74.824

OK (46 tests)

diff --git a/broker/src/main/java/org/apache/rocketmq/broker/out/BrokerOuterAPI.java b/broker/src/main/java/org/apache/rocketmq/broker/out/BrokerOuterAPI.java
index 01745a2b7..46c36ee8e 100644
--- a/broker/src/main/java/org/apache/rocketmq/broker/out/BrokerOuterAPI.java
+++ b/broker/src/main/java/org/apache/rocketmq/broker/out/BrokerOuterAPI.java
@@ -59,6 +59,7 @@ import org.apache.rocketmq.common.namesrv.DefaultTopAddressing;
 import org.apache.rocketmq.common.namesrv.TopAddressing;
 import org.apache.rocketmq.common.sysflag.PullSysFlag;
 import org.apache.rocketmq.common.topic.TopicValidator;
+import org.apache.rocketmq.common.utils.NetworkUtil;
 import org.apache.rocketmq.common.utils.ThreadUtils;
 import org.apache.rocketmq.logging.org.slf4j.Logger;
 import org.apache.rocketmq.logging.org.slf4j.LoggerFactory;
@@ -199,12 +200,12 @@ public class BrokerOuterAPI {
         List<String> addressList = new ArrayList<>();
         try {
             java.security.Security.setProperty("networkaddress.cache.ttl", "10");
-            int index = domain.indexOf(":");
+            int index = domain.lastIndexOf(":");
             String portStr = domain.substring(index);
             String domainStr = domain.substring(0, index);
             InetAddress[] addresses = InetAddress.getAllByName(domainStr);
             for (InetAddress address : addresses) {
-                addressList.add(address.getHostAddress() + portStr);
+                addressList.add(NetworkUtil.normalizeHostAddress(address) + portStr);
             }
             LOGGER.info("dns lookup address by domain success, domain={}, result={}", domain, addressList);
         } catch (Exception e) {
diff --git a/controller/src/main/java/org/apache/rocketmq/controller/impl/JRaftController.java b/controller/src/main/java/org/apache/rocketmq/controller/impl/JRaftController.java
index e40a63494..e6e615134 100644
--- a/controller/src/main/java/org/apache/rocketmq/controller/impl/JRaftController.java
+++ b/controller/src/main/java/org/apache/rocketmq/controller/impl/JRaftController.java
@@ -38,6 +38,7 @@ import org.apache.rocketmq.controller.impl.task.RaftBrokerHeartBeatEventRequest;
 import org.apache.rocketmq.remoting.ChannelEventListener;
 import org.apache.rocketmq.remoting.CommandCustomHeader;
 import org.apache.rocketmq.remoting.RemotingServer;
+import org.apache.rocketmq.remoting.common.RemotingHelper;
 import org.apache.rocketmq.remoting.netty.NettyRemotingServer;
 import org.apache.rocketmq.remoting.netty.NettyServerConfig;
 import org.apache.rocketmq.remoting.protocol.RemotingCommand;
@@ -108,7 +109,7 @@ public class JRaftController implements Controller {
         initPeerIdMap();

         NettyServerConfig nettyServerConfig = new NettyServerConfig();
-        nettyServerConfig.setListenPort(Integer.parseInt(this.peerIdToAddr.get(serverId).split(":")[1]));
+        nettyServerConfig.setListenPort(Integer.parseInt(RemotingHelper.splitHostAndPort(this.peerIdToAddr.get(serverId))[1]));
         remotingServer = new NettyRemotingServer(nettyServerConfig, channelEventListener);
     }

diff --git a/proxy/src/main/java/org/apache/rocketmq/proxy/service/channel/SimpleChannel.java b/proxy/src/main/java/org/apache/rocketmq/proxy/service/channel/SimpleChannel.java
index 65c1fd406..689f6cec7 100644
--- a/proxy/src/main/java/org/apache/rocketmq/proxy/service/channel/SimpleChannel.java
+++ b/proxy/src/main/java/org/apache/rocketmq/proxy/service/channel/SimpleChannel.java
@@ -34,6 +34,7 @@ import java.net.SocketAddress;
 import org.apache.rocketmq.common.constant.LoggerName;
 import org.apache.rocketmq.logging.org.slf4j.Logger;
 import org.apache.rocketmq.logging.org.slf4j.LoggerFactory;
+import org.apache.rocketmq.remoting.common.RemotingHelper;

 /**
  * SimpleChannel is used to handle writeAndFlush situation in processor
@@ -88,7 +89,7 @@ public class SimpleChannel extends AbstractChannel {
             return null;
         }

-        String[] segments = address.split(":");
+        String[] segments = RemotingHelper.splitHostAndPort(address);
         if (2 == segments.length) {
             return new InetSocketAddress(segments[0], Integer.parseInt(segments[1]));
         }
diff --git a/remoting/src/main/java/org/apache/rocketmq/remoting/common/RemotingHelper.java b/remoting/src/main/java/org/apache/rocketmq/remoting/common/RemotingHelper.java
index 363b22eac..b56aa358e 100644
--- a/remoting/src/main/java/org/apache/rocketmq/remoting/common/RemotingHelper.java
+++ b/remoting/src/main/java/org/apache/rocketmq/remoting/common/RemotingHelper.java
@@ -21,6 +21,7 @@ import io.netty.channel.ChannelFuture;
 import io.netty.channel.ChannelFutureListener;
 import io.netty.util.Attribute;
 import io.netty.util.AttributeKey;
+import io.netty.util.NetUtil;
 import org.apache.commons.lang3.StringUtils;
 import org.apache.rocketmq.common.constant.LoggerName;
 import org.apache.rocketmq.common.utils.NetworkUtil;
@@ -38,6 +39,7 @@ import org.apache.rocketmq.remoting.protocol.ResponseCode;

 import java.io.IOException;
 import java.lang.reflect.Field;
+import java.math.BigInteger;
 import java.net.InetSocketAddress;
 import java.net.SocketAddress;
 import java.nio.ByteBuffer;
@@ -248,12 +250,25 @@ public class RemotingHelper {
             return "";
         }

-        String[] addressSplits = address.split(":");
-        if (addressSplits.length < 1) {
-            return "";
-        }
+        return splitHostAndPort(address)[0];
+    }

-        return addressSplits[0];
+    /**
+     * Split an address into host and port without resolving the host. The port is whatever follows the last colon, so
+     * IPv6 addresses are supported both with brackets ("[::1]:9876") and without ("0:0:0:0:0:0:0:1:9876"). The brackets
+     * are not part of the returned host.
+     *
+     * @param address address in the form of host:port
+     * @return {host, port}, or {host} if the address has no port
+     */
+    public static String[] splitHostAndPort(String address) {
+        int split = address.endsWith("]") ? -1 : address.lastIndexOf(":");
+        String host = split < 0 ? address : address.substring(0, split);
+        String port = split < 0 ? "" : address.substring(split + 1);
+        if (host.startsWith("[") && host.endsWith("]")) {
+            host = host.substring(1, host.length() - 1);
+        }
+        return port.isEmpty() ? new String[] {host} : new String[] {host, port};
     }

     public static String parseSocketAddressAddr(SocketAddress socketAddress) {
@@ -282,15 +297,30 @@ public class RemotingHelper {
     }

     public static boolean ipInCIDR(String ip, String cidr) {
-        int ipAddr = ipToInt(ip);
         String[] cidrArr = cidr.split("/");
         int netId = Integer.parseInt(cidrArr[1]);
+        if (ip.contains(":") || cidrArr[0].contains(":")) {
+            return ipv6InCIDR(ip, cidrArr[0], netId);
+        }
+
+        int ipAddr = ipToInt(ip);
         int mask = 0xFFFFFFFF << (32 - netId);
         int cidrIpAddr = ipToInt(cidrArr[0]);

         return (ipAddr & mask) == (cidrIpAddr & mask);
     }

+    private static boolean ipv6InCIDR(String ip, String cidrIp, int netId) {
+        byte[] ipBytes = NetUtil.createByteArrayFromIpAddressString(ip);
+        byte[] cidrIpBytes = NetUtil.createByteArrayFromIpAddressString(cidrIp);
+        // A domain name or an address of the other family is never in the range
+        if (ipBytes == null || cidrIpBytes == null || ipBytes.length != cidrIpBytes.length) {
+            return false;
+        }
+        BigInteger diff = new BigInteger(1, ipBytes).xor(new BigInteger(1, cidrIpBytes));
+        return diff.shiftRight(ipBytes.length * Byte.SIZE - netId).signum() == 0;
+    }
+
     public static SocketChannel connect(SocketAddress remote) {
         return connect(remote, 1000 * 5);
     }
diff --git a/remoting/src/main/java/org/apache/rocketmq/remoting/netty/NettyRemotingClient.java b/remoting/src/main/java/org/apache/rocketmq/remoting/netty/NettyRemotingClient.java
index 9f1519130..4a013a116 100644
--- a/remoting/src/main/java/org/apache/rocketmq/remoting/netty/NettyRemotingClient.java
+++ b/remoting/src/main/java/org/apache/rocketmq/remoting/netty/NettyRemotingClient.java
@@ -353,7 +353,7 @@ public class NettyRemotingClient extends NettyRemotingAbstract implements Remoti

     // Do not use RemotingUtil, it will directly resolve the domain
     private String[] getHostAndPort(String address) {
-        return address.split(":");
+        return RemotingHelper.splitHostAndPort(address);
     }

     @Override
 M broker/src/main/java/org/apache/rocketmq/broker/out/BrokerOuterAPI.java
 M broker/src/test/java/org/apache/rocketmq/broker/BrokerOuterAPITest.java
 M controller/src/main/java/org/apache/rocketmq/controller/impl/JRaftController.java
 M pom.xml
 M proxy/src/main/java/org/apache/rocketmq/proxy/service/channel/SimpleChannel.java
 M remoting/src/main/java/org/apache/rocketmq/remoting/common/RemotingHelper.java
 M remoting/src/main/java/org/apache/rocketmq/remoting/netty/NettyRemotingClient.java
 M remoting/src/test/java/org/apache/rocketmq/remoting/RemotingServerTest.java
?? proxy/src/test/java/org/apache/rocketmq/proxy/service/channel/
?? remoting/src/test/java/org/apache/rocketmq/remoting/common/

~~~

**Assistant**

~~~
`ProxyProtocolTest` failed under my hand-built classpath. I'll check it on the original code, and run the real Maven build (checkstyle included).
~~~

#### 36. bash

~~~
{
 "command": "cd /testbed/remoting; T=org.apache.rocketmq.remoting.ProxyProtocolTest\nC=\"$(sed 's#\\(^\\|:\\)\\([a-z]*/target\\)#\\1/testbed/\\2#g' /tmp/cp)\"\necho \"== baseline classes (target/classes, unpatched)\"; java -cp \"target/test-classes:$C\" org.junit.runner.JUnitCore $T 2>&1 | grep -v \"|-\" | grep \"OK\\|Fail\\|Exception\\|Error\" | head\ncd ..; nohup mvn -o -pl remoting,broker,proxy,controller -am -DfailIfNoTests=false -Dtest='RemotingHelperTest,RemotingServerTest,ProxyProtocolTest,NettyRemotingClientTest,SimpleChannelTest,BrokerOuterAPITest,DLedgerControllerTest' test > /tmp/mvn.log 2>&1 &\nsleep 5; echo started",
 "timeout_s": 120
}
~~~

#### 37. bash

~~~
{
 "command": "for i in $(seq 1 110); do grep -q \"BUILD\\|Total time\" /tmp/mvn.log && break; sleep 10; done; grep -n \"Tests run\\|BUILD\\|ERROR\\] \\|WARN.*checkstyle\\|SUCCESS\\|FAIL\\|Total time\" /tmp/mvn.log | tail -40",
 "timeout_s": 1200
}
~~~

**Result 36**

~~~
exit code 0, 15.9s
== baseline classes (target/classes, unpatched)
org.apache.rocketmq.remoting.exception.RemotingSendRequestException: send request to <localhost/127.0.0.1:42315> failed
Caused by: org.apache.rocketmq.remoting.exception.RemotingSendRequestException: send request to <localhost/127.0.0.1:42315> failed
Tests run: 1,  Failures: 1
started

~~~

**Result 37**

~~~
exit code 0, 861.6s
176:Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 10.834 sec - in org.apache.rocketmq.remoting.ProxyProtocolTest
178:Tests run: 5, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 18.398 sec - in org.apache.rocketmq.remoting.RemotingServerTest
232:Tests run: 13, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 2.182 sec - in org.apache.rocketmq.remoting.netty.NettyRemotingClientTest
234:Tests run: 4, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.006 sec - in org.apache.rocketmq.remoting.common.RemotingHelperTest
238:Tests run: 23, Failures: 0, Errors: 0, Skipped: 0
650:Tests run: 7, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 9.941 sec - in org.apache.rocketmq.broker.BrokerOuterAPITest
654:Tests run: 7, Failures: 0, Errors: 0, Skipped: 0
1678:Tests run: 5, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 109.997 sec - in org.apache.rocketmq.controller.impl.DLedgerControllerTest
1682:Tests run: 5, Failures: 0, Errors: 0, Skipped: 0
1767:Tests run: 3, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 3.302 sec - in org.apache.rocketmq.proxy.service.channel.SimpleChannelTest
1771:Tests run: 3, Failures: 0, Errors: 0, Skipped: 0
1780:[INFO] Apache RocketMQ 5.1.5-SNAPSHOT ..................... SUCCESS [ 32.124 s]
1781:[INFO] rocketmq-common 5.1.5-SNAPSHOT ..................... SUCCESS [01:52 min]
1782:[INFO] rocketmq-remoting 5.1.5-SNAPSHOT ................... SUCCESS [02:19 min]
1783:[INFO] rocketmq-client 5.1.5-SNAPSHOT ..................... SUCCESS [01:09 min]
1784:[INFO] rocketmq-store 5.1.5-SNAPSHOT ...................... SUCCESS [01:36 min]
1785:[INFO] rocketmq-tiered-store 5.1.5-SNAPSHOT ............... SUCCESS [ 23.552 s]
1786:[INFO] rocketmq-srvutil 5.1.5-SNAPSHOT .................... SUCCESS [  7.392 s]
1787:[INFO] rocketmq-filter 5.1.5-SNAPSHOT ..................... SUCCESS [ 12.855 s]
1788:[INFO] rocketmq-acl 5.1.5-SNAPSHOT ........................ SUCCESS [ 12.252 s]
1789:[INFO] rocketmq-broker 5.1.5-SNAPSHOT ..................... SUCCESS [ 55.430 s]
1790:[INFO] rocketmq-controller 5.1.5-SNAPSHOT ................. SUCCESS [02:16 min]
1791:[INFO] rocketmq-proxy 5.1.5-SNAPSHOT ...................... SUCCESS [02:28 min]
1793:[INFO] BUILD SUCCESS
1795:[INFO] Total time:  14:09 min

~~~

**Assistant**

~~~
`NettyRemotingClient` can now connect to IPv6 addresses. The Maven build passes for the remoting, broker, controller and proxy modules. I ran the tests related to this change there, not the full suites.

**Cause:** `getHostAndPort` split the address on every `:`, so `[::1]:9876` gave host `[` and an empty port. The connection then failed with `RemotingConnectException`.

**Fix:** I added `RemotingHelper.splitHostAndPort`, which splits at the last colon and removes IPv6 brackets. It accepts both `[::1]:9876` and the unbracketed form Java 8 prints. IPv4 and hostname addresses behave as before.

**Same problem fixed elsewhere:**
- **SOCKS proxy rules:** `ipInCIDR` threw an exception on any IPv6 address, so having proxy rules configured would still have blocked connections. It now matches IPv6 ranges, and an IPv4 address never matches an IPv6 range or the reverse.
- **`parseHostFromAddress`:** this is used for ACL whitelists on gRPC requests and for the broker's HA handshake check. It now returns the plain IPv6 address.
- **`SimpleChannel` in the proxy:** IPv6 client addresses used to come back as `null`.
- **`BrokerOuterAPI.dnsLookupAddressByDomain`:** it now accepts IPv6 input and returns bracketed IPv6 addresses.
- **`JRaftController`:** it now reads the port correctly from an IPv6 RPC address. This is the one change without a test of its own.

**Tests:** I added tests that connect to a live server over `::1`, with and without proxy rules, plus tests for the other fixes except `JRaftController`. The connection tests failed with the issue's exception before the fix. They are skipped on machines without IPv6.

**Not changed:** the proxy still labels every endpoint it advertises to gRPC clients as IPv4, and `metricCollectorAddress` still expects an IPv4 address or hostname. Supporting IPv6 there is a separate feature from this connection bug.
~~~

Session completed.
