# apache__dubbo-4678

Local evaluation result: unresolved.

Submitted patch SHA-256: `f981231dbb2997745730275f8c0da9e5ce8c4c8dd36f1bd3061f3c6fb5490725`

## Submitted run

Claude Code 2.1.355 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
cd /testbed; git log --oneline | head -3; git status --short; f=$(find . -name AbstractConfig.java -o -name AbstractReferenceConfig.java | grep -v compat); echo $f; cat $f; grep -rn "isGeneric()\|getGeneric()\|getMetaData()" --include=*.java . | head -60
~~~

**Result 1**

~~~
exit code 0, 0.6s
f2af6fdbf The compilation of static methods should be excluded when generating the proxy. #4647 (#4649)
d4904d4c3 optimize some code styles (#4655)
66684f6f4 [Dubbo-3420] check EOF of inputstream in IOUtils.write (#4648)
./dubbo-config/dubbo-config-api/src/main/java/org/apache/dubbo/config/AbstractConfig.java ./dubbo-config/dubbo-config-api/src/main/java/org/apache/dubbo/config/AbstractReferenceConfig.java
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
package org.apache.dubbo.config;

import org.apache.dubbo.common.URL;
import org.apache.dubbo.common.config.CompositeConfiguration;
import org.apache.dubbo.common.config.Configuration;
import org.apache.dubbo.common.config.Environment;
import org.apache.dubbo.common.constants.CommonConstants;
import org.apache.dubbo.common.extension.ExtensionLoader;
import org.apache.dubbo.common.logger.Logger;
import org.apache.dubbo.common.logger.LoggerFactory;
import org.apache.dubbo.common.utils.ClassUtils;
import org.apache.dubbo.common.utils.CollectionUtils;
import org.apache.dubbo.common.utils.MethodUtils;
import org.apache.dubbo.common.utils.ReflectUtils;
import org.apache.dubbo.common.utils.StringUtils;
import org.apache.dubbo.config.context.ConfigConfigurationAdapter;
import org.apache.dubbo.config.support.Parameter;
import org.apache.dubbo.rpc.model.ConsumerMethodModel;

import java.io.Serializable;
import java.lang.reflect.Method;
import java.lang.reflect.Modifier;
import java.util.HashMap;
import java.util.Map;
import java.util.Set;
import java.util.regex.Matcher;
import java.util.regex.Pattern;
import java.util.stream.Collectors;

import static org.apache.dubbo.common.constants.CommonConstants.DEFAULT_KEY;
import static org.apache.dubbo.common.constants.CommonConstants.REMOVE_VALUE_PREFIX;

/**
 * Utility methods and public methods for parsing configuration
 *
 * @export
 */
public abstract class AbstractConfig implements Serializable {

    protected static final Logger logger = LoggerFactory.getLogger(AbstractConfig.class);
    private static final long serialVersionUID = 4267533505537413570L;

    /**
     * The maximum length of a <b>parameter's value</b>
     */
    private static final int MAX_LENGTH = 200;

    /**
     * The maximum length of a <b>path</b>
     */
    private static final int MAX_PATH_LENGTH = 200;

    /**
     * The rule qualification for <b>name</b>
     */
    private static final Pattern PATTERN_NAME = Pattern.compile("[\\-._0-9a-zA-Z]+");

    /**
     * The rule qualification for <b>multiply name</b>
     */
    private static final Pattern PATTERN_MULTI_NAME = Pattern.compile("[,\\-._0-9a-zA-Z]+");

    /**
     * The rule qualification for <b>method names</b>
     */
    private static final Pattern PATTERN_METHOD_NAME = Pattern.compile("[a-zA-Z][0-9a-zA-Z]*");

    /**
     * The rule qualification for <b>path</b>
     */
    private static final Pattern PATTERN_PATH = Pattern.compile("[/\\-$._0-9a-zA-Z]+");

    /**
     * The pattern matches a value who has a symbol
     */
    private static final Pattern PATTERN_NAME_HAS_SYMBOL = Pattern.compile("[:*,\\s/\\-._0-9a-zA-Z]+");

    /**
     * The pattern matches a property key
     */
    private static final Pattern PATTERN_KEY = Pattern.compile("[*,\\-._0-9a-zA-Z]+");

    /**
     * The legacy properties container
     */
    private static final Map<String, String> LEGACY_PROPERTIES = new HashMap<String, String>();

    /**
     * The suffix container
     */
    private static final String[] SUFFIXES = new String[]{"Config", "Bean"};

    static {
        LEGACY_PROPERTIES.put("dubbo.protocol.name", "dubbo.service.protocol");
        LEGACY_PROPERTIES.put("dubbo.protocol.host", "dubbo.service.server.host");
        LEGACY_PROPERTIES.put("dubbo.protocol.port", "dubbo.service.server.port");
        LEGACY_PROPERTIES.put("dubbo.protocol.threads", "dubbo.service.max.thread.pool.size");
        LEGACY_PROPERTIES.put("dubbo.consumer.timeout", "dubbo.service.invoke.timeout");
        LEGACY_PROPERTIES.put("dubbo.consumer.retries", "dubbo.service.max.retry.providers");
        LEGACY_PROPERTIES.put("dubbo.consumer.check", "dubbo.service.allow.no.provider");
        LEGACY_PROPERTIES.put("dubbo.service.url", "dubbo.service.address");

        // this is only for compatibility
        DubboShutdownHook.getDubboShutdownHook().register();
    }

    /**
     * The config id
     */
    protected String id;
    protected String prefix;

    private static String convertLegacyValue(String key, String value) {
        if (value != null && value.length() > 0) {
            if ("dubbo.service.max.retry.providers".equals(key)) {
                return String.valueOf(Integer.parseInt(value) - 1);
            } else if ("dubbo.service.allow.no.provider".equals(key)) {
                return String.valueOf(!Boolean.parseBoolean(value));
            }
        }
        return value;
    }

    private static String getTagName(Class<?> cls) {
        String tag = cls.getSimpleName();
        for (String suffix : SUFFIXES) {
            if (tag.endsWith(suffix)) {
                tag = tag.substring(0, tag.length() - suffix.length());
                break;
            }
        }
        return StringUtils.camelToSplitName(tag, "-");

...[23468 characters omitted]...
pache.dubbo.common.constants.CommonConstants.GROUP_KEY;
import static org.apache.dubbo.common.constants.CommonConstants.VERSION_KEY;
import static org.apache.dubbo.rpc.Constants.LAZY_CONNECT_KEY;
import static org.apache.dubbo.rpc.Constants.INVOKER_LISTENER_KEY;
import static org.apache.dubbo.rpc.Constants.REFERENCE_FILTER_KEY;
import static org.apache.dubbo.rpc.Constants.STUB_EVENT_KEY;

/**
 * AbstractConsumerConfig
 *
 * @export
 * @see org.apache.dubbo.config.ReferenceConfig
 */
public abstract class AbstractReferenceConfig extends AbstractInterfaceConfig {

    private static final long serialVersionUID = -2786526984373031126L;

    // ======== Reference config default values, will take effect if reference's attribute is not set  ========

    /**
     * Check if service provider exists, if not exists, it will be fast fail
     */
    protected Boolean check;

    /**
     * Whether to eagle-init
     */
    protected Boolean init;

    /**
     * Whether to use generic interface
     */
    protected String generic;

    /**
     * Whether to find reference's instance from the current JVM
     */
    protected Boolean injvm;

    /**
     * Lazy create connection
     */
    protected Boolean lazy = false;

    protected String reconnect;

    protected Boolean sticky = false;

    /**
     * Whether to support event in stub.
     */
    //TODO solve merge problem
    protected Boolean stubevent;//= Constants.DEFAULT_STUB_EVENT;

    /**
     * The remote service version the customer side will reference
     */
    protected String version;

    /**
     * The remote service group the customer side will reference
     */
    protected String group;

    public Boolean isCheck() {
        return check;
    }

    public void setCheck(Boolean check) {
        this.check = check;
    }

    public Boolean isInit() {
        return init;
    }

    public void setInit(Boolean init) {
        this.init = init;
    }

    @Parameter(excluded = true)
    public Boolean isGeneric() {
        return ProtocolUtils.isGeneric(generic);
    }

    public void setGeneric(Boolean generic) {
        if (generic != null) {
            this.generic = generic.toString();
        }
    }

    public String getGeneric() {
        return generic;
    }

    public void setGeneric(String generic) {
        this.generic = generic;
    }

    /**
     * @return
     * @deprecated instead, use the parameter <b>scope</> to judge if it's in jvm, scope=local
     */
    @Deprecated
    public Boolean isInjvm() {
        return injvm;
    }

    /**
     * @param injvm
     * @deprecated instead, use the parameter <b>scope</b> to judge if it's in jvm, scope=local
     */
    @Deprecated
    public void setInjvm(Boolean injvm) {
        this.injvm = injvm;
    }

    @Override
    @Parameter(key = REFERENCE_FILTER_KEY, append = true)
    public String getFilter() {
        return super.getFilter();
    }

    @Override
    @Parameter(key = INVOKER_LISTENER_KEY, append = true)
    public String getListener() {
        return super.getListener();
    }

    @Override
    public void setListener(String listener) {
        checkMultiExtension(InvokerListener.class, "listener", listener);
        super.setListener(listener);
    }

    @Parameter(key = LAZY_CONNECT_KEY)
    public Boolean getLazy() {
        return lazy;
    }

    public void setLazy(Boolean lazy) {
        this.lazy = lazy;
    }

    @Override
    public void setOnconnect(String onconnect) {
        if (onconnect != null && onconnect.length() > 0) {
            this.stubevent = true;
        }
        super.setOnconnect(onconnect);
    }

    @Override
    public void setOndisconnect(String ondisconnect) {
        if (ondisconnect != null && ondisconnect.length() > 0) {
            this.stubevent = true;
        }
        super.setOndisconnect(ondisconnect);
    }

    @Parameter(key = STUB_EVENT_KEY)
    public Boolean getStubevent() {
        return stubevent;
    }

    @Parameter(key = Constants.RECONNECT_KEY)
    public String getReconnect() {
        return reconnect;
    }

    public void setReconnect(String reconnect) {
        this.reconnect = reconnect;
    }

    @Parameter(key = CLUSTER_STICKY_KEY)
    public Boolean getSticky() {
        return sticky;
    }

    public void setSticky(Boolean sticky) {
        this.sticky = sticky;
    }

    public String getVersion() {
        return version;
    }

    public void setVersion(String version) {
        checkKey(VERSION_KEY, version);
        this.version = version;
    }

    public String getGroup() {
        return group;
    }

    public void setGroup(String group) {
        checkKey(GROUP_KEY, group);
        this.group = group;
    }
}
./dubbo-rpc/dubbo-rpc-api/src/main/java/org/apache/dubbo/rpc/model/ConsumerMethodModel.java:85:    public boolean isGeneric() {
./dubbo-config/dubbo-config-spring/src/main/java/org/apache/dubbo/config/spring/status/DataSourceStatusChecker.java:72:                DatabaseMetaData metaData = connection.getMetaData();
./dubbo-config/dubbo-config-spring/src/test/java/org/apache/dubbo/config/spring/status/DataSourceStatusCheckerTest.java:86:        given(connection.getMetaData().getTypeInfo().next()).willReturn(true);
./dubbo-config/dubbo-config-spring/src/test/java/org/apache/dubbo/config/spring/status/DataSourceStatusCheckerTest.java:101:        given(connection.getMetaData().getTypeInfo().next()).willReturn(false);
./dubbo-config/dubbo-config-spring/src/test/java/org/apache/dubbo/config/spring/beans/factory/annotation/AnnotationPropertyValuesAdapterTest.java:98:        Assert.assertEquals(true, referenceBean.isGeneric());
./dubbo-config/dubbo-config-spring/src/test/java/org/apache/dubbo/config/spring/beans/factory/annotation/ReferenceBeanBuilderTest.java:82:        Assert.assertEquals(true, referenceBean.isGeneric());
./dubbo-config/dubbo-config-api/src/main/java/org/apache/dubbo/config/ServiceConfig.java:1004:    public String getGeneric() {
./dubbo-config/dubbo-config-api/src/main/java/org/apache/dubbo/config/ReferenceConfig.java:224:        if (getGeneric() == null && getConsumer() != null) {
./dubbo-config/dubbo-config-api/src/main/java/org/apache/dubbo/config/ReferenceConfig.java:225:            setGeneric(getConsumer().getGeneric());
./dubbo-config/dubbo-config-api/src/main/java/org/apache/dubbo/config/ReferenceConfig.java:227:        if (ProtocolUtils.isGeneric(getGeneric())) {
./dubbo-config/dubbo-config-api/src/main/java/org/apache/dubbo/config/ReferenceConfig.java:283:        if (!isGeneric()) {
./dubbo-config/dubbo-config-api/src/main/java/org/apache/dubbo/config/ReferenceConfig.java:533:        if (isGeneric()
./dubbo-config/dubbo-config-api/src/main/java/org/apache/dubbo/config/ReferenceConfig.java:534:                || (getConsumer() != null && getConsumer().isGeneric())) {
./dubbo-config/dubbo-config-api/src/main/java/org/apache/dubbo/config/AbstractConfig.java:489:    public Map<String, String> getMetaData() {
./dubbo-config/dubbo-config-api/src/main/java/org/apache/dubbo/config/context/ConfigConfigurationAdapter.java:32:        this.metaData = config.getMetaData();
./dubbo-config/dubbo-config-api/src/main/java/org/apache/dubbo/config/AbstractReferenceConfig.java:106:    public Boolean isGeneric() {
./dubbo-config/dubbo-config-api/src/main/java/org/apache/dubbo/config/AbstractReferenceConfig.java:116:    public String getGeneric() {
./dubbo-config/dubbo-config-api/src/test/java/org/apache/dubbo/config/AbstractReferenceConfigTest.java:57:        assertThat(referenceConfig.isGeneric(), is(true));
./dubbo-config/dubbo-config-api/src/test/java/org/apache/dubbo/config/ServiceConfigTest.java:228:        assertThat(service.getGeneric(), equalTo(GENERIC_SERIALIZATION_DEFAULT));
./dubbo-config/dubbo-config-api/src/test/java/org/apache/dubbo/config/ServiceConfigTest.java:230:        assertThat(service.getGeneric(), equalTo(GENERIC_SERIALIZATION_NATIVE_JAVA));
./dubbo-config/dubbo-config-api/src/test/java/org/apache/dubbo/config/ServiceConfigTest.java:232:        assertThat(service.getGeneric(), equalTo(GENERIC_SERIALIZATION_BEAN));
./dubbo-config/dubbo-config-api/src/test/java/org/apache/dubbo/config/AbstractConfigTest.java:493:        Map<String, String> metaData = overrideConfig.getMetaData();
./dubbo-config/dubbo-config-api/src/test/java/org/apache/dubbo/config/builders/ServiceBuilderTest.java:80:        assertThat(builder.build().getGeneric(), equalTo(GENERIC_SERIALIZATION_DEFAULT));
./dubbo-config/dubbo-config-api/src/test/java/org/apache/dubbo/config/builders/ServiceBuilderTest.java:82:        assertThat(builder.build().getGeneric(), equalTo(GENERIC_SERIALIZATION_NATIVE_JAVA));
./dubbo-config/dubbo-config-api/src/test/java/org/apache/dubbo/config/builders/ServiceBuilderTest.java:84:        assertThat(builder.build().getGeneric(), equalTo(GENERIC_SERIALIZATION_BEAN));
./dubbo-config/dubbo-config-api/src/test/java/org/apache/dubbo/config/builders/ServiceBuilderTest.java:123:        assertThat(config.getGeneric(), equalTo(GENERIC_SERIALIZATION_DEFAULT));
./dubbo-config/dubbo-config-api/src/test/java/org/apache/dubbo/config/builders/AbstractReferenceBuilderTest.java:48:        Assertions.assertTrue(builder.build().isGeneric());
./dubbo-config/dubbo-config-api/src/test/java/org/apache/dubbo/config/builders/AbstractReferenceBuilderTest.java:50:        Assertions.assertFalse(builder.build().isGeneric());
./dubbo-config/dubbo-config-api/src/test/java/org/apache/dubbo/config/builders/AbstractReferenceBuilderTest.java:57:        Assertions.assertEquals("generic", builder.build().getGeneric());
./dubbo-config/dubbo-config-api/src/test/java/org/apache/dubbo/config/builders/AbstractReferenceBuilderTest.java:121:        Assertions.assertTrue(config.isGeneric());

~~~

#### 2. bash

~~~
cd /testbed; cat dubbo-config/dubbo-config-api/src/test/java/org/apache/dubbo/config/AbstractConfigTest.java dubbo-config/dubbo-config-api/src/test/java/org/apache/dubbo/config/AbstractReferenceConfigTest.java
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
package org.apache.dubbo.config;

import org.apache.dubbo.common.config.Environment;
import org.apache.dubbo.common.utils.ConfigUtils;
import org.apache.dubbo.config.api.Greeting;
import org.apache.dubbo.config.support.Parameter;

import org.hamcrest.Matchers;
import org.junit.jupiter.api.Assertions;
import org.junit.jupiter.api.Test;

import java.lang.annotation.ElementType;
import java.lang.annotation.Retention;
import java.lang.annotation.RetentionPolicy;
import java.lang.annotation.Target;
import java.lang.reflect.Field;
import java.util.Collections;
import java.util.HashMap;
import java.util.Map;
import java.util.Properties;

import static org.hamcrest.MatcherAssert.assertThat;
import static org.junit.jupiter.api.Assertions.assertTrue;
import static org.junit.jupiter.api.Assertions.fail;

public class AbstractConfigTest {

    //FIXME
    /*@Test
    public void testAppendProperties1() throws Exception {
        try {
            System.setProperty("dubbo.properties.i", "1");
            System.setProperty("dubbo.properties.c", "c");
            System.setProperty("dubbo.properties.b", "2");
            System.setProperty("dubbo.properties.d", "3");
            System.setProperty("dubbo.properties.f", "4");
            System.setProperty("dubbo.properties.l", "5");
            System.setProperty("dubbo.properties.s", "6");
            System.setProperty("dubbo.properties.str", "dubbo");
            System.setProperty("dubbo.properties.bool", "true");
            PropertiesConfig config = new PropertiesConfig();
            AbstractConfig.appendProperties(config);
            Assertions.assertEquals(1, config.getI());
            Assertions.assertEquals('c', config.getC());
            Assertions.assertEquals((byte) 0x02, config.getB());
            Assertions.assertEquals(3d, config.getD());
            Assertions.assertEquals(4f, config.getF());
            Assertions.assertEquals(5L, config.getL());
            Assertions.assertEquals(6, config.getS());
            Assertions.assertEquals("dubbo", config.getStr());
            Assertions.assertTrue(config.isBool());
        } finally {
            System.clearProperty("dubbo.properties.i");
            System.clearProperty("dubbo.properties.c");
            System.clearProperty("dubbo.properties.b");
            System.clearProperty("dubbo.properties.d");
            System.clearProperty("dubbo.properties.f");
            System.clearProperty("dubbo.properties.l");
            System.clearProperty("dubbo.properties.s");
            System.clearProperty("dubbo.properties.str");
            System.clearProperty("dubbo.properties.bool");
        }
    }

    @Test
    public void testAppendProperties2() throws Exception {
        try {
            System.setProperty("dubbo.properties.two.i", "2");
            PropertiesConfig config = new PropertiesConfig("two");
            AbstractConfig.appendProperties(config);
            Assertions.assertEquals(2, config.getI());
        } finally {
            System.clearProperty("dubbo.properties.two.i");
        }
    }

    @Test
    public void testAppendProperties3() throws Exception {
        try {
            Properties p = new Properties();
            p.put("dubbo.properties.str", "dubbo");
            ConfigUtils.setProperties(p);
            PropertiesConfig config = new PropertiesConfig();
            AbstractConfig.appendProperties(config);
            Assertions.assertEquals("dubbo", config.getStr());
        } finally {
            System.clearProperty(Constants.DUBBO_PROPERTIES_KEY);
            ConfigUtils.setProperties(null);
        }
    }*/

    @Test
    public void testAppendParameters1() throws Exception {
        Map<String, String> parameters = new HashMap<String, String>();
        parameters.put("default.num", "one");
        parameters.put("num", "ONE");
        AbstractConfig.appendParameters(parameters, new ParameterConfig(1, "hello/world", 30, "password"), "prefix");
        Assertions.assertEquals("one", parameters.get("prefix.key.1"));
        Assertions.assertEquals("two", parameters.get("prefix.key.2"));
        Assertions.assertEquals("ONE,one,1", parameters.get("prefix.num"));
        Assertions.assertEquals("hello%2Fworld", parameters.get("prefix.naming"));
        Assertions.assertEquals("30", parameters.get("prefix.age"));
        Assertions.assertFalse(parameters.containsKey("prefix.key-2"));
        Assertions.assertFalse(parameters.containsKey("prefix.secret"));
    }

    @Test
    public void testAppendParameters2() throws Exception {
        Assertions.assertThrows(IllegalStateException.class, () -> {
            Map<String, String> parameters = new HashMap<String, String>();
            AbstractConfig.appendParameters(parameters, new ParameterConfig());
        });
    }

    @Test
    public void testAppendParameters3() throws Exception {
        Map<String, String> parameters = new HashMap<String, String>();
        AbstractConfig.appendParameters(parameters, null);
        assertTrue(parameters.isEmpty());
    }

    @Test
    public void testAppendParameters4() throws Exception {
        Map<String, String> parameters = new HashMap<String, String>();

...[22797 characters omitted]...
       public AttributeConfig(char letter, boolean activate, byte flag) {
            this.letter = letter;
            this.activate = activate;
            this.flag = flag;
        }

        @Parameter(attribute = true, key = "let")
        public char getLetter() {
            return letter;
        }

        public void setLetter(char letter) {
            this.letter = letter;
        }

        @Parameter(attribute = true)
        public boolean isActivate() {
            return activate;
        }

        public void setActivate(boolean activate) {
            this.activate = activate;
        }

        public byte getFlag() {
            return flag;
        }

        public void setFlag(byte flag) {
            this.flag = flag;
        }
    }

    private static class AnnotationConfig extends AbstractConfig {
        private Class interfaceClass;
        private String filter;
        private String listener;
        private Map<String, String> parameters;
        private String[] configFields;

        public Class getInterface() {
            return interfaceClass;
        }

        public void setInterface(Class interfaceName) {
            this.interfaceClass = interfaceName;
        }

        public String getFilter() {
            return filter;
        }

        public void setFilter(String filter) {
            this.filter = filter;
        }

        public String getListener() {
            return listener;
        }

        public void setListener(String listener) {
            this.listener = listener;
        }

        public Map<String, String> getParameters() {
            return parameters;
        }

        public void setParameters(Map<String, String> parameters) {
            this.parameters = parameters;
        }

        public String[] getConfigFields() {
            return configFields;
        }

        public void setConfigFields(String[] configFields) {
            this.configFields = configFields;
        }
    }

    protected static void setOsEnv(Map<String, String> newenv) throws Exception {
        try {
            Class<?> processEnvironmentClass = Class.forName("java.lang.ProcessEnvironment");
            Field theEnvironmentField = processEnvironmentClass.getDeclaredField("theEnvironment");
            theEnvironmentField.setAccessible(true);
            Map<String, String> env = (Map<String, String>) theEnvironmentField.get(null);
            env.putAll(newenv);
            Field theCaseInsensitiveEnvironmentField = processEnvironmentClass.getDeclaredField("theCaseInsensitiveEnvironment");
            theCaseInsensitiveEnvironmentField.setAccessible(true);
            Map<String, String> cienv = (Map<String, String>) theCaseInsensitiveEnvironmentField.get(null);
            cienv.putAll(newenv);
        } catch (NoSuchFieldException e) {
            Class[] classes = Collections.class.getDeclaredClasses();
            Map<String, String> env = System.getenv();
            for (Class cl : classes) {
                if ("java.util.Collections$UnmodifiableMap".equals(cl.getName())) {
                    Field field = cl.getDeclaredField("m");
                    field.setAccessible(true);
                    Object obj = field.get(env);
                    Map<String, String> map = (Map<String, String>) obj;
                    map.clear();
                    map.putAll(newenv);
                }
            }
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
 *      http://www.apache.org/licenses/LICENSE-2.0
 *
 * Unless required by applicable law or agreed to in writing, software
 * distributed under the License is distributed on an "AS IS" BASIS,
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * See the License for the specific language governing permissions and
 * limitations under the License.
 */

package org.apache.dubbo.config;

import org.apache.dubbo.remoting.Constants;

import org.junit.jupiter.api.Test;

import java.util.HashMap;
import java.util.Map;

import static org.apache.dubbo.rpc.cluster.Constants.CLUSTER_STICKY_KEY;
import static org.apache.dubbo.rpc.Constants.INVOKER_LISTENER_KEY;
import static org.apache.dubbo.rpc.Constants.REFERENCE_FILTER_KEY;
import static org.apache.dubbo.rpc.Constants.STUB_EVENT_KEY;
import static org.hamcrest.MatcherAssert.assertThat;
import static org.hamcrest.Matchers.equalTo;
import static org.hamcrest.Matchers.hasKey;
import static org.hamcrest.Matchers.hasValue;
import static org.hamcrest.Matchers.is;

public class AbstractReferenceConfigTest {

    @Test
    public void testCheck() throws Exception {
        ReferenceConfig referenceConfig = new ReferenceConfig();
        referenceConfig.setCheck(true);
        assertThat(referenceConfig.isCheck(), is(true));
    }

    @Test
    public void testInit() throws Exception {
        ReferenceConfig referenceConfig = new ReferenceConfig();
        referenceConfig.setInit(true);
        assertThat(referenceConfig.isInit(), is(true));
    }

    @Test
    public void testGeneric() throws Exception {
        ReferenceConfig referenceConfig = new ReferenceConfig();
        referenceConfig.setGeneric(true);
        assertThat(referenceConfig.isGeneric(), is(true));
        Map<String, String> parameters = new HashMap<String, String>();
        AbstractInterfaceConfig.appendParameters(parameters, referenceConfig);
        // FIXME: not sure why AbstractReferenceConfig has both isGeneric and getGeneric
        assertThat(parameters, hasKey("generic"));
    }

    @Test
    public void testInjvm() throws Exception {
        ReferenceConfig referenceConfig = new ReferenceConfig();
        referenceConfig.setInit(true);
        assertThat(referenceConfig.isInit(), is(true));
    }

    @Test
    public void testFilter() throws Exception {
        ReferenceConfig referenceConfig = new ReferenceConfig();
        referenceConfig.setFilter("mockfilter");
        assertThat(referenceConfig.getFilter(), equalTo("mockfilter"));
        Map<String, String> parameters = new HashMap<String, String>();
        parameters.put(REFERENCE_FILTER_KEY, "prefilter");
        AbstractInterfaceConfig.appendParameters(parameters, referenceConfig);
        assertThat(parameters, hasValue("prefilter,mockfilter"));
    }

    @Test
    public void testListener() throws Exception {
        ReferenceConfig referenceConfig = new ReferenceConfig();
        referenceConfig.setListener("mockinvokerlistener");
        assertThat(referenceConfig.getListener(), equalTo("mockinvokerlistener"));
        Map<String, String> parameters = new HashMap<String, String>();
        parameters.put(INVOKER_LISTENER_KEY, "prelistener");
        AbstractInterfaceConfig.appendParameters(parameters, referenceConfig);
        assertThat(parameters, hasValue("prelistener,mockinvokerlistener"));
    }

    @Test
    public void testLazy() throws Exception {
        ReferenceConfig referenceConfig = new ReferenceConfig();
        referenceConfig.setLazy(true);
        assertThat(referenceConfig.getLazy(), is(true));
    }

    @Test
    public void testOnconnect() throws Exception {
        ReferenceConfig referenceConfig = new ReferenceConfig();
        referenceConfig.setOnconnect("onConnect");
        assertThat(referenceConfig.getOnconnect(), equalTo("onConnect"));
        assertThat(referenceConfig.getStubevent(), is(true));
    }

    @Test
    public void testOndisconnect() throws Exception {
        ReferenceConfig referenceConfig = new ReferenceConfig();
        referenceConfig.setOndisconnect("onDisconnect");
        assertThat(referenceConfig.getOndisconnect(), equalTo("onDisconnect"));
        assertThat(referenceConfig.getStubevent(), is(true));
    }

    @Test
    public void testStubevent() throws Exception {
        ReferenceConfig referenceConfig = new ReferenceConfig();
        referenceConfig.setOnconnect("onConnect");
        Map<String, String> parameters = new HashMap<String, String>();
        AbstractInterfaceConfig.appendParameters(parameters, referenceConfig);
        assertThat(parameters, hasKey(STUB_EVENT_KEY));
    }

    @Test
    public void testReconnect() throws Exception {
        ReferenceConfig referenceConfig = new ReferenceConfig();
        referenceConfig.setReconnect("reconnect");
        Map<String, String> parameters = new HashMap<String, String>();
        AbstractInterfaceConfig.appendParameters(parameters, referenceConfig);
        assertThat(referenceConfig.getReconnect(), equalTo("reconnect"));
        assertThat(parameters, hasKey(Constants.RECONNECT_KEY));
    }

    @Test
    public void testSticky() throws Exception {
        ReferenceConfig referenceConfig = new ReferenceConfig();
        referenceConfig.setSticky(true);
        Map<String, String> parameters = new HashMap<String, String>();
        AbstractInterfaceConfig.appendParameters(parameters, referenceConfig);
        assertThat(referenceConfig.getSticky(), is(true));
        assertThat(parameters, hasKey(CLUSTER_STICKY_KEY));
    }

    @Test
    public void testVersion() throws Exception {
        ReferenceConfig referenceConfig = new ReferenceConfig();
        referenceConfig.setVersion("version");
        assertThat(referenceConfig.getVersion(), equalTo("version"));
    }

    @Test
    public void testGroup() throws Exception {
        ReferenceConfig referenceConfig = new ReferenceConfig();
        referenceConfig.setGroup("group");
        assertThat(referenceConfig.getGroup(), equalTo("group"));
    }

    private static class ReferenceConfig extends AbstractReferenceConfig {

    }
}

~~~

#### 3. bash

~~~
cd /testbed/dubbo-config/dubbo-config-api/src/main/java/org/apache/dubbo/config; sed -n 150,420p AbstractConfig.java
~~~

**Result 3**

~~~
exit code 0, 0.2s

    protected static void appendParameters(Map<String, String> parameters, Object config) {
        appendParameters(parameters, config, null);
    }

    @SuppressWarnings("unchecked")
    protected static void appendParameters(Map<String, String> parameters, Object config, String prefix) {
        if (config == null) {
            return;
        }
        Method[] methods = config.getClass().getMethods();
        for (Method method : methods) {
            try {
                String name = method.getName();
                if (MethodUtils.isGetter(method)) {
                    Parameter parameter = method.getAnnotation(Parameter.class);
                    if (method.getReturnType() == Object.class || parameter != null && parameter.excluded()) {
                        continue;
                    }
                    String key;
                    if (parameter != null && parameter.key().length() > 0) {
                        key = parameter.key();
                    } else {
                        key = calculatePropertyFromGetter(name);
                    }
                    Object value = method.invoke(config);
                    String str = String.valueOf(value).trim();
                    if (value != null && str.length() > 0) {
                        if (parameter != null && parameter.escaped()) {
                            str = URL.encode(str);
                        }
                        if (parameter != null && parameter.append()) {
                            String pre = parameters.get(DEFAULT_KEY + "." + key);
                            if (pre != null && pre.length() > 0) {
                                str = pre + "," + str;
                            }
                            pre = parameters.get(key);
                            if (pre != null && pre.length() > 0) {
                                str = pre + "," + str;
                            }
                        }
                        if (prefix != null && prefix.length() > 0) {
                            key = prefix + "." + key;
                        }
                        parameters.put(key, str);
                    } else if (parameter != null && parameter.required()) {
                        throw new IllegalStateException(config.getClass().getSimpleName() + "." + key + " == null");
                    }
                } else if ("getParameters".equals(name)
                        && Modifier.isPublic(method.getModifiers())
                        && method.getParameterTypes().length == 0
                        && method.getReturnType() == Map.class) {
                    Map<String, String> map = (Map<String, String>) method.invoke(config, new Object[0]);
                    if (map != null && map.size() > 0) {
                        String pre = (prefix != null && prefix.length() > 0 ? prefix + "." : "");
                        for (Map.Entry<String, String> entry : map.entrySet()) {
                            parameters.put(pre + entry.getKey().replace('-', '.'), entry.getValue());
                        }
                    }
                }
            } catch (Exception e) {
                throw new IllegalStateException(e.getMessage(), e);
            }
        }
    }

    @Deprecated
    protected static void appendAttributes(Map<String, Object> parameters, Object config) {
        appendAttributes(parameters, config, null);
    }

    @Deprecated
    protected static void appendAttributes(Map<String, Object> parameters, Object config, String prefix) {
        if (config == null) {
            return;
        }
        Method[] methods = config.getClass().getMethods();
        for (Method method : methods) {
            try {
                Parameter parameter = method.getAnnotation(Parameter.class);
                if (parameter == null || !parameter.attribute()) {
                    continue;
                }
                String name = method.getName();
                if (MethodUtils.isGetter(method)) {
                    String key;
                    if (parameter.key().length() > 0) {
                        key = parameter.key();
                    } else {
                        key = calculateAttributeFromGetter(name);
                    }
                    Object value = method.invoke(config);
                    if (value != null) {
                        if (prefix != null && prefix.length() > 0) {
                            key = prefix + "." + key;
                        }
                        parameters.put(key, value);
                    }
                }
            } catch (Exception e) {
                throw new IllegalStateException(e.getMessage(), e);
            }
        }
    }

    protected static ConsumerMethodModel.AsyncMethodInfo convertMethodConfig2AsyncInfo(MethodConfig methodConfig) {
        if (methodConfig == null || (methodConfig.getOninvoke() == null && methodConfig.getOnreturn() == null && methodConfig.getOnthrow() == null)) {
            return null;
        }

        //check config conflict
        if (Boolean.FALSE.equals(methodConfig.isReturn()) && (methodConfig.getOnreturn() != null || methodConfig.getOnthrow() != null)) {
            throw new IllegalStateException("method config error : return attribute must be set true when onreturn or onthrow has been set.");
        }

        ConsumerMethodModel.AsyncMethodInfo asyncMethodInfo = new ConsumerMethodModel.AsyncMethodInfo();

        asyncMethodInfo.setOninvokeInstance(methodConfig.getOninvoke());
        asyncMethodInfo.setOnreturnInstance(methodConfig.getOnreturn());
        asyncMethodInfo.setOnthrowInstance(methodConfig.getOnthrow());

        try {
            String oninvokeMethod = methodConfig.getOninvokeMethod();
            if (StringUtils.isNotEmpty(oninvokeMethod)) {
                asyncMethodInfo.setOninvokeMethod(getMethodByName(methodConfig.getOninvoke().getClass(), oninvokeMethod));
            }

            String onreturnMethod = methodConfig.getOnreturnMethod();
            if (StringUtils.isNotEmpty(onreturnMethod)) {
                asyncMethodInfo.setOnreturnMethod(getMethodByName(methodConfig.getOnreturn().getClass(), onreturnMethod));
            }

            String onthrowMethod = methodConfig.getOnthrowMethod();
            if (StringUtils.isNotEmpty(onthrowMethod)) {
                asyncMethodInfo.setOnthrowMethod(getMethodByName(methodConfig.getOnthrow().getClass(), onthrowMethod));
            }
        } catch (Exception e) {
            throw new IllegalStateException(e.getMessage(), e);
        }

        return asyncMethodInfo;
    }

    private static Method getMethodByName(Class<?> clazz, String methodName) {
        try {
            return ReflectUtils.findMethodByMethodName(clazz, methodName);
        } catch (Exception e) {
            throw new IllegalStateException(e);
        }
    }


    protected static void checkExtension(Class<?> type, String property, String value) {
        checkName(property, value);
        if (StringUtils.isNotEmpty(value)
                && !ExtensionLoader.getExtensionLoader(type).hasExtension(value)) {
            throw new IllegalStateException("No such extension " + value + " for " + property + "/" + type.getName());
        }
    }

    /**
     * Check whether there is a <code>Extension</code> who's name (property) is <code>value</code> (special treatment is
     * required)
     *
     * @param type     The Extension type
     * @param property The extension key
     * @param value    The Extension name
     */
    protected static void checkMultiExtension(Class<?> type, String property, String value) {
        checkMultiName(property, value);
        if (StringUtils.isNotEmpty(value)) {
            String[] values = value.split("\\s*[,]+\\s*");
            for (String v : values) {
                if (v.startsWith(REMOVE_VALUE_PREFIX)) {
                    v = v.substring(1);
                }
                if (DEFAULT_KEY.equals(v)) {
                    continue;
                }
                if (!ExtensionLoader.getExtensionLoader(type).hasExtension(v)) {
                    throw new IllegalStateException("No such extension " + v + " for " + property + "/" + type.getName());
                }
            }
        }
    }

    protected static void checkLength(String property, String value) {
        checkProperty(property, value, MAX_LENGTH, null);
    }

    protected static void checkPathLength(String property, String value) {
        checkProperty(property, value, MAX_PATH_LENGTH, null);
    }

    protected static void checkName(String property, String value) {
        checkProperty(property, value, MAX_LENGTH, PATTERN_NAME);
    }

    protected static void checkNameHasSymbol(String property, String value) {
        checkProperty(property, value, MAX_LENGTH, PATTERN_NAME_HAS_SYMBOL);
    }

    protected static void checkKey(String property, String value) {
        checkProperty(property, value, MAX_LENGTH, PATTERN_KEY);
    }

    protected static void checkMultiName(String property, String value) {
        checkProperty(property, value, MAX_LENGTH, PATTERN_MULTI_NAME);
    }

    protected static void checkPathName(String property, String value) {
        checkProperty(property, value, MAX_PATH_LENGTH, PATTERN_PATH);
    }

    protected static void checkMethodName(String property, String value) {
        checkProperty(property, value, MAX_LENGTH, PATTERN_METHOD_NAME);
    }

    protected static void checkParameterName(Map<String, String> parameters) {
        if (CollectionUtils.isEmptyMap(parameters)) {
            return;
        }
        for (Map.Entry<String, String> entry : parameters.entrySet()) {
            checkNameHasSymbol(entry.getKey(), entry.getValue());
        }
    }

    protected static void checkProperty(String property, String value, int maxlength, Pattern pattern) {
        if (StringUtils.isEmpty(value)) {
            return;
        }
        if (value.length() > maxlength) {
            throw new IllegalStateException("Invalid " + property + "=\"" + value + "\" is longer than " + maxlength);
        }
        if (pattern != null) {
            Matcher matcher = pattern.matcher(value);
            if (!matcher.matches()) {
                throw new IllegalStateException("Invalid " + property + "=\"" + value + "\" contains illegal " +
                        "character, only digit, letter, '-', '_' or '.' is legal.");
            }
        }
    }

    protected static Set<String> getSubProperties(Map<String, String> properties, String prefix) {
        return properties.keySet().stream().filter(k -> k.contains(prefix)).map(k -> {
            k = k.substring(prefix.length());
            return k.substring(0, k.indexOf("."));
        }).collect(Collectors.toSet());
    }

    private static String extractPropertyName(Class<?> clazz, Method setter) throws Exception {
        String propertyName = setter.getName().substring("set".length());
        Method getter = null;
        try {
            getter = clazz.getMethod("get" + propertyName);
        } catch (NoSuchMethodException e) {
            getter = clazz.getMethod("is" + propertyName);
        }
        Parameter parameter = getter.getAnnotation(Parameter.class);
        if (parameter != null && StringUtils.isNotEmpty(parameter.key()) && parameter.useKeyAsProperty()) {
            propertyName = parameter.key();
        } else {
            propertyName = propertyName.substring(0, 1).toLowerCase() + propertyName.substring(1);
        }
        return propertyName;
    }

    private static String calculatePropertyFromGetter(String name) {
        int i = name.startsWith("get") ? 3 : 2;
        return StringUtils.camelToSplitName(name.substring(i, i + 1).toLowerCase() + name.substring(i + 1), ".");
    }

~~~

#### 4. bash

~~~
cd /testbed/dubbo-config/dubbo-config-api/src/main/java/org/apache/dubbo/config; sed -n 420,680p AbstractConfig.java; cat context/ConfigConfigurationAdapter.java | sed -n 17,80p; cat support/Parameter.java | sed -n 17,80p
~~~

**Result 4**

~~~
exit code 0, 0.2s
    }

    private static String calculateAttributeFromGetter(String getter) {
        int i = getter.startsWith("get") ? 3 : 2;
        return getter.substring(i, i + 1).toLowerCase() + getter.substring(i + 1);
    }

    @Parameter(excluded = true)
    public String getId() {
        return id;
    }

    public void setId(String id) {
        this.id = id;
    }

    public void updateIdIfAbsent(String value) {
        if (StringUtils.isNotEmpty(value) && StringUtils.isEmpty(id)) {
            this.id = value;
        }
    }

    protected void appendAnnotation(Class<?> annotationClass, Object annotation) {
        Method[] methods = annotationClass.getMethods();
        for (Method method : methods) {
            if (method.getDeclaringClass() != Object.class
                    && method.getReturnType() != void.class
                    && method.getParameterTypes().length == 0
                    && Modifier.isPublic(method.getModifiers())
                    && !Modifier.isStatic(method.getModifiers())) {
                try {
                    String property = method.getName();
                    if ("interfaceClass".equals(property) || "interfaceName".equals(property)) {
                        property = "interface";
                    }
                    String setter = "set" + property.substring(0, 1).toUpperCase() + property.substring(1);
                    Object value = method.invoke(annotation);
                    if (value != null && !value.equals(method.getDefaultValue())) {
                        Class<?> parameterType = ReflectUtils.getBoxedClass(method.getReturnType());
                        if ("filter".equals(property) || "listener".equals(property)) {
                            parameterType = String.class;
                            value = StringUtils.join((String[]) value, ",");
                        } else if ("parameters".equals(property)) {
                            parameterType = Map.class;
                            value = CollectionUtils.toStringMap((String[]) value);
                        }
                        try {
                            Method setterMethod = getClass().getMethod(setter, parameterType);
                            setterMethod.invoke(this, value);
                        } catch (NoSuchMethodException e) {
                            // ignore
                        }
                    }
                } catch (Throwable e) {
                    logger.error(e.getMessage(), e);
                }
            }
        }
    }

    /**
     * Should be called after Config was fully initialized.
     * // FIXME: this method should be completely replaced by appendParameters
     *
     * @return
     * @see AbstractConfig#appendParameters(Map, Object, String)
     * <p>
     * Notice! This method should include all properties in the returning map, treat @Parameter differently compared to appendParameters.
     */
    public Map<String, String> getMetaData() {
        Map<String, String> metaData = new HashMap<>();
        Method[] methods = this.getClass().getMethods();
        for (Method method : methods) {
            try {
                String name = method.getName();
                if (MethodUtils.isMetaMethod(method)) {
                    String prop = calculateAttributeFromGetter(name);
                    String key;
                    Parameter parameter = method.getAnnotation(Parameter.class);
                    if (parameter != null && parameter.key().length() > 0 && parameter.useKeyAsProperty()) {
                        key = parameter.key();
                    } else {
                        key = prop;
                    }
                    // treat url and configuration differently, the value should always present in configuration though it may not need to present in url.
                    //if (method.getReturnType() == Object.class || parameter != null && parameter.excluded()) {
                    if (method.getReturnType() == Object.class) {
                        metaData.put(key, null);
                        continue;
                    }
                    Object value = method.invoke(this);
                    String str = String.valueOf(value).trim();
                    if (value != null && str.length() > 0) {
                        metaData.put(key, str);
                    } else {
                        metaData.put(key, null);
                    }
                } else if ("getParameters".equals(name)
                        && Modifier.isPublic(method.getModifiers())
                        && method.getParameterTypes().length == 0
                        && method.getReturnType() == Map.class) {
                    Map<String, String> map = (Map<String, String>) method.invoke(this, new Object[0]);
                    if (map != null && map.size() > 0) {
//                            String pre = (prefix != null && prefix.length() > 0 ? prefix + "." : "");
                        for (Map.Entry<String, String> entry : map.entrySet()) {
                            metaData.put(entry.getKey().replace('-', '.'), entry.getValue());
                        }
                    }
                }
            } catch (Exception e) {
                throw new IllegalStateException(e.getMessage(), e);
            }
        }
        return metaData;
    }

    @Parameter(excluded = true)
    public String getPrefix() {
        return StringUtils.isNotEmpty(prefix) ? prefix : (CommonConstants.DUBBO + "." + getTagName(this.getClass()));
    }

    public void setPrefix(String prefix) {
        this.prefix = prefix;
    }

    /**
     * TODO: Currently, only support overriding of properties explicitly defined in Config class, doesn't support
     * overriding of customized parameters stored in 'parameters'.
     */
    public void refresh() {
        try {
            CompositeConfiguration compositeConfiguration = Environment.getInstance().getConfiguration(getPrefix(), getId());
            Configuration config = new ConfigConfigurationAdapter(this);
            if (Environment.getInstance().isConfigCenterFirst()) {
                // The sequence would be: SystemConfiguration -> AppExternalConfiguration -> ExternalConfiguration -> AbstractConfig -> PropertiesConfiguration
                compositeConfiguration.addConfiguration(4, config);
            } else {
                // The sequence would be: SystemConfiguration -> AbstractConfig -> AppExternalConfiguration -> ExternalConfiguration -> PropertiesConfiguration
                compositeConfiguration.addConfiguration(2, config);
            }

            // loop methods, get override value and set the new value back to method
            Method[] methods = getClass().getMethods();
            for (Method method : methods) {
                if (MethodUtils.isSetter(method)) {
                    try {
                        String value = StringUtils.trim(compositeConfiguration.getString(extractPropertyName(getClass(), method)));
                        // isTypeMatch() is called to avoid duplicate and incorrect update, for example, we have two 'setGeneric' methods in ReferenceConfig.
                        if (StringUtils.isNotEmpty(value) && ClassUtils.isTypeMatch(method.getParameterTypes()[0], value)) {
                            method.invoke(this, ClassUtils.convertPrimitive(method.getParameterTypes()[0], value));
                        }
                    } catch (NoSuchMethodException e) {
                        logger.info("Failed to override the property " + method.getName() + " in " +
                                this.getClass().getSimpleName() +
                                ", please make sure every property has getter/setter method provided.");
                    }
                }
            }
        } catch (Exception e) {
            logger.error("Failed to override ", e);
        }
    }

    @Override
    public String toString() {
        try {
            StringBuilder buf = new StringBuilder();
            buf.append("<dubbo:");
            buf.append(getTagName(getClass()));
            Method[] methods = getClass().getMethods();
            for (Method method : methods) {
                try {
                    if (MethodUtils.isGetter(method)) {
                        String name = method.getName();
                        String key = calculateAttributeFromGetter(name);
                        Object value = method.invoke(this);
                        if (value != null) {
                            buf.append(" ");
                            buf.append(key);
                            buf.append("=\"");
                            buf.append(value);
                            buf.append("\"");
                        }
                    }
                } catch (Exception e) {
                    logger.warn(e.getMessage(), e);
                }
            }
            buf.append(" />");
            return buf.toString();
        } catch (Throwable t) {
            logger.warn(t.getMessage(), t);
            return super.toString();
        }
    }

    /**
     * FIXME check @Parameter(required=true) and any conditions that need to match.
     */
    @Parameter(excluded = true)
    public boolean isValid() {
        return true;
    }


    @Override
    public boolean equals(Object obj) {
        if (obj == null || !(obj.getClass().getName().equals(this.getClass().getName()))) {
            return false;
        }

        Method[] methods = this.getClass().getMethods();
        for (Method method1 : methods) {
            if (MethodUtils.isGetter(method1)) {
                Parameter parameter = method1.getAnnotation(Parameter.class);
                if (parameter != null && parameter.excluded()) {
                    continue;
                }
                try {
                    Method method2 = obj.getClass().getMethod(method1.getName(), method1.getParameterTypes());
                    Object value1 = method1.invoke(this, new Object[]{});
                    Object value2 = method2.invoke(obj, new Object[]{});
                    if ((value1 != null && value2 != null) && !value1.equals(value2)) {
                        return false;
                    }
                } catch (Exception e) {
                    return true;
                }
            }
        }
        return true;
    }
}
package org.apache.dubbo.config.context;

import org.apache.dubbo.common.config.Configuration;
import org.apache.dubbo.config.AbstractConfig;

import java.util.Map;

/**
 * This class receives an {@link AbstractConfig} and exposes its attributes through {@link Configuration}
 */
public class ConfigConfigurationAdapter implements Configuration {

    private Map<String, String> metaData;

    public ConfigConfigurationAdapter(AbstractConfig config) {
        this.metaData = config.getMetaData();
    }

    @Override
    public Object getInternalProperty(String key) {
        return metaData.get(key);
    }

}
package org.apache.dubbo.config.support;

import java.lang.annotation.Documented;
import java.lang.annotation.ElementType;
import java.lang.annotation.Retention;
import java.lang.annotation.RetentionPolicy;
import java.lang.annotation.Target;

/**
 * Parameter
 */
@Documented
@Retention(RetentionPolicy.RUNTIME)
@Target({ElementType.METHOD})
public @interface Parameter {

    String key() default "";

    boolean required() default false;

    boolean excluded() default false;

    boolean escaped() default false;

    boolean attribute() default false;

    boolean append() default false;

    /**
     * if {@link #key()} is specified, it will be used as the key for the annotated property when generating url.
     * by default, this key will also be used to retrieve the config value:
     * <pre>
     * {@code
     *  class ExampleConfig {
     *      // Dubbo will try to get "dubbo.example.alias_for_item=xxx" from .properties, if you want to use the original property
     *      // "dubbo.example.item=xxx", you need to set useKeyAsProperty=false.
     *      @Parameter(key = "alias_for_item")
     *      public getItem();
     *  }
     * }
     *
     * </pre>
     */
    boolean useKeyAsProperty() default true;

}
~~~

#### 5. bash

~~~
cd /testbed; grep -rn -A4 "excluded = true" --include=*.java dubbo-config dubbo-compatible | grep "public"; sed -n 210,300p dubbo-config/dubbo-config-api/src/main/java/org/apache/dubbo/config/ReferenceConfig.java; sed -n 470,620p dubbo-config/dubbo-config-api/src/test/java/org/apache/dubbo/config/AbstractConfigTest.java
~~~

**Result 5**

~~~
exit code 0, 0.2s
dubbo-config/dubbo-config-spring/src/main/java/org/apache/dubbo/config/spring/ReferenceBean.java-83-    public boolean isSingleton() {
dubbo-config/dubbo-config-api/src/main/java/org/apache/dubbo/config/ServiceConfig.java-283-    public boolean isExported() {
dubbo-config/dubbo-config-api/src/main/java/org/apache/dubbo/config/ServiceConfig.java-288-    public boolean isUnexported() {
dubbo-config/dubbo-config-api/src/main/java/org/apache/dubbo/config/ServiceConfig.java-966-    public String getPath() {
dubbo-config/dubbo-config-api/src/main/java/org/apache/dubbo/config/ServiceConfig.java-996-    public String getProviderIds() {
dubbo-config/dubbo-config-api/src/main/java/org/apache/dubbo/config/ServiceConfig.java-1051-    public String getPrefix() {
dubbo-config/dubbo-config-api/src/main/java/org/apache/dubbo/config/ArgumentConfig.java-58-    public Integer getIndex() {
dubbo-config/dubbo-config-api/src/main/java/org/apache/dubbo/config/ArgumentConfig.java-67-    public String getType() {
dubbo-config/dubbo-config-api/src/main/java/org/apache/dubbo/config/ProviderConfig.java-170-    public Boolean isDefault() {
dubbo-config/dubbo-config-api/src/main/java/org/apache/dubbo/config/ProviderConfig.java-180-    public String getHost() {
dubbo-config/dubbo-config-api/src/main/java/org/apache/dubbo/config/ProviderConfig.java-189-    public Integer getPort() {
dubbo-config/dubbo-config-api/src/main/java/org/apache/dubbo/config/ProviderConfig.java-200-    public String getPath() {
dubbo-config/dubbo-config-api/src/main/java/org/apache/dubbo/config/ProviderConfig.java-210-    public String getContextpath() {
dubbo-config/dubbo-config-api/src/main/java/org/apache/dubbo/config/ProviderConfig.java-395-    public String getDispather() {
dubbo-config/dubbo-config-api/src/main/java/org/apache/dubbo/config/RegistryConfig.java-175-    public String getAddress() {
dubbo-config/dubbo-config-api/src/main/java/org/apache/dubbo/config/RegistryConfig.java-267-    public String getTransport() {
dubbo-config/dubbo-config-api/src/main/java/org/apache/dubbo/config/RegistryConfig.java-416-    public boolean isZookeeperProtocol() {
dubbo-config/dubbo-config-api/src/main/java/org/apache/dubbo/config/RegistryConfig.java-435-    public boolean isValid() {
dubbo-config/dubbo-config-api/src/main/java/org/apache/dubbo/config/AbstractInterfaceConfig.java-793-    public String getRegistryIds() {
dubbo-config/dubbo-config-api/src/main/java/org/apache/dubbo/config/ProtocolConfig.java-223-    public String getName() {
dubbo-config/dubbo-config-api/src/main/java/org/apache/dubbo/config/ProtocolConfig.java-234-    public String getHost() {
dubbo-config/dubbo-config-api/src/main/java/org/apache/dubbo/config/ProtocolConfig.java-244-    public Integer getPort() {
dubbo-config/dubbo-config-api/src/main/java/org/apache/dubbo/config/ProtocolConfig.java-254-    public String getPath() {
dubbo-config/dubbo-config-api/src/main/java/org/apache/dubbo/config/ProtocolConfig.java-264-    public String getContextpath() {
dubbo-config/dubbo-config-api/src/main/java/org/apache/dubbo/config/ProtocolConfig.java-466-    public String getDispather() {
dubbo-config/dubbo-config-api/src/main/java/org/apache/dubbo/config/ProtocolConfig.java-557-    public boolean isValid() {
dubbo-config/dubbo-config-api/src/main/java/org/apache/dubbo/config/ApplicationConfig.java-248-    public String getRegistryIds() {
dubbo-config/dubbo-config-api/src/main/java/org/apache/dubbo/config/ApplicationConfig.java-335-    public Boolean getQosEnableCompatible() {
dubbo-config/dubbo-config-api/src/main/java/org/apache/dubbo/config/ApplicationConfig.java-344-    public Integer getQosPortCompatible() {
dubbo-config/dubbo-config-api/src/main/java/org/apache/dubbo/config/ApplicationConfig.java-353-    public Boolean getQosAcceptForeignIpCompatible() {
dubbo-config/dubbo-config-api/src/main/java/org/apache/dubbo/config/ApplicationConfig.java-381-    public boolean isValid() {
dubbo-config/dubbo-config-api/src/main/java/org/apache/dubbo/config/ConfigCenterConfig.java-128-    public String getAddress() {
dubbo-config/dubbo-config-api/src/main/java/org/apache/dubbo/config/ConfigCenterConfig.java-216-    public String getAppConfigFile() {
dubbo-config/dubbo-config-api/src/main/java/org/apache/dubbo/config/ConfigCenterConfig.java-235-    public boolean isValid() {
dubbo-config/dubbo-config-api/src/main/java/org/apache/dubbo/config/MonitorConfig.java-78-    public String getAddress() {
dubbo-config/dubbo-config-api/src/main/java/org/apache/dubbo/config/MonitorConfig.java-87-    public String getProtocol() {
dubbo-config/dubbo-config-api/src/main/java/org/apache/dubbo/config/MonitorConfig.java-96-    public String getUsername() {
dubbo-config/dubbo-config-api/src/main/java/org/apache/dubbo/config/MonitorConfig.java-105-    public String getPassword() {
dubbo-config/dubbo-config-api/src/main/java/org/apache/dubbo/config/MonitorConfig.java-156-    public boolean isValid() {
dubbo-config/dubbo-config-api/src/main/java/org/apache/dubbo/config/ReferenceConfig.java-586-    public String getUrl() {
dubbo-config/dubbo-config-api/src/main/java/org/apache/dubbo/config/ReferenceConfig.java-627-    public String getPrefix() {
dubbo-config/dubbo-config-api/src/main/java/org/apache/dubbo/config/MetadataReportConfig.java-87-    public String getAddress() {
dubbo-config/dubbo-config-api/src/main/java/org/apache/dubbo/config/MetadataReportConfig.java-165-    public String getPrefix() {
dubbo-config/dubbo-config-api/src/main/java/org/apache/dubbo/config/MetadataReportConfig.java-171-    public boolean isValid() {
dubbo-config/dubbo-config-api/src/main/java/org/apache/dubbo/config/MethodConfig.java-126-    public String getName() {
dubbo-config/dubbo-config-api/src/main/java/org/apache/dubbo/config/MethodConfig.java-241-    public Object getOnreturn() {
dubbo-config/dubbo-config-api/src/main/java/org/apache/dubbo/config/MethodConfig.java-250-    public String getOnreturnMethod() {
dubbo-config/dubbo-config-api/src/main/java/org/apache/dubbo/config/MethodConfig.java-259-    public Object getOnthrow() {
dubbo-config/dubbo-config-api/src/main/java/org/apache/dubbo/config/MethodConfig.java-268-    public String getOnthrowMethod() {
dubbo-config/dubbo-config-api/src/main/java/org/apache/dubbo/config/MethodConfig.java-277-    public Object getOninvoke() {
dubbo-config/dubbo-config-api/src/main/java/org/apache/dubbo/config/MethodConfig.java-286-    public String getOninvokeMethod() {
dubbo-config/dubbo-config-api/src/main/java/org/apache/dubbo/config/MethodConfig.java-303-    public String getService() {
dubbo-config/dubbo-config-api/src/main/java/org/apache/dubbo/config/MethodConfig.java-312-    public String getServiceId() {
dubbo-config/dubbo-config-api/src/main/java/org/apache/dubbo/config/MethodConfig.java-327-    public String getPrefix() {
dubbo-config/dubbo-config-api/src/main/java/org/apache/dubbo/config/AbstractConfig.java-428-    public String getId() {
dubbo-config/dubbo-config-api/src/main/java/org/apache/dubbo/config/AbstractConfig.java-537-    public String getPrefix() {
dubbo-config/dubbo-config-api/src/main/java/org/apache/dubbo/config/AbstractConfig.java-620-    public boolean isValid() {
dubbo-config/dubbo-config-api/src/main/java/org/apache/dubbo/config/AbstractServiceConfig.java-222-    public String getProtocolIds() {
dubbo-config/dubbo-config-api/src/main/java/org/apache/dubbo/config/AbstractReferenceConfig.java-106-    public Boolean isGeneric() {
dubbo-config/dubbo-config-api/src/test/java/org/apache/dubbo/config/AbstractConfigTest.java-573-        public String getExclude() {
dubbo-config/dubbo-config-api/src/test/java/org/apache/dubbo/config/AbstractConfigTest.java-759-        public String getSecret() {

    /**
     * This method should be called right after the creation of this class's instance, before any property in other config modules is used.
     * Check each config modules are created properly and override their properties if necessary.
     */
    public void checkAndUpdateSubConfigs() {
        if (StringUtils.isEmpty(interfaceName)) {
            throw new IllegalStateException("<dubbo:reference interface=\"\" /> interface not allow null!");
        }
        completeCompoundConfigs();
        startConfigCenter();
        // get consumer's global configuration
        checkDefault();
        this.refresh();
        if (getGeneric() == null && getConsumer() != null) {
            setGeneric(getConsumer().getGeneric());
        }
        if (ProtocolUtils.isGeneric(getGeneric())) {
            interfaceClass = GenericService.class;
        } else {
            try {
                interfaceClass = Class.forName(interfaceName, true, Thread.currentThread()
                        .getContextClassLoader());
            } catch (ClassNotFoundException e) {
                throw new IllegalStateException(e.getMessage(), e);
            }
            checkInterfaceAndMethods(interfaceClass, methods);
        }
        resolveFile();
        checkApplication();
        checkMetadataReport();
    }

    public synchronized T get() {
        checkAndUpdateSubConfigs();

        if (destroyed) {
            throw new IllegalStateException("The invoker of ReferenceConfig(" + url + ") has already destroyed!");
        }
        if (ref == null) {
            init();
        }
        return ref;
    }

    public synchronized void destroy() {
        if (ref == null) {
            return;
        }
        if (destroyed) {
            return;
        }
        destroyed = true;
        try {
            invoker.destroy();
        } catch (Throwable t) {
            logger.warn("Unexpected error occured when destroy invoker of ReferenceConfig(" + url + ").", t);
        }
        invoker = null;
        ref = null;
    }

    private void init() {
        if (initialized) {
            return;
        }
        checkStubAndLocal(interfaceClass);
        checkMock(interfaceClass);
        Map<String, String> map = new HashMap<String, String>();

        map.put(SIDE_KEY, CONSUMER_SIDE);

        appendRuntimeParameters(map);
        if (!isGeneric()) {
            String revision = Version.getVersion(interfaceClass, version);
            if (revision != null && revision.length() > 0) {
                map.put(REVISION_KEY, revision);
            }

            String[] methods = Wrapper.getWrapper(interfaceClass).getMethodNames();
            if (methods.length == 0) {
                logger.warn("No method found in service interface " + interfaceClass.getName());
                map.put(METHODS_KEY, ANY_VALUE);
            } else {
                map.put(METHODS_KEY, StringUtils.join(new HashSet<String>(Arrays.asList(methods)), COMMA_SEPARATOR));
            }
        }
        map.put(INTERFACE_KEY, interfaceName);
        appendParameters(map, metrics);
        appendParameters(map, application);
        appendParameters(map, module);
            }

            Environment.getInstance().setExternalConfigMap(external);

            overrideConfig.refresh();

            Assertions.assertEquals("value-from-config", overrideConfig.getNotConflictKey());
            Assertions.assertEquals("value-from-env", overrideConfig.getNotConflictKey2());
        } finally {
            Environment.getInstance().clearExternalConfigs();

        }
    }

    @Test
    public void tetMetaData() {
        OverrideConfig overrideConfig = new OverrideConfig();
        overrideConfig.setId("override-id");
        overrideConfig.setAddress("override-config://127.0.0.1:2181");
        overrideConfig.setProtocol("override-config");
        overrideConfig.setEscape("override-config://");
        overrideConfig.setExclude("override-config");

        Map<String, String> metaData = overrideConfig.getMetaData();
        Assertions.assertEquals("override-config://127.0.0.1:2181", metaData.get("address"));
        Assertions.assertEquals("override-config", metaData.get("protocol"));
        Assertions.assertEquals("override-config://", metaData.get("escape"));
        Assertions.assertEquals("override-config", metaData.get("exclude"));
        Assertions.assertNull(metaData.get("key"));
        Assertions.assertNull(metaData.get("key2"));
    }

    @Test
    public void testEquals() {
        ApplicationConfig application1 = new ApplicationConfig();
        ApplicationConfig application2 = new ApplicationConfig();
        application1.setName("app1");
        application2.setName("app2");
        Assertions.assertNotEquals(application1, application2);
        application1.setName("sameName");
        application2.setName("sameName");
        Assertions.assertEquals(application1, application2);

        ProtocolConfig protocol1 = new ProtocolConfig();
        protocol1.setHost("127.0.0.1");// excluded
        protocol1.setName("dubbo");
        ProtocolConfig protocol2 = new ProtocolConfig();
        protocol2.setHost("127.0.0.2");// excluded
        protocol2.setName("dubbo");
        Assertions.assertEquals(protocol1, protocol2);
    }

    @Retention(RetentionPolicy.RUNTIME)
    @Target({ElementType.ANNOTATION_TYPE})
    public @interface ConfigField {
        String value() default "";
    }

    @Retention(RetentionPolicy.RUNTIME)
    @Target({ElementType.FIELD, ElementType.METHOD, ElementType.ANNOTATION_TYPE})
    public @interface Config {
        Class<?> interfaceClass() default void.class;

        String interfaceName() default "";

        String[] filter() default {};

        String[] listener() default {};

        String[] parameters() default {};

        ConfigField[] configFields() default {};

        ConfigField configField() default @ConfigField;
    }

    private static class OverrideConfig extends AbstractInterfaceConfig {
        public String address;
        public String protocol;
        public String exclude;
        public String key;
        public String useKeyAsProperty;
        public String escape;
        public String notConflictKey;
        public String notConflictKey2;

        public String getAddress() {
            return address;
        }

        public void setAddress(String address) {
            this.address = address;
        }

        public String getProtocol() {
            return protocol;
        }

        public void setProtocol(String protocol) {
            this.protocol = protocol;
        }

        @Parameter(excluded = true)
        public String getExclude() {
            return exclude;
        }

        public void setExclude(String exclude) {
            this.exclude = exclude;
        }

        @Parameter(key = "key1", useKeyAsProperty = false)
        public String getKey() {
            return key;
        }

        public void setKey(String key) {
            this.key = key;
        }

        @Parameter(key = "key2", useKeyAsProperty = true)
        public String getUseKeyAsProperty() {
            return useKeyAsProperty;
        }

        public void setUseKeyAsProperty(String useKeyAsProperty) {
            this.useKeyAsProperty = useKeyAsProperty;
        }

        @Parameter(escaped = true)
        public String getEscape() {
            return escape;
        }

        public void setEscape(String escape) {
            this.escape = escape;
        }

        public String getNotConflictKey() {
            return notConflictKey;
        }

        public void setNotConflictKey(String notConflictKey) {
            this.notConflictKey = notConflictKey;
        }

        public String getNotConflictKey2() {
            return notConflictKey2;
        }

        public void setNotConflictKey2(String notConflictKey2) {

~~~

#### 6. bash

~~~
cd /testbed; git log --oneline -8 -- dubbo-config/dubbo-config-api/src/main/java/org/apache/dubbo/config/AbstractConfig.java; git log --oneline -S"isMetaMethod" -- dubbo-config | cat; grep -n "isGeneric" -A12 $(find . -name ProtocolUtils.java); grep -rn "MetaData\|isMetaMethod" --include=*.java dubbo-config dubbo-compatible | grep -v DataSource | head -20
~~~

**Result 6**

~~~
exit code 0, 0.5s
5c88dcb22 Merge branch 'master' of https://github.com/apache/incubator-dubbo
fba25d271 move isMetaMethod to MethodUtils (#4387)
843e2ee35 fix convertMethodConfig2AsyncInfo spelling error (#4563)
d20dc68f4 Merge branch 'master' of https://github.com/apache/incubator-dubbo
68112e404 Remove duplicate code in AbstractConfig (#4492)
5d82371e8 Use special Configuration for Configs (#4522)
6667a6f7f automatically append env parameters. (#4407)
fe3d34588 [DUBBO-3137]: step3 - start using CommonConstants (#4030)
fba25d271 move isMetaMethod to MethodUtils (#4387)
f36bed947 Code optimization (#3118)
./dubbo-rpc/dubbo-rpc-api/src/main/java/org/apache/dubbo/rpc/support/ProtocolUtils.java:55:    public static boolean isGeneric(String generic) {
./dubbo-rpc/dubbo-rpc-api/src/main/java/org/apache/dubbo/rpc/support/ProtocolUtils.java-56-        return generic != null
./dubbo-rpc/dubbo-rpc-api/src/main/java/org/apache/dubbo/rpc/support/ProtocolUtils.java-57-                && !"".equals(generic)
./dubbo-rpc/dubbo-rpc-api/src/main/java/org/apache/dubbo/rpc/support/ProtocolUtils.java-58-                && (GENERIC_SERIALIZATION_DEFAULT.equalsIgnoreCase(generic)  /* Normal generalization cal */
./dubbo-rpc/dubbo-rpc-api/src/main/java/org/apache/dubbo/rpc/support/ProtocolUtils.java-59-                || GENERIC_SERIALIZATION_NATIVE_JAVA.equalsIgnoreCase(generic) /* Streaming generalization call supporting jdk serialization */
./dubbo-rpc/dubbo-rpc-api/src/main/java/org/apache/dubbo/rpc/support/ProtocolUtils.java-60-                || GENERIC_SERIALIZATION_BEAN.equalsIgnoreCase(generic)
./dubbo-rpc/dubbo-rpc-api/src/main/java/org/apache/dubbo/rpc/support/ProtocolUtils.java-61-                || GENERIC_SERIALIZATION_PROTOBUF.equalsIgnoreCase(generic));
./dubbo-rpc/dubbo-rpc-api/src/main/java/org/apache/dubbo/rpc/support/ProtocolUtils.java-62-    }
./dubbo-rpc/dubbo-rpc-api/src/main/java/org/apache/dubbo/rpc/support/ProtocolUtils.java-63-
./dubbo-rpc/dubbo-rpc-api/src/main/java/org/apache/dubbo/rpc/support/ProtocolUtils.java-64-    public static boolean isDefaultGenericSerialization(String generic) {
./dubbo-rpc/dubbo-rpc-api/src/main/java/org/apache/dubbo/rpc/support/ProtocolUtils.java:65:        return isGeneric(generic)
./dubbo-rpc/dubbo-rpc-api/src/main/java/org/apache/dubbo/rpc/support/ProtocolUtils.java-66-                && GENERIC_SERIALIZATION_DEFAULT.equalsIgnoreCase(generic);
./dubbo-rpc/dubbo-rpc-api/src/main/java/org/apache/dubbo/rpc/support/ProtocolUtils.java-67-    }
./dubbo-rpc/dubbo-rpc-api/src/main/java/org/apache/dubbo/rpc/support/ProtocolUtils.java-68-
./dubbo-rpc/dubbo-rpc-api/src/main/java/org/apache/dubbo/rpc/support/ProtocolUtils.java-69-    public static boolean isJavaGenericSerialization(String generic) {
./dubbo-rpc/dubbo-rpc-api/src/main/java/org/apache/dubbo/rpc/support/ProtocolUtils.java:70:        return isGeneric(generic)
./dubbo-rpc/dubbo-rpc-api/src/main/java/org/apache/dubbo/rpc/support/ProtocolUtils.java-71-                && GENERIC_SERIALIZATION_NATIVE_JAVA.equalsIgnoreCase(generic);
./dubbo-rpc/dubbo-rpc-api/src/main/java/org/apache/dubbo/rpc/support/ProtocolUtils.java-72-    }
./dubbo-rpc/dubbo-rpc-api/src/main/java/org/apache/dubbo/rpc/support/ProtocolUtils.java-73-
./dubbo-rpc/dubbo-rpc-api/src/main/java/org/apache/dubbo/rpc/support/ProtocolUtils.java-74-    public static boolean isBeanGenericSerialization(String generic) {
./dubbo-rpc/dubbo-rpc-api/src/main/java/org/apache/dubbo/rpc/support/ProtocolUtils.java:75:        return isGeneric(generic) && GENERIC_SERIALIZATION_BEAN.equals(generic);
./dubbo-rpc/dubbo-rpc-api/src/main/java/org/apache/dubbo/rpc/support/ProtocolUtils.java-76-    }
./dubbo-rpc/dubbo-rpc-api/src/main/java/org/apache/dubbo/rpc/support/ProtocolUtils.java-77-
./dubbo-rpc/dubbo-rpc-api/src/main/java/org/apache/dubbo/rpc/support/ProtocolUtils.java-78-    public static boolean isProtobufGenericSerialization(String generic) {
./dubbo-rpc/dubbo-rpc-api/src/main/java/org/apache/dubbo/rpc/support/ProtocolUtils.java:79:        return isGeneric(generic) && GENERIC_SERIALIZATION_PROTOBUF.equals(generic);
./dubbo-rpc/dubbo-rpc-api/src/main/java/org/apache/dubbo/rpc/support/ProtocolUtils.java-80-    }
./dubbo-rpc/dubbo-rpc-api/src/main/java/org/apache/dubbo/rpc/support/ProtocolUtils.java-81-}
dubbo-config/dubbo-config-api/src/main/java/org/apache/dubbo/config/ServiceConfig.java:32:import org.apache.dubbo.config.invoker.DelegateProviderMetaDataInvoker;
dubbo-config/dubbo-config-api/src/main/java/org/apache/dubbo/config/ServiceConfig.java:605:                        DelegateProviderMetaDataInvoker wrapperInvoker = new DelegateProviderMetaDataInvoker(invoker, this);
dubbo-config/dubbo-config-api/src/main/java/org/apache/dubbo/config/ServiceConfig.java:612:                    DelegateProviderMetaDataInvoker wrapperInvoker = new DelegateProviderMetaDataInvoker(invoker, this);
dubbo-config/dubbo-config-api/src/main/java/org/apache/dubbo/config/invoker/DelegateProviderMetaDataInvoker.java:30:public class DelegateProviderMetaDataInvoker<T> implements Invoker {
dubbo-config/dubbo-config-api/src/main/java/org/apache/dubbo/config/invoker/DelegateProviderMetaDataInvoker.java:34:    public DelegateProviderMetaDataInvoker(Invoker<T> invoker, ServiceConfig metadata) {
dubbo-config/dubbo-config-api/src/main/java/org/apache/dubbo/config/AbstractConfig.java:489:    public Map<String, String> getMetaData() {
dubbo-config/dubbo-config-api/src/main/java/org/apache/dubbo/config/AbstractConfig.java:495:                if (MethodUtils.isMetaMethod(method)) {
dubbo-config/dubbo-config-api/src/main/java/org/apache/dubbo/config/context/ConfigConfigurationAdapter.java:32:        this.metaData = config.getMetaData();
dubbo-config/dubbo-config-api/src/test/java/org/apache/dubbo/config/invoker/DelegateProviderMetaDataInvokerTest.java:32:public class DelegateProviderMetaDataInvokerTest {
dubbo-config/dubbo-config-api/src/test/java/org/apache/dubbo/config/invoker/DelegateProviderMetaDataInvokerTest.java:44:        DelegateProviderMetaDataInvoker<Greeting> delegate =
dubbo-config/dubbo-config-api/src/test/java/org/apache/dubbo/config/invoker/DelegateProviderMetaDataInvokerTest.java:45:                new DelegateProviderMetaDataInvoker<Greeting>(invoker, service);
dubbo-config/dubbo-config-api/src/test/java/org/apache/dubbo/config/AbstractConfigTest.java:485:    public void tetMetaData() {
dubbo-config/dubbo-config-api/src/test/java/org/apache/dubbo/config/AbstractConfigTest.java:493:        Map<String, String> metaData = overrideConfig.getMetaData();

~~~

**Assistant**

~~~
The cause: `getMetaData()` writes both `isGeneric()` and `getGeneric()` under `generic`, so the last one wins. I'll check whether any other config properties collide the same way.
~~~

#### 7. bash

~~~
cd /testbed; sed -n 17,140p dubbo-common/src/main/java/org/apache/dubbo/common/utils/MethodUtils.java; grep -n "isTypeMatch" -A35 dubbo-common/src/main/java/org/apache/dubbo/common/utils/ClassUtils.java; cat dubbo-common/src/test/java/org/apache/dubbo/common/utils/MethodUtilsTest.java | sed -n 17,120p; ls dubbo-config/dubbo-config-api/target | head; grep -rn "eneric" --include=*.java dubbo-config/*/src/main dubbo-compatible/src/main | grep -v "import\|GenericService\|GenericExc" | head -50
~~~

**Result 7**

~~~
exit code 0, 0.2s
package org.apache.dubbo.common.utils;

import java.lang.reflect.Method;
import java.lang.reflect.Modifier;

public class MethodUtils {

    public static boolean isSetter(Method method) {
        return method.getName().startsWith("set")
                && !"set".equals(method.getName())
                && Modifier.isPublic(method.getModifiers())
                && method.getParameterCount() == 1
                && ClassUtils.isPrimitive(method.getParameterTypes()[0]);
    }

    public static boolean isGetter(Method method) {
        String name = method.getName();
        return (name.startsWith("get") || name.startsWith("is"))
                && !"get".equals(name) && !"is".equals(name)
                && !"getClass".equals(name) && !"getObject".equals(name)
                && Modifier.isPublic(method.getModifiers())
                && method.getParameterTypes().length == 0
                && ClassUtils.isPrimitive(method.getReturnType());
    }

    public static boolean isMetaMethod(Method method) {
        String name = method.getName();
        if (!(name.startsWith("get") || name.startsWith("is"))) {
            return false;
        }
        if ("get".equals(name)) {
            return false;
        }
        if ("getClass".equals(name)) {
            return false;
        }
        if (!Modifier.isPublic(method.getModifiers())) {
            return false;
        }
        if (method.getParameterTypes().length != 0) {
            return false;
        }
        if (!ClassUtils.isPrimitive(method.getReturnType())) {
            return false;
        }
        return true;
    }
}
281:    public static boolean isTypeMatch(Class<?> type, String value) {
282-        if ((type == boolean.class || type == Boolean.class)
283-                && !("true".equals(value) || "false".equals(value))) {
284-            return false;
285-        }
286-        return true;
287-    }
288-}
package org.apache.dubbo.common.utils;

import org.junit.jupiter.api.Assertions;
import org.junit.jupiter.api.Test;

import java.lang.reflect.Method;

public class MethodUtilsTest {

    @Test
    public void testGetMethod() {
        Method getMethod = null;
        for (Method method : MethodTestClazz.class.getMethods()) {
            if (MethodUtils.isGetter(method)) {
                getMethod = method;
            }
        }
        Assertions.assertNotNull(getMethod);
        Assertions.assertEquals("getValue", getMethod.getName());
    }

    @Test
    public void testSetMethod() {
        Method setMethod = null;
        for (Method method : MethodTestClazz.class.getMethods()) {
            if (MethodUtils.isSetter(method)) {
                setMethod = method;
            }
        }
        Assertions.assertNotNull(setMethod);
        Assertions.assertEquals("setValue", setMethod.getName());
    }

    public class MethodTestClazz {
        private String value;

        public String getValue() {
            return value;
        }

        public void setValue(String value) {
            this.value = value;
        }
    }

}
classes
dubbo-config-api-2.7.4-SNAPSHOT-sources.jar
dubbo-config-api-2.7.4-SNAPSHOT.jar
generated-sources
generated-test-sources
maven-archiver
maven-shared-archive-resources
maven-status
site
test-classes
dubbo-config/dubbo-config-api/src/main/java/com/alibaba/dubbo/config/annotation/Reference.java:44:    boolean generic() default false;
dubbo-config/dubbo-config-api/src/main/java/org/apache/dubbo/config/ServiceConfig.java:195:    private volatile String generic;
dubbo-config/dubbo-config-api/src/main/java/org/apache/dubbo/config/ServiceConfig.java:313:            if (StringUtils.isEmpty(generic)) {
dubbo-config/dubbo-config-api/src/main/java/org/apache/dubbo/config/ServiceConfig.java:314:                generic = Boolean.TRUE.toString();
dubbo-config/dubbo-config-api/src/main/java/org/apache/dubbo/config/ServiceConfig.java:325:            generic = Boolean.FALSE.toString();
dubbo-config/dubbo-config-api/src/main/java/org/apache/dubbo/config/ServiceConfig.java:535:        if (ProtocolUtils.isGeneric(generic)) {
dubbo-config/dubbo-config-api/src/main/java/org/apache/dubbo/config/ServiceConfig.java:536:            map.put(GENERIC_KEY, generic);
dubbo-config/dubbo-config-api/src/main/java/org/apache/dubbo/config/ServiceConfig.java:1004:    public String getGeneric() {
dubbo-config/dubbo-config-api/src/main/java/org/apache/dubbo/config/ServiceConfig.java:1005:        return generic;
dubbo-config/dubbo-config-api/src/main/java/org/apache/dubbo/config/ServiceConfig.java:1008:    public void setGeneric(String generic) {
dubbo-config/dubbo-config-api/src/main/java/org/apache/dubbo/config/ServiceConfig.java:1009:        if (StringUtils.isEmpty(generic)) {
dubbo-config/dubbo-config-api/src/main/java/org/apache/dubbo/config/ServiceConfig.java:1012:        if (ProtocolUtils.isGeneric(generic)) {
dubbo-config/dubbo-config-api/src/main/java/org/apache/dubbo/config/ServiceConfig.java:1013:            this.generic = generic;
dubbo-config/dubbo-config-api/src/main/java/org/apache/dubbo/config/ServiceConfig.java:1015:            throw new IllegalArgumentException("Unsupported generic type " + generic);
dubbo-config/dubbo-config-api/src/main/java/org/apache/dubbo/config/annotation/Reference.java:70:     * Whether to enable generic invocation, default value is false
dubbo-config/dubbo-config-api/src/main/java/org/apache/dubbo/config/annotation/Reference.java:72:    boolean generic() default false;
dubbo-config/dubbo-config-api/src/main/java/org/apache/dubbo/config/ReferenceConfig.java:224:        if (getGeneric() == null && getConsumer() != null) {
dubbo-config/dubbo-config-api/src/main/java/org/apache/dubbo/config/ReferenceConfig.java:225:            setGeneric(getConsumer().getGeneric());
dubbo-config/dubbo-config-api/src/main/java/org/apache/dubbo/config/ReferenceConfig.java:227:        if (ProtocolUtils.isGeneric(getGeneric())) {
dubbo-config/dubbo-config-api/src/main/java/org/apache/dubbo/config/ReferenceConfig.java:283:        if (!isGeneric()) {
dubbo-config/dubbo-config-api/src/main/java/org/apache/dubbo/config/ReferenceConfig.java:533:        if (isGeneric()
dubbo-config/dubbo-config-api/src/main/java/org/apache/dubbo/config/ReferenceConfig.java:534:                || (getConsumer() != null && getConsumer().isGeneric())) {
dubbo-config/dubbo-config-api/src/main/java/org/apache/dubbo/config/AbstractConfig.java:567:                        // isTypeMatch() is called to avoid duplicate and incorrect update, for example, we have two 'setGeneric' methods in ReferenceConfig.
dubbo-config/dubbo-config-api/src/main/java/org/apache/dubbo/config/builders/ServiceBuilder.java:69:    private String generic;
dubbo-config/dubbo-config-api/src/main/java/org/apache/dubbo/config/builders/ServiceBuilder.java:117:    public ServiceBuilder<U> generic(String generic) {
dubbo-config/dubbo-config-api/src/main/java/org/apache/dubbo/config/builders/ServiceBuilder.java:118:        this.generic = generic;
dubbo-config/dubbo-config-api/src/main/java/org/apache/dubbo/config/builders/ServiceBuilder.java:143:        serviceConfig.setGeneric(generic);
dubbo-config/dubbo-config-api/src/main/java/org/apache/dubbo/config/builders/AbstractReferenceBuilder.java:41:     * Whether to use generic interface
dubbo-config/dubbo-config-api/src/main/java/org/apache/dubbo/config/builders/AbstractReferenceBuilder.java:43:    protected String generic;
dubbo-config/dubbo-config-api/src/main/java/org/apache/dubbo/config/builders/AbstractReferenceBuilder.java:79:    public B generic(String generic) {
dubbo-config/dubbo-config-api/src/main/java/org/apache/dubbo/config/builders/AbstractReferenceBuilder.java:80:        this.generic = generic;
dubbo-config/dubbo-config-api/src/main/java/org/apache/dubbo/config/builders/AbstractReferenceBuilder.java:84:    public B generic(Boolean generic) {
dubbo-config/dubbo-config-api/src/main/java/org/apache/dubbo/config/builders/AbstractReferenceBuilder.java:85:        if (generic != null) {
dubbo-config/dubbo-config-api/src/main/java/org/apache/dubbo/config/builders/AbstractReferenceBuilder.java:86:            this.generic = generic.toString();
dubbo-config/dubbo-config-api/src/main/java/org/apache/dubbo/config/builders/AbstractReferenceBuilder.java:88:            this.generic = null;
dubbo-config/dubbo-config-api/src/main/java/org/apache/dubbo/config/builders/AbstractReferenceBuilder.java:139:        if (!StringUtils.isEmpty(generic)) {
dubbo-config/dubbo-config-api/src/main/java/org/apache/dubbo/config/builders/AbstractReferenceBuilder.java:140:            instance.setGeneric(generic);
dubbo-config/dubbo-config-api/src/main/java/org/apache/dubbo/config/AbstractReferenceConfig.java:55:     * Whether to use generic interface
dubbo-config/dubbo-config-api/src/main/java/org/apache/dubbo/config/AbstractReferenceConfig.java:57:    protected String generic;
dubbo-config/dubbo-config-api/src/main/java/org/apache/dubbo/config/AbstractReferenceConfig.java:106:    public Boolean isGeneric() {
dubbo-config/dubbo-config-api/src/main/java/org/apache/dubbo/config/AbstractReferenceConfig.java:107:        return ProtocolUtils.isGeneric(generic);
dubbo-config/dubbo-config-api/src/main/java/org/apache/dubbo/config/AbstractReferenceConfig.java:110:    public void setGeneric(Boolean generic) {
dubbo-config/dubbo-config-api/src/main/java/org/apache/dubbo/config/AbstractReferenceConfig.java:111:        if (generic != null) {
dubbo-config/dubbo-config-api/src/main/java/org/apache/dubbo/config/AbstractReferenceConfig.java:112:            this.generic = generic.toString();
dubbo-config/dubbo-config-api/src/main/java/org/apache/dubbo/config/AbstractReferenceConfig.java:116:    public String getGeneric() {
dubbo-config/dubbo-config-api/src/main/java/org/apache/dubbo/config/AbstractReferenceConfig.java:117:        return generic;
dubbo-config/dubbo-config-api/src/main/java/org/apache/dubbo/config/AbstractReferenceConfig.java:120:    public void setGeneric(String generic) {
dubbo-config/dubbo-config-api/src/main/java/org/apache/dubbo/config/AbstractReferenceConfig.java:121:        this.generic = generic;
dubbo-config/dubbo-config-spring/src/main/java/org/apache/dubbo/config/spring/status/SpringStatusChecker.java:46:            if(c instanceof GenericWebApplicationContext) { // ignore GenericXmlApplicationContext
dubbo-config/dubbo-config-spring/src/main/java/org/apache/dubbo/config/spring/beans/factory/annotation/AnnotationInjectedBeanPostProcessor.java:66: * Abstract generic {@link BeanPostProcessor} implementation for customized annotation that annotated injected-object.

~~~

#### 8. bash

~~~
cd /testbed; for f in $(find dubbo-config/*/src/main dubbo-compatible/src/main -name "*Config.java" -o -name "*Bean.java" | grep -v test); do for p in $(grep -oE "public [A-Za-z<>?, ]+ is[A-Z]\w*\(\)" $f | sed -E 's/.* is([A-Z]\w*)\(\)/\1/'); do grep -rln "get$p()" dubbo-config/*/src/main dubbo-compatible/src/main --include=*.java | sed "s|^|$f is$p <-> |"; done; done; grep -rnE "@Parameter\(.*key = " --include=*.java dubbo-config/dubbo-config-api/src/main -A3 | grep -E "Parameter|public"
~~~

#### 9. bash

~~~
{
 "command": "cd /testbed; (mvn -o -q -pl dubbo-config/dubbo-config-api -am test -DfailIfNoTests=false -Dtest='AbstractConfigTest,AbstractReferenceConfigTest,ReferenceConfigTest,AbstractReferenceBuilderTest' 2>&1 | tail -40)",
 "timeout_s": 1200
}
~~~

**Result 8**

~~~
exit code 0, 1.6s
dubbo-config/dubbo-config-api/src/main/java/org/apache/dubbo/config/ModuleConfig.java isDefault <-> dubbo-config/dubbo-config-api/src/main/java/org/apache/dubbo/config/ConsumerConfig.java
dubbo-config/dubbo-config-api/src/main/java/org/apache/dubbo/config/ConsumerConfig.java isDefault <-> dubbo-config/dubbo-config-api/src/main/java/org/apache/dubbo/config/ConsumerConfig.java
dubbo-config/dubbo-config-api/src/main/java/org/apache/dubbo/config/ProviderConfig.java isDefault <-> dubbo-config/dubbo-config-api/src/main/java/org/apache/dubbo/config/ConsumerConfig.java
dubbo-config/dubbo-config-api/src/main/java/org/apache/dubbo/config/RegistryConfig.java isDefault <-> dubbo-config/dubbo-config-api/src/main/java/org/apache/dubbo/config/ConsumerConfig.java
dubbo-config/dubbo-config-api/src/main/java/org/apache/dubbo/config/ProtocolConfig.java isDefault <-> dubbo-config/dubbo-config-api/src/main/java/org/apache/dubbo/config/ConsumerConfig.java
dubbo-config/dubbo-config-api/src/main/java/org/apache/dubbo/config/ApplicationConfig.java isDefault <-> dubbo-config/dubbo-config-api/src/main/java/org/apache/dubbo/config/ConsumerConfig.java
dubbo-config/dubbo-config-api/src/main/java/org/apache/dubbo/config/MonitorConfig.java isDefault <-> dubbo-config/dubbo-config-api/src/main/java/org/apache/dubbo/config/ConsumerConfig.java
dubbo-config/dubbo-config-api/src/main/java/org/apache/dubbo/config/AbstractServiceConfig.java isDeprecated <-> dubbo-config/dubbo-config-api/src/main/java/org/apache/dubbo/config/MethodConfig.java
dubbo-config/dubbo-config-api/src/main/java/org/apache/dubbo/config/AbstractReferenceConfig.java isGeneric <-> dubbo-config/dubbo-config-api/src/main/java/org/apache/dubbo/config/ServiceConfig.java
dubbo-config/dubbo-config-api/src/main/java/org/apache/dubbo/config/AbstractReferenceConfig.java isGeneric <-> dubbo-config/dubbo-config-api/src/main/java/org/apache/dubbo/config/ReferenceConfig.java
dubbo-config/dubbo-config-api/src/main/java/org/apache/dubbo/config/AbstractReferenceConfig.java isGeneric <-> dubbo-config/dubbo-config-api/src/main/java/org/apache/dubbo/config/AbstractReferenceConfig.java
dubbo-config/dubbo-config-api/src/main/java/org/apache/dubbo/config/ModuleConfig.java:81:    @Parameter(key = "module", required = true)
dubbo-config/dubbo-config-api/src/main/java/org/apache/dubbo/config/ModuleConfig.java-82-    public String getName() {
dubbo-config/dubbo-config-api/src/main/java/org/apache/dubbo/config/ModuleConfig.java:94:    @Parameter(key = "module.version")
dubbo-config/dubbo-config-api/src/main/java/org/apache/dubbo/config/ModuleConfig.java-95-    public String getVersion() {
dubbo-config/dubbo-config-api/src/main/java/org/apache/dubbo/config/RegistryConfig.java:406:    @Parameter(key = EXTRA_KEYS_KEY)
dubbo-config/dubbo-config-api/src/main/java/org/apache/dubbo/config/RegistryConfig.java-407-    public String getExtraKeys() {
dubbo-config/dubbo-config-api/src/main/java/org/apache/dubbo/config/AbstractInterfaceConfig.java:709:    @Parameter(key = REFERENCE_FILTER_KEY, append = true)
dubbo-config/dubbo-config-api/src/main/java/org/apache/dubbo/config/AbstractInterfaceConfig.java-710-    public String getFilter() {
dubbo-config/dubbo-config-api/src/main/java/org/apache/dubbo/config/AbstractInterfaceConfig.java:719:    @Parameter(key = INVOKER_LISTENER_KEY, append = true)
dubbo-config/dubbo-config-api/src/main/java/org/apache/dubbo/config/AbstractInterfaceConfig.java-720-    public String getListener() {
dubbo-config/dubbo-config-api/src/main/java/org/apache/dubbo/config/AbstractInterfaceConfig.java:880:    @Parameter(key = TAG_KEY, useKeyAsProperty = false)
dubbo-config/dubbo-config-api/src/main/java/org/apache/dubbo/config/AbstractInterfaceConfig.java-881-    public String getTag() {
dubbo-config/dubbo-config-api/src/main/java/org/apache/dubbo/config/ApplicationConfig.java:157:    @Parameter(key = APPLICATION_KEY, required = true, useKeyAsProperty = false)
dubbo-config/dubbo-config-api/src/main/java/org/apache/dubbo/config/ApplicationConfig.java-158-    public String getName() {
dubbo-config/dubbo-config-api/src/main/java/org/apache/dubbo/config/ApplicationConfig.java:170:    @Parameter(key = "application.version")
dubbo-config/dubbo-config-api/src/main/java/org/apache/dubbo/config/ApplicationConfig.java-171-    public String getVersion() {
dubbo-config/dubbo-config-api/src/main/java/org/apache/dubbo/config/ApplicationConfig.java:294:    @Parameter(key = DUMP_DIRECTORY)
dubbo-config/dubbo-config-api/src/main/java/org/apache/dubbo/config/ApplicationConfig.java-295-    public String getDumpDirectory() {
dubbo-config/dubbo-config-api/src/main/java/org/apache/dubbo/config/ApplicationConfig.java:303:    @Parameter(key = QOS_ENABLE)
dubbo-config/dubbo-config-api/src/main/java/org/apache/dubbo/config/ApplicationConfig.java-304-    public Boolean getQosEnable() {
dubbo-config/dubbo-config-api/src/main/java/org/apache/dubbo/config/ApplicationConfig.java:312:    @Parameter(key = QOS_PORT)
dubbo-config/dubbo-config-api/src/main/java/org/apache/dubbo/config/ApplicationConfig.java-313-    public Integer getQosPort() {
dubbo-config/dubbo-config-api/src/main/java/org/apache/dubbo/config/ApplicationConfig.java:321:    @Parameter(key = ACCEPT_FOREIGN_IP)
dubbo-config/dubbo-config-api/src/main/java/org/apache/dubbo/config/ApplicationConfig.java-322-    public Boolean getQosAcceptForeignIp() {
dubbo-config/dubbo-config-api/src/main/java/org/apache/dubbo/config/ApplicationConfig.java:334:    @Parameter(key = QOS_ENABLE_COMPATIBLE, excluded = true)
dubbo-config/dubbo-config-api/src/main/java/org/apache/dubbo/config/ApplicationConfig.java-335-    public Boolean getQosEnableCompatible() {
dubbo-config/dubbo-config-api/src/main/java/org/apache/dubbo/config/ApplicationConfig.java:343:    @Parameter(key = QOS_PORT_COMPATIBLE, excluded = true)
dubbo-config/dubbo-config-api/src/main/java/org/apache/dubbo/config/ApplicationConfig.java-344-    public Integer getQosPortCompatible() {
dubbo-config/dubbo-config-api/src/main/java/org/apache/dubbo/config/ApplicationConfig.java:352:    @Parameter(key = ACCEPT_FOREIGN_IP_COMPATIBLE, excluded = true)
dubbo-config/dubbo-config-api/src/main/java/org/apache/dubbo/config/ApplicationConfig.java-353-    public Boolean getQosAcceptForeignIpCompatible() {
dubbo-config/dubbo-config-api/src/main/java/org/apache/dubbo/config/ConfigCenterConfig.java:136:    @Parameter(key = CONFIG_CLUSTER_KEY)
dubbo-config/dubbo-config-api/src/main/java/org/apache/dubbo/config/ConfigCenterConfig.java-137-    public String getCluster() {
dubbo-config/dubbo-config-api/src/main/java/org/apache/dubbo/config/ConfigCenterConfig.java:145:    @Parameter(key = CONFIG_NAMESPACE_KEY)
dubbo-config/dubbo-config-api/src/main/java/org/apache/dubbo/config/ConfigCenterConfig.java-146-    public String getNamespace() {
dubbo-config/dubbo-config-api/src/main/java/org/apache/dubbo/config/ConfigCenterConfig.java:154:    @Parameter(key = CONFIG_GROUP_KEY)
dubbo-config/dubbo-config-api/src/main/java/org/apache/dubbo/config/ConfigCenterConfig.java-155-    public String getGroup() {
dubbo-config/dubbo-config-api/src/main/java/org/apache/dubbo/config/ConfigCenterConfig.java:163:    @Parameter(key = CONFIG_CHECK_KEY)
dubbo-config/dubbo-config-api/src/main/java/org/apache/dubbo/config/ConfigCenterConfig.java-164-    public Boolean isCheck() {
dubbo-config/dubbo-config-api/src/main/java/org/apache/dubbo/config/ConfigCenterConfig.java:172:    @Parameter(key = CONFIG_ENABLE_KEY)
dubbo-config/dubbo-config-api/src/main/java/org/apache/dubbo/config/ConfigCenterConfig.java-173-    public Boolean isHighestPriority() {
dubbo-config/dubbo-config-api/src/main/java/org/apache/dubbo/config/ConfigCenterConfig.java:197:    @Parameter(key = CONFIG_TIMEOUT_KEY)
dubbo-config/dubbo-config-api/src/main/java/org/apache/dubbo/config/ConfigCenterConfig.java-198-    public Long getTimeout() {
dubbo-config/dubbo-config-api/src/main/java/org/apache/dubbo/config/ConfigCenterConfig.java:206:    @Parameter(key = CONFIG_CONFIGFILE_KEY)
dubbo-config/dubbo-config-api/src/main/java/org/apache/dubbo/config/ConfigCenterConfig.java-207-    public String getConfigFile() {
dubbo-config/dubbo-config-api/src/main/java/org/apache/dubbo/config/MetricsConfig.java:35:    @Parameter(key = METRICS_PORT)
dubbo-config/dubbo-config-api/src/main/java/org/apache/dubbo/config/MetricsConfig.java-36-    public String getPort() {
dubbo-config/dubbo-config-api/src/main/java/org/apache/dubbo/config/MetricsConfig.java:44:    @Parameter(key = METRICS_PROTOCOL)
dubbo-config/dubbo-config-api/src/main/java/org/apache/dubbo/config/MetricsConfig.java-45-    public String getProtocol() {
dubbo-config/dubbo-config-api/src/main/java/org/apache/dubbo/config/MetadataReportConfig.java:127:    @Parameter(key = "retry-times")
dubbo-config/dubbo-config-api/src/main/java/org/apache/dubbo/config/MetadataReportConfig.java-128-    public Integer getRetryTimes() {
dubbo-config/dubbo-config-api/src/main/java/org/apache/dubbo/config/MetadataReportConfig.java:136:    @Parameter(key = "retry-period")
dubbo-config/dubbo-config-api/src/main/java/org/apache/dubbo/config/MetadataReportConfig.java-137-    public Integer getRetryPeriod() {
dubbo-config/dubbo-config-api/src/main/java/org/apache/dubbo/config/MetadataReportConfig.java:145:    @Parameter(key = "cycle-report")
dubbo-config/dubbo-config-api/src/main/java/org/apache/dubbo/config/MetadataReportConfig.java-146-    public Boolean getCycleReport() {
dubbo-config/dubbo-config-api/src/main/java/org/apache/dubbo/config/MetadataReportConfig.java:154:    @Parameter(key = "sync-report")
dubbo-config/dubbo-config-api/src/main/java/org/apache/dubbo/config/MetadataReportConfig.java-155-    public Boolean getSyncReport() {
dubbo-config/dubbo-config-api/src/main/java/org/apache/dubbo/config/MethodConfig.java:240:    @Parameter(key = ON_RETURN_INSTANCE_KEY, excluded = true, attribute = true)
dubbo-config/dubbo-config-api/src/main/java/org/apache/dubbo/config/MethodConfig.java-241-    public Object getOnreturn() {
dubbo-config/dubbo-config-api/src/main/java/org/apache/dubbo/config/MethodConfig.java:249:    @Parameter(key = ON_RETURN_METHOD_KEY, excluded = true, attribute = true)
dubbo-config/dubbo-config-api/src/main/java/org/apache/dubbo/config/MethodConfig.java-250-    public String getOnreturnMethod() {
dubbo-config/dubbo-config-api/src/main/java/org/apache/dubbo/config/MethodConfig.java:258:    @Parameter(key = ON_THROW_INSTANCE_KEY, excluded = true, attribute = true)
dubbo-config/dubbo-config-api/src/main/java/org/apache/dubbo/config/MethodConfig.java-259-    public Object getOnthrow() {
dubbo-config/dubbo-config-api/src/main/java/org/apache/dubbo/config/MethodConfig.java:267:    @Parameter(key = ON_THROW_METHOD_KEY, excluded = true, attribute = true)
dubbo-config/dubbo-config-api/src/main/java/org/apache/dubbo/config/MethodConfig.java-268-    public String getOnthrowMethod() {
dubbo-config/dubbo-config-api/src/main/java/org/apache/dubbo/config/MethodConfig.java:276:    @Parameter(key = ON_INVOKE_INSTANCE_KEY, excluded = true, attribute = true)
dubbo-config/dubbo-config-api/src/main/java/org/apache/dubbo/config/MethodConfig.java-277-    public Object getOninvoke() {
dubbo-config/dubbo-config-api/src/main/java/org/apache/dubbo/config/MethodConfig.java:285:    @Parameter(key = ON_INVOKE_METHOD_KEY, excluded = true, attribute = true)
dubbo-config/dubbo-config-api/src/main/java/org/apache/dubbo/config/MethodConfig.java-286-    public String getOninvokeMethod() {
dubbo-config/dubbo-config-api/src/main/java/org/apache/dubbo/config/support/Parameter.java:53:     *      @Parameter(key = "alias_for_item")
dubbo-config/dubbo-config-api/src/main/java/org/apache/dubbo/config/support/Parameter.java-54-     *      public getItem();
dubbo-config/dubbo-config-api/src/main/java/org/apache/dubbo/config/support/Parameter.java-55-     *  }
dubbo-config/dubbo-config-api/src/main/java/org/apache/dubbo/config/support/Parameter.java-56-     * }
dubbo-config/dubbo-config-api/src/main/java/org/apache/dubbo/config/AbstractServiceConfig.java:255:    @Parameter(key = SERVICE_FILTER_KEY, append = true)
dubbo-config/dubbo-config-api/src/main/java/org/apache/dubbo/config/AbstractServiceConfig.java-256-    public String getFilter() {
dubbo-config/dubbo-config-api/src/main/java/org/apache/dubbo/config/AbstractServiceConfig.java:261:    @Parameter(key = EXPORTER_LISTENER_KEY, append = true)
dubbo-config/dubbo-config-api/src/main/java/org/apache/dubbo/config/AbstractServiceConfig.java-262-    public String getListener() {
dubbo-config/dubbo-config-api/src/main/java/org/apache/dubbo/config/AbstractReferenceConfig.java:143:    @Parameter(key = REFERENCE_FILTER_KEY, append = true)
dubbo-config/dubbo-config-api/src/main/java/org/apache/dubbo/config/AbstractReferenceConfig.java-144-    public String getFilter() {
dubbo-config/dubbo-config-api/src/main/java/org/apache/dubbo/config/AbstractReferenceConfig.java:149:    @Parameter(key = INVOKER_LISTENER_KEY, append = true)
dubbo-config/dubbo-config-api/src/main/java/org/apache/dubbo/config/AbstractReferenceConfig.java-150-    public String getListener() {
dubbo-config/dubbo-config-api/src/main/java/org/apache/dubbo/config/AbstractReferenceConfig.java:160:    @Parameter(key = LAZY_CONNECT_KEY)
dubbo-config/dubbo-config-api/src/main/java/org/apache/dubbo/config/AbstractReferenceConfig.java-161-    public Boolean getLazy() {
dubbo-config/dubbo-config-api/src/main/java/org/apache/dubbo/config/AbstractReferenceConfig.java:185:    @Parameter(key = STUB_EVENT_KEY)
dubbo-config/dubbo-config-api/src/main/java/org/apache/dubbo/config/AbstractReferenceConfig.java-186-    public Boolean getStubevent() {
dubbo-config/dubbo-config-api/src/main/java/org/apache/dubbo/config/AbstractReferenceConfig.java:190:    @Parameter(key = Constants.RECONNECT_KEY)
dubbo-config/dubbo-config-api/src/main/java/org/apache/dubbo/config/AbstractReferenceConfig.java-191-    public String getReconnect() {
dubbo-config/dubbo-config-api/src/main/java/org/apache/dubbo/config/AbstractReferenceConfig.java:199:    @Parameter(key = CLUSTER_STICKY_KEY)
dubbo-config/dubbo-config-api/src/main/java/org/apache/dubbo/config/AbstractReferenceConfig.java-200-    public Boolean getSticky() {

~~~

**Result 9**

~~~
exit code 0, 22.2s
[22/12/26 15:51:33:356 UTC] DubboMulticastRegistryReceiver  INFO multicast.MulticastRegistry:  [DUBBO] Notify urls for subscribe url consumer://127.0.0.2/org.apache.dubbo.config.api.DemoService?application=test-reference-retry&category=providers,configurators,routers&dubbo=2.0.2&generic=false&interface=org.apache.dubbo.config.api.DemoService&lazy=false&methods=sayName,getUsers,echo,throwDemoException,getBox&pid=434&side=consumer&sticky=false&timestamp=1797954691064, urls: [empty://127.0.0.2:37047/org.apache.dubbo.config.api.DemoService?anyhost=true&application=test-reference-retry&deprecated=false&dubbo=2.0.2&dynamic=true&generic=false&interface=org.apache.dubbo.config.api.DemoService&methods=sayName,getUsers,echo,throwDemoException,getBox&pid=434&register=true&release=&side=provider&timestamp=1797954692156], dubbo version: , current host: 127.0.0.2
[22/12/26 15:51:33:358 UTC] DubboShutdownHook  INFO multicast.MulticastRegistry:  [DUBBO] Notify urls for subscribe url consumer://127.0.0.2/org.apache.dubbo.config.api.DemoService?application=test-protocol-random-port&category=providers,configurators,routers&dubbo=2.0.2&generic=false&injvm=false&interface=org.apache.dubbo.config.api.DemoService&lazy=false&methods=sayName,getUsers,echo,throwDemoException,getBox&pid=434&side=consumer&sticky=false&timestamp=1797954690908, urls: [empty://127.0.0.2:37047/org.apache.dubbo.config.api.DemoService?anyhost=true&application=test-protocol-random-port&deprecated=false&dubbo=2.0.2&dynamic=true&generic=false&interface=org.apache.dubbo.config.api.DemoService&methods=sayName,getUsers,echo,throwDemoException,getBox&pid=434&register=true&release=&side=provider&timestamp=1797954689012], dubbo version: , current host: 127.0.0.2
[22/12/26 15:51:33:359 UTC] DubboMulticastRegistryReceiver  INFO multicast.MulticastRegistry:  [DUBBO] Notify urls for subscribe url consumer://127.0.0.2/org.apache.dubbo.config.api.DemoService?application=test-protocol-random-port&category=providers,configurators,routers&dubbo=2.0.2&generic=false&injvm=false&interface=org.apache.dubbo.config.api.DemoService&lazy=false&methods=sayName,getUsers,echo,throwDemoException,getBox&pid=434&side=consumer&sticky=false&timestamp=1797954690908, urls: [empty://127.0.0.2:37047/org.apache.dubbo.config.api.DemoService?anyhost=true&application=test-protocol-random-port&deprecated=false&dubbo=2.0.2&dynamic=true&generic=false&interface=org.apache.dubbo.config.api.DemoService&methods=sayName,getUsers,echo,throwDemoException,getBox&pid=434&register=true&release=&side=provider&timestamp=1797954689012], dubbo version: , current host: 127.0.0.2
[22/12/26 15:51:33:359 UTC] DubboShutdownHook  INFO multicast.MulticastRegistry:  [DUBBO] Destroy unregister url mockprotocol://127.0.0.2:37047/org.apache.dubbo.config.api.DemoService?anyhost=true&application=test-reference-retry&deprecated=false&dubbo=2.0.2&dynamic=true&generic=false&interface=org.apache.dubbo.config.api.DemoService&methods=sayName,getUsers,echo,throwDemoException,getBox&pid=434&register=true&release=&side=provider&timestamp=1797954692156, dubbo version: , current host: 127.0.0.2
[22/12/26 15:51:33:360 UTC] DubboShutdownHook  INFO multicast.MulticastRegistry:  [DUBBO] Unregister: consumer://127.0.0.2/org.apache.dubbo.config.api.DemoService?application=test-reference-retry&category=consumers&check=false&dubbo=2.0.2&generic=false&interface=org.apache.dubbo.config.api.DemoService&lazy=false&methods=sayName,getUsers,echo,throwDemoException,getBox&pid=434&side=consumer&sticky=false&timestamp=1797954691064, dubbo version: , current host: 127.0.0.2
[22/12/26 15:51:33:360 UTC] DubboShutdownHook  INFO multicast.MulticastRegistry:  [DUBBO] Send multicast message: unregister consumer://127.0.0.2/org.apache.dubbo.config.api.DemoService?application=test-reference-retry&category=consumers&check=false&dubbo=2.0.2&generic=false&interface=org.apache.dubbo.config.api.DemoService&lazy=false&methods=sayName,getUsers,echo,throwDemoException,getBox&pid=434&side=consumer&sticky=false&timestamp=1797954691064 to /224.5.6.7:1234, dubbo version: , current host: 127.0.0.2
[22/12/26 15:51:33:361 UTC] DubboShutdownHook  INFO multicast.MulticastRegistry:  [DUBBO] Destroy unregister url consumer://127.0.0.2/org.apache.dubbo.config.api.DemoService?application=test-reference-retry&category=consumers&check=false&dubbo=2.0.2&generic=false&interface=org.apache.dubbo.config.api.DemoService&lazy=false&methods=sayName,getUsers,echo,throwDemoException,getBox&pid=434&side=consumer&sticky=false&timestamp=1797954691064, dubbo version: , current host: 127.0.0.2
[22/12/26 15:51:33:361 UTC] DubboMulticastRegistryReceiver  INFO multicast.MulticastRegistry:  [DUBBO] Receive multicast message: unregister consumer://127.0.0.2/org.apache.dubbo.config.api.DemoService?application=test-reference-retry&category=consumers&check=false&dubbo=2.0.2&generic=false&interface=org.apache.dubbo.config.api.DemoService&lazy=false&methods=sayName,getUsers,echo,throwDemoException,getBox&pid=434&side=consumer&sticky=false&timestamp=1797954691064 from /127.0.0.1:1234, dubbo version: , current host: 127.0.0.2
[22/12/26 15:51:33:362 UTC] DubboShutdownHook  INFO multicast.MulticastRegistry:  [DUBBO] Unsubscribe: consumer://127.0.0.2/org.apache.dubbo.config.api.DemoService?application=test-reference-retry&category=providers,configurators,routers&dubbo=2.0.2&generic=false&interface=org.apache.dubbo.config.api.DemoService&lazy=false&methods=sayName,getUsers,echo,throwDemoException,getBox&pid=434&side=consumer&sticky=false&timestamp=1797954691064, dubbo version: , current host: 127.0.0.2
[22/12/26 15:51:33:362 UTC] DubboShutdownHook  INFO multicast.MulticastRegistry:  [DUBBO] Unregister: consumer://127.0.0.2/org.apache.dubbo.config.api.DemoService?application=test-reference-retry&category=providers,configurators,routers&dubbo=2.0.2&generic=false&interface=org.apache.dubbo.config.api.DemoService&lazy=false&methods=sayName,getUsers,echo,throwDemoException,getBox&pid=434&side=consumer
...[7035 characters omitted]...
ynamic=true&generic=false&interface=org.apache.dubbo.config.api.DemoService&methods=sayName,getUsers,echo,throwDemoException,getBox&pid=434&register=true&release=&side=provider&timestamp=1797954692156, dubbo version: , current host: 127.0.0.2
[22/12/26 15:51:33:365 UTC] DubboShutdownHook  INFO multicast.MulticastRegistry:  [DUBBO] Unregister: provider://127.0.0.2:37047/org.apache.dubbo.config.api.DemoService?anyhost=true&application=test-reference-retry&bind.ip=127.0.0.2&bind.port=37047&category=configurators&check=false&deprecated=false&dubbo=2.0.2&dynamic=true&generic=false&interface=org.apache.dubbo.config.api.DemoService&methods=sayName,getUsers,echo,throwDemoException,getBox&pid=434&register=true&release=&side=provider&timestamp=1797954692156, dubbo version: , current host: 127.0.0.2
[22/12/26 15:51:33:366 UTC] DubboMulticastRegistryReceiver  INFO multicast.MulticastRegistry:  [DUBBO] Receive multicast message: unsubscribe consumer://127.0.0.2/org.apache.dubbo.config.api.DemoService?application=test-protocol-random-port&category=providers,configurators,routers&dubbo=2.0.2&generic=false&injvm=false&interface=org.apache.dubbo.config.api.DemoService&lazy=false&methods=sayName,getUsers,echo,throwDemoException,getBox&pid=434&side=consumer&sticky=false&timestamp=1797954690908 from /127.0.0.1:1234, dubbo version: , current host: 127.0.0.2
[22/12/26 15:51:33:366 UTC] DubboShutdownHook  INFO multicast.MulticastRegistry:  [DUBBO] Send multicast message: unregister provider://127.0.0.2:37047/org.apache.dubbo.config.api.DemoService?anyhost=true&application=test-reference-retry&bind.ip=127.0.0.2&bind.port=37047&category=configurators&check=false&deprecated=false&dubbo=2.0.2&dynamic=true&generic=false&interface=org.apache.dubbo.config.api.DemoService&methods=sayName,getUsers,echo,throwDemoException,getBox&pid=434&register=true&release=&side=provider&timestamp=1797954692156 to /224.5.6.7:1234, dubbo version: , current host: 127.0.0.2
[22/12/26 15:51:33:370 UTC] DubboMulticastRegistryReceiver  INFO multicast.MulticastRegistry:  [DUBBO] Receive multicast message: unregister provider://127.0.0.2:37047/org.apache.dubbo.config.api.DemoService?anyhost=true&application=test-reference-retry&bind.ip=127.0.0.2&bind.port=37047&category=configurators&check=false&deprecated=false&dubbo=2.0.2&dynamic=true&generic=false&interface=org.apache.dubbo.config.api.DemoService&methods=sayName,getUsers,echo,throwDemoException,getBox&pid=434&register=true&release=&side=provider&timestamp=1797954692156 from /127.0.0.1:1234, dubbo version: , current host: 127.0.0.2
[22/12/26 15:51:33:371 UTC] DubboShutdownHook  INFO multicast.MulticastRegistry:  [DUBBO] Send multicast message: unsubscribe provider://127.0.0.2:37047/org.apache.dubbo.config.api.DemoService?anyhost=true&application=test-reference-retry&bind.ip=127.0.0.2&bind.port=37047&category=configurators&check=false&deprecated=false&dubbo=2.0.2&dynamic=true&generic=false&interface=org.apache.dubbo.config.api.DemoService&methods=sayName,getUsers,echo,throwDemoException,getBox&pid=434&register=true&release=&side=provider&timestamp=1797954692156 to /224.5.6.7:1234, dubbo version: , current host: 127.0.0.2
[22/12/26 15:51:33:371 UTC] DubboShutdownHook  INFO multicast.MulticastRegistry:  [DUBBO] Destroy unsubscribe url provider://127.0.0.2:37047/org.apache.dubbo.config.api.DemoService?anyhost=true&application=test-reference-retry&bind.ip=127.0.0.2&bind.port=37047&category=configurators&check=false&deprecated=false&dubbo=2.0.2&dynamic=true&generic=false&interface=org.apache.dubbo.config.api.DemoService&methods=sayName,getUsers,echo,throwDemoException,getBox&pid=434&register=true&release=&side=provider&timestamp=1797954692156, dubbo version: , current host: 127.0.0.2
[22/12/26 15:51:33:373 UTC] DubboMulticastRegistryReceiver  INFO multicast.MulticastRegistry:  [DUBBO] Receive multicast message: unsubscribe provider://127.0.0.2:37047/org.apache.dubbo.config.api.DemoService?anyhost=true&application=test-reference-retry&bind.ip=127.0.0.2&bind.port=37047&category=configurators&check=false&deprecated=false&dubbo=2.0.2&dynamic=true&generic=false&interface=org.apache.dubbo.config.api.DemoService&methods=sayName,getUsers,echo,throwDemoException,getBox&pid=434&register=true&release=&side=provider&timestamp=1797954692156 from /127.0.0.1:1234, dubbo version: , current host: 127.0.0.2
[22/12/26 15:51:33:382 UTC] DubboShutdownHook  INFO injvm.InjvmProtocol:  [DUBBO] Unexport service: injvm://127.0.0.1/org.apache.dubbo.config.api.DemoService?anyhost=true&application=test-reference-retry&bind.ip=127.0.0.2&bind.port=37047&deprecated=false&dubbo=2.0.2&dynamic=true&generic=false&interface=org.apache.dubbo.config.api.DemoService&methods=sayName,getUsers,echo,throwDemoException,getBox&pid=434&register=true&release=&side=provider&timestamp=1797954692156, dubbo version: , current host: 127.0.0.2
[22/12/26 15:51:33:388 UTC] DubboShutdownHook  INFO multicast.MulticastRegistry:  [DUBBO] Unregister: mockprotocol://127.0.0.2:37047/org.apache.dubbo.config.api.DemoService?anyhost=true&application=test-reference-retry&deprecated=false&dubbo=2.0.2&dynamic=true&generic=false&interface=org.apache.dubbo.config.api.DemoService&methods=sayName,getUsers,echo,throwDemoException,getBox&pid=434&register=true&release=&side=provider&timestamp=1797954692156, dubbo version: , current host: 127.0.0.2
[22/12/26 15:51:33:388 UTC] DubboShutdownHook  INFO multicast.MulticastRegistry:  [DUBBO] Send multicast message: unregister mockprotocol://127.0.0.2:37047/org.apache.dubbo.config.api.DemoService?anyhost=true&application=test-reference-retry&deprecated=false&dubbo=2.0.2&dynamic=true&generic=false&interface=org.apache.dubbo.config.api.DemoService&methods=sayName,getUsers,echo,throwDemoException,getBox&pid=434&register=true&release=&side=provider&timestamp=1797954692156 to /224.5.6.7:1234, dubbo version: , current host: 127.0.0.2
[22/12/26 15:51:33:388 UTC] DubboShutdownHook  INFO multicast.MulticastRegistry:  [DUBBO] Unsubscribe: provider://127.0.0.2:37047/org.apache.dubbo.config.api.DemoService?anyhost=true&application=test-reference-retry&bind.ip=127.0.0.2&bind.port=37047&category=configurators&check=false&deprecated=false&dubbo=2.0.2&dynamic=true&generic=false&interface=org.apache.dubbo.config.api.DemoService&methods=sayName,getUsers,echo,throwDemoException,getBox&pid=434&register=true&release=&side=provider&timestamp=1797954692156, dubbo version: , current host: 127.0.0.2
[22/12/26 15:51:33:389 UTC] DubboShutdownHook  INFO multicast.MulticastRegistry:  [DUBBO] Unregister: provider://127.0.0.2:37047/org.apache.dubbo.config.api.DemoService?anyhost=true&application=test-reference-retry&bind.ip=127.0.0.2&bind.port=37047&category=configurators&check=false&deprecated=false&dubbo=2.0.2&dynamic=true&generic=false&interface=org.apache.dubbo.config.api.DemoService&methods=sayName,getUsers,echo,throwDemoException,getBox&pid=434&register=true&release=&side=provider&timestamp=1797954692156, dubbo version: , current host: 127.0.0.2
[22/12/26 15:51:33:389 UTC] DubboMulticastRegistryReceiver  INFO multicast.MulticastRegistry:  [DUBBO] Receive multicast message: unregister mockprotocol://127.0.0.2:37047/org.apache.dubbo.config.api.DemoService?anyhost=true&application=test-reference-retry&deprecated=false&dubbo=2.0.2&dynamic=true&generic=false&interface=org.apache.dubbo.config.api.DemoService&methods=sayName,getUsers,echo,throwDemoException,getBox&pid=434&register=true&release=&side=provider&timestamp=1797954692156 from /127.0.0.1:1234, dubbo version: , current host: 127.0.0.2
[22/12/26 15:51:33:389 UTC] DubboShutdownHook  INFO multicast.MulticastRegistry:  [DUBBO] Send multicast message: unregister provider://127.0.0.2:37047/org.apache.dubbo.config.api.DemoService?anyhost=true&application=test-reference-retry&bind.ip=127.0.0.2&bind.port=37047&category=configurators&check=false&deprecated=false&dubbo=2.0.2&dynamic=true&generic=false&interface=org.apache.dubbo.config.api.DemoService&methods=sayName,getUsers,echo,throwDemoException,getBox&pid=434&register=true&release=&side=provider&timestamp=1797954692156 to /224.5.6.7:1234, dubbo version: , current host: 127.0.0.2
[22/12/26 15:51:33:389 UTC] DubboShutdownHook  INFO multicast.MulticastRegistry:  [DUBBO] Send multicast message: unsubscribe provider://127.0.0.2:37047/org.apache.dubbo.config.api.DemoService?anyhost=true&application=test-reference-retry&bind.ip=127.0.0.2&bind.port=37047&category=configurators&check=false&deprecated=false&dubbo=2.0.2&dynamic=true&generic=false&interface=org.apache.dubbo.config.api.DemoService&methods=sayName,getUsers,echo,throwDemoException,getBox&pid=434&register=true&release=&side=provider&timestamp=1797954692156 to /224.5.6.7:1234, dubbo version: , current host: 127.0.0.2
[22/12/26 15:51:33:389 UTC] DubboMulticastRegistryReceiver  INFO multicast.MulticastRegistry:  [DUBBO] Receive multicast message: unregister provider://127.0.0.2:37047/org.apache.dubbo.config.api.DemoService?anyhost=true&application=test-reference-retry&bind.ip=127.0.0.2&bind.port=37047&category=configurators&check=false&deprecated=false&dubbo=2.0.2&dynamic=true&generic=false&interface=org.apache.dubbo.config.api.DemoService&methods=sayName,getUsers,echo,throwDemoException,getBox&pid=434&register=true&release=&side=provider&timestamp=1797954692156 from /127.0.0.1:1234, dubbo version: , current host: 127.0.0.2
[22/12/26 15:51:33:390 UTC] DubboMulticastRegistryReceiver  INFO multicast.MulticastRegistry:  [DUBBO] Receive multicast message: unsubscribe provider://127.0.0.2:37047/org.apache.dubbo.config.api.DemoService?anyhost=true&application=test-reference-retry&bind.ip=127.0.0.2&bind.port=37047&category=configurators&check=false&deprecated=false&dubbo=2.0.2&dynamic=true&generic=false&interface=org.apache.dubbo.config.api.DemoService&methods=sayName,getUsers,echo,throwDemoException,getBox&pid=434&register=true&release=&side=provider&timestamp=1797954692156 from /127.0.0.1:1234, dubbo version: , current host: 127.0.0.2

~~~

**Assistant**

~~~
Only `generic` on reference and consumer configs has both an `isX` and a `getX`. Tests go first.
~~~

#### 10. bash

~~~
cd /testbed/dubbo-config/dubbo-config-api/src/test/java/org/apache/dubbo/config; sed -n 17,250p ReferenceConfigTest.java; echo =======; sed -n 17,140p ConsumerConfigTest.java
~~~

**Result 10**

~~~
exit code 0, 0.2s
package org.apache.dubbo.config;

import org.apache.dubbo.config.annotation.Argument;
import org.apache.dubbo.config.annotation.Method;
import org.apache.dubbo.config.annotation.Reference;
import org.apache.dubbo.config.api.DemoService;
import org.apache.dubbo.config.context.ConfigManager;
import org.apache.dubbo.config.provider.impl.DemoServiceImpl;

import org.junit.jupiter.api.AfterEach;
import org.junit.jupiter.api.Assertions;
import org.junit.jupiter.api.BeforeEach;
import org.junit.jupiter.api.Test;

import static org.apache.dubbo.rpc.Constants.LOCAL_PROTOCOL;

public class ReferenceConfigTest {

    @BeforeEach
    public void setUp() {
        ConfigManager.getInstance().clear();
    }

    @AfterEach
    public void tearDown() {
        ConfigManager.getInstance().clear();
    }

    @Test
    public void testInjvm() throws Exception {
        ApplicationConfig application = new ApplicationConfig();
        application.setName("test-protocol-random-port");

        RegistryConfig registry = new RegistryConfig();
        registry.setAddress("multicast://224.5.6.7:1234");

        ProtocolConfig protocol = new ProtocolConfig();
        protocol.setName("mockprotocol");

        ServiceConfig<DemoService> demoService;
        demoService = new ServiceConfig<DemoService>();
        demoService.setInterface(DemoService.class);
        demoService.setRef(new DemoServiceImpl());
        demoService.setApplication(application);
        demoService.setRegistry(registry);
        demoService.setProtocol(protocol);

        ReferenceConfig<DemoService> rc = new ReferenceConfig<DemoService>();
        rc.setApplication(application);
        rc.setRegistry(registry);
        rc.setInterface(DemoService.class.getName());
        rc.setInjvm(false);

        try {
            System.setProperty("java.net.preferIPv4Stack", "true");
            demoService.export();
            rc.get();
            Assertions.assertTrue(!LOCAL_PROTOCOL.equalsIgnoreCase(
                    rc.getInvoker().getUrl().getProtocol()));
        } finally {
            System.clearProperty("java.net.preferIPv4Stack");
            demoService.unexport();
        }
    }

    /**
     * unit test for dubbo-1765
     */
    @Test
    public void testReferenceRetry() {
        ApplicationConfig application = new ApplicationConfig();
        application.setName("test-reference-retry");
        RegistryConfig registry = new RegistryConfig();
        registry.setAddress("multicast://224.5.6.7:1234");
        ProtocolConfig protocol = new ProtocolConfig();
        protocol.setName("mockprotocol");

        ReferenceConfig<DemoService> rc = new ReferenceConfig<DemoService>();
        rc.setApplication(application);
        rc.setRegistry(registry);
        rc.setInterface(DemoService.class.getName());

        boolean success = false;
        DemoService demoService = null;
        try {
            demoService = rc.get();
            success = true;
        } catch (Exception e) {
            e.printStackTrace();
        }
        Assertions.assertFalse(success);
        Assertions.assertNull(demoService);

        ServiceConfig<DemoService> sc = new ServiceConfig<DemoService>();
        sc.setInterface(DemoService.class);
        sc.setRef(new DemoServiceImpl());
        sc.setApplication(application);
        sc.setRegistry(registry);
        sc.setProtocol(protocol);

        try {
            System.setProperty("java.net.preferIPv4Stack", "true");
            sc.export();
            demoService = rc.get();
            success = true;
        } catch (Exception e) {
            e.printStackTrace();
        } finally {
            System.clearProperty("java.net.preferIPv4Stack");
        }
        Assertions.assertTrue(success);
        Assertions.assertNotNull(demoService);

    }

    @Test
    public void testConstructWithReferenceAnnotation() throws NoSuchFieldException {
        Reference reference = getClass().getDeclaredField("innerTest").getAnnotation(Reference.class);
        ReferenceConfig referenceConfig = new ReferenceConfig(reference);
        Assertions.assertEquals(1, referenceConfig.getMethods().size());
        Assertions.assertEquals(((MethodConfig) referenceConfig.getMethods().get(0)).getName(), "sayHello");
        Assertions.assertEquals(1300, (int)((MethodConfig)referenceConfig.getMethods().get(0)).getTimeout());
        Assertions.assertEquals(4, (int)((MethodConfig)referenceConfig.getMethods().get(0)).getRetries());
        Assertions.assertEquals(((MethodConfig) referenceConfig.getMethods().get(0)).getLoadbalance(), "random");
        Assertions.assertEquals(3, (int)((MethodConfig)referenceConfig.getMethods().get(0)).getActives());
        Assertions.assertEquals(5, (int)((MethodConfig)referenceConfig.getMethods().get(0)).getExecutes());
        Assertions.assertTrue(((MethodConfig) referenceConfig.getMethods().get(0)).isAsync());
        Assertions.assertEquals(((MethodConfig) referenceConfig.getMethods().get(0)).getOninvoke(), "i");
        Assertions.assertEquals(((MethodConfig) referenceConfig.getMethods().get(0)).getOnreturn(), "r");
        Assertions.assertEquals(((MethodConfig) referenceConfig.getMethods().get(0)).getOnthrow(), "t");
        Assertions.assertEquals(((MethodConfig) referenceConfig.getMethods().get(0)).getCache(), "c");
    }


    @Reference(methods = {@Method(name = "sayHello", timeout = 1300, retries = 4, loadbalance = "random", async = true,
            actives = 3, executes = 5, deprecated = true, sticky = true, oninvoke = "i", onthrow = "t", onreturn = "r", cache = "c", validation = "v",
            arguments = {@Argument(index = 24, callback = true, type = "sss")})})
    private InnerTest innerTest;

    private class InnerTest {

    }
}
 =======

package org.apache.dubbo.config;

import org.junit.jupiter.api.Test;

import static org.hamcrest.Matchers.equalTo;
import static org.hamcrest.Matchers.is;
import static org.hamcrest.MatcherAssert.assertThat;

public class ConsumerConfigTest {
    @Test
    public void testTimeout() throws Exception {
        try {
            System.clearProperty("sun.rmi.transport.tcp.responseTimeout");
            ConsumerConfig consumer = new ConsumerConfig();
            consumer.setTimeout(10);
            assertThat(consumer.getTimeout(), is(10));
            assertThat(System.getProperty("sun.rmi.transport.tcp.responseTimeout"), equalTo("10"));
        } finally {
            System.clearProperty("sun.rmi.transport.tcp.responseTimeout");
        }
    }

    @Test
    public void testDefault() throws Exception {
        ConsumerConfig consumer = new ConsumerConfig();
        consumer.setDefault(true);
        assertThat(consumer.isDefault(), is(true));
    }

    @Test
    public void testClient() throws Exception {
        ConsumerConfig consumer = new ConsumerConfig();
        consumer.setClient("client");
        assertThat(consumer.getClient(), equalTo("client"));
    }

    @Test
    public void testThreadpool() throws Exception {
        ConsumerConfig consumer = new ConsumerConfig();
        consumer.setThreadpool("fixed");
        assertThat(consumer.getThreadpool(), equalTo("fixed"));
    }

    @Test
    public void testCorethreads() throws Exception {
        ConsumerConfig consumer = new ConsumerConfig();
        consumer.setCorethreads(10);
        assertThat(consumer.getCorethreads(), equalTo(10));
    }

    @Test
    public void testThreads() throws Exception {
        ConsumerConfig consumer = new ConsumerConfig();
        consumer.setThreads(20);
        assertThat(consumer.getThreads(), equalTo(20));
    }

    @Test
    public void testQueues() throws Exception {
        ConsumerConfig consumer = new ConsumerConfig();
        consumer.setQueues(5);
        assertThat(consumer.getQueues(), equalTo(5));
    }
}

~~~

#### 11. edit

~~~
{
 "path": "/testbed/dubbo-config/dubbo-config-api/src/test/java/org/apache/dubbo/config/AbstractReferenceConfigTest.java",
 "old": "    @Test\n    public void testInjvm() throws Exception {",
 "new": "    @Test\n    public void testGenericNotSet() {\n        ReferenceConfig referenceConfig = new ReferenceConfig();\n        assertThat(referenceConfig.getMetaData(), hasKey(\"generic\"));\n        assertThat(referenceConfig.getMetaData().get(\"generic\"), nullValue());\n        referenceConfig.refresh();\n        assertThat(referenceConfig.getGeneric(), nullValue());\n        assertThat(referenceConfig.isGeneric(), is(false));\n        Map<String, String> parameters = new HashMap<String, String>();\n        AbstractInterfaceConfig.appendParameters(parameters, referenceConfig);\n        assertThat(parameters, not(hasKey(\"generic\")));\n    }\n\n    @Test\n    public void testGenericKeptAfterRefresh() {\n        String[] values = {\"false\", GENERIC_SERIALIZATION_DEFAULT, GENERIC_SERIALIZATION_NATIVE_JAVA,\n                GENERIC_SERIALIZATION_BEAN, GENERIC_SERIALIZATION_PROTOBUF};\n        for (String value : values) {\n            ReferenceConfig referenceConfig = new ReferenceConfig();\n            referenceConfig.setGeneric(value);\n            assertThat(referenceConfig.getMetaData().get(\"generic\"), equalTo(value));\n            referenceConfig.refresh();\n            assertThat(referenceConfig.getGeneric(), equalTo(value));\n            assertThat(referenceConfig.isGeneric(), is(!\"false\".equals(value)));\n        }\n    }\n\n    @Test\n    public void testGenericOverriddenByProperty() {\n        try {\n            System.setProperty(\"dubbo.reference.generic\", GENERIC_SERIALIZATION_NATIVE_JAVA);\n            ReferenceConfig referenceConfig = new ReferenceConfig();\n            referenceConfig.refresh();\n            assertThat(referenceConfig.getGeneric(), equalTo(GENERIC_SERIALIZATION_NATIVE_JAVA));\n\n            System.setProperty(\"dubbo.reference.generic\", \"false\");\n            referenceConfig.refresh();\n            assertThat(referenceConfig.getGeneric(), equalTo(\"false\"));\n        } finally {\n            System.clearProperty(\"dubbo.reference.generic\");\n        }\n    }\n\n    @Test\n    public void testInjvm() throws Exception {"
}
~~~

**Result 11**

~~~
Edited /testbed/dubbo-config/dubbo-config-api/src/test/java/org/apache/dubbo/config/AbstractReferenceConfigTest.java (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 12. edit

~~~
{
 "path": "/testbed/dubbo-config/dubbo-config-api/src/test/java/org/apache/dubbo/config/AbstractReferenceConfigTest.java",
 "old": "import static org.hamcrest.Matchers.is;\n",
 "new": "import static org.hamcrest.Matchers.is;\nimport static org.hamcrest.Matchers.not;\nimport static org.hamcrest.Matchers.nullValue;\n"
}
~~~

**Result 12**

~~~
Edited /testbed/dubbo-config/dubbo-config-api/src/test/java/org/apache/dubbo/config/AbstractReferenceConfigTest.java (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 13. bash

~~~
cd /testbed; grep -rn "GENERIC_SERIALIZATION_[A-Z_]* = " --include=*.java . ; grep -rn "import static.*GENERIC_SERIALIZATION" --include=*.java . | head -5; grep -rn "GENERIC_KEY" --include=*.java */*/src/main */src/main | grep -v import; ls dubbo-config/dubbo-config-api/src/test/resources; ls dubbo-config/dubbo-config-api/src/test/java/org/apache/dubbo/config/annotation* 2>/dev/null
~~~

**Result 13**

~~~
exit code 2, 0.4s
./dubbo-rpc/dubbo-rpc-api/src/main/java/org/apache/dubbo/rpc/Constants.java:45:    String GENERIC_SERIALIZATION_NATIVE_JAVA = "nativejava";
./dubbo-rpc/dubbo-rpc-api/src/main/java/org/apache/dubbo/rpc/Constants.java:47:    String GENERIC_SERIALIZATION_DEFAULT = "true";
./dubbo-rpc/dubbo-rpc-api/src/main/java/org/apache/dubbo/rpc/Constants.java:49:    String GENERIC_SERIALIZATION_BEAN = "bean";
./dubbo-rpc/dubbo-rpc-api/src/main/java/org/apache/dubbo/rpc/Constants.java:51:    String GENERIC_SERIALIZATION_PROTOBUF = "protobuf-json";
./dubbo-rpc/dubbo-rpc-api/src/main/java/org/apache/dubbo/rpc/filter/GenericFilter.java:48:import static org.apache.dubbo.rpc.Constants.GENERIC_SERIALIZATION_BEAN;
./dubbo-rpc/dubbo-rpc-api/src/main/java/org/apache/dubbo/rpc/filter/GenericFilter.java:49:import static org.apache.dubbo.rpc.Constants.GENERIC_SERIALIZATION_NATIVE_JAVA;
./dubbo-rpc/dubbo-rpc-api/src/main/java/org/apache/dubbo/rpc/filter/GenericFilter.java:50:import static org.apache.dubbo.rpc.Constants.GENERIC_SERIALIZATION_PROTOBUF;
./dubbo-rpc/dubbo-rpc-api/src/main/java/org/apache/dubbo/rpc/support/ProtocolUtils.java:24:import static org.apache.dubbo.rpc.Constants.GENERIC_SERIALIZATION_NATIVE_JAVA;
./dubbo-rpc/dubbo-rpc-api/src/main/java/org/apache/dubbo/rpc/support/ProtocolUtils.java:25:import static org.apache.dubbo.rpc.Constants.GENERIC_SERIALIZATION_DEFAULT;
dubbo-config/dubbo-config-api/src/main/java/org/apache/dubbo/config/ServiceConfig.java:536:            map.put(GENERIC_KEY, generic);
dubbo-rpc/dubbo-rpc-api/src/main/java/org/apache/dubbo/rpc/filter/GenericImplFilter.java:50:@Activate(group = CommonConstants.CONSUMER, value = GENERIC_KEY, order = 20000)
dubbo-rpc/dubbo-rpc-api/src/main/java/org/apache/dubbo/rpc/filter/GenericImplFilter.java:63:        String generic = invoker.getUrl().getParameter(GENERIC_KEY);
dubbo-rpc/dubbo-rpc-api/src/main/java/org/apache/dubbo/rpc/filter/GenericImplFilter.java:117:                    GENERIC_KEY, invoker.getUrl().getParameter(GENERIC_KEY));
dubbo-rpc/dubbo-rpc-api/src/main/java/org/apache/dubbo/rpc/filter/GenericImplFilter.java:129:            String generic = invoker.getUrl().getParameter(GENERIC_KEY);
dubbo-rpc/dubbo-rpc-api/src/main/java/org/apache/dubbo/rpc/filter/GenericFilter.java:77:                String generic = inv.getAttachment(GENERIC_KEY);
dubbo-rpc/dubbo-rpc-api/src/main/java/org/apache/dubbo/rpc/filter/GenericFilter.java:80:                    generic = RpcContext.getContext().getAttachment(GENERIC_KEY);
dubbo-rpc/dubbo-rpc-api/src/main/java/org/apache/dubbo/rpc/filter/GenericFilter.java:160:                String generic = inv.getAttachment(GENERIC_KEY);
dubbo-rpc/dubbo-rpc-api/src/main/java/org/apache/dubbo/rpc/filter/GenericFilter.java:162:                    generic = RpcContext.getContext().getAttachment(GENERIC_KEY);
dubbo-rpc/dubbo-rpc-api/src/main/java/org/apache/dubbo/rpc/Constants.java:93:    String GENERIC_KEY = "generic";
dubbo-rpc/dubbo-rpc-hessian/src/main/java/org/apache/dubbo/rpc/protocol/hessian/HessianProtocol.java:93:        final String genericPath = path + "/" + GENERIC_KEY;
dubbo-rpc/dubbo-rpc-hessian/src/main/java/org/apache/dubbo/rpc/protocol/hessian/HessianProtocol.java:108:        String generic = url.getParameter(GENERIC_KEY);
dubbo-rpc/dubbo-rpc-hessian/src/main/java/org/apache/dubbo/rpc/protocol/hessian/HessianProtocol.java:111:            RpcContext.getContext().setAttachment(GENERIC_KEY, generic);
dubbo-rpc/dubbo-rpc-hessian/src/main/java/org/apache/dubbo/rpc/protocol/hessian/HessianProtocol.java:112:            url = url.setPath(url.getPath() + "/" + GENERIC_KEY);
dubbo-rpc/dubbo-rpc-http/src/main/java/org/apache/dubbo/rpc/protocol/http/HttpProtocol.java:93:        final String genericPath = path + "/" + GENERIC_KEY;
dubbo-rpc/dubbo-rpc-http/src/main/java/org/apache/dubbo/rpc/protocol/http/HttpProtocol.java:120:        final String generic = url.getParameter(GENERIC_KEY);
dubbo-rpc/dubbo-rpc-http/src/main/java/org/apache/dubbo/rpc/protocol/http/HttpProtocol.java:149:                    invocation.addAttribute(GENERIC_KEY, generic);
dubbo-rpc/dubbo-rpc-http/src/main/java/org/apache/dubbo/rpc/protocol/http/HttpProtocol.java:157:            key = key + "/" + GENERIC_KEY;
dubbo-rpc/dubbo-rpc-http/src/main/java/org/apache/dubbo/rpc/protocol/http/HttpRemoteInvocation.java:48:        String generic = (String) getAttribute(GENERIC_KEY);
dubbo-rpc/dubbo-rpc-http/src/main/java/org/apache/dubbo/rpc/protocol/http/HttpRemoteInvocation.java:50:            context.setAttachment(GENERIC_KEY, generic);
dubbo-rpc/dubbo-rpc-injvm/src/main/java/org/apache/dubbo/rpc/protocol/injvm/InjvmProtocol.java:78:                result.getInvoker().getUrl().getParameter(GENERIC_KEY))) {
dubbo-rpc/dubbo-rpc-injvm/src/main/java/org/apache/dubbo/rpc/protocol/injvm/InjvmProtocol.java:110:        } else if (url.getParameter(GENERIC_KEY, false)) {
dubbo-rpc/dubbo-rpc-rmi/src/main/java/org/apache/dubbo/rpc/protocol/rmi/RmiProtocol.java:77:        final String generic = url.getParameter(GENERIC_KEY);
dubbo-rpc/dubbo-rpc-rmi/src/main/java/org/apache/dubbo/rpc/protocol/rmi/RmiProtocol.java:92:                    invocation.addAttribute(GENERIC_KEY, generic);
dubbo-rpc/dubbo-rpc-rmi/src/main/java/org/apache/dubbo/rpc/protocol/rmi/RmiProtocol.java:100:                    invocation.addAttribute(GENERIC_KEY, generic);
dubbo-rpc/dubbo-rpc-rmi/src/main/java/org/apache/dubbo/rpc/protocol/rmi/RmiProtocol.java:107:            serviceUrl = serviceUrl + "/" + GENERIC_KEY;
dubbo-rpc/dubbo-rpc-rmi/src/main/java/org/apache/dubbo/rpc/protocol/rmi/RmiProtocol.java:140:            rmiServiceExporter.setServiceName(url.getPath() + "/" + GENERIC_KEY);
dubbo-rpc/dubbo-rpc-rmi/src/main/java/org/apache/dubbo/rpc/protocol/rmi/RmiRemoteInvocation.java:54:        String generic = (String) getAttribute(GENERIC_KEY);
dubbo-rpc/dubbo-rpc-rmi/src/main/java/org/apache/dubbo/rpc/protocol/rmi/RmiRemoteInvocation.java:56:            context.setAttachment(GENERIC_KEY, generic);
META-INF
dubbo.properties
log4j.xml

~~~

**Solver note**

~~~
An unset reference must not publish generic=false, since that would hide the provider's generic=true during URL merges and is the reporter's failing case. I'm adding the remaining tests and running them against the unfixed source next.


~~~

#### 14. edit

~~~
{
 "path": "/testbed/dubbo-config/dubbo-config-api/src/test/java/org/apache/dubbo/config/AbstractReferenceConfigTest.java",
 "old": "import static org.apache.dubbo.rpc.Constants.INVOKER_LISTENER_KEY;\n",
 "new": "import static org.apache.dubbo.rpc.Constants.GENERIC_SERIALIZATION_BEAN;\nimport static org.apache.dubbo.rpc.Constants.GENERIC_SERIALIZATION_DEFAULT;\nimport static org.apache.dubbo.rpc.Constants.GENERIC_SERIALIZATION_NATIVE_JAVA;\nimport static org.apache.dubbo.rpc.Constants.GENERIC_SERIALIZATION_PROTOBUF;\nimport static org.apache.dubbo.rpc.Constants.INVOKER_LISTENER_KEY;\n"
}
~~~

**Result 14**

~~~
Edited /testbed/dubbo-config/dubbo-config-api/src/test/java/org/apache/dubbo/config/AbstractReferenceConfigTest.java (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 15. edit

~~~
{
 "path": "/testbed/dubbo-config/dubbo-config-api/src/test/java/org/apache/dubbo/config/ConsumerConfigTest.java",
 "old": "    @Test\n    public void testClient() throws Exception {",
 "new": "    @Test\n    public void testGenericAfterRefresh() throws Exception {\n        ConsumerConfig consumer = new ConsumerConfig();\n        consumer.refresh();\n        assertThat(consumer.getGeneric(), nullValue());\n\n        consumer.setGeneric(\"bean\");\n        consumer.refresh();\n        assertThat(consumer.getGeneric(), equalTo(\"bean\"));\n    }\n\n    @Test\n    public void testClient() throws Exception {"
}
~~~

**Result 15**

~~~
Edited /testbed/dubbo-config/dubbo-config-api/src/test/java/org/apache/dubbo/config/ConsumerConfigTest.java (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 16. edit

~~~
{
 "path": "/testbed/dubbo-config/dubbo-config-api/src/test/java/org/apache/dubbo/config/ConsumerConfigTest.java",
 "old": "import static org.hamcrest.Matchers.is;\n",
 "new": "import static org.hamcrest.Matchers.is;\nimport static org.hamcrest.Matchers.nullValue;\n"
}
~~~

**Result 16**

~~~
Edited /testbed/dubbo-config/dubbo-config-api/src/test/java/org/apache/dubbo/config/ConsumerConfigTest.java (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 17. edit

~~~
{
 "path": "/testbed/dubbo-config/dubbo-config-api/src/test/java/org/apache/dubbo/config/ReferenceConfigTest.java",
 "old": "    @Test\n    public void testConstructWithReferenceAnnotation() ",
 "new": "    @Test\n    public void testGenericInheritedFromConsumer() {\n        ConsumerConfig consumer = new ConsumerConfig();\n        consumer.setGeneric(\"nativejava\");\n\n        ReferenceConfig<Object> inherited = genericReference(consumer);\n        inherited.checkAndUpdateSubConfigs();\n        Assertions.assertEquals(\"nativejava\", inherited.getGeneric());\n\n        ReferenceConfig<Object> explicit = genericReference(consumer);\n        explicit.setGeneric(\"false\");\n        explicit.checkAndUpdateSubConfigs();\n        Assertions.assertEquals(\"false\", explicit.getGeneric());\n\n        ReferenceConfig<Object> unset = genericReference(new ConsumerConfig());\n        unset.checkAndUpdateSubConfigs();\n        Assertions.assertNull(unset.getGeneric());\n    }\n\n    private ReferenceConfig<Object> genericReference(ConsumerConfig consumer) {\n        ReferenceConfig<Object> rc = new ReferenceConfig<>();\n        rc.setApplication(new ApplicationConfig(\"test-generic\"));\n        rc.setRegistry(new RegistryConfig(\"multicast://224.5.6.7:1234\"));\n        rc.setConsumer(consumer);\n        rc.setInterface(DemoService.class.getName());\n        return rc;\n    }\n\n    @Test\n    public void testConstructWithReferenceAnnotation() "
}
~~~

**Result 17**

~~~
Edited /testbed/dubbo-config/dubbo-config-api/src/test/java/org/apache/dubbo/config/ReferenceConfigTest.java (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 18. edit

~~~
{
 "path": "/testbed/dubbo-config/dubbo-config-api/src/test/java/org/apache/dubbo/config/AbstractConfigTest.java",
 "old": "    @Test\n    public void testEquals() {",
 "new": "    @Test\n    public void testMetaDataPrefersGetOverIs() {\n        TwoGettersConfig config = new TwoGettersConfig();\n        Map<String, String> metaData = config.getMetaData();\n        for (String key : new String[]{\"first\", \"second\"}) {\n            assertTrue(metaData.containsKey(key));\n            Assertions.assertNull(metaData.get(key));\n        }\n        // a property with only an 'is' getter is still included\n        Assertions.assertEquals(\"true\", metaData.get(\"only\"));\n\n        config.first = \"a\";\n        config.second = \"b\";\n        metaData = config.getMetaData();\n        Assertions.assertEquals(\"a\", metaData.get(\"first\"));\n        Assertions.assertEquals(\"b\", metaData.get(\"second\"));\n    }\n\n    public static class TwoGettersConfig extends AbstractConfig {\n        private String first;\n        private String second;\n\n        public String getFirst() {\n            return first;\n        }\n\n        public boolean isFirst() {\n            return first != null;\n        }\n\n        public boolean isSecond() {\n            return second != null;\n        }\n\n        public String getSecond() {\n            return second;\n        }\n\n        public Boolean isOnly() {\n            return true;\n        }\n    }\n\n    @Test\n    public void testEquals() {"
}
~~~

**Result 18**

~~~
Edited /testbed/dubbo-config/dubbo-config-api/src/test/java/org/apache/dubbo/config/AbstractConfigTest.java (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 19. bash

~~~
{
 "command": "cd /testbed; (mvn -o -pl dubbo-config/dubbo-config-api -am test -DfailIfNoTests=false -Dtest='AbstractConfigTest,AbstractReferenceConfigTest,ReferenceConfigTest,ConsumerConfigTest' 2>&1 | grep -E \"Tests run|^\\[ERROR\\]|BUILD\" | cut -c1-250 | head -40); sed -n 40,60p dubbo-rpc/dubbo-rpc-http/src/main/java/org/apache/dubbo/rpc/protocol/http/HttpRemoteInvocation.java; sed -n 60,72p dubbo-rpc/dubbo-rpc-api/src/main/java/org/apache/dubbo/rpc/filter/GenericImplFilter.java",
 "timeout_s": 1200
}
~~~

**Result 19**

~~~
exit code 0, 25.2s
[ERROR] Tests run: 28, Failures: 1, Errors: 0, Skipped: 0, Time elapsed: 0.354 s <<< FAILURE! - in org.apache.dubbo.config.AbstractConfigTest
[ERROR] testMetaDataPrefersGetOverIs  Time elapsed: 0.022 s  <<< FAILURE!
[ERROR] Tests run: 8, Failures: 1, Errors: 0, Skipped: 0, Time elapsed: 0.001 s <<< FAILURE! - in org.apache.dubbo.config.ConsumerConfigTest
[ERROR] testGenericAfterRefresh  Time elapsed: 0 s  <<< FAILURE!
[ERROR] Tests run: 4, Failures: 1, Errors: 0, Skipped: 0, Time elapsed: 4.692 s <<< FAILURE! - in org.apache.dubbo.config.ReferenceConfigTest
[ERROR] testGenericInheritedFromConsumer  Time elapsed: 0.027 s  <<< FAILURE!
[ERROR] Tests run: 17, Failures: 2, Errors: 0, Skipped: 0, Time elapsed: 0.028 s <<< FAILURE! - in org.apache.dubbo.config.AbstractReferenceConfigTest
[ERROR] testGenericKeptAfterRefresh  Time elapsed: 0.005 s  <<< FAILURE!
[ERROR] testGenericNotSet  Time elapsed: 0.001 s  <<< FAILURE!
[ERROR] Failures:
[ERROR]   AbstractConfigTest.testMetaDataPrefersGetOverIs:508 expected: <null> but was: <false>
[ERROR]   AbstractReferenceConfigTest.testGenericKeptAfterRefresh:90
[ERROR]   AbstractReferenceConfigTest.testGenericNotSet:74
[ERROR]   ConsumerConfigTest.testGenericAfterRefresh:52
[ERROR]   ReferenceConfigTest.testGenericInheritedFromConsumer:139 expected: <nativejava> but was: <false>
[ERROR] Tests run: 57, Failures: 5, Errors: 0, Skipped: 0
[INFO] BUILD FAILURE
[ERROR] Failed to execute goal org.apache.maven.plugins:maven-surefire-plugin:2.22.1:test (default-test) on project dubbo-config-api: There are test failures.
[ERROR]
[ERROR] Please refer to /testbed/dubbo-config/dubbo-config-api/target/surefire-reports for the individual test results.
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
[ERROR]   mvn <args> -rf :dubbo-config-api
    }

    @Override
    public Object invoke(Object targetObject) throws NoSuchMethodException, IllegalAccessException,
            InvocationTargetException {
        RpcContext context = RpcContext.getContext();
        context.setAttachments((Map<String, String>) getAttribute(DUBBO_ATTACHMENTS_ATTR_NAME));

        String generic = (String) getAttribute(GENERIC_KEY);
        if (StringUtils.isNotEmpty(generic)) {
            context.setAttachment(GENERIC_KEY, generic);
        }
        try {
            return super.invoke(targetObject);
        } finally {
            context.setAttachments(null);

        }
    }
}

    @Override
    public Result invoke(Invoker<?> invoker, Invocation invocation) throws RpcException {
        String generic = invoker.getUrl().getParameter(GENERIC_KEY);
        if (ProtocolUtils.isGeneric(generic)
                && (!$INVOKE.equals(invocation.getMethodName()) && !$INVOKE_ASYNC.equals(invocation.getMethodName()))
                && invocation instanceof RpcInvocation) {
            RpcInvocation invocation2 = new RpcInvocation(invocation);
            String methodName = invocation2.getMethodName();
            Class<?>[] parameterTypes = invocation2.getParameterTypes();
            Object[] arguments = invocation2.getArguments();

            String[] types = new String[parameterTypes.length];

~~~

**Solver note**

~~~
All five failures trace to that bug, which also makes `bean` and `nativejava` read as `true` on refresh. I'm changing `getMetaData()` to check `getX` before `isX`, the same order `refresh()` already uses.


~~~

#### 20. edit

~~~
{
 "path": "/testbed/dubbo-config/dubbo-config-api/src/main/java/org/apache/dubbo/config/AbstractConfig.java",
 "old": "                if (MethodUtils.isMetaMethod(method)) {\n                    String prop",
 "new": "                if (MethodUtils.isMetaMethod(method)) {\n                    if (hasPreferredGetter(method)) {\n                        continue;\n                    }\n                    String prop"
}
~~~

**Result 20**

~~~
Edited /testbed/dubbo-config/dubbo-config-api/src/main/java/org/apache/dubbo/config/AbstractConfig.java (1 replacement(s)).
~~~

#### 21. edit

~~~
{
 "path": "/testbed/dubbo-config/dubbo-config-api/src/main/java/org/apache/dubbo/config/AbstractConfig.java",
 "old": "    @Parameter(excluded = true)\n    public String getPrefix() {",
 "new": "    /**\n     * A property may have both an 'isXxx' and a 'getXxx' method, for example 'generic' in {@link AbstractReferenceConfig}.\n     * In that case 'getXxx' holds the configured value, the same preference as in {@link #extractPropertyName(Class, Method)},\n     * so that the result does not depend on the unspecified order of {@link Class#getMethods()}.\n     *\n     * @param method a meta method of this config\n     * @return true if the method is an 'isXxx' method and there is a 'getXxx' method for the same property\n     */\n    private boolean hasPreferredGetter(Method method) {\n        String name = method.getName();\n        if (!name.startsWith(\"is\")) {\n            return false;\n        }\n        try {\n            return MethodUtils.isMetaMethod(getClass().getMethod(\"get\" + name.substring(\"is\".length())));\n        } catch (NoSuchMethodException e) {\n            return false;\n        }\n    }\n\n    @Parameter(excluded = true)\n    public String getPrefix() {"
}
~~~

**Result 21**

~~~
Edited /testbed/dubbo-config/dubbo-config-api/src/main/java/org/apache/dubbo/config/AbstractConfig.java (1 replacement(s)).
~~~

#### 22. bash

~~~
{
 "command": "cd /testbed; (mvn -o -pl dubbo-config/dubbo-config-api,dubbo-config/dubbo-config-spring,dubbo-compatible -am test -fae -DfailIfNoTests=false -Dtest='org.apache.dubbo.config.**,org.apache.dubbo.generic.**,org.apache.dubbo.common.utils.MethodUtilsTest' > /tmp/o.log 2>&1; grep -aE \"Tests run:.*(Fail.*[1-9],|[0-9]$)|^\\[ERROR\\]|BUILD|SUCCESS|FAILURE\" /tmp/o.log | cut -c1-250 | head -60)",
 "timeout_s": 2400
}
~~~

**Result 22**

~~~
exit code 0, 52.7s
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0
[WARNING] Tests run: 3, Failures: 0, Errors: 0, Skipped: 1, Time elapsed: 0.204 s - in org.apache.dubbo.config.url.InvokerSideConfigUrlTest
[WARNING] Tests run: 12, Failures: 0, Errors: 0, Skipped: 1, Time elapsed: 0.588 s - in org.apache.dubbo.config.ServiceConfigTest
[WARNING] Tests run: 561, Failures: 0, Errors: 0, Skipped: 2
[INFO] Tests run: 50, Failures: 0, Errors: 0, Skipped: 0
[INFO] Tests run: 107, Failures: 0, Errors: 0, Skipped: 0
[INFO] dubbo-parent ....................................... SUCCESS [  2.471 s]
[INFO] dubbo-common ....................................... SUCCESS [  3.150 s]
[INFO] dubbo-container .................................... SUCCESS [  0.159 s]
[INFO] dubbo-container-api ................................ SUCCESS [  0.369 s]
[INFO] dubbo-configcenter ................................. SUCCESS [  0.039 s]
[INFO] dubbo-configcenter-api ............................. SUCCESS [  0.341 s]
[INFO] dubbo-serialization ................................ SUCCESS [  0.067 s]
[INFO] dubbo-serialization-api ............................ SUCCESS [  0.252 s]
[INFO] dubbo-serialization-hessian2 ....................... SUCCESS [  0.251 s]
[INFO] dubbo-remoting ..................................... SUCCESS [  0.022 s]
[INFO] dubbo-remoting-api ................................. SUCCESS [  0.337 s]
[INFO] dubbo-remoting-mina ................................ SUCCESS [  0.373 s]
[INFO] dubbo-remoting-netty4 .............................. SUCCESS [  0.264 s]
[INFO] dubbo-remoting-p2p ................................. SUCCESS [  0.357 s]
[INFO] dubbo-remoting-http ................................ SUCCESS [  0.441 s]
[INFO] dubbo-remoting-zookeeper ........................... SUCCESS [  0.324 s]
[INFO] dubbo-rpc .......................................... SUCCESS [  0.014 s]
[INFO] dubbo-rpc-api ...................................... SUCCESS [  0.343 s]
[INFO] dubbo-cluster ...................................... SUCCESS [  0.312 s]
[INFO] dubbo-registry ..................................... SUCCESS [  0.014 s]
[INFO] dubbo-registry-api ................................. SUCCESS [  0.381 s]
[INFO] dubbo-metadata-report .............................. SUCCESS [  0.030 s]
[INFO] dubbo-metadata-definition .......................... SUCCESS [  0.226 s]
[INFO] dubbo-metadata-report-api .......................... SUCCESS [  0.286 s]
[INFO] dubbo-monitor ...................................... SUCCESS [  0.022 s]
[INFO] dubbo-monitor-api .................................. SUCCESS [  0.360 s]
[INFO] dubbo-rpc-injvm .................................... SUCCESS [  0.240 s]
[INFO] dubbo-filter ....................................... SUCCESS [  0.016 s]
[INFO] dubbo-filter-validation ............................ SUCCESS [  0.250 s]
[INFO] dubbo-filter-cache ................................. SUCCESS [  0.253 s]
[INFO] dubbo-rpc-rmi ...................................... SUCCESS [  0.338 s]
[INFO] dubbo-registry-multicast ........................... SUCCESS [  0.369 s]
[INFO] dubbo-config ....................................... SUCCESS [  0.032 s]
[INFO] dubbo-config-api ................................... SUCCESS [ 14.762 s]
[INFO] dubbo-serialization-jdk ............................ SUCCESS [  0.565 s]
[INFO] dubbo-rpc-dubbo .................................... SUCCESS [  0.399 s]
[INFO] dubbo-registry-default ............................. SUCCESS [  0.413 s]
[INFO] dubbo-monitor-default .............................. SUCCESS [  0.433 s]
[INFO] dubbo-config-spring ................................ SUCCESS [ 10.504 s]
[INFO] dubbo-rpc-thrift ................................... SUCCESS [  0.579 s]
[INFO] dubbo-rpc-rest ..................................... SUCCESS [  0.579 s]
[INFO] dubbo-plugin ....................................... SUCCESS [  0.024 s]
[INFO] dubbo-qos .......................................... SUCCESS [  0.274 s]
[INFO] dubbo-registry-zookeeper ........................... SUCCESS [  0.288 s]
[INFO] dubbo-configcenter-zookeeper ....................... SUCCESS [  0.265 s]
[INFO] dubbo-metadata-report-zookeeper .................... SUCCESS [  0.277 s]
[INFO] dubbo-compatible ................................... SUCCESS [  7.845 s]
[INFO] BUILD SUCCESS

~~~

**Assistant**

~~~
I fixed the issue: a reference's `generic` value no longer depends on the order in which the JVM returns the getters. The config tests in `dubbo-config-api`, `dubbo-config-spring` and `dubbo-compatible` pass, including the new ones. I didn't run a live call from a reference to a generic provider.

**Cause:** reference and consumer configs have both `isGeneric()` and `getGeneric()`. `AbstractConfig.getMetaData()` stored both under the key `generic`, so whichever came last won, and `refresh()` then wrote that value back.
- **Unset values:** an unset `generic` could become `"false"`. The reference then ignored the consumer's setting and could hide the provider's `generic=true`, which is the case you reported.
- **Other modes:** `nativejava`, `bean` and `protobuf-json` could also be silently changed to `"true"`.

**Fix (`AbstractConfig.java` only):** when a property has both an `isXxx()` and a `getXxx()` getter, `getMetaData()` now uses only `getXxx()`. `refresh()` already prefers `getXxx()` when it looks up property names. Properties with only an `isXxx()` getter work as before.

I didn't exclude `isGeneric` through `@Parameter`, as the issue suggests. It already has `excluded = true`, and `getMetaData()` deliberately ignores that flag so that excluded properties can still be configured.

**Behaviour change:** a reference that never sets `generic` now stays `null` after a refresh, so its URL no longer contains `generic=false`. It also picks up the consumer's `generic` setting. `isGeneric()` still returns `false` when nothing is set.

**Tests:** the new tests cover:
- unset values
- every generic mode
- an override through a system property
- inheritance from the consumer
- the general `get`/`is` rule

Five of the six new tests failed before the fix; the system property one already passed.
~~~

Session completed.
