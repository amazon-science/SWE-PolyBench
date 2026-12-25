# apache__dubbo-3622

Local evaluation result: resolved.

Submitted patch SHA-256: `e90d53d0b27150e87ab54b5f4e712f295d8398fb2cef9d5c2a45649ee4b05e93`

## Submitted run

Claude Code 2.1.354 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
cd /testbed; git log --oneline | head -5; git status --short; find dubbo-compatible -name '*.java' | grep -v generic | head -150; cd dubbo-compatible/src/main/java/com/alibaba/dubbo; tail -n +17 rpc/*.java
~~~

**Result 1**

~~~
exit code 0, 0.3s
42646d7f3 Merge pull request #3558, check if remoteGroup is empty or not.
b8827f9ef [Dubbo-3367] Fail to parse config text with white space (#3590)
a8b28cf33 Merge pull request #2614, follow up for issue #195.
172d69472 Merge pull request #3578, fixes #3289, enhance tagRoute:  support ip expression match.
319a766be Dump TagRouterRule (#3536)
dubbo-compatible/src/main/java/com/alibaba/dubbo/registry/Registry.java
dubbo-compatible/src/main/java/com/alibaba/dubbo/registry/RegistryFactory.java
dubbo-compatible/src/main/java/com/alibaba/dubbo/registry/NotifyListener.java
dubbo-compatible/src/main/java/com/alibaba/dubbo/cache/CacheFactory.java
dubbo-compatible/src/main/java/com/alibaba/dubbo/cache/Cache.java
dubbo-compatible/src/main/java/com/alibaba/dubbo/cache/support/AbstractCacheFactory.java
dubbo-compatible/src/main/java/com/alibaba/dubbo/config/ServiceConfig.java
dubbo-compatible/src/main/java/com/alibaba/dubbo/config/ModuleConfig.java
dubbo-compatible/src/main/java/com/alibaba/dubbo/config/ArgumentConfig.java
dubbo-compatible/src/main/java/com/alibaba/dubbo/config/ConsumerConfig.java
dubbo-compatible/src/main/java/com/alibaba/dubbo/config/ProviderConfig.java
dubbo-compatible/src/main/java/com/alibaba/dubbo/config/RegistryConfig.java
dubbo-compatible/src/main/java/com/alibaba/dubbo/config/annotation/Service.java
dubbo-compatible/src/main/java/com/alibaba/dubbo/config/annotation/Reference.java
dubbo-compatible/src/main/java/com/alibaba/dubbo/config/ProtocolConfig.java
dubbo-compatible/src/main/java/com/alibaba/dubbo/config/ApplicationConfig.java
dubbo-compatible/src/main/java/com/alibaba/dubbo/config/MonitorConfig.java
dubbo-compatible/src/main/java/com/alibaba/dubbo/config/ReferenceConfig.java
dubbo-compatible/src/main/java/com/alibaba/dubbo/config/MethodConfig.java
dubbo-compatible/src/main/java/com/alibaba/dubbo/config/spring/context/annotation/EnableDubbo.java
dubbo-compatible/src/main/java/com/alibaba/dubbo/validation/Validation.java
dubbo-compatible/src/main/java/com/alibaba/dubbo/validation/Validator.java
dubbo-compatible/src/main/java/com/alibaba/dubbo/remoting/Transporter.java
dubbo-compatible/src/main/java/com/alibaba/dubbo/remoting/Codec2.java
dubbo-compatible/src/main/java/com/alibaba/dubbo/remoting/p2p/Networker.java
dubbo-compatible/src/main/java/com/alibaba/dubbo/remoting/exchange/Exchanger.java
dubbo-compatible/src/main/java/com/alibaba/dubbo/remoting/zookeeper/ZookeeperTransporter.java
dubbo-compatible/src/main/java/com/alibaba/dubbo/remoting/Channel.java
dubbo-compatible/src/main/java/com/alibaba/dubbo/remoting/Codec.java
dubbo-compatible/src/main/java/com/alibaba/dubbo/remoting/http/HttpBinder.java
dubbo-compatible/src/main/java/com/alibaba/dubbo/remoting/RemotingException.java
dubbo-compatible/src/main/java/com/alibaba/dubbo/remoting/ChannelHandler.java
dubbo-compatible/src/main/java/com/alibaba/dubbo/remoting/Dispatcher.java
dubbo-compatible/src/main/java/com/alibaba/dubbo/remoting/telnet/TelnetHandler.java
dubbo-compatible/src/main/java/com/alibaba/dubbo/container/Container.java
dubbo-compatible/src/main/java/com/alibaba/dubbo/monitor/Monitor.java
dubbo-compatible/src/main/java/com/alibaba/dubbo/monitor/MonitorFactory.java
dubbo-compatible/src/main/java/com/alibaba/dubbo/common/extension/ExtensionFactory.java
dubbo-compatible/src/main/java/com/alibaba/dubbo/common/status/Status.java
dubbo-compatible/src/main/java/com/alibaba/dubbo/common/status/StatusChecker.java
dubbo-compatible/src/main/java/com/alibaba/dubbo/common/threadpool/ThreadPool.java
dubbo-compatible/src/main/java/com/alibaba/dubbo/common/serialize/Serialization.java
dubbo-compatible/src/main/java/com/alibaba/dubbo/common/serialize/ObjectOutput.java
dubbo-compatible/src/main/java/com/alibaba/dubbo/common/serialize/ObjectInput.java
dubbo-compatible/src/main/java/com/alibaba/dubbo/common/compiler/Compiler.java
dubbo-compatible/src/main/java/com/alibaba/dubbo/common/URL.java
dubbo-compatible/src/main/java/com/alibaba/dubbo/common/logger/LoggerAdapter.java
dubbo-compatible/src/main/java/com/alibaba/dubbo/common/Constants.java
dubbo-compatible/src/main/java/com/alibaba/dubbo/common/store/DataStore.java
dubbo-compatible/src/main/java/com/alibaba/dubbo/qos/command/CommandContext.java
dubbo-compatible/src/main/java/com/alibaba/dubbo/qos/command/BaseCommand.java
dubbo-compatible/src/main/java/com/alibaba/dubbo/rpc/Exporter.java
dubbo-compatible/src/main/java/com/alibaba/dubbo/rpc/InvokerListener.java
dubbo-compatible/src/main/java/com/alibaba/dubbo/rpc/RpcException.java
dubbo-compatible/src/main/java/com/alibaba/dubbo/rpc/ProxyFactory.java
dubbo-compatible/src/main/java/com/alibaba/dubbo/rpc/Invoker.java
dubbo-compatible/src/main/java/com/alibaba/dubbo/rpc/protocol/rest/support/ContentType.java
dubbo-compatible/src/main/java/com/alibaba/dubbo/rpc/protocol/thrift/ClassNameGenerator.java
dubbo-compatible/src/main/java/com/alibaba/dubbo/rpc/cluster/Router.java
dubbo-compatible/src/main/java/com/alibaba/dubbo/rpc/cluster/Cluster.java
dubbo-compatible/src/main/java/com/alibaba/dubbo/rpc/cluster/RouterFactory.java
dubbo-compatible/src/main/java/com/alibaba/dubbo/rpc/cluster/loadbalance/AbstractLoadBalance.java
dubbo-compatible/src/main/java/com/alibaba/dubbo/rpc/cluster/Merger.java
dubbo-compatible/src/main/java/com/alibaba/dubbo/rpc/cluster/Directory.java
dubbo-compatible/src/main/java/com/alibaba/dubbo/rpc/cluster/RuleConverter.java
dubbo-compatible/src/main/java/com/alibaba/dubbo/rpc/cluster/LoadBalance.java
dubbo-compatible/src/main/java/com/alibaba/dubbo/rpc/cluster/ConfiguratorFactory.java
dubbo-compatible/src/main/java/com/alibaba/dubbo/rpc/Invocation.java
dubbo-compatible/src/main/java/com/alibaba/dubbo/rpc/RpcContext.java
dubbo-compatible/src/main/java/com/alibaba/dubbo/rpc/Protocol.java
dubbo-compatible/src/main/java/com/alibaba/dubbo/rpc/Filter.java
dubbo-compatible/src/main/java/com/alibaba/dubbo/rpc/Result.java
dubbo-compatible/src/main/java/org/apache/dubbo/config/spring/schema/CompatibleAnnotationBeanDefin
...[3178 characters omitted]...
ter/NewRouter.java
dubbo-compatible/src/test/java/org/apache/dubbo/rpc/cluster/RouterTest.java
dubbo-compatible/src/test/java/org/apache/dubbo/echo/EchoServiceTest.java
==> rpc/Exporter.java <==

package com.alibaba.dubbo.rpc;

@Deprecated
public interface Exporter<T> extends org.apache.dubbo.rpc.Exporter<T> {

    @Override
    Invoker<T> getInvoker();

    class CompatibleExporter<T> implements Exporter<T> {

        private org.apache.dubbo.rpc.Exporter<T> delegate;

        public CompatibleExporter(org.apache.dubbo.rpc.Exporter<T> delegate) {
            this.delegate = delegate;
        }

        @Override
        public Invoker<T> getInvoker() {
            return new Invoker.CompatibleInvoker<>(delegate.getInvoker());
        }

        @Override
        public void unexport() {
            delegate.unexport();
        }
    }
}

==> rpc/Filter.java <==

package com.alibaba.dubbo.rpc;

@Deprecated
public interface Filter extends org.apache.dubbo.rpc.Filter {

    Result invoke(Invoker<?> invoker, Invocation invocation) throws RpcException;

    @Override
    default org.apache.dubbo.rpc.Result invoke(org.apache.dubbo.rpc.Invoker<?> invoker,
                                               org.apache.dubbo.rpc.Invocation invocation)
            throws org.apache.dubbo.rpc.RpcException {
        Result.CompatibleResult result = (Result.CompatibleResult) invoke(new Invoker.CompatibleInvoker<>(invoker),
                new Invocation.CompatibleInvocation(invocation));
        return result.getDelegate();
    }
}

==> rpc/Invocation.java <==

package com.alibaba.dubbo.rpc;

import java.util.Map;

@Deprecated
public interface Invocation extends org.apache.dubbo.rpc.Invocation {

    @Override
    Invoker<?> getInvoker();

    default org.apache.dubbo.rpc.Invocation getOriginal() {
        return null;
    }

    class CompatibleInvocation implements Invocation {

        private org.apache.dubbo.rpc.Invocation delegate;

        public CompatibleInvocation(org.apache.dubbo.rpc.Invocation invocation) {
            this.delegate = invocation;
        }

        @Override
        public String getMethodName() {
            return delegate.getMethodName();
        }

        @Override
        public Class<?>[] getParameterTypes() {
            return delegate.getParameterTypes();
        }

        @Override
        public Object[] getArguments() {
            return delegate.getArguments();
        }

        @Override
        public Map<String, String> getAttachments() {
            return delegate.getAttachments();
        }

        @Override
        public String getAttachment(String key) {
            return delegate.getAttachment(key);
        }

        @Override
        public String getAttachment(String key, String defaultValue) {
            return delegate.getAttachment(key, defaultValue);
        }

        @Override
        public Invoker<?> getInvoker() {
            return new Invoker.CompatibleInvoker(delegate.getInvoker());
        }

        @Override
        public org.apache.dubbo.rpc.Invocation getOriginal() {
            return delegate;
        }
    }
}

==> rpc/Invoker.java <==

package com.alibaba.dubbo.rpc;

import org.apache.dubbo.common.URL;

@Deprecated
public interface Invoker<T> extends org.apache.dubbo.rpc.Invoker<T> {

    @Override
    Result invoke(org.apache.dubbo.rpc.Invocation invocation) throws RpcException;

    default org.apache.dubbo.rpc.Invoker<T> getOriginal() {
        return null;
    }

    class CompatibleInvoker<T> implements Invoker<T> {

        private org.apache.dubbo.rpc.Invoker<T> invoker;

        public CompatibleInvoker(org.apache.dubbo.rpc.Invoker<T> invoker) {
            this.invoker = invoker;
        }

        @Override
        public Class<T> getInterface() {
            return invoker.getInterface();
        }

        @Override
        public Result invoke(org.apache.dubbo.rpc.Invocation invocation) throws RpcException {
            return new Result.CompatibleResult(invoker.invoke(((Invocation) invocation).getOriginal()));
        }

        @Override
        public URL getUrl() {
            return invoker.getUrl();
        }

        @Override
        public boolean isAvailable() {
            return invoker.isAvailable();
        }

        @Override
        public void destroy() {
            invoker.destroy();
        }

        @Override
        public org.apache.dubbo.rpc.Invoker<T> getOriginal() {
            return invoker;
        }
    }
}

==> rpc/InvokerListener.java <==

package com.alibaba.dubbo.rpc;

import org.apache.dubbo.rpc.Invoker;
import org.apache.dubbo.rpc.RpcException;

@Deprecated
public interface InvokerListener extends org.apache.dubbo.rpc.InvokerListener {

    void referred(com.alibaba.dubbo.rpc.Invoker<?> invoker) throws com.alibaba.dubbo.rpc.RpcException;

    void destroyed(com.alibaba.dubbo.rpc.Invoker<?> invoker);

    @Override
    default void referred(Invoker<?> invoker) throws RpcException {
        this.referred(new com.alibaba.dubbo.rpc.Invoker.CompatibleInvoker<>(invoker));
    }

    @Override
    default void destroyed(Invoker<?> invoker) {
        this.destroyed(new com.alibaba.dubbo.rpc.Invoker.CompatibleInvoker<>(invoker));
    }
}

==> rpc/Protocol.java <==

package com.alibaba.dubbo.rpc;

import com.alibaba.dubbo.common.URL;

@Deprecated
public interface Protocol extends org.apache.dubbo.rpc.Protocol {

    <T> Exporter<T> export(Invoker<T> invoker) throws RpcException;

    <T> Invoker<T> refer(Class<T> aClass, URL url) throws RpcException;

    @Override
    default <T> org.apache.dubbo.rpc.Exporter<T> export(org.apache.dubbo.rpc.Invoker<T> invoker) throws RpcException {
        return this.export(new Invoker.CompatibleInvoker<>(invoker));
    }

    @Override
    default <T> org.apache.dubbo.rpc.Invoker<T> refer(Class<T> aClass, org.apache.dubbo.common.URL url) throws RpcException {
        return this.refer(aClass, new URL(url));
    }
}

==> rpc/ProxyFactory.java <==

package com.alibaba.dubbo.rpc;

import org.apache.dubbo.common.URL;
import org.apache.dubbo.rpc.Invoker;
import org.apache.dubbo.rpc.RpcException;

@Deprecated
public interface ProxyFactory extends org.apache.dubbo.rpc.ProxyFactory {

    <T> T getProxy(com.alibaba.dubbo.rpc.Invoker<T> invoker) throws com.alibaba.dubbo.rpc.RpcException;

    <T> T getProxy(com.alibaba.dubbo.rpc.Invoker<T> invoker, boolean generic) throws com.alibaba.dubbo.rpc.RpcException;

    <T> com.alibaba.dubbo.rpc.Invoker<T> getInvoker(T proxy, Class<T> type, com.alibaba.dubbo.common.URL url) throws com.alibaba.dubbo.rpc.RpcException;

    @Override
    default <T> T getProxy(Invoker<T> invoker) throws RpcException {
        return getProxy(new com.alibaba.dubbo.rpc.Invoker.CompatibleInvoker<>(invoker));
    }

    @Override
    default <T> T getProxy(Invoker<T> invoker, boolean generic) throws RpcException {
        return getProxy(new com.alibaba.dubbo.rpc.Invoker.CompatibleInvoker<>(invoker), generic);
    }

    @Override
    default <T> Invoker<T> getInvoker(T proxy, Class<T> type, URL url) throws RpcException {
        return getInvoker(proxy, type, new com.alibaba.dubbo.common.URL(url));
    }
}

==> rpc/Result.java <==

package com.alibaba.dubbo.rpc;

import java.util.Map;

@Deprecated
public interface Result extends org.apache.dubbo.rpc.Result {

    class CompatibleResult implements Result {
        private org.apache.dubbo.rpc.Result delegate;

        public CompatibleResult(org.apache.dubbo.rpc.Result result) {
            this.delegate = result;
        }

        public org.apache.dubbo.rpc.Result getDelegate() {
            return delegate;
        }

        @Override
        public Object getValue() {
            return delegate.getValue();
        }

        @Override
        public Throwable getException() {
            return delegate.getException();
        }

        @Override
        public boolean hasException() {
            return delegate.hasException();
        }

        @Override
        public Object recreate() throws Throwable {
            return delegate.recreate();
        }

        @Override
        public Object getResult() {
            return delegate.getResult();
        }

        @Override
        public Map<String, String> getAttachments() {
            return delegate.getAttachments();
        }

        @Override
        public void addAttachments(Map<String, String> map) {
            delegate.addAttachments(map);
        }

        @Override
        public void setAttachments(Map<String, String> map) {
            delegate.setAttachments(map);
        }

        @Override
        public String getAttachment(String key) {
            return delegate.getAttachment(key);
        }

        @Override
        public String getAttachment(String key, String defaultValue) {
            return delegate.getAttachment(key, defaultValue);
        }

        @Override
        public void setAttachment(String key, String value) {
            delegate.setAttachment(key, value);
        }
    }
}

==> rpc/RpcContext.java <==

package com.alibaba.dubbo.rpc;

@Deprecated
public class RpcContext extends org.apache.dubbo.rpc.RpcContext {
}

==> rpc/RpcException.java <==

package com.alibaba.dubbo.rpc;

@Deprecated
public class RpcException extends org.apache.dubbo.rpc.RpcException {

    public RpcException() {
        super();
    }

    public RpcException(String message, Throwable cause) {
        super(message, cause);
    }

    public RpcException(String message) {
        super(message);
    }

    public RpcException(Throwable cause) {
        super(cause);
    }

    public RpcException(int code) {
        super(code);
    }

    public RpcException(int code, String message, Throwable cause) {
        super(code, message, cause);
    }

    public RpcException(int code, String message) {
        super(code, message);
    }

    public RpcException(int code, Throwable cause) {
        super(code, cause);
    }
}

~~~

#### 2. bash

~~~
cd /testbed/dubbo-compatible; tail -n +17 src/main/java/com/alibaba/dubbo/common/URL.java; git log --oneline -- . | head -20; grep -rlE "Invoker|Invocation|RpcContext|Result\b" src
~~~

**Result 2**

~~~
exit code 0, 0.2s

package com.alibaba.dubbo.common;

import org.apache.dubbo.common.utils.CollectionUtils;
import org.apache.dubbo.common.utils.StringUtils;

import java.net.InetSocketAddress;
import java.util.Collection;
import java.util.Map;

@Deprecated
public class URL extends org.apache.dubbo.common.URL {

    protected URL() {
        super();
    }

    public URL(org.apache.dubbo.common.URL url) {
        super(url.getProtocol(), url.getUsername(), url.getPassword(), url.getHost(), url.getPort(), url.getPath(), url.getParameters());
    }

    public URL(String protocol, String host, int port) {
        super(protocol, null, null, host, port, null, (Map<String, String>) null);
    }

    public URL(String protocol, String host, int port, String[] pairs) {
        super(protocol, null, null, host, port, null, CollectionUtils.toStringMap(pairs));
    }

    public URL(String protocol, String host, int port, Map<String, String> parameters) {
        super(protocol, null, null, host, port, null, parameters);
    }

    public URL(String protocol, String host, int port, String path) {
        super(protocol, null, null, host, port, path, (Map<String, String>) null);
    }

    public URL(String protocol, String host, int port, String path, String... pairs) {
        super(protocol, null, null, host, port, path, CollectionUtils.toStringMap(pairs));
    }

    public URL(String protocol, String host, int port, String path, Map<String, String> parameters) {
        super(protocol, null, null, host, port, path, parameters);
    }

    public URL(String protocol, String username, String password, String host, int port, String path) {
        super(protocol, username, password, host, port, path, (Map<String, String>) null);
    }

    public URL(String protocol, String username, String password, String host, int port, String path, String... pairs) {
        super(protocol, username, password, host, port, path, CollectionUtils.toStringMap(pairs));
    }

    public URL(String protocol, String username, String password, String host, int port, String path, Map<String, String> parameters) {
        super(protocol, username, password, host, port, path, parameters);
    }

    public static URL valueOf(String url) {
        org.apache.dubbo.common.URL result = org.apache.dubbo.common.URL.valueOf(url);
        return new URL(result);
    }

    public static String encode(String value) {
        return org.apache.dubbo.common.URL.encode(value);
    }

    public static String decode(String value) {
        return org.apache.dubbo.common.URL.decode(value);
    }

    @Override
    public String getProtocol() {
        return super.getProtocol();
    }

    @Override
    public URL setProtocol(String protocol) {
        return new URL(protocol, super.getUsername(), super.getPassword(), super.getHost(), super.getPort(), super.getPath(), super.getParameters());
    }

    @Override
    public String getUsername() {
        return super.getUsername();
    }

    @Override
    public URL setUsername(String username) {
        return new URL(super.getProtocol(), username, super.getPassword(), super.getHost(), super.getPort(), super.getPath(), super.getParameters());
    }

    @Override
    public String getPassword() {
        return super.getPassword();
    }

    @Override
    public URL setPassword(String password) {
        return new URL(super.getProtocol(), super.getUsername(), password, super.getHost(), super.getPort(), super.getPath(), super.getParameters());
    }

    @Override
    public String getAuthority() {
        return super.getAuthority();
    }

    @Override
    public String getHost() {
        return super.getHost();
    }

    @Override
    public URL setHost(String host) {
        return new URL(super.getProtocol(), super.getUsername(), super.getPassword(), host, super.getPort(), super.getPath(), super.getParameters());
    }

    @Override
    public String getIp() {
        return super.getIp();
    }

    @Override
    public int getPort() {
        return super.getPort();
    }

    @Override
    public URL setPort(int port) {
        return new URL(super.getProtocol(), super.getUsername(), super.getPassword(), super.getHost(), port, super.getPath(), super.getParameters());
    }

    @Override
    public int getPort(int defaultPort) {
        return super.getPort();
    }

    @Override
    public String getAddress() {
        return super.getAddress();
    }

    @Override
    public URL setAddress(String address) {
        org.apache.dubbo.common.URL result = super.setAddress(address);
        return new URL(result);
    }

    @Override
    public String getBackupAddress() {
        return super.getBackupAddress();
    }

    @Override
    public String getBackupAddress(int defaultPort) {
        return super.getBackupAddress(defaultPort);
    }

//    public List<URL> getBackupUrls() {
//        List<org.apache.dubbo.common.URL> res = super.getBackupUrls();
//        return res.stream().map(url -> new URL(url)).collect(Collectors.toList());
//    }

    @Override
    public String getPath() {
        return super.getPath();
    }

    @Override
    public URL setPath(String path) {
        return new URL(super.getProtocol(), super.getUsername(), super.getPassword(), super.getHost(), super.getPort(), path, super.getParameters());
    }

    @Override
    public String getAbsolutePath() {
        return super.getAbsolutePath();
    }

    @Override
    public Map<String, String> getParameters() {
        return super.getParameters();
    }

    @Override
    public String getParameterAndDecoded(String key) {
        return super.getParameterAndDecoded(key);
    }

    @Override
    public String getParameterAndDecoded(String key, String defaultValue) {
        return org.apache.dubbo.common.URL.decode(getParameter(key, defaultValue));
    }

    @Override
    public String getParameter(String key) {
        return super.getParameter(key);
    }

    @Override
    public String getParamete
...[4524 characters omitted]...
thod, String key, float defaultValue) {
        return super.getMethodPositiveParameter(method, key, defaultValue);
    }

    @Override
    public long getMethodPositiveParameter(String method, String key, long defaultValue) {
        return super.getMethodPositiveParameter(method, key, defaultValue);
    }

    @Override
    public int getMethodPositiveParameter(String method, String key, int defaultValue) {
        return super.getMethodPositiveParameter(method, key, defaultValue);
    }

    @Override
    public short getMethodPositiveParameter(String method, String key, short defaultValue) {
        return super.getMethodPositiveParameter(method, key, defaultValue);
    }

    @Override
    public byte getMethodPositiveParameter(String method, String key, byte defaultValue) {
        return super.getMethodPositiveParameter(method, key, defaultValue);
    }

    @Override
    public char getMethodParameter(String method, String key, char defaultValue) {
        return super.getMethodParameter(method, key, defaultValue);
    }

    @Override
    public boolean getMethodParameter(String method, String key, boolean defaultValue) {
        return super.getMethodParameter(method, key, defaultValue);
    }

    @Override
    public boolean hasMethodParameter(String method, String key) {
        return super.hasMethodParameter(method, key);
    }

    @Override
    public boolean isLocalHost() {
        return super.isLocalHost();
    }

    @Override
    public boolean isAnyHost() {
        return super.isAnyHost();
    }

    @Override
    public URL addParameterAndEncoded(String key, String value) {
        if (StringUtils.isEmpty(value)) {
            return this;
        }
        return addParameter(key, encode(value));
    }

    @Override
    public URL addParameter(String key, boolean value) {
        return addParameter(key, String.valueOf(value));
    }

    @Override
    public URL addParameter(String key, char value) {
        return addParameter(key, String.valueOf(value));
    }

    @Override
    public URL addParameter(String key, byte value) {
        return addParameter(key, String.valueOf(value));
    }

    @Override
    public URL addParameter(String key, short value) {
        return addParameter(key, String.valueOf(value));
    }

    @Override
    public URL addParameter(String key, int value) {
        return addParameter(key, String.valueOf(value));
    }

    @Override
    public URL addParameter(String key, long value) {
        return addParameter(key, String.valueOf(value));
    }

    @Override
    public URL addParameter(String key, float value) {
        return addParameter(key, String.valueOf(value));
    }

    @Override
    public URL addParameter(String key, double value) {
        return addParameter(key, String.valueOf(value));
    }

    @Override
    public URL addParameter(String key, Enum<?> value) {
        if (value == null) {
            return this;
        }
        return addParameter(key, String.valueOf(value));
    }

    @Override
    public URL addParameter(String key, Number value) {
        if (value == null) {
            return this;
        }
        return addParameter(key, String.valueOf(value));
    }

    @Override
    public URL addParameter(String key, CharSequence value) {
        if (value == null || value.length() == 0) {
            return this;
        }
        return addParameter(key, String.valueOf(value));
    }

    @Override
    public URL addParameter(String key, String value) {
        org.apache.dubbo.common.URL result = super.addParameter(key, value);
        return new URL(result);
    }

    @Override
    public URL addParameterIfAbsent(String key, String value) {
        org.apache.dubbo.common.URL result = super.addParameterIfAbsent(key, value);
        return new URL(result);
    }

    @Override
    public URL addParameters(Map<String, String> parameters) {
        org.apache.dubbo.common.URL result = super.addParameters(parameters);
        return new URL(result);
    }

    @Override
    public URL addParametersIfAbsent(Map<String, String> parameters) {
        org.apache.dubbo.common.URL result = super.addParametersIfAbsent(parameters);
        return new URL(result);
    }

    @Override
    public URL addParameters(String... pairs) {
        org.apache.dubbo.common.URL result = super.addParameters(pairs);
        return new URL(result);
    }

    @Override
    public URL addParameterString(String query) {
        org.apache.dubbo.common.URL result = super.addParameterString(query);
        return new URL(result);
    }

    @Override
    public URL removeParameter(String key) {
        org.apache.dubbo.common.URL result = super.removeParameter(key);
        return new URL(result);
    }

    @Override
    public URL removeParameters(Collection<String> keys) {
        org.apache.dubbo.common.URL result = super.removeParameters(keys);
        return new URL(result);
    }

    @Override
    public URL removeParameters(String... keys) {
        org.apache.dubbo.common.URL result = super.removeParameters(keys);
        return new URL(result);
    }

    @Override
    public URL clearParameters() {
        org.apache.dubbo.common.URL result = super.clearParameters();
        return new URL(result);
    }

    @Override
    public String getRawParameter(String key) {
        return super.getRawParameter(key);
    }

    @Override
    public Map<String, String> toMap() {
        return super.toMap();
    }

    @Override
    public String toString() {
        return super.toString();
    }

    @Override
    public String toString(String... parameters) {
        return super.toString(parameters);
    }

    @Override
    public String toIdentityString() {
        return super.toIdentityString();
    }

    @Override
    public String toIdentityString(String... parameters) {
        return super.toIdentityString(parameters);
    }

    @Override
    public String toFullString() {
        return super.toFullString();
    }

    @Override
    public String toFullString(String... parameters) {
        return super.toFullString(parameters);
    }

    @Override
    public String toParameterString() {
        return super.toParameterString();
    }

    @Override
    public String toParameterString(String... parameters) {
        return super.toParameterString(parameters);
    }

    @Override
    public java.net.URL toJavaURL() {
        return super.toJavaURL();
    }

    @Override
    public InetSocketAddress toInetSocketAddress() {
        return super.toInetSocketAddress();
    }

    @Override
    public String getServiceKey() {
        return super.getServiceKey();
    }

    @Override
    public String toServiceStringWithoutResolving() {
        return super.toServiceStringWithoutResolving();
    }

    @Override
    public String toServiceString() {
        return super.toServiceString();
    }

    @Override
    public String getServiceInterface() {
        return super.getServiceInterface();
    }

    @Override
    public URL setServiceInterface(String service) {
        org.apache.dubbo.common.URL result = super.setServiceInterface(service);
        return new URL(result);
    }

    public org.apache.dubbo.common.URL getOriginalURL() {
        return new org.apache.dubbo.common.URL(super.getProtocol(), super.getUsername(), super.getPassword(),
                super.getHost(), super.getPort(), super.getPath(), super.getParameters());
    }
}
05a98f321 fix issue #195: @Reference check=false不生效 (#3530)
dd7d3ee3f Fix UT error following PR #3527
1f02113ad Fix self assignment (#3301)
6dcd5938c add no-argument constructor method to URL.java fix #3342 (#3350)
15faa9bb3 Merge pull request #3333, add @Override for sub-class method.
0642b3e0b use beforeEach and afterEach
4527b7dcc Remove usage of classes in Junit 4
f0f124d7c Remove usage of classes in Junit 4
04bcfe219 Fix UT conflicts of merging 2.7.0-release
68fa9c189 Merge branch '2.7.0-release'
de4f91b68 [maven-release-plugin] prepare for next development iteration
e4f39a3a1 [maven-release-plugin] prepare release dubbo-2.7.0
78accf78c Merge 2.6.6 source code into 2.7 (#3241)
a8e1d26e8 Protocol compatibility (#3254)
e24e56875 Extract compareTo impl to Router interface and concrete Router only responsible for provide priority. (#3240)
458a4504d call the util method (#3230)
3c38f20a6 Remove deprecated AnnotationBean, please refer #1485 for the new method to replace. (#3232)
5298afdf4 Upgrade junt to junit5 (#3149)
bcf474dff fix UT
b399df7d1 fix UT
src/main/java/com/alibaba/dubbo/cache/CacheFactory.java
src/main/java/com/alibaba/dubbo/cache/support/AbstractCacheFactory.java
src/main/java/com/alibaba/dubbo/rpc/Exporter.java
src/main/java/com/alibaba/dubbo/rpc/InvokerListener.java
src/main/java/com/alibaba/dubbo/rpc/ProxyFactory.java
src/main/java/com/alibaba/dubbo/rpc/Invoker.java
src/main/java/com/alibaba/dubbo/rpc/cluster/Router.java
src/main/java/com/alibaba/dubbo/rpc/cluster/Cluster.java
src/main/java/com/alibaba/dubbo/rpc/cluster/Directory.java
src/main/java/com/alibaba/dubbo/rpc/cluster/LoadBalance.java
src/main/java/com/alibaba/dubbo/rpc/Invocation.java
src/main/java/com/alibaba/dubbo/rpc/RpcContext.java
src/main/java/com/alibaba/dubbo/rpc/Protocol.java
src/main/java/com/alibaba/dubbo/rpc/Filter.java
src/main/java/com/alibaba/dubbo/rpc/Result.java
src/test/java/org/apache/dubbo/generic/GenericServiceTest.java
src/test/java/org/apache/dubbo/cache/CacheTest.java
src/test/java/org/apache/dubbo/service/MockInvocation.java
src/test/java/org/apache/dubbo/service/DemoServiceImpl.java
src/test/java/org/apache/dubbo/filter/MyFilter.java
src/test/java/org/apache/dubbo/filter/FilterTest.java
src/test/java/org/apache/dubbo/filter/MyInvoker.java
src/test/java/org/apache/dubbo/rpc/cluster/CompatibleRouter.java
src/test/java/org/apache/dubbo/rpc/cluster/CompatibleRouter2.java
src/test/java/org/apache/dubbo/rpc/cluster/NewRouter.java
src/test/java/org/apache/dubbo/echo/EchoServiceTest.java

~~~

#### 3. bash

~~~
cd /testbed/dubbo-compatible/src; for f in filter/MyFilter filter/FilterTest filter/MyInvoker service/MockInvocation cache/CacheTest rpc/cluster/CompatibleRouter rpc/cluster/CompatibleRouter2; do echo "== $f"; tail -n +17 test/java/org/apache/dubbo/$f.java; done; cd main/java/com/alibaba/dubbo; tail -n +17 rpc/cluster/{Router,Cluster,Directory,LoadBalance,RouterFactory,RuleConverter,ConfiguratorFactory}.java  rpc/cluster/loadbalance/*.java cache/*.java cache/support/*.java
~~~

**Result 3**

~~~
exit code 0, 0.2s
== filter/MyFilter

package org.apache.dubbo.filter;

import com.alibaba.dubbo.rpc.Filter;
import com.alibaba.dubbo.rpc.Invocation;
import com.alibaba.dubbo.rpc.Invoker;
import com.alibaba.dubbo.rpc.Result;
import com.alibaba.dubbo.rpc.RpcException;


public class MyFilter implements Filter {

    public static int count = 0;

    @Override
    public Result invoke(Invoker<?> invoker, Invocation invocation) throws RpcException {
        count++;

        if (invocation.getArguments()[0].equals("aa")) {
            throw new RpcException(new IllegalArgumentException("arg0 illegal"));
        }

        Result tmp = invoker.invoke(invocation);
        return tmp;
    }
}
== filter/FilterTest

package org.apache.dubbo.filter;

import org.apache.dubbo.rpc.Filter;
import org.apache.dubbo.rpc.Invocation;
import org.apache.dubbo.rpc.Invoker;
import org.apache.dubbo.rpc.Result;
import org.apache.dubbo.rpc.RpcException;
import org.apache.dubbo.service.MockInvocation;

import org.junit.jupiter.api.AfterAll;
import org.junit.jupiter.api.Assertions;
import org.junit.jupiter.api.Test;

import static org.junit.jupiter.api.Assertions.fail;

public class FilterTest {

    Filter myFilter = new MyFilter();

    @Test
    public void testInvokeException() {
        try {
            Invoker<FilterTest> invoker = new MyInvoker<FilterTest>(null);
            Invocation invocation = new MockInvocation("aa");
            myFilter.invoke(invoker, invocation);
            fail();
        } catch (RpcException e) {
            Assertions.assertTrue(e.getMessage().contains("arg0 illegal"));
        }
    }

    @Test
    public void testDefault() {
        Invoker<FilterTest> invoker = new MyInvoker<FilterTest>(null);
        Invocation invocation = new MockInvocation("bbb");
        Result res = myFilter.invoke(invoker, invocation);
        System.out.println(res);
    }

    @AfterAll
    public static void tear() {
        Assertions.assertEquals(2, MyFilter.count);
    }
}
== filter/MyInvoker
package org.apache.dubbo.filter;

import org.apache.dubbo.common.URL;
import org.apache.dubbo.rpc.Invocation;
import org.apache.dubbo.rpc.Invoker;
import org.apache.dubbo.rpc.Result;
import org.apache.dubbo.rpc.RpcException;
import org.apache.dubbo.rpc.RpcResult;
import org.apache.dubbo.service.DemoService;

public class MyInvoker<T> implements Invoker<T> {

    URL url;
    Class<T> type;
    boolean hasException = false;

    public MyInvoker(URL url) {
        this.url = url;
        type = (Class<T>) DemoService.class;
    }

    public MyInvoker(URL url, boolean hasException) {
        this.url = url;
        type = (Class<T>) DemoService.class;
        this.hasException = hasException;
    }

    @Override
    public Class<T> getInterface() {
        return type;
    }

    public URL getUrl() {
        return url;
    }

    @Override
    public boolean isAvailable() {
        return false;
    }

    public Result invoke(Invocation invocation) throws RpcException {
        RpcResult result = new RpcResult();
        if (hasException == false) {
            result.setValue("alibaba");
            return result;
        } else {
            result.setException(new RuntimeException("mocked exception"));
            return result;
        }

    }

    @Override
    public void destroy() {
    }

}
== service/MockInvocation
package org.apache.dubbo.service;

import org.apache.dubbo.common.Constants;
import org.apache.dubbo.rpc.Invocation;
import org.apache.dubbo.rpc.Invoker;

import java.util.HashMap;
import java.util.Map;

/**
 * MockInvocation.java
 */
public class MockInvocation implements Invocation {

    private String arg0;

    public MockInvocation(String arg0) {
        this.arg0 = arg0;
    }

    public String getMethodName() {
        return "echo";
    }

    public Class<?>[] getParameterTypes() {
        return new Class[]{String.class};
    }

    public Object[] getArguments() {
        return new Object[]{arg0};
    }

    public Map<String, String> getAttachments() {
        Map<String, String> attachments = new HashMap<String, String>();
        attachments.put(Constants.PATH_KEY, "dubbo");
        attachments.put(Constants.GROUP_KEY, "dubbo");
        attachments.put(Constants.VERSION_KEY, "1.0.0");
        attachments.put(Constants.DUBBO_VERSION_KEY, "1.0.0");
        attachments.put(Constants.TOKEN_KEY, "sfag");
        attachments.put(Constants.TIMEOUT_KEY, "1000");
        return attachments;
    }

    public Invoker<?> getInvoker() {
        return null;
    }

    public String getAttachment(String key) {
        return getAttachments().get(key);
    }

    public String getAttachment(String key, String defaultValue) {
        return getAttachments().get(key);
    }

}== cache/CacheTest

package org.apache.dubbo.cache;

import org.apache.dubbo.rpc.RpcInvocation;

import com.alibaba.dubbo.cache.Cache;
import com.alibaba.dubbo.cache.CacheFactory;
import com.alibaba.dubbo.common.URL;
import com.alibaba.dubbo.rpc.Invocation;
import com.alibaba.dubbo.rpc.Invoker;

import org.junit.jupiter.api.Assertions;
import org.junit.jupiter.api.Test;

import java.util.Map;

public class CacheTest {

    @Test
    public void testCacheFactory() {
        URL url = URL.valueOf("test://test:11/test?cache=jacache&.cache.write.expire=1");
        CacheFactory cacheFactory = new MyCacheFactory();
        Invocation invocation = new NullInvocation();
        Cache cache = cacheFactory.getCache(url, invocation);
        cache.put("testKey", "testValue");

        org.apache.dubbo.cache.CacheFactory factory = cacheFactory;
        org.apache.dubbo.common.URL u = org.apache.dubbo.common.URL.valueOf("test://test:11/test?cache=jacache&.cache.write.expire=1");
        org.apache.dubbo.rpc.Invocation inv = new RpcInvocation();
        org.apache.dubbo.cache.Cache c = factory.getCache(u, inv);
        String v = (String) c.get("testKey");
        Assertions.assertEquals("testValue", v);
    }

    static class NullInvocation implements Invocation {
        @Override
        public String getMethodName() {
            return null;
        }

        @Override
        public Class<?>[] getParameterTypes() {
            return new Class[0];
        }

        @Override
        public Object[] getArguments() {
            return new Object[0];
        }

        @Override
        public Map<String, String> getAttachments() {
            return null;
        }

        @Override
        public String getAttachment(String key) {
            return null;
        }

        @Override
        public String getAttachment(String key, String defaultValue) {
            return null;
        }

        @Override
        public Invoker<?> getInvoker() {
            return null;
        }
    }
}
== rpc/cluster/CompatibleRouter
package org.apache.dubbo.rpc.cluster;

import com.alibaba.dubbo.common.URL;
import com.alibaba.dubbo.rpc.Invocation;
import com.alibaba.dubbo.rpc.Invoker;
import com.alibaba.dubbo.rpc.RpcException;
import com.alibaba.dubbo.rpc.cluster.Router;

import java.util.List;

/**
 *
 */
public class CompatibleRouter implements Router {

    @Override
    public URL getUrl() {
        return null;
    }

    @Override
    public <T> List<Invoker<T>> route(List<Invoker<T>> invokers, URL url, Invocation invocation) throws RpcException {
        return null;
    }

    @Override
    public int compareTo(Router o) {
        return 0;
    }
}
== rpc/cluster/CompatibleRouter2
package org.apache.dubbo.rpc.cluster;

import com.alibaba.dubbo.common.URL;
import com.alibaba.dubbo.rpc.Invocation;
import com.alibaba.dubbo.rpc.Invoker;
import com.alibaba.dubbo.rpc.RpcException;
import com.alibaba.dubbo.rpc.cluster.Router;

import java.util.List;

/**
 *
 */
public class CompatibleRouter2 implements Router {
    @Override
    public URL getUrl() {
        return null;
    }

    @Override
    public <T> List<Invoker<T>> route(List<Invoker<T>> invokers, URL url, Invocation invocation) throws RpcException {
        return null;
    }

    @Override
    public int compareTo(Router o) {
        return 0;
    }
}
==> rpc/cluster/Router.java <==

package com.alibaba.dubbo.rpc.cluster;

import org.apache.dubbo.common.URL;
import org.apache.dubbo.rpc.Invocation;
import org.apache.dubbo.rpc.Invoker;
import org.apache.dubbo.rpc.RpcException;

import java.util.List;
import java.util.stream.Collectors;

@Deprecated
public interface Router extends org.apache.dubbo.rpc.cluster.Router{

    @Override
    com.alibaba.dubbo.common.URL getUrl();

    <T> List<com.alibaba.dubbo.rpc.Invoker<T>> route(List<com.alibaba.dubbo.rpc.Invoker<T>> invokers,
                                                     com.alibaba.dubbo.common.URL url,
                                                     com.alibaba.dubbo.rpc.Invocation invocation)
            throws com.alibaba.dubbo.rpc.RpcException;

    int compareTo(Router o);

    // Add since 2.7.0
    @Override
    default <T> List<Invoker<T>> route(List<Invoker<T>> invokers, URL url, Invocation invocation) throws RpcException {
        List<com.alibaba.dubbo.rpc.Invoker<T>> invs = invokers.stream().map(invoker -> new com.alibaba.dubbo.rpc.Invoker.CompatibleInvoker<T>(invoker)).
                collect(Collectors.toList());

        List<com.alibaba.dubbo.rpc.Invoker<T>> res = this.route(invs, new com.alibaba.dubbo.common.URL(url), new com.alibaba.dubbo.rpc.Invocation.CompatibleInvocation(invocation));

        return res.stream().map(inv -> inv.getOriginal()).collect(Collectors.toList());
    }

    @Override
    default boolean isRuntime() {
        return true;
    }

    @Override
    default boolean isForce() {
        return false;
    }

    @Override
    default int getPriority() {
        return 1;
    }

    @Override
    default int compareTo (org.apache.dubbo.rpc.cluster.Router o) {
        if (!(o instanceof Router)) {
            return 1;
        }

        return this.compareTo((Router)o);
    }
}

==> rpc/cluster/Cluster.java <==
package com.alibaba.dubbo.rpc.cluster;

import org.apache.dubbo.rpc.Invoker;
import org.apache.dubbo.rpc.RpcException;
import org.apache.dubbo.rpc.cluster.Directory;

@Deprecated
public interface Cluster extends org.apache.dubbo.rpc.cluster.Cluster {

    <T> com.alibaba.dubbo.rpc.Invoker<T> join(com.alibaba.dubbo.rpc.cluster.Directory<T> directory) throws
            com.alibaba.dubbo.rpc.RpcException;

    @Override
    default <T> Invoker<T> join(Directory<T> directory) throws RpcException {
        return null;
    }
}

==> rpc/cluster/Directory.java <==

package com.alibaba.dubbo.rpc.cluster;

import org.apache.dubbo.rpc.Invocation;
import org.apache.dubbo.rpc.Invoker;
import org.apache.dubbo.rpc.RpcException;

import com.alibaba.dubbo.common.URL;

import java.util.List;
import java.util.stream.Collectors;

@Deprecated
public interface Directory<T> extends org.apache.dubbo.rpc.cluster.Directory<T> {

    @Override
    URL getUrl();

    List<com.alibaba.dubbo.rpc.Invoker<T>> list(com.alibaba.dubbo.rpc.Invocation invocation) throws com.alibaba.dubbo.rpc.RpcException;

    @Override
    default List<Invoker<T>> list(Invocation invocation) throws RpcException {
        List<com.alibaba.dubbo.rpc.Invoker<T>> res = this.list(new com.alibaba.dubbo.rpc.Invocation.CompatibleInvocation(invocation));
        return res.stream().map(i -> i.getOriginal()).collect(Collectors.toList());
    }
}

==> rpc/cluster/LoadBalance.java <==

package com.alibaba.dubbo.rpc.cluster;

import org.apache.dubbo.common.URL;
import org.apache.dubbo.rpc.Invocation;
import org.apache.dubbo.rpc.Invoker;
import org.apache.dubbo.rpc.RpcException;

import java.util.List;
import java.util.stream.Collectors;

@Deprecated
public interface LoadBalance extends org.apache.dubbo.rpc.cluster.LoadBalance {

    <T> com.alibaba.dubbo.rpc.Invoker<T> select(List<com.alibaba.dubbo.rpc.Invoker<T>> invokers,
                                                com.alibaba.dubbo.common.URL url,
                                                com.alibaba.dubbo.rpc.Invocation invocation) throws RpcException;

    @Override
    default <T> Invoker<T> select(List<Invoker<T>> invokers, URL url, Invocation invocation) throws RpcException {
        List<com.alibaba.dubbo.rpc.Invoker<T>> invs = invokers.stream().
                map(invoker -> new com.alibaba.dubbo.rpc.Invoker.CompatibleInvoker<T>(invoker)).
                collect(Collectors.toList());

        return select(invs, new com.alibaba.dubbo.common.URL(url),
                new com.alibaba.dubbo.rpc.Invocation.CompatibleInvocation(invocation));
    }
}

==> rpc/cluster/RouterFactory.java <==

package com.alibaba.dubbo.rpc.cluster;

import org.apache.dubbo.common.URL;
import org.apache.dubbo.rpc.cluster.Router;

@Deprecated
public interface RouterFactory extends org.apache.dubbo.rpc.cluster.RouterFactory {

    Router getRouter(com.alibaba.dubbo.common.URL url);

    @Override
    default Router getRouter(URL url) {
        return this.getRouter(new com.alibaba.dubbo.common.URL(url));
    }
}

==> rpc/cluster/RuleConverter.java <==

package com.alibaba.dubbo.rpc.cluster;

import org.apache.dubbo.common.URL;

import java.util.List;
import java.util.stream.Collectors;

@Deprecated
public interface RuleConverter extends org.apache.dubbo.rpc.cluster.RuleConverter {

    List<com.alibaba.dubbo.common.URL> convert(com.alibaba.dubbo.common.URL subscribeUrl, Object source);

    @Override
    default List<URL> convert(URL subscribeUrl, Object source) {
        return this.convert(new com.alibaba.dubbo.common.URL(subscribeUrl), source).
                stream().map(url -> url.getOriginalURL()).collect(Collectors.toList());
    }
}

==> rpc/cluster/ConfiguratorFactory.java <==
package com.alibaba.dubbo.rpc.cluster;

@Deprecated
public interface ConfiguratorFactory extends org.apache.dubbo.rpc.cluster.ConfiguratorFactory {
}

==> rpc/cluster/loadbalance/AbstractLoadBalance.java <==

package com.alibaba.dubbo.rpc.cluster.loadbalance;

@Deprecated
public abstract class AbstractLoadBalance extends org.apache.dubbo.rpc.cluster.loadbalance.AbstractLoadBalance {
}

==> cache/Cache.java <==

package com.alibaba.dubbo.cache;

@Deprecated
public interface Cache extends org.apache.dubbo.cache.Cache {
}

==> cache/CacheFactory.java <==

package com.alibaba.dubbo.cache;

import com.alibaba.dubbo.common.URL;
import com.alibaba.dubbo.rpc.Invocation;

@Deprecated
public interface CacheFactory extends org.apache.dubbo.cache.CacheFactory {

    Cache getCache(URL url, Invocation invocation);
}

==> cache/support/AbstractCacheFactory.java <==

package com.alibaba.dubbo.cache.support;

import com.alibaba.dubbo.cache.Cache;
import com.alibaba.dubbo.cache.CacheFactory;
import com.alibaba.dubbo.common.Constants;
import com.alibaba.dubbo.common.URL;
import com.alibaba.dubbo.rpc.Invocation;

import java.util.concurrent.ConcurrentHashMap;
import java.util.concurrent.ConcurrentMap;

@Deprecated
public abstract class AbstractCacheFactory implements CacheFactory {

    private final ConcurrentMap<String, Cache> caches = new ConcurrentHashMap<String, Cache>();

    @Override
    public Cache getCache(URL url, Invocation invocation) {
        url = url.addParameter(Constants.METHOD_KEY, invocation.getMethodName());
        String key = url.toFullString();
        Cache cache = caches.get(key);
        if (cache == null) {
            caches.put(key, createCache(url));
            cache = caches.get(key);
        }
        return cache;
    }

    protected abstract Cache createCache(URL url);

    @Override
    public org.apache.dubbo.cache.Cache getCache(org.apache.dubbo.common.URL url, org.apache.dubbo.rpc.Invocation invocation) {
        return getCache(new URL(url), new Invocation.CompatibleInvocation(invocation));
    }
}

~~~

#### 4. bash

~~~
cd /testbed; tail -n +17 dubbo-rpc/dubbo-rpc-api/src/main/java/org/apache/dubbo/rpc/RpcContext.java
~~~

**Result 4**

~~~
exit code 0, 0.1s
package org.apache.dubbo.rpc;

import org.apache.dubbo.common.Constants;
import org.apache.dubbo.common.URL;
import org.apache.dubbo.common.threadlocal.InternalThreadLocal;
import org.apache.dubbo.common.utils.CollectionUtils;
import org.apache.dubbo.common.utils.NetUtils;
import org.apache.dubbo.common.utils.StringUtils;

import java.net.InetSocketAddress;
import java.util.ArrayList;
import java.util.Arrays;
import java.util.HashMap;
import java.util.List;
import java.util.Map;
import java.util.concurrent.Callable;
import java.util.concurrent.CompletableFuture;
import java.util.concurrent.ExecutionException;
import java.util.concurrent.Future;
import java.util.concurrent.TimeUnit;
import java.util.concurrent.TimeoutException;


/**
 * Thread local context. (API, ThreadLocal, ThreadSafe)
 * <p>
 * Note: RpcContext is a temporary state holder. States in RpcContext changes every time when request is sent or received.
 * For example: A invokes B, then B invokes C. On service B, RpcContext saves invocation info from A to B before B
 * starts invoking C, and saves invocation info from B to C after B invokes C.
 *
 * @export
 * @see org.apache.dubbo.rpc.filter.ContextFilter
 */
public class RpcContext {

    /**
     * use internal thread local to improve performance
     */
    // FIXME REQUEST_CONTEXT
    private static final InternalThreadLocal<RpcContext> LOCAL = new InternalThreadLocal<RpcContext>() {
        @Override
        protected RpcContext initialValue() {
            return new RpcContext();
        }
    };

    // FIXME RESPONSE_CONTEXT
    private static final InternalThreadLocal<RpcContext> SERVER_LOCAL = new InternalThreadLocal<RpcContext>() {
        @Override
        protected RpcContext initialValue() {
            return new RpcContext();
        }
    };

    private final Map<String, String> attachments = new HashMap<String, String>();
    private final Map<String, Object> values = new HashMap<String, Object>();
    private Future<?> future;

    private List<URL> urls;

    private URL url;

    private String methodName;

    private Class<?>[] parameterTypes;

    private Object[] arguments;

    private InetSocketAddress localAddress;

    private InetSocketAddress remoteAddress;
    @Deprecated
    private List<Invoker<?>> invokers;
    @Deprecated
    private Invoker<?> invoker;
    @Deprecated
    private Invocation invocation;

    // now we don't use the 'values' map to hold these objects
    // we want these objects to be as generic as possible
    private Object request;
    private Object response;
    private AsyncContext asyncContext;

    protected RpcContext() {
    }

    /**
     * get server side context.
     *
     * @return server context
     */
    public static RpcContext getServerContext() {
        return SERVER_LOCAL.get();
    }

    public static void restoreServerContext(RpcContext oldServerContext) {
        SERVER_LOCAL.set(oldServerContext);
    }

    /**
     * remove server side context.
     *
     * @see org.apache.dubbo.rpc.filter.ContextFilter
     */
    public static void removeServerContext() {
        SERVER_LOCAL.remove();
    }

    /**
     * get context.
     *
     * @return context
     */
    public static RpcContext getContext() {
        return LOCAL.get();
    }

    public static void restoreContext(RpcContext oldContext) {
        LOCAL.set(oldContext);
    }


    public RpcContext copyOf() {
        RpcContext copy = new RpcContext();
        copy.attachments.putAll(this.attachments);
        copy.values.putAll(this.values);
        copy.future = this.future;
        copy.urls = this.urls;
        copy.url = this.url;
        copy.methodName = this.methodName;
        copy.parameterTypes = this.parameterTypes;
        copy.arguments = this.arguments;
        copy.localAddress = this.localAddress;
        copy.remoteAddress = this.remoteAddress;
        copy.invokers = this.invokers;
        copy.invoker = this.invoker;
        copy.invocation = this.invocation;

        copy.request = this.request;
        copy.response = this.response;
        copy.asyncContext = this.asyncContext;

        return copy;
    }


    /**
     * remove context.
     *
     * @see org.apache.dubbo.rpc.filter.ContextFilter
     */
    public static void removeContext() {
        LOCAL.remove();
    }

    /**
     * Get the request object of the underlying RPC protocol, e.g. HttpServletRequest
     *
     * @return null if the underlying protocol doesn't provide support for getting request
     */
    public Object getRequest() {
        return request;
    }

    public void setRequest(Object request) {
        this.request = request;
    }

    /**
     * Get the request object of the underlying RPC protocol, e.g. HttpServletRequest
     *
     * @return null if the underlying protocol doesn't provide support for getting request or the request is not of the specified type
     */
    @SuppressWarnings("unchecked")
    public <T> T getRequest(Class<T> clazz) {
        return (request != null && clazz.isAssignableFrom(request.getClass())) ? (T) request : null;
    }

    /**
     * Get the response object of the underlying RPC protocol, e.g. HttpServletResponse
     *
     * @return null if the underlying protocol doesn't provide support for getting response
     */
    public Object getResponse() {
        return response;
    }

    public void setResponse(Object response) {
        this.response = response;
    }

    /**
     * Get the response object of the underlying RPC protocol, e.g. HttpServletResponse
     *
     * @return null if the underlying protocol doesn't provide support for getting response or the response is not of the specified type
     */
    @SuppressWarnings("unchecked")
    public <T> T getResponse(Class<T> clazz
...[3463 characters omitted]...

     * set remote address.
     *
     * @param host
     * @param port
     * @return context
     */
    public RpcContext setRemoteAddress(String host, int port) {
        if (port < 0) {
            port = 0;
        }
        this.remoteAddress = InetSocketAddress.createUnresolved(host, port);
        return this;
    }

    /**
     * get remote address.
     *
     * @return remote address
     */
    public InetSocketAddress getRemoteAddress() {
        return remoteAddress;
    }

    /**
     * set remote address.
     *
     * @param address
     * @return context
     */
    public RpcContext setRemoteAddress(InetSocketAddress address) {
        this.remoteAddress = address;
        return this;
    }

    /**
     * get remote address string.
     *
     * @return remote address string.
     */
    public String getRemoteAddressString() {
        return getRemoteHost() + ":" + getRemotePort();
    }

    /**
     * get remote host name.
     *
     * @return remote host name
     */
    public String getRemoteHostName() {
        return remoteAddress == null ? null : remoteAddress.getHostName();
    }

    /**
     * get local host.
     *
     * @return local host
     */
    public String getLocalHost() {
        String host = localAddress == null ? null :
                localAddress.getAddress() == null ? localAddress.getHostName()
                        : NetUtils.filterLocalHost(localAddress.getAddress().getHostAddress());
        if (host == null || host.length() == 0) {
            return NetUtils.getLocalHost();
        }
        return host;
    }

    /**
     * get local port.
     *
     * @return port
     */
    public int getLocalPort() {
        return localAddress == null ? 0 : localAddress.getPort();
    }

    /**
     * get remote host.
     *
     * @return remote host
     */
    public String getRemoteHost() {
        return remoteAddress == null ? null :
                remoteAddress.getAddress() == null ? remoteAddress.getHostName()
                        : NetUtils.filterLocalHost(remoteAddress.getAddress().getHostAddress());
    }

    /**
     * get remote port.
     *
     * @return remote port
     */
    public int getRemotePort() {
        return remoteAddress == null ? 0 : remoteAddress.getPort();
    }

    /**
     * get attachment.
     *
     * @param key
     * @return attachment
     */
    public String getAttachment(String key) {
        return attachments.get(key);
    }

    /**
     * set attachment.
     *
     * @param key
     * @param value
     * @return context
     */
    public RpcContext setAttachment(String key, String value) {
        if (value == null) {
            attachments.remove(key);
        } else {
            attachments.put(key, value);
        }
        return this;
    }

    /**
     * remove attachment.
     *
     * @param key
     * @return context
     */
    public RpcContext removeAttachment(String key) {
        attachments.remove(key);
        return this;
    }

    /**
     * get attachments.
     *
     * @return attachments
     */
    public Map<String, String> getAttachments() {
        return attachments;
    }

    /**
     * set attachments
     *
     * @param attachment
     * @return context
     */
    public RpcContext setAttachments(Map<String, String> attachment) {
        this.attachments.clear();
        if (attachment != null && attachment.size() > 0) {
            this.attachments.putAll(attachment);
        }
        return this;
    }

    public void clearAttachments() {
        this.attachments.clear();
    }

    /**
     * get values.
     *
     * @return values
     */
    public Map<String, Object> get() {
        return values;
    }

    /**
     * set value.
     *
     * @param key
     * @param value
     * @return context
     */
    public RpcContext set(String key, Object value) {
        if (value == null) {
            values.remove(key);
        } else {
            values.put(key, value);
        }
        return this;
    }

    /**
     * remove value.
     *
     * @param key
     * @return value
     */
    public RpcContext remove(String key) {
        values.remove(key);
        return this;
    }

    /**
     * get value.
     *
     * @param key
     * @return value
     */
    public Object get(String key) {
        return values.get(key);
    }

    /**
     * @deprecated Replace to isProviderSide()
     */
    @Deprecated
    public boolean isServerSide() {
        return isProviderSide();
    }

    /**
     * @deprecated Replace to isConsumerSide()
     */
    @Deprecated
    public boolean isClientSide() {
        return isConsumerSide();
    }

    /**
     * @deprecated Replace to getUrls()
     */
    @Deprecated
    @SuppressWarnings({"unchecked", "rawtypes"})
    public List<Invoker<?>> getInvokers() {
        return invokers == null && invoker != null ? (List) Arrays.asList(invoker) : invokers;
    }

    public RpcContext setInvokers(List<Invoker<?>> invokers) {
        this.invokers = invokers;
        if (CollectionUtils.isNotEmpty(invokers)) {
            List<URL> urls = new ArrayList<URL>(invokers.size());
            for (Invoker<?> invoker : invokers) {
                urls.add(invoker.getUrl());
            }
            setUrls(urls);
        }
        return this;
    }

    /**
     * @deprecated Replace to getUrl()
     */
    @Deprecated
    public Invoker<?> getInvoker() {
        return invoker;
    }

    public RpcContext setInvoker(Invoker<?> invoker) {
        this.invoker = invoker;
        if (invoker != null) {
            setUrl(invoker.getUrl());
        }
        return this;
    }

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
                setAttachment(Constants.ASYNC_KEY, Boolean.TRUE.toString());
                final T o = callable.call();
                //local invoke will return directly
                if (o != null) {
                    if (o instanceof CompletableFuture) {
                        return (CompletableFuture<T>) o;
                    }
                    return CompletableFuture.completedFuture(o);
                } else {
                    // The service has a normal sync method signature, should get future from RpcContext.
                }
            } catch (Exception e) {
                throw new RpcException(e);
            } finally {
                removeAttachment(Constants.ASYNC_KEY);
            }
        } catch (final RpcException e) {
            return new CompletableFuture<T>() {
                @Override
                public boolean cancel(boolean mayInterruptIfRunning) {
                    return false;
                }

                @Override
                public boolean isCancelled() {
                    return false;
                }

                @Override
                public boolean isDone() {
                    return true;
                }

                @Override
                public T get() throws InterruptedException, ExecutionException {
                    throw new ExecutionException(e.getCause());
                }

                @Override
                public T get(long timeout, TimeUnit unit)
                        throws InterruptedException, ExecutionException,
                        TimeoutException {
                    return get();
                }
            };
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
            setAttachment(Constants.RETURN_KEY, Boolean.FALSE.toString());
            runnable.run();
        } catch (Throwable e) {
            // FIXME should put exception in future?
            throw new RpcException("oneway call error ." + e.getMessage(), e);
        } finally {
            removeAttachment(Constants.RETURN_KEY);
        }
    }

    /**
     * @return
     * @throws IllegalStateException
     */
    @SuppressWarnings("unchecked")
    public static AsyncContext startAsync() throws IllegalStateException {
        RpcContext currentContext = getContext();
        if (currentContext.asyncContext == null) {
            currentContext.asyncContext = new AsyncContextImpl();
        }
        currentContext.asyncContext.start();
        return currentContext.asyncContext;
    }

    public boolean isAsyncStarted() {
        if (this.asyncContext == null) {
            return false;
        }
        return asyncContext.isAsyncStarted();
    }

    public boolean stopAsync() {
        return asyncContext.stop();
    }

    public AsyncContext getAsyncContext() {
        return asyncContext;
    }

}

~~~

#### 5. bash

~~~
cd /testbed; tail -n +17 dubbo-compatible/src/main/java/com/alibaba/dubbo/{monitor/Monitor,monitor/MonitorFactory,registry/Registry,registry/NotifyListener,registry/RegistryFactory,common/Constants}.java; grep -rl "com.alibaba.dubbo" --include=*.java --include=*.xml --include=*.md . | grep -v "^./dubbo-compatible" | head -40; ls ~/.m2/repository/com/alibaba; find ~/.m2 -name 'dubbo-2.[0-6]*'; java -version 2>&1; grep -v '^    \*\|^ \*' dubbo-rpc/dubbo-rpc-api/src/main/java/org/apache/dubbo/rpc/{Filter,Invocation,Result,Invoker,RpcException,RpcInvocation,RpcResult,AbstractResult,StaticContext}.java | cut -d: -f2-
~~~

**Result 5**

~~~
exit code 0, 0.7s
==> dubbo-compatible/src/main/java/com/alibaba/dubbo/monitor/Monitor.java <==

package com.alibaba.dubbo.monitor;

import org.apache.dubbo.common.URL;

import java.util.List;
import java.util.stream.Collectors;

@Deprecated
public interface Monitor extends org.apache.dubbo.monitor.Monitor {

    @Override
    com.alibaba.dubbo.common.URL getUrl();

    void collect(com.alibaba.dubbo.common.URL statistics);

    List<com.alibaba.dubbo.common.URL> lookup(com.alibaba.dubbo.common.URL query);

    @Override
    default void collect(URL statistics) {
        this.collect(new com.alibaba.dubbo.common.URL(statistics));
    }

    @Override
    default List<URL> lookup(URL query) {
        return this.lookup(new com.alibaba.dubbo.common.URL(query)).stream().map(url -> url.getOriginalURL()).collect(Collectors.toList());
    }
}

==> dubbo-compatible/src/main/java/com/alibaba/dubbo/monitor/MonitorFactory.java <==

package com.alibaba.dubbo.monitor;

import org.apache.dubbo.common.URL;
import org.apache.dubbo.monitor.Monitor;

@Deprecated
public interface MonitorFactory extends org.apache.dubbo.monitor.MonitorFactory {

    Monitor getMonitor(com.alibaba.dubbo.common.URL url);

    @Override
    default Monitor getMonitor(URL url) {
        return this.getMonitor(new com.alibaba.dubbo.common.URL(url));
    }
}

==> dubbo-compatible/src/main/java/com/alibaba/dubbo/registry/Registry.java <==

package com.alibaba.dubbo.registry;

import org.apache.dubbo.common.URL;
import org.apache.dubbo.registry.NotifyListener;

import java.util.List;
import java.util.stream.Collectors;

@Deprecated
public interface Registry extends org.apache.dubbo.registry.Registry {

    @Override
    com.alibaba.dubbo.common.URL getUrl();

    void register(com.alibaba.dubbo.common.URL url);

    void unregister(com.alibaba.dubbo.common.URL url);

    void subscribe(com.alibaba.dubbo.common.URL url, com.alibaba.dubbo.registry.NotifyListener listener);

    void unsubscribe(com.alibaba.dubbo.common.URL url, com.alibaba.dubbo.registry.NotifyListener listener);

    List<com.alibaba.dubbo.common.URL> lookup(com.alibaba.dubbo.common.URL url);

    @Override
    default void register(URL url) {
        this.register(new com.alibaba.dubbo.common.URL(url));
    }

    @Override
    default void unregister(URL url) {
        this.unregister(new com.alibaba.dubbo.common.URL(url));
    }

    @Override
    default void subscribe(URL url, NotifyListener listener) {
        this.subscribe(new com.alibaba.dubbo.common.URL(url),
                new com.alibaba.dubbo.registry.NotifyListener.CompatibleNotifyListener(listener));
    }

    @Override
    default void unsubscribe(URL url, NotifyListener listener) {
        this.unsubscribe(new com.alibaba.dubbo.common.URL(url),
                new com.alibaba.dubbo.registry.NotifyListener.CompatibleNotifyListener(listener));
    }

    @Override
    default List<URL> lookup(URL url) {
        return this.lookup(new com.alibaba.dubbo.common.URL(url)).stream().map(u -> u.getOriginalURL()).
                collect(Collectors.toList());
    }
}

==> dubbo-compatible/src/main/java/com/alibaba/dubbo/registry/NotifyListener.java <==

package com.alibaba.dubbo.registry;

import com.alibaba.dubbo.common.URL;

import java.util.List;
import java.util.stream.Collectors;

@Deprecated
public interface NotifyListener {

    void notify(List<URL> urls);

    class CompatibleNotifyListener implements NotifyListener {

        private org.apache.dubbo.registry.NotifyListener listener;

        public CompatibleNotifyListener(org.apache.dubbo.registry.NotifyListener listener) {
            this.listener = listener;
        }

        @Override
        public void notify(List<URL> urls) {
            if (listener != null) {
                listener.notify(urls.stream().map(url -> url.getOriginalURL()).collect(Collectors.toList()));
            }
        }
    }
}

==> dubbo-compatible/src/main/java/com/alibaba/dubbo/registry/RegistryFactory.java <==

package com.alibaba.dubbo.registry;

import org.apache.dubbo.common.URL;
import org.apache.dubbo.registry.Registry;

@Deprecated
public interface RegistryFactory extends org.apache.dubbo.registry.RegistryFactory {

    Registry getRegistry(com.alibaba.dubbo.common.URL url);

    @Override
    default Registry getRegistry(URL url) {
        return this.getRegistry(new com.alibaba.dubbo.common.URL(url));
    }
}

==> dubbo-compatible/src/main/java/com/alibaba/dubbo/common/Constants.java <==

package com.alibaba.dubbo.common;

@Deprecated
public class Constants extends org.apache.dubbo.common.Constants {
}
./dubbo-rpc/dubbo-rpc-api/src/main/java/com/alibaba/dubbo/rpc/service/GenericException.java
./dubbo-rpc/dubbo-rpc-api/src/main/java/com/alibaba/dubbo/rpc/service/GenericService.java
./dubbo-rpc/dubbo-rpc-api/src/main/java/com/alibaba/dubbo/rpc/service/EchoService.java
./dubbo-rpc/dubbo-rpc-api/src/main/java/org/apache/dubbo/rpc/AsyncContext.java
./dubbo-rpc/dubbo-rpc-api/src/main/java/org/apache/dubbo/rpc/proxy/AbstractProxyFactory.java
./dubbo-rpc/dubbo-rpc-rmi/src/main/java/com/alibaba/dubbo/rpc/protocol/rmi/RmiRemoteInvocation.java
./dubbo-rpc/dubbo-rpc-rmi/src/main/java/org/apache/dubbo/rpc/protocol/rmi/RmiProtocol.java
./dubbo-rpc/dubbo-rpc-http/src/main/java/com/alibaba/dubbo/rpc/protocol/http/HttpRemoteInvocation.java
./dubbo-rpc/dubbo-rpc-http/src/main/java/org/apache/dubbo/rpc/protocol/http/HttpProtocol.java
./dubbo-config/dubbo-config-spring/src/test/java/org/apache/dubbo/config/spring/beans/factory/annotation/AnnotationPropertyValuesAdapterTest.java
./dubbo-common/src/main/java/com/alibaba/dubbo/common/extension/Activate.java
./dubbo-common/src/main/java/org/apache/dubbo/common/extension/ExtensionLoader.java
./dubbo-common/src/main/java/org/apache/dubbo/common/extension/support/ActivateComparator.java
./dubbo-common/src/test/java/org/apache/dubbo/common/extension/activate/impl/OldActivateExt1Impl2.java
./dubbo-common/src/test/java/org/apache/dubbo/common/extens
...[6650 characters omitted]...
stants;
import org.apache.dubbo.common.URL;
import org.apache.dubbo.common.utils.StringUtils;

import java.io.Serializable;
import java.lang.reflect.Method;
import java.util.Arrays;
import java.util.HashMap;
import java.util.Map;

/**
public class RpcInvocation implements Invocation, Serializable {

    private static final long serialVersionUID = -4355285085441097045L;

    private String methodName;

    private Class<?>[] parameterTypes;

    private Object[] arguments;

    private Map<String, String> attachments;

    private transient Invoker<?> invoker;

    public RpcInvocation() {
    }

    public RpcInvocation(Invocation invocation, Invoker<?> invoker) {
        this(invocation.getMethodName(), invocation.getParameterTypes(),
                invocation.getArguments(), new HashMap<String, String>(invocation.getAttachments()),
                invocation.getInvoker());
        if (invoker != null) {
            URL url = invoker.getUrl();
            setAttachment(Constants.PATH_KEY, url.getPath());
            if (url.hasParameter(Constants.INTERFACE_KEY)) {
                setAttachment(Constants.INTERFACE_KEY, url.getParameter(Constants.INTERFACE_KEY));
            }
            if (url.hasParameter(Constants.GROUP_KEY)) {
                setAttachment(Constants.GROUP_KEY, url.getParameter(Constants.GROUP_KEY));
            }
            if (url.hasParameter(Constants.VERSION_KEY)) {
                setAttachment(Constants.VERSION_KEY, url.getParameter(Constants.VERSION_KEY, "0.0.0"));
            }
            if (url.hasParameter(Constants.TIMEOUT_KEY)) {
                setAttachment(Constants.TIMEOUT_KEY, url.getParameter(Constants.TIMEOUT_KEY));
            }
            if (url.hasParameter(Constants.TOKEN_KEY)) {
                setAttachment(Constants.TOKEN_KEY, url.getParameter(Constants.TOKEN_KEY));
            }
            if (url.hasParameter(Constants.APPLICATION_KEY)) {
                setAttachment(Constants.APPLICATION_KEY, url.getParameter(Constants.APPLICATION_KEY));
            }
        }
    }

    public RpcInvocation(Invocation invocation) {
        this(invocation.getMethodName(), invocation.getParameterTypes(),
                invocation.getArguments(), invocation.getAttachments(), invocation.getInvoker());
    }

    public RpcInvocation(Method method, Object[] arguments) {
        this(method.getName(), method.getParameterTypes(), arguments, null, null);
    }

    public RpcInvocation(Method method, Object[] arguments, Map<String, String> attachment) {
        this(method.getName(), method.getParameterTypes(), arguments, attachment, null);
    }

    public RpcInvocation(String methodName, Class<?>[] parameterTypes, Object[] arguments) {
        this(methodName, parameterTypes, arguments, null, null);
    }

    public RpcInvocation(String methodName, Class<?>[] parameterTypes, Object[] arguments, Map<String, String> attachments) {
        this(methodName, parameterTypes, arguments, attachments, null);
    }

    public RpcInvocation(String methodName, Class<?>[] parameterTypes, Object[] arguments, Map<String, String> attachments, Invoker<?> invoker) {
        this.methodName = methodName;
        this.parameterTypes = parameterTypes == null ? new Class<?>[0] : parameterTypes;
        this.arguments = arguments == null ? new Object[0] : arguments;
        this.attachments = attachments == null ? new HashMap<String, String>() : attachments;
        this.invoker = invoker;
    }

    @Override
    public Invoker<?> getInvoker() {
        return invoker;
    }

    public void setInvoker(Invoker<?> invoker) {
        this.invoker = invoker;
    }

    @Override
    public String getMethodName() {
        return methodName;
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

    @Override
    public Object[] getArguments() {
        return arguments;
    }

    public void setArguments(Object[] arguments) {
        this.arguments = arguments == null ? new Object[0] : arguments;
    }

    @Override
    public Map<String, String> getAttachments() {
        return attachments;
    }

    public void setAttachments(Map<String, String> attachments) {
        this.attachments = attachments == null ? new HashMap<String, String>() : attachments;
    }

    public void setAttachment(String key, String value) {
        if (attachments == null) {
            attachments = new HashMap<String, String>();
        }
        attachments.put(key, value);
    }

    public void setAttachmentIfAbsent(String key, String value) {
        if (attachments == null) {
            attachments = new HashMap<String, String>();
        }
        if (!attachments.containsKey(key)) {
            attachments.put(key, value);
        }
    }

    public void addAttachments(Map<String, String> attachments) {
        if (attachments == null) {
            return;
        }
        if (this.attachments == null) {
            this.attachments = new HashMap<String, String>();
        }
        this.attachments.putAll(attachments);
    }

    public void addAttachmentsIfAbsent(Map<String, String> attachments) {
        if (attachments == null) {
            return;
        }
        for (Map.Entry<String, String> entry : attachments.entrySet()) {
            setAttachmentIfAbsent(entry.getKey(), entry.getValue());
        }
    }

    @Override
    public String getAttachment(String key) {
        if (attachments == null) {
            return null;
        }
        return attachments.get(key);
    }

    @Override
    public String getAttachment(String key, String defaultValue) {
        if (attachments == null) {
            return defaultValue;
        }
        String value = attachments.get(key);
        if (StringUtils.isEmpty(value)) {
            return defaultValue;
        }
        return value;
    }

    @Override
    public String toString() {
        return "RpcInvocation [methodName=" + methodName + ", parameterTypes="
                + Arrays.toString(parameterTypes) + ", arguments=" + Arrays.toString(arguments)
                + ", attachments=" + attachments + "]";
    }

}
/*
package org.apache.dubbo.rpc;

import java.lang.reflect.Field;

/**
public class RpcResult extends AbstractResult {

    private static final long serialVersionUID = -6925924956850004727L;

    public RpcResult() {
    }

    public RpcResult(Object result) {
        this.result = result;
    }

    public RpcResult(Throwable exception) {
        this.exception = exception;
    }

    @Override
    public Object recreate() throws Throwable {
        if (exception != null) {
            // fix issue#619
            try {
                // get Throwable class
                Class clazz = exception.getClass();
                while (!clazz.getName().equals(Throwable.class.getName())) {
                    clazz = clazz.getSuperclass();
                }
                // get stackTrace value
                Field stackTraceField = clazz.getDeclaredField("stackTrace");
                stackTraceField.setAccessible(true);
                Object stackTrace = stackTraceField.get(exception);
                if (stackTrace == null) {
                    exception.setStackTrace(new StackTraceElement[0]);
                }
            } catch (Exception e) {
                // ignore
            }
            throw exception;
        }
        return result;
    }

    /**
     * @see org.apache.dubbo.rpc.RpcResult#getValue()
     * @deprecated Replace to getValue()
     */
    @Override
    @Deprecated
    public Object getResult() {
        return getValue();
    }

    /**
     * @see org.apache.dubbo.rpc.RpcResult#setValue(Object)
     * @deprecated Replace to setValue()
     */
    @Deprecated
    public void setResult(Object result) {
        setValue(result);
    }

    @Override
    public Object getValue() {
        return result;
    }

    public void setValue(Object value) {
        this.result = value;
    }

    @Override
    public Throwable getException() {
        return exception;
    }

    public void setException(Throwable e) {
        this.exception = e;
    }

    @Override
    public boolean hasException() {
        return exception != null;
    }

    @Override
    public String toString() {
        return "RpcResult [result=" + result + ", exception=" + exception + "]";
    }
}
/*
package org.apache.dubbo.rpc;

import org.apache.dubbo.common.utils.StringUtils;

import java.util.HashMap;
import java.util.Map;

/**
public abstract class AbstractResult implements Result {
    protected Map<String, String> attachments = new HashMap<String, String>();

    protected Object result;

    protected Throwable exception;

    @Override
    public Map<String, String> getAttachments() {
        return attachments;
    }

    @Override
    public void setAttachments(Map<String, String> map) {
        this.attachments = map == null ? new HashMap<String, String>() : map;
    }

    @Override
    public void addAttachments(Map<String, String> map) {
        if (map == null) {
            return;
        }
        if (this.attachments == null) {
            this.attachments = new HashMap<String, String>();
        }
        this.attachments.putAll(map);
    }

    @Override
    public String getAttachment(String key) {
        return attachments.get(key);
    }

    @Override
    public String getAttachment(String key, String defaultValue) {
        String result = attachments.get(key);
        if (StringUtils.isEmpty(result)) {
            result = defaultValue;
        }
        return result;
    }

    @Override
    public void setAttachment(String key, String value) {
        attachments.put(key, value);
    }

}

~~~

#### 6. bash

~~~
cd /testbed/dubbo-rpc/dubbo-rpc-api/src/main/java/org/apache/dubbo/rpc; sed -n 225,400p RpcContext.java; grep -n "public" RpcContext.java; tail -n +17 Filter.java
~~~

**Result 6**

~~~
exit code 0, 0.2s
        return !isConsumerSide();
    }

    /**
     * is consumer side.
     *
     * @return consumer side.
     */
    public boolean isConsumerSide() {
        return getUrl().getParameter(Constants.SIDE_KEY, Constants.PROVIDER_SIDE).equals(Constants.CONSUMER_SIDE);
    }

    /**
     * get CompletableFuture.
     *
     * @param <T>
     * @return future
     */
    @SuppressWarnings("unchecked")
    public <T> CompletableFuture<T> getCompletableFuture() {
        return (CompletableFuture<T>) future;
    }

    /**
     * get future.
     *
     * @param <T>
     * @return future
     */
    @SuppressWarnings("unchecked")
    public <T> Future<T> getFuture() {
        return (Future<T>) future;
    }

    /**
     * set future.
     *
     * @param future
     */
    public void setFuture(Future<?> future) {
        this.future = future;
    }

    public List<URL> getUrls() {
        return urls == null && url != null ? (List<URL>) Arrays.asList(url) : urls;
    }

    public void setUrls(List<URL> urls) {
        this.urls = urls;
    }

    public URL getUrl() {
        return url;
    }

    public void setUrl(URL url) {
        this.url = url;
    }

    /**
     * get method name.
     *
     * @return method name.
     */
    public String getMethodName() {
        return methodName;
    }

    public void setMethodName(String methodName) {
        this.methodName = methodName;
    }

    /**
     * get parameter types.
     *
     * @serial
     */
    public Class<?>[] getParameterTypes() {
        return parameterTypes;
    }

    public void setParameterTypes(Class<?>[] parameterTypes) {
        this.parameterTypes = parameterTypes;
    }

    /**
     * get arguments.
     *
     * @return arguments.
     */
    public Object[] getArguments() {
        return arguments;
    }

    public void setArguments(Object[] arguments) {
        this.arguments = arguments;
    }

    /**
     * set local address.
     *
     * @param host
     * @param port
     * @return context
     */
    public RpcContext setLocalAddress(String host, int port) {
        if (port < 0) {
            port = 0;
        }
        this.localAddress = InetSocketAddress.createUnresolved(host, port);
        return this;
    }

    /**
     * get local address.
     *
     * @return local address
     */
    public InetSocketAddress getLocalAddress() {
        return localAddress;
    }

    /**
     * set local address.
     *
     * @param address
     * @return context
     */
    public RpcContext setLocalAddress(InetSocketAddress address) {
        this.localAddress = address;
        return this;
    }

    public String getLocalAddressString() {
        return getLocalHost() + ":" + getLocalPort();
    }

    /**
     * get local host name.
     *
     * @return local host name
     */
    public String getLocalHostName() {
        String host = localAddress == null ? null : localAddress.getHostName();
        if (StringUtils.isEmpty(host)) {
            return getLocalHost();
        }
        return host;
    }

    /**
     * set remote address.
     *
     * @param host
     * @param port
     * @return context
     */
    public RpcContext setRemoteAddress(String host, int port) {
        if (port < 0) {
            port = 0;
        }
        this.remoteAddress = InetSocketAddress.createUnresolved(host, port);
        return this;
    }

    /**
     * get remote address.
     *
     * @return remote address
     */
    public InetSocketAddress getRemoteAddress() {
        return remoteAddress;
    }

    /**
     * set remote address.
50:public class RpcContext {
109:    public static RpcContext getServerContext() {
113:    public static void restoreServerContext(RpcContext oldServerContext) {
122:    public static void removeServerContext() {
131:    public static RpcContext getContext() {
135:    public static void restoreContext(RpcContext oldContext) {
140:    public RpcContext copyOf() {
169:    public static void removeContext() {
178:    public Object getRequest() {
182:    public void setRequest(Object request) {
192:    public <T> T getRequest(Class<T> clazz) {
201:    public Object getResponse() {
205:    public void setResponse(Object response) {
215:    public <T> T getResponse(Class<T> clazz) {
224:    public boolean isProviderSide() {
233:    public boolean isConsumerSide() {
244:    public <T> CompletableFuture<T> getCompletableFuture() {
255:    public <T> Future<T> getFuture() {
264:    public void setFuture(Future<?> future) {
268:    public List<URL> getUrls() {
272:    public void setUrls(List<URL> urls) {
276:    public URL getUrl() {
280:    public void setUrl(URL url) {
289:    public String getMethodName() {
293:    public void setMethodName(String methodName) {
302:    public Class<?>[] getParameterTypes() {
306:    public void setParameterTypes(Class<?>[] parameterTypes) {
315:    public Object[] getArguments() {
319:    public void setArguments(Object[] arguments) {
330:    public RpcContext setLocalAddress(String host, int port) {
343:    public InetSocketAddress getLocalAddress() {
353:    public RpcContext setLocalAddress(InetSocketAddress address) {
358:    public String getLocalAddressString() {
367:    public String getLocalHostName() {
382:    public RpcContext setRemoteAddress(String host, int port) {
395:    public InetSocketAddress getRemoteAddress() {
405:    public RpcContext setRemoteAddress(InetSocketAddress address) {
415:    public String getRemoteAddressString() {
424:    public String getRemoteHostName() {
433:    public String getLocalHost() {
448:    public int getLocalPort() {
457:    public String getRemoteHost() {
468:    public int getRemotePort() {
478:    public String getAttachment(String key) {
489:    public RpcContext setAttachment(String key, String value) {
504:    public RpcContext removeAttachment(String key) {
514:    public Map<String, String> getAttachments() {
524:    public RpcContext setAttachments(Map<String, String> attachment) {
532:    public void clearAttachments() {
541:    public Map<String, Object> get() {
552:    public RpcContext set(String key, Object value) {
567:    public RpcContext remove(String key) {
578:    public Object get(String key) {
586:    public boolean isServerSide() {
594:    public boolean isClientSide() {
603:    public List<Invoker<?>> getInvokers() {
607:    public RpcContext setInvokers(List<Invoker<?>> invokers) {
623:    public Invoker<?> getInvoker() {
627:    public RpcContext setInvoker(Invoker<?> invoker) {
639:    public Invocation getInvocation() {
643:    public RpcContext setInvocation(Invocation invocation) {
660:    public <T> CompletableFuture<T> asyncCall(Callable<T> callable) {
682:                public boolean cancel(boolean mayInterruptIfRunning) {
687:                public boolean isCancelled() {
692:                public boolean isDone() {
697:                public T get() throws InterruptedException, ExecutionException {
702:                public T get(long timeout, TimeUnit unit)
717:    public void asyncCall(Runnable runnable) {
734:    public static AsyncContext startAsync() throws IllegalStateException {
743:    public boolean isAsyncStarted() {
750:    public boolean stopAsync() {
754:    public AsyncContext getAsyncContext() {
package org.apache.dubbo.rpc;

import org.apache.dubbo.common.extension.SPI;

/**
 * Extension for intercepting the invocation for both service provider and consumer, furthermore, most of
 * functions in dubbo are implemented base on the same mechanism. Since every time when remote method is
 * invoked, the filter extensions will be executed too, the corresponding penalty should be considered before
 * more filters are added.
 * <pre>
 *  They way filter work from sequence point of view is
 *    <b>
 *    ...code before filter ...
 *          invoker.invoke(invocation) //filter work in a filter implementation class
 *          ...code after filter ...
 *    </b>
 *    Caching is implemented in dubbo using filter approach. If cache is configured for invocation then before
 *    remote call configured caching type's (e.g. Thread Local, JCache etc) implementation invoke method gets called.
 * </pre>
 * Filter. (SPI, Singleton, ThreadSafe)
 *
 * @see org.apache.dubbo.rpc.filter.GenericFilter
 * @see org.apache.dubbo.rpc.filter.EchoFilter
 * @see org.apache.dubbo.rpc.filter.TokenFilter
 * @see org.apache.dubbo.rpc.filter.TpsLimitFilter
 */
@SPI
public interface Filter {

    /**
     * do invoke filter.
     * <p>
     * <code>
     * // before filter
     * Result result = invoker.invoke(invocation);
     * // after filter
     * return result;
     * </code>
     *
     * @param invoker    service
     * @param invocation invocation.
     * @return invoke result.
     * @throws RpcException
     * @see org.apache.dubbo.rpc.Invoker#invoke(Invocation)
     */
    Result invoke(Invoker<?> invoker, Invocation invocation) throws RpcException;

    default Result onResponse(Result result, Invoker<?> invoker, Invocation invocation) {
        return result;
    }

}
~~~

#### 7. bash

~~~
cd /testbed; tail -n +17 dubbo-rpc/dubbo-rpc-api/src/main/java/org/apache/dubbo/rpc/{Invocation,Invoker}.java; cat codestyle/checkstyle.xml | tail -60; grep -n "equals(Object" -A12 dubbo-common/src/main/java/org/apache/dubbo/common/URL.java; grep -rn "com.alibaba.dubbo.rpc.\(Invoker\|Invocation\|RpcContext\|Result\|Filter\)\b" --include=*.java --include=*.xml . | grep -v "^./dubbo-compatible/src/main/java/com/alibaba/dubbo/rpc" | cut -c1-200; ls dubbo-compatible dubbo-compatible/target ~/.m2/repository/org/apache/dubbo 2>&1 | head -40; which java javac mvn; ls dubbo-compatible/src/test/java/org/apache/dubbo/
~~~

**Result 7**

~~~
exit code 0, 0.3s
==> dubbo-rpc/dubbo-rpc-api/src/main/java/org/apache/dubbo/rpc/Invocation.java <==
package org.apache.dubbo.rpc;

import java.util.Map;

/**
 * Invocation. (API, Prototype, NonThreadSafe)
 *
 * @serial Don't change the class name and package name.
 * @see org.apache.dubbo.rpc.Invoker#invoke(Invocation)
 * @see org.apache.dubbo.rpc.RpcInvocation
 */
public interface Invocation {

    /**
     * get method name.
     *
     * @return method name.
     * @serial
     */
    String getMethodName();

    /**
     * get parameter types.
     *
     * @return parameter types.
     * @serial
     */
    Class<?>[] getParameterTypes();

    /**
     * get arguments.
     *
     * @return arguments.
     * @serial
     */
    Object[] getArguments();

    /**
     * get attachments.
     *
     * @return attachments.
     * @serial
     */
    Map<String, String> getAttachments();

    /**
     * get attachment by key.
     *
     * @return attachment value.
     * @serial
     */
    String getAttachment(String key);

    /**
     * get attachment by key with default value.
     *
     * @return attachment value.
     * @serial
     */
    String getAttachment(String key, String defaultValue);

    /**
     * get the invoker in current context.
     *
     * @return invoker.
     * @transient
     */
    Invoker<?> getInvoker();

}
==> dubbo-rpc/dubbo-rpc-api/src/main/java/org/apache/dubbo/rpc/Invoker.java <==
package org.apache.dubbo.rpc;

import org.apache.dubbo.common.Node;

/**
 * Invoker. (API/SPI, Prototype, ThreadSafe)
 *
 * @see org.apache.dubbo.rpc.Protocol#refer(Class, org.apache.dubbo.common.URL)
 * @see org.apache.dubbo.rpc.InvokerListener
 * @see org.apache.dubbo.rpc.protocol.AbstractInvoker
 */
public interface Invoker<T> extends Node {

    /**
     * get service interface.
     *
     * @return service interface.
     */
    Class<T> getInterface();

    /**
     * invoke.
     *
     * @param invocation
     * @return result
     * @throws RpcException
     */
    Result invoke(Invocation invocation) throws RpcException;

}<?xml version="1.0"?>
<!DOCTYPE module PUBLIC
        "-//Puppy Crawl//DTD Check Configuration 1.3//EN"
        "http://checkstyle.sourceforge.net/dtds/configuration_1_3.dtd">

<module name="Checker">
    <property name="charset" value="UTF-8"/>
    <property name="fileExtensions" value="java"/>

    <!-- TreeWalker Checks -->
    <module name="TreeWalker">
        <module name="SuppressWarningsHolder" />

        <module name="AvoidStarImport"/>
        <module name="AvoidEscapedUnicodeCharacters">
            <property name="allowEscapesForControlCharacters" value="true"/>
            <property name="allowByTailComment" value="true"/>
            <property name="allowNonPrintableEscapes" value="true"/>
        </module>
        <module name="NoLineWrap"/>
        <module name="OuterTypeFilename"/>
        <module name="UnusedImports"/>
        <module name="RedundantImport"/>

        <!--<module name="CustomImportOrder">-->
        <!--<property name="specialImportsRegExp" value="org.apache.dubbo.*"/>-->
        <!--<property name="sortImportsInGroupAlphabetically" value="false"/>-->
        <!--<property name="customImportOrderRules" value="SPECIAL_IMPORTS###THIRD_PARTY_PACKAGE###STANDARD_JAVA_PACKAGE###STATIC"/>-->
        <!--</module>-->
    </module>
</module>1460:    public boolean equals(Object obj) {
1461-        if (this == obj) {
1462-            return true;
1463-        }
1464-        if (obj == null) {
1465-            return false;
1466-        }
1467-        if (getClass() != obj.getClass()) {
1468-            return false;
1469-        }
1470-        URL other = (URL) obj;
1471-        if (host == null) {
1472-            if (other.host != null) {
./dubbo-compatible/src/main/java/com/alibaba/dubbo/cache/CacheFactory.java:21:import com.alibaba.dubbo.rpc.Invocation;
./dubbo-compatible/src/main/java/com/alibaba/dubbo/cache/support/AbstractCacheFactory.java:24:import com.alibaba.dubbo.rpc.Invocation;
./dubbo-compatible/src/test/java/org/apache/dubbo/cache/CacheTest.java:25:import com.alibaba.dubbo.rpc.Invocation;
./dubbo-compatible/src/test/java/org/apache/dubbo/cache/CacheTest.java:26:import com.alibaba.dubbo.rpc.Invoker;
./dubbo-compatible/src/test/java/org/apache/dubbo/filter/MyFilter.java:20:import com.alibaba.dubbo.rpc.Filter;
./dubbo-compatible/src/test/java/org/apache/dubbo/filter/MyFilter.java:21:import com.alibaba.dubbo.rpc.Invocation;
./dubbo-compatible/src/test/java/org/apache/dubbo/filter/MyFilter.java:22:import com.alibaba.dubbo.rpc.Invoker;
./dubbo-compatible/src/test/java/org/apache/dubbo/filter/MyFilter.java:23:import com.alibaba.dubbo.rpc.Result;
./dubbo-compatible/src/test/java/org/apache/dubbo/rpc/cluster/CompatibleRouter.java:20:import com.alibaba.dubbo.rpc.Invocation;
./dubbo-compatible/src/test/java/org/apache/dubbo/rpc/cluster/CompatibleRouter.java:21:import com.alibaba.dubbo.rpc.Invoker;
./dubbo-compatible/src/test/java/org/apache/dubbo/rpc/cluster/CompatibleRouter2.java:20:import com.alibaba.dubbo.rpc.Invocation;
./dubbo-compatible/src/test/java/org/apache/dubbo/rpc/cluster/CompatibleRouter2.java:21:import com.alibaba.dubbo.rpc.Invoker;
ls: cannot access '/root/.m2/repository/org/apache/dubbo': No such file or directory
dubbo-compatible:
README.md
pom.xml
src
target

dubbo-compatible/target:
classes
generated-sources
generated-test-sources
jacoco.exec
maven-shared-archive-resources
maven-status
site
surefire-reports
test-classes
/usr/bin/bash: line 1: which: command not found
cache
common
config
echo
filter
generic
rpc
serialization
service

~~~

#### 8. bash

~~~
{
 "command": "cd /testbed; head -16 dubbo-compatible/src/main/java/com/alibaba/dubbo/rpc/Filter.java; cat dubbo-compatible/README.md | head -20; ls dubbo-compatible/src/test/java/org/apache/dubbo/rpc; (time mvn -o -q -pl dubbo-compatible -am test -DfailIfNoTests=false -Dtest='FilterTest,CacheTest') 2>&1 | tail -30",
 "timeout_s": 1200
}
~~~

#### 9. create

~~~
{
 "path": "/testbed/dubbo-compatible/src/test/java/org/apache/dubbo/filter/LegacyInvoker.java",
 "content": "/*\n * Licensed to the Apache Software Foundation (ASF) under one or more\n * contributor license agreements.  See the NOTICE file distributed with\n * this work for additional information regarding copyright ownership.\n * The ASF licenses this file to You under the Apache License, Version 2.0\n * (the \"License\"); you may not use this file except in compliance with\n * the License.  You may obtain a copy of the License at\n *\n *     http://www.apache.org/licenses/LICENSE-2.0\n *\n * Unless required by applicable law or agreed to in writing, software\n * distributed under the License is distributed on an \"AS IS\" BASIS,\n * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.\n * See the License for the specific language governing permissions and\n * limitations under the License.\n */\n\npackage org.apache.dubbo.filter;\n\nimport com.alibaba.dubbo.common.URL;\nimport com.alibaba.dubbo.rpc.Invocation;\nimport com.alibaba.dubbo.rpc.Invoker;\nimport com.alibaba.dubbo.rpc.Result;\nimport com.alibaba.dubbo.rpc.RpcException;\nimport com.alibaba.dubbo.rpc.RpcResult;\nimport org.apache.dubbo.service.DemoService;\n\n/**\n * An invoker written against the dubbo 2.6.x API only.\n */\npublic class LegacyInvoker<T> implements Invoker<T> {\n\n    private final URL url;\n\n    public LegacyInvoker(URL url) {\n        this.url = url;\n    }\n\n    @Override\n    @SuppressWarnings(\"unchecked\")\n    public Class<T> getInterface() {\n        return (Class<T>) DemoService.class;\n    }\n\n    @Override\n    public Result invoke(Invocation invocation) throws RpcException {\n        return new RpcResult(\"legacy-\" + invocation.getArguments()[0]);\n    }\n\n    @Override\n    public URL getUrl() {\n        return url;\n    }\n\n    @Override\n    public boolean isAvailable() {\n        return true;\n    }\n\n    @Override\n    public void destroy() {\n    }\n}\n"
}
~~~

#### 10. create

~~~
{
 "path": "/testbed/dubbo-compatible/src/test/java/org/apache/dubbo/filter/LegacyFilterTest.java",
 "content": "/*\n * Licensed to the Apache Software Foundation (ASF) under one or more\n * contributor license agreements.  See the NOTICE file distributed with\n * this work for additional information regarding copyright ownership.\n * The ASF licenses this file to You under the Apache License, Version 2.0\n * (the \"License\"); you may not use this file except in compliance with\n * the License.  You may obtain a copy of the License at\n *\n *     http://www.apache.org/licenses/LICENSE-2.0\n *\n * Unless required by applicable law or agreed to in writing, software\n * distributed under the License is distributed on an \"AS IS\" BASIS,\n * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.\n * See the License for the specific language governing permissions and\n * limitations under the License.\n */\n\npackage org.apache.dubbo.filter;\n\nimport org.apache.dubbo.common.URL;\nimport org.apache.dubbo.rpc.Filter;\nimport org.apache.dubbo.rpc.Result;\nimport org.apache.dubbo.rpc.RpcInvocation;\nimport org.apache.dubbo.service.MockInvocation;\n\nimport com.alibaba.dubbo.rpc.Invocation;\nimport com.alibaba.dubbo.rpc.Invoker;\nimport com.alibaba.dubbo.rpc.RpcResult;\nimport org.junit.jupiter.api.Assertions;\nimport org.junit.jupiter.api.Test;\n\nimport java.lang.reflect.Method;\nimport java.util.Arrays;\n\n/**\n * Filters built with dubbo 2.6.x are linked against the method descriptors of the old API,\n * so the old package has to declare exactly those.\n */\npublic class LegacyFilterTest {\n\n    private static final URL TEST_URL = URL.valueOf(\"dubbo://127.0.0.1:20880/demo?side=provider\");\n\n    private static void assertDeclares(Class<?> type, Class<?> returnType, String name, Class<?>... parameterTypes) {\n        for (Method method : type.getMethods()) {\n            if (method.getName().equals(name) && method.getReturnType() == returnType\n                    && Arrays.equals(method.getParameterTypes(), parameterTypes)) {\n                return;\n            }\n        }\n        Assertions.fail(\"no \" + returnType.getName() + \" \" + name + Arrays.toString(parameterTypes) + \" in \" + type);\n    }\n\n    @Test\n    public void testLegacyDescriptors() {\n        assertDeclares(Invoker.class, com.alibaba.dubbo.rpc.Result.class, \"invoke\", Invocation.class);\n        assertDeclares(Invoker.class, com.alibaba.dubbo.common.URL.class, \"getUrl\");\n        assertDeclares(Invocation.class, Invoker.class, \"getInvoker\");\n        // what code built with 2.7.0 is linked against\n        assertDeclares(Invoker.class, com.alibaba.dubbo.rpc.Result.class, \"invoke\", org.apache.dubbo.rpc.Invocation.class);\n    }\n\n    @Test\n    public void testInvokerGetUrl() {\n        Invoker<Object> invoker = new Invoker.CompatibleInvoker<>(new MyInvoker<>(TEST_URL));\n        com.alibaba.dubbo.common.URL url = invoker.getUrl();\n        Assertions.assertEquals(TEST_URL.toFullString(), url.toFullString());\n        Assertions.assertNull(new Invoker.CompatibleInvoker<>(new MyInvoker<>(null)).getUrl());\n    }\n\n    @Test\n    public void testNewInvoker() {\n        Filter filter = new MyLegacyFilter();\n        Result result = filter.invoke(new MyInvoker<>(TEST_URL), new MockInvocation(\"bbb\"));\n        Assertions.assertTrue(result instanceof org.apache.dubbo.rpc.RpcResult);\n        Assertions.assertEquals(\"alibaba\", result.getValue());\n\n        result = filter.invoke(new MyInvoker<>(TEST_URL, true), new MockInvocation(\"bbb\"));\n        Assertions.assertTrue(result.hasException());\n    }\n\n    @Test\n    public void testLegacyInvoker() {\n        Filter filter = new MyLegacyFilter();\n        Result result = filter.invoke(new LegacyInvoker<>(null), new MockInvocation(\"bbb\"));\n        Assertions.assertEquals(\"legacy-bbb\", result.getValue());\n\n        // also reachable through the new API\n        org.apache.dubbo.rpc.Invoker<Object> invoker = new LegacyInvoker<>(null);\n        Assertions.assertEquals(\"legacy-ccc\", invoker.invoke(new MockInvocation(\"ccc\")).getValue());\n    }\n\n    @Test\n    public void testFilterReturningItsOwnResult() {\n        Filter filter = new MyLegacyFilter();\n        Assertions.assertEquals(\"blocked\", filter.invoke(new MyInvoker<>(TEST_URL), new MockInvocation(\"block\")).getValue());\n        Assertions.assertTrue(filter.invoke(new MyInvoker<>(TEST_URL), new MockInvocation(\"error\")).hasException());\n        Assertions.assertNull(filter.invoke(new MyInvoker<>(TEST_URL), new MockInvocation(\"null\")));\n    }\n\n    @Test\n    public void testCompatibleInvokerWithPlainInvocation() {\n        Invoker<Object> invoker = new Invoker.CompatibleInvoker<>(new MyInvoker<>(TEST_URL));\n        Assertions.assertEquals(\"alibaba\", invoker.invoke(new RpcInvocation()).getValue());\n    }\n\n    @Test\n    public void testInvocationGetInvoker() {\n        Assertions.assertNull(new Invocation.CompatibleInvocation(new RpcInvocation()).getInvoker());\n\n        RpcInvocation invocation = new RpcInvocation();\n        MyInvoker<Object> invoker = new MyInvoker<>(TEST_URL);\n        invocation.setInvoker(invoker);\n        Assertions.assertSame(invoker, new Invocation.CompatibleInvocation(invocation).getInvoker().getOriginal());\n    }\n\n    static class MyLegacyFilter implements com.alibaba.dubbo.rpc.Filter {\n        @Override\n        public com.alibaba.dubbo.rpc.Result invoke(Invoker<?> invoker, Invocation invocation) {\n            Object arg = invocation.getArguments()[0];\n            if (\"block\".equals(arg)) {\n                return new RpcResult(\"blocked\");\n            } else if (\"error\".equals(arg)) {\n                return new RpcResult(new IllegalStateException(\"blocked\"));\n            } else if (\"null\".equals(arg)) {\n                return null;\n            }\n            return invoker.invoke(invocation);\n        }\n    }\n}\n"
}
~~~

**Result 8**

~~~
exit code 0, 42.2s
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
### dubbo-compatible

Hi, all

From 2.7.x, `Dubbo` has renamed package to `org.apache.dubbo`, so `dubbo-compatible` module is provided.

For compatibility with older versions, we provider the following most popular APIs(classes/interfaces):

* com.alibaba.dubbo.rpc.Filter / Invocation / Invoker / Result / RpcContext / RpcException
* com.alibaba.dubbo.config.annotation.Reference / Service
* com.alibaba.dubbo.config.spring.context.annotation.EnableDubbo
* com.alibaba.dubbo.common.Constants / URL
* com.alibaba.dubbo.common.extension.ExtensionFactory
* com.alibaba.dubbo.common.serialize.Serialization / ObjectInput / ObjectOutput
* com.alibaba.dubbo.cache.CacheFactory / Cache
* com.alibaba.dubbo.rpc.service.EchoService / GenericService

The above APIs work fine with some unit tests in the test root.

Except these APIs, others provided in `dubbo-compatible` are just bridge APIs without any unit tests, they may work with wrong. If you have any demand for them, you could:
cluster
[22/12/26 02:32:02:825 UTC] main  INFO logger.LoggerFactory: using logger: org.apache.dubbo.common.logger.log4j.Log4jLoggerAdapter
[22/12/26 02:32:04:767 UTC] main  WARN config.AbstractConfig:  [DUBBO] There's no valid metadata config found, if you are using the simplified mode of registry url, please make sure you have a metadata address configured properly., dubbo version: , current host: 127.0.0.2
[22/12/26 02:32:04:874 UTC] main  WARN config.AbstractConfig:  [DUBBO] Use random available port(46381) for protocol injvm, dubbo version: , current host: 127.0.0.2
[22/12/26 02:32:04:891 UTC] main  INFO config.AbstractConfig:  [DUBBO] Export dubbo service org.apache.dubbo.config.cache.CacheService to url injvm://127.0.0.2:46381/org.apache.dubbo.config.cache.CacheService?anyhost=true&application=cache-test&bind.ip=127.0.0.2&bind.port=46381&default.deprecated=false&default.dynamic=false&default.register=true&deprecated=false&dubbo=2.0.2&dynamic=false&generic=false&interface=org.apache.dubbo.config.cache.CacheService&methods=findCache&pid=260&register=true&release=&side=provider&timestamp=1797906724780, dubbo version: , current host: 127.0.0.2
[22/12/26 02:32:05:209 UTC] main  WARN config.AbstractConfig:  [DUBBO] There's no valid metadata config found, if you are using the simplified mode of registry url, please make sure you have a metadata address configured properly., dubbo version: , current host: 127.0.0.2
[22/12/26 02:32:05:313 UTC] main  INFO config.AbstractConfig:  [DUBBO] Refer dubbo service org.apache.dubbo.config.cache.CacheService from url injvm://127.0.0.1/org.apache.dubbo.config.cache.CacheService?application=cache-test&cache=true&default.generic=false&default.lazy=false&default.sticky=false&dubbo=2.0.2&findCache.cache=lru&generic=false&interface=org.apache.dubbo.config.cache.CacheService&lazy=false&methods=findCache&pid=260&register.ip=127.0.0.2&remote.application=&scope=remote&side=consumer&sticky=false&timestamp=1797906725210, dubbo version: , current host: 127.0.0.2
[22/12/26 02:32:06:676 UTC] main  WARN config.AbstractConfig:  [DUBBO] There's no valid metadata config found, if you are using the simplified mode of registry url, please make sure you have a metadata address configured properly., dubbo version: , current host: 127.0.0.2
[22/12/26 02:32:06:678 UTC] main  WARN model.ApplicationModel:  [DUBBO] Already register the same:org.apache.dubbo.config.cache.CacheService, dubbo version: , current host: 127.0.0.2
[22/12/26 02:32:06:691 UTC] main  INFO config.AbstractConfig:  [DUBBO] Export dubbo service org.apache.dubbo.config.cache.CacheService to url injvm://127.0.0.2:46381/org.apache.dubbo.config.cache.CacheService?anyhost=true&application=cache-test&bind.ip=127.0.0.2&bind.port=46381&default.deprecated=false&default.dynamic=false&default.register=true&deprecated=false&dubbo=2.0.2&dynamic=false&generic=false&interface=org.apache.dubbo.config.cache.CacheService&methods=findCache&pid=260&register=true&release=&side=provider&timestamp=1797906726679, dubbo version: , current host: 127.0.0.2
[22/12/26 02:32:06:728 UTC] main  WARN config.AbstractConfig:  [DUBBO] There's no valid metadata config found, if you are using the simplified mode of registry url, please make sure you have a metadata address configured properly., dubbo version: , current host: 127.0.0.2
[22/12/26 02:32:06:737 UTC] main  INFO config.AbstractConfig:  [DUBBO] Refer dubbo service org.apache.dubbo.config.cache.CacheService from url injvm://127.0.0.1/org.apache.dubbo.config.cache.CacheService?application=cache-test&cache=true&default.generic=false&default.lazy=false&default.sticky=false&dubbo=2.0.2&findCache.cache=threadlocal&generic=false&interface=org.apache.dubbo.config.cache.CacheService&lazy=false&methods=findCache&pid=260&register.ip=127.0.0.2&remote.application=&scope=remote&side=consumer&sticky=false&timestamp=1797906726729, dubbo version: , current host: 127.0.0.2
[22/12/26 02:32:06:766 UTC] main  WARN model.ApplicationModel:  [DUBBO] Already register the same consumer:org.apache.dubbo.config.cache.CacheService, dubbo version: , current host: 127.0.0.2
[22/12/26 02:32:07:178 UTC] DubboShutdownHook  INFO config.DubboShutdownHook:  [DUBBO] Run shutdown hook now., dubbo version: , current host: 127.0.0.2
[22/12/26 02:32:07:203 UTC] DubboShutdownHook  INFO support.AbstractRegistryFactory:  [DUBBO] Close all registries [], dubbo version: , current host: 127.0.0.2
log4j:WARN No appenders could be found for logger (org.apache.dubbo.common.logger.LoggerFactory).
log4j:WARN Please initialize the log4j system properly.
log4j:WARN See http://logging.apache.org/log4j/1.2/faq.html#noconfig for more info.
RpcResult [result=alibaba, exception=null]

real	0m41.979s
user	1m2.396s
sys	0m9.342s

~~~

**Result 9**

~~~
Created /testbed/dubbo-compatible/src/test/java/org/apache/dubbo/filter/LegacyInvoker.java. (A test file: usable by your checks, left out of the patch.)
~~~

**Result 10**

~~~
Created /testbed/dubbo-compatible/src/test/java/org/apache/dubbo/filter/LegacyFilterTest.java. (A test file: usable by your checks, left out of the patch.)
~~~

#### 11. create

~~~
{
 "path": "/testbed/dubbo-compatible/src/test/java/org/apache/dubbo/rpc/RpcContextTest.java",
 "content": "/*\n * Licensed to the Apache Software Foundation (ASF) under one or more\n * contributor license agreements.  See the NOTICE file distributed with\n * this work for additional information regarding copyright ownership.\n * The ASF licenses this file to You under the Apache License, Version 2.0\n * (the \"License\"); you may not use this file except in compliance with\n * the License.  You may obtain a copy of the License at\n *\n *     http://www.apache.org/licenses/LICENSE-2.0\n *\n * Unless required by applicable law or agreed to in writing, software\n * distributed under the License is distributed on an \"AS IS\" BASIS,\n * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.\n * See the License for the specific language governing permissions and\n * limitations under the License.\n */\n\npackage org.apache.dubbo.rpc;\n\nimport org.apache.dubbo.common.URL;\nimport org.apache.dubbo.filter.LegacyInvoker;\nimport org.apache.dubbo.filter.MyInvoker;\nimport org.apache.dubbo.service.MockInvocation;\n\nimport com.alibaba.dubbo.rpc.RpcContext;\nimport org.junit.jupiter.api.AfterEach;\nimport org.junit.jupiter.api.Assertions;\nimport org.junit.jupiter.api.BeforeEach;\nimport org.junit.jupiter.api.Test;\n\nimport java.lang.reflect.Method;\nimport java.lang.reflect.Modifier;\nimport java.net.InetSocketAddress;\nimport java.util.Arrays;\nimport java.util.Collections;\nimport java.util.List;\nimport java.util.concurrent.CompletableFuture;\nimport java.util.concurrent.Future;\n\npublic class RpcContextTest {\n\n    private static final URL TEST_URL = URL.valueOf(\"dubbo://127.0.0.1:20880/demo?side=consumer\");\n\n    @BeforeEach\n    @AfterEach\n    public void clear() {\n        org.apache.dubbo.rpc.RpcContext.removeContext();\n        org.apache.dubbo.rpc.RpcContext.removeServerContext();\n    }\n\n    private static org.apache.dubbo.rpc.RpcContext current() {\n        return org.apache.dubbo.rpc.RpcContext.getContext();\n    }\n\n    @Test\n    public void testEveryPublicMethodIsDelegated() {\n        for (Method method : org.apache.dubbo.rpc.RpcContext.class.getDeclaredMethods()) {\n            if (!Modifier.isPublic(method.getModifiers()) || Modifier.isStatic(method.getModifiers())\n                    || method.isSynthetic()) {\n                continue;\n            }\n            Assertions.assertDoesNotThrow(() ->\n                    RpcContext.class.getDeclaredMethod(method.getName(), method.getParameterTypes()));\n        }\n    }\n\n    @Test\n    public void testAttachments() {\n        RpcContext.getContext().setAttachment(\"k1\", \"v1\").setAttachment(\"k2\", \"v2\").removeAttachment(\"k1\");\n        Assertions.assertNull(current().getAttachment(\"k1\"));\n        Assertions.assertEquals(\"v2\", current().getAttachment(\"k2\"));\n\n        current().setAttachment(\"k3\", \"v3\");\n        Assertions.assertEquals(\"v3\", RpcContext.getContext().getAttachment(\"k3\"));\n\n        RpcContext.getContext().getAttachments().put(\"k4\", \"v4\");\n        Assertions.assertEquals(\"v4\", current().getAttachment(\"k4\"));\n\n        RpcContext.getContext().setAttachments(Collections.singletonMap(\"k5\", \"v5\"));\n        Assertions.assertEquals(Collections.singletonMap(\"k5\", \"v5\"), current().getAttachments());\n\n        RpcContext.getContext().clearAttachments();\n        Assertions.assertTrue(current().getAttachments().isEmpty());\n    }\n\n    @Test\n    public void testValues() {\n        RpcContext.getContext().set(\"k1\", 1).set(\"k2\", 2).remove(\"k1\");\n        Assertions.assertEquals(Collections.singletonMap(\"k2\", 2), current().get());\n        Assertions.assertEquals(2, RpcContext.getContext().get(\"k2\"));\n    }\n\n    @Test\n    public void testServerContext() {\n        RpcContext.getServerContext().setAttachment(\"k\", \"v\");\n        Assertions.assertEquals(\"v\", org.apache.dubbo.rpc.RpcContext.getServerContext().getAttachment(\"k\"));\n        Assertions.assertNull(current().getAttachment(\"k\"));\n        RpcContext.removeServerContext();\n        Assertions.assertNull(RpcContext.getServerContext().getAttachment(\"k\"));\n    }\n\n    @Test\n    public void testRemoveAndRestoreContext() {\n        org.apache.dubbo.rpc.RpcContext original = current();\n        RpcContext old = RpcContext.getContext().setAttachment(\"k\", \"v\");\n        RpcContext.removeContext();\n        Assertions.assertNull(RpcContext.getContext().getAttachment(\"k\"));\n        RpcContext.restoreContext(old);\n        Assertions.assertSame(original, current());\n\n        // through the new API\n        RpcContext.removeContext();\n        org.apache.dubbo.rpc.RpcContext.restoreContext(old);\n        Assertions.assertEquals(\"v\", RpcContext.getContext().getAttachment(\"k\"));\n        Assertions.assertEquals(\"v\", current().getAttachment(\"k\"));\n    }\n\n    @Test\n    public void testCopyOf() {\n        RpcContext copy = RpcContext.getContext().setAttachment(\"k\", \"v\").copyOf();\n        RpcContext.getContext().setAttachment(\"k\", \"changed\");\n        Assertions.assertEquals(\"v\", copy.getAttachment(\"k\"));\n    }\n\n    @Test\n    public void testAddressAndMethod() {\n        RpcContext.getContext().setLocalAddress(\"127.0.0.1\", 1).setRemoteAddress(\"127.0.0.1\", 2)\n                .setMethodName(\"echo\");\n        Assertions.assertEquals(1, current().getLocalPort());\n        Assertions.assertEquals(2, current().getRemotePort());\n        Assertions.assertEquals(\"echo\", current().getMethodName());\n\n        current().setRemoteAddress(new InetSocketAddress(\"127.0.0.1\", 3));\n        Assertions.assertEquals(3, RpcContext.getContext().getRemotePort());\n        Assertions.assertEquals(current().getRemoteAddressString(), RpcContext.getContext().getRemoteAddressString());\n    }\n\n    @Test\n    public void testUrl() {\n        Assertions.assertNull(RpcContext.getContext().getUrl());\n        Assertions.assertNull(RpcContext.getContext().getUrls());\n\n        current().setUrl(TEST_URL);\n        com.alibaba.dubbo.common.URL url = RpcContext.getContext().getUrl();\n        Assertions.assertEquals(TEST_URL.toFullString(), url.toFullString());\n        Assertions.assertTrue(RpcContext.getContext().isConsumerSide());\n        Assertions.assertFalse(RpcContext.getContext().isProviderSide());\n        Assertions.assertTrue(RpcContext.getContext().getUrls().get(0) instanceof com.alibaba.dubbo.common.URL);\n\n        RpcContext.getContext().setUrl(url.addParameter(\"a\", \"b\"));\n        Assertions.assertEquals(TEST_URL.addParameter(\"a\", \"b\"), current().getUrl());\n\n        RpcContext.getContext().setUrls(Arrays.asList(url, url));\n        Assertions.assertEquals(Arrays.asList(TEST_URL, TEST_URL), current().getUrls());\n    }\n\n    @Test\n    public void testInvokerAndInvocation() {\n        Assertions.assertNull(RpcContext.getContext().getInvoker());\n        Assertions.assertNull(RpcContext.getContext().getInvokers());\n        Assertions.assertNull(RpcContext.getContext().getInvocation());\n\n        MyInvoker<Object> invoker = new MyInvoker<>(TEST_URL);\n        MockInvocation invocation = new MockInvocation(\"a\");\n        RpcContext.getContext()\n                .setInvoker(new com.alibaba.dubbo.rpc.Invoker.CompatibleInvoker<>(invoker))\n                .setInvocation(new com.alibaba.dubbo.rpc.Invocation.CompatibleInvocation(invocation));\n        Assertions.assertSame(invoker, current().getInvoker());\n        Assertions.assertSame(invocation, current().getInvocation());\n        Assertions.assertEquals(TEST_URL, current().getUrl());\n        Assertions.assertEquals(\"echo\", current().getMethodName());\n\n        com.alibaba.dubbo.rpc.Invoker<?> legacy = RpcContext.getContext().getInvoker();\n        Assertions.assertSame(invoker, legacy.getOriginal());\n        Assertions.assertTrue(RpcContext.getContext().getInvokers().get(0) instanceof com.alibaba.dubbo.rpc.Invoker);\n        com.alibaba.dubbo.rpc.Invocation legacyInvocation = RpcContext.getContext().getInvocation();\n        Assertions.assertSame(invocation, legacyInvocation.getOriginal());\n\n        // an invoker that has no counterpart in the new API is kept\n        LegacyInvoker<Object> own = new LegacyInvoker<>(null);\n        List<org.apache.dubbo.rpc.Invoker<?>> invokers = Arrays.asList(legacy, own);\n        RpcContext.getContext().setInvokers(invokers);\n        Assertions.assertEquals(Arrays.asList(invoker, own), current().getInvokers());\n    }\n\n    @Test\n    public void testFuture() throws Exception {\n        CompletableFuture<String> future = CompletableFuture.completedFuture(\"v\");\n        RpcContext.getContext().setFuture(future);\n        Assertions.assertSame(future, current().getFuture());\n        Assertions.assertEquals(\"v\", RpcContext.getContext().getFuture().get());\n        Assertions.assertEquals(\"v\", RpcContext.getContext().asyncCall(() -> null).get());\n        Assertions.assertEquals(\"o\", RpcContext.getContext().asyncCall(() -> \"o\").get());\n        Assertions.assertTrue(current().getAttachments().isEmpty());\n\n        // descriptor of 2.6.x\n        boolean found = false;\n        for (Method method : RpcContext.class.getMethods()) {\n            found |= \"asyncCall\".equals(method.getName()) && method.getReturnType() == Future.class;\n        }\n        Assertions.assertTrue(found);\n    }\n\n    @Test\n    public void testAsyncContext() {\n        RpcContext.startAsync();\n        Assertions.assertSame(current().getAsyncContext(), RpcContext.getContext().getAsyncContext());\n        Assertions.assertTrue(RpcContext.getContext().isAsyncStarted());\n    }\n}\n"
}
~~~

**Result 11**

~~~
Created /testbed/dubbo-compatible/src/test/java/org/apache/dubbo/rpc/RpcContextTest.java. (A test file: usable by your checks, left out of the patch.)
~~~

#### 12. bash

~~~
cd /testbed; sed -n 17,24p dubbo-compatible/src/main/java/com/alibaba/dubbo/rpc/{Invoker,Invocation}.java; ls dubbo-rpc/dubbo-rpc-api/src/main/java/com/alibaba/dubbo/rpc
~~~

**Result 12**

~~~
exit code 0, 0.6s

package com.alibaba.dubbo.rpc;

import org.apache.dubbo.common.URL;

@Deprecated
public interface Invoker<T> extends org.apache.dubbo.rpc.Invoker<T> {

service

~~~

#### 13. edit

~~~
{
 "path": "/testbed/dubbo-compatible/src/main/java/com/alibaba/dubbo/rpc/Filter.java",
 "old": "        Result.CompatibleResult result = (Result.CompatibleResult) invoke(new Invoker.CompatibleInvoker<>(invoker),\n                new Invocation.CompatibleInvocation(invocation));\n        return result.getDelegate();",
 "new": "        Result result = invoke(new Invoker.CompatibleInvoker<>(invoker), new Invocation.CompatibleInvocation(invocation));\n        if (result instanceof Result.CompatibleResult) {\n            return ((Result.CompatibleResult) result).getDelegate();\n        }\n        // the filter may as well return a result of its own, without calling the invoker.\n        return result;"
}
~~~

**Result 13**

~~~
Edited /testbed/dubbo-compatible/src/main/java/com/alibaba/dubbo/rpc/Filter.java (1 replacement(s)).
~~~

#### 14. edit

~~~
{
 "path": "/testbed/dubbo-compatible/src/main/java/com/alibaba/dubbo/rpc/Invocation.java",
 "old": "            return new Invoker.CompatibleInvoker(delegate.getInvoker());",
 "new": "            org.apache.dubbo.rpc.Invoker<?> invoker = delegate.getInvoker();\n            return invoker == null ? null : new Invoker.CompatibleInvoker<>(invoker);"
}
~~~

**Result 14**

~~~
Edited /testbed/dubbo-compatible/src/main/java/com/alibaba/dubbo/rpc/Invocation.java (1 replacement(s)).
~~~

#### 15. edit

~~~
{
 "path": "/testbed/dubbo-compatible/src/main/java/com/alibaba/dubbo/rpc/Invoker.java",
 "old": "import org.apache.dubbo.common.URL;\n\n@Deprecated\npublic interface Invoker<T> extends org.apache.dubbo.rpc.Invoker<T> {\n\n    @Override\n    Result invoke(org.apache.dubbo.rpc.Invocation invocation) throws RpcException;\n",
 "new": "import com.alibaba.dubbo.common.URL;\n\n/**\n * Code built with dubbo 2.6.x is linked against <code>Result invoke(Invocation)</code> and <code>URL getUrl()</code> of\n * the old package, so both have to be declared here with exactly these types.\n */\n@Deprecated\npublic interface Invoker<T> extends org.apache.dubbo.rpc.Invoker<T> {\n\n    Result invoke(Invocation invocation) throws RpcException;\n\n    @Override\n    URL getUrl();\n\n    @Override\n    default Result invoke(org.apache.dubbo.rpc.Invocation invocation) throws RpcException {\n        Invocation compatible = invocation instanceof Invocation ? (Invocation) invocation\n                : new Invocation.CompatibleInvocation(invocation);\n        return invoke(compatible);\n    }\n"
}
~~~

**Result 15**

~~~
Edited /testbed/dubbo-compatible/src/main/java/com/alibaba/dubbo/rpc/Invoker.java (1 replacement(s)).
~~~

#### 16. edit

~~~
{
 "path": "/testbed/dubbo-compatible/src/main/java/com/alibaba/dubbo/rpc/Invoker.java",
 "old": "        public Result invoke(org.apache.dubbo.rpc.Invocation invocation) throws RpcException {\n            return new Result.CompatibleResult(invoker.invoke(((Invocation) invocation).getOriginal()));\n        }\n\n        @Override\n        public URL getUrl() {\n            return invoker.getUrl();\n        }",
 "new": "        public Result invoke(Invocation invocation) throws RpcException {\n            // only wrappers have an original, other invocations are passed on as they are.\n            org.apache.dubbo.rpc.Invocation original = invocation.getOriginal();\n            return new Result.CompatibleResult(invoker.invoke(original == null ? invocation : original));\n        }\n\n        @Override\n        public URL getUrl() {\n            org.apache.dubbo.common.URL url = invoker.getUrl();\n            return url == null ? null : new URL(url);\n        }"
}
~~~

**Result 16**

~~~
Edited /testbed/dubbo-compatible/src/main/java/com/alibaba/dubbo/rpc/Invoker.java (1 replacement(s)).
~~~

#### 17. create

~~~
{
 "path": "/testbed/dubbo-compatible/src/main/java/com/alibaba/dubbo/rpc/RpcResult.java",
 "content": "/*\n * Licensed to the Apache Software Foundation (ASF) under one or more\n * contributor license agreements.  See the NOTICE file distributed with\n * this work for additional information regarding copyright ownership.\n * The ASF licenses this file to You under the Apache License, Version 2.0\n * (the \"License\"); you may not use this file except in compliance with\n * the License.  You may obtain a copy of the License at\n *\n *     http://www.apache.org/licenses/LICENSE-2.0\n *\n * Unless required by applicable law or agreed to in writing, software\n * distributed under the License is distributed on an \"AS IS\" BASIS,\n * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.\n * See the License for the specific language governing permissions and\n * limitations under the License.\n */\n\npackage com.alibaba.dubbo.rpc;\n\n@Deprecated\npublic class RpcResult extends org.apache.dubbo.rpc.RpcResult implements Result {\n\n    private static final long serialVersionUID = -6925924956850004727L;\n\n    public RpcResult() {\n        super();\n    }\n\n    public RpcResult(Object result) {\n        super(result);\n    }\n\n    public RpcResult(Throwable exception) {\n        super(exception);\n    }\n}\n"
}
~~~

**Result 17**

~~~
Created /testbed/dubbo-compatible/src/main/java/com/alibaba/dubbo/rpc/RpcResult.java.
~~~

#### 18. edit

~~~
{
 "path": "/testbed/dubbo-compatible/src/main/java/com/alibaba/dubbo/rpc/RpcContext.java",
 "old": "package com.alibaba.dubbo.rpc;\n\n@Deprecated\npublic class RpcContext extends org.apache.dubbo.rpc.RpcContext {\n}",
 "new": "package com.alibaba.dubbo.rpc;\n\nimport org.apache.dubbo.rpc.AsyncContext;\n\nimport com.alibaba.dubbo.common.URL;\n\nimport java.net.InetSocketAddress;\nimport java.util.List;\nimport java.util.Map;\nimport java.util.concurrent.Callable;\nimport java.util.concurrent.CompletableFuture;\nimport java.util.concurrent.Future;\nimport java.util.stream.Collectors;\n\n/**\n * A view of {@link org.apache.dubbo.rpc.RpcContext} with the method signatures of dubbo 2.6.x. It holds no state of its\n * own: everything is read from and written to the context it was created for.\n */\n@Deprecated\npublic class RpcContext extends org.apache.dubbo.rpc.RpcContext implements LegacyAsyncCall {\n\n    private final org.apache.dubbo.rpc.RpcContext delegate;\n\n    public RpcContext() {\n        this(new org.apache.dubbo.rpc.RpcContext() {\n        });\n    }\n\n    private RpcContext(org.apache.dubbo.rpc.RpcContext delegate) {\n        this.delegate = delegate;\n    }\n\n    public static RpcContext getContext() {\n        return wrap(org.apache.dubbo.rpc.RpcContext.getContext());\n    }\n\n    public static void restoreContext(org.apache.dubbo.rpc.RpcContext oldContext) {\n        org.apache.dubbo.rpc.RpcContext.restoreContext(unwrap(oldContext));\n    }\n\n    public static void removeContext() {\n        org.apache.dubbo.rpc.RpcContext.removeContext();\n    }\n\n    public static RpcContext getServerContext() {\n        return wrap(org.apache.dubbo.rpc.RpcContext.getServerContext());\n    }\n\n    public static void restoreServerContext(org.apache.dubbo.rpc.RpcContext oldServerContext) {\n        org.apache.dubbo.rpc.RpcContext.restoreServerContext(unwrap(oldServerContext));\n    }\n\n    public static void removeServerContext() {\n        org.apache.dubbo.rpc.RpcContext.removeServerContext();\n    }\n\n    private static RpcContext wrap(org.apache.dubbo.rpc.RpcContext context) {\n        return context instanceof RpcContext ? (RpcContext) context : new RpcContext(context);\n    }\n\n    private static org.apache.dubbo.rpc.RpcContext unwrap(org.apache.dubbo.rpc.RpcContext context) {\n        return context instanceof RpcContext ? ((RpcContext) context).delegate : context;\n    }\n\n    private static URL wrap(org.apache.dubbo.common.URL url) {\n        return url == null || url instanceof URL ? (URL) url : new URL(url);\n    }\n\n    private static org.apache.dubbo.common.URL unwrap(org.apache.dubbo.common.URL url) {\n        return url instanceof URL ? ((URL) url).getOriginalURL() : url;\n    }\n\n    private static Invoker<?> wrap(org.apache.dubbo.rpc.Invoker<?> invoker) {\n        return invoker == null || invoker instanceof Invoker ? (Invoker<?>) invoker : new Invoker.CompatibleInvoker<>(invoker);\n    }\n\n    private static org.apache.dubbo.rpc.Invoker<?> unwrap(org.apache.dubbo.rpc.Invoker<?> invoker) {\n        org.apache.dubbo.rpc.Invoker<?> original = invoker instanceof Invoker ? ((Invoker<?>) invoker).getOriginal() : null;\n        return original == null ? invoker : original;\n    }\n\n    private static Invocation wrap(org.apache.dubbo.rpc.Invocation invocation) {\n        return invocation == null || invocation instanceof Invocation ? (Invocation) invocation\n                : new Invocation.CompatibleInvocation(invocation);\n    }\n\n    private static org.apache.dubbo.rpc.Invocation unwrap(org.apache.dubbo.rpc.Invocation invocation) {\n        org.apache.dubbo.rpc.Invocation original = invocation instanceof Invocation ? ((Invocation) invocation).getOriginal() : null;\n        return original == null ? invocation : original;\n    }\n\n    @Override\n    public RpcContext copyOf() {\n        return new RpcContext(delegate.copyOf());\n    }\n\n    @Override\n    public Object getRequest() {\n        return delegate.getRequest();\n    }\n\n    @Override\n    public void setRequest(Object request) {\n        delegate.setRequest(request);\n    }\n\n    @Override\n    public <T> T getRequest(Class<T> clazz) {\n        return delegate.getRequest(clazz);\n    }\n\n    @Override\n    public Object getResponse() {\n        return delegate.getResponse();\n    }\n\n    @Override\n    public void setResponse(Object response) {\n        delegate.setResponse(response);\n    }\n\n    @Override\n    public <T> T getResponse(Class<T> clazz) {\n        return delegate.getResponse(clazz);\n    }\n\n    @Override\n    public boolean isProviderSide() {\n        return delegate.isProviderSide();\n    }\n\n    @Override\n    public boolean isConsumerSide() {\n        return delegate.isConsumerSide();\n    }\n\n    @Override\n    @Deprecated\n    public boolean isServerSide() {\n        return delegate.isServerSide();\n    }\n\n    @Override\n    @Deprecated\n    public boolean isClientSide() {\n        return delegate.isClientSide();\n    }\n\n    @Override\n    public <T> CompletableFuture<T> getCompletableFuture() {\n        return delegate.getCompletableFuture();\n    }\n\n    @Override\n    public <T> Future<T> getFuture() {\n        return delegate.getFuture();\n    }\n\n    @Override\n    public void setFuture(Future<?> future) {\n        delegate.setFuture(future);\n    }\n\n    /**\n     * @return urls which all are instances of {@link URL}\n     */\n    @Override\n    public List<org.apache.dubbo.common.URL> getUrls() {\n        List<org.apache.dubbo.common.URL> urls = delegate.getUrls();\n        return urls == null ? null : urls.stream().map(url -> wrap(url)).collect(Collectors.toList());\n    }\n\n    @Override\n    public void setUrls(List<org.apache.dubbo.common.URL> urls) {\n        delegate.setUrls(urls == null ? null : urls.stream().map(url -> unwrap(url)).collect(Collectors.toList()));\n    }\n\n    @Override\n    public URL getUrl() {\n        return wrap(delegate.getUrl());\n    }\n\n    @Override\n    public void setUrl(org.apache.dubbo.common.URL url) {\n        delegate.setUrl(unwrap(url));\n    }\n\n    public void setUrl(URL url) {\n        setUrl((org.apache.dubbo.common.URL) url);\n    }\n\n    @Override\n    public String getMethodName() {\n        return delegate.getMethodName();\n    }\n\n    @Override\n    public void setMethodName(String methodName) {\n        delegate.setMethodName(methodName);\n    }\n\n    @Override\n    public Class<?>[] getParameterTypes() {\n        return delegate.getParameterTypes();\n    }\n\n    @Override\n    public void setParameterTypes(Class<?>[] parameterTypes) {\n        delegate.setParameterTypes(parameterTypes);\n    }\n\n    @Override\n    public Object[] getArguments() {\n        return delegate.getArguments();\n    }\n\n    @Override\n    public void setArguments(Object[] arguments) {\n        delegate.setArguments(arguments);\n    }\n\n    @Override\n    public RpcContext setLocalAddress(String host, int port) {\n        delegate.setLocalAddress(host, port);\n        return this;\n    }\n\n    @Override\n    public InetSocketAddress getLocalAddress() {\n        return delegate.getLocalAddress();\n    }\n\n    @Override\n    public RpcContext setLocalAddress(InetSocketAddress address) {\n        delegate.setLocalAddress(address);\n        return this;\n    }\n\n    @Override\n    public String getLocalAddressString() {\n        return delegate.getLocalAddressString();\n    }\n\n    @Override\n    public String getLocalHostName() {\n        return delegate.getLocalHostName();\n    }\n\n    @Override\n    public RpcContext setRemoteAddress(String host, int port) {\n        delegate.setRemoteAddress(host, port);\n        return this;\n    }\n\n    @Override\n    public InetSocketAddress getRemoteAddress() {\n        return delegate.getRemoteAddress();\n    }\n\n    @Override\n    public RpcContext setRemoteAddress(InetSocketAddress address) {\n        delegate.setRemoteAddress(address);\n        return this;\n    }\n\n    @Override\n    public String getRemoteAddressString() {\n        return delegate.getRemoteAddressString();\n    }\n\n    @Override\n    public String getRemoteHostName() {\n        return delegate.getRemoteHostName();\n    }\n\n    @Override\n    public String getLocalHost() {\n        return delegate.getLocalHost();\n    }\n\n    @Override\n    public int getLocalPort() {\n        return delegate.getLocalPort();\n    }\n\n    @Override\n    public String getRemoteHost() {\n        return delegate.getRemoteHost();\n    }\n\n    @Override\n    public int getRemotePort() {\n        return delegate.getRemotePort();\n    }\n\n    @Override\n    public String getAttachment(String key) {\n        return delegate.getAttachment(key);\n    }\n\n    @Override\n    public RpcContext setAttachment(String key, String value) {\n        delegate.setAttachment(key, value);\n        return this;\n    }\n\n    @Override\n    public RpcContext removeAttachment(String key) {\n        delegate.removeAttachment(key);\n        return this;\n    }\n\n    @Override\n    public Map<String, String> getAttachments() {\n        return delegate.getAttachments();\n    }\n\n    @Override\n    public RpcContext setAttachments(Map<String, String> attachment) {\n        delegate.setAttachments(attachment);\n        return this;\n    }\n\n    @Override\n    public void clearAttachments() {\n        delegate.clearAttachments();\n    }\n\n    @Override\n    public Map<String, Object> get() {\n        return delegate.get();\n    }\n\n    @Override\n    public RpcContext set(String key, Object value) {\n        delegate.set(key, value);\n        return this;\n    }\n\n    @Override\n    public RpcContext remove(String key) {\n        delegate.remove(key);\n        return this;\n    }\n\n    @Override\n    public Object get(String key) {\n        return delegate.get(key);\n    }\n\n    /**\n     * @return invokers which all are instances of {@link Invoker}\n     */\n    @Override\n    @Deprecated\n    public List<org.apache.dubbo.rpc.Invoker<?>> getInvokers() {\n        List<org.apache.dubbo.rpc.Invoker<?>> invokers = delegate.getInvokers();\n        return invokers == null ? null : invokers.stream().map(invoker -> wrap(invoker)).collect(Collectors.toList());\n    }\n\n    @Override\n    public RpcContext setInvokers(List<org.apache.dubbo.rpc.Invoker<?>> invokers) {\n        delegate.setInvokers(invokers == null ? null\n                : invokers.stream().map(invoker -> unwrap(invoker)).collect(Collectors.toList()));\n        return this;\n    }\n\n    @Override\n    @Deprecated\n    public Invoker<?> getInvoker() {\n        return wrap(delegate.getInvoker());\n    }\n\n    @Override\n    public RpcContext setInvoker(org.apache.dubbo.rpc.Invoker<?> invoker) {\n        delegate.setInvoker(unwrap(invoker));\n        return this;\n    }\n\n    public RpcContext setInvoker(Invoker<?> invoker) {\n        return setInvoker((org.apache.dubbo.rpc.Invoker<?>) invoker);\n    }\n\n    @Override\n    @Deprecated\n    public Invocation getInvocation() {\n        return wrap(delegate.getInvocation());\n    }\n\n    @Override\n    public RpcContext setInvocation(org.apache.dubbo.rpc.Invocation invocation) {\n        delegate.setInvocation(unwrap(invocation));\n        return this;\n    }\n\n    public RpcContext setInvocation(Invocation invocation) {\n        return setInvocation((org.apache.dubbo.rpc.Invocation) invocation);\n    }\n\n    @Override\n    public <T> CompletableFuture<T> asyncCall(Callable<T> callable) {\n        return delegate.asyncCall(callable);\n    }\n\n    @Override\n    public void asyncCall(Runnable runnable) {\n        delegate.asyncCall(runnable);\n    }\n\n    @Override\n    public boolean isAsyncStarted() {\n        return delegate.isAsyncStarted();\n    }\n\n    @Override\n    public boolean stopAsync() {\n        return delegate.stopAsync();\n    }\n\n    @Override\n    public AsyncContext getAsyncContext() {\n        return delegate.getAsyncContext();\n    }\n}\n\n/**\n * Makes the compiler add the <code>Future asyncCall(Callable)</code> of dubbo 2.6.x to {@link RpcContext}, where the\n * method returns a {@link CompletableFuture} now.\n */\ninterface LegacyAsyncCall {\n\n    <T> Future<T> asyncCall(Callable<T> callable);\n}"
}
~~~

**Result 18**

~~~
Edited /testbed/dubbo-compatible/src/main/java/com/alibaba/dubbo/rpc/RpcContext.java (1 replacement(s)).
~~~

#### 19. bash

~~~
{
 "command": "cd /testbed; mvn -o -q -pl dubbo-compatible -am test -DfailIfNoTests=false -Dtest='FilterTest,LegacyFilterTest,com.alibaba.**,org.apache.dubbo.rpc.RpcContextTest' 2>&1 | grep -vE 'INFO|WARN' | tail -60; git status --short; ls -la dubbo-compatible/target/surefire-reports/*.txt; tail -n3 dubbo-compatible/target/surefire-reports/*{LegacyFilter,RpcContext}Test.txt",
 "timeout_s": 1500
}
~~~

**Result 19**

~~~
exit code 0, 69.7s
RpcResult [result=alibaba, exception=null]
 M dubbo-compatible/src/main/java/com/alibaba/dubbo/rpc/Filter.java
 M dubbo-compatible/src/main/java/com/alibaba/dubbo/rpc/Invocation.java
 M dubbo-compatible/src/main/java/com/alibaba/dubbo/rpc/Invoker.java
 M dubbo-compatible/src/main/java/com/alibaba/dubbo/rpc/RpcContext.java
?? dubbo-compatible/src/main/java/com/alibaba/dubbo/rpc/RpcResult.java
?? dubbo-compatible/src/test/java/org/apache/dubbo/filter/LegacyFilterTest.java
?? dubbo-compatible/src/test/java/org/apache/dubbo/filter/LegacyInvoker.java
?? dubbo-compatible/src/test/java/org/apache/dubbo/rpc/RpcContextTest.java
-rw-r--r-- 1 root root 313 Dec 22 02:32 dubbo-compatible/target/surefire-reports/org.apache.dubbo.cache.CacheTest.txt
-rw-r--r-- 1 root root 317 Dec 22 02:34 dubbo-compatible/target/surefire-reports/org.apache.dubbo.filter.FilterTest.txt
-rw-r--r-- 1 root root 329 Dec 22 02:34 dubbo-compatible/target/surefire-reports/org.apache.dubbo.filter.LegacyFilterTest.txt
-rw-r--r-- 1 root root 319 Dec 22 02:34 dubbo-compatible/target/surefire-reports/org.apache.dubbo.rpc.RpcContextTest.txt
==> dubbo-compatible/target/surefire-reports/org.apache.dubbo.filter.LegacyFilterTest.txt <==
Test set: org.apache.dubbo.filter.LegacyFilterTest
-------------------------------------------------------------------------------
Tests run: 7, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.285 s - in org.apache.dubbo.filter.LegacyFilterTest

==> dubbo-compatible/target/surefire-reports/org.apache.dubbo.rpc.RpcContextTest.txt <==
Test set: org.apache.dubbo.rpc.RpcContextTest
-------------------------------------------------------------------------------
Tests run: 11, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.25 s - in org.apache.dubbo.rpc.RpcContextTest

~~~

**Solver note**

~~~
Unit tests pass; next I'll reproduce the issue by running 2.6-shaped filter bytecode unmodified against the new and old classes, alongside the module's full test suite.


~~~

#### 20. bash

~~~
set -e; W=$(mktemp -d); cd $W; mkdir -p stub/com/alibaba/dubbo/{rpc,common} src out old oldout
cd stub/com/alibaba/dubbo
echo 'package com.alibaba.dubbo.common; public class URL { public String getParameter(String k){return null;} public URL addParameter(String a,String b){return null;} }' > common/URL.java
echo 'package com.alibaba.dubbo.common; public interface Node { URL getUrl(); boolean isAvailable(); void destroy(); }' > common/Node.java
echo 'package com.alibaba.dubbo.rpc; public interface Invoker<T> extends com.alibaba.dubbo.common.Node { Class<T> getInterface(); Result invoke(Invocation i) throws RpcException; }' > rpc/Invoker.java
echo 'package com.alibaba.dubbo.rpc; public interface Invocation { String getMethodName(); Invoker<?> getInvoker(); String getAttachment(String k); }' > rpc/Invocation.java
echo 'package com.alibaba.dubbo.rpc; public interface Result { Object getValue(); boolean hasException(); }' > rpc/Result.java
echo 'package com.alibaba.dubbo.rpc; public class RpcException extends RuntimeException {}' > rpc/RpcException.java
echo 'package com.alibaba.dubbo.rpc; public class RpcResult implements Result { public RpcResult(Object o){} public Object getValue(){return null;} public boolean hasException(){return false;} }' > rpc/RpcResult.java
echo 'package com.alibaba.dubbo.rpc; public interface Filter { Result invoke(Invoker<?> i, Invocation v) throws RpcException; }' > rpc/Filter.java
cat > rpc/RpcContext.java <<'E'
package com.alibaba.dubbo.rpc;
import java.util.*; import java.util.concurrent.*; import com.alibaba.dubbo.common.URL;
public class RpcContext { public static RpcContext getContext(){return null;} public static RpcContext getServerContext(){return null;}
 public RpcContext setAttachment(String a,String b){return null;} public RpcContext setInvoker(Invoker<?> i){return null;}
 public RpcContext setInvocation(Invocation i){return null;} public URL getUrl(){return null;} public void setUrl(URL u){}
 public List<URL> getUrls(){return null;} public Invoker<?> getInvoker(){return null;} public Invocation getInvocation(){return null;}
 public List<Invoker<?>> getInvokers(){return null;}
 public <T> Future<T> asyncCall(Callable<T> c){return null;} }
E
cd $W
cat > src/OldFilter.java <<'E'
import com.alibaba.dubbo.rpc.*;
public class OldFilter implements Filter {
  public Result invoke(Invoker<?> invoker, Invocation inv) throws RpcException {
    if (System.getProperty("direct") == null) {
    RpcContext c = RpcContext.getContext().setInvoker(invoker).setInvocation(inv).setAttachment("k","v");
    c.setUrl(invoker.getUrl().addParameter("x","y"));
    System.out.println(invoker.getUrl().getParameter("side")+" "+c.getUrl().getParameter("x")+" "+c.getUrls().get(0).getParameter("x")
      +" "+c.getInvoker().getInterface()+" "+c.getInvokers().get(0).isAvailable()+" "+c.getInvocation().getMethodName()+" "+inv.getInvoker());
    try { System.out.println(c.asyncCall(new java.util.concurrent.Callable<String>(){public String call(){return "async";}}).get()); } catch(Exception e){throw new Error(e);}
    System.out.println(new RpcResult("own").getValue());
    }
    return invoker.invoke(inv);
  } }
E
cat > src/Main.java <<'E'
public class Main { public static void main(String[] a) throws Exception {
  org.apache.dubbo.rpc.Filter f=(org.apache.dubbo.rpc.Filter)Class.forName("OldFilter").newInstance();
  System.out.println(f.invoke(new org.apache.dubbo.filter.MyInvoker<Object>(org.apache.dubbo.common.URL.valueOf("dubbo://1.2.3.4:1/x?side=provider")), new org.apache.dubbo.service.MockInvocation("z")));
  System.out.println(org.apache.dubbo.rpc.RpcContext.getContext().getAttachment("k")); System.exit(0);} }
E
J=$(dirname $(readlink -f $(command -v java))); [ -x $J/javac ] || J=$J/../../bin
T=/testbed; CP=$T/dubbo-compatible/target/classes:$T/dubbo-compatible/target/test-classes:$(ls -d $T/dubbo-*/target/classes $T/dubbo-*/dubbo-*/target/classes | tr '\n' ':')$(find ~/.m2 -name 'log4j-1*.jar' -o -name 'slf4j-api*.jar' -o -name 'javassist*.jar'| tr '\n' ':')
mkdir s; $J/javac -nowarn -d s $(find stub -name '*.java')
$J/javac -cp s -d out src/OldFilter.java; $J/javac -cp $CP -d out src/Main.java
echo "== new"; $J/java -cp out:$CP Main 2>&1 | grep -v log4j
echo "== before"; cd $T; mkdir $W/oldsrc; for f in Filter Invocation Invoker RpcContext RpcException Result; do git show HEAD:dubbo-compatible/src/main/java/com/alibaba/dubbo/rpc/$f.java > $W/oldsrc/$f.java; done
$J/javac -nowarn -cp $CP -d $W/oldout $W/oldsrc/*.java 2>/dev/null; $J/java -Ddirect=1 -cp $W/oldout:$W/out:$CP Main 2>&1 | grep -v log4j | head -4
rm -rf $W
~~~

#### 21. bash

~~~
{
 "command": "cd /testbed; mvn -o -pl dubbo-compatible -am install -DskipTests -q -DskipITs --help >/dev/null 2>&1; mvn -o -pl dubbo-compatible -am test -DfailIfNoTests=false -Dtest='org.apache.dubbo.filter.*Test,org.apache.dubbo.cache.*Test,org.apache.dubbo.generic.*Test,org.apache.dubbo.echo.*Test,org.apache.dubbo.config.*Test,org.apache.dubbo.common.*.*Test,org.apache.dubbo.rpc.RpcContextTest,org.apache.dubbo.rpc.cluster.RouterTest,org.apache.dubbo.serialization.*Test,org.apache.dubbo.service.*Test' > /tmp/o.log 2>&1; grep -E \"Tests run:.*(Fail|Err)|BUILD|SUCCESS|FAILURE|ERROR\\]|checkstyle\" /tmp/o.log | tail -40; ls dubbo-compatible/target/surefire-reports/*.txt; git status --short",
 "timeout_s": 2400
}
~~~

**Result 20**

~~~
exit code 0, 11.6s
== new
provider y y interface org.apache.dubbo.service.DemoService false echo null
async
own
RpcResult [result=alibaba, exception=null]
v
== before
Exception in thread "main" java.lang.NoSuchMethodError: com.alibaba.dubbo.rpc.Invoker.invoke(Lcom/alibaba/dubbo/rpc/Invocation;)Lcom/alibaba/dubbo/rpc/Result;
	at OldFilter.invoke(OldFilter.java:12)
	at com.alibaba.dubbo.rpc.Filter.invoke(Filter.java:29)
	at Main.main(Main.java:3)

~~~

**Result 21**

~~~
exit code 0, 115.4s
[INFO] dubbo-serialization-hessian2 ....................... SUCCESS [  0.277 s]
[INFO] dubbo-remoting ..................................... SUCCESS [  0.023 s]
[INFO] dubbo-remoting-api ................................. SUCCESS [  0.211 s]
[INFO] dubbo-remoting-mina ................................ SUCCESS [  0.231 s]
[INFO] dubbo-remoting-netty4 .............................. SUCCESS [  0.413 s]
[INFO] dubbo-remoting-p2p ................................. SUCCESS [  0.325 s]
[INFO] dubbo-remoting-http ................................ SUCCESS [  0.519 s]
[INFO] dubbo-remoting-zookeeper ........................... SUCCESS [  0.580 s]
[INFO] dubbo-rpc .......................................... SUCCESS [  0.024 s]
[INFO] dubbo-rpc-api ...................................... SUCCESS [  3.166 s]
[INFO] dubbo-cluster ...................................... SUCCESS [  0.478 s]
[INFO] dubbo-registry ..................................... SUCCESS [  0.033 s]
[INFO] dubbo-registry-api ................................. SUCCESS [  0.387 s]
[INFO] dubbo-metadata-report .............................. SUCCESS [  0.021 s]
[INFO] dubbo-metadata-definition .......................... SUCCESS [  0.178 s]
[INFO] dubbo-metadata-report-api .......................... SUCCESS [  0.572 s]
[INFO] dubbo-monitor ...................................... SUCCESS [  0.039 s]
[INFO] dubbo-monitor-api .................................. SUCCESS [  0.259 s]
[INFO] dubbo-rpc-injvm .................................... SUCCESS [  0.264 s]
[INFO] dubbo-filter ....................................... SUCCESS [  0.025 s]
[INFO] dubbo-filter-validation ............................ SUCCESS [  0.269 s]
[INFO] dubbo-filter-cache ................................. SUCCESS [  0.302 s]
[INFO] dubbo-rpc-rmi ...................................... SUCCESS [  0.359 s]
[INFO] dubbo-registry-multicast ........................... SUCCESS [  0.242 s]
[INFO] dubbo-config ....................................... SUCCESS [  0.076 s]
[INFO] dubbo-config-api ................................... SUCCESS [ 12.175 s]
[INFO] dubbo-serialization-jdk ............................ SUCCESS [  0.328 s]
[INFO] dubbo-rpc-dubbo .................................... SUCCESS [  0.376 s]
[INFO] dubbo-registry-default ............................. SUCCESS [  0.353 s]
[INFO] dubbo-monitor-default .............................. SUCCESS [  0.416 s]
[INFO] dubbo-config-spring ................................ SUCCESS [  0.441 s]
[INFO] dubbo-rpc-thrift ................................... SUCCESS [  0.612 s]
[INFO] dubbo-rpc-rest ..................................... SUCCESS [  0.724 s]
[INFO] dubbo-registry-zookeeper ........................... SUCCESS [  0.291 s]
[INFO] dubbo-configcenter-zookeeper ....................... SUCCESS [  0.199 s]
[INFO] dubbo-metadata-report-zookeeper .................... SUCCESS [  0.172 s]
[INFO] dubbo-plugin ....................................... SUCCESS [  0.023 s]
[INFO] dubbo-qos .......................................... SUCCESS [  0.188 s]
[INFO] dubbo-compatible ................................... SUCCESS [ 22.747 s]
[INFO] BUILD SUCCESS
dubbo-compatible/target/surefire-reports/org.apache.dubbo.cache.CacheTest.txt
dubbo-compatible/target/surefire-reports/org.apache.dubbo.common.extension.ExtensionTest.txt
dubbo-compatible/target/surefire-reports/org.apache.dubbo.config.ApplicationConfigTest.txt
dubbo-compatible/target/surefire-reports/org.apache.dubbo.config.ArgumentConfigTest.txt
dubbo-compatible/target/surefire-reports/org.apache.dubbo.config.ConfigTest.txt
dubbo-compatible/target/surefire-reports/org.apache.dubbo.config.ConsumerConfigTest.txt
dubbo-compatible/target/surefire-reports/org.apache.dubbo.config.MethodConfigTest.txt
dubbo-compatible/target/surefire-reports/org.apache.dubbo.config.ModuleConfigTest.txt
dubbo-compatible/target/surefire-reports/org.apache.dubbo.config.ProtocolConfigTest.txt
dubbo-compatible/target/surefire-reports/org.apache.dubbo.config.ProviderConfigTest.txt
dubbo-compatible/target/surefire-reports/org.apache.dubbo.config.ReferenceConfigTest.txt
dubbo-compatible/target/surefire-reports/org.apache.dubbo.config.RegistryConfigTest.txt
dubbo-compatible/target/surefire-reports/org.apache.dubbo.echo.EchoServiceTest.txt
dubbo-compatible/target/surefire-reports/org.apache.dubbo.filter.FilterTest.txt
dubbo-compatible/target/surefire-reports/org.apache.dubbo.filter.LegacyFilterTest.txt
dubbo-compatible/target/surefire-reports/org.apache.dubbo.generic.GenericServiceTest.txt
dubbo-compatible/target/surefire-reports/org.apache.dubbo.rpc.RpcContextTest.txt
dubbo-compatible/target/surefire-reports/org.apache.dubbo.rpc.cluster.RouterTest.txt
dubbo-compatible/target/surefire-reports/org.apache.dubbo.serialization.SerializationTest.txt
 M dubbo-compatible/src/main/java/com/alibaba/dubbo/rpc/Filter.java
 M dubbo-compatible/src/main/java/com/alibaba/dubbo/rpc/Invocation.java
 M dubbo-compatible/src/main/java/com/alibaba/dubbo/rpc/Invoker.java
 M dubbo-compatible/src/main/java/com/alibaba/dubbo/rpc/RpcContext.java
?? dubbo-compatible/src/main/java/com/alibaba/dubbo/rpc/RpcResult.java
?? dubbo-compatible/src/test/java/org/apache/dubbo/filter/LegacyFilterTest.java
?? dubbo-compatible/src/test/java/org/apache/dubbo/filter/LegacyInvoker.java
?? dubbo-compatible/src/test/java/org/apache/dubbo/rpc/RpcContextTest.java

~~~

**Assistant**

~~~
A filter compiled against Dubbo 2.6.x now runs unmodified on this version. I built one against stand-ins for the 2.6 classes, because the real 2.6 jar isn't available offline. On the old code that same compiled filter fails with the exact `NoSuchMethodError` from the issue. With the fix it runs through, including the `getUrl()` and `RpcContext` calls the issue was worried about. All `dubbo-compatible` tests pass, existing and new.

**The cause:** Java links compiled code by exact parameter and return types. The `com.alibaba.dubbo.rpc` types in `dubbo-compatible` only offered several of these methods with `org.apache.dubbo` types.

**The fix**, all in `dubbo-compatible`:
- **`Invoker`**: it now declares `Result invoke(Invocation)` and `URL getUrl()` with the old types. The signature that 2.7.0-built code links to is still there.
- **`RpcContext`**: it is now a live view of the real context with the 2.6 signatures. Attachments, URLs, invokers and so on set by an old filter reach the framework, and the reverse. Before, `getContext()` returned the new type, so old code couldn't link to it.
- **`RpcResult`**: I added this missing class, since 2.6 filters often return `new RpcResult(...)`.
- **`Filter`**: it accepts a result the filter creates itself, where it previously threw a `ClassCastException`.
- **`Invocation.getInvoker()`**: it returns `null` when there is no invoker, instead of a wrapper around nothing.

**Still to know:**
- **Source change for some 2.7.0 code:** classes that directly implement `com.alibaba.dubbo.rpc.Invoker` must now implement `invoke(Invocation)` and return the old `URL` type. I found no others in this repo besides the built-in wrapper.
- **Exceptions:** the framework still throws the `org.apache` `RpcException`, so an old filter's `catch (com.alibaba.dubbo.rpc.RpcException e)` won't catch it.
- **`RpcInvocation`:** there is still no `com.alibaba` version, so filters that use that class directly will still fail.

The new tests are `LegacyFilterTest` and `RpcContextTest`, plus a `LegacyInvoker` helper.
~~~

Session completed.
