# apache__dubbo-8126

Local evaluation result: resolved.

Submitted patch SHA-256: `388e7555f6323a290ad990f5880ab6870193eb8467ef5914a218ae98613ca871`

## Submitted run

Claude Code 2.1.355 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
cd /testbed; git log --oneline | head -3; git status --short; F=$(find . -name 'Connection*.java' -path '*remoting/api*'); echo "$F"; cat $(echo "$F" | grep -v Test); grep -rln "remoting.api.Connection\b\|onConnected(\|ConnectionHandler" --include=*.java .
~~~

#### 2. bash

~~~
cd /testbed; find . -path '*src/test*' -path '*remoting/api*'; find . -path '*src/test*' -path '*remoting/api*' -name '*Connection*' | xargs cat; git log --oneline -8 -- '*remoting/api/Connection.java'
~~~

**Result 1**

~~~
exit code 0, 0.9s
a39fffebe Optimize Service related issues (#8122)
44f2f6b0d [3.0] Add tests for reference tag attribute (#8113)
84803247e Fix some compatiable issues (#8112)
./dubbo-remoting/dubbo-remoting-api/src/main/java/org/apache/dubbo/remoting/api/ConnectionHandler.java
./dubbo-remoting/dubbo-remoting-api/src/main/java/org/apache/dubbo/remoting/api/ConnectionManager.java
./dubbo-remoting/dubbo-remoting-api/src/main/java/org/apache/dubbo/remoting/api/Connection.java
./dubbo-remoting/dubbo-remoting-api/src/test/java/org/apache/dubbo/remoting/api/ConnectionTest.java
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
package org.apache.dubbo.remoting.api;

import org.apache.dubbo.common.logger.Logger;
import org.apache.dubbo.common.logger.LoggerFactory;

import io.netty.channel.Channel;
import io.netty.channel.ChannelHandler;
import io.netty.channel.ChannelHandlerContext;
import io.netty.channel.ChannelInboundHandlerAdapter;
import io.netty.channel.EventLoop;
import io.netty.util.Attribute;
import io.netty.util.AttributeKey;

import java.util.concurrent.TimeUnit;

@ChannelHandler.Sharable
public class ConnectionHandler extends ChannelInboundHandlerAdapter {
    private static final Logger log = LoggerFactory.getLogger(ConnectionHandler.class);
    private static final AttributeKey<Boolean> GO_AWAY_KEY = AttributeKey.valueOf("dubbo_channel_goaway");
    private final Connection connection;

    public ConnectionHandler(Connection connection) {
        this.connection = connection;
    }

    public void onGoAway(Channel channel) {
        final Attribute<Boolean> attr = channel.attr(GO_AWAY_KEY);
        if (Boolean.TRUE.equals(attr.get())) {
            return;
        }

        attr.set(true);
        if (connection != null) {
            connection.onGoaway(channel);
        }
        if (log.isInfoEnabled()) {
            log.info(String.format("Channel %s go away ,schedule reconnect", channel));
        }
        reconnect(channel);
    }

    @Override
    public void channelActive(ChannelHandlerContext ctx) {
        ctx.fireChannelActive();
        if (!connection.isClosed()) {
            connection.onConnected(ctx.channel());
        } else {
            ctx.close();
        }
    }


    @Override
    public void exceptionCaught(ChannelHandlerContext ctx, Throwable cause) throws Exception {
        log.warn(String.format("Channel error:%s", ctx.channel()), cause);
        ctx.close();
    }

    @Override
    public void channelInactive(ChannelHandlerContext ctx) throws Exception {
        super.channelInactive(ctx);
        final Attribute<Boolean> goawayAttr = ctx.channel().attr(GO_AWAY_KEY);
        if (!Boolean.TRUE.equals(goawayAttr.get())) {
            reconnect(ctx.channel());
        }
    }

    private void reconnect(Channel channel) {
        if (log.isInfoEnabled()) {
            log.info(String.format("Connection %s is reconnecting, attempt=%d", connection, 1));
        }
        final EventLoop eventLoop = channel.eventLoop();
        eventLoop.schedule(connection::connect, 1, TimeUnit.SECONDS);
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
package org.apache.dubbo.remoting.api;

import org.apache.dubbo.common.URL;
import org.apache.dubbo.common.extension.SPI;
import org.apache.dubbo.remoting.RemotingException;

import java.util.function.Consumer;

@SPI
public interface ConnectionManager {

    Connection connect(URL url) throws RemotingException;

    void forEachConnection(Consumer<Connection> connectionConsumer);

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
package org.apache.dubbo.remoting.api;

import org.apache.dubbo.common.URL;
import org.apache.dubbo.common.extension.ExtensionLoader;
import org.apache.dubbo.common.logger.Logger;
import org.apache.dubbo.common.logger.LoggerFactory;
import org.apache.dubbo.common.utils.ExecutorUtil;
import org.apache.dubbo.common.utils.NetUtils;
import org.apache.dubbo.remoting.Constants;
import org.apache.dubbo.remoting.RemotingException;

import io.netty.bootstrap.Bootstrap;
import io.netty.buffer.PooledByteBufAllocator;
import io.netty.channel.Channel;
import io.netty.channel.ChannelFuture;
import io.netty.channel.ChannelFutureListener;
import io.netty.channel.ChannelInitializer;
import io.netty.channel.ChannelOption;
import io.netty.channel.ChannelPipeline;
import io.netty.channel.EventLoop;
import io.netty.channel.socket.SocketChannel;
import io.netty.util.AbstractReferenceCounted;
import io.netty.util.AttributeKey;
import io.netty.util.ReferenceCountUtil;
import io.netty.util.ReferenceCounted;
import io.netty.util.concurrent.DefaultPromise;
import io.netty.util.concurrent.GlobalEventExecutor;
import io.netty.util.concurrent.Promise;

import java.net.InetSocketAddress;
import java.util.concurrent.TimeUnit;
import java.util.concurrent.atomic.AtomicBoolean;
import java.util.concurrent.atomic.AtomicReference;

import static org.apache.dubbo.common.constants.CommonConstants.DEFAULT_CLIENT_THREADPOOL;
import static org.apache.dubbo.common.constants.CommonConstants.THREADPOOL_KEY;
import static org.apache.dubbo.remoting.api.NettyEventLoopFactory.socketChannelClass;

public class Connection extends AbstractReferenceCounted implements ReferenceCounted {

    public static final AttributeKey<Connection> CONNECTION = AttributeKey.valueOf("connection");
    private static final Logger logger = LoggerFactory.getLogger(Connection.class);
    private final URL url;
    private final int connectTimeout;
    private final WireProtocol protocol;
    private final Promise<Void> closeFuture;
    private final InetSocketAddress remote;
    private final AtomicBoolean closed = new AtomicBoolean(false);
    private final AtomicReference<Channel> channel = new AtomicReference<>();
    private final ChannelFuture initPromise;
    private final Bootstrap bootstrap;
    private final ConnectionListener connectionListener = new ConnectionListener();

    public Connection(URL url) {
        url = ExecutorUtil.setThreadName(url, "DubboClientHandler");
        url = url.addParameterIfAbsent(THREADPOOL_KEY, DEFAULT_CLIENT_THREADPOOL);
        this.url = url;
        this.protocol = ExtensionLoader.getExtensionLoader(WireProtocol.class).getExtension(url.getProtocol());
        this.connectTimeout = Math.max(3000, url.getPositiveParameter(Constants.CONNECT_TIMEOUT_KEY, Constants.DEFAULT_CONNECT_TIMEOUT));
        this.closeFuture = new DefaultPromise<>(GlobalEventExecutor.INSTANCE);
        this.remote = getConnectAddress();
        this.bootstrap = create();
        this.initPromise = connect();
    }

    public static Connection getConnectionFromChannel(Channel channel) {
        return channel.attr(CONNECTION).get();
    }

    public Promise<Void> getCloseFuture() {
        return closeFuture;
    }

    private Bootstrap create() {
        final Bootstrap bootstrap = new Bootstrap();
        bootstrap.group(NettyEventLoopFactory.NIO_EVENT_LOOP_GROUP)
                .option(ChannelOption.SO_KEEPALIVE, true)
                .option(ChannelOption.TCP_NODELAY, true)
                .option(ChannelOption.ALLOCATOR, PooledByteBufAllocator.DEFAULT)
                .remoteAddress(getConnectAddress())
                .channel(socketChannelClass());

        final ConnectionHandler connectionHandler = new ConnectionHandler(this);
        bootstrap.option(ChannelOption.CONNECT_TIMEOUT_MILLIS, connectTimeout);
        bootstrap.handler(new ChannelInitializer<SocketChannel>() {

            @Override
            protected void initChannel(SocketChannel ch) {
                ch.attr(CONNECTION).set(Connection.this);
                // TODO support SSL
                final ChannelPipeline p = ch.pipeline();//.addLast("logging",new LoggingHandler(LogLevel.INFO))//for debug
                // TODO support IDLE
//                int heartbeatInterval = UrlUtils.getHeartbeat(getUrl());
//                p.addLast("client-idle-handler", new IdleStateHandler(heartbeatInterval, 0, 0, MILLISECONDS));
                p.addLast(connectionHandler);
                // TODO support ssl
                protocol.configClientPipeline(p, null);
                // TODO support Socks5
            }
        });
        return bootstrap;
    }

    public ChannelFuture connect() {
        if (isClosed()) {
            if (logger.isInfoEnabled()) {
                logger.info(String.format("%s aborted to reconnect cause connection closed. ", Connection.this));
            }
            return null;
        }

        final ChannelFuture promise = bootstrap.connect();
        promise.addListener(this.connectionListener);
        return promise;
    }

    public Channel getChannel() {
        return channel.get();
    }

    @Override
    public String toString() {
        return super.toString() + " (Ref=" + ReferenceCountUtil.refCnt(this) + ",local=" + (getChannel() == null ? null : getChannel().localAddress()) + ",remote=" + getRemote();
    }

    public void onGoaway(Channel channel) {
        if (this.channel.compareAndSet(channel, null)) {
            if (logger.isInfoEnabled()) {
                logger.info(String.format("%s goaway", this));
            }
        }
    }

    public void onConnected(Channel channel) {
        this.channel.set(channel);
        channel.attr(CONNECTION).set(this);
        if (logger.isInfoEnabled()) {
            logger.info(String.format("%s connected ", this));
        }
    }

    public void connectSync() {
        this.initPromise.awaitUninterruptibly(this.connectTimeout);
    }

    public boolean isAvailable() {
        final Channel channel = getChannel();
        return channel != null && channel.isActive();
    }

    public boolean isClosed() {
        return closed.get();
    }

    //TODO replace channelFuture with intermediate future
    public ChannelFuture write(Object request) throws RemotingException {
        if (!isAvailable()) {
            throw new RemotingException(null, null, "Failed to send request " + request + ", cause: The channel to " + remote + " is closed!");
        }
        return getChannel().writeAndFlush(request);
    }

    public InetSocketAddress getRemote() {
        return remote;
    }

    @Override
    protected void deallocate() {
        if (closed.compareAndSet(false, true)) {
            close();
        }
        closeFuture.setSuccess(null);
    }

    public void close() {
        if (logger.isInfoEnabled()) {
            logger.info(String.format("Connection:%s freed ", this));
        }
        final Channel current = this.channel.get();
        if (current != null) {
            current.close();
        }
        this.channel.set(null);
    }

    @Override
    public ReferenceCounted touch(Object hint) {
        return this;
    }

    private InetSocketAddress getConnectAddress() {
        return new InetSocketAddress(NetUtils.filterLocalHost(getUrl().getHost()), getUrl().getPort());
    }

    /**
     * get url.
     *
     * @return url
     */
    public URL getUrl() {
        return url;
    }

    class ConnectionListener implements ChannelFutureListener {

        @Override
        public void operationComplete(ChannelFuture future) {
            if (future.isSuccess()) {
                return;
            }
            final Connection conn = Connection.this;
            if (conn.isClosed() || conn.refCnt() == 0) {
                if (logger.isInfoEnabled()) {
                    logger.info(String.format("%s aborted to reconnect. %s", conn, future.cause().getMessage()));
                }
                return;
            }
            if (logger.isInfoEnabled()) {
                logger.info(String.format("%s is reconnecting, attempt=%d cause=%s", conn, 0, future.cause().getMessage()));
            }
            final EventLoop loop = future.channel().eventLoop();
            loop.schedule((Runnable) conn::connect, 1L, TimeUnit.SECONDS);
        }
    }
}

./dubbo-remoting/dubbo-remoting-api/src/main/java/org/apache/dubbo/remoting/api/ConnectionHandler.java
./dubbo-remoting/dubbo-remoting-api/src/main/java/org/apache/dubbo/remoting/api/Connection.java
./dubbo-remoting/dubbo-remoting-api/src/main/java/org/apache/dubbo/remoting/exchange/support/DefaultFuture2.java
./dubbo-rpc/dubbo-rpc-triple/src/main/java/org/apache/dubbo/rpc/protocol/tri/TripleClientHandler.java
./dubbo-rpc/dubbo-rpc-triple/src/main/java/org/apache/dubbo/rpc/protocol/tri/TripleServerConnectionHandler.java
./dubbo-rpc/dubbo-rpc-triple/src/main/java/org/apache/dubbo/rpc/protocol/tri/TripleHttp2Protocol.java
./dubbo-rpc/dubbo-rpc-triple/src/main/java/org/apache/dubbo/rpc/protocol/tri/AbstractClientStream.java
./dubbo-rpc/dubbo-rpc-triple/src/main/java/org/apache/dubbo/rpc/protocol/tri/TripleInvoker.java

~~~

**Result 2**

~~~
exit code 0, 0.5s
./dubbo-remoting/dubbo-remoting-api/src/test/java/org/apache/dubbo/remoting/api
./dubbo-remoting/dubbo-remoting-api/src/test/java/org/apache/dubbo/remoting/api/NettyServerTest.java
./dubbo-remoting/dubbo-remoting-api/src/test/java/org/apache/dubbo/remoting/api/ConnectionTest.java
./dubbo-remoting/dubbo-remoting-api/src/test/java/org/apache/dubbo/remoting/api/EmptyProtocol.java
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
package org.apache.dubbo.remoting.api;

import org.apache.dubbo.common.URL;

import org.junit.jupiter.api.Assertions;
import org.junit.jupiter.api.Test;

import java.util.concurrent.CountDownLatch;

class ConnectionTest {

    @Test
    public void testRefCnt0() throws InterruptedException {
        Connection connection = new Connection(URL.valueOf("empty://127.0.0.1:8080?foo=bar"));
        CountDownLatch latch = new CountDownLatch(1);
        connection.getCloseFuture().addListener(future -> latch.countDown());
        connection.release();
        latch.await();
        Assertions.assertEquals(0, latch.getCount());
    }

    @Test
    public void testRefCnt1() throws InterruptedException {
        Connection connection = new Connection(URL.valueOf("empty://127.0.0.1:8080?foo=bar"));
        CountDownLatch latch = new CountDownLatch(1);
        connection.retain();
        connection.getCloseFuture().addListener(future -> latch.countDown());
        connection.release();
        Assertions.assertEquals(1, latch.getCount());
    }

    @Test
    public void testRefCnt2() throws InterruptedException {
        Connection connection = new Connection(URL.valueOf("empty://127.0.0.1:8080?foo=bar"));
        CountDownLatch latch = new CountDownLatch(1);
        connection.retain();
        connection.getCloseFuture().addListener(future -> latch.countDown());
        connection.release(2);
        latch.await();
        Assertions.assertEquals(0, latch.getCount());
    }
}
78ffad2cd  [WIP] Stream base3.0 (#7423)
303a5aff4 Fix mem leak caused by duplicate reconnect task (#7537)
31563eafb Simplify connection reconnect (#7526)
346cd716d Fix codestyle (#7307)
2c51f683a Fix first connect failed (#7306)
445cc8264 Support triple echo and fix conn bug (#7292)
c132438c0 Add :authority and :scheme to triple headers (#7156)
cdac24856 Fix codestyle and license (#7137)

~~~

#### 3. bash

~~~
cd /testbed; grep -rn "connectSync\|new Connection(\|initPromise\|ConnectionManager\b" --include=*.java . | grep -v "^.*import "; tail -n +17 dubbo-rpc/dubbo-rpc-triple/src/main/java/org/apache/dubbo/rpc/protocol/tri/TripleInvoker.java; tail -n +17 dubbo-rpc/dubbo-rpc-triple/src/main/java/org/apache/dubbo/rpc/protocol/tri/TripleProtocol.java; tail -n +17 dubbo-remoting/dubbo-remoting-api/src/main/java/org/apache/dubbo/remoting/api/M*ConnectionManager.java dubbo-remoting/dubbo-remoting-api/src/main/java/org/apache/dubbo/remoting/api/S*ConnectionManager.java
~~~

**Result 3**

~~~
exit code 0, 0.3s
./dubbo-remoting/dubbo-remoting-api/src/main/java/org/apache/dubbo/remoting/api/MultiplexProtocolConnectionManager.java:27:public class MultiplexProtocolConnectionManager implements ConnectionManager {
./dubbo-remoting/dubbo-remoting-api/src/main/java/org/apache/dubbo/remoting/api/MultiplexProtocolConnectionManager.java:28:    private final ConcurrentMap<String, ConnectionManager> protocols = new ConcurrentHashMap<>();
./dubbo-remoting/dubbo-remoting-api/src/main/java/org/apache/dubbo/remoting/api/MultiplexProtocolConnectionManager.java:32:        final ConnectionManager manager = protocols.computeIfAbsent(url.getProtocol(), this::createSingleProtocolConnectionManager);
./dubbo-remoting/dubbo-remoting-api/src/main/java/org/apache/dubbo/remoting/api/MultiplexProtocolConnectionManager.java:41:    private ConnectionManager createSingleProtocolConnectionManager(String protocol) {
./dubbo-remoting/dubbo-remoting-api/src/main/java/org/apache/dubbo/remoting/api/MultiplexProtocolConnectionManager.java:42:        return ExtensionLoader.getExtensionLoader(ConnectionManager.class).getExtension("single");
./dubbo-remoting/dubbo-remoting-api/src/main/java/org/apache/dubbo/remoting/api/ConnectionManager.java:26:public interface ConnectionManager {
./dubbo-remoting/dubbo-remoting-api/src/main/java/org/apache/dubbo/remoting/api/SingleProtocolConnectionManager.java:27:public class SingleProtocolConnectionManager implements ConnectionManager {
./dubbo-remoting/dubbo-remoting-api/src/main/java/org/apache/dubbo/remoting/api/SingleProtocolConnectionManager.java:37:                final Connection created = new Connection(url);
./dubbo-remoting/dubbo-remoting-api/src/main/java/org/apache/dubbo/remoting/api/Connection.java:66:    private final ChannelFuture initPromise;
./dubbo-remoting/dubbo-remoting-api/src/main/java/org/apache/dubbo/remoting/api/Connection.java:79:        this.initPromise = connect();
./dubbo-remoting/dubbo-remoting-api/src/main/java/org/apache/dubbo/remoting/api/Connection.java:158:    public void connectSync() {
./dubbo-remoting/dubbo-remoting-api/src/main/java/org/apache/dubbo/remoting/api/Connection.java:159:        this.initPromise.awaitUninterruptibly(this.connectTimeout);
./dubbo-remoting/dubbo-remoting-api/src/test/java/org/apache/dubbo/remoting/api/ConnectionTest.java:30:        Connection connection = new Connection(URL.valueOf("empty://127.0.0.1:8080?foo=bar"));
./dubbo-remoting/dubbo-remoting-api/src/test/java/org/apache/dubbo/remoting/api/ConnectionTest.java:40:        Connection connection = new Connection(URL.valueOf("empty://127.0.0.1:8080?foo=bar"));
./dubbo-remoting/dubbo-remoting-api/src/test/java/org/apache/dubbo/remoting/api/ConnectionTest.java:50:        Connection connection = new Connection(URL.valueOf("empty://127.0.0.1:8080?foo=bar"));
./dubbo-rpc/dubbo-rpc-rest/src/main/java/org/apache/dubbo/rpc/protocol/rest/RestProtocol.java:142:        PoolingHttpClientConnectionManager connectionManager = new PoolingHttpClientConnectionManager();
./dubbo-rpc/dubbo-rpc-rest/src/main/java/org/apache/dubbo/rpc/protocol/rest/RestProtocol.java:143:        // 20 is the default maxTotal of current PoolingClientConnectionManager
./dubbo-rpc/dubbo-rpc-rest/src/main/java/org/apache/dubbo/rpc/protocol/rest/RestProtocol.java:151:        connectionMonitor.addConnectionManager(connectionManager);
./dubbo-rpc/dubbo-rpc-rest/src/main/java/org/apache/dubbo/rpc/protocol/rest/RestProtocol.java:163:                .setConnectionManager(connectionManager)
./dubbo-rpc/dubbo-rpc-rest/src/main/java/org/apache/dubbo/rpc/protocol/rest/RestProtocol.java:264:        private final List<PoolingHttpClientConnectionManager> connectionManagers = Collections.synchronizedList(new LinkedList<>());
./dubbo-rpc/dubbo-rpc-rest/src/main/java/org/apache/dubbo/rpc/protocol/rest/RestProtocol.java:266:        public void addConnectionManager(PoolingHttpClientConnectionManager connectionManager) {
./dubbo-rpc/dubbo-rpc-rest/src/main/java/org/apache/dubbo/rpc/protocol/rest/RestProtocol.java:276:                        for (PoolingHttpClientConnectionManager connectionManager : connectionManagers) {
./dubbo-rpc/dubbo-rpc-triple/src/main/java/org/apache/dubbo/rpc/protocol/tri/TripleInvoker.java:67:    private static final ConnectionManager CONNECTION_MANAGER = ExtensionLoader.getExtensionLoader(
./dubbo-rpc/dubbo-rpc-triple/src/main/java/org/apache/dubbo/rpc/protocol/tri/TripleInvoker.java:68:            ConnectionManager.class).getExtension("multiple");
./dubbo-rpc/dubbo-rpc-triple/src/main/java/org/apache/dubbo/rpc/protocol/tri/TripleInvoker.java:97:            connection.connectSync();
./dubbo-registry/dubbo-registry-xds/src/main/java/org/apache/dubbo/registry/xds/util/protocol/impl/LdsProtocol.java:79:                .map(LdsProtocol::unpackHttpConnectionManager)
./dubbo-registry/dubbo-registry-xds/src/main/java/org/apache/dubbo/registry/xds/util/protocol/impl/LdsProtocol.java:81:                .map(HttpConnectionManager::getRds)
./dubbo-registry/dubbo-registry-xds/src/main/java/org/apache/dubbo/registry/xds/util/protocol/impl/LdsProtocol.java:95:    private static HttpConnectionManager unpackHttpConnectionManager(Any any) {
./dubbo-registry/dubbo-registry-xds/src/main/java/org/apache/dubbo/registry/xds/util/protocol/impl/LdsProtocol.java:97:            if (!any.is(HttpConnectionManager.class)) {
./dubbo-registry/dubbo-registry-xds/src/main/java/org/apache/dubbo/registry/xds/util/protocol/impl/LdsProtocol.java:100:            return any.unpack(HttpConnectionManager.class);
package org.apache.dubbo.rpc.protocol.tri;

import org.apache.dubbo.common.URL;
import org.apache.dubbo.common.Version;
import org.apache.dubbo.common.extension.ExtensionLoader;
import org.apache.dubbo.common.utils.StringUtils;
import org.apache.dubbo.remoting.Constants;
import org.apache.dubbo.remoting.RemotingException;
import org.apache.dubbo.remoting.TimeoutException;
import org.apache.dubbo.remoting.api.Connection;
import org.apache.dubbo.remoti
...[3666 characters omitted]...
 new AsyncRpcResult(respFuture, inv);
            result.setExecutor(executor);
            inv.put("callback.executor", executor);

            if (!connection.isAvailable()) {
                Response response = new Response(req.getId(), req.getVersion());
                response.setStatus(Response.CHANNEL_INACTIVE);
                response.setErrorMessage(String.format("Connect to %s failed", this));
                DefaultFuture2.received(connection, response);
            } else {
                final ChannelFuture writeFuture = this.connection.write(req);
                writeFuture.addListener(future1 -> {
                    if (future1.isSuccess()) {
                        DefaultFuture2.sent(req);
                    } else {
                        Response response = new Response(req.getId(), req.getVersion());
                        response.setStatus(Response.CHANNEL_INACTIVE);
                        response.setErrorMessage(StringUtils.toString(future1.cause()));
                        DefaultFuture2.received(connection, response);
                    }
                });
            }

            return result;
        } catch (TimeoutException e) {
            throw new RpcException(RpcException.TIMEOUT_EXCEPTION,
                    "Invoke remote method timeout. method: " + invocation.getMethodName() + ", provider: " + getUrl()
                            + ", cause: " + e.getMessage(), e);
        } catch (RemotingException e) {
            throw new RpcException(RpcException.NETWORK_EXCEPTION,
                    "Failed to invoke remote method: " + invocation.getMethodName() + ", provider: " + getUrl()
                            + ", cause: " + e.getMessage(), e);
        }
    }

    @Override
    public boolean isAvailable() {
        if (!super.isAvailable()) {
            return false;
        }
        return connection.isAvailable();
    }

    @Override
    public void destroy() {
        // in order to avoid closing a client multiple times, a counter is used in case of connection per jvm, every
        // time when client.close() is called, counter counts down once, and when counter reaches zero, client will be
        // closed.
        if (!super.isDestroyed()) {
            // double check to avoid dup close
            destroyLock.lock();
            try {
                if (super.isDestroyed()) {
                    return;
                }
                super.destroy();
                if (invokers != null) {
                    invokers.remove(this);
                }
                try {
                    connection.release();
                } catch (Throwable t) {
                    logger.warn(t.getMessage(), t);
                }

            } finally {
                destroyLock.unlock();
            }
        }
    }

    private int calculateTimeout(Invocation invocation, String methodName) {
        Object countdown = RpcContext.getClientAttachment().getObjectAttachment(TIME_COUNTDOWN_KEY);
        int timeout;
        if (countdown == null) {
            timeout = (int) RpcUtils.getTimeout(getUrl(), methodName, RpcContext.getClientAttachment(), DEFAULT_TIMEOUT);
            if (getUrl().getParameter(ENABLE_TIMEOUT_COUNTDOWN_KEY, false)) {
                invocation.setObjectAttachment(TIMEOUT_ATTACHMENT_KEY, timeout); // pass timeout to remote server
            }
        } else {
            TimeoutCountDown timeoutCountDown = (TimeoutCountDown) countdown;
            timeout = (int) timeoutCountDown.timeRemaining(TimeUnit.MILLISECONDS);
            invocation.setObjectAttachment(TIMEOUT_ATTACHMENT_KEY, timeout);// pass timeout to remote server
        }
        return timeout;
    }
}
package org.apache.dubbo.rpc.protocol.tri;

import org.apache.dubbo.common.URL;
import org.apache.dubbo.common.extension.ExtensionLoader;
import org.apache.dubbo.common.logger.Logger;
import org.apache.dubbo.common.logger.LoggerFactory;
import org.apache.dubbo.common.threadpool.manager.ExecutorRepository;
import org.apache.dubbo.common.utils.ExecutorUtil;
import org.apache.dubbo.remoting.RemotingException;
import org.apache.dubbo.remoting.exchange.PortUnificationExchanger;
import org.apache.dubbo.rpc.Exporter;
import org.apache.dubbo.rpc.Invoker;
import org.apache.dubbo.rpc.Protocol;
import org.apache.dubbo.rpc.RpcException;
import org.apache.dubbo.rpc.protocol.AbstractExporter;
import org.apache.dubbo.rpc.protocol.AbstractProtocol;

import java.util.ArrayList;

import static org.apache.dubbo.common.constants.CommonConstants.DEFAULT_CLIENT_THREADPOOL;
import static org.apache.dubbo.common.constants.CommonConstants.THREADPOOL_KEY;

/**
 *
 */
public class TripleProtocol extends AbstractProtocol implements Protocol {

    private static final Logger logger = LoggerFactory.getLogger(TripleProtocol.class);
    private final PathResolver pathResolver = ExtensionLoader.getExtensionLoader(PathResolver.class)
            .getDefaultExtension();
    private final ExecutorRepository executorRepository = ExtensionLoader.getExtensionLoader(ExecutorRepository.class)
            .getDefaultExtension();

    @Override
    public int getDefaultPort() {
        return 50051;
    }

    @Override
    public <T> Exporter<T> export(Invoker<T> invoker) throws RpcException {
        URL url = invoker.getUrl();
        String key = serviceKey(url);
        final AbstractExporter<T> exporter = new AbstractExporter<T>(invoker) {
            @Override
            public void afterUnExport() {
                pathResolver.remove(url.getServiceKey());
                pathResolver.remove(url.getServiceInterface());
                exporterMap.remove(key);
            }
        };

        exporterMap.put(key, exporter);

        invokers.add(invoker);

        pathResolver.add(url.getServiceKey(), invoker);
        pathResolver.add(url.getServiceInterface(), invoker);
        PortUnificationExchanger.bind(invoker.getUrl());
        return exporter;
    }

    @Override
    public <T> Invoker<T> refer(Class<T> type, URL url) throws RpcException {
        TripleInvoker<T> invoker;
        try {
            url = ExecutorUtil.setThreadName(url, "DubboClientHandler");
            url = url.addParameterIfAbsent(THREADPOOL_KEY, DEFAULT_CLIENT_THREADPOOL);
            executorRepository.createExecutorIfAbsent(url);
            invoker = new TripleInvoker<>(type, url, invokers);
        } catch (RemotingException e) {
            throw new RpcException("Fail to create remoting client for service(" + url + "): " + e.getMessage(), e);
        }
        invokers.add(invoker);
        return invoker;
    }

    @Override
    protected <T> Invoker<T> protocolBindingRefer(Class<T> type, URL url) throws RpcException {
        return null;
    }

    @Override
    public void destroy() {
        PortUnificationExchanger.close();
        pathResolver.destroy();
        for (String key : new ArrayList<>(exporterMap.keySet())) {
            Exporter<?> exporter = exporterMap.remove(key);
            if (exporter != null) {
                try {
                    if (logger.isInfoEnabled()) {
                        logger.info("Unexport service: " + exporter.getInvoker().getUrl());
                    }
                    exporter.unexport();
                } catch (Throwable t) {
                    logger.warn(t.getMessage(), t);
                }
            }
        }

    }
}
==> dubbo-remoting/dubbo-remoting-api/src/main/java/org/apache/dubbo/remoting/api/MultiplexProtocolConnectionManager.java <==
package org.apache.dubbo.remoting.api;

import org.apache.dubbo.common.URL;
import org.apache.dubbo.common.extension.ExtensionLoader;
import org.apache.dubbo.remoting.RemotingException;

import java.util.concurrent.ConcurrentHashMap;
import java.util.concurrent.ConcurrentMap;
import java.util.function.Consumer;

public class MultiplexProtocolConnectionManager implements ConnectionManager {
    private final ConcurrentMap<String, ConnectionManager> protocols = new ConcurrentHashMap<>();

    @Override
    public Connection connect(URL url) throws RemotingException {
        final ConnectionManager manager = protocols.computeIfAbsent(url.getProtocol(), this::createSingleProtocolConnectionManager);
        return manager.connect(url);
    }

    @Override
    public void forEachConnection(Consumer<Connection> connectionConsumer) {
        protocols.values().forEach(p -> p.forEachConnection(connectionConsumer));
    }

    private ConnectionManager createSingleProtocolConnectionManager(String protocol) {
        return ExtensionLoader.getExtensionLoader(ConnectionManager.class).getExtension("single");
    }
}

==> dubbo-remoting/dubbo-remoting-api/src/main/java/org/apache/dubbo/remoting/api/SingleProtocolConnectionManager.java <==
package org.apache.dubbo.remoting.api;

import org.apache.dubbo.common.URL;
import org.apache.dubbo.remoting.RemotingException;

import io.netty.util.internal.PlatformDependent;

import java.util.concurrent.ConcurrentMap;
import java.util.function.Consumer;

public class SingleProtocolConnectionManager implements ConnectionManager {
    private final ConcurrentMap<String, Connection> connections = PlatformDependent.newConcurrentHashMap();

    @Override
    public Connection connect(URL url) throws RemotingException {
        if (url == null) {
            throw new IllegalArgumentException("url == null");
        }
        return connections.compute(url.getAddress(), (address, conn) -> {
            if (conn == null) {
                final Connection created = new Connection(url);
                created.getCloseFuture().addListener(future -> connections.remove(address, created));
                return created;
            } else {
                conn.retain();
                return conn;
            }
        });
    }

    @Override
    public void forEachConnection(Consumer<Connection> connectionConsumer) {
        connections.values().forEach(connectionConsumer);
    }
}

~~~

#### 4. bash

~~~
cd /testbed; cd dubbo-remoting/dubbo-remoting-api/src; ls main/java/org/apache/dubbo/remoting/api; tail -n +17 test/java/org/apache/dubbo/remoting/api/NettyServerTest.java; tail -n +17 test/java/org/apache/dubbo/remoting/api/EmptyProtocol.java; tail -n +17 main/java/org/apache/dubbo/remoting/api/PortUnificationServer.java;  tail -n +17 main/java/org/apache/dubbo/remoting/api/PortUnificationServerHandler.java; cd /testbed; git show 2c51f683a 303a5aff4 31563eafb --stat -p -- '*Connection*.java' | head -500; find dubbo-rpc/dubbo-rpc-triple/src/test -name '*.java'
~~~

**Result 4**

~~~
exit code 0, 0.3s
Connection.java
ConnectionHandler.java
ConnectionManager.java
Http2ProtocolDetector.java
Http2WireProtocol.java
MultiplexProtocolConnectionManager.java
NettyEventLoopFactory.java
PortUnificationServer.java
PortUnificationServerHandler.java
ProtocolDetector.java
SingleProtocolConnectionManager.java
WireProtocol.java
package org.apache.dubbo.remoting.api;

import org.apache.dubbo.common.URL;
import org.apache.dubbo.common.url.component.ServiceConfigURL;
import org.apache.dubbo.remoting.Constants;
import org.apache.dubbo.remoting.RemotingException;

public class NettyServerTest {

    public static void main(String[] args) throws RemotingException {
        URL url = new ServiceConfigURL("transport", "localhost", 8898,
                new String[]{Constants.BIND_PORT_KEY, String.valueOf(8898)});

        final PortUnificationServer server = new PortUnificationServer(url);
        System.out.println(server.isBound());
    }
}
package org.apache.dubbo.remoting.api;

import io.netty.channel.ChannelPipeline;
import io.netty.handler.ssl.SslContext;

public class EmptyProtocol implements WireProtocol {
    @Override
    public ProtocolDetector detector() {
        return null;
    }

    @Override
    public void configServerPipeline(ChannelPipeline pipeline,SslContext sslContext) {

    }

    @Override
    public void configClientPipeline(ChannelPipeline pipeline, SslContext sslContext) {

    }

    @Override
    public void close() {

    }
}
package org.apache.dubbo.remoting.api;

import org.apache.dubbo.common.URL;
import org.apache.dubbo.common.extension.ExtensionLoader;
import org.apache.dubbo.common.logger.Logger;
import org.apache.dubbo.common.logger.LoggerFactory;
import org.apache.dubbo.common.utils.ExecutorUtil;
import org.apache.dubbo.common.utils.NetUtils;
import org.apache.dubbo.config.SslConfig;
import org.apache.dubbo.config.context.ConfigManager;
import org.apache.dubbo.remoting.Constants;
import org.apache.dubbo.remoting.utils.UrlUtils;
import org.apache.dubbo.rpc.model.ApplicationModel;

import io.netty.bootstrap.ServerBootstrap;
import io.netty.buffer.PooledByteBufAllocator;
import io.netty.channel.Channel;
import io.netty.channel.ChannelFuture;
import io.netty.channel.ChannelInitializer;
import io.netty.channel.ChannelOption;
import io.netty.channel.ChannelPipeline;
import io.netty.channel.EventLoopGroup;
import io.netty.channel.group.ChannelGroupFuture;
import io.netty.channel.group.DefaultChannelGroup;
import io.netty.channel.socket.SocketChannel;
import io.netty.handler.ssl.ClientAuth;
import io.netty.handler.ssl.OpenSsl;
import io.netty.handler.ssl.SslContext;
import io.netty.handler.ssl.SslContextBuilder;
import io.netty.handler.ssl.SslProvider;
import io.netty.handler.timeout.IdleStateHandler;

import javax.net.ssl.SSLException;
import java.net.InetSocketAddress;
import java.security.Provider;
import java.security.Security;
import java.util.List;

import static java.util.concurrent.TimeUnit.MILLISECONDS;
import static org.apache.dubbo.common.constants.CommonConstants.ANYHOST_KEY;
import static org.apache.dubbo.common.constants.CommonConstants.ANYHOST_VALUE;
import static org.apache.dubbo.common.constants.CommonConstants.IO_THREADS_KEY;
import static org.apache.dubbo.common.constants.CommonConstants.SSL_ENABLED_KEY;

/**
 * PortUnificationServer.
 */
public class PortUnificationServer {

    private static final Logger logger = LoggerFactory.getLogger(PortUnificationServer.class);
    private final List<WireProtocol> protocols;
    private final URL url;
    /**
     * netty server bootstrap.
     */
    private ServerBootstrap bootstrap;
    /**
     * the boss channel that receive connections and dispatch these to worker channel.
     */
    private Channel channel;
    private DefaultChannelGroup channelGroup;
    private EventLoopGroup bossGroup;
    private EventLoopGroup workerGroup;

    public PortUnificationServer(URL url) {
        // you can customize name and type of client thread pool by THREAD_NAME_KEY and THREADPOOL_KEY in CommonConstants.
        // the handler will be wrapped: MultiMessageHandler->HeartbeatHandler->handler
        this.url = ExecutorUtil.setThreadName(url, "DubboPUServerHandler");
        this.protocols = ExtensionLoader.getExtensionLoader(WireProtocol.class).getActivateExtension(url, new String[0]);
    }

    private static boolean checkJdkProvider() {
        Provider[] jdkProviders = Security.getProviders("SSLContext.TLS");
        return (jdkProviders != null && jdkProviders.length > 0);
    }

    private static SslProvider findSslProvider() {
        if (OpenSsl.isAvailable()) {
            logger.info("Using OPENSSL provider.");
            return SslProvider.OPENSSL;
        } else if (checkJdkProvider()) {
            logger.info("Using JDK provider.");
            return SslProvider.JDK;
        }
        throw new IllegalStateException(
                "Could not find any valid TLS provider, please check your dependency or deployment environment, " +
                        "usually netty-tcnative, Conscrypt, or Jetty NPN/ALPN is needed.");
    }

    public static SslContext buildServerSslContext(URL url) {
        ConfigManager globalConfigManager = ApplicationModel.getConfigManager();
        SslConfig sslConfig = globalConfigManager.getSsl().orElseThrow(() -> new IllegalStateException("Ssl enabled, but no ssl cert information provided!"));

        SslContextBuilder sslClientContextBuilder = null;
        try {
            String password = sslConfig.getServerKeyPassword();
            if (password != null) {
                sslClientContextBuilder = SslContextBuilder.forServer(sslConfig.getServerKeyCertChainPathStream(),
                        sslConfig.getServerPrivateKeyPathStream(), password);
            } else {
                sslClientContextBuilder = SslContextBuilder.forServer(sslConfig.getServerKeyCertChainPathStream(),
                        sslConfig.getServerPrivateKeyPathStream());
            }


...[21240 characters omitted]...
l.set(channel);
         channel.attr(CONNECTION).set(this);
         if (logger.isInfoEnabled()) {
-            logger.info(String.format("Connection:%s connected ", this));
+            logger.info(String.format("%s connected ", this));
         }
     }

@@ -175,6 +188,9 @@ public class Connection extends AbstractReferenceCounted implements ReferenceCou
     }

     public void close() {
+        if (logger.isInfoEnabled()) {
+            logger.info(String.format("Connection:%s freed ", this));
+        }
         final Channel current = this.channel.get();
         if (current != null) {
             current.close();
@@ -200,8 +216,26 @@ public class Connection extends AbstractReferenceCounted implements ReferenceCou
         return url;
     }

-    private int getConnectTimeout() {
-        return connectTimeout;
+    class ConnectionListener implements ChannelFutureListener {
+
+        @Override
+        public void operationComplete(ChannelFuture future) {
+            if (future.isSuccess()) {
+                return;
+            }
+            final Connection conn = Connection.this;
+            if (conn.isClosed() || conn.refCnt() == 0) {
+                if (logger.isInfoEnabled()) {
+                    logger.info(String.format("%s aborted to reconnect. %s", conn, future.cause().getMessage()));
+                }
+                return;
+            }
+            if (logger.isInfoEnabled()) {
+                logger.info(String.format("%s is reconnecting, attempt=%d cause=%s", conn, 0, future.cause().getMessage()));
+            }
+            final EventLoop loop = future.channel().eventLoop();
+            loop.schedule((Runnable) conn::connect, 1L, TimeUnit.SECONDS);
+        }
     }
 }

diff --git a/dubbo-remoting/dubbo-remoting-api/src/main/java/org/apache/dubbo/remoting/api/ConnectionHandler.java b/dubbo-remoting/dubbo-remoting-api/src/main/java/org/apache/dubbo/remoting/api/ConnectionHandler.java
index 47dca2489..bdb27b783 100644
--- a/dubbo-remoting/dubbo-remoting-api/src/main/java/org/apache/dubbo/remoting/api/ConnectionHandler.java
+++ b/dubbo-remoting/dubbo-remoting-api/src/main/java/org/apache/dubbo/remoting/api/ConnectionHandler.java
@@ -24,6 +24,7 @@ import io.netty.channel.ChannelHandler;
 import io.netty.channel.ChannelHandlerContext;
 import io.netty.channel.ChannelInboundHandlerAdapter;
 import io.netty.channel.EventLoop;
+import io.netty.util.Attribute;
 import io.netty.util.AttributeKey;

 import java.util.concurrent.TimeUnit;
@@ -39,10 +40,18 @@ public class ConnectionHandler extends ChannelInboundHandlerAdapter {
     }

     public void onGoAway(Channel channel) {
-        channel.attr(GO_AWAY_KEY).set(true);
+        final Attribute<Boolean> attr = channel.attr(GO_AWAY_KEY);
+        if (Boolean.TRUE.equals(attr.get())) {
+            return;
+        }
+
+        attr.set(true);
         if (connection != null) {
             connection.onGoaway(channel);
         }
+        if (log.isInfoEnabled()) {
+            log.info(String.format("Channel %s go away ,schedule reconnect", channel));
+        }
         reconnect(channel);
     }

@@ -65,8 +74,11 @@ public class ConnectionHandler extends ChannelInboundHandlerAdapter {

     @Override
     public void channelInactive(ChannelHandlerContext ctx) throws Exception {
-        reconnect(ctx.channel());
         super.channelInactive(ctx);
+        final Attribute<Boolean> goawayAttr = ctx.channel().attr(GO_AWAY_KEY);
+        if (!Boolean.TRUE.equals(goawayAttr.get())) {
+            reconnect(ctx.channel());
+        }
     }

     private void reconnect(Channel channel) {
diff --git a/dubbo-remoting/dubbo-remoting-api/src/main/java/org/apache/dubbo/remoting/api/ConnectionListener.java b/dubbo-remoting/dubbo-remoting-api/src/main/java/org/apache/dubbo/remoting/api/ConnectionListener.java
deleted file mode 100644
index a379ce00b..000000000
--- a/dubbo-remoting/dubbo-remoting-api/src/main/java/org/apache/dubbo/remoting/api/ConnectionListener.java
+++ /dev/null
@@ -1,48 +0,0 @@
-/*
- * Licensed to the Apache Software Foundation (ASF) under one or more
- * contributor license agreements.  See the NOTICE file distributed with
- * this work for additional information regarding copyright ownership.
- * The ASF licenses this file to You under the Apache License, Version 2.0
- * (the "License"); you may not use this file except in compliance with
- * the License.  You may obtain a copy of the License at
- *
- *     http://www.apache.org/licenses/LICENSE-2.0
- *
- * Unless required by applicable law or agreed to in writing, software
- * distributed under the License is distributed on an "AS IS" BASIS,
- * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
- * See the License for the specific language governing permissions and
- * limitations under the License.
- */
-
-package org.apache.dubbo.remoting.api;
-
-import org.apache.dubbo.common.logger.Logger;
-import org.apache.dubbo.common.logger.LoggerFactory;
-
-import io.netty.channel.ChannelFuture;
-import io.netty.channel.ChannelFutureListener;
-import io.netty.channel.EventLoop;
-
-import java.util.concurrent.TimeUnit;
-
-public class ConnectionListener implements ChannelFutureListener {
-    private static final Logger log = LoggerFactory.getLogger(ConnectionListener.class);
-
-    private final Connection connection;
-
-    public ConnectionListener(Connection connection) {
-        this.connection = connection;
-    }
-
-    @Override
-    public void operationComplete(ChannelFuture channelFuture) {
-        if (!channelFuture.isSuccess()) {
-            if (log.isInfoEnabled()) {
-                log.info(String.format("Connection %s is reconnecting, attempt=%d", connection, 0));
-            }
-            final EventLoop loop = channelFuture.channel().eventLoop();
-            loop.schedule((Runnable) connection::connect, 1L, TimeUnit.SECONDS);
-        }
-    }
-}
\ No newline at end of file

commit 31563eafb746681ee75436e0c45e412b054fda0b
Author: [author removed]
Date:   Fri Apr 9 19:52:51 2021 +0800

    Simplify connection reconnect (#7526)
---
 .../org/apache/dubbo/remoting/api/Connection.java  |  21 ++--
 .../dubbo/remoting/api/ConnectionHandler.java      | 132 ++-------------------
 .../dubbo/remoting/api/ConnectionListener.java     |  48 ++++++++
 3 files changed, 70 insertions(+), 131 deletions(-)

diff --git a/dubbo-remoting/dubbo-remoting-api/src/main/java/org/apache/dubbo/remoting/api/Connection.java b/dubbo-remoting/dubbo-remoting-api/src/main/java/org/apache/dubbo/remoting/api/Connection.java
index 66bebfe45..24833aab8 100644
--- a/dubbo-remoting/dubbo-remoting-api/src/main/java/org/apache/dubbo/remoting/api/Connection.java
+++ b/dubbo-remoting/dubbo-remoting-api/src/main/java/org/apache/dubbo/remoting/api/Connection.java
@@ -21,7 +21,6 @@ import org.apache.dubbo.common.extension.ExtensionLoader;
 import org.apache.dubbo.common.logger.Logger;
 import org.apache.dubbo.common.logger.LoggerFactory;
 import org.apache.dubbo.common.utils.ExecutorUtil;
-import org.apache.dubbo.common.utils.NamedThreadFactory;
 import org.apache.dubbo.common.utils.NetUtils;
 import org.apache.dubbo.remoting.Constants;
 import org.apache.dubbo.remoting.RemotingException;
@@ -33,20 +32,16 @@ import io.netty.channel.ChannelFuture;
 import io.netty.channel.ChannelInitializer;
 import io.netty.channel.ChannelOption;
 import io.netty.channel.ChannelPipeline;
-import io.netty.channel.ChannelPromise;
 import io.netty.channel.socket.SocketChannel;
 import io.netty.util.AbstractReferenceCounted;
 import io.netty.util.AttributeKey;
-import io.netty.util.HashedWheelTimer;
 import io.netty.util.ReferenceCountUtil;
 import io.netty.util.ReferenceCounted;
-import io.netty.util.Timer;
 import io.netty.util.concurrent.DefaultPromise;
 import io.netty.util.concurrent.GlobalEventExecutor;
 import io.netty.util.concurrent.Promise;

 import java.net.InetSocketAddress;
-import java.util.concurrent.TimeUnit;
 import java.util.concurrent.atomic.AtomicBoolean;
 import java.util.concurrent.atomic.AtomicReference;

@@ -56,8 +51,6 @@ import static org.apache.dubbo.remoting.api.NettyEventLoopFactory.socketChannelC

 public class Connection extends AbstractReferenceCounted implements ReferenceCounted {

-    public static final Timer TIMER = new HashedWheelTimer(
-            new NamedThreadFactory("dubbo-network-timer", true), 30, TimeUnit.MILLISECONDS);
     public static final AttributeKey<Connection> CONNECTION = AttributeKey.valueOf("connection");
     private static final Logger logger = LoggerFactory.getLogger(Connection.class);
     private final URL url;
@@ -67,7 +60,7 @@ public class Connection extends AbstractReferenceCounted implements ReferenceCou
     private final InetSocketAddress remote;
     private final AtomicBoolean closed = new AtomicBoolean(false);
     private final AtomicReference<Channel> channel = new AtomicReference<>();
-    private final ChannelPromise initPromise;
+    private final ChannelFuture initPromise;

     public Connection(URL url) {
         url = ExecutorUtil.setThreadName(url, "DubboClientHandler");
@@ -89,7 +82,10 @@ public class Connection extends AbstractReferenceCounted implements ReferenceCou
     }


-    public ChannelPromise connect() {
+    public ChannelFuture connect() {
+        if (isClosed()) {
+            return null;
+        }
         final Bootstrap bootstrap = new Bootstrap();
         bootstrap.group(NettyEventLoopFactory.NIO_EVENT_LOOP_GROUP)
                 .option(ChannelOption.SO_KEEPALIVE, true)
@@ -98,7 +94,7 @@ public class Connection extends AbstractReferenceCounted implements ReferenceCou
dubbo-rpc/dubbo-rpc-triple/src/test/java/org/apache/dubbo/rpc/protocol/tri/UnaryClientStreamTest.java
dubbo-rpc/dubbo-rpc-triple/src/test/java/org/apache/dubbo/rpc/protocol/tri/GrpcStatusTest.java
dubbo-rpc/dubbo-rpc-triple/src/test/java/org/apache/dubbo/rpc/protocol/tri/UnaryServerStreamTest.java

~~~

#### 5. bash

~~~
cd /testbed; sed -n 60,125p dubbo-rpc/dubbo-rpc-triple/src/main/java/org/apache/dubbo/rpc/protocol/tri/TripleInvoker.java; sed -n 145,300p dubbo-remoting/dubbo-remoting-api/src/main/java/org/apache/dubbo/remoting/api/PortUnificationServer.java; git log --oneline -6 -- dubbo-rpc/dubbo-rpc-triple/src/main/java/org/apache/dubbo/rpc/protocol/tri/TripleInvoker.java; git log -S'connectSync' --oneline
~~~

**Result 5**

~~~
exit code 0, 2.0s
import static org.apache.dubbo.rpc.Constants.TOKEN_KEY;

/**
 * TripleInvoker
 */
public class TripleInvoker<T> extends AbstractInvoker<T> {

    private static final ConnectionManager CONNECTION_MANAGER = ExtensionLoader.getExtensionLoader(
            ConnectionManager.class).getExtension("multiple");
    private final Connection connection;
    private final ReentrantLock destroyLock = new ReentrantLock();

    private final Set<Invoker<?>> invokers;

    public TripleInvoker(Class<T> serviceType, URL url, Set<Invoker<?>> invokers) throws RemotingException {
        super(serviceType, url, new String[]{INTERFACE_KEY, GROUP_KEY, TOKEN_KEY});
        this.invokers = invokers;
        this.connection = CONNECTION_MANAGER.connect(url);
    }

    @Override
    protected Result doInvoke(final Invocation invocation) throws Throwable {
        RpcInvocation inv = (RpcInvocation) invocation;
        final String methodName = RpcUtils.getMethodName(invocation);
        inv.setAttachment(PATH_KEY, getUrl().getPath());
        inv.setAttachment(Constants.SERIALIZATION_KEY,
                getUrl().getParameter(Constants.SERIALIZATION_KEY, Constants.DEFAULT_REMOTING_SERIALIZATION));
        try {
            int timeout = calculateTimeout(invocation, methodName);
            invocation.put(TIMEOUT_KEY, timeout);
            ExecutorService executor = getCallbackExecutor(getUrl(), inv);
            // create request.
            Request req = new Request();
            req.setVersion(Version.getProtocolVersion());
            req.setTwoWay(true);
            req.setData(inv);

            connection.connectSync();

            DefaultFuture2 future = DefaultFuture2.newFuture(this.connection, req, timeout, executor);
            final CompletableFuture<AppResponse> respFuture = future.thenApply(obj -> (AppResponse) obj);
            // save for 2.6.x compatibility, for example, TraceFilter in Zipkin uses com.alibaba.xxx.FutureAdapter
            FutureContext.getContext().setCompatibleFuture(respFuture);
            AsyncRpcResult result = new AsyncRpcResult(respFuture, inv);
            result.setExecutor(executor);
            inv.put("callback.executor", executor);

            if (!connection.isAvailable()) {
                Response response = new Response(req.getId(), req.getVersion());
                response.setStatus(Response.CHANNEL_INACTIVE);
                response.setErrorMessage(String.format("Connect to %s failed", this));
                DefaultFuture2.received(connection, response);
            } else {
                final ChannelFuture writeFuture = this.connection.write(req);
                writeFuture.addListener(future1 -> {
                    if (future1.isSuccess()) {
                        DefaultFuture2.sent(req);
                    } else {
                        Response response = new Response(req.getId(), req.getVersion());
                        response.setStatus(Response.CHANNEL_INACTIVE);
                        response.setErrorMessage(StringUtils.toString(future1.cause()));
                        DefaultFuture2.received(connection, response);
                    }
                });
            }

    public void close() throws Throwable {
        if (channel != null) {
            doClose();
        }
    }

    /**
     * Init and start netty server
     */
    protected void doOpen() {
        bootstrap = new ServerBootstrap();

        bossGroup = NettyEventLoopFactory.eventLoopGroup(1, "NettyServerBoss");
        workerGroup = NettyEventLoopFactory.eventLoopGroup(
                getUrl().getPositiveParameter(IO_THREADS_KEY, Constants.DEFAULT_IO_THREADS),
                "NettyServerWorker");

        bootstrap.group(bossGroup, workerGroup)
                .channel(NettyEventLoopFactory.serverSocketChannelClass())
                .option(ChannelOption.SO_REUSEADDR, Boolean.TRUE)
                .childOption(ChannelOption.TCP_NODELAY, Boolean.TRUE)
                .childOption(ChannelOption.ALLOCATOR, PooledByteBufAllocator.DEFAULT)
                .childHandler(new ChannelInitializer<SocketChannel>() {
                    @Override
                    protected void initChannel(SocketChannel ch) throws Exception {
                        // FIXME: should we use getTimeout()?
                        int idleTimeout = UrlUtils.getIdleTimeout(getUrl());
                        final ChannelPipeline p = ch.pipeline();
//                        p.addLast(new LoggingHandler(LogLevel.DEBUG));
                        // TODO add SSL support
                        final boolean enableSSL = getUrl().getParameter(SSL_ENABLED_KEY, false);
                        final PortUnificationServerHandler puHandler;
                        if (enableSSL) {
                            final SslContext sslContext = buildServerSslContext(getUrl());
                            puHandler = new PortUnificationServerHandler(sslContext, protocols);
                        } else {
                            puHandler = new PortUnificationServerHandler(protocols);
                        }
                        p.addLast("server-idle-handler", new IdleStateHandler(0, 0, idleTimeout, MILLISECONDS));
                        p.addLast("negotiation", puHandler);
                        channelGroup = puHandler.getChannels();
                    }
                });
        // bind

        String bindIp = getUrl().getParameter(Constants.BIND_IP_KEY, getUrl().getHost());
        int bindPort = getUrl().getParameter(Constants.BIND_PORT_KEY, getUrl().getPort());
        if (url.getParameter(ANYHOST_KEY, false) || NetUtils.isInvalidLocalHost(bindIp)) {
            bindIp = ANYHOST_VALUE;
        }
        InetSocketAddress bindAddress = new InetSocketAddress(bindIp, bindPort);
        ChannelFuture channelFuture = bootstrap.bind(bindAddress);
        channelFuture.syncUninterruptibly();
        channel = channelFuture.channel();
    }

    protected void doClose() throws Throwable {
        final long st = System.currentTimeMillis();

        try {
            if (channel != null) {
                // unbind.
                channel.close();
                channel = null;
            }

            if (channelGroup != null) {
                ChannelGroupFuture closeFuture = channelGroup.close();
                closeFuture.await(15000);
            }
            final long cost = System.currentTimeMillis() - st;
            logger.info("Port unification server closed. cost:" + cost);
        } catch (InterruptedException e) {
            logger.warn("Interrupted while shutting down", e);
        }

        for (WireProtocol protocol : protocols) {
            protocol.close();
        }

        try {
            if (bootstrap != null) {
                bossGroup.shutdownGracefully().syncUninterruptibly();
                workerGroup.shutdownGracefully().syncUninterruptibly();
            }
        } catch (Throwable e) {
            logger.warn(e.getMessage(), e);
        }
    }

    public boolean isBound() {
        return channel.isActive();
    }

    public InetSocketAddress getLocalAddress() {
        return (InetSocketAddress) channel.localAddress();
    }

}
60c55b83b [3.0] Seperate RpcContext to client and server (#7556)
78ffad2cd  [WIP] Stream base3.0 (#7423)
631aedc5c Set callback decode (#7429)
2c51f683a Fix first connect failed (#7306)
445cc8264 Support triple echo and fix conn bug (#7292)
c132438c0 Add :authority and :scheme to triple headers (#7156)
445cc8264 Support triple echo and fix conn bug (#7292)

~~~

#### 6. bash

~~~
{
 "command": "cd /testbed; tail -n +17 dubbo-remoting/dubbo-remoting-api/src/main/java/org/apache/dubbo/remoting/api/PortUnificationServerHandler.java; grep -rn \"\" dubbo-remoting/dubbo-remoting-api/src/test/resources/META-INF -r | grep -i wire; grep -rn \"shouldFailFast\\|isAvailable()\" --include=*.java dubbo-config/dubbo-config-api/src/main dubbo-registry/dubbo-registry-api/src/main dubbo-rpc/dubbo-rpc-api/src/main | head -20; (mvn -o -q -pl dubbo-remoting/dubbo-remoting-api -am test -Dtest=ConnectionTest -DfailIfNoTests=false 2>&1 | tail -30)",
 "timeout_s": 900
}
~~~

**Result 6**

~~~
exit code 0, 5.0s
package org.apache.dubbo.remoting.api;

import io.netty.buffer.ByteBuf;
import io.netty.channel.ChannelHandlerContext;
import io.netty.channel.ChannelPipeline;
import io.netty.channel.group.DefaultChannelGroup;
import io.netty.handler.codec.ByteToMessageDecoder;
import io.netty.handler.ssl.SslContext;
import io.netty.handler.ssl.SslHandler;
import io.netty.util.concurrent.GlobalEventExecutor;

import java.util.List;

public class PortUnificationServerHandler extends ByteToMessageDecoder {

    private final SslContext sslCtx;
    private final boolean detectSsl;
    private final List<WireProtocol> protocols;
    private final DefaultChannelGroup channels = new DefaultChannelGroup(GlobalEventExecutor.INSTANCE);

    public PortUnificationServerHandler(List<WireProtocol> protocols) {
        this(null, false, protocols);
    }

    public PortUnificationServerHandler(SslContext sslCtx, List<WireProtocol> protocols) {
        this(sslCtx, true, protocols);
    }

    public PortUnificationServerHandler(SslContext sslCtx, boolean detectSsl, List<WireProtocol> protocols) {
        this.sslCtx = sslCtx;
        this.protocols = protocols;
        this.detectSsl = detectSsl;
    }

    @Override
    public void exceptionCaught(ChannelHandlerContext ctx, Throwable cause) throws Exception {
        super.exceptionCaught(ctx, cause);
    }

    public DefaultChannelGroup getChannels() {
        return channels;
    }

    @Override
    public void channelActive(ChannelHandlerContext ctx) throws Exception {
        super.channelActive(ctx);
        channels.add(ctx.channel());
    }

    @Override
    public void channelInactive(ChannelHandlerContext ctx) throws Exception {
        super.channelInactive(ctx);
        channels.remove(ctx.channel());
    }

    @Override
    protected void decode(ChannelHandlerContext ctx, ByteBuf in, List<Object> out) throws Exception {
        // Will use the first five bytes to detect a protocol.
        if (in.readableBytes() < 5) {
            return;
        }

        if (isSsl(in)) {
            enableSsl(ctx);
        } else {
            for (final WireProtocol protocol : protocols) {
                in.markReaderIndex();
                final ProtocolDetector.Result result = protocol.detector().detect(ctx, in);
                in.resetReaderIndex();
                switch (result) {
                    case UNRECOGNIZED:
                        continue;
                    case RECOGNIZED:
                        protocol.configServerPipeline(ctx.pipeline(), null);
                        ctx.pipeline().remove(this);
                    case NEED_MORE_DATA:
                        return;
                }
            }
            // Unknown protocol; discard everything and close the connection.
            in.clear();
            ctx.close();
        }
    }

    private boolean isSsl(ByteBuf buf) {
        if (detectSsl) {
            return SslHandler.isEncrypted(buf);
        }
        return false;
    }

    private void enableSsl(ChannelHandlerContext ctx) {
        ChannelPipeline p = ctx.pipeline();
        p.addLast("ssl", sslCtx.newHandler(ctx.alloc()));
        p.addLast("unificationA", new PortUnificationServerHandler(sslCtx, false, protocols));
        p.remove(this);
    }

}
dubbo-remoting/dubbo-remoting-api/src/test/resources/META-INF/dubbo/internal/org.apache.dubbo.remoting.api.WireProtocol:1:empty=org.apache.dubbo.remoting.api.EmptyProtocol
dubbo-config/dubbo-config-api/src/main/java/org/apache/dubbo/config/invoker/DelegateProviderMetaDataInvoker.java:50:    public boolean isAvailable() {
dubbo-config/dubbo-config-api/src/main/java/org/apache/dubbo/config/invoker/DelegateProviderMetaDataInvoker.java:51:        return invoker.isAvailable();
dubbo-config/dubbo-config-api/src/main/java/org/apache/dubbo/config/ReferenceConfig.java:434:        if (shouldCheck() && !invoker.isAvailable()) {
dubbo-registry/dubbo-registry-api/src/main/java/org/apache/dubbo/registry/status/RegistryStatusChecker.java:47:            if (!registry.isAvailable()) {
dubbo-registry/dubbo-registry-api/src/main/java/org/apache/dubbo/registry/ListenerRegistryWrapper.java:46:    public boolean isAvailable() {
dubbo-registry/dubbo-registry-api/src/main/java/org/apache/dubbo/registry/ListenerRegistryWrapper.java:47:        return registry.isAvailable();
dubbo-registry/dubbo-registry-api/src/main/java/org/apache/dubbo/registry/integration/DynamicDirectory.java:230:            if (getRegisteredConsumerUrl() != null && registry != null && registry.isAvailable()) {
dubbo-registry/dubbo-registry-api/src/main/java/org/apache/dubbo/registry/integration/DynamicDirectory.java:238:            if (getSubscribeUrl() != null && registry != null && registry.isAvailable()) {
dubbo-registry/dubbo-registry-api/src/main/java/org/apache/dubbo/registry/integration/RegistryDirectory.java:553:    public boolean isAvailable() {
dubbo-registry/dubbo-registry-api/src/main/java/org/apache/dubbo/registry/support/AbstractRegistryFactory.java:192:        public boolean isAvailable() {
dubbo-registry/dubbo-registry-api/src/main/java/org/apache/dubbo/registry/client/ServiceDiscoveryRegistry.java:281:    public boolean isAvailable() {
dubbo-registry/dubbo-registry-api/src/main/java/org/apache/dubbo/registry/client/migration/MigrationInvoker.java:301:    public boolean isAvailable() {
dubbo-registry/dubbo-registry-api/src/main/java/org/apache/dubbo/registry/client/migration/MigrationInvoker.java:303:            ? currentAvailableInvoker.isAvailable()
dubbo-registry/dubbo-registry-api/src/main/java/org/apache/dubbo/registry/client/migration/MigrationInvoker.java:304:            : (invoker != null && invoker.isAvailable()) || (serviceDiscoveryInvoker != null && serviceDiscoveryInvoker.isAvailable());
dubbo-registry/dubbo-registry-api/src/main/java/org/apache/dubbo/registry/client/migration/MigrationInvoker.java:511:        return invoker != null && !invoker.isDestroyed() && invoker.isAvailable();
dubbo-registry/dubbo-registry-api/src/main/java/org/apache/dubbo/registry/client/ServiceDiscoveryRegistryDirectory.java:62:    public boolean isAvailable() {
dubbo-registry/dubbo-registry-api/src/main/java/org/apache/dubbo/registry/client/ServiceDiscoveryRegistryDirectory.java:69:                if (invoker.isAvailable()) {
dubbo-rpc/dubbo-rpc-api/src/main/java/org/apache/dubbo/rpc/proxy/AbstractProxyInvoker.java:73:    public boolean isAvailable() {
dubbo-rpc/dubbo-rpc-api/src/main/java/org/apache/dubbo/rpc/listener/ListenerInvokerWrapper.java:72:    public boolean isAvailable() {
dubbo-rpc/dubbo-rpc-api/src/main/java/org/apache/dubbo/rpc/listener/ListenerInvokerWrapper.java:73:        return invoker.isAvailable();
[ERROR] Failed to execute goal org.apache.maven.plugins:maven-surefire-plugin:3.2.5:test (default-test) on project dubbo-build-tools: No tests matching pattern "ConnectionTest" were executed! (Set -Dsurefire.failIfNoSpecifiedTests=false to ignore this error.) -> [Help 1]
[ERROR]
[ERROR] To see the full stack trace of the errors, re-run Maven with the -e switch.
[ERROR] Re-run Maven using the -X switch to enable full debug logging.
[ERROR]
[ERROR] For more information about the errors and possible solutions, please read the following articles:
[ERROR] [Help 1] http://cwiki.apache.org/confluence/display/MAVEN/MojoFailureException

~~~

**Solver note**

~~~
`ReferenceConfig.java:434` checks `isAvailable()` right after `refer`, but `TripleInvoker` connects asynchronously, and that race causes the error. A listener change alone won't fix it, since nothing waits for the first connection, so I'm writing the tests first.


~~~

#### 7. edit

~~~
{
 "path": "dubbo-remoting/dubbo-remoting-api/src/test/java/org/apache/dubbo/remoting/api/ConnectionTest.java",
 "old": "        connection.release(2);\n        latch.await();\n        Assertions.assertEquals(0, latch.getCount());\n    }\n}",
 "new": "        connection.release(2);\n        latch.await();\n        Assertions.assertEquals(0, latch.getCount());\n    }\n\n    @Test\n    public void testAvailableAfterConnectSync() throws Throwable {\n        withServer(url -> {\n            for (int i = 0; i < 200; i++) {\n                Connection connection = new Connection(url);\n                connection.connectSync();\n                // the channel must be published before connectSync returns\n                Assertions.assertNotNull(connection.getChannel());\n                Assertions.assertTrue(connection.isAvailable());\n                connection.release();\n                Assertions.assertFalse(connection.isAvailable());\n            }\n        });\n    }\n\n    @Test\n    public void testAvailableImmediatelyAfterCreated() throws Throwable {\n        withServer(url -> {\n            for (int i = 0; i < 200; i++) {\n                Connection connection = new Connection(url);\n                Assertions.assertTrue(connection.isAvailable());\n                connection.release();\n            }\n        });\n    }\n\n    @Test\n    public void testAvailableWhenConnectFutureCompleted() throws Throwable {\n        withServer(url -> {\n            Connection connection = new Connection(url);\n            connection.connectSync();\n            CompletableFuture<Boolean> available = new CompletableFuture<>();\n            ChannelFuture future = connection.connect();\n            future.addListener(f -> available.complete(connection.getChannel() == future.channel()));\n            Assertions.assertTrue(available.get(5, TimeUnit.SECONDS));\n            connection.release();\n        });\n    }\n\n    @Test\n    public void testConcurrentAvailable() throws Throwable {\n        withServer(url -> {\n            Connection connection = new Connection(url);\n            ExecutorService executor = Executors.newFixedThreadPool(10);\n            try {\n                List<Future<Boolean>> results = new ArrayList<>();\n                for (int i = 0; i < 10; i++) {\n                    results.add(executor.submit(connection::isAvailable));\n                }\n                for (Future<Boolean> result : results) {\n                    Assertions.assertTrue(result.get(5, TimeUnit.SECONDS));\n                }\n            } finally {\n                executor.shutdownNow();\n                connection.release();\n            }\n        });\n    }\n\n    @Test\n    public void testIsAvailableInEventLoop() throws Throwable {\n        withServer(url -> {\n            for (EventExecutor loop : NettyEventLoopFactory.NIO_EVENT_LOOP_GROUP) {\n                // an event loop must never wait for a connection it may have to establish itself\n                loop.submit(() -> {\n                    Connection connection = new Connection(url);\n                    connection.isAvailable();\n                    connection.connectSync();\n                    connection.release();\n                }).get(2, TimeUnit.SECONDS);\n            }\n        });\n    }\n\n    @Test\n    public void testUnavailableWithoutServer() {\n        Connection connection = new Connection(\n                URL.valueOf(\"empty://127.0.0.1:\" + NetUtils.getAvailablePort() + \"?foo=bar\"));\n        Assertions.assertTimeout(Duration.ofSeconds(2), () -> {\n            Assertions.assertFalse(connection.isAvailable());\n            connection.connectSync();\n            Assertions.assertFalse(connection.isAvailable());\n        });\n        connection.release();\n        Assertions.assertFalse(connection.isAvailable());\n    }\n\n    @Test\n    public void testReconnect() throws Throwable {\n        URL url = URL.valueOf(\"empty://127.0.0.1:\" + NetUtils.getAvailablePort() + \"?foo=bar\");\n        Connection connection = new Connection(url);\n        Assertions.assertFalse(connection.isAvailable());\n\n        PortUnificationServer server = new PortUnificationServer(url);\n        server.bind();\n        try {\n            long deadline = System.currentTimeMillis() + 10000;\n            while (!connection.isAvailable() && System.currentTimeMillis() < deadline) {\n                Thread.sleep(50);\n            }\n            Assertions.assertTrue(connection.isAvailable());\n        } finally {\n            connection.release();\n            server.close();\n        }\n    }\n\n    private interface ServerCallback {\n        void accept(URL url) throws Throwable;\n    }\n\n    private static void withServer(ServerCallback callback) throws Throwable {\n        URL url = URL.valueOf(\"empty://127.0.0.1:\" + NetUtils.getAvailablePort() + \"?foo=bar\");\n        PortUnificationServer server = new PortUnificationServer(url);\n        server.bind();\n        try {\n            callback.accept(url);\n        } finally {\n            server.close();\n        }\n    }\n}"
}
~~~

**Result 7**

~~~
Edited dubbo-remoting/dubbo-remoting-api/src/test/java/org/apache/dubbo/remoting/api/ConnectionTest.java (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 8. edit

~~~
{
 "path": "dubbo-remoting/dubbo-remoting-api/src/test/java/org/apache/dubbo/remoting/api/ConnectionTest.java",
 "old": "import org.apache.dubbo.common.URL;\n\nimport org.junit.jupiter.api.Assertions;\nimport org.junit.jupiter.api.Test;\n\nimport java.util.concurrent.CountDownLatch;\n",
 "new": "import org.apache.dubbo.common.URL;\nimport org.apache.dubbo.common.utils.NetUtils;\n\nimport io.netty.channel.ChannelFuture;\nimport io.netty.util.concurrent.EventExecutor;\nimport org.junit.jupiter.api.Assertions;\nimport org.junit.jupiter.api.Test;\n\nimport java.time.Duration;\nimport java.util.ArrayList;\nimport java.util.List;\nimport java.util.concurrent.CompletableFuture;\nimport java.util.concurrent.CountDownLatch;\nimport java.util.concurrent.ExecutorService;\nimport java.util.concurrent.Executors;\nimport java.util.concurrent.Future;\nimport java.util.concurrent.TimeUnit;\n"
}
~~~

**Result 8**

~~~
Edited dubbo-remoting/dubbo-remoting-api/src/test/java/org/apache/dubbo/remoting/api/ConnectionTest.java (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 9. create

~~~
{
 "path": "dubbo-rpc/dubbo-rpc-triple/src/test/java/org/apache/dubbo/rpc/protocol/tri/TripleProtocolTest.java",
 "content": "/*\n * Licensed to the Apache Software Foundation (ASF) under one or more\n * contributor license agreements.  See the NOTICE file distributed with\n * this work for additional information regarding copyright ownership.\n * The ASF licenses this file to You under the Apache License, Version 2.0\n * (the \"License\"); you may not use this file except in compliance with\n * the License.  You may obtain a copy of the License at\n *\n *     http://www.apache.org/licenses/LICENSE-2.0\n *\n * Unless required by applicable law or agreed to in writing, software\n * distributed under the License is distributed on an \"AS IS\" BASIS,\n * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.\n * See the License for the specific language governing permissions and\n * limitations under the License.\n */\npackage org.apache.dubbo.rpc.protocol.tri;\n\nimport org.apache.dubbo.common.URL;\nimport org.apache.dubbo.common.utils.NetUtils;\nimport org.apache.dubbo.remoting.api.PortUnificationServer;\nimport org.apache.dubbo.rpc.Invoker;\n\nimport org.junit.jupiter.api.Assertions;\nimport org.junit.jupiter.api.Test;\n\nclass TripleProtocolTest {\n\n    @Test\n    public void testAvailableAfterRefer() throws Throwable {\n        URL url = url();\n        PortUnificationServer server = new PortUnificationServer(url);\n        server.bind();\n        try {\n            // same check as ReferenceConfig does right after refer\n            Invoker<Runnable> invoker = new TripleProtocol().refer(Runnable.class, url);\n            Assertions.assertTrue(invoker.isAvailable());\n            invoker.destroy();\n            Assertions.assertFalse(invoker.isAvailable());\n        } finally {\n            server.close();\n        }\n    }\n\n    @Test\n    public void testUnavailableAfterReferWithoutServer() {\n        Invoker<Runnable> invoker = new TripleProtocol().refer(Runnable.class, url());\n        Assertions.assertFalse(invoker.isAvailable());\n        invoker.destroy();\n    }\n\n    private static URL url() {\n        return URL.valueOf(\"tri://127.0.0.1:\" + NetUtils.getAvailablePort() + \"/\" + Runnable.class.getName());\n    }\n}\n"
}
~~~

**Result 9**

~~~
Created dubbo-rpc/dubbo-rpc-triple/src/test/java/org/apache/dubbo/rpc/protocol/tri/TripleProtocolTest.java. (A test file: usable by your checks, left out of the patch.)
~~~

#### 10. bash

~~~
{
 "command": "cd /testbed; mvn -o -pl dubbo-remoting/dubbo-remoting-api,dubbo-rpc/dubbo-rpc-triple -am test -Dtest='ConnectionTest,TripleProtocolTest' -DfailIfNoTests=false -Dsurefire.failIfNoSpecifiedTests=false -Dmaven.test.failure.ignore=true 2>&1 | grep -E \"Tests run|ERROR|FAIL|BUILD\" | head -40; grep -n \"NIO_EVENT_LOOP_GROUP\" -r dubbo-remoting/dubbo-remoting-api/src/main",
 "timeout_s": 1500
}
~~~

**Result 10**

~~~
exit code 0, 107.7s
[ERROR] Tests run: 10, Failures: 2, Errors: 1, Skipped: 0, Time elapsed: 27.5 s <<< FAILURE! - in org.apache.dubbo.remoting.api.ConnectionTest
[ERROR] testAvailableAfterConnectSync  Time elapsed: 5.648 s  <<< FAILURE!
[ERROR] testAvailableImmediatelyAfterCreated  Time elapsed: 4.081 s  <<< FAILURE!
[ERROR] testIsAvailableInEventLoop  Time elapsed: 4.141 s  <<< ERROR!
[ERROR] Failures:
[ERROR]   ConnectionTest.testAvailableAfterConnectSync:72->withServer:186->lambda$testAvailableAfterConnectSync$3:77 expected: not <null>
[ERROR]   ConnectionTest.testAvailableImmediatelyAfterCreated:87->withServer:186->lambda$testAvailableImmediatelyAfterCreated$4:90 expected: <true> but was: <false>
[ERROR] Errors:
[ERROR]   ConnectionTest.testIsAvailableInEventLoop:131->withServer:186->lambda$testIsAvailableInEventLoop$9:139 ? Execution
[ERROR] Tests run: 10, Failures: 2, Errors: 1, Skipped: 0
[ERROR] There are test failures.
[ERROR] Tests run: 2, Failures: 1, Errors: 0, Skipped: 0, Time elapsed: 5.642 s <<< FAILURE! - in org.apache.dubbo.rpc.protocol.tri.TripleProtocolTest
[ERROR] testAvailableAfterRefer  Time elapsed: 4.15 s  <<< FAILURE!
[ERROR] Failures:
[ERROR]   TripleProtocolTest.testAvailableAfterRefer:37 expected: <true> but was: <false>
[ERROR] Tests run: 2, Failures: 1, Errors: 0, Skipped: 0
[ERROR] There are test failures.
[INFO] BUILD SUCCESS
dubbo-remoting/dubbo-remoting-api/src/main/java/org/apache/dubbo/remoting/api/NettyEventLoopFactory.java:41:    public static final EventLoopGroup NIO_EVENT_LOOP_GROUP = eventLoopGroup(Constants.DEFAULT_IO_THREADS, "NettyClientWorker");
dubbo-remoting/dubbo-remoting-api/src/main/java/org/apache/dubbo/remoting/api/Connection.java:92:        bootstrap.group(NettyEventLoopFactory.NIO_EVENT_LOOP_GROUP)

~~~

**Assistant**

~~~
The tests reproduce both problems: the check right after `refer` fails, and the `connectSync()` race is real. Now the source fix.
~~~

#### 11. bash

~~~
cd /testbed; sed -n 60,82p dubbo-remoting/dubbo-remoting-api/src/main/java/org/apache/dubbo/remoting/api/Connection.java
~~~

**Result 11**

~~~
exit code 0, 0.2s
    private final int connectTimeout;
    private final WireProtocol protocol;
    private final Promise<Void> closeFuture;
    private final InetSocketAddress remote;
    private final AtomicBoolean closed = new AtomicBoolean(false);
    private final AtomicReference<Channel> channel = new AtomicReference<>();
    private final ChannelFuture initPromise;
    private final Bootstrap bootstrap;
    private final ConnectionListener connectionListener = new ConnectionListener();

    public Connection(URL url) {
        url = ExecutorUtil.setThreadName(url, "DubboClientHandler");
        url = url.addParameterIfAbsent(THREADPOOL_KEY, DEFAULT_CLIENT_THREADPOOL);
        this.url = url;
        this.protocol = ExtensionLoader.getExtensionLoader(WireProtocol.class).getExtension(url.getProtocol());
        this.connectTimeout = Math.max(3000, url.getPositiveParameter(Constants.CONNECT_TIMEOUT_KEY, Constants.DEFAULT_CONNECT_TIMEOUT));
        this.closeFuture = new DefaultPromise<>(GlobalEventExecutor.INSTANCE);
        this.remote = getConnectAddress();
        this.bootstrap = create();
        this.initPromise = connect();
    }

    public static Connection getConnectionFromChannel(Channel channel) {

~~~

#### 12. edit

~~~
{
 "path": "dubbo-remoting/dubbo-remoting-api/src/main/java/org/apache/dubbo/remoting/api/Connection.java",
 "old": "    private final ChannelFuture initPromise;\n",
 "new": "    /**\n     * Completed once the outcome of the first connect attempt is visible through {@link #getChannel()}. The future\n     * returned by netty can't be used for that, since it wakes up waiting threads before notifying its listeners.\n     */\n    private final Promise<Void> initPromise = new DefaultPromise<>(NettyEventLoopFactory.NIO_EVENT_LOOP_GROUP.next());\n"
}
~~~

**Result 12**

~~~
Edited dubbo-remoting/dubbo-remoting-api/src/main/java/org/apache/dubbo/remoting/api/Connection.java (1 replacement(s)).
~~~

#### 13. edit

~~~
{
 "path": "dubbo-remoting/dubbo-remoting-api/src/main/java/org/apache/dubbo/remoting/api/Connection.java",
 "old": "        this.initPromise = connect();\n",
 "new": "        connect();\n"
}
~~~

**Result 13**

~~~
Edited dubbo-remoting/dubbo-remoting-api/src/main/java/org/apache/dubbo/remoting/api/Connection.java (1 replacement(s)).
~~~

#### 14. edit

~~~
{
 "path": "dubbo-remoting/dubbo-remoting-api/src/main/java/org/apache/dubbo/remoting/api/Connection.java",
 "old": "        this.channel.set(channel);\n        channel.attr(CONNECTION).set(this);\n        if (logger.isInfoEnabled()) {\n            logger.info(String.format(\"%s connected \", this));\n        }\n    }\n\n    public void connectSync() {\n        this.initPromise.awaitUninterruptibly(this.connectTimeout);\n    }\n\n    public boolean isAvailable() {\n        final Channel channel = getChannel();",
 "new": "        channel.attr(CONNECTION).set(this);\n        // called on connect success as well as on channel active, only the first one is a new connection\n        final boolean connected = this.channel.getAndSet(channel) != channel;\n        this.initPromise.trySuccess(null);\n        if (connected && logger.isInfoEnabled()) {\n            logger.info(String.format(\"%s connected \", this));\n        }\n    }\n\n    /**\n     * Wait until the first connect attempt succeeded or failed. Returns immediately if it is already finished, or if\n     * called from an IO thread, which must not be blocked.\n     */\n    public void connectSync() {\n        if (this.initPromise.isDone() || inEventLoop()) {\n            return;\n        }\n        this.initPromise.awaitUninterruptibly(this.connectTimeout);\n    }\n\n    private static boolean inEventLoop() {\n        for (EventExecutor eventLoop : NettyEventLoopFactory.NIO_EVENT_LOOP_GROUP) {\n            if (eventLoop.inEventLoop()) {\n                return true;\n            }\n        }\n        return false;\n    }\n\n    /**\n     * Whether the connection can be used. A connection that has just been created is connecting asynchronously, so\n     * the outcome of its first connect attempt is awaited instead of reporting it as unavailable.\n     */\n    public boolean isAvailable() {\n        connectSync();\n        final Channel channel = getChannel();"
}
~~~

**Result 14**

~~~
Edited dubbo-remoting/dubbo-remoting-api/src/main/java/org/apache/dubbo/remoting/api/Connection.java (1 replacement(s)).
~~~

#### 15. edit

~~~
{
 "path": "dubbo-remoting/dubbo-remoting-api/src/main/java/org/apache/dubbo/remoting/api/Connection.java",
 "old": "        this.channel.set(null);\n    }",
 "new": "        this.channel.set(null);\n        this.initPromise.trySuccess(null);\n    }"
}
~~~

**Result 15**

~~~
Edited dubbo-remoting/dubbo-remoting-api/src/main/java/org/apache/dubbo/remoting/api/Connection.java (1 replacement(s)).
~~~

#### 16. edit

~~~
{
 "path": "dubbo-remoting/dubbo-remoting-api/src/main/java/org/apache/dubbo/remoting/api/Connection.java",
 "old": "            if (future.isSuccess()) {\n                return;\n            }\n            final Connection conn = Connection.this;\n",
 "new": "            final Connection conn = Connection.this;\n            if (future.isSuccess()) {\n                if (conn.isClosed()) {\n                    future.channel().close();\n                } else {\n                    conn.onConnected(future.channel());\n                }\n                return;\n            }\n            conn.initPromise.trySuccess(null);\n"
}
~~~

**Result 16**

~~~
Edited dubbo-remoting/dubbo-remoting-api/src/main/java/org/apache/dubbo/remoting/api/Connection.java (1 replacement(s)).
~~~

#### 17. edit

~~~
{
 "path": "dubbo-remoting/dubbo-remoting-api/src/main/java/org/apache/dubbo/remoting/api/Connection.java",
 "old": "import io.netty.util.concurrent.GlobalEventExecutor;\n",
 "new": "import io.netty.util.concurrent.EventExecutor;\nimport io.netty.util.concurrent.GlobalEventExecutor;\n"
}
~~~

**Result 17**

~~~
Edited dubbo-remoting/dubbo-remoting-api/src/main/java/org/apache/dubbo/remoting/api/Connection.java (1 replacement(s)).
~~~

#### 18. bash

~~~
{
 "command": "cd /testbed; mvn -o -pl dubbo-remoting/dubbo-remoting-api,dubbo-rpc/dubbo-rpc-triple -am test -Dtest='org.apache.dubbo.remoting.**,org.apache.dubbo.rpc.protocol.tri.**' -DfailIfNoTests=false -Dsurefire.failIfNoSpecifiedTests=false -Dmaven.test.failure.ignore=true 2>&1 | grep -E \"Tests run|ERROR|FAIL|BUILD|WARN.*checkstyle\" | head -60; git status --short; git diff -- '*main*'",
 "timeout_s": 1800
}
~~~

**Result 18**

~~~
exit code 0, 124.9s
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.423 s - in org.apache.dubbo.remoting.PerformanceServerTest
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0 s - in org.apache.dubbo.remoting.utils.PayloadDropperTest
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.893 s - in org.apache.dubbo.remoting.utils.UrlUtilsTest
[INFO] Tests run: 10, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 21.362 s - in org.apache.dubbo.remoting.api.ConnectionTest
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 1.007 s - in org.apache.dubbo.remoting.exchange.ExchangersTest
[WARNING] Tests run: 5, Failures: 0, Errors: 0, Skipped: 2, Time elapsed: 2.509 s - in org.apache.dubbo.remoting.exchange.support.DefaultFutureTest
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 2.046 s - in org.apache.dubbo.remoting.exchange.support.header.HeartBeatTaskTest
[INFO] Tests run: 27, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.444 s - in org.apache.dubbo.remoting.exchange.support.header.HeaderExchangeChannelTest
[22/12/26 06:47:04:480 UTC] main ERROR transport.AbstractCodec: Data length too large: 6, max payload: 4, channel: org.apache.dubbo.remoting.codec.AbstractMockChannel@1af05b03
[22/12/26 06:47:04:484 UTC] main ERROR transport.AbstractCodec: Data length too large: 6, max payload: 4, channel: org.apache.dubbo.remoting.codec.AbstractMockChannel@1ad777f
[22/12/26 06:47:04:524 UTC] main ERROR codec.ExchangeCodec:  [DUBBO] Data length too large: 16843009, max payload: 8388608, channel: org.apache.dubbo.remoting.codec.AbstractMockChannel@315ba14a, dubbo version: , current host: 127.0.0.2
[INFO] Tests run: 35, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.279 s - in org.apache.dubbo.remoting.codec.ExchangeCodecTest
[INFO] Tests run: 13, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.047 s - in org.apache.dubbo.remoting.codec.TelnetCodecTest
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s - in org.apache.dubbo.remoting.PerformanceClientTest
[WARNING] Tests run: 10, Failures: 0, Errors: 0, Skipped: 2, Time elapsed: 1.031 s - in org.apache.dubbo.remoting.handler.ConnectChannelHandlerTest
[INFO] Tests run: 5, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s - in org.apache.dubbo.remoting.handler.WrappedChannelHandlerTest
[INFO] Tests run: 7, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.031 s - in org.apache.dubbo.remoting.handler.HeaderExchangeHandlerTest
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0 s - in org.apache.dubbo.remoting.PerformanceClientCloseTest
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.249 s - in org.apache.dubbo.remoting.TransportersTest
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s - in org.apache.dubbo.remoting.PerformanceClientFixedTest
[22/12/26 06:47:06:090 UTC] main ERROR codec.DeprecatedTelnetCodec: Data length too large: 6, max payload: 4, channel: org.apache.dubbo.remoting.codec.AbstractMockChannel@408a247c
[22/12/26 06:47:06:096 UTC] main ERROR codec.DeprecatedTelnetCodec: Data length too large: 6, max payload: 4, channel: org.apache.dubbo.remoting.codec.AbstractMockChannel@2e6ba49a
[22/12/26 06:47:06:150 UTC] main ERROR codec.DeprecatedTelnetCodec: Data length too large: 16843009, max payload: 8388608, channel: org.apache.dubbo.remoting.codec.AbstractMockChannel@5f212d84
[INFO] Tests run: 35, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.129 s - in org.apache.dubbo.remoting.transport.codec.CodecAdapterTest
[INFO] Tests run: 50, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.24 s - in org.apache.dubbo.remoting.buffer.HeapChannelBufferTest
[INFO] Tests run: 49, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.118 s - in org.apache.dubbo.remoting.buffer.ByteBufferBackedChannelBufferTest
[INFO] Tests run: 52, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.097 s - in org.apache.dubbo.remoting.buffer.DynamicChannelBufferTest
[INFO] Tests run: 49, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.109 s - in org.apache.dubbo.remoting.buffer.DirectChannelBufferTest
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0 s - in org.apache.dubbo.remoting.buffer.ChannelBufferStreamTest
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0 s - in org.apache.dubbo.remoting.ChanelHandlerTest
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s - in org.apache.dubbo.remoting.telnet.TelnetUtilsTest
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.075 s - in org.apache.dubbo.remoting.telnet.support.ClearTelnetHandlerTest
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.034 s - in org.apache.dubbo.remoting.telnet.support.HelpTelnetHandlerTest
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.039 s - in org.apache.dubbo.remoting.telnet.support.StatusTelnetHandlerTest
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s - in org.apache.dubbo.remoting.telnet.support.ExitTelnetHandlerTest
[WARNING] Tests run: 367, Failures: 0, Errors: 0, Skipped: 4
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.09 s - in org.apache.dubbo.rpc.protocol.tri.UnaryServerStreamTest
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.246 s - in org.apache.dubbo.rpc.protocol.tri.GrpcStatusTest
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 1.455 s - in org.apache.dubbo.rpc.protocol.tri.UnaryClientStreamTest
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 4.745 s - in org.apache.dubbo.rpc.protocol.tri.TripleProtocolTest
[INFO] Tests run: 6, Failures: 0, Errors: 0, Skipped: 0
[INFO] BUILD SUCCESS
 M dubbo-remoting/dubbo-remoting-api/src/main/java/org/apache/dubbo/remoting/api/Connection.java
 M dubbo-remoting/dubbo-remoting-api/src/test/java/org/apache/dubbo/remoting/api/ConnectionTest.java
?? dubbo-rpc/dubbo-rpc-triple/src/test/java/org/apache/dubbo/rpc/protocol/tri/TripleProtocolTest.java
diff --git a/dubbo-remoting/dubbo-remoting-api/src/main/java/org/apache/dubbo/remoting/api/Connection.java b/dubbo-remoting/dubbo-remoting-api/src/main/java/org/apache/dubbo/remoting/api/Connection.java
index 3f058292d..40e68fba2 100644
--- a/dubbo-remoting/dubbo-remoting-api/src/main/java/org/apache/dubbo/remoting/api/Connection.java
+++ b/dubbo-remoting/dubbo-remoting-api/src/main/java/org/apache/dubbo/remoting/api/Connection.java
@@ -40,6 +40,7 @@ import io.netty.util.AttributeKey;
 import io.netty.util.ReferenceCountUtil;
 import io.netty.util.ReferenceCounted;
 import io.netty.util.concurrent.DefaultPromise;
+import io.netty.util.concurrent.EventExecutor;
 import io.netty.util.concurrent.GlobalEventExecutor;
 import io.netty.util.concurrent.Promise;

@@ -63,7 +64,11 @@ public class Connection extends AbstractReferenceCounted implements ReferenceCou
     private final InetSocketAddress remote;
     private final AtomicBoolean closed = new AtomicBoolean(false);
     private final AtomicReference<Channel> channel = new AtomicReference<>();
-    private final ChannelFuture initPromise;
+    /**
+     * Completed once the outcome of the first connect attempt is visible through {@link #getChannel()}. The future
+     * returned by netty can't be used for that, since it wakes up waiting threads before notifying its listeners.
+     */
+    private final Promise<Void> initPromise = new DefaultPromise<>(NettyEventLoopFactory.NIO_EVENT_LOOP_GROUP.next());
     private final Bootstrap bootstrap;
     private final ConnectionListener connectionListener = new ConnectionListener();

@@ -76,7 +81,7 @@ public class Connection extends AbstractReferenceCounted implements ReferenceCou
         this.closeFuture = new DefaultPromise<>(GlobalEventExecutor.INSTANCE);
         this.remote = getConnectAddress();
         this.bootstrap = create();
-        this.initPromise = connect();
+        connect();
     }

     public static Connection getConnectionFromChannel(Channel channel) {
@@ -148,18 +153,41 @@ public class Connection extends AbstractReferenceCounted implements ReferenceCou
     }

     public void onConnected(Channel channel) {
-        this.channel.set(channel);
         channel.attr(CONNECTION).set(this);
-        if (logger.isInfoEnabled()) {
+        // called on connect success as well as on channel active, only the first one is a new connection
+        final boolean connected = this.channel.getAndSet(channel) != channel;
+        this.initPromise.trySuccess(null);
+        if (connected && logger.isInfoEnabled()) {
             logger.info(String.format("%s connected ", this));
         }
     }

+    /**
+     * Wait until the first connect attempt succeeded or failed. Returns immediately if it is already finished, or if
+     * called from an IO thread, which must not be blocked.
+     */
     public void connectSync() {
+        if (this.initPromise.isDone() || inEventLoop()) {
+            return;
+        }
         this.initPromise.awaitUninterruptibly(this.connectTimeout);
     }

+    private static boolean inEventLoop() {
+        for (EventExecutor eventLoop : NettyEventLoopFactory.NIO_EVENT_LOOP_GROUP) {
+            if (eventLoop.inEventLoop()) {
+                return true;
+            }
+        }
+        return false;
+    }
+
+    /**
+     * Whether the connection can be used. A connection that has just been created is connecting asynchronously, so
+     * the outcome of its first connect attempt is awaited instead of reporting it as unavailable.
+     */
     public boolean isAvailable() {
+        connectSync();
         final Channel channel = getChannel();
         return channel != null && channel.isActive();
     }
@@ -197,6 +225,7 @@ public class Connection extends AbstractReferenceCounted implements ReferenceCou
             current.close();
         }
         this.channel.set(null);
+        this.initPromise.trySuccess(null);
     }

     @Override
@@ -221,10 +250,16 @@ public class Connection extends AbstractReferenceCounted implements ReferenceCou

         @Override
         public void operationComplete(ChannelFuture future) {
+            final Connection conn = Connection.this;
             if (future.isSuccess()) {
+                if (conn.isClosed()) {
+                    future.channel().close();
+                } else {
+                    conn.onConnected(future.channel());
+                }
                 return;
             }
-            final Connection conn = Connection.this;
+            conn.initPromise.trySuccess(null);
             if (conn.isClosed() || conn.refCnt() == 0) {
                 if (logger.isInfoEnabled()) {
                     logger.info(String.format("%s aborted to reconnect. %s", conn, future.cause().getMessage()));

~~~

**Assistant**

~~~
With this fix, a Triple reference is reported as available as soon as `refer` returns, provided the server is reachable. All remoting-api and triple module tests pass, including the new ones, which failed before the change for the reason in the issue.

**Causes**
- `ReferenceConfig` checks `invoker.isAvailable()` straight after `refer`, but the Triple connection is still being set up in the background. A healthy provider was therefore reported as unavailable.
- `connectSync()` could also return too early. Netty wakes threads waiting on the connect future before it runs that future's listeners. Moving `onConnected` into the listener, as the issue suggests, would narrow that gap but not close it.

**Fix (all in `Connection.java`)**
- **Listener:** `ConnectionListener.operationComplete` now calls `onConnected(...)` when the connect succeeds, as the issue proposes. If the connection was already released, it closes the channel instead.
- **First connect attempt:** `connectSync()` now waits until the channel has been stored, or until the first attempt fails or the connection is closed.
- **`isAvailable()`:** it now waits for that first attempt too, which is what fixes the error after `refer`.

**Behaviour to know about**
- `isAvailable()` can now block, but only during the first attempt and for no longer than the connect timeout, which is at least 3 seconds. A refused connection still returns false quickly.
- It never waits during later reconnects, so a dead provider won't slow down calls each time it is checked.
- Netty client IO threads never wait, because blocking them could deadlock.

I added tests to `ConnectionTest` and a new `TripleProtocolTest`. They cover availability right after creation, after `connectSync()` and after `refer`, plus concurrent callers, IO threads, no server and reconnecting.
~~~

Session completed.
