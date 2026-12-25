# apache__dubbo-8623

Local evaluation result: resolved.

Submitted patch SHA-256: `cec409863bf7fbd459cba6209acaf3b7add09e74197b4622201d4cf3baea69e0`

## Submitted run

Claude Code 2.1.354 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
cd /testbed; git log --oneline | head -3; git status --short | head; F=$(find . -name MockInvoker.java); echo $F; cat $F; grep -rln "MockInvoker" --include=*.java .
~~~

#### 2. bash

~~~
cd /testbed; find . -name "MockInvokerTest.java" | xargs cat; git log --oneline -- $(find . -name MockInvoker.java) | head
~~~

**Result 1**

~~~
exit code 0, 1.2s
f62ca3f7 Dubbo ProviderConsumerRegTable class cause outOfMemory while no provider available exception occurs (#8522)
86b5e00b backport hessian protocol change from 2.7 (#8432)
5e68e439 Backport 2.7, lazy connection warn log (#8329)
./dubbo-rpc/dubbo-rpc-api/src/main/java/com/alibaba/dubbo/rpc/support/MockInvoker.java ./dubbo-cluster/src/test/java/com/alibaba/dubbo/rpc/cluster/router/MockInvoker.java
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
package com.alibaba.dubbo.rpc.support;

import com.alibaba.dubbo.common.Constants;
import com.alibaba.dubbo.common.URL;
import com.alibaba.dubbo.common.extension.ExtensionLoader;
import com.alibaba.dubbo.common.utils.ConfigUtils;
import com.alibaba.dubbo.common.utils.PojoUtils;
import com.alibaba.dubbo.common.utils.ReflectUtils;
import com.alibaba.dubbo.common.utils.StringUtils;
import com.alibaba.dubbo.rpc.Invocation;
import com.alibaba.dubbo.rpc.Invoker;
import com.alibaba.dubbo.rpc.ProxyFactory;
import com.alibaba.dubbo.rpc.Result;
import com.alibaba.dubbo.rpc.RpcException;
import com.alibaba.dubbo.rpc.RpcInvocation;
import com.alibaba.dubbo.rpc.RpcResult;
import com.alibaba.fastjson.JSON;

import java.lang.reflect.Constructor;
import java.lang.reflect.Type;
import java.util.List;
import java.util.Map;
import java.util.concurrent.ConcurrentHashMap;

final public class MockInvoker<T> implements Invoker<T> {
    private final static ProxyFactory proxyFactory = ExtensionLoader.getExtensionLoader(ProxyFactory.class).getAdaptiveExtension();
    private final static Map<String, Invoker<?>> mocks = new ConcurrentHashMap<String, Invoker<?>>();
    private final static Map<String, Throwable> throwables = new ConcurrentHashMap<String, Throwable>();

    private final URL url;

    public MockInvoker(URL url) {
        this.url = url;
    }

    public static Object parseMockValue(String mock) throws Exception {
        return parseMockValue(mock, null);
    }

    public static Object parseMockValue(String mock, Type[] returnTypes) throws Exception {
        Object value = null;
        if ("empty".equals(mock)) {
            value = ReflectUtils.getEmptyObject(returnTypes != null && returnTypes.length > 0 ? (Class<?>) returnTypes[0] : null);
        } else if ("null".equals(mock)) {
            value = null;
        } else if ("true".equals(mock)) {
            value = true;
        } else if ("false".equals(mock)) {
            value = false;
        } else if (mock.length() >= 2 && (mock.startsWith("\"") && mock.endsWith("\"")
                || mock.startsWith("\'") && mock.endsWith("\'"))) {
            value = mock.subSequence(1, mock.length() - 1);
        } else if (returnTypes != null && returnTypes.length > 0 && returnTypes[0] == String.class) {
            value = mock;
        } else if (StringUtils.isNumeric(mock)) {
            value = JSON.parse(mock);
        } else if (mock.startsWith("{")) {
            value = JSON.parseObject(mock, Map.class);
        } else if (mock.startsWith("[")) {
            value = JSON.parseObject(mock, List.class);
        } else {
            value = mock;
        }
        if (returnTypes != null && returnTypes.length > 0) {
            value = PojoUtils.realize(value, (Class<?>) returnTypes[0], returnTypes.length > 1 ? returnTypes[1] : null);
        }
        return value;
    }

    @Override
    public Result invoke(Invocation invocation) throws RpcException {
        String mock = getUrl().getParameter(invocation.getMethodName() + "." + Constants.MOCK_KEY);
        if (invocation instanceof RpcInvocation) {
            ((RpcInvocation) invocation).setInvoker(this);
        }
        if (StringUtils.isBlank(mock)) {
            mock = getUrl().getParameter(Constants.MOCK_KEY);
        }

        if (StringUtils.isBlank(mock)) {
            throw new RpcException(new IllegalAccessException("mock can not be null. url :" + url));
        }
        mock = normalizeMock(URL.decode(mock));
        if (mock.startsWith(Constants.RETURN_PREFIX)) {
            mock = mock.substring(Constants.RETURN_PREFIX.length()).trim();
            try {
                Type[] returnTypes = RpcUtils.getReturnTypes(invocation);
                Object value = parseMockValue(mock, returnTypes);
                return new RpcResult(value);
            } catch (Exception ew) {
                throw new RpcException("mock return invoke error. method :" + invocation.getMethodName()
                        + ", mock:" + mock + ", url: " + url, ew);
            }
        } else if (mock.startsWith(Constants.THROW_PREFIX)) {
            mock = mock.substring(Constants.THROW_PREFIX.length()).trim();
            if (StringUtils.isBlank(mock)) {
                throw new RpcException("mocked exception for service degradation.");
            } else { // user customized class
                Throwable t = getThrowable(mock);
                throw new RpcException(RpcException.BIZ_EXCEPTION, t);
            }
        } else { //impl mock
            try {
                Invoker<T> invoker = getInvoker(mock);
                return invoker.invoke(invocation);
            } catch (Throwable t) {
                throw new RpcException("Failed to create mock implementation class " + mock, t);
            }
        }
    }

    public static Throwable getThrowable(String throwstr) {
        Throwable throwable = throwables.get(throwstr);
        if (throwable != null) {
            return throwable;
        }

        try {
            Throwable t;
            Class<?> bizException = ReflectUtils.forName(throwstr);
            Constructor<?> constructor;
            constructor = ReflectUtils.findConstructor(bizException, String.class);
            t = (Throwable) constructor.newInstance(new Object[]{"mocked exception for service degradation."});
            if (throwables.size() < 1000) {
                throwables.put(throwstr, t);
            }
            return t;
        } catch (Exception e) {
            throw new RpcException("mock throw error :" + throwstr + " argument error.", e);
        }
    }

    @SuppressWarnings("unchecked")
    private Invoker<T> getInvoker(String mockService) {
        Invoker<T> invoker = (Invoker<T>) mocks.get(mockService);
        if (invoker != null) {
            return invoker;
        }

        Class<T> serviceType = (Class<T>) ReflectUtils.forName(url.getServiceInterface());
        T mockObject = (T) getMockObject(mockService, serviceType);
        invoker = proxyFactory.getInvoker(mockObject, serviceType, url);
        if (mocks.size() < 10000) {
            mocks.put(mockService, invoker);
        }
        return invoker;
    }

    @SuppressWarnings("unchecked")
    public static Object getMockObject(String mockService, Class serviceType) {
        if (ConfigUtils.isDefault(mockService)) {
            mockService = serviceType.getName() + "Mock";
        }

        Class<?> mockClass = ReflectUtils.forName(mockService);
        if (!serviceType.isAssignableFrom(mockClass)) {
            throw new IllegalStateException("The mock class " + mockClass.getName() +
                    " not implement interface " + serviceType.getName());
        }

        try {
            return mockClass.newInstance();
        } catch (InstantiationException e) {
            throw new IllegalStateException("No default constructor from mock class " + mockClass.getName(), e);
        } catch (IllegalAccessException e) {
            throw new IllegalStateException(e);
        }
    }


    /**
     * Normalize mock string:
     *
     * <ol>
     * <li>return => return null</li>
     * <li>fail => default</li>
     * <li>force => default</li>
     * <li>fail:throw/return foo => throw/return foo</li>
     * <li>force:throw/return foo => throw/return foo</li>
     * </ol>
     *
     * @param mock mock string
     * @return normalized mock string
     */
    public static String normalizeMock(String mock) {
        if (mock == null) {
            return mock;
        }

        mock = mock.trim();

        if (mock.length() == 0) {
            return mock;
        }

        if (Constants.RETURN_KEY.equalsIgnoreCase(mock)) {
            return Constants.RETURN_PREFIX + "null";
        }

        if (ConfigUtils.isDefault(mock) || "fail".equalsIgnoreCase(mock) || "force".equalsIgnoreCase(mock)) {
            return "default";
        }

        if (mock.startsWith(Constants.FAIL_PREFIX)) {
            mock = mock.substring(Constants.FAIL_PREFIX.length()).trim();
        }

        if (mock.startsWith(Constants.FORCE_PREFIX)) {
            mock = mock.substring(Constants.FORCE_PREFIX.length()).trim();
        }

        if (mock.startsWith(Constants.RETURN_PREFIX) || mock.startsWith(Constants.THROW_PREFIX)) {
            mock = mock.replace('`', '"');
        }

        return mock;
    }

    @Override
    public URL getUrl() {
        return this.url;
    }

    @Override
    public boolean isAvailable() {
        return true;
    }

    @Override
    public void destroy() {
        //do nothing
    }

    @Override
    public Class<T> getInterface() {
        //FIXME
        return null;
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
package com.alibaba.dubbo.rpc.cluster.router;

import com.alibaba.dubbo.common.URL;
import com.alibaba.dubbo.rpc.Invocation;
import com.alibaba.dubbo.rpc.Invoker;
import com.alibaba.dubbo.rpc.Result;
import com.alibaba.dubbo.rpc.RpcException;

public class MockInvoker<T> implements Invoker<T> {
    private boolean available = false;
    private URL url;

    public MockInvoker() {
    }

    public MockInvoker(URL url) {
        super();
        this.url = url;
    }

    public MockInvoker(boolean available) {
        this.available = available;
    }

    @Override
    public Class<T> getInterface() {
        return null;
    }

    public URL getUrl() {
        return url;
    }

    @Override
    public boolean isAvailable() {
        return available;
    }

    public Result invoke(Invocation invocation) throws RpcException {
        return null;
    }

    @Override
    public void destroy() {
    }
}
./dubbo-rpc/dubbo-rpc-api/src/main/java/com/alibaba/dubbo/rpc/support/MockProtocol.java
./dubbo-rpc/dubbo-rpc-api/src/main/java/com/alibaba/dubbo/rpc/support/MockInvoker.java
./dubbo-rpc/dubbo-rpc-api/src/test/java/com/alibaba/dubbo/rpc/support/MyInvoker.java
./dubbo-registry/dubbo-registry-default/src/test/java/com/alibaba/dubbo/registry/dubbo/RegistryProtocolTest.java
./dubbo-config/dubbo-config-api/src/main/java/com/alibaba/dubbo/config/AbstractInterfaceConfig.java
./dubbo-config/dubbo-config-api/src/test/java/com/alibaba/dubbo/config/mock/MockInvokerListener.java
./dubbo-cluster/src/main/java/com/alibaba/dubbo/rpc/cluster/directory/AbstractDirectory.java
./dubbo-cluster/src/main/java/com/alibaba/dubbo/rpc/cluster/router/MockInvokersSelector.java
./dubbo-cluster/src/main/java/com/alibaba/dubbo/rpc/cluster/support/wrapper/MockClusterInvoker.java
./dubbo-cluster/src/test/java/com/alibaba/dubbo/rpc/cluster/router/MockInvoker.java
./dubbo-cluster/src/test/java/com/alibaba/dubbo/rpc/cluster/router/script/ScriptRouterTest.java
./dubbo-cluster/src/test/java/com/alibaba/dubbo/rpc/cluster/router/tag/TagRouterTest.java
./dubbo-cluster/src/test/java/com/alibaba/dubbo/rpc/cluster/router/condition/ConditionRouterTest.java
./dubbo-cluster/src/test/java/com/alibaba/dubbo/rpc/cluster/support/wrapper/MockClusterInvokerTest.java
./dubbo-cluster/src/test/java/com/alibaba/dubbo/rpc/cluster/support/FailoverClusterInvokerTest.java

~~~

**Result 2**

~~~
exit code 0, 0.7s
5da01b1d [DUBBO-2489] MockClusterInvoker provides local forced mock，I tested it locally, but it doesn't work (#2739)
60e3b19d Add missing @Override to classes (#1553)
c6dcb724 I18N effort for dubbo-cluster, #1114
510daffd     #1067: I18N effort for dubbo code base - dubbo-rpc (part3)
209aecfc Merge pull request #776 from chickenlj:json_to_fastjson
8c1cf589 Merge pull request #748 from mysqto:master
17619dfa Reformat code
1991ab51 删除空模块
35cde9f7 refactor package
cd32fe2e refactor package

~~~

#### 3. bash

~~~
cd /testbed; cat dubbo-cluster/src/test/java/com/alibaba/dubbo/rpc/cluster/support/wrapper/MockClusterInvokerTest.java | sed -n '17,330p'; grep -n "@Test\|class \|interface \|public void test" dubbo-cluster/src/test/java/com/alibaba/dubbo/rpc/cluster/support/wrapper/MockClusterInvokerTest.java | tail -60
~~~

**Result 3**

~~~
exit code 0, 0.6s
package com.alibaba.dubbo.rpc.cluster.support.wrapper;

import com.alibaba.dubbo.common.Constants;
import com.alibaba.dubbo.common.URL;
import com.alibaba.dubbo.common.extension.ExtensionLoader;
import com.alibaba.dubbo.rpc.Invocation;
import com.alibaba.dubbo.rpc.Invoker;
import com.alibaba.dubbo.rpc.Protocol;
import com.alibaba.dubbo.rpc.ProxyFactory;
import com.alibaba.dubbo.rpc.Result;
import com.alibaba.dubbo.rpc.RpcException;
import com.alibaba.dubbo.rpc.RpcInvocation;
import com.alibaba.dubbo.rpc.cluster.Directory;
import com.alibaba.dubbo.rpc.cluster.LoadBalance;
import com.alibaba.dubbo.rpc.cluster.directory.StaticDirectory;
import com.alibaba.dubbo.rpc.cluster.support.AbstractClusterInvoker;
import com.alibaba.dubbo.rpc.support.MockProtocol;

import junit.framework.Assert;
import org.junit.Before;
import org.junit.Test;

import java.util.ArrayList;
import java.util.Arrays;
import java.util.List;

public class MockClusterInvokerTest {

    List<Invoker<IHelloService>> invokers = new ArrayList<Invoker<IHelloService>>();

    @Before
    public void beforeMethod() {
        invokers.clear();
    }

    /**
     * Test if mock policy works fine: fail-mock
     */
    @Test
    public void testMockInvokerInvoke_normal() {
        URL url = URL.valueOf("remote://1.2.3.4/" + IHelloService.class.getName());
        url = url.addParameter(Constants.MOCK_KEY, "fail");
        Invoker<IHelloService> cluster = getClusterInvoker(url);
        URL mockUrl = URL.valueOf("mock://localhost/" + IHelloService.class.getName()
                + "?getSomething.mock=return aa");

        Protocol protocol = new MockProtocol();
        Invoker<IHelloService> mInvoker1 = protocol.refer(IHelloService.class, mockUrl);
        invokers.add(mInvoker1);

        //Configured with mock
        RpcInvocation invocation = new RpcInvocation();
        invocation.setMethodName("getSomething");
        Result ret = cluster.invoke(invocation);
        Assert.assertEquals("something", ret.getValue());

        // If no mock was configured, return null directly
        invocation = new RpcInvocation();
        invocation.setMethodName("sayHello");
        ret = cluster.invoke(invocation);
        Assert.assertEquals(null, ret.getValue());
    }

    /**
     * Test if mock policy works fine: fail-mock
     */
    @Test
    public void testMockInvokerInvoke_failmock() {
        URL url = URL.valueOf("remote://1.2.3.4/" + IHelloService.class.getName())
                .addParameter(Constants.MOCK_KEY, "fail:return null")
                .addParameter("invoke_return_error", "true");
        Invoker<IHelloService> cluster = getClusterInvoker(url);
        URL mockUrl = URL.valueOf("mock://localhost/" + IHelloService.class.getName()
                + "?getSomething.mock=return aa").addParameters(url.getParameters());

        Protocol protocol = new MockProtocol();
        Invoker<IHelloService> mInvoker1 = protocol.refer(IHelloService.class, mockUrl);
        invokers.add(mInvoker1);

        //Configured with mock
        RpcInvocation invocation = new RpcInvocation();
        invocation.setMethodName("getSomething");
        Result ret = cluster.invoke(invocation);
        Assert.assertEquals("aa", ret.getValue());

        // If no mock was configured, return null directly
        invocation = new RpcInvocation();
        invocation.setMethodName("getSomething2");
        ret = cluster.invoke(invocation);
        Assert.assertEquals(null, ret.getValue());

        // If no mock was configured, return null directly
        invocation = new RpcInvocation();
        invocation.setMethodName("sayHello");
        ret = cluster.invoke(invocation);
        Assert.assertEquals(null, ret.getValue());
    }


    /**
     * Test if mock policy works fine: force-mock
     */
    @Test
    public void testMockInvokerInvoke_forcemock() {
        URL url = URL.valueOf("remote://1.2.3.4/" + IHelloService.class.getName());
        url = url.addParameter(Constants.MOCK_KEY, "force:return null");
        Invoker<IHelloService> cluster = getClusterInvoker(url);
        URL mockUrl = URL.valueOf("mock://localhost/" + IHelloService.class.getName()
                + "?getSomething.mock=return aa&getSomething3xx.mock=return xx")
                .addParameters(url.getParameters());

        Protocol protocol = new MockProtocol();
        Invoker<IHelloService> mInvoker1 = protocol.refer(IHelloService.class, mockUrl);
        invokers.add(mInvoker1);

        //Configured with mock
        RpcInvocation invocation = new RpcInvocation();
        invocation.setMethodName("getSomething");
        Result ret = cluster.invoke(invocation);
        Assert.assertEquals("aa", ret.getValue());

        // If no mock was configured, return null directly
        invocation = new RpcInvocation();
        invocation.setMethodName("getSomething2");
        ret = cluster.invoke(invocation);
        Assert.assertEquals(null, ret.getValue());

        // If no mock was configured, return null directly
        invocation = new RpcInvocation();
        invocation.setMethodName("sayHello");
        ret = cluster.invoke(invocation);
        Assert.assertEquals(null, ret.getValue());
    }

    @Test
    public void testMockInvokerInvoke_forcemock_defaultreturn() {
        URL url = URL.valueOf("remote://1.2.3.4/" + IHelloService.class.getName());
        url = url.addParameter(Constants.MOCK_KEY, "force");
        Invoker<IHelloService> cluster = getClusterInvoker(url);
        URL mockUrl = URL.valueOf("mock://localhost/" + IHelloService.class.getName()
                + "?getSomething.mock=return aa&getSomething3xx.mock=return xx&sayHello.mock=return ")
                .addParameters(url.getParameters());

        Protocol protocol = new MockProtocol();
        Invoker<IHelloService> mInvoker1 = protocol.refer(IHelloService.class, mockUrl);
        invokers.add(mInvoker1);

        RpcInvocation invocation = new RpcInvocation();
        invocation.setMethodName("sayHello");
        Result ret = cluster.invoke(invocation);
        Assert.assertEquals(null, ret.getValue());
    }

    /**
     * Test if mock policy works fine: fail-mock
     */
    @Test
    public void testMockInvokerFromOverride_Invoke_Fock_someMethods() {
        URL url = URL.valueOf("remote://1.2.3.4/" + IHelloService.class.getName())
                .addParameter("getSomething.mock", "fail:return x")
                .addParameter("getSomething2.mock", "force:return y");
        Invoker<IHelloService> cluster = getClusterInvoker(url);
        //Configured with mock
        RpcInvocation invocation = new RpcInvocation();
        invocation.setMethodName("getSomething");
        Result ret = cluster.invoke(invocation);
        Assert.assertEquals("something", ret.getValue());

        // If no mock was configured, return null directly
        invocation = new RpcInvocation();
        invocation.setMethodName("getSomething2");
        ret = cluster.invoke(invocation);
        Assert.assertEquals("y", ret.getValue());

        // If no mock was configured, return null directly
        invocation = new RpcInvocation();
        invocation.setMethodName("getSomething3");
        ret = cluster.invoke(invocation);
        Assert.assertEquals("something3", ret.getValue());

        // If no mock was configured, return null directly
        invocation = new RpcInvocation();
        invocation.setMethodName("sayHello");
        ret = cluster.invoke(invocation);
        Assert.assertEquals(null, ret.getValue());
    }

    /**
     * Test if mock policy works fine: fail-mock
     */
    @Test
    public void testMockInvokerFromOverride_Invoke_Fock_WithOutDefault() {
        URL url = URL.valueOf("remote://1.2.3.4/" + IHelloService.class.getName())
                .addParameter("getSomething.mock", "fail:return x")
                .addParameter("getSomething2.mock", "force:return y")
                .addParameter("invoke_return_error", "true");
        Invoker<IHelloService> cluster = getClusterInvoker(url);
        //Configured with mock
        RpcInvocation invocation = new RpcInvocation();
        invocation.setMethodName("getSomething");
        Result ret = cluster.invoke(invocation);
        Assert.assertEquals("x", ret.getValue());

        // If no mock was configured, return null directly
        invocation = new RpcInvocation();
        invocation.setMethodName("getSomething2");
        ret = cluster.invoke(invocation);
        Assert.assertEquals("y", ret.getValue());

        // If no mock was configured, return null directly
        invocation = new RpcInvocation();
        invocation.setMethodName("getSomething3");
        try {
            ret = cluster.invoke(invocation);
            Assert.fail();
        } catch (RpcException e) {

        }
    }

    /**
     * Test if mock policy works fine: fail-mock
     */
    @Test
    public void testMockInvokerFromOverride_Invoke_Fock_WithDefault() {
        URL url = URL.valueOf("remote://1.2.3.4/" + IHelloService.class.getName())
                .addParameter("mock", "fail:return null")
                .addParameter("getSomething.mock", "fail:return x")
                .addParameter("getSomething2.mock", "force:return y")
                .addParameter("invoke_return_error", "true");
        Invoker<IHelloService> cluster = getClusterInvoker(url);
        //Configured with mock
        RpcInvocation invocation = new RpcInvocation();
        invocation.setMethodName("getSomething");
        Result ret = cluster.invoke(invocation);
        Assert.assertEquals("x", ret.getValue());

        // If no mock was configured, return null directly
        invocation = new RpcInvocation();
        invocation.setMethodName("getSomething2");
        ret = cluster.invoke(invocation);
        Assert.assertEquals("y", ret.getValue());

        // If no mock was configured, return null directly
        invocation = new RpcInvocation();
        invocation.setMethodName("getSomething3");
        ret = cluster.invoke(invocation);
        Assert.assertEquals(null, ret.getValue());

        // If no mock was configured, return null directly
        invocation = new RpcInvocation();
        invocation.setMethodName("sayHello");
        ret = cluster.invoke(invocation);
        Assert.assertEquals(null, ret.getValue());
    }

    /**
     * Test if mock policy works fine: fail-mock
     */
    @Test
    public void testMockInvokerFromOverride_Invoke_Fock_WithFailDefault() {
        URL url = URL.valueOf("remote://1.2.3.4/" + IHelloService.class.getName())
                .addParameter("mock", "fail:return z")
                .addParameter("getSomething.mock", "fail:return x")
                .addParameter("getSomething2.mock", "force:return y")
                .addParameter("invoke_return_error", "true");
        Invoker<IHelloService> cluster = getClusterInvoker(url);
        //Configured with mock
        RpcInvocation invocation = new RpcInvocation();
        invocation.setMethodName("getSomething");
        Result ret = cluster.invoke(invocation);
        Assert.assertEquals("x", ret.getValue());

        // If no mock was configured, return null directly
        invocation = new RpcInvocation();
        invocation.setMethodName("getSomething2");
        ret = cluster.invoke(invocation);
        Assert.assertEquals("y", ret.getValue());

        // If no mock was configured, return null directly
        invocation = new RpcInvocation();
        invocation.setMethodName("getSomething3");
        ret = cluster.invoke(invocation);
        Assert.assertEquals("z", ret.getValue());

        //If no mock was configured, return null directly
        invocation = new RpcInvocation();
        invocation.setMethodName("sayHello");
        ret = cluster.invoke(invocation);
        Assert.assertEquals("z", ret.getValue());
    }

    /**
     * Test if mock policy works fine: fail-mock
     */
    @Test
    public void testMockInvokerFromOverride_Invoke_Fock_WithForceDefault() {
        URL url = URL.valueOf("remote://1.2.3.4/" + IHelloService.class.getName())
                .addParameter("mock", "force:return z")
                .addParameter("getSomething.mock", "fail:return x")
                .addParameter("getSomething2.mock", "force:return y")
                .addParameter("invoke_return_error", "true");
        Invoker<IHelloService> cluster = getClusterInvoker(url);
        //Configured with mock
        RpcInvocation invocation = new RpcInvocation();
        invocation.setMethodName("getSomething");
        Result ret = cluster.invoke(invocation);
        Assert.assertEquals("x", ret.getValue());

        //If no mock was configured, return null directly
        invocation = new RpcInvocation();
        invocation.setMethodName("getSomething2");
        ret = cluster.invoke(invocation);
        Assert.assertEquals("y", ret.getValue());
43:public class MockClusterInvokerTest {
55:    @Test
56:    public void testMockInvokerInvoke_normal() {
83:    @Test
84:    public void testMockInvokerInvoke_failmock() {
119:    @Test
120:    public void testMockInvokerInvoke_forcemock() {
151:    @Test
152:    public void testMockInvokerInvoke_forcemock_defaultreturn() {
173:    @Test
174:    public void testMockInvokerFromOverride_Invoke_Fock_someMethods() {
207:    @Test
208:    public void testMockInvokerFromOverride_Invoke_Fock_WithOutDefault() {
240:    @Test
241:    public void testMockInvokerFromOverride_Invoke_Fock_WithDefault() {
276:    @Test
277:    public void testMockInvokerFromOverride_Invoke_Fock_WithFailDefault() {
312:    @Test
313:    public void testMockInvokerFromOverride_Invoke_Fock_WithForceDefault() {
348:    @Test
349:    public void testMockInvokerFromOverride_Invoke_Fock_Default() {
376:    @Test
377:    public void testMockInvokerFromOverride_Invoke_checkCompatible_return() {
402:    @Test
403:    public void testMockInvokerFromOverride_Invoke_checkCompatible_ImplMock() {
418:    @Test
419:    public void testMockInvokerFromOverride_Invoke_checkCompatible_ImplMock2() {
434:    @Test
435:    public void testMockInvokerFromOverride_Invoke_checkCompatible_ImplMock3() {
446:    @Test
447:    public void testMockInvokerFromOverride_Invoke_check_String() {
460:    @Test
461:    public void testMockInvokerFromOverride_Invoke_check_int() {
474:    @Test
475:    public void testMockInvokerFromOverride_Invoke_check_boolean() {
488:    @Test
489:    public void testMockInvokerFromOverride_Invoke_check_Boolean() {
502:    @Test
503:    public void testMockInvokerFromOverride_Invoke_check_ListString_empty() {
516:    @Test
517:    public void testMockInvokerFromOverride_Invoke_check_ListString() {
532:    @Test
533:    public void testMockInvokerFromOverride_Invoke_check_ListPojo_empty() {
546:    @Test
547:    public void testMockInvokerFromOverride_Invoke_check_ListPojo() {
562:    @Test
563:    public void testMockInvokerFromOverride_Invoke_check_ListPojo_error() {
577:    @Test
578:    public void testMockInvokerFromOverride_Invoke_force_throw() {
594:    @Test
595:    public void testMockInvokerFromOverride_Invoke_force_throwCustemException() throws Throwable {
611:    @Test
612:    public void testMockInvokerFromOverride_Invoke_force_throwCustemExceptionNotFound() {
628:    @Test
629:    public void testMockInvokerFromOverride_Invoke_mock_false() {
669:    public static interface IHelloService {
689:    public static class HelloService implements IHelloService {
727:    public static class IHelloServiceMock implements IHelloService {
769:    public static class User {

~~~

#### 4. bash

~~~
cd /testbed; tail -110 dubbo-cluster/src/test/java/com/alibaba/dubbo/rpc/cluster/support/wrapper/MockClusterInvokerTest.java; ls dubbo-rpc/dubbo-rpc-api/src/test/java/com/alibaba/dubbo/rpc/support/; grep -n "isDefault" -A4 dubbo-common/src/main/java/com/alibaba/dubbo/common/utils/ConfigUtils.java; sed -n 25,60p dubbo-rpc/dubbo-rpc-api/src/main/java/com/alibaba/dubbo/rpc/proxy/javassist/JavassistProxyFactory.java; grep -n "getServiceInterface" -A3 dubbo-common/src/main/java/com/alibaba/dubbo/common/URL.java; grep -rn "getMockObject\|normalizeMock\|isDefault(" --include=*.java . ; sed -n 40,200p dubbo-cluster/src/main/java/com/alibaba/dubbo/rpc/cluster/support/wrapper/MockClusterInvoker.java; find . -name "*Mock.java"
~~~

**Result 4**

~~~
exit code 0, 0.9s
        public String getSomething() {
            return "something";
        }

        public String getSomething2() {
            return "something2";
        }

        public String getSomething3() {
            return "something3";
        }

        public int getInt1() {
            return 1;
        }

        public boolean getBoolean1() {
            return false;
        }

        public Boolean getBoolean2() {
            return Boolean.FALSE;
        }

        public List<String> getListString() {
            return Arrays.asList(new String[]{"Tom", "Jerry"});
        }

        public List<User> getUsers() {
            return Arrays.asList(new User[]{new User(1, "Tom"), new User(2, "Jerry")});
        }

        public void sayHello() {
            System.out.println("hello prety");
        }
    }

    public static class IHelloServiceMock implements IHelloService {
        public IHelloServiceMock() {

        }

        public String getSomething() {
            return "somethingmock";
        }

        public String getSomething2() {
            return "something2mock";
        }

        public String getSomething3() {
            return "something3mock";
        }

        public List<String> getListString() {
            return Arrays.asList(new String[]{"Tommock", "Jerrymock"});
        }

        public List<User> getUsers() {
            return Arrays.asList(new User[]{new User(1, "Tommock"), new User(2, "Jerrymock")});
        }

        public int getInt1() {
            return 1;
        }

        public boolean getBoolean1() {
            return false;
        }

        public Boolean getBoolean2() {
            return Boolean.FALSE;
        }

        public void sayHello() {
            System.out.println("hello prety");
        }
    }

    public static class User {
        private int id;
        private String name;

        public User() {
        }

        public User(int id, String name) {
            super();
            this.id = id;
            this.name = name;
        }

        public int getId() {
            return id;
        }

        public void setId(int id) {
            this.id = id;
        }

        public String getName() {
            return name;
        }

        public void setName(String name) {
            this.name = name;
        }

    }
}
BlockMyInvoker.java
DemoService.java
DemoServiceImpl.java
IEcho.java
MockInvocation.java
MyInvoker.java
Person.java
RpcUtilsTest.java
Type.java
60:    public static boolean isDefault(String value) {
61-        return "true".equalsIgnoreCase(value)
62-                || "default".equalsIgnoreCase(value);
63-    }
64-
import com.alibaba.dubbo.rpc.proxy.InvokerInvocationHandler;

/**
 * JavaassistRpcProxyFactory
 */
public class JavassistProxyFactory extends AbstractProxyFactory {

    @Override
    @SuppressWarnings("unchecked")
    public <T> T getProxy(Invoker<T> invoker, Class<?>[] interfaces) {
        return (T) Proxy.getProxy(interfaces).newInstance(new InvokerInvocationHandler(invoker));
    }

    @Override
    public <T> Invoker<T> getInvoker(T proxy, Class<T> type, URL url) {
        // TODO Wrapper cannot handle this scenario correctly: the classname contains '$'
        final Wrapper wrapper = Wrapper.getWrapper(proxy.getClass().getName().indexOf('$') < 0 ? proxy.getClass() : type);
        return new AbstractProxyInvoker<T>(proxy, type, url) {
            @Override
            protected Object doInvoke(T proxy, String methodName,
                                      Class<?>[] parameterTypes,
                                      Object[] arguments) throws Throwable {
                return wrapper.invokeMethod(proxy, methodName, parameterTypes, arguments);
            }
        };
    }

}
1220:        String inf = getServiceInterface();
1221-        if (inf == null) return null;
1222-        StringBuilder buf = new StringBuilder();
1223-        String group = getParameter(Constants.GROUP_KEY);
--
1245:        return getServiceInterface();
1246-    }
1247-
1248:    public String getServiceInterface() {
1249-        return getParameter(Constants.INTERFACE_KEY, path);
1250-    }
1251-
./dubbo-rpc/dubbo-rpc-api/src/main/java/com/alibaba/dubbo/rpc/proxy/wrapper/StubProxyFactoryWrapper.java:70:                if (ConfigUtils.isDefault(stub)) {
./dubbo-rpc/dubbo-rpc-api/src/main/java/com/alibaba/dubbo/rpc/filter/AccessLogFilter.java:146:                if (ConfigUtils.isDefault(accesslog)) {
./dubbo-rpc/dubbo-rpc-api/src/main/java/com/alibaba/dubbo/rpc/support/MockInvoker.java:99:        mock = normalizeMock(URL.decode(mock));
./dubbo-rpc/dubbo-rpc-api/src/main/java/com/alibaba/dubbo/rpc/support/MockInvoker.java:157:        T mockObject = (T) getMockObject(mockService, serviceType);
./dubbo-rpc/dubbo-rpc-api/src/main/java/com/alibaba/dubbo/rpc/support/MockInvoker.java:166:    public static Object getMockObject(String mockService, Class serviceType) {
./dubbo-rpc/dubbo-rpc-api/src/main/java/com/alibaba/dubbo/rpc/support/MockInvoker.java:167:        if (ConfigUtils.isDefault(mockService)) {
./dubbo-rpc/dubbo-rpc-api/src/main/java/com/alibaba/dubbo/rpc/support/MockInvoker.java:201:    public static String normalizeMock(String mock) {
./dubbo-rpc/dubbo-rpc-api/src/main/java/com/alibaba/dubbo/rpc/support/MockInvoker.java:216:        if (ConfigUtils.isDefault(mock) || "fail".equalsIgnoreCase(mock) || "force".equalsIgnoreCase(mock)) {
./dubbo-config/dubbo-config-spring/src/main/java/com/alibaba/dubbo/config/spring/ServiceBean.java:130:                        if (config.isDefault() != null && config.isDefault().booleanValue()) {
./dubbo-config/dubbo-config-spring/src/main/java/com/alibaba/dubbo/config/spring/ServiceBean.java:140:                        if (config.isDefault() == null || config.isDefault().booleanValue()) {
./dubbo-config/dubbo-conf
...[943 characters omitted]...

./dubbo-config/dubbo-config-spring/src/main/java/com/alibaba/dubbo/config/spring/ReferenceBean.java:89:                    if (config.isDefault() == null || config.isDefault().booleanValue()) {
./dubbo-config/dubbo-config-spring/src/main/java/com/alibaba/dubbo/config/spring/ReferenceBean.java:107:                    if (config.isDefault() == null || config.isDefault().booleanValue()) {
./dubbo-config/dubbo-config-spring/src/main/java/com/alibaba/dubbo/config/spring/ReferenceBean.java:125:                    if (config.isDefault() == null || config.isDefault().booleanValue()) {
./dubbo-config/dubbo-config-spring/src/main/java/com/alibaba/dubbo/config/spring/ReferenceBean.java:144:                    if (config.isDefault() == null || config.isDefault().booleanValue()) {
./dubbo-config/dubbo-config-spring/src/main/java/com/alibaba/dubbo/config/spring/ReferenceBean.java:160:                    if (config.isDefault() == null || config.isDefault().booleanValue()) {
./dubbo-config/dubbo-config-spring/src/test/java/com/alibaba/dubbo/config/spring/context/properties/DefaultDubboConfigBinderTest.java:84:        Assert.assertEquals(isDefault, consumerConfig.isDefault());
./dubbo-config/dubbo-config-api/src/main/java/com/alibaba/dubbo/config/ServiceConfig.java:458:            if (ConfigUtils.isDefault(token)) {
./dubbo-config/dubbo-config-api/src/main/java/com/alibaba/dubbo/config/ModuleConfig.java:132:    public Boolean isDefault() {
./dubbo-config/dubbo-config-api/src/main/java/com/alibaba/dubbo/config/ConsumerConfig.java:56:    public Boolean isDefault() {
./dubbo-config/dubbo-config-api/src/main/java/com/alibaba/dubbo/config/ProviderConfig.java:118:    public Boolean isDefault() {
./dubbo-config/dubbo-config-api/src/main/java/com/alibaba/dubbo/config/RegistryConfig.java:316:    public Boolean isDefault() {
./dubbo-config/dubbo-config-api/src/main/java/com/alibaba/dubbo/config/AbstractInterfaceConfig.java:297:        String normalizedMock = MockInvoker.normalizeMock(mock);
./dubbo-config/dubbo-config-api/src/main/java/com/alibaba/dubbo/config/AbstractInterfaceConfig.java:317:            MockInvoker.getMockObject(normalizedMock, interfaceClass);
./dubbo-config/dubbo-config-api/src/main/java/com/alibaba/dubbo/config/AbstractInterfaceConfig.java:323:            Class<?> localClass = ConfigUtils.isDefault(local) ? ReflectUtils.forName(interfaceClass.getName() + "Local") : ReflectUtils.forName(local);
./dubbo-config/dubbo-config-api/src/main/java/com/alibaba/dubbo/config/AbstractInterfaceConfig.java:334:            Class<?> localClass = ConfigUtils.isDefault(stub) ? ReflectUtils.forName(interfaceClass.getName() + "Stub") : ReflectUtils.forName(stub);
./dubbo-config/dubbo-config-api/src/main/java/com/alibaba/dubbo/config/ProtocolConfig.java:425:    public Boolean isDefault() {
./dubbo-config/dubbo-config-api/src/main/java/com/alibaba/dubbo/config/ApplicationConfig.java:205:    public Boolean isDefault() {
./dubbo-config/dubbo-config-api/src/main/java/com/alibaba/dubbo/config/MonitorConfig.java:120:    public Boolean isDefault() {
./dubbo-config/dubbo-config-api/src/test/java/com/alibaba/dubbo/config/ProviderConfigTest.java:46:        assertThat(provider.isDefault(), is(true));
./dubbo-config/dubbo-config-api/src/test/java/com/alibaba/dubbo/config/RegistryConfigTest.java:173:        assertThat(registry.isDefault(), is(true));
./dubbo-config/dubbo-config-api/src/test/java/com/alibaba/dubbo/config/ModuleConfigTest.java:108:        assertThat(module.isDefault(), is(true));
./dubbo-config/dubbo-config-api/src/test/java/com/alibaba/dubbo/config/ApplicationConfigTest.java:127:        assertThat(application.isDefault(), is(true));
./dubbo-config/dubbo-config-api/src/test/java/com/alibaba/dubbo/config/ConsumerConfigTest.java:44:        assertThat(consumer.isDefault(), is(true));
./dubbo-config/dubbo-config-api/src/test/java/com/alibaba/dubbo/config/MonitorConfigTest.java:98:        assertThat(monitor.isDefault(), is(true));
./dubbo-config/dubbo-config-api/src/test/java/com/alibaba/dubbo/config/ProtocolConfigTest.java:187:        assertThat(protocol.isDefault(), is(true));
./dubbo-cluster/src/main/java/com/alibaba/dubbo/rpc/cluster/support/MergeableClusterInvoker.java:154:            if (ConfigUtils.isDefault(merger)) {
./dubbo-common/src/main/java/com/alibaba/dubbo/common/utils/ConfigUtils.java:60:    public static boolean isDefault(String value) {
./dubbo-common/src/test/java/com/alibaba/dubbo/common/utils/ConfigUtilsTest.java:70:        assertThat(ConfigUtils.isDefault("true"), is(true));
./dubbo-common/src/test/java/com/alibaba/dubbo/common/utils/ConfigUtilsTest.java:71:        assertThat(ConfigUtils.isDefault("TRUE"), is(true));
./dubbo-common/src/test/java/com/alibaba/dubbo/common/utils/ConfigUtilsTest.java:72:        assertThat(ConfigUtils.isDefault("default"), is(true));
./dubbo-common/src/test/java/com/alibaba/dubbo/common/utils/ConfigUtilsTest.java:73:        assertThat(ConfigUtils.isDefault("DEFAULT"), is(true));

    private final Invoker<T> invoker;

    public MockClusterInvoker(Directory<T> directory, Invoker<T> invoker) {
        this.directory = directory;
        this.invoker = invoker;
    }

    @Override
    public URL getUrl() {
        return directory.getUrl();
    }

    @Override
    public boolean isAvailable() {
        return directory.isAvailable();
    }

    @Override
    public void destroy() {
        this.invoker.destroy();
    }

    @Override
    public Class<T> getInterface() {
        return directory.getInterface();
    }

    @Override
    public Result invoke(Invocation invocation) throws RpcException {
        Result result = null;

        String value = directory.getUrl().getMethodParameter(invocation.getMethodName(), Constants.MOCK_KEY, Boolean.FALSE.toString()).trim();
        if (value.length() == 0 || value.equalsIgnoreCase("false")) {
            //no mock
            result = this.invoker.invoke(invocation);
        } else if (value.startsWith("force")) {
            if (logger.isWarnEnabled()) {
                logger.info("force-mock: " + invocation.getMethodName() + " force-mock enabled , url : " + directory.getUrl());
            }
            //force:direct mock
            result = doMockInvoke(invocation, null);
        } else {
            //fail-mock
            try {
                result = this.invoker.invoke(invocation);
            } catch (RpcException e) {
                if (e.isBiz()) {
                    throw e;
                } else {
                    if (logger.isWarnEnabled()) {
                        logger.warn("fail-mock: " + invocation.getMethodName() + " fail-mock enabled , url : " + directory.getUrl(), e);
                    }
                    result = doMockInvoke(invocation, e);
                }
            }
        }
        return result;
    }

    @SuppressWarnings({"unchecked", "rawtypes"})
    private Result doMockInvoke(Invocation invocation, RpcException e) {
        Result result = null;
        Invoker<T> minvoker;

        List<Invoker<T>> mockInvokers = selectMockInvoker(invocation);
        if (mockInvokers == null || mockInvokers.isEmpty()) {
            minvoker = (Invoker<T>) new MockInvoker(directory.getUrl());
        } else {
            minvoker = mockInvokers.get(0);
        }
        try {
            result = minvoker.invoke(invocation);
        } catch (RpcException me) {
            if (me.isBiz()) {
                result = new RpcResult(me.getCause());
            } else {
                throw new RpcException(me.getCode(), getMockExceptionMessage(e, me), me.getCause());
            }
        } catch (Throwable me) {
            throw new RpcException(getMockExceptionMessage(e, me), me.getCause());
        }
        return result;
    }

    private String getMockExceptionMessage(Throwable t, Throwable mt) {
        String msg = "mock error : " + mt.getMessage();
        if (t != null) {
            msg = msg + ", invoke error is :" + StringUtils.toString(t);
        }
        return msg;
    }

    /**
     * Return MockInvoker
     * Contract：
     * directory.list() will return a list of normal invokers if Constants.INVOCATION_NEED_MOCK is present in invocation, otherwise, a list of mock invokers will return.
     * if directory.list() returns more than one mock invoker, only one of them will be used.
     *
     * @param invocation
     * @return
     */
    private List<Invoker<T>> selectMockInvoker(Invocation invocation) {
        List<Invoker<T>> invokers = null;
        //TODO generic invoker？
        if (invocation instanceof RpcInvocation) {
            //Note the implicit contract (although the description is added to the interface declaration, but extensibility is a problem. The practice placed in the attachement needs to be improved)
            ((RpcInvocation) invocation).setAttachment(Constants.INVOCATION_NEED_MOCK, Boolean.TRUE.toString());
            //directory will return a list of normal invokers if Constants.INVOCATION_NEED_MOCK is present in invocation, otherwise, a list of mock invokers will return.
            try {
                invokers = directory.list(invocation);
            } catch (RpcException e) {
                if (logger.isInfoEnabled()) {
                    logger.info("Exception when try to invoke mock. Get mock invokers error for service:"
                            + directory.getUrl().getServiceInterface() + ", method:" + invocation.getMethodName()
                            + ", will contruct a new mock with 'new MockInvoker()'.", e);
                }
            }
        }
        return invokers;
    }

    @Override
    public String toString() {
        return "invoker :" + this.invoker + ",directory: " + this.directory;
    }
}
./dubbo-cluster/src/test/java/com/alibaba/dubbo/rpc/cluster/filter/DemoServiceMock.java

~~~

**Solver note**

~~~
The cause is a static cache in MockInvoker keyed only by the raw mock string, so the second interface receives the first one's mock. I'm writing the tests before changing the source.


~~~

#### 5. create

~~~
{
 "path": "/testbed/dubbo-rpc/dubbo-rpc-api/src/test/java/com/alibaba/dubbo/rpc/support/MockInvokerTest.java",
 "content": "/*\n * Licensed to the Apache Software Foundation (ASF) under one or more\n * contributor license agreements.  See the NOTICE file distributed with\n * this work for additional information regarding copyright ownership.\n * The ASF licenses this file to You under the Apache License, Version 2.0\n * (the \"License\"); you may not use this file except in compliance with\n * the License.  You may obtain a copy of the License at\n *\n *     http://www.apache.org/licenses/LICENSE-2.0\n *\n * Unless required by applicable law or agreed to in writing, software\n * distributed under the License is distributed on an \"AS IS\" BASIS,\n * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.\n * See the License for the specific language governing permissions and\n * limitations under the License.\n */\npackage com.alibaba.dubbo.rpc.support;\n\nimport com.alibaba.dubbo.common.Constants;\nimport com.alibaba.dubbo.common.URL;\nimport com.alibaba.dubbo.rpc.RpcException;\nimport com.alibaba.dubbo.rpc.RpcInvocation;\n\nimport org.junit.Assert;\nimport org.junit.Test;\n\npublic class MockInvokerTest {\n\n    private static Object invoke(Class<?> type, String mockKey, String mock, String method) throws Throwable {\n        URL url = URL.valueOf(\"remote://1.2.3.4/\" + type.getName()).addParameter(mockKey, mock);\n        RpcInvocation invocation = new RpcInvocation();\n        invocation.setMethodName(method);\n        return new MockInvoker<Object>(url).invoke(invocation).recreate();\n    }\n\n    private static void assertDefaultMock(String mock) throws Throwable {\n        Assert.assertEquals(\"mockA\", invoke(ServiceA.class, Constants.MOCK_KEY, mock, \"methodA\"));\n        Assert.assertEquals(\"mockB\", invoke(ServiceB.class, Constants.MOCK_KEY, mock, \"methodB\"));\n        // the first interface still gets its own mock\n        Assert.assertEquals(\"mockA\", invoke(ServiceA.class, Constants.MOCK_KEY, mock, \"methodA\"));\n    }\n\n    @Test\n    public void testDefaultMock_forceTrue() throws Throwable {\n        assertDefaultMock(\"force:true\");\n    }\n\n    @Test\n    public void testDefaultMock_forceDefault() throws Throwable {\n        assertDefaultMock(\"force:default\");\n    }\n\n    @Test\n    public void testDefaultMock_force() throws Throwable {\n        assertDefaultMock(\"force\");\n    }\n\n    @Test\n    public void testDefaultMock_failTrue() throws Throwable {\n        assertDefaultMock(\"fail:true\");\n    }\n\n    @Test\n    public void testDefaultMock_failDefault() throws Throwable {\n        assertDefaultMock(\"fail:default\");\n    }\n\n    @Test\n    public void testDefaultMock_fail() throws Throwable {\n        assertDefaultMock(\"fail\");\n    }\n\n    @Test\n    public void testDefaultMock_true() throws Throwable {\n        assertDefaultMock(\"true\");\n    }\n\n    @Test\n    public void testDefaultMock_default() throws Throwable {\n        assertDefaultMock(\"default\");\n    }\n\n    @Test\n    public void testDefaultMock_ignoreCase() throws Throwable {\n        assertDefaultMock(\"force:TRUE\");\n    }\n\n    @Test\n    public void testDefaultMock_methodLevel() throws Throwable {\n        Assert.assertEquals(\"mockA\", invoke(ServiceA.class, \"methodA.mock\", \"force:true\", \"methodA\"));\n        Assert.assertEquals(\"mockB\", invoke(ServiceB.class, \"methodB.mock\", \"force:true\", \"methodB\"));\n    }\n\n    @Test\n    public void testMockClassSharedByInterfaces() throws Throwable {\n        String mock = \"force:\" + SharedMock.class.getName();\n        Assert.assertEquals(\"sharedA\", invoke(ServiceA.class, Constants.MOCK_KEY, mock, \"methodA\"));\n        Assert.assertEquals(\"sharedB\", invoke(ServiceB.class, Constants.MOCK_KEY, mock, \"methodB\"));\n    }\n\n    @Test\n    public void testMockClassNotImplementInterface() throws Throwable {\n        String mock = \"force:\" + ServiceAMock.class.getName();\n        Assert.assertEquals(\"mockA\", invoke(ServiceA.class, Constants.MOCK_KEY, mock, \"methodA\"));\n        try {\n            invoke(ServiceB.class, Constants.MOCK_KEY, mock, \"methodB\");\n            Assert.fail();\n        } catch (RpcException e) {\n            Assert.assertTrue(e.getCause() instanceof IllegalStateException);\n        }\n    }\n\n    @Test\n    public void testMockObjectIsReused() throws Throwable {\n        Assert.assertEquals(1, invoke(Counter.class, Constants.MOCK_KEY, \"force:true\", \"next\"));\n        Assert.assertEquals(2, invoke(Counter.class, Constants.MOCK_KEY, \"force:true\", \"next\"));\n    }\n\n    public interface ServiceA {\n        String methodA();\n    }\n\n    public interface ServiceB {\n        String methodB();\n    }\n\n    public interface Counter {\n        int next();\n    }\n\n    public static class ServiceAMock implements ServiceA {\n        public String methodA() {\n            return \"mockA\";\n        }\n    }\n\n    public static class ServiceBMock implements ServiceB {\n        public String methodB() {\n            return \"mockB\";\n        }\n    }\n\n    public static class SharedMock implements ServiceA, ServiceB {\n        public String methodA() {\n            return \"sharedA\";\n        }\n\n        public String methodB() {\n            return \"sharedB\";\n        }\n    }\n\n    public static class CounterMock implements Counter {\n        private int count;\n\n        public int next() {\n            return ++count;\n        }\n    }\n}\n"
}
~~~

**Result 5**

~~~
Created /testbed/dubbo-rpc/dubbo-rpc-api/src/test/java/com/alibaba/dubbo/rpc/support/MockInvokerTest.java. (A test file: usable by your checks, left out of the patch.)
~~~

#### 6. bash

~~~
{
 "command": "cd /testbed; mvn -o -q -pl dubbo-rpc/dubbo-rpc-api -am test -Dtest=MockInvokerTest -DfailIfNoTests=false 2>&1 | grep -v \"^\\s*at \" | tail -60",
 "timeout_s": 900
}
~~~

**Result 6**

~~~
exit code 0, 30.1s
testDefaultMock_methodLevel(com.alibaba.dubbo.rpc.support.MockInvokerTest)  Time elapsed: 0.008 sec  <<< ERROR!
com.alibaba.dubbo.rpc.RpcException: Failed to create mock implementation class true
Caused by: com.alibaba.dubbo.rpc.RpcException: Failed to invoke remote proxy method methodA to remote://1.2.3.4/com.alibaba.dubbo.rpc.support.MockInvokerTest$Counter?mock=force:true, cause: Not found method "methodA" in class com.alibaba.dubbo.rpc.support.MockInvokerTest$Counter.
Caused by: com.alibaba.dubbo.common.bytecode.NoSuchMethodException: Not found method "methodA" in class com.alibaba.dubbo.rpc.support.MockInvokerTest$Counter.

testDefaultMock_forceDefault(com.alibaba.dubbo.rpc.support.MockInvokerTest)  Time elapsed: 0.023 sec  <<< ERROR!
java.lang.NullPointerException

testMockClassSharedByInterfaces(com.alibaba.dubbo.rpc.support.MockInvokerTest)  Time elapsed: 0.025 sec  <<< ERROR!
java.lang.NullPointerException

testDefaultMock_forceTrue(com.alibaba.dubbo.rpc.support.MockInvokerTest)  Time elapsed: 0 sec  <<< ERROR!
com.alibaba.dubbo.rpc.RpcException: Failed to create mock implementation class true
Caused by: com.alibaba.dubbo.rpc.RpcException: Failed to invoke remote proxy method methodA to remote://1.2.3.4/com.alibaba.dubbo.rpc.support.MockInvokerTest$Counter?mock=force:true, cause: Not found method "methodA" in class com.alibaba.dubbo.rpc.support.MockInvokerTest$Counter.
Caused by: com.alibaba.dubbo.common.bytecode.NoSuchMethodException: Not found method "methodA" in class com.alibaba.dubbo.rpc.support.MockInvokerTest$Counter.

testMockClassNotImplementInterface(com.alibaba.dubbo.rpc.support.MockInvokerTest)  Time elapsed: 0.004 sec  <<< ERROR!
java.lang.NullPointerException

testDefaultMock_failDefault(com.alibaba.dubbo.rpc.support.MockInvokerTest)  Time elapsed: 0.012 sec  <<< ERROR!
java.lang.NullPointerException

testDefaultMock_failTrue(com.alibaba.dubbo.rpc.support.MockInvokerTest)  Time elapsed: 0.004 sec  <<< ERROR!
com.alibaba.dubbo.rpc.RpcException: Failed to create mock implementation class true
Caused by: com.alibaba.dubbo.rpc.RpcException: Failed to invoke remote proxy method methodA to remote://1.2.3.4/com.alibaba.dubbo.rpc.support.MockInvokerTest$Counter?mock=force:true, cause: Not found method "methodA" in class com.alibaba.dubbo.rpc.support.MockInvokerTest$Counter.
Caused by: com.alibaba.dubbo.common.bytecode.NoSuchMethodException: Not found method "methodA" in class com.alibaba.dubbo.rpc.support.MockInvokerTest$Counter.


Results :

Tests in error:
  MockInvokerTest.testDefaultMock_default:80->assertDefaultMock:37->invoke:33 ? NullPointer
  MockInvokerTest.testDefaultMock_fail:70->assertDefaultMock:37->invoke:33 ? NullPointer
  MockInvokerTest.testDefaultMock_failDefault:65->assertDefaultMock:37->invoke:33 ? NullPointer
  MockInvokerTest.testDefaultMock_failTrue:60->assertDefaultMock:37->invoke:33 ? Rpc
  MockInvokerTest.testDefaultMock_force:55->assertDefaultMock:37->invoke:33 ? NullPointer
  MockInvokerTest.testDefaultMock_forceDefault:50->assertDefaultMock:37->invoke:33 ? NullPointer
  MockInvokerTest.testDefaultMock_forceTrue:45->assertDefaultMock:37->invoke:33 ? Rpc
  MockInvokerTest.testDefaultMock_ignoreCase:85->assertDefaultMock:37->invoke:33 ? NullPointer
  MockInvokerTest.testDefaultMock_methodLevel:90->invoke:33 ? Rpc Failed to crea...
  MockInvokerTest.testDefaultMock_true:75->assertDefaultMock:37->invoke:33 ? NullPointer
  MockInvokerTest.testMockClassNotImplementInterface:104->invoke:33 ? NullPointer
  MockInvokerTest.testMockClassSharedByInterfaces:97->invoke:33 ? NullPointer
  MockInvokerTest.testMockObjectIsReused:115->invoke:33 ? NullPointer

Tests run: 13, Failures: 0, Errors: 13, Skipped: 0

[ERROR] Failed to execute goal org.apache.maven.plugins:maven-surefire-plugin:2.19.1:test (default-test) on project dubbo-rpc-api: There are test failures.
[ERROR]
[ERROR] Please refer to /testbed/dubbo-rpc/dubbo-rpc-api/target/surefire-reports for the individual test results.
[ERROR] -> [Help 1]
[ERROR]
[ERROR] To see the full stack trace of the errors, re-run Maven with the -e switch.
[ERROR] Re-run Maven using the -X switch to enable full debug logging.
[ERROR]
[ERROR] For more information about the errors and possible solutions, please read the following articles:
[ERROR] [Help 1] http://cwiki.apache.org/confluence/display/MAVEN/MojoFailureException
[ERROR]
[ERROR] After correcting the problems, you can resume the build with the command
[ERROR]   mvn <args> -rf :dubbo-rpc-api

~~~

**Assistant**

~~~
The issue's error reproduces. The NullPointerExceptions need explaining separately.
~~~

#### 7. bash

~~~
cd /testbed; grep -n -m1 -A8 "NullPointerException" dubbo-rpc/dubbo-rpc-api/target/surefire-reports/*MockInvokerTest.txt; sed -n 60,110p dubbo-rpc/dubbo-rpc-api/src/main/java/com/alibaba/dubbo/rpc/proxy/AbstractProxyInvoker.java; sed -n 30,75p dubbo-cluster/src/test/java/com/alibaba/dubbo/rpc/cluster/filter/DemoServiceMock.java; sed -n 400,445p dubbo-cluster/src/test/java/com/alibaba/dubbo/rpc/cluster/support/wrapper/MockClusterInvokerTest.java; sed -n 640,668p dubbo-cluster/src/test/java/com/alibaba/dubbo/rpc/cluster/support/wrapper/MockClusterInvokerTest.java
~~~

**Result 7**

~~~
exit code 0, 0.4s
6:java.lang.NullPointerException
7-	at com.alibaba.dubbo.rpc.support.MockInvokerTest.invoke(MockInvokerTest.java:33)
8-	at com.alibaba.dubbo.rpc.support.MockInvokerTest.assertDefaultMock(MockInvokerTest.java:37)
9-	at com.alibaba.dubbo.rpc.support.MockInvokerTest.testDefaultMock_fail(MockInvokerTest.java:70)
10-
11-testDefaultMock_true(com.alibaba.dubbo.rpc.support.MockInvokerTest)  Time elapsed: 0 sec  <<< ERROR!
12-java.lang.NullPointerException
13-	at com.alibaba.dubbo.rpc.support.MockInvokerTest.invoke(MockInvokerTest.java:33)
14-	at com.alibaba.dubbo.rpc.support.MockInvokerTest.assertDefaultMock(MockInvokerTest.java:37)
    public URL getUrl() {
        return url;
    }

    @Override
    public boolean isAvailable() {
        return true;
    }

    @Override
    public void destroy() {
    }

    @Override
    public Result invoke(Invocation invocation) throws RpcException {
        try {
            return new RpcResult(doInvoke(proxy, invocation.getMethodName(), invocation.getParameterTypes(), invocation.getArguments()));
        } catch (InvocationTargetException e) {
            return new RpcResult(e.getTargetException());
        } catch (Throwable e) {
            throw new RpcException("Failed to invoke remote proxy method " + invocation.getMethodName() + " to " + getUrl() + ", cause: " + e.getMessage(), e);
        }
    }

    protected abstract Object doInvoke(T proxy, String methodName, Class<?>[] parameterTypes, Object[] arguments) throws Throwable;

    @Override
    public String toString() {
        return getInterface() + " -> " + (getUrl() == null ? " " : getUrl().toString());
    }


}
    }
}     * Test if mock policy works fine: fail-mock
     */
    @Test
    public void testMockInvokerFromOverride_Invoke_checkCompatible_ImplMock() {
        URL url = URL.valueOf("remote://1.2.3.4/" + IHelloService.class.getName())
                .addParameter("mock", "true")
                .addParameter("invoke_return_error", "true");
        Invoker<IHelloService> cluster = getClusterInvoker(url);
        //Configured with mock
        RpcInvocation invocation = new RpcInvocation();
        invocation.setMethodName("getSomething");
        Result ret = cluster.invoke(invocation);
        Assert.assertEquals("somethingmock", ret.getValue());
    }

    /**
     * Test if mock policy works fine: fail-mock
     */
    @Test
    public void testMockInvokerFromOverride_Invoke_checkCompatible_ImplMock2() {
        URL url = URL.valueOf("remote://1.2.3.4/" + IHelloService.class.getName())
                .addParameter("mock", "fail")
                .addParameter("invoke_return_error", "true");
        Invoker<IHelloService> cluster = getClusterInvoker(url);
        //Configured with mock
        RpcInvocation invocation = new RpcInvocation();
        invocation.setMethodName("getSomething");
        Result ret = cluster.invoke(invocation);
        Assert.assertEquals("somethingmock", ret.getValue());
    }

    /**
     * Test if mock policy works fine: fail-mock
     */
    @Test
    public void testMockInvokerFromOverride_Invoke_checkCompatible_ImplMock3() {
        URL url = URL.valueOf("remote://1.2.3.4/" + IHelloService.class.getName())
                .addParameter("mock", "force");
        Invoker<IHelloService> cluster = getClusterInvoker(url);
        //Configured with mock
        RpcInvocation invocation = new RpcInvocation();
        invocation.setMethodName("getSomething");
        Result ret = cluster.invoke(invocation);
        Assert.assertEquals("somethingmock", ret.getValue());
    }

        } catch (RpcException e) {
            Assert.assertTrue(e.isTimeout());
        }
    }

    @SuppressWarnings({"unchecked", "rawtypes"})
    private Invoker<IHelloService> getClusterInvoker(URL url) {
        // As `javassist` have a strict restriction of argument types, request will fail if Invocation do not contains complete parameter type information
        final URL durl = url.addParameter("proxy", "jdk");
        invokers.clear();
        ProxyFactory proxy = ExtensionLoader.getExtensionLoader(ProxyFactory.class).getExtension("jdk");
        Invoker<IHelloService> invoker1 = proxy.getInvoker(new HelloService(), IHelloService.class, durl);
        invokers.add(invoker1);

        Directory<IHelloService> dic = new StaticDirectory<IHelloService>(durl, invokers, null);
        AbstractClusterInvoker<IHelloService> cluster = new AbstractClusterInvoker(dic) {
            @Override
            protected Result doInvoke(Invocation invocation, List invokers, LoadBalance loadbalance)
                    throws RpcException {
                if (durl.getParameter("invoke_return_error", false)) {
                    throw new RpcException(RpcException.TIMEOUT_EXCEPTION, "test rpc exception");
                } else {
                    return ((Invoker<?>) invokers.get(0)).invoke(invocation);
                }
            }
        };
        return new MockClusterInvoker<IHelloService>(dic, cluster);
    }


~~~

**Assistant**

~~~
The NPEs come from my test, not the product. Javassist's wrapper needs parameter types, which real invocations always carry. I'll fix the test and add the cluster-level scenario from the issue.
~~~

#### 8. edit

~~~
{
 "path": "/testbed/dubbo-rpc/dubbo-rpc-api/src/test/java/com/alibaba/dubbo/rpc/support/MockInvokerTest.java",
 "old": "        RpcInvocation invocation = new RpcInvocation();\n        invocation.setMethodName(method);\n",
 "new": "        RpcInvocation invocation = new RpcInvocation(method, new Class<?>[0], new Object[0]);\n"
}
~~~

**Result 8**

~~~
Edited /testbed/dubbo-rpc/dubbo-rpc-api/src/test/java/com/alibaba/dubbo/rpc/support/MockInvokerTest.java (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 9. edit

~~~
{
 "path": "/testbed/dubbo-cluster/src/test/java/com/alibaba/dubbo/rpc/cluster/support/wrapper/MockClusterInvokerTest.java",
 "old": "    @SuppressWarnings({\"unchecked\", \"rawtypes\"})\n    private Invoker<IHelloService> getClusterInvoker(",
 "new": "    /**\n     * Test if every interface gets its own default mock\n     */\n    @Test\n    public void testMockInvokerInvoke_forceTrue_multipleInterfaces() {\n        URL urlA = URL.valueOf(\"remote://1.2.3.4/\" + IHelloService.class.getName())\n                .addParameter(Constants.MOCK_KEY, \"force:true\").addParameter(\"proxy\", \"jdk\");\n        URL urlB = URL.valueOf(\"remote://1.2.3.4/\" + IByeService.class.getName())\n                .addParameter(Constants.MOCK_KEY, \"force:true\").addParameter(\"proxy\", \"jdk\");\n\n        RpcInvocation invocation = new RpcInvocation();\n        invocation.setMethodName(\"getSomething\");\n        Assert.assertEquals(\"somethingmock\", getClusterInvoker(urlA).invoke(invocation).getValue());\n\n        ProxyFactory proxy = ExtensionLoader.getExtensionLoader(ProxyFactory.class).getExtension(\"jdk\");\n        List<Invoker<IByeService>> byeInvokers = new ArrayList<Invoker<IByeService>>();\n        byeInvokers.add(proxy.getInvoker(new IByeServiceMock(), IByeService.class, urlB));\n        Directory<IByeService> directory = new StaticDirectory<IByeService>(urlB, byeInvokers, null);\n        invocation = new RpcInvocation();\n        invocation.setMethodName(\"sayBye\");\n        Result ret = new MockClusterInvoker<IByeService>(directory, byeInvokers.get(0)).invoke(invocation);\n        Assert.assertEquals(\"byemock\", ret.getValue());\n    }\n\n    public static interface IByeService {\n        String sayBye();\n    }\n\n    public static class IByeServiceMock implements IByeService {\n        public String sayBye() {\n            return \"byemock\";\n        }\n    }\n\n    @SuppressWarnings({\"unchecked\", \"rawtypes\"})\n    private Invoker<IHelloService> getClusterInvoker("
}
~~~

**Result 9**

~~~
Edited /testbed/dubbo-cluster/src/test/java/com/alibaba/dubbo/rpc/cluster/support/wrapper/MockClusterInvokerTest.java (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 10. bash

~~~
{
 "command": "cd /testbed; mvn -o -q -pl dubbo-cluster -am test -Dtest='MockInvokerTest,MockClusterInvokerTest' -DfailIfNoTests=false -Dmaven.test.failure.ignore=true 2>&1 | grep -A22 \"^Results\\|COMPILATION\"",
 "timeout_s": 900
}
~~~

**Result 10**

~~~
exit code 0, 35.8s
Results :

Failed tests:
  MockInvokerTest.testMockClassNotImplementInterface:108
Tests in error:
  MockInvokerTest.testDefaultMock_default:79->assertDefaultMock:37->invoke:32 ? Rpc
  MockInvokerTest.testDefaultMock_fail:69->assertDefaultMock:37->invoke:32 ? Rpc
  MockInvokerTest.testDefaultMock_failDefault:64->assertDefaultMock:37->invoke:32 ? Rpc
  MockInvokerTest.testDefaultMock_failTrue:59->assertDefaultMock:36->invoke:32 ? Rpc
  MockInvokerTest.testDefaultMock_force:54->assertDefaultMock:37->invoke:32 ? Rpc
  MockInvokerTest.testDefaultMock_forceDefault:49->assertDefaultMock:37->invoke:32 ? Rpc
  MockInvokerTest.testDefaultMock_forceTrue:44->assertDefaultMock:36->invoke:32 ? Rpc
  MockInvokerTest.testDefaultMock_ignoreCase:84->assertDefaultMock:37->invoke:32 ? Rpc
  MockInvokerTest.testDefaultMock_methodLevel:89->invoke:32 ? Rpc Failed to crea...
  MockInvokerTest.testDefaultMock_true:74->assertDefaultMock:37->invoke:32 ? Rpc
  MockInvokerTest.testMockClassSharedByInterfaces:97->invoke:32 ? Rpc Failed to ...

Tests run: 13, Failures: 1, Errors: 11, Skipped: 0

[ERROR] There are test failures.

Please refer to /testbed/dubbo-rpc/dubbo-rpc-api/target/surefire-reports for the individual test results.

--
Results :

Tests in error:
  MockClusterInvokerTest.testMockInvokerInvoke_forceTrue_multipleInterfaces:665 ? Rpc

Tests run: 28, Failures: 0, Errors: 1, Skipped: 0

[ERROR] There are test failures.

Please refer to /testbed/dubbo-cluster/target/surefire-reports for the individual test results.

~~~

**Assistant**

~~~
Now the failures are all for the issue's reason. An explicitly configured mock class shared by two interfaces fails the same way, so I'll scope the cache by interface for every mock value.
~~~

#### 11. edit

~~~
{
 "path": "/testbed/dubbo-rpc/dubbo-rpc-api/src/main/java/com/alibaba/dubbo/rpc/support/MockInvoker.java",
 "old": "        Invoker<T> invoker = (Invoker<T>) mocks.get(mockService);\n        if (invoker != null) {\n            return invoker;\n        }\n\n        Class<T> serviceType = (Class<T>) ReflectUtils.forName(url.getServiceInterface());",
 "new": "        // The same mock value (e.g. \"true\", \"default\") stands for a different invoker on each service interface.\n        String serviceInterface = url.getServiceInterface();\n        String mockKey = serviceInterface + \":\" + mockService;\n        Invoker<T> invoker = (Invoker<T>) mocks.get(mockKey);\n        if (invoker != null) {\n            return invoker;\n        }\n\n        Class<T> serviceType = (Class<T>) ReflectUtils.forName(serviceInterface);"
}
~~~

**Result 11**

~~~
Edited /testbed/dubbo-rpc/dubbo-rpc-api/src/main/java/com/alibaba/dubbo/rpc/support/MockInvoker.java (1 replacement(s)).
~~~

#### 12. edit

~~~
{
 "path": "/testbed/dubbo-rpc/dubbo-rpc-api/src/main/java/com/alibaba/dubbo/rpc/support/MockInvoker.java",
 "old": "            mocks.put(mockService, invoker);",
 "new": "            mocks.put(mockKey, invoker);"
}
~~~

**Result 12**

~~~
Edited /testbed/dubbo-rpc/dubbo-rpc-api/src/main/java/com/alibaba/dubbo/rpc/support/MockInvoker.java (1 replacement(s)).
~~~

#### 13. bash

~~~
{
 "command": "cd /testbed; mvn -o -q -pl dubbo-cluster -am test -Dtest='com.alibaba.dubbo.rpc.**.*Test' -DfailIfNoTests=false -Dmaven.test.failure.ignore=true 2>&1 | grep -A22 \"^Results\\|COMPILATION\\|BUILD\\|\\[ERROR\"; git status --short",
 "timeout_s": 1500
}
~~~

**Result 13**

~~~
exit code 0, 60.6s
Results :

Tests run: 40, Failures: 0, Errors: 0, Skipped: 0


-------------------------------------------------------
 T E S T S
-------------------------------------------------------
Running com.alibaba.dubbo.rpc.cluster.loadbalance.LoadBalanceTest
[22/12/26 03:16:57:057 UTC] main  INFO logger.LoggerFactory: using logger: com.alibaba.dubbo.common.logger.log4j.Log4jLoggerAdapter
113
887
65
563
372
Tests run: 9, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 5.285 sec - in com.alibaba.dubbo.rpc.cluster.loadbalance.LoadBalanceTest
Running com.alibaba.dubbo.rpc.cluster.router.script.ScriptRouterTest
Tests run: 2, Failures: 0, Errors: 0, Skipped: 2, Time elapsed: 0.035 sec - in com.alibaba.dubbo.rpc.cluster.router.script.ScriptRouterTest
Running com.alibaba.dubbo.rpc.cluster.router.file.FileRouterEngineTest
Tests run: 3, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 6.273 sec - in com.alibaba.dubbo.rpc.cluster.router.file.FileRouterEngineTest
Running com.alibaba.dubbo.rpc.cluster.router.tag.TagRouterTest
Tests run: 4, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.033 sec - in com.alibaba.dubbo.rpc.cluster.router.tag.TagRouterTest
Running com.alibaba.dubbo.rpc.cluster.router.condition.ConditionRouterTest
--
Results :

Tests run: 102, Failures: 0, Errors: 0, Skipped: 2

 M dubbo-cluster/src/test/java/com/alibaba/dubbo/rpc/cluster/support/wrapper/MockClusterInvokerTest.java
 M dubbo-rpc/dubbo-rpc-api/src/main/java/com/alibaba/dubbo/rpc/support/MockInvoker.java
?? dubbo-rpc/dubbo-rpc-api/src/test/java/com/alibaba/dubbo/rpc/support/MockInvokerTest.java

~~~

Transport retry by Claude Code.

Transport retry by Claude Code.

Transport retry by Claude Code.

Transport retry by Claude Code.

Transport retry by Claude Code.

Transport retry by Claude Code.

Transport retry by Claude Code.

Transport retry by Claude Code.

Transport retry by Claude Code.

Transport retry by Claude Code.

**Transport notice**

~~~
Usage limit reached.
~~~

Session interrupted (HTTP 429).

### Resume after usage limit

Claude Code 2.1.354 · Claude Opus 5.6 · high effort

**Assistant**

~~~
Each interface now gets its own default mock, so the issue's scenario (`ServiceA`, then `ServiceB`, both with `mock=force:true`) works. The `com.alibaba.dubbo.rpc` tests pass in `dubbo-rpc-api` (40) and `dubbo-cluster` (102, of which 2 script-router tests are skipped). I didn't run other modules, such as `dubbo-config`.

**Cause:** `MockInvoker` keeps created mocks in a static cache whose key was only the mock setting, such as `"true"` or `"default"`. The first interface called filled that entry, and every other interface with the same setting then got its mock. That led to `Not found method "methodB" in class ...ServiceAMock`.

**Fix:** in `MockInvoker.getInvoker`, the cache key is now the service interface plus the mock setting. No public signatures changed, and mock objects are still reused between calls to the same interface.

The same change fixes two related problems:
- **Shared mock class:** one explicitly configured mock class that implements two interfaces could fail in the same way.
- **Wrong mock class:** if a configured class doesn't implement the interface, you now always get the "not implement interface" error, even when another interface has already used that class.

**Tests:** these failed before the fix and pass now, apart from the reuse check, which guards existing behaviour.
- **`MockInvokerTest` (new):** covers `true`, `default`, `force`, `fail` and their `force:`/`fail:` forms, upper case, method-level mocks, the two cases above and mock reuse.
- **`MockClusterInvokerTest`:** has a new case that runs the issue's scenario through the cluster invoker.
~~~

Session completed.
