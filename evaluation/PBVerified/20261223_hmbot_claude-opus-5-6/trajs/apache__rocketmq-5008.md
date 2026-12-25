# apache__rocketmq-5008

Local evaluation result: resolved.

Submitted patch SHA-256: `ba9d3395f85d94d4a7bc52ab5b3913aa539e3ebc2880a4604d999ded5d2b1ae9`

## Submitted run

Claude Code 2.1.355 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
cd /testbed; git log --oneline | head -3; git status --short; grep -rn "computeIfAbsent" --include=*.java . ; find . -name "*ConcurrentHashMap*" -o -name "QueueOffsetAssigner*"; ls; ls common/src/main/java/org/apache/rocketmq/common/utils common/src/test/java/org/apache/rocketmq/common/utils; java -version 2>&1; grep -n "source>\|target>\|jdk" pom.xml
~~~

**Result 1**

~~~
exit code 0, 0.8s
a5d07e106 Enable codeql analysis (#5006)
ee1e542e1 [ISSUE#4949] fix Address already in use (#5000)
10e8e6b8a [ISSUE #4487]The trackType is wrong when the consumer in broadcasting subscription (#4981)
 M pom.xml
./namesrv/src/main/java/org/apache/rocketmq/namesrv/routeinfo/RouteInfoManager.java:234:            Set<String> brokerNames = this.clusterAddrTable.computeIfAbsent(clusterName, k -> new HashSet<>());
./proxy/src/main/java/org/apache/rocketmq/proxy/processor/ConsumerProcessor.java:413:            List<AddressableMessageQueue> mqs = result.computeIfAbsent(mq.getBrokerName(), k -> new ArrayList<>());
./proxy/src/main/java/org/apache/rocketmq/proxy/processor/ReceiptHandleProcessor.java:242:        receiptHandleGroupMap.computeIfAbsent(key,
./proxy/src/main/java/org/apache/rocketmq/proxy/common/ReceiptHandleGroup.java:77:        Map<String, HandleData> handleMap = receiptHandleMap.computeIfAbsent(msgID, msgIDKey -> new ConcurrentHashMap<>());
./proxy/src/main/java/org/apache/rocketmq/proxy/grpc/v2/channel/GrpcChannelManager.java:66:            clientIdMap.computeIfAbsent(clientId, clientIdKey -> new GrpcClientChannel(proxyRelayService, this, ctx, group, clientId));
./proxy/src/main/java/org/apache/rocketmq/proxy/service/message/LocalMessageService.java:288:                    messageExt.getProperties().computeIfAbsent(MessageConst.PROPERTY_FIRST_POP_TIME, k -> String.valueOf(responseHeader.getPopTime()));
./proxy/src/main/java/org/apache/rocketmq/proxy/service/channel/ChannelManager.java:41:        SimpleChannel channel = clientIdChannelMap.computeIfAbsent(clientId, k -> createChannelInner(context));
./proxy/src/main/java/org/apache/rocketmq/proxy/service/channel/ChannelManager.java:55:        SimpleChannel channel = clientIdChannelMap.computeIfAbsent(clientId, k -> new InvocationChannel(clientHost, localAddress));
./srvutil/src/main/java/org/apache/rocketmq/srvutil/ConcurrentHashMapUtil.java:36:     * ConcurrentMap.computeIfAbsent instead.
./srvutil/src/main/java/org/apache/rocketmq/srvutil/ConcurrentHashMapUtil.java:40:    public static <K, V> V computeIfAbsent(ConcurrentMap<K, V> map, K key, Function<? super K, ? extends V> func) {
./srvutil/src/main/java/org/apache/rocketmq/srvutil/ConcurrentHashMapUtil.java:47:            return map.computeIfAbsent(key, func);
./store/src/main/java/org/apache/rocketmq/store/queue/QueueOffsetAssigner.java:38:        long queueOffset = this.topicQueueTable.computeIfAbsent(topicQueueKey, k -> 0L);
./store/src/main/java/org/apache/rocketmq/store/queue/QueueOffsetAssigner.java:48:        Long topicOffset = this.batchTopicQueueTable.computeIfAbsent(topicQueueKey, k -> 0L);
./store/src/main/java/org/apache/rocketmq/store/queue/QueueOffsetAssigner.java:54:        long topicOffset = this.lmqTopicQueueTable.computeIfAbsent(topicQueueKey, k -> 0L);
./store/src/main/java/org/apache/rocketmq/store/ha/autoswitch/AutoSwitchHAService.java:240:        long prevTime = this.connectionCaughtUpTimeTable.computeIfAbsent(slaveAddress, k -> 0L);
./srvutil/src/main/java/org/apache/rocketmq/srvutil/ConcurrentHashMapUtil.java
./srvutil/target/classes/org/apache/rocketmq/srvutil/ConcurrentHashMapUtil.class
./store/src/main/java/org/apache/rocketmq/store/queue/QueueOffsetAssigner.java
./store/target/classes/org/apache/rocketmq/store/queue/QueueOffsetAssigner.class
BUILD.bazel
BUILDING
CONTRIBUTING.md
LICENSE
NOTICE
README.md
WORKSPACE
acl
bazel
broker
client
common
container
controller
dev
distribution
docs
example
filter
logging
namesrv
openmessaging
pom.xml
proxy
remoting
srvutil
store
style
target
test
tools
common/src/main/java/org/apache/rocketmq/common/utils:
BinaryUtil.java
ChannelUtil.java
CheckpointFile.java
CorrelationIdUtil.java
DataConverter.java
FastJsonSerializer.java
HttpTinyClient.java
IOTinyUtils.java
MessageUtils.java
NameServerAddressUtils.java
PositiveAtomicCounter.java
QueueTypeUtils.java
Serializer.java
ServiceProvider.java
ThreadUtils.java

common/src/test/java/org/apache/rocketmq/common/utils:
CheckpointFileTest.java
IOTinyUtilsTest.java
NameServerAddressUtilsTest.java
openjdk version "1.8.0_462"
OpenJDK Runtime Environment Corretto-8.462.08.1 (build 1.8.0_462-b08)
OpenJDK 64-Bit Server VM Corretto-8.462.08.1 (build 25.462-b08, mixed mode)
100:        <maven.compiler.source>1.8</maven.compiler.source>
101:        <maven.compiler.target>1.8</maven.compiler.target>
107:        <bcpkix-jdk15on.version>1.69</bcpkix-jdk15on.version>
236:                    <source>${maven.compiler.source}</source>
237:                    <target>${maven.compiler.target}</target>
425:            <id>jdk8</id>
427:                <jdk>[1.8,)</jdk>
641:                <artifactId>bcpkix-jdk15on</artifactId>
644:                <version>${bcpkix-jdk15on.version}</version>

~~~

#### 2. bash

~~~
cd /testbed; cat $(find . -name "QueueOffsetAssigner.java"); git log --oneline -S"computeIfAbsent" | head -20; git log --stat -5 -- common/src/test/java/org/apache/rocketmq/common/utils | head -80
~~~

**Result 2**

~~~
exit code 0, 0.5s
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
 *  Unless required by applicable law or agreed to in writing, software
 *  distributed under the License is distributed on an "AS IS" BASIS,
 *  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 *  See the License for the specific language governing permissions and
 *  limitations under the License.
 */

package org.apache.rocketmq.store.queue;

import java.util.concurrent.ConcurrentHashMap;
import java.util.concurrent.ConcurrentMap;
import org.apache.rocketmq.common.constant.LoggerName;
import org.apache.rocketmq.logging.InternalLogger;
import org.apache.rocketmq.logging.InternalLoggerFactory;

/**
 * QueueOffsetAssigner is a component for assigning offsets for queues.
 *
 */
public class QueueOffsetAssigner {
    private static final InternalLogger log = InternalLoggerFactory.getLogger(LoggerName.STORE_LOGGER_NAME);

    private ConcurrentMap<String, Long> topicQueueTable = new ConcurrentHashMap<>(1024);
    private ConcurrentMap<String, Long> batchTopicQueueTable = new ConcurrentHashMap<>(1024);
    private ConcurrentMap<String/* topic-queueid */, Long/* offset */> lmqTopicQueueTable = new ConcurrentHashMap<>(1024);

    public long assignQueueOffset(String topicQueueKey, short messageNum) {
        long queueOffset = this.topicQueueTable.computeIfAbsent(topicQueueKey, k -> 0L);
        this.topicQueueTable.put(topicQueueKey, queueOffset + messageNum);
        return queueOffset;
    }

    public void updateQueueOffset(String topicQueueKey, long offset) {
        this.topicQueueTable.put(topicQueueKey, offset);
    }

    public long assignBatchQueueOffset(String topicQueueKey, short messageNum) {
        Long topicOffset = this.batchTopicQueueTable.computeIfAbsent(topicQueueKey, k -> 0L);
        this.batchTopicQueueTable.put(topicQueueKey, topicOffset + messageNum);
        return topicOffset;
    }

    public long assignLmqOffset(String topicQueueKey, short messageNum) {
        long topicOffset = this.lmqTopicQueueTable.computeIfAbsent(topicQueueKey, k -> 0L);
        this.lmqTopicQueueTable.put(topicQueueKey, topicOffset + messageNum);
        return topicOffset;
    }

    public long currentQueueOffset(String topicQueueKey) {
        return this.topicQueueTable.get(topicQueueKey);
    }

    public long currentBatchQueueOffset(String topicQueueKey) {
        return this.batchTopicQueueTable.get(topicQueueKey);
    }

    public long currentLmqOffset(String topicQueueKey) {
        return this.lmqTopicQueueTable.get(topicQueueKey);
    }

    public synchronized void remove(String topic, Integer queueId) {
        String topicQueueKey = topic + "-" + queueId;
        // Beware of thread-safety
        this.topicQueueTable.remove(topicQueueKey);
        this.batchTopicQueueTable.remove(topicQueueKey);
        this.lmqTopicQueueTable.remove(topicQueueKey);

        log.info("removeQueueFromTopicQueueTable OK Topic: {} QueueId: {}", topic, queueId);
    }

    public void setTopicQueueTable(ConcurrentMap<String, Long> topicQueueTable) {
        this.topicQueueTable = topicQueueTable;
    }

    public ConcurrentMap<String, Long> getTopicQueueTable() {
        return topicQueueTable;
    }

    public void setBatchTopicQueueTable(ConcurrentMap<String, Long> batchTopicQueueTable) {
        this.batchTopicQueueTable = batchTopicQueueTable;
    }
}cf742cac0 [ISSUE #3949] change ReceiptHandleGroup to msgID mapping
33f422a20 [ISSUE #3949] Add method for MessagingProcessor and MessageService
2ede51068 [ISSUE #3949] Support autoRenew
41e5cdafe [ISSUE #3949] Complete LocalMessageService
1a8c54bf4 [ISSUE #3949] Add sendMessage in LocalMessageService
0ad9b3adb [ISSUE #3949] Remove backup code
e549a67be refactor: [ISSUE #3949] v2 support
041bce0d4 [ISSUE #3949] Do refactor some code for readability.
c456ea788 [ISSUE #3949] Implement pollCommand
60868dafc [ISSUE #3949] Add receiveMessage
57be558d7 [Summer of code] Record haconnection's lastCaughtUpTimeMs in haService's map (#4414)
5d2bf3573 [ISSUE #4254] use function computeIfAbsent replace if  (#4255)
9f97eba2d [ISSUE #4239] Use function computeIfAbsent replace if
5c350af17 feature(store):[RIP-34]Support quorum write and adaptive degradation in master slave architecture (#3979)
467b38277 feature(namesrv&common):[RIP-29]Optimize RocketMQ NameServer (#3974)
87d9614d3 Resolve all conflicts and pass all UTs
78a3ed7b0 [ISSUE #3708] add CorrectLogicOffsetService to periodically correct min logic offset (#3722)
e8cf13387 [ISSUE #3708] Both CQ and BCQ need to be supported in DefaultMessageStore. (#3712)
821b91f0a support batch consume-queue.
b6ff64929 feat(all):new feature for static topic
commit aae7b37d049f97c525d0f92fad57324800c9f681
Author: [author removed]
Date:   Mon Aug 29 19:52:53 2022 +0800

    [ISSUE 4915] Identify flaky tests (#4919)

    * Rule out tests that are flaky. Aka they failed to pass 64 sequential  and concurrent runs

    * Change default log root directory for tests

    * Follow test encyclopedia

    * Fix test cases, allowing OS pick up available port to listen to

    * Add sha256

    * Use pull_request

 .../test/java/org/apache/rocketmq/common/utils/CheckpointFileTest.java  | 2 +-
 1 file changed, 1 insertion(+), 1 deletion(-)

commit 3da7ea9c1bcee83ec7eb84b58eae718f121bbdaa
Author: [author removed]
Date:   Wed Aug 24 20:53:30 2022 +0800

    [Infra Improvement] Build And Run Unit Tests in Parallel (#4878)

    * Support build with Bazel (#4865)

    * Support build with Bazel, fixing tests to make them capable of running in concurrency and hermetic.

    * Make test cases capable of running in parallel. (#4874)

 .../java/org/apache/rocketmq/common/utils/IOTinyUtilsTest.java    | 8 +++++---
 1 file changed, 5 insertions(+), 3 deletions(-)

commit bbbb96e129ce1dd4f2595f00fe5ff918c7b666c1
Author: [author removed]
Date:   Tue Aug 23 14:29:46 2022 +0800

    Revert "Support build with Bazel (#4865)"

    This reverts commit ec8a93d2f70e75dd15d4e4c2ee17fed87a030055.

 .../java/org/apache/rocketmq/common/utils/IOTinyUtilsTest.java    | 8 +++-----
 1 file changed, 3 insertions(+), 5 deletions(-)

commit ec8a93d2f70e75dd15d4e4c2ee17fed87a030055
Author: [author removed]
Date:   Tue Aug 23 13:11:53 2022 +0800

    Support build with Bazel (#4865)

    * Support build with Bazel, fixing tests to make them capable of running in concurrency and hermetic.

 .../java/org/apache/rocketmq/common/utils/IOTinyUtilsTest.java    | 8 +++++---
 1 file changed, 5 insertions(+), 3 deletions(-)

commit 61b14c3f4eb9ec015be2bced3187042a1267b3d8
Author: [author removed]
Date:   Mon Aug 8 09:28:41 2022 +0800

    [ISSUE #4785] Enable misspell check GitHub Action (#4786)

    * Enable misspell check GitHub Action

    * Fix typo

 .../src/test/java/org/apache/rocketmq/common/utils/IOTinyUtilsTest.java | 2 +-
 1 file changed, 1 insertion(+), 1 deletion(-)

~~~

#### 3. bash

~~~
cd /testbed; cat srvutil/src/main/java/org/apache/rocketmq/srvutil/ConcurrentHashMapUtil.java; grep -rn "ConcurrentHashMapUtil\|ConcurrentHashMapUtils" --include=*.java --include=*.bazel --include=*.md . ; git log --oneline -- srvutil/src/main/java/org/apache/rocketmq/srvutil/ConcurrentHashMapUtil.java; for m in srvutil store proxy namesrv common; do echo "== $m"; grep -A3 "<dependency>" $m/pom.xml | grep artifactId; done; find srvutil store/src/test/java/org/apache/rocketmq/store/queue -name "*Test.java"; cat srvutil/BUILD.bazel store/BUILD.bazel; git diff pom.xml
~~~

**Result 3**

~~~
exit code 0, 0.4s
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
package org.apache.rocketmq.srvutil;

import java.util.concurrent.ConcurrentMap;
import java.util.function.Function;

public class ConcurrentHashMapUtil {
    private static final boolean IS_JDK8;

    static {
        // Java 8 or lower: 1.6.0_23, 1.7.0, 1.7.0_80, 1.8.0_211
        // Java 9 or higher: 9.0.1, 11.0.4, 12, 12.0.1
        IS_JDK8 = System.getProperty("java.version").startsWith("1.8.");
    }

    private ConcurrentHashMapUtil() {
    }

    /**
     * A temporary workaround for Java 8 specific performance issue JDK-8161372 .<br> Use implementation of
     * ConcurrentMap.computeIfAbsent instead.
     *
     * @see <a href="https://bugs.openjdk.java.net/browse/JDK-8161372">https://bugs.openjdk.java.net/browse/JDK-8161372</a>
     */
    public static <K, V> V computeIfAbsent(ConcurrentMap<K, V> map, K key, Function<? super K, ? extends V> func) {
        if (IS_JDK8) {
            V v, newValue;
            return ((v = map.get(key)) == null &&
                (newValue = func.apply(key)) != null &&
                (v = map.putIfAbsent(key, newValue)) == null) ? newValue : v;
        } else {
            return map.computeIfAbsent(key, func);
        }
    }
}
./srvutil/src/main/java/org/apache/rocketmq/srvutil/ConcurrentHashMapUtil.java:22:public class ConcurrentHashMapUtil {
./srvutil/src/main/java/org/apache/rocketmq/srvutil/ConcurrentHashMapUtil.java:31:    private ConcurrentHashMapUtil() {
238f9bccc [RIP-21] submodule store & broker & srvutil
== srvutil
            <artifactId>rocketmq-remoting</artifactId>
            <artifactId>rocketmq-common</artifactId>
            <artifactId>commons-cli</artifactId>
            <artifactId>guava</artifactId>
            <artifactId>concurrentlinkedhashmap-lru</artifactId>
            <artifactId>logback-classic</artifactId>
== store
            <artifactId>dledger</artifactId>
            <artifactId>rocketmq-common</artifactId>
            <artifactId>jna</artifactId>
            <artifactId>logback-classic</artifactId>
            <artifactId>disruptor</artifactId>
            <artifactId>guava</artifactId>
== proxy
            <artifactId>rocketmq-proto</artifactId>
            <artifactId>rocketmq-broker</artifactId>
            <artifactId>rocketmq-common</artifactId>
            <artifactId>rocketmq-client</artifactId>
            <artifactId>grpc-netty-shaded</artifactId>
            <artifactId>grpc-protobuf</artifactId>
            <artifactId>grpc-stub</artifactId>
            <artifactId>grpc-services</artifactId>
            <artifactId>protobuf-java-util</artifactId>
            <artifactId>commons-lang3</artifactId>
            <artifactId>slf4j-api</artifactId>
            <artifactId>logback-classic</artifactId>
            <artifactId>caffeine</artifactId>
== namesrv
            <artifactId>rocketmq-controller</artifactId>
            <artifactId>rocketmq-client</artifactId>
            <artifactId>rocketmq-tools</artifactId>
            <artifactId>rocketmq-srvutil</artifactId>
            <artifactId>logback-classic</artifactId>
            <artifactId>slf4j-api</artifactId>
            <artifactId>jmh-core</artifactId>
            <artifactId>jmh-generator-annprocess</artifactId>
            <artifactId>bcpkix-jdk15on</artifactId>
== common
            <artifactId>rocketmq-remoting</artifactId>
            <artifactId>commons-lang3</artifactId>
            <artifactId>commons-validator</artifactId>
            <artifactId>zstd-jni</artifactId>
            <artifactId>lz4-java</artifactId>
            <artifactId>guava</artifactId>
            <artifactId>slf4j-api</artifactId>
            <artifactId>commons-codec</artifactId>
srvutil/src/test/java/org/apache/rocketmq/srvutil/FileWatchServiceTest.java
store/src/test/java/org/apache/rocketmq/store/queue/BatchConsumeQueueTest.java
store/src/test/java/org/apache/rocketmq/store/queue/BatchConsumeMessageTest.java
store/src/test/java/org/apache/rocketmq/store/queue/ConsumeQueueTest.java
store/src/test/java/org/apache/rocketmq/store/queue/ConsumeQueueStoreTest.java
#
# Licensed to the Apache Software Foundation (ASF) under one or more
# contributor license agreements.  See the NOTICE file distributed with
# this work for additional information regarding copyright ownership.
# The ASF licenses this file to You under the Apache License, Version 2.0
# (the "License"); you may not use this file except in compliance with
# the License.  You may obtain a copy of the License at
#
#     http://www.apache.org/licenses/LICENSE-2.0
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# limitations under the License.
#
load("//bazel:GenTestRules.bzl", "GenTestRules")

java_library(
    name = "srvutil",
    srcs = glob(["src/main/java/**/*.java"]),
    visibility = ["//visibility:public"],
    deps = [
        "//common",
        "//remoting",
        "//logging",
        "@maven//:org_apache_commons_commons_lang3",
        "@maven//:commons_validator_commons_validator",
        "@maven//:com_github_luben_zstd_jni",
        "@maven//:org_lz4_lz4_java",
        "@maven//:com_alibaba_fastjson",
        "@maven//:io_netty_netty_all",
        "@maven//:commons_cli_commons_cli",
        "@maven//:com_googlecode_concurrentlinkedhashmap_concurrentlinkedhashmap_lru",
        "@maven//:com_google_guava_guava",
    ],
)

java_library(
    name = "tests",
    srcs = glob(["src/test/java/**/*.java"]),
    visibility = ["//visibility:public"],
    deps = [
        ":srvutil",
        "//common",
        "//remoting",
        "//:test_deps",
        "@maven//:org_apache_commons_commons_lang3",
        "@maven//:io_netty_netty_all",
    ],
)

GenTestRules(
    name = "GeneratedTestRules",
    test_files = glob(["src/test/java/**/*Test.java"]),
    deps = [
        ":tests",
    ],
)
#
# Licensed to the Apache Software Foundation (ASF) under one or more
# contributor license agreements.  See the NOTICE file distributed with
# this work for additional information regarding copyright ownership.
# The ASF licenses this file to You under the Apache License, Version 2.0
# (the "License"); you may not use this file except in compliance with
# the License.  You may obtain a copy of the License at
#
#     http://www.apache.org/licenses/LICENSE-2.0
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# limitations under the License.
#
load("//bazel:GenTestRules.bzl", "GenTestRules")

java_import(
    name = "io_openmessaging_storage_dledger",
    jars = [
        "libs/dledger-0.2.8-SNAPSHOT.jar",
    ],
    visibility = ["//visibility:public"],
)

java_library(
    name = "store",
    srcs = glob(["src/main/java/**/*.java"]),
    visibility = ["//visibility:public"],
    deps = [
        "//logging",
        "//common",
        "//remoting",
        # "@maven//:io_openmessaging_storage_dledger",
        ":io_openmessaging_storage_dledger",
        "@maven//:net_java_dev_jna_jna",
        "@maven//:org_apache_commons_commons_lang3",
        "@maven//:commons_collections_commons_collections",
        "@maven//:com_conversantmedia_disruptor",
        "@maven//:com_alibaba_fastjson",
        "@maven//:io_netty_netty_all",
        "@maven//:com_google_guava_guava",
    ],
)

java_library(
    name = "tests",
    srcs = glob(["src/test/java/**/*.java"]),
    visibility = ["//visibility:public"],
    deps = [
        ":store",
        "//:test_deps",
        "//logging",
        "//common",
        # "@maven//:io_openmessaging_storage_dledger",
        ":io_openmessaging_storage_dledger",
        "@maven//:org_apache_commons_commons_lang3",
        "@maven//:com_conversantmedia_disruptor",
    ],
    resources = glob(["src/test/resources/certs/*.pem"]) + glob(["src/test/resources/certs/*.key"])
)

GenTestRules(
    name = "GeneratedTestRules",
    test_files = glob(["src/test/java/**/*Test.java"]),
    deps = [
        ":tests",
    ],
    exclude_tests = [
        "src/test/java/org/apache/rocketmq/store/ha/autoswitch/AutoSwitchHATest",
        "src/test/java/org/apache/rocketmq/store/dledger/DLedgerCommitlogTest",
        "src/test/java/org/apache/rocketmq/store/MappedFileQueueTest",
        "src/test/java/org/apache/rocketmq/store/queue/BatchConsumeMessageTest",
    ],
    medium_tests = [
        "src/test/java/org/apache/rocketmq/store/DefaultMessageStoreTest",
        "src/test/java/org/apache/rocketmq/store/HATest",
    ],
)
diff --git a/pom.xml b/pom.xml
index 958c9015a..6a3939348 100644
--- a/pom.xml
+++ b/pom.xml
@@ -377,7 +377,7 @@
                     <forkCount>1</forkCount>
                     <reuseForks>true</reuseForks>
                     <excludes>
-                        <exclude>**/IT*.java</exclude>
+<exclude>**/IT*.java</exclude><exclude>%regex[.*MixCommitlogTest.*]</exclude>
                     </excludes>
                 </configuration>
             </plugin>

~~~

#### 4. bash

~~~
cd /testbed; P=proxy/src/main/java/org/apache/rocketmq/proxy; sed -n 45,85p $P/common/ReceiptHandleGroup.java; echo ----; grep -n "Map" $P/common/ReceiptHandleGroup.java $P/processor/ReceiptHandleProcessor.java $P/service/channel/ChannelManager.java $P/grpc/v2/channel/GrpcChannelManager.java | head -60; sed -n 230,250p $P/processor/ReceiptHandleProcessor.java; echo ----; sed -n 17,75p $P/service/channel/ChannelManager.java; echo ----; sed -n 17,85p $P/grpc/v2/channel/GrpcChannelManager.java; echo; sed -n 405,418p $P/processor/ConsumerProcessor.java; grep -n "clusterAddrTable" namesrv/src/main/java/org/apache/rocketmq/namesrv/routeinfo/RouteInfoManager.java | head; grep -n "connectionCaughtUpTimeTable" -B3 -A3 store/src/main/java/org/apache/rocketmq/store/ha/autoswitch/AutoSwitchHAService.java; cat common/src/test/java/org/apache/rocketmq/common/utils/NameServerAddressUtilsTest.java | head -50; cat common/BUILD.bazel
~~~

**Result 4**

~~~
exit code 0, 0.3s
                return this.semaphore.tryAcquire(timeoutMs, TimeUnit.MILLISECONDS);
            } catch (InterruptedException e) {
                return false;
            }
        }

        public void unlock() {
            this.semaphore.release();
        }

        @Override
        public boolean equals(Object o) {
            return this == o;
        }

        @Override
        public int hashCode() {
            return Objects.hashCode(semaphore, needRemove, messageReceiptHandle);
        }

        @Override
        public String toString() {
            return MoreObjects.toStringHelper(this)
                .add("semaphore", semaphore)
                .add("needRemove", needRemove)
                .add("messageReceiptHandle", messageReceiptHandle)
                .toString();
        }
    }

    public void put(String msgID, String handle, MessageReceiptHandle value) {
        long timeout = ConfigurationManager.getProxyConfig().getLockTimeoutMsInHandleGroup();
        Map<String, HandleData> handleMap = receiptHandleMap.computeIfAbsent(msgID, msgIDKey -> new ConcurrentHashMap<>());
        handleMap.compute(handle, (handleKey, handleData) -> {
            if (handleData == null || handleData.needRemove) {
                return new HandleData(value);
            }
            if (!handleData.lock(timeout)) {
                throw new ProxyException(ProxyExceptionCode.INTERNAL_SERVER_ERROR, "try to put handle failed");
            }
            try {
----
proxy/src/main/java/org/apache/rocketmq/proxy/common/ReceiptHandleGroup.java:22:import java.util.Map;
proxy/src/main/java/org/apache/rocketmq/proxy/common/ReceiptHandleGroup.java:24:import java.util.concurrent.ConcurrentHashMap;
proxy/src/main/java/org/apache/rocketmq/proxy/common/ReceiptHandleGroup.java:32:    protected final Map<String /* msgID */, Map<String /* original handle */, HandleData>> receiptHandleMap = new ConcurrentHashMap<>();
proxy/src/main/java/org/apache/rocketmq/proxy/common/ReceiptHandleGroup.java:77:        Map<String, HandleData> handleMap = receiptHandleMap.computeIfAbsent(msgID, msgIDKey -> new ConcurrentHashMap<>());
proxy/src/main/java/org/apache/rocketmq/proxy/common/ReceiptHandleGroup.java:78:        handleMap.compute(handle, (handleKey, handleData) -> {
proxy/src/main/java/org/apache/rocketmq/proxy/common/ReceiptHandleGroup.java:98:        return this.receiptHandleMap.isEmpty();
proxy/src/main/java/org/apache/rocketmq/proxy/common/ReceiptHandleGroup.java:102:        Map<String, HandleData> handleMap = this.receiptHandleMap.get(msgID);
proxy/src/main/java/org/apache/rocketmq/proxy/common/ReceiptHandleGroup.java:103:        if (handleMap == null) {
proxy/src/main/java/org/apache/rocketmq/proxy/common/ReceiptHandleGroup.java:108:        handleMap.computeIfPresent(handle, (handleKey, handleData) -> {
proxy/src/main/java/org/apache/rocketmq/proxy/common/ReceiptHandleGroup.java:122:        removeHandleMapKeyIfNeed(msgID);
proxy/src/main/java/org/apache/rocketmq/proxy/common/ReceiptHandleGroup.java:128:        Map<String, HandleData> handleMap = this.receiptHandleMap.get(msgID);
proxy/src/main/java/org/apache/rocketmq/proxy/common/ReceiptHandleGroup.java:129:        if (handleMap == null) {
proxy/src/main/java/org/apache/rocketmq/proxy/common/ReceiptHandleGroup.java:133:        handleMap.computeIfPresent(handle, (handleKey, handleData) -> {
proxy/src/main/java/org/apache/rocketmq/proxy/common/ReceiptHandleGroup.java:152:                    handleMap.remove(handleKey, handleData);
proxy/src/main/java/org/apache/rocketmq/proxy/common/ReceiptHandleGroup.java:154:                removeHandleMapKeyIfNeed(msgID);
proxy/src/main/java/org/apache/rocketmq/proxy/common/ReceiptHandleGroup.java:160:    protected void removeHandleMapKeyIfNeed(String msgID) {
proxy/src/main/java/org/apache/rocketmq/proxy/common/ReceiptHandleGroup.java:161:        this.receiptHandleMap.computeIfPresent(msgID, (msgIDKey, handleMap) -> {
proxy/src/main/java/org/apache/rocketmq/proxy/common/ReceiptHandleGroup.java:162:            if (handleMap.isEmpty()) {
proxy/src/main/java/org/apache/rocketmq/proxy/common/ReceiptHandleGroup.java:165:            return handleMap;
proxy/src/main/java/org/apache/rocketmq/proxy/common/ReceiptHandleGroup.java:174:        this.receiptHandleMap.forEach((msgID, handleMap) -> {
proxy/src/main/java/org/apache/rocketmq/proxy/common/ReceiptHandleGroup.java:175:            handleMap.forEach((handleStr, v) -> {
proxy/src/main/java/org/apache/rocketmq/proxy/common/ReceiptHandleGroup.java:184:            .add("receiptHandleMap", receiptHandleMap)
proxy/src/main/java/org/apache/rocketmq/proxy/processor/ReceiptHandleProcessor.java:23:import java.util.Map;
proxy/src/main/java/org/apache/rocketmq/proxy/processor/ReceiptHandleProcessor.java:26:import java.util.concurrent.ConcurrentHashMap;
proxy/src/main/java/org/apache/rocketmq/proxy/processor/ReceiptHandleProcessor.java:27:import java.util.concurrent.ConcurrentMap;
proxy/src/main/java/org/apache/rocketmq/proxy/processor/ReceiptHandleProcessor.java:58:    protected final ConcurrentMap<ReceiptHandleGroupKey, ReceiptHandleGroup> receiptHandleGroupMap;
proxy/src/main/java/org/apache/rocketmq/proxy/processor/ReceiptHandleProcessor.java:66:        this.receiptHandleGroupMap = new ConcurrentHashMap<>();
proxy/src/main/java/org/apache/rocketmq/proxy/processor/ReceiptHandleProcessor.java:126:            for (Map.Entry<ReceiptHandleGroupKey, ReceiptHandleGroup> entry : receiptHandleGroupMap.entrySet()) {
proxy/src/main/java/org/apache/rocketmq/proxy/processor/ReceiptHandleProcessor.java:242:        receiptHandleGroupMap.computeIfAbsent(key,
proxy/src/main/java/org/apache/rocketmq/proxy/processor/ReceiptHandleProcessor.java:254:        ReceiptHandleGroup handleGroup = receiptHandleGroupMap.get(key);
proxy/src/main/java/org/apache/rocketmq/proxy/processor/ReceiptHandleProcessor.java:267:        ReceiptHandleGroup handleGroup = receiptHandleGroupMap.remove(key);
proxy/src/main/
...[8575 characters omitted]...
etmq.common.ThreadFactoryImpl;
import org.apache.rocketmq.common.protocol.ResponseCode;
import org.apache.rocketmq.proxy.common.ProxyContext;
import org.apache.rocketmq.proxy.common.StartAndShutdown;
import org.apache.rocketmq.proxy.config.ConfigurationManager;
import org.apache.rocketmq.proxy.config.ProxyConfig;
import org.apache.rocketmq.proxy.service.relay.ProxyRelayResult;
import org.apache.rocketmq.proxy.service.relay.ProxyRelayService;

public class GrpcChannelManager implements StartAndShutdown {
    private final ProxyRelayService proxyRelayService;
    protected final ConcurrentMap<String /* group */, Map<String, GrpcClientChannel>/* clientId */> groupClientIdChannelMap = new ConcurrentHashMap<>();

    protected final AtomicLong nonceIdGenerator = new AtomicLong(0);
    protected final ConcurrentMap<String /* nonce */, ResultFuture> resultNonceFutureMap = new ConcurrentHashMap<>();

    protected final ScheduledExecutorService scheduledExecutorService = Executors.newSingleThreadScheduledExecutor(
        new ThreadFactoryImpl("GrpcChannelManager_")
    );

    public GrpcChannelManager(ProxyRelayService proxyRelayService) {
        this.proxyRelayService = proxyRelayService;
    }

    protected void init() {
        this.scheduledExecutorService.scheduleAtFixedRate(
            this::scanExpireResultFuture,
            10, 10, TimeUnit.SECONDS
        );
    }

    public GrpcClientChannel createChannel(ProxyContext ctx, String group, String clientId) {
        this.groupClientIdChannelMap.compute(group, (groupKey, clientIdMap) -> {
            if (clientIdMap == null) {
                clientIdMap = new ConcurrentHashMap<>();
            }
            clientIdMap.computeIfAbsent(clientId, clientIdKey -> new GrpcClientChannel(proxyRelayService, this, ctx, group, clientId));
            return clientIdMap;
        });
        return getChannel(group, clientId);
    }

    public GrpcClientChannel getChannel(String group, String clientId) {
        Map<String, GrpcClientChannel> clientIdChannelMap = this.groupClientIdChannelMap.get(group);
        if (clientIdChannelMap == null) {
            return null;
        }
        return clientIdChannelMap.get(clientId);
    }

    public GrpcClientChannel removeChannel(String group, String clientId) {
        AtomicReference<GrpcClientChannel> channelRef = new AtomicReference<>();
        this.groupClientIdChannelMap.computeIfPresent(group, (groupKey, clientIdMap) -> {
            channelRef.set(clientIdMap.remove(clientId));
            if (clientIdMap.isEmpty()) {
                return null;

            }
        }).collect(Collectors.toSet());
    }

    protected HashMap<String, List<AddressableMessageQueue>> buildAddressableMapByBrokerName(
        final Set<AddressableMessageQueue> mqSet) {
        HashMap<String, List<AddressableMessageQueue>> result = new HashMap<>();
        for (AddressableMessageQueue mq : mqSet) {
            List<AddressableMessageQueue> mqs = result.computeIfAbsent(mq.getBrokerName(), k -> new ArrayList<>());
            mqs.add(mq);
        }
        return result;
    }
}
74:    private final Map<String/* clusterName */, Set<String/* brokerName */>> clusterAddrTable;
87:        this.clusterAddrTable = new ConcurrentHashMap<>(32);
116:        clusterInfoSerializeWrapper.setClusterAddrTable(this.clusterAddrTable);
164:            Set<String> brokerNames = this.clusterAddrTable.get(clusterName);
234:            Set<String> brokerNames = this.clusterAddrTable.computeIfAbsent(clusterName, k -> new HashSet<>());
576:                        Set<String> nameSet = this.clusterAddrTable.get(clusterName);
579:                            log.info("unregisterBroker, remove name from clusterAddrTable {}, {}",
584:                                this.clusterAddrTable.remove(clusterName);
585:                                log.info("unregisterBroker, remove cluster from clusterAddrTable {}",
947:                    log.info("clusterAddrTable SIZE: {}", this.clusterAddrTable.size());
54-    private final ExecutorService executorService = Executors.newSingleThreadExecutor(new ThreadFactoryImpl("AutoSwitchHAService_Executor_"));
55-    private final List<Consumer<Set<String>>> syncStateSetChangedListeners = new ArrayList<>();
56-    private final CopyOnWriteArraySet<String> syncStateSet = new CopyOnWriteArraySet<>();
57:    private final ConcurrentHashMap<String, Long> connectionCaughtUpTimeTable = new ConcurrentHashMap<>();
58-    private volatile long confirmOffset = -1;
59-
60-    private String localAddress;
--
204-    public Set<String> maybeShrinkInSyncStateSet() {
205-        final Set<String> newSyncStateSet = getSyncStateSet();
206-        final long haMaxTimeSlaveNotCatchup = this.defaultMessageStore.getMessageStoreConfig().getHaMaxTimeSlaveNotCatchup();
207:        for (Map.Entry<String, Long> next : this.connectionCaughtUpTimeTable.entrySet()) {
208-            final String slaveAddress = next.getKey();
209-            if (newSyncStateSet.contains(slaveAddress)) {
210:                final Long lastCaughtUpTimeMs = this.connectionCaughtUpTimeTable.get(slaveAddress);
211-                if ((System.currentTimeMillis() - lastCaughtUpTimeMs) > haMaxTimeSlaveNotCatchup) {
212-                    newSyncStateSet.remove(slaveAddress);
213-                }
--
237-    }
238-
239-    public void updateConnectionLastCaughtUpTime(final String slaveAddress, final long lastCaughtUpTimeMs) {
240:        long prevTime = this.connectionCaughtUpTimeTable.computeIfAbsent(slaveAddress, k -> 0L);
241:        this.connectionCaughtUpTimeTable.put(slaveAddress, Math.max(prevTime, lastCaughtUpTimeMs));
242-    }
243-
244-    /**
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

package org.apache.rocketmq.common.utils;

import org.junit.Test;

import static org.assertj.core.api.Assertions.assertThat;

public class NameServerAddressUtilsTest {

    private static String endpoint1 = "http://127.0.0.1:9876";
    private static String endpoint2 = "127.0.0.1:9876";
    private static String endpoint3
        = "http://MQ_INST_123456789_BXXUzaee.xxx:80";
    private static String endpoint4 = "MQ_INST_123456789_BXXUzaee.xxx:80";

    @Test
    public void testValidateInstanceEndpoint() {
        assertThat(NameServerAddressUtils.validateInstanceEndpoint(endpoint1)).isEqualTo(false);
        assertThat(NameServerAddressUtils.validateInstanceEndpoint(endpoint2)).isEqualTo(false);
        assertThat(NameServerAddressUtils.validateInstanceEndpoint(endpoint3)).isEqualTo(true);
        assertThat(NameServerAddressUtils.validateInstanceEndpoint(endpoint4)).isEqualTo(true);
    }

    @Test
    public void testParseInstanceIdFromEndpoint() {
        assertThat(NameServerAddressUtils.parseInstanceIdFromEndpoint(endpoint3)).isEqualTo(
            "MQ_INST_123456789_BXXUzaee");
        assertThat(NameServerAddressUtils.parseInstanceIdFromEndpoint(endpoint4)).isEqualTo(
            "MQ_INST_123456789_BXXUzaee");
    }

    @Test
    public void testGetNameSrvAddrFromNamesrvEndpoint() {
        assertThat(NameServerAddressUtils.getNameSrvAddrFromNamesrvEndpoint(endpoint1))
#
# Licensed to the Apache Software Foundation (ASF) under one or more
# contributor license agreements.  See the NOTICE file distributed with
# this work for additional information regarding copyright ownership.
# The ASF licenses this file to You under the Apache License, Version 2.0
# (the "License"); you may not use this file except in compliance with
# the License.  You may obtain a copy of the License at
#
#     http://www.apache.org/licenses/LICENSE-2.0
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# limitations under the License.
#
load("//bazel:GenTestRules.bzl", "GenTestRules")

java_library(
    name = "common",
    srcs = glob(["src/main/java/**/*.java"]),
    visibility = ["//visibility:public"],
    deps = [
        "//remoting",
        "//logging",
        "@maven//:org_apache_commons_commons_lang3",
        "@maven//:commons_validator_commons_validator",
        "@maven//:commons_collections_commons_collections",
        "@maven//:commons_codec_commons_codec",
        "@maven//:com_github_luben_zstd_jni",
        "@maven//:org_lz4_lz4_java",
        "@maven//:com_alibaba_fastjson",
        "@maven//:io_netty_netty_all",
        "@maven//:com_google_guava_guava",
    ],
)

java_library(
    name = "tests",
    srcs = glob(["src/test/java/**/*.java"]),
    visibility = ["//visibility:public"],
    deps = [
        ":common",
        "//remoting",
        "//:test_deps",
        "@maven//:org_apache_commons_commons_lang3",
        "@maven//:io_netty_netty_all",
        "@maven//:com_google_guava_guava",
        "@maven//:com_alibaba_fastjson",
    ],
    resources = glob(["src/test/resources/certs/*.pem"]) + glob(["src/test/resources/certs/*.key"])
)

GenTestRules(
    name = "GeneratedTestRules",
    test_files = glob(["src/test/java/**/*Test.java"]),
    deps = [
        ":tests",
    ],
)

~~~

**Solver note**

~~~
The `store` package can't use the unused `srvutil` helper, and `putIfAbsent` means the function may run more than once under contention. Next I'll check the other call sites and the tests that touch these fields.


~~~

#### 5. bash

~~~
cd /testbed; P=proxy/src/main/java/org/apache/rocketmq/proxy; sed -n 17,45p $P/common/ReceiptHandleGroup.java; echo ----; sed -n 17,56p $P/processor/ReceiptHandleProcessor.java; sed -n 230,250p $P/processor/ReceiptHandleProcessor.java; echo ----; sed -n 17,75p $P/service/channel/ChannelManager.java; echo ----; sed -n 17,42p $P/grpc/v2/channel/GrpcChannelManager.java
~~~

**Result 5**

~~~
exit code 0, 0.2s

package org.apache.rocketmq.proxy.common;

import com.google.common.base.MoreObjects;
import com.google.common.base.Objects;
import java.util.Map;
import java.util.concurrent.CompletableFuture;
import java.util.concurrent.ConcurrentHashMap;
import java.util.concurrent.Semaphore;
import java.util.concurrent.TimeUnit;
import java.util.concurrent.atomic.AtomicReference;
import java.util.function.Function;
import org.apache.rocketmq.proxy.config.ConfigurationManager;

public class ReceiptHandleGroup {
    protected final Map<String /* msgID */, Map<String /* original handle */, HandleData>> receiptHandleMap = new ConcurrentHashMap<>();

    public static class HandleData {
        private final Semaphore semaphore = new Semaphore(1);
        private volatile boolean needRemove = false;
        private volatile MessageReceiptHandle messageReceiptHandle;

        public HandleData(MessageReceiptHandle messageReceiptHandle) {
            this.messageReceiptHandle = messageReceiptHandle;
        }

        public boolean lock(long timeoutMs) {
            try {
                return this.semaphore.tryAcquire(timeoutMs, TimeUnit.MILLISECONDS);
----

package org.apache.rocketmq.proxy.processor;

import com.google.common.base.MoreObjects;
import com.google.common.base.Objects;
import com.google.common.base.Stopwatch;
import java.util.Map;
import java.util.Set;
import java.util.concurrent.CompletableFuture;
import java.util.concurrent.ConcurrentHashMap;
import java.util.concurrent.ConcurrentMap;
import java.util.concurrent.Executors;
import java.util.concurrent.ScheduledExecutorService;
import java.util.concurrent.ThreadPoolExecutor;
import java.util.concurrent.TimeUnit;
import org.apache.rocketmq.broker.client.ClientChannelInfo;
import org.apache.rocketmq.broker.client.ConsumerGroupEvent;
import org.apache.rocketmq.broker.client.ConsumerIdsChangeListener;
import org.apache.rocketmq.client.consumer.AckResult;
import org.apache.rocketmq.client.consumer.AckStatus;
import org.apache.rocketmq.common.ThreadFactoryImpl;
import org.apache.rocketmq.common.constant.LoggerName;
import org.apache.rocketmq.common.consumer.ReceiptHandle;
import org.apache.rocketmq.common.subscription.RetryPolicy;
import org.apache.rocketmq.common.subscription.SubscriptionGroupConfig;
import org.apache.rocketmq.common.thread.ThreadPoolMonitor;
import org.apache.rocketmq.proxy.common.AbstractStartAndShutdown;
import org.apache.rocketmq.proxy.common.MessageReceiptHandle;
import org.apache.rocketmq.proxy.common.ProxyContext;
import org.apache.rocketmq.proxy.common.ProxyException;
import org.apache.rocketmq.proxy.common.ProxyExceptionCode;
import org.apache.rocketmq.proxy.common.ReceiptHandleGroup;
import org.apache.rocketmq.proxy.common.StartAndShutdown;
import org.apache.rocketmq.proxy.common.utils.ExceptionUtils;
import org.apache.rocketmq.proxy.config.ConfigurationManager;
import org.apache.rocketmq.proxy.config.ProxyConfig;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;

public class ReceiptHandleProcessor extends AbstractStartAndShutdown {
    }

    public void addReceiptHandle(String clientID, String group, String msgID, String receiptHandle,
        MessageReceiptHandle messageReceiptHandle) {
        this.addReceiptHandle(new ReceiptHandleGroupKey(clientID, group), msgID, receiptHandle, messageReceiptHandle);
    }

    protected void addReceiptHandle(ReceiptHandleGroupKey key, String msgID, String receiptHandle,
        MessageReceiptHandle messageReceiptHandle) {
        if (key == null) {
            return;
        }
        receiptHandleGroupMap.computeIfAbsent(key,
            k -> new ReceiptHandleGroup()).put(msgID, receiptHandle, messageReceiptHandle);
    }

    public MessageReceiptHandle removeReceiptHandle(String clientID, String group, String msgID, String receiptHandle) {
        return this.removeReceiptHandle(new ReceiptHandleGroupKey(clientID, group), msgID, receiptHandle);
    }

    protected MessageReceiptHandle removeReceiptHandle(ReceiptHandleGroupKey key, String msgID, String receiptHandle) {
----

package org.apache.rocketmq.proxy.service.channel;

import com.google.common.base.Strings;
import java.util.Iterator;
import java.util.Map;
import java.util.concurrent.ConcurrentHashMap;
import java.util.concurrent.ConcurrentMap;
import org.apache.rocketmq.common.constant.LoggerName;
import org.apache.rocketmq.proxy.common.ProxyContext;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;

public class ChannelManager {
    private static final Logger log = LoggerFactory.getLogger(LoggerName.PROXY_LOGGER_NAME);
    private final ConcurrentMap<String, SimpleChannel> clientIdChannelMap = new ConcurrentHashMap<>();

    public SimpleChannel createChannel(ProxyContext context) {
        final String clientId = anonymousChannelId(context);
        if (Strings.isNullOrEmpty(clientId)) {
            log.warn("ClientId is unexpected null or empty");
            return createChannelInner(context);
        }

        SimpleChannel channel = clientIdChannelMap.computeIfAbsent(clientId, k -> createChannelInner(context));
        channel.updateLastAccessTime();
        return channel;
    }

    public SimpleChannel createInvocationChannel(ProxyContext context) {
        final String clientId = anonymousChannelId(InvocationChannel.class.getName(), context);
        final String clientHost = context.getRemoteAddress();
        final String localAddress = context.getLocalAddress();
        if (Strings.isNullOrEmpty(clientId)) {
            log.warn("ClientId is unexpected null or empty");
            return new InvocationChannel(clientHost, localAddress);
        }

        SimpleChannel channel = clientIdChannelMap.computeIfAbsent(clientId, k -> new InvocationChannel(clientHost, localAddress));
        channel.updateLastAccessTime();
        return channel;
    }

    private String anonymousChannelId(ProxyContext context) {
        final String clientHost = context.getRemoteAddress();
        final String localAddress = context.getLocalAddress();
        return clientHost + "@" + localAddress;
    }

    private String anonymousChannelId(String key, ProxyContext context) {
        final String clientHost = context.getRemoteAddress();
        final String localAddress = context.getLocalAddress();
        return key + "@" + clientHost + "@" + localAddress;
    }

    private SimpleChannel createChannelInner(ProxyContext context) {
        return new SimpleChannel(context.getRemoteAddress(), context.getLocalAddress());
    }

----

package org.apache.rocketmq.proxy.grpc.v2.channel;

import java.util.Map;
import java.util.Set;
import java.util.concurrent.CompletableFuture;
import java.util.concurrent.ConcurrentHashMap;
import java.util.concurrent.ConcurrentMap;
import java.util.concurrent.Executors;
import java.util.concurrent.ScheduledExecutorService;
import java.util.concurrent.TimeUnit;
import java.util.concurrent.atomic.AtomicLong;
import java.util.concurrent.atomic.AtomicReference;
import org.apache.rocketmq.common.ThreadFactoryImpl;
import org.apache.rocketmq.common.protocol.ResponseCode;
import org.apache.rocketmq.proxy.common.ProxyContext;
import org.apache.rocketmq.proxy.common.StartAndShutdown;
import org.apache.rocketmq.proxy.config.ConfigurationManager;
import org.apache.rocketmq.proxy.config.ProxyConfig;
import org.apache.rocketmq.proxy.service.relay.ProxyRelayResult;
import org.apache.rocketmq.proxy.service.relay.ProxyRelayService;

public class GrpcChannelManager implements StartAndShutdown {
    private final ProxyRelayService proxyRelayService;
    protected final ConcurrentMap<String /* group */, Map<String, GrpcClientChannel>/* clientId */> groupClientIdChannelMap = new ConcurrentHashMap<>();


~~~

#### 6. bash

~~~
cd /testbed; sed -n 17,95p namesrv/src/main/java/org/apache/rocketmq/namesrv/routeinfo/RouteInfoManager.java; sed -n 228,238p namesrv/src/main/java/org/apache/rocketmq/namesrv/routeinfo/RouteInfoManager.java; sed -n 17,52p store/src/main/java/org/apache/rocketmq/store/ha/autoswitch/AutoSwitchHAService.java; grep -rnE "clusterAddrTable|receiptHandleMap|groupClientIdChannelMap|clientIdChannelMap|receiptHandleGroupMap|connectionCaughtUpTimeTable|QueueOffsetAssigner|setTopicQueueTable|setBatchTopicQueueTable" --include=*.java */src/test; grep -rn "setTopicQueueTable\|setBatchTopicQueueTable" --include=*.java */src/main; grep -n common -A3 namesrv/BUILD.bazel proxy/BUILD.bazel | head -40; ls proxy/src/test/java/org/apache/rocketmq/proxy/service/channel proxy/src/test/java/org/apache/rocketmq/proxy/common proxy/src/test/java/org/apache/rocketmq/proxy/grpc/v2/channel
~~~

**Result 6**

~~~
exit code 2, 0.3s
package org.apache.rocketmq.namesrv.routeinfo;

import com.google.common.collect.Sets;
import io.netty.channel.Channel;
import java.util.ArrayList;
import java.util.Collections;
import java.util.HashMap;
import java.util.HashSet;
import java.util.Iterator;
import java.util.LinkedList;
import java.util.List;
import java.util.Map;
import java.util.Map.Entry;
import java.util.Set;
import java.util.concurrent.ConcurrentHashMap;
import java.util.concurrent.ConcurrentMap;
import java.util.concurrent.locks.ReadWriteLock;
import java.util.concurrent.locks.ReentrantReadWriteLock;
import org.apache.commons.lang3.StringUtils;
import org.apache.rocketmq.common.BrokerAddrInfo;
import org.apache.rocketmq.common.DataVersion;
import org.apache.rocketmq.common.MixAll;
import org.apache.rocketmq.common.TopicConfig;
import org.apache.rocketmq.common.namesrv.NamesrvConfig;
import org.apache.rocketmq.common.protocol.body.BrokerMemberGroup;
import org.apache.rocketmq.common.protocol.header.NotifyMinBrokerIdChangeRequestHeader;
import org.apache.rocketmq.common.protocol.header.namesrv.UnRegisterBrokerRequestHeader;
import org.apache.rocketmq.common.statictopic.TopicQueueMappingInfo;
import org.apache.rocketmq.common.constant.LoggerName;
import org.apache.rocketmq.common.constant.PermName;
import org.apache.rocketmq.common.protocol.RequestCode;
import org.apache.rocketmq.common.protocol.body.TopicConfigAndMappingSerializeWrapper;
import org.apache.rocketmq.common.topic.TopicValidator;
import org.apache.rocketmq.logging.InternalLogger;
import org.apache.rocketmq.logging.InternalLoggerFactory;
import org.apache.rocketmq.common.namesrv.RegisterBrokerResult;
import org.apache.rocketmq.common.protocol.body.ClusterInfo;
import org.apache.rocketmq.common.protocol.body.TopicConfigSerializeWrapper;
import org.apache.rocketmq.common.protocol.body.TopicList;
import org.apache.rocketmq.common.protocol.route.BrokerData;
import org.apache.rocketmq.common.protocol.route.QueueData;
import org.apache.rocketmq.common.protocol.route.TopicRouteData;
import org.apache.rocketmq.common.sysflag.TopicSysFlag;
import org.apache.rocketmq.namesrv.NamesrvController;
import org.apache.rocketmq.remoting.common.RemotingUtil;
import org.apache.rocketmq.remoting.exception.RemotingConnectException;
import org.apache.rocketmq.remoting.exception.RemotingSendRequestException;
import org.apache.rocketmq.remoting.exception.RemotingTimeoutException;
import org.apache.rocketmq.remoting.exception.RemotingTooMuchRequestException;
import org.apache.rocketmq.remoting.protocol.RemotingCommand;

public class RouteInfoManager {
    private static final InternalLogger log = InternalLoggerFactory.getLogger(LoggerName.NAMESRV_LOGGER_NAME);
    private final static long DEFAULT_BROKER_CHANNEL_EXPIRED_TIME = 1000 * 60 * 2;
    private final ReadWriteLock lock = new ReentrantReadWriteLock();
    private final Map<String/* topic */, Map<String, QueueData>> topicQueueTable;
    private final Map<String/* brokerName */, BrokerData> brokerAddrTable;
    private final Map<String/* clusterName */, Set<String/* brokerName */>> clusterAddrTable;
    private final Map<BrokerAddrInfo/* brokerAddr */, BrokerLiveInfo> brokerLiveTable;
    private final Map<BrokerAddrInfo/* brokerAddr */, List<String>/* Filter Server */> filterServerTable;
    private final Map<String/* topic */, Map<String/*brokerName*/, TopicQueueMappingInfo>> topicQueueMappingInfoTable;

    private final BatchUnregistrationService unRegisterService;

    private final NamesrvController namesrvController;
    private final NamesrvConfig namesrvConfig;

    public RouteInfoManager(final NamesrvConfig namesrvConfig, NamesrvController namesrvController) {
        this.topicQueueTable = new ConcurrentHashMap<>(1024);
        this.brokerAddrTable = new ConcurrentHashMap<>(128);
        this.clusterAddrTable = new ConcurrentHashMap<>(32);
        this.brokerLiveTable = new ConcurrentHashMap<>(256);
        this.filterServerTable = new ConcurrentHashMap<>(256);
        this.topicQueueMappingInfoTable = new ConcurrentHashMap<>(1024);
        this.unRegisterService = new BatchUnregistrationService(this, namesrvConfig);
        this.namesrvConfig = namesrvConfig;
        this.namesrvController = namesrvController;
    }

        final Channel channel) {
        RegisterBrokerResult result = new RegisterBrokerResult();
        try {
            this.lock.writeLock().lockInterruptibly();

            //init or update the cluster info
            Set<String> brokerNames = this.clusterAddrTable.computeIfAbsent(clusterName, k -> new HashSet<>());
            brokerNames.add(brokerName);

            boolean registerFirst = false;


package org.apache.rocketmq.store.ha.autoswitch;

import java.io.IOException;
import java.nio.channels.SocketChannel;
import java.util.ArrayList;
import java.util.HashSet;
import java.util.List;
import java.util.Map;
import java.util.Set;
import java.util.concurrent.ConcurrentHashMap;
import java.util.concurrent.CopyOnWriteArraySet;
import java.util.concurrent.ExecutorService;
import java.util.concurrent.Executors;
import java.util.function.Consumer;
import org.apache.rocketmq.common.EpochEntry;
import org.apache.rocketmq.common.ThreadFactoryImpl;
import org.apache.rocketmq.common.constant.LoggerName;
import org.apache.rocketmq.common.protocol.body.HARuntimeInfo;
import org.apache.rocketmq.logging.InternalLogger;
import org.apache.rocketmq.logging.InternalLoggerFactory;
import org.apache.rocketmq.store.DefaultMessageStore;
import org.apache.rocketmq.store.DispatchRequest;
import org.apache.rocketmq.store.SelectMappedBufferResult;
import org.apache.rocketmq.store.config.BrokerRole;
import org.apache.rocketmq.store.config.MessageStoreConfig;
import org.apache.rocketmq.store.ha.DefaultHAService;
import org.apache.rocketmq.store.ha.GroupTransferService;
import org.apache.rocketmq.store.ha.HAClient;
import org.apache.rocketmq.store.ha.HAConnection;
import org.apache.rocketmq.store.ha.HAConnectionStateNotificationService;

/**
 * SwitchAble ha service, support switch role to master or slave.
 */
public class AutoSwitchHAService extends DefaultHAService {
common/src/test/java/org/apache/rocketmq/common/protocol/ClusterInfoTest.java:75:        HashMap<String, Set<String>> clusterAddrTable = new HashMap<String, Set<String>>();
common/src/test/java/org/apache/rocketmq/common/protocol/ClusterInfoTest.java:92:        clusterAddrTable.put("DEFAULT_CLUSTER", brokerNames);
common/src/test/java/org/apache/rocketmq/common/protocol/ClusterInfoTest.java:95:        clusterInfo.setClusterAddrTable(clusterAddrTable);
namesrv/src/test/java/org/apache/rocketmq/namesrv/routeinfo/RouteInfoManagerStaticRegisterTest.java:73:        Map<String, Set<String>> clusterAddrTable = clusterInfo.getClusterAddrTable();
namesrv/src/test/java/org/apache/rocketmq/namesrv/routeinfo/RouteInfoManagerStaticRegisterTest.java:75:        assertEquals(1, clusterAddrTable.size());
namesrv/src/test/java/org/apache/rocketmq/namesrv/routeinfo/RouteInfoManagerStaticRegisterTest.java:76:        assertEquals(cluster.getAllBrokerName(), clusterAddrTable.get(clusterName));
proxy/src/test/java/org/apache/rocketmq/proxy/processor/ReceiptHandleProcessorTest.java:156:                ReceiptHandleGroup receiptHandleGroup = receiptHandleProcessor.receiptHandleGroupMap.values().stream().findFirst().get();
proxy/src/test/java/org/apache/rocketmq/proxy/processor/ReceiptHandleProcessorTest.java:182:                ReceiptHandleGroup receiptHandleGroup = receiptHandleProcessor.receiptHandleGroupMap.values().stream().findFirst().get();
proxy/src/test/java/org/apache/rocketmq/proxy/processor/ReceiptHandleProcessorTest.java:239:                ReceiptHandleGroup receiptHandleGroup = receiptHandleProcessor.receiptHandleGroupMap.values().stream().findFirst().get();
proxy/src/test/java/org/apache/rocketmq/proxy/processor/ReceiptHandleProcessorTest.java:276:        ReceiptHandleGroup receiptHandleGroup = receiptHandleProcessor.receiptHandleGroupMap.values().stream().findFirst().get();
proxy/src/test/java/org/apache/rocketmq/proxy/processor/ReceiptHandleProcessorTest.java:305:                ReceiptHandleGroup receiptHandleGroup = receiptHandleProcessor.receiptHandleGroupMap.values().stream().findFirst().get();
proxy/src/test/java/org/apache/rocketmq/proxy/processor/ReceiptHandleProcessorTest.java:376:        assertTrue(receiptHandleProcessor.receiptHandleGroupMap.isEmpty());
tools/src/test/java/org/apache/rocketmq/tools/command/message/QueryMsgByUniqueKeySubCommandTest.java:156:        HashMap<String, Set<String>> clusterAddrTable = new HashMap<String, Set<String>>();
tools/src/test/java/org/apache/rocketmq/tools/command/message/QueryMsgByUniqueKeySubCommandTest.java:159:        clusterAddrTable.put("key", addrSet);
tools/src/test/java/org/apache/rocketmq/tools/command/message/QueryMsgByUniqueKeySubCommandTest.java:160:        clusterInfo.setClusterAddrTable(clusterAddrTable);
tools/src/test/java/org/apache/rocketmq/tools/command/CommandUtilTest.java:69:        HashMap<String, Set<String>> clusterAddrTable = new HashMap<>();
tools/src/test/java/org/apache/rocketmq/tools/command/CommandUtilTest.java:81:        clusterAddrTable.put("default-cluster", brokerSet);
tools/src/test/java/org/apache/rocketmq/tools/command/CommandUtilTest.java:83:        clusterInfo.setClusterAddrTable(clusterAddrTable);
store/src/main/java/org/apache/rocketmq/store/queue/ConsumeQueueStore.java:303:    public void setTopicQueueTable(ConcurrentMap<String, Long> topicQueueTable) {
store/src/main/java/org/apache/rocketmq/store/queue/ConsumeQueueStore.java:304:        this.queueOffsetAssigner.setTopicQueueTable(topicQueueTable);
store/src/main/java/org/apache/rocketmq/store/queue/ConsumeQueueStore.java:311:    public void setBatchTopicQueueTable(ConcurrentMap<String, Long> batchTopicQueueTable) {
store/src/main/java/org/apache/rocketmq/store/queue/ConsumeQueueStore.java:312:        this.queueOffsetAssigner.setBatchTopicQueueTable(batchTopicQueueTable);
store/src/main/java/org/apache/rocketmq/store/queue/ConsumeQueueStore.java:404:        this.setTopicQueueTable(cqOffsetTable);
store/src/main/java/org/apache/rocketmq/store/queue/ConsumeQueueStore.java:405:        this.setBatchTopicQueueTable(bcqOffsetTable);
store/src/main/java/org/apache/rocketmq/store/queue/QueueOffsetAssigner.java:81:    public void setTopicQueueTable(ConcurrentMap<String, Long> topicQueueTable) {
store/src/main/java/org/apache/rocketmq/store/queue/QueueOffsetAssigner.java:89:    public void setBatchTopicQueueTable(ConcurrentMap<String, Long> batchTopicQueueTable) {
store/src/main/java/org/apache/rocketmq/store/DefaultMessageStore.java:1407:            this.consumeQueueStore.setTopicQueueTable(newMap);
namesrv/BUILD.bazel:29:        "//common",
namesrv/BUILD.bazel-30-        "//controller",
namesrv/BUILD.bazel:31:        "@maven//:org_apache_commons_commons_lang3",
namesrv/BUILD.bazel:32:        "@maven//:commons_validator_commons_validator",
namesrv/BUILD.bazel-33-        "@maven//:com_github_luben_zstd_jni",
namesrv/BUILD.bazel-34-        "@maven//:org_lz4_lz4_java",
namesrv/BUILD.bazel-35-        "@maven//:com_alibaba_fastjson",
--
namesrv/BUILD.bazel:41:        "@maven//:commons_cli_commons_cli",
namesrv/BUILD.bazel-42-        "@maven//:com_google_guava_guava",
namesrv/BUILD.bazel-43-    ],
namesrv/BUILD.bazel-44-)
--
namesrv/BUILD.bazel:57:        "//common",
namesrv/BUILD.bazel-58-        "//:test_deps",
namesrv/BUILD.bazel:59:        "@maven//:org_apache_commons_commons_lang3",
namesrv/BUILD.bazel:60:        "@maven//:commons_cli_commons_cli",
namesrv/BUILD.bazel-61-        "@maven//:io_netty_netty_all",
namesrv/BUILD.bazel-62-        "@maven//:com_google_guava_guava",
namesrv/BUILD.bazel-63-        "@maven//:com_alibaba_fastjson",
--
proxy/BUILD.bazel:26:        "//common",
proxy/BUILD.bazel-27-        "//client",
proxy/BUILD.bazel-28-        "//broker",
proxy/BUILD.bazel-29-        "//acl",
--
proxy/BUILD.bazel:31:        "@maven//:org_apache_commons_commons_lang3",
proxy/BUILD.bazel:32:        "@maven//:commons_validator_commons_validator",
proxy/BUILD.bazel:33:        "@maven//:commons_collections_commons_collections",
proxy/BUILD.bazel:34:        "@maven//:commons_codec_commons_codec",
proxy/BUILD.bazel-35-        "@maven//:com_github_luben_zstd_jni",
proxy/BUILD.bazel-36-        "@maven//:org_lz4_lz4_java",
proxy/BUILD.bazel-37-        "@maven//:com_alibaba_fastjson",
--
proxy/BUILD.bazel:65:        "//common",
proxy/BUILD.bazel-66-        "//:test_deps",
proxy/BUILD.bazel-67-        "@maven//:org_apache_rocketmq_rocketmq_proto",
proxy/BUILD.bazel:68:        "@maven//:org_apache_commons_commons_lang3",
proxy/BUILD.bazel-69-        "@maven//:org_slf4j_slf4j_api",
proxy/BUILD.bazel-70-        "@maven//:ch_qos_logback_logback_core",
ls: cannot access 'proxy/src/test/java/org/apache/rocketmq/proxy/service/channel': No such file or directory
ls: cannot access 'proxy/src/test/java/org/apache/rocketmq/proxy/grpc/v2/channel': No such file or directory
proxy/src/test/java/org/apache/rocketmq/proxy/common:
ReceiptHandleGroupTest.java
utils

~~~

**Assistant**

~~~
Tests first: the shared helper in `common` (named `*Utils`, like its siblings), the existing `srvutil` helper, and `QueueOffsetAssigner`, the class the issue names.
~~~

#### 7. create

~~~
{
 "path": "common/src/test/java/org/apache/rocketmq/common/utils/ConcurrentHashMapUtilsTest.java",
 "content": "/*\n * Licensed to the Apache Software Foundation (ASF) under one or more\n * contributor license agreements.  See the NOTICE file distributed with\n * this work for additional information regarding copyright ownership.\n * The ASF licenses this file to You under the Apache License, Version 2.0\n * (the \"License\"); you may not use this file except in compliance with\n * the License.  You may obtain a copy of the License at\n *\n *     http://www.apache.org/licenses/LICENSE-2.0\n *\n * Unless required by applicable law or agreed to in writing, software\n * distributed under the License is distributed on an \"AS IS\" BASIS,\n * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.\n * See the License for the specific language governing permissions and\n * limitations under the License.\n */\n\npackage org.apache.rocketmq.common.utils;\n\nimport java.util.concurrent.ConcurrentHashMap;\nimport java.util.concurrent.ConcurrentMap;\nimport java.util.concurrent.CountDownLatch;\nimport java.util.concurrent.ExecutorService;\nimport java.util.concurrent.Executors;\nimport java.util.concurrent.TimeUnit;\nimport java.util.concurrent.atomic.AtomicInteger;\nimport java.util.function.Function;\nimport org.junit.Test;\n\nimport static org.assertj.core.api.Assertions.assertThat;\nimport static org.assertj.core.api.Assertions.assertThatThrownBy;\n\npublic class ConcurrentHashMapUtilsTest {\n\n    private static final String KEY = \"mxsm\";\n\n    @Test\n    public void testComputeIfAbsent() {\n        ConcurrentMap<String, Object> map = new ConcurrentHashMap<>();\n        assertThat(ConcurrentHashMapUtils.computeIfAbsent(map, KEY, key -> 1)).isEqualTo(1);\n        assertThat(map.get(KEY)).isEqualTo(1);\n\n        assertThat(ConcurrentHashMapUtils.computeIfAbsent(map, KEY, key -> 2)).isEqualTo(1);\n        assertThat(map).hasSize(1);\n    }\n\n    @Test\n    public void testComputeIfAbsentDoesNotLockWhenPresent() {\n        AtomicInteger computeTimes = new AtomicInteger();\n        ConcurrentMap<String, Integer> map = new ConcurrentHashMap<String, Integer>() {\n            @Override\n            public Integer computeIfAbsent(String key, Function<? super String, ? extends Integer> func) {\n                computeTimes.incrementAndGet();\n                return super.computeIfAbsent(key, func);\n            }\n        };\n        for (int i = 0; i < 10; i++) {\n            assertThat(ConcurrentHashMapUtils.computeIfAbsent(map, KEY, key -> 1)).isEqualTo(1);\n        }\n        assertThat(computeTimes.get()).isEqualTo(1);\n    }\n\n    @Test\n    public void testComputeIfAbsentNullResult() {\n        ConcurrentMap<String, Object> map = new ConcurrentHashMap<>();\n        assertThat(ConcurrentHashMapUtils.computeIfAbsent(map, KEY, key -> null)).isNull();\n        assertThat(map).isEmpty();\n    }\n\n    @Test\n    public void testComputeIfAbsentNullArguments() {\n        ConcurrentMap<String, Object> map = new ConcurrentHashMap<>();\n        map.put(KEY, 1);\n        assertThatThrownBy(() -> ConcurrentHashMapUtils.computeIfAbsent(map, null, key -> 1))\n            .isInstanceOf(NullPointerException.class);\n        assertThatThrownBy(() -> ConcurrentHashMapUtils.computeIfAbsent(map, KEY, null))\n            .isInstanceOf(NullPointerException.class);\n    }\n\n    @Test\n    public void testComputeIfAbsentAppliesFunctionOnce() throws Exception {\n        int threads = 8;\n        ConcurrentMap<String, Object> map = new ConcurrentHashMap<>();\n        AtomicInteger applyTimes = new AtomicInteger();\n        CountDownLatch start = new CountDownLatch(1);\n        ExecutorService executor = Executors.newFixedThreadPool(threads);\n        try {\n            for (int i = 0; i < threads; i++) {\n                executor.submit(() -> {\n                    start.await();\n                    return ConcurrentHashMapUtils.computeIfAbsent(map, KEY, key -> {\n                        applyTimes.incrementAndGet();\n                        try {\n                            Thread.sleep(50);\n                        } catch (InterruptedException e) {\n                            Thread.currentThread().interrupt();\n                        }\n                        return new Object();\n                    });\n                });\n            }\n            start.countDown();\n        } finally {\n            executor.shutdown();\n        }\n        assertThat(executor.awaitTermination(10, TimeUnit.SECONDS)).isTrue();\n        assertThat(applyTimes.get()).isEqualTo(1);\n    }\n}\n"
}
~~~

**Result 7**

~~~
Created common/src/test/java/org/apache/rocketmq/common/utils/ConcurrentHashMapUtilsTest.java. (A test file: usable by your checks, left out of the patch.)
~~~

#### 8. create

~~~
{
 "path": "srvutil/src/test/java/org/apache/rocketmq/srvutil/ConcurrentHashMapUtilTest.java",
 "content": "/*\n * Licensed to the Apache Software Foundation (ASF) under one or more\n * contributor license agreements.  See the NOTICE file distributed with\n * this work for additional information regarding copyright ownership.\n * The ASF licenses this file to You under the Apache License, Version 2.0\n * (the \"License\"); you may not use this file except in compliance with\n * the License.  You may obtain a copy of the License at\n *\n *     http://www.apache.org/licenses/LICENSE-2.0\n *\n * Unless required by applicable law or agreed to in writing, software\n * distributed under the License is distributed on an \"AS IS\" BASIS,\n * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.\n * See the License for the specific language governing permissions and\n * limitations under the License.\n */\npackage org.apache.rocketmq.srvutil;\n\nimport java.util.concurrent.ConcurrentHashMap;\nimport org.junit.Test;\n\nimport static org.assertj.core.api.Assertions.assertThat;\n\npublic class ConcurrentHashMapUtilTest {\n\n    @Test\n    public void testComputeIfAbsent() {\n        ConcurrentHashMap<String, String> map = new ConcurrentHashMap<>();\n        map.put(\"123\", \"1111\");\n        assertThat(ConcurrentHashMapUtil.computeIfAbsent(map, \"123\", k -> \"234\")).isEqualTo(\"1111\");\n        assertThat(ConcurrentHashMapUtil.computeIfAbsent(map, \"1232\", k -> \"2342\")).isEqualTo(\"2342\");\n        assertThat(ConcurrentHashMapUtil.computeIfAbsent(map, \"absent\", k -> null)).isNull();\n        assertThat(map).hasSize(2);\n    }\n}\n"
}
~~~

**Result 8**

~~~
Created srvutil/src/test/java/org/apache/rocketmq/srvutil/ConcurrentHashMapUtilTest.java. (A test file: usable by your checks, left out of the patch.)
~~~

#### 9. create

~~~
{
 "path": "store/src/test/java/org/apache/rocketmq/store/queue/QueueOffsetAssignerTest.java",
 "content": "/*\n * Licensed to the Apache Software Foundation (ASF) under one or more\n * contributor license agreements.  See the NOTICE file distributed with\n * this work for additional information regarding copyright ownership.\n * The ASF licenses this file to You under the Apache License, Version 2.0\n * (the \"License\"); you may not use this file except in compliance with\n * the License.  You may obtain a copy of the License at\n *\n *     http://www.apache.org/licenses/LICENSE-2.0\n *\n * Unless required by applicable law or agreed to in writing, software\n * distributed under the License is distributed on an \"AS IS\" BASIS,\n * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.\n * See the License for the specific language governing permissions and\n * limitations under the License.\n */\n\npackage org.apache.rocketmq.store.queue;\n\nimport java.util.concurrent.ConcurrentHashMap;\nimport java.util.function.Function;\nimport org.junit.Test;\n\nimport static org.assertj.core.api.Assertions.assertThat;\n\npublic class QueueOffsetAssignerTest {\n\n    private static final String KEY = \"topic-0\";\n\n    private final QueueOffsetAssigner assigner = new QueueOffsetAssigner();\n\n    @Test\n    public void testAssignQueueOffset() {\n        assertThat(assigner.assignQueueOffset(KEY, (short) 1)).isEqualTo(0);\n        assertThat(assigner.assignQueueOffset(KEY, (short) 3)).isEqualTo(1);\n        assertThat(assigner.currentQueueOffset(KEY)).isEqualTo(4);\n\n        assigner.updateQueueOffset(KEY, 10);\n        assertThat(assigner.assignQueueOffset(KEY, (short) 1)).isEqualTo(10);\n\n        assigner.remove(\"topic\", 0);\n        assertThat(assigner.assignQueueOffset(KEY, (short) 1)).isEqualTo(0);\n    }\n\n    @Test\n    public void testAssignBatchQueueOffset() {\n        assertThat(assigner.assignBatchQueueOffset(KEY, (short) 2)).isEqualTo(0);\n        assertThat(assigner.assignBatchQueueOffset(KEY, (short) 3)).isEqualTo(2);\n        assertThat(assigner.currentBatchQueueOffset(KEY)).isEqualTo(5);\n    }\n\n    @Test\n    public void testAssignLmqOffset() {\n        assertThat(assigner.assignLmqOffset(KEY, (short) 1)).isEqualTo(0);\n        assertThat(assigner.assignLmqOffset(KEY, (short) 1)).isEqualTo(1);\n        assertThat(assigner.currentLmqOffset(KEY)).isEqualTo(2);\n    }\n\n    @Test\n    public void testAssignExistingQueueDoesNotCompute() {\n        assigner.setTopicQueueTable(new NoComputeMap());\n        assigner.setBatchTopicQueueTable(new NoComputeMap());\n\n        assertThat(assigner.assignQueueOffset(KEY, (short) 1)).isEqualTo(5);\n        assertThat(assigner.assignBatchQueueOffset(KEY, (short) 1)).isEqualTo(5);\n    }\n\n    private static class NoComputeMap extends ConcurrentHashMap<String, Long> {\n        NoComputeMap() {\n            put(KEY, 5L);\n        }\n\n        @Override\n        public Long computeIfAbsent(String key, Function<? super String, ? extends Long> func) {\n            throw new AssertionError(\"computeIfAbsent locks the bin on JDK 8 even if the key is present\");\n        }\n    }\n}\n"
}
~~~

**Result 9**

~~~
Created store/src/test/java/org/apache/rocketmq/store/queue/QueueOffsetAssignerTest.java. (A test file: usable by your checks, left out of the patch.)
~~~

#### 10. bash

~~~
{
 "command": "cd /testbed; mvn -o -q -pl store -am -DfailIfNoTests=false -Dtest=QueueOffsetAssignerTest test -Dmaven.test.failure.ignore 2>&1 | tail -40",
 "timeout_s": 900
}
~~~

**Result 10**

~~~
exit code 0, 41.4s
  symbol:   variable ConcurrentHashMapUtils
  location: class org.apache.rocketmq.common.utils.ConcurrentHashMapUtilsTest
[ERROR] /testbed/common/src/test/java/org/apache/rocketmq/common/utils/ConcurrentHashMapUtilsTest.java:[76,34] cannot find symbol
  symbol:   variable ConcurrentHashMapUtils
  location: class org.apache.rocketmq.common.utils.ConcurrentHashMapUtilsTest
[ERROR] /testbed/common/src/test/java/org/apache/rocketmq/common/utils/ConcurrentHashMapUtilsTest.java:[91,28] cannot find symbol
  symbol:   variable ConcurrentHashMapUtils
  location: class org.apache.rocketmq.common.utils.ConcurrentHashMapUtilsTest
[ERROR] Failed to execute goal org.apache.maven.plugins:maven-compiler-plugin:3.5.1:testCompile (default-testCompile) on project rocketmq-common: Compilation failure: Compilation failure:
[ERROR] /testbed/common/src/test/java/org/apache/rocketmq/common/utils/ConcurrentHashMapUtilsTest.java:[40,20] cannot find symbol
[ERROR]   symbol:   variable ConcurrentHashMapUtils
[ERROR]   location: class org.apache.rocketmq.common.utils.ConcurrentHashMapUtilsTest
[ERROR] /testbed/common/src/test/java/org/apache/rocketmq/common/utils/ConcurrentHashMapUtilsTest.java:[43,20] cannot find symbol
[ERROR]   symbol:   variable ConcurrentHashMapUtils
[ERROR]   location: class org.apache.rocketmq.common.utils.ConcurrentHashMapUtilsTest
[ERROR] /testbed/common/src/test/java/org/apache/rocketmq/common/utils/ConcurrentHashMapUtilsTest.java:[58,24] cannot find symbol
[ERROR]   symbol:   variable ConcurrentHashMapUtils
[ERROR]   location: class org.apache.rocketmq.common.utils.ConcurrentHashMapUtilsTest
[ERROR] /testbed/common/src/test/java/org/apache/rocketmq/common/utils/ConcurrentHashMapUtilsTest.java:[66,20] cannot find symbol
[ERROR]   symbol:   variable ConcurrentHashMapUtils
[ERROR]   location: class org.apache.rocketmq.common.utils.ConcurrentHashMapUtilsTest
[ERROR] /testbed/common/src/test/java/org/apache/rocketmq/common/utils/ConcurrentHashMapUtilsTest.java:[74,34] cannot find symbol
[ERROR]   symbol:   variable ConcurrentHashMapUtils
[ERROR]   location: class org.apache.rocketmq.common.utils.ConcurrentHashMapUtilsTest
[ERROR] /testbed/common/src/test/java/org/apache/rocketmq/common/utils/ConcurrentHashMapUtilsTest.java:[76,34] cannot find symbol
[ERROR]   symbol:   variable ConcurrentHashMapUtils
[ERROR]   location: class org.apache.rocketmq.common.utils.ConcurrentHashMapUtilsTest
[ERROR] /testbed/common/src/test/java/org/apache/rocketmq/common/utils/ConcurrentHashMapUtilsTest.java:[91,28] cannot find symbol
[ERROR]   symbol:   variable ConcurrentHashMapUtils
[ERROR]   location: class org.apache.rocketmq.common.utils.ConcurrentHashMapUtilsTest
[ERROR] -> [Help 1]
[ERROR]
[ERROR] To see the full stack trace of the errors, re-run Maven with the -e switch.
[ERROR] Re-run Maven using the -X switch to enable full debug logging.
[ERROR]
[ERROR] For more information about the errors and possible solutions, please read the following articles:
[ERROR] [Help 1] http://cwiki.apache.org/confluence/display/MAVEN/MojoFailureException
[ERROR]
[ERROR] After correcting the problems, you can resume the build with the command
[ERROR]   mvn <args> -rf :rocketmq-common

~~~

**Assistant**

~~~
The helper is missing, as expected. I'll add it on its own first, so the store test can fail for the issue's actual reason before I change `QueueOffsetAssigner`.
~~~

#### 11. create

~~~
{
 "path": "common/src/main/java/org/apache/rocketmq/common/utils/ConcurrentHashMapUtils.java",
 "content": "/*\n * Licensed to the Apache Software Foundation (ASF) under one or more\n * contributor license agreements.  See the NOTICE file distributed with\n * this work for additional information regarding copyright ownership.\n * The ASF licenses this file to You under the Apache License, Version 2.0\n * (the \"License\"); you may not use this file except in compliance with\n * the License.  You may obtain a copy of the License at\n *\n *     http://www.apache.org/licenses/LICENSE-2.0\n *\n * Unless required by applicable law or agreed to in writing, software\n * distributed under the License is distributed on an \"AS IS\" BASIS,\n * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.\n * See the License for the specific language governing permissions and\n * limitations under the License.\n */\n\npackage org.apache.rocketmq.common.utils;\n\nimport java.util.Objects;\nimport java.util.concurrent.ConcurrentMap;\nimport java.util.function.Function;\n\npublic class ConcurrentHashMapUtils {\n\n    private ConcurrentHashMapUtils() {\n    }\n\n    /**\n     * Same contract as {@link ConcurrentMap#computeIfAbsent(Object, Function)}, but reads the value without locking\n     * first. On Java 8, ConcurrentHashMap.computeIfAbsent locks the bin even if the key is already present, which causes\n     * heavy contention on hot keys.\n     *\n     * @see <a href=\"https://bugs.openjdk.org/browse/JDK-8161372\">https://bugs.openjdk.org/browse/JDK-8161372</a>\n     */\n    public static <K, V> V computeIfAbsent(ConcurrentMap<K, V> map, K key, Function<? super K, ? extends V> func) {\n        Objects.requireNonNull(func);\n        V value = map.get(key);\n        if (value == null) {\n            value = map.computeIfAbsent(key, func);\n        }\n        return value;\n    }\n}\n"
}
~~~

**Result 11**

~~~
Created common/src/main/java/org/apache/rocketmq/common/utils/ConcurrentHashMapUtils.java.
~~~

#### 12. bash

~~~
{
 "command": "cd /testbed; mvn -o -q -pl store -am -DfailIfNoTests=false -Dtest='QueueOffsetAssignerTest,ConcurrentHashMapUtilsTest' test 2>&1 | grep -v \"^\\s*at \" | tail -30",
 "timeout_s": 900
}
~~~

**Result 12**

~~~
exit code 0, 66.2s

-------------------------------------------------------
 T E S T S
-------------------------------------------------------
Running org.apache.rocketmq.store.queue.QueueOffsetAssignerTest
Tests run: 2, Failures: 1, Errors: 0, Skipped: 1, Time elapsed: 0.825 sec <<< FAILURE! - in org.apache.rocketmq.store.queue.QueueOffsetAssignerTest
testAssignExistingQueueDoesNotCompute(org.apache.rocketmq.store.queue.QueueOffsetAssignerTest)  Time elapsed: 0.581 sec  <<< FAILURE!
java.lang.AssertionError: computeIfAbsent locks the bin on JDK 8 even if the key is present


Results :

Failed tests:
  QueueOffsetAssignerTest.testAssignExistingQueueDoesNotCompute:64 computeIfAbsent locks the bin on JDK 8 even if the key is present

Tests run: 2, Failures: 1, Errors: 0, Skipped: 1

[ERROR] Failed to execute goal org.apache.maven.plugins:maven-surefire-plugin:2.19.1:test (default-test) on project rocketmq-store: There are test failures.
[ERROR]
[ERROR] Please refer to /testbed/store/target/surefire-reports for the individual test results.
[ERROR] -> [Help 1]
[ERROR]
[ERROR] To see the full stack trace of the errors, re-run Maven with the -e switch.
[ERROR] Re-run Maven using the -X switch to enable full debug logging.
[ERROR]
[ERROR] For more information about the errors and possible solutions, please read the following articles:
[ERROR] [Help 1] http://cwiki.apache.org/confluence/display/MAVEN/MojoFailureException
[ERROR]
[ERROR] After correcting the problems, you can resume the build with the command
[ERROR]   mvn <args> -rf :rocketmq-store

~~~

**Solver note**

~~~
The store test now fails for the expected reason, and I'm applying the helper to every ConcurrentHashMap call site next. The plain HashMap uses in ConsumerProcessor and LocalMessageService aren't affected.


~~~

#### 13. edit

~~~
{
 "path": "store/src/main/java/org/apache/rocketmq/store/queue/QueueOffsetAssigner.java",
 "old": "this.topicQueueTable.computeIfAbsent(topicQueueKey, ",
 "new": "ConcurrentHashMapUtils.computeIfAbsent(this.topicQueueTable, topicQueueKey, "
}
~~~

**Result 13**

~~~
Edited store/src/main/java/org/apache/rocketmq/store/queue/QueueOffsetAssigner.java (1 replacement(s)).
~~~

#### 14. edit

~~~
{
 "path": "store/src/main/java/org/apache/rocketmq/store/queue/QueueOffsetAssigner.java",
 "old": "this.batchTopicQueueTable.computeIfAbsent(topicQueueKey, ",
 "new": "ConcurrentHashMapUtils.computeIfAbsent(this.batchTopicQueueTable, topicQueueKey, "
}
~~~

**Result 14**

~~~
Edited store/src/main/java/org/apache/rocketmq/store/queue/QueueOffsetAssigner.java (1 replacement(s)).
~~~

#### 15. edit

~~~
{
 "path": "store/src/main/java/org/apache/rocketmq/store/queue/QueueOffsetAssigner.java",
 "old": "this.lmqTopicQueueTable.computeIfAbsent(topicQueueKey, ",
 "new": "ConcurrentHashMapUtils.computeIfAbsent(this.lmqTopicQueueTable, topicQueueKey, "
}
~~~

**Result 15**

~~~
Edited store/src/main/java/org/apache/rocketmq/store/queue/QueueOffsetAssigner.java (1 replacement(s)).
~~~

#### 16. edit

~~~
{
 "path": "store/src/main/java/org/apache/rocketmq/store/queue/QueueOffsetAssigner.java",
 "old": "import org.apache.rocketmq.common.constant.LoggerName;\n",
 "new": "import org.apache.rocketmq.common.constant.LoggerName;\nimport org.apache.rocketmq.common.utils.ConcurrentHashMapUtils;\n"
}
~~~

**Result 16**

~~~
Edited store/src/main/java/org/apache/rocketmq/store/queue/QueueOffsetAssigner.java (1 replacement(s)).
~~~

#### 17. edit

~~~
{
 "path": "store/src/main/java/org/apache/rocketmq/store/ha/autoswitch/AutoSwitchHAService.java",
 "old": "this.connectionCaughtUpTimeTable.computeIfAbsent(slaveAddress, ",
 "new": "ConcurrentHashMapUtils.computeIfAbsent(this.connectionCaughtUpTimeTable, slaveAddress, "
}
~~~

**Result 17**

~~~
Edited store/src/main/java/org/apache/rocketmq/store/ha/autoswitch/AutoSwitchHAService.java (1 replacement(s)).
~~~

#### 18. edit

~~~
{
 "path": "store/src/main/java/org/apache/rocketmq/store/ha/autoswitch/AutoSwitchHAService.java",
 "old": "import org.apache.rocketmq.common.protocol.body.HARuntimeInfo;\n",
 "new": "import org.apache.rocketmq.common.protocol.body.HARuntimeInfo;\nimport org.apache.rocketmq.common.utils.ConcurrentHashMapUtils;\n"
}
~~~

**Result 18**

~~~
Edited store/src/main/java/org/apache/rocketmq/store/ha/autoswitch/AutoSwitchHAService.java (1 replacement(s)).
~~~

#### 19. edit

~~~
{
 "path": "namesrv/src/main/java/org/apache/rocketmq/namesrv/routeinfo/RouteInfoManager.java",
 "old": "this.clusterAddrTable.computeIfAbsent(clusterName, ",
 "new": "ConcurrentHashMapUtils.computeIfAbsent(this.clusterAddrTable, clusterName, "
}
~~~

**Result 19**

~~~
Edited namesrv/src/main/java/org/apache/rocketmq/namesrv/routeinfo/RouteInfoManager.java (1 replacement(s)).
~~~

#### 20. edit

~~~
{
 "path": "namesrv/src/main/java/org/apache/rocketmq/namesrv/routeinfo/RouteInfoManager.java",
 "old": "    private final Map<String/* clusterName */, ",
 "new": "    private final ConcurrentMap<String/* clusterName */, "
}
~~~

**Result 20**

~~~
Edited namesrv/src/main/java/org/apache/rocketmq/namesrv/routeinfo/RouteInfoManager.java (1 replacement(s)).
~~~

#### 21. edit

~~~
{
 "path": "namesrv/src/main/java/org/apache/rocketmq/namesrv/routeinfo/RouteInfoManager.java",
 "old": "import org.apache.rocketmq.common.topic.TopicValidator;\n",
 "new": "import org.apache.rocketmq.common.topic.TopicValidator;\nimport org.apache.rocketmq.common.utils.ConcurrentHashMapUtils;\n"
}
~~~

**Result 21**

~~~
Edited namesrv/src/main/java/org/apache/rocketmq/namesrv/routeinfo/RouteInfoManager.java (1 replacement(s)).
~~~

#### 22. edit

~~~
{
 "path": "proxy/src/main/java/org/apache/rocketmq/proxy/common/ReceiptHandleGroup.java",
 "old": "receiptHandleMap.computeIfAbsent(msgID, ",
 "new": "ConcurrentHashMapUtils.computeIfAbsent(this.receiptHandleMap, msgID, "
}
~~~

**Result 22**

~~~
Edited proxy/src/main/java/org/apache/rocketmq/proxy/common/ReceiptHandleGroup.java (1 replacement(s)).
~~~

#### 23. edit

~~~
{
 "path": "proxy/src/main/java/org/apache/rocketmq/proxy/common/ReceiptHandleGroup.java",
 "old": "    protected final Map<String /* msgID */, ",
 "new": "    protected final ConcurrentMap<String /* msgID */, "
}
~~~

**Result 23**

~~~
Edited proxy/src/main/java/org/apache/rocketmq/proxy/common/ReceiptHandleGroup.java (1 replacement(s)).
~~~

#### 24. edit

~~~
{
 "path": "proxy/src/main/java/org/apache/rocketmq/proxy/common/ReceiptHandleGroup.java",
 "old": "import java.util.concurrent.Semaphore;\n",
 "new": "import java.util.concurrent.ConcurrentMap;\nimport java.util.concurrent.Semaphore;\n"
}
~~~

**Result 24**

~~~
Edited proxy/src/main/java/org/apache/rocketmq/proxy/common/ReceiptHandleGroup.java (1 replacement(s)).
~~~

#### 25. edit

~~~
{
 "path": "proxy/src/main/java/org/apache/rocketmq/proxy/common/ReceiptHandleGroup.java",
 "old": "import org.apache.rocketmq.proxy.config.ConfigurationManager;\n",
 "new": "import org.apache.rocketmq.common.utils.ConcurrentHashMapUtils;\nimport org.apache.rocketmq.proxy.config.ConfigurationManager;\n"
}
~~~

**Result 25**

~~~
Edited proxy/src/main/java/org/apache/rocketmq/proxy/common/ReceiptHandleGroup.java (1 replacement(s)).
~~~

#### 26. edit

~~~
{
 "path": "proxy/src/main/java/org/apache/rocketmq/proxy/processor/ReceiptHandleProcessor.java",
 "old": "        receiptHandleGroupMap.computeIfAbsent(key,",
 "new": "        ConcurrentHashMapUtils.computeIfAbsent(this.receiptHandleGroupMap, key,"
}
~~~

**Result 26**

~~~
Edited proxy/src/main/java/org/apache/rocketmq/proxy/processor/ReceiptHandleProcessor.java (1 replacement(s)).
~~~

#### 27. edit

~~~
{
 "path": "proxy/src/main/java/org/apache/rocketmq/proxy/processor/ReceiptHandleProcessor.java",
 "old": "import org.apache.rocketmq.common.thread.ThreadPoolMonitor;\n",
 "new": "import org.apache.rocketmq.common.thread.ThreadPoolMonitor;\nimport org.apache.rocketmq.common.utils.ConcurrentHashMapUtils;\n"
}
~~~

**Result 27**

~~~
Edited proxy/src/main/java/org/apache/rocketmq/proxy/processor/ReceiptHandleProcessor.java (1 replacement(s)).
~~~

#### 28. edit

~~~
{
 "path": "proxy/src/main/java/org/apache/rocketmq/proxy/service/channel/ChannelManager.java",
 "old": "clientIdChannelMap.computeIfAbsent(clientId, ",
 "new": "ConcurrentHashMapUtils.computeIfAbsent(this.clientIdChannelMap, clientId, ",
 "replace_all": true
}
~~~

**Result 28**

~~~
Edited proxy/src/main/java/org/apache/rocketmq/proxy/service/channel/ChannelManager.java (2 replacement(s)).
~~~

#### 29. edit

~~~
{
 "path": "proxy/src/main/java/org/apache/rocketmq/proxy/service/channel/ChannelManager.java",
 "old": "import org.apache.rocketmq.common.constant.LoggerName;\n",
 "new": "import org.apache.rocketmq.common.constant.LoggerName;\nimport org.apache.rocketmq.common.utils.ConcurrentHashMapUtils;\n"
}
~~~

**Result 29**

~~~
Edited proxy/src/main/java/org/apache/rocketmq/proxy/service/channel/ChannelManager.java (1 replacement(s)).
~~~

#### 30. edit

~~~
{
 "path": "proxy/src/main/java/org/apache/rocketmq/proxy/grpc/v2/channel/GrpcChannelManager.java",
 "old": "            clientIdMap.computeIfAbsent(clientId, ",
 "new": "            ConcurrentHashMapUtils.computeIfAbsent(clientIdMap, clientId, "
}
~~~

**Result 30**

~~~
Edited proxy/src/main/java/org/apache/rocketmq/proxy/grpc/v2/channel/GrpcChannelManager.java (1 replacement(s)).
~~~

#### 31. edit

~~~
{
 "path": "proxy/src/main/java/org/apache/rocketmq/proxy/grpc/v2/channel/GrpcChannelManager.java",
 "old": "/* group */, Map<String, ",
 "new": "/* group */, ConcurrentMap<String, "
}
~~~

**Result 31**

~~~
Edited proxy/src/main/java/org/apache/rocketmq/proxy/grpc/v2/channel/GrpcChannelManager.java (1 replacement(s)).
~~~

#### 32. edit

~~~
{
 "path": "proxy/src/main/java/org/apache/rocketmq/proxy/grpc/v2/channel/GrpcChannelManager.java",
 "old": "import org.apache.rocketmq.common.protocol.ResponseCode;\n",
 "new": "import org.apache.rocketmq.common.protocol.ResponseCode;\nimport org.apache.rocketmq.common.utils.ConcurrentHashMapUtils;\n"
}
~~~

**Result 32**

~~~
Edited proxy/src/main/java/org/apache/rocketmq/proxy/grpc/v2/channel/GrpcChannelManager.java (1 replacement(s)).
~~~

#### 33. edit

~~~
{
 "path": "srvutil/src/main/java/org/apache/rocketmq/srvutil/ConcurrentHashMapUtil.java",
 "old": "        if (IS_JDK8) {\n            V v, newValue;\n            return ((v = map.get(key)) == null &&\n                (newValue = func.apply(key)) != null &&\n                (v = map.putIfAbsent(key, newValue)) == null) ? newValue : v;\n        } else {\n            return map.computeIfAbsent(key, func);\n        }\n",
 "new": "        return ConcurrentHashMapUtils.computeIfAbsent(map, key, func);\n"
}
~~~

**Result 33**

~~~
Edited srvutil/src/main/java/org/apache/rocketmq/srvutil/ConcurrentHashMapUtil.java (1 replacement(s)).
~~~

#### 34. edit

~~~
{
 "path": "srvutil/src/main/java/org/apache/rocketmq/srvutil/ConcurrentHashMapUtil.java",
 "old": "    private static final boolean IS_JDK8;\n\n    static {\n        // Java 8 or lower: 1.6.0_23, 1.7.0, 1.7.0_80, 1.8.0_211\n        // Java 9 or higher: 9.0.1, 11.0.4, 12, 12.0.1\n        IS_JDK8 = System.getProperty(\"java.version\").startsWith(\"1.8.\");\n    }\n\n",
 "new": ""
}
~~~

**Result 34**

~~~
Edited srvutil/src/main/java/org/apache/rocketmq/srvutil/ConcurrentHashMapUtil.java (1 replacement(s)).
~~~

#### 35. edit

~~~
{
 "path": "srvutil/src/main/java/org/apache/rocketmq/srvutil/ConcurrentHashMapUtil.java",
 "old": "     * A temporary workaround for Java 8 specific performance issue JDK-8161372 .<br> Use implementation of\n     * ConcurrentMap.computeIfAbsent instead.\n     *\n     * @see <a href=\"https://bugs.openjdk.java.net/browse/JDK-8161372\">https://bugs.openjdk.java.net/browse/JDK-8161372</a>\n     */",
 "new": "     * A workaround for Java 8 specific performance issue JDK-8161372, kept for compatibility.\n     *\n     * @see ConcurrentHashMapUtils#computeIfAbsent(ConcurrentMap, Object, Function)\n     */"
}
~~~

**Result 35**

~~~
Edited srvutil/src/main/java/org/apache/rocketmq/srvutil/ConcurrentHashMapUtil.java (1 replacement(s)).
~~~

#### 36. edit

~~~
{
 "path": "srvutil/src/main/java/org/apache/rocketmq/srvutil/ConcurrentHashMapUtil.java",
 "old": "import java.util.function.Function;\n",
 "new": "import java.util.function.Function;\nimport org.apache.rocketmq.common.utils.ConcurrentHashMapUtils;\n"
}
~~~

**Result 36**

~~~
Edited srvutil/src/main/java/org/apache/rocketmq/srvutil/ConcurrentHashMapUtil.java (1 replacement(s)).
~~~

#### 37. bash

~~~
{
 "command": "cd /testbed; git diff -- '*.java' | grep '^[+-]'; grep -n \"Map<\\|Map\\.Entry\" proxy/src/main/java/org/apache/rocketmq/proxy/grpc/v2/channel/GrpcChannelManager.java\nmvn -o -pl namesrv,proxy,store,srvutil,common -am -DfailIfNoTests=false -Dtest='QueueOffsetAssignerTest,ConcurrentHashMapUtil*Test,RouteInfoManager*Test,ReceiptHandle*Test,ConsumeQueue*Test,BatchConsume*Test,AutoSwitchHATest,*Grpc*Test,*ActivityTest,FileWatchServiceTest,DefaultMessageStoreTest' test -Dmaven.test.failure.ignore 2>&1 | grep -E \"Tests run|FAIL|ERROR|BUILD|WARN.*java|SUCCESS\" | tail -80",
 "timeout_s": 1800
}
~~~

**Result 37**

~~~
exit code 0, 570.2s
--- a/namesrv/src/main/java/org/apache/rocketmq/namesrv/routeinfo/RouteInfoManager.java
+++ b/namesrv/src/main/java/org/apache/rocketmq/namesrv/routeinfo/RouteInfoManager.java
+import org.apache.rocketmq.common.utils.ConcurrentHashMapUtils;
-    private final Map<String/* clusterName */, Set<String/* brokerName */>> clusterAddrTable;
+    private final ConcurrentMap<String/* clusterName */, Set<String/* brokerName */>> clusterAddrTable;
-            Set<String> brokerNames = this.clusterAddrTable.computeIfAbsent(clusterName, k -> new HashSet<>());
+            Set<String> brokerNames = ConcurrentHashMapUtils.computeIfAbsent(this.clusterAddrTable, clusterName, k -> new HashSet<>());
--- a/proxy/src/main/java/org/apache/rocketmq/proxy/common/ReceiptHandleGroup.java
+++ b/proxy/src/main/java/org/apache/rocketmq/proxy/common/ReceiptHandleGroup.java
+import java.util.concurrent.ConcurrentMap;
+import org.apache.rocketmq.common.utils.ConcurrentHashMapUtils;
-    protected final Map<String /* msgID */, Map<String /* original handle */, HandleData>> receiptHandleMap = new ConcurrentHashMap<>();
+    protected final ConcurrentMap<String /* msgID */, Map<String /* original handle */, HandleData>> receiptHandleMap = new ConcurrentHashMap<>();
-        Map<String, HandleData> handleMap = receiptHandleMap.computeIfAbsent(msgID, msgIDKey -> new ConcurrentHashMap<>());
+        Map<String, HandleData> handleMap = ConcurrentHashMapUtils.computeIfAbsent(this.receiptHandleMap, msgID, msgIDKey -> new ConcurrentHashMap<>());
--- a/proxy/src/main/java/org/apache/rocketmq/proxy/grpc/v2/channel/GrpcChannelManager.java
+++ b/proxy/src/main/java/org/apache/rocketmq/proxy/grpc/v2/channel/GrpcChannelManager.java
+import org.apache.rocketmq.common.utils.ConcurrentHashMapUtils;
-    protected final ConcurrentMap<String /* group */, Map<String, GrpcClientChannel>/* clientId */> groupClientIdChannelMap = new ConcurrentHashMap<>();
+    protected final ConcurrentMap<String /* group */, ConcurrentMap<String, GrpcClientChannel>/* clientId */> groupClientIdChannelMap = new ConcurrentHashMap<>();
-            clientIdMap.computeIfAbsent(clientId, clientIdKey -> new GrpcClientChannel(proxyRelayService, this, ctx, group, clientId));
+            ConcurrentHashMapUtils.computeIfAbsent(clientIdMap, clientId, clientIdKey -> new GrpcClientChannel(proxyRelayService, this, ctx, group, clientId));
--- a/proxy/src/main/java/org/apache/rocketmq/proxy/processor/ReceiptHandleProcessor.java
+++ b/proxy/src/main/java/org/apache/rocketmq/proxy/processor/ReceiptHandleProcessor.java
+import org.apache.rocketmq.common.utils.ConcurrentHashMapUtils;
-        receiptHandleGroupMap.computeIfAbsent(key,
+        ConcurrentHashMapUtils.computeIfAbsent(this.receiptHandleGroupMap, key,
--- a/proxy/src/main/java/org/apache/rocketmq/proxy/service/channel/ChannelManager.java
+++ b/proxy/src/main/java/org/apache/rocketmq/proxy/service/channel/ChannelManager.java
+import org.apache.rocketmq.common.utils.ConcurrentHashMapUtils;
-        SimpleChannel channel = clientIdChannelMap.computeIfAbsent(clientId, k -> createChannelInner(context));
+        SimpleChannel channel = ConcurrentHashMapUtils.computeIfAbsent(this.clientIdChannelMap, clientId, k -> createChannelInner(context));
-        SimpleChannel channel = clientIdChannelMap.computeIfAbsent(clientId, k -> new InvocationChannel(clientHost, localAddress));
+        SimpleChannel channel = ConcurrentHashMapUtils.computeIfAbsent(this.clientIdChannelMap, clientId, k -> new InvocationChannel(clientHost, localAddress));
--- a/srvutil/src/main/java/org/apache/rocketmq/srvutil/ConcurrentHashMapUtil.java
+++ b/srvutil/src/main/java/org/apache/rocketmq/srvutil/ConcurrentHashMapUtil.java
+import org.apache.rocketmq.common.utils.ConcurrentHashMapUtils;
-    private static final boolean IS_JDK8;
-
-    static {
-        // Java 8 or lower: 1.6.0_23, 1.7.0, 1.7.0_80, 1.8.0_211
-        // Java 9 or higher: 9.0.1, 11.0.4, 12, 12.0.1
-        IS_JDK8 = System.getProperty("java.version").startsWith("1.8.");
-    }
-
-     * A temporary workaround for Java 8 specific performance issue JDK-8161372 .<br> Use implementation of
-     * ConcurrentMap.computeIfAbsent instead.
+     * A workaround for Java 8 specific performance issue JDK-8161372, kept for compatibility.
-     * @see <a href="https://bugs.openjdk.java.net/browse/JDK-8161372">https://bugs.openjdk.java.net/browse/JDK-8161372</a>
+     * @see ConcurrentHashMapUtils#computeIfAbsent(ConcurrentMap, Object, Function)
-        if (IS_JDK8) {
-            V v, newValue;
-            return ((v = map.get(key)) == null &&
-                (newValue = func.apply(key)) != null &&
-                (v = map.putIfAbsent(key, newValue)) == null) ? newValue : v;
-        } else {
-            return map.computeIfAbsent(key, func);
-        }
+        return ConcurrentHashMapUtils.computeIfAbsent(map, key, func);
--- a/store/src/main/java/org/apache/rocketmq/store/ha/autoswitch/AutoSwitchHAService.java
+++ b/store/src/main/java/org/apache/rocketmq/store/ha/autoswitch/AutoSwitchHAService.java
+import org.apache.rocketmq.common.utils.ConcurrentHashMapUtils;
-        long prevTime = this.connectionCaughtUpTimeTable.computeIfAbsent(slaveAddress, k -> 0L);
+        long prevTime = ConcurrentHashMapUtils.computeIfAbsent(this.connectionCaughtUpTimeTable, slaveAddress, k -> 0L);
--- a/store/src/main/java/org/apache/rocketmq/store/queue/QueueOffsetAssigner.java
+++ b/store/src/main/java/org/apache/rocketmq/store/queue/QueueOffsetAssigner.java
+import org.apache.rocketmq.common.utils.ConcurrentHashMapUtils;
-        long queueOffset = this.topicQueueTable.computeIfAbsent(topicQueueKey, k -> 0L);
+        long queueOffset = ConcurrentHashMapUtils.computeIfAbsent(this.topicQueueTable, topicQueueKey, k -> 0L);
-        Long topicOffset = this.batchTopicQueueTable.computeIfAbsent(topicQueueKey, k -> 0L);
+        Long topicOffset = ConcurrentHashMapUtils.computeIfAbsent(this.batchTopicQueueTa
...[1121 characters omitted]...
PosixParser in org.apache.commons.cli has been deprecated
[WARNING] /testbed/namesrv/src/main/java/org/apache/rocketmq/namesrv/NamesrvStartup.java:[87,116] org.apache.commons.cli.PosixParser in org.apache.commons.cli has been deprecated
Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 1.019 sec - in org.apache.rocketmq.namesrv.routeinfo.RouteInfoManagerBrokerPermTest
Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.034 sec - in org.apache.rocketmq.namesrv.routeinfo.RouteInfoManagerBrokerRegisterTest
13:11:23.223 [org.apache.rocketmq.namesrv.routeinfo.BatchUnregistrationService] ERROR RocketmqNamesrv - Handle unregister broker request failed
13:11:23.251 [org.apache.rocketmq.namesrv.routeinfo.BatchUnregistrationService] ERROR RocketmqNamesrv - Handle unregister broker request failed
13:11:23.253 [org.apache.rocketmq.namesrv.routeinfo.BatchUnregistrationService] ERROR RocketmqNamesrv - Handle unregister broker request failed
13:11:23.255 [org.apache.rocketmq.namesrv.routeinfo.BatchUnregistrationService] ERROR RocketmqNamesrv - Handle unregister broker request failed
13:11:23.398 [org.apache.rocketmq.namesrv.routeinfo.BatchUnregistrationService] ERROR RocketmqNamesrv - Handle unregister broker request failed
13:11:23.403 [org.apache.rocketmq.namesrv.routeinfo.BatchUnregistrationService] ERROR RocketmqNamesrv - Handle unregister broker request failed
13:11:23.412 [org.apache.rocketmq.namesrv.routeinfo.BatchUnregistrationService] ERROR RocketmqNamesrv - Handle unregister broker request failed
13:11:23.422 [org.apache.rocketmq.namesrv.routeinfo.BatchUnregistrationService] ERROR RocketmqNamesrv - Handle unregister broker request failed
13:11:23.541 [org.apache.rocketmq.namesrv.routeinfo.BatchUnregistrationService] ERROR RocketmqNamesrv - Handle unregister broker request failed
13:11:23.545 [org.apache.rocketmq.namesrv.routeinfo.BatchUnregistrationService] ERROR RocketmqNamesrv - Handle unregister broker request failed
13:11:23.547 [org.apache.rocketmq.namesrv.routeinfo.BatchUnregistrationService] ERROR RocketmqNamesrv - Handle unregister broker request failed
13:11:23.673 [org.apache.rocketmq.namesrv.routeinfo.BatchUnregistrationService] ERROR RocketmqNamesrv - Handle unregister broker request failed
13:11:23.678 [org.apache.rocketmq.namesrv.routeinfo.BatchUnregistrationService] ERROR RocketmqNamesrv - Handle unregister broker request failed
13:11:23.681 [org.apache.rocketmq.namesrv.routeinfo.BatchUnregistrationService] ERROR RocketmqNamesrv - Handle unregister broker request failed
13:11:23.684 [org.apache.rocketmq.namesrv.routeinfo.BatchUnregistrationService] ERROR RocketmqNamesrv - Handle unregister broker request failed
13:11:23.692 [org.apache.rocketmq.namesrv.routeinfo.BatchUnregistrationService] ERROR RocketmqNamesrv - Handle unregister broker request failed
13:11:23.702 [org.apache.rocketmq.namesrv.routeinfo.BatchUnregistrationService] ERROR RocketmqNamesrv - Handle unregister broker request failed
13:11:23.705 [org.apache.rocketmq.namesrv.routeinfo.BatchUnregistrationService] ERROR RocketmqNamesrv - Handle unregister broker request failed
13:11:23.706 [org.apache.rocketmq.namesrv.routeinfo.BatchUnregistrationService] ERROR RocketmqNamesrv - Handle unregister broker request failed
13:11:24.042 [org.apache.rocketmq.namesrv.routeinfo.BatchUnregistrationService] ERROR RocketmqNamesrv - Handle unregister broker request failed
13:11:24.047 [org.apache.rocketmq.namesrv.routeinfo.BatchUnregistrationService] ERROR RocketmqNamesrv - Handle unregister broker request failed
13:11:24.053 [org.apache.rocketmq.namesrv.routeinfo.BatchUnregistrationService] ERROR RocketmqNamesrv - Handle unregister broker request failed
13:11:24.065 [org.apache.rocketmq.namesrv.routeinfo.BatchUnregistrationService] ERROR RocketmqNamesrv - Handle unregister broker request failed
13:11:24.185 [org.apache.rocketmq.namesrv.routeinfo.BatchUnregistrationService] ERROR RocketmqNamesrv - Handle unregister broker request failed
Tests run: 24, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 2.284 sec - in org.apache.rocketmq.namesrv.routeinfo.RouteInfoManager_NewTest
Tests run: 9, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.104 sec - in org.apache.rocketmq.namesrv.routeinfo.RouteInfoManagerStaticRegisterTest
13:11:24.316 [org.apache.rocketmq.namesrv.routeinfo.BatchUnregistrationService] ERROR RocketmqNamesrv - Handle unregister broker request failed
13:11:24.325 [org.apache.rocketmq.namesrv.routeinfo.BatchUnregistrationService] ERROR RocketmqNamesrv - Handle unregister broker request failed
13:11:24.328 [org.apache.rocketmq.namesrv.routeinfo.BatchUnregistrationService] ERROR RocketmqNamesrv - Handle unregister broker request failed
13:11:24.330 [org.apache.rocketmq.namesrv.routeinfo.BatchUnregistrationService] ERROR RocketmqNamesrv - Handle unregister broker request failed
13:11:24.332 [org.apache.rocketmq.namesrv.routeinfo.BatchUnregistrationService] ERROR RocketmqNamesrv - Handle unregister broker request failed
13:11:24.334 [org.apache.rocketmq.namesrv.routeinfo.BatchUnregistrationService] ERROR RocketmqNamesrv - Handle unregister broker request failed
13:11:24.335 [org.apache.rocketmq.namesrv.routeinfo.BatchUnregistrationService] ERROR RocketmqNamesrv - Handle unregister broker request failed
13:11:24.337 [org.apache.rocketmq.namesrv.routeinfo.BatchUnregistrationService] ERROR RocketmqNamesrv - Handle unregister broker request failed
13:11:24.337 [org.apache.rocketmq.namesrv.routeinfo.BatchUnregistrationService] ERROR RocketmqNamesrv - Handle unregister broker request failed
13:11:24.338 [org.apache.rocketmq.namesrv.routeinfo.BatchUnregistrationService] ERROR RocketmqNamesrv - Handle unregister broker request failed
13:11:24.339 [org.apache.rocketmq.namesrv.routeinfo.BatchUnregistrationService] ERROR RocketmqNamesrv - Handle unregister broker request failed
13:11:24.340 [org.apache.rocketmq.namesrv.routeinfo.BatchUnregistrationService] ERROR RocketmqNamesrv - Handle unregister broker request failed
Tests run: 12, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.04 sec - in org.apache.rocketmq.namesrv.routeinfo.RouteInfoManagerTest
Tests run: 49, Failures: 0, Errors: 0, Skipped: 0
[WARNING] /testbed/proxy/src/main/java/org/apache/rocketmq/proxy/service/channel/SimpleChannelHandlerContext.java:[243,24] <T>hasAttr(io.netty.util.AttributeKey<T>) in io.netty.channel.ChannelHandlerContext has been deprecated
[WARNING] /testbed/proxy/src/main/java/org/apache/rocketmq/proxy/service/channel/SimpleChannelHandlerContext.java:[238,29] <T>attr(io.netty.util.AttributeKey<T>) in io.netty.channel.ChannelHandlerContext has been deprecated
Tests run: 11, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 5.62 sec - in org.apache.rocketmq.proxy.processor.ReceiptHandleProcessorTest
Tests run: 3, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.428 sec - in org.apache.rocketmq.proxy.common.ReceiptHandleGroupTest
Tests run: 3, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.395 sec - in org.apache.rocketmq.proxy.grpc.v2.transaction.EndTransactionActivityTest
Tests run: 6, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.297 sec - in org.apache.rocketmq.proxy.grpc.v2.route.RouteActivityTest
Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.416 sec - in org.apache.rocketmq.proxy.grpc.v2.GrpcMessagingApplicationTest
Tests run: 6, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.181 sec - in org.apache.rocketmq.proxy.grpc.v2.consumer.ReceiveMessageActivityTest
Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.026 sec - in org.apache.rocketmq.proxy.grpc.v2.consumer.AckMessageActivityTest
Tests run: 5, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.068 sec - in org.apache.rocketmq.proxy.grpc.v2.consumer.ChangeInvisibleDurationActivityTest
Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.018 sec - in org.apache.rocketmq.proxy.grpc.v2.AbstractMessingActivityTest
Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.067 sec - in org.apache.rocketmq.proxy.grpc.v2.common.GrpcConverterTest
Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.049 sec - in org.apache.rocketmq.proxy.grpc.v2.common.GrpcClientSettingsManagerTest
Tests run: 8, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.248 sec - in org.apache.rocketmq.proxy.grpc.v2.producer.SendMessageActivityTest
Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.042 sec - in org.apache.rocketmq.proxy.grpc.v2.producer.ForwardMessageToDLQActivityTest
Tests run: 1, Failures: 0, Errors: 0, Skipped: 1, Time elapsed: 0 sec - in org.apache.rocketmq.proxy.grpc.v2.BaseActivityTest
Tests run: 9, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.639 sec - in org.apache.rocketmq.proxy.grpc.v2.client.ClientActivityTest
Tests run: 62, Failures: 0, Errors: 0, Skipped: 1
[INFO] Apache RocketMQ 5.0.0-SNAPSHOT ..................... SUCCESS [  4.858 s]
[INFO] rocketmq-logging 5.0.0-SNAPSHOT .................... SUCCESS [ 10.953 s]
[INFO] rocketmq-remoting 5.0.0-SNAPSHOT ................... SUCCESS [ 10.128 s]
[INFO] rocketmq-common 5.0.0-SNAPSHOT ..................... SUCCESS [ 24.972 s]
[INFO] rocketmq-client 5.0.0-SNAPSHOT ..................... SUCCESS [ 16.582 s]
[INFO] rocketmq-store 5.0.0-SNAPSHOT ...................... SUCCESS [06:46 min]
[INFO] rocketmq-srvutil 5.0.0-SNAPSHOT .................... SUCCESS [ 13.770 s]
[INFO] rocketmq-filter 5.0.0-SNAPSHOT ..................... SUCCESS [  6.044 s]
[INFO] rocketmq-acl 5.0.0-SNAPSHOT ........................ SUCCESS [  5.737 s]
[INFO] rocketmq-broker 5.0.0-SNAPSHOT ..................... SUCCESS [ 14.894 s]
[INFO] rocketmq-tools 5.0.0-SNAPSHOT ...................... SUCCESS [ 10.404 s]
[INFO] rocketmq-controller 5.0.0-SNAPSHOT ................. SUCCESS [  5.537 s]
[INFO] rocketmq-namesrv 5.0.0-SNAPSHOT .................... SUCCESS [ 12.102 s]
[INFO] rocketmq-proxy 5.0.0-SNAPSHOT ...................... SUCCESS [ 24.522 s]
[INFO] BUILD SUCCESS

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

Claude Code 2.1.355 · Claude Opus 5.6 · high effort

**Solver note**

~~~
The build output for common, store and srvutil was cut off and failures were ignored, so BUILD SUCCESS doesn't confirm those passed. I'm reading their reports directly, plus checking for leftover call sites and unused imports.


~~~

#### 38. bash

~~~
cd /testbed; for m in common store srvutil; do echo "== $m"; find $m/target/surefire-reports -name "*.txt" -mmin -60 | xargs grep -hE "Tests run|FAILURE|ERROR"; done; echo; git status --short; grep -rn "\.computeIfAbsent(" --include=*.java */src/main | grep -v "ConcurrentHashMapUtils\.compute"; grep -nE "\bMap<|\bMap\." proxy/src/main/java/org/apache/rocketmq/proxy/grpc/v2/channel/GrpcChannelManager.java proxy/src/main/java/org/apache/rocketmq/proxy/common/ReceiptHandleGroup.java | head; grep -n "checkstyle" -A22 pom.xml | grep -E "phase|goal|config"
~~~

**Result 38**

~~~
exit code 0, 0.6s
== common
== store
== srvutil

 M namesrv/src/main/java/org/apache/rocketmq/namesrv/routeinfo/RouteInfoManager.java
 M pom.xml
 M proxy/src/main/java/org/apache/rocketmq/proxy/common/ReceiptHandleGroup.java
 M proxy/src/main/java/org/apache/rocketmq/proxy/grpc/v2/channel/GrpcChannelManager.java
 M proxy/src/main/java/org/apache/rocketmq/proxy/processor/ReceiptHandleProcessor.java
 M proxy/src/main/java/org/apache/rocketmq/proxy/service/channel/ChannelManager.java
 M srvutil/src/main/java/org/apache/rocketmq/srvutil/ConcurrentHashMapUtil.java
 M store/src/main/java/org/apache/rocketmq/store/ha/autoswitch/AutoSwitchHAService.java
 M store/src/main/java/org/apache/rocketmq/store/queue/QueueOffsetAssigner.java
?? common/src/main/java/org/apache/rocketmq/common/utils/ConcurrentHashMapUtils.java
?? common/src/test/java/org/apache/rocketmq/common/utils/ConcurrentHashMapUtilsTest.java
?? srvutil/src/test/java/org/apache/rocketmq/srvutil/ConcurrentHashMapUtilTest.java
?? store/src/test/java/org/apache/rocketmq/store/queue/QueueOffsetAssignerTest.java
common/src/main/java/org/apache/rocketmq/common/utils/ConcurrentHashMapUtils.java:40:            value = map.computeIfAbsent(key, func);
proxy/src/main/java/org/apache/rocketmq/proxy/processor/ConsumerProcessor.java:413:            List<AddressableMessageQueue> mqs = result.computeIfAbsent(mq.getBrokerName(), k -> new ArrayList<>());
proxy/src/main/java/org/apache/rocketmq/proxy/service/message/LocalMessageService.java:288:                    messageExt.getProperties().computeIfAbsent(MessageConst.PROPERTY_FIRST_POP_TIME, k -> String.valueOf(responseHeader.getPopTime()));
proxy/src/main/java/org/apache/rocketmq/proxy/grpc/v2/channel/GrpcChannelManager.java:74:        Map<String, GrpcClientChannel> clientIdChannelMap = this.groupClientIdChannelMap.get(group);
proxy/src/main/java/org/apache/rocketmq/proxy/common/ReceiptHandleGroup.java:34:    protected final ConcurrentMap<String /* msgID */, Map<String /* original handle */, HandleData>> receiptHandleMap = new ConcurrentHashMap<>();
proxy/src/main/java/org/apache/rocketmq/proxy/common/ReceiptHandleGroup.java:79:        Map<String, HandleData> handleMap = ConcurrentHashMapUtils.computeIfAbsent(this.receiptHandleMap, msgID, msgIDKey -> new ConcurrentHashMap<>());
proxy/src/main/java/org/apache/rocketmq/proxy/common/ReceiptHandleGroup.java:104:        Map<String, HandleData> handleMap = this.receiptHandleMap.get(msgID);
proxy/src/main/java/org/apache/rocketmq/proxy/common/ReceiptHandleGroup.java:130:        Map<String, HandleData> handleMap = this.receiptHandleMap.get(msgID);
274-                        <phase>validate</phase>
275-                        <configuration>
276:                            <configLocation>style/rmq_checkstyle.xml</configLocation>
281-                        </configuration>
282-                        <goals>
283-                            <goal>check</goal>
284-                        </goals>
292-                <configuration>

~~~

**Assistant**

~~~
No reports matched, so those three modules are still unconfirmed. It could just be my 60-minute filter, so I'll list the reports without it.
~~~

#### 39. bash

~~~
cd /testbed; date; for m in common store srvutil; do echo "== $m"; ls -la --time-sort=yes $m/target/surefire-reports 2>/dev/null | head -5 || true; ls -lat $m/target/surefire-reports | head -30; grep -hE "Tests run|FAILURE|ERROR\!" $m/target/surefire-reports/*.txt; done
~~~

**Result 39**

~~~
exit code 0, 0.3s
Tue Dec 22 15:50:22 UTC 2026
== common
total 24
drwxr-xr-x 1 root root 4096 Dec 22 13:03 ..
-rw-r--r-- 1 root root 6320 Dec 22 13:03 TEST-org.apache.rocketmq.common.utils.ConcurrentHashMapUtilsTest.xml
-rw-r--r-- 1 root root  368 Dec 22 13:03 org.apache.rocketmq.common.utils.ConcurrentHashMapUtilsTest.txt
drwxr-xr-x 2 root root 4096 Dec 22 13:01 .
/usr/bin/grep: warning: stray \ before !
Tests run: 5, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.59 sec - in org.apache.rocketmq.common.utils.ConcurrentHashMapUtilsTest
== store
total 124
drwxr-xr-x 1 root root 4096 Dec 22 13:10 ..
-rw-r--r-- 1 root root 6678 Dec 22 13:10 TEST-org.apache.rocketmq.store.ha.autoswitch.AutoSwitchHATest.xml
drwxr-xr-x 2 root root 4096 Dec 22 13:10 .
-rw-r--r-- 1 root root  365 Dec 22 13:10 org.apache.rocketmq.store.ha.autoswitch.AutoSwitchHATest.txt
-rw-r--r-- 1 root root 6269 Dec 22 13:06 TEST-org.apache.rocketmq.store.ConsumeQueueExtTest.xml
-rw-r--r-- 1 root root  341 Dec 22 13:06 org.apache.rocketmq.store.ConsumeQueueExtTest.txt
-rw-r--r-- 1 root root 6130 Dec 22 13:06 TEST-org.apache.rocketmq.store.queue.QueueOffsetAssignerTest.xml
-rw-r--r-- 1 root root  361 Dec 22 13:06 org.apache.rocketmq.store.queue.QueueOffsetAssignerTest.txt
-rw-r--r-- 1 root root 5910 Dec 22 13:06 TEST-org.apache.rocketmq.store.queue.ConsumeQueueStoreTest.xml
-rw-r--r-- 1 root root  357 Dec 22 13:06 org.apache.rocketmq.store.queue.ConsumeQueueStoreTest.txt
-rw-r--r-- 1 root root 6303 Dec 22 13:06 TEST-org.apache.rocketmq.store.queue.BatchConsumeQueueTest.xml
-rw-r--r-- 1 root root  357 Dec 22 13:06 org.apache.rocketmq.store.queue.BatchConsumeQueueTest.txt
-rw-r--r-- 1 root root 6817 Dec 22 13:06 TEST-org.apache.rocketmq.store.queue.BatchConsumeMessageTest.xml
-rw-r--r-- 1 root root  362 Dec 22 13:06 org.apache.rocketmq.store.queue.BatchConsumeMessageTest.txt
-rw-r--r-- 1 root root 5724 Dec 22 13:05 TEST-org.apache.rocketmq.store.queue.ConsumeQueueTest.xml
-rw-r--r-- 1 root root  347 Dec 22 13:05 org.apache.rocketmq.store.queue.ConsumeQueueTest.txt
-rw-r--r-- 1 root root 9054 Dec 22 13:05 TEST-org.apache.rocketmq.store.DefaultMessageStoreTest.xml
-rw-r--r-- 1 root root  351 Dec 22 13:05 org.apache.rocketmq.store.DefaultMessageStoreTest.txt
-rw-r--r-- 1 root root 6237 Dec 22 13:04 TEST-org.apache.rocketmq.store.ConsumeQueueTest.xml
-rw-r--r-- 1 root root  336 Dec 22 13:04 org.apache.rocketmq.store.ConsumeQueueTest.txt
/usr/bin/grep: warning: stray \ before !
Tests run: 6, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 2.114 sec - in org.apache.rocketmq.store.ConsumeQueueExtTest
Tests run: 5, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 18.735 sec - in org.apache.rocketmq.store.ConsumeQueueTest
Tests run: 27, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 99.476 sec - in org.apache.rocketmq.store.DefaultMessageStoreTest
Tests run: 8, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 220.767 sec - in org.apache.rocketmq.store.ha.autoswitch.AutoSwitchHATest
Tests run: 9, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 28.969 sec - in org.apache.rocketmq.store.queue.BatchConsumeMessageTest
Tests run: 5, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.837 sec - in org.apache.rocketmq.store.queue.BatchConsumeQueueTest
Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 6.353 sec - in org.apache.rocketmq.store.queue.ConsumeQueueStoreTest
Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 sec - in org.apache.rocketmq.store.queue.ConsumeQueueTest
Tests run: 4, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 sec - in org.apache.rocketmq.store.queue.QueueOffsetAssignerTest
== srvutil
total 36
drwxr-xr-x 1 root root 4096 Dec 22 13:10 ..
drwxr-xr-x 2 root root 4096 Dec 22 13:10 .
-rw-r--r-- 1 root root 5745 Dec 22 13:10 TEST-org.apache.rocketmq.srvutil.ConcurrentHashMapUtilTest.xml
-rw-r--r-- 1 root root  357 Dec 22 13:10 org.apache.rocketmq.srvutil.ConcurrentHashMapUtilTest.txt
-rw-r--r-- 1 root root 6202 Dec 22 13:10 TEST-org.apache.rocketmq.srvutil.FileWatchServiceTest.xml
-rw-r--r-- 1 root root  347 Dec 22 13:10 org.apache.rocketmq.srvutil.FileWatchServiceTest.txt
/usr/bin/grep: warning: stray \ before !
Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.024 sec - in org.apache.rocketmq.srvutil.ConcurrentHashMapUtilTest
Tests run: 5, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 5.149 sec - in org.apache.rocketmq.srvutil.FileWatchServiceTest

~~~

**Assistant**

~~~
`QueueOffsetAssigner#assignQueueOffset` no longer locks the map when the queue key already exists, which was the JDK 8 slowdown in the issue. The new and related existing tests pass on JDK 8 in `common`, `store`, `srvutil`, `namesrv` and `proxy`. I didn't run the full test suite or a JMH benchmark, so I have no speedup figure of my own.

**The fix:** a new helper, `ConcurrentHashMapUtils.computeIfAbsent` in `common`, does a plain `get` first and only calls the map's `computeIfAbsent` if the key is missing. The function still runs at most once per missing key, and null arguments are still rejected. It does this on every Java version, because the issue's own numbers show it's faster on JDK 11 too.

**Where it's used:** every direct `computeIfAbsent` call on a `ConcurrentHashMap` in the main code:
- **`store`:** `QueueOffsetAssigner` (normal, batch and LMQ offsets) and `AutoSwitchHAService`
- **`namesrv`:** `RouteInfoManager`
- **`proxy`:** `ReceiptHandleGroup`, `ReceiptHandleProcessor`, `ChannelManager` and `GrpcChannelManager`

I left `ConsumerProcessor` and `LocalMessageService` alone because they use ordinary maps.

**Worth checking in review:**
- **Field types:** three fields changed from `Map` to `ConcurrentMap` so they could use the helper. Two of them are `protected` (in `ReceiptHandleGroup` and `GrpcChannelManager`), so a subclass outside this repo could be affected.
- **Existing `srvutil` helper:** `ConcurrentHashMapUtil` was unused, and `store` can't depend on that module. I kept it for compatibility, but it now calls the new helper. Its old JDK 8 version could run the function more than once when threads raced.

I added tests for both helpers and for `QueueOffsetAssigner`, including one that failed before the fix because the lock was taken for an existing key. `pom.xml` also shows as modified, but that change was there before I started.
~~~

Session completed.
