# apache__dubbo-4567

Local evaluation result: resolved.

Submitted patch SHA-256: `3c563710cbeda54991b2bf40a20bb70cee875f02a2c33362ff3b7ef4f707503e`

## Submitted run

Claude Code 2.1.355 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
cd /testbed; git log --oneline | head -3; F=$(find . -name Version.java | grep common); echo $F; cat $F; cat $(find . -name 'VersionTest.java'); grep -rnE "isRelease26|isSupportResponseAtt|getIntVersion|LOWEST_VERSION|HIGHEST_PROTOCOL" --include=*.java . ; git log --oneline -- $F | head
~~~

**Result 1**

~~~
exit code 0, 0.7s
c304bf356 bump version to 2.7.4-SNAPSHOT (#4549)
68112e404 Remove duplicate code in AbstractConfig (#4492)
5eec017be Fix length of array is never negative (#4510)
./dubbo-common/src/main/java/org/apache/dubbo/common/Version.java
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
package org.apache.dubbo.common;

import org.apache.dubbo.common.logger.Logger;
import org.apache.dubbo.common.logger.LoggerFactory;
import org.apache.dubbo.common.utils.ClassUtils;
import org.apache.dubbo.common.utils.StringUtils;

import java.io.IOException;
import java.net.URL;
import java.security.CodeSource;
import java.util.Enumeration;
import java.util.HashMap;
import java.util.HashSet;
import java.util.Map;
import java.util.Set;
import java.util.regex.Matcher;
import java.util.regex.Pattern;

/**
 * Version
 */
public final class Version {
    private static final Logger logger = LoggerFactory.getLogger(Version.class);

    private static final Pattern PREFIX_DIGITS_PATTERN = Pattern.compile("^([0-9]*).*");

    // Dubbo RPC protocol version, for compatibility, it must not be between 2.0.10 ~ 2.6.2
    public static final String DEFAULT_DUBBO_PROTOCOL_VERSION = "2.0.2";
    // Dubbo implementation version, usually is jar version.
    private static final String VERSION = getVersion(Version.class, "");

    /**
     * For protocol compatibility purpose.
     * Because {@link #isSupportResponseAttachment} is checked for every call, int compare expect to has higher
     * performance than string.
     */
    private static final int LOWEST_VERSION_FOR_RESPONSE_ATTACHMENT = 2000200; // 2.0.2
    private static final Map<String, Integer> VERSION2INT = new HashMap<String, Integer>();

    static {
        // check if there's duplicated jar
        Version.checkDuplicate(Version.class);
    }

    private Version() {
    }

    public static String getProtocolVersion() {
        return DEFAULT_DUBBO_PROTOCOL_VERSION;
    }

    public static String getVersion() {
        return VERSION;
    }

    /**
     * Check the framework release version number to decide if it's 2.7.0 or higher
     */
    public static boolean isRelease270OrHigher(String version) {
        if (StringUtils.isEmpty(version)) {
            return false;
        }
        if (getIntVersion(version) >= 2070000) {
            return true;
        }
        return false;
    }

    /**
     * Check the framework release version number to decide if it's 2.6.3 or higher
     *
     * Because response attachments feature is firstly introduced in 2.6.3
     * and moreover we have no other approach to know the framework's version, so we use
     * isSupportResponseAttachment to decide if it's v2.6.3.
     */
    public static boolean isRelease263OrHigher(String version) {
        return isSupportResponseAttachment(version);
    }

    public static boolean isSupportResponseAttachment(String version) {
        if (StringUtils.isEmpty(version)) {
            return false;
        }
        // for previous dubbo version(2.0.10/020010~2.6.2/020602), this version is the jar's version, so they need to
        // be ignore
        int iVersion = getIntVersion(version);
        if (iVersion >= 2001000 && iVersion <= 2060200) {
            return false;
        }

        // 2.8.x is reserved for dubbox
        if (iVersion >= 2080000 && iVersion < 2090000) {
            return false;
        }

        return iVersion >= LOWEST_VERSION_FOR_RESPONSE_ATTACHMENT;
    }

    public static int getIntVersion(String version) {
        Integer v = VERSION2INT.get(version);
        if (v == null) {
            v = parseInt(version);
            // e.g., version number 2.6.3 will convert to 2060300
            if (version.split("\\.").length == 3) {
                v = v * 100;
            }
            VERSION2INT.put(version, v);
        }
        return v;
    }

    private static int parseInt(String version) {
        int v = 0;
        String[] vArr = version.split("\\.");
        int len = vArr.length;
        for (int i = 0; i < len; i++) {
            v += Integer.parseInt(getPrefixDigits(vArr[i])) * Math.pow(10, (len - i - 1) * 2);
        }
        return v;
    }

    /**
     * get prefix digits from given version string
     */
    private static String getPrefixDigits(String v) {
        Matcher matcher = PREFIX_DIGITS_PATTERN.matcher(v);
        if (matcher.find()) {
            return matcher.group(1);
        }
        return "";
    }

    public static String getVersion(Class<?> cls, String defaultVersion) {
        try {
            // find version info from MANIFEST.MF first
            Package pkg = cls.getPackage();
            String version = null;
            if (pkg != null) {
                version = pkg.getImplementationVersion();
                if (!StringUtils.isEmpty(version)) {
                    return version;
                }

                version = pkg.getSpecificationVersion();
                if (!StringUtils.isEmpty(version)) {
                    return version;
                }
            }

            // guess version fro jar file name if nothing's found from MANIFEST.MF
            CodeSource codeSource = cls.getProtectionDomain().getCodeSource();
            if (codeSource ==
...[549 characters omitted]...
rowable e) {
            // return default version when any exception is thrown
            logger.error("return default version, ignore exception " + e.getMessage(), e);
            return defaultVersion;
        }
    }

    /**
     * get version from file: path/to/group-module-x.y.z.jar, returns x.y.z
     */
    private static String getFromFile(String file) {
        // remove suffix ".jar": "path/to/group-module-x.y.z"
        file = file.substring(0, file.length() - 4);

        // remove path: "group-module-x.y.z"
        int i = file.lastIndexOf('/');
        if (i >= 0) {
            file = file.substring(i + 1);
        }

        // remove group: "module-x.y.z"
        i = file.indexOf("-");
        if (i >= 0) {
            file = file.substring(i + 1);
        }

        // remove module: "x.y.z"
        while (file.length() > 0 && !Character.isDigit(file.charAt(0))) {
            i = file.indexOf("-");
            if (i >= 0) {
                file = file.substring(i + 1);
            } else {
                break;
            }
        }
        return file;
    }

    public static void checkDuplicate(Class<?> cls, boolean failOnError) {
        checkDuplicate(cls.getName().replace('.', '/') + ".class", failOnError);
    }

    public static void checkDuplicate(Class<?> cls) {
        checkDuplicate(cls, false);
    }

    public static void checkDuplicate(String path, boolean failOnError) {
        try {
            // search in caller's classloader
            Set<String> files = getResources(path);
            // duplicated jar is found
            if (files.size() > 1) {
                String error = "Duplicate class " + path + " in " + files.size() + " jar " + files;
                if (failOnError) {
                    throw new IllegalStateException(error);
                } else {
                    logger.error(error);
                }
            }
        } catch (Throwable e) {
            logger.error(e.getMessage(), e);
        }
    }

    /**
     * search resources in caller's classloader
     */
    private static Set<String> getResources(String path) throws IOException {
        Enumeration<URL> urls = ClassUtils.getCallerClassLoader(Version.class).getResources(path);
        Set<String> files = new HashSet<String>();
        while (urls.hasMoreElements()) {
            URL url = urls.nextElement();
            if (url != null) {
                String file = url.getFile();
                if (file != null && file.length() > 0) {
                    files.add(file);
                }
            }
        }
        return files;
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
package org.apache.dubbo.common.version;


import org.apache.dubbo.common.Version;

import org.junit.jupiter.api.Assertions;
import org.junit.jupiter.api.Test;

public class VersionTest {

    @Test
    public void testGetProtocolVersion() {
        Assertions.assertEquals(Version.getProtocolVersion(), Version.DEFAULT_DUBBO_PROTOCOL_VERSION);
    }

    @Test
    public void testSupportResponseAttachment() {
        Assertions.assertTrue(Version.isSupportResponseAttachment("2.0.2"));
        Assertions.assertTrue(Version.isSupportResponseAttachment("2.0.3"));
        Assertions.assertFalse(Version.isSupportResponseAttachment("2.0.0"));
    }

    @Test
    public void testGetIntVersion() {
        Assertions.assertEquals(2060100, Version.getIntVersion("2.6.1"));
        Assertions.assertEquals(2060101, Version.getIntVersion("2.6.1.1"));
        Assertions.assertEquals(2070001, Version.getIntVersion("2.7.0.1"));
        Assertions.assertEquals(2070000, Version.getIntVersion("2.7.0"));
    }

    @Test
    public void testIsFramework270OrHigher() {
        Assertions.assertTrue(Version.isRelease270OrHigher("2.7.0"));
        Assertions.assertTrue(Version.isRelease270OrHigher("2.7.0.1"));
        Assertions.assertTrue(Version.isRelease270OrHigher("2.7.0.2"));
        Assertions.assertTrue(Version.isRelease270OrHigher("2.8.0"));
        Assertions.assertFalse(Version.isRelease270OrHigher("2.6.3"));
        Assertions.assertFalse(Version.isRelease270OrHigher("2.6.3.1"));
    }

    @Test
    public void testIsFramework263OrHigher() {
        Assertions.assertTrue(Version.isRelease263OrHigher("2.7.0"));
        Assertions.assertTrue(Version.isRelease263OrHigher("2.7.0.1"));
        Assertions.assertTrue(Version.isRelease263OrHigher("2.6.4"));
        Assertions.assertFalse(Version.isRelease263OrHigher("2.6.2"));
        Assertions.assertFalse(Version.isRelease263OrHigher("2.6.1.1"));
        Assertions.assertTrue(Version.isRelease263OrHigher("2.6.3"));
    }
}
./dubbo-rpc/dubbo-rpc-rmi/src/main/java/org/apache/dubbo/rpc/protocol/rmi/RmiProtocol.java:34:import static org.apache.dubbo.common.Version.isRelease263OrHigher;
./dubbo-rpc/dubbo-rpc-rmi/src/main/java/org/apache/dubbo/rpc/protocol/rmi/RmiProtocol.java:96:        } else if (isRelease263OrHigher(url.getParameter(DUBBO_VERSION_KEY))) {
./dubbo-rpc/dubbo-rpc-dubbo/src/main/java/org/apache/dubbo/rpc/protocol/dubbo/DubboCodec.java:195:        boolean attach = Version.isSupportResponseAttachment(version);
./dubbo-rpc/dubbo-rpc-http/src/main/java/org/apache/dubbo/rpc/protocol/http/HttpProtocol.java:142:                    if (Version.isRelease263OrHigher(url.getParameter(DUBBO_VERSION_KEY))) {
./dubbo-common/src/main/java/org/apache/dubbo/common/Version.java:50:     * Because {@link #isSupportResponseAttachment} is checked for every call, int compare expect to has higher
./dubbo-common/src/main/java/org/apache/dubbo/common/Version.java:53:    private static final int LOWEST_VERSION_FOR_RESPONSE_ATTACHMENT = 2000200; // 2.0.2
./dubbo-common/src/main/java/org/apache/dubbo/common/Version.java:79:        if (getIntVersion(version) >= 2070000) {
./dubbo-common/src/main/java/org/apache/dubbo/common/Version.java:90:     * isSupportResponseAttachment to decide if it's v2.6.3.
./dubbo-common/src/main/java/org/apache/dubbo/common/Version.java:92:    public static boolean isRelease263OrHigher(String version) {
./dubbo-common/src/main/java/org/apache/dubbo/common/Version.java:93:        return isSupportResponseAttachment(version);
./dubbo-common/src/main/java/org/apache/dubbo/common/Version.java:96:    public static boolean isSupportResponseAttachment(String version) {
./dubbo-common/src/main/java/org/apache/dubbo/common/Version.java:102:        int iVersion = getIntVersion(version);
./dubbo-common/src/main/java/org/apache/dubbo/common/Version.java:112:        return iVersion >= LOWEST_VERSION_FOR_RESPONSE_ATTACHMENT;
./dubbo-common/src/main/java/org/apache/dubbo/common/Version.java:115:    public static int getIntVersion(String version) {
./dubbo-common/src/test/java/org/apache/dubbo/common/version/VersionTest.java:34:        Assertions.assertTrue(Version.isSupportResponseAttachment("2.0.2"));
./dubbo-common/src/test/java/org/apache/dubbo/common/version/VersionTest.java:35:        Assertions.assertTrue(Version.isSupportResponseAttachment("2.0.3"));
./dubbo-common/src/test/java/org/apache/dubbo/common/version/VersionTest.java:36:        Assertions.assertFalse(Version.isSupportResponseAttachment("2.0.0"));
./dubbo-common/src/test/java/org/apache/dubbo/common/version/VersionTest.java:41:        Assertions.assertEquals(2060100, Version.getIntVersion("2.6.1"));
./dubbo-common/src/test/java/org/apache/dubbo/common/version/VersionTest.java:42:        Assertions.assertEquals(2060101, Version.getIntVersion("2.6.1.1"));
./dubbo-common/src/test/java/org/apache/dubbo/common/version/VersionTest.java:43:        Assertions.assertEquals(2070001, Version.getIntVersion("2.7.0.1"));
./dubbo-common/src/test/java/org/apache/dubbo/common/version/VersionTest.java:44:        Assertions.assertEquals(2070000, Version.getIntVersion("2.7.0"));
./dubbo-common/src/test/java/org/apache/dubbo/common/version/VersionTest.java:59:        Assertions.assertTrue(Version.isRelease263OrHigher("2.7.0"));
./dubbo-common/src/test/java/org/apache/dubbo/common/version/VersionTest.java:60:        Assertions.assertTrue(Version.isRelease263OrHigher("2.7.0.1"));
./dubbo-common/src/test/java/org/apache/dubbo/common/version/VersionTest.java:61:        Assertions.assertTrue(Version.isRelease263OrHigher("2.6.4"));
./dubbo-common/src/test/java/org/apache/dubbo/common/version/VersionTest.java:62:        Assertions.assertFalse(Version.isRelease263OrHigher("2.6.2"));
./dubbo-common/src/test/java/org/apache/dubbo/common/version/VersionTest.java:63:        Assertions.assertFalse(Version.isRelease263OrHigher("2.6.1.1"));
./dubbo-common/src/test/java/org/apache/dubbo/common/version/VersionTest.java:64:        Assertions.assertTrue(Version.isRelease263OrHigher("2.6.3"));
5fd41d7b2 dubbox升级dubbo版本的兼容性问题 (#3996)
e18904832 rename ClassHelper to ClassUtils, add MethodUtils (#3806)
5434ab74c Fix npe when package is null. (#3557)
d33784d3c Branch refactor version (#3471)
68fa9c189 Merge branch '2.7.0-release'
458a4504d call the util method (#3230)
1e1a5ecd9 refactor method name
f73e8cc3f refactor method name
a93e96c15 [Dubbo-3226] guarantee interoperability with 2.6.x and lower versions (#3229)
a35f9420f 'continue' statement is unnecessary as the last statement in a loop (#3046)

~~~

**Assistant**

~~~
The bug is that `<= 2060200` treats 2.6.2.1 (2060201) as past 2.6.2. Before writing tests, I'll check the callers, because they determine what `isRelease263OrHigher("2.0.2")` has to return.
~~~

#### 2. bash

~~~
cd /testbed; sed -n 80,115p dubbo-rpc/dubbo-rpc-rmi/src/main/java/org/apache/dubbo/rpc/protocol/rmi/RmiProtocol.java; sed -n 130,155p dubbo-rpc/dubbo-rpc-http/src/main/java/org/apache/dubbo/rpc/protocol/http/HttpProtocol.java; sed -n 185,225p dubbo-rpc/dubbo-rpc-dubbo/src/main/java/org/apache/dubbo/rpc/protocol/dubbo/DubboCodec.java; grep -rnE "DUBBO_VERSION_KEY" --include=*.java . | grep -v import | head -40; git show 5fd41d7b2 --stat | head -20; grep -rnE "20602|2\.6\.2" --include=*.java . | head
~~~

**Result 2**

~~~
exit code 0, 0.4s
          RMI needs extra parameter since it uses customized remote invocation object

          The customized RemoteInvocation was firstly introduced in v2.6.3; The package was renamed to 'org.apache.*' since v2.7.0
          Considering the above two conditions, we need to check before sending customized RemoteInvocation:
          1. if the provider version is v2.7.0 or higher, send 'org.apache.dubbo.rpc.protocol.rmi.RmiRemoteInvocation'.
          2. if the provider version is v2.6.3 or higher, send 'com.alibaba.dubbo.rpc.protocol.rmi.RmiRemoteInvocation'.
          3. if the provider version is lower than v2.6.3, does not use customized RemoteInvocation.
         */
        if (isRelease270OrHigher(url.getParameter(RELEASE_KEY))) {
            rmiProxyFactoryBean.setRemoteInvocationFactory((methodInvocation) -> {
                RemoteInvocation invocation = new RmiRemoteInvocation(methodInvocation);
                if (invocation != null && isGeneric) {
                    invocation.addAttribute(GENERIC_KEY, generic);
                }
                return invocation;
            });
        } else if (isRelease263OrHigher(url.getParameter(DUBBO_VERSION_KEY))) {
            rmiProxyFactoryBean.setRemoteInvocationFactory((methodInvocation) -> {
                RemoteInvocation invocation = new com.alibaba.dubbo.rpc.protocol.rmi.RmiRemoteInvocation(methodInvocation);
                if (invocation != null && isGeneric) {
                    invocation.addAttribute(GENERIC_KEY, generic);
                }
                return invocation;
            });
        }
        String serviceUrl = url.toIdentityString();
        if (isGeneric) {
            serviceUrl = serviceUrl + "/" + GENERIC_KEY;
        }
        rmiProxyFactoryBean.setServiceUrl(serviceUrl);
        rmiProxyFactoryBean.setServiceInterface(serviceType);
        rmiProxyFactoryBean.setCacheStub(true);
        rmiProxyFactoryBean.setLookupStubOnStartup(true);
        rmiProxyFactoryBean.setRefreshStubOnConnectFailure(true);
        rmiProxyFactoryBean.afterPropertiesSet();
        return (T) rmiProxyFactoryBean.getObject();
                  recognize org.apache.xxx.HttpRemoteInvocation'.
                 */
                if (Version.isRelease270OrHigher(url.getParameter(RELEASE_KEY))) {
                    invocation = new HttpRemoteInvocation(methodInvocation);
                } else {
                    /*
                      The customized 'com.alibaba.dubbo.rpc.protocol.http.HttpRemoteInvocation' was firstly introduced
                      in v2.6.3. The main purpose is to support transformation of attachments in HttpProtocol, see
                      https://github.com/apache/dubbo/pull/1827. To guarantee interoperability with lower
                      versions, we need to check if the provider is v2.6.3 or higher before sending customized
                      HttpRemoteInvocation.
                     */
                    if (Version.isRelease263OrHigher(url.getParameter(DUBBO_VERSION_KEY))) {
                        invocation = new com.alibaba.dubbo.rpc.protocol.http.HttpRemoteInvocation(methodInvocation);
                    } else {
                        invocation = new RemoteInvocation(methodInvocation);
                    }
                }
                if (isGeneric) {
                    invocation.addAttribute(GENERIC_KEY, generic);
                }
                return invocation;
            }
        });

        String key = url.toIdentityString();
                out.writeObject(encodeInvocationArgument(channel, inv, i));
            }
        }
        out.writeObject(inv.getAttachments());
    }

    @Override
    protected void encodeResponseData(Channel channel, ObjectOutput out, Object data, String version) throws IOException {
        Result result = (Result) data;
        // currently, the version value in Response records the version of Request
        boolean attach = Version.isSupportResponseAttachment(version);
        Throwable th = result.getException();
        if (th == null) {
            Object ret = result.getValue();
            if (ret == null) {
                out.writeByte(attach ? RESPONSE_NULL_VALUE_WITH_ATTACHMENTS : RESPONSE_NULL_VALUE);
            } else {
                out.writeByte(attach ? RESPONSE_VALUE_WITH_ATTACHMENTS : RESPONSE_VALUE);
                out.writeObject(ret);
            }
        } else {
            out.writeByte(attach ? RESPONSE_WITH_EXCEPTION_WITH_ATTACHMENTS : RESPONSE_WITH_EXCEPTION);
            out.writeObject(th);
        }

        if (attach) {
            // returns current version of Response to consumer side.
            result.getAttachments().put(DUBBO_VERSION_KEY, Version.getProtocolVersion());
            out.writeObject(result.getAttachments());
        }
    }
}
./dubbo-remoting/dubbo-remoting-api/src/main/java/org/apache/dubbo/remoting/Constants.java:138:    String DUBBO_VERSION_KEY = "dubbo";
./dubbo-remoting/dubbo-remoting-api/src/test/java/org/apache/dubbo/remoting/exchange/support/header/HeartBeatTaskTest.java:65:        url = url.addParameter(DUBBO_VERSION_KEY, "2.1.1");
./dubbo-rpc/dubbo-rpc-api/src/main/java/org/apache/dubbo/rpc/filter/ContextFilter.java:67:            attachments.remove(DUBBO_VERSION_KEY);
./dubbo-rpc/dubbo-rpc-api/src/test/java/org/apache/dubbo/rpc/support/MockInvocation.java:54:        attachments.put(DUBBO_VERSION_KEY, "1.0.0");
./dubbo-rpc/dubbo-rpc-rmi/src/main/java/org/apache/dubbo/rpc/protocol/rmi/RmiProtocol.java:96:        } else if (isRelease263OrHigher(url.getParameter(DUBBO_VERSION_KEY))) {
./dubbo-rpc/dubbo-rpc-dubbo/src/main/java/org/apache/dubbo/rpc/protocol/dubbo/DecodeableRpcInvocation.java:98:        setAttachment(DUBBO_VERSION_KEY, dubboVersion);
./dubbo-rpc/dubbo-rpc-dubbo/src/main/java/org/apache/dubbo/rpc/protocol/dubbo/DubboCodec.java:212:            result.getAttachments().put(DUBBO_VERSION_KEY, Version.getProtocolVersion());
./dubbo-rpc/dubbo-rpc-http/src/main/java/org/apache/dubbo/rpc/protocol/http/HttpProtocol.java:142:                    if (Version.isRelease263OrHigher(url.getParameter(DUBBO_VERSION_KEY))) {
./dubbo-compatible/src/test/java/org/apache/dubbo/service/MockInvocation.java:60:        attachments.put(DUBBO_VERSION_KEY, "1.0.0");
./dubbo-compatible/src/test/java/org/apache/dubbo/filter/LegacyInvocation.java:61:        attachments.put(DUBBO_VERSION_KEY, "1.0.0");
./dubbo-registry/dubbo-registry-api/src/main/java/org/apache/dubbo/registry/integration/RegistryProtocol.java:115:            WEIGHT_KEY, TIMESTAMP_KEY, DUBBO_VERSION_KEY, RELEASE_KEY
./dubbo-registry/dubbo-registry-api/src/main/java/org/apache/dubbo/registry/integration/RegistryProtocol.java:119:            APPLICATION_KEY, VERSION_KEY, GROUP_KEY, DUBBO_VERSION_KEY, RELEASE_KEY
./dubbo-config/dubbo-config-api/src/main/java/org/apache/dubbo/config/AbstractInterfaceConfig.java:410:        map.put(DUBBO_VERSION_KEY, Version.getProtocolVersion());
./dubbo-config/dubbo-config-api/src/main/java/org/apache/dubbo/config/ProtocolConfig.java:546:            this.setName(DUBBO_VERSION_KEY);
./dubbo-cluster/src/main/java/org/apache/dubbo/rpc/cluster/support/ClusterUtils.java:101:            reserveRemoteValue(DUBBO_VERSION_KEY, map, remoteMap);
./dubbo-cluster/src/test/java/org/apache/dubbo/rpc/cluster/directory/MockDirInvocation.java:54:        attachments.put(DUBBO_VERSION_KEY, "1.0.0");
./dubbo-cluster/src/test/java/org/apache/dubbo/rpc/cluster/support/ClusterUtilsTest.java:50:                .addParameter(DUBBO_VERSION_KEY, "2.3.7")
commit 5fd41d7b27b8bfa4230df2dc48c7c0d57b0ef98c
Author: [author removed]
Date:   Wed May 8 17:22:51 2019 +0800

    dubbox升级dubbo版本的兼容性问题 (#3996)

    Fixes #3537

 .../main/java/org/apache/dubbo/common/Version.java  | 21 +++++++++++++--------
 1 file changed, 13 insertions(+), 8 deletions(-)
./dubbo-common/src/main/java/org/apache/dubbo/common/Version.java:43:    // Dubbo RPC protocol version, for compatibility, it must not be between 2.0.10 ~ 2.6.2
./dubbo-common/src/main/java/org/apache/dubbo/common/Version.java:100:        // for previous dubbo version(2.0.10/020010~2.6.2/020602), this version is the jar's version, so they need to
./dubbo-common/src/main/java/org/apache/dubbo/common/Version.java:103:        if (iVersion >= 2001000 && iVersion <= 2060200) {
./dubbo-common/src/test/java/org/apache/dubbo/common/version/VersionTest.java:62:        Assertions.assertFalse(Version.isRelease263OrHigher("2.6.2"));

~~~

#### 3. edit

~~~
{
 "path": "/testbed/dubbo-common/src/test/java/org/apache/dubbo/common/version/VersionTest.java",
 "old": "        Assertions.assertFalse(Version.isSupportResponseAttachment(\"2.0.0\"));\n    }",
 "new": "        Assertions.assertFalse(Version.isSupportResponseAttachment(\"2.0.0\"));\n        // jar versions 2.0.10 ~ 2.6.2, including releases based on them, don't support attachments\n        Assertions.assertFalse(Version.isSupportResponseAttachment(\"2.0.10\"));\n        Assertions.assertFalse(Version.isSupportResponseAttachment(\"2.6.2\"));\n        Assertions.assertFalse(Version.isSupportResponseAttachment(\"2.6.2.1\"));\n        Assertions.assertFalse(Version.isSupportResponseAttachment(\"2.6.2.99\"));\n        Assertions.assertFalse(Version.isSupportResponseAttachment(\"2.6.2.1-SNAPSHOT\"));\n        Assertions.assertTrue(Version.isSupportResponseAttachment(\"2.6.3\"));\n        Assertions.assertTrue(Version.isSupportResponseAttachment(\"2.6.3.1\"));\n        Assertions.assertTrue(Version.isSupportResponseAttachment(\"2.7.2\"));\n        // 2.8.x is reserved for dubbox\n        Assertions.assertFalse(Version.isSupportResponseAttachment(\"2.8.4\"));\n        Assertions.assertFalse(Version.isSupportResponseAttachment(null));\n        Assertions.assertFalse(Version.isSupportResponseAttachment(\"\"));\n    }"
}
~~~

**Result 3**

~~~
Edited /testbed/dubbo-common/src/test/java/org/apache/dubbo/common/version/VersionTest.java (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 4. edit

~~~
{
 "path": "/testbed/dubbo-common/src/test/java/org/apache/dubbo/common/version/VersionTest.java",
 "old": "        Assertions.assertTrue(Version.isRelease263OrHigher(\"2.6.3\"));\n    }",
 "new": "        Assertions.assertTrue(Version.isRelease263OrHigher(\"2.6.3\"));\n        Assertions.assertFalse(Version.isRelease263OrHigher(\"2.6.2.1\"));\n        Assertions.assertFalse(Version.isRelease263OrHigher(\"2.6.2.99\"));\n        Assertions.assertTrue(Version.isRelease263OrHigher(\"2.6.3.0\"));\n        Assertions.assertTrue(Version.isRelease263OrHigher(\"2.6.3.1\"));\n        // 2.6.3+ peers report the protocol version rather than the jar version\n        Assertions.assertTrue(Version.isRelease263OrHigher(Version.DEFAULT_DUBBO_PROTOCOL_VERSION));\n        Assertions.assertFalse(Version.isRelease263OrHigher(null));\n        Assertions.assertFalse(Version.isRelease263OrHigher(\"\"));\n    }"
}
~~~

**Result 4**

~~~
Edited /testbed/dubbo-common/src/test/java/org/apache/dubbo/common/version/VersionTest.java (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 5. bash

~~~
{
 "command": "cd /testbed; mvn -o -q -pl dubbo-common -am test -Dtest=VersionTest -DfailIfNoTests=false 2>&1 | tail -30",
 "timeout_s": 600
}
~~~

**Result 5**

~~~
exit code 0, 15.1s
[ERROR] Tests run: 5, Failures: 2, Errors: 0, Skipped: 0, Time elapsed: 0.261 s <<< FAILURE! - in org.apache.dubbo.common.version.VersionTest
[ERROR] testSupportResponseAttachment  Time elapsed: 0.236 s  <<< FAILURE!
org.opentest4j.AssertionFailedError: expected: <false> but was: <true>
	at org.apache.dubbo.common.version.VersionTest.testSupportResponseAttachment(VersionTest.java:40)

[ERROR] testIsFramework263OrHigher  Time elapsed: 0.003 s  <<< FAILURE!
org.opentest4j.AssertionFailedError: expected: <false> but was: <true>
	at org.apache.dubbo.common.version.VersionTest.testIsFramework263OrHigher(VersionTest.java:78)

[ERROR] Failures:
[ERROR]   VersionTest.testIsFramework263OrHigher:78 expected: <false> but was: <true>
[ERROR]   VersionTest.testSupportResponseAttachment:40 expected: <false> but was: <true>
[ERROR] Tests run: 5, Failures: 2, Errors: 0, Skipped: 0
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

~~~

**Assistant**

~~~
Both tests fail on 2.6.2.1 and nothing before it, which matches the issue. The fix is to exclude everything below 2.6.3.
~~~

#### 6. edit

~~~
{
 "path": "/testbed/dubbo-common/src/main/java/org/apache/dubbo/common/Version.java",
 "old": "        // be ignore\n        int iVersion = getIntVersion(version);\n        if (iVersion >= 2001000 && iVersion <= 2060200) {",
 "new": "        // be ignore. Releases based on 2.6.2, e.g. 2.6.2.1, belong to this range too, so everything below 2.6.3 is\n        // excluded.\n        int iVersion = getIntVersion(version);\n        if (iVersion >= 2001000 && iVersion < 2060300) {"
}
~~~

**Result 6**

~~~
Edited /testbed/dubbo-common/src/main/java/org/apache/dubbo/common/Version.java (1 replacement(s)).
~~~

#### 7. bash

~~~
{
 "command": "cd /testbed; mvn -o -q -pl dubbo-common,dubbo-rpc/dubbo-rpc-dubbo,dubbo-rpc/dubbo-rpc-http,dubbo-rpc/dubbo-rpc-rmi -am test -Dtest='VersionTest,DubboCodec*,DubboProtocolTest,HttpProtocolTest,RmiProtocolTest' -DfailIfNoTests=false 2>&1 | grep -E \"Tests run|ERROR|BUILD\" | tail -30; ls dubbo-rpc/*/target/surefire-reports/*.txt dubbo-common/target/surefire-reports/*.txt | xargs grep -h \"Tests run\"; git status --short; git diff",
 "timeout_s": 1200
}
~~~

**Result 7**

~~~
exit code 0, 82.3s
Tests run: 5, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.232 s - in org.apache.dubbo.common.version.VersionTest
Tests run: 7, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 44.104 s - in org.apache.dubbo.rpc.protocol.dubbo.DubboProtocolTest
Tests run: 8, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 1.44 s - in org.apache.dubbo.rpc.protocol.http.HttpProtocolTest
Tests run: 4, Failures: 0, Errors: 0, Skipped: 1, Time elapsed: 7.401 s - in org.apache.dubbo.rpc.protocol.rmi.RmiProtocolTest
 M dubbo-common/src/main/java/org/apache/dubbo/common/Version.java
 M dubbo-common/src/test/java/org/apache/dubbo/common/version/VersionTest.java
diff --git a/dubbo-common/src/main/java/org/apache/dubbo/common/Version.java b/dubbo-common/src/main/java/org/apache/dubbo/common/Version.java
index a015b44e9..215ccd9de 100644
--- a/dubbo-common/src/main/java/org/apache/dubbo/common/Version.java
+++ b/dubbo-common/src/main/java/org/apache/dubbo/common/Version.java
@@ -98,9 +98,10 @@ public final class Version {
             return false;
         }
         // for previous dubbo version(2.0.10/020010~2.6.2/020602), this version is the jar's version, so they need to
-        // be ignore
+        // be ignore. Releases based on 2.6.2, e.g. 2.6.2.1, belong to this range too, so everything below 2.6.3 is
+        // excluded.
         int iVersion = getIntVersion(version);
-        if (iVersion >= 2001000 && iVersion <= 2060200) {
+        if (iVersion >= 2001000 && iVersion < 2060300) {
             return false;
         }

diff --git a/dubbo-common/src/test/java/org/apache/dubbo/common/version/VersionTest.java b/dubbo-common/src/test/java/org/apache/dubbo/common/version/VersionTest.java
index 10da6f047..d8d942928 100644
--- a/dubbo-common/src/test/java/org/apache/dubbo/common/version/VersionTest.java
+++ b/dubbo-common/src/test/java/org/apache/dubbo/common/version/VersionTest.java
@@ -34,6 +34,19 @@ public class VersionTest {
         Assertions.assertTrue(Version.isSupportResponseAttachment("2.0.2"));
         Assertions.assertTrue(Version.isSupportResponseAttachment("2.0.3"));
         Assertions.assertFalse(Version.isSupportResponseAttachment("2.0.0"));
+        // jar versions 2.0.10 ~ 2.6.2, including releases based on them, don't support attachments
+        Assertions.assertFalse(Version.isSupportResponseAttachment("2.0.10"));
+        Assertions.assertFalse(Version.isSupportResponseAttachment("2.6.2"));
+        Assertions.assertFalse(Version.isSupportResponseAttachment("2.6.2.1"));
+        Assertions.assertFalse(Version.isSupportResponseAttachment("2.6.2.99"));
+        Assertions.assertFalse(Version.isSupportResponseAttachment("2.6.2.1-SNAPSHOT"));
+        Assertions.assertTrue(Version.isSupportResponseAttachment("2.6.3"));
+        Assertions.assertTrue(Version.isSupportResponseAttachment("2.6.3.1"));
+        Assertions.assertTrue(Version.isSupportResponseAttachment("2.7.2"));
+        // 2.8.x is reserved for dubbox
+        Assertions.assertFalse(Version.isSupportResponseAttachment("2.8.4"));
+        Assertions.assertFalse(Version.isSupportResponseAttachment(null));
+        Assertions.assertFalse(Version.isSupportResponseAttachment(""));
     }

     @Test
@@ -62,5 +75,13 @@ public class VersionTest {
         Assertions.assertFalse(Version.isRelease263OrHigher("2.6.2"));
         Assertions.assertFalse(Version.isRelease263OrHigher("2.6.1.1"));
         Assertions.assertTrue(Version.isRelease263OrHigher("2.6.3"));
+        Assertions.assertFalse(Version.isRelease263OrHigher("2.6.2.1"));
+        Assertions.assertFalse(Version.isRelease263OrHigher("2.6.2.99"));
+        Assertions.assertTrue(Version.isRelease263OrHigher("2.6.3.0"));
+        Assertions.assertTrue(Version.isRelease263OrHigher("2.6.3.1"));
+        // 2.6.3+ peers report the protocol version rather than the jar version
+        Assertions.assertTrue(Version.isRelease263OrHigher(Version.DEFAULT_DUBBO_PROTOCOL_VERSION));
+        Assertions.assertFalse(Version.isRelease263OrHigher(null));
+        Assertions.assertFalse(Version.isRelease263OrHigher(""));
     }
 }

~~~

**Assistant**

~~~
A 2.7.x provider no longer sends response attachments to a consumer on 2.6.2.1, so the "Unknown result flag … get 4" exception should no longer occur. I tested the version check itself, not a live call between a 2.6.2.1 consumer and a 2.7.x provider.

**Cause:** `Version.isSupportResponseAttachment` excluded old versions only up to exactly 2.6.2. The version 2.6.2.1 converts to 2060201, just above that limit of 2060200. The provider therefore treated the consumer as 2.6.3 or later and sent a response format it can't read.

**Fix:** in `dubbo-common/.../Version.java`, the check now excludes everything from 2.0.10 up to, but not including, 2.6.3. That covers any four-part version based on 2.6.2. `isRelease263OrHigher` calls the same method, so the HTTP and RMI protocols get the correction too.

I kept `isRelease263OrHigher` tied to that method instead of comparing directly with 2.6.3. Dubbo 2.6.3 and later report the protocol version `2.0.2` in the `dubbo` URL parameter, and a direct comparison would wrongly treat them as old.

**Tests:** I added cases to `VersionTest` for:
- 2.6.2.1, 2.6.2.99 and a snapshot version
- the 2.6.3 boundary
- the protocol version
- the 2.8.x range reserved for dubbox
- null and empty values

The two extended tests failed on 2.6.2.1 before the fix. `VersionTest` and the Dubbo, HTTP and RMI protocol tests now pass, with one RMI test skipped; I did not run the full test suite.

**Not covered:** versions with five or more parts, such as 2.6.2.1.1, are still converted incorrectly by `getIntVersion`. That problem was there before, and I left it alone because it is outside this issue.
~~~

Session completed.
