# apache__dubbo-6498

Local evaluation result: unresolved.

Submitted patch SHA-256: `cb4c691b25b595872b52416d64e62aed97738306c3624b53bb154398ac4de3b7`

## Submitted run

Claude Code 2.1.355 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
git log --oneline | head -3; git status --short; find dubbo-rpc/dubbo-rpc-webservice -type f; cat dubbo-rpc/dubbo-rpc-webservice/src/main/java/org/apache/dubbo/rpc/protocol/webservice/WebServiceProtocol.java dubbo-rpc/dubbo-rpc-webservice/src/test/java/org/apache/dubbo/rpc/protocol/webservice/WebserviceProtocolTest.java
~~~

#### 2. bash

~~~
cat dubbo-remoting/dubbo-remoting-http/src/main/java/org/apache/dubbo/remoting/http/servlet/*.java | grep -v '^ \*'; grep -rln "contextpath\|CONTEXT_PATH_KEY\|getContextPath\|DispatcherServlet\|HttpBinder" --include=*.java . ; git log --oneline -8 -- dubbo-rpc/dubbo-rpc-webservice dubbo-remoting/dubbo-remoting-http
~~~

**Result 1**

~~~
exit code 0, 1.8s
fb5761683 Issue #6476 (#6478)
8091c0273 2.7.8 release (#6467)
342544fb0 Sync 2.7.8 release (#6453)
dubbo-rpc/dubbo-rpc-webservice/src/main/java/org/apache/dubbo/rpc/protocol/webservice/WebServiceProtocol.java
dubbo-rpc/dubbo-rpc-webservice/src/main/resources/META-INF/dubbo/internal/org.apache.dubbo.rpc.Protocol
dubbo-rpc/dubbo-rpc-webservice/src/test/java/org/apache/dubbo/rpc/protocol/webservice/DemoService.java
dubbo-rpc/dubbo-rpc-webservice/src/test/java/org/apache/dubbo/rpc/protocol/webservice/DemoServiceImpl.java
dubbo-rpc/dubbo-rpc-webservice/src/test/java/org/apache/dubbo/rpc/protocol/webservice/WebserviceProtocolTest.java
dubbo-rpc/dubbo-rpc-webservice/src/test/java/org/apache/dubbo/rpc/protocol/webservice/User.java
dubbo-rpc/dubbo-rpc-webservice/pom.xml
dubbo-rpc/dubbo-rpc-webservice/target/dubbo-rpc-webservice-2.7.8.jar
dubbo-rpc/dubbo-rpc-webservice/target/classes/META-INF/NOTICE
dubbo-rpc/dubbo-rpc-webservice/target/classes/META-INF/dubbo/internal/org.apache.dubbo.rpc.Protocol
dubbo-rpc/dubbo-rpc-webservice/target/classes/META-INF/LICENSE
dubbo-rpc/dubbo-rpc-webservice/target/classes/META-INF/DEPENDENCIES
dubbo-rpc/dubbo-rpc-webservice/target/classes/org/apache/dubbo/rpc/protocol/webservice/WebServiceProtocol$1.class
dubbo-rpc/dubbo-rpc-webservice/target/classes/org/apache/dubbo/rpc/protocol/webservice/WebServiceProtocol$URLHashMethodNameSoapActionServiceConfiguration.class
dubbo-rpc/dubbo-rpc-webservice/target/classes/org/apache/dubbo/rpc/protocol/webservice/WebServiceProtocol$WebServiceHandler.class
dubbo-rpc/dubbo-rpc-webservice/target/classes/org/apache/dubbo/rpc/protocol/webservice/WebServiceProtocol.class
dubbo-rpc/dubbo-rpc-webservice/target/.plxarc
dubbo-rpc/dubbo-rpc-webservice/target/maven-archiver/pom.properties
dubbo-rpc/dubbo-rpc-webservice/target/test-classes/META-INF/NOTICE
dubbo-rpc/dubbo-rpc-webservice/target/test-classes/META-INF/LICENSE
dubbo-rpc/dubbo-rpc-webservice/target/test-classes/META-INF/DEPENDENCIES
dubbo-rpc/dubbo-rpc-webservice/target/test-classes/org/apache/dubbo/rpc/protocol/webservice/User.class
dubbo-rpc/dubbo-rpc-webservice/target/test-classes/org/apache/dubbo/rpc/protocol/webservice/DemoService.class
dubbo-rpc/dubbo-rpc-webservice/target/test-classes/org/apache/dubbo/rpc/protocol/webservice/WebserviceProtocolTest.class
dubbo-rpc/dubbo-rpc-webservice/target/test-classes/org/apache/dubbo/rpc/protocol/webservice/DemoServiceImpl.class
dubbo-rpc/dubbo-rpc-webservice/target/maven-shared-archive-resources/META-INF/NOTICE
dubbo-rpc/dubbo-rpc-webservice/target/maven-shared-archive-resources/META-INF/LICENSE
dubbo-rpc/dubbo-rpc-webservice/target/maven-shared-archive-resources/META-INF/DEPENDENCIES
dubbo-rpc/dubbo-rpc-webservice/target/maven-status/maven-compiler-plugin/testCompile/default-testCompile/inputFiles.lst
dubbo-rpc/dubbo-rpc-webservice/target/maven-status/maven-compiler-plugin/testCompile/default-testCompile/createdFiles.lst
dubbo-rpc/dubbo-rpc-webservice/target/maven-status/maven-compiler-plugin/compile/default-compile/inputFiles.lst
dubbo-rpc/dubbo-rpc-webservice/target/maven-status/maven-compiler-plugin/compile/default-compile/createdFiles.lst
dubbo-rpc/dubbo-rpc-webservice/target/site/jacoco-aggregate/index.html
dubbo-rpc/dubbo-rpc-webservice/target/site/jacoco-aggregate/jacoco-resources/up.gif
dubbo-rpc/dubbo-rpc-webservice/target/site/jacoco-aggregate/jacoco-resources/sort.js
dubbo-rpc/dubbo-rpc-webservice/target/site/jacoco-aggregate/jacoco-resources/greenbar.gif
dubbo-rpc/dubbo-rpc-webservice/target/site/jacoco-aggregate/jacoco-resources/branchpc.gif
dubbo-rpc/dubbo-rpc-webservice/target/site/jacoco-aggregate/jacoco-resources/prettify.js
dubbo-rpc/dubbo-rpc-webservice/target/site/jacoco-aggregate/jacoco-resources/bundle.gif
dubbo-rpc/dubbo-rpc-webservice/target/site/jacoco-aggregate/jacoco-resources/branchfc.gif
dubbo-rpc/dubbo-rpc-webservice/target/site/jacoco-aggregate/jacoco-resources/redbar.gif
dubbo-rpc/dubbo-rpc-webservice/target/site/jacoco-aggregate/jacoco-resources/prettify.css
dubbo-rpc/dubbo-rpc-webservice/target/site/jacoco-aggregate/jacoco-resources/package.gif
dubbo-rpc/dubbo-rpc-webservice/target/site/jacoco-aggregate/jacoco-resources/method.gif
dubbo-rpc/dubbo-rpc-webservice/target/site/jacoco-aggregate/jacoco-resources/session.gif
dubbo-rpc/dubbo-rpc-webservice/target/site/jacoco-aggregate/jacoco-resources/report.gif
dubbo-rpc/dubbo-rpc-webservice/target/site/jacoco-aggregate/jacoco-resources/down.gif
dubbo-rpc/dubbo-rpc-webservice/target/site/jacoco-aggregate/jacoco-resources/report.css
dubbo-rpc/dubbo-rpc-webservice/target/site/jacoco-aggregate/jacoco-resources/source.gif
dubbo-rpc/dubbo-rpc-webservice/target/site/jacoco-aggregate/jacoco-resources/branchnc.gif
dubbo-rpc/dubbo-rpc-webservice/target/site/jacoco-aggregate/jacoco-resources/class.gif
dubbo-rpc/dubbo-rpc-webservice/target/site/jacoco-aggregate/jacoco-resources/sort.gif
dubbo-rpc/dubbo-rpc-webservice/target/site/jacoco-aggregate/jacoco-resources/group.gif
dubbo-rpc/dubbo-rpc-webservice/target/site/jacoco-aggregate/dubbo-rpc-api/com.alibaba.dubbo.rpc.service/index.html
dubbo-rpc/dubbo-rpc-webservice/target/site/jacoco-aggregate/dubbo-rpc-api/com.alibaba.dubbo.rpc.service/index.source.html
dubbo-rpc/dubbo-rpc-webservice/target/site/jacoco-aggregate/dubbo-rpc-api/com.alibaba.dubbo.rpc.service/GenericException.java.html
dubbo-rpc/dubbo-rpc-webservice/target/site/jacoco-aggregate/dubbo-rpc-api/com.alibaba.dubbo.rpc.service/GenericException.html
dubbo-rpc/dubbo-rpc-webservice/target/site/jacoco-aggregate/dubbo-rpc-api/index.html
dubbo-rpc/dubbo-rpc-webservice/target/site/jacoco-aggregate/dubbo-rpc-api/org.apache.dubbo.rpc.proxy.wrapper/index.html
dubbo-rpc/dubbo-rpc-webservice/target/site/jacoco-aggregate/dubbo-rpc-api/org.apache.dubbo.rpc.proxy.wrapper/StubProxyFactoryWrapper.html
dubbo-rpc/dubbo-rpc-webservice/target/site/jacoco-aggregate/dubbo-rpc-api/org.apache.dubbo.rpc.proxy.wrapper/index.source.html
dubbo-rpc/dubbo-rpc-webservice/target/site/jacoco-aggre
...[24163 characters omitted]...
.apache.cxf.interceptor.Fault;
import org.apache.cxf.transport.servlet.ServletController;
import org.apache.cxf.transport.servlet.ServletDestinationFactory;
import org.apache.cxf.transports.http.configuration.HTTPClientPolicy;

import javax.servlet.ServletException;
import javax.servlet.http.HttpServlet;
import javax.servlet.http.HttpServletRequest;
import javax.servlet.http.HttpServletResponse;
import java.io.IOException;
import java.lang.reflect.Method;
import java.net.SocketTimeoutException;

import static org.apache.dubbo.common.constants.CommonConstants.DEFAULT_TIMEOUT;
import static org.apache.dubbo.common.constants.CommonConstants.TIMEOUT_KEY;

/**
 * WebServiceProtocol.
 */
public class WebServiceProtocol extends AbstractProxyProtocol {

    public static final int DEFAULT_PORT = 80;

    private final ExtensionManagerBus bus = new ExtensionManagerBus();

    private SoapTransportFactory transportFactory = null;

    private ServerFactoryBean serverFactoryBean = null;

    private DestinationRegistry destinationRegistry=null;

    private HttpBinder httpBinder;

    private Server server = null;

    public WebServiceProtocol() {
        super(Fault.class);
        bus.setExtension(new ServletDestinationFactory(), HttpDestinationFactory.class);
    }

    public void setHttpBinder(HttpBinder httpBinder) {
        this.httpBinder = httpBinder;
    }

    @Override
    public int getDefaultPort() {
        return DEFAULT_PORT;
    }


    @Override
    protected <T> Runnable doExport(T impl, Class<T> type, URL url) throws RpcException {
        transportFactory = new SoapTransportFactory();
        destinationRegistry  = new DestinationRegistryImpl();
        String addr = getAddr(url);
        ProtocolServer protocolServer = serverMap.get(addr);
        if (protocolServer == null) {
            RemotingServer remotingServer = httpBinder.bind(url, new WebServiceHandler());
            serverMap.put(addr, new ProxyProtocolServer(remotingServer));
        }
        serverFactoryBean = new ServerFactoryBean();
        serverFactoryBean.setAddress(url.getAbsolutePath());
        serverFactoryBean.setServiceClass(type);
        serverFactoryBean.setServiceBean(impl);
        serverFactoryBean.setBus(bus);
        serverFactoryBean.setDestinationFactory(transportFactory);
        serverFactoryBean.getServiceFactory().getConfigurations().add(new URLHashMethodNameSoapActionServiceConfiguration());
        server = serverFactoryBean.create();
        return new Runnable() {
            @Override
            public void run() {
                if(serverFactoryBean.getServer()!= null) {
                    serverFactoryBean.getServer().destroy();
                }
                if(serverFactoryBean.getBus()!=null) {
                    serverFactoryBean.getBus().shutdown(true);
                }
                ProtocolServer httpServer = serverMap.get(addr);
                if(httpServer != null){
                    httpServer.close();
                    serverMap.remove(addr);
                }
            }
        };
    }

    @Override
    @SuppressWarnings("unchecked")
    protected <T> T doRefer(final Class<T> serviceType, final URL url) throws RpcException {
        ClientProxyFactoryBean proxyFactoryBean = new ClientProxyFactoryBean();
        proxyFactoryBean.setAddress(url.setProtocol("http").toIdentityString());
        proxyFactoryBean.setServiceClass(serviceType);
        proxyFactoryBean.setBus(bus);
        T ref = (T) proxyFactoryBean.create();
        Client proxy = ClientProxy.getClient(ref);
        HTTPConduit conduit = (HTTPConduit) proxy.getConduit();
        HTTPClientPolicy policy = new HTTPClientPolicy();
        policy.setConnectionTimeout(url.getParameter(Constants.CONNECT_TIMEOUT_KEY, Constants.DEFAULT_CONNECT_TIMEOUT));
        policy.setReceiveTimeout(url.getParameter(TIMEOUT_KEY, DEFAULT_TIMEOUT));
        conduit.setClient(policy);
        return ref;
    }

    @Override
    protected int getErrorCode(Throwable e) {
        if (e instanceof Fault) {
            e = e.getCause();
        }
        if (e instanceof SocketTimeoutException) {
            return RpcException.TIMEOUT_EXCEPTION;
        } else if (e instanceof IOException) {
            return RpcException.NETWORK_EXCEPTION;
        }
        return super.getErrorCode(e);
    }

    private class WebServiceHandler implements HttpHandler {

        private volatile ServletController servletController;

        @Override
        public void handle(HttpServletRequest request, HttpServletResponse response) throws IOException, ServletException {
            if (servletController == null) {
                HttpServlet httpServlet = DispatcherServlet.getInstance();
                if (httpServlet == null) {
                    response.sendError(500, "No such DispatcherServlet instance.");
                    return;
                }
                synchronized (this) {
                    if (servletController == null) {

                        if(server == null){
                            server = WebServiceProtocol.this.serverFactoryBean.getServer();
                        }
                        Destination d = WebServiceProtocol.this.transportFactory.getDestination(server.getEndpoint().getEndpointInfo(),bus);
                        destinationRegistry.addDestination((AbstractHTTPDestination) d);
                        this.servletController = new ServletController(destinationRegistry, httpServlet.getServletConfig(), httpServlet);
                    }
                }
            }
            RpcContext.getContext().setRemoteAddress(request.getRemoteAddr(), request.getRemotePort());
            servletController.invoke(request, response);
        }

    }

    private class URLHashMethodNameSoapActionServiceConfiguration extends AbstractServiceConfiguration {
        public String getAction(OperationInfo op, Method method) {
            String uri = op.getName().getNamespaceURI();
            String action = op.getName().getLocalPart();
            if (StringUtils.isEmpty(action)) {
                action = method.getName();
            }
            return uri+"#"+action;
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
package org.apache.dubbo.rpc.protocol.webservice;

import org.apache.dubbo.common.URL;
import org.apache.dubbo.common.extension.ExtensionLoader;
import org.apache.dubbo.common.utils.NetUtils;
import org.apache.dubbo.rpc.Exporter;
import org.apache.dubbo.rpc.Protocol;
import org.apache.dubbo.rpc.ProxyFactory;

import org.junit.jupiter.api.Test;

import static org.junit.jupiter.api.Assertions.assertEquals;


/**
 *
 */

public class WebserviceProtocolTest {
    private Protocol protocol = ExtensionLoader.getExtensionLoader(Protocol.class).getAdaptiveExtension();
    private ProxyFactory proxy = ExtensionLoader.getExtensionLoader(ProxyFactory.class).getAdaptiveExtension();

    @Test
    public void testDemoProtocol() throws Exception {
        DemoService service = new DemoServiceImpl();
        int port = NetUtils.getAvailablePort();
        Exporter<DemoService> exporter = protocol.export(proxy.getInvoker(service, DemoService.class, URL.valueOf("webservice://127.0.0.1:" + port + "/" + DemoService.class.getName() + "?codec=exchange")));
        service = proxy.getProxy(protocol.refer(DemoService.class, URL.valueOf("webservice://127.0.0.1:" + port + "/" + DemoService.class.getName() + "?codec=exchange&timeout=3000")));
        assertEquals(service.getSize(new String[]{"", "", ""}), 3);
        exporter.unexport();
    }

    @Test
    public void testWebserviceProtocol() throws Exception {
        DemoService service = new DemoServiceImpl();
        int port = NetUtils.getAvailablePort();
        protocol.export(proxy.getInvoker(service, DemoService.class, URL.valueOf("webservice://127.0.0.1:" + port + "/" + DemoService.class.getName())));
        service = proxy.getProxy(protocol.refer(DemoService.class, URL.valueOf("webservice://127.0.0.1:" + port + "/" + DemoService.class.getName() + "?timeout=3000")));
        assertEquals(service.create(1, "kk").getName(), "kk");
        assertEquals(service.getSize(null), -1);
        assertEquals(service.getSize(new String[]{"", "", ""}), 3);
        Object object = service.invoke("webservice://127.0.0.1:" + port + "/" + DemoService.class.getName() + "", "invoke");
        System.out.println(object);
        assertEquals("webservice://127.0.0.1:" + port + "/org.apache.dubbo.rpc.protocol.webservice.DemoService:invoke", object);

        StringBuffer buf = new StringBuffer();
        for (int i = 0; i < 1024 * 32 + 32; i++)
            buf.append('A');
        assertEquals(32800, service.stringLength(buf.toString()));

//  a method start with $ is illegal in soap
//        // cast to EchoService
//        EchoService echo = proxy.getProxy(protocol.refer(EchoService.class, URL.valueOf("webservice://127.0.0.1:9010/" + DemoService.class.getName() + "?client=netty")));
//        assertEquals(echo.echo(buf.toString()), buf.toString());
//        assertEquals(echo.$echo("test"), "test");
//        assertEquals(echo.$echo("abcdefg"), "abcdefg");
//        assertEquals(echo.$echo(1234), 1234);
    }


}

~~~

**Result 2**

~~~
exit code 0, 1.7s
/*
package org.apache.dubbo.remoting.http.servlet;

import javax.servlet.ServletContextEvent;
import javax.servlet.ServletContextListener;

/**
public class BootstrapListener implements ServletContextListener {

    @Override
    public void contextInitialized(ServletContextEvent servletContextEvent) {
        ServletManager.getInstance().addServletContext(ServletManager.EXTERNAL_SERVER_PORT, servletContextEvent.getServletContext());
    }

    @Override
    public void contextDestroyed(ServletContextEvent servletContextEvent) {
        ServletManager.getInstance().removeServletContext(ServletManager.EXTERNAL_SERVER_PORT);
    }
}
/*
package org.apache.dubbo.remoting.http.servlet;

import org.apache.dubbo.remoting.http.HttpHandler;

import javax.servlet.ServletException;
import javax.servlet.http.HttpServlet;
import javax.servlet.http.HttpServletRequest;
import javax.servlet.http.HttpServletResponse;
import java.io.IOException;
import java.util.Map;
import java.util.concurrent.ConcurrentHashMap;

/**
public class DispatcherServlet extends HttpServlet {

    private static final long serialVersionUID = 5766349180380479888L;
    private static final Map<Integer, HttpHandler> HANDLERS = new ConcurrentHashMap<Integer, HttpHandler>();
    private static DispatcherServlet INSTANCE;

    public DispatcherServlet() {
        DispatcherServlet.INSTANCE = this;
    }

    public static void addHttpHandler(int port, HttpHandler processor) {
        HANDLERS.put(port, processor);
    }

    public static void removeHttpHandler(int port) {
        HANDLERS.remove(port);
    }

    public static DispatcherServlet getInstance() {
        return INSTANCE;
    }

    @Override
    protected void service(HttpServletRequest request, HttpServletResponse response)
            throws ServletException, IOException {
        HttpHandler handler = HANDLERS.get(request.getLocalPort());
        if (handler == null) {// service not found.
            response.sendError(HttpServletResponse.SC_NOT_FOUND, "Service not found.");
        } else {
            handler.handle(request, response);
        }
    }

}
/*
package org.apache.dubbo.remoting.http.servlet;

import org.apache.dubbo.common.URL;
import org.apache.dubbo.remoting.http.HttpBinder;
import org.apache.dubbo.remoting.http.HttpHandler;
import org.apache.dubbo.remoting.http.HttpServer;

/**
public class ServletHttpBinder implements HttpBinder {

    @Override
    public HttpServer bind(URL url, HttpHandler handler) {
        return new ServletHttpServer(url, handler);
    }

}
/*
package org.apache.dubbo.remoting.http.servlet;

import org.apache.dubbo.common.URL;
import org.apache.dubbo.remoting.Constants;
import org.apache.dubbo.remoting.http.HttpHandler;
import org.apache.dubbo.remoting.http.support.AbstractHttpServer;

public class ServletHttpServer extends AbstractHttpServer {

    public ServletHttpServer(URL url, HttpHandler handler) {
        super(url, handler);
        DispatcherServlet.addHttpHandler(url.getParameter(Constants.BIND_PORT_KEY, 8080), handler);
    }

}
/*
package org.apache.dubbo.remoting.http.servlet;

import javax.servlet.ServletContext;
import java.util.Map;
import java.util.concurrent.ConcurrentHashMap;

/**
public class ServletManager {

    public static final int EXTERNAL_SERVER_PORT = -1234;

    private static final ServletManager INSTANCE = new ServletManager();

    private final Map<Integer, ServletContext> contextMap = new ConcurrentHashMap<Integer, ServletContext>();

    public static ServletManager getInstance() {
        return INSTANCE;
    }

    public void addServletContext(int port, ServletContext servletContext) {
        contextMap.put(port, servletContext);
    }

    public void removeServletContext(int port) {
        contextMap.remove(port);
    }

    public ServletContext getServletContext(int port) {
        return contextMap.get(port);
    }
}
./dubbo-remoting/dubbo-remoting-http/src/main/java/org/apache/dubbo/remoting/http/servlet/ServletHttpServer.java
./dubbo-remoting/dubbo-remoting-http/src/main/java/org/apache/dubbo/remoting/http/servlet/ServletHttpBinder.java
./dubbo-remoting/dubbo-remoting-http/src/main/java/org/apache/dubbo/remoting/http/servlet/DispatcherServlet.java
./dubbo-remoting/dubbo-remoting-http/src/main/java/org/apache/dubbo/remoting/http/HttpBinder.java
./dubbo-remoting/dubbo-remoting-http/src/main/java/org/apache/dubbo/remoting/http/tomcat/TomcatHttpServer.java
./dubbo-remoting/dubbo-remoting-http/src/main/java/org/apache/dubbo/remoting/http/tomcat/TomcatHttpBinder.java
./dubbo-remoting/dubbo-remoting-http/src/main/java/org/apache/dubbo/remoting/http/jetty/JettyHttpServer.java
./dubbo-remoting/dubbo-remoting-http/src/main/java/org/apache/dubbo/remoting/http/jetty/JettyHttpBinder.java
./dubbo-remoting/dubbo-remoting-http/src/test/java/org/apache/dubbo/remoting/http/tomcat/TomcatHttpBinderTest.java
./dubbo-remoting/dubbo-remoting-http/src/test/java/org/apache/dubbo/remoting/http/jetty/JettyHttpBinderTest.java
./dubbo-rpc/dubbo-rpc-rest/src/main/java/org/apache/dubbo/rpc/protocol/rest/DubboHttpProtocolServer.java
./dubbo-rpc/dubbo-rpc-rest/src/main/java/org/apache/dubbo/rpc/protocol/rest/RestServerFactory.java
./dubbo-rpc/dubbo-rpc-rest/src/main/java/org/apache/dubbo/rpc/protocol/rest/RestProtocol.java
./dubbo-rpc/dubbo-rpc-webservice/src/main/java/org/apache/dubbo/rpc/protocol/webservice/WebServiceProtocol.java
./dubbo-rpc/dubbo-rpc-xml/src/main/java/org/apache/dubbo/xml/rpc/protocol/xmlrpc/XmlRpcProtocol.java
./dubbo-rpc/dubbo-rpc-hessian/src/main/java/org/apache/dubbo/rpc/protocol/hessian/HessianProtocol.java
./dubbo-rpc/dubbo-rpc-http/src/main/java/org/apache/dubbo/rpc/protocol/http/HttpProtocol.java
./dubbo-compatible/src/main/java/com/alibaba/dubbo/remoting/http/HttpBinder.java
./dubbo-config/dubbo-config-api/src/main/java/org/apache/dubbo/config/utils/ConfigValidationUtils.java
./dubbo-config/dubbo-config-api/src/main/java/org/apache/dubbo/config/ServiceConfig.java
./dubbo-config/dubbo-config-api/src/main/java/org/apache/dubbo/config/bootstrap/builders/ProtocolBuilder.java
./dubbo-config/dubbo-config-api/src/main/java/org/apache/dubbo/config/bootstrap/builders/ProviderBuilder.java
./dubbo-config/dubbo-config-api/src/test/java/org/apache/dubbo/config/bootstrap/builders/ProviderBuilderTest.java
./dubbo-config/dubbo-config-api/src/test/java/org/apache/dubbo/config/bootstrap/builders/ProtocolBuilderTest.java
./dubbo-common/src/main/java/org/apache/dubbo/config/ProviderConfig.java
./dubbo-common/src/main/java/org/apache/dubbo/config/ServiceConfigBase.java
./dubbo-common/src/main/java/org/apache/dubbo/config/ProtocolConfig.java
./dubbo-common/src/main/java/org/apache/dubbo/config/Constants.java
a24390612 2.7.8 release (#6430)
44345d5d6 fix bug: Rest Protocol can't work when use Tomcat as WebContainer (#6402)
7234078e8 [Enhancement] Adding the overriding rule for ExtensionLoader (#6068)
990d0d9fc polish #5323
ea16297f0 Remove @Adaptive annotation from bind method of ServletHttpBinder class. #5323
1505b18b9 fix tomcat9 support. #5711 (#6066)
cefe7c37e fix unit test for windows platform (#5913)
ed7be11af constant names should be all uppercase, separated by underscores (#5356)

~~~

#### 3. bash

~~~
find ~/.m2 -name "cxf*.jar"; find ~/.m2 -name "tomcat-embed*.jar"; sed -n 25,200p dubbo-rpc/dubbo-rpc-webservice/pom.xml; sed -n 25,200p dubbo-remoting/dubbo-remoting-http/pom.xml; which java javap mvn; find / -name "cfr*.jar" -o -name "*fernflower*" -not -path "/proc/*" 2>/dev/null | head
~~~

#### 4. bash

~~~
J=$(find ~/.m2 -name "cxf-rt-transports-http-[0-9]*.jar"|head -1); for c in servlet.ServletController http.DestinationRegistryImpl servlet.BaseUrlHelper; do echo "=== $c"; javap -p -c -cp $J org.apache.cxf.transport.$c | grep -E "^  [a-z]|Method|String |if|goto|return"; done
~~~

#### 5. bash

~~~
sed -n 45,250p dubbo-rpc/dubbo-rpc-hessian/src/main/java/org/apache/dubbo/rpc/protocol/hessian/HessianProtocol.java; grep -n "getRequestURI\|skeletonMap\|getAbsolutePath" -r dubbo-rpc --include=*.java; sed -n 17,300p dubbo-remoting/dubbo-remoting-http/src/main/java/org/apache/dubbo/remoting/http/tomcat/TomcatHttpServer.java; grep -n "servlet" -ri dubbo-rpc/*/src/test --include=*.java | head -20
~~~

**Result 3**

~~~
exit code 0, 6.9s
/root/.m2/repository/org/apache/cxf/cxf-rt-wsdl/3.1.15/cxf-rt-wsdl-3.1.15.jar
/root/.m2/repository/org/apache/cxf/cxf-rt-frontend-simple/3.1.15/cxf-rt-frontend-simple-3.1.15.jar
/root/.m2/repository/org/apache/cxf/cxf-rt-databinding-jaxb/3.1.15/cxf-rt-databinding-jaxb-3.1.15.jar
/root/.m2/repository/org/apache/cxf/cxf-rt-transports-http/3.1.15/cxf-rt-transports-http-3.1.15.jar
/root/.m2/repository/org/apache/cxf/cxf-rt-bindings-soap/3.1.15/cxf-rt-bindings-soap-3.1.15.jar
/root/.m2/repository/org/apache/cxf/cxf-core/3.1.15/cxf-core-3.1.15.jar
/root/.m2/repository/org/apache/tomcat/embed/tomcat-embed-core/8.5.31/tomcat-embed-core-8.5.31.jar
    <artifactId>dubbo-rpc-webservice</artifactId>
    <packaging>jar</packaging>
    <name>${project.artifactId}</name>
    <description>The webservice rpc module of dubbo project</description>
    <properties>
        <skip_maven_deploy>false</skip_maven_deploy>
    </properties>
    <dependencies>
        <dependency>
            <groupId>org.apache.dubbo</groupId>
            <artifactId>dubbo-rpc-api</artifactId>
            <version>${project.parent.version}</version>
        </dependency>
        <dependency>
            <groupId>org.apache.dubbo</groupId>
            <artifactId>dubbo-remoting-http</artifactId>
            <version>${project.parent.version}</version>
        </dependency>
        <dependency>
            <groupId>javax.xml.bind</groupId>
            <artifactId>jaxb-api</artifactId>
        </dependency>
        <dependency>
            <groupId>com.sun.xml.bind</groupId>
            <artifactId>jaxb-impl</artifactId>
        </dependency>
        <dependency>
            <groupId>com.sun.xml.bind</groupId>
            <artifactId>jaxb-core</artifactId>
        </dependency>
        <dependency>
            <groupId>javax.activation</groupId>
            <artifactId>javax.activation-api</artifactId>
        </dependency>
        <dependency>
            <groupId>com.sun.activation</groupId>
            <artifactId>javax.activation</artifactId>
        </dependency>
        <dependency>
            <groupId>org.apache.cxf</groupId>
            <artifactId>cxf-rt-frontend-simple</artifactId>
        </dependency>
        <dependency>
            <groupId>org.apache.cxf</groupId>
            <artifactId>cxf-rt-transports-http</artifactId>
        </dependency>
        <dependency>
            <groupId>org.springframework</groupId>
            <artifactId>spring-context</artifactId>
        </dependency>
    </dependencies>

</project>    <artifactId>dubbo-remoting-http</artifactId>
    <packaging>jar</packaging>
    <name>${project.artifactId}</name>
    <description>The http remoting module of dubbo project</description>
    <properties>
        <skip_maven_deploy>false</skip_maven_deploy>
    </properties>
    <dependencies>
        <dependency>
            <groupId>org.apache.dubbo</groupId>
            <artifactId>dubbo-common</artifactId>
            <version>${project.parent.version}</version>
        </dependency>
        <dependency>
            <groupId>org.apache.dubbo</groupId>
            <artifactId>dubbo-remoting-api</artifactId>
            <version>${project.parent.version}</version>
        </dependency>
        <dependency>
            <groupId>org.eclipse.jetty</groupId>
            <artifactId>jetty-server</artifactId>
        </dependency>
        <dependency>
            <groupId>org.eclipse.jetty</groupId>
            <artifactId>jetty-servlet</artifactId>
        </dependency>
        <dependency>
            <groupId>org.apache.tomcat.embed</groupId>
            <artifactId>tomcat-embed-core</artifactId>
        </dependency>
        <dependency>
            <groupId>org.apache.httpcomponents</groupId>
            <artifactId>fluent-hc</artifactId>
            <version>4.5.5</version>
            <scope>test</scope>
        </dependency>
    </dependencies>
</project>/usr/bin/bash: line 1: which: command not found

~~~

**Result 4**

~~~
exit code 0, 7.5s
=== servlet.ServletController
  public static final java.lang.String AUTH_SERVICE_LIST;
  public static final java.lang.String AUTH_SERVICE_LIST_REALM;
  protected static final java.lang.String DEFAULT_LISTINGS_CLASSIFIER;
  private static final java.util.logging.Logger LOG;
  private static final java.lang.String HTTP_PREFIX;
  protected boolean isHideServiceList;
  protected boolean isAuthServiceListPage;
  protected boolean disableAddressUpdates;
  protected java.lang.String authServiceListPageRealm;
  protected java.lang.String forcedBaseAddress;
  protected java.lang.String serviceListRelativePath;
  protected javax.servlet.ServletConfig servletConfig;
  protected org.apache.cxf.transport.http.DestinationRegistry destinationRegistry;
  protected javax.servlet.http.HttpServlet serviceListGenerator;
  public org.apache.cxf.transport.servlet.ServletController(org.apache.cxf.transport.http.DestinationRegistry, javax.servlet.ServletConfig, javax.servlet.http.HttpServlet);
       1: invokespecial #1                  // Method java/lang/Object."<init>":()V
      10: ldc           #3                  // String /services
      31: invokespecial #8                  // Method init:()V
      34: return
  public void setServiceListRelativePath(java.lang.String);
       5: return
  protected java.lang.String getBaseURL(javax.servlet.http.HttpServletRequest);
       4: ifnonnull     14
       8: invokestatic  #10                 // Method org/apache/cxf/transport/servlet/BaseUrlHelper.getBaseURL:(Ljavax/servlet/http/HttpServletRequest;)Ljava/lang/String;
      11: goto          18
      18: areturn
  protected void setBaseURLAttribute(javax.servlet.http.HttpServletRequest);
       6: invokevirtual #12                 // Method getBaseURL:(Ljavax/servlet/http/HttpServletRequest;)Ljava/lang/String;
       9: invokeinterface #13,  3           // InterfaceMethod javax/servlet/http/HttpServletRequest.setAttribute:(Ljava/lang/String;Ljava/lang/Object;)V
      14: return
  protected void updateDestination(javax.servlet.http.HttpServletRequest, org.apache.cxf.transport.http.AbstractHTTPDestination);
       2: invokevirtual #12                 // Method getBaseURL:(Ljavax/servlet/http/HttpServletRequest;)Ljava/lang/String;
      10: ifeq          23
      17: invokevirtual #14                 // Method updateDestination:(Ljavax/servlet/http/HttpServletRequest;Ljava/lang/String;Lorg/apache/cxf/transport/http/AbstractHTTPDestination;)V
      20: goto          49
      32: invokevirtual #14                 // Method updateDestination:(Ljavax/servlet/http/HttpServletRequest;Ljava/lang/String;Lorg/apache/cxf/transport/http/AbstractHTTPDestination;)V
      38: goto          49
      49: return
  protected void updateDestination(javax.servlet.http.HttpServletRequest, java.lang.String, org.apache.cxf.transport.http.AbstractHTTPDestination);
       1: invokevirtual #15                 // Method org/apache/cxf/transport/http/AbstractHTTPDestination.getEndpointInfo:()Lorg/apache/cxf/service/model/EndpointInfo;
       4: invokevirtual #16                 // Method org/apache/cxf/service/model/EndpointInfo.getAddress:()Ljava/lang/String;
      11: ifnonnull     52
      15: invokevirtual #17                 // Method org/apache/cxf/transport/http/AbstractHTTPDestination.getAddress:()Lorg/apache/cxf/ws/addressing/EndpointReferenceType;
      18: ifnull        52
      22: invokevirtual #17                 // Method org/apache/cxf/transport/http/AbstractHTTPDestination.getAddress:()Lorg/apache/cxf/ws/addressing/EndpointReferenceType;
      25: invokevirtual #18                 // Method org/apache/cxf/ws/addressing/EndpointReferenceType.getAddress:()Lorg/apache/cxf/ws/addressing/AttributedURIType;
      28: ifnull        52
      32: invokevirtual #17                 // Method org/apache/cxf/transport/http/AbstractHTTPDestination.getAddress:()Lorg/apache/cxf/ws/addressing/EndpointReferenceType;
      35: invokevirtual #18                 // Method org/apache/cxf/ws/addressing/EndpointReferenceType.getAddress:()Lorg/apache/cxf/ws/addressing/AttributedURIType;
      38: invokevirtual #19                 // Method org/apache/cxf/ws/addressing/AttributedURIType.getValue:()Ljava/lang/String;
      45: ifnonnull     52
      48: ldc           #20                 // String /
      54: ifnull        127
      59: ldc           #21                 // String http
      61: invokevirtual #22                 // Method java/lang/String.startsWith:(Ljava/lang/String;)Z
      64: ifne          127
      71: ifeq          104
      75: ldc           #23                 // String org.apache.cxf.transport.endpoint.address
      81: invokespecial #25                 // Method java/lang/StringBuilder."<init>":()V
      85: invokevirtual #26                 // Method java/lang/StringBuilder.append:(Ljava/lang/String;)Ljava/lang/StringBuilder;
      90: invokevirtual #26                 // Method java/lang/StringBuilder.append:(Ljava/lang/String;)Ljava/lang/StringBuilder;
      93: invokevirtual #27                 // Method java/lang/StringBuilder.toString:()Ljava/lang/String;
      96: invokeinterface #13,  3           // InterfaceMethod javax/servlet/http/HttpServletRequest.setAttribute:(Ljava/lang/String;Ljava/lang/Object;)V
     101: goto          127
     109: invokespecial #25                 // Method java/lang/StringBuilder."<init>":()V
     113: invokevirtual #26                 // Method java/lang/StringBuilder.append:(Ljava/lang/String;)Ljava/lang/StringBuilder;
     118: invokevirtual #26                 // Method java/lang/StringBuilder.append:(Ljava/lang/String;)Ljava/lang/StringBuilder;
     121: invokevirtual #27                 // Method java/lang/StringBuilder.toString:()Ljava/lang/String;
     124: invokestatic  #28                 // Method org/apache/cxf/transport/servlet/BaseUrlHelper.setAddress:(Lorg/apache/cxf/transport/AbstractDestination;Ljava/lang/String;)V
     127: return
  private void init();
       4: ifnonnul
...[21271 characters omitted]...
    37: invokevirtual #38                 // Method java/lang/String.length:()I
      41: if_icmple     70
      46: ldc           #39                 // String /
      48: invokevirtual #40                 // Method java/lang/String.endsWith:(Ljava/lang/String;)Z
      51: ifeq          70
      59: invokevirtual #38                 // Method java/lang/String.length:()I
      64: invokevirtual #41                 // Method java/lang/String.substring:(II)Ljava/lang/String;
      67: goto          72
      77: invokevirtual #20                 // Method java/lang/String.equals:(Ljava/lang/Object;)Z
      80: ifne          128
      83: ldc           #39                 // String /
      87: invokevirtual #20                 // Method java/lang/String.equals:(Ljava/lang/Object;)Z
      90: ifne          128
      94: invokevirtual #38                 // Method java/lang/String.length:()I
      99: invokevirtual #38                 // Method java/lang/String.length:()I
     102: if_icmple     151
     108: invokevirtual #42                 // Method java/lang/String.startsWith:(Ljava/lang/String;)Z
     111: ifeq          151
     117: invokevirtual #38                 // Method java/lang/String.length:()I
     120: invokevirtual #43                 // Method java/lang/String.charAt:(I)C
     125: if_icmpne     151
     130: invokevirtual #38                 // Method java/lang/String.length:()I
     134: if_icmple     151
     140: invokevirtual #44                 // Method getDestinationForPath:(Ljava/lang/String;)Lorg/apache/cxf/transport/http/AbstractHTTPDestination;
     147: invokevirtual #38                 // Method java/lang/String.length:()I
     151: goto          13
     156: areturn
  public java.util.Collection<org.apache.cxf.transport.http.AbstractHTTPDestination> getDestinations();
       4: invokeinterface #45,  1           // InterfaceMethod java/util/concurrent/ConcurrentMap.values:()Ljava/util/Collection;
       9: invokestatic  #46                 // Method java/util/Collections.unmodifiableCollection:(Ljava/util/Collection;)Ljava/util/Collection;
      12: areturn
  public org.apache.cxf.transport.AbstractDestination[] getSortedDestinations();
       5: invokevirtual #48                 // Method getDestinations:()Ljava/util/Collection;
       8: invokespecial #49                 // Method java/util/LinkedList."<init>":(Ljava/util/Collection;)V
      18: invokespecial #51                 // Method org/apache/cxf/transport/http/DestinationRegistryImpl$1."<init>":(Lorg/apache/cxf/transport/http/DestinationRegistryImpl;)V
      21: invokestatic  #52                 // Method java/util/Collections.sort:(Ljava/util/List;Ljava/util/Comparator;)V
      26: invokeinterface #53,  1           // InterfaceMethod java/util/List.size:()I
      34: invokeinterface #55,  2           // InterfaceMethod java/util/List.toArray:([Ljava/lang/Object;)[Ljava/lang/Object;
      42: areturn
  public java.util.Set<java.lang.String> getDestinationsPaths();
       4: invokeinterface #57,  1           // InterfaceMethod java/util/concurrent/ConcurrentMap.keySet:()Ljava/util/Set;
       9: invokestatic  #58                 // Method java/util/Collections.unmodifiableSet:(Ljava/util/Set;)Ljava/util/Set;
      12: areturn
  public java.lang.String getTrimmedPath(java.lang.String);
       1: ifnonnull     7
       4: ldc           #39                 // String /
       6: areturn
       7: ldc           #59                 // String http://localhost/
      10: ldc           #60                 // String https://localhost/
      14: ldc           #59                 // String http://localhost/
      16: invokevirtual #42                 // Method java/lang/String.startsWith:(Ljava/lang/String;)Z
      19: ifeq          35
      23: ldc           #59                 // String http://localhost/
      25: invokevirtual #38                 // Method java/lang/String.length:()I
      28: invokevirtual #61                 // Method java/lang/String.substring:(I)Ljava/lang/String;
      32: goto          54
      36: ldc           #60                 // String https://localhost/
      38: invokevirtual #42                 // Method java/lang/String.startsWith:(Ljava/lang/String;)Z
      41: ifeq          54
      45: ldc           #60                 // String https://localhost/
      47: invokevirtual #38                 // Method java/lang/String.length:()I
      50: invokevirtual #61                 // Method java/lang/String.substring:(I)Ljava/lang/String;
      55: ldc           #62                 // String ://
      57: invokevirtual #63                 // Method java/lang/String.contains:(Ljava/lang/CharSequence;)Z
      60: ifne          92
      64: ldc           #39                 // String /
      66: invokevirtual #42                 // Method java/lang/String.startsWith:(Ljava/lang/String;)Z
      69: ifne          92
      76: invokespecial #13                 // Method java/lang/StringBuilder."<init>":()V
      79: ldc           #39                 // String /
      81: invokevirtual #15                 // Method java/lang/StringBuilder.append:(Ljava/lang/String;)Ljava/lang/StringBuilder;
      85: invokevirtual #15                 // Method java/lang/StringBuilder.append:(Ljava/lang/String;)Ljava/lang/StringBuilder;
      88: invokevirtual #16                 // Method java/lang/StringBuilder.toString:()Ljava/lang/String;
      93: areturn
  public void onServletConfigAvailable(javax.servlet.ServletConfig) throws javax.servlet.ServletException;
       1: invokevirtual #48                 // Method getDestinations:()Ljava/util/Collection;
       4: invokeinterface #64,  1           // InterfaceMethod java/util/Collection.iterator:()Ljava/util/Iterator;
      11: invokeinterface #35,  1           // InterfaceMethod java/util/Iterator.hasNext:()Z
      16: ifeq          49
      20: invokeinterface #36,  1           // InterfaceMethod java/util/Iterator.next:()Ljava/lang/Object;
      33: ifeq          46
      41: invokeinterface #66,  2           // InterfaceMethod org/apache/cxf/transport/servlet/ServletConfigAware.onServletConfigAvailable:(Ljavax/servlet/ServletConfig;)V
      46: goto          10
      49: return
=== servlet.BaseUrlHelper
  private org.apache.cxf.transport.servlet.BaseUrlHelper();
       1: invokespecial #1                  // Method java/lang/Object."<init>":()V
       4: return
  public static java.lang.String getBaseURL(javax.servlet.http.HttpServletRequest);
       1: invokeinterface #2,  1            // InterfaceMethod javax/servlet/http/HttpServletRequest.getRequestURL:()Ljava/lang/StringBuffer;
       6: invokevirtual #3                  // Method java/lang/StringBuffer.toString:()Ljava/lang/String;
      11: invokeinterface #4,  1            // InterfaceMethod javax/servlet/http/HttpServletRequest.getPathInfo:()Ljava/lang/String;
      17: ldc           #5                  // String /
      20: invokevirtual #6                  // Method java/lang/String.equals:(Ljava/lang/Object;)Z
      23: ifeq          35
      27: ldc           #7                  // String ;
      29: invokevirtual #8                  // Method java/lang/String.contains:(Ljava/lang/CharSequence;)Z
      32: ifeq          117
      39: invokespecial #10                 // Method java/lang/StringBuilder."<init>":()V
      44: invokestatic  #11                 // Method java/net/URI.create:(Ljava/lang/String;)Ljava/net/URI;
      52: invokevirtual #12                 // Method java/net/URI.getScheme:()Ljava/lang/String;
      55: invokevirtual #13                 // Method java/lang/StringBuilder.append:(Ljava/lang/String;)Ljava/lang/StringBuilder;
      58: ldc           #14                 // String ://
      60: invokevirtual #13                 // Method java/lang/StringBuilder.append:(Ljava/lang/String;)Ljava/lang/StringBuilder;
      65: invokevirtual #15                 // Method java/net/URI.getRawAuthority:()Ljava/lang/String;
      68: invokevirtual #13                 // Method java/lang/StringBuilder.append:(Ljava/lang/String;)Ljava/lang/StringBuilder;
      73: invokeinterface #16,  1           // InterfaceMethod javax/servlet/http/HttpServletRequest.getContextPath:()Ljava/lang/String;
      82: ifnull        92
      88: invokevirtual #13                 // Method java/lang/StringBuilder.append:(Ljava/lang/String;)Ljava/lang/StringBuilder;
      93: invokeinterface #17,  1           // InterfaceMethod javax/servlet/http/HttpServletRequest.getServletPath:()Ljava/lang/String;
     102: ifnull        112
     108: invokevirtual #13                 // Method java/lang/StringBuilder.append:(Ljava/lang/String;)Ljava/lang/StringBuilder;
     113: invokevirtual #18                 // Method java/lang/StringBuilder.toString:()Ljava/lang/String;
     118: areturn
  public static void setAddress(org.apache.cxf.transport.AbstractDestination, java.lang.String);
       1: invokevirtual #19                 // Method org/apache/cxf/transport/AbstractDestination.getEndpointInfo:()Lorg/apache/cxf/service/model/EndpointInfo;
       5: invokevirtual #20                 // Method org/apache/cxf/service/model/EndpointInfo.setAddress:(Ljava/lang/String;)V
       9: invokevirtual #19                 // Method org/apache/cxf/transport/AbstractDestination.getEndpointInfo:()Lorg/apache/cxf/service/model/EndpointInfo;
      15: invokevirtual #22                 // Method org/apache/cxf/service/model/EndpointInfo.getExtensor:(Ljava/lang/Class;)Ljava/lang/Object;
      18: ifnull        38
      22: invokevirtual #19                 // Method org/apache/cxf/transport/AbstractDestination.getEndpointInfo:()Lorg/apache/cxf/service/model/EndpointInfo;
      28: invokevirtual #22                 // Method org/apache/cxf/service/model/EndpointInfo.getExtensor:(Ljava/lang/Class;)Ljava/lang/Object;
      35: invokevirtual #23                 // Method org/apache/cxf/wsdl/http/AddressType.setLocation:(Ljava/lang/String;)V
      38: return

~~~

**Result 5**

~~~
exit code 0, 0.3s
import java.util.concurrent.ConcurrentHashMap;

import static org.apache.dubbo.common.constants.CommonConstants.DEFAULT_TIMEOUT;
import static org.apache.dubbo.common.constants.CommonConstants.TIMEOUT_KEY;
import static org.apache.dubbo.remoting.Constants.CLIENT_KEY;
import static org.apache.dubbo.remoting.Constants.DEFAULT_EXCHANGER;
import static org.apache.dubbo.rpc.Constants.GENERIC_KEY;
import static org.apache.dubbo.rpc.protocol.hessian.Constants.DEFAULT_HESSIAN2_REQUEST;
import static org.apache.dubbo.rpc.protocol.hessian.Constants.DEFAULT_HESSIAN_OVERLOAD_METHOD;
import static org.apache.dubbo.rpc.protocol.hessian.Constants.DEFAULT_HTTP_CLIENT;
import static org.apache.dubbo.rpc.protocol.hessian.Constants.HESSIAN2_REQUEST_KEY;
import static org.apache.dubbo.rpc.protocol.hessian.Constants.HESSIAN_OVERLOAD_METHOD_KEY;

/**
 * http rpc support.
 */
public class HessianProtocol extends AbstractProxyProtocol {

    private final Map<String, HessianSkeleton> skeletonMap = new ConcurrentHashMap<String, HessianSkeleton>();

    private HttpBinder httpBinder;

    public HessianProtocol() {
        super(HessianException.class);
    }

    public void setHttpBinder(HttpBinder httpBinder) {
        this.httpBinder = httpBinder;
    }

    @Override
    public int getDefaultPort() {
        return 80;
    }

    @Override
    protected <T> Runnable doExport(T impl, Class<T> type, URL url) throws RpcException {
        String addr = getAddr(url);
        ProtocolServer protocolServer = serverMap.get(addr);
        if (protocolServer == null) {
            RemotingServer remotingServer = httpBinder.bind(url, new HessianHandler());
            serverMap.put(addr, new ProxyProtocolServer(remotingServer));
        }
        final String path = url.getAbsolutePath();
        final HessianSkeleton skeleton = new HessianSkeleton(impl, type);
        skeletonMap.put(path, skeleton);

        final String genericPath = path + "/" + GENERIC_KEY;
        skeletonMap.put(genericPath, new HessianSkeleton(impl, GenericService.class));

        return new Runnable() {
            @Override
            public void run() {
                skeletonMap.remove(path);
                skeletonMap.remove(genericPath);
            }
        };
    }

    @Override
    @SuppressWarnings("unchecked")
    protected <T> T doRefer(Class<T> serviceType, URL url) throws RpcException {
        String generic = url.getParameter(GENERIC_KEY);
        boolean isGeneric = ProtocolUtils.isGeneric(generic) || serviceType.equals(GenericService.class);
        if (isGeneric) {
            RpcContext.getContext().setAttachment(GENERIC_KEY, generic);
            url = url.setPath(url.getPath() + "/" + GENERIC_KEY);
        }

        HessianProxyFactory hessianProxyFactory = new HessianProxyFactory();
        boolean isHessian2Request = url.getParameter(HESSIAN2_REQUEST_KEY, DEFAULT_HESSIAN2_REQUEST);
        hessianProxyFactory.setHessian2Request(isHessian2Request);
        boolean isOverloadEnabled = url.getParameter(HESSIAN_OVERLOAD_METHOD_KEY, DEFAULT_HESSIAN_OVERLOAD_METHOD);
        hessianProxyFactory.setOverloadEnabled(isOverloadEnabled);
        String client = url.getParameter(CLIENT_KEY, DEFAULT_HTTP_CLIENT);
        if ("httpclient".equals(client)) {
            HessianConnectionFactory factory = new HttpClientConnectionFactory();
            factory.setHessianProxyFactory(hessianProxyFactory);
            hessianProxyFactory.setConnectionFactory(factory);
        } else if (client != null && client.length() > 0 && !DEFAULT_HTTP_CLIENT.equals(client)) {
            throw new IllegalStateException("Unsupported http protocol client=\"" + client + "\"!");
        } else {
            HessianConnectionFactory factory = new DubboHessianURLConnectionFactory();
            factory.setHessianProxyFactory(hessianProxyFactory);
            hessianProxyFactory.setConnectionFactory(factory);
        }
        int timeout = url.getParameter(TIMEOUT_KEY, DEFAULT_TIMEOUT);
        hessianProxyFactory.setConnectTimeout(timeout);
        hessianProxyFactory.setReadTimeout(timeout);
        return (T) hessianProxyFactory.create(serviceType, url.setProtocol("http").toJavaURL(), Thread.currentThread().getContextClassLoader());
    }

    @Override
    protected int getErrorCode(Throwable e) {
        if (e instanceof HessianConnectionException) {
            if (e.getCause() != null) {
                Class<?> cls = e.getCause().getClass();
                if (SocketTimeoutException.class.equals(cls)) {
                    return RpcException.TIMEOUT_EXCEPTION;
                }
            }
            return RpcException.NETWORK_EXCEPTION;
        } else if (e instanceof HessianMethodSerializationException) {
            return RpcException.SERIALIZATION_EXCEPTION;
        }
        return super.getErrorCode(e);
    }

    @Override
    public void destroy() {
        super.destroy();
        for (String key : new ArrayList<String>(serverMap.keySet())) {
            ProtocolServer protocolServer = serverMap.remove(key);
            if (protocolServer != null) {
                try {
                    if (logger.isInfoEnabled()) {
                        logger.info("Close hessian server " + protocolServer.getUrl());
                    }
                    protocolServer.close();
                } catch (Throwable t) {
                    logger.warn(t.getMessage(), t);
                }
            }
        }
    }

    private class HessianHandler implements HttpHandler {

        @Override
        public void handle(HttpServletRequest request, HttpServletResponse response)
                throws IOException, ServletException {
            String uri = request.getRequestURI();
            HessianSkeleton skeleton = skeletonMap.get(uri);
            if (!"POST".equalsIgnoreCase(request.getMethod())) {
                response.setStatus(500);
            } else {
                RpcContext.getContext().setRemoteAddress(request.getRemoteAddr(), request.getRemotePort());

                Enumeration<String> enumeration = request.getHeaderNames();
                while (enumeration.hasMoreElements()) {
                    String key = enumeration.nextElement();
                    if (key.startsWith(DEFAULT_EXCHANGER)) {
                        RpcContext.getContext().setAttachment(key.substring(DEFAULT_EXCHANGER.length()),
                                request.getHeader(key));
                    }
                }

                try {
                    skeleton.invoke(request.getInputStream(), response.getOutputStream());
                } catch (Throwable e) {
                    throw new ServletException(e);
                }
            }
        }

    }

}
dubbo-rpc/dubbo-rpc-api/src/main/java/org/apache/dubbo/rpc/filter/AccessLogFilter.java:202:                File archive = new File(file.getAbsolutePath() + "." + last);
dubbo-rpc/dubbo-rpc-webservice/src/main/java/org/apache/dubbo/rpc/protocol/webservice/WebServiceProtocol.java:108:        serverFactoryBean.setAddress(url.getAbsolutePath());
dubbo-rpc/dubbo-rpc-xml/src/main/java/org/apache/dubbo/xml/rpc/protocol/xmlrpc/XmlRpcProtocol.java:51:    private final Map<String, XmlRpcServletServer> skeletonMap = new ConcurrentHashMap<>();
dubbo-rpc/dubbo-rpc-xml/src/main/java/org/apache/dubbo/xml/rpc/protocol/xmlrpc/XmlRpcProtocol.java:79:            String uri = request.getRequestURI();
dubbo-rpc/dubbo-rpc-xml/src/main/java/org/apache/dubbo/xml/rpc/protocol/xmlrpc/XmlRpcProtocol.java:80:            XmlRpcServletServer xmlrpc = skeletonMap.get(uri);
dubbo-rpc/dubbo-rpc-xml/src/main/java/org/apache/dubbo/xml/rpc/protocol/xmlrpc/XmlRpcProtocol.java:112:        final String path = httpUrl.getAbsolutePath();
dubbo-rpc/dubbo-rpc-xml/src/main/java/org/apache/dubbo/xml/rpc/protocol/xmlrpc/XmlRpcProtocol.java:142:        skeletonMap.put(path, xmlRpcServer);
dubbo-rpc/dubbo-rpc-xml/src/main/java/org/apache/dubbo/xml/rpc/protocol/xmlrpc/XmlRpcProtocol.java:146:                skeletonMap.remove(path);
dubbo-rpc/dubbo-rpc-hessian/src/main/java/org/apache/dubbo/rpc/protocol/hessian/HessianProtocol.java:63:    private final Map<String, HessianSkeleton> skeletonMap = new ConcurrentHashMap<String, HessianSkeleton>();
dubbo-rpc/dubbo-rpc-hessian/src/main/java/org/apache/dubbo/rpc/protocol/hessian/HessianProtocol.java:88:        final String path = url.getAbsolutePath();
dubbo-rpc/dubbo-rpc-hessian/src/main/java/org/apache/dubbo/rpc/protocol/hessian/HessianProtocol.java:90:        skeletonMap.put(path, skeleton);
dubbo-rpc/dubbo-rpc-hessian/src/main/java/org/apache/dubbo/rpc/protocol/hessian/HessianProtocol.java:93:        skeletonMap.put(genericPath, new HessianSkeleton(impl, GenericService.class));
dubbo-rpc/dubbo-rpc-hessian/src/main/java/org/apache/dubbo/rpc/protocol/hessian/HessianProtocol.java:98:                skeletonMap.remove(path);
dubbo-rpc/dubbo-rpc-hessian/src/main/java/org/apache/dubbo/rpc/protocol/hessian/HessianProtocol.java:99:                skeletonMap.remove(genericPath);
dubbo-rpc/dubbo-rpc-hessian/src/main/java/org/apache/dubbo/rpc/protocol/hessian/HessianProtocol.java:176:            String uri = request.getRequestURI();
dubbo-rpc/dubbo-rpc-hessian/src/main/java/org/apache/dubbo/rpc/protocol/hessian/HessianProtocol.java:177:            HessianSkeleton skeleton = skeletonMap.get(uri);
dubbo-rpc/dubbo-rpc-http/src/main/java/org/apache/dubbo/rpc/protocol/http/HttpProtocol.java:53:    private final Map<String, JsonRpcServer> skeletonMap = new ConcurrentHashMap<>();
dubbo-rpc/dubbo-rpc-http/src/main/java/org/apache/dubbo/rpc/protocol/http/HttpProtocol.java:81:            String uri = request.getRequestURI();
dubbo-rpc/dubbo-rpc-http/src/main/java/org/apache/dubbo/rpc/protocol/http/HttpProtocol.java:82:            JsonRpcServer skeleton = skeletonMap.get(uri);
dubbo-rpc/dubbo-rpc-http/src/main/java/org/apache/dubbo/rpc/protocol/http/HttpProtocol.java:113:        final String path = url.getAbsolutePath();
dubbo-rpc/dubbo-rpc-http/src/main/java/org/apache/dubbo/rpc/protocol/http/HttpProtocol.java:117:        skeletonMap.put(path, skeleton);
dubbo-rpc/dubbo-rpc-http/src/main/java/org/apache/dubbo/rpc/protocol/http/HttpProtocol.java:118:        skeletonMap.put(genericPath, genericServer);
dubbo-rpc/dubbo-rpc-http/src/main/java/org/apache/dubbo/rpc/protocol/http/HttpProtocol.java:120:            skeletonMap.remove(path);
dubbo-rpc/dubbo-rpc-http/src/main/java/org/apache/dubbo/rpc/protocol/http/HttpProtocol.java:121:            skeletonMap.remove(genericPath);
package org.apache.dubbo.remoting.http.tomcat;

import org.apache.dubbo.common.URL;
import org.apache.dubbo.common.logger.Logger;
import org.apache.dubbo.common.logger.LoggerFactory;
import org.apache.dubbo.remoting.http.HttpHandler;
import org.apache.dubbo.remoting.http.servlet.DispatcherServlet;
import org.apache.dubbo.remoting.http.servlet.ServletManager;
import org.apache.dubbo.remoting.http.support.AbstractHttpServer;

import org.apache.catalina.Context;
import org.apache.catalina.LifecycleException;
import org.apache.catalina.connector.Connector;
import org.apache.catalina.startup.Tomcat;

import java.io.File;

import static org.apache.dubbo.common.constants.CommonConstants.DEFAULT_THREADS;
import static org.apache.dubbo.common.constants.CommonConstants.THREADS_KEY;
import static org.apache.dubbo.remoting.Constants.ACCEPTS_KEY;

public class TomcatHttpServer extends AbstractHttpServer {

    private static final Logger logger = LoggerFactory.getLogger(TomcatHttpServer.class);

    private final Tomcat tomcat;

    private final URL url;

    public TomcatHttpServer(URL url, final HttpHandler handler) {
        super(url, handler);

        this.url = url;
        DispatcherServlet.addHttpHandler(url.getPort(), handler);
        String baseDir = new File(System.getProperty("java.io.tmpdir")).getAbsolutePath();
        tomcat = new Tomcat();

        Connector connector = tomcat.getConnector();
        connector.setPort(url.getPort());
        connector.setProperty("maxThreads", String.valueOf(url.getParameter(THREADS_KEY, DEFAULT_THREADS)));
        connector.setProperty("maxConnections", String.valueOf(url.getParameter(ACCEPTS_KEY, -1)));
        connector.setProperty("URIEncoding", "UTF-8");
        connector.setProperty("connectionTimeout", "60000");
        connector.setProperty("maxKeepAliveRequests", "-1");

        tomcat.setBaseDir(baseDir);
        tomcat.setPort(url.getPort());

        Context context = tomcat.addContext("/", baseDir);
        Tomcat.addServlet(context, "dispatcher", new DispatcherServlet());
        // Issue : https://github.com/apache/dubbo/issues/6418
        // addServletMapping method will be removed since Tomcat 9
        // context.addServletMapping("/*", "dispatcher");
        context.addServletMappingDecoded("/*", "dispatcher");
        ServletManager.getInstance().addServletContext(url.getPort(), context.getServletContext());

        // tell tomcat to fail on startup failures.
        System.setProperty("org.apache.catalina.startup.EXIT_ON_INIT_FAILURE", "true");

        try {
            tomcat.start();
        } catch (LifecycleException e) {
            throw new IllegalStateException("Failed to start tomcat server at " + url.getAddress(), e);
        }
    }

    @Override
    public void close() {
        super.close();

        ServletManager.getInstance().removeServletContext(url.getPort());

        try {
            tomcat.stop();
        } catch (Exception e) {
            logger.warn(e.getMessage(), e);
        }
    }
}
dubbo-rpc/dubbo-rpc-rest/src/test/java/org/apache/dubbo/rpc/protocol/rest/integration/swagger/DubboSwaggerApiListingResourceTest.java:24:import javax.servlet.ServletConfig;
dubbo-rpc/dubbo-rpc-rest/src/test/java/org/apache/dubbo/rpc/protocol/rest/integration/swagger/DubboSwaggerApiListingResourceTest.java:25:import javax.servlet.ServletContext;
dubbo-rpc/dubbo-rpc-rest/src/test/java/org/apache/dubbo/rpc/protocol/rest/integration/swagger/DubboSwaggerApiListingResourceTest.java:38:    private ServletConfig sc;
dubbo-rpc/dubbo-rpc-rest/src/test/java/org/apache/dubbo/rpc/protocol/rest/integration/swagger/DubboSwaggerApiListingResourceTest.java:46:        sc = mock(ServletConfig.class);
dubbo-rpc/dubbo-rpc-rest/src/test/java/org/apache/dubbo/rpc/protocol/rest/integration/swagger/DubboSwaggerApiListingResourceTest.java:50:        when(sc.getServletContext()).thenReturn(mock(ServletContext.class));
dubbo-rpc/dubbo-rpc-rest/src/test/java/org/apache/dubbo/rpc/protocol/rest/RestProtocolTest.java:144:    public void testServletWithoutWebConfig() {
dubbo-rpc/dubbo-rpc-rest/src/test/java/org/apache/dubbo/rpc/protocol/rest/RestProtocolTest.java:150:            URL servletUrl = exportUrl.addParameter(SERVER_KEY, "servlet");
dubbo-rpc/dubbo-rpc-rest/src/test/java/org/apache/dubbo/rpc/protocol/rest/RestProtocolTest.java:152:            protocol.export(proxy.getInvoker(server, DemoService.class, servletUrl));

~~~

#### 6. bash

~~~
J=$(find ~/.m2 -name "cxf-rt-transports-http-3*.jar"|head -1); C="javap -p -c -cp $J org.apache.cxf.transport"; $C.servlet.ServletController | sed -n '/ boolean invoke(/,/Exception table/p' | grep -E "Method|String|if|goto|return" | cut -c1-190 | head -150; echo =====; $C.http.DestinationRegistryImpl | sed -n '/ addDestination(/,/checkRestfulRequest(/p'| grep -E "^  [a-z]|Method|String |if|goto|return"|cut -c1-190
~~~

#### 7. bash

~~~
J=$(find ~/.m2 -name "cxf-rt-transports-http-3*.jar"|head -1); javap -p -c -cp $J org.apache.cxf.transport.http.AbstractHTTPDestination | grep -nE "^  [a-z]|getPathInfo|getContextPath|getServletPath|getRequestUR|BASE_PATH|String org.apache.cxf" | grep -B1 -E "getPathInfo|getContextPath|getServletPath|getRequestUR|String org"; grep -n "contextpath\|getContextPath" -ri dubbo-config/dubbo-config-api/src/main/java dubbo-common/src/main/java/org/apache/dubbo/config; grep -n "getAbsolutePath" -A10 dubbo-common/src/main/java/org/apache/dubbo/common/URL.java; grep -n "getAddr" -A10 dubbo-rpc/dubbo-rpc-api/src/main/java/org/apache/dubbo/rpc/protocol/AbstractProxyProtocol.java; java -version 2>&1; mvn -v
~~~

#### 8. bash

~~~
{
 "command": "(time mvn -o -q -pl dubbo-rpc/dubbo-rpc-webservice test -Dtest=WebserviceProtocolTest) 2>&1 | tail -40",
 "timeout_s": 900
}
~~~

**Result 6**

~~~
exit code 0, 4.3s
       1: invokeinterface #48,  1           // InterfaceMethod javax/servlet/http/HttpServletRequest.getPathInfo:()Ljava/lang/String;
       6: ifnonnull     14
       9: ldc           #49                 // String
      11: goto          20
      15: invokeinterface #48,  1           // InterfaceMethod javax/servlet/http/HttpServletRequest.getPathInfo:()Ljava/lang/String;
      29: invokeinterface #50,  3           // InterfaceMethod org/apache/cxf/transport/http/DestinationRegistry.getDestinationForPath:(Ljava/lang/String;Z)Lorg/apache/cxf/transport/http/Abs
      38: ifnonnull     218
      45: ifne          145
      49: invokeinterface #51,  1           // InterfaceMethod javax/servlet/http/HttpServletRequest.getRequestURI:()Ljava/lang/String;
      55: getfield      #4                  // Field serviceListRelativePath:Ljava/lang/String;
      58: invokevirtual #52                 // Method java/lang/String.endsWith:(Ljava/lang/String;)Z
      61: ifne          116
      65: invokeinterface #51,  1           // InterfaceMethod javax/servlet/http/HttpServletRequest.getRequestURI:()Ljava/lang/String;
      70: new           #24                 // class java/lang/StringBuilder
      74: invokespecial #25                 // Method java/lang/StringBuilder."<init>":()V
      78: getfield      #4                  // Field serviceListRelativePath:Ljava/lang/String;
      81: invokevirtual #26                 // Method java/lang/StringBuilder.append:(Ljava/lang/String;)Ljava/lang/StringBuilder;
      84: ldc           #20                 // String /
      86: invokevirtual #26                 // Method java/lang/StringBuilder.append:(Ljava/lang/String;)Ljava/lang/StringBuilder;
      89: invokevirtual #27                 // Method java/lang/StringBuilder.toString:()Ljava/lang/String;
      92: invokevirtual #52                 // Method java/lang/String.endsWith:(Ljava/lang/String;)Z
      95: ifne          116
     100: invokestatic  #31                 // Method org/apache/cxf/common/util/StringUtils.isEmpty:(Ljava/lang/String;)Z
     103: ifne          116
     106: ldc           #20                 // String /
     110: invokevirtual #53                 // Method java/lang/String.equals:(Ljava/lang/Object;)Z
     113: ifeq          145
     120: ifeq          128
     125: invokespecial #54                 // Method setAuthServiceListPageAttribute:(Ljavax/servlet/http/HttpServletRequest;)V
     130: invokevirtual #55                 // Method setBaseURLAttribute:(Ljavax/servlet/http/HttpServletRequest;)V
     139: invokevirtual #56                 // Method javax/servlet/http/HttpServlet.service:(Ljavax/servlet/ServletRequest;Ljavax/servlet/ServletResponse;)V
     142: goto          218
     151: invokeinterface #57,  2           // InterfaceMethod org/apache/cxf/transport/http/DestinationRegistry.checkRestfulRequest:(Ljava/lang/String;)Lorg/apache/cxf/transport/http/Abstra
     160: ifnull        171
     165: invokevirtual #58                 // Method org/apache/cxf/transport/http/AbstractHTTPDestination.getMessageObserver:()Lorg/apache/cxf/transport/MessageObserver;
     168: ifnonnull     218
     172: ifeq          216
     178: new           #24                 // class java/lang/StringBuilder
     182: invokespecial #25                 // Method java/lang/StringBuilder."<init>":()V
     185: ldc           #60                 // String Can\'t find the request for
     187: invokevirtual #26                 // Method java/lang/StringBuilder.append:(Ljava/lang/String;)Ljava/lang/StringBuilder;
     191: invokeinterface #61,  1           // InterfaceMethod javax/servlet/http/HttpServletRequest.getRequestURL:()Ljava/lang/StringBuffer;
     196: invokevirtual #62                 // Method java/lang/StringBuilder.append:(Ljava/lang/Object;)Ljava/lang/StringBuilder;
     199: ldc           #63                 // String \'s Observer
     201: invokevirtual #26                 // Method java/lang/StringBuilder.append:(Ljava/lang/String;)Ljava/lang/StringBuilder;
     204: invokevirtual #27                 // Method java/lang/StringBuilder.toString:()Ljava/lang/String;
     207: invokevirtual #64                 // Method java/util/logging/Logger.warning:(Ljava/lang/String;)V
     213: invokevirtual #65                 // Method generateNotFound:(Ljavax/servlet/http/HttpServletRequest;Ljavax/servlet/http/HttpServletResponse;)V
     217: ireturn
     220: ifnull        358
     225: invokevirtual #58                 // Method org/apache/cxf/transport/http/AbstractHTTPDestination.getMessageObserver:()Lorg/apache/cxf/transport/MessageObserver;
     228: ifnull        358
     233: invokevirtual #66                 // Method org/apache/cxf/transport/http/AbstractHTTPDestination.getBus:()Lorg/apache/cxf/Bus;
     243: ifnull        315
     251: invokeinterface #68,  2           // InterfaceMethod org/apache/cxf/Bus.getExtension:(Ljava/lang/Class;)Ljava/lang/Object;
     263: ifnonnull     303
     271: invokeinterface #68,  2           // InterfaceMethod org/apache/cxf/Bus.getExtension:(Ljava/lang/Class;)Ljava/lang/Object;
     283: ifnull        303
     288: ldc           #49                 // String
     293: invokeinterface #70,  3           // InterfaceMethod org/apache/cxf/resource/ResourceManager.resolveResource:(Ljava/lang/String;Ljava/lang/Class;)Ljava/lang/Object;
     305: ifnull        315
     310: invokestatic  #71                 // Method org/apache/cxf/common/classloader/ClassLoaderUtils.setThreadContextClassloader:(Ljava/lang/ClassLoader;)Lorg/apache/cxf/common/classload
     319: invokevirtual #72                 // Method updateDestination:(Ljavax/servlet/http/HttpServletRequest;Lorg/apache/cxf/transport/http/AbstractHTTPDestination;)V
     327: invokevirtual #73                 // Method invokeDestination:(Ljavax/servlet/http/HttpServletRequest;Ljavax/servlet/http/HttpServletResponse;Lorg/apache/cxf/transport/http/Abstrac
     332: ifnull        358
     337: invokevirtual #74                 // Method org/apache/cxf/common/classloader/ClassLoaderUtils$ClassLoaderHolder.reset:()V
     340: goto          358
     347: ifnull        355
     352: invokevirtual #74                 // Method org/apache/cxf/common/classloader/ClassLoaderUtils$ClassLoaderHolder.reset:()V
     358: goto          373
     369: invokespecial #76                 // Method javax/servlet/ServletException."<init>":(Ljava/lang/Throwable;)V
     374: ireturn
=====
  public synchronized void addDestination(org.apache.cxf.transport.http.AbstractHTTPDestination);
       2: invokevirtual #6                  // Method org/apache/cxf/transport/http/AbstractHTTPDestination.getEndpointInfo:()Lorg/apache/cxf/service/model/EndpointInfo;
       5: invokevirtual #7                  // Method org/apache/cxf/service/model/EndpointInfo.getAddress:()Ljava/lang/String;
       8: invokevirtual #8                  // Method getTrimmedPath:(Ljava/lang/String;)Ljava/lang/String;
      18: invokeinterface #9,  3            // InterfaceMethod java/util/concurrent/ConcurrentMap.putIfAbsent:(Ljava/lang/Object;Ljava/lang/Object;)Ljava/lang/Object;
      28: ifnull        63
      33: if_acmpeq     63
      44: invokespecial #13                 // Method java/lang/StringBuilder."<init>":()V
      47: ldc           #14                 // String Already a destination on
      49: invokevirtual #15                 // Method java/lang/StringBuilder.append:(Ljava/lang/String;)Ljava/lang/StringBuilder;
      53: invokevirtual #15                 // Method java/lang/StringBuilder.append:(Ljava/lang/String;)Ljava/lang/StringBuilder;
      56: invokevirtual #16                 // Method java/lang/StringBuilder.toString:()Ljava/lang/String;
      59: invokespecial #17                 // Method java/lang/RuntimeException."<init>":(Ljava/lang/String;)V
      64: ldc           #18                 // String UTF-8
      66: invokestatic  #19                 // Method java/net/URLDecoder.decode:(Ljava/lang/String;Ljava/lang/String;)Ljava/lang/String;
      74: invokevirtual #20                 // Method java/lang/String.equals:(Ljava/lang/Object;)Z
      77: ifne          93
      87: invokeinterface #21,  3           // InterfaceMethod java/util/Map.put:(Ljava/lang/Object;Ljava/lang/Object;)Ljava/lang/Object;
      93: goto          110
     102: ldc           #23                 // String Unsupported Encoding
     106: invokespecial #24                 // Method java/lang/RuntimeException."<init>":(Ljava/lang/String;Ljava/lang/Throwable;)V
     110: return
  public synchronized void removeDestination(java.lang.String);
       5: invokeinterface #25,  2           // InterfaceMethod java/util/concurrent/ConcurrentMap.remove:(Ljava/lang/Object;)Ljava/lang/Object;
      12: ldc           #18                 // String UTF-8
      14: invokestatic  #19                 // Method java/net/URLDecoder.decode:(Ljava/lang/String;Ljava/lang/String;)Ljava/lang/String;
      20: invokevirtual #20                 // Method java/lang/String.equals:(Ljava/lang/Object;)Z
      23: ifne          37
      31: invokeinterface #26,  2           // InterfaceMethod java/util/Map.remove:(Ljava/lang/Object;)Ljava/lang/Object;
      37: goto          52
      45: ldc           #23                 // String Unsupported Encoding
      48: invokespecial #24                 // Method java/lang/RuntimeException."<init>":(Ljava/lang/String;Ljava/lang/Throwable;)V
      52: return
  public org.apache.cxf.transport.http.AbstractHTTPDestination getDestinationForPath(java.lang.String);
       3: invokevirtual #27                 // Method getDestinationForPath:(Ljava/lang/String;Z)Lorg/apache/cxf/transport/http/AbstractHTTPDestination;
       6: areturn
  public org.apache.cxf.transport.http.AbstractHTTPDestination getDestinationForPath(java.lang.String, boolean);
       2: invokevirtual #8                  // Method getTrimmedPath:(Ljava/lang/String;)Ljava/lang/String;
      11: invokeinterface #28,  2           // InterfaceMethod java/util/concurrent/ConcurrentMap.get:(Ljava/lang/Object;)Ljava/lang/Object;
      23: ifnonnull     41
      31: invokeinterface #29,  2           // InterfaceMethod java/util/Map.get:(Ljava/lang/Object;)Ljava/lang/Object;
      43: areturn
  public org.apache.cxf.transport.http.AbstractHTTPDestination checkRestfulRequest(java.lang.String);

~~~

**Result 7**

~~~
exit code 0, 5.5s
424:  protected void setupMessage(org.apache.cxf.message.Message, javax.servlet.ServletConfig, javax.servlet.ServletContext, javax.servlet.http.HttpServletRequest, javax.servlet.http.HttpServletResponse) throws java.io.IOException;
478:     116: ldc           #103                // String org.apache.cxf.request.method
484:     133: invokeinterface #105,  1          // InterfaceMethod javax/servlet/http/HttpServletRequest.getRequestURI:()Ljava/lang/String;
487:     141: ldc           #106                // String org.apache.cxf.request.uri
492:     153: invokeinterface #107,  1          // InterfaceMethod javax/servlet/http/HttpServletRequest.getRequestURL:()Ljava/lang/StringBuffer;
496:     164: ldc           #109                // String org.apache.cxf.request.url
501:     176: invokeinterface #110,  1          // InterfaceMethod javax/servlet/http/HttpServletRequest.getContextPath:()Ljava/lang/String;
508:     194: invokeinterface #112,  1          // InterfaceMethod javax/servlet/http/HttpServletRequest.getServletPath:()Ljava/lang/String;
524:     234: invokeinterface #113,  1          // InterfaceMethod javax/servlet/http/HttpServletRequest.getPathInfo:()Ljava/lang/String;
631:     490: getstatic     #127                // Field org/apache/cxf/message/Message.BASE_PATH:Ljava/lang/String;
643:     519: ldc           #131                // String org.apache.cxf.async.post.response.dispatch
dubbo-config/dubbo-config-api/src/main/java/org/apache/dubbo/config/utils/ConfigValidationUtils.java:96:import static org.apache.dubbo.config.Constants.CONTEXTPATH_KEY;
dubbo-config/dubbo-config-api/src/main/java/org/apache/dubbo/config/utils/ConfigValidationUtils.java:438:            checkPathName("contextpath", config.getContextpath());
dubbo-config/dubbo-config-api/src/main/java/org/apache/dubbo/config/utils/ConfigValidationUtils.java:459:        checkPathName(CONTEXTPATH_KEY, config.getContextpath());
dubbo-config/dubbo-config-api/src/main/java/org/apache/dubbo/config/ServiceConfig.java:318:            String pathKey = URL.buildKey(getContextPath(protocolConfig)
dubbo-config/dubbo-config-api/src/main/java/org/apache/dubbo/config/ServiceConfig.java:445:        URL url = new URL(name, host, port, getContextPath(protocolConfig).map(p -> p + "/" + path).orElse(path), map);
dubbo-config/dubbo-config-api/src/main/java/org/apache/dubbo/config/bootstrap/builders/ProtocolBuilder.java:47:    private String contextpath;
dubbo-config/dubbo-config-api/src/main/java/org/apache/dubbo/config/bootstrap/builders/ProtocolBuilder.java:211:    public ProtocolBuilder contextpath(String contextpath) {
dubbo-config/dubbo-config-api/src/main/java/org/apache/dubbo/config/bootstrap/builders/ProtocolBuilder.java:212:        this.contextpath = contextpath;
dubbo-config/dubbo-config-api/src/main/java/org/apache/dubbo/config/bootstrap/builders/ProtocolBuilder.java:219:     * @see ProtocolBuilder#contextpath(String)
dubbo-config/dubbo-config-api/src/main/java/org/apache/dubbo/config/bootstrap/builders/ProtocolBuilder.java:223:        this.contextpath = path;
dubbo-config/dubbo-config-api/src/main/java/org/apache/dubbo/config/bootstrap/builders/ProtocolBuilder.java:393:        protocolConfig.setContextpath(contextpath);
dubbo-config/dubbo-config-api/src/main/java/org/apache/dubbo/config/bootstrap/builders/ProviderBuilder.java:41:    private String contextpath;
dubbo-config/dubbo-config-api/src/main/java/org/apache/dubbo/config/bootstrap/builders/ProviderBuilder.java:153:    public ProviderBuilder contextPath(String contextPath) {
dubbo-config/dubbo-config-api/src/main/java/org/apache/dubbo/config/bootstrap/builders/ProviderBuilder.java:154:        this.contextpath = contextPath;
dubbo-config/dubbo-config-api/src/main/java/org/apache/dubbo/config/bootstrap/builders/ProviderBuilder.java:264:        provider.setContextpath(contextpath);
dubbo-common/src/main/java/org/apache/dubbo/config/ProviderConfig.java:50:    private String contextpath;
dubbo-common/src/main/java/org/apache/dubbo/config/ProviderConfig.java:194:        return getContextpath();
dubbo-common/src/main/java/org/apache/dubbo/config/ProviderConfig.java:199:        setContextpath(path);
dubbo-common/src/main/java/org/apache/dubbo/config/ProviderConfig.java:203:    public String getContextpath() {
dubbo-common/src/main/java/org/apache/dubbo/config/ProviderConfig.java:204:        return contextpath;
dubbo-common/src/main/java/org/apache/dubbo/config/ProviderConfig.java:207:    public void setContextpath(String contextpath) {
dubbo-common/src/main/java/org/apache/dubbo/config/ProviderConfig.java:208:        this.contextpath = contextpath;
dubbo-common/src/main/java/org/apache/dubbo/config/ServiceConfigBase.java:184:    public Optional<String> getContextPath(ProtocolConfig protocolConfig) {
dubbo-common/src/main/java/org/apache/dubbo/config/ServiceConfigBase.java:185:        String contextPath = protocolConfig.getContextpath();
dubbo-common/src/main/java/org/apache/dubbo/config/ServiceConfigBase.java:186:        if (StringUtils.isEmpty(contextPath) && provider != null) {
dubbo-common/src/main/java/org/apache/dubbo/config/ServiceConfigBase.java:187:            contextPath = provider.getContextpath();
dubbo-common/src/main/java/org/apache/dubbo/config/ServiceConfigBase.java:189:        return Optional.ofNullable(contextPath);
dubbo-common/src/main/java/org/apache/dubbo/config/ProtocolConfig.java:55:    private String contextpath;
dubbo-common/src/main/java/org/apache/dubbo/config/ProtocolConfig.java:246:        return getContextpath();
dubbo-common/src/main/java/org/apache/dubbo/config/ProtocolConfig.java:251:        setContextpath(path);
dubbo-common/src/main/java/org/apache/dubbo/config/ProtocolConfig.java:255:    public String getContextpath() {
dubbo-common/src/main/java/org/apache/dubbo/config/ProtocolConfig.java:256:        return contextpath;
dubbo-common/src/main/java/org/apache/dubbo/config/ProtocolConfig.java:259:    public void setContextpath(String contextpath) {
dubbo-common/src/main/java/org/apache/dubbo/config/ProtocolConfig.java:260:        this.contextpath = contextpath;
dubbo-common/src/main/java/org/apache/dubbo/config/Constants.java:27:    String CONTEXTPATH_KEY = "contextpath";
562:    public String getAbsolutePath() {
563-        if (path != null && !path.startsWith("/")) {
564-            return "/" + path;
565-        }
566-        return path;
567-    }
568-
569-    public Map<String, String> getParameters() {
570-        return parameters;
571-    }
572-
145:    protected String getAddr(URL url) {
146-        String bindIp = url.getParameter(Constants.BIND_IP_KEY, url.getHost());
147-        if (url.getParameter(ANYHOST_KEY, false)) {
148-            bindIp = ANYHOST_VALUE;
149-        }
150-        return NetUtils.getIpByHost(bindIp) + ":" + url.getParameter(Constants.BIND_PORT_KEY, url.getPort());
151-    }
152-
153-    protected int getErrorCode(Throwable e) {
154-        return RpcException.UNKNOWN_EXCEPTION;
155-    }
--
176:        public String getAddress() {
177:            return StringUtils.isNotEmpty(address) ? address : server.getUrl().getAddress();
178-        }
179-
180-        @Override
181-        public void setAddress(String address) {
182-            this.address = address;
183-        }
184-
185-        @Override
186-        public URL getUrl() {
187-            return server.getUrl();
openjdk version "1.8.0_462"
OpenJDK Runtime Environment Corretto-8.462.08.1 (build 1.8.0_462-b08)
OpenJDK 64-Bit Server VM Corretto-8.462.08.1 (build 25.462-b08, mixed mode)
Apache Maven 3.9.11 (3e54c93a704957b63ee3494413a2b544fd3d825b)
Maven home: /usr/local/apache-maven-3.9.11
Java version: 1.8.0_462, vendor: Amazon.com Inc., runtime: /usr/lib/jvm/java-1.8.0-amazon-corretto.x86_64/jre
Default locale: en_US, platform encoding: ANSI_X3.4-1968
OS name: "linux", version: "6.8.0-117-generic", arch: "amd64", family: "unix"

~~~

**Result 8**

~~~
exit code 0, 48.2s
log4j:WARN No appenders could be found for logger (org.apache.dubbo.common.logger.LoggerFactory).
log4j:WARN Please initialize the log4j system properly.
log4j:WARN See http://logging.apache.org/log4j/1.2/faq.html#noconfig for more info.
2026-12-22 11:11:38.243:INFO::main: Logging initialized @8870ms to org.eclipse.jetty.util.log.StdErrLog
2026-12-22 11:11:38.902:INFO:oejs.Server:main: jetty-9.4.11.v20180605; built: 2018-06-05T18:24:03.829Z; git: d5fc0523cfa96bfebfbda19606cad384d772f04c; jvm 1.8.0_462-b08
2026-12-22 11:11:39.389:INFO:oejs.session:main: DefaultSessionIdManager workerName=node0
2026-12-22 11:11:39.390:INFO:oejs.session:main: No SessionScavenger set, using defaults
2026-12-22 11:11:39.398:INFO:oejs.session:main: node0 Scavenging every 660000ms
2026-12-22 11:11:39.421:INFO:oejsh.ContextHandler:main: Started o.e.j.s.ServletContextHandler@9e092b5{/,null,AVAILABLE}
2026-12-22 11:11:39.493:INFO:oejs.AbstractConnector:main: Started ServerConnector@1a0e5c0c{HTTP/1.1,[http/1.1]}{0.0.0.0:41077}
2026-12-22 11:11:39.514:INFO:oejs.Server:main: Started @10141ms
Dec 22, 2026 11:11:39 AM org.apache.cxf.wsdl.service.factory.ReflectionServiceFactoryBean buildServiceFromClass
INFO: Creating Service {http://webservice.protocol.rpc.dubbo.apache.org/}DemoService from class org.apache.dubbo.rpc.protocol.webservice.DemoService
Dec 22, 2026 11:11:42 AM org.apache.cxf.endpoint.ServerImpl initDestination
INFO: Setting the server's publish address to be /org.apache.dubbo.rpc.protocol.webservice.DemoService
Dec 22, 2026 11:11:42 AM org.apache.cxf.wsdl.service.factory.ReflectionServiceFactoryBean buildServiceFromClass
INFO: Creating Service {http://webservice.protocol.rpc.dubbo.apache.org/}DemoService from class org.apache.dubbo.rpc.protocol.webservice.DemoService
2026-12-22 11:11:46.361:INFO:oejs.AbstractConnector:main: Stopped ServerConnector@1a0e5c0c{HTTP/1.1,[http/1.1]}{0.0.0.0:41077}
2026-12-22 11:11:46.374:INFO:oejs.session:main: node0 Stopped scavenging
2026-12-22 11:11:46.388:INFO:oejsh.ContextHandler:main: Stopped o.e.j.s.ServletContextHandler@9e092b5{/,null,UNAVAILABLE}
2026-12-22 11:11:46.578:INFO:oejs.Server:main: jetty-9.4.11.v20180605; built: 2018-06-05T18:24:03.829Z; git: d5fc0523cfa96bfebfbda19606cad384d772f04c; jvm 1.8.0_462-b08
2026-12-22 11:11:46.928:INFO:oejs.session:main: DefaultSessionIdManager workerName=node0
2026-12-22 11:11:46.928:INFO:oejs.session:main: No SessionScavenger set, using defaults
2026-12-22 11:11:46.929:INFO:oejs.session:main: node0 Scavenging every 600000ms
2026-12-22 11:11:46.933:INFO:oejsh.ContextHandler:main: Started o.e.j.s.ServletContextHandler@60ceb606{/,null,AVAILABLE}
2026-12-22 11:11:46.948:INFO:oejs.AbstractConnector:main: Started ServerConnector@3c31c0c8{HTTP/1.1,[http/1.1]}{0.0.0.0:43691}
2026-12-22 11:11:46.950:INFO:oejs.Server:main: Started @17577ms
Dec 22, 2026 11:11:46 AM org.apache.cxf.wsdl.service.factory.ReflectionServiceFactoryBean buildServiceFromClass
INFO: Creating Service {http://webservice.protocol.rpc.dubbo.apache.org/}DemoService from class org.apache.dubbo.rpc.protocol.webservice.DemoService
Dec 22, 2026 11:11:47 AM org.apache.cxf.endpoint.ServerImpl initDestination
INFO: Setting the server's publish address to be /org.apache.dubbo.rpc.protocol.webservice.DemoService
Dec 22, 2026 11:11:47 AM org.apache.cxf.wsdl.service.factory.ReflectionServiceFactoryBean buildServiceFromClass
INFO: Creating Service {http://webservice.protocol.rpc.dubbo.apache.org/}DemoService from class org.apache.dubbo.rpc.protocol.webservice.DemoService
RpcContext.getContext().getRemoteHost()=127.0.0.1
webservice://127.0.0.1:43691/org.apache.dubbo.rpc.protocol.webservice.DemoService:invoke

real	0m48.019s
user	1m3.164s
sys	0m8.077s

~~~

#### 9. edit

~~~
{
 "path": "dubbo-rpc/dubbo-rpc-webservice/src/test/java/org/apache/dubbo/rpc/protocol/webservice/WebserviceProtocolTest.java",
 "old": "//        assertEquals(echo.$echo(1234), 1234);\n    }\n\n",
 "new": "//        assertEquals(echo.$echo(1234), 1234);\n    }\n\n    @Test\n    public void testServletWithContextPathAndUrlPattern() throws Exception {\n        assertServletInvocation(\"/dubbo_samples_webservice_provider_war\", \"/services/*\",\n                \"dubbo_samples_webservice_provider_war/services/\", \"dubbo_samples_webservice_provider_war/services/\");\n    }\n\n    @Test\n    public void testServletWithContextPathOnly() throws Exception {\n        assertServletInvocation(\"/provider\", \"/*\", \"provider/\", \"provider/\");\n    }\n\n    @Test\n    public void testServletWithUrlPatternOnly() throws Exception {\n        assertServletInvocation(\"\", \"/services/*\", \"services/\", \"services/\");\n    }\n\n    @Test\n    public void testServletWithDefaultServletMapping() throws Exception {\n        assertServletInvocation(\"/provider\", \"/\", \"provider/\", \"provider/\");\n    }\n\n    @Test\n    public void testServletWithRootContext() throws Exception {\n        assertServletInvocation(\"\", \"/*\", \"\", \"\");\n    }\n\n    /**\n     * Without the contextpath setting the service stays reachable relative to the servlet.\n     */\n    @Test\n    public void testServletWithoutContextPathSetting() throws Exception {\n        assertServletInvocation(\"/provider\", \"/services/*\", \"\", \"provider/services/\");\n    }\n\n    @Test\n    public void testEmbeddedServerWithContextPath() throws Exception {\n        int port = NetUtils.getAvailablePort();\n        URL url = URL.valueOf(\"webservice://127.0.0.1:\" + port + \"/provider/services/\" + DemoService.class.getName() + \"?timeout=3000\");\n        Exporter<DemoService> exporter = protocol.export(proxy.getInvoker(new DemoServiceImpl(), DemoService.class, url));\n        try {\n            DemoService service = proxy.getProxy(protocol.refer(DemoService.class, url));\n            assertEquals(3, service.getSize(new String[]{\"\", \"\", \"\"}));\n        } finally {\n            exporter.unexport();\n        }\n    }\n\n    private void assertServletInvocation(String containerContextPath, String urlPattern,\n                                         String exportPrefix, String referPrefix) throws Exception {\n        int port = NetUtils.getAvailablePort();\n        String baseDir = new File(System.getProperty(\"java.io.tmpdir\")).getAbsolutePath();\n        Tomcat tomcat = new Tomcat();\n        tomcat.setBaseDir(baseDir);\n        tomcat.setPort(port);\n        tomcat.getConnector();\n        Context context = tomcat.addContext(containerContextPath, baseDir);\n        Tomcat.addServlet(context, \"dubbo\", new DispatcherServlet());\n        context.addServletMappingDecoded(urlPattern, \"dubbo\");\n        tomcat.start();\n        try {\n            String address = \"127.0.0.1:\" + port + \"/\";\n            Exporter<DemoService> exporter = protocol.export(proxy.getInvoker(new DemoServiceImpl(), DemoService.class,\n                    URL.valueOf(\"webservice://\" + address + exportPrefix + DemoService.class.getName() + \"?server=servlet&bind.port=\" + port)));\n            try {\n                String servicePath = address + referPrefix + DemoService.class.getName();\n                DemoService service = proxy.getProxy(protocol.refer(DemoService.class, URL.valueOf(\"webservice://\" + servicePath + \"?timeout=3000\")));\n                assertEquals(3, service.getSize(new String[]{\"\", \"\", \"\"}));\n                assertEquals(\"kk\", service.create(1, \"kk\").getName());\n\n                String wsdl = IOUtils.read(new InputStreamReader(new java.net.URL(\"http://\" + servicePath + \"?wsdl\").openStream()));\n                assertTrue(wsdl.contains(\"location=\\\"http://\" + servicePath + \"\\\"\"), wsdl);\n            } finally {\n                exporter.unexport();\n            }\n        } finally {\n            tomcat.stop();\n            tomcat.destroy();\n            DispatcherServlet.removeHttpHandler(port);\n        }\n    }\n"
}
~~~

**Result 9**

~~~
Edited dubbo-rpc/dubbo-rpc-webservice/src/test/java/org/apache/dubbo/rpc/protocol/webservice/WebserviceProtocolTest.java (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 10. edit

~~~
{
 "path": "dubbo-rpc/dubbo-rpc-webservice/src/test/java/org/apache/dubbo/rpc/protocol/webservice/WebserviceProtocolTest.java",
 "old": "import org.apache.dubbo.common.utils.NetUtils;\nimport org.apache.dubbo.rpc.Exporter;\nimport org.apache.dubbo.rpc.Protocol;\nimport org.apache.dubbo.rpc.ProxyFactory;\n\nimport org.junit.jupiter.api.Test;\n\nimport static org.junit.jupiter.api.Assertions.assertEquals;\n",
 "new": "import org.apache.dubbo.common.utils.IOUtils;\nimport org.apache.dubbo.common.utils.NetUtils;\nimport org.apache.dubbo.remoting.http.servlet.DispatcherServlet;\nimport org.apache.dubbo.rpc.Exporter;\nimport org.apache.dubbo.rpc.Protocol;\nimport org.apache.dubbo.rpc.ProxyFactory;\n\nimport org.apache.catalina.Context;\nimport org.apache.catalina.startup.Tomcat;\nimport org.junit.jupiter.api.Test;\n\nimport java.io.File;\nimport java.io.InputStreamReader;\n\nimport static org.junit.jupiter.api.Assertions.assertEquals;\nimport static org.junit.jupiter.api.Assertions.assertTrue;\n"
}
~~~

#### 11. bash

~~~
{
 "command": "grep -n \"HttpBinder\\|server\" dubbo-remoting/dubbo-remoting-http/src/main/java/org/apache/dubbo/remoting/http/HttpBinder.java; mvn -o -q -pl dubbo-rpc/dubbo-rpc-webservice test -Dtest=WebserviceProtocolTest 2>&1 | grep -E \"Tests run|ERROR|FAIL|expected\" | cut -c1-300 | head -40",
 "timeout_s": 900
}
~~~

**Result 10**

~~~
Edited dubbo-rpc/dubbo-rpc-webservice/src/test/java/org/apache/dubbo/rpc/protocol/webservice/WebserviceProtocolTest.java (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

**Result 11**

~~~
exit code 0, 90.7s
25: * HttpBinder
28:public interface HttpBinder {
31:     * bind the server.
33:     * @param url server url.
34:     * @return server.
org.apache.cxf.interceptor.Fault: Response was of unexpected text/html ContentType.  Incoming portion of HTML stream: <!doctype html><html lang="en"><head><title>HTTP Status 500 ? Internal Server Error</title><style type="text/css">h1 {font-family:Tahoma,Arial,sans-serif;color:white;background-color
[ERROR] Tests run: 9, Failures: 0, Errors: 6, Skipped: 0, Time elapsed: 32.1 s <<< FAILURE! - in org.apache.dubbo.rpc.protocol.webservice.WebserviceProtocolTest
[ERROR] testServletWithDefaultServletMapping  Time elapsed: 15.993 s  <<< ERROR!
Failed to invoke remote service: interface org.apache.dubbo.rpc.protocol.webservice.DemoService, method: getSize, cause: Response was of unexpected text/html ContentType.  Incoming portion of HTML stream: <!doctype html><html lang="en"><head><title>HTTP Status 500 ? Internal Server Error</title><sty
Response was of unexpected text/html ContentType.  Incoming portion of HTML stream: <!doctype html><html lang="en"><head><title>HTTP Status 500 ? Internal Server Error</title><style type="text/css">h1 {font-family:Tahoma,Arial,sans-serif;color:white;background-color:#525D76;font-size:22px;} h2 {font
[ERROR] testServletWithUrlPatternOnly  Time elapsed: 1.484 s  <<< ERROR!
[ERROR] testServletWithContextPathAndUrlPattern  Time elapsed: 0.389 s  <<< ERROR!
[ERROR] testWebserviceProtocol  Time elapsed: 0.584 s  <<< ERROR!
[ERROR] testServletWithoutContextPathSetting  Time elapsed: 0.387 s  <<< ERROR!
[ERROR] testServletWithContextPathOnly  Time elapsed: 0.423 s  <<< ERROR!
[ERROR] Errors:
[ERROR]   WebserviceProtocolTest.testServletWithContextPathAndUrlPattern:86->assertServletInvocation:150 ? Rpc
[ERROR]   WebserviceProtocolTest.testServletWithContextPathOnly:92->assertServletInvocation:150 ? Rpc
[ERROR]   WebserviceProtocolTest.testServletWithDefaultServletMapping:102->assertServletInvocation:150 ? Rpc
[ERROR]   WebserviceProtocolTest.testServletWithUrlPatternOnly:97->assertServletInvocation:150 ? Rpc
[ERROR]   WebserviceProtocolTest.testServletWithoutContextPathSetting:115->assertServletInvocation:145 ? Runtime
[ERROR]   WebserviceProtocolTest.testWebserviceProtocol:61 ? Runtime Soap 1.1 endpoint a...
[ERROR] Tests run: 9, Failures: 0, Errors: 6, Skipped: 0
[ERROR] Failed to execute goal org.apache.maven.plugins:maven-surefire-plugin:2.22.1:test (default-test) on project dubbo-rpc-webservice: There are test failures.
[ERROR]
[ERROR] Please refer to /testbed/dubbo-rpc/dubbo-rpc-webservice/target/surefire-reports for the individual test results.
[ERROR] Please refer to dump files (if any exist) [date].dump, [date]-jvmRun[N].dump and [date].dumpstream.
[ERROR] -> [Help 1]
[ERROR]
[ERROR] To see the full stack trace of the errors, re-run Maven with the -e switch.
[ERROR] Re-run Maven using the -X switch to enable full debug logging.
[ERROR]
[ERROR] For more information about the errors and possible solutions, please read the following articles:
[ERROR] [Help 1] http://cwiki.apache.org/confluence/display/MAVEN/MojoFailureException

~~~

#### 12. bash

~~~
cd dubbo-rpc/dubbo-rpc-webservice/target/surefire-reports; grep -n "testcase name" *Webservice*.xml; grep -n "already" -A14 *WebserviceProtocolTest.txt | cut -c1-200 | head -60
~~~

**Result 12**

~~~
exit code 0, 2.2s
63:  <testcase name="testServletWithDefaultServletMapping" classname="org.apache.dubbo.rpc.protocol.webservice.WebserviceProtocolTest" time="15.993">
3421:  <testcase name="testServletWithUrlPatternOnly" classname="org.apache.dubbo.rpc.protocol.webservice.WebserviceProtocolTest" time="1.484">
3560:  <testcase name="testServletWithContextPathAndUrlPattern" classname="org.apache.dubbo.rpc.protocol.webservice.WebserviceProtocolTest" time="0.389">
3699:  <testcase name="testDemoProtocol" classname="org.apache.dubbo.rpc.protocol.webservice.WebserviceProtocolTest" time="5.536"/>
3700:  <testcase name="testWebserviceProtocol" classname="org.apache.dubbo.rpc.protocol.webservice.WebserviceProtocolTest" time="0.584">
3717:  <testcase name="testServletWithRootContext" classname="org.apache.dubbo.rpc.protocol.webservice.WebserviceProtocolTest" time="1.896"/>
3718:  <testcase name="testEmbeddedServerWithContextPath" classname="org.apache.dubbo.rpc.protocol.webservice.WebserviceProtocolTest" time="0.913"/>
3719:  <testcase name="testServletWithoutContextPathSetting" classname="org.apache.dubbo.rpc.protocol.webservice.WebserviceProtocolTest" time="0.387">
3748:  <testcase name="testServletWithContextPathOnly" classname="org.apache.dubbo.rpc.protocol.webservice.WebserviceProtocolTest" time="0.423">
1498:java.lang.RuntimeException: Soap 1.1 endpoint already registered on address /org.apache.dubbo.rpc.protocol.webservice.DemoService
1499-	at org.apache.dubbo.rpc.protocol.webservice.WebserviceProtocolTest.testWebserviceProtocol(WebserviceProtocolTest.java:61)
1500-
1501-testServletWithoutContextPathSetting  Time elapsed: 0.387 s  <<< ERROR!
1502:java.lang.RuntimeException: Soap 1.1 endpoint already registered on address /org.apache.dubbo.rpc.protocol.webservice.DemoService
1503-	at org.apache.dubbo.rpc.protocol.webservice.WebserviceProtocolTest.assertServletInvocation(WebserviceProtocolTest.java:145)
1504-	at org.apache.dubbo.rpc.protocol.webservice.WebserviceProtocolTest.testServletWithoutContextPathSetting(WebserviceProtocolTest.java:115)
1505-
1506-testServletWithContextPathOnly  Time elapsed: 0.423 s  <<< ERROR!
1507-org.apache.dubbo.rpc.RpcException: Failed to invoke remote service: interface org.apache.dubbo.rpc.protocol.webservice.DemoService, method: getSize, cause: Could not send Message.
1508-	at org.apache.dubbo.rpc.protocol.webservice.WebserviceProtocolTest.assertServletInvocation(WebserviceProtocolTest.java:150)
1509-	at org.apache.dubbo.rpc.protocol.webservice.WebserviceProtocolTest.testServletWithContextPathOnly(WebserviceProtocolTest.java:92)
1510-Caused by: org.apache.cxf.interceptor.Fault: Could not send Message.
1511-	at org.apache.dubbo.rpc.protocol.webservice.WebserviceProtocolTest.assertServletInvocation(WebserviceProtocolTest.java:150)
1512-	at org.apache.dubbo.rpc.protocol.webservice.WebserviceProtocolTest.testServletWithContextPathOnly(WebserviceProtocolTest.java:92)
1513-Caused by: org.apache.cxf.transport.http.HTTPException: HTTP response '404: null' when communicating with http://127.0.0.1:39571/provider/org.apache.dubbo.rpc.protocol.webservice.DemoService
1514-	at org.apache.dubbo.rpc.protocol.webservice.WebserviceProtocolTest.assertServletInvocation(WebserviceProtocolTest.java:150)
1515-	at org.apache.dubbo.rpc.protocol.webservice.WebserviceProtocolTest.testServletWithContextPathOnly(WebserviceProtocolTest.java:92)
1516-

~~~

**Solver note**

~~~
Five of six failures need explaining first; the two "already registered" errors come from the shared protocol singleton after an unexport, so I'll check whether that happens without my change, then isolate my tests from it.


~~~

#### 13. edit

~~~
{
 "path": "dubbo-rpc/dubbo-rpc-webservice/src/test/java/org/apache/dubbo/rpc/protocol/webservice/WebserviceProtocolTest.java",
 "old": "    private void assertServletInvocation(",
 "new": "    /**\n     * A protocol with a CXF bus of its own, so that unexporting does not affect the other tests.\n     */\n    private Protocol newProtocol() {\n        WebServiceProtocol webServiceProtocol = new WebServiceProtocol();\n        webServiceProtocol.setHttpBinder(ExtensionLoader.getExtensionLoader(HttpBinder.class).getAdaptiveExtension());\n        webServiceProtocol.setProxyFactory(proxy);\n        return webServiceProtocol;\n    }\n\n    private void assertServletInvocation("
}
~~~

**Result 13**

~~~
Edited dubbo-rpc/dubbo-rpc-webservice/src/test/java/org/apache/dubbo/rpc/protocol/webservice/WebserviceProtocolTest.java (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 14. edit

~~~
{
 "path": "dubbo-rpc/dubbo-rpc-webservice/src/test/java/org/apache/dubbo/rpc/protocol/webservice/WebserviceProtocolTest.java",
 "old": "        tomcat.start();\n        try {",
 "new": "        tomcat.start();\n        Protocol protocol = newProtocol();\n        try {"
}
~~~

**Result 14**

~~~
Edited dubbo-rpc/dubbo-rpc-webservice/src/test/java/org/apache/dubbo/rpc/protocol/webservice/WebserviceProtocolTest.java (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 15. edit

~~~
{
 "path": "dubbo-rpc/dubbo-rpc-webservice/src/test/java/org/apache/dubbo/rpc/protocol/webservice/WebserviceProtocolTest.java",
 "old": "        int port = NetUtils.getAvailablePort();\n        URL url = ",
 "new": "        Protocol protocol = newProtocol();\n        int port = NetUtils.getAvailablePort();\n        URL url = "
}
~~~

**Result 15**

~~~
Edited dubbo-rpc/dubbo-rpc-webservice/src/test/java/org/apache/dubbo/rpc/protocol/webservice/WebserviceProtocolTest.java (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 16. edit

~~~
{
 "path": "dubbo-rpc/dubbo-rpc-webservice/src/test/java/org/apache/dubbo/rpc/protocol/webservice/WebserviceProtocolTest.java",
 "old": "import org.apache.dubbo.remoting.http.servlet.DispatcherServlet;",
 "new": "import org.apache.dubbo.remoting.http.HttpBinder;\nimport org.apache.dubbo.remoting.http.servlet.DispatcherServlet;"
}
~~~

**Result 16**

~~~
Edited dubbo-rpc/dubbo-rpc-webservice/src/test/java/org/apache/dubbo/rpc/protocol/webservice/WebserviceProtocolTest.java (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 17. bash

~~~
{
 "command": "mvn -o -q -pl dubbo-rpc/dubbo-rpc-webservice test -Dtest=WebserviceProtocolTest 2>&1 | grep -E \"Tests run|ERROR.*(Test|java)|HTTP response|already\" | cut -c1-250 | head -40; grep -n \"StackOverflow\\|testcase name\" dubbo-rpc/dubbo-rpc-webservice/target/surefire-reports/TEST-*WebserviceProtocolTest.xml | cut -c1-200 | head -20",
 "timeout_s": 900
}
~~~

**Result 17**

~~~
exit code 0, 117.1s
Caused by: org.apache.cxf.transport.http.HTTPException: HTTP response '404: null' when communicating with http://127.0.0.1:43707/services/org.apache.dubbo.rpc.protocol.webservice.DemoService
Caused by: org.apache.cxf.transport.http.HTTPException: HTTP response '404: null' when communicating with http://127.0.0.1:46337/dubbo_samples_webservice_provider_war/services/org.apache.dubbo.rpc.protocol.webservice.DemoService
Caused by: org.apache.cxf.transport.http.HTTPException: HTTP response '404: null' when communicating with http://127.0.0.1:45577/provider/org.apache.dubbo.rpc.protocol.webservice.DemoService
[ERROR] Tests run: 9, Failures: 0, Errors: 4, Skipped: 0, Time elapsed: 35.541 s <<< FAILURE! - in org.apache.dubbo.rpc.protocol.webservice.WebserviceProtocolTest
Caused by: org.apache.cxf.transport.http.HTTPException: HTTP response '404: null' when communicating with http://127.0.0.1:43707/services/org.apache.dubbo.rpc.protocol.webservice.DemoService
Caused by: org.apache.cxf.transport.http.HTTPException: HTTP response '404: null' when communicating with http://127.0.0.1:46337/dubbo_samples_webservice_provider_war/services/org.apache.dubbo.rpc.protocol.webservice.DemoService
Caused by: org.apache.cxf.transport.http.HTTPException: HTTP response '404: null' when communicating with http://127.0.0.1:45577/provider/org.apache.dubbo.rpc.protocol.webservice.DemoService
[ERROR]   WebserviceProtocolTest.testServletWithContextPathAndUrlPattern:87->assertServletInvocation:163 ? Rpc
[ERROR]   WebserviceProtocolTest.testServletWithContextPathOnly:93->assertServletInvocation:163 ? Rpc
[ERROR]   WebserviceProtocolTest.testServletWithDefaultServletMapping:103->assertServletInvocation:163 ? Rpc
[ERROR]   WebserviceProtocolTest.testServletWithUrlPatternOnly:98->assertServletInvocation:163 ? Rpc
[ERROR] Tests run: 9, Failures: 0, Errors: 4, Skipped: 0
63:  <testcase name="testServletWithDefaultServletMapping" classname="org.apache.dubbo.rpc.protocol.webservice.WebserviceProtocolTest" time="16.25">
64:    <error message="Failed to invoke remote service: interface org.apache.dubbo.rpc.protocol.webservice.DemoService, method: getSize, cause: Response was of unexpected text/html ContentType.  Incom
66:</pre><p><b>Root Cause</b></p><pre>java.lang.StackOverflowError
800:</pre><p><b>Root Cause</b></p><pre>java.lang.StackOverflowError
1554:java.lang.StackOverflowError
2583:</pre><p><b>Root Cause</b></p><pre>java.lang.StackOverflowError
3416:  <testcase name="testServletWithUrlPatternOnly" classname="org.apache.dubbo.rpc.protocol.webservice.WebserviceProtocolTest" time="1.942">
3552:  <testcase name="testServletWithContextPathAndUrlPattern" classname="org.apache.dubbo.rpc.protocol.webservice.WebserviceProtocolTest" time="0.514">
3688:  <testcase name="testDemoProtocol" classname="org.apache.dubbo.rpc.protocol.webservice.WebserviceProtocolTest" time="4.898"/>
3689:  <testcase name="testWebserviceProtocol" classname="org.apache.dubbo.rpc.protocol.webservice.WebserviceProtocolTest" time="2.064"/>
3690:  <testcase name="testServletWithRootContext" classname="org.apache.dubbo.rpc.protocol.webservice.WebserviceProtocolTest" time="1.321"/>
3691:  <testcase name="testEmbeddedServerWithContextPath" classname="org.apache.dubbo.rpc.protocol.webservice.WebserviceProtocolTest" time="1.505"/>
3692:  <testcase name="testServletWithoutContextPathSetting" classname="org.apache.dubbo.rpc.protocol.webservice.WebserviceProtocolTest" time="0.972"/>
3693:  <testcase name="testServletWithContextPathOnly" classname="org.apache.dubbo.rpc.protocol.webservice.WebserviceProtocolTest" time="1.498">

~~~

**Solver note**

~~~
Four failures remain as the issue predicts, and the unchanged-behaviour cases pass. I'm applying the full-request-URI lookup rule here too, with a fallback to the servlet-relative path, as HTTP, Hessian and XML-RPC already do.


~~~

#### 18. edit

~~~
{
 "path": "dubbo-rpc/dubbo-rpc-webservice/src/main/java/org/apache/dubbo/rpc/protocol/webservice/WebServiceProtocol.java",
 "old": "        private volatile ServletController servletController;\n\n",
 "new": "        private DestinationRegistry registry;\n\n        private volatile ServletController servletController;\n\n"
}
~~~

**Result 18**

~~~
Edited dubbo-rpc/dubbo-rpc-webservice/src/main/java/org/apache/dubbo/rpc/protocol/webservice/WebServiceProtocol.java (1 replacement(s)).
~~~

#### 19. edit

~~~
{
 "path": "dubbo-rpc/dubbo-rpc-webservice/src/main/java/org/apache/dubbo/rpc/protocol/webservice/WebServiceProtocol.java",
 "old": "                        destinationRegistry.addDestination((AbstractHTTPDestination) d);\n                        this.servletController = new ServletController(destinationRegistry, httpServlet.getServletConfig(), httpServlet);\n                    }\n                }\n            }\n            RpcContext.getContext().setRemoteAddress(request.getRemoteAddr(), request.getRemotePort());\n            servletController.invoke(request, response);\n        }\n\n    }\n",
 "new": "                        registry = destinationRegistry;\n                        registry.addDestination((AbstractHTTPDestination) d);\n                        this.servletController = new ServletController(registry, httpServlet.getServletConfig(), httpServlet);\n                    }\n                }\n            }\n            RpcContext.getContext().setRemoteAddress(request.getRemoteAddr(), request.getRemotePort());\n            servletController.invoke(resolveRequest(request), response);\n        }\n\n        /**\n         * CXF looks up the service by the path info, which lacks the context path of the web container and the url\n         * pattern of the servlet, while the exported path (see the 'contextpath' of the protocol) includes them.\n         * So match the full path first, and keep the path relative to the servlet if no service is exported there.\n         */\n        private HttpServletRequest resolveRequest(HttpServletRequest request) {\n            String pathInfo = request.getPathInfo();\n            String fullPath = request.getContextPath() + request.getServletPath() + (pathInfo == null ? \"\" : pathInfo);\n            if (fullPath.equals(pathInfo) || registry.getDestinationForPath(fullPath, true) == null) {\n                return request;\n            }\n            return new FullPathRequest(request, fullPath);\n        }\n\n    }\n\n    /**\n     * Exposes the full path of the request as path info, as if the servlet was mapped to the root of the server.\n     */\n    private static class FullPathRequest extends HttpServletRequestWrapper {\n\n        private final String fullPath;\n\n        FullPathRequest(HttpServletRequest request, String fullPath) {\n            super(request);\n            this.fullPath = fullPath;\n        }\n\n        @Override\n        public String getContextPath() {\n            return \"\";\n        }\n\n        @Override\n        public String getServletPath() {\n            return \"\";\n        }\n\n        @Override\n        public String getPathInfo() {\n            return fullPath;\n        }\n    }\n"
}
~~~

#### 20. edit

~~~
{
 "path": "dubbo-rpc/dubbo-rpc-webservice/src/main/java/org/apache/dubbo/rpc/protocol/webservice/WebServiceProtocol.java",
 "old": "import javax.servlet.http.HttpServletRequest;\n",
 "new": "import javax.servlet.http.HttpServletRequest;\nimport javax.servlet.http.HttpServletRequestWrapper;\n"
}
~~~

**Result 19**

~~~
Edited dubbo-rpc/dubbo-rpc-webservice/src/main/java/org/apache/dubbo/rpc/protocol/webservice/WebServiceProtocol.java (1 replacement(s)).
~~~

**Result 20**

~~~
Edited dubbo-rpc/dubbo-rpc-webservice/src/main/java/org/apache/dubbo/rpc/protocol/webservice/WebServiceProtocol.java (1 replacement(s)).
~~~

#### 21. bash

~~~
{
 "command": "mvn -o -q -pl dubbo-rpc/dubbo-rpc-webservice test 2>&1 | grep -E \"Tests run|ERROR|HTTP response|already\" | cut -c1-250 | head -40; grep -h \"tests=\\|testcase name\" dubbo-rpc/dubbo-rpc-webservice/target/surefire-reports/TEST-*.xml | cut -c1-120; git status --short",
 "timeout_s": 900
}
~~~

**Result 21**

~~~
exit code 0, 54.0s
<testsuite xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:noNamespaceSchemaLocation="https://maven.apache.org
  <testcase name="testServletWithDefaultServletMapping" classname="org.apache.dubbo.rpc.protocol.webservice.WebservicePr
  <testcase name="testServletWithUrlPatternOnly" classname="org.apache.dubbo.rpc.protocol.webservice.WebserviceProtocolT
  <testcase name="testServletWithContextPathAndUrlPattern" classname="org.apache.dubbo.rpc.protocol.webservice.Webservic
  <testcase name="testDemoProtocol" classname="org.apache.dubbo.rpc.protocol.webservice.WebserviceProtocolTest" time="1.
  <testcase name="testWebserviceProtocol" classname="org.apache.dubbo.rpc.protocol.webservice.WebserviceProtocolTest" ti
  <testcase name="testServletWithRootContext" classname="org.apache.dubbo.rpc.protocol.webservice.WebserviceProtocolTest
  <testcase name="testEmbeddedServerWithContextPath" classname="org.apache.dubbo.rpc.protocol.webservice.WebserviceProto
  <testcase name="testServletWithoutContextPathSetting" classname="org.apache.dubbo.rpc.protocol.webservice.WebservicePr
  <testcase name="testServletWithContextPathOnly" classname="org.apache.dubbo.rpc.protocol.webservice.WebserviceProtocol
 M dubbo-rpc/dubbo-rpc-webservice/src/main/java/org/apache/dubbo/rpc/protocol/webservice/WebServiceProtocol.java
 M dubbo-rpc/dubbo-rpc-webservice/src/test/java/org/apache/dubbo/rpc/protocol/webservice/WebserviceProtocolTest.java

~~~

**Assistant**

~~~
With the provider set up as in the issue, the consumer's call now succeeds. All 9 tests in the webservice module pass: the 2 existing ones and 7 I added. I didn't run the other modules' tests, since only `WebServiceProtocol.java` changed.

**Cause:** Dubbo exports the service under its full path, including `contextpath` (`/dubbo_samples_webservice_provider_war/services/<interface>`). CXF, however, looked it up using only the part of the path after the servlet mapping (`/<interface>`). The consumer's correct URL therefore gave a 404, and only the doubled URL worked.

**Fix:** The webservice handler now looks up a service by its full request path first, as the HTTP, Hessian and XML-RPC protocols already do. If nothing is exported there, it uses the servlet-relative path as before, so setups without `contextpath` still work. The address in the generated WSDL is now correct too.

**Tests:** They run a real Tomcat and check both the calls and the WSDL address:
- **Previously failing, now fixed:** the issue's exact setup, context path only, URL pattern only, and a servlet mapped to `/`.
- **Unchanged behaviour:** root context, no `contextpath` configured, and the embedded server with a context path.

**For users:** `contextpath` must still match the container's context path plus the servlet pattern, as in the issue's config. Dubbo doesn't detect it automatically.

I also noticed two existing problems that I left alone:
- **Re-exporting:** exporting a webservice again at the same address after unexporting it can fail with "Soap 1.1 endpoint already registered". I saw this before changing the source.
- **Requests with no service path:** a request to a bare servlet URL such as `/ctx/services/` probably recurses until the stack overflows. I saw that overflow with the `/` mapping before the fix, but haven't tested the bare URL itself.
~~~

Session completed.
