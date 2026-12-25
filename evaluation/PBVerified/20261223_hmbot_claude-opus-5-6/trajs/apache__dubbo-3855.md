# apache__dubbo-3855

Local evaluation result: resolved.

Submitted patch SHA-256: `007d685bde836cc7af844f333f051f934368d54e71213cf939e2949b9b393c20`

## Submitted run

Claude Code 2.1.354 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
cd /testbed; git log --oneline | head -3; git status --short | head; F=$(find . -name 'RpcUtils*.java'); echo "$F"; cat $F; git log --oneline -- $F | head; grep -rnE "RETURN_KEY|ASYNC_KEY|SENT_KEY|isOneway\(|isAsync\(" --include=*.java . | grep -v "RpcUtils.*java"
~~~

**Result 1**

~~~
exit code 0, 0.7s
b7bd6ada8 Optimize Proxy WeakReference to SoftReference (#7536)
82ff056d0 Optimize some code related to consul (#7523)
d5b469d44 fix generic missing  (#7393)
./dubbo-rpc/dubbo-rpc-api/src/main/java/org/apache/dubbo/rpc/support/RpcUtils.java
./dubbo-rpc/dubbo-rpc-api/src/test/java/org/apache/dubbo/rpc/support/RpcUtilsTest.java
./dubbo-compatible/src/main/java/com/alibaba/dubbo/rpc/support/RpcUtils.java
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
package org.apache.dubbo.rpc.support;

import org.apache.dubbo.common.URL;
import org.apache.dubbo.common.logger.Logger;
import org.apache.dubbo.common.logger.LoggerFactory;
import org.apache.dubbo.common.utils.ReflectUtils;
import org.apache.dubbo.common.utils.StringUtils;
import org.apache.dubbo.rpc.Invocation;
import org.apache.dubbo.rpc.InvokeMode;
import org.apache.dubbo.rpc.RpcContext;
import org.apache.dubbo.rpc.RpcInvocation;
import org.apache.dubbo.rpc.service.GenericService;

import java.lang.reflect.Method;
import java.lang.reflect.Type;
import java.util.concurrent.CompletableFuture;
import java.util.concurrent.atomic.AtomicLong;

import static org.apache.dubbo.common.constants.CommonConstants.$INVOKE;
import static org.apache.dubbo.common.constants.CommonConstants.$INVOKE_ASYNC;
import static org.apache.dubbo.common.constants.CommonConstants.GENERIC_PARAMETER_DESC;
import static org.apache.dubbo.common.constants.CommonConstants.TIMEOUT_ATTACHMENT_KEY;
import static org.apache.dubbo.common.constants.CommonConstants.TIMEOUT_KEY;
import static org.apache.dubbo.rpc.Constants.$ECHO;
import static org.apache.dubbo.rpc.Constants.$ECHO_PARAMETER_DESC;
import static org.apache.dubbo.rpc.Constants.ASYNC_KEY;
import static org.apache.dubbo.rpc.Constants.AUTO_ATTACH_INVOCATIONID_KEY;
import static org.apache.dubbo.rpc.Constants.ID_KEY;
import static org.apache.dubbo.rpc.Constants.RETURN_KEY;

/**
 * RpcUtils
 */
public class RpcUtils {

    private static final Logger logger = LoggerFactory.getLogger(RpcUtils.class);
    private static final AtomicLong INVOKE_ID = new AtomicLong(0);

    public static Class<?> getReturnType(Invocation invocation) {
        try {
            if (invocation != null && invocation.getInvoker() != null
                    && invocation.getInvoker().getUrl() != null
                    && invocation.getInvoker().getInterface() != GenericService.class
                    && !invocation.getMethodName().startsWith("$")) {
                String service = invocation.getInvoker().getUrl().getServiceInterface();
                if (StringUtils.isNotEmpty(service)) {
                    Method method = getMethodByService(invocation, service);
                    return method.getReturnType();
                }
            }
        } catch (Throwable t) {
            logger.warn(t.getMessage(), t);
        }
        return null;
    }

    public static Type[] getReturnTypes(Invocation invocation) {
        try {
            if (invocation != null && invocation.getInvoker() != null
                    && invocation.getInvoker().getUrl() != null
                    && invocation.getInvoker().getInterface() != GenericService.class
                    && !invocation.getMethodName().startsWith("$")) {
                String service = invocation.getInvoker().getUrl().getServiceInterface();
                if (StringUtils.isNotEmpty(service)) {
                    Method method = getMethodByService(invocation, service);
                    return ReflectUtils.getReturnTypes(method);
                }
            }
        } catch (Throwable t) {
            logger.warn(t.getMessage(), t);
        }
        return null;
    }

    public static Long getInvocationId(Invocation inv) {
        String id = inv.getAttachment(ID_KEY);
        return id == null ? null : new Long(id);
    }

    /**
     * Idempotent operation: invocation id will be added in async operation by default
     *
     * @param url
     * @param inv
     */
    public static void attachInvocationIdIfAsync(URL url, Invocation inv) {
        if (isAttachInvocationId(url, inv) && getInvocationId(inv) == null && inv instanceof RpcInvocation) {
            inv.setAttachment(ID_KEY, String.valueOf(INVOKE_ID.getAndIncrement()));
        }
    }

    private static boolean isAttachInvocationId(URL url, Invocation invocation) {
        String value = url.getMethodParameter(invocation.getMethodName(), AUTO_ATTACH_INVOCATIONID_KEY);
        if (value == null) {
            // add invocationid in async operation by default
            return isAsync(url, invocation);
        } else if (Boolean.TRUE.toString().equalsIgnoreCase(value)) {
            return true;
        } else {
            return false;
        }
    }

    public static String getMethodName(Invocation invocation) {
        if ($INVOKE.equals(invocation.getMethodName())
                && invocation.getArguments() != null
                && invocation.getArguments().length > 0
                && invocation.getArguments()[0] instanceof String) {
            return (String) invocation.getArguments()[0];
        }
        return invocation.getMethodName();
    }

    public static Object[] getArguments(Invocation invocation) {
        if ($INVOKE.equals(invocation.getMe
...[26615 characters omitted]...
apache/dubbo/rpc/protocol/nativethrift/DemoService.java:834:      protected boolean isOneway() {
./dubbo-rpc/dubbo-rpc-native-thrift/src/test/java/org/apache/dubbo/rpc/protocol/nativethrift/DemoService.java:895:      protected boolean isOneway() {
./dubbo-rpc/dubbo-rpc-native-thrift/src/test/java/org/apache/dubbo/rpc/protocol/nativethrift/DemoService.java:956:      protected boolean isOneway() {
./dubbo-rpc/dubbo-rpc-native-thrift/src/test/java/org/apache/dubbo/rpc/protocol/nativethrift/UserService.java:143:      protected boolean isOneway() {
./dubbo-rpc/dubbo-rpc-native-thrift/src/test/java/org/apache/dubbo/rpc/protocol/nativethrift/UserService.java:227:      protected boolean isOneway() {
./dubbo-rpc/dubbo-rpc-api/src/main/java/org/apache/dubbo/rpc/RpcContext.java:43:import static org.apache.dubbo.rpc.Constants.ASYNC_KEY;
./dubbo-rpc/dubbo-rpc-api/src/main/java/org/apache/dubbo/rpc/RpcContext.java:44:import static org.apache.dubbo.rpc.Constants.RETURN_KEY;
./dubbo-rpc/dubbo-rpc-api/src/main/java/org/apache/dubbo/rpc/RpcContext.java:728:                setAttachment(ASYNC_KEY, Boolean.TRUE.toString());
./dubbo-rpc/dubbo-rpc-api/src/main/java/org/apache/dubbo/rpc/RpcContext.java:742:                removeAttachment(ASYNC_KEY);
./dubbo-rpc/dubbo-rpc-api/src/main/java/org/apache/dubbo/rpc/RpcContext.java:759:            setAttachment(RETURN_KEY, Boolean.FALSE.toString());
./dubbo-rpc/dubbo-rpc-api/src/main/java/org/apache/dubbo/rpc/RpcContext.java:765:            removeAttachment(RETURN_KEY);
./dubbo-rpc/dubbo-rpc-api/src/main/java/org/apache/dubbo/rpc/filter/ContextFilter.java:47:import static org.apache.dubbo.rpc.Constants.ASYNC_KEY;
./dubbo-rpc/dubbo-rpc-api/src/main/java/org/apache/dubbo/rpc/filter/ContextFilter.java:77:        UNLOADING_KEYS.add(ASYNC_KEY);
./dubbo-rpc/dubbo-rpc-api/src/main/java/org/apache/dubbo/rpc/support/MockInvoker.java:46:import static org.apache.dubbo.rpc.Constants.RETURN_KEY;
./dubbo-rpc/dubbo-rpc-api/src/main/java/org/apache/dubbo/rpc/support/MockInvoker.java:243:        if (RETURN_KEY.equalsIgnoreCase(mock)) {
./dubbo-rpc/dubbo-rpc-api/src/main/java/org/apache/dubbo/rpc/Constants.java:68:    String ASYNC_KEY = "async";
./dubbo-rpc/dubbo-rpc-api/src/main/java/org/apache/dubbo/rpc/Constants.java:70:    String RETURN_KEY = "return";
./dubbo-rpc/dubbo-rpc-dubbo/src/main/java/org/apache/dubbo/rpc/protocol/dubbo/ChannelWrappedInvoker.java:41:import static org.apache.dubbo.remoting.Constants.SENT_KEY;
./dubbo-rpc/dubbo-rpc-dubbo/src/main/java/org/apache/dubbo/rpc/protocol/dubbo/ChannelWrappedInvoker.java:70:            if (RpcUtils.isOneway(getUrl(), inv)) { // may have concurrency issue
./dubbo-rpc/dubbo-rpc-dubbo/src/main/java/org/apache/dubbo/rpc/protocol/dubbo/ChannelWrappedInvoker.java:71:                currentClient.send(inv, getUrl().getMethodParameter(invocation.getMethodName(), SENT_KEY, false));
./dubbo-rpc/dubbo-rpc-dubbo/src/main/java/org/apache/dubbo/rpc/protocol/dubbo/DubboProtocol.java:68:import static org.apache.dubbo.remoting.Constants.CHANNEL_READONLYEVENT_SENT_KEY;
./dubbo-rpc/dubbo-rpc-dubbo/src/main/java/org/apache/dubbo/rpc/protocol/dubbo/DubboProtocol.java:334:                .addParameterIfAbsent(CHANNEL_READONLYEVENT_SENT_KEY, Boolean.TRUE.toString())
./dubbo-rpc/dubbo-rpc-dubbo/src/main/java/org/apache/dubbo/rpc/protocol/dubbo/DubboInvoker.java:98:            boolean isOneway = RpcUtils.isOneway(getUrl(), invocation);
./dubbo-rpc/dubbo-rpc-dubbo/src/main/java/org/apache/dubbo/rpc/protocol/dubbo/DubboInvoker.java:102:                boolean isSent = getUrl().getMethodParameter(methodName, Constants.SENT_KEY, false);
./dubbo-rpc/dubbo-rpc-dubbo/src/test/java/org/apache/dubbo/rpc/protocol/dubbo/ImplicitCallBackTest.java:46://import static org.apache.dubbo.rpc.Constants.ASYNC_KEY;
./dubbo-rpc/dubbo-rpc-dubbo/src/test/java/org/apache/dubbo/rpc/protocol/dubbo/ImplicitCallBackTest.java:120://        consumerModel.getMethodModel("get").addAttribute(ASYNC_KEY, asyncMethodInfo);
./dubbo-rpc/dubbo-rpc-dubbo/src/test/java/org/apache/dubbo/rpc/protocol/dubbo/ImplicitCallBackTest.java:132://        consumerModel.getMethodModel("get").addAttribute(ASYNC_KEY, asyncMethodInfo);
./dubbo-rpc/dubbo-rpc-dubbo/src/test/java/org/apache/dubbo/rpc/protocol/dubbo/ImplicitCallBackTest.java:142://        consumerModel.getMethodModel("get").addAttribute(ASYNC_KEY, asyncMethodInfo);
./dubbo-rpc/dubbo-rpc-dubbo/src/test/java/org/apache/dubbo/rpc/protocol/dubbo/ArgumentCallbackTest.java:88://        serviceURL = serviceURL.addParameter("yyy."+Constants.ASYNC_KEY,String.valueOf(true));
./dubbo-rpc/dubbo-rpc-dubbo/src/test/java/org/apache/dubbo/rpc/protocol/dubbo/ArgumentCallbackTest.java:89://        consumerUrl = consumerUrl.addParameter("yyy."+Constants.ASYNC_KEY,String.valueOf(true));
./dubbo-rpc/dubbo-rpc-thrift/src/main/java/org/apache/dubbo/rpc/protocol/thrift/ThriftProtocol.java:49:import static org.apache.dubbo.remoting.Constants.CHANNEL_READONLYEVENT_SENT_KEY;
./dubbo-rpc/dubbo-rpc-thrift/src/main/java/org/apache/dubbo/rpc/protocol/thrift/ThriftProtocol.java:209:        url = url.addParameterIfAbsent(CHANNEL_READONLYEVENT_SENT_KEY, Boolean.TRUE.toString());
./dubbo-rpc/dubbo-rpc-thrift/src/test/java/ClassNameTestThrift.java:154:            protected boolean isOneway() {
./dubbo-rpc/dubbo-rpc-thrift/src/test/java/$__ClassNameTestDubboStub.java:68:            protected boolean isOneway() {
./dubbo-rpc/dubbo-rpc-thrift/src/test/java/org/apache/dubbo/rpc/gen/dubbo/$__DemoStub.java:88:            protected boolean isOneway() {
./dubbo-rpc/dubbo-rpc-thrift/src/test/java/org/apache/dubbo/rpc/gen/dubbo/$__DemoStub.java:110:            protected boolean isOneway() {
./dubbo-rpc/dubbo-rpc-thrift/src/test/java/org/apache/dubbo/rpc/gen/dubbo/$__DemoStub.java:132:            protected boolean isOneway() {
./dubbo-rpc/dubbo-rpc-thrift/src/test/java/org/apache/dubbo/rpc/gen/dubbo/$__DemoStub.java:154:            protected boolean isOneway() {
./dubbo-rpc/dubbo-rpc-thrift/src/test/java/org/apache/dubbo/rpc/gen/dubbo/$__DemoStub.java:176:            protected boolean isOneway() {
./dubbo-rpc/dubbo-rpc-thrift/src/test/java/org/apache/dubbo/rpc/gen/dubbo/$__DemoStub.java:198:            protected boolean isOneway() {
./dubbo-rpc/dubbo-rpc-thrift/src/test/java/org/apache/dubbo/rpc/gen/dubbo/$__DemoStub.java:220:            protected boolean isOneway() {
./dubbo-rpc/dubbo-rpc-thrift/src/test/java/org/apache/dubbo/rpc/gen/thrift/Demo.java:506:            protected boolean isOneway() {
./dubbo-rpc/dubbo-rpc-thrift/src/test/java/org/apache/dubbo/rpc/gen/thrift/Demo.java:528:            protected boolean isOneway() {
./dubbo-rpc/dubbo-rpc-thrift/src/test/java/org/apache/dubbo/rpc/gen/thrift/Demo.java:550:            protected boolean isOneway() {
./dubbo-rpc/dubbo-rpc-thrift/src/test/java/org/apache/dubbo/rpc/gen/thrift/Demo.java:572:            protected boolean isOneway() {
./dubbo-rpc/dubbo-rpc-thrift/src/test/java/org/apache/dubbo/rpc/gen/thrift/Demo.java:594:            protected boolean isOneway() {
./dubbo-rpc/dubbo-rpc-thrift/src/test/java/org/apache/dubbo/rpc/gen/thrift/Demo.java:616:            protected boolean isOneway() {
./dubbo-rpc/dubbo-rpc-thrift/src/test/java/org/apache/dubbo/rpc/gen/thrift/Demo.java:638:            protected boolean isOneway() {
./dubbo-compatible/src/main/java/com/alibaba/dubbo/rpc/RpcContext.java:315:                setAttachment(Constants.ASYNC_KEY, Boolean.TRUE.toString());
./dubbo-compatible/src/main/java/com/alibaba/dubbo/rpc/RpcContext.java:333:                removeAttachment(Constants.ASYNC_KEY);
./dubbo-compatible/src/main/java/com/alibaba/dubbo/rpc/RpcContext.java:375:            setAttachment(Constants.RETURN_KEY, Boolean.FALSE.toString());
./dubbo-compatible/src/main/java/com/alibaba/dubbo/rpc/RpcContext.java:381:            removeAttachment(Constants.RETURN_KEY);
./dubbo-config/dubbo-config-spring/src/test/java/org/apache/dubbo/config/spring/beans/factory/annotation/AnnotationPropertyValuesAdapterTest.java:121:        Assertions.assertEquals(true, referenceBean.isAsync());
./dubbo-config/dubbo-config-spring/src/test/java/org/apache/dubbo/config/spring/beans/factory/annotation/ReferenceBeanBuilderTest.java:121:        Assertions.assertEquals(true, referenceBean.isAsync());
./dubbo-config/dubbo-config-api/src/main/java/org/apache/dubbo/config/ReferenceConfig.java:291://                    consumerModel.getMethodModel(methodConfig.getName()).addAttribute(ASYNC_KEY, asyncMethodInfo);
./dubbo-config/dubbo-config-api/src/test/java/org/apache/dubbo/config/AbstractMethodConfigTest.java:63:        assertThat(methodConfig.isAsync(), is(true));
./dubbo-config/dubbo-config-api/src/test/java/org/apache/dubbo/config/bootstrap/builders/AbstractMethodBuilderTest.java:66:        Assertions.assertTrue(builder.build().isAsync());
./dubbo-config/dubbo-config-api/src/test/java/org/apache/dubbo/config/bootstrap/builders/AbstractMethodBuilderTest.java:166:        Assertions.assertTrue(config.isAsync());
./dubbo-config/dubbo-config-api/src/test/java/org/apache/dubbo/config/MethodConfigTest.java:80:        assertThat(ASYNC, equalTo(methodConfig.isAsync()));
./dubbo-config/dubbo-config-api/src/test/java/org/apache/dubbo/config/ReferenceConfigTest.java:143:        Assertions.assertTrue(((MethodConfig) referenceConfig.getMethods().get(0)).isAsync());
./dubbo-cluster/src/main/java/org/apache/dubbo/rpc/cluster/support/MergeableClusterInvoker.java:43:import static org.apache.dubbo.rpc.Constants.ASYNC_KEY;
./dubbo-cluster/src/main/java/org/apache/dubbo/rpc/cluster/support/MergeableClusterInvoker.java:90:            subInvocation.setAttachment(ASYNC_KEY, "true");
./dubbo-common/src/main/java/org/apache/dubbo/config/AbstractMethodConfig.java:130:    public Boolean isAsync() {
./dubbo-common/src/main/java/org/apache/dubbo/config/ProviderConfig.java:371:    public Boolean isAsync() {
./dubbo-common/src/main/java/org/apache/dubbo/config/ProviderConfig.java:372:        return super.isAsync();

~~~

#### 2. bash

~~~
cd /testbed; cat $(find . -name RpcInvocation.java | head -1) | sed -n 30,330p; grep -n "HIDE_KEY_PREFIX\|_KEY_PREFIX\|METHOD_KEY\|METHODS_KEY" -r --include=Constants.java .; grep -n -A22 "getMethodParameter(\|hasMethodParameter(" $(find . -name URL.java -path '*common*' | head -1) | head -160
~~~

**Result 2**

~~~
exit code 0, 0.4s
import java.lang.reflect.Type;
import java.util.Arrays;
import java.util.HashMap;
import java.util.Map;
import java.util.stream.Stream;

import static org.apache.dubbo.common.constants.CommonConstants.APPLICATION_KEY;
import static org.apache.dubbo.common.constants.CommonConstants.GROUP_KEY;
import static org.apache.dubbo.common.constants.CommonConstants.INTERFACE_KEY;
import static org.apache.dubbo.common.constants.CommonConstants.PATH_KEY;
import static org.apache.dubbo.common.constants.CommonConstants.TIMEOUT_KEY;
import static org.apache.dubbo.common.constants.CommonConstants.VERSION_KEY;
import static org.apache.dubbo.rpc.Constants.TOKEN_KEY;

/**
 * RPC Invocation.
 *
 * @serial Don't change the class name and properties.
 */
public class RpcInvocation implements Invocation, Serializable {

    private static final long serialVersionUID = -4355285085441097045L;

    private String targetServiceUniqueName;
    private String protocolServiceKey;

    private String methodName;
    private String serviceName;

    private transient Class<?>[] parameterTypes;
    private String parameterTypesDesc;
    private String[] compatibleParamSignatures;

    private Object[] arguments;

    /**
     * Passed to the remote server during RPC call
     */
    private Map<String, Object> attachments;

    /**
     * Only used on the caller side, will not appear on the wire.
     */
    private Map<Object, Object> attributes = new HashMap<>();

    private transient Invoker<?> invoker;

    private transient Class<?> returnType;

    private transient Type[] returnTypes;

    private transient InvokeMode invokeMode;

    public RpcInvocation() {
    }

    public RpcInvocation(Invocation invocation, Invoker<?> invoker) {
        this(invocation.getMethodName(), invocation.getServiceName(), invocation.getProtocolServiceKey(),
                invocation.getParameterTypes(), invocation.getArguments(), new HashMap<>(invocation.getObjectAttachments()),
                invocation.getInvoker(), invocation.getAttributes());
        if (invoker != null) {
            URL url = invoker.getUrl();
            setAttachment(PATH_KEY, url.getPath());
            if (url.hasParameter(INTERFACE_KEY)) {
                setAttachment(INTERFACE_KEY, url.getParameter(INTERFACE_KEY));
            }
            if (url.hasParameter(GROUP_KEY)) {
                setAttachment(GROUP_KEY, url.getParameter(GROUP_KEY));
            }
            if (url.hasParameter(VERSION_KEY)) {
                setAttachment(VERSION_KEY, url.getParameter(VERSION_KEY, "0.0.0"));
            }
            if (url.hasParameter(TIMEOUT_KEY)) {
                setAttachment(TIMEOUT_KEY, url.getParameter(TIMEOUT_KEY));
            }
            if (url.hasParameter(TOKEN_KEY)) {
                setAttachment(TOKEN_KEY, url.getParameter(TOKEN_KEY));
            }
            if (url.hasParameter(APPLICATION_KEY)) {
                setAttachment(APPLICATION_KEY, url.getParameter(APPLICATION_KEY));
            }
        }
        this.targetServiceUniqueName = invocation.getTargetServiceUniqueName();
        this.protocolServiceKey = invocation.getProtocolServiceKey();
    }

    public RpcInvocation(Invocation invocation) {
        this(invocation.getMethodName(), invocation.getServiceName(), invocation.getProtocolServiceKey(), invocation.getParameterTypes(),
                invocation.getArguments(), invocation.getObjectAttachments(), invocation.getInvoker(), invocation.getAttributes());
        this.targetServiceUniqueName = invocation.getTargetServiceUniqueName();
    }

    public RpcInvocation(Method method, String serviceName, String protocolServiceKey, Object[] arguments) {
        this(method, serviceName, protocolServiceKey, arguments, null, null);
    }

    public RpcInvocation(Method method, String serviceName, String protocolServiceKey, Object[] arguments, Map<String, Object> attachment, Map<Object, Object> attributes) {
        this(method.getName(), serviceName, protocolServiceKey, method.getParameterTypes(), arguments, attachment, null, attributes);
        this.returnType = method.getReturnType();
    }

    public RpcInvocation(String methodName, String serviceName, String protocolServiceKey, Class<?>[] parameterTypes, Object[] arguments) {
        this(methodName, serviceName, protocolServiceKey, parameterTypes, arguments, null, null, null);
    }

    public RpcInvocation(String methodName, String serviceName, String protocolServiceKey, Class<?>[] parameterTypes, Object[] arguments, Map<String, Object> attachments) {
        this(methodName, serviceName, protocolServiceKey, parameterTypes, arguments, attachments, null, null);
    }

    public RpcInvocation(String methodName, String serviceName, String protocolServiceKey, Class<?>[] parameterTypes, Object[] arguments,
                         Map<String, Object> attachments, Invoker<?> invoker, Map<Object, Object> attributes) {
        this.methodName = methodName;
        this.serviceName = serviceName;
        this.protocolServiceKey = protocolServiceKey;
        this.parameterTypes = parameterTypes == null ? new Class<?>[0] : parameterTypes;
        this.arguments = arguments == null ? new Object[0] : arguments;
        this.attachments = attachments == null ? new HashMap<>() : attachments;
        this.attributes = attributes == null ? new HashMap<>() : attributes;
        this.invoker = invoker;
        initParameterDesc();
    }

    private void initParameterDesc() {
        ServiceRepository repository = ApplicationModel.getServiceRepository();
        if (StringUtils.isNotEmpty(serviceName)) {
            ServiceDescriptor serviceDescriptor = repository.lookupService(serviceName);
            if (serviceDescriptor != null) {
                MethodDescriptor methodDescriptor = serviceDescriptor.getMethod(methodName, parameterTypes);
                if (methodDescriptor != null) {
                    this.parameterTypesDesc = methodDescriptor.getParamDesc();
                    this.compatibleParamSignatures = methodDescriptor.getCompatibleParamSignatures();
                    this.returnTypes = methodDescriptor.getReturnTypes();
                }
            }
        }

        if (parameterTypesDesc == null) {
            this.parameterTypesDesc = ReflectUtils.getDesc(this.getParameterTypes());
            this.compatibleParamSignatures = Stream.of(this.parameterTypes).map(Class::getName).toArray(String[]::new);
            this.returnTypes = RpcUtils.getReturnTypes(this);
        }
    }

    @Override
    public Invoker<?> getInvoker() {
        return invoker;
    }

    public void setInvoker(Invoker<?> invoker) {
        this.invoker = invoker;
    }

    public Object put(Object key, Object value) {
        return attributes.put(key, value);
    }

    public Object get(Object key) {
        return attributes.get(key);
    }

    @Override
    public Map<Object, Object> getAttributes() {
        return attributes;
    }

    @Override
    public String getTargetServiceUniqueName() {
        return targetServiceUniqueName;
    }

    @Override
    public String getProtocolServiceKey() {
        return protocolServiceKey;
    }

    public void setTargetServiceUniqueName(String targetServiceUniqueName) {
        this.targetServiceUniqueName = targetServiceUniqueName;
    }

    @Override
    public String getMethodName() {
        return methodName;
    }

    @Override
    public String getServiceName() {
        return serviceName;
    }

    public void setServiceName(String serviceName) {
        this.serviceName = serviceName;
    }

    public void setMethodName(String methodName) {
        this.methodName = methodName;
    }

    @Override
    public Class<?>[] getParameterTypes() {
        return parameterTypes;
    }

    public void setParameterTypes(Class<?>[] parameterTypes) {
        this.parameterTypes = parameterTypes == null ? new Class<?>[0] : parameterTypes;
    }

    public String getParameterTypesDesc() {
        return parameterTypesDesc;
    }

    public void setParameterTypesDesc(String parameterTypesDesc) {
        this.parameterTypesDesc = parameterTypesDesc;
    }

    public String[] getCompatibleParamSignatures() {
        return compatibleParamSignatures;
    }

    // parameter signatures can be set independently, it is useful when the service type is not found on caller side and
    // the invocation is not generic invocation either.
    public void setCompatibleParamSignatures(String[] compatibleParamSignatures) {
        this.compatibleParamSignatures = compatibleParamSignatures;
    }

    @Override
    public Object[] getArguments() {
        return arguments;
    }

    public void setArguments(Object[] arguments) {
        this.arguments = arguments == null ? new Object[0] : arguments;
    }

    @Override
    public Map<String, Object> getObjectAttachments() {
        return attachments;
    }

    @Override
    public void setAttachment(String key, String value) {
        setObjectAttachment(key, value);
    }

    @Deprecated
    @Override
    public Map<String, String> getAttachments() {
        return new AttachmentsAdapter.ObjectToStringMap(attachments);
    }

    @Deprecated
    public void setAttachments(Map<String, String> attachments) {
        this.attachments = attachments == null ? new HashMap<>() : new HashMap<>(attachments);
    }

    public void setObjectAttachments(Map<String, Object> attachments) {
        this.attachments = attachments == null ? new HashMap<>() : attachments;
    }

    public void setAttachment(String key, Object value) {
       setObjectAttachment(key, value);
    }

    @Override
    public void setObjectAttachment(String key, Object value) {
        if (attachments == null) {
            attachments = new HashMap<>();
        }
        attachments.put(key, value);
    }

    @Override
    public void setAttachmentIfAbsent(String key, String value) {
        setObjectAttachmentIfAbsent(key, value);
    }

    public void setAttachmentIfAbsent(String key, Object value) {
        setObjectAttachmentIfAbsent(key, value);
    }

    @Override
    public void setObjectAttachmentIfAbsent(String key, Object value) {
        if (attachments == null) {
            attachments = new HashMap<>();
        }
        if (!attachments.containsKey(key)) {
            attachments.put(key, value);
        }
    }

    @Deprecated
    public void addAttachments(Map<String, String> attachments) {
        if (attachments == null) {
            return;
        }
        if (this.attachments == null) {
            this.attachments = new HashMap<>();
        }
        this.attachments.putAll(attachments);
    }

    public void addObjectAttachments(Map<String, Object> attachments) {
./dubbo-rpc/dubbo-rpc-api/src/main/java/org/apache/dubbo/rpc/Constants.java:56:    String STUB_EVENT_METHODS_KEY = "dubbo.stub.event.methods";
./dubbo-rpc/dubbo-rpc-hessian/src/main/java/org/apache/dubbo/rpc/protocol/hessian/Constants.java:29:    String HESSIAN_OVERLOAD_METHOD_KEY = "hessian.overload.method";
./dubbo-common/src/main/java/org/apache/dubbo/config/Constants.java:93:    String ON_INVOKE_METHOD_KEY = "oninvoke.method";
./dubbo-common/src/main/java/org/apache/dubbo/config/Constants.java:95:    String ON_RETURN_METHOD_KEY = "onreturn.method";
./dubbo-common/src/main/java/org/apache/dubbo/config/Constants.java:97:    String ON_THROW_METHOD_KEY = "onthrow.method";
315:    public String getMethodParameter(String method, String key) {
316:        return super.getMethodParameter(method, key);
317-    }
318-
319-    @Override
320:    public String getMethodParameter(String method, String key, String defaultValue) {
321:        return super.getMethodParameter(method, key, defaultValue);
322-    }
323-
324-    @Override
325:    public double getMethodParameter(String method, String key, double defaultValue) {
326:        return super.getMethodParameter(method, key, defaultValue);
327-    }
328-
329-    @Override
330:    public float getMethodParameter(String method, String key, float defaultValue) {
331:        return super.getMethodParameter(method, key, defaultValue);
332-    }
333-
334-    @Override
335:    public long getMethodParameter(String method, String key, long defaultValue) {
336:        return super.getMethodParameter(method, key, defaultValue);
337-    }
338-
339-    @Override
340:    public int getMethodParameter(String method, String key, int defaultValue) {
341:        return super.getMethodParameter(method, key, defaultValue);
342-    }
343-
344-    @Override
345:    public short getMethodParameter(String method, String key, short defaultValue) {
346:        return super.getMethodParameter(method, key, defaultValue);
347-    }
348-
349-    @Override
350:    public byte getMethodParameter(String method, String key, byte defaultValue) {
351:        return super.getMethodParameter(method, key, defaultValue);
352-    }
353-
354-    @Override
355-    public double getMethodPositiveParameter(String method, String key, double defaultValue) {
356-        return super.getMethodPositiveParameter(method, key, defaultValue);
357-    }
358-
359-    @Override
360-    public float getMethodPositiveParameter(String method, String key, float defaultValue) {
361-        return super.getMethodPositiveParameter(method, key, defaultValue);
362-    }
363-
364-    @Override
365-    public long getMethodPositiveParameter(String method, String key, long defaultValue) {
366-        return super.getMethodPositiveParameter(method, key, defaultValue);
367-    }
368-
369-    @Override
370-    public int getMethodPositiveParameter(String method, String key, int defaultValue) {
371-        return super.getMethodPositiveParameter(method, key, defaultValue);
372-    }
373-
--
385:    public char getMethodParameter(String method, String key, char defaultValue) {
386:        return super.getMethodParameter(method, key, defaultValue);
387-    }
388-
389-    @Override
390:    public boolean getMethodParameter(String method, String key, boolean defaultValue) {
391:        return super.getMethodParameter(method, key, defaultValue);
392-    }
393-
394-    @Override
395:    public boolean hasMethodParameter(String method, String key) {
396:        return super.hasMethodParameter(method, key);
397-    }
398-
399-    @Override
400-    public boolean isLocalHost() {
401-        return super.isLocalHost();
402-    }
403-
404-    @Override
405-    public boolean isAnyHost() {
406-        return super.isAnyHost();
407-    }
408-
409-    @Override
410-    public URL addParameterAndEncoded(String key, String value) {
411-        if (StringUtils.isEmpty(value)) {
412-            return this;
413-        }
414-        return addParameter(key, encode(value));
415-    }
416-
417-    @Override
418-    public URL addParameter(String key, boolean value) {

~~~

#### 3. bash

~~~
cd /testbed; sed -n 130,330p dubbo-rpc/dubbo-rpc-api/src/main/java/org/apache/dubbo/rpc/support/RpcUtils.java; sed -n 17,200p dubbo-compatible/src/main/java/com/alibaba/dubbo/rpc/support/RpcUtils.java
~~~

**Result 3**

~~~
exit code 0, 0.2s
    public static Object[] getArguments(Invocation invocation) {
        if ($INVOKE.equals(invocation.getMethodName())
                && invocation.getArguments() != null
                && invocation.getArguments().length > 2
                && invocation.getArguments()[2] instanceof Object[]) {
            return (Object[]) invocation.getArguments()[2];
        }
        return invocation.getArguments();
    }

    public static Class<?>[] getParameterTypes(Invocation invocation) {
        if ($INVOKE.equals(invocation.getMethodName())
                && invocation.getArguments() != null
                && invocation.getArguments().length > 1
                && invocation.getArguments()[1] instanceof String[]) {
            String[] types = (String[]) invocation.getArguments()[1];
            if (types == null) {
                return new Class<?>[0];
            }
            Class<?>[] parameterTypes = new Class<?>[types.length];
            for (int i = 0; i < types.length; i++) {
                parameterTypes[i] = ReflectUtils.forName(types[0]);
            }
            return parameterTypes;
        }
        return invocation.getParameterTypes();
    }

    public static boolean isAsync(URL url, Invocation inv) {
        boolean isAsync;

        if (inv instanceof RpcInvocation) {
            RpcInvocation rpcInvocation = (RpcInvocation) inv;
            if (rpcInvocation.getInvokeMode() != null) {
                return rpcInvocation.getInvokeMode() == InvokeMode.ASYNC;
            }
        }

        if (Boolean.TRUE.toString().equals(inv.getAttachment(ASYNC_KEY))) {
            isAsync = true;
        } else {
            isAsync = url.getMethodParameter(getMethodName(inv), ASYNC_KEY, false);
        }
        return isAsync;
    }

    public static boolean isReturnTypeFuture(Invocation inv) {
        Class<?> clazz;
        if (inv instanceof RpcInvocation) {
            clazz = ((RpcInvocation) inv).getReturnType();
        } else {
            clazz = getReturnType(inv);
        }
        return (clazz != null && CompletableFuture.class.isAssignableFrom(clazz)) || isGenericAsync(inv);
    }

    public static boolean isGenericAsync(Invocation inv) {
        return $INVOKE_ASYNC.equals(inv.getMethodName());
    }

    // check parameterTypesDesc to fix CVE-2020-1948
    public static boolean isGenericCall(String parameterTypesDesc, String method) {
        return ($INVOKE.equals(method) || $INVOKE_ASYNC.equals(method)) && GENERIC_PARAMETER_DESC.equals(parameterTypesDesc);
    }

    // check parameterTypesDesc to fix CVE-2020-1948
    public static boolean isEcho(String parameterTypesDesc, String method) {
        return $ECHO.equals(method) && $ECHO_PARAMETER_DESC.equals(parameterTypesDesc);
    }

    public static InvokeMode getInvokeMode(URL url, Invocation inv) {
        if (inv instanceof RpcInvocation) {
            RpcInvocation rpcInvocation = (RpcInvocation) inv;
            if (rpcInvocation.getInvokeMode() != null) {
                return rpcInvocation.getInvokeMode();
            }
        }

        if (isReturnTypeFuture(inv)) {
            return InvokeMode.FUTURE;
        } else if (isAsync(url, inv)) {
            return InvokeMode.ASYNC;
        } else {
            return InvokeMode.SYNC;
        }
    }

    public static boolean isOneway(URL url, Invocation inv) {
        boolean isOneway;
        if (Boolean.FALSE.toString().equals(inv.getAttachment(RETURN_KEY))) {
            isOneway = true;
        } else {
            isOneway = !url.getMethodParameter(getMethodName(inv), RETURN_KEY, true);
        }
        return isOneway;
    }

    private static Method getMethodByService(Invocation invocation, String service) throws NoSuchMethodException {
        Class<?> invokerInterface = invocation.getInvoker().getInterface();
        Class<?> cls = invokerInterface != null ? ReflectUtils.forName(invokerInterface.getClassLoader(), service)
                : ReflectUtils.forName(service);
        Method method = cls.getMethod(invocation.getMethodName(), invocation.getParameterTypes());
        if (method.getReturnType() == void.class) {
            return null;
        }
        return method;
    }

    public static long getTimeout(Invocation invocation, long defaultTimeout) {
        long timeout = defaultTimeout;
        Object genericTimeout = invocation.getObjectAttachment(TIMEOUT_ATTACHMENT_KEY);
        if (genericTimeout != null) {
            timeout = convertToNumber(genericTimeout, defaultTimeout);
        }
        return timeout;
    }

    public static long getTimeout(URL url, String methodName, RpcContext context, long defaultTimeout) {
        long timeout = defaultTimeout;
        Object genericTimeout = context.getObjectAttachment(TIMEOUT_KEY);
        if (genericTimeout != null) {
            timeout = convertToNumber(genericTimeout, defaultTimeout);
        } else if (url != null) {
            timeout = url.getMethodPositiveParameter(methodName, TIMEOUT_KEY, defaultTimeout);
        }
        return timeout;
    }

    private static long convertToNumber(Object obj, long defaultTimeout) {
        long timeout = 0;
        try {
            if (obj instanceof String) {
                timeout = Long.parseLong((String) obj);
            } else if (obj instanceof Number) {
                timeout = ((Number) obj).longValue();
            } else {
                timeout = Long.parseLong(obj.toString());
            }
        } catch (Exception e) {
            // ignore
        }
        return timeout;
    }
}

package com.alibaba.dubbo.rpc.support;

import com.alibaba.dubbo.common.URL;
import com.alibaba.dubbo.rpc.Invocation;

import java.lang.reflect.Type;

/**
 * 2019-04-18
 */
public class RpcUtils extends org.apache.dubbo.rpc.support.RpcUtils {


    public static Class<?> getReturnType(Invocation invocation) {
        return org.apache.dubbo.rpc.support.RpcUtils.getReturnType(invocation);
    }

    // TODO why not get return type when initialize Invocation?
    public static Type[] getReturnTypes(Invocation invocation) {
        return org.apache.dubbo.rpc.support.RpcUtils.getReturnTypes(invocation);
    }

    public static Long getInvocationId(Invocation inv) {
        return org.apache.dubbo.rpc.support.RpcUtils.getInvocationId(inv);
    }

    /**
     * Idempotent operation: invocation id will be added in async operation by default
     *
     * @param url
     * @param inv
     */
    public static void attachInvocationIdIfAsync(URL url, Invocation inv) {
        org.apache.dubbo.rpc.support.RpcUtils.attachInvocationIdIfAsync(url.getOriginalURL(), inv);
    }


    public static String getMethodName(Invocation invocation) {
        return org.apache.dubbo.rpc.support.RpcUtils.getMethodName(invocation);
    }

    public static Object[] getArguments(Invocation invocation) {
        return org.apache.dubbo.rpc.support.RpcUtils.getArguments(invocation);
    }

    public static Class<?>[] getParameterTypes(Invocation invocation) {
        return org.apache.dubbo.rpc.support.RpcUtils.getParameterTypes(invocation);
    }

    public static boolean isAsync(URL url, Invocation inv) {
        return org.apache.dubbo.rpc.support.RpcUtils.isAsync(url.getOriginalURL(), inv);
    }

    public static boolean isReturnTypeFuture(Invocation inv) {
        return org.apache.dubbo.rpc.support.RpcUtils.isReturnTypeFuture(inv);
    }

    public static boolean isOneway(URL url, Invocation inv) {
        return org.apache.dubbo.rpc.support.RpcUtils.isOneway(url.getOriginalURL(), inv);
    }
}

~~~

#### 4. bash

~~~
cd /testbed; cat dubbo-rpc/dubbo-rpc-api/src/test/java/org/apache/dubbo/rpc/support/RpcUtilsTest.java | sed -n 17,420p
~~~

**Result 4**

~~~
exit code 0, 0.2s
package org.apache.dubbo.rpc.support;

import org.apache.dubbo.common.URL;
import org.apache.dubbo.rpc.Invocation;
import org.apache.dubbo.rpc.Invoker;
import org.apache.dubbo.rpc.RpcInvocation;

import org.junit.jupiter.api.Assertions;
import org.junit.jupiter.api.Test;
import org.junit.jupiter.params.ParameterizedTest;
import org.junit.jupiter.params.provider.CsvSource;

import java.lang.reflect.ParameterizedType;
import java.lang.reflect.Type;
import java.util.HashMap;
import java.util.List;
import java.util.Map;

import static org.apache.dubbo.rpc.Constants.AUTO_ATTACH_INVOCATIONID_KEY;
import static org.junit.jupiter.api.Assertions.assertEquals;
import static org.junit.jupiter.api.Assertions.assertNotNull;
import static org.junit.jupiter.api.Assertions.assertNull;
import static org.junit.jupiter.api.Assertions.assertTrue;
import static org.mockito.BDDMockito.given;
import static org.mockito.Mockito.mock;

public class RpcUtilsTest {

    /**
     * regular scenario: async invocation in URL
     * verify: 1. whether invocationId is set correctly, 2. idempotent or not
     */
    @Test
    public void testAttachInvocationIdIfAsync_normal() {
        URL url = URL.valueOf("dubbo://localhost/?test.async=true");
        Map<String, Object> attachments = new HashMap<>();
        attachments.put("aa", "bb");
        Invocation inv = new RpcInvocation("test", "DemoService", "", new Class[]{}, new String[]{}, attachments);
        RpcUtils.attachInvocationIdIfAsync(url, inv);
        long id1 = RpcUtils.getInvocationId(inv);
        RpcUtils.attachInvocationIdIfAsync(url, inv);
        long id2 = RpcUtils.getInvocationId(inv);
        assertEquals(id1, id2); // verify if it's idempotent
        assertTrue(id1 >= 0);
        assertEquals("bb", attachments.get("aa"));
    }

    /**
     * scenario: sync invocation, no attachment added by default
     * verify: no id attribute added in attachment
     */
    @Test
    public void testAttachInvocationIdIfAsync_sync() {
        URL url = URL.valueOf("dubbo://localhost/");
        Invocation inv = new RpcInvocation("test", "DemoService", "", new Class[]{}, new String[]{});
        RpcUtils.attachInvocationIdIfAsync(url, inv);
        assertNull(RpcUtils.getInvocationId(inv));
    }

    /**
     * scenario: async invocation, add attachment by default
     * verify: no error report when the original attachment is null
     */
    @Test
    public void testAttachInvocationIdIfAsync_nullAttachments() {
        URL url = URL.valueOf("dubbo://localhost/?test.async=true");
        Invocation inv = new RpcInvocation("test", "DemoService", "", new Class[]{}, new String[]{});
        RpcUtils.attachInvocationIdIfAsync(url, inv);
        assertTrue(RpcUtils.getInvocationId(inv) >= 0L);
    }

    /**
     * scenario: explicitly configure to not add attachment
     * verify: no id attribute added in attachment
     */
    @Test
    public void testAttachInvocationIdIfAsync_forceNotAttache() {
        URL url = URL.valueOf("dubbo://localhost/?test.async=true&" + AUTO_ATTACH_INVOCATIONID_KEY + "=false");
        Invocation inv = new RpcInvocation("test", "DemoService", "", new Class[]{}, new String[]{});
        RpcUtils.attachInvocationIdIfAsync(url, inv);
        assertNull(RpcUtils.getInvocationId(inv));
    }

    /**
     * scenario: explicitly configure to add attachment
     * verify: id attribute added in attachment
     */
    @Test
    public void testAttachInvocationIdIfAsync_forceAttache() {
        URL url = URL.valueOf("dubbo://localhost/?" + AUTO_ATTACH_INVOCATIONID_KEY + "=true");
        Invocation inv = new RpcInvocation("test", "DemoService", "", new Class[]{}, new String[]{});
        RpcUtils.attachInvocationIdIfAsync(url, inv);
        assertNotNull(RpcUtils.getInvocationId(inv));
    }

    @Test
    public void testGetReturnType() {
        Class<?> demoServiceClass = DemoService.class;
        String serviceName = demoServiceClass.getName();
        Invoker invoker = mock(Invoker.class);
        given(invoker.getUrl()).willReturn(URL.valueOf("test://127.0.0.1:1/org.apache.dubbo.rpc.support.DemoService?interface=org.apache.dubbo.rpc.support.DemoService"));

        // void sayHello(String name);
        RpcInvocation inv = new RpcInvocation("sayHello", serviceName, "", new Class<?>[]{String.class}, null, null, invoker, null);
        Class<?> returnType = RpcUtils.getReturnType(inv);
        Assertions.assertNull(returnType);

        //String echo(String text);
        RpcInvocation inv1 = new RpcInvocation("echo", serviceName, "", new Class<?>[]{String.class}, null, null, invoker, null);
        Class<?> returnType1 = RpcUtils.getReturnType(inv1);
        Assertions.assertNotNull(returnType1);
        Assertions.assertEquals(String.class, returnType1);

        //int getSize(String[] strs);
        RpcInvocation inv2 = new RpcInvocation("getSize", serviceName, "", new Class<?>[]{String[].class}, null, null, invoker, null);
        Class<?> returnType2 = RpcUtils.getReturnType(inv2);
        Assertions.assertNotNull(returnType2);
        Assertions.assertEquals(int.class, returnType2);

        //Person getPerson(Person person);
        RpcInvocation inv3 = new RpcInvocation("getPerson", serviceName, "", new Class<?>[]{Person.class}, null, null, invoker, null);
        Class<?> returnType3 = RpcUtils.getReturnType(inv3);
        Assertions.assertNotNull(returnType3);
        Assertions.assertEquals(Person.class, returnType3);

        //List<String> testReturnType1(String str);
        RpcInvocation inv4 = new RpcInvocation("testReturnType1", serviceName, "", new Class<?>[]{String.class}, null, null, invoker, null);
        Class<?> returnType4 = RpcUtils.getReturnType(inv4);
        Assertions.assertNotNull(returnType4);
        Assertions.assertEquals(List.class, returnType4);

    }

    @Test
    public void testGetReturnTypes() throws Exception {
        Class<?> demoServiceClass = DemoService.class;
        String serviceName = demoServiceClass.getName();
        Invoker invoker = mock(Invoker.class);
        given(invoker.getUrl()).willReturn(URL.valueOf("test://127.0.0.1:1/org.apache.dubbo.rpc.support.DemoService?interface=org.apache.dubbo.rpc.support.DemoService"));

        RpcInvocation inv = new RpcInvocation("testReturnType", serviceName, "", new Class<?>[]{String.class}, null, null, invoker, null);
        Type[] types = RpcUtils.getReturnTypes(inv);
        Assertions.assertNotNull(types);
        Assertions.assertEquals(2, types.length);
        Assertions.assertEquals(String.class, types[0]);
        Assertions.assertEquals(String.class, types[1]);
        Assertions.assertArrayEquals(types, inv.getReturnTypes());

        RpcInvocation inv1 = new RpcInvocation("testReturnType1", serviceName, "", new Class<?>[]{String.class}, null, null, invoker, null);
        java.lang.reflect.Type[] types1 = RpcUtils.getReturnTypes(inv1);
        Assertions.assertNotNull(types1);
        Assertions.assertEquals(2, types1.length);
        Assertions.assertEquals(List.class, types1[0]);
        Assertions.assertEquals(demoServiceClass.getMethod("testReturnType1", String.class).getGenericReturnType(), types1[1]);
        Assertions.assertArrayEquals(types1, inv1.getReturnTypes());

        RpcInvocation inv2 = new RpcInvocation("testReturnType2", serviceName, "", new Class<?>[]{String.class}, null, null, invoker, null);
        java.lang.reflect.Type[] types2 = RpcUtils.getReturnTypes(inv2);
        Assertions.assertNotNull(types2);
        Assertions.assertEquals(2, types2.length);
        Assertions.assertEquals(String.class, types2[0]);
        Assertions.assertEquals(String.class, types2[1]);
        Assertions.assertArrayEquals(types2, inv2.getReturnTypes());

        RpcInvocation inv3 = new RpcInvocation("testReturnType3", serviceName, "", new Class<?>[]{String.class}, null, null, invoker, null);
        java.lang.reflect.Type[] types3 = RpcUtils.getReturnTypes(inv3);
        Assertions.assertNotNull(types3);
        Assertions.assertEquals(2, types3.length);
        Assertions.assertEquals(List.class, types3[0]);
        java.lang.reflect.Type genericReturnType3 = demoServiceClass.getMethod("testReturnType3", String.class).getGenericReturnType();
        Assertions.assertEquals(((ParameterizedType) genericReturnType3).getActualTypeArguments()[0], types3[1]);
        Assertions.assertArrayEquals(types3, inv3.getReturnTypes());

        RpcInvocation inv4 = new RpcInvocation("testReturnType4", serviceName, "", new Class<?>[]{String.class}, null, null, invoker, null);
        java.lang.reflect.Type[] types4 = RpcUtils.getReturnTypes(inv4);
        Assertions.assertNotNull(types4);
        Assertions.assertEquals(2, types4.length);
        Assertions.assertNull(types4[0]);
        Assertions.assertNull(types4[1]);
        Assertions.assertArrayEquals(types4, inv4.getReturnTypes());

        RpcInvocation inv5 = new RpcInvocation("testReturnType5", serviceName, "", new Class<?>[]{String.class}, null, null, invoker, null);
        java.lang.reflect.Type[] types5 = RpcUtils.getReturnTypes(inv5);
        Assertions.assertNotNull(types5);
        Assertions.assertEquals(2, types5.length);
        Assertions.assertEquals(Map.class, types5[0]);
        java.lang.reflect.Type genericReturnType5 = demoServiceClass.getMethod("testReturnType5", String.class).getGenericReturnType();
        Assertions.assertEquals(((ParameterizedType) genericReturnType5).getActualTypeArguments()[0], types5[1]);
        Assertions.assertArrayEquals(types5, inv5.getReturnTypes());
    }

    @Test
    public void testGetParameterTypes() {
        Class<?> demoServiceClass = DemoService.class;
        String serviceName = demoServiceClass.getName();
        Invoker invoker = mock(Invoker.class);

        // void sayHello(String name);
        RpcInvocation inv1 = new RpcInvocation("sayHello", serviceName, "",
                new Class<?>[]{String.class}, null, null, invoker, null);
        Class<?>[] parameterTypes1 = RpcUtils.getParameterTypes(inv1);
        Assertions.assertNotNull(parameterTypes1);
        Assertions.assertEquals(1, parameterTypes1.length);
        Assertions.assertEquals(String.class, parameterTypes1[0]);

        //long timestamp();
        RpcInvocation inv2 = new RpcInvocation("timestamp", serviceName, "", null, null, null, invoker, null);
        Class<?>[] parameterTypes2 = RpcUtils.getParameterTypes(inv2);
        Assertions.assertEquals(0, parameterTypes2.length);

        //Type enumlength(Type... types);
        RpcInvocation inv3 = new RpcInvocation("enumlength", serviceName, "",
                new Class<?>[]{Type.class, Type.class}, null, null, invoker, null);
        Class<?>[] parameterTypes3 = RpcUtils.getParameterTypes(inv3);
        Assertions.assertNotNull(parameterTypes3);
        Assertions.assertEquals(2, parameterTypes3.length);
        Assertions.assertEquals(Type.class, parameterTypes3[0]);
        Assertions.assertEquals(Type.class, parameterTypes3[1]);

        //byte getbyte(byte arg);
        RpcInvocation inv4 = new RpcInvocation("getbyte", serviceName, "",
                new Class<?>[]{byte.class}, null, null, invoker, null);
        Class<?>[] parameterTypes4 = RpcUtils.getParameterTypes(inv4);
        Assertions.assertNotNull(parameterTypes4);
        Assertions.assertEquals(1, parameterTypes4.length);
        Assertions.assertEquals(byte.class, parameterTypes4[0]);

        //void $invoke(String s1, String s2);
        RpcInvocation inv5 = new RpcInvocation("$invoke", serviceName, "",
                new Class<?>[]{String.class, String[].class},
                new Object[]{"method", new String[]{"java.lang.String", "void", "java.lang.Object"}},
                null, invoker, null);
        Class<?>[] parameterTypes5 = RpcUtils.getParameterTypes(inv5);
        Assertions.assertNotNull(parameterTypes5);
        Assertions.assertEquals(3, parameterTypes5.length);
        Assertions.assertEquals(String.class, parameterTypes5[0]);
        Assertions.assertEquals(String.class, parameterTypes5[1]);
        Assertions.assertEquals(String.class, parameterTypes5[2]);
    }

    @ParameterizedTest
    @CsvSource({
            "echo",
            "stringLength",
            "testReturnType"
    })
    public void testGetMethodName(String methodName) {
        Class<?> demoServiceClass = DemoService.class;
        String serviceName = demoServiceClass.getName();
        Invoker invoker = mock(Invoker.class);

        RpcInvocation inv1 = new RpcInvocation(methodName, serviceName, "",
                new Class<?>[]{String.class}, null, null, invoker, null);
        String actual = RpcUtils.getMethodName(inv1);
        Assertions.assertNotNull(actual);
        Assertions.assertEquals(methodName, actual);
    }

    @ParameterizedTest
    @CsvSource({
            "hello",
            "apache",
            "dubbo"
    })
    public void testGet_$invoke_MethodName(String method) {
        Class<?> demoServiceClass = DemoService.class;
        String serviceName = demoServiceClass.getName();
        Invoker invoker = mock(Invoker.class);

        RpcInvocation inv = new RpcInvocation("$invoke", serviceName, "",
                new Class<?>[]{String.class, String[].class},
                new Object[]{method, new String[]{"java.lang.String", "void", "java.lang.Object"}},
                null, invoker, null);
        String actual = RpcUtils.getMethodName(inv);
        Assertions.assertNotNull(actual);
        Assertions.assertEquals(method, actual);

    }

    @Test
    public void testGet_$invoke_Arguments() {
        Object[] args = new Object[]{"hello", "dubbo", 520};
        Class<?> demoServiceClass = DemoService.class;
        String serviceName = demoServiceClass.getName();
        Invoker invoker = mock(Invoker.class);

        RpcInvocation inv = new RpcInvocation("$invoke", serviceName, "",
                new Class<?>[]{String.class, String[].class, Object[].class},
                new Object[]{"method", new String[]{}, args},
                null, invoker, null);

        Object[] arguments = RpcUtils.getArguments(inv);
        for (int i = 0; i < args.length; i++) {
            Assertions.assertNotNull(arguments[i]);
            Assertions.assertEquals(args[i].getClass().getName(), arguments[i].getClass().getName());
            Assertions.assertEquals(args[i], arguments[i]);
        }
    }

}

~~~

#### 5. bash

~~~
cd /testbed; grep -n -A22 "getMethodParameter(String\|hasMethodParameter(String" dubbo-common/src/main/java/org/apache/dubbo/common/URL.java | head -130; sed -n 700,775p dubbo-rpc/dubbo-rpc-api/src/main/java/org/apache/dubbo/rpc/RpcContext.java; sed -n 50,140p dubbo-rpc/dubbo-rpc-api/src/main/java/org/apache/dubbo/rpc/filter/ContextFilter.java; grep -rnE "RpcUtils\.(isOneway|isAsync|getInvokeMode|isReturnTypeFuture|getTimeout|calculateTimeout|attachInvocationIdIfAsync)" --include=*.java . ; grep -n -A25 "getAttachment(String\|getObjectAttachment(String" dubbo-rpc/dubbo-rpc-api/src/main/java/org/apache/dubbo/rpc/RpcInvocation.java; grep -rn '"\." *+\|HIDE_KEY' --include=*Constants.java . | head; grep -n -B3 -A25 "getAttachment\|RETURN\|ASYNC" dubbo-rpc/dubbo-rpc-api/src/main/java/org/apache/dubbo/rpc/protocol/AbstractInvoker.java
~~~

**Result 5**

~~~
exit code 1, 0.4s
866:    public String getMethodParameter(String method, String key) {
867-        Map<String, String> keyMap = getMethodParameters().get(method);
868-        String value = null;
869-        if (keyMap != null) {
870-            value = keyMap.get(key);
871-        }
872-        if (StringUtils.isEmpty(value)) {
873-            value = parameters.get(key);
874-        }
875-        return value;
876-    }
877-
878:    public String getMethodParameter(String method, String key, String defaultValue) {
879-        String value = getMethodParameter(method, key);
880-        return StringUtils.isEmpty(value) ? defaultValue : value;
881-    }
882-
883:    public double getMethodParameter(String method, String key, double defaultValue) {
884-        Number n = getCachedNumber(method, key);
885-        if (n != null) {
886-            return n.doubleValue();
887-        }
888-        String value = getMethodParameter(method, key);
889-        if (StringUtils.isEmpty(value)) {
890-            return defaultValue;
891-        }
892-        double d = Double.parseDouble(value);
893-        updateCachedNumber(method, key, d);
894-        return d;
895-    }
896-
897:    public float getMethodParameter(String method, String key, float defaultValue) {
898-        Number n = getCachedNumber(method, key);
899-        if (n != null) {
900-            return n.floatValue();
901-        }
902-        String value = getMethodParameter(method, key);
903-        if (StringUtils.isEmpty(value)) {
904-            return defaultValue;
905-        }
906-        float f = Float.parseFloat(value);
907-        updateCachedNumber(method, key, f);
908-        return f;
909-    }
910-
911:    public long getMethodParameter(String method, String key, long defaultValue) {
912-        Number n = getCachedNumber(method, key);
913-        if (n != null) {
914-            return n.longValue();
915-        }
916-        String value = getMethodParameter(method, key);
917-        if (StringUtils.isEmpty(value)) {
918-            return defaultValue;
919-        }
920-        long l = Long.parseLong(value);
921-        updateCachedNumber(method, key, l);
922-        return l;
923-    }
924-
925:    public int getMethodParameter(String method, String key, int defaultValue) {
926-        Number n = getCachedNumber(method, key);
927-        if (n != null) {
928-            return n.intValue();
929-        }
930-        String value = getMethodParameter(method, key);
931-        if (StringUtils.isEmpty(value)) {
932-            return defaultValue;
933-        }
934-        int i = Integer.parseInt(value);
935-        updateCachedNumber(method, key, i);
936-        return i;
937-    }
938-
939:    public short getMethodParameter(String method, String key, short defaultValue) {
940-        Number n = getCachedNumber(method, key);
941-        if (n != null) {
942-            return n.shortValue();
943-        }
944-        String value = getMethodParameter(method, key);
945-        if (StringUtils.isEmpty(value)) {
946-            return defaultValue;
947-        }
948-        short s = Short.parseShort(value);
949-        updateCachedNumber(method, key, s);
950-        return s;
951-    }
952-
953:    public byte getMethodParameter(String method, String key, byte defaultValue) {
954-        Number n = getCachedNumber(method, key);
955-        if (n != null) {
956-            return n.byteValue();
957-        }
958-        String value = getMethodParameter(method, key);
959-        if (StringUtils.isEmpty(value)) {
960-            return defaultValue;
961-        }
962-        byte b = Byte.parseByte(value);
963-        updateCachedNumber(method, key, b);
964-        return b;
965-    }
966-
967-    private Number getCachedNumber(String method, String key) {
968-        Map<String, Number> keyNumber = getMethodNumbers().get(method);
969-        if (keyNumber != null) {
970-            return keyNumber.get(key);
971-        }
972-        return null;
973-    }
974-
975-    private void updateCachedNumber(String method, String key, Number n) {
--
1028:    public char getMethodParameter(String method, String key, char defaultValue) {
1029-        String value = getMethodParameter(method, key);
1030-        return StringUtils.isEmpty(value) ? defaultValue : value.charAt(0);
1031-    }
1032-
1033:    public boolean getMethodParameter(String method, String key, boolean defaultValue) {
1034-        String value = getMethodParameter(method, key);
1035-        return StringUtils.isEmpty(value) ? defaultValue : Boolean.parseBoolean(value);
1036-    }
1037-
1038:    public boolean hasMethodParameter(String method, String key) {
1039-        if (method == null) {
1040-            String suffix = "." + key;
1041-            for (String fullKey : parameters.keySet()) {
1042-                if (fullKey.endsWith(suffix)) {
1043-                    return true;
1044-                }
1045-            }
1046-            return false;
    /**
     * @deprecated Replace to getMethodName(), getParameterTypes(), getArguments()
     */
    @Deprecated
    public Invocation getInvocation() {
        return invocation;
    }

    public RpcContext setInvocation(Invocation invocation) {
        this.invocation = invocation;
        if (invocation != null) {
            setMethodName(invocation.getMethodName());
            setParameterTypes(invocation.getParameterTypes());
            setArguments(invocation.getArguments());
        }
        return this;
    }

    /**
     * Async invocation. Timeout will be handled even if <code>Future.get()</code> is not called.
     *
     * @param callable
     * @return get the return result from <code>future.get()</code>
     */
    @SuppressWarnings("unchecked")
    public <T> CompletableFuture<T> asyncCall(Callable<T> callable) {
        try {
            try {
                setAttachmen
...[240 characters omitted]...
           return (CompletableFuture<T>) o;
                    }
                    return CompletableFuture.completedFuture(o);
                } else {
                    // The service has a normal sync method signature, should get future from RpcContext.
                }
            } catch (Exception e) {
                throw new RpcException(e);
            } finally {
                removeAttachment(ASYNC_KEY);
            }
        } catch (final RpcException e) {
            CompletableFuture<T> exceptionFuture = new CompletableFuture<>();
            exceptionFuture.completeExceptionally(e);
            return exceptionFuture;
        }
        return ((CompletableFuture<T>) getContext().getFuture());
    }

    /**
     * one way async call, send request only, and result is not required
     *
     * @param runnable
     */
    public void asyncCall(Runnable runnable) {
        try {
            setAttachment(RETURN_KEY, Boolean.FALSE.toString());
            runnable.run();
        } catch (Throwable e) {
            // FIXME should put exception in future?
            throw new RpcException("oneway call error ." + e.getMessage(), e);
        } finally {
            removeAttachment(RETURN_KEY);
        }
    }

    /**
     * @return
     * @throws IllegalStateException
     */
    @SuppressWarnings("unchecked")
    public static AsyncContext startAsync() throws IllegalStateException {
        RpcContext currentContext = getContext();


/**
 * ContextFilter set the provider RpcContext with invoker, invocation, local port it is using and host for
 * current execution thread.
 *
 * @see RpcContext
 */
@Activate(group = PROVIDER, order = -10000)
public class ContextFilter implements Filter, Filter.Listener {

    private static final String TAG_KEY = "dubbo.tag";

    private static final Set<String> UNLOADING_KEYS;

    static {
        UNLOADING_KEYS = new HashSet<>(128);
        UNLOADING_KEYS.add(PATH_KEY);
        UNLOADING_KEYS.add(INTERFACE_KEY);
        UNLOADING_KEYS.add(GROUP_KEY);
        UNLOADING_KEYS.add(VERSION_KEY);
        UNLOADING_KEYS.add(DUBBO_VERSION_KEY);
        UNLOADING_KEYS.add(TOKEN_KEY);
        UNLOADING_KEYS.add(TIMEOUT_KEY);
        UNLOADING_KEYS.add(TIMEOUT_ATTACHMENT_KEY);

        // Remove async property to avoid being passed to the following invoke chain.
        UNLOADING_KEYS.add(ASYNC_KEY);
        UNLOADING_KEYS.add(TAG_KEY);
        UNLOADING_KEYS.add(FORCE_USE_TAG);
    }

    @Override
    public Result invoke(Invoker<?> invoker, Invocation invocation) throws RpcException {
        Map<String, Object> attachments = invocation.getObjectAttachments();
        if (attachments != null) {
            Map<String, Object> newAttach = new HashMap<>(attachments.size());
            for (Map.Entry<String, Object> entry : attachments.entrySet()) {
                String key = entry.getKey();
                if (!UNLOADING_KEYS.contains(key)) {
                    newAttach.put(key, entry.getValue());
                }
            }
            attachments = newAttach;
        }

        RpcContext context = RpcContext.getContext();
        context.setInvoker(invoker)
                .setInvocation(invocation)
//                .setAttachments(attachments)  // merged from dubbox
                .setLocalAddress(invoker.getUrl().getHost(), invoker.getUrl().getPort());
        String remoteApplication = (String) invocation.getAttachment(REMOTE_APPLICATION_KEY);
        if (StringUtils.isNotEmpty(remoteApplication)) {
            context.setRemoteApplicationName(remoteApplication);
        } else {
            context.setRemoteApplicationName((String) context.getAttachment(REMOTE_APPLICATION_KEY));
        }

        long timeout = RpcUtils.getTimeout(invocation, -1);
        if (timeout != -1) {
            context.set(TIME_COUNTDOWN_KEY, TimeoutCountDown.newCountDown(timeout, TimeUnit.MILLISECONDS));
        }

        // merged from dubbox
        // we may already added some attachments into RpcContext before this filter (e.g. in rest protocol)
        if (attachments != null) {
            if (context.getObjectAttachments() != null) {
                context.getObjectAttachments().putAll(attachments);
            } else {
                context.setObjectAttachments(attachments);
            }
        }

        if (invocation instanceof RpcInvocation) {
            ((RpcInvocation) invocation).setInvoker(invoker);
        }

        try {
            context.clearAfterEachInvoke(false);
            return invoker.invoke(invocation);
        } finally {
            context.clearAfterEachInvoke(true);
            // IMPORTANT! For async scenario, we must remove context from current thread, so we always create a new RpcContext for the next invoke for the same thread.
            RpcContext.removeContext(true);
            RpcContext.removeServerContext();
        }
    }

    @Override
    public void onResponse(Result appResponse, Invoker<?> invoker, Invocation invocation) {
        // pass attachments to result
./dubbo-rpc/dubbo-rpc-api/src/main/java/org/apache/dubbo/rpc/protocol/AbstractInvoker.java:163:        invocation.setInvokeMode(RpcUtils.getInvokeMode(url, invocation));
./dubbo-rpc/dubbo-rpc-api/src/main/java/org/apache/dubbo/rpc/protocol/AbstractInvoker.java:164:        RpcUtils.attachInvocationIdIfAsync(getUrl(), invocation);
./dubbo-rpc/dubbo-rpc-api/src/main/java/org/apache/dubbo/rpc/protocol/AbstractInvoker.java:199:        if (InvokeMode.SYNC == RpcUtils.getInvokeMode(getUrl(), inv)) {
./dubbo-rpc/dubbo-rpc-api/src/main/java/org/apache/dubbo/rpc/filter/ContextFilter.java:108:        long timeout = RpcUtils.getTimeout(invocation, -1);
./dubbo-rpc/dubbo-rpc-api/src/main/java/org/apache/dubbo/rpc/filter/GenericImplFilter.java:93:            if (RpcUtils.isReturnTypeFuture(invocation)) {
./dubbo-rpc/dubbo-rpc-api/src/test/java/org/apache/dubbo/rpc/support/RpcUtilsTest.java:55:        RpcUtils.attachInvocationIdIfAsync(url, inv);
./dubbo-rpc/dubbo-rpc-api/src/test/java/org/apache/dubbo/rpc/support/RpcUtilsTest.java:57:        RpcUtils.attachInvocationIdIfAsync(url, inv);
./dubbo-rpc/dubbo-rpc-api/src/test/java/org/apache/dubbo/rpc/support/RpcUtilsTest.java:72:        RpcUtils.attachInvocationIdIfAsync(url, inv);
./dubbo-rpc/dubbo-rpc-api/src/test/java/org/apache/dubbo/rpc/support/RpcUtilsTest.java:84:        RpcUtils.attachInvocationIdIfAsync(url, inv);
./dubbo-rpc/dubbo-rpc-api/src/test/java/org/apache/dubbo/rpc/support/RpcUtilsTest.java:96:        RpcUtils.attachInvocationIdIfAsync(url, inv);
./dubbo-rpc/dubbo-rpc-api/src/test/java/org/apache/dubbo/rpc/support/RpcUtilsTest.java:108:        RpcUtils.attachInvocationIdIfAsync(url, inv);
./dubbo-rpc/dubbo-rpc-dubbo/src/main/java/org/apache/dubbo/rpc/protocol/dubbo/ChannelWrappedInvoker.java:70:            if (RpcUtils.isOneway(getUrl(), inv)) { // may have concurrency issue
./dubbo-rpc/dubbo-rpc-dubbo/src/main/java/org/apache/dubbo/rpc/protocol/dubbo/DubboInvoker.java:98:            boolean isOneway = RpcUtils.isOneway(getUrl(), invocation);
./dubbo-rpc/dubbo-rpc-dubbo/src/main/java/org/apache/dubbo/rpc/protocol/dubbo/DubboInvoker.java:172:            timeout = (int) RpcUtils.getTimeout(getUrl(), methodName, RpcContext.getContext(), DEFAULT_TIMEOUT);
./dubbo-compatible/src/main/java/com/alibaba/dubbo/rpc/support/RpcUtils.java:51:        org.apache.dubbo.rpc.support.RpcUtils.attachInvocationIdIfAsync(url.getOriginalURL(), inv);
./dubbo-compatible/src/main/java/com/alibaba/dubbo/rpc/support/RpcUtils.java:68:        return org.apache.dubbo.rpc.support.RpcUtils.isAsync(url.getOriginalURL(), inv);
./dubbo-compatible/src/main/java/com/alibaba/dubbo/rpc/support/RpcUtils.java:72:        return org.apache.dubbo.rpc.support.RpcUtils.isReturnTypeFuture(inv);
./dubbo-compatible/src/main/java/com/alibaba/dubbo/rpc/support/RpcUtils.java:76:        return org.apache.dubbo.rpc.support.RpcUtils.isOneway(url.getOriginalURL(), inv);
./dubbo-cluster/src/main/java/org/apache/dubbo/rpc/cluster/support/AbstractClusterInvoker.java:264:        RpcUtils.attachInvocationIdIfAsync(getUrl(), invocation);
361:    public String getAttachment(String key) {
362-        if (attachments == null) {
363-            return null;
364-        }
365-        Object value = attachments.get(key);
366-        if (value instanceof String) {
367-            return (String) value;
368-        }
369-        return null;
370-    }
371-
372-    @Override
373:    public Object getObjectAttachment(String key) {
374-        if (attachments == null) {
375-            return null;
376-        }
377-        return attachments.get(key);
378-    }
379-
380-    @Override
381-    @Deprecated
382:    public String getAttachment(String key, String defaultValue) {
383-        if (attachments == null) {
384-            return defaultValue;
385-        }
386-        Object value = attachments.get(key);
387-        if (value instanceof String) {
388-            String strValue = (String) value;
389-            if (StringUtils.isEmpty(strValue)) {
390-                return defaultValue;
391-            } else {
392-                return strValue;
393-            }
394-        }
395-        return null;
396-    }
397-
398-    @Deprecated
399:    public Object getObjectAttachment(String key, Object defaultValue) {
400-        if (attachments == null) {
401-            return defaultValue;
402-        }
403-        Object value = attachments.get(key);
404-        if (value == null) {
405-            return defaultValue;
406-        }
407-        return value;
408-    }
409-
410-    public Class<?> getReturnType() {
411-        return returnType;
412-    }
413-
414-    public void setReturnType(Class<?> returnType) {
415-        this.returnType = returnType;
416-    }
417-
418-    public Type[] getReturnTypes() {
419-        return returnTypes;
420-    }
421-
422-    public void setReturnTypes(Type[] returnTypes) {
423-        this.returnTypes = returnTypes;
424-    }

~~~

#### 6. bash

~~~
cd /testbed; grep -rnE "\b(RETURN_KEY|ASYNC_KEY|HIDE_KEY_PREFIX)\b" --include=*.java . | grep "src/main" | grep -v "import static"; sed -n 125,215p dubbo-rpc/dubbo-rpc-api/src/main/java/org/apache/dubbo/rpc/protocol/AbstractInvoker.java; sed -n 85,130p dubbo-rpc/dubbo-rpc-dubbo/src/main/java/org/apache/dubbo/rpc/protocol/dubbo/DubboInvoker.java
~~~

**Result 6**

~~~
exit code 0, 0.3s
./dubbo-rpc/dubbo-rpc-api/src/main/java/org/apache/dubbo/rpc/RpcContext.java:728:                setAttachment(ASYNC_KEY, Boolean.TRUE.toString());
./dubbo-rpc/dubbo-rpc-api/src/main/java/org/apache/dubbo/rpc/RpcContext.java:742:                removeAttachment(ASYNC_KEY);
./dubbo-rpc/dubbo-rpc-api/src/main/java/org/apache/dubbo/rpc/RpcContext.java:759:            setAttachment(RETURN_KEY, Boolean.FALSE.toString());
./dubbo-rpc/dubbo-rpc-api/src/main/java/org/apache/dubbo/rpc/RpcContext.java:765:            removeAttachment(RETURN_KEY);
./dubbo-rpc/dubbo-rpc-api/src/main/java/org/apache/dubbo/rpc/filter/ContextFilter.java:77:        UNLOADING_KEYS.add(ASYNC_KEY);
./dubbo-rpc/dubbo-rpc-api/src/main/java/org/apache/dubbo/rpc/support/MockInvoker.java:243:        if (RETURN_KEY.equalsIgnoreCase(mock)) {
./dubbo-rpc/dubbo-rpc-api/src/main/java/org/apache/dubbo/rpc/support/RpcUtils.java:168:        if (Boolean.TRUE.toString().equals(inv.getAttachment(ASYNC_KEY))) {
./dubbo-rpc/dubbo-rpc-api/src/main/java/org/apache/dubbo/rpc/support/RpcUtils.java:171:            isAsync = url.getMethodParameter(getMethodName(inv), ASYNC_KEY, false);
./dubbo-rpc/dubbo-rpc-api/src/main/java/org/apache/dubbo/rpc/support/RpcUtils.java:219:        if (Boolean.FALSE.toString().equals(inv.getAttachment(RETURN_KEY))) {
./dubbo-rpc/dubbo-rpc-api/src/main/java/org/apache/dubbo/rpc/support/RpcUtils.java:222:            isOneway = !url.getMethodParameter(getMethodName(inv), RETURN_KEY, true);
./dubbo-rpc/dubbo-rpc-api/src/main/java/org/apache/dubbo/rpc/Constants.java:68:    String ASYNC_KEY = "async";
./dubbo-rpc/dubbo-rpc-api/src/main/java/org/apache/dubbo/rpc/Constants.java:70:    String RETURN_KEY = "return";
./dubbo-compatible/src/main/java/com/alibaba/dubbo/rpc/RpcContext.java:315:                setAttachment(Constants.ASYNC_KEY, Boolean.TRUE.toString());
./dubbo-compatible/src/main/java/com/alibaba/dubbo/rpc/RpcContext.java:333:                removeAttachment(Constants.ASYNC_KEY);
./dubbo-compatible/src/main/java/com/alibaba/dubbo/rpc/RpcContext.java:375:            setAttachment(Constants.RETURN_KEY, Boolean.FALSE.toString());
./dubbo-compatible/src/main/java/com/alibaba/dubbo/rpc/RpcContext.java:381:            removeAttachment(Constants.RETURN_KEY);
./dubbo-config/dubbo-config-api/src/main/java/org/apache/dubbo/config/ReferenceConfig.java:291://                    consumerModel.getMethodModel(methodConfig.getName()).addAttribute(ASYNC_KEY, asyncMethodInfo);
./dubbo-cluster/src/main/java/org/apache/dubbo/rpc/cluster/support/MergeableClusterInvoker.java:90:            subInvocation.setAttachment(ASYNC_KEY, "true");
            return;
        }
        setAvailable(false);
    }

    public boolean isDestroyed() {
        return destroyed.get();
    }

    @Override
    public String toString() {
        return getInterface() + " -> " + (getUrl() == null ? "" : getUrl().toString());
    }

    @Override
    public Result invoke(Invocation inv) throws RpcException {
        // if invoker is destroyed due to address refresh from registry, let's allow the current invoke to proceed
        if (destroyed.get()) {
            logger.warn("Invoker for service " + this + " on consumer " + NetUtils.getLocalHost() + " is destroyed, "
                    + ", dubbo version is " + Version.getVersion() + ", this invoker should not be used any longer");
        }
        RpcInvocation invocation = (RpcInvocation) inv;
        invocation.setInvoker(this);
        if (CollectionUtils.isNotEmptyMap(attachment)) {
            invocation.addObjectAttachmentsIfAbsent(attachment);
        }

        Map<String, Object> contextAttachments = RpcContext.getContext().getObjectAttachments();
        if (CollectionUtils.isNotEmptyMap(contextAttachments)) {
            /**
             * invocation.addAttachmentsIfAbsent(context){@link RpcInvocation#addAttachmentsIfAbsent(Map)}should not be used here,
             * because the {@link RpcContext#setAttachment(String, String)} is passed in the Filter when the call is triggered
             * by the built-in retry mechanism of the Dubbo. The attachment to update RpcContext will no longer work, which is
             * a mistake in most cases (for example, through Filter to RpcContext output traceId and spanId and other information).
             */
            invocation.addObjectAttachments(contextAttachments);
        }

        invocation.setInvokeMode(RpcUtils.getInvokeMode(url, invocation));
        RpcUtils.attachInvocationIdIfAsync(getUrl(), invocation);

        Byte serializationId = CodecSupport.getIDByName(getUrl().getParameter(SERIALIZATION_KEY, DEFAULT_REMOTING_SERIALIZATION));
        if (serializationId != null) {
            invocation.put(SERIALIZATION_ID_KEY, serializationId);
        }

        AsyncRpcResult asyncResult;
        try {
            asyncResult = (AsyncRpcResult) doInvoke(invocation);
        } catch (InvocationTargetException e) { // biz exception
            Throwable te = e.getTargetException();
            if (te == null) {
                asyncResult = AsyncRpcResult.newDefaultAsyncResult(null, e, invocation);
            } else {
                if (te instanceof RpcException) {
                    ((RpcException) te).setCode(RpcException.BIZ_EXCEPTION);
                }
                asyncResult = AsyncRpcResult.newDefaultAsyncResult(null, te, invocation);
            }
        } catch (RpcException e) {
            if (e.isBiz()) {
                asyncResult = AsyncRpcResult.newDefaultAsyncResult(null, e, invocation);
            } else {
                throw e;
            }
        } catch (Throwable e) {
            asyncResult = AsyncRpcResult.newDefaultAsyncResult(null, e, invocation);
        }
        RpcContext.getContext().setFuture(new FutureAdapter(asyncResult.getResponseFuture()));
        return asyncResult;
    }

    protected ExecutorService getCallbackExecutor(URL url, Invocation inv) {
        ExecutorService sharedExecutor = ExtensionLoader.getExtensionLoader(ExecutorRepository.class).getDefaultExtension().getExecutor(url);
        if (InvokeMode.SYNC == RpcUtils.getInvokeMode(getUrl(), inv)) {
            return new ThreadlessExecutor(sharedExecutor);
        } else {
            return sharedExecutor;
        }
    }

    protected abstract Result doInvoke(Invocation invocation) throws Throwable;

}
    protected Result doInvoke(final Invocation invocation) throws Throwable {
        RpcInvocation inv = (RpcInvocation) invocation;
        final String methodName = RpcUtils.getMethodName(invocation);
        inv.setAttachment(PATH_KEY, getUrl().getPath());
        inv.setAttachment(VERSION_KEY, version);

        ExchangeClient currentClient;
        if (clients.length == 1) {
            currentClient = clients[0];
        } else {
            currentClient = clients[index.getAndIncrement() % clients.length];
        }
        try {
            boolean isOneway = RpcUtils.isOneway(getUrl(), invocation);
            int timeout = calculateTimeout(invocation, methodName);
            invocation.put(TIMEOUT_KEY, timeout);
            if (isOneway) {
                boolean isSent = getUrl().getMethodParameter(methodName, Constants.SENT_KEY, false);
                currentClient.send(inv, isSent);
                return AsyncRpcResult.newDefaultAsyncResult(invocation);
            } else {
                ExecutorService executor = getCallbackExecutor(getUrl(), inv);
                CompletableFuture<AppResponse> appResponseFuture =
                        currentClient.request(inv, timeout, executor).thenApply(obj -> (AppResponse) obj);
                // save for 2.6.x compatibility, for example, TraceFilter in Zipkin uses com.alibaba.xxx.FutureAdapter
                FutureContext.getContext().setCompatibleFuture(appResponseFuture);
                AsyncRpcResult result = new AsyncRpcResult(appResponseFuture, inv);
                result.setExecutor(executor);
                return result;
            }
        } catch (TimeoutException e) {
            throw new RpcException(RpcException.TIMEOUT_EXCEPTION, "Invoke remote method timeout. method: " + invocation.getMethodName() + ", provider: " + getUrl() + ", cause: " + e.getMessage(), e);
        } catch (RemotingException e) {
            throw new RpcException(RpcException.NETWORK_EXCEPTION, "Failed to invoke remote method: " + invocation.getMethodName() + ", provider: " + getUrl() + ", cause: " + e.getMessage(), e);
        }
    }

    @Override
    public boolean isAvailable() {
        if (!super.isAvailable()) {
            return false;
        }
        for (ExchangeClient client : clients) {
            if (client.isConnected() && !client.hasAttribute(Constants.CHANNEL_ATTRIBUTE_READONLY_KEY)) {
                //cannot write == not Available ?
                return true;

~~~

#### 7. bash

~~~
cd /testbed; sed -n 17,140p dubbo-rpc/dubbo-rpc-api/src/test/java/org/apache/dubbo/rpc/filter/ContextFilterTest.java; git log --oneline -S"ASYNC_KEY" -- dubbo-rpc/dubbo-rpc-api/src/main/java/org/apache/dubbo/rpc/filter/ContextFilter.java dubbo-rpc/dubbo-rpc-api/src/main/java/org/apache/dubbo/rpc/support/RpcUtils.java; find . -name "RpcUtils*" -path "*compatible*"; sed -n 17,50p dubbo-rpc/dubbo-rpc-api/src/main/java/org/apache/dubbo/rpc/filter/ContextFilter.java; ls dubbo-rpc/dubbo-rpc-api/target | head
~~~

**Result 7**

~~~
exit code 0, 0.4s
package org.apache.dubbo.rpc.filter;

import org.apache.dubbo.common.URL;
import org.apache.dubbo.rpc.AppResponse;
import org.apache.dubbo.rpc.Filter;
import org.apache.dubbo.rpc.Invocation;
import org.apache.dubbo.rpc.Invoker;
import org.apache.dubbo.rpc.Result;
import org.apache.dubbo.rpc.RpcContext;
import org.apache.dubbo.rpc.support.DemoService;
import org.apache.dubbo.rpc.support.MockInvocation;
import org.apache.dubbo.rpc.support.MyInvoker;

import org.junit.jupiter.api.Test;

import static org.junit.jupiter.api.Assertions.assertNull;
import static org.mockito.BDDMockito.given;
import static org.mockito.Mockito.mock;

/**
 * ContextFilterTest.java
 * TODO need to enhance assertion
 */
public class ContextFilterTest {

    Filter contextFilter = new ContextFilter();
    Invoker<DemoService> invoker;
    Invocation invocation;

    @SuppressWarnings("unchecked")
    @Test
    public void testSetContext() {
        invocation = mock(Invocation.class);
        given(invocation.getMethodName()).willReturn("$enumlength");
        given(invocation.getParameterTypes()).willReturn(new Class<?>[]{Enum.class});
        given(invocation.getArguments()).willReturn(new Object[]{"hello"});
        given(invocation.getObjectAttachments()).willReturn(null);

        invoker = mock(Invoker.class);
        given(invoker.isAvailable()).willReturn(true);
        given(invoker.getInterface()).willReturn(DemoService.class);
        AppResponse result = new AppResponse();
        result.setValue("High");
        given(invoker.invoke(invocation)).willReturn(result);
        URL url = URL.valueOf("test://test:11/test?group=dubbo&version=1.1");
        given(invoker.getUrl()).willReturn(url);

        contextFilter.invoke(invoker, invocation);
        assertNull(RpcContext.getContext().getInvoker());
    }

    @Test
    public void testWithAttachments() {
        URL url = URL.valueOf("test://test:11/test?group=dubbo&version=1.1");
        Invoker<DemoService> invoker = new MyInvoker<DemoService>(url);
        Invocation invocation = new MockInvocation();
        Result result = contextFilter.invoke(invoker, invocation);
        assertNull(RpcContext.getContext().getInvoker());
    }
}5d32b86f2 Merge changes from 2.7.2-release (#4259)
b5a078f18 performance tuning: save rpcinvocation allocation (#4215)
e69086400 [DUBBO-3137]: step3 - start to use RpcConstants (#4038)
b055991b3 Merge pull request #1957, enhancements for the new async way of Dubbo.
e92a55364 Repackage to org apache (#1941)
./dubbo-compatible/src/main/java/com/alibaba/dubbo/rpc/support/RpcUtils.java
./dubbo-compatible/target/classes/com/alibaba/dubbo/rpc/support/RpcUtils.class
package org.apache.dubbo.rpc.filter;

import org.apache.dubbo.common.extension.Activate;
import org.apache.dubbo.common.utils.StringUtils;
import org.apache.dubbo.rpc.Filter;
import org.apache.dubbo.rpc.Invocation;
import org.apache.dubbo.rpc.Invoker;
import org.apache.dubbo.rpc.Result;
import org.apache.dubbo.rpc.RpcContext;
import org.apache.dubbo.rpc.RpcException;
import org.apache.dubbo.rpc.RpcInvocation;
import org.apache.dubbo.rpc.TimeoutCountDown;
import org.apache.dubbo.rpc.support.RpcUtils;

import java.util.HashMap;
import java.util.HashSet;
import java.util.Map;
import java.util.Set;
import java.util.concurrent.TimeUnit;

import static org.apache.dubbo.common.constants.CommonConstants.DUBBO_VERSION_KEY;
import static org.apache.dubbo.common.constants.CommonConstants.GROUP_KEY;
import static org.apache.dubbo.common.constants.CommonConstants.INTERFACE_KEY;
import static org.apache.dubbo.common.constants.CommonConstants.PATH_KEY;
import static org.apache.dubbo.common.constants.CommonConstants.PROVIDER;
import static org.apache.dubbo.common.constants.CommonConstants.REMOTE_APPLICATION_KEY;
import static org.apache.dubbo.common.constants.CommonConstants.TIMEOUT_ATTACHMENT_KEY;
import static org.apache.dubbo.common.constants.CommonConstants.TIMEOUT_KEY;
import static org.apache.dubbo.common.constants.CommonConstants.TIME_COUNTDOWN_KEY;
import static org.apache.dubbo.common.constants.CommonConstants.VERSION_KEY;
import static org.apache.dubbo.rpc.Constants.ASYNC_KEY;
import static org.apache.dubbo.rpc.Constants.FORCE_USE_TAG;
import static org.apache.dubbo.rpc.Constants.TOKEN_KEY;

classes
generated-sources
generated-test-sources
jacoco.exec
maven-shared-archive-resources
maven-status
site
surefire-reports
test-classes

~~~

**Solver note**

~~~
I'm adding tests for both predicates, the priority levels, the callers, and the unchanged defaults first, since ContextFilter already strips async and the new overrides could leak the same way.


~~~

#### 8. edit

~~~
{
 "path": "/testbed/dubbo-rpc/dubbo-rpc-api/src/test/java/org/apache/dubbo/rpc/support/RpcUtilsTest.java",
 "old": "            Assertions.assertEquals(args[i], arguments[i]);\n        }\n    }\n",
 "new": "            Assertions.assertEquals(args[i], arguments[i]);\n        }\n    }\n\n    /**\n     * priority: method attachment > attachment > method parameter in URL > parameter in URL > default.\n     * columns: URL query, method level attachment, attachment, expected value of the setting\n     */\n    @ParameterizedTest\n    @CsvSource({\n            // attachment overrides URL, in both directions\n            \"test.KEY=false, , true, true\",\n            \"test.KEY=true, , false, false\",\n            \"KEY=false, , true, true\",\n            \"KEY=true, , false, false\",\n            // method level attachment overrides everything\n            \"test.KEY=false, true, , true\",\n            \"test.KEY=true, false, , false\",\n            \"test.KEY=false, true, false, true\",\n            \"test.KEY=true, false, true, false\",\n            \"a=b, true, false, true\",\n            \"a=b, false, true, false\",\n            // attachment only\n            \"a=b, , true, true\",\n            \"a=b, , false, false\",\n            // URL only\n            \"test.KEY=true, , , true\",\n            \"test.KEY=false, , , false\",\n            \"KEY=true, , , true\",\n            \"KEY=false, , , false\",\n            \"KEY=true&test.KEY=false, , , false\",\n            \"KEY=false&test.KEY=true, , , true\",\n            \"KEY=false&other.KEY=true, , , false\",\n            // an empty attachment is not a setting\n            \"test.KEY=true, '', '', true\",\n            \"test.KEY=false, '', '', false\",\n            \"test.KEY=false, '', true, true\"\n    })\n    public void testAsyncAndOnewayPriority(String query, String methodAttachment, String attachment, boolean expected) {\n        for (boolean generic : new boolean[]{false, true}) {\n            URL asyncUrl = URL.valueOf(\"dubbo://localhost/?\" + query.replace(\"KEY\", \"async\"));\n            RpcInvocation asyncInv = newInvocation(generic, \"async\", methodAttachment, attachment);\n            assertEquals(expected, RpcUtils.isAsync(asyncUrl, asyncInv));\n            assertEquals(expected ? InvokeMode.ASYNC : InvokeMode.SYNC, RpcUtils.getInvokeMode(asyncUrl, asyncInv));\n            RpcUtils.attachInvocationIdIfAsync(asyncUrl, asyncInv);\n            assertEquals(expected, RpcUtils.getInvocationId(asyncInv) != null);\n\n            URL returnUrl = URL.valueOf(\"dubbo://localhost/?\" + query.replace(\"KEY\", \"return\"));\n            RpcInvocation returnInv = newInvocation(generic, \"return\", methodAttachment, attachment);\n            assertEquals(!expected, RpcUtils.isOneway(returnUrl, returnInv));\n        }\n    }\n\n    @Test\n    public void testAsyncAndOnewayDefault() {\n        URL url = URL.valueOf(\"dubbo://localhost/\");\n        RpcInvocation inv = newInvocation(false, \"async\", null, null);\n        Assertions.assertFalse(RpcUtils.isAsync(url, inv));\n        Assertions.assertFalse(RpcUtils.isOneway(url, inv));\n\n        // settings of other methods are ignored\n        inv.setAttachment(\"other.async\", \"true\");\n        inv.setAttachment(\"other.return\", \"false\");\n        Assertions.assertFalse(RpcUtils.isAsync(url, inv));\n        Assertions.assertFalse(RpcUtils.isOneway(url, inv));\n    }\n\n    @Test\n    public void testIsAsyncInvokeModeFirst() {\n        URL url = URL.valueOf(\"dubbo://localhost/?test.async=false\");\n        RpcInvocation inv = newInvocation(false, \"async\", \"false\", \"false\");\n        inv.setInvokeMode(InvokeMode.ASYNC);\n        assertTrue(RpcUtils.isAsync(url, inv));\n    }\n\n    private static RpcInvocation newInvocation(boolean generic, String key, String methodAttachment, String attachment) {\n        RpcInvocation inv = generic\n                ? new RpcInvocation(\"$invoke\", \"DemoService\", \"\",\n                new Class<?>[]{String.class, String[].class, Object[].class},\n                new Object[]{\"test\", new String[]{}, new Object[]{}})\n                : new RpcInvocation(\"test\", \"DemoService\", \"\", new Class[]{}, new String[]{});\n        if (methodAttachment != null) {\n            inv.setAttachment(\"test.\" + key, methodAttachment);\n        }\n        if (attachment != null) {\n            inv.setAttachment(key, attachment);\n        }\n        return inv;\n    }\n"
}
~~~

**Result 8**

~~~
Edited /testbed/dubbo-rpc/dubbo-rpc-api/src/test/java/org/apache/dubbo/rpc/support/RpcUtilsTest.java (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 9. edit

~~~
{
 "path": "/testbed/dubbo-rpc/dubbo-rpc-api/src/test/java/org/apache/dubbo/rpc/support/RpcUtilsTest.java",
 "old": "import org.apache.dubbo.rpc.Invocation;\n",
 "new": "import org.apache.dubbo.rpc.Invocation;\nimport org.apache.dubbo.rpc.InvokeMode;\n"
}
~~~

**Result 9**

~~~
Edited /testbed/dubbo-rpc/dubbo-rpc-api/src/test/java/org/apache/dubbo/rpc/support/RpcUtilsTest.java (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 10. edit

~~~
{
 "path": "/testbed/dubbo-rpc/dubbo-rpc-api/src/test/java/org/apache/dubbo/rpc/filter/ContextFilterTest.java",
 "old": "        Result result = contextFilter.invoke(invoker, invocation);\n        assertNull(RpcContext.getContext().getInvoker());\n    }\n",
 "new": "        Result result = contextFilter.invoke(invoker, invocation);\n        assertNull(RpcContext.getContext().getInvoker());\n    }\n\n    /**\n     * async/return settings only concern the current call, they must not reach the calls made by the provider\n     */\n    @SuppressWarnings(\"unchecked\")\n    @Test\n    public void testInvokeSettingsNotPassedOn() {\n        RpcInvocation invocation = new RpcInvocation(\"test\", \"DemoService\", \"\", new Class<?>[]{}, new Object[]{});\n        invocation.setAttachment(\"async\", \"true\");\n        invocation.setAttachment(\"test.async\", \"true\");\n        invocation.setAttachment(\"return\", \"true\");\n        invocation.setAttachment(\"test.return\", \"true\");\n        invocation.setAttachment(\"aa\", \"bb\");\n\n        Map<String, Object> passedOn = new HashMap<>();\n        Invoker<DemoService> invoker = mock(Invoker.class);\n        given(invoker.getUrl()).willReturn(URL.valueOf(\"test://test:11/test?group=dubbo&version=1.1\"));\n        given(invoker.invoke(invocation)).willAnswer(i -> {\n            passedOn.putAll(RpcContext.getContext().getObjectAttachments());\n            return new AppResponse();\n        });\n\n        RpcContext.removeContext();\n        contextFilter.invoke(invoker, invocation);\n        assertEquals(Collections.singletonMap(\"aa\", \"bb\"), passedOn);\n    }\n"
}
~~~

**Result 10**

~~~
Edited /testbed/dubbo-rpc/dubbo-rpc-api/src/test/java/org/apache/dubbo/rpc/filter/ContextFilterTest.java (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 11. edit

~~~
{
 "path": "/testbed/dubbo-rpc/dubbo-rpc-api/src/test/java/org/apache/dubbo/rpc/filter/ContextFilterTest.java",
 "old": "import org.apache.dubbo.rpc.RpcContext;\n",
 "new": "import org.apache.dubbo.rpc.RpcContext;\nimport org.apache.dubbo.rpc.RpcInvocation;\n"
}
~~~

**Result 11**

~~~
Edited /testbed/dubbo-rpc/dubbo-rpc-api/src/test/java/org/apache/dubbo/rpc/filter/ContextFilterTest.java (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 12. edit

~~~
{
 "path": "/testbed/dubbo-rpc/dubbo-rpc-api/src/test/java/org/apache/dubbo/rpc/filter/ContextFilterTest.java",
 "old": "import static org.junit.jupiter.api.Assertions.assertNull;\n",
 "new": "import java.util.Collections;\nimport java.util.HashMap;\nimport java.util.Map;\n\nimport static org.junit.jupiter.api.Assertions.assertEquals;\nimport static org.junit.jupiter.api.Assertions.assertNull;\n"
}
~~~

**Result 12**

~~~
Edited /testbed/dubbo-rpc/dubbo-rpc-api/src/test/java/org/apache/dubbo/rpc/filter/ContextFilterTest.java (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 13. bash

~~~
{
 "command": "cd /testbed; mvn -o -q -pl dubbo-rpc/dubbo-rpc-api -am test -DfailIfNoTests=false -Dtest='RpcUtilsTest,ContextFilterTest' 2>&1 | grep -E \"ERROR|Tests run|BUILD\" | head -50",
 "timeout_s": 900
}
~~~

**Result 13**

~~~
exit code 0, 4.9s
[ERROR] Failed to execute goal org.apache.maven.plugins:maven-surefire-plugin:3.2.5:test (default-test) on project dubbo-build-tools: No tests matching pattern "RpcUtilsTest, ContextFilterTest" were executed! (Set -Dsurefire.failIfNoSpecifiedTests=false to ignore this error.) -> [Help 1]
[ERROR]
[ERROR] To see the full stack trace of the errors, re-run Maven with the -e switch.
[ERROR] Re-run Maven using the -X switch to enable full debug logging.
[ERROR]
[ERROR] For more information about the errors and possible solutions, please read the following articles:
[ERROR] [Help 1] http://cwiki.apache.org/confluence/display/MAVEN/MojoFailureException

~~~

#### 14. bash

~~~
{
 "command": "cd /testbed; mvn -o -q -pl dubbo-rpc/dubbo-rpc-api -am test -DfailIfNoTests=false -Dsurefire.failIfNoSpecifiedTests=false -Dtest='RpcUtilsTest,ContextFilterTest' 2>&1 | grep -E \"ERROR|Tests run|BUILD\" | cut -c1-220 | head -60",
 "timeout_s": 1200
}
~~~

**Result 14**

~~~
exit code 0, 21.7s
[ERROR] Tests run: 3, Failures: 1, Errors: 0, Skipped: 0, Time elapsed: 1.436 s <<< FAILURE! - in org.apache.dubbo.rpc.filter.ContextFilterTest
[ERROR] testInvokeSettingsNotPassedOn  Time elapsed: 1.211 s  <<< FAILURE!
[ERROR] Tests run: 39, Failures: 11, Errors: 0, Skipped: 0, Time elapsed: 0.191 s <<< FAILURE! - in org.apache.dubbo.rpc.support.RpcUtilsTest
[ERROR] testAsyncAndOnewayPriority{String, String, String, boolean}[1]  Time elapsed: 0.007 s  <<< FAILURE!
[ERROR] testAsyncAndOnewayPriority{String, String, String, boolean}[2]  Time elapsed: 0.002 s  <<< FAILURE!
[ERROR] testAsyncAndOnewayPriority{String, String, String, boolean}[3]  Time elapsed: 0.001 s  <<< FAILURE!
[ERROR] testAsyncAndOnewayPriority{String, String, String, boolean}[4]  Time elapsed: 0 s  <<< FAILURE!
[ERROR] testAsyncAndOnewayPriority{String, String, String, boolean}[5]  Time elapsed: 0 s  <<< FAILURE!
[ERROR] testAsyncAndOnewayPriority{String, String, String, boolean}[6]  Time elapsed: 0.002 s  <<< FAILURE!
[ERROR] testAsyncAndOnewayPriority{String, String, String, boolean}[7]  Time elapsed: 0.001 s  <<< FAILURE!
[ERROR] testAsyncAndOnewayPriority{String, String, String, boolean}[8]  Time elapsed: 0.005 s  <<< FAILURE!
[ERROR] testAsyncAndOnewayPriority{String, String, String, boolean}[9]  Time elapsed: 0 s  <<< FAILURE!
[ERROR] testAsyncAndOnewayPriority{String, String, String, boolean}[10]  Time elapsed: 0 s  <<< FAILURE!
[ERROR] testAsyncAndOnewayPriority{String, String, String, boolean}[22]  Time elapsed: 0.002 s  <<< FAILURE!
[ERROR] Failures:
[ERROR]   ContextFilterTest.testInvokeSettingsNotPassedOn:106 expected: <{aa=bb}> but was: <{aa=bb, test.return=true, test.async=true, return=true}>
[ERROR]   RpcUtilsTest.testAsyncAndOnewayPriority:355 expected: <false> but was: <true>
[ERROR]   RpcUtilsTest.testAsyncAndOnewayPriority:362 expected: <false> but was: <true>
[ERROR]   RpcUtilsTest.testAsyncAndOnewayPriority:362 expected: <false> but was: <true>
[ERROR]   RpcUtilsTest.testAsyncAndOnewayPriority:355 expected: <false> but was: <true>
[ERROR]   RpcUtilsTest.testAsyncAndOnewayPriority:362 expected: <false> but was: <true>
[ERROR]   RpcUtilsTest.testAsyncAndOnewayPriority:355 expected: <false> but was: <true>
[ERROR]   RpcUtilsTest.testAsyncAndOnewayPriority:355 expected: <true> but was: <false>
[ERROR]   RpcUtilsTest.testAsyncAndOnewayPriority:355 expected: <false> but was: <true>
[ERROR]   RpcUtilsTest.testAsyncAndOnewayPriority:355 expected: <true> but was: <false>
[ERROR]   RpcUtilsTest.testAsyncAndOnewayPriority:355 expected: <false> but was: <true>
[ERROR]   RpcUtilsTest.testAsyncAndOnewayPriority:355 expected: <true> but was: <false>
[ERROR] Tests run: 42, Failures: 12, Errors: 0, Skipped: 0
[ERROR] Failed to execute goal org.apache.maven.plugins:maven-surefire-plugin:2.22.2:test (default-test) on project dubbo-rpc-api: There are test failures.
[ERROR]
[ERROR] Please refer to /testbed/dubbo-rpc/dubbo-rpc-api/target/surefire-reports for the individual test results.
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
[ERROR]   mvn <args> -rf :dubbo-rpc-api

~~~

**Assistant**

~~~
The failures are exactly the override cases. The URL-only, default and empty-value cases already pass. Now the fix: one shared lookup used by both predicates.
~~~

#### 15. edit

~~~
{
 "path": "/testbed/dubbo-rpc/dubbo-rpc-api/src/main/java/org/apache/dubbo/rpc/support/RpcUtils.java",
 "old": "        boolean isAsync;\n\n        if (inv instanceof RpcInvocation) {\n            RpcInvocation rpcInvocation = (RpcInvocation) inv;\n            if (rpcInvocation.getInvokeMode() != null) {\n                return rpcInvocation.getInvokeMode() == InvokeMode.ASYNC;\n            }\n        }\n\n        if (Boolean.TRUE.toString().equals(inv.getAttachment(ASYNC_KEY))) {\n            isAsync = true;\n        } else {\n            isAsync = url.getMethodParameter(getMethodName(inv), ASYNC_KEY, false);\n        }\n        return isAsync;\n    }\n",
 "new": "        if (inv instanceof RpcInvocation) {\n            RpcInvocation rpcInvocation = (RpcInvocation) inv;\n            if (rpcInvocation.getInvokeMode() != null) {\n                return rpcInvocation.getInvokeMode() == InvokeMode.ASYNC;\n            }\n        }\n\n        return getInvokeSetting(url, inv, ASYNC_KEY, false);\n    }\n\n    /**\n     * Get a boolean setting of the invocation. What is set in code for this call goes before what is configured in the\n     * URL, and on both sides the method level goes first:\n     * <ol>\n     * <li>attachment <code>methodName.key</code></li>\n     * <li>attachment <code>key</code></li>\n     * <li>URL parameter <code>methodName.key</code></li>\n     * <li>URL parameter <code>key</code></li>\n     * </ol>\n     * An empty value is treated as not set.\n     */\n    private static boolean getInvokeSetting(URL url, Invocation inv, String key, boolean defaultValue) {\n        String methodName = getMethodName(inv);\n        String value = inv.getAttachment(methodName + \".\" + key);\n        if (StringUtils.isEmpty(value)) {\n            value = inv.getAttachment(key);\n        }\n        if (StringUtils.isEmpty(value)) {\n            return url.getMethodParameter(methodName, key, defaultValue);\n        }\n        return Boolean.parseBoolean(value);\n    }\n"
}
~~~

**Result 15**

~~~
Edited /testbed/dubbo-rpc/dubbo-rpc-api/src/main/java/org/apache/dubbo/rpc/support/RpcUtils.java (1 replacement(s)).
~~~

#### 16. edit

~~~
{
 "path": "/testbed/dubbo-rpc/dubbo-rpc-api/src/main/java/org/apache/dubbo/rpc/support/RpcUtils.java",
 "old": "        boolean isOneway;\n        if (Boolean.FALSE.toString().equals(inv.getAttachment(RETURN_KEY))) {\n            isOneway = true;\n        } else {\n            isOneway = !url.getMethodParameter(getMethodName(inv), RETURN_KEY, true);\n        }\n        return isOneway;\n",
 "new": "        return !getInvokeSetting(url, inv, RETURN_KEY, true);\n"
}
~~~

**Result 16**

~~~
Edited /testbed/dubbo-rpc/dubbo-rpc-api/src/main/java/org/apache/dubbo/rpc/support/RpcUtils.java (1 replacement(s)).
~~~

#### 17. edit

~~~
{
 "path": "/testbed/dubbo-rpc/dubbo-rpc-api/src/main/java/org/apache/dubbo/rpc/filter/ContextFilter.java",
 "old": "        // Remove async property to avoid being passed to the following invoke chain.\n        UNLOADING_KEYS.add(ASYNC_KEY);\n",
 "new": "        // Remove async and return property to avoid being passed to the following invoke chain.\n        UNLOADING_KEYS.add(ASYNC_KEY);\n        UNLOADING_KEYS.add(RETURN_KEY);\n"
}
~~~

**Result 17**

~~~
Edited /testbed/dubbo-rpc/dubbo-rpc-api/src/main/java/org/apache/dubbo/rpc/filter/ContextFilter.java (1 replacement(s)).
~~~

#### 18. edit

~~~
{
 "path": "/testbed/dubbo-rpc/dubbo-rpc-api/src/main/java/org/apache/dubbo/rpc/filter/ContextFilter.java",
 "old": "                    newAttach.put(key, entry.getValue());\n                }\n            }\n",
 "new": "                    newAttach.put(key, entry.getValue());\n                }\n            }\n            // the method level form of the async and return property\n            String methodName = RpcUtils.getMethodName(invocation);\n            newAttach.remove(methodName + \".\" + ASYNC_KEY);\n            newAttach.remove(methodName + \".\" + RETURN_KEY);\n"
}
~~~

**Result 18**

~~~
Edited /testbed/dubbo-rpc/dubbo-rpc-api/src/main/java/org/apache/dubbo/rpc/filter/ContextFilter.java (1 replacement(s)).
~~~

#### 19. edit

~~~
{
 "path": "/testbed/dubbo-rpc/dubbo-rpc-api/src/main/java/org/apache/dubbo/rpc/filter/ContextFilter.java",
 "old": "import static org.apache.dubbo.rpc.Constants.FORCE_USE_TAG;\n",
 "new": "import static org.apache.dubbo.rpc.Constants.FORCE_USE_TAG;\nimport static org.apache.dubbo.rpc.Constants.RETURN_KEY;\n"
}
~~~

**Result 19**

~~~
Edited /testbed/dubbo-rpc/dubbo-rpc-api/src/main/java/org/apache/dubbo/rpc/filter/ContextFilter.java (1 replacement(s)).
~~~

#### 20. bash

~~~
{
 "command": "cd /testbed; mvn -o -pl dubbo-rpc/dubbo-rpc-api,dubbo-rpc/dubbo-rpc-dubbo,dubbo-cluster,dubbo-compatible -am test -fae -DfailIfNoTests=false -Dsurefire.failIfNoSpecifiedTests=false -Dtest='org.apache.dubbo.rpc.**.*Test,RpcContextTest,RpcUtilsTest' > /tmp/o.log 2>&1; grep -E \"ERROR|Tests run:.*[^s]$|SUCCESS|FAILURE|SKIPPED\" /tmp/o.log | cut -c1-220 | tail -60; git status --short",
 "timeout_s": 2400
}
~~~

**Result 20**

~~~
exit code 0, 502.8s
[INFO] Tests run: 3, Failures: 0, Errors: 0, Skipped: 0
[INFO] dubbo-build-tools 1.0.0 ............................ SUCCESS [  1.398 s]
[INFO] dubbo-parent 2.7.11-SNAPSHOT ....................... SUCCESS [  3.364 s]
[INFO] dubbo-common 2.7.11-SNAPSHOT ....................... SUCCESS [  4.715 s]
[INFO] dubbo-container 2.7.11-SNAPSHOT .................... SUCCESS [  0.191 s]
[INFO] dubbo-container-api 2.7.11-SNAPSHOT ................ SUCCESS [  0.543 s]
[INFO] dubbo-serialization 2.7.11-SNAPSHOT ................ SUCCESS [  0.056 s]
[INFO] dubbo-serialization-api 2.7.11-SNAPSHOT ............ SUCCESS [  0.330 s]
[INFO] dubbo-serialization-hessian2 2.7.11-SNAPSHOT ....... SUCCESS [  0.624 s]
[INFO] dubbo-remoting 2.7.11-SNAPSHOT ..................... SUCCESS [  0.088 s]
[INFO] dubbo-remoting-api 2.7.11-SNAPSHOT ................. SUCCESS [  0.350 s]
[INFO] dubbo-remoting-mina 2.7.11-SNAPSHOT ................ SUCCESS [  0.292 s]
[INFO] dubbo-remoting-netty4 2.7.11-SNAPSHOT .............. SUCCESS [  0.268 s]
[INFO] dubbo-remoting-p2p 2.7.11-SNAPSHOT ................. SUCCESS [  0.236 s]
[INFO] dubbo-remoting-http 2.7.11-SNAPSHOT ................ SUCCESS [  0.460 s]
[INFO] dubbo-remoting-zookeeper 2.7.11-SNAPSHOT ........... SUCCESS [  0.301 s]
[INFO] dubbo-remoting-etcd3 2.7.11-SNAPSHOT ............... SUCCESS [  0.788 s]
[INFO] dubbo-rpc 2.7.11-SNAPSHOT .......................... SUCCESS [  0.048 s]
[INFO] dubbo-rpc-api 2.7.11-SNAPSHOT ...................... SUCCESS [ 24.709 s]
[INFO] dubbo-cluster 2.7.11-SNAPSHOT ...................... SUCCESS [01:02 min]
[INFO] dubbo-serialization-jdk 2.7.11-SNAPSHOT ............ SUCCESS [  0.874 s]
[INFO] dubbo-rpc-dubbo 2.7.11-SNAPSHOT .................... SUCCESS [02:38 min]
[INFO] dubbo-rpc-injvm 2.7.11-SNAPSHOT .................... SUCCESS [  6.001 s]
[INFO] dubbo-rpc-rmi 2.7.11-SNAPSHOT ...................... SUCCESS [ 14.543 s]
[INFO] dubbo-rpc-hessian 2.7.11-SNAPSHOT .................. SUCCESS [ 10.713 s]
[INFO] dubbo-configcenter 2.7.11-SNAPSHOT ................. SUCCESS [  0.267 s]
[INFO] dubbo-configcenter-zookeeper 2.7.11-SNAPSHOT ....... SUCCESS [  0.833 s]
[INFO] dubbo-metadata 2.7.11-SNAPSHOT ..................... SUCCESS [  0.063 s]
[INFO] dubbo-metadata-api 2.7.11-SNAPSHOT ................. SUCCESS [  5.908 s]
[INFO] dubbo-registry 2.7.11-SNAPSHOT ..................... SUCCESS [  0.123 s]
[INFO] dubbo-registry-api 2.7.11-SNAPSHOT ................. SUCCESS [  6.944 s]
[INFO] dubbo-monitor 2.7.11-SNAPSHOT ...................... SUCCESS [  0.059 s]
[INFO] dubbo-monitor-api 2.7.11-SNAPSHOT .................. SUCCESS [  2.767 s]
[INFO] dubbo-filter 2.7.11-SNAPSHOT ....................... SUCCESS [  0.110 s]
[INFO] dubbo-filter-validation 2.7.11-SNAPSHOT ............ SUCCESS [  2.779 s]
[INFO] dubbo-filter-cache 2.7.11-SNAPSHOT ................. SUCCESS [  3.106 s]
[INFO] dubbo-rpc-rest 2.7.11-SNAPSHOT ..................... SUCCESS [ 21.128 s]
[INFO] dubbo-registry-multicast 2.7.11-SNAPSHOT ........... SUCCESS [  5.249 s]
[INFO] dubbo-registry-zookeeper 2.7.11-SNAPSHOT ........... SUCCESS [  5.684 s]
[INFO] dubbo-registry-nacos 2.7.11-SNAPSHOT ............... SUCCESS [  3.820 s]
[INFO] dubbo-registry-eureka 2.7.11-SNAPSHOT .............. SUCCESS [  3.925 s]
[INFO] dubbo-registry-etcd3 2.7.11-SNAPSHOT ............... SUCCESS [  4.542 s]
[INFO] dubbo-registry-consul 2.7.11-SNAPSHOT .............. SUCCESS [  6.747 s]
[INFO] dubbo-metadata-report-zookeeper 2.7.11-SNAPSHOT .... SUCCESS [  5.356 s]
[INFO] dubbo-metadata-report-etcd 2.7.11-SNAPSHOT ......... SUCCESS [  6.603 s]
[INFO] dubbo-configcenter-nacos 2.7.11-SNAPSHOT ........... SUCCESS [  1.138 s]
[INFO] dubbo-metadata-report-nacos 2.7.11-SNAPSHOT ........ SUCCESS [  5.107 s]
[INFO] dubbo-configcenter-consul 2.7.11-SNAPSHOT .......... SUCCESS [  3.971 s]
[INFO] dubbo-metadata-report-consul 2.7.11-SNAPSHOT ....... SUCCESS [  4.423 s]
[INFO] dubbo-metadata-report-redis 2.7.11-SNAPSHOT ........ SUCCESS [  7.945 s]
[INFO] dubbo-config 2.7.11-SNAPSHOT ....................... SUCCESS [  0.279 s]
[INFO] dubbo-config-api 2.7.11-SNAPSHOT ................... SUCCESS [ 27.859 s]
[INFO] dubbo-registry-default 2.7.11-SNAPSHOT ............. SUCCESS [  8.264 s]
[INFO] dubbo-monitor-default 2.7.11-SNAPSHOT .............. SUCCESS [  8.192 s]
[INFO] dubbo-config-spring 2.7.11-SNAPSHOT ................ SUCCESS [ 11.834 s]
[INFO] dubbo-rpc-thrift 2.7.11-SNAPSHOT ................... SUCCESS [ 16.527 s]
[INFO] dubbo-plugin 2.7.11-SNAPSHOT ....................... SUCCESS [  0.214 s]
[INFO] dubbo-qos 2.7.11-SNAPSHOT .......................... SUCCESS [  9.572 s]
[INFO] dubbo-compatible 2.7.11-SNAPSHOT ................... SUCCESS [ 15.004 s]
[INFO] BUILD SUCCESS
 M dubbo-rpc/dubbo-rpc-api/src/main/java/org/apache/dubbo/rpc/filter/ContextFilter.java
 M dubbo-rpc/dubbo-rpc-api/src/main/java/org/apache/dubbo/rpc/support/RpcUtils.java
 M dubbo-rpc/dubbo-rpc-api/src/test/java/org/apache/dubbo/rpc/filter/ContextFilterTest.java
 M dubbo-rpc/dubbo-rpc-api/src/test/java/org/apache/dubbo/rpc/support/RpcUtilsTest.java

~~~

**Assistant**

~~~
Settings made in Java code now override the URL configuration in both directions. A method configured as oneway can be made synchronous for a single call with `RETURN_KEY=true`, and an async method can be made sync with `ASYNC_KEY=false`. The new tests pass, as do the existing `org.apache.dubbo.rpc` tests across the RPC, cluster and compatible modules; I did not run the full test suite.

**`RpcUtils`**: `isAsync` and `isOneway` now share one lookup, in the order the issue proposes:
1. attachment `<method>.<key>`
2. attachment `<key>`
3. URL parameter `<method>.<key>`
4. URL parameter `<key>`
5. the default (not async, not oneway)

- **Generic calls:** `$invoke` calls use the real target method name.
- **Unchanged:** an invoke mode already set on the invocation still decides `isAsync` first.
- **Difference from the issue's snippet:** an empty attachment counts as "not set", as URL parameters already do. With the snippet as written, an empty `return` would have made the call oneway.
- **Compatible API:** `com.alibaba.dubbo.rpc.support.RpcUtils` delegates to this class, so it gets the fix too.

**`ContextFilter` (not in the issue)**: the provider already removed `async` from the attachments so it wouldn't affect the provider's own downstream calls. The overrides that now work would have leaked the same way, so `return`, `<method>.async` and `<method>.return` are removed as well. This also means a oneway call no longer passes `return=false` on to the calls the provider makes.

Overrides must be strings, as in `setAttachment(RETURN_KEY, "true")`. A `Boolean` object is still ignored, as before.

I added tests to `RpcUtilsTest` and `ContextFilterTest` for each priority level, generic calls, empty values, defaults and the provider-side removal. The override cases failed before the fix.
~~~

Session completed.
