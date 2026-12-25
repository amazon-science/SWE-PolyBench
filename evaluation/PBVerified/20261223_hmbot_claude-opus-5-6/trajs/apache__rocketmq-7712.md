# apache__rocketmq-7712

Local evaluation result: resolved.

Submitted patch SHA-256: `719675e3e8623eb226e392ff538849d4e34129e02079e71b507dcd469eba0983`

## Submitted run

Claude Code 2.1.355 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
cd /testbed; git log --oneline | head -3; git status --short; grep -n "split\|String join\|String list2String" -A22 common/src/main/java/org/apache/rocketmq/common/UtilAll.java; grep -rnE "UtilAll\.(split|join|list2String|string2List)|[^.a-zA-Z](split|join)\(" --include=*.java . | grep -v "\.split("; grep -rn "UtilAll.split" --include=*.java .; grep -n "split\|join\|Test" -A12 common/src/test/java/org/apache/rocketmq/common/UtilAllTest.java | tail -130
~~~

**Result 1**

~~~
exit code 0, 0.6s
9e4fd0e68 [ISSUE #7697] Fix can't open controller metricsExporter. (#7705)
2c5bc1422 Fix ascii validate for ppv2 tls. (#7703)
59e8f9b66 [ISSUE #7644] Optimize client rebalance
 M pom.xml
119:        String[] whiles = when.split(";");
120-        if (whiles.length > 0) {
121-            Calendar now = Calendar.getInstance();
122-            for (String w : whiles) {
123-                int nowHour = Integer.parseInt(w);
124-                if (nowHour == now.get(Calendar.HOUR_OF_DAY)) {
125-                    return true;
126-                }
127-            }
128-        }
129-
130-        return false;
131-    }
132-
133-    public static String timeMillisToHumanString() {
134-        return timeMillisToHumanString(System.currentTimeMillis());
135-    }
136-
137-    public static String timeMillisToHumanString(final long t) {
138-        Calendar cal = Calendar.getInstance();
139-        cal.setTimeInMillis(t);
140-        return String.format("%04d%02d%02d%02d%02d%02d%03d", cal.get(Calendar.YEAR), cal.get(Calendar.MONTH) + 1,
141-            cal.get(Calendar.DAY_OF_MONTH), cal.get(Calendar.HOUR_OF_DAY), cal.get(Calendar.MINUTE), cal.get(Calendar.SECOND),
--
663:    public static String join(List<String> list, String splitter) {
664-        if (list == null) {
665-            return null;
666-        }
667-
668-        StringBuilder str = new StringBuilder();
669-        for (int i = 0; i < list.size(); i++) {
670-            str.append(list.get(i));
671-            if (i == list.size() - 1) {
672-                break;
673-            }
674:            str.append(splitter);
675-        }
676-        return str.toString();
677-    }
678-
679:    public static List<String> split(String str, String splitter) {
680-        if (str == null) {
681-            return null;
682-        }
683-
684:        String[] addrArray = str.split(splitter);
685-        return Arrays.asList(addrArray);
686-    }
687-
688-    public static void deleteEmptyDirectory(File file) {
689-        if (file == null || !file.exists()) {
690-            return;
691-        }
692-        if (!file.isDirectory()) {
693-            return;
694-        }
695-        File[] files = file.listFiles();
696-        if (files == null || files.length <= 0) {
697-            file.delete();
698-            STORE_LOG.info("delete empty direct, {}", file.getPath());
699-        }
700-    }
701-
702-    /**
703-     * Free direct-buffer's memory actively.
704-     * @param buffer Direct buffer to free.
705-     */
706-    public static void cleanBuffer(final ByteBuffer buffer) {
--
721:                String[] dirs = dirName.trim().split(MixAll.MULTI_PATH_SPLITTER);
722-                for (String dir : dirs) {
723-                    createDirIfNotExist(dir);
724-                }
725-            } else {
726-                createDirIfNotExist(dirName);
727-            }
728-        }
729-    }
730-
731-    private static void createDirIfNotExist(String dirName) {
732-        File f = new File(dirName);
733-        if (!f.exists()) {
734-            boolean result = f.mkdirs();
735-            STORE_LOG.info(dirName + " mkdir " + (result ? "OK" : "Failed"));
736-        }
737-    }
738-
739-    public static long calculateFileSizeInPath(File path) {
740-        long size = 0;
741-        try {
742-            if (!path.exists() || Files.isSymbolicLink(path.toPath())) {
743-                return 0;
./remoting/src/main/java/org/apache/rocketmq/remoting/protocol/header/ExtraInfoUtil.java:32:    public static String[] split(String extraInfo) {
./common/src/main/java/org/apache/rocketmq/common/UtilAll.java:663:    public static String join(List<String> list, String splitter) {
./common/src/main/java/org/apache/rocketmq/common/UtilAll.java:679:    public static List<String> split(String str, String splitter) {
./common/src/test/java/org/apache/rocketmq/common/UtilAllTest.java:139:        assertEquals("groupA=DENY,groupB=PUB|SUB,groupC=SUB", UtilAll.join(list, comma));
./common/src/test/java/org/apache/rocketmq/common/UtilAllTest.java:140:        assertEquals(null, UtilAll.join(null, comma));
./common/src/test/java/org/apache/rocketmq/common/UtilAllTest.java:142:        assertEquals("", UtilAll.join(objects, comma));
./client/src/main/java/org/apache/rocketmq/client/impl/MQClientAPIImpl.java:425:        requestHeader.setTopicPerms(UtilAll.join(plainAccessConfig.getTopicPerms(), ","));
./client/src/main/java/org/apache/rocketmq/client/impl/MQClientAPIImpl.java:426:        requestHeader.setGroupPerms(UtilAll.join(plainAccessConfig.getGroupPerms(), ","));
./broker/src/main/java/org/apache/rocketmq/broker/processor/AdminBrokerProcessor.java:598:        accessConfig.setTopicPerms(UtilAll.split(requestHeader.getTopicPerms(), ","));
./broker/src/main/java/org/apache/rocketmq/broker/processor/AdminBrokerProcessor.java:599:        accessConfig.setGroupPerms(UtilAll.split(requestHeader.getGroupPerms(), ","));
./broker/src/main/java/org/apache/rocketmq/broker/processor/AdminBrokerProcessor.java:672:            if (accessValidator.updateGlobalWhiteAddrsConfig(UtilAll.split(requestHeader.getGlobalWhiteAddrs(), ","),
47:        assertThat(currentStackTrace).contains("UtilAllTest.testCurrentStackTrace(");
48-    }
49-
50:    @Test
51-    public void testProperties2Object() {
52-        DemoConfig demoConfig = new DemoConfig();
53-        Properties properties = new Properties();
54-        properties.setProperty("demoWidth", "123");
55-        properties.setProperty("demoLength", "456");
56-        properties.setProperty("demoOK", "true");
57:        properties.setProperty("demoName", "TestDemo");
58-        MixAll.properties2Object(properties, demoConfig);
59-        assertThat(demoConfig.getDemoLength()).isEqualTo(456);
60-        assertThat(demoConfig.getDemoWidth()).isEqualTo(123);
61-        assertThat(demoConfig.isDemoOK()).isTrue();
62:        assertThat(demoConfig.getDemoName()).isEqualTo("TestDemo");
63-    }
64-
65:    @Test
66-    public void testProperties2String() {
67-        DemoSubConfig demoConfig = new DemoSubConfig();
68-        demoConfig.setDemoLength(123);
69-        demoConfig.setDemoWidth(456);
70:        demoConfig.setDemoName("TestDemo");
71-        demoConfig.setDemoOK(true);
72-
73-        demoConfig.setSubField0("1");
74-        demoConfig.setSubField1(false);
75-
76-        Properties properties = MixAll.object2Properties(demoConfig);
77-        assertThat(properties.getProperty("demoLength")).isEqualTo("123");
78-        assertThat(properties.getProperty("demoWidth")).isEqualTo("456");
79-        assertThat(properties.getProperty("demoOK")).isEqualTo("true");
80:        assertThat(properties.getProperty("demoName")).isEqualTo("TestDemo");
81-
82-        assertThat(properties.getProperty("subField0")).isEqualTo("1");
83-        assertThat(properties.getProperty("subField1")).isEqualTo("false");
84-
85-        properties = MixAll.object2Properties(new Object());
86-        assertEquals(0, properties.size());
87-    }
88-
89:    @Test
90-    public void testIsPropertiesEqual() {
91-        final Properties p1 = new Properties();
92-        final Properties p2 = new Properties();
93-
94-        p1.setProperty("a", "1");
95-        p1.setProperty("b", "2");
96-        p2.setProperty("a", "1");
97-        p2.setProperty("b", "2");
98-
99-        assertThat(MixAll.isPropertiesEqual(p1, p2)).isTrue();
100-    }
101-
102:    @Test
103-    public void testGetPid() {
104-        assertThat(UtilAll.getPid()).isGreaterThan(0);
105-    }
106-
107:    @Test
108-    public void testGetDiskPartitionSpaceUsedPercent() {
109-        String tmpDir = System.getProperty("java.io.tmpdir");
110-
111-        assertThat(UtilAll.getDiskPartitionSpaceUsedPercent(null)).isCloseTo(-1, within(0.000001));
112-        assertThat(UtilAll.getDiskPartitionSpaceUsedPercent("")).isCloseTo(-1, within(0.000001));
113-        assertThat(UtilAll.getDiskPartitionSpaceUsedPercent("nonExistingPath")).isCloseTo(-1, within(0.000001));
114-        assertThat(UtilAll.getDiskPartitionSpaceUsedPercent(tmpDir)).isNotCloseTo(-1, within(0.000001));
115-    }
116-
117:    @Test
118-    public void testIsBlank() {
119-        assertThat(UtilAll.isBlank("Hello ")).isFalse();
120-        assertThat(UtilAll.isBlank(" Hello")).isFalse();
121-        assertThat(UtilAll.isBlank("He llo")).isFalse();
122-        assertThat(UtilAll.isBlank("  ")).isTrue();
123-        assertThat(UtilAll.isBlank("Hello")).isFalse();
124-    }
125-
126:    @Test
127-    public void testIPv6Check() throws UnknownHostException {
128-        InetAddress nonInternal = InetAddress.getByName("2408:4004:0180:8100:3FAA:1DDE:2B3F:898A");
129-        InetAddress internal = InetAddress.getByName("FE80:0000:0000:0000:0000:0000:0000:FFFF");
130-        assertThat(UtilAll.isInternalV6IP(nonInternal)).isFalse();
131-        assertThat(UtilAll.isInternalV6IP(internal)).isTrue();
132-        assertThat(UtilAll.ipToIPv6Str(nonInternal.getAddress()).toUpperCase()).isEqualTo("2408:4004:0180:8100:3FAA:1DDE:2B3F:898A");
133-    }
134-
135:    @Test
136-    public void testJoin() {
137-        List<String> list = Arrays.asList("groupA=DENY", "groupB=PUB|SUB", "groupC=SUB");
138-        String comma = ",";
139:        assertEquals("groupA=DENY,groupB=PUB|SUB,groupC=SUB", UtilAll.join(list, comma));
140:        assertEquals(null, UtilAll.join(null, comma));
141-        List<String> objects = Collections.emptyList();
142:        assertEquals("", UtilAll.join(objects, comma));
143-    }
144-
145-    static class DemoConfig {
146-        private int demoWidth = 0;
147-        private int demoLength = 0;
148-        private boolean demoOK = false;
149-        private String demoName = "haha";
150-
151-        int getDemoWidth() {
152-            return demoWidth;
153-        }
154-
--
215:    @Test
216-    public void testCleanBuffer() {
217-        UtilAll.cleanBuffer(null);
218-        UtilAll.cleanBuffer(ByteBuffer.allocateDirect(10));
219-        UtilAll.cleanBuffer(ByteBuffer.allocateDirect(0));
220-        UtilAll.cleanBuffer(ByteBuffer.allocate(10));
221-    }
222-
223:    @Test
224-    public void testCalculateFileSizeInPath() throws Exception {
225-        /**
226-         * testCalculateFileSizeInPath
227-         *  - file_0
228-         *  - dir_1
229-         *      - file_1_0
230-         *      - file_1_1
231-         *      - dir_1_2
232-         *          - file_1_2_0
233-         *  - dir_2
234-         */
235-        File baseFile = tempDir.getRoot();

~~~

#### 2. bash

~~~
cd /testbed; cat acl/src/main/java/org/apache/rocketmq/acl/plain/PlainPermissionManager.java; grep -rln "lobalWhite" --include=*.java .; git log --oneline -8 -- acl/src/test common/src/test/java/org/apache/rocketmq/common/UtilAllTest.java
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
package org.apache.rocketmq.acl.plain;

import java.io.File;
import java.io.IOException;
import java.nio.file.FileAlreadyExistsException;
import java.nio.file.Files;
import java.nio.file.Path;
import java.nio.file.Paths;
import java.util.ArrayList;
import java.util.HashMap;
import java.util.HashSet;
import java.util.Iterator;
import java.util.LinkedList;
import java.util.List;
import java.util.Map;
import java.util.Set;
import java.util.concurrent.atomic.AtomicLong;
import org.apache.commons.lang3.StringUtils;
import org.apache.rocketmq.acl.PermissionChecker;
import org.apache.rocketmq.acl.common.AclConstants;
import org.apache.rocketmq.acl.common.AclException;
import org.apache.rocketmq.acl.common.AclUtils;
import org.apache.rocketmq.acl.common.Permission;
import org.apache.rocketmq.common.AclConfig;
import org.apache.rocketmq.common.MixAll;
import org.apache.rocketmq.common.PlainAccessConfig;
import org.apache.rocketmq.common.constant.LoggerName;
import org.apache.rocketmq.common.topic.TopicValidator;
import org.apache.rocketmq.logging.org.slf4j.Logger;
import org.apache.rocketmq.logging.org.slf4j.LoggerFactory;
import org.apache.rocketmq.remoting.protocol.DataVersion;
import org.apache.rocketmq.srvutil.AclFileWatchService;

public class PlainPermissionManager {

    private static final Logger log = LoggerFactory.getLogger(LoggerName.COMMON_LOGGER_NAME);

    private String fileHome = System.getProperty(MixAll.ROCKETMQ_HOME_PROPERTY,
        System.getenv(MixAll.ROCKETMQ_HOME_ENV));

    private String defaultAclDir;

    private String defaultAclFile;

    private Map<String/** fileFullPath **/, Map<String/** AccessKey **/, PlainAccessResource>> aclPlainAccessResourceMap = new HashMap<>();

    private Map<String/** AccessKey **/, String/** fileFullPath **/> accessKeyTable = new HashMap<>();

    private List<RemoteAddressStrategy> globalWhiteRemoteAddressStrategy = new ArrayList<>();

    private RemoteAddressStrategyFactory remoteAddressStrategyFactory = new RemoteAddressStrategyFactory();

    private Map<String/** fileFullPath **/, List<RemoteAddressStrategy>> globalWhiteRemoteAddressStrategyMap = new HashMap<>();

    private boolean isWatchStart;

    private Map<String/** fileFullPath **/, DataVersion> dataVersionMap = new HashMap<>();

    @Deprecated
    private final DataVersion dataVersion = new DataVersion();

    private List<String> fileList = new ArrayList<>();

    private final PermissionChecker permissionChecker = new PlainPermissionChecker();

    public PlainPermissionManager() {
        this.defaultAclDir = MixAll.dealFilePath(fileHome + File.separator + "conf" + File.separator + "acl");
        this.defaultAclFile = MixAll.dealFilePath(fileHome + File.separator + System.getProperty("rocketmq.acl.plain.file", "conf" + File.separator + "plain_acl.yml"));
        load();
        watch();
    }

    public List<String> getAllAclFiles(String path) {
        if (!new File(path).exists()) {
            log.info("The default acl dir {} is not exist", path);
            return new ArrayList<>();
        }
        List<String> allAclFileFullPath = new ArrayList<>();
        File file = new File(path);
        File[] files = file.listFiles();
        for (int i = 0; i < files.length; i++) {
            String fileName = files[i].getAbsolutePath();
            File f = new File(fileName);
            if (fileName.equals(fileHome + MixAll.ACL_CONF_TOOLS_FILE)) {
                continue;
            } else if (fileName.endsWith(".yml") || fileName.endsWith(".yaml")) {
                allAclFileFullPath.add(fileName);
            } else if (f.isDirectory()) {
                allAclFileFullPath.addAll(getAllAclFiles(fileName));
            }
        }
        return allAclFileFullPath;
    }

    public void load() {
        if (fileHome == null || fileHome.isEmpty()) {
            return;
        }

        Map<String, Map<String, PlainAccessResource>> aclPlainAccessResourceMap = new HashMap<>();
        Map<String, String> accessKeyTable = new HashMap<>();
        List<RemoteAddressStrategy> globalWhiteRemoteAddressStrategy = new ArrayList<>();
        Map<String, List<RemoteAddressStrategy>> globalWhiteRemoteAddressStrategyMap = new HashMap<>();
        Map<String, DataVersion> dataVersionMap = new HashMap<>();

        assureAclConfigFilesExist();

        fileList = getAllAclFiles(defaultAclDir);
        if (new File(defaultAclFile).exists() && !fileList.contains(defaultAclFile)) {
            fileList.add(defaultAclFile);
        }

        for (int i = 0; i < fileList.size(); i++) {
            final String currentFile = MixAll.dealFilePath(fileList.get(i));
            PlainAccessData plainAclConfData = AclUtils.getYamlDataObject(currentFile,
                PlainAccessData.class);
            if (plainAclConfData == null) {
                log.warn("No data in file {}", currentFile);
                continue;
            }
            log.info("Broker plain acl conf data is : {}", plainAclConfData.toString());

            List<RemoteAddressStrategy> globalWhiteRemoteAddressStrategyList = new ArrayList<>();
            List<String> globalWhiteRemoteAddressesList = plainAclConfData.
...[17698 characters omitted]...
     if (!file.exists() || file.isDirectory()) {
            log.error("Parameter value " + fileName + " is not exist or is a directory, please check your parameter");
            return false;
        }

        if (!file.getAbsolutePath().startsWith(fileHome)) {
            log.error("Parameter value " + fileName + " is not in the directory rocketmq.home.dir " + fileHome);
            return false;
        }

        if (!fileName.endsWith(".yml") && fileName.endsWith(".yaml")) {
            log.error("Parameter value " + fileName + " is not a ACL configuration file");
            return false;
        }

        PlainAccessData aclAccessConfigMap = AclUtils.getYamlDataObject(fileName, PlainAccessData.class);
        if (aclAccessConfigMap == null) {
            aclAccessConfigMap = new PlainAccessData();
            log.info("No data in {}, create a new aclAccessConfigMap", fileName);
        }
        // Update globalWhiteRemoteAddr element in memory map firstly
        aclAccessConfigMap.setGlobalWhiteRemoteAddresses(new ArrayList<>(globalWhiteAddrsList));
        return AclUtils.writeDataObject(fileName, updateAclConfigFileVersion(fileName, aclAccessConfigMap));

    }

    public AclConfig getAllAclConfig() {
        AclConfig aclConfig = new AclConfig();
        List<PlainAccessConfig> configs = new ArrayList<>();
        List<String> whiteAddrs = new ArrayList<>();
        Set<String> accessKeySets = new HashSet<>();

        for (int i = 0; i < fileList.size(); i++) {
            String path = fileList.get(i);
            PlainAccessData plainAclConfData = AclUtils.getYamlDataObject(path,
                PlainAccessData.class);
            if (plainAclConfData == null) {
                continue;
            }
            List<String> globalWhiteAddrs = plainAclConfData.getGlobalWhiteRemoteAddresses();
            if (globalWhiteAddrs != null && !globalWhiteAddrs.isEmpty()) {
                whiteAddrs.addAll(globalWhiteAddrs);
            }

            List<PlainAccessConfig> plainAccessConfigs = plainAclConfData.getAccounts();
            if (plainAccessConfigs != null && !plainAccessConfigs.isEmpty()) {
                for (int j = 0; j < plainAccessConfigs.size(); j++) {
                    if (!accessKeySets.contains(plainAccessConfigs.get(j).getAccessKey())) {
                        accessKeySets.add(plainAccessConfigs.get(j).getAccessKey());
                        PlainAccessConfig plainAccessConfig = new PlainAccessConfig();
                        plainAccessConfig.setGroupPerms(plainAccessConfigs.get(j).getGroupPerms());
                        plainAccessConfig.setDefaultTopicPerm(plainAccessConfigs.get(j).getDefaultTopicPerm());
                        plainAccessConfig.setDefaultGroupPerm(plainAccessConfigs.get(j).getDefaultGroupPerm());
                        plainAccessConfig.setAccessKey(plainAccessConfigs.get(j).getAccessKey());
                        plainAccessConfig.setSecretKey(plainAccessConfigs.get(j).getSecretKey());
                        plainAccessConfig.setAdmin(plainAccessConfigs.get(j).isAdmin());
                        plainAccessConfig.setTopicPerms(plainAccessConfigs.get(j).getTopicPerms());
                        plainAccessConfig.setWhiteRemoteAddress(plainAccessConfigs.get(j).getWhiteRemoteAddress());
                        configs.add(plainAccessConfig);
                    }
                }
            }
        }
        aclConfig.setPlainAccessConfigs(configs);
        aclConfig.setGlobalWhiteAddrs(whiteAddrs);
        return aclConfig;
    }

    private void watch() {
        try {
            AclFileWatchService aclFileWatchService = new AclFileWatchService(defaultAclDir, defaultAclFile, new AclFileWatchService.Listener() {
                @Override
                public void onFileChanged(String aclFileName) {
                    load(aclFileName);
                }

                @Override
                public void onFileNumChanged(String path) {
                    load();
                }
            });
            aclFileWatchService.start();
            log.info("Succeed to start AclFileWatchService");
            this.isWatchStart = true;
        } catch (Exception e) {
            log.error("Failed to start AclWatcherService", e);
        }

    }

    void checkPerm(PlainAccessResource needCheckedAccess, PlainAccessResource ownedAccess) {
        permissionChecker.check(needCheckedAccess, ownedAccess);
    }

    void clearPermissionInfo() {
        this.aclPlainAccessResourceMap.clear();
        this.accessKeyTable.clear();
        this.globalWhiteRemoteAddressStrategy.clear();
    }

    public void checkPlainAccessConfig(PlainAccessConfig plainAccessConfig) throws AclException {
        if (plainAccessConfig.getAccessKey() == null
            || plainAccessConfig.getSecretKey() == null
            || plainAccessConfig.getAccessKey().length() <= AclConstants.ACCESS_KEY_MIN_LENGTH
            || plainAccessConfig.getSecretKey().length() <= AclConstants.SECRET_KEY_MIN_LENGTH) {
            throw new AclException(String.format(
                "The accessKey=%s and secretKey=%s cannot be null and length should longer than 6",
                plainAccessConfig.getAccessKey(), plainAccessConfig.getSecretKey()));
        }
    }

    public PlainAccessResource buildPlainAccessResource(PlainAccessConfig plainAccessConfig) throws AclException {
        checkPlainAccessConfig(plainAccessConfig);
        return PlainAccessResource.build(plainAccessConfig, remoteAddressStrategyFactory.
            getRemoteAddressStrategy(plainAccessConfig.getWhiteRemoteAddress()));
    }

    public void validate(PlainAccessResource plainAccessResource) {

        // Check the global white remote addr
        for (RemoteAddressStrategy remoteAddressStrategy : globalWhiteRemoteAddressStrategy) {
            if (remoteAddressStrategy.match(plainAccessResource)) {
                return;
            }
        }

        if (plainAccessResource.getAccessKey() == null) {
            throw new AclException("No accessKey is configured");
        }

        if (!accessKeyTable.containsKey(plainAccessResource.getAccessKey())) {
            throw new AclException(String.format("No acl config for %s", plainAccessResource.getAccessKey()));
        }

        // Check the white addr for accessKey
        String aclFileName = accessKeyTable.get(plainAccessResource.getAccessKey());
        PlainAccessResource ownedAccess = aclPlainAccessResourceMap.getOrDefault(aclFileName, new HashMap<>()).get(plainAccessResource.getAccessKey());
        if (ownedAccess == null) {
            throw new AclException(String.format("No PlainAccessResource for accessKey=%s", plainAccessResource.getAccessKey()));
        }
        if (ownedAccess.getRemoteAddressStrategy().match(plainAccessResource)) {
            return;
        }

        // Check the signature
        String signature = AclUtils.calSignature(plainAccessResource.getContent(), ownedAccess.getSecretKey());
        if (!signature.equals(plainAccessResource.getSignature())) {
            throw new AclException(String.format("Check signature failed for accessKey=%s", plainAccessResource.getAccessKey()));
        }

        //Skip the topic RMQ_SYS_TRACE_TOPIC permission check,if the topic RMQ_SYS_TRACE_TOPIC is used for message trace
        Map<String, Byte> resourcePermMap = plainAccessResource.getResourcePermMap();
        if (resourcePermMap != null) {
            Byte permission = resourcePermMap.get(TopicValidator.RMQ_SYS_TRACE_TOPIC);
            if (permission != null && permission == Permission.PUB) {
                return;
            }
        }

        // Check perm of each resource
        checkPerm(plainAccessResource, ownedAccess);
    }

    public boolean isWatchStart() {
        return isWatchStart;
    }
}
./tools/src/main/java/org/apache/rocketmq/tools/command/MQAdminStartup.java
./tools/src/main/java/org/apache/rocketmq/tools/command/acl/UpdateGlobalWhiteAddrSubCommand.java
./tools/src/main/java/org/apache/rocketmq/tools/admin/DefaultMQAdminExtImpl.java
./tools/src/main/java/org/apache/rocketmq/tools/admin/MQAdminExt.java
./tools/src/main/java/org/apache/rocketmq/tools/admin/DefaultMQAdminExt.java
./tools/src/test/java/org/apache/rocketmq/tools/command/acl/UpdateGlobalWhiteAddrSubCommandTest.java
./remoting/src/main/java/org/apache/rocketmq/remoting/protocol/header/UpdateGlobalWhiteAddrsConfigRequestHeader.java
./common/src/main/java/org/apache/rocketmq/common/AclConfig.java
./broker/src/main/java/org/apache/rocketmq/broker/processor/AdminBrokerProcessor.java
./acl/src/main/java/org/apache/rocketmq/acl/plain/PlainAccessData.java
./acl/src/main/java/org/apache/rocketmq/acl/plain/PlainPermissionManager.java
./acl/src/main/java/org/apache/rocketmq/acl/plain/PlainAccessValidator.java
./acl/src/main/java/org/apache/rocketmq/acl/common/AclConstants.java
./acl/src/main/java/org/apache/rocketmq/acl/AccessValidator.java
./acl/src/test/java/org/apache/rocketmq/acl/plain/PlainAccessControlFlowTest.java
./acl/src/test/java/org/apache/rocketmq/acl/plain/PlainAccessValidatorTest.java
./acl/src/test/java/org/apache/rocketmq/acl/plain/PlainPermissionManagerTest.java
./acl/src/test/java/org/apache/rocketmq/acl/common/AclUtilsTest.java
./client/src/main/java/org/apache/rocketmq/client/impl/MQClientAPIImpl.java
56e886bf7 [ISSUE #7592] testCleanBuffer unit test modifies, changed non-direct … (#7593)
1be5ebc73 [ISSUE #7551] Reuse helper methods from Netty to free direct byte buffer (#7550)
27759f355 Fix unstable UtilAllTest#testCalculateFileSizeInPath on Windows (#7419)
5d492c338 [ISSUE #7444] Fix testCalculateFileSizeInPath test can not rerun in same environment (#7445)
c0ba453f3 [ISSUE #7129] Fix resource collisions in acl tests (#7130)
6bc2c8474 [ISSUE #7135] Temporarily ignoring plainAccessValidator test (#7135)
5914ff8db [ISSUE #6968] fix grpc acl bug (#6969)
529976f8f [ISSUE #6777] Support metric in controller (#6778)

~~~

#### 3. bash

~~~
cd /testbed; sed -n 225,480p acl/src/main/java/org/apache/rocketmq/acl/plain/PlainPermissionManager.java; grep -n "parseResourcePerms" -A35 acl/src/main/java/org/apache/rocketmq/acl/common/Permission.java
~~~

**Result 3**

~~~
exit code 0, 0.2s
            }
        }

        this.globalWhiteRemoteAddressStrategy.addAll(globalWhiteRemoteAddressStrategy);
        if (this.globalWhiteRemoteAddressStrategyMap.get(aclFilePath) != null) {
            List<RemoteAddressStrategy> remoteAddressStrategyList = this.globalWhiteRemoteAddressStrategyMap.get(aclFilePath);
            for (int i = 0; i < remoteAddressStrategyList.size(); i++) {
                this.globalWhiteRemoteAddressStrategy.remove(remoteAddressStrategyList.get(i));
            }
            this.globalWhiteRemoteAddressStrategyMap.put(aclFilePath, globalWhiteRemoteAddressStrategy);
        }

        List<PlainAccessConfig> accounts = plainAclConfData.getAccounts();
        if (accounts != null && !accounts.isEmpty()) {
            for (PlainAccessConfig plainAccessConfig : accounts) {
                PlainAccessResource plainAccessResource = buildPlainAccessResource(plainAccessConfig);
                //AccessKey can not be defined in multiple ACL files
                String oldPath = this.accessKeyTable.get(plainAccessResource.getAccessKey());
                if (oldPath == null || aclFilePath.equals(oldPath)) {
                    plainAccessResourceMap.put(plainAccessResource.getAccessKey(), plainAccessResource);
                    this.accessKeyTable.put(plainAccessResource.getAccessKey(), aclFilePath);
                } else {
                    log.warn("The accessKey {} is repeated in multiple ACL files", plainAccessResource.getAccessKey());
                }
            }
        }

        // For loading dataversion part just
        List<PlainAccessData.DataVersion> dataVersions = plainAclConfData.getDataVersion();
        DataVersion dataVersion = new DataVersion();
        if (dataVersions != null && !dataVersions.isEmpty()) {
            DataVersion firstElement = new DataVersion();
            firstElement.setCounter(new AtomicLong(dataVersions.get(0).getCounter()));
            firstElement.setTimestamp(dataVersions.get(0).getTimestamp());
            dataVersion.assignNewOne(firstElement);
        }

        this.aclPlainAccessResourceMap.put(aclFilePath, plainAccessResourceMap);
        this.dataVersionMap.put(aclFilePath, dataVersion);
        if (aclFilePath.equals(defaultAclFile)) {
            this.dataVersion.assignNewOne(dataVersion);
        }
    }

    @Deprecated
    public String getAclConfigDataVersion() {
        return this.dataVersion.toJson();
    }

    public Map<String, DataVersion> getDataVersionMap() {
        return this.dataVersionMap;
    }

    public PlainAccessData updateAclConfigFileVersion(String aclFileName, PlainAccessData updateAclConfigMap) {

        List<PlainAccessData.DataVersion> dataVersions = updateAclConfigMap.getDataVersion();
        DataVersion dataVersion = new DataVersion();
        if (dataVersions != null) {
            if (dataVersions.size() > 0) {
                dataVersion.setTimestamp(dataVersions.get(0).getTimestamp());
                dataVersion.setCounter(new AtomicLong(dataVersions.get(0).getCounter()));
            }
        }
        dataVersion.nextVersion();
        List<PlainAccessData.DataVersion> versionElement = new ArrayList<>();
        PlainAccessData.DataVersion dataVersionNew = new PlainAccessData.DataVersion();
        dataVersionNew.setTimestamp(dataVersion.getTimestamp());
        dataVersionNew.setCounter(dataVersion.getCounter().get());
        versionElement.add(dataVersionNew);
        updateAclConfigMap.setDataVersion(versionElement);

        dataVersionMap.put(aclFileName, dataVersion);

        return updateAclConfigMap;
    }

    public boolean updateAccessConfig(PlainAccessConfig plainAccessConfig) {

        if (plainAccessConfig == null) {
            log.error("Parameter value plainAccessConfig is null,Please check your parameter");
            throw new AclException("Parameter value plainAccessConfig is null, Please check your parameter");
        }
        checkPlainAccessConfig(plainAccessConfig);

        Permission.checkResourcePerms(plainAccessConfig.getTopicPerms());
        Permission.checkResourcePerms(plainAccessConfig.getGroupPerms());

        if (accessKeyTable.containsKey(plainAccessConfig.getAccessKey())) {
            PlainAccessConfig updateAccountMap = null;
            String aclFileName = accessKeyTable.get(plainAccessConfig.getAccessKey());
            PlainAccessData aclAccessConfigMap = AclUtils.getYamlDataObject(aclFileName, PlainAccessData.class);
            List<PlainAccessConfig> accounts = aclAccessConfigMap.getAccounts();
            if (null != accounts) {
                for (PlainAccessConfig account : accounts) {
                    if (account.getAccessKey().equals(plainAccessConfig.getAccessKey())) {
                        // Update acl access config elements
                        accounts.remove(account);
                        updateAccountMap = createAclAccessConfigMap(account, plainAccessConfig);
                        accounts.add(updateAccountMap);
                        aclAccessConfigMap.setAccounts(accounts);
                        break;
                    }
                }
            } else {
                // Maybe deleted in file, add it back
                accounts = new LinkedList<>();
                updateAccountMap = createAclAccessConfigMap(null, plainAccessConfig);
                accounts.add(updateAccountMap);
                aclAccessConfigMap.setAccounts(accounts);
            }
            Map<String, PlainAccessResource> accountMap = aclPlainAccessResourceMap.get(aclFileName);
            if (accountMap == null) {
                accountMap = new HashMap<>(1);
                accountMap.put(plainAccessConfig.getAccessKey(), buildPlainAccessResource(plainAccessConfig));
            } else if (accountMap.size() == 0) {
                accountMap.put(plainAccessConfig.getAccessKey(), buildPlainAccessResource(plainAccessConfig));
            } else {
                for (Map.Entry<String, PlainAccessResource> entry : accountMap.entrySet()) {
                    if (entry.getValue().getAccessKey().equals(plainAccessConfig.getAccessKey())) {
                        PlainAccessResource plainAccessResource = buildPlainAccessResource(plainAccessConfig);
                        accountMap.put(entry.getKey(), plainAccessResource);
                        break;
                    }
                }
            }
            aclPlainAccessResourceMap.put(aclFileName, accountMap);
            return AclUtils.writeDataObject(aclFileName, updateAclConfigFileVersion(aclFileName, aclAccessConfigMap));
        } else {
            String fileName = MixAll.dealFilePath(defaultAclFile);
            //Create acl access config elements on the default acl file
            if (aclPlainAccessResourceMap.get(defaultAclFile) == null || aclPlainAccessResourceMap.get(defaultAclFile).size() == 0) {
                try {
                    File defaultAclFile = new File(fileName);
                    if (!defaultAclFile.exists()) {
                        defaultAclFile.createNewFile();
                    }
                } catch (IOException e) {
                    log.warn("create default acl file has exception when update accessConfig. ", e);
                }
            }
            PlainAccessData aclAccessConfigMap = AclUtils.getYamlDataObject(defaultAclFile, PlainAccessData.class);
            if (aclAccessConfigMap == null) {
                aclAccessConfigMap = new PlainAccessData();
            }
            List<PlainAccessConfig> accounts = aclAccessConfigMap.getAccounts();
            // When no accounts defined
            if (null == accounts) {
                accounts = new ArrayList<>();
            }
            accounts.add(createAclAccessConfigMap(null, plainAccessConfig));
            aclAccessConfigMap.setAccounts(accounts);
            accessKeyTable.put(plainAccessConfig.getAccessKey(), fileName);
            if (aclPlainAccessResourceMap.get(fileName) == null) {
                Map<String, PlainAccessResource> plainAccessResourceMap = new HashMap<>(1);
                plainAccessResourceMap.put(plainAccessConfig.getAccessKey(), buildPlainAccessResource(plainAccessConfig));
                aclPlainAccessResourceMap.put(fileName, plainAccessResourceMap);
            } else {
                Map<String, PlainAccessResource> plainAccessResourceMap = aclPlainAccessResourceMap.get(fileName);
                plainAccessResourceMap.put(plainAccessConfig.getAccessKey(), buildPlainAccessResource(plainAccessConfig));
                aclPlainAccessResourceMap.put(fileName, plainAccessResourceMap);
            }
            return AclUtils.writeDataObject(defaultAclFile, updateAclConfigFileVersion(defaultAclFile, aclAccessConfigMap));
        }
    }

    public PlainAccessConfig createAclAccessConfigMap(PlainAccessConfig existedAccountMap,
        PlainAccessConfig plainAccessConfig) {

        PlainAccessConfig newAccountsMap = null;
        if (existedAccountMap == null) {
            newAccountsMap = new PlainAccessConfig();
        } else {
            newAccountsMap = existedAccountMap;
        }

        if (StringUtils.isEmpty(plainAccessConfig.getAccessKey()) ||
            plainAccessConfig.getAccessKey().length() <= AclConstants.ACCESS_KEY_MIN_LENGTH) {
            throw new AclException(String.format(
                "The accessKey=%s cannot be null and length should longer than 6",
                plainAccessConfig.getAccessKey()));
        }
        newAccountsMap.setAccessKey(plainAccessConfig.getAccessKey());

        if (!StringUtils.isEmpty(plainAccessConfig.getSecretKey())) {
            if (plainAccessConfig.getSecretKey().length() <= AclConstants.SECRET_KEY_MIN_LENGTH) {
                throw new AclException(String.format(
                    "The secretKey=%s value length should longer than 6",
                    plainAccessConfig.getSecretKey()));
            }
            newAccountsMap.setSecretKey(plainAccessConfig.getSecretKey());
        }
        if (plainAccessConfig.getWhiteRemoteAddress() != null) {
            newAccountsMap.setWhiteRemoteAddress(plainAccessConfig.getWhiteRemoteAddress());
        }
        if (!StringUtils.isEmpty(String.valueOf(plainAccessConfig.isAdmin()))) {
            newAccountsMap.setAdmin(plainAccessConfig.isAdmin());
        }
        if (!StringUtils.isEmpty(plainAccessConfig.getDefaultTopicPerm())) {
            newAccountsMap.setDefaultTopicPerm(plainAccessConfig.getDefaultTopicPerm());
        }
        if (!StringUtils.isEmpty(plainAccessConfig.getDefaultGroupPerm())) {
            newAccountsMap.setDefaultGroupPerm(plainAccessConfig.getDefaultGroupPerm());
        }
        if (plainAccessConfig.getTopicPerms() != null) {
            newAccountsMap.setTopicPerms(plainAccessConfig.getTopicPerms());
        }
        if (plainAccessConfig.getGroupPerms() != null) {
            newAccountsMap.setGroupPerms(plainAccessConfig.getGroupPerms());
        }

        return newAccountsMap;
    }

    public boolean deleteAccessConfig(String accessKey) {
        if (StringUtils.isEmpty(accessKey)) {
            log.error("Parameter value accessKey is null or empty String,Please check your parameter");
            return false;
        }

        if (accessKeyTable.containsKey(accessKey)) {
            String aclFileName = accessKeyTable.get(accessKey);
            PlainAccessData aclAccessConfigData = AclUtils.getYamlDataObject(aclFileName,
                PlainAccessData.class);
            if (aclAccessConfigData == null) {
                log.warn("No data found in {} when deleting access config of {}", aclFileName, accessKey);
                return true;
            }
            List<PlainAccessConfig> accounts = aclAccessConfigData.getAccounts();
            Iterator<PlainAccessConfig> itemIterator = accounts.iterator();
            while (itemIterator.hasNext()) {
                if (itemIterator.next().getAccessKey().equals(accessKey)) {
                    // Delete the related acl config element
                    itemIterator.remove();
                    accessKeyTable.remove(accessKey);
                    aclAccessConfigData.setAccounts(accounts);
                    return AclUtils.writeDataObject(aclFileName, updateAclConfigFileVersion(aclFileName, aclAccessConfigData));
                }
            }
        }
        return false;
    }

    public boolean updateGlobalWhiteAddrsConfig(List<String> globalWhiteAddrsList) {
        return this.updateGlobalWhiteAddrsConfig(globalWhiteAddrsList, this.defaultAclFile);
    }

    public boolean updateGlobalWhiteAddrsConfig(List<String> globalWhiteAddrsList, String fileName) {
        if (fileName == null || fileName.equals("")) {
            fileName = this.defaultAclFile;
        }

        if (globalWhiteAddrsList == null) {
            log.error("Parameter value globalWhiteAddrsList is null,Please check your parameter");
            return false;
        }

77:    public static void parseResourcePerms(PlainAccessResource plainAccessResource, Boolean isTopic,
78-        List<String> resources) {
79-        if (resources == null || resources.isEmpty()) {
80-            return;
81-        }
82-        for (String resource : resources) {
83-            String[] items = StringUtils.split(resource, "=");
84-            if (items.length == 2) {
85-                plainAccessResource.addResourceAndPerm(isTopic ? items[0].trim() : PlainAccessResource.getRetryTopic(items[0].trim()), parsePermFromString(items[1].trim()));
86-            } else {
87-                throw new AclException(String.format("Parse resource permission failed for %s:%s", isTopic ? "topic" : "group", resource));
88-            }
89-        }
90-    }
91-
92-    public static void checkResourcePerms(List<String> resources) {
93-        if (resources == null || resources.isEmpty()) {
94-            return;
95-        }
96-
97-        for (String resource : resources) {
98-            String[] items = StringUtils.split(resource, "=");
99-            if (items.length != 2) {
100-                throw new AclException(String.format("Parse Resource format error for %s.\n" +
101-                    "The expected resource format is 'Res=Perm'. For example: topicA=SUB", resource));
102-            }
103-
104-            if (!AclConstants.DENY.equals(items[1].trim()) && Permission.DENY == Permission.parsePermFromString(items[1].trim())) {
105-                throw new AclException(String.format("Parse resource permission error for %s.\n" +
106-                    "The expected permissions are 'SUB' or 'PUB' or 'SUB|PUB' or 'PUB|SUB'.", resource));
107-            }
108-        }
109-    }
110-
111-    public static boolean needAdminPerm(Integer code) {
112-        return ADMIN_CODE.contains(code);

~~~

#### 4. bash

~~~
cd /testbed; sed -n 575,710p broker/src/main/java/org/apache/rocketmq/broker/processor/AdminBrokerProcessor.java; sed -n 405,520p client/src/main/java/org/apache/rocketmq/client/impl/MQClientAPIImpl.java; sed -n 30,140p tools/src/main/java/org/apache/rocketmq/tools/command/acl/UpdateGlobalWhiteAddrSubCommand.java; grep -n "Perms\|split" tools/src/main/java/org/apache/rocketmq/tools/command/acl/*.java
~~~

**Result 4**

~~~
exit code 0, 0.2s
    }

    private void deleteTopicInBroker(String topic) {
        this.brokerController.getTopicConfigManager().deleteTopicConfig(topic);
        this.brokerController.getTopicQueueMappingManager().delete(topic);
        this.brokerController.getConsumerOffsetManager().cleanOffsetByTopic(topic);
        this.brokerController.getPopInflightMessageCounter().clearInFlightMessageNumByTopicName(topic);
        this.brokerController.getMessageStore().deleteTopics(Sets.newHashSet(topic));
    }

    private synchronized RemotingCommand updateAndCreateAccessConfig(ChannelHandlerContext ctx,
        RemotingCommand request) throws RemotingCommandException {
        final RemotingCommand response = RemotingCommand.createResponseCommand(null);

        final CreateAccessConfigRequestHeader requestHeader =
            (CreateAccessConfigRequestHeader) request.decodeCommandCustomHeader(CreateAccessConfigRequestHeader.class);

        PlainAccessConfig accessConfig = new PlainAccessConfig();
        accessConfig.setAccessKey(requestHeader.getAccessKey());
        accessConfig.setSecretKey(requestHeader.getSecretKey());
        accessConfig.setWhiteRemoteAddress(requestHeader.getWhiteRemoteAddress());
        accessConfig.setDefaultTopicPerm(requestHeader.getDefaultTopicPerm());
        accessConfig.setDefaultGroupPerm(requestHeader.getDefaultGroupPerm());
        accessConfig.setTopicPerms(UtilAll.split(requestHeader.getTopicPerms(), ","));
        accessConfig.setGroupPerms(UtilAll.split(requestHeader.getGroupPerms(), ","));
        accessConfig.setAdmin(requestHeader.isAdmin());
        try {

            AccessValidator accessValidator = this.brokerController.getAccessValidatorMap().get(PlainAccessValidator.class);
            if (accessValidator.updateAccessConfig(accessConfig)) {
                response.setCode(ResponseCode.SUCCESS);
                response.setOpaque(request.getOpaque());
                response.markResponseType();
                response.setRemark(null);
                NettyRemotingAbstract.writeResponse(ctx.channel(), request, response);
            } else {
                String errorMsg = "The accessKey[" + requestHeader.getAccessKey() + "] corresponding to accessConfig has been updated failed.";
                LOGGER.warn(errorMsg);
                response.setCode(ResponseCode.UPDATE_AND_CREATE_ACL_CONFIG_FAILED);
                response.setRemark(errorMsg);
                return response;
            }
        } catch (Exception e) {
            LOGGER.error("Failed to generate a proper update accessValidator response", e);
            response.setCode(ResponseCode.UPDATE_AND_CREATE_ACL_CONFIG_FAILED);
            response.setRemark(e.getMessage());
            return response;
        }

        return null;
    }

    private synchronized RemotingCommand deleteAccessConfig(ChannelHandlerContext ctx,
        RemotingCommand request) throws RemotingCommandException {
        final RemotingCommand response = RemotingCommand.createResponseCommand(null);

        final DeleteAccessConfigRequestHeader requestHeader =
            (DeleteAccessConfigRequestHeader) request.decodeCommandCustomHeader(DeleteAccessConfigRequestHeader.class);
        LOGGER.info("DeleteAccessConfig called by {}", RemotingHelper.parseChannelRemoteAddr(ctx.channel()));

        try {
            String accessKey = requestHeader.getAccessKey();
            AccessValidator accessValidator = this.brokerController.getAccessValidatorMap().get(PlainAccessValidator.class);
            if (accessValidator.deleteAccessConfig(accessKey)) {
                response.setCode(ResponseCode.SUCCESS);
                response.setOpaque(request.getOpaque());
                response.markResponseType();
                response.setRemark(null);
                NettyRemotingAbstract.writeResponse(ctx.channel(), request, response);
            } else {
                String errorMsg = "The accessKey[" + requestHeader.getAccessKey() + "] corresponding to accessConfig has been deleted failed.";
                LOGGER.warn(errorMsg);
                response.setCode(ResponseCode.DELETE_ACL_CONFIG_FAILED);
                response.setRemark(errorMsg);
                return response;
            }

        } catch (Exception e) {
            LOGGER.error("Failed to generate a proper delete accessValidator response", e);
            response.setCode(ResponseCode.DELETE_ACL_CONFIG_FAILED);
            response.setRemark(e.getMessage());
            return response;
        }

        return null;
    }

    private synchronized RemotingCommand updateGlobalWhiteAddrsConfig(ChannelHandlerContext ctx,
        RemotingCommand request) throws RemotingCommandException {

        final RemotingCommand response = RemotingCommand.createResponseCommand(null);

        final UpdateGlobalWhiteAddrsConfigRequestHeader requestHeader =
            (UpdateGlobalWhiteAddrsConfigRequestHeader) request.decodeCommandCustomHeader(UpdateGlobalWhiteAddrsConfigRequestHeader.class);

        try {
            AccessValidator accessValidator = this.brokerController.getAccessValidatorMap().get(PlainAccessValidator.class);
            if (accessValidator.updateGlobalWhiteAddrsConfig(UtilAll.split(requestHeader.getGlobalWhiteAddrs(), ","),
                requestHeader.getAclFileFullPath())) {
                response.setCode(ResponseCode.SUCCESS);
                response.setOpaque(request.getOpaque());
                response.markResponseType();
                response.setRemark(null);
                NettyRemotingAbstract.writeResponse(ctx.channel(), request, response);
            } else {
                String errorMsg = "The globalWhiteAddresses[" + requestHeader.getGlobalWhiteAddrs() + "] has been updated failed.";
                LOGGER.warn(errorMsg);
                response.setCode(ResponseCode.UPDATE_GLOBAL_WHITE_ADDRS_CONFIG_FAILED);
                response.setRemark(errorMsg);
                return response;
            }

...[2300 characters omitted]...
Perms(), ","));
        requestHeader.setGroupPerms(UtilAll.join(plainAccessConfig.getGroupPerms(), ","));

        RemotingCommand request = RemotingCommand.createRequestCommand(RequestCode.UPDATE_AND_CREATE_ACL_CONFIG, requestHeader);

        RemotingCommand response = this.remotingClient.invokeSync(MixAll.brokerVIPChannel(this.clientConfig.isVipChannelEnabled(), addr),
            request, timeoutMillis);
        assert response != null;
        switch (response.getCode()) {
            case ResponseCode.SUCCESS: {
                return;
            }
            default:
                break;
        }

        throw new MQClientException(response.getCode(), response.getRemark());
    }

    public void deleteAccessConfig(final String addr, final String accessKey, final long timeoutMillis)
        throws RemotingException, InterruptedException, MQClientException {
        DeleteAccessConfigRequestHeader requestHeader = new DeleteAccessConfigRequestHeader();
        requestHeader.setAccessKey(accessKey);

        RemotingCommand request = RemotingCommand.createRequestCommand(RequestCode.DELETE_ACL_CONFIG, requestHeader);

        RemotingCommand response = this.remotingClient.invokeSync(MixAll.brokerVIPChannel(this.clientConfig.isVipChannelEnabled(), addr),
            request, timeoutMillis);
        assert response != null;
        switch (response.getCode()) {
            case ResponseCode.SUCCESS: {
                return;
            }
            default:
                break;
        }

        throw new MQClientException(response.getCode(), response.getRemark());
    }

    public void updateGlobalWhiteAddrsConfig(final String addr, final String globalWhiteAddrs, String aclFileFullPath,
        final long timeoutMillis)
        throws RemotingException, MQBrokerException, InterruptedException, MQClientException {
        UpdateGlobalWhiteAddrsConfigRequestHeader requestHeader = new UpdateGlobalWhiteAddrsConfigRequestHeader();
        requestHeader.setGlobalWhiteAddrs(globalWhiteAddrs);
        requestHeader.setAclFileFullPath(aclFileFullPath);

        RemotingCommand request = RemotingCommand.createRequestCommand(RequestCode.UPDATE_GLOBAL_WHITE_ADDRS_CONFIG, requestHeader);

        RemotingCommand response = this.remotingClient.invokeSync(MixAll.brokerVIPChannel(this.clientConfig.isVipChannelEnabled(), addr),
            request, timeoutMillis);
        assert response != null;
        switch (response.getCode()) {
            case ResponseCode.SUCCESS: {
                return;
            }
            default:
                break;
        }

        throw new MQClientException(response.getCode(), response.getRemark());
    }

    public ClusterAclVersionInfo getBrokerClusterAclInfo(final String addr,
        final long timeoutMillis) throws RemotingCommandException, InterruptedException, RemotingTimeoutException,
        RemotingSendRequestException, RemotingConnectException, MQBrokerException {
        RemotingCommand request = RemotingCommand.createRequestCommand(RequestCode.GET_BROKER_CLUSTER_ACL_INFO, null);

        RemotingCommand response = this.remotingClient.invokeSync(MixAll.brokerVIPChannel(this.clientConfig.isVipChannelEnabled(), addr), request, timeoutMillis);
        assert response != null;
        switch (response.getCode()) {
            case ResponseCode.SUCCESS: {
                GetBrokerAclConfigResponseHeader responseHeader =
                    (GetBrokerAclConfigResponseHeader) response.decodeCommandCustomHeader(GetBrokerAclConfigResponseHeader.class);

                ClusterAclVersionInfo clusterAclVersionInfo = new ClusterAclVersionInfo();
                clusterAclVersionInfo.setClusterName(responseHeader.getClusterName());
                clusterAclVersionInfo.setBrokerName(responseHeader.getBrokerName());
                clusterAclVersionInfo.setBrokerAddr(responseHeader.getBrokerAddr());
                clusterAclVersionInfo.setAclConfigDataVersion(DataVersion.fromJson(responseHeader.getVersion(), DataVersion.class));
                HashMap<String, Object> dataVersionMap = JSON.parseObject(responseHeader.getAllAclFileVersion(), HashMap.class);
                Map<String, DataVersion> allAclConfigDataVersion = new HashMap<>(dataVersionMap.size(), 1);
                for (Map.Entry<String, Object> entry : dataVersionMap.entrySet()) {
                    allAclConfigDataVersion.put(entry.getKey(), DataVersion.fromJson(JSON.toJSONString(entry.getValue()), DataVersion.class));
                }
                clusterAclVersionInfo.setAllAclConfigDataVersion(allAclConfigDataVersion);
                return clusterAclVersionInfo;
            }
            default:
                break;
        }

        throw new MQBrokerException(response.getCode(), response.getRemark(), addr);

    }


public class UpdateGlobalWhiteAddrSubCommand implements SubCommand {

    @Override
    public String commandName() {
        return "updateGlobalWhiteAddr";
    }

    @Override
    public String commandDesc() {
        return "Update global white address for acl Config File in broker.";
    }

    @Override
    public Options buildCommandlineOptions(Options options) {

        OptionGroup optionGroup = new OptionGroup();

        Option opt = new Option("b", "brokerAddr", true, "update global white address to which broker");
        optionGroup.addOption(opt);

        opt = new Option("c", "clusterName", true, "update global white address to which cluster");
        optionGroup.addOption(opt);

        optionGroup.setRequired(true);
        options.addOptionGroup(optionGroup);

        opt = new Option("g", "globalWhiteRemoteAddresses", true, "set globalWhiteRemoteAddress list,eg: 10.10.103.*,192.168.0.*");
        opt.setRequired(true);
        options.addOption(opt);

        opt = new Option("p", "aclFileFullPath", true, "update global white address of specified acl file,eg: /xxx/plain_test.yml");
        opt.setRequired(false);
        options.addOption(opt);

        return options;
    }

    @Override
    public void execute(CommandLine commandLine, Options options,
        RPCHook rpcHook) throws SubCommandException {

        DefaultMQAdminExt defaultMQAdminExt = new DefaultMQAdminExt(rpcHook);
        defaultMQAdminExt.setInstanceName(Long.toString(System.currentTimeMillis()));

        try {
            // GlobalWhiteRemoteAddresses list value
            String globalWhiteRemoteAddresses = commandLine.getOptionValue('g').trim();

            String aclFileFullPath;
            if (commandLine.hasOption('p')) {
                aclFileFullPath = commandLine.getOptionValue('p').trim();
            } else {
                aclFileFullPath = null;
            }


            if (commandLine.hasOption('b')) {
                String addr = commandLine.getOptionValue('b').trim();

                defaultMQAdminExt.start();
                defaultMQAdminExt.updateGlobalWhiteAddrConfig(addr, globalWhiteRemoteAddresses, aclFileFullPath);

                System.out.printf("update global white remote addresses to %s success.%n", addr);
                return;

            } else if (commandLine.hasOption('c')) {
                String clusterName = commandLine.getOptionValue('c').trim();

                defaultMQAdminExt.start();
                Set<String> brokerAddrSet =
                    CommandUtil.fetchMasterAndSlaveAddrByClusterName(defaultMQAdminExt, clusterName);
                for (String addr : brokerAddrSet) {
                    defaultMQAdminExt.updateGlobalWhiteAddrConfig(addr, globalWhiteRemoteAddresses, aclFileFullPath);
                    System.out.printf("update global white remote addresses to %s success.%n", addr);
                }
                return;
            }

            ServerUtil.printCommandLineHelp("mqadmin " + this.commandName(), options);
        } catch (Exception e) {
            throw new SubCommandException(this.getClass().getSimpleName() + " command failed", e);
        } finally {
            defaultMQAdminExt.shutdown();
        }
    }
}
tools/src/main/java/org/apache/rocketmq/tools/command/acl/UpdateAccessConfigSubCommand.java:79:        opt = new Option("t", "topicPerms", true, "set topicPerms list,eg: topicA=DENY,topicD=SUB");
tools/src/main/java/org/apache/rocketmq/tools/command/acl/UpdateAccessConfigSubCommand.java:83:        opt = new Option("g", "groupPerms", true, "set groupPerms list,eg: groupD=DENY,groupD=SUB");
tools/src/main/java/org/apache/rocketmq/tools/command/acl/UpdateAccessConfigSubCommand.java:129:            // TopicPerms list value
tools/src/main/java/org/apache/rocketmq/tools/command/acl/UpdateAccessConfigSubCommand.java:131:                String[] topicPerms = commandLine.getOptionValue('t').trim().split(",");
tools/src/main/java/org/apache/rocketmq/tools/command/acl/UpdateAccessConfigSubCommand.java:133:                if (topicPerms != null) {
tools/src/main/java/org/apache/rocketmq/tools/command/acl/UpdateAccessConfigSubCommand.java:134:                    for (String topicPerm : topicPerms) {
tools/src/main/java/org/apache/rocketmq/tools/command/acl/UpdateAccessConfigSubCommand.java:138:                accessConfig.setTopicPerms(topicPermList);
tools/src/main/java/org/apache/rocketmq/tools/command/acl/UpdateAccessConfigSubCommand.java:141:            // GroupPerms list value
tools/src/main/java/org/apache/rocketmq/tools/command/acl/UpdateAccessConfigSubCommand.java:143:                String[] groupPerms = commandLine.getOptionValue('g').trim().split(",");
tools/src/main/java/org/apache/rocketmq/tools/command/acl/UpdateAccessConfigSubCommand.java:145:                if (groupPerms != null) {
tools/src/main/java/org/apache/rocketmq/tools/command/acl/UpdateAccessConfigSubCommand.java:146:                    for (String groupPerm : groupPerms) {
tools/src/main/java/org/apache/rocketmq/tools/command/acl/UpdateAccessConfigSubCommand.java:150:                accessConfig.setGroupPerms(groupPermList);

~~~

#### 5. bash

~~~
cd /testbed; cat remoting/src/main/java/org/apache/rocketmq/remoting/protocol/header/UpdateGlobalWhiteAddrsConfigRequestHeader.java remoting/src/main/java/org/apache/rocketmq/remoting/protocol/header/CreateAccessConfigRequestHeader.java | grep -n "CF\|private"; grep -n "updateGlobalWhite\|updateAccessConfig\|updateAcl" -B3 -A25 acl/src/test/java/org/apache/rocketmq/acl/plain/PlainAccessValidatorTest.java | sed -n 1,200p; grep -n "Acl\|AccessConfig\|White" broker/src/test/java/org/apache/rocketmq/broker/processor/AdminBrokerProcessorTest.java; sed -n 17,45p common/src/test/java/org/apache/rocketmq/common/UtilAllTest.java; git diff pom.xml
~~~

**Result 5**

~~~
exit code 0, 0.2s
20:import org.apache.rocketmq.remoting.annotation.CFNotNull;
25:    @CFNotNull
26:    private String globalWhiteAddrs;
27:    @CFNotNull
28:    private String aclFileFullPath;
72:import org.apache.rocketmq.remoting.annotation.CFNotNull;
77:    @CFNotNull
78:    private String accessKey;
80:    private String secretKey;
82:    private String whiteRemoteAddress;
84:    private boolean admin;
86:    private String defaultTopicPerm;
88:    private String defaultGroupPerm;
91:    private String topicPerms;
94:    private String groupPerms;
502-        plainAccessConfig.setGroupPerms(groupPerms);
503-
504-        PlainAccessValidator plainAccessValidator = new PlainAccessValidator();
505:        plainAccessValidator.updateAccessConfig(plainAccessConfig);
506-        Thread.sleep(10000);
507-
508-        Map<String, Object> verifyMap = new HashMap<>();
509-        AclConfig aclConfig = plainAccessValidator.getAllAclConfig();
510-        List<PlainAccessConfig> plainAccessConfigs = aclConfig.getPlainAccessConfigs();
511-        for (PlainAccessConfig plainAccessConfig1 : plainAccessConfigs) {
512-            if (plainAccessConfig1.getAccessKey().equals(plainAccessConfig.getAccessKey())) {
513-                verifyMap.put(AclConstants.CONFIG_SECRET_KEY, plainAccessConfig1.getSecretKey());
514-                verifyMap.put(AclConstants.CONFIG_DEFAULT_TOPIC_PERM, plainAccessConfig1.getDefaultTopicPerm());
515-                verifyMap.put(AclConstants.CONFIG_DEFAULT_GROUP_PERM, plainAccessConfig1.getDefaultGroupPerm());
516-                verifyMap.put(AclConstants.CONFIG_ADMIN_ROLE, plainAccessConfig1.isAdmin());
517-                verifyMap.put(AclConstants.CONFIG_WHITE_ADDR, plainAccessConfig1.getWhiteRemoteAddress());
518-                verifyMap.put(AclConstants.CONFIG_TOPIC_PERMS, plainAccessConfig1.getTopicPerms());
519-                verifyMap.put(AclConstants.CONFIG_GROUP_PERMS, plainAccessConfig1.getGroupPerms());
520-            }
521-        }
522-
523-        Assert.assertEquals(verifyMap.get(AclConstants.CONFIG_SECRET_KEY), "1234567890");
524-        Assert.assertEquals(verifyMap.get(AclConstants.CONFIG_DEFAULT_TOPIC_PERM), "SUB");
525-        Assert.assertEquals(verifyMap.get(AclConstants.CONFIG_DEFAULT_GROUP_PERM), "PUB");
526-        Assert.assertEquals(verifyMap.get(AclConstants.CONFIG_ADMIN_ROLE), false);
527-        Assert.assertEquals(verifyMap.get(AclConstants.CONFIG_WHITE_ADDR), "192.168.0.*");
528-        Assert.assertEquals(((List) verifyMap.get(AclConstants.CONFIG_TOPIC_PERMS)).size(), 2);
529-        Assert.assertEquals(((List) verifyMap.get(AclConstants.CONFIG_GROUP_PERMS)).size(), 2);
530-
--
587-        plainAccessConfig.setGroupPerms(groupPerms);
588-
589-        PlainAccessValidator plainAccessValidator = new PlainAccessValidator();
590:        plainAccessValidator.updateAccessConfig(plainAccessConfig);
591-
592-        Thread.sleep(10000);
593-
594-        PlainAccessConfig plainAccessConfig1 = new PlainAccessConfig();
595-        plainAccessConfig1.setAccessKey("rocketmq3");
596-        plainAccessConfig1.setSecretKey("1234567891");
597-        plainAccessConfig1.setWhiteRemoteAddress("192.168.0.*");
598-        plainAccessConfig1.setDefaultGroupPerm("PUB");
599-        plainAccessConfig1.setDefaultTopicPerm("SUB");
600-        List<String> topicPerms1 = new ArrayList<>();
601-        topicPerms1.add("topicC=PUB|SUB");
602-        topicPerms1.add("topicB=PUB");
603-        plainAccessConfig1.setTopicPerms(topicPerms1);
604-        List<String> groupPerms1 = new ArrayList<>();
605-        groupPerms1.add("groupB=PUB|SUB");
606-        groupPerms1.add("groupC=DENY");
607-        plainAccessConfig1.setGroupPerms(groupPerms1);
608-
609:        plainAccessValidator.updateAccessConfig(plainAccessConfig1);
610-
611-        Thread.sleep(10000);
612-
613-        Map<String, Object> verifyMap = new HashMap<>();
614-        AclConfig aclConfig = plainAccessValidator.getAllAclConfig();
615-        List<PlainAccessConfig> plainAccessConfigs = aclConfig.getPlainAccessConfigs();
616-        for (PlainAccessConfig plainAccessConfig2 : plainAccessConfigs) {
617-            if (plainAccessConfig2.getAccessKey().equals(plainAccessConfig1.getAccessKey())) {
618-                verifyMap.put(AclConstants.CONFIG_SECRET_KEY, plainAccessConfig2.getSecretKey());
619-                verifyMap.put(AclConstants.CONFIG_DEFAULT_TOPIC_PERM, plainAccessConfig2.getDefaultTopicPerm());
620-                verifyMap.put(AclConstants.CONFIG_DEFAULT_GROUP_PERM, plainAccessConfig2.getDefaultGroupPerm());
621-                verifyMap.put(AclConstants.CONFIG_ADMIN_ROLE, plainAccessConfig2.isAdmin());
622-                verifyMap.put(AclConstants.CONFIG_WHITE_ADDR, plainAccessConfig2.getWhiteRemoteAddress());
623-                verifyMap.put(AclConstants.CONFIG_TOPIC_PERMS, plainAccessConfig2.getTopicPerms());
624-                verifyMap.put(AclConstants.CONFIG_GROUP_PERMS, plainAccessConfig2.getGroupPerms());
625-            }
626-        }
627-
628-        Assert.assertEquals(verifyMap.get(AclConstants.CONFIG_SECRET_KEY), "1234567891");
629-        Assert.assertEquals(verifyMap.get(AclConstants.CONFIG_DEFAULT_TOPIC_PERM), "SUB");
630-        Assert.assertEquals(verifyMap.get(AclConstants.CONFIG_DEFAULT_GROUP_PERM), "PUB");
631-        Assert.assertEquals(verifyMap.get(AclConstants.CONFIG_ADMIN_ROLE), false);
632-        Assert.assertEquals(verifyMap.get(AclConstants.CONFIG_WHITE_ADDR), "192.168.0.*");
633-        Assert.assertEquals(((List) verifyMap.get(AclConstants.CONFIG_TOPIC_PERMS)).size(), 2);
634-        Assert.assertEquals(((List) verifyMap.get(AclConstants.CONFIG_GROUP_PERMS)).size(), 2);
--
667-        plainAccessConfig.setGroupPerms(groupPerms);
668-
669-        PlainAccessValidator plainAccessValidator = new PlainAccessValidator();
670:        plainAccessValidator.updateAccessConfig(plainAccessConfig);
671-
672-        String accessKey = "rocketmq3";
673-        plainAccessValidator.deleteAccessConfig(accessKey);
674-        Thread.sleep(10000);
675-
676-        Map<String, Object> verifyMap = new HashMap<>();
677-        AclConfig aclConfig = plainAccessValidator.getAllAclConfig();
678-        List<PlainAccessConfig> plainAccessConfigs = aclConfig.getPlainAccessConfigs();
679-        for (PlainAccessConfig plainAccessConfig1 : plainAccessConfigs) {
680-            if (plainAccessConfig1.getAccessKey().equals(accessKey)) {
681-                verifyMap.put(AclConstants.CONFIG_SECRET_KEY, plainAccessConfig1.getSecretKey());
682-                verifyMap.put(AclConstants.CONFIG_DEFAULT_TOPIC_PERM, plainAccessConfig1.getDefaultTopicPerm());
683-                verifyMap.put(AclConstants.CONFIG_DEFAULT_GROUP_PERM, plainAccessConfig1.getDefaultGroupPerm());
684-                verifyMap.put(AclConstants.CONFIG_ADMIN_ROLE, plainAccessConfig1.isAdmin());
685-                verifyMap.put(AclConstants.CONFIG_WHITE_ADDR, plainAccessConfig1.getWhiteRemoteAddress());
686-                verifyMap.put(AclConstants.CONFIG_TOPIC_PERMS, plainAccessConfig1.getTopicPerms());
687-                verifyMap.put(AclConstants.CONFIG_GROUP_PERMS, plainAccessConfig1.getGroupPerms());
688-            }
689-        }
690-
691-        Assert.assertEquals(verifyMap.size(), 0);
692-
693-        AclUtils.writeDataObject(targetFileName, backUpAclConfigMap);
694-    }
695-
696-    @Test
697:    public void updateGlobalWhiteRemoteAddressesTest() throws InterruptedException {
698-        String backupFileName = System.getProperty("rocketmq.home.dir")
699-                + File.separator + "conf/plain_acl_bak.yml".replace("/", File.separator);
700-        String targetFileName = System.getProperty("rocketmq.home.dir")
701-                + File.separator + "conf/plain_acl.yml".replace("/", File.separator);
702-        PlainAccessData backUpAclConfigMap = AclUtils.getYamlDataObject(backupFileName, PlainAccessData.class);
703-        AclUtils.writeDataObject(targetFileName, backUpAclConfigMap);
704-
705-        List<String> globalWhiteAddrsList = new ArrayList<>();
706-        globalWhiteAddrsList.add("192.168.1.*");
707-
708-        PlainAccessValidator plainAccessValidator = new PlainAccessValidator();
709:        Assert.assertEquals(plainAccessValidator.updateGlobalWhiteAddrsConfig(globalWhiteAddrsList, null), true);
710-
711-        String aclFileName = System.getProperty("rocketmq.home.dir")
712-            + File.separator + "conf/plain_acl.yml".replace("/", File.separator);
713-        PlainAccessData readableMap = AclUtils.getYamlDataObject(aclFileName, PlainAccessData.class);
714-        List<PlainAccessData.DataVersion> dataVersions = readableMap.getDataVersion();
715-        Assert.assertEquals(1L, dataVersions.get(0).getCounter());
716-        AclUtils.writeDataObject(targetFileName, backUpAclConfigMap);
717-    }
718-
719-    @Test
720-    public void addYamlConfigTest() throws IOException, InterruptedException {
721-        String fileName = System.getProperty("rocketmq.home.dir")
722-            + File.separator + "conf/acl/plain_acl_test.yml".replace("/", File.separator);
723-        File transport = new File(fileName);
724-        transport.delete();
725-        transport.createNewFile();
726-        FileWriter writer = new FileWriter(transport);
727-        writer.write("accounts:\r\n");
728-        writer.write("- accessKey: watchrocketmqx\r\n");
729-        writer.write("  secretKey: 12345678\r\n");
730-        writer.write("  whiteRemoteAddress: 127.0.0.1\r\n");
731-        writer.write("  admin: true\r\n");
732-        writer.flush();
733-        writer.close();
734-
--
787-        plainAccessConfig.setWhiteRemoteAddress("127.0.0.1");
788-        plainAccessConfig.setAdmin(false);
789-
790:        plainAccessValidator.updateAccessConfig(plainAccessConfig);
791-
792-        Thread.sleep(1000);
793-
794-        AclConfig aclConfig = plainAccessValidator.getAllAclConfig();
795-        List<PlainAccessConfig> plainAccessConfigs = aclConfig.getPlainAccessConfigs();
796-        Map<String, Object> verifyMap = new HashMap<>();
797-        for (PlainAccessConfig plainAccessConfig1 : plainAccessConfigs) {
798-            if (plainAccessConfig1.getAccessKey().equals("watchrocketmqy")) {
799-                verifyMap.put(AclConstants.CONFIG_SECRET_KEY, plainAccessConfig1.getSecretKey());
800-                verifyMap.put(AclConstants.CONFIG_WHITE_ADDR, plainAccessConfig1.getWhiteRemoteAddress());
801-                verifyMap.put(AclConstants.CONFIG_ADMIN_ROLE, plainAccessConfig1.isAdmin());
802-            }
803-        }
804-
805-        Assert.assertEquals(verifyMap.get(AclConstants.CONFIG_SECRET_KEY), "1234567890");
806-        Assert.assertEquals(verifyMap.get(AclConstants.CONFIG_WHITE_ADDR), "127.0.0.1");
807-        Assert.assertEquals(verifyMap.get(AclConstants.CONFIG_ADMIN_ROLE), false);
808-
809-        Map<String, DataVersion> dataVersionMap = plainAccessValidator.getAllAclConfigVersion();
810-        DataVersion dataVersion = dataVersionMap.get(fileName);
811-        Assert.assertEquals(1, dataVersion.getCounter().get());
812-
813-        transport.delete();
814-
815-    }
--
828-        // secret key is null
829-
830-        PlainAccessValidator plainAccessValidator = new PlainAccessValidator();
831:        plainAccessValidator.updateAccessConfig(plainAccessConfig);
832-
833-        AclUtils.writeDataObject(targetFileName, backUpAclConfigMap);
834-    }
835-
836-    @Test
837-    public void addAccessDefaultAclYamlConfigTest() throws InterruptedException {
838-        PlainAccessValidator plainAccessValidator = new PlainAccessValidator();
839-        String backupFileName = System.getProperty("rocketmq.home.dir")
840-                + File.separator + "conf/plain_acl_bak.yml".replace("/", File.separator);
841-        String targetFileName = System.getProperty("rocketmq.home.dir")
842-                + File.separator + "conf/plain_acl.yml".replace("/", File.separator);
843-        PlainAccessData backUpAclConfigMap = AclUtils.getYamlDataObject(backupFileName, PlainAccessData.class);
844-        AclUtils.writeDataObject(targetFileName, backUpAclConfigMap);
845-
846-        PlainAccessConfig plainAccessConfig = new PlainAccessConfig();
847-        plainAccessConfig.setAccessKey("watchrocketmqh");
848-        plainAccessConfig.setSecretKey("1234567890");
849-        plainAccessConfig.setWhiteRemoteAddress("127.0.0.1");

package org.apache.rocketmq.common;

import java.io.File;
import java.io.FileOutputStream;
import java.net.InetAddress;
import java.net.UnknownHostException;
import java.nio.ByteBuffer;
import java.util.Arrays;
import java.util.Collections;
import java.util.List;
import java.util.Properties;

import org.junit.Rule;
import org.junit.Test;
import org.junit.rules.TemporaryFolder;

import static org.assertj.core.api.Assertions.assertThat;
import static org.assertj.core.api.Assertions.within;
import static org.junit.Assert.assertEquals;
import static org.junit.Assert.assertTrue;

public class UtilAllTest {
    @Rule
    public TemporaryFolder tempDir = new TemporaryFolder();

    @Test
    public void testCurrentStackTrace() {
        String currentStackTrace = UtilAll.currentStackTrace();
diff --git a/pom.xml b/pom.xml
index 49c92d2fa..d73c13d83 100644
--- a/pom.xml
+++ b/pom.xml
@@ -390,7 +390,7 @@
                     <forkCount>1</forkCount>
                     <reuseForks>true</reuseForks>
                     <excludes>
-                        <exclude>**/IT*.java</exclude>
+<exclude>**/IT*.java</exclude><exclude>%regex[.*MixCommitlogTest.*]</exclude>
                     </excludes>
                 </configuration>
             </plugin>

~~~

#### 6. bash

~~~
cd /testbed; grep -n "writeDataObject" -A25 acl/src/main/java/org/apache/rocketmq/acl/common/AclUtils.java; grep -n "readStr\|writeStr\|mapDeserialize" -A22 remoting/src/main/java/org/apache/rocketmq/remoting/protocol/RocketMQSerializable.java; sed -n 40,130p acl/src/test/java/org/apache/rocketmq/acl/plain/PlainAccessValidatorTest.java; sed -n 640,667p acl/src/test/java/org/apache/rocketmq/acl/plain/PlainAccessValidatorTest.java; tail -90 acl/src/test/java/org/apache/rocketmq/acl/plain/PlainAccessValidatorTest.java
~~~

**Result 6**

~~~
exit code 0, 0.2s
252:    public static boolean writeDataObject(String path, Object dataMap) {
253-        Yaml yaml = new Yaml();
254-        try (PrintWriter pw = new PrintWriter(path, "UTF-8")) {
255-            String dumpAsMap = yaml.dumpAsMap(dataMap);
256-            pw.print(dumpAsMap);
257-            pw.flush();
258-        } catch (Exception e) {
259-            throw new AclException(e.getMessage(), e);
260-        }
261-        return true;
262-    }
263-
264-    public static RPCHook getAclRPCHook(String fileName) {
265-        JSONObject yamlDataObject;
266-        try {
267-            yamlDataObject = AclUtils.getYamlDataObject(fileName,
268-                JSONObject.class);
269-        } catch (Exception e) {
270-            log.error("Convert yaml file to data object error, ", e);
271-            return null;
272-        }
273-        return buildRpcHook(yamlDataObject);
274-    }
275-
276-    public static RPCHook getAclRPCHook(InputStream inputStream) {
277-        JSONObject yamlDataObject = null;
32:    public static void writeStr(ByteBuf buf, boolean useShortLength, String str) {
33-        int lenIndex = buf.writerIndex();
34-        if (useShortLength) {
35-            buf.writeShort(0);
36-        } else {
37-            buf.writeInt(0);
38-        }
39-        int len = buf.writeCharSequence(str, StandardCharsets.UTF_8);
40-        if (useShortLength) {
41-            buf.setShort(lenIndex, len);
42-        } else {
43-            buf.setInt(lenIndex, len);
44-        }
45-    }
46-
47:    private static String readStr(ByteBuf buf, boolean useShortLength, int limit) throws RemotingCommandException {
48-        int len = useShortLength ? buf.readShort() : buf.readInt();
49-        if (len == 0) {
50-            return null;
51-        }
52-        if (len > limit) {
53-            throw new RemotingCommandException("string length exceed limit:" + limit);
54-        }
55-        CharSequence cs = buf.readCharSequence(len, StandardCharsets.UTF_8);
56-        return cs == null ? null : cs.toString();
57-    }
58-
59-    public static int rocketMQProtocolEncode(RemotingCommand cmd, ByteBuf out) {
60-        int beginIndex = out.writerIndex();
61-        // int code(~32767)
62-        out.writeShort(cmd.getCode());
63-        // LanguageCode language
64-        out.writeByte(cmd.getLanguage().getCode());
65-        // int version(~32767)
66-        out.writeShort(cmd.getVersion());
67-        // int opaque
68-        out.writeInt(cmd.getOpaque());
69-        // int flag
--
74:            writeStr(out, false, remark);
75-        } else {
76-            out.writeInt(0);
77-        }
78-
79-        int mapLenIndex = out.writerIndex();
80-        out.writeInt(0);
81-        if (cmd.readCustomHeader() instanceof FastCodesHeader) {
82-            ((FastCodesHeader) cmd.readCustomHeader()).encode(out);
83-        }
84-        HashMap<String, String> map = cmd.getExtFields();
85-        if (map != null && !map.isEmpty()) {
86-            map.forEach((k, v) -> {
87-                if (k != null && v != null) {
88:                    writeStr(out, true, k);
89:                    writeStr(out, false, v);
90-                }
91-            });
92-        }
93-        out.setInt(mapLenIndex, out.writerIndex() - mapLenIndex - 4);
94-        return out.writerIndex() - beginIndex;
95-    }
96-
97-    public static byte[] rocketMQProtocolEncode(RemotingCommand cmd) {
98-        // String remark
99-        byte[] remarkBytes = null;
100-        int remarkLen = 0;
101-        if (cmd.getRemark() != null && cmd.getRemark().length() > 0) {
102-            remarkBytes = cmd.getRemark().getBytes(CHARSET_UTF8);
103-            remarkLen = remarkBytes.length;
104-        }
105-
106-        // HashMap<String, String> extFields
107-        byte[] extFieldsBytes = null;
108-        int extLen = 0;
109-        if (cmd.getExtFields() != null && !cmd.getExtFields().isEmpty()) {
110-            extFieldsBytes = mapSerialize(cmd.getExtFields());
111-            extLen = extFieldsBytes.length;
--
219:        cmd.setRemark(readStr(headerBuffer, false, headerLen));
220-
221-        // HashMap<String, String> extFields
222-        int extFieldsLength = headerBuffer.readInt();
223-        if (extFieldsLength > 0) {
224-            if (extFieldsLength > headerLen) {
225-                throw new RemotingCommandException("RocketMQ protocol decoding failed, extFields length: " + extFieldsLength + ", but header length: " + headerLen);
226-            }
227:            cmd.setExtFields(mapDeserialize(headerBuffer, extFieldsLength));
228-        }
229-        return cmd;
230-    }
231-
232:    public static HashMap<String, String> mapDeserialize(ByteBuf byteBuffer, int len) throws RemotingCommandException {
233-
234-        HashMap<String, String> map = new HashMap<>(128);
235-        int endIndex = byteBuffer.readerIndex() + len;
236-
237-        while (byteBuffer.readerIndex() < endIndex) {
238:            String k = readStr(byteBuffer, true, len);
239:            String v = readStr(byteBuffer, false, len);
240-            map.put(k, v);
241-        }
242-        return map;
243-    }
244-}
import org.apache.rocketmq.remoting.exception.RemotingCommandException;
import org.apache.rocketmq.remoting.protocol.DataVersion;
import org.apache.rocketmq.remoting.protocol.RemotingCommand;
import org.apache.rocketmq.remoting.protocol.RequestCode;
import org.apache.rocketmq.remoting.protocol.header.ConsumerSendMsgBackRequestHeader;
import org.apache.rocketmq.remoting.protocol.header.GetConsumerListByGroupRequestHeader;
import org.apache.rocketmq.remoting.protocol.header.PullMessageRequestHeader;
import org.apache.rocketmq.remoting.protocol.header.QueryMessageRequestHeader;
import org.apache.rocketmq.remoting.protocol.header.SendMessageRequestHeader;
import org.apache.rocketmq.remoting.protocol.header.SendMessageRequestHeaderV2;
import org.apache.rocketmq.remoting.protocol.header.UnregisterClientRequestHeader;
import org.apache.rocketmq.remoting.protocol.header.UpdateConsumerOffsetRequestHeader;
import org.apache.rocketmq.remoting.protocol.heartbeat.ConsumerData;
import org.apache.rocketmq.remoting.protocol.heartbeat.HeartbeatData;
import org.apache.rocketmq.remoting.protocol.heartbeat.ProducerData;
import org.apache.rocketmq.remoting.protocol.heartbeat.SubscriptionData;
import org.junit.After;
import org.junit.Assert;
import org.junit.Before;
import org.junit.Test;

public class PlainAccessValidatorTest {

    private PlainAccessValidator plainAccessValidator;
    private AclClientRPCHook aclClient;
    private SessionCredentials sessionCredentials;

    private File confHome;

    @Before
    public void init() throws IOException {
        String folder = "conf";
        confHome = AclTestHelper.copyResources(folder, true);
        System.setProperty("rocketmq.home.dir", confHome.getAbsolutePath());
        plainAccessValidator = new PlainAccessValidator();
        sessionCredentials = new SessionCredentials();
        sessionCredentials.setAccessKey("RocketMQ");
        sessionCredentials.setSecretKey("12345678");
        sessionCredentials.setSecurityToken("87654321");
        aclClient = new AclClientRPCHook(sessionCredentials);
    }

    @After
    public void cleanUp() {
        AclTestHelper.recursiveDelete(confHome);
    }

    @Test
    public void contentTest() {
        SendMessageRequestHeader messageRequestHeader = new SendMessageRequestHeader();
        messageRequestHeader.setTopic("topicA");
        RemotingCommand remotingCommand = RemotingCommand.createRequestCommand(RequestCode.SEND_MESSAGE, messageRequestHeader);
        aclClient.doBeforeRequest("", remotingCommand);

        ByteBuffer buf = remotingCommand.encodeHeader();
        buf.getInt();
        buf = ByteBuffer.allocate(buf.limit() - buf.position()).put(buf);
        buf.position(0);
        try {
            PlainAccessResource accessResource = (PlainAccessResource) plainAccessValidator.parse(RemotingCommand.decode(buf), "127.0.0.1");
            String signature = AclUtils.calSignature(accessResource.getContent(), sessionCredentials.getSecretKey());

            Assert.assertEquals(accessResource.getSignature(), signature);
        } catch (RemotingCommandException e) {
            e.printStackTrace();

            Assert.fail("Should not throw IOException");
        }

    }

    @Test
    public void validateTest() {
        SendMessageRequestHeader messageRequestHeader = new SendMessageRequestHeader();
        messageRequestHeader.setTopic("topicB");
        RemotingCommand remotingCommand = RemotingCommand.createRequestCommand(RequestCode.SEND_MESSAGE, messageRequestHeader);
        aclClient.doBeforeRequest("", remotingCommand);

        ByteBuffer buf = remotingCommand.encodeHeader();
        buf.getInt();
        buf = ByteBuffer.allocate(buf.limit() - buf.position()).put(buf);
        buf.position(0);
        try {
            PlainAccessResource accessResource = (PlainAccessResource) plainAccessValidator.parse(RemotingCommand.decode(buf), "123.4.5.6");
            plainAccessValidator.validate(accessResource);
        } catch (RemotingCommandException e) {
            e.printStackTrace();

            Assert.fail("Should not throw IOException");
        }

        Assert.assertEquals(2L, dataVersions.get(0).getCounter());

        AclUtils.writeDataObject(targetFileName, backUpAclConfigMap);
    }

    @Test
    public void deleteAccessAclYamlConfigTest() throws InterruptedException {
        String backupFileName = System.getProperty("rocketmq.home.dir")
                + File.separator + "conf/plain_acl_bak.yml".replace("/", File.separator);
        String targetFileName = System.getProperty("rocketmq.home.dir")
                + File.separator + "conf/plain_acl.yml".replace("/", File.separator);
        PlainAccessData backUpAclConfigMap = AclUtils.getYamlDataObject(backupFileName, PlainAccessData.class);
        AclUtils.writeDataObject(targetFileName, backUpAclConfigMap);

        PlainAccessConfig plainAccessConfig = new PlainAccessConfig();
        plainAccessConfig.setAccessKey("rocketmq3");
        plainAccessConfig.setSecretKey("1234567890");
        plainAccessConfig.setWhiteRemoteAddress("192.168.0.*");
        plainAccessConfig.setDefaultGroupPerm("PUB");
        plainAccessConfig.setDefaultTopicPerm("SUB");
        List<String> topicPerms = new ArrayList<>();
        topicPerms.add("topicC=PUB|SUB");
        topicPerms.add("topicB=PUB");
        plainAccessConfig.setTopicPerms(topicPerms);
        List<String> groupPerms = new ArrayList<>();
        groupPerms.add("groupB=PUB|SUB");
        groupPerms.add("groupC=DENY");
        plainAccessConfig.setGroupPerms(groupPerms);
        String secretKey = "123456789111";
        plainAccessConfig.setAccessKey(accessKey);
        plainAccessConfig.setSecretKey(secretKey);
        plainAccessConfig.setAdmin(true);
        // update
        plainAccessValidator.updateAccessConfig(plainAccessConfig);
        // call load
        Class clazz = PlainAccessValidator.class;
        Field f = clazz.getDeclaredField("aclPlugEngine");
        f.setAccessible(true);
        PlainPermissionManager aclPlugEngine = (PlainPermissionManager) f.get(plainAccessValidator);
        aclPlugEngine.load(targetFileName);

        // call validate
        PullMessageRequestHeader pullMessageRequestHeader = new PullMessageRequestHeader();
        pullMessageRequestHeader.setTopic("topicC");
        pullMessageRequestHeader.setConsumerGroup("consumerGroupA");
        RemotingCommand remotingCommand = RemotingCommand.createRequestCommand(RequestCode.PULL_MESSAGE, pullMessageRequestHeader);

        AclClientRPCHook aclClient = new AclClientRPCHook(new SessionCredentials(accessKey, secretKey));
        aclClient.doBeforeRequest("", remotingCommand);
        ByteBuffer buf = remotingCommand.encodeHeader();
        buf.getInt();
        buf = ByteBuffer.allocate(buf.limit() - buf.position()).put(buf);
        buf.position(0);
        try {
            PlainAccessResource accessResource = (PlainAccessResource) plainAccessValidator.parse(RemotingCommand.decode(buf), "1.1.1.1:9876");
            plainAccessValidator.validate(accessResource);
        } catch (RemotingCommandException e) {
            e.printStackTrace();
            Assert.fail("Should not throw IOException");
        } finally {
            System.setProperty("rocketmq.acl.plain.file", "conf/plain_acl.yml".replace("/", File.separator));
        }
    }

    /**
     * Fixme: this test case is not thread safe. The design itself is buggy.
     * @throws IOException
     */
    @Test
    public void testUpdateSpecifiedAclFileGlobalWhiteAddrsConfig() throws IOException {
        String folder = "update_global_white_addr";
        File home = AclTestHelper.copyResources(folder);
        System.setProperty("rocketmq.home.dir", home.getAbsolutePath());
        System.setProperty("rocketmq.acl.plain.file", "/conf/plain_acl.yml".replace("/", File.separator));

        String targetFileName = Joiner.on(File.separator).join(new String[]{home.getAbsolutePath(), "conf", "plain_acl.yml"});
        PlainAccessData backUpAclConfigMap = AclUtils.getYamlDataObject(targetFileName, PlainAccessData.class);

        String targetFileName1 = Joiner.on(File.separator).join(new String[]{home.getAbsolutePath(), "conf", "acl", "plain_acl.yml"});
        PlainAccessData backUpAclConfigMap1 = AclUtils.getYamlDataObject(targetFileName1, PlainAccessData.class);

        String targetFileName2 = Joiner.on(File.separator).join(new String[]{home.getAbsolutePath(), "conf", "acl", "empty.yml"});
        PlainAccessData backUpAclConfigMap2 = AclUtils.getYamlDataObject(targetFileName2, PlainAccessData.class);

        PlainAccessValidator plainAccessValidator = new PlainAccessValidator();
        List<String> globalWhiteAddrsList1 = new ArrayList<>();
        globalWhiteAddrsList1.add("10.10.154.1");
        List<String> globalWhiteAddrsList2 = new ArrayList<>();
        globalWhiteAddrsList2.add("10.10.154.2");
        List<String> globalWhiteAddrsList3 = new ArrayList<>();
        globalWhiteAddrsList3.add("10.10.154.3");

        //Test parameter p is null
        plainAccessValidator.updateGlobalWhiteAddrsConfig(globalWhiteAddrsList1, null);
        String defaultAclFile = targetFileName;
        PlainAccessData defaultAclFileMap = AclUtils.getYamlDataObject(defaultAclFile, PlainAccessData.class);
        List<String> defaultAclFileGlobalWhiteAddrList = defaultAclFileMap.getGlobalWhiteRemoteAddresses();
        Assert.assertTrue(defaultAclFileGlobalWhiteAddrList.contains("10.10.154.1"));
        //Test parameter p is not null
        plainAccessValidator.updateGlobalWhiteAddrsConfig(globalWhiteAddrsList2, targetFileName1);
        PlainAccessData aclFileMap1 =  AclUtils.getYamlDataObject(targetFileName1, PlainAccessData.class);
        List<String> aclFileGlobalWhiteAddrList1 = aclFileMap1.getGlobalWhiteRemoteAddresses();
        Assert.assertTrue(aclFileGlobalWhiteAddrList1.contains("10.10.154.2"));
        //Test parameter p is not null, but the file does not have globalWhiteRemoteAddresses
        plainAccessValidator.updateGlobalWhiteAddrsConfig(globalWhiteAddrsList3, targetFileName2);
        PlainAccessData aclFileMap2 =  AclUtils.getYamlDataObject(targetFileName2, PlainAccessData.class);
        List<String> aclFileGlobalWhiteAddrList2 = aclFileMap2.getGlobalWhiteRemoteAddresses();
        Assert.assertTrue(aclFileGlobalWhiteAddrList2.contains("10.10.154.3"));

        AclUtils.writeDataObject(targetFileName, backUpAclConfigMap);
        AclUtils.writeDataObject(targetFileName1, backUpAclConfigMap1);
        AclUtils.writeDataObject(targetFileName2, backUpAclConfigMap2);

        AclTestHelper.recursiveDelete(home);
    }


}

~~~

#### 7. bash

~~~
cd /testbed; sed -n 105,260p broker/src/test/java/org/apache/rocketmq/broker/processor/AdminBrokerProcessorTest.java; sed -n 17,104p broker/src/test/java/org/apache/rocketmq/broker/processor/AdminBrokerProcessorTest.java | grep import; tail -40 broker/src/test/java/org/apache/rocketmq/broker/processor/AdminBrokerProcessorTest.java; grep -n "AccessValidatorMap" -r broker/src
~~~

**Result 7**

~~~
exit code 0, 0.2s

    @Mock
    private ChannelHandlerContext handlerContext;

    @Mock
    private Channel channel;

    @Spy
    private BrokerController
        brokerController = new BrokerController(new BrokerConfig(), new NettyServerConfig(), new NettyClientConfig(),
            new MessageStoreConfig());

    @Mock
    private MessageStore messageStore;

    @Mock
    private SendMessageProcessor sendMessageProcessor;

    @Mock
    private ConcurrentMap<TopicQueueId, LongAdder> inFlyWritingCounterMap;

    private Set<String> systemTopicSet;
    private String topic;

    @Mock
    private SocketAddress socketAddress;
    @Mock
    private BrokerStats brokerStats;
    @Mock
    private TopicConfigManager topicConfigManager;
    @Mock
    private ConsumerManager consumerManager;
    @Mock
    private ConsumerOffsetManager consumerOffsetManager;
    @Mock
    private DefaultMessageStore defaultMessageStore;
    @Mock
    private ScheduleMessageService scheduleMessageService;

    @Before
    public void init() throws Exception {
        brokerController.setMessageStore(messageStore);

        //doReturn(sendMessageProcessor).when(brokerController).getSendMessageProcessor();

        adminBrokerProcessor = new AdminBrokerProcessor(brokerController);

        systemTopicSet = Sets.newHashSet(
            TopicValidator.RMQ_SYS_SELF_TEST_TOPIC,
            TopicValidator.RMQ_SYS_BENCHMARK_TOPIC,
            TopicValidator.RMQ_SYS_SCHEDULE_TOPIC,
            TopicValidator.RMQ_SYS_OFFSET_MOVED_EVENT,
            TopicValidator.AUTO_CREATE_TOPIC_KEY_TOPIC,
            this.brokerController.getBrokerConfig().getBrokerClusterName(),
            this.brokerController.getBrokerConfig().getBrokerClusterName() + "_" + MixAll.REPLY_TOPIC_POSTFIX);
        if (this.brokerController.getBrokerConfig().isTraceTopicEnable()) {
            systemTopicSet.add(this.brokerController.getBrokerConfig().getMsgTraceTopicName());
        }
        when(handlerContext.channel()).thenReturn(channel);
        when(channel.remoteAddress()).thenReturn(new InetSocketAddress("127.0.0.1", 12345));

        topic = "FooBar" + System.nanoTime();

        brokerController.getTopicConfigManager().getTopicConfigTable().put(topic, new TopicConfig(topic));
        brokerController.getMessageStoreConfig().setTimerWheelEnable(false);
    }

    @After
    public void destroy() {
        if (notToBeExecuted()) {
            return;
        }
        if (brokerController.getSubscriptionGroupManager() != null) {
            brokerController.getSubscriptionGroupManager().stop();
        }
        if (brokerController.getTopicConfigManager() != null) {
            brokerController.getTopicConfigManager().stop();
        }
        if (brokerController.getConsumerOffsetManager() != null) {
            brokerController.getConsumerOffsetManager().stop();
        }
    }

    private void initRocksdbTopicManager() {
        if (notToBeExecuted()) {
            return;
        }
        RocksDBTopicConfigManager rocksDBTopicConfigManager = new RocksDBTopicConfigManager(brokerController);
        brokerController.setTopicConfigManager(rocksDBTopicConfigManager);
        rocksDBTopicConfigManager.load();
    }

    private void initRocksdbSubscriptionManager() {
        if (notToBeExecuted()) {
            return;
        }
        RocksDBSubscriptionGroupManager rocksDBSubscriptionGroupManager = new RocksDBSubscriptionGroupManager(brokerController);
        brokerController.setSubscriptionGroupManager(rocksDBSubscriptionGroupManager);
        rocksDBSubscriptionGroupManager.load();
    }

    @Test
    public void testProcessRequest_success() throws RemotingCommandException, UnknownHostException {
        RemotingCommand request = createUpdateBrokerConfigCommand();
        RemotingCommand response = adminBrokerProcessor.processRequest(handlerContext, request);
        assertThat(response.getCode()).isEqualTo(ResponseCode.SUCCESS);
    }

    @Test
    public void testProcessRequest_fail() throws RemotingCommandException, UnknownHostException {
        RemotingCommand request = createResumeCheckHalfMessageCommand();
        when(messageStore.selectOneMessageByOffset(any(Long.class))).thenReturn(createSelectMappedBufferResult());
        RemotingCommand response = adminBrokerProcessor.processRequest(handlerContext, request);
        assertThat(response.getCode()).isEqualTo(ResponseCode.SYSTEM_ERROR);
    }

    @Test
    public void testUpdateAndCreateTopicInRocksdb() throws Exception {
        if (notToBeExecuted()) {
            return;
        }
        initRocksdbTopicManager();
        testUpdateAndCreateTopic();
    }

    @Test
    public void testUpdateAndCreateTopic() throws Exception {
        //test system topic
        for (String topic : systemTopicSet) {
            RemotingCommand request = buildCreateTopicRequest(topic);
            RemotingCommand response = adminBrokerProcessor.processRequest(handlerContext, request);
            assertThat(response.getCode()).isEqualTo(ResponseCode.SYSTEM_ERROR);
            assertThat(response.getRemark()).isEqualTo("The topic[" + topic + "] is conflict with system topic.");
        }

        //test validate error topic
        String topic = "";
        RemotingCommand request = buildCreateTopicRequest(topic);
        RemotingCommand response = adminBrokerProcessor.processRequest(handlerContext, request);
        assertThat(response.getCode()).isEqualTo(ResponseCode.SYSTEM_ERROR);

        topic = "TEST_CREATE_TOPIC";
        request = buildCreateTopicRequest(topic);
        response = adminBrokerProcessor.processRequest(handlerContext, request);
        assertThat(response.getCode()).isEqualTo(ResponseCode.SUCCESS);
    }

    @Test
    public void testDeleteTopicInRocksdb() throws Exception {
        if (notToBeExecuted()) {
            return;
        }
        initRocksdbTopicManager();
        testDeleteTopic();
    }

import com.alibaba.fastjson.JSON;
import com.google.common.collect.Sets;
import io.netty.channel.Channel;
import io.netty.channel.ChannelHandlerContext;
import java.net.InetSocketAddress;
import java.net.SocketAddress;
import java.net.UnknownHostException;
import java.nio.ByteBuffer;
import java.nio.charset.StandardCharsets;
import java.util.HashMap;
import java.util.Map;
import java.util.Properties;
import java.util.Set;
import java.util.concurrent.ConcurrentHashMap;
import java.util.concurrent.ConcurrentMap;
import java.util.concurrent.atomic.LongAdder;
import org.apache.rocketmq.broker.BrokerController;
import org.apache.rocketmq.broker.client.ConsumerGroupInfo;
import org.apache.rocketmq.broker.client.ConsumerManager;
import org.apache.rocketmq.broker.offset.ConsumerOffsetManager;
import org.apache.rocketmq.broker.schedule.ScheduleMessageService;
import org.apache.rocketmq.broker.subscription.RocksDBSubscriptionGroupManager;
import org.apache.rocketmq.broker.topic.RocksDBTopicConfigManager;
import org.apache.rocketmq.broker.topic.TopicConfigManager;
import org.apache.rocketmq.common.BoundaryType;
import org.apache.rocketmq.common.BrokerConfig;
import org.apache.rocketmq.common.KeyBuilder;
import org.apache.rocketmq.common.MixAll;
import org.apache.rocketmq.common.TopicConfig;
import org.apache.rocketmq.common.TopicFilterType;
import org.apache.rocketmq.common.TopicQueueId;
import org.apache.rocketmq.common.constant.PermName;
import org.apache.rocketmq.common.consumer.ConsumeFromWhere;
import org.apache.rocketmq.common.message.MessageAccessor;
import org.apache.rocketmq.common.message.MessageConst;
import org.apache.rocketmq.common.message.MessageExt;
import org.apache.rocketmq.common.topic.TopicValidator;
import org.apache.rocketmq.remoting.exception.RemotingCommandException;
import org.apache.rocketmq.remoting.netty.NettyClientConfig;
import org.apache.rocketmq.remoting.netty.NettyServerConfig;
import org.apache.rocketmq.remoting.protocol.RemotingCommand;
import org.apache.rocketmq.remoting.protocol.RequestCode;
import org.apache.rocketmq.remoting.protocol.ResponseCode;
import org.apache.rocketmq.remoting.protocol.body.LockBatchRequestBody;
import org.apache.rocketmq.remoting.protocol.body.UnlockBatchRequestBody;
import org.apache.rocketmq.remoting.protocol.header.CreateTopicRequestHeader;
import org.apache.rocketmq.remoting.protocol.header.DeleteTopicRequestHeader;
import org.apache.rocketmq.remoting.protocol.header.GetAllTopicConfigResponseHeader;
import org.apache.rocketmq.remoting.protocol.header.GetEarliestMsgStoretimeRequestHeader;
import org.apache.rocketmq.remoting.protocol.header.GetMaxOffsetRequestHeader;
import org.apache.rocketmq.remoting.protocol.header.GetMinOffsetRequestHeader;
import org.apache.rocketmq.remoting.protocol.header.GetTopicConfigRequestHeader;
import org.apache.rocketmq.remoting.protocol.header.ResumeCheckHalfMessageRequestHeader;
import org.apache.rocketmq.remoting.protocol.header.SearchOffsetRequestHeader;
import org.apache.rocketmq.remoting.protocol.heartbeat.ConsumeType;
import org.apache.rocketmq.remoting.protocol.heartbeat.MessageModel;
import org.apache.rocketmq.remoting.protocol.subscription.SubscriptionGroupConfig;
import org.apache.rocketmq.store.DefaultMessageStore;
import org.apache.rocketmq.store.MessageStore;
import org.apache.rocketmq.store.SelectMappedBufferResult;
import org.apache.rocketmq.store.config.MessageStoreConfig;
import org.apache.rocketmq.store.logfile.DefaultMappedFile;
import org.apache.rocketmq.store.stats.BrokerStats;
import org.junit.After;
import org.junit.Before;
import org.junit.Test;
import org.junit.runner.RunWith;
import org.mockito.Mock;
import org.mockito.Spy;
import org.mockito.junit.MockitoJUnitRunner;
import static org.assertj.core.api.Assertions.assertThat;
import static org.mockito.ArgumentMatchers.any;
import static org.mockito.ArgumentMatchers.anyInt;
import static org.mockito.ArgumentMatchers.anyLong;
import static org.mockito.ArgumentMatchers.anySet;
import static org.mockito.ArgumentMatchers.anyString;
import static org.mockito.Mockito.mock;
import static org.mockito.Mockito.times;
import static org.mockito.Mockito.verify;
import static org.mockito.Mockito.when;
    private MessageExt createDefaultMessageExt() {
        MessageExt messageExt = new MessageExt();
        messageExt.setMsgId("12345678");
        messageExt.setQueueId(0);
        messageExt.setCommitLogOffset(123456789L);
        messageExt.setQueueOffset(1234);
        MessageAccessor.putProperty(messageExt, MessageConst.PROPERTY_REAL_QUEUE_ID, "0");
        MessageAccessor.putProperty(messageExt, MessageConst.PROPERTY_REAL_TOPIC, "testTopic");
        MessageAccessor.putProperty(messageExt, MessageConst.PROPERTY_TRANSACTION_CHECK_TIMES, "15");
        return messageExt;
    }

    private SelectMappedBufferResult createSelectMappedBufferResult() {
        SelectMappedBufferResult result = new SelectMappedBufferResult(0, ByteBuffer.allocate(1024), 0, new DefaultMappedFile());
        return result;
    }

    private ResumeCheckHalfMessageRequestHeader createResumeCheckHalfMessageRequestHeader() {
        ResumeCheckHalfMessageRequestHeader header = new ResumeCheckHalfMessageRequestHeader();
        header.setMsgId("C0A803CA00002A9F0000000000031367");
        return header;
    }

    private RemotingCommand createResumeCheckHalfMessageCommand() {
        ResumeCheckHalfMessageRequestHeader header = createResumeCheckHalfMessageRequestHeader();
        RemotingCommand request = RemotingCommand.createRequestCommand(RequestCode.RESUME_CHECK_HALF_MESSAGE, header);
        request.makeCustomHeaderToNet();
        return request;
    }

    private RemotingCommand createUpdateBrokerConfigCommand() {
        RemotingCommand request = RemotingCommand.createRequestCommand(RequestCode.UPDATE_BROKER_CONFIG, null);
        request.makeCustomHeaderToNet();
        return request;
    }

    private boolean notToBeExecuted() {
        return MixAll.isMac();
    }
}
broker/src/main/java/org/apache/rocketmq/broker/processor/AdminBrokerProcessor.java:603:            AccessValidator accessValidator = this.brokerController.getAccessValidatorMap().get(PlainAccessValidator.class);
broker/src/main/java/org/apache/rocketmq/broker/processor/AdminBrokerProcessor.java:637:            AccessValidator accessValidator = this.brokerController.getAccessValidatorMap().get(PlainAccessValidator.class);
broker/src/main/java/org/apache/rocketmq/broker/processor/AdminBrokerProcessor.java:671:            AccessValidator accessValidator = this.brokerController.getAccessValidatorMap().get(PlainAccessValidator.class);
broker/src/main/java/org/apache/rocketmq/broker/processor/AdminBrokerProcessor.java:703:            AccessValidator accessValidator = this.brokerController.getAccessValidatorMap().get(PlainAccessValidator.class);
broker/src/main/java/org/apache/rocketmq/broker/BrokerController.java:2282:    public Map<Class, AccessValidator> getAccessValidatorMap() {

~~~

**Solver note**

~~~
Every caller goes through UtilAll.split, which returns [""] for an empty string, so I'm adding tests for the utility, the ACL file persistence, and the broker request handlers next.


~~~

#### 8. edit

~~~
{
 "path": "common/src/test/java/org/apache/rocketmq/common/UtilAllTest.java",
 "old": "        assertEquals(\"\", UtilAll.join(objects, comma));\n    }\n",
 "new": "        assertEquals(\"\", UtilAll.join(objects, comma));\n    }\n\n    @Test\n    public void testSplit() {\n        List<String> list = Arrays.asList(\"groupA=DENY\", \"groupB=PUB|SUB\", \"groupC=SUB\");\n        String comma = \",\";\n        assertEquals(list, UtilAll.split(\"groupA=DENY,groupB=PUB|SUB,groupC=SUB\", comma));\n        assertEquals(Collections.singletonList(\"groupA=DENY\"), UtilAll.split(\"groupA=DENY\", comma));\n        assertEquals(null, UtilAll.split(null, comma));\n        assertEquals(Collections.emptyList(), UtilAll.split(\"\", comma));\n        // split is the inverse of join\n        assertEquals(list, UtilAll.split(UtilAll.join(list, comma), comma));\n        assertEquals(Collections.emptyList(), UtilAll.split(UtilAll.join(Collections.emptyList(), comma), comma));\n    }\n"
}
~~~

**Result 8**

~~~
Edited common/src/test/java/org/apache/rocketmq/common/UtilAllTest.java (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 9. edit

~~~
{
 "path": "acl/src/test/java/org/apache/rocketmq/acl/plain/PlainAccessValidatorTest.java",
 "old": "    @Test\n    public void addYamlConfigTest() ",
 "new": "    @Test\n    public void deleteLastResourcePermsTest() throws IOException {\n        String targetFileName = System.getProperty(\"rocketmq.home.dir\")\n            + File.separator + \"conf/plain_acl.yml\".replace(\"/\", File.separator);\n        PlainAccessValidator plainAccessValidator = new PlainAccessValidator();\n\n        PlainAccessConfig plainAccessConfig = new PlainAccessConfig();\n        plainAccessConfig.setAccessKey(\"rocketmq3\");\n        plainAccessConfig.setSecretKey(\"1234567890\");\n        plainAccessConfig.setTopicPerms(UtilAll.split(\"topicA=SUB\", \",\"));\n        plainAccessConfig.setGroupPerms(UtilAll.split(\"groupA=SUB\", \",\"));\n        Assert.assertTrue(plainAccessValidator.updateAccessConfig(plainAccessConfig));\n\n        // The admin client sends an empty string when no perms are left\n        plainAccessConfig.setTopicPerms(UtilAll.split(\"\", \",\"));\n        plainAccessConfig.setGroupPerms(UtilAll.split(\"\", \",\"));\n        Assert.assertTrue(plainAccessValidator.updateAccessConfig(plainAccessConfig));\n\n        PlainAccessData data = AclUtils.getYamlDataObject(targetFileName, PlainAccessData.class);\n        PlainAccessConfig saved = data.getAccounts().stream()\n            .filter(account -> \"rocketmq3\".equals(account.getAccessKey())).findFirst().get();\n        Assert.assertEquals(Collections.emptyList(), saved.getTopicPerms());\n        Assert.assertEquals(Collections.emptyList(), saved.getGroupPerms());\n\n        // Both lists are written out plainly, not as a yaml anchor and its alias\n        String content = new String(Files.readAllBytes(Paths.get(targetFileName)), StandardCharsets.UTF_8);\n        Assert.assertTrue(content, content.contains(\"topicPerms: []\"));\n        Assert.assertTrue(content, content.contains(\"groupPerms: []\"));\n    }\n\n    @Test\n    public void deleteLastGlobalWhiteRemoteAddressTest() {\n        String targetFileName = System.getProperty(\"rocketmq.home.dir\")\n            + File.separator + \"conf/plain_acl.yml\".replace(\"/\", File.separator);\n        PlainAccessValidator plainAccessValidator = new PlainAccessValidator();\n\n        Assert.assertTrue(plainAccessValidator.updateGlobalWhiteAddrsConfig(UtilAll.split(\"192.168.1.*\", \",\"), null));\n        Assert.assertTrue(plainAccessValidator.updateGlobalWhiteAddrsConfig(UtilAll.split(\"\", \",\"), null));\n\n        PlainAccessData data = AclUtils.getYamlDataObject(targetFileName, PlainAccessData.class);\n        Assert.assertEquals(Collections.emptyList(), data.getGlobalWhiteRemoteAddresses());\n    }\n\n    @Test\n    public void addYamlConfigTest() "
}
~~~

**Result 9**

~~~
Edited acl/src/test/java/org/apache/rocketmq/acl/plain/PlainAccessValidatorTest.java (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 10. edit

~~~
{
 "path": "broker/src/test/java/org/apache/rocketmq/broker/processor/AdminBrokerProcessorTest.java",
 "old": "    @Test\n    public void testDeleteTopicInRocksdb() ",
 "new": "    @Test\n    public void testUpdateAccessConfigWithEmptyPerms() throws Exception {\n        AccessValidator accessValidator = mock(AccessValidator.class);\n        when(accessValidator.updateAccessConfig(any())).thenReturn(true);\n        brokerController.getAccessValidatorMap().put(PlainAccessValidator.class, accessValidator);\n\n        CreateAccessConfigRequestHeader header = new CreateAccessConfigRequestHeader();\n        header.setAccessKey(\"rocketmq3\");\n        header.setSecretKey(\"1234567890\");\n        header.setTopicPerms(\"\");\n        header.setGroupPerms(\"\");\n        RemotingCommand request = RemotingCommand.createRequestCommand(RequestCode.UPDATE_AND_CREATE_ACL_CONFIG, header);\n        request.makeCustomHeaderToNet();\n        assertThat(adminBrokerProcessor.processRequest(handlerContext, request)).isNull();\n\n        ArgumentCaptor<PlainAccessConfig> captor = ArgumentCaptor.forClass(PlainAccessConfig.class);\n        verify(accessValidator).updateAccessConfig(captor.capture());\n        assertThat(captor.getValue().getTopicPerms()).isNotNull().isEmpty();\n        assertThat(captor.getValue().getGroupPerms()).isNotNull().isEmpty();\n    }\n\n    @Test\n    public void testUpdateGlobalWhiteAddrsConfigWithEmptyAddrs() throws Exception {\n        AccessValidator accessValidator = mock(AccessValidator.class);\n        when(accessValidator.updateGlobalWhiteAddrsConfig(any(), any())).thenReturn(true);\n        brokerController.getAccessValidatorMap().put(PlainAccessValidator.class, accessValidator);\n\n        UpdateGlobalWhiteAddrsConfigRequestHeader header = new UpdateGlobalWhiteAddrsConfigRequestHeader();\n        header.setGlobalWhiteAddrs(\"\");\n        header.setAclFileFullPath(\"\");\n        RemotingCommand request = RemotingCommand.createRequestCommand(RequestCode.UPDATE_GLOBAL_WHITE_ADDRS_CONFIG, header);\n        request.makeCustomHeaderToNet();\n        assertThat(adminBrokerProcessor.processRequest(handlerContext, request)).isNull();\n\n        verify(accessValidator).updateGlobalWhiteAddrsConfig(Collections.emptyList(), \"\");\n    }\n\n    @Test\n    public void testDeleteTopicInRocksdb() "
}
~~~

**Result 10**

~~~
Edited broker/src/test/java/org/apache/rocketmq/broker/processor/AdminBrokerProcessorTest.java (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 11. edit

~~~
{
 "path": "broker/src/test/java/org/apache/rocketmq/broker/processor/AdminBrokerProcessorTest.java",
 "old": "import java.util.HashMap;\n",
 "new": "import java.util.Collections;\nimport java.util.HashMap;\n"
}
~~~

**Result 11**

~~~
Edited broker/src/test/java/org/apache/rocketmq/broker/processor/AdminBrokerProcessorTest.java (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 12. edit

~~~
{
 "path": "broker/src/test/java/org/apache/rocketmq/broker/processor/AdminBrokerProcessorTest.java",
 "old": "import org.apache.rocketmq.broker.BrokerController;\n",
 "new": "import org.apache.rocketmq.acl.AccessValidator;\nimport org.apache.rocketmq.acl.plain.PlainAccessValidator;\nimport org.apache.rocketmq.broker.BrokerController;\n"
}
~~~

**Result 12**

~~~
Edited broker/src/test/java/org/apache/rocketmq/broker/processor/AdminBrokerProcessorTest.java (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 13. edit

~~~
{
 "path": "broker/src/test/java/org/apache/rocketmq/broker/processor/AdminBrokerProcessorTest.java",
 "old": "import org.apache.rocketmq.common.TopicConfig;\n",
 "new": "import org.apache.rocketmq.common.PlainAccessConfig;\nimport org.apache.rocketmq.common.TopicConfig;\n"
}
~~~

**Result 13**

~~~
Edited broker/src/test/java/org/apache/rocketmq/broker/processor/AdminBrokerProcessorTest.java (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 14. edit

~~~
{
 "path": "broker/src/test/java/org/apache/rocketmq/broker/processor/AdminBrokerProcessorTest.java",
 "old": "import org.apache.rocketmq.remoting.protocol.header.CreateTopicRequestHeader;\n",
 "new": "import org.apache.rocketmq.remoting.protocol.header.CreateAccessConfigRequestHeader;\nimport org.apache.rocketmq.remoting.protocol.header.CreateTopicRequestHeader;\n"
}
~~~

**Result 14**

~~~
Edited broker/src/test/java/org/apache/rocketmq/broker/processor/AdminBrokerProcessorTest.java (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 15. edit

~~~
{
 "path": "broker/src/test/java/org/apache/rocketmq/broker/processor/AdminBrokerProcessorTest.java",
 "old": "import org.apache.rocketmq.remoting.protocol.header.SearchOffsetRequestHeader;\n",
 "new": "import org.apache.rocketmq.remoting.protocol.header.SearchOffsetRequestHeader;\nimport org.apache.rocketmq.remoting.protocol.header.UpdateGlobalWhiteAddrsConfigRequestHeader;\n"
}
~~~

**Result 15**

~~~
Edited broker/src/test/java/org/apache/rocketmq/broker/processor/AdminBrokerProcessorTest.java (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 16. edit

~~~
{
 "path": "broker/src/test/java/org/apache/rocketmq/broker/processor/AdminBrokerProcessorTest.java",
 "old": "import org.mockito.Mock;\n",
 "new": "import org.mockito.ArgumentCaptor;\nimport org.mockito.Mock;\n"
}
~~~

**Result 16**

~~~
Edited broker/src/test/java/org/apache/rocketmq/broker/processor/AdminBrokerProcessorTest.java (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 17. bash

~~~
cd /testbed; sed -n 17,40p acl/src/test/java/org/apache/rocketmq/acl/plain/PlainAccessValidatorTest.java; sed -n 2278,2290p broker/src/main/java/org/apache/rocketmq/broker/BrokerController.java; grep -n "^import java.util" common/src/main/java/org/apache/rocketmq/common/UtilAll.java
~~~

**Result 17**

~~~
exit code 0, 0.1s
package org.apache.rocketmq.acl.plain;

import com.google.common.base.Joiner;
import java.io.File;
import java.io.FileWriter;
import java.io.IOException;
import java.lang.reflect.Field;
import java.nio.ByteBuffer;
import java.util.ArrayList;
import java.util.Collections;
import java.util.HashMap;
import java.util.HashSet;
import java.util.List;
import java.util.Map;
import java.util.Set;
import org.apache.rocketmq.acl.common.AclClientRPCHook;
import org.apache.rocketmq.acl.common.AclConstants;
import org.apache.rocketmq.acl.common.AclException;
import org.apache.rocketmq.acl.common.AclUtils;
import org.apache.rocketmq.acl.common.SessionCredentials;
import org.apache.rocketmq.common.AclConfig;
import org.apache.rocketmq.common.MixAll;
import org.apache.rocketmq.common.PlainAccessConfig;
import org.apache.rocketmq.remoting.exception.RemotingCommandException;
        return endTransactionThreadPoolQueue;

    }

    public Map<Class, AccessValidator> getAccessValidatorMap() {
        return accessValidatorMap;
    }

    public ExecutorService getSendMessageExecutor() {
        return sendMessageExecutor;
    }

    public SendMessageProcessor getSendMessageProcessor() {
34:import java.util.Arrays;
35:import java.util.Calendar;
36:import java.util.Date;
37:import java.util.Enumeration;
38:import java.util.Iterator;
39:import java.util.List;
40:import java.util.Map;
41:import java.util.concurrent.TimeUnit;
42:import java.util.function.Supplier;
43:import java.util.zip.CRC32;
44:import java.util.zip.DeflaterOutputStream;
45:import java.util.zip.InflaterInputStream;

~~~

#### 18. edit

~~~
{
 "path": "acl/src/test/java/org/apache/rocketmq/acl/plain/PlainAccessValidatorTest.java",
 "old": "import java.nio.ByteBuffer;\n",
 "new": "import java.nio.ByteBuffer;\nimport java.nio.charset.StandardCharsets;\nimport java.nio.file.Files;\nimport java.nio.file.Paths;\n"
}
~~~

**Result 18**

~~~
Edited acl/src/test/java/org/apache/rocketmq/acl/plain/PlainAccessValidatorTest.java (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 19. edit

~~~
{
 "path": "acl/src/test/java/org/apache/rocketmq/acl/plain/PlainAccessValidatorTest.java",
 "old": "import org.apache.rocketmq.common.PlainAccessConfig;\n",
 "new": "import org.apache.rocketmq.common.PlainAccessConfig;\nimport org.apache.rocketmq.common.UtilAll;\n"
}
~~~

**Result 19**

~~~
Edited acl/src/test/java/org/apache/rocketmq/acl/plain/PlainAccessValidatorTest.java (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 20. bash

~~~
{
 "command": "cd /testbed; mvn -o -q -pl common,acl,broker -am -DfailIfNoTests=false -Dmaven.test.failure.ignore=true -Dtest='UtilAllTest,PlainAccessValidatorTest#deleteLast*,AdminBrokerProcessorTest#testUpdate*' test 2>&1 | grep -v \"^\\s*at \" | tail -80",
 "timeout_s": 1500
}
~~~

**Result 20**

~~~
exit code 0, 126.9s

Please refer to /testbed/acl/target/surefire-reports for the individual test results.
     [java] JVM args ignored when same JVM is used.

-------------------------------------------------------
 T E S T S
-------------------------------------------------------
Running org.apache.rocketmq.broker.processor.AdminBrokerProcessorTest
12:25:35,952 |-INFO in org.apache.rocketmq.logging.ch.qos.logback.classic.LoggerContext[default] - This is logback-classic version 1.3.5-rocketmq
12:25:35,969 |-INFO in org.apache.rocketmq.logging.ch.qos.logback.classic.LoggerContext[default] - Found resource [rmq.logback-test.xml] at [file:/testbed/broker/target/test-classes/rmq.logback-test.xml]
12:25:36,274 |-INFO in org.apache.rocketmq.logging.ch.qos.logback.core.model.processor.AppenderModelHandler - Processing appender named [CONSOLE]
12:25:36,274 |-INFO in org.apache.rocketmq.logging.ch.qos.logback.core.model.processor.AppenderModelHandler - About to instantiate appender of type [org.apache.rocketmq.logging.ch.qos.logback.core.ConsoleAppender]
12:25:36,338 |-WARN in org.apache.rocketmq.logging.ch.qos.logback.core.ConsoleAppender[CONSOLE] - This appender no longer admits a layout as a sub-component, set an encoder instead.
12:25:36,338 |-WARN in org.apache.rocketmq.logging.ch.qos.logback.core.ConsoleAppender[CONSOLE] - To ensure compatibility, wrapping your layout in LayoutWrappingEncoder.
12:25:36,338 |-WARN in org.apache.rocketmq.logging.ch.qos.logback.core.ConsoleAppender[CONSOLE] - See also http://logback.qos.ch/codes.html#layoutInsteadOfEncoder for details
12:25:36,339 |-INFO in org.apache.rocketmq.logging.ch.qos.logback.classic.model.processor.LoggerModelHandler - Setting level of logger [org.apache.rocketmq] to ERROR
12:25:36,339 |-INFO in org.apache.rocketmq.logging.ch.qos.logback.classic.model.processor.LoggerModelHandler - Setting additivity of logger [org.apache.rocketmq] to false
12:25:36,339 |-INFO in org.apache.rocketmq.logging.ch.qos.logback.core.model.processor.AppenderRefModelHandler - Attaching appender named [CONSOLE] to Logger[org.apache.rocketmq]
12:25:36,339 |-INFO in org.apache.rocketmq.logging.ch.qos.logback.classic.model.processor.RootLoggerModelHandler - Setting level of ROOT logger to ERROR
12:25:36,339 |-INFO in org.apache.rocketmq.logging.ch.qos.logback.core.model.processor.AppenderRefModelHandler - Attaching appender named [CONSOLE] to Logger[ROOT]
12:25:36,339 |-INFO in org.apache.rocketmq.logging.ch.qos.logback.core.model.processor.DefaultProcessor@61a2aeb7 - End of configuration.
12:25:36,340 |-INFO in org.apache.rocketmq.common.logging.JoranConfiguratorExt@64b70f41 - Registering current configuration as safe fallback point

12:25:40.016 [main] ERROR RocketmqRemoting - Failed field [defaultTopic] decoding
org.apache.rocketmq.remoting.exception.RemotingCommandException: the custom field <defaultTopic> is null
12:25:40.027 [main] ERROR RocketmqRemoting - Failed field [defaultTopic] decoding
org.apache.rocketmq.remoting.exception.RemotingCommandException: the custom field <defaultTopic> is null
12:25:40.029 [main] ERROR RocketmqRemoting - Failed field [defaultTopic] decoding
org.apache.rocketmq.remoting.exception.RemotingCommandException: the custom field <defaultTopic> is null
12:25:40.030 [main] ERROR RocketmqRemoting - Failed field [defaultTopic] decoding
org.apache.rocketmq.remoting.exception.RemotingCommandException: the custom field <defaultTopic> is null
12:25:40.030 [main] ERROR RocketmqRemoting - Failed field [defaultTopic] decoding
org.apache.rocketmq.remoting.exception.RemotingCommandException: the custom field <defaultTopic> is null
12:25:40.032 [main] ERROR RocketmqRemoting - Failed field [defaultTopic] decoding
org.apache.rocketmq.remoting.exception.RemotingCommandException: the custom field <defaultTopic> is null
12:25:40.034 [main] ERROR RocketmqRemoting - Failed field [defaultTopic] decoding
org.apache.rocketmq.remoting.exception.RemotingCommandException: the custom field <defaultTopic> is null
12:25:40.034 [main] ERROR RocketmqRemoting - Failed field [defaultTopic] decoding
org.apache.rocketmq.remoting.exception.RemotingCommandException: the custom field <defaultTopic> is null
12:25:40.037 [main] ERROR RocketmqRemoting - Failed field [defaultTopic] decoding
org.apache.rocketmq.remoting.exception.RemotingCommandException: the custom field <defaultTopic> is null
12:25:40.152 [main] ERROR RocketmqRemoting - Failed field [defaultTopic] decoding
org.apache.rocketmq.remoting.exception.RemotingCommandException: the custom field <defaultTopic> is null
12:25:40.153 [main] ERROR RocketmqRemoting - Failed field [defaultTopic] decoding
org.apache.rocketmq.remoting.exception.RemotingCommandException: the custom field <defaultTopic> is null
12:25:40.153 [main] ERROR RocketmqRemoting - Failed field [defaultTopic] decoding
org.apache.rocketmq.remoting.exception.RemotingCommandException: the custom field <defaultTopic> is null
12:25:40.154 [main] ERROR RocketmqRemoting - Failed field [defaultTopic] decoding
org.apache.rocketmq.remoting.exception.RemotingCommandException: the custom field <defaultTopic> is null
12:25:40.156 [main] ERROR RocketmqRemoting - Failed field [defaultTopic] decoding
org.apache.rocketmq.remoting.exception.RemotingCommandException: the custom field <defaultTopic> is null
12:25:40.157 [main] ERROR RocketmqRemoting - Failed field [defaultTopic] decoding
org.apache.rocketmq.remoting.exception.RemotingCommandException: the custom field <defaultTopic> is null
12:25:40.159 [main] ERROR RocketmqRemoting - Failed field [defaultTopic] decoding
org.apache.rocketmq.remoting.exception.RemotingCommandException: the custom field <defaultTopic> is null
12:25:40.160 [main] ERROR RocketmqRemoting - Failed field [defaultTopic] decoding
org.apache.rocketmq.remoting.exception.RemotingCommandException: the custom field <defaultTopic> is null
12:25:40.161 [main] ERROR RocketmqRemoting - Failed field [defaultTopic] decoding
org.apache.rocketmq.remoting.exception.RemotingCommandException: the custom field <defaultTopic> is null
12:25:40.297 [main] ERROR RocketmqRemoting - process request over, but response failed
java.lang.NullPointerException: null
12:25:40.298 [main] ERROR RocketmqRemoting - RemotingCommand [code=50, language=JAVA, version=0, opaque=38, flag(B)=0, remark=null, extFields={groupPerms=, secretKey=1234567890, accessKey=rocketmq3, topicPerms=, admin=false}, serializeTypeCurrentRPC=JSON]
12:25:40.298 [main] ERROR RocketmqRemoting - RemotingCommand [code=0, language=JAVA, version=0, opaque=38, flag(B)=1, remark=null, extFields=null, serializeTypeCurrentRPC=JSON]
12:25:40.299 [main] ERROR RocketmqBroker - Failed to generate a proper update accessValidator response
java.lang.NullPointerException: null
Tests run: 5, Failures: 1, Errors: 0, Skipped: 1, Time elapsed: 4.963 sec <<< FAILURE! - in org.apache.rocketmq.broker.processor.AdminBrokerProcessorTest
testUpdateAccessConfigWithEmptyPerms(org.apache.rocketmq.broker.processor.AdminBrokerProcessorTest)  Time elapsed: 0.138 sec  <<< FAILURE!
org.junit.ComparisonFailure: expected:<null> but was:<RemotingCommand [code=209, language=JAVA, version=0, opaque=38, flag(B)=1, remark=null, extFields=null, serializeTypeCurrentRPC=JSON]>


Results :

Failed tests:
  AdminBrokerProcessorTest.testUpdateAccessConfigWithEmptyPerms:272 expected:<null> but was:<RemotingCommand [code=209, language=JAVA, version=0, opaque=38, flag(B)=1, remark=null, extFields=null, serializeTypeCurrentRPC=JSON]>

Tests run: 5, Failures: 1, Errors: 0, Skipped: 1

[ERROR] There are test failures.

Please refer to /testbed/broker/target/surefire-reports for the individual test results.

~~~

**Assistant**

~~~
The broker failure comes from my test, not the bug: the mocked channel returns no future from `writeAndFlush`. I'll stub that and get a clean baseline before changing the source.
~~~

#### 21. edit

~~~
{
 "path": "broker/src/test/java/org/apache/rocketmq/broker/processor/AdminBrokerProcessorTest.java",
 "old": "        when(accessValidator.updateAccessConfig(any())).thenReturn(true);\n",
 "new": "        when(accessValidator.updateAccessConfig(any())).thenReturn(true);\n        when(channel.writeAndFlush(any())).thenReturn(mock(ChannelFuture.class));\n"
}
~~~

**Result 21**

~~~
Edited broker/src/test/java/org/apache/rocketmq/broker/processor/AdminBrokerProcessorTest.java (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 22. edit

~~~
{
 "path": "broker/src/test/java/org/apache/rocketmq/broker/processor/AdminBrokerProcessorTest.java",
 "old": "        when(accessValidator.updateGlobalWhiteAddrsConfig(any(), any())).thenReturn(true);\n",
 "new": "        when(accessValidator.updateGlobalWhiteAddrsConfig(any(), any())).thenReturn(true);\n        when(channel.writeAndFlush(any())).thenReturn(mock(ChannelFuture.class));\n"
}
~~~

**Result 22**

~~~
Edited broker/src/test/java/org/apache/rocketmq/broker/processor/AdminBrokerProcessorTest.java (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 23. edit

~~~
{
 "path": "broker/src/test/java/org/apache/rocketmq/broker/processor/AdminBrokerProcessorTest.java",
 "old": "import io.netty.channel.Channel;\n",
 "new": "import io.netty.channel.Channel;\nimport io.netty.channel.ChannelFuture;\n"
}
~~~

**Result 23**

~~~
Edited broker/src/test/java/org/apache/rocketmq/broker/processor/AdminBrokerProcessorTest.java (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 24. bash

~~~
{
 "command": "cd /testbed; mvn -o -q -pl common,acl,broker -am -DfailIfNoTests=false -Dmaven.test.failure.ignore=true -Dsurefire.skipAfterFailureCount=0 -Dtest='UtilAllTest,PlainAccessValidatorTest#deleteLast*,AdminBrokerProcessorTest#testUpdate*With*' test 2>&1 | grep -E \"Tests run|FAIL|expected|Expected|Test\\.|Exception|ERROR.*(COMPIL|java)|Parse|Actual|^ +\\[\" | grep -v \"^\\s*at \" | tail -60",
 "timeout_s": 1500
}
~~~

**Result 24**

~~~
exit code 0, 141.1s
     [java] JVM args ignored when same JVM is used.
Tests run: 3, Failures: 1, Errors: 0, Skipped: 1, Time elapsed: 1.049 sec <<< FAILURE! - in org.apache.rocketmq.common.UtilAllTest
testSplit(org.apache.rocketmq.common.UtilAllTest)  Time elapsed: 0.017 sec  <<< FAILURE!
java.lang.AssertionError: expected: java.util.Collections$EmptyList<[]> but was: java.util.Arrays$ArrayList<[]>
  UtilAllTest.testSplit:152 expected: java.util.Collections$EmptyList<[]> but was: java.util.Arrays$ArrayList<[]>
Tests run: 3, Failures: 1, Errors: 0, Skipped: 1
     [java] JVM args ignored when same JVM is used.
     [java] JVM args ignored when same JVM is used.
     [java] JVM args ignored when same JVM is used.
     [java] JVM args ignored when same JVM is used.
     [java] JVM args ignored when same JVM is used.
     [java] JVM args ignored when same JVM is used.
     [java] JVM args ignored when same JVM is used.
Tests run: 2, Failures: 1, Errors: 0, Skipped: 1, Time elapsed: 1.453 sec <<< FAILURE! - in org.apache.rocketmq.acl.plain.PlainAccessValidatorTest
deleteLastGlobalWhiteRemoteAddressTest(org.apache.rocketmq.acl.plain.PlainAccessValidatorTest)  Time elapsed: 1.242 sec  <<< FAILURE!
java.lang.AssertionError: expected: java.util.Collections$EmptyList<[]> but was: java.util.ArrayList<[]>
  PlainAccessValidatorTest.deleteLastGlobalWhiteRemoteAddressTest:763 expected: java.util.Collections$EmptyList<[]> but was: java.util.ArrayList<[]>
Tests run: 2, Failures: 1, Errors: 0, Skipped: 1
     [java] JVM args ignored when same JVM is used.
Tests run: 2, Failures: 1, Errors: 0, Skipped: 1, Time elapsed: 4.435 sec <<< FAILURE! - in org.apache.rocketmq.broker.processor.AdminBrokerProcessorTest
testUpdateAccessConfigWithEmptyPerms(org.apache.rocketmq.broker.processor.AdminBrokerProcessorTest)  Time elapsed: 3.94 sec  <<< FAILURE!
  AdminBrokerProcessorTest.testUpdateAccessConfigWithEmptyPerms:278
Tests run: 2, Failures: 1, Errors: 0, Skipped: 1

~~~

**Solver note**

~~~
The tests now fail as the issue describes, with one empty string where an empty list belongs. I'm returning a fresh list instead of the shared `Collections.emptyList()`, since SnakeYAML would otherwise write it as an anchor and alias.


~~~

#### 25. edit

~~~
{
 "path": "common/src/main/java/org/apache/rocketmq/common/UtilAll.java",
 "old": "            return null;\n        }\n\n        String[] addrArray = str.split(splitter);",
 "new": "            return null;\n        }\n\n        // \"\".split(splitter) yields one empty string, while join turns an empty list into \"\".\n        if (str.isEmpty()) {\n            return new ArrayList<>();\n        }\n\n        String[] addrArray = str.split(splitter);"
}
~~~

**Result 25**

~~~
Edited common/src/main/java/org/apache/rocketmq/common/UtilAll.java (1 replacement(s)).
~~~

#### 26. edit

~~~
{
 "path": "common/src/main/java/org/apache/rocketmq/common/UtilAll.java",
 "old": "import java.util.Arrays;\n",
 "new": "import java.util.ArrayList;\nimport java.util.Arrays;\n"
}
~~~

**Result 26**

~~~
Edited common/src/main/java/org/apache/rocketmq/common/UtilAll.java (1 replacement(s)).
~~~

#### 27. bash

~~~
{
 "command": "cd /testbed; mvn -o -q -pl common,acl,broker -am -DfailIfNoTests=false -Dmaven.test.failure.ignore=true -Dsurefire.skipAfterFailureCount=0 -Dtest='UtilAllTest,Plain*Test,Acl*Test,PermissionTest,AdminBrokerProcessorTest' test 2>&1 | grep -E \"Tests run|FAIL|expected|COMPIL|Test\\.|WARN.*java:\" | grep -v \"^\\s*at \" | tail -60; git status --short",
 "timeout_s": 1800
}
~~~

**Result 27**

~~~
exit code 0, 228.6s
Tests run: 12, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 1.026 sec - in org.apache.rocketmq.common.UtilAllTest
Tests run: 12, Failures: 0, Errors: 0, Skipped: 0
Tests run: 36, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 67.724 sec - in org.apache.rocketmq.acl.plain.PlainAccessValidatorTest
Tests run: 3, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 2.488 sec - in org.apache.rocketmq.acl.plain.PlainAccessControlFlowTest
Tests run: 18, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 13.123 sec - in org.apache.rocketmq.acl.plain.PlainPermissionManagerTest
Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.825 sec - in org.apache.rocketmq.acl.common.AclSignerTest
Tests run: 15, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 1.066 sec - in org.apache.rocketmq.acl.common.AclUtilsTest
Tests run: 9, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.929 sec - in org.apache.rocketmq.acl.common.PermissionTest
Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 1.076 sec - in org.apache.rocketmq.acl.common.AclClientRPCHookTest
Tests run: 85, Failures: 0, Errors: 0, Skipped: 0
Tests run: 36, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 5.834 sec - in org.apache.rocketmq.broker.processor.AdminBrokerProcessorTest
Tests run: 36, Failures: 0, Errors: 0, Skipped: 0
 M acl/src/test/java/org/apache/rocketmq/acl/plain/PlainAccessValidatorTest.java
 M broker/src/test/java/org/apache/rocketmq/broker/processor/AdminBrokerProcessorTest.java
 M common/src/main/java/org/apache/rocketmq/common/UtilAll.java
 M common/src/test/java/org/apache/rocketmq/common/UtilAllTest.java
 M pom.xml

~~~

**Assistant**

~~~
Deleting the last topic or group permission no longer fails, and clearing the global white list no longer leaves an empty entry behind. The new tests failed before the fix, and they now pass along with the existing `UtilAllTest`, ACL and `AdminBrokerProcessorTest` tests. I didn't run the full suite or try it against a live broker or the Dashboard.

**Cause:** when no items are left, the admin client sends an empty string. `UtilAll.split` turned that into a list holding one empty string instead of an empty list. The broker then rejected the empty string as a badly formatted permission (`CODE: 209`), or saved it as a blank white list entry.

**Fix:** in `UtilAll.java`, `split` now returns an empty list for an empty string. The broker's topic permissions, group permissions and global white list all go through this method, so the one change covers all three. `null` still returns `null`, which means "leave this setting unchanged", and non-empty strings split as before.

It returns a new list each time so that clearing both permission lists writes plain `topicPerms: []` and `groupPerms: []` to the ACL file.

**Tests added:**
- **`UtilAllTest`:** splitting normal, single-item, empty and `null` input.
- **`PlainAccessValidatorTest`:** removing the last permissions and the last white list address, then checking the saved ACL file.
- **`AdminBrokerProcessorTest`:** both broker requests with empty values.

**Not fixed:** from reading the code, clients set to the binary `ROCKETMQ` serialization instead of the default JSON would still have trouble. That format reads an empty string back as `null`, so clearing permissions would probably be ignored and clearing the white list rejected. Fixing it means changing the wire protocol code, so I left it for a separate issue.

`pom.xml` also shows as modified, but that change was there before I started.
~~~

Session completed.
