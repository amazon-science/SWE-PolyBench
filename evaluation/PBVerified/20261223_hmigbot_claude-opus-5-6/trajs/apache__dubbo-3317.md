# apache__dubbo-3317

Local evaluation result: unresolved.

Submitted patch SHA-256: `e254ecfaa0616ad0694a8bb617038936db3b09dd3d67bb3e28b04e660ae208a5`

## Submitted run

Claude Code 2.1.354 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
cd /testbed; git log --oneline | head -3; git status --short; grep -rln "MulticastSocket\|joinGroup\|preferIPv4" --include=* . | grep -v /target/ | head -30; cat dubbo-registry/dubbo-registry-multicast/src/main/java/org/apache/dubbo/registry/multicast/MulticastRegistry.java
~~~

**Result 1**

~~~
exit code 0, 1.1s
d27fb1f5a Merge pull request #3295, unregister consumer url when client destroyed (referenceconfig#destroy).
0642b3e0b use beforeEach and afterEach
bfdde7e64 Degrade some UTs in dubbo-config-spring to use junit 4.
./.git/objects/pack/pack-8f2bd91c126186be988cf3eb458f233f43329043.pack
./dubbo-remoting/dubbo-remoting-p2p/src/main/java/org/apache/dubbo/remoting/p2p/exchange/support/MulticastExchangeGroup.java
./dubbo-remoting/dubbo-remoting-p2p/src/main/java/org/apache/dubbo/remoting/p2p/support/MulticastGroup.java
./dubbo-compatible/src/test/java/org/apache/dubbo/config/ConfigTest.java
./dubbo-registry/dubbo-registry-multicast/src/main/java/org/apache/dubbo/registry/multicast/MulticastRegistry.java
./dubbo-registry/dubbo-registry-multicast/src/test/java/org/apache/dubbo/registry/multicast/MulticastRegistryTest.java
./dubbo-demo/dubbo-demo-xml/dubbo-demo-xml-provider/src/main/java/org/apache/dubbo/demo/provider/Application.java
./dubbo-demo/dubbo-demo-xml/dubbo-demo-xml-consumer/src/main/java/org/apache/dubbo/demo/consumer/Application.java
./dubbo-demo/dubbo-demo-api/dubbo-demo-api-provider/src/main/java/org/apache/dubbo/demo/provider/Application.java
./dubbo-demo/dubbo-demo-api/dubbo-demo-api-consumer/src/main/java/org/apache/dubbo/demo/consumer/Application.java
./dubbo-demo/dubbo-demo-annotation/dubbo-demo-annotation-consumer/src/main/java/org/apache/dubbo/demo/consumer/Application.java
./dubbo-demo/dubbo-demo-annotation/dubbo-demo-annotation-provider/src/main/java/org/apache/dubbo/demo/provider/Application.java
./dubbo-config/dubbo-config-api/src/test/java/org/apache/dubbo/config/ReferenceConfigTest.java
./dubbo-container/dubbo-container-api/src/main/resources/META-INF/assembly/bin/start.sh
./README.md
./pom.xml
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
package org.apache.dubbo.registry.multicast;

import org.apache.dubbo.common.Constants;
import org.apache.dubbo.common.URL;
import org.apache.dubbo.common.logger.Logger;
import org.apache.dubbo.common.logger.LoggerFactory;
import org.apache.dubbo.common.utils.ConcurrentHashSet;
import org.apache.dubbo.common.utils.ExecutorUtil;
import org.apache.dubbo.common.utils.NamedThreadFactory;
import org.apache.dubbo.common.utils.NetUtils;
import org.apache.dubbo.common.utils.UrlUtils;
import org.apache.dubbo.common.utils.CollectionUtils;
import org.apache.dubbo.registry.NotifyListener;
import org.apache.dubbo.registry.support.FailbackRegistry;

import java.io.IOException;
import java.net.DatagramPacket;
import java.net.InetAddress;
import java.net.InetSocketAddress;
import java.net.MulticastSocket;
import java.net.Socket;
import java.util.ArrayList;
import java.util.Arrays;
import java.util.HashSet;
import java.util.List;
import java.util.Map;
import java.util.Set;
import java.util.concurrent.ConcurrentHashMap;
import java.util.concurrent.ConcurrentMap;
import java.util.concurrent.Executors;
import java.util.concurrent.ScheduledExecutorService;
import java.util.concurrent.ScheduledFuture;
import java.util.concurrent.TimeUnit;

/**
 * MulticastRegistry
 */
public class MulticastRegistry extends FailbackRegistry {

    // logging output
    private static final Logger logger = LoggerFactory.getLogger(MulticastRegistry.class);

    private static final int DEFAULT_MULTICAST_PORT = 1234;

    private final InetAddress multicastAddress;

    private final MulticastSocket multicastSocket;

    private final int multicastPort;

    private final ConcurrentMap<URL, Set<URL>> received = new ConcurrentHashMap<URL, Set<URL>>();

    private final ScheduledExecutorService cleanExecutor = Executors.newScheduledThreadPool(1, new NamedThreadFactory("DubboMulticastRegistryCleanTimer", true));

    private final ScheduledFuture<?> cleanFuture;

    private final int cleanPeriod;

    private volatile boolean admin = false;

    public MulticastRegistry(URL url) {
        super(url);
        if (url.isAnyHost()) {
            throw new IllegalStateException("registry address == null");
        }
        try {
            multicastAddress = InetAddress.getByName(url.getHost());
            if (!multicastAddress.isMulticastAddress()) {
                throw new IllegalArgumentException("Invalid multicast address " + url.getHost() +
                        ", ipv4 multicast address scope: 224.0.0.0 - 239.255.255.255.");
            }
            multicastPort = url.getPort() <= 0 ? DEFAULT_MULTICAST_PORT : url.getPort();
            multicastSocket = new MulticastSocket(multicastPort);
            multicastSocket.setLoopbackMode(false);
            multicastSocket.joinGroup(multicastAddress);
            Thread thread = new Thread(new Runnable() {
                @Override
                public void run() {
                    byte[] buf = new byte[2048];
                    DatagramPacket recv = new DatagramPacket(buf, buf.length);
                    while (!multicastSocket.isClosed()) {
                        try {
                            multicastSocket.receive(recv);
                            String msg = new String(recv.getData()).trim();
                            int i = msg.indexOf('\n');

...[2227 characters omitted]...
      if (!url.getParameter(Constants.DYNAMIC_KEY, true)
                || url.getPort() <= 0
                || Constants.CONSUMER_PROTOCOL.equals(url.getProtocol())
                || Constants.ROUTE_PROTOCOL.equals(url.getProtocol())
                || Constants.OVERRIDE_PROTOCOL.equals(url.getProtocol())) {
            return false;
        }
        Socket socket = null;
        try {
            socket = new Socket(url.getHost(), url.getPort());
        } catch (Throwable e) {
            try {
                Thread.sleep(100);
            } catch (Throwable e2) {
            }
            Socket socket2 = null;
            try {
                socket2 = new Socket(url.getHost(), url.getPort());
            } catch (Throwable e2) {
                return true;
            } finally {
                if (socket2 != null) {
                    try {
                        socket2.close();
                    } catch (Throwable e2) {
                    }
                }
            }
        } finally {
            if (socket != null) {
                try {
                    socket.close();
                } catch (Throwable e) {
                }
            }
        }
        return false;
    }

    private void receive(String msg, InetSocketAddress remoteAddress) {
        if (logger.isInfoEnabled()) {
            logger.info("Receive multicast message: " + msg + " from " + remoteAddress);
        }
        if (msg.startsWith(Constants.REGISTER)) {
            URL url = URL.valueOf(msg.substring(Constants.REGISTER.length()).trim());
            registered(url);
        } else if (msg.startsWith(Constants.UNREGISTER)) {
            URL url = URL.valueOf(msg.substring(Constants.UNREGISTER.length()).trim());
            unregistered(url);
        } else if (msg.startsWith(Constants.SUBSCRIBE)) {
            URL url = URL.valueOf(msg.substring(Constants.SUBSCRIBE.length()).trim());
            Set<URL> urls = getRegistered();
            if (CollectionUtils.isNotEmpty(urls)) {
                for (URL u : urls) {
                    if (UrlUtils.isMatch(url, u)) {
                        String host = remoteAddress != null && remoteAddress.getAddress() != null
                                ? remoteAddress.getAddress().getHostAddress() : url.getIp();
                        if (url.getParameter("unicast", true) // Whether the consumer's machine has only one process
                                && !NetUtils.getLocalHost().equals(host)) { // Multiple processes in the same machine cannot be unicast with unicast or there will be only one process receiving information
                            unicast(Constants.REGISTER + " " + u.toFullString(), host);
                        } else {
                            multicast(Constants.REGISTER + " " + u.toFullString());
                        }
                    }
                }
            }
        }/* else if (msg.startsWith(UNSUBSCRIBE)) {
        }*/
    }

    private void multicast(String msg) {
        if (logger.isInfoEnabled()) {
            logger.info("Send multicast message: " + msg + " to " + multicastAddress + ":" + multicastPort);
        }
        try {
            byte[] data = (msg + "\n").getBytes();
            DatagramPacket hi = new DatagramPacket(data, data.length, multicastAddress, multicastPort);
            multicastSocket.send(hi);
        } catch (Exception e) {
            throw new IllegalStateException(e.getMessage(), e);
        }
    }

    private void unicast(String msg, String host) {
        if (logger.isInfoEnabled()) {
            logger.info("Send unicast message: " + msg + " to " + host + ":" + multicastPort);
        }
        try {
            byte[] data = (msg + "\n").getBytes();
            DatagramPacket hi = new DatagramPacket(data, data.length, InetAddress.getByName(host), multicastPort);
            multicastSocket.send(hi);
        } catch (Exception e) {
            throw new IllegalStateException(e.getMessage(), e);
        }
    }

    @Override
    public void doRegister(URL url) {
        multicast(Constants.REGISTER + " " + url.toFullString());
    }

    @Override
    public void doUnregister(URL url) {
        multicast(Constants.UNREGISTER + " " + url.toFullString());
    }

    @Override
    public void doSubscribe(URL url, NotifyListener listener) {
        if (Constants.ANY_VALUE.equals(url.getServiceInterface())) {
            admin = true;
        }
        multicast(Constants.SUBSCRIBE + " " + url.toFullString());
        synchronized (listener) {
            try {
                listener.wait(url.getParameter(Constants.TIMEOUT_KEY, Constants.DEFAULT_TIMEOUT));
            } catch (InterruptedException e) {
            }
        }
    }

    @Override
    public void doUnsubscribe(URL url, NotifyListener listener) {
        if (!Constants.ANY_VALUE.equals(url.getServiceInterface())
                && url.getParameter(Constants.REGISTER_KEY, true)) {
            unregister(url);
        }
        multicast(Constants.UNSUBSCRIBE + " " + url.toFullString());
    }

    @Override
    public boolean isAvailable() {
        try {
            return multicastSocket != null;
        } catch (Throwable t) {
            return false;
        }
    }

    /**
     * Remove the expired providers(if clean is true), leave the multicast group and close the multicast socket.
     */
    @Override
    public void destroy() {
        super.destroy();
        try {
            ExecutorUtil.cancelScheduledFuture(cleanFuture);
        } catch (Throwable t) {
            logger.warn(t.getMessage(), t);
        }
        try {
            multicastSocket.leaveGroup(multicastAddress);
            multicastSocket.close();
        } catch (Throwable t) {
            logger.warn(t.getMessage(), t);
        }
        ExecutorUtil.gracefulShutdown(cleanExecutor, cleanPeriod);
    }

    protected void registered(URL url) {
        for (Map.Entry<URL, Set<NotifyListener>> entry : getSubscribed().entrySet()) {
            URL key = entry.getKey();
            if (UrlUtils.isMatch(key, url)) {
                Set<URL> urls = received.get(key);
                if (urls == null) {
                    received.putIfAbsent(key, new ConcurrentHashSet<URL>());
                    urls = received.get(key);
                }
                urls.add(url);
                List<URL> list = toList(urls);
                for (NotifyListener listener : entry.getValue()) {
                    notify(key, listener, list);
                    synchronized (listener) {
                        listener.notify();
                    }
                }
            }
        }
    }

    protected void unregistered(URL url) {
        for (Map.Entry<URL, Set<NotifyListener>> entry : getSubscribed().entrySet()) {
            URL key = entry.getKey();
            if (UrlUtils.isMatch(key, url)) {
                Set<URL> urls = received.get(key);
                if (urls != null) {
                    urls.remove(url);
                }
                if (urls == null || urls.isEmpty()) {
                    if (urls == null) {
                        urls = new ConcurrentHashSet<URL>();
                    }
                    URL empty = url.setProtocol(Constants.EMPTY_PROTOCOL);
                    urls.add(empty);
                }
                List<URL> list = toList(urls);
                for (NotifyListener listener : entry.getValue()) {
                    notify(key, listener, list);
                }
            }
        }
    }

    protected void subscribed(URL url, NotifyListener listener) {
        List<URL> urls = lookup(url);
        notify(url, listener, urls);
    }

    private List<URL> toList(Set<URL> urls) {
        List<URL> list = new ArrayList<URL>();
        if (CollectionUtils.isNotEmpty(urls)) {
            for (URL url : urls) {
                list.add(url);
            }
        }
        return list;
    }

    @Override
    public void register(URL url) {
        super.register(url);
        registered(url);
    }

    @Override
    public void unregister(URL url) {
        super.unregister(url);
        unregistered(url);
    }

    @Override
    public void subscribe(URL url, NotifyListener listener) {
        super.subscribe(url, listener);
        subscribed(url, listener);
    }

    @Override
    public void unsubscribe(URL url, NotifyListener listener) {
        super.unsubscribe(url, listener);
        received.remove(url);
    }

    @Override
    public List<URL> lookup(URL url) {
        List<URL> urls = new ArrayList<URL>();
        Map<String, List<URL>> notifiedUrls = getNotified().get(url);
        if (notifiedUrls != null && notifiedUrls.size() > 0) {
            for (List<URL> values : notifiedUrls.values()) {
                urls.addAll(values);
            }
        }
        if (urls.isEmpty()) {
            List<URL> cacheUrls = getCacheUrls(url);
            if (CollectionUtils.isNotEmpty(cacheUrls)) {
                urls.addAll(cacheUrls);
            }
        }
        if (urls.isEmpty()) {
            for (URL u : getRegistered()) {
                if (UrlUtils.isMatch(url, u)) {
                    urls.add(u);
                }
            }
        }
        if (Constants.ANY_VALUE.equals(url.getServiceInterface())) {
            for (URL u : getSubscribed().keySet()) {
                if (UrlUtils.isMatch(url, u)) {
                    urls.add(u);
                }
            }
        }
        return urls;
    }

    public MulticastSocket getMulticastSocket() {
        return multicastSocket;
    }

    public Map<URL, Set<URL>> getReceived() {
        return received;
    }

}

~~~

#### 2. bash

~~~
cd /testbed; cat dubbo-common/src/main/java/org/apache/dubbo/common/utils/NetUtils.java; cat dubbo-common/src/test/java/org/apache/dubbo/common/utils/NetUtilsTest.java; cat dubbo-registry/dubbo-registry-multicast/src/test/java/org/apache/dubbo/registry/multicast/MulticastRegistryTest.java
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
package org.apache.dubbo.common.utils;

import org.apache.dubbo.common.Constants;
import org.apache.dubbo.common.URL;
import org.apache.dubbo.common.logger.Logger;
import org.apache.dubbo.common.logger.LoggerFactory;

import java.io.IOException;
import java.net.Inet6Address;
import java.net.InetAddress;
import java.net.InetSocketAddress;
import java.net.NetworkInterface;
import java.net.ServerSocket;
import java.net.UnknownHostException;
import java.util.Enumeration;
import java.util.Map;
import java.util.Random;
import java.util.regex.Pattern;

/**
 * IP and Port Helper for RPC
 */
public class NetUtils {

    private static final Logger logger = LoggerFactory.getLogger(NetUtils.class);
    private static final int RND_PORT_START = 30000;

    private static final int RND_PORT_RANGE = 10000;

    private static final Random RANDOM = new Random(System.currentTimeMillis());
    private static final int MIN_PORT = 0;
    private static final int MAX_PORT = 65535;
    private static final Pattern ADDRESS_PATTERN = Pattern.compile("^\\d{1,3}(\\.\\d{1,3}){3}\\:\\d{1,5}$");
    private static final Pattern LOCAL_IP_PATTERN = Pattern.compile("127(\\.\\d{1,3}){3}$");
    private static final Pattern IP_PATTERN = Pattern.compile("\\d{1,3}(\\.\\d{1,3}){3,5}$");
    private static final Map<String, String> hostNameCache = new LRUCache<String, String>(1000);
    private static volatile InetAddress LOCAL_ADDRESS = null;

    public static int getRandomPort() {
        return RND_PORT_START + RANDOM.nextInt(RND_PORT_RANGE);
    }

    public static int getAvailablePort() {
        ServerSocket ss = null;
        try {
            ss = new ServerSocket();
            ss.bind(null);
            return ss.getLocalPort();
        } catch (IOException e) {
            return getRandomPort();
        } finally {
            if (ss != null) {
                try {
                    ss.close();
                } catch (IOException e) {
                }
            }
        }
    }

    public static int getAvailablePort(int port) {
        if (port <= 0) {
            return getAvailablePort();
        }
        for (int i = port; i < MAX_PORT; i++) {
            ServerSocket ss = null;
            try {
                ss = new ServerSocket(i);
                return i;
            } catch (IOException e) {
                // continue
            } finally {
                if (ss != null) {
                    try {
                        ss.close();
                    } catch (IOException e) {
                    }
                }
            }
        }
        return port;
    }

    public static boolean isInvalidPort(int port) {
        return port <= MIN_PORT || port > MAX_PORT;
    }

    public static boolean isValidAddress(String address) {
        return ADDRESS_PATTERN.matcher(address).matches();
    }

    public static boolean isLocalHost(String host) {
        return host != null
                && (LOCAL_IP_PATTERN.matcher(host).matches()
                || host.equalsIgnoreCase(Constants.LOCALHOST_KEY));
    }

    public static boolean isAnyHost(String host) {
        return Constants.ANYHOST_VALUE.equals(host);
    }

    public static boolean isInvalidLocalHost(String host) {
        return host == null
                || host.length() == 0
                || host.equalsIgnoreCase(Constants.LOCALHOST_KEY)
                || host.equals(Constants.ANYHOST_VALUE)
                || (LOCAL_IP_PATTERN.matcher(host).matches());
    }

    public static boolean isValidLocalHost(String host) {
        return !isInvalidLocalHost(host);
    }

    public static InetSocketAddress getLocalSocketAddress(String host, int port) {
        return isInvalidLocalHost(host) ?
                new InetSocketAddress(port) : new InetSocketAddress(host, port);
    }

    static boolean isValidAddress(InetAddress address) {
        if (address == null || address.isLoopbackAddress()) {
            return false;
        }
        String name = address.getHostAddress();
        return (name != null
                && IP_PATTERN.matcher(name).matches()
                && !Constants.ANYHOST_VALUE.equals(name)
                && !Constants.LOCALHOST_VALUE.equals(name));
    }

    /**
     * Check if an ipv6 address is reachable.
     *
     * @param address the given address
     * @return true if it is reachable
     */
    static boolean isValidV6Address(Inet6Address address) {
        boolean preferIpv6 = Boolean.getBoolean("java.net.preferIPv6Addresses");
        if (!preferIpv6) {
            return false;
        }
        try {
            return address.isReachable(100);
        } catch (IOException e) {
            // ignore
        }
        return false;
    }

    /**
     * normalize the ipv6 Address, convert scope name to scope id.
     * e.g.
     * convert
     * fe80:0:0:0:894:aeec:f37d:23e1%en0
     * to
     * fe80:0:0:0:894:aeec:f37d:23e1%5
     * <p>
     * The %5 after ipv6 address is called scope id.
     * see java doc of {@link In
...[13090 characters omitted]...
ess() throws Exception {
        InetSocketAddress address = NetUtils.toAddress("localhost:1234");
        assertThat(address.getHostName(), equalTo("localhost"));
        assertThat(address.getPort(), equalTo(1234));
        address = NetUtils.toAddress("localhost");
        assertThat(address.getHostName(), equalTo("localhost"));
        assertThat(address.getPort(), equalTo(0));
    }

    @Test
    public void testToURL() throws Exception {
        String url = NetUtils.toURL("dubbo", "host", 1234, "foo");
        assertThat(url, equalTo("dubbo://host:1234/foo"));
    }

    @Test
    public void testIsValidV6Address() {
        String saved = System.getProperty("java.net.preferIPv6Addresses", "false");
        System.setProperty("java.net.preferIPv6Addresses", "true");
        InetAddress address = NetUtils.getLocalAddress();
        if (address instanceof Inet6Address) {
            assertThat(NetUtils.isValidV6Address((Inet6Address) address), equalTo(true));
        }
        System.setProperty("java.net.preferIPv6Addresses", saved);
    }

    /**
     * Mockito starts to support mocking final classes since 2.1.0
     * see https://github.com/mockito/mockito/wiki/What%27s-new-in-Mockito-2#unmockable
     * But enable it will cause other UT to fail.
     * Therefore currently disabling this UT.
     */
    @Disabled
    @Test
    public void testNormalizeV6Address() {
        Inet6Address address = mock(Inet6Address.class);
        when(address.getHostAddress()).thenReturn("fe80:0:0:0:894:aeec:f37d:23e1%en0");
        when(address.getScopeId()).thenReturn(5);
        InetAddress normalized = NetUtils.normalizeV6Address(address);
        assertThat(normalized.getHostAddress(), equalTo("fe80:0:0:0:894:aeec:f37d:23e1%5"));
    }
}/*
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
package org.apache.dubbo.registry.multicast;

import org.apache.dubbo.common.URL;
import org.apache.dubbo.common.utils.NetUtils;
import org.apache.dubbo.registry.NotifyListener;

import org.junit.jupiter.api.Assertions;
import org.junit.jupiter.api.BeforeEach;
import org.junit.jupiter.api.Test;

import java.net.MulticastSocket;
import java.util.List;
import java.util.Map;
import java.util.Set;

import static org.hamcrest.CoreMatchers.is;
import static org.junit.jupiter.api.Assertions.assertEquals;
import static org.junit.jupiter.api.Assertions.assertFalse;
import static org.hamcrest.MatcherAssert.assertThat;
import static org.junit.jupiter.api.Assertions.assertTrue;

public class MulticastRegistryTest {

    private String service = "org.apache.dubbo.test.injvmServie";
    private URL registryUrl = URL.valueOf("multicast://239.255.255.255/");
    private URL serviceUrl = URL.valueOf("dubbo://" + NetUtils.getLocalHost() + "/" + service
            + "?methods=test1,test2");
    private URL adminUrl = URL.valueOf("dubbo://" + NetUtils.getLocalHost() + "/*");
    private URL consumerUrl = URL.valueOf("subscribe://" + NetUtils.getLocalHost() + "/" + service + "?arg1=1&arg2=2");
    private MulticastRegistry registry = new MulticastRegistry(registryUrl);

    @BeforeEach
    public void setUp() {
        registry.register(serviceUrl);
    }

    /**
     * Test method for {@link org.apache.dubbo.registry.multicast.MulticastRegistry#MulticastRegistry(URL)}.
     */
    @Test
    public void testUrlError() {
        Assertions.assertThrows(IllegalStateException.class, () -> {
            URL errorUrl = URL.valueOf("multicast://mullticast/");
            new MulticastRegistry(errorUrl);
        });
    }

    /**
     * Test method for {@link org.apache.dubbo.registry.multicast.MulticastRegistry#MulticastRegistry(URL)}.
     */
    @Test
    public void testAnyHost() {
        Assertions.assertThrows(IllegalStateException.class, () -> {
            URL errorUrl = URL.valueOf("multicast://0.0.0.0/");
            new MulticastRegistry(errorUrl);
        });
    }

    /**
     * Test method for {@link org.apache.dubbo.registry.multicast.MulticastRegistry#MulticastRegistry(URL)}.
     */
    @Test
    public void testGetCustomPort() {
        int port = NetUtils.getAvailablePort();
        URL customPortUrl = URL.valueOf("multicast://239.255.255.255:" + port);
        MulticastRegistry multicastRegistry = new MulticastRegistry(customPortUrl);
        assertThat(multicastRegistry.getUrl().getPort(), is(port));
    }

    /**
     * Test method for {@link org.apache.dubbo.registry.multicast.MulticastRegistry#getRegistered()}.
     */
    @Test
    public void testRegister() {
        Set<URL> registered;
        // clear first
        registered = registry.getRegistered();
        registered.clear();

        for (int i = 0; i < 2; i++) {
            registry.register(serviceUrl);
            registered = registry.getRegistered();
            assertTrue(registered.contains(serviceUrl));
        }
        // confirm only 1 register success
        registered = registry.getRegistered();
        assertEquals(1, registered.size());
    }

    /**
     * Test method for {@link org.apache.dubbo.registry.multicast.MulticastRegistry#unregister(URL)}.
     */
    @Test
    public void testUnregister() {
        Set<URL> registered;

        // register first
        registry.register(serviceUrl);
        registered = registry.getRegistered();
        assertTrue(registered.contains(serviceUrl));

        // then unregister
        registered = registry.getRegistered();
        registry.unregister(serviceUrl);
        assertFalse(registered.contains(serviceUrl));
    }

    /**
     * Test method for
     * {@link org.apache.dubbo.registry.multicast.MulticastRegistry#subscribe(URL url, org.apache.dubbo.registry.NotifyListener)}
     * .
     */
    @Test
    public void testSubscribe() {
        // verify listener
        registry.subscribe(consumerUrl, new NotifyListener() {
            @Override
            public void notify(List<URL> urls) {
                assertEquals(serviceUrl.toFullString(), urls.get(0).toFullString());

                Map<URL, Set<NotifyListener>> subscribed = registry.getSubscribed();
                assertEquals(consumerUrl, subscribed.keySet().iterator().next());
            }
        });
    }

    /**
     * Test method for {@link org.apache.dubbo.registry.multicast.MulticastRegistry#unsubscribe(URL, NotifyListener)}
     */
    @Test
    public void testUnsubscribe() {
        // subscribe first
        registry.subscribe(consumerUrl, new NotifyListener() {
            @Override
            public void notify(List<URL> urls) {
                // do nothing
            }
        });

        // then unsubscribe
        registry.unsubscribe(consumerUrl, new NotifyListener() {
            @Override
            public void notify(List<URL> urls) {
                Map<URL, Set<NotifyListener>> subscribed = registry.getSubscribed();
                Set<NotifyListener> listeners = subscribed.get(consumerUrl);
                assertTrue(listeners.isEmpty());

                Map<URL, Set<URL>> received = registry.getReceived();
                assertTrue(received.get(consumerUrl).isEmpty());
            }
        });
    }

    /**
     * Test method for {@link MulticastRegistry#isAvailable()}
     */
    @Test
    public void testAvailability() {
        int port = NetUtils.getAvailablePort();
        MulticastRegistry registry = new MulticastRegistry(URL.valueOf("multicast://224.5.6.8:" + port));
        assertTrue(registry.isAvailable());
    }

    /**
     * Test method for {@link MulticastRegistry#destroy()}
     */
    @Test
    public void testDestroy() {
        MulticastSocket socket = registry.getMulticastSocket();
        assertFalse(socket.isClosed());

        // then destroy, the multicast socket will be closed
        registry.destroy();
        socket = registry.getMulticastSocket();
        assertTrue(socket.isClosed());
    }

    /**
     * Test method for {@link org.apache.dubbo.registry.multicast.MulticastRegistry#MulticastRegistry(URL)}
     */
    @Test
    public void testDefaultPort() {
        MulticastRegistry multicastRegistry = new MulticastRegistry(URL.valueOf("multicast://224.5.6.7"));
        try {
            MulticastSocket multicastSocket = multicastRegistry.getMulticastSocket();
            Assertions.assertEquals(1234, multicastSocket.getLocalPort());
        } finally {
            multicastRegistry.destroy();
        }
    }

    /**
     * Test method for {@link org.apache.dubbo.registry.multicast.MulticastRegistry#MulticastRegistry(URL)}
     */
    @Test
    public void testCustomedPort() {
        int port = NetUtils.getAvailablePort();
        MulticastRegistry multicastRegistry = new MulticastRegistry(URL.valueOf("multicast://224.5.6.7:" + port));
        try {
            MulticastSocket multicastSocket = multicastRegistry.getMulticastSocket();
            assertEquals(port, multicastSocket.getLocalPort());
        } finally {
            multicastRegistry.destroy();
        }
    }

}

~~~

#### 3. bash

~~~
cd /testbed; cat dubbo-remoting/dubbo-remoting-p2p/src/main/java/org/apache/dubbo/remoting/p2p/exchange/support/MulticastExchangeNetworker.java dubbo-remoting/dubbo-remoting-p2p/src/main/java/org/apache/dubbo/remoting/p2p/support/Multicast*.java; find dubbo-remoting/dubbo-remoting-p2p/src/test; git log --oneline -8 -- dubbo-registry/dubbo-registry-multicast dubbo-common/src/main/java/org/apache/dubbo/common/utils/NetUtils.java; ip addr; java -version 2>&1
~~~

**Result 3**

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
package org.apache.dubbo.remoting.p2p.exchange.support;

import org.apache.dubbo.common.URL;
import org.apache.dubbo.remoting.RemotingException;
import org.apache.dubbo.remoting.p2p.exchange.ExchangeGroup;
import org.apache.dubbo.remoting.p2p.exchange.ExchangeNetworker;

/**
 * MulticastNetworker
 */
public class MulticastExchangeNetworker implements ExchangeNetworker {

    @Override
    public ExchangeGroup lookup(URL url) throws RemotingException {
        return new MulticastExchangeGroup(url);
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
package org.apache.dubbo.remoting.p2p.support;

import org.apache.dubbo.common.URL;
import org.apache.dubbo.common.utils.StringUtils;
import org.apache.dubbo.remoting.ChannelHandler;
import org.apache.dubbo.remoting.RemotingException;
import org.apache.dubbo.remoting.p2p.Peer;

import java.io.IOException;
import java.net.DatagramPacket;
import java.net.InetAddress;
import java.net.InetSocketAddress;
import java.net.MulticastSocket;

/**
 * MulticastGroup
 */
public class MulticastGroup extends AbstractGroup {

    private static final String JOIN = "join";

    private static final String LEAVE = "leave";

    private InetAddress mutilcastAddress;

    private MulticastSocket mutilcastSocket;

    public MulticastGroup(URL url) {
        super(url);
        if (!isMulticastAddress(url.getHost())) {
            throw new IllegalArgumentException("Invalid multicast address " + url.getHost() + ", scope: 224.0.0.0 - 239.255.255.255");
        }
        try {
            mutilcastAddress = InetAddress.getByName(url.getHost());
            mutilcastSocket = new MulticastSocket(url.getPort());
            mutilcastSocket.setLoopbackMode(false);
            mutilcastSocket.joinGroup(mutilcastAddress);
            Thread thread = new Thread(new Runnable() {
                @Override
                public void run() {
                    byte[] buf = new byte[1024];
                    DatagramPacket recv = new DatagramPacket(buf, buf.length);
                    while (true) {
                        try {
                            mutilcastSocket.receive(recv);
                            MulticastGroup.this.receive(new String(recv.getData()).trim(), (InetSocketAddress) recv.getSocketAddress());
                        } catch (Exception e) {
                            logger.error(e.getMessage(), e);
                        }
                    }
                }
            }, "MulticastGroupReceiver");
            thread.setDaemon(true);
            thread.start();
        } catch (IOException e) {
            throw new IllegalStateException(e.getMessage(), e);
        }
    }

    private static boolean isMulticastAddress(String ip) {
        int i = ip.indexOf('.');
        if (i > 0) {
            String prefix = ip.substring(0, i);
            if (StringUtils.isInteger(prefix)) {
                int p = Integer.parseInt(prefix);
                return p >= 224 && p <= 239;
            }
        }
        return false;
    }

    private void send(String msg) throws RemotingException {
        DatagramPacket hi = new DatagramPacket(msg.getBytes(), msg.length(), mutilcastAddress, mutilcastSocket.getLocalPort());
        try {
            mutilcastSocket.send(hi);
        } catch (IOException e) {
            throw new IllegalStateException(e.getMessage(), e);
        }
    }

    private void receive(String msg, InetSocketAddress remoteAddress) throws RemotingException {
        if (msg.startsWith(JOIN)) {
            String url = msg.substring(JOIN.length()).trim();
            connect(URL.valueOf(url));
        } else if (msg.startsWith(LEAVE)) {
            String url = msg.substring(LEAVE.length()).trim();
            disconnect(URL.valueOf(url));
        }
    }

    @Override
    public Peer join(URL url, ChannelHandler handler) throws RemotingException {
        Peer peer = super.join(url, handler);
        send(JOIN + " " + url.toFullString());
        return peer;
    }

    @Override
    public void leave(URL url) throws RemotingException {
        super.leave(url);
        send(LEAVE + " " + url.toFullString());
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
package org.apache.dubbo.remoting.p2p.support;

import org.apache.dubbo.common.URL;
import org.apache.dubbo.remoting.RemotingException;
import org.apache.dubbo.remoting.p2p.Group;
import org.apache.dubbo.remoting.p2p.Networker;

/**
 * MulticastNetworker
 */
public class MulticastNetworker implements Networker {

    @Override
    public Group lookup(URL url) throws RemotingException {
        return new MulticastGroup(url);
    }

}
dubbo-remoting/dubbo-remoting-p2p/src/test
dubbo-remoting/dubbo-remoting-p2p/src/test/java
dubbo-remoting/dubbo-remoting-p2p/src/test/java/org
dubbo-remoting/dubbo-remoting-p2p/src/test/java/org/apache
dubbo-remoting/dubbo-remoting-p2p/src/test/java/org/apache/dubbo
dubbo-remoting/dubbo-remoting-p2p/src/test/java/org/apache/dubbo/remoting
dubbo-remoting/dubbo-remoting-p2p/src/test/java/org/apache/dubbo/remoting/p2p
dubbo-remoting/dubbo-remoting-p2p/src/test/java/org/apache/dubbo/remoting/p2p/exchange
dubbo-remoting/dubbo-remoting-p2p/src/test/java/org/apache/dubbo/remoting/p2p/exchange/support
dubbo-remoting/dubbo-remoting-p2p/src/test/java/org/apache/dubbo/remoting/p2p/exchange/support/MulticastExchangeNetworkerTest.java
dubbo-remoting/dubbo-remoting-p2p/src/test/java/org/apache/dubbo/remoting/p2p/support
dubbo-remoting/dubbo-remoting-p2p/src/test/java/org/apache/dubbo/remoting/p2p/support/MulticastNetworkerTest.java
dubbo-remoting/dubbo-remoting-p2p/src/test/java/org/apache/dubbo/remoting/p2p/support/FileNetworkerTest.java
68fa9c189 Merge branch '2.7.0-release'
de4f91b68 [maven-release-plugin] prepare for next development iteration
e4f39a3a1 [maven-release-plugin] prepare release dubbo-2.7.0
43d74b35b Qos heart (#3170)
458a4504d call the util method (#3230)
5298afdf4 Upgrade junt to junit5 (#3149)
f36bed947 Code optimization (#3118)
9d4b6cbaa Optimize retry for FailbackRegistry. (#2763)
/usr/bin/bash: line 1: ip: command not found
openjdk version "1.8.0_462"
OpenJDK Runtime Environment Corretto-8.462.08.1 (build 1.8.0_462-b08)
OpenJDK 64-Bit Server VM Corretto-8.462.08.1 (build 25.462-b08, mixed mode)

~~~

#### 4. bash

~~~
cd /testbed; sed -n 160,420p dubbo-common/src/main/java/org/apache/dubbo/common/utils/NetUtils.java; sed -n 17,60p dubbo-common/src/test/java/org/apache/dubbo/common/utils/NetUtilsTest.java
~~~

**Result 4**

~~~
exit code 0, 0.1s
            // ignore
        }
        return false;
    }

    /**
     * normalize the ipv6 Address, convert scope name to scope id.
     * e.g.
     * convert
     * fe80:0:0:0:894:aeec:f37d:23e1%en0
     * to
     * fe80:0:0:0:894:aeec:f37d:23e1%5
     * <p>
     * The %5 after ipv6 address is called scope id.
     * see java doc of {@link Inet6Address} for more details.
     *
     * @param address the input address
     * @return the normalized address, with scope id converted to int
     */
    static InetAddress normalizeV6Address(Inet6Address address) {
        String addr = address.getHostAddress();
        int i = addr.lastIndexOf('%');
        if (i > 0) {
            try {
                return InetAddress.getByName(addr.substring(0, i) + '%' + address.getScopeId());
            } catch (UnknownHostException e) {
                // ignore
                logger.debug("Unknown IPV6 address: ", e);
            }
        }
        return address;
    }

    public static String getLocalHost() {
        InetAddress address = getLocalAddress();
        return address == null ? Constants.LOCALHOST_VALUE : address.getHostAddress();
    }

    public static String filterLocalHost(String host) {
        if (host == null || host.length() == 0) {
            return host;
        }
        if (host.contains("://")) {
            URL u = URL.valueOf(host);
            if (NetUtils.isInvalidLocalHost(u.getHost())) {
                return u.setHost(NetUtils.getLocalHost()).toFullString();
            }
        } else if (host.contains(":")) {
            int i = host.lastIndexOf(':');
            if (NetUtils.isInvalidLocalHost(host.substring(0, i))) {
                return NetUtils.getLocalHost() + host.substring(i);
            }
        } else {
            if (NetUtils.isInvalidLocalHost(host)) {
                return NetUtils.getLocalHost();
            }
        }
        return host;
    }

    /**
     * Find first valid IP from local network card
     *
     * @return first valid local IP
     */
    public static InetAddress getLocalAddress() {
        if (LOCAL_ADDRESS != null) {
            return LOCAL_ADDRESS;
        }
        InetAddress localAddress = getLocalAddress0();
        LOCAL_ADDRESS = localAddress;
        return localAddress;
    }

    private static InetAddress getLocalAddress0() {
        InetAddress localAddress = null;
        try {
            localAddress = InetAddress.getLocalHost();
            if (localAddress instanceof Inet6Address) {
                Inet6Address address = (Inet6Address) localAddress;
                if (isValidV6Address(address)) {
                    return normalizeV6Address(address);
                }
            } else if (isValidAddress(localAddress)) {
                return localAddress;
            }
        } catch (Throwable e) {
            logger.warn(e);
        }
        try {
            Enumeration<NetworkInterface> interfaces = NetworkInterface.getNetworkInterfaces();
            if (null == interfaces) {
                return localAddress;
            }
            while (interfaces.hasMoreElements()) {
                try {
                    NetworkInterface network = interfaces.nextElement();
                    Enumeration<InetAddress> addresses = network.getInetAddresses();
                    while (addresses.hasMoreElements()) {
                        try {
                            InetAddress address = addresses.nextElement();
                            if (address instanceof Inet6Address) {
                                Inet6Address v6Address = (Inet6Address) address;
                                if (isValidV6Address(v6Address)) {
                                    return normalizeV6Address(v6Address);
                                }
                            } else if (isValidAddress(address)) {
                                return address;
                            }
                        } catch (Throwable e) {
                            logger.warn(e);
                        }
                    }
                } catch (Throwable e) {
                    logger.warn(e);
                }
            }
        } catch (Throwable e) {
            logger.warn(e);
        }
        return localAddress;
    }

    public static String getHostName(String address) {
        try {
            int i = address.indexOf(':');
            if (i > -1) {
                address = address.substring(0, i);
            }
            String hostname = hostNameCache.get(address);
            if (hostname != null && hostname.length() > 0) {
                return hostname;
            }
            InetAddress inetAddress = InetAddress.getByName(address);
            if (inetAddress != null) {
                hostname = inetAddress.getHostName();
                hostNameCache.put(address, hostname);
                return hostname;
            }
        } catch (Throwable e) {
            // ignore
        }
        return address;
    }

    /**
     * @param hostName
     * @return ip address or hostName if UnknownHostException
     */
    public static String getIpByHost(String hostName) {
        try {
            return InetAddress.getByName(hostName).getHostAddress();
        } catch (UnknownHostException e) {
            return hostName;
        }
    }

    public static String toAddressString(InetSocketAddress address) {
        return address.getAddress().getHostAddress() + ":" + address.getPort();
    }

    public static InetSocketAddress toAddress(String address) {
        int i = address.indexOf(':');
        String host;
        int port;
        if (i > -1) {
            host = address.substring(0, i);
            port = Integer.parseInt(address.substring(i + 1));
        } else {
            host = address;
            port = 0;
        }
        return new InetSocketAddress(host, port);
    }

    public static String toURL(String protocol, String host, int port, String path) {
        StringBuilder sb = new StringBuilder();
        sb.append(protocol).append("://");
        sb.append(host).append(':').append(port);
        if (path.charAt(0) != '/') {
            sb.append('/');
        }
        sb.append(path);
        return sb.toString();
    }

}package org.apache.dubbo.common.utils;


import org.junit.jupiter.api.Disabled;
import org.junit.jupiter.api.Test;

import java.net.Inet6Address;
import java.net.InetAddress;
import java.net.InetSocketAddress;

import static org.hamcrest.MatcherAssert.assertThat;
import static org.hamcrest.Matchers.equalTo;
import static org.hamcrest.Matchers.greaterThan;
import static org.hamcrest.Matchers.greaterThanOrEqualTo;
import static org.junit.jupiter.api.Assertions.assertEquals;
import static org.junit.jupiter.api.Assertions.assertFalse;
import static org.junit.jupiter.api.Assertions.assertNotNull;
import static org.junit.jupiter.api.Assertions.assertNull;
import static org.junit.jupiter.api.Assertions.assertTrue;
import static org.mockito.Mockito.mock;
import static org.mockito.Mockito.when;

public class NetUtilsTest {
    @Test
    public void testGetRandomPort() throws Exception {
        assertThat(NetUtils.getRandomPort(), greaterThanOrEqualTo(30000));
        assertThat(NetUtils.getRandomPort(), greaterThanOrEqualTo(30000));
        assertThat(NetUtils.getRandomPort(), greaterThanOrEqualTo(30000));
    }

    @Test
    public void testGetAvailablePort() throws Exception {
        assertThat(NetUtils.getAvailablePort(), greaterThan(0));
        assertThat(NetUtils.getAvailablePort(12345), greaterThanOrEqualTo(12345));
        assertThat(NetUtils.getAvailablePort(-1), greaterThanOrEqualTo(30000));
    }

    @Test
    public void testValidAddress() throws Exception {
        assertTrue(NetUtils.isValidAddress("10.20.130.230:20880"));
        assertFalse(NetUtils.isValidAddress("10.20.130.230"));
        assertFalse(NetUtils.isValidAddress("10.20.130.230:666666"));
    }


~~~

#### 5. bash

~~~
cd /testbed; sed -n 72,140p dubbo-registry/dubbo-registry-multicast/src/main/java/org/apache/dubbo/registry/multicast/MulticastRegistry.java; grep -rn "preferIPv4" --include=*.java --include=*.md --include=pom.xml --include=*.sh . ; for t in $(find dubbo-remoting/dubbo-remoting-p2p/src/test -name 'Multicast*'); do sed -n 17,200p $t; done; sed -n 17,70p dubbo-remoting/dubbo-remoting-p2p/src/main/java/org/apache/dubbo/remoting/p2p/exchange/support/MulticastExchangeGroup.java
~~~

**Result 5**

~~~
exit code 0, 0.3s

    private final int cleanPeriod;

    private volatile boolean admin = false;

    public MulticastRegistry(URL url) {
        super(url);
        if (url.isAnyHost()) {
            throw new IllegalStateException("registry address == null");
        }
        try {
            multicastAddress = InetAddress.getByName(url.getHost());
            if (!multicastAddress.isMulticastAddress()) {
                throw new IllegalArgumentException("Invalid multicast address " + url.getHost() +
                        ", ipv4 multicast address scope: 224.0.0.0 - 239.255.255.255.");
            }
            multicastPort = url.getPort() <= 0 ? DEFAULT_MULTICAST_PORT : url.getPort();
            multicastSocket = new MulticastSocket(multicastPort);
            multicastSocket.setLoopbackMode(false);
            multicastSocket.joinGroup(multicastAddress);
            Thread thread = new Thread(new Runnable() {
                @Override
                public void run() {
                    byte[] buf = new byte[2048];
                    DatagramPacket recv = new DatagramPacket(buf, buf.length);
                    while (!multicastSocket.isClosed()) {
                        try {
                            multicastSocket.receive(recv);
                            String msg = new String(recv.getData()).trim();
                            int i = msg.indexOf('\n');
                            if (i > 0) {
                                msg = msg.substring(0, i).trim();
                            }
                            MulticastRegistry.this.receive(msg, (InetSocketAddress) recv.getSocketAddress());
                            Arrays.fill(buf, (byte) 0);
                        } catch (Throwable e) {
                            if (!multicastSocket.isClosed()) {
                                logger.error(e.getMessage(), e);
                            }
                        }
                    }
                }
            }, "DubboMulticastRegistryReceiver");
            thread.setDaemon(true);
            thread.start();
        } catch (IOException e) {
            throw new IllegalStateException(e.getMessage(), e);
        }
        this.cleanPeriod = url.getParameter(Constants.SESSION_TIMEOUT_KEY, Constants.DEFAULT_SESSION_TIMEOUT);
        if (url.getParameter("clean", true)) {
            this.cleanFuture = cleanExecutor.scheduleWithFixedDelay(new Runnable() {
                @Override
                public void run() {
                    try {
                        clean(); // Remove the expired
                    } catch (Throwable t) { // Defensive fault tolerance
                        logger.error("Unexpected exception occur at clean expired provider, cause: " + t.getMessage(), t);
                    }
                }
            }, cleanPeriod, cleanPeriod, TimeUnit.MILLISECONDS);
        } else {
            this.cleanFuture = null;
        }
    }

    /**
     * Remove the expired providers, only when "clean" parameter is true.
     */
    private void clean() {
./dubbo-compatible/src/test/java/org/apache/dubbo/config/ConfigTest.java:44:        System.setProperty("java.net.preferIPv4Stack", "true");
./dubbo-demo/dubbo-demo-xml/dubbo-demo-xml-provider/src/main/java/org/apache/dubbo/demo/provider/Application.java:23:     * In order to make sure multicast registry works, need to specify '-Djava.net.preferIPv4Stack=true' before
./dubbo-demo/dubbo-demo-xml/dubbo-demo-xml-consumer/src/main/java/org/apache/dubbo/demo/consumer/Application.java:25:     * In order to make sure multicast registry works, need to specify '-Djava.net.preferIPv4Stack=true' before
./dubbo-demo/dubbo-demo-api/dubbo-demo-api-provider/src/main/java/org/apache/dubbo/demo/provider/Application.java:28:     * In order to make sure multicast registry works, need to specify '-Djava.net.preferIPv4Stack=true' before
./dubbo-demo/dubbo-demo-api/dubbo-demo-api-consumer/src/main/java/org/apache/dubbo/demo/consumer/Application.java:28:     * In order to make sure multicast registry works, need to specify '-Djava.net.preferIPv4Stack=true' before
./dubbo-demo/dubbo-demo-annotation/dubbo-demo-annotation-consumer/src/main/java/org/apache/dubbo/demo/consumer/Application.java:32:     * In order to make sure multicast registry works, need to specify '-Djava.net.preferIPv4Stack=true' before
./dubbo-demo/dubbo-demo-annotation/dubbo-demo-annotation-provider/src/main/java/org/apache/dubbo/demo/provider/Application.java:31:     * In order to make sure multicast registry works, need to specify '-Djava.net.preferIPv4Stack=true' before
./dubbo-config/dubbo-config-api/src/test/java/org/apache/dubbo/config/ReferenceConfigTest.java:67:            System.setProperty("java.net.preferIPv4Stack", "true");
./dubbo-config/dubbo-config-api/src/test/java/org/apache/dubbo/config/ReferenceConfigTest.java:73:            System.clearProperty("java.net.preferIPv4Stack");
./dubbo-config/dubbo-config-api/src/test/java/org/apache/dubbo/config/ReferenceConfigTest.java:114:            System.setProperty("java.net.preferIPv4Stack", "true");
./dubbo-config/dubbo-config-api/src/test/java/org/apache/dubbo/config/ReferenceConfigTest.java:121:            System.clearProperty("java.net.preferIPv4Stack");
./dubbo-container/dubbo-container-api/src/main/resources/META-INF/assembly/bin/start.sh:54:JAVA_OPTS=" -Djava.awt.headless=true -Djava.net.preferIPv4Stack=true "
./dubbo-container/dubbo-container-api/target/classes/META-INF/assembly/bin/start.sh:54:JAVA_OPTS=" -Djava.awt.headless=true -Djava.net.preferIPv4Stack=true "
./README.md:133:# mvn -Djava.net.preferIPv4Stack=true -Dexec.mainClass=org.apache.dubbo.demo.provider.Application exec:java
./README.md:162:# mvn -Djava.net.preferIPv4Stack=true -Dexec.mainClass=org.apache.dubbo.demo.consumer.Application exec:java
./pom.xml:102:            -Djava.net.preferIPv4Stack=true
./pom.xml:243:                    -Djava.net.preferIPv4Stack=true
package org.apache.dubbo.remoting.p2p.exchange.support;

import static org.hamcrest.CoreMatchers.instanceOf;
import static org.hamcrest.CoreMatchers.not;
import static org.hamcrest.CoreMatchers.nullValue;

import org.apache.dubbo.common.URL;
import org.apache.dubbo.common.utils.NetUtils;
import org.apache.dubbo.remoting.Channel;
import org.apache.dubbo.remoting.RemotingException;
import org.apache.dubbo.remoting.exchange.ExchangeChannel;
import org.apache.dubbo.remoting.exchange.ExchangeHandler;
import org.apache.dubbo.remoting.exchange.support.ExchangeHandlerAdapter;
import org.apache.dubbo.remoting.p2p.Group;
import org.apache.dubbo.remoting.p2p.Networkers;
import org.apache.dubbo.remoting.p2p.Peer;
import org.junit.jupiter.api.Test;

import java.util.concurrent.CompletableFuture;
import java.util.concurrent.CountDownLatch;
import java.util.concurrent.TimeUnit;

import static org.hamcrest.MatcherAssert.assertThat;
import static org.mockito.Mockito.mock;

public class MulticastExchangeNetworkerTest {
    @Test
    public void testJoin() throws RemotingException, InterruptedException {
        final String groupURL = "multicast://224.5.6.7:1234";

        MulticastExchangeNetworker multicastExchangeNetworker = new MulticastExchangeNetworker();

        final CountDownLatch countDownLatch = new CountDownLatch(1);
        Peer peer1 = multicastExchangeNetworker.lookup(URL.valueOf(groupURL))
                .join(URL.valueOf("dubbo://0.0.0.0:" + NetUtils.getAvailablePort()), new ExchangeHandlerAdapter() {
                    @Override
                    public CompletableFuture<Object> reply(ExchangeChannel channel, Object msg) throws RemotingException {
                        countDownLatch.countDown();
                        return super.reply(channel, msg);
                    }
                });
        Peer peer2 = multicastExchangeNetworker.lookup(URL.valueOf(groupURL))
                .join(URL.valueOf("dubbo://0.0.0.0:" + NetUtils.getAvailablePort()), mock(ExchangeHandler.class));

        while (true) {
            for (Channel channel : peer1.getChannels()) {
                channel.send("hello multicast exchange network!");
            }
            TimeUnit.MILLISECONDS.sleep(50);

            long count = countDownLatch.getCount();
            if (count > 0) {
                break;
            }
        }

        Group lookup = Networkers.lookup(groupURL);
        assertThat(lookup, not(nullValue()));

        assertThat(peer1, instanceOf(ExchangeServerPeer.class));

        peer1.close();
        peer2.close();
    }
}package org.apache.dubbo.remoting.p2p.support;

import org.apache.dubbo.common.utils.NetUtils;
import org.apache.dubbo.remoting.Channel;
import org.apache.dubbo.remoting.RemotingException;
import org.apache.dubbo.remoting.p2p.Group;
import org.apache.dubbo.remoting.p2p.Networkers;
import org.apache.dubbo.remoting.p2p.Peer;
import org.apache.dubbo.remoting.transport.ChannelHandlerAdapter;
import org.junit.jupiter.api.Test;

import java.util.concurrent.CountDownLatch;
import java.util.concurrent.TimeUnit;

import static org.hamcrest.CoreMatchers.not;
import static org.hamcrest.CoreMatchers.nullValue;
import static org.hamcrest.MatcherAssert.assertThat;
import static org.mockito.Mockito.mock;

public class MulticastNetworkerTest {

    @Test
    public void testJoin() throws RemotingException, InterruptedException {
        final String groupURL = "multicast://224.5.6.7:1234";
        final String peerURL = "dubbo://0.0.0.0:" + NetUtils.getAvailablePort();

        final CountDownLatch countDownLatch = new CountDownLatch(1);
        Peer peer1 = Networkers.join(groupURL, peerURL, new ChannelHandlerAdapter() {
            @Override
            public void received(Channel channel, Object message) {
                countDownLatch.countDown();
            }
        });
        Peer peer2 = Networkers.join(groupURL, "dubbo://0.0.0.0:" + NetUtils.getAvailablePort(),
                mock(ChannelHandlerAdapter.class));

        while (true) {
            long count = countDownLatch.getCount();
            if (count > 0) {
                break;
            }
            for (Channel channel : peer1.getChannels()) {
                channel.send("hello world!");
            }
            TimeUnit.MILLISECONDS.sleep(50);
        }

        Group lookup = Networkers.lookup(groupURL);
        assertThat(lookup, not(nullValue()));

        peer2.close();
        peer1.close();
    }
}package org.apache.dubbo.remoting.p2p.exchange.support;

import org.apache.dubbo.common.URL;
import org.apache.dubbo.common.utils.StringUtils;
import org.apache.dubbo.remoting.RemotingException;
import org.apache.dubbo.remoting.exchange.ExchangeHandler;
import org.apache.dubbo.remoting.p2p.exchange.ExchangePeer;

import java.io.IOException;
import java.net.DatagramPacket;
import java.net.InetAddress;
import java.net.InetSocketAddress;
import java.net.MulticastSocket;

/**
 * MulticastGroup
 */
public class MulticastExchangeGroup extends AbstractExchangeGroup {

    private static final String JOIN = "join";

    private static final String LEAVE = "leave";

    private InetAddress mutilcastAddress;

    private MulticastSocket mutilcastSocket;

    public MulticastExchangeGroup(URL url) {
        super(url);
        if (!isMulticastAddress(url.getHost())) {
            throw new IllegalArgumentException("Invalid multicast address " + url.getHost() + ", scope: 224.0.0.0 - 239.255.255.255");
        }
        try {
            mutilcastAddress = InetAddress.getByName(url.getHost());
            mutilcastSocket = new MulticastSocket(url.getPort());
            mutilcastSocket.setLoopbackMode(false);
            mutilcastSocket.joinGroup(mutilcastAddress);
            Thread thread = new Thread(new Runnable() {
                @Override
                public void run() {
                    byte[] buf = new byte[1024];
                    DatagramPacket recv = new DatagramPacket(buf, buf.length);
                    while (true) {
                        try {
                            mutilcastSocket.receive(recv);
                            MulticastExchangeGroup.this.receive(new String(recv.getData()).trim(), (InetSocketAddress) recv.getSocketAddress());
                        } catch (Exception e) {
                            logger.error(e.getMessage(), e);
                        }
                    }
                }
            }, "MulticastGroupReceiver");
            thread.setDaemon(true);
            thread.start();

~~~

#### 6. bash

~~~
cd /testbed; sed -n 90,230p dubbo-common/src/main/java/org/apache/dubbo/common/URL.java | grep -n "lastIndexOf\|indexOf\|ipv6\|IPv6" ; cat /proc/net/if_inet6 /proc/net/dev /proc/net/route; cat > /tmp/L.java <<'E'
import java.net.*;import java.util.*;
public class L{public static void main(String[] a)throws Exception{for(NetworkInterface n:Collections.list(NetworkInterface.getNetworkInterfaces()))System.out.println(n+" up="+n.isUp()+" mc="+n.supportsMulticast()+" lo="+n.isLoopback()+" "+Collections.list(n.getInetAddresses()));
for(String g:new String[]{"224.5.6.7","ff02::1","ff01::1"})try{MulticastSocket s=new MulticastSocket(0);System.out.println(s.getNetworkInterface()+" "+s.getInterface());s.joinGroup(InetAddress.getByName(g));System.out.println(g+" ok");}catch(Exception e){System.out.println(g+" "+e);}}}
E
cd /tmp && javac L.java && java -cp /tmp L; java -Djava.net.preferIPv4Stack=true -cp /tmp L
~~~

**Result 6**

~~~
exit code 1, 2.5s
105:        int i = url.indexOf("?"); // seperator between body and parameters
112:                    int j = part.indexOf('=');
122:        i = url.indexOf("://");
131:            i = url.indexOf(":/");
141:        i = url.indexOf("/");
00000000000000000000000000000001 01 80 10 80       lo
Inter-|   Receive                                                |  Transmit
 face |bytes    packets errs drop fifo frame compressed multicast|bytes    packets errs drop fifo colls carrier compressed
    lo:       0       0    0    0    0     0          0         0        0       0    0    0    0     0       0          0
Iface	Destination	Gateway 	Flags	RefCnt	Use	Metric	Mask		MTU	Window	IRTT
Note: L.java uses or overrides a deprecated API.
Note: Recompile with -Xlint:deprecation for details.
Error: A JNI error has occurred, please check your installation and try again
Exception in thread "main" java.lang.UnsupportedClassVersionError: L has been compiled by a more recent version of the Java Runtime (class file version 61.0), this version of the Java Runtime only recognizes class file versions up to 52.0
	at java.lang.ClassLoader.defineClass1(Native Method)
	at java.lang.ClassLoader.defineClass(ClassLoader.java:756)
	at java.security.SecureClassLoader.defineClass(SecureClassLoader.java:142)
	at java.net.URLClassLoader.defineClass(URLClassLoader.java:473)
	at java.net.URLClassLoader.access$100(URLClassLoader.java:74)
	at java.net.URLClassLoader$1.run(URLClassLoader.java:369)
	at java.net.URLClassLoader$1.run(URLClassLoader.java:363)
	at java.security.AccessController.doPrivileged(Native Method)
	at java.net.URLClassLoader.findClass(URLClassLoader.java:362)
	at java.lang.ClassLoader.loadClass(ClassLoader.java:418)
	at sun.misc.Launcher$AppClassLoader.loadClass(Launcher.java:352)
	at java.lang.ClassLoader.loadClass(ClassLoader.java:351)
	at sun.launcher.LauncherHelper.checkAndLoadMain(LauncherHelper.java:621)
Error: A JNI error has occurred, please check your installation and try again
Exception in thread "main" java.lang.UnsupportedClassVersionError: L has been compiled by a more recent version of the Java Runtime (class file version 61.0), this version of the Java Runtime only recognizes class file versions up to 52.0
	at java.lang.ClassLoader.defineClass1(Native Method)
	at java.lang.ClassLoader.defineClass(ClassLoader.java:756)
	at java.security.SecureClassLoader.defineClass(SecureClassLoader.java:142)
	at java.net.URLClassLoader.defineClass(URLClassLoader.java:473)
	at java.net.URLClassLoader.access$100(URLClassLoader.java:74)
	at java.net.URLClassLoader$1.run(URLClassLoader.java:369)
	at java.net.URLClassLoader$1.run(URLClassLoader.java:363)
	at java.security.AccessController.doPrivileged(Native Method)
	at java.net.URLClassLoader.findClass(URLClassLoader.java:362)
	at java.lang.ClassLoader.loadClass(ClassLoader.java:418)
	at sun.misc.Launcher$AppClassLoader.loadClass(Launcher.java:352)
	at java.lang.ClassLoader.loadClass(ClassLoader.java:351)
	at sun.launcher.LauncherHelper.checkAndLoadMain(LauncherHelper.java:621)

~~~

#### 7. bash

~~~
cd /tmp; javac -nowarn --release 8 L.java 2>&1 | grep error; java -cp /tmp L; echo ---; java -Djava.net.preferIPv4Stack=true -cp /tmp L; cd /testbed; sed -n 190,240p dubbo-common/src/main/java/org/apache/dubbo/common/URL.java; sed -n 95,110p pom.xml; sed -n 230,250p pom.xml; which javac mvn; mvn -v; echo $JAVA_HOME
~~~

#### 8. bash

~~~
{
 "command": "cd /testbed; (time mvn -o -q -pl dubbo-registry/dubbo-registry-multicast,dubbo-remoting/dubbo-remoting-p2p,dubbo-common -am -DfailIfNoTests=false -Dtest='NetUtilsTest,Multicast*Test' test) 2>&1 | tail -60",
 "timeout_s": 900
}
~~~

**Result 7**

~~~
exit code 0, 3.2s
name:lo (lo) up=true mc=false lo=true [/0:0:0:0:0:0:0:1%lo, /127.0.0.1]
name:0.0.0.0 0.0.0.0/0.0.0.0
224.5.6.7 java.net.SocketException: No such device
name:0.0.0.0 0.0.0.0/0.0.0.0
ff02::1 java.net.SocketException: No such device
name:0.0.0.0 0.0.0.0/0.0.0.0
ff01::1 java.net.SocketException: No such device
---
name:lo (lo) up=true mc=false lo=true [/127.0.0.1]
name:0.0.0.0 /0.0.0.0
224.5.6.7 java.net.SocketException: No such device
name:0.0.0.0 /0.0.0.0
ff02::1 java.net.SocketException: Invalid argument
name:0.0.0.0 /0.0.0.0
ff01::1 java.net.SocketException: Invalid argument
        String host = null;
        int port = 0;
        String path = null;
        Map<String, String> parameters = null;
        int i = url.indexOf("?"); // seperator between body and parameters
        if (i >= 0) {
            String[] parts = url.substring(i + 1).split("\\&");
            parameters = new HashMap<String, String>();
            for (String part : parts) {
                part = part.trim();
                if (part.length() > 0) {
                    int j = part.indexOf('=');
                    if (j >= 0) {
                        parameters.put(part.substring(0, j), part.substring(j + 1));
                    } else {
                        parameters.put(part, part);
                    }
                }
            }
            url = url.substring(0, i);
        }
        i = url.indexOf("://");
        if (i >= 0) {
            if (i == 0) {
                throw new IllegalStateException("url missing protocol: \"" + url + "\"");
            }
            protocol = url.substring(0, i);
            url = url.substring(i + 3);
        } else {
            // case: file:/path/to/file.txt
            i = url.indexOf(":/");
            if (i >= 0) {
                if (i == 0) {
                    throw new IllegalStateException("url missing protocol: \"" + url + "\"");
                }
                protocol = url.substring(0, i);
                url = url.substring(i + 1);
            }
        }

        i = url.indexOf("/");
        if (i >= 0) {
            path = url.substring(i + 1);
            url = url.substring(0, i);
        }
        i = url.lastIndexOf("@");
        if (i >= 0) {
            username = url.substring(0, i);
            int j = username.indexOf(":");
            if (j >= 0) {
                password = username.substring(j + 1);
        <hibernate_validator_version>5.2.4.Final</hibernate_validator_version>
        <el_api_version>2.2.4</el_api_version>
        <jaxb_api_version>2.2.7</jaxb_api_version>
        <cglib_version>2.2</cglib_version>
        <mockito_version>2.23.4</mockito_version>
        <!-- Build args -->
        <argline>-server -Xms256m -Xmx512m -XX:PermSize=64m -XX:MaxPermSize=128m -Dfile.encoding=UTF-8
            -Djava.net.preferIPv4Stack=true
        </argline>
        <skip_maven_deploy>false</skip_maven_deploy>
        <updateReleaseInfo>true</updateReleaseInfo>
        <project.build.sourceEncoding>${file_encoding}</project.build.sourceEncoding>

        <profile.name>oss</profile.name>
        <!-- for maven compiler plugin -->
        <java_source_version>1.8</java_source_version>
                    </plugin>
                </plugins>
            </build>
        </profile>
        <profile>
            <id>java8-vm-args</id>
            <activation>
                <jdk>[1.8,)</jdk>
            </activation>
            <properties>
                <!-- Build args -->
                <!-- if you run dubbo on java8+,please use these vm args -->
                <argline>-server -Xms256m -Xmx512m -XX:MetaspaceSize=64m -XX:MaxMetaspaceSize=128m -Dfile.encoding=UTF-8
                    -Djava.net.preferIPv4Stack=true
                </argline>
            </properties>
        </profile>
        <profile>
            <id>checkstyle</id>
            <activation>
                <jdk>[1.8,)</jdk>
/usr/bin/bash: line 1: which: command not found
Apache Maven 3.9.11 (3e54c93a704957b63ee3494413a2b544fd3d825b)
Maven home: /usr/local/apache-maven-3.9.11
Java version: 1.8.0_462, vendor: Amazon.com Inc., runtime: /usr/lib/jvm/java-1.8.0-amazon-corretto.x86_64/jre
Default locale: en_US, platform encoding: ANSI_X3.4-1968
OS name: "linux", version: "6.8.0-117-generic", arch: "amd64", family: "unix"
/usr/lib/jvm/java-1.8.0-amazon-corretto.x86_64/

~~~

**Result 8**

~~~
exit code 0, 14.8s
2026-12-22 01:24:34,742 INFO [org.apache.dubbo.common.logger.LoggerFactory:?] - using logger: org.apache.dubbo.common.logger.log4j.Log4jLoggerAdapter
[ERROR] Tests run: 20, Failures: 1, Errors: 0, Skipped: 1, Time elapsed: 1.735 s <<< FAILURE! - in org.apache.dubbo.common.utils.NetUtilsTest
[ERROR] testGetLocalAddress  Time elapsed: 0.046 s  <<< FAILURE!
org.opentest4j.AssertionFailedError: expected: <true> but was: <false>
	at org.apache.dubbo.common.utils.NetUtilsTest.testGetLocalAddress(NetUtilsTest.java:134)

[ERROR] Failures:
[ERROR]   NetUtilsTest.testGetLocalAddress:134 expected: <true> but was: <false>
[ERROR] Tests run: 20, Failures: 1, Errors: 0, Skipped: 1
[ERROR] Failed to execute goal org.apache.maven.plugins:maven-surefire-plugin:2.22.1:test (default-test) on project dubbo-common: There are test failures.
[ERROR]
[ERROR] Please refer to /testbed/dubbo-common/target/surefire-reports for the individual test results.
[ERROR] Please refer to dump files (if any exist) [date].dump, [date]-jvmRun[N].dump and [date].dumpstream.
[ERROR] -> [Help 1]
[ERROR]
[ERROR] To see the full stack trace of the errors, re-run Maven with the -e switch.
[ERROR] Re-run Maven using the -X switch to enable full debug logging.
[ERROR]
[ERROR] For more information about the errors and possible solutions, please read the following articles:
[ERROR] [Help 1] http://cwiki.apache.org/confluence/display/MAVEN/MojoFailureException
[ERROR]
[ERROR] After correcting the problems, you can resume the build with the command
[ERROR]   mvn <args> -rf :dubbo-common

real	0m14.648s
user	0m27.492s
sys	0m3.123s

~~~

#### 9. edit

~~~
{
 "path": "dubbo-common/src/test/java/org/apache/dubbo/common/utils/NetUtilsTest.java",
 "old": "    /**\n     * Mockito starts to support mocking final classes since 2.1.0",
 "new": "    @Test\n    public void testJoinMulticastGroup() throws Exception {\n        InetAddress group = InetAddress.getByName(\"224.5.6.7\");\n        try (MulticastSocket socket = new MulticastSocket(0)) {\n            NetUtils.joinMulticastGroup(socket, group);\n            // leaving fails when the group has not been joined\n            socket.leaveGroup(group);\n        }\n    }\n\n    @Test\n    public void testJoinMulticastGroupV6() throws Exception {\n        assumeTrue(!Boolean.getBoolean(\"java.net.preferIPv4Stack\") && hasV6Address());\n        InetAddress group = InetAddress.getByName(\"ff02::1234\");\n        try (MulticastSocket socket = new MulticastSocket(0)) {\n            NetUtils.joinMulticastGroup(socket, group);\n            socket.leaveGroup(group);\n        }\n    }\n\n    @Test\n    public void testJoinMulticastGroupKeepsUsableDefaultInterface() throws Exception {\n        try (FakeMulticastSocket socket = new FakeMulticastSocket(null)) {\n            NetUtils.joinMulticastGroup(socket, InetAddress.getByName(\"224.5.6.7\"));\n            assertEquals(1, socket.joins);\n            assertNull(socket.selected);\n        }\n    }\n\n    @Test\n    public void testJoinMulticastGroupWithUnusableDefaultInterface() throws Exception {\n        try (FakeMulticastSocket socket = new FakeMulticastSocket(Inet4Address.class)) {\n            NetUtils.joinMulticastGroup(socket, InetAddress.getByName(\"224.5.6.7\"));\n            assertTrue(socket.selected instanceof Inet4Address);\n        }\n        assumeTrue(hasV6Address());\n        try (FakeMulticastSocket socket = new FakeMulticastSocket(Inet6Address.class)) {\n            NetUtils.joinMulticastGroup(socket, InetAddress.getByName(\"ff02::1234\"));\n            assertTrue(socket.selected instanceof Inet6Address);\n        }\n    }\n\n    @Test\n    public void testJoinMulticastGroupReportsOriginalFailure() throws Exception {\n        // no interface has an address of this type, so every attempt fails\n        try (FakeMulticastSocket socket = new FakeMulticastSocket(InetAddress.class)) {\n            SocketException e = assertThrows(SocketException.class,\n                    () -> NetUtils.joinMulticastGroup(socket, InetAddress.getByName(\"224.5.6.7\")));\n            assertEquals(\"Can't assign requested address 1\", e.getMessage());\n        }\n    }\n\n    @Test\n    public void testJoinMulticastGroupWithNonMulticastAddress() throws Exception {\n        try (MulticastSocket socket = new MulticastSocket(0)) {\n            assertThrows(SocketException.class,\n                    () -> NetUtils.joinMulticastGroup(socket, InetAddress.getByName(\"127.0.0.1\")));\n        }\n    }\n\n    private static boolean hasV6Address() throws SocketException {\n        for (NetworkInterface network : Collections.list(NetworkInterface.getNetworkInterfaces())) {\n            for (InetAddress address : Collections.list(network.getInetAddresses())) {\n                if (address instanceof Inet6Address) {\n                    return true;\n                }\n            }\n        }\n        return false;\n    }\n\n    /**\n     * Refuses to join until an interface address of exactly the required type is selected, like macOS does when the\n     * default interface has no address of the group's family.\n     */\n    private static class FakeMulticastSocket extends MulticastSocket {\n        private final Class<? extends InetAddress> required;\n        private InetAddress selected;\n        private int joins;\n\n        FakeMulticastSocket(Class<? extends InetAddress> required) throws IOException {\n            super(0);\n            this.required = required;\n        }\n\n        @Override\n        public void setInterface(InetAddress address) {\n            selected = address;\n        }\n\n        @Override\n        public void joinGroup(InetAddress group) throws IOException {\n            joins++;\n            if (required != null && (selected == null || selected.getClass() != required)) {\n                throw new SocketException(\"Can't assign requested address \" + joins);\n            }\n        }\n    }\n\n    /**\n     * Mockito starts to support mocking final classes since 2.1.0"
}
~~~

**Result 9**

~~~
Edited dubbo-common/src/test/java/org/apache/dubbo/common/utils/NetUtilsTest.java (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 10. edit

~~~
{
 "path": "dubbo-common/src/test/java/org/apache/dubbo/common/utils/NetUtilsTest.java",
 "old": "import java.net.Inet6Address;\nimport java.net.InetAddress;\nimport java.net.InetSocketAddress;\n",
 "new": "import java.io.IOException;\nimport java.net.Inet4Address;\nimport java.net.Inet6Address;\nimport java.net.InetAddress;\nimport java.net.InetSocketAddress;\nimport java.net.MulticastSocket;\nimport java.net.NetworkInterface;\nimport java.net.SocketException;\nimport java.util.Collections;\n"
}
~~~

**Result 10**

~~~
Edited dubbo-common/src/test/java/org/apache/dubbo/common/utils/NetUtilsTest.java (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 11. edit

~~~
{
 "path": "dubbo-common/src/test/java/org/apache/dubbo/common/utils/NetUtilsTest.java",
 "old": "import static org.junit.jupiter.api.Assertions.assertTrue;\n",
 "new": "import static org.junit.jupiter.api.Assertions.assertThrows;\nimport static org.junit.jupiter.api.Assertions.assertTrue;\nimport static org.junit.jupiter.api.Assumptions.assumeTrue;\n"
}
~~~

**Result 11**

~~~
Edited dubbo-common/src/test/java/org/apache/dubbo/common/utils/NetUtilsTest.java (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 12. edit

~~~
{
 "path": "dubbo-registry/dubbo-registry-multicast/src/test/java/org/apache/dubbo/registry/multicast/MulticastRegistryTest.java",
 "old": "    /**\n     * Test method for {@link org.apache.dubbo.registry.multicast.MulticastRegistry#MulticastRegistry(URL)}\n     */\n    @Test\n    public void testDefaultPort() {",
 "new": "    /**\n     * A provider registered in one registry is discovered through another one in the same multicast group.\n     */\n    @Test\n    public void testDiscoverProvider() throws Exception {\n        URL groupUrl = URL.valueOf(\"multicast://224.5.6.7:\" + NetUtils.getAvailablePort());\n        MulticastRegistry providerRegistry = new MulticastRegistry(groupUrl);\n        MulticastRegistry consumerRegistry = new MulticastRegistry(groupUrl);\n        try {\n            URL provider = URL.valueOf(\"dubbo://\" + NetUtils.getLocalHost() + \":20880/\" + service);\n            URL consumer = URL.valueOf(\"consumer://\" + NetUtils.getLocalHost() + \"/\" + service);\n            CountDownLatch discovered = new CountDownLatch(1);\n            consumerRegistry.subscribe(consumer, urls -> {\n                if (urls.stream().anyMatch(url -> url.getPort() == 20880)) {\n                    discovered.countDown();\n                }\n            });\n            providerRegistry.register(provider);\n            assertTrue(discovered.await(5, TimeUnit.SECONDS));\n        } finally {\n            providerRegistry.destroy();\n            consumerRegistry.destroy();\n        }\n    }\n\n    /**\n     * Test method for {@link org.apache.dubbo.registry.multicast.MulticastRegistry#MulticastRegistry(URL)}\n     */\n    @Test\n    public void testDefaultPort() {"
}
~~~

**Result 12**

~~~
Edited dubbo-registry/dubbo-registry-multicast/src/test/java/org/apache/dubbo/registry/multicast/MulticastRegistryTest.java (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 13. edit

~~~
{
 "path": "dubbo-registry/dubbo-registry-multicast/src/test/java/org/apache/dubbo/registry/multicast/MulticastRegistryTest.java",
 "old": "import java.util.Set;\n",
 "new": "import java.util.Set;\nimport java.util.concurrent.CountDownLatch;\nimport java.util.concurrent.TimeUnit;\n"
}
~~~

**Result 13**

~~~
Edited dubbo-registry/dubbo-registry-multicast/src/test/java/org/apache/dubbo/registry/multicast/MulticastRegistryTest.java (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 14. bash

~~~
{
 "command": "cd /testbed; (time mvn -o -q -pl dubbo-registry/dubbo-registry-multicast,dubbo-remoting/dubbo-remoting-p2p -am -DfailIfNoTests=false -Dmaven.test.failure.ignore=true -Dtest='Multicast*Test' test) 2>&1 | grep -v \"^\\s*at \\|INFO\\|DEBUG\" | cut -c1-220 | tail -60; mvn -o -q -pl dubbo-common test-compile 2>&1 | grep ERROR | head -5",
 "timeout_s": 900
}
~~~

**Result 14**

~~~
exit code 0, 37.0s
[ERROR] COMPILATION ERROR :
[ERROR] /testbed/dubbo-common/src/test/java/org/apache/dubbo/common/utils/NetUtilsTest.java:[209,20] error: cannot find symbol
  symbol:   method joinMulticastGroup(MulticastSocket,InetAddress)
  location: class NetUtils
[ERROR] /testbed/dubbo-common/src/test/java/org/apache/dubbo/common/utils/NetUtilsTest.java:[220,20] error: cannot find symbol
  symbol:   method joinMulticastGroup(MulticastSocket,InetAddress)
  location: class NetUtils
[ERROR] /testbed/dubbo-common/src/test/java/org/apache/dubbo/common/utils/NetUtilsTest.java:[228,20] error: cannot find symbol
  symbol:   method joinMulticastGroup(FakeMulticastSocket,InetAddress)
  location: class NetUtils
[ERROR] /testbed/dubbo-common/src/test/java/org/apache/dubbo/common/utils/NetUtilsTest.java:[237,20] error: cannot find symbol
  symbol:   method joinMulticastGroup(FakeMulticastSocket,InetAddress)
  location: class NetUtils
[ERROR] /testbed/dubbo-common/src/test/java/org/apache/dubbo/common/utils/NetUtilsTest.java:[242,20] error: cannot find symbol
  symbol:   method joinMulticastGroup(FakeMulticastSocket,InetAddress)
  location: class NetUtils
[ERROR] /testbed/dubbo-common/src/test/java/org/apache/dubbo/common/utils/NetUtilsTest.java:[252,34] error: cannot find symbol
  symbol:   method joinMulticastGroup(FakeMulticastSocket,InetAddress)
  location: class NetUtils
[ERROR] /testbed/dubbo-common/src/test/java/org/apache/dubbo/common/utils/NetUtilsTest.java:[261,34] error: cannot find symbol
  symbol:   method joinMulticastGroup(MulticastSocket,InetAddress)
  location: class NetUtils
[ERROR] Failed to execute goal org.apache.maven.plugins:maven-compiler-plugin:3.6.0:testCompile (default-testCompile) on project dubbo-common: Compilation failure: Compilation failure:
[ERROR] /testbed/dubbo-common/src/test/java/org/apache/dubbo/common/utils/NetUtilsTest.java:[209,20] error: cannot find symbol
[ERROR]   symbol:   method joinMulticastGroup(MulticastSocket,InetAddress)
[ERROR]   location: class NetUtils
[ERROR] /testbed/dubbo-common/src/test/java/org/apache/dubbo/common/utils/NetUtilsTest.java:[220,20] error: cannot find symbol
[ERROR]   symbol:   method joinMulticastGroup(MulticastSocket,InetAddress)
[ERROR]   location: class NetUtils
[ERROR] /testbed/dubbo-common/src/test/java/org/apache/dubbo/common/utils/NetUtilsTest.java:[228,20] error: cannot find symbol
[ERROR]   symbol:   method joinMulticastGroup(FakeMulticastSocket,InetAddress)
[ERROR]   location: class NetUtils
[ERROR] /testbed/dubbo-common/src/test/java/org/apache/dubbo/common/utils/NetUtilsTest.java:[237,20] error: cannot find symbol
[ERROR]   symbol:   method joinMulticastGroup(FakeMulticastSocket,InetAddress)
[ERROR]   location: class NetUtils
[ERROR] /testbed/dubbo-common/src/test/java/org/apache/dubbo/common/utils/NetUtilsTest.java:[242,20] error: cannot find symbol
[ERROR]   symbol:   method joinMulticastGroup(FakeMulticastSocket,InetAddress)
[ERROR]   location: class NetUtils
[ERROR] /testbed/dubbo-common/src/test/java/org/apache/dubbo/common/utils/NetUtilsTest.java:[252,34] error: cannot find symbol
[ERROR]   symbol:   method joinMulticastGroup(FakeMulticastSocket,InetAddress)
[ERROR]   location: class NetUtils
[ERROR] /testbed/dubbo-common/src/test/java/org/apache/dubbo/common/utils/NetUtilsTest.java:[261,34] error: cannot find symbol
[ERROR]   symbol:   method joinMulticastGroup(MulticastSocket,InetAddress)
[ERROR]   location: class NetUtils
[ERROR] -> [Help 1]
[ERROR]
[ERROR] To see the full stack trace of the errors, re-run Maven with the -e switch.
[ERROR] Re-run Maven using the -X switch to enable full debug logging.
[ERROR]
[ERROR] For more information about the errors and possible solutions, please read the following articles:
[ERROR] [Help 1] http://cwiki.apache.org/confluence/display/MAVEN/MojoFailureException
[ERROR]
[ERROR] After correcting the problems, you can resume the build with the command
[ERROR]   mvn <args> -rf :dubbo-common

real	0m15.779s
user	0m32.464s
sys	0m3.681s
[ERROR] COMPILATION ERROR :
[ERROR] /testbed/dubbo-common/src/test/java/org/apache/dubbo/common/utils/NetUtilsTest.java:[209,20] error: cannot find symbol
[ERROR] /testbed/dubbo-common/src/test/java/org/apache/dubbo/common/utils/NetUtilsTest.java:[220,20] error: cannot find symbol
[ERROR] /testbed/dubbo-common/src/test/java/org/apache/dubbo/common/utils/NetUtilsTest.java:[228,20] error: cannot find symbol
[ERROR] /testbed/dubbo-common/src/test/java/org/apache/dubbo/common/utils/NetUtilsTest.java:[237,20] error: cannot find symbol

~~~

#### 15. edit

~~~
{
 "path": "dubbo-common/src/main/java/org/apache/dubbo/common/utils/NetUtils.java",
 "old": "        sb.append(path);\n        return sb.toString();\n    }\n",
 "new": "        sb.append(path);\n        return sb.toString();\n    }\n\n    /**\n     * Join the multicast group. If the group cannot be joined on the default network interface, e.g. because on a\n     * dual stack host the default interface has no address of the same family (IPv4 or IPv6) as the group, the interfaces\n     * which do have such an address are tried one by one. The interface used in the end is also the one the socket sends\n     * multicast packets from.\n     *\n     * @param multicastSocket  the socket which joins the group\n     * @param multicastAddress the address of the group, either IPv4 or IPv6\n     * @throws IOException if the group cannot be joined on any interface\n     */\n    public static void joinMulticastGroup(MulticastSocket multicastSocket, InetAddress multicastAddress) throws IOException {\n        try {\n            multicastSocket.joinGroup(multicastAddress);\n            return;\n        } catch (IOException e) {\n            for (InetAddress address : getMulticastInterfaceAddresses(multicastAddress instanceof Inet6Address)) {\n                try {\n                    multicastSocket.setInterface(address);\n                    multicastSocket.joinGroup(multicastAddress);\n                    logger.warn(\"Failed to join multicast group \" + multicastAddress + \" on the default network interface, cause: \"\n                            + e.getMessage() + \", joined on the interface with address \" + address + \" instead.\");\n                    return;\n                } catch (IOException e2) {\n                    e.addSuppressed(e2);\n                }\n            }\n            throw e;\n        }\n    }\n\n    /**\n     * Find one address of the given family for each active network interface, the interfaces only suitable as a last\n     * resort (loopback, or not declared as multicast capable) come last.\n     */\n    private static List<InetAddress> getMulticastInterfaceAddresses(boolean ipv6) throws SocketException {\n        List<InetAddress> preferred = new ArrayList<>();\n        List<InetAddress> others = new ArrayList<>();\n        Enumeration<NetworkInterface> interfaces = NetworkInterface.getNetworkInterfaces();\n        while (interfaces != null && interfaces.hasMoreElements()) {\n            NetworkInterface network = interfaces.nextElement();\n            if (!network.isUp()) {\n                continue;\n            }\n            Enumeration<InetAddress> addresses = network.getInetAddresses();\n            while (addresses.hasMoreElements()) {\n                InetAddress address = addresses.nextElement();\n                if (address instanceof Inet6Address == ipv6) {\n                    (network.supportsMulticast() && !network.isLoopback() ? preferred : others).add(address);\n                    break;\n                }\n            }\n        }\n        preferred.addAll(others);\n        return preferred;\n    }\n"
}
~~~

**Result 15**

~~~
Edited dubbo-common/src/main/java/org/apache/dubbo/common/utils/NetUtils.java (1 replacement(s)).
~~~

#### 16. edit

~~~
{
 "path": "dubbo-common/src/main/java/org/apache/dubbo/common/utils/NetUtils.java",
 "old": "import java.net.NetworkInterface;\nimport java.net.ServerSocket;\nimport java.net.UnknownHostException;\nimport java.util.Enumeration;\n",
 "new": "import java.net.MulticastSocket;\nimport java.net.NetworkInterface;\nimport java.net.ServerSocket;\nimport java.net.SocketException;\nimport java.net.UnknownHostException;\nimport java.util.ArrayList;\nimport java.util.Enumeration;\nimport java.util.List;\n"
}
~~~

**Result 16**

~~~
Edited dubbo-common/src/main/java/org/apache/dubbo/common/utils/NetUtils.java (1 replacement(s)).
~~~

#### 17. edit

~~~
{
 "path": "dubbo-registry/dubbo-registry-multicast/src/main/java/org/apache/dubbo/registry/multicast/MulticastRegistry.java",
 "old": "            multicastSocket.joinGroup(multicastAddress);",
 "new": "            NetUtils.joinMulticastGroup(multicastSocket, multicastAddress);"
}
~~~

**Result 17**

~~~
Edited dubbo-registry/dubbo-registry-multicast/src/main/java/org/apache/dubbo/registry/multicast/MulticastRegistry.java (1 replacement(s)).
~~~

#### 18. edit

~~~
{
 "path": "dubbo-remoting/dubbo-remoting-p2p/src/main/java/org/apache/dubbo/remoting/p2p/support/MulticastGroup.java",
 "old": "            mutilcastSocket.joinGroup(mutilcastAddress);",
 "new": "            NetUtils.joinMulticastGroup(mutilcastSocket, mutilcastAddress);"
}
~~~

**Result 18**

~~~
Edited dubbo-remoting/dubbo-remoting-p2p/src/main/java/org/apache/dubbo/remoting/p2p/support/MulticastGroup.java (1 replacement(s)).
~~~

#### 19. edit

~~~
{
 "path": "dubbo-remoting/dubbo-remoting-p2p/src/main/java/org/apache/dubbo/remoting/p2p/support/MulticastGroup.java",
 "old": "import org.apache.dubbo.common.utils.StringUtils;",
 "new": "import org.apache.dubbo.common.utils.NetUtils;\nimport org.apache.dubbo.common.utils.StringUtils;"
}
~~~

**Result 19**

~~~
Edited dubbo-remoting/dubbo-remoting-p2p/src/main/java/org/apache/dubbo/remoting/p2p/support/MulticastGroup.java (1 replacement(s)).
~~~

#### 20. edit

~~~
{
 "path": "dubbo-remoting/dubbo-remoting-p2p/src/main/java/org/apache/dubbo/remoting/p2p/exchange/support/MulticastExchangeGroup.java",
 "old": "            mutilcastSocket.joinGroup(mutilcastAddress);",
 "new": "            NetUtils.joinMulticastGroup(mutilcastSocket, mutilcastAddress);"
}
~~~

**Result 20**

~~~
Edited dubbo-remoting/dubbo-remoting-p2p/src/main/java/org/apache/dubbo/remoting/p2p/exchange/support/MulticastExchangeGroup.java (1 replacement(s)).
~~~

#### 21. edit

~~~
{
 "path": "dubbo-remoting/dubbo-remoting-p2p/src/main/java/org/apache/dubbo/remoting/p2p/exchange/support/MulticastExchangeGroup.java",
 "old": "import org.apache.dubbo.common.utils.StringUtils;",
 "new": "import org.apache.dubbo.common.utils.NetUtils;\nimport org.apache.dubbo.common.utils.StringUtils;"
}
~~~

**Result 21**

~~~
Edited dubbo-remoting/dubbo-remoting-p2p/src/main/java/org/apache/dubbo/remoting/p2p/exchange/support/MulticastExchangeGroup.java (1 replacement(s)).
~~~

#### 22. bash

~~~
{
 "command": "cd /testbed; for v in true false; do echo \"== v4stack=$v\"; mvn -o -pl dubbo-registry/dubbo-registry-multicast,dubbo-remoting/dubbo-remoting-p2p -am -DfailIfNoTests=false -Dmaven.test.failure.ignore=true \"-Dargline=-Djava.net.preferIPv4Stack=$v\" -Dtest='NetUtilsTest,Multicast*Test' test 2>&1 | grep  \"Tests run\\|ERROR\\|BUILD\\|assign\" | cut -c1-250 | head -50; done; git status --short",
 "timeout_s": 900
}
~~~

**Result 22**

~~~
exit code 0, 65.8s
== v4stack=true
2026-12-22 01:26:51,123 WARN [org.apache.dubbo.common.utils.NetUtils:joinMulticastGroup] -  [DUBBO] Failed to join multicast group /224.5.6.7 on the default network interface, cause: Can't assign requested address 1, joined on the interface with addr
[ERROR] Tests run: 26, Failures: 1, Errors: 0, Skipped: 3, Time elapsed: 1.334 s <<< FAILURE! - in org.apache.dubbo.common.utils.NetUtilsTest
[ERROR] testGetLocalAddress  Time elapsed: 0.01 s  <<< FAILURE!
[ERROR] Failures:
[ERROR]   NetUtilsTest.testGetLocalAddress:142 expected: <true> but was: <false>
[ERROR] Tests run: 26, Failures: 1, Errors: 0, Skipped: 3
[ERROR] There are test failures.
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 2.27 s - in org.apache.dubbo.remoting.p2p.exchange.support.MulticastExchangeNetworkerTest
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.133 s - in org.apache.dubbo.remoting.p2p.support.MulticastNetworkerTest
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0
[INFO] Tests run: 12, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 1.391 s - in org.apache.dubbo.registry.multicast.MulticastRegistryTest
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0 s - in org.apache.dubbo.registry.multicast.MulticastRegistryFactoryTest
[INFO] Tests run: 13, Failures: 0, Errors: 0, Skipped: 0
[INFO] BUILD SUCCESS
== v4stack=false
2026-12-22 01:27:19,344 WARN [org.apache.dubbo.common.utils.NetUtils:joinMulticastGroup] -  [DUBBO] Failed to join multicast group /224.5.6.7 on the default network interface, cause: Can't assign requested address 1, joined on the interface with addr
2026-12-22 01:27:19,361 WARN [org.apache.dubbo.common.utils.NetUtils:joinMulticastGroup] -  [DUBBO] Failed to join multicast group /ff02:0:0:0:0:0:0:1234 on the default network interface, cause: Can't assign requested address 1, joined on the interfa
[ERROR] Tests run: 26, Failures: 1, Errors: 0, Skipped: 1, Time elapsed: 1.569 s <<< FAILURE! - in org.apache.dubbo.common.utils.NetUtilsTest
[ERROR] testGetLocalAddress  Time elapsed: 0.039 s  <<< FAILURE!
[ERROR] Failures:
[ERROR]   NetUtilsTest.testGetLocalAddress:142 expected: <true> but was: <false>
[ERROR] Tests run: 26, Failures: 1, Errors: 0, Skipped: 1
[ERROR] There are test failures.
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 2.011 s - in org.apache.dubbo.remoting.p2p.exchange.support.MulticastExchangeNetworkerTest
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.161 s - in org.apache.dubbo.remoting.p2p.support.MulticastNetworkerTest
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0
[INFO] Tests run: 12, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 1.412 s - in org.apache.dubbo.registry.multicast.MulticastRegistryTest
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s - in org.apache.dubbo.registry.multicast.MulticastRegistryFactoryTest
[INFO] Tests run: 13, Failures: 0, Errors: 0, Skipped: 0
[INFO] BUILD SUCCESS
 M dubbo-common/src/main/java/org/apache/dubbo/common/utils/NetUtils.java
 M dubbo-common/src/test/java/org/apache/dubbo/common/utils/NetUtilsTest.java
 M dubbo-registry/dubbo-registry-multicast/src/main/java/org/apache/dubbo/registry/multicast/MulticastRegistry.java
 M dubbo-registry/dubbo-registry-multicast/src/test/java/org/apache/dubbo/registry/multicast/MulticastRegistryTest.java
 M dubbo-remoting/dubbo-remoting-p2p/src/main/java/org/apache/dubbo/remoting/p2p/exchange/support/MulticastExchangeGroup.java
 M dubbo-remoting/dubbo-remoting-p2p/src/main/java/org/apache/dubbo/remoting/p2p/support/MulticastGroup.java

~~~

**Assistant**

~~~
I've changed how Dubbo joins a multicast group so the provider should no longer fail with "Can't assign requested address". I couldn't run the demo on macOS. I tested on Linux, both with a simulated version of the failure and with real multicast sockets.

**Cause:** the socket joins the group on the default network interface. On a machine with both IPv4 and IPv6, that interface may have no IPv4 address, so joining an IPv4 group like `224.5.6.7` is refused. `-Djava.net.preferIPv4Stack=true` avoided this by turning IPv6 off.

**Fix:** there is a new method, `NetUtils.joinMulticastGroup(socket, address)`:
- It tries the default interface first, so setups that work today behave the same.
- If that fails, it tries each active interface that has an address of the group's type (IPv4 or IPv6). Loopback and interfaces that don't support multicast go last.
- When a fallback works, it logs a warning naming the address used. If nothing works, you get the original exception, with the other attempts attached.

`MulticastRegistry` now uses it. So do `MulticastGroup` and `MulticastExchangeGroup` in `dubbo-remoting-p2p`, which joined groups the same way.

**Tests:** I added cases for:
- the fallback, for both IPv4 and IPv6
- keeping a default interface that works
- error reporting
- one registry discovering a provider registered in another

With `preferIPv4Stack` on and off, all the multicast registry and p2p tests pass. The test container only has a loopback interface and a plain join fails there, so these runs went through the fallback for real.

`NetUtilsTest.testGetLocalAddress` fails, but it failed before my change too, because the container has no non-loopback address.

**Things to know:**
- **Loopback fallback:** a machine with no usable network now joins on loopback and logs the warning, where it used to fail at startup.
- **Docs:** the README and demo comments still recommend `-Djava.net.preferIPv4Stack=true`. I left them until someone confirms the fix on a Mac.
~~~

Session completed.
