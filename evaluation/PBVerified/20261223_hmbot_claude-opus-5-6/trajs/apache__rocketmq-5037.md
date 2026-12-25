# apache__rocketmq-5037

Local evaluation result: unresolved.

Submitted patch SHA-256: `18cb164a51b767897625a83b20393783f68bc6a64d4474ca225d414651c7e4aa`

## Submitted run

Claude Code 2.1.355 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
cd /testbed; git log --oneline | head -5; git status --short; grep -rn "CONTROLLER_" --include=*.java . ; F=$(find . -name ReplicasInfoManager.java); echo $F; cat $F
~~~

#### 2. bash

~~~
cd /testbed; find . -path '*controller*' -name '*Test*.java'; cat $(find . -name ReplicasInfoManagerTest.java); sed -n 60,400p common/src/main/java/org/apache/rocketmq/common/protocol/ResponseCode.java
~~~

**Result 1**

~~~
exit code 0, 0.6s
f8bf7bd38 Fixed improper punctuation in Chinese documents. (#5031)
ed9c775ee [ISSUE #4999] Optimize ConcurrentMap#computeIfAbsent  performance on jdk1.8 a workaround (#5008)
4fa29b94a [ISSUE #5013] allow broker to bind specified network interface (#5014)
ad72dbee5 [ISSUE #5022] Optimize DefaultMQAdminExtImpl (#5023)
f1e95cd26 [ISSUE#5015] Fix typo of getAllCongestNum in TimerMessageStore
 M pom.xml
./tools/src/main/java/org/apache/rocketmq/tools/admin/MQAdminExt.java:431:     * Command Code : RequestCode.GET_CONTROLLER_CONFIG
./tools/src/main/java/org/apache/rocketmq/tools/admin/MQAdminExt.java:442:     * Command Code : RequestCode.UPDATE_CONTROLLER_CONFIG
./common/src/main/java/org/apache/rocketmq/common/protocol/RequestCode.java:247:    public static final int CONTROLLER_ALTER_SYNC_STATE_SET = 1001;
./common/src/main/java/org/apache/rocketmq/common/protocol/RequestCode.java:249:    public static final int CONTROLLER_ELECT_MASTER = 1002;
./common/src/main/java/org/apache/rocketmq/common/protocol/RequestCode.java:251:    public static final int CONTROLLER_REGISTER_BROKER = 1003;
./common/src/main/java/org/apache/rocketmq/common/protocol/RequestCode.java:253:    public static final int CONTROLLER_GET_REPLICA_INFO = 1004;
./common/src/main/java/org/apache/rocketmq/common/protocol/RequestCode.java:255:    public static final int CONTROLLER_GET_METADATA_INFO = 1005;
./common/src/main/java/org/apache/rocketmq/common/protocol/RequestCode.java:257:    public static final int CONTROLLER_GET_SYNC_STATE_DATA = 1006;
./common/src/main/java/org/apache/rocketmq/common/protocol/RequestCode.java:266:    public static final int UPDATE_CONTROLLER_CONFIG = 1009;
./common/src/main/java/org/apache/rocketmq/common/protocol/RequestCode.java:271:    public static final int GET_CONTROLLER_CONFIG = 1010;
./common/src/main/java/org/apache/rocketmq/common/protocol/ResponseCode.java:105:    public static final int CONTROLLER_FENCED_MASTER_EPOCH = 2000;
./common/src/main/java/org/apache/rocketmq/common/protocol/ResponseCode.java:106:    public static final int CONTROLLER_FENCED_SYNC_STATE_SET_EPOCH = 2001;
./common/src/main/java/org/apache/rocketmq/common/protocol/ResponseCode.java:107:    public static final int CONTROLLER_INVALID_MASTER = 2002;
./common/src/main/java/org/apache/rocketmq/common/protocol/ResponseCode.java:108:    public static final int CONTROLLER_INVALID_REPLICAS = 2003;
./common/src/main/java/org/apache/rocketmq/common/protocol/ResponseCode.java:109:    public static final int CONTROLLER_MASTER_NOT_AVAILABLE = 2004;
./common/src/main/java/org/apache/rocketmq/common/protocol/ResponseCode.java:110:    public static final int CONTROLLER_INVALID_REQUEST = 2005;
./common/src/main/java/org/apache/rocketmq/common/protocol/ResponseCode.java:111:    public static final int CONTROLLER_BROKER_NOT_ALIVE = 2006;
./common/src/main/java/org/apache/rocketmq/common/protocol/ResponseCode.java:112:    public static final int CONTROLLER_NOT_LEADER = 2007;
./common/src/main/java/org/apache/rocketmq/common/protocol/ResponseCode.java:114:    public static final int CONTROLLER_BROKER_METADATA_NOT_EXIST = 2008;
./common/src/main/java/org/apache/rocketmq/common/protocol/ResponseCode.java:116:    public static final int CONTROLLER_INVALID_CLEAN_BROKER_METADATA = 2009;
./common/src/main/java/org/apache/rocketmq/common/constant/LoggerName.java:22:    public static final String CONTROLLER_LOGGER_NAME = "RocketmqController";
./broker/src/main/java/org/apache/rocketmq/broker/out/BrokerOuterAPI.java:130:import static org.apache.rocketmq.common.protocol.ResponseCode.CONTROLLER_NOT_LEADER;
./broker/src/main/java/org/apache/rocketmq/broker/out/BrokerOuterAPI.java:131:import static org.apache.rocketmq.common.protocol.ResponseCode.CONTROLLER_BROKER_METADATA_NOT_EXIST;
./broker/src/main/java/org/apache/rocketmq/broker/out/BrokerOuterAPI.java:1101:        final RemotingCommand request = RemotingCommand.createRequestCommand(RequestCode.CONTROLLER_GET_METADATA_INFO, null);
./broker/src/main/java/org/apache/rocketmq/broker/out/BrokerOuterAPI.java:1120:        final RemotingCommand request = RemotingCommand.createRequestCommand(RequestCode.CONTROLLER_ALTER_SYNC_STATE_SET, requestHeader);
./broker/src/main/java/org/apache/rocketmq/broker/out/BrokerOuterAPI.java:1129:            case CONTROLLER_NOT_LEADER: {
./broker/src/main/java/org/apache/rocketmq/broker/out/BrokerOuterAPI.java:1144:        final RemotingCommand request = RemotingCommand.createRequestCommand(RequestCode.CONTROLLER_REGISTER_BROKER, requestHeader);
./broker/src/main/java/org/apache/rocketmq/broker/out/BrokerOuterAPI.java:1151:            case CONTROLLER_NOT_LEADER: {
./broker/src/main/java/org/apache/rocketmq/broker/out/BrokerOuterAPI.java:1164:        final RemotingCommand request = RemotingCommand.createRequestCommand(RequestCode.CONTROLLER_GET_REPLICA_INFO, requestHeader);
./broker/src/main/java/org/apache/rocketmq/broker/out/BrokerOuterAPI.java:1174:            case CONTROLLER_NOT_LEADER: {
./broker/src/main/java/org/apache/rocketmq/broker/out/BrokerOuterAPI.java:1177:            case CONTROLLER_BROKER_METADATA_NOT_EXIST: {
./broker/src/main/java/org/apache/rocketmq/broker/controller/ReplicasManager.java:49:import static org.apache.rocketmq.common.protocol.ResponseCode.CONTROLLER_BROKER_METADATA_NOT_EXIST;
./broker/src/main/java/org/apache/rocketmq/broker/controller/ReplicasManager.java:105:        FIRST_TIME_SYNC_CONTROLLER_METADATA_DONE,
./broker/src/main/java/org/apache/rocketmq/broker/controller/ReplicasManager.java:135:                this.state = State.FIRST_TIME_SYNC_CONTROLLER_METADATA_DONE;
./broker/src/main/java/org/apache/rocketmq/broker/controller/ReplicasManager.java:141:        if (this.state == State.FIRST_TIME_SYNC_CONTROLLER_METADATA_DONE) {
./broker/src/main/java/org/apache/rocketmq/broker/controller/ReplicasManager.java:355:                if (exception.getResponseCode() == CONTROLLER_BROKER_METADATA_NOT_EXIST) {
./controller/src/main/java/org/apache/
...[28709 characters omitted]...
erAddress("");
        result.setCodeAndRemark(ResponseCode.CONTROLLER_INVALID_REQUEST, "The broker has not master, and this new registered broker can't not be elected as master");
        return result;
    }

    public ControllerResult<GetReplicaInfoResponseHeader> getReplicaInfo(final GetReplicaInfoRequestHeader request) {
        final String brokerName = request.getBrokerName();
        final ControllerResult<GetReplicaInfoResponseHeader> result = new ControllerResult<>(new GetReplicaInfoResponseHeader());
        final GetReplicaInfoResponseHeader response = result.getResponse();
        if (isContainsBroker(brokerName)) {
            // If exist broker metadata, just return metadata
            final SyncStateInfo syncStateInfo = this.syncStateSetInfoTable.get(brokerName);
            final BrokerInfo brokerInfo = this.replicaInfoTable.get(brokerName);
            final String masterAddress = syncStateInfo.getMasterAddress();
            response.setMasterAddress(masterAddress);
            response.setMasterEpoch(syncStateInfo.getMasterEpoch());
            if (StringUtils.isNotEmpty(request.getBrokerAddress())) {
                response.setBrokerId(brokerInfo.getBrokerId(request.getBrokerAddress()));
            }
            result.setBody(new SyncStateSet(syncStateInfo.getSyncStateSet(), syncStateInfo.getSyncStateSetEpoch()).encode());
            return result;
        }
        result.setCodeAndRemark(ResponseCode.CONTROLLER_BROKER_METADATA_NOT_EXIST, "Broker metadata is not existed");
        return result;
    }

    public ControllerResult<Void> getSyncStateData(final List<String> brokerNames) {
        final ControllerResult<Void> result = new ControllerResult<>();
        final InSyncStateData inSyncStateData = new InSyncStateData();
        for (String brokerName : brokerNames) {
            if (isContainsBroker(brokerName)) {
                // If exist broker metadata, just return metadata
                final SyncStateInfo syncStateInfo = this.syncStateSetInfoTable.get(brokerName);
                final BrokerInfo brokerInfo = this.replicaInfoTable.get(brokerName);
                final Set<String> syncStateSet = syncStateInfo.getSyncStateSet();
                final String master = syncStateInfo.getMasterAddress();
                final ArrayList<InSyncStateData.InSyncMember> inSyncMembers = new ArrayList<>();
                syncStateSet.forEach(replicas -> {
                    long brokerId = StringUtils.equals(master, replicas) ? MixAll.MASTER_ID : brokerInfo.getBrokerId(replicas);
                    inSyncMembers.add(new InSyncStateData.InSyncMember(replicas, brokerId));
                });

                final InSyncStateData.InSyncStateSet inSyncState = new InSyncStateData.InSyncStateSet(master, syncStateInfo.getMasterEpoch(), syncStateInfo.getSyncStateSetEpoch(), inSyncMembers);
                inSyncStateData.addInSyncState(brokerName, inSyncState);
            }
        }
        result.setBody(inSyncStateData.encode());
        return result;
    }

    public ControllerResult<Void> cleanBrokerData(final CleanControllerBrokerDataRequestHeader requestHeader,
        final BiPredicate<String, String> brokerAlivePredicate) {
        final ControllerResult<Void> result = new ControllerResult<>();

        final String clusterName = requestHeader.getClusterName();
        final String brokerName = requestHeader.getBrokerName();
        final String brokerAddrs = requestHeader.getBrokerAddress();

        Set<String> brokerAddressSet = null;
        if (!requestHeader.isCleanLivingBroker()) {
            //if SyncStateInfo.masterAddress is not empty, at least one broker with the same BrokerName is alive
            SyncStateInfo syncStateInfo = this.syncStateSetInfoTable.get(brokerName);
            if (StringUtils.isBlank(brokerAddrs) && null != syncStateInfo && StringUtils.isNotEmpty(syncStateInfo.getMasterAddress())) {
                String remark = String.format("Broker %s is still alive, clean up failure", requestHeader.getBrokerName());
                result.setCodeAndRemark(ResponseCode.CONTROLLER_INVALID_CLEAN_BROKER_METADATA, remark);
                return result;
            }
            if (StringUtils.isNotBlank(brokerAddrs)) {
                brokerAddressSet = Stream.of(brokerAddrs.split(";")).collect(Collectors.toSet());
                for (String brokerAddr : brokerAddressSet) {
                    if (brokerAlivePredicate.test(clusterName, brokerAddr)) {
                        String remark = String.format("Broker [%s,  %s] is still alive, clean up failure", requestHeader.getBrokerName(), brokerAddr);
                        result.setCodeAndRemark(ResponseCode.CONTROLLER_INVALID_CLEAN_BROKER_METADATA, remark);
                        return result;
                    }
                }
            }
        }
        if (isContainsBroker(brokerName)) {
            final CleanBrokerDataEvent event = new CleanBrokerDataEvent(brokerName, brokerAddressSet);
            result.addEvent(event);
            return result;
        }
        result.setCodeAndRemark(ResponseCode.CONTROLLER_INVALID_CLEAN_BROKER_METADATA, String.format("Broker %s is not existed,clean broker data failure.", brokerName));
        return result;
    }

    /**
     * Apply events to memory statemachine.
     *
     * @param event event message
     */
    public void applyEvent(final EventMessage event) {
        final EventType type = event.getEventType();
        switch (type) {
            case ALTER_SYNC_STATE_SET_EVENT:
                handleAlterSyncStateSet((AlterSyncStateSetEvent) event);
                break;
            case APPLY_BROKER_ID_EVENT:
                handleApplyBrokerId((ApplyBrokerIdEvent) event);
                break;
            case ELECT_MASTER_EVENT:
                handleElectMaster((ElectMasterEvent) event);
                break;
            case CLEAN_BROKER_DATA_EVENT:
                handleCleanBrokerDataEvent((CleanBrokerDataEvent) event);
                break;
            default:
                break;
        }
    }

    private void handleAlterSyncStateSet(final AlterSyncStateSetEvent event) {
        final String brokerName = event.getBrokerName();
        if (isContainsBroker(brokerName)) {
            final SyncStateInfo syncStateInfo = this.syncStateSetInfoTable.get(brokerName);
            syncStateInfo.updateSyncStateSetInfo(event.getNewSyncStateSet());
        }
    }

    private void handleApplyBrokerId(final ApplyBrokerIdEvent event) {
        final String brokerName = event.getBrokerName();
        if (isContainsBroker(brokerName)) {
            final BrokerInfo brokerInfo = this.replicaInfoTable.get(brokerName);
            if (!brokerInfo.isBrokerExist(event.getBrokerAddress())) {
                brokerInfo.addBroker(event.getBrokerAddress(), event.getNewBrokerId());
            }
        }
    }

    private void handleElectMaster(final ElectMasterEvent event) {
        final String brokerName = event.getBrokerName();
        final String newMaster = event.getNewMasterAddress();
        if (isContainsBroker(brokerName)) {
            final SyncStateInfo syncStateInfo = this.syncStateSetInfoTable.get(brokerName);

            if (event.getNewMasterElected()) {
                // Record new master
                syncStateInfo.updateMasterInfo(newMaster);

                // Record new newSyncStateSet list
                final HashSet<String> newSyncStateSet = new HashSet<>();
                newSyncStateSet.add(newMaster);
                syncStateInfo.updateSyncStateSetInfo(newSyncStateSet);
            } else {
                // If new master was not elected, which means old master was shutdown and the newSyncStateSet list had no more replicas
                // So we should delete old master, but retain newSyncStateSet list.
                syncStateInfo.updateMasterInfo("");
            }
        } else {
            // When the first replicas of a broker come online,
            // we can create memory meta information for the broker, and regard it as master
            final String clusterName = event.getClusterName();
            final BrokerInfo brokerInfo = new BrokerInfo(clusterName, brokerName);
            brokerInfo.addBroker(newMaster, 1L);
            final SyncStateInfo syncStateInfo = new SyncStateInfo(clusterName, brokerName, newMaster);
            this.syncStateSetInfoTable.put(brokerName, syncStateInfo);
            this.replicaInfoTable.put(brokerName, brokerInfo);
        }
    }

    private void handleCleanBrokerDataEvent(final CleanBrokerDataEvent event) {

        final String brokerName = event.getBrokerName();
        final Set<String> brokerAddressSet = event.getBrokerAddressSet();

        if (null == brokerAddressSet || brokerAddressSet.isEmpty()) {
            this.replicaInfoTable.remove(brokerName);
            this.syncStateSetInfoTable.remove(brokerName);
            return;
        }
        if (!isContainsBroker(brokerName)) {
            return;
        }
        final BrokerInfo brokerInfo = this.replicaInfoTable.get(brokerName);
        final SyncStateInfo syncStateInfo = this.syncStateSetInfoTable.get(brokerName);
        for (String brokerAddress : brokerAddressSet) {
            brokerInfo.removeBrokerAddress(brokerAddress);
            syncStateInfo.removeSyncState(brokerAddress);
        }
        if (brokerInfo.getBrokerIdTable().isEmpty()) {
            this.replicaInfoTable.remove(brokerName);
        }
        if (syncStateInfo.getSyncStateSet().isEmpty()) {
            this.syncStateSetInfoTable.remove(brokerName);
        }
    }

    /**
     * Is the broker existed in the memory metadata
     *
     * @return true if both existed in replicaInfoTable and inSyncReplicasInfoTable
     */
    private boolean isContainsBroker(final String brokerName) {
        return this.replicaInfoTable.containsKey(brokerName) && this.syncStateSetInfoTable.containsKey(brokerName);
    }
}

~~~

**Result 2**

~~~
exit code 0, 0.2s
./broker/src/test/java/org/apache/rocketmq/broker/controller/ReplicasManagerTest.java
./controller/src/test/java/org/apache/rocketmq/controller/impl/controller/impl/DLedgerControllerTest.java
./controller/src/test/java/org/apache/rocketmq/controller/impl/controller/impl/DefaultBrokerHeartbeatManagerTest.java
./controller/src/test/java/org/apache/rocketmq/controller/impl/controller/impl/manager/ReplicasInfoManagerTest.java
./controller/src/test/java/org/apache/rocketmq/controller/impl/controller/ControllerManagerTest.java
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
package org.apache.rocketmq.controller.impl.controller.impl.manager;

import java.util.HashSet;
import java.util.List;
import java.util.Set;

import org.apache.rocketmq.common.ControllerConfig;
import org.apache.rocketmq.common.protocol.ResponseCode;
import org.apache.rocketmq.common.protocol.body.SyncStateSet;
import org.apache.rocketmq.common.protocol.header.namesrv.controller.AlterSyncStateSetRequestHeader;
import org.apache.rocketmq.common.protocol.header.namesrv.controller.AlterSyncStateSetResponseHeader;
import org.apache.rocketmq.common.protocol.header.namesrv.controller.CleanControllerBrokerDataRequestHeader;
import org.apache.rocketmq.common.protocol.header.namesrv.controller.RegisterBrokerToControllerRequestHeader;
import org.apache.rocketmq.common.protocol.header.namesrv.controller.RegisterBrokerToControllerResponseHeader;
import org.apache.rocketmq.common.protocol.header.namesrv.controller.ElectMasterRequestHeader;
import org.apache.rocketmq.common.protocol.header.namesrv.controller.ElectMasterResponseHeader;
import org.apache.rocketmq.common.protocol.header.namesrv.controller.GetReplicaInfoRequestHeader;
import org.apache.rocketmq.common.protocol.header.namesrv.controller.GetReplicaInfoResponseHeader;
import org.apache.rocketmq.controller.elect.ElectPolicy;
import org.apache.rocketmq.controller.elect.impl.DefaultElectPolicy;
import org.apache.rocketmq.controller.impl.DefaultBrokerHeartbeatManager;
import org.apache.rocketmq.controller.impl.manager.ReplicasInfoManager;
import org.apache.rocketmq.controller.impl.event.ControllerResult;
import org.apache.rocketmq.controller.impl.event.ElectMasterEvent;
import org.apache.rocketmq.controller.impl.event.EventMessage;
import org.apache.rocketmq.remoting.protocol.RemotingSerializable;
import org.junit.After;
import org.junit.Before;
import org.junit.Test;

import static org.junit.Assert.assertArrayEquals;
import static org.junit.Assert.assertEquals;
import static org.junit.Assert.assertFalse;
import static org.junit.Assert.assertNotEquals;
import static org.junit.Assert.assertTrue;

public class ReplicasInfoManagerTest {
    private ReplicasInfoManager replicasInfoManager;

    private DefaultBrokerHeartbeatManager heartbeatManager;

    @Before
    public void init() {
        final ControllerConfig config = new ControllerConfig();
        config.setEnableElectUncleanMaster(false);
        config.setScanNotActiveBrokerInterval(300000000);
        this.replicasInfoManager = new ReplicasInfoManager(config);
        this.heartbeatManager = new DefaultBrokerHeartbeatManager(config);
        this.heartbeatManager.start();
    }

    @After
    public void destroy() {
        this.replicasInfoManager = null;
        this.heartbeatManager.shutdown();
        this.heartbeatManager = null;
    }

    public boolean registerNewBroker(String clusterName, String brokerName, String brokerAddress,
        boolean isFirstRegisteredBroker) {
        // Register new broker
        final RegisterBrokerToControllerRequestHeader registerRequest =
            new RegisterBrokerToControllerRequestHeader(clusterName, brokerName, brokerAddress);
        final ControllerResult<RegisterBrokerToControllerResponseHeader> registerResult = this.replicasInfoManager.registerBroker(registerRequest);
        apply(registerResult.getEvents());

        if (isFirstRegisteredBroker) {
            final ControllerResult<GetReplicaInfoResponseHeader> getInfoResult = this.replicasInfoManager.getReplicaInfo(new GetReplicaInfoRequestHeader(brokerName));
            final GetReplicaInfoResponseHeader replicaInfo = getInfoResult.getResponse();
            assertEquals(replicaInfo.getMasterAddress(), brokerAddress);
            assertEquals(replicaInfo.getMasterEpoch(), 1);
        } else {
            final RegisterBrokerToControllerResponseHeader response = registerResult.getResponse();
            assertTrue(response.getBrokerId() > 0);
        }
        return true;
    }

    private boolean alterNewInSyncSet(String brokerName, String masterAddress, int masterEpoch,
        Set<String> newSyncStateSet, int syncStateSetEpoch) {
        final AlterSyncStateSetRequestHeader alterRequest =
            new AlterSyncStateSetRequestHeader(brokerName, masterAddress, masterEpoch);
        final ControllerResult<AlterSyncStateSetResponseHeader> result = this.replicasInfoManager.alterSyncStateSet(alterRequest, new SyncStateSet(newSyncStateSet, syncStateSetEpoch), (va1, va2) -> true);
        apply(result.getEvents());

        final ControllerResult<GetReplicaInfoResponseHeader> resp = this.replicasInfoManager.getReplicaInfo(new GetReplicaInfoRequestHeader(brokerName));

...[3684 characters omitted]...
  System.out.println(response);
        assertEquals(response.getMasterEpoch(), 2);
        assertFalse(response.getNewMasterAddress().isEmpty());
        assertEquals("127.0.0.1:9001", response.getNewMasterAddress());
    }

    @Test
    public void testElectMasterPreferHigherOffsetWhenEpochEquals() {
        mockMetaData();
        final ElectMasterRequestHeader request = new ElectMasterRequestHeader("broker1");
        ElectPolicy electPolicy = new DefaultElectPolicy(this.heartbeatManager::isBrokerActive, this.heartbeatManager::getBrokerLiveInfo);
        mockHeartbeatDataHigherOffset();
        final ControllerResult<ElectMasterResponseHeader> cResult = this.replicasInfoManager.electMaster(request,
            electPolicy);
        System.out.println(cResult.getResponseCode());
        final ElectMasterResponseHeader response = cResult.getResponse();
        System.out.println(response);
        assertEquals(response.getMasterEpoch(), 2);
        assertFalse(response.getNewMasterAddress().isEmpty());
        assertEquals("127.0.0.1:9002", response.getNewMasterAddress());
    }

    @Test
    public void testElectMaster() {
        mockMetaData();
        final ElectMasterRequestHeader request = new ElectMasterRequestHeader("broker1");
        final ControllerResult<ElectMasterResponseHeader> cResult = this.replicasInfoManager.electMaster(request,
            new DefaultElectPolicy((clusterName, brokerAddress) -> !brokerAddress.equals("127.0.0.1:9000"), null));
        final ElectMasterResponseHeader response = cResult.getResponse();
        assertEquals(response.getMasterEpoch(), 2);
        assertFalse(response.getNewMasterAddress().isEmpty());
        assertNotEquals(response.getNewMasterAddress(), "127.0.0.1:9000");

        final Set<String> brokerSet = new HashSet<>();
        brokerSet.add("127.0.0.1:9000");
        brokerSet.add("127.0.0.1:9001");
        brokerSet.add("127.0.0.1:9002");
        final ElectMasterRequestHeader assignRequest = new ElectMasterRequestHeader("cluster1", "broker1", "127.0.0.1:9000");
        final ControllerResult<ElectMasterResponseHeader> cResult1 = this.replicasInfoManager.electMaster(assignRequest,
            new DefaultElectPolicy((clusterName, brokerAddress) -> brokerAddress.contains("127.0.0.1:9000"), null));
        assertEquals(cResult1.getResponseCode(), ResponseCode.CONTROLLER_INVALID_REQUEST);

        final ElectMasterRequestHeader assignRequest1 = new ElectMasterRequestHeader("cluster1", "broker1", "127.0.0.1:9001");
        final ControllerResult<ElectMasterResponseHeader> cResult2 = this.replicasInfoManager.electMaster(assignRequest1,
            new DefaultElectPolicy((clusterName, brokerAddress) -> brokerAddress.equals("127.0.0.1:9000"), null));
        assertEquals(cResult2.getResponseCode(), ResponseCode.CONTROLLER_MASTER_NOT_AVAILABLE);

        final ElectMasterRequestHeader assignRequest2 = new ElectMasterRequestHeader("cluster1", "broker1", "127.0.0.1:9001");
        final ControllerResult<ElectMasterResponseHeader> cResult3 = this.replicasInfoManager.electMaster(assignRequest2,
            new DefaultElectPolicy((clusterName, brokerAddress) -> !brokerAddress.equals("127.0.0.1:9000"), null));
        assertEquals(cResult3.getResponseCode(), ResponseCode.SUCCESS);
        final ElectMasterResponseHeader response3 = cResult3.getResponse();
        assertEquals(response3.getNewMasterAddress(), "127.0.0.1:9001");
        assertEquals(response.getMasterEpoch(), 2);
        assertFalse(response.getNewMasterAddress().isEmpty());
        assertNotEquals(response.getNewMasterAddress(), "127.0.0.1:9000");

    }

    @Test
    public void testAllReplicasShutdownAndRestart() {
        mockMetaData();
        final HashSet<String> newSyncStateSet = new HashSet<>();
        newSyncStateSet.add("127.0.0.1:9000");
        assertTrue(alterNewInSyncSet("broker1", "127.0.0.1:9000", 1, newSyncStateSet, 2));

        // Now we trigger electMaster api, which means the old master is shutdown and want to elect a new master.
        // However, the syncStateSet in statemachine is {"127.0.0.1:9000"}, not more replicas can be elected as master, it will be failed.
        final ElectMasterRequestHeader electRequest = new ElectMasterRequestHeader("broker1");
        final ControllerResult<ElectMasterResponseHeader> cResult = this.replicasInfoManager.electMaster(electRequest,
            new DefaultElectPolicy((clusterName, brokerAddress) -> !brokerAddress.equals("127.0.0.1:9000"), null));
        final List<EventMessage> events = cResult.getEvents();
        assertEquals(events.size(), 1);
        final ElectMasterEvent event = (ElectMasterEvent) events.get(0);
        assertFalse(event.getNewMasterElected());

        apply(cResult.getEvents());

        final GetReplicaInfoResponseHeader replicaInfo = this.replicasInfoManager.getReplicaInfo(new GetReplicaInfoRequestHeader("broker1")).getResponse();
        assertEquals(replicaInfo.getMasterAddress(), "");
        assertEquals(replicaInfo.getMasterEpoch(), 2);
    }

    @Test
    public void testCleanBrokerData() {
        mockMetaData();
        CleanControllerBrokerDataRequestHeader header1 = new CleanControllerBrokerDataRequestHeader("cluster1", "broker1", "127.0.0.1:9000");
        ControllerResult<Void> result1 = this.replicasInfoManager.cleanBrokerData(header1, (cluster, brokerAddr) -> true);
        assertEquals(ResponseCode.CONTROLLER_INVALID_CLEAN_BROKER_METADATA, result1.getResponseCode());

        CleanControllerBrokerDataRequestHeader header2 = new CleanControllerBrokerDataRequestHeader("cluster1", "broker1", null);
        ControllerResult<Void> result2 = this.replicasInfoManager.cleanBrokerData(header2, (cluster, brokerAddr) -> true);
        assertEquals(ResponseCode.CONTROLLER_INVALID_CLEAN_BROKER_METADATA, result2.getResponseCode());
        assertEquals("Broker broker1 is still alive, clean up failure", result2.getRemark());

        CleanControllerBrokerDataRequestHeader header3 = new CleanControllerBrokerDataRequestHeader("cluster1", "broker1", "127.0.0.1:9000");
        ControllerResult<Void> result3 = this.replicasInfoManager.cleanBrokerData(header3, (cluster, brokerAddr) -> false);
        assertEquals(ResponseCode.SUCCESS, result3.getResponseCode());

        CleanControllerBrokerDataRequestHeader header4 = new CleanControllerBrokerDataRequestHeader("cluster1", "broker1", "127.0.0.1:9000;127.0.0.1:9001;127.0.0.1:9002");
        ControllerResult<Void> result4 = this.replicasInfoManager.cleanBrokerData(header4, (cluster, brokerAddr) -> false);
        assertEquals(ResponseCode.SUCCESS, result4.getResponseCode());

        CleanControllerBrokerDataRequestHeader header5 = new CleanControllerBrokerDataRequestHeader("cluster1", "broker12", "127.0.0.1:9000;127.0.0.1:9001;127.0.0.1:9002", true);
        ControllerResult<Void> result5 = this.replicasInfoManager.cleanBrokerData(header5, (cluster, brokerAddr) -> false);
        assertEquals(ResponseCode.CONTROLLER_INVALID_CLEAN_BROKER_METADATA, result5.getResponseCode());
        assertEquals("Broker broker12 is not existed,clean broker data failure.", result5.getRemark());

        CleanControllerBrokerDataRequestHeader header6 = new CleanControllerBrokerDataRequestHeader(null, "broker12", "127.0.0.1:9000;127.0.0.1:9001;127.0.0.1:9002", true);
        ControllerResult<Void> result6 = this.replicasInfoManager.cleanBrokerData(header6, (cluster, brokerAddr) -> cluster != null);
        assertEquals(ResponseCode.CONTROLLER_INVALID_CLEAN_BROKER_METADATA, result6.getResponseCode());

        CleanControllerBrokerDataRequestHeader header7 = new CleanControllerBrokerDataRequestHeader(null, "broker1", "127.0.0.1:9000;127.0.0.1:9001;127.0.0.1:9002", true);
        ControllerResult<Void> result7 = this.replicasInfoManager.cleanBrokerData(header7, (cluster, brokerAddr) -> false);
        assertEquals(ResponseCode.SUCCESS, result7.getResponseCode());

    }
}
    public static final int TRANSACTION_SHOULD_COMMIT = 200;

    public static final int TRANSACTION_SHOULD_ROLLBACK = 201;

    public static final int TRANSACTION_STATE_UNKNOW = 202;

    public static final int TRANSACTION_STATE_GROUP_WRONG = 203;
    public static final int NO_BUYER_ID = 204;

    public static final int NOT_IN_CURRENT_UNIT = 205;

    public static final int CONSUMER_NOT_ONLINE = 206;

    public static final int CONSUME_MSG_TIMEOUT = 207;

    public static final int NO_MESSAGE = 208;

    public static final int UPDATE_AND_CREATE_ACL_CONFIG_FAILED = 209;

    public static final int DELETE_ACL_CONFIG_FAILED = 210;

    public static final int UPDATE_GLOBAL_WHITE_ADDRS_CONFIG_FAILED = 211;

    public static final int POLLING_FULL = 209;

    public static final int POLLING_TIMEOUT = 210;

    public static final int BROKER_NOT_EXIST = 211;

    public static final int BROKER_DISPATCH_NOT_COMPLETE = 212;

    public static final int BROADCAST_CONSUMPTION = 213;

    public static final int FLOW_CONTROL = 215;

    public static final int NOT_LEADER_FOR_QUEUE = 501;

    public static final int RPC_UNKNOWN = -1000;
    public static final int RPC_ADDR_IS_NULL = -1002;
    public static final int RPC_SEND_TO_CHANNEL_FAILED = -1004;
    public static final int RPC_TIME_OUT = -1006;

    /**
     * Controller response code
     */
    public static final int CONTROLLER_FENCED_MASTER_EPOCH = 2000;
    public static final int CONTROLLER_FENCED_SYNC_STATE_SET_EPOCH = 2001;
    public static final int CONTROLLER_INVALID_MASTER = 2002;
    public static final int CONTROLLER_INVALID_REPLICAS = 2003;
    public static final int CONTROLLER_MASTER_NOT_AVAILABLE = 2004;
    public static final int CONTROLLER_INVALID_REQUEST = 2005;
    public static final int CONTROLLER_BROKER_NOT_ALIVE = 2006;
    public static final int CONTROLLER_NOT_LEADER = 2007;

    public static final int CONTROLLER_BROKER_METADATA_NOT_EXIST = 2008;

    public static final int CONTROLLER_INVALID_CLEAN_BROKER_METADATA = 2009;

}

~~~

#### 3. bash

~~~
cd /testbed; sed -n 60,235p controller/src/main/java/org/apache/rocketmq/controller/impl/manager/ReplicasInfoManager.java
~~~

**Result 3**

~~~
exit code 0, 0.1s
 */
public class ReplicasInfoManager {
    private static final InternalLogger log = InternalLoggerFactory.getLogger(LoggerName.CONTROLLER_LOGGER_NAME);
    private final ControllerConfig controllerConfig;
    private final Map<String/* brokerName */, BrokerInfo> replicaInfoTable;
    private final Map<String/* brokerName */, SyncStateInfo> syncStateSetInfoTable;

    public ReplicasInfoManager(final ControllerConfig config) {
        this.controllerConfig = config;
        this.replicaInfoTable = new HashMap<>();
        this.syncStateSetInfoTable = new HashMap<>();
    }

    public ControllerResult<AlterSyncStateSetResponseHeader> alterSyncStateSet(
        final AlterSyncStateSetRequestHeader request, final SyncStateSet syncStateSet,
        final BiPredicate<String, String> brokerAlivePredicate) {
        final String brokerName = request.getBrokerName();
        final ControllerResult<AlterSyncStateSetResponseHeader> result = new ControllerResult<>(new AlterSyncStateSetResponseHeader());
        final AlterSyncStateSetResponseHeader response = result.getResponse();

        if (isContainsBroker(brokerName)) {
            final Set<String> newSyncStateSet = syncStateSet.getSyncStateSet();
            final SyncStateInfo syncStateInfo = this.syncStateSetInfoTable.get(brokerName);
            final BrokerInfo brokerInfo = this.replicaInfoTable.get(brokerName);

            // Check whether the oldSyncStateSet is equal with newSyncStateSet
            final Set<String> oldSyncStateSet = syncStateInfo.getSyncStateSet();
            if (oldSyncStateSet.size() == newSyncStateSet.size() && oldSyncStateSet.containsAll(newSyncStateSet)) {
                String err = "The newSyncStateSet is equal with oldSyncStateSet, no needed to update syncStateSet";
                log.warn("{}", err);
                result.setCodeAndRemark(ResponseCode.CONTROLLER_INVALID_REQUEST, err);
                return result;
            }

            // Check master
            if (!syncStateInfo.getMasterAddress().equals(request.getMasterAddress())) {
                String err = String.format("Rejecting alter syncStateSet request because the current leader is:{%s}, not {%s}",
                    syncStateInfo.getMasterAddress(), request.getMasterAddress());
                log.error("{}", err);
                result.setCodeAndRemark(ResponseCode.CONTROLLER_INVALID_MASTER, err);
                return result;
            }

            // Check master epoch
            if (request.getMasterEpoch() != syncStateInfo.getMasterEpoch()) {
                String err = String.format("Rejecting alter syncStateSet request because the current master epoch is:{%d}, not {%d}",
                    syncStateInfo.getMasterEpoch(), request.getMasterEpoch());
                log.error("{}", err);
                result.setCodeAndRemark(ResponseCode.CONTROLLER_FENCED_MASTER_EPOCH, err);
                return result;
            }

            // Check syncStateSet epoch
            if (syncStateSet.getSyncStateSetEpoch() != syncStateInfo.getSyncStateSetEpoch()) {
                String err = String.format("Rejecting alter syncStateSet request because the current syncStateSet epoch is:{%d}, not {%d}",
                    syncStateInfo.getSyncStateSetEpoch(), syncStateSet.getSyncStateSetEpoch());
                log.error("{}", err);
                result.setCodeAndRemark(ResponseCode.CONTROLLER_FENCED_SYNC_STATE_SET_EPOCH, err);
                return result;
            }

            // Check newSyncStateSet correctness
            for (String replicas : newSyncStateSet) {
                if (!brokerInfo.isBrokerExist(replicas)) {
                    String err = String.format("Rejecting alter syncStateSet request because the replicas {%s} don't exist", replicas);
                    log.error("{}", err);
                    result.setCodeAndRemark(ResponseCode.CONTROLLER_INVALID_REPLICAS, err);
                    return result;
                }
                if (!brokerAlivePredicate.test(brokerInfo.getClusterName(), replicas)) {
                    String err = String.format("Rejecting alter syncStateSet request because the replicas {%s} don't alive", replicas);
                    log.error(err);
                    result.setCodeAndRemark(ResponseCode.CONTROLLER_BROKER_NOT_ALIVE, err);
                    return result;
                }
            }

            if (!newSyncStateSet.contains(syncStateInfo.getMasterAddress())) {
                String err = String.format("Rejecting alter syncStateSet request because the newSyncStateSet don't contains origin leader {%s}", syncStateInfo.getMasterAddress());
                log.error(err);
                result.setCodeAndRemark(ResponseCode.CONTROLLER_INVALID_REQUEST, err);
                return result;
            }

            // Generate event
            int epoch = syncStateInfo.getSyncStateSetEpoch() + 1;
            response.setNewSyncStateSetEpoch(epoch);
            result.setBody(new SyncStateSet(newSyncStateSet, epoch).encode());
            final AlterSyncStateSetEvent event = new AlterSyncStateSetEvent(brokerName, newSyncStateSet);
            result.addEvent(event);
            return result;
        }
        result.setCodeAndRemark(ResponseCode.CONTROLLER_INVALID_REQUEST, "Broker metadata is not existed");
        return result;
    }

    public ControllerResult<ElectMasterResponseHeader> electMaster(final ElectMasterRequestHeader request,
        final ElectPolicy electPolicy) {
        final String brokerName = request.getBrokerName();
        final String assignBrokerAddress = request.getBrokerAddress();
        final ControllerResult<ElectMasterResponseHeader> result = new ControllerResult<>(new ElectMasterResponseHeader());
        if (isContainsBroker(brokerName)) {
            final SyncStateInfo syncStateInfo = this.syncStateSetInfoTable.get(brokerName);
            final BrokerInfo brokerInfo = this.replicaInfoTable.get(brokerName);
            final Set<String> syncStateSet = syncStateInfo.getSyncStateSet();
            final String oldMaster = syncStateInfo.getMasterAddress();
            Set<String> allReplicaBrokers = controllerConfig.isEnableElectUncleanMaster() ? brokerInfo.getAllBroker() : null;

            // elect by policy
            String newMaster = electPolicy.elect(brokerInfo.getClusterName(), syncStateSet, allReplicaBrokers, oldMaster, assignBrokerAddress);
            if (StringUtils.isNotEmpty(newMaster) && newMaster.equals(oldMaster)) {
                // old master still valid, change nothing
                String err = String.format("The old master %s is still alive, not need to elect new master for broker %s", oldMaster, brokerInfo.getBrokerName());
                log.warn("{}", err);
                result.setCodeAndRemark(ResponseCode.CONTROLLER_INVALID_REQUEST, err);
                return result;
            }
            // a new master is elected
            if (StringUtils.isNotEmpty(newMaster)) {
                final int masterEpoch = this.syncStateSetInfoTable.get(brokerName).getMasterEpoch();
                final int syncStateSetEpoch = this.syncStateSetInfoTable.get(brokerName).getSyncStateSetEpoch();
                final ElectMasterResponseHeader response = result.getResponse();
                response.setNewMasterAddress(newMaster);
                response.setMasterEpoch(masterEpoch + 1);
                response.setSyncStateSetEpoch(syncStateSetEpoch);
                BrokerMemberGroup brokerMemberGroup = buildBrokerMemberGroup(brokerName);
                if (null != brokerMemberGroup) {
                    response.setBrokerMemberGroup(brokerMemberGroup);
                    result.setBody(brokerMemberGroup.encode());
                }
                final ElectMasterEvent event = new ElectMasterEvent(brokerName, newMaster);
                result.addEvent(event);
                return result;
            }
            // If elect failed, we still need to apply an ElectMasterEvent to tell the statemachine
            // that the master was shutdown and no new master was elected.
            final ElectMasterEvent event = new ElectMasterEvent(false, brokerName);
            result.addEvent(event);
            result.setCodeAndRemark(ResponseCode.CONTROLLER_MASTER_NOT_AVAILABLE, "Failed to elect a new broker master");
            return result;
        }
        result.setCodeAndRemark(ResponseCode.CONTROLLER_INVALID_REQUEST, "Broker metadata is not existed");
        return result;
    }

    private BrokerMemberGroup buildBrokerMemberGroup(final String brokerName) {
        if (isContainsBroker(brokerName)) {
            final BrokerInfo brokerInfo = this.replicaInfoTable.get(brokerName);
            final BrokerMemberGroup group = new BrokerMemberGroup(brokerInfo.getClusterName(), brokerName);
            final HashMap<String, Long> brokerIdTable = brokerInfo.getBrokerIdTable();
            final HashMap<Long, String> memberGroup = new HashMap<>();
            brokerIdTable.forEach((addr, id) -> memberGroup.put(id, addr));
            group.setBrokerAddrs(memberGroup);
            return group;
        }
        return null;
    }

    public ControllerResult<RegisterBrokerToControllerResponseHeader> registerBroker(
        final RegisterBrokerToControllerRequestHeader request) {
        final String brokerName = request.getBrokerName();
        final String brokerAddress = request.getBrokerAddress();
        final ControllerResult<RegisterBrokerToControllerResponseHeader> result = new ControllerResult<>(new RegisterBrokerToControllerResponseHeader());
        final RegisterBrokerToControllerResponseHeader response = result.getResponse();
        boolean canBeElectedAsMaster;
        if (isContainsBroker(brokerName)) {
            final SyncStateInfo syncStateInfo = this.syncStateSetInfoTable.get(brokerName);
            final BrokerInfo brokerInfo = this.replicaInfoTable.get(brokerName);

            // Get brokerId.
            long brokerId;
            if (!brokerInfo.isBrokerExist(brokerAddress)) {
                // If this broker replicas is first time come online, we need to apply a new id for this replicas.
                brokerId = brokerInfo.newBrokerId();
                final ApplyBrokerIdEvent applyIdEvent = new ApplyBrokerIdEvent(request.getBrokerName(), brokerAddress, brokerId);
                result.addEvent(applyIdEvent);

~~~

#### 4. bash

~~~
cd /testbed; grep -rnE "ResponseCode\.?(CONTROLLER_|SYSTEM_|REQUEST_)|[^_]CONTROLLER_(INVALID|MASTER|FENCED|BROKER_(NOT|META))|\b200[0-9]\b" --include=*.java controller broker/src/main/java/org/apache/rocketmq/broker/controller broker/src/main/java/org/apache/rocketmq/broker/out broker/src/test/java/org/apache/rocketmq/broker/controller tools client/src/main/java/org/apache/rocketmq/client/impl/MQClientAPIImpl.java namesrv docs | grep -iE "controller" | cut -c1-260; grep -rln "INVALID_REQUEST\|FENCED_MASTER" . --include=*.md --include=*.java
~~~

**Result 4**

~~~
exit code 0, 0.3s
controller/src/main/java/org/apache/rocketmq/controller/impl/DLedgerController.java:299:                final RemotingCommand command = RemotingCommand.createResponseCommand(ResponseCode.CONTROLLER_NOT_LEADER, "The controller is not in leader state");
controller/src/main/java/org/apache/rocketmq/controller/impl/DefaultBrokerHeartbeatManager.java:60:        this.scheduledService.scheduleAtFixedRate(this::scanNotActiveBroker, 2000, this.controllerConfig.getScanNotActiveBrokerInterval(), TimeUnit.MILLISECONDS)
controller/src/main/java/org/apache/rocketmq/controller/impl/manager/ReplicasInfoManager.java:90:                result.setCodeAndRemark(ResponseCode.CONTROLLER_INVALID_REQUEST, err);
controller/src/main/java/org/apache/rocketmq/controller/impl/manager/ReplicasInfoManager.java:99:                result.setCodeAndRemark(ResponseCode.CONTROLLER_INVALID_MASTER, err);
controller/src/main/java/org/apache/rocketmq/controller/impl/manager/ReplicasInfoManager.java:108:                result.setCodeAndRemark(ResponseCode.CONTROLLER_FENCED_MASTER_EPOCH, err);
controller/src/main/java/org/apache/rocketmq/controller/impl/manager/ReplicasInfoManager.java:117:                result.setCodeAndRemark(ResponseCode.CONTROLLER_FENCED_SYNC_STATE_SET_EPOCH, err);
controller/src/main/java/org/apache/rocketmq/controller/impl/manager/ReplicasInfoManager.java:126:                    result.setCodeAndRemark(ResponseCode.CONTROLLER_INVALID_REPLICAS, err);
controller/src/main/java/org/apache/rocketmq/controller/impl/manager/ReplicasInfoManager.java:132:                    result.setCodeAndRemark(ResponseCode.CONTROLLER_BROKER_NOT_ALIVE, err);
controller/src/main/java/org/apache/rocketmq/controller/impl/manager/ReplicasInfoManager.java:140:                result.setCodeAndRemark(ResponseCode.CONTROLLER_INVALID_REQUEST, err);
controller/src/main/java/org/apache/rocketmq/controller/impl/manager/ReplicasInfoManager.java:152:        result.setCodeAndRemark(ResponseCode.CONTROLLER_INVALID_REQUEST, "Broker metadata is not existed");
controller/src/main/java/org/apache/rocketmq/controller/impl/manager/ReplicasInfoManager.java:174:                result.setCodeAndRemark(ResponseCode.CONTROLLER_INVALID_REQUEST, err);
controller/src/main/java/org/apache/rocketmq/controller/impl/manager/ReplicasInfoManager.java:198:            result.setCodeAndRemark(ResponseCode.CONTROLLER_MASTER_NOT_AVAILABLE, "Failed to elect a new broker master");
controller/src/main/java/org/apache/rocketmq/controller/impl/manager/ReplicasInfoManager.java:201:        result.setCodeAndRemark(ResponseCode.CONTROLLER_INVALID_REQUEST, "Broker metadata is not existed");
controller/src/main/java/org/apache/rocketmq/controller/impl/manager/ReplicasInfoManager.java:274:        result.setCodeAndRemark(ResponseCode.CONTROLLER_INVALID_REQUEST, "The broker has not master, and this new registered broker can't not be elected as master
controller/src/main/java/org/apache/rocketmq/controller/impl/manager/ReplicasInfoManager.java:295:        result.setCodeAndRemark(ResponseCode.CONTROLLER_BROKER_METADATA_NOT_EXIST, "Broker metadata is not existed");
controller/src/main/java/org/apache/rocketmq/controller/impl/manager/ReplicasInfoManager.java:337:                result.setCodeAndRemark(ResponseCode.CONTROLLER_INVALID_CLEAN_BROKER_METADATA, remark);
controller/src/main/java/org/apache/rocketmq/controller/impl/manager/ReplicasInfoManager.java:345:                        result.setCodeAndRemark(ResponseCode.CONTROLLER_INVALID_CLEAN_BROKER_METADATA, remark);
controller/src/main/java/org/apache/rocketmq/controller/impl/manager/ReplicasInfoManager.java:356:        result.setCodeAndRemark(ResponseCode.CONTROLLER_INVALID_CLEAN_BROKER_METADATA, String.format("Broker %s is not existed,clean broker data failure.", broker
controller/src/main/java/org/apache/rocketmq/controller/processor/ControllerRequestProcessor.java:165:                return RemotingCommand.createResponseCommand(ResponseCode.REQUEST_CODE_NOT_SUPPORTED, error);
controller/src/main/java/org/apache/rocketmq/controller/processor/ControllerRequestProcessor.java:190:                response.setCode(ResponseCode.SYSTEM_ERROR);
controller/src/main/java/org/apache/rocketmq/controller/processor/ControllerRequestProcessor.java:198:                response.setCode(ResponseCode.SYSTEM_ERROR);
controller/src/main/java/org/apache/rocketmq/controller/processor/ControllerRequestProcessor.java:220:                response.setCode(ResponseCode.SYSTEM_ERROR);
controller/src/test/java/org/apache/rocketmq/controller/impl/controller/impl/DefaultBrokerHeartbeatManagerTest.java:35:        config.setScanNotActiveBrokerInterval(2000);
controller/src/test/java/org/apache/rocketmq/controller/impl/controller/impl/manager/ReplicasInfoManagerTest.java:163:        assertEquals(ResponseCode.CONTROLLER_INVALID_REQUEST, cResult.getResponseCode());
controller/src/test/java/org/apache/rocketmq/controller/impl/controller/impl/manager/ReplicasInfoManagerTest.java:216:        assertEquals(cResult1.getResponseCode(), ResponseCode.CONTROLLER_INVALID_REQUEST);
controller/src/test/java/org/apache/rocketmq/controller/impl/controller/impl/manager/ReplicasInfoManagerTest.java:221:        assertEquals(cResult2.getResponseCode(), ResponseCode.CONTROLLER_MASTER_NOT_AVAILABLE);
controller/src/test/java/org/apache/rocketmq/controller/impl/controller/impl/manager/ReplicasInfoManagerTest.java:264:        assertEquals(ResponseCode.CONTROLLER_INVALID_CLEAN_BROKER_METADATA, result1.getResponseCode());
controller/src/test/java/org/apache/rocketmq/controller/impl/controller/impl/manager/ReplicasInfoManagerTest.java:268:        assertEquals(ResponseCode.CONTROLLER_INVALID_CLEAN_BROKER_METADATA, result2.getResponseCode());
controller/src/test/java/org/apache/rocketmq/controller/impl/controller/impl/manager/ReplicasInfoManagerTest.java:281:        assertEquals(ResponseCode.CONTROLLER_INVALID_CLEAN_BROKER_METADATA, result5.getResponseCode());
controller/src/test/java/org/apache/rocketmq/controller/impl/controller/impl/manager/ReplicasInfoManagerTest.java:286:        assertEquals(ResponseCode.CONTROLLER_INVALID_CLEAN_BROKER_METADATA, result6.getResponseCode());
controller/src/test/java/org/apache/rocketmq/controller/impl/controller/ControllerManagerTest.java:48:import static org.apache.rocketmq.common.protocol.ResponseCode.CONTROLLER_NOT_LEADER;
broker/src/main/java/org/apache/rocketmq/broker/controller/ReplicasManager.java:49:import static org.apache.rocketmq.common.protocol.ResponseCode.CONTROLLER_BROKER_METADATA_NOT_EXIST;
broker/src/main/java/org/apache/rocketmq/broker/controller/ReplicasManager.java:355:                if (exception.getResponseCode() == CONTROLLER_BROKER_METADATA_NOT_EXIST) {
broker/src/main/java/org/apache/rocketmq/broker/out/BrokerOuterAPI.java:130:import static org.apache.rocketmq.common.protocol.ResponseCode.CONTROLLER_NOT_LEADER;
broker/src/main/java/org/apache/rocketmq/broker/out/BrokerOuterAPI.java:131:import static org.apache.rocketmq.common.protocol.ResponseCode.CONTROLLER_BROKER_METADATA_NOT_EXIST;
broker/src/main/java/org/apache/rocketmq/broker/out/BrokerOuterAPI.java:1177:            case CONTROLLER_BROKER_METADATA_NOT_EXIST: {
./common/src/main/java/org/apache/rocketmq/common/protocol/ResponseCode.java
./controller/src/main/java/org/apache/rocketmq/controller/impl/manager/ReplicasInfoManager.java
./controller/src/test/java/org/apache/rocketmq/controller/impl/controller/impl/manager/ReplicasInfoManagerTest.java

~~~

#### 5. bash

~~~
cd /testbed; sed -n 1090,1200p broker/src/main/java/org/apache/rocketmq/broker/out/BrokerOuterAPI.java; sed -n 100,400p controller/src/test/java/org/apache/rocketmq/controller/impl/controller/impl/DLedgerControllerTest.java
~~~

**Result 5**

~~~
exit code 0, 0.2s
            case ResponseCode.SUCCESS: {
                return MessageRequestModeSerializeWrapper.decode(response.getBody(), MessageRequestModeSerializeWrapper.class);
            }
            default:
                break;
        }

        throw new MQBrokerException(response.getCode(), response.getRemark(), addr);
    }

    public GetMetaDataResponseHeader getControllerMetaData(final String controllerAddress) throws Exception {
        final RemotingCommand request = RemotingCommand.createRequestCommand(RequestCode.CONTROLLER_GET_METADATA_INFO, null);
        final RemotingCommand response = this.remotingClient.invokeSync(controllerAddress, request, 3000);
        assert response != null;
        if (response.getCode() == SUCCESS) {
            return (GetMetaDataResponseHeader) response.decodeCommandCustomHeader(GetMetaDataResponseHeader.class);
        }
        throw new MQBrokerException(response.getCode(), response.getRemark());
    }

    /**
     * Alter syncStateSet
     */
    public SyncStateSet alterSyncStateSet(
            final String controllerAddress,
            final String brokerName,
            final String masterAddress, final int masterEpoch,
            final Set<String> newSyncStateSet, final int syncStateSetEpoch) throws Exception {

        final AlterSyncStateSetRequestHeader requestHeader = new AlterSyncStateSetRequestHeader(brokerName, masterAddress, masterEpoch);
        final RemotingCommand request = RemotingCommand.createRequestCommand(RequestCode.CONTROLLER_ALTER_SYNC_STATE_SET, requestHeader);
        request.setBody(new SyncStateSet(newSyncStateSet, syncStateSetEpoch).encode());
        final RemotingCommand response = this.remotingClient.invokeSync(controllerAddress, request, 3000);
        assert response != null;
        switch (response.getCode()) {
            case SUCCESS: {
                assert response.getBody() != null;
                return RemotingSerializable.decode(response.getBody(), SyncStateSet.class);
            }
            case CONTROLLER_NOT_LEADER: {
                throw new MQBrokerException(response.getCode(), "Controller leader was changed");
            }
        }
        throw new MQBrokerException(response.getCode(), response.getRemark());
    }

    /**
     * Register broker to controller
     */
    public RegisterBrokerToControllerResponseHeader registerBrokerToController(
            final String controllerAddress, final String clusterName,
            final String brokerName, final String address, final int epoch, final long maxOffset) throws Exception {

        final RegisterBrokerToControllerRequestHeader requestHeader = new RegisterBrokerToControllerRequestHeader(clusterName, brokerName, address, epoch, maxOffset);
        final RemotingCommand request = RemotingCommand.createRequestCommand(RequestCode.CONTROLLER_REGISTER_BROKER, requestHeader);
        final RemotingCommand response = this.remotingClient.invokeSync(controllerAddress, request, 3000);
        assert response != null;
        switch (response.getCode()) {
            case SUCCESS: {
                return (RegisterBrokerToControllerResponseHeader) response.decodeCommandCustomHeader(RegisterBrokerToControllerResponseHeader.class);
            }
            case CONTROLLER_NOT_LEADER: {
                throw new MQBrokerException(response.getCode(), "Controller leader was changed");
            }
        }
        throw new MQBrokerException(response.getCode(), response.getRemark());
    }

    /**
     * Get broker replica info
     */
    public Pair<GetReplicaInfoResponseHeader, SyncStateSet> getReplicaInfo(final String controllerAddress,
                                                                           final String brokerName, final String brokerAddress) throws Exception {
        final GetReplicaInfoRequestHeader requestHeader = new GetReplicaInfoRequestHeader(brokerName, brokerAddress);
        final RemotingCommand request = RemotingCommand.createRequestCommand(RequestCode.CONTROLLER_GET_REPLICA_INFO, requestHeader);
        final RemotingCommand response = this.remotingClient.invokeSync(controllerAddress, request, 3000);
        assert response != null;
        switch (response.getCode()) {
            case SUCCESS: {
                final GetReplicaInfoResponseHeader header = (GetReplicaInfoResponseHeader) response.decodeCommandCustomHeader(GetReplicaInfoResponseHeader.class);
                assert response.getBody() != null;
                final SyncStateSet stateSet = RemotingSerializable.decode(response.getBody(), SyncStateSet.class);
                return new Pair<>(header, stateSet);
            }
            case CONTROLLER_NOT_LEADER: {
                throw new MQBrokerException(response.getCode(), "Controller leader was changed");
            }
            case CONTROLLER_BROKER_METADATA_NOT_EXIST: {
                throw new MQBrokerException(response.getCode(), response.getRemark());
            }
        }
        throw new MQBrokerException(response.getCode(), response.getRemark());
    }

    /**
     * Send heartbeat to controller
     */
    public void sendHeartbeatToController(final String controllerAddress,
                                          final String clusterName,
                                          final String brokerAddr,
                                          final String brokerName,
                                          final Long brokerId,
                                          final int timeoutMills,
                                          final boolean isInBrokerContainer,
                                          final int epoch,
                                          final long maxOffset,
                                          final long confirmOffset) {
        if (StringUtils.isEmpty(controllerAddress)) {
            return;
        }

    public boolean registerNewBroker(Controller leader, String clusterName, String brokerName, String brokerAddress,

...[2167 characters omitted]...
SyncStateSet.class);
        assertArrayEquals(syncStateSet.getSyncStateSet().toArray(), newSyncStateSet.toArray());
        assertEquals(syncStateSet.getSyncStateSetEpoch(), syncStateSetEpoch + 1);
        return true;
    }

    public DLedgerController waitLeader(final List<DLedgerController> controllers) throws Exception {
        if (controllers.isEmpty()) {
            return null;
        }
        DLedgerController c1 = controllers.get(0);
        DLedgerController dLedgerController = await().atMost(Duration.ofSeconds(10)).until(() -> {
            String leaderId = c1.getMemberState().getLeaderId();
            if (null == leaderId) {
                return null;
            }
            for (DLedgerController controller : controllers) {
                if (controller.getMemberState().getSelfId().equals(leaderId) && controller.isLeaderState()) {
                    System.out.println("New leader " + leaderId);
                    return controller;
                }
            }
            return null;
        }, item -> item != null);
        return dLedgerController;
    }

    public DLedgerController mockMetaData(boolean enableElectUncleanMaster) throws Exception {
        String group = UUID.randomUUID().toString();
        String peers = String.format("n0-localhost:%d;n1-localhost:%d;n2-localhost:%d", 30000, 30001, 30002);
        DLedgerController c0 = launchController(group, peers, "n0", DLedgerConfig.MEMORY, enableElectUncleanMaster);
        DLedgerController c1 = launchController(group, peers, "n1", DLedgerConfig.MEMORY, enableElectUncleanMaster);
        DLedgerController c2 = launchController(group, peers, "n2", DLedgerConfig.MEMORY, enableElectUncleanMaster);
        controllers.add(c0);
        controllers.add(c1);
        controllers.add(c2);

        DLedgerController leader = waitLeader(controllers);

        assertTrue(registerNewBroker(leader, "cluster1", "broker1", "127.0.0.1:9000", true));
        assertTrue(registerNewBroker(leader, "cluster1", "broker1", "127.0.0.1:9001", true));
        assertTrue(registerNewBroker(leader, "cluster1", "broker1", "127.0.0.1:9002", true));
        final RemotingCommand getInfoResponse = leader.getReplicaInfo(new GetReplicaInfoRequestHeader("broker1")).get(10, TimeUnit.SECONDS);
        final GetReplicaInfoResponseHeader replicaInfo = (GetReplicaInfoResponseHeader) getInfoResponse.readCustomHeader();
        assertEquals(replicaInfo.getMasterEpoch(), 1);
        assertEquals(replicaInfo.getMasterAddress(), "127.0.0.1:9000");

        // Try alter sync state set
        final HashSet<String> newSyncStateSet = new HashSet<>();
        newSyncStateSet.add("127.0.0.1:9000");
        newSyncStateSet.add("127.0.0.1:9001");
        newSyncStateSet.add("127.0.0.1:9002");
        assertTrue(alterNewInSyncSet(leader, "broker1", "127.0.0.1:9000", 1, newSyncStateSet, 1));
        return leader;
    }

    public void setBrokerAlivePredicate(DLedgerController controller, String... deathBroker) {
        controller.setBrokerAlivePredicate((clusterName, brokerAddress) -> {
            for (String broker : deathBroker) {
                if (broker.equals(brokerAddress)) {
                    return false;
                }
            }
            return true;
        });
    }

    public void setBrokerElectPolicy(DLedgerController controller, String... deathBroker) {
        controller.setElectPolicy(new DefaultElectPolicy((clusterName, brokerAddress) -> {
            for (String broker : deathBroker) {
                if (broker.equals(brokerAddress)) {
                    return false;
                }
            }
            return true;
        }, null));
    }

    @Test
    public void testElectMaster() throws Exception {
        final DLedgerController leader = mockMetaData(false);
        final ElectMasterRequestHeader request = new ElectMasterRequestHeader("broker1");
        setBrokerElectPolicy(leader, "127.0.0.1:9000");
        final RemotingCommand resp = leader.electMaster(request).get(10, TimeUnit.SECONDS);
        final ElectMasterResponseHeader response = (ElectMasterResponseHeader) resp.readCustomHeader();
        assertEquals(response.getMasterEpoch(), 2);
        assertFalse(response.getNewMasterAddress().isEmpty());
        assertNotEquals(response.getNewMasterAddress(), "127.0.0.1:9000");
    }

    @Test
    public void testAllReplicasShutdownAndRestartWithUnEnableElectUnCleanMaster() throws Exception {
        final DLedgerController leader = mockMetaData(false);
        final HashSet<String> newSyncStateSet = new HashSet<>();
        newSyncStateSet.add("127.0.0.1:9000");

        assertTrue(alterNewInSyncSet(leader, "broker1", "127.0.0.1:9000", 1, newSyncStateSet, 2));

        // Now we trigger electMaster api, which means the old master is shutdown and want to elect a new master.
        // However, the syncStateSet in statemachine is {"127.0.0.1:9000"}, not more replicas can be elected as master, it will be failed.
        final ElectMasterRequestHeader electRequest = new ElectMasterRequestHeader("broker1");
        setBrokerElectPolicy(leader, "127.0.0.1:9000");
        leader.electMaster(electRequest).get(10, TimeUnit.SECONDS);

        final RemotingCommand resp = leader.getReplicaInfo(new GetReplicaInfoRequestHeader("broker1")).
            get(10, TimeUnit.SECONDS);
        final GetReplicaInfoResponseHeader replicaInfo = (GetReplicaInfoResponseHeader) resp.readCustomHeader();
        final SyncStateSet syncStateSet = RemotingSerializable.decode(resp.getBody(), SyncStateSet.class);
        assertEquals(syncStateSet.getSyncStateSet(), newSyncStateSet);
        assertEquals(replicaInfo.getMasterAddress(), "");
        assertEquals(replicaInfo.getMasterEpoch(), 2);

        // Now, we start broker1 - 127.0.0.1:9001, but it was not in syncStateSet, so it will not be elected as master.
        final RegisterBrokerToControllerRequestHeader request1 =
            new RegisterBrokerToControllerRequestHeader("cluster1", "broker1", "127.0.0.1:9001");
        final RegisterBrokerToControllerResponseHeader r1 = (RegisterBrokerToControllerResponseHeader) leader.registerBroker(request1).get(10, TimeUnit.SECONDS).readCustomHeader();
        assertEquals(r1.getBrokerId(), 2);
        assertEquals(r1.getMasterAddress(), "");
        assertEquals(r1.getMasterEpoch(), 2);

        // Now, we start broker1 - 127.0.0.1:9000, it will be elected as master
        final RegisterBrokerToControllerRequestHeader request2 =
            new RegisterBrokerToControllerRequestHeader("cluster1", "broker1", "127.0.0.1:9000");
        final RegisterBrokerToControllerResponseHeader r2 = (RegisterBrokerToControllerResponseHeader) leader.registerBroker(request2).get(10, TimeUnit.SECONDS).readCustomHeader();
        assertEquals(r2.getBrokerId(), 0);
        assertEquals(r2.getMasterAddress(), "127.0.0.1:9000");
        assertEquals(r2.getMasterEpoch(), 3);
    }

    @Test
    public void testEnableElectUnCleanMaster() throws Exception {
        final DLedgerController leader = mockMetaData(true);
        final HashSet<String> newSyncStateSet = new HashSet<>();
        newSyncStateSet.add("127.0.0.1:9000");

        assertTrue(alterNewInSyncSet(leader, "broker1", "127.0.0.1:9000", 1, newSyncStateSet, 2));

        // Now we trigger electMaster api, which means the old master is shutdown and want to elect a new master.
        // However, event if the syncStateSet in statemachine is {"127.0.0.1:9000"}
        // the option {enableElectUncleanMaster = true}, so the controller sill can elect a new master
        final ElectMasterRequestHeader electRequest = new ElectMasterRequestHeader("broker1");
        setBrokerElectPolicy(leader, "127.0.0.1:9000");
        final CompletableFuture<RemotingCommand> future = leader.electMaster(electRequest);
        future.get(10, TimeUnit.SECONDS);

        final RemotingCommand resp = leader.getReplicaInfo(new GetReplicaInfoRequestHeader("broker1")).get(10, TimeUnit.SECONDS);
        final GetReplicaInfoResponseHeader replicaInfo = (GetReplicaInfoResponseHeader) resp.readCustomHeader();
        final SyncStateSet syncStateSet = RemotingSerializable.decode(resp.getBody(), SyncStateSet.class);

        final HashSet<String> newSyncStateSet2 = new HashSet<>();
        newSyncStateSet2.add(replicaInfo.getMasterAddress());
        assertEquals(syncStateSet.getSyncStateSet(), newSyncStateSet2);
        assertNotEquals(replicaInfo.getMasterAddress(), "");
        assertNotEquals(replicaInfo.getMasterAddress(), "127.0.0.1:9000");
        assertEquals(replicaInfo.getMasterEpoch(), 2);
    }

    @Test
    public void testChangeControllerLeader() throws Exception {
        final DLedgerController leader = mockMetaData(false);
        leader.shutdown();
        this.controllers.remove(leader);
        // Wait leader again
        final DLedgerController newLeader = waitLeader(this.controllers);
        assertNotNull(newLeader);

        RemotingCommand response = await().atMost(Duration.ofSeconds(10)).until(() -> {
            final RemotingCommand resp = newLeader.getReplicaInfo(new GetReplicaInfoRequestHeader("broker1")).get(10, TimeUnit.SECONDS);
            if (resp.getCode() == ResponseCode.SUCCESS) {

                return resp;
            }
            return null;

        }, item -> item != null);
        final GetReplicaInfoResponseHeader replicaInfo = (GetReplicaInfoResponseHeader) response.readCustomHeader();
        final SyncStateSet syncStateSetResult = RemotingSerializable.decode(response.getBody(), SyncStateSet.class);
        assertEquals(replicaInfo.getMasterAddress(), "127.0.0.1:9000");
        assertEquals(replicaInfo.getMasterEpoch(), 1);

        final HashSet<String> syncStateSet = new HashSet<>();
        syncStateSet.add("127.0.0.1:9000");
        syncStateSet.add("127.0.0.1:9001");
        syncStateSet.add("127.0.0.1:9002");
        assertEquals(syncStateSetResult.getSyncStateSet(), syncStateSet);
    }
}
~~~

#### 6. bash

~~~
cd /testbed; sed -n 95,150p controller/src/test/java/org/apache/rocketmq/controller/impl/controller/impl/manager/ReplicasInfoManagerTest.java; cat controller/src/main/java/org/apache/rocketmq/controller/processor/ControllerRequestProcessor.java | sed -n 60,330p; git log --oneline -- controller | head -20
~~~

**Result 6**

~~~
exit code 0, 0.2s
    private boolean alterNewInSyncSet(String brokerName, String masterAddress, int masterEpoch,
        Set<String> newSyncStateSet, int syncStateSetEpoch) {
        final AlterSyncStateSetRequestHeader alterRequest =
            new AlterSyncStateSetRequestHeader(brokerName, masterAddress, masterEpoch);
        final ControllerResult<AlterSyncStateSetResponseHeader> result = this.replicasInfoManager.alterSyncStateSet(alterRequest, new SyncStateSet(newSyncStateSet, syncStateSetEpoch), (va1, va2) -> true);
        apply(result.getEvents());

        final ControllerResult<GetReplicaInfoResponseHeader> resp = this.replicasInfoManager.getReplicaInfo(new GetReplicaInfoRequestHeader(brokerName));
        final GetReplicaInfoResponseHeader replicaInfo = resp.getResponse();
        final SyncStateSet syncStateSet = RemotingSerializable.decode(resp.getBody(), SyncStateSet.class);

        assertArrayEquals(syncStateSet.getSyncStateSet().toArray(), newSyncStateSet.toArray());
        assertEquals(syncStateSet.getSyncStateSetEpoch(), syncStateSetEpoch + 1);
        return true;
    }

    private void apply(final List<EventMessage> events) {
        for (EventMessage event : events) {
            this.replicasInfoManager.applyEvent(event);
        }
    }

    public void mockMetaData() {
        registerNewBroker("cluster1", "broker1", "127.0.0.1:9000", true);
        registerNewBroker("cluster1", "broker1", "127.0.0.1:9001", false);
        registerNewBroker("cluster1", "broker1", "127.0.0.1:9002", false);
        final HashSet<String> newSyncStateSet = new HashSet<>();
        newSyncStateSet.add("127.0.0.1:9000");
        newSyncStateSet.add("127.0.0.1:9001");
        newSyncStateSet.add("127.0.0.1:9002");
        assertTrue(alterNewInSyncSet("broker1", "127.0.0.1:9000", 1, newSyncStateSet, 1));
    }

    public void mockHeartbeatDataMasterStillAlive() {
        this.heartbeatManager.registerBroker("cluster1", "broker1", "127.0.0.1:9000", 1L, 10000000000L, null,
            1, 3L);
        this.heartbeatManager.registerBroker("cluster1", "broker1", "127.0.0.1:9001", 1L, 10000000000L, null,
            1, 2L);
        this.heartbeatManager.registerBroker("cluster1", "broker1", "127.0.0.1:9002", 1L, 10000000000L, null,
            1, 3L);
    }

    public void mockHeartbeatDataHigherEpoch() {
        this.heartbeatManager.registerBroker("cluster1", "broker1", "127.0.0.1:9000", 1L, -10000L, null,
            1, 3L);
        this.heartbeatManager.registerBroker("cluster1", "broker1", "127.0.0.1:9001", 1L, 10000000000L, null,
            1, 2L);
        this.heartbeatManager.registerBroker("cluster1", "broker1", "127.0.0.1:9002", 1L, 10000000000L, null,
            0, 3L);
    }

    public void mockHeartbeatDataHigherOffset() {
        this.heartbeatManager.registerBroker("cluster1", "broker1", "127.0.0.1:9000", 1L, -10000L, null,
            1, 3L);
        this.heartbeatManager.registerBroker("cluster1", "broker1", "127.0.0.1:9001", 1L, 10000000000L, null,
            1, 2L);
 */
public class ControllerRequestProcessor implements NettyRequestProcessor {
    private static final InternalLogger log = InternalLoggerFactory.getLogger(LoggerName.CONTROLLER_LOGGER_NAME);
    private static final int WAIT_TIMEOUT_OUT = 5;
    private final ControllerManager controllerManager;
    private final BrokerHeartbeatManager heartbeatManager;

    public ControllerRequestProcessor(final ControllerManager controllerManager) {
        this.controllerManager = controllerManager;
        this.heartbeatManager = controllerManager.getHeartbeatManager();
    }

    @Override
    public RemotingCommand processRequest(ChannelHandlerContext ctx, RemotingCommand request) throws Exception {
        if (ctx != null) {
            log.debug("Receive request, {} {} {}",
                request.getCode(),
                RemotingHelper.parseChannelRemoteAddr(ctx.channel()),
                request);
        }
        switch (request.getCode()) {
            case CONTROLLER_ALTER_SYNC_STATE_SET: {
                final AlterSyncStateSetRequestHeader controllerRequest = (AlterSyncStateSetRequestHeader) request.decodeCommandCustomHeader(AlterSyncStateSetRequestHeader.class);
                final SyncStateSet syncStateSet = RemotingSerializable.decode(request.getBody(), SyncStateSet.class);
                final CompletableFuture<RemotingCommand> future = this.controllerManager.getController().alterSyncStateSet(controllerRequest, syncStateSet);
                if (future != null) {
                    return future.get(WAIT_TIMEOUT_OUT, TimeUnit.SECONDS);
                }
                break;
            }
            case CONTROLLER_ELECT_MASTER: {
                final ElectMasterRequestHeader electMasterRequest = (ElectMasterRequestHeader) request.decodeCommandCustomHeader(ElectMasterRequestHeader.class);
                final CompletableFuture<RemotingCommand> future = this.controllerManager.getController().electMaster(electMasterRequest);
                if (future != null) {
                    final RemotingCommand response = future.get(WAIT_TIMEOUT_OUT, TimeUnit.SECONDS);
                    final ElectMasterResponseHeader responseHeader = (ElectMasterResponseHeader) response.readCustomHeader();

                    if (null != responseHeader) {
                        if (StringUtils.isNotEmpty(responseHeader.getNewMasterAddress())) {
                            heartbeatManager.changeBrokerMetadata(electMasterRequest.getClusterName(), responseHeader.getNewMasterAddress(), MixAll.MASTER_ID);
                        }
                        if (this.controllerManager.getControllerConfig().isNotifyBrokerRoleChanged()) {
                            this.controllerManager.notifyBrokerRoleChanged(responseHeader, electMasterRequest.getClusterName());
                        }
                    }
                    return response;
                }
                break;
            }
            case CONTROLLER_REGISTER_BROKER: {
                final RegisterBrokerToControllerRequestHeader controllerRequest = (RegisterBrokerToControllerRequestHeader) request.decodeCommandCustomHeader(RegisterBrokerToControllerRequestHeader.class);
                final CompletableFuture<RemotingCommand> future = this.controllerManager.getController().registerBroker(controllerRequest);
                if (future != null) {
                    final RemotingCommand response = future.get(WAIT_TIMEOUT_OUT, TimeUnit.SECONDS);
                    final RegisterBrokerToControllerResponseHeader responseHeader = (RegisterBrokerToControllerResponseHeader) response.readCustomHeader();
                    if (responseHeader != null && responseHeader.getBrokerId() >= 0) {
                        this.heartbeatManager.registerBroker(controllerRequest.getClusterName(), controllerRequest.getBrokerName(), controllerRequest.getBrokerAddress(),
                            responseHeader.getBrokerId(), controllerRequest.getHeartbeatTimeoutMillis(), ctx.channel(), controllerRequest.getEpoch(), controllerRequest.getMaxOffset());
                    }
                    return response;
                }
                break;
            }
            case CONTROLLER_GET_REPLICA_INFO: {
                final GetReplicaInfoRequestHeader controllerRequest = (GetReplicaInfoRequestHeader) request.decodeCommandCustomHeader(GetReplicaInfoRequestHeader.class);
                final CompletableFuture<RemotingCommand> future = this.controllerManager.getController().getReplicaInfo(controllerRequest);
                if (future != null) {
                    return future.get(WAIT_TIMEOUT_OUT, TimeUnit.SECONDS);
                }
                break;
            }
            case CONTROLLER_GET_METADATA_INFO: {
                return this.controllerManager.getController().getControllerMetadata();
            }
            case BROKER_HEARTBEAT: {
                final BrokerHeartbeatRequestHeader requestHeader = (BrokerHeartbeatRequestHeader) request.decodeCommandCustomHeader(BrokerHeartbeatRequestHeader.class);
                this.heartbeatManager.onBrokerHeartbeat(requestHeader.getClusterName(), requestHeader.getBrokerAddr(),
                        requestHeader.getEpoch(), requestHeader.getMaxOffset(), requestHeader.getConfirmOffset());
                return RemotingCommand.createResponseCommand(ResponseCode.SUCCESS, "Heart beat success");
            }
            case CONTROLLER_GET_SYNC_STATE_DATA: {
                if (request.getBody() != null) {
                    final List<String> brokerNames = RemotingSerializable.decode(request.getBody(), List.class);
                    if (brokerNames != null && brokerNames.size() > 0) {
                        final CompletableFuture<RemotingCommand> future = this.controllerManager.getController().getSyncStateData(brokerNames);
                        if (future != null) {
                            return future.get(WAIT_TIMEOUT_OUT, TimeUnit.SECONDS);
                        }
                    }
                }
                break;
            }
            case UPDATE_CONTROLLER_CONFIG:
                return this.updateControllerConfig(ctx, request);
            case GET_CONTROLLER_CONFIG:
                return this.getControllerConfig(ctx, request);
            case CLEAN_BROKER_DATA:
                final CleanControllerBrokerDataRequestHeader requestHeader = (CleanControllerBrokerDataRequestHeader) request.decodeCommandCustomHeader(CleanControllerBrokerDataRequestHeader.class);
                final CompletableFuture<RemotingCommand> future = this.controllerManager.getController().cleanBrokerData(requestHeader);
                if (null != future) {
                    return future.get(WAIT_TIMEOUT_OUT, TimeUnit.SECONDS);
                }
                break;
            default: {
                final String error = " request type " + request.getCode() + " not supported";
                return RemotingCommand.createResponseCommand(ResponseCode.REQUEST_CODE_NOT_SUPPORTED, error);
            }
        }
        return RemotingCommand.createResponseCommand(null);
    }

    @Override
    public boolean rejectRequest() {
        return false;
    }

    private RemotingCommand updateControllerConfig(ChannelHandlerContext ctx, RemotingCommand request) {
        if (ctx != null) {
            log.info("updateConfig called by {}", RemotingHelper.parseChannelRemoteAddr(ctx.channel()));
        }

        final RemotingCommand response = RemotingCommand.createResponseCommand(null);

        byte[] body = request.getBody();
        if (body != null) {
            String bodyStr;
            try {
                bodyStr = new String(body, MixAll.DEFAULT_CHARSET);
            } catch (UnsupportedEncodingException e) {
                log.error("updateConfig byte array to string error: ", e);
                response.setCode(ResponseCode.SYSTEM_ERROR);
                response.setRemark("UnsupportedEncodingException " + e);
                return response;
            }

            Properties properties = MixAll.string2Properties(bodyStr);
            if (properties == null) {
                log.error("updateConfig MixAll.string2Properties error {}", bodyStr);
                response.setCode(ResponseCode.SYSTEM_ERROR);
                response.setRemark("string2Properties error");
                return response;
            }

            this.controllerManager.getConfiguration().update(properties);
        }

        response.setCode(ResponseCode.SUCCESS);
        response.setRemark(null);
        return response;
    }

    private RemotingCommand getControllerConfig(ChannelHandlerContext ctx, RemotingCommand request) {
        final RemotingCommand response = RemotingCommand.createResponseCommand(null);

        String content = this.controllerManager.getConfiguration().getAllConfigsFormatString();
        if (content != null && content.length() > 0) {
            try {
                response.setBody(content.getBytes(MixAll.DEFAULT_CHARSET));
            } catch (UnsupportedEncodingException e) {
                log.error("getConfig error, ", e);
                response.setCode(ResponseCode.SYSTEM_ERROR);
                response.setRemark("UnsupportedEncodingException " + e);
                return response;
            }
        }

        response.setCode(ResponseCode.SUCCESS);
        response.setRemark(null);
        return response;
    }

}
de7cd0df1 [ISSUE#4959] Fix the logic when deal with a write event with empty events
f043ca8c1 [ISSUE#4950] fix wrong typo about DLedger (#4951)
f23fdbe01 Replace findbugs by spotbugs (#4931)
7f25e453c style(controller): fix the wrong typo about DLedger (#4930)
6a8b1aa96 [ISSUE#4917] Optimize the retry logic in appending a no-op request when controller change to leader (#4918)
a961d1b44 [ISSUE #4817] Add a command to clear broker data from controller for CLI (#4823)
64c18fb0d [ISSUE #4889]Fix controller test:DLedgerControllerTest#testChangeControllerLeader (#4892)
5578808b4 [ISSUE #4873]Optimize controller module test cases execution time (#4882)
0909aa91a [ISSUE #4857] Fix broker can't auto register to controller again (#4862)
3da7ea9c1 [Infra Improvement] Build And Run Unit Tests in Parallel (#4878)
bbbb96e12 Revert "Support build with Bazel (#4865)"
ec8a93d2f Support build with Bazel (#4865)
d117742e3 [ISSUE #4847]Optimize DefaultBrokerHeartbeatManager#onBrokerHeartbeat mehtod code logic (#4848)
c5f80713b [ISSUE #4813] Add elect policy for controller (#4809)
06ca14a50 [ISSUE #4791] Add elect master command for admin CLI (#4798)
ce274265d [ISSUE #4794] Fix deserialize ElectMasterResponseHeader attribute value of brokerMemberGroup is null (#4796)
0b6563b58 Add getControllerConfig and updateControllerConfig command for admin CLI (#4793)
c506036cb [ISSUE #4745] Check controllerDLegerPeers and controllerDLegerSelfId attributes before create DLedgerServer (#4768)
c6b3a66ec [ISSUE #4706] fix console printed log format is incorrect (#4716)
bcd4a92e4 [ISSUE #4750] Fix ControllerRequestProcessor#processRequest handle CONTROLLER_GET_SYNC_STATE_DATA return incorrect (#4759)

~~~

#### 7. bash

~~~
cd /testbed; sed -n 235,277p controller/src/main/java/org/apache/rocketmq/controller/impl/manager/ReplicasInfoManager.java; grep -n -A28 "electMaster(" client/src/main/java/org/apache/rocketmq/client/impl/MQClientAPIImpl.java; sed -n 325,470p broker/src/main/java/org/apache/rocketmq/broker/controller/ReplicasManager.java; grep -rn "electMaster" --include=*.java controller/src/main tools/src/main | grep -v import; sed -n 60,110p controller/src/main/java/org/apache/rocketmq/controller/impl/event/ControllerResult.java; git diff pom.xml
~~~

**Result 7**

~~~
exit code 0, 0.3s
                result.addEvent(applyIdEvent);
            } else {
                brokerId = brokerInfo.getBrokerId(brokerAddress);
            }
            response.setBrokerId(brokerId);
            response.setMasterEpoch(syncStateInfo.getMasterEpoch());
            response.setSyncStateSetEpoch(syncStateInfo.getSyncStateSetEpoch());

            if (syncStateInfo.isMasterExist()) {
                // If the master is alive, just return master info.
                final String masterAddress = syncStateInfo.getMasterAddress();
                response.setMasterAddress(masterAddress);
                return result;
            } else {
                // If the master is not alive, we should elect a new master:
                // Case1: This replicas was in sync state set list
                // Case2: The option {EnableElectUncleanMaster} is true
                canBeElectedAsMaster = syncStateInfo.getSyncStateSet().contains(brokerAddress) || this.controllerConfig.isEnableElectUncleanMaster();
            }
        } else {
            // If the broker's metadata does not exist in the state machine, the replicas can be elected as master directly.
            canBeElectedAsMaster = true;
        }

        if (canBeElectedAsMaster) {
            final boolean isBrokerExist = isContainsBroker(brokerName);
            int masterEpoch = isBrokerExist ? this.syncStateSetInfoTable.get(brokerName).getMasterEpoch() + 1 : 1;
            int syncStateSetEpoch = isBrokerExist ? this.syncStateSetInfoTable.get(brokerName).getSyncStateSetEpoch() + 1 : 1;
            response.setMasterAddress(request.getBrokerAddress());
            response.setMasterEpoch(masterEpoch);
            response.setSyncStateSetEpoch(syncStateSetEpoch);
            response.setBrokerId(MixAll.MASTER_ID);

            final ElectMasterEvent event = new ElectMasterEvent(true, brokerName, brokerAddress, request.getClusterName());
            result.addEvent(event);
            return result;
        }

        response.setMasterAddress("");
        result.setCodeAndRemark(ResponseCode.CONTROLLER_INVALID_REQUEST, "The broker has not master, and this new registered broker can't not be elected as master");
        return result;
    }

3036:    public ElectMasterResponseHeader electMaster(String controllerAddr, String clusterName, String brokerName,
3037-        String brokerAddr) throws MQBrokerException, RemotingConnectException, RemotingSendRequestException, RemotingTimeoutException, InterruptedException, RemotingCommandException {
3038-
3039-        //get controller leader address
3040-        final GetMetaDataResponseHeader controllerMetaData = this.getControllerMetaData(controllerAddr);
3041-        assert controllerMetaData != null;
3042-        assert controllerMetaData.getControllerLeaderAddress() != null;
3043-        final String leaderAddress = controllerMetaData.getControllerLeaderAddress();
3044-        ElectMasterRequestHeader electRequestHeader = new ElectMasterRequestHeader(clusterName, brokerName, brokerAddr);
3045-
3046-        RemotingCommand request = RemotingCommand.createRequestCommand(RequestCode.CONTROLLER_ELECT_MASTER, electRequestHeader);
3047-        final RemotingCommand response = this.remotingClient.invokeSync(leaderAddress, request, 3000);
3048-        assert response != null;
3049-        switch (response.getCode()) {
3050-            case ResponseCode.SUCCESS: {
3051-                BrokerMemberGroup brokerMemberGroup = RemotingSerializable.decode(response.getBody(), BrokerMemberGroup.class);
3052-                ElectMasterResponseHeader responseHeader = (ElectMasterResponseHeader) response.decodeCommandCustomHeader(ElectMasterResponseHeader.class);
3053-                if (null != responseHeader) {
3054-                    responseHeader.setBrokerMemberGroup(brokerMemberGroup);
3055-                }
3056-                return responseHeader;
3057-            }
3058-            default:
3059-                break;
3060-        }
3061-        throw new MQBrokerException(response.getCode(), response.getRemark());
3062-    }
3063-
3064-    public void cleanControllerBrokerData(String controllerAddr, String clusterName,
                final String newMasterAddress = info.getMasterAddress();
                final int newMasterEpoch = info.getMasterEpoch();
                final long brokerId = info.getBrokerId();
                synchronized (this) {
                    // Check if master changed
                    if (newMasterEpoch > this.masterEpoch) {
                        if (StringUtils.isNoneEmpty(newMasterAddress)) {
                            if (StringUtils.equals(newMasterAddress, this.localAddress)) {
                                changeToMaster(newMasterEpoch, syncStateSet.getSyncStateSetEpoch());
                            } else {
                                if (brokerId > 0) {
                                    changeToSlave(newMasterAddress, newMasterEpoch, brokerId);
                                } else if (brokerId < 0) {
                                    // If the brokerId is no existed, we should try register again.
                                    registerBrokerToController();
                                }
                            }
                        } else {
                            // In this case, the master in controller is null, try register to controller again, this will trigger the electMasterEvent in controller.
                            registerBrokerToController();
                        }
                    } else if (newMasterEpoch == this.masterEpoch) {
                        // Check if sync state set changed
                        if (isMasterState()) {
                            changeSyncStateSet(syncStateSet.getSyncStateSet(), syncStateSet.getSyncStateSetEpoch());
                        }
                    }
                }
            } catch (final MQBrokerException exception) {
                LOGGER.war
...[218 characters omitted]...
                  registerBrokerToController();
                        TimeUnit.SECONDS.sleep(2);
                    } catch (InterruptedException ignore) {

                    }
                }
            } catch (final Exception e) {
                LOGGER.warn("Error happen when get broker {}'s metadata", this.brokerConfig.getBrokerName(), e);
            }
        }, 3 * 1000, this.brokerConfig.getSyncBrokerMetadataPeriod(), TimeUnit.MILLISECONDS);
    }

    /**
     * Scheduling sync controller medata.
     */
    private boolean schedulingSyncControllerMetadata() {
        // Get controller metadata first.
        int tryTimes = 0;
        while (tryTimes < 3) {
            boolean flag = updateControllerMetadata();
            if (flag) {
                this.scheduledService.scheduleAtFixedRate(this::updateControllerMetadata, 1000 * 3, this.brokerConfig.getSyncControllerMetadataPeriod(), TimeUnit.MILLISECONDS);
                return true;
            }
            try {
                TimeUnit.SECONDS.sleep(1);
            } catch (InterruptedException ignore) {

            }
            tryTimes++;
        }
        LOGGER.error("Failed to init controller metadata, maybe the controllers in {} is not available", this.controllerAddresses);
        return false;
    }

    /**
     * Update controller leader address by rpc.
     */
    private boolean updateControllerMetadata() {
        for (String address : this.controllerAddresses) {
            try {
                final GetMetaDataResponseHeader responseHeader = this.brokerOuterAPI.getControllerMetaData(address);
                if (responseHeader != null && StringUtils.isNoneEmpty(responseHeader.getControllerLeaderAddress())) {
                    this.controllerLeaderAddress = responseHeader.getControllerLeaderAddress();
                    LOGGER.info("Update controller leader address to {}", this.controllerLeaderAddress);
                    return true;
                }
            } catch (final Exception e) {
                LOGGER.error("Failed to update controller metadata", e);
            }
        }
        return false;
    }

    /**
     * Scheduling check syncStateSet.
     */
    private void schedulingCheckSyncStateSet() {
        if (this.checkSyncStateSetTaskFuture != null) {
            this.checkSyncStateSetTaskFuture.cancel(false);
        }
        this.checkSyncStateSetTaskFuture = this.scheduledService.scheduleAtFixedRate(() -> {
            final Set<String> newSyncStateSet = this.haService.maybeShrinkInSyncStateSet();
            newSyncStateSet.add(this.localAddress);
            synchronized (this) {
                if (this.syncStateSet != null) {
                    // Check if syncStateSet changed
                    if (this.syncStateSet.size() == newSyncStateSet.size() && this.syncStateSet.containsAll(newSyncStateSet)) {
                        return;
                    }
                }
            }
            doReportSyncStateSetChanged(newSyncStateSet);
        }, 3 * 1000, this.brokerConfig.getCheckSyncStateSetPeriod(), TimeUnit.MILLISECONDS);
    }

    private void doReportSyncStateSetChanged(Set<String> newSyncStateSet) {
        try {
            final SyncStateSet result = this.brokerOuterAPI.alterSyncStateSet(this.controllerLeaderAddress, this.brokerConfig.getBrokerName(), this.masterAddress, this.masterEpoch, newSyncStateSet, this.syncStateSetEpoch);
            if (result != null) {
                changeSyncStateSet(result.getSyncStateSet(), result.getSyncStateSetEpoch());
            }
        } catch (final Exception e) {
            LOGGER.error("Error happen when change sync state set, broker:{}, masterAddress:{}, masterEpoch:{}, oldSyncStateSet:{}, newSyncStateSet:{}, syncStateSetEpoch:{}",
                this.brokerConfig.getBrokerName(), this.masterAddress, this.masterEpoch, this.syncStateSet, newSyncStateSet, this.syncStateSetEpoch, e);
        }
    }

    private void stopCheckSyncStateSet() {
        if (this.checkSyncStateSetTaskFuture != null) {
            this.checkSyncStateSetTaskFuture.cancel(false);
        }
    }

    public int getLastEpoch() {
        return this.haService.getLastEpoch();
    }

    public BrokerRole getBrokerRole() {
        return this.brokerController.getMessageStoreConfig().getBrokerRole();
    }

    public boolean isMasterState() {
        return getBrokerRole() == BrokerRole.SYNC_MASTER;
    }

    public SyncStateSet getSyncStateSet() {
        return new SyncStateSet(this.syncStateSet, this.syncStateSetEpoch);
    }

    public String getLocalAddress() {
        return localAddress;
    }

controller/src/main/java/org/apache/rocketmq/controller/impl/DLedgerController.java:162:    public CompletableFuture<RemotingCommand> electMaster(final ElectMasterRequestHeader request) {
controller/src/main/java/org/apache/rocketmq/controller/impl/DLedgerController.java:163:        return this.scheduler.appendEvent("electMaster",
controller/src/main/java/org/apache/rocketmq/controller/impl/DLedgerController.java:164:            () -> this.replicasInfoManager.electMaster(request, this.electPolicy), true);
controller/src/main/java/org/apache/rocketmq/controller/impl/manager/ReplicasInfoManager.java:156:    public ControllerResult<ElectMasterResponseHeader> electMaster(final ElectMasterRequestHeader request,
controller/src/main/java/org/apache/rocketmq/controller/processor/ControllerRequestProcessor.java:91:                final ElectMasterRequestHeader electMasterRequest = (ElectMasterRequestHeader) request.decodeCommandCustomHeader(ElectMasterRequestHeader.class);
controller/src/main/java/org/apache/rocketmq/controller/processor/ControllerRequestProcessor.java:92:                final CompletableFuture<RemotingCommand> future = this.controllerManager.getController().electMaster(electMasterRequest);
controller/src/main/java/org/apache/rocketmq/controller/processor/ControllerRequestProcessor.java:99:                            heartbeatManager.changeBrokerMetadata(electMasterRequest.getClusterName(), responseHeader.getNewMasterAddress(), MixAll.MASTER_ID);
controller/src/main/java/org/apache/rocketmq/controller/processor/ControllerRequestProcessor.java:102:                            this.controllerManager.notifyBrokerRoleChanged(responseHeader, electMasterRequest.getClusterName());
controller/src/main/java/org/apache/rocketmq/controller/ControllerManager.java:120:                final CompletableFuture<RemotingCommand> future = controller.electMaster(new ElectMasterRequestHeader(brokerName));
controller/src/main/java/org/apache/rocketmq/controller/ControllerManager.java:144:    public void notifyBrokerRoleChanged(final ElectMasterResponseHeader electMasterResult, final String clusterName) {
controller/src/main/java/org/apache/rocketmq/controller/ControllerManager.java:145:        final BrokerMemberGroup memberGroup = electMasterResult.getBrokerMemberGroup();
controller/src/main/java/org/apache/rocketmq/controller/ControllerManager.java:148:            final String master = electMasterResult.getNewMasterAddress();
controller/src/main/java/org/apache/rocketmq/controller/ControllerManager.java:150:                doNotifyBrokerRoleChanged(master, MixAll.MASTER_ID, electMasterResult);
controller/src/main/java/org/apache/rocketmq/controller/ControllerManager.java:157:                    doNotifyBrokerRoleChanged(broker.getValue(), broker.getKey(), electMasterResult);
controller/src/main/java/org/apache/rocketmq/controller/Controller.java:76:    CompletableFuture<RemotingCommand> electMaster(final ElectMasterRequestHeader request);
tools/src/main/java/org/apache/rocketmq/tools/command/controller/ReElectMasterSubCommand.java:34:        return "electMaster";
tools/src/main/java/org/apache/rocketmq/tools/command/controller/ReElectMasterSubCommand.java:75:            final ElectMasterResponseHeader metaData = defaultMQAdminExt.electMaster(controllerAddress, clusterName, brokerName, brokerAddress);
tools/src/main/java/org/apache/rocketmq/tools/admin/DefaultMQAdminExtImpl.java:1812:    public ElectMasterResponseHeader electMaster(String controllerAddr, String clusterName,
tools/src/main/java/org/apache/rocketmq/tools/admin/DefaultMQAdminExtImpl.java:1814:        return this.mqClientInstance.getMQClientAPIImpl().electMaster(controllerAddr, clusterName, brokerName, brokerAddr);
tools/src/main/java/org/apache/rocketmq/tools/admin/MQAdminExt.java:460:    ElectMasterResponseHeader electMaster(String controllerAddr, String clusterName, String brokerName,
tools/src/main/java/org/apache/rocketmq/tools/admin/DefaultMQAdminExt.java:828:    public ElectMasterResponseHeader electMaster(String controllerAddr, String clusterName,
tools/src/main/java/org/apache/rocketmq/tools/admin/DefaultMQAdminExt.java:830:        return this.defaultMQAdminExtImpl.electMaster(controllerAddr, clusterName, brokerName, brokerAddr);
    public void setBody(byte[] body) {
        this.body = body;
    }

    public void setCodeAndRemark(int responseCode, String remark) {
        this.responseCode = responseCode;
        this.remark = remark;
    }

    public int getResponseCode() {
        return responseCode;
    }

    public String getRemark() {
        return remark;
    }

    public void addEvent(EventMessage event) {
        this.events.add(event);
    }

    @Override
    public String toString() {
        return "ControllerResult{" +
            "events=" + events +
            ", response=" + response +
            '}';
    }
}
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

#### 8. bash

~~~
cd /testbed; sed -n 150,235p controller/src/test/java/org/apache/rocketmq/controller/impl/controller/impl/manager/ReplicasInfoManagerTest.java; sed -n 98,135p controller/src/test/java/org/apache/rocketmq/controller/impl/controller/impl/DLedgerControllerTest.java
~~~

**Result 8**

~~~
exit code 0, 0.2s
            1, 2L);
        this.heartbeatManager.registerBroker("cluster1", "broker1", "127.0.0.1:9002", 1L, 10000000000L, null,
            1, 3L);
    }

    @Test
    public void testElectMasterOldMasterStillAlive() {
        mockMetaData();
        final ElectMasterRequestHeader request = new ElectMasterRequestHeader("broker1");
        ElectPolicy electPolicy = new DefaultElectPolicy(this.heartbeatManager::isBrokerActive, this.heartbeatManager::getBrokerLiveInfo);
        mockHeartbeatDataMasterStillAlive();
        final ControllerResult<ElectMasterResponseHeader> cResult = this.replicasInfoManager.electMaster(request,
            electPolicy);
        assertEquals(ResponseCode.CONTROLLER_INVALID_REQUEST, cResult.getResponseCode());
    }

    @Test
    public void testElectMasterPreferHigherEpoch() {
        mockMetaData();
        final ElectMasterRequestHeader request = new ElectMasterRequestHeader("broker1");
        ElectPolicy electPolicy = new DefaultElectPolicy(this.heartbeatManager::isBrokerActive, this.heartbeatManager::getBrokerLiveInfo);
        mockHeartbeatDataHigherEpoch();
        final ControllerResult<ElectMasterResponseHeader> cResult = this.replicasInfoManager.electMaster(request,
            electPolicy);
        System.out.println(cResult.getResponseCode());
        final ElectMasterResponseHeader response = cResult.getResponse();
        System.out.println(response);
        assertEquals(response.getMasterEpoch(), 2);
        assertFalse(response.getNewMasterAddress().isEmpty());
        assertEquals("127.0.0.1:9001", response.getNewMasterAddress());
    }

    @Test
    public void testElectMasterPreferHigherOffsetWhenEpochEquals() {
        mockMetaData();
        final ElectMasterRequestHeader request = new ElectMasterRequestHeader("broker1");
        ElectPolicy electPolicy = new DefaultElectPolicy(this.heartbeatManager::isBrokerActive, this.heartbeatManager::getBrokerLiveInfo);
        mockHeartbeatDataHigherOffset();
        final ControllerResult<ElectMasterResponseHeader> cResult = this.replicasInfoManager.electMaster(request,
            electPolicy);
        System.out.println(cResult.getResponseCode());
        final ElectMasterResponseHeader response = cResult.getResponse();
        System.out.println(response);
        assertEquals(response.getMasterEpoch(), 2);
        assertFalse(response.getNewMasterAddress().isEmpty());
        assertEquals("127.0.0.1:9002", response.getNewMasterAddress());
    }

    @Test
    public void testElectMaster() {
        mockMetaData();
        final ElectMasterRequestHeader request = new ElectMasterRequestHeader("broker1");
        final ControllerResult<ElectMasterResponseHeader> cResult = this.replicasInfoManager.electMaster(request,
            new DefaultElectPolicy((clusterName, brokerAddress) -> !brokerAddress.equals("127.0.0.1:9000"), null));
        final ElectMasterResponseHeader response = cResult.getResponse();
        assertEquals(response.getMasterEpoch(), 2);
        assertFalse(response.getNewMasterAddress().isEmpty());
        assertNotEquals(response.getNewMasterAddress(), "127.0.0.1:9000");

        final Set<String> brokerSet = new HashSet<>();
        brokerSet.add("127.0.0.1:9000");
        brokerSet.add("127.0.0.1:9001");
        brokerSet.add("127.0.0.1:9002");
        final ElectMasterRequestHeader assignRequest = new ElectMasterRequestHeader("cluster1", "broker1", "127.0.0.1:9000");
        final ControllerResult<ElectMasterResponseHeader> cResult1 = this.replicasInfoManager.electMaster(assignRequest,
            new DefaultElectPolicy((clusterName, brokerAddress) -> brokerAddress.contains("127.0.0.1:9000"), null));
        assertEquals(cResult1.getResponseCode(), ResponseCode.CONTROLLER_INVALID_REQUEST);

        final ElectMasterRequestHeader assignRequest1 = new ElectMasterRequestHeader("cluster1", "broker1", "127.0.0.1:9001");
        final ControllerResult<ElectMasterResponseHeader> cResult2 = this.replicasInfoManager.electMaster(assignRequest1,
            new DefaultElectPolicy((clusterName, brokerAddress) -> brokerAddress.equals("127.0.0.1:9000"), null));
        assertEquals(cResult2.getResponseCode(), ResponseCode.CONTROLLER_MASTER_NOT_AVAILABLE);

        final ElectMasterRequestHeader assignRequest2 = new ElectMasterRequestHeader("cluster1", "broker1", "127.0.0.1:9001");
        final ControllerResult<ElectMasterResponseHeader> cResult3 = this.replicasInfoManager.electMaster(assignRequest2,
            new DefaultElectPolicy((clusterName, brokerAddress) -> !brokerAddress.equals("127.0.0.1:9000"), null));
        assertEquals(cResult3.getResponseCode(), ResponseCode.SUCCESS);
        final ElectMasterResponseHeader response3 = cResult3.getResponse();
        assertEquals(response3.getNewMasterAddress(), "127.0.0.1:9001");
        assertEquals(response.getMasterEpoch(), 2);
        assertFalse(response.getNewMasterAddress().isEmpty());
        assertNotEquals(response.getNewMasterAddress(), "127.0.0.1:9000");

    }

    @Test
    }

    public boolean registerNewBroker(Controller leader, String clusterName, String brokerName, String brokerAddress,
        boolean isFirstRegisteredBroker) throws Exception {
        // Register new broker
        final RegisterBrokerToControllerRequestHeader registerRequest = new RegisterBrokerToControllerRequestHeader(clusterName, brokerName, brokerAddress);
        RemotingCommand response = await().atMost(Duration.ofSeconds(20)).until(() -> {
            try {
                final RemotingCommand responseInner = leader.registerBroker(registerRequest).get(2, TimeUnit.SECONDS);
                if (responseInner == null || responseInner.getCode() != ResponseCode.SUCCESS) {
                    return null;
                }
                return responseInner;
            } catch (Exception e) {
                e.printStackTrace();
                return null;
            }
        }, item -> item != null);

        final RegisterBrokerToControllerResponseHeader registerResult = (RegisterBrokerToControllerResponseHeader) response.readCustomHeader();
        System.out.println("------------- Register broker done, the result is :" + registerResult);

        if (!isFirstRegisteredBroker) {
            assertTrue(registerResult.getBrokerId() > 0);
        }
        return true;
    }

    private boolean alterNewInSyncSet(Controller leader, String brokerName, String masterAddress, int masterEpoch,
        Set<String> newSyncStateSet, int syncStateSetEpoch) throws Exception {
        final AlterSyncStateSetRequestHeader alterRequest =
            new AlterSyncStateSetRequestHeader(brokerName, masterAddress, masterEpoch);
        final RemotingCommand response = leader.alterSyncStateSet(alterRequest, new SyncStateSet(newSyncStateSet, syncStateSetEpoch)).get(10, TimeUnit.SECONDS);
        if (null == response || response.getCode() != ResponseCode.SUCCESS) {
            return false;
        }
        final RemotingCommand getInfoResponse = leader.getReplicaInfo(new GetReplicaInfoRequestHeader(brokerName)).get(10, TimeUnit.SECONDS);
        final GetReplicaInfoResponseHeader replicaInfo = (GetReplicaInfoResponseHeader) getInfoResponse.readCustomHeader();

~~~

**Solver note**

~~~
Every failure that currently collapses into CONTROLLER_INVALID_REQUEST originates in ReplicasInfoManager, and the existing "old master still alive" tests must keep passing. I'm writing new tests first.


~~~

#### 9. edit

~~~
{
 "path": "controller/src/test/java/org/apache/rocketmq/controller/impl/controller/impl/manager/ReplicasInfoManagerTest.java",
 "old": "    @Test\n    public void testElectMasterOldMasterStillAlive() {",
 "new": "    private ControllerResult<AlterSyncStateSetResponseHeader> alterSyncStateSet(String brokerName, String masterAddress,\n        int masterEpoch, int syncStateSetEpoch, boolean brokerAlive, String... newSyncStateSet) {\n        return this.replicasInfoManager.alterSyncStateSet(new AlterSyncStateSetRequestHeader(brokerName, masterAddress, masterEpoch),\n            new SyncStateSet(new HashSet<>(Arrays.asList(newSyncStateSet)), syncStateSetEpoch), (cluster, brokerAddr) -> brokerAlive);\n    }\n\n    private void assertFailure(int expectedCode, ControllerResult<?> result) {\n        assertEquals(expectedCode, result.getResponseCode());\n        assertFalse(result.getRemark().isEmpty());\n        assertTrue(result.getEvents().isEmpty());\n    }\n\n    @Test\n    public void testAlterSyncStateSetResponseCode() {\n        final String master = \"127.0.0.1:9000\";\n        final String slave = \"127.0.0.1:9001\";\n        mockMetaData();\n\n        // The syncStateSet is not changed\n        assertFailure(ResponseCode.CONTROLLER_ALTER_SYNC_STATE_SET_FAILED,\n            alterSyncStateSet(\"broker1\", master, 1, 2, true, master, slave, \"127.0.0.1:9002\"));\n        // The new syncStateSet doesn't contain the master\n        assertFailure(ResponseCode.CONTROLLER_ALTER_SYNC_STATE_SET_FAILED,\n            alterSyncStateSet(\"broker1\", master, 1, 2, true, slave));\n        assertFailure(ResponseCode.CONTROLLER_ALTER_SYNC_STATE_SET_FAILED,\n            alterSyncStateSet(\"broker1\", master, 1, 2, true));\n        // The broker is unknown\n        assertFailure(ResponseCode.CONTROLLER_BROKER_METADATA_NOT_EXIST,\n            alterSyncStateSet(\"broker2\", master, 1, 2, true, master));\n\n        // The other failures keep their own code\n        assertFailure(ResponseCode.CONTROLLER_INVALID_MASTER,\n            alterSyncStateSet(\"broker1\", slave, 1, 2, true, master, slave));\n        assertFailure(ResponseCode.CONTROLLER_FENCED_MASTER_EPOCH,\n            alterSyncStateSet(\"broker1\", master, 2, 2, true, master, slave));\n        assertFailure(ResponseCode.CONTROLLER_FENCED_SYNC_STATE_SET_EPOCH,\n            alterSyncStateSet(\"broker1\", master, 1, 1, true, master, slave));\n        assertFailure(ResponseCode.CONTROLLER_INVALID_REPLICAS,\n            alterSyncStateSet(\"broker1\", master, 1, 2, true, master, \"127.0.0.1:9003\"));\n        assertFailure(ResponseCode.CONTROLLER_BROKER_NOT_ALIVE,\n            alterSyncStateSet(\"broker1\", master, 1, 2, false, master, slave));\n\n        assertEquals(ResponseCode.SUCCESS,\n            alterSyncStateSet(\"broker1\", master, 1, 2, true, master, slave).getResponseCode());\n    }\n\n    @Test\n    public void testBrokerMetadataNotExist() {\n        assertFailure(ResponseCode.CONTROLLER_BROKER_METADATA_NOT_EXIST,\n            this.replicasInfoManager.getReplicaInfo(new GetReplicaInfoRequestHeader(\"broker1\")));\n        assertFailure(ResponseCode.CONTROLLER_BROKER_METADATA_NOT_EXIST,\n            this.replicasInfoManager.electMaster(new ElectMasterRequestHeader(\"broker1\"),\n                new DefaultElectPolicy((clusterName, brokerAddress) -> true, null)));\n    }\n\n    @Test\n    public void testRegisterBrokerMasterNotAvailable() {\n        mockMetaData();\n        final HashSet<String> newSyncStateSet = new HashSet<>();\n        newSyncStateSet.add(\"127.0.0.1:9000\");\n        assertTrue(alterNewInSyncSet(\"broker1\", \"127.0.0.1:9000\", 1, newSyncStateSet, 2));\n        apply(this.replicasInfoManager.electMaster(new ElectMasterRequestHeader(\"broker1\"),\n            new DefaultElectPolicy((clusterName, brokerAddress) -> false, null)).getEvents());\n\n        // There is no master, and the broker is not in syncStateSet, so it can't be elected as master.\n        final ControllerResult<RegisterBrokerToControllerResponseHeader> result = this.replicasInfoManager.registerBroker(\n            new RegisterBrokerToControllerRequestHeader(\"cluster1\", \"broker1\", \"127.0.0.1:9001\"));\n        assertFailure(ResponseCode.CONTROLLER_MASTER_NOT_AVAILABLE, result);\n        assertEquals(\"\", result.getResponse().getMasterAddress());\n        assertEquals(2, result.getResponse().getBrokerId());\n    }\n\n    @Test\n    public void testElectMasterOldMasterStillAlive() {"
}
~~~

**Result 9**

~~~
Edited controller/src/test/java/org/apache/rocketmq/controller/impl/controller/impl/manager/ReplicasInfoManagerTest.java (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 10. edit

~~~
{
 "path": "controller/src/test/java/org/apache/rocketmq/controller/impl/controller/impl/manager/ReplicasInfoManagerTest.java",
 "old": "import java.util.HashSet;\nimport java.util.List;",
 "new": "import java.util.Arrays;\nimport java.util.HashSet;\nimport java.util.List;"
}
~~~

**Result 10**

~~~
Edited controller/src/test/java/org/apache/rocketmq/controller/impl/controller/impl/manager/ReplicasInfoManagerTest.java (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 11. edit

~~~
{
 "path": "common/src/main/java/org/apache/rocketmq/common/protocol/ResponseCode.java",
 "old": "    public static final int CONTROLLER_INVALID_CLEAN_BROKER_METADATA = 2009;\n",
 "new": "    public static final int CONTROLLER_INVALID_CLEAN_BROKER_METADATA = 2009;\n\n    public static final int CONTROLLER_ALTER_SYNC_STATE_SET_FAILED = 2010;\n"
}
~~~

**Result 11**

~~~
Edited common/src/main/java/org/apache/rocketmq/common/protocol/ResponseCode.java (1 replacement(s)).
~~~

#### 12. bash

~~~
{
 "command": "cd /testbed; mvn -o -q -pl controller -am -DfailIfNoTests=false -Dtest=ReplicasInfoManagerTest test 2>&1 | grep -vE \"^\\s+at |DEBUG\" | tail -50",
 "timeout_s": 900
}
~~~

**Result 12**

~~~
exit code 0, 126.2s
     [java] JVM args ignored when same JVM is used.
     [java] JVM args ignored when same JVM is used.
     [java] JVM args ignored when same JVM is used.
     [java] JVM args ignored when same JVM is used.
     [java] JVM args ignored when same JVM is used.
     [java] JVM args ignored when same JVM is used.

-------------------------------------------------------
 T E S T S
-------------------------------------------------------
Running org.apache.rocketmq.controller.impl.controller.impl.manager.ReplicasInfoManagerTest
16:00:29,104 |-INFO in ch.qos.logback.classic.LoggerContext[default] - Found resource [logback-test.xml] at [file:/testbed/controller/target/test-classes/logback-test.xml]
16:00:29,277 |-INFO in ch.qos.logback.classic.joran.action.ConfigurationAction - debug attribute not set
16:00:29,278 |-INFO in ch.qos.logback.core.joran.action.AppenderAction - About to instantiate appender of type [ch.qos.logback.core.ConsoleAppender]
16:00:29,295 |-INFO in ch.qos.logback.core.joran.action.AppenderAction - Naming appender as [DefaultAppender]
16:00:29,303 |-ERROR in ch.qos.logback.core.joran.spi.Interpreter@22:17 - no applicable action for [append], current ElementPath  is [[configuration][appender][append]]
16:00:29,306 |-INFO in ch.qos.logback.core.joran.action.NestedComplexPropertyIA - Assuming default type [ch.qos.logback.classic.encoder.PatternLayoutEncoder] for [encoder] property
16:00:29,415 |-INFO in ch.qos.logback.classic.joran.action.LevelAction - ROOT level set to OFF
16:00:29,415 |-INFO in ch.qos.logback.core.joran.action.AppenderRefAction - Attaching appender named [DefaultAppender] to Logger[ROOT]
16:00:29,420 |-INFO in ch.qos.logback.classic.joran.action.ConfigurationAction - End of configuration.
16:00:29,422 |-INFO in ch.qos.logback.classic.joran.JoranConfigurator@79ab3a71 - Registering current configuration as safe fallback point

Tests run: 2, Failures: 1, Errors: 0, Skipped: 1, Time elapsed: 1.669 sec <<< FAILURE! - in org.apache.rocketmq.controller.impl.controller.impl.manager.ReplicasInfoManagerTest
testAlterSyncStateSetResponseCode(org.apache.rocketmq.controller.impl.controller.impl.manager.ReplicasInfoManagerTest)  Time elapsed: 1.419 sec  <<< FAILURE!
java.lang.AssertionError: expected:<2010> but was:<2005>


Results :

Failed tests:
  ReplicasInfoManagerTest.testAlterSyncStateSetResponseCode:175->assertFailure:163 expected:<2010> but was:<2005>

Tests run: 2, Failures: 1, Errors: 0, Skipped: 1

[ERROR] Failed to execute goal org.apache.maven.plugins:maven-surefire-plugin:2.19.1:test (default-test) on project rocketmq-controller: There are test failures.
[ERROR]
[ERROR] Please refer to /testbed/controller/target/surefire-reports for the individual test results.
[ERROR] -> [Help 1]
[ERROR]
[ERROR] To see the full stack trace of the errors, re-run Maven with the -e switch.
[ERROR] Re-run Maven using the -X switch to enable full debug logging.
[ERROR]
[ERROR] For more information about the errors and possible solutions, please read the following articles:
[ERROR] [Help 1] http://cwiki.apache.org/confluence/display/MAVEN/MojoFailureException
[ERROR]
[ERROR] After correcting the problems, you can resume the build with the command
[ERROR]   mvn <args> -rf :rocketmq-controller

~~~

**Assistant**

~~~
The new test fails for the reason in the issue. The run stops at the first failure, so the other two new tests haven't run yet. Next, the source fix.
~~~

#### 13. edit

~~~
{
 "path": "controller/src/main/java/org/apache/rocketmq/controller/impl/manager/ReplicasInfoManager.java",
 "old": "                log.warn(\"{}\", err);\n                result.setCodeAndRemark(ResponseCode.CONTROLLER_INVALID_REQUEST, err);\n                return result;\n            }\n\n            // Check master\n",
 "new": "                log.warn(\"{}\", err);\n                result.setCodeAndRemark(ResponseCode.CONTROLLER_ALTER_SYNC_STATE_SET_FAILED, err);\n                return result;\n            }\n\n            // Check master\n"
}
~~~

**Result 13**

~~~
Edited controller/src/main/java/org/apache/rocketmq/controller/impl/manager/ReplicasInfoManager.java (1 replacement(s)).
~~~

#### 14. edit

~~~
{
 "path": "controller/src/main/java/org/apache/rocketmq/controller/impl/manager/ReplicasInfoManager.java",
 "old": "                log.error(err);\n                result.setCodeAndRemark(ResponseCode.CONTROLLER_INVALID_REQUEST, err);",
 "new": "                log.error(err);\n                result.setCodeAndRemark(ResponseCode.CONTROLLER_ALTER_SYNC_STATE_SET_FAILED, err);"
}
~~~

**Result 14**

~~~
Edited controller/src/main/java/org/apache/rocketmq/controller/impl/manager/ReplicasInfoManager.java (1 replacement(s)).
~~~

#### 15. edit

~~~
{
 "path": "controller/src/main/java/org/apache/rocketmq/controller/impl/manager/ReplicasInfoManager.java",
 "old": "ResponseCode.CONTROLLER_INVALID_REQUEST, \"Broker metadata is not existed\"",
 "new": "ResponseCode.CONTROLLER_BROKER_METADATA_NOT_EXIST, \"Broker metadata is not existed\"",
 "replace_all": true
}
~~~

**Result 15**

~~~
Edited controller/src/main/java/org/apache/rocketmq/controller/impl/manager/ReplicasInfoManager.java (2 replacement(s)).
~~~

#### 16. edit

~~~
{
 "path": "controller/src/main/java/org/apache/rocketmq/controller/impl/manager/ReplicasInfoManager.java",
 "old": "ResponseCode.CONTROLLER_INVALID_REQUEST, \"The broker has not master",
 "new": "ResponseCode.CONTROLLER_MASTER_NOT_AVAILABLE, \"The broker has not master"
}
~~~

**Result 16**

~~~
Edited controller/src/main/java/org/apache/rocketmq/controller/impl/manager/ReplicasInfoManager.java (1 replacement(s)).
~~~

#### 17. bash

~~~
{
 "command": "cd /testbed; git diff -- common/src/main controller/src/main; mvn -o -q -pl controller -am -DfailIfNoTests=false -Dtest='ReplicasInfoManagerTest,DLedgerControllerTest,ControllerManagerTest,DefaultBrokerHeartbeatManagerTest' test 2>&1 | grep -E \"Tests run|FAIL|ERROR|expected|BUILD\" | tail -40; git status --short",
 "timeout_s": 1200
}
~~~

**Result 17**

~~~
exit code 0, 201.2s
diff --git a/common/src/main/java/org/apache/rocketmq/common/protocol/ResponseCode.java b/common/src/main/java/org/apache/rocketmq/common/protocol/ResponseCode.java
index 65c367d3c..17ba8c1a5 100644
--- a/common/src/main/java/org/apache/rocketmq/common/protocol/ResponseCode.java
+++ b/common/src/main/java/org/apache/rocketmq/common/protocol/ResponseCode.java
@@ -115,4 +115,6 @@ public class ResponseCode extends RemotingSysResponseCode {

     public static final int CONTROLLER_INVALID_CLEAN_BROKER_METADATA = 2009;

+    public static final int CONTROLLER_ALTER_SYNC_STATE_SET_FAILED = 2010;
+
 }
diff --git a/controller/src/main/java/org/apache/rocketmq/controller/impl/manager/ReplicasInfoManager.java b/controller/src/main/java/org/apache/rocketmq/controller/impl/manager/ReplicasInfoManager.java
index 683a17d4e..ae005ff93 100644
--- a/controller/src/main/java/org/apache/rocketmq/controller/impl/manager/ReplicasInfoManager.java
+++ b/controller/src/main/java/org/apache/rocketmq/controller/impl/manager/ReplicasInfoManager.java
@@ -87,7 +87,7 @@ public class ReplicasInfoManager {
             if (oldSyncStateSet.size() == newSyncStateSet.size() && oldSyncStateSet.containsAll(newSyncStateSet)) {
                 String err = "The newSyncStateSet is equal with oldSyncStateSet, no needed to update syncStateSet";
                 log.warn("{}", err);
-                result.setCodeAndRemark(ResponseCode.CONTROLLER_INVALID_REQUEST, err);
+                result.setCodeAndRemark(ResponseCode.CONTROLLER_ALTER_SYNC_STATE_SET_FAILED, err);
                 return result;
             }

@@ -137,7 +137,7 @@ public class ReplicasInfoManager {
             if (!newSyncStateSet.contains(syncStateInfo.getMasterAddress())) {
                 String err = String.format("Rejecting alter syncStateSet request because the newSyncStateSet don't contains origin leader {%s}", syncStateInfo.getMasterAddress());
                 log.error(err);
-                result.setCodeAndRemark(ResponseCode.CONTROLLER_INVALID_REQUEST, err);
+                result.setCodeAndRemark(ResponseCode.CONTROLLER_ALTER_SYNC_STATE_SET_FAILED, err);
                 return result;
             }

@@ -149,7 +149,7 @@ public class ReplicasInfoManager {
             result.addEvent(event);
             return result;
         }
-        result.setCodeAndRemark(ResponseCode.CONTROLLER_INVALID_REQUEST, "Broker metadata is not existed");
+        result.setCodeAndRemark(ResponseCode.CONTROLLER_BROKER_METADATA_NOT_EXIST, "Broker metadata is not existed");
         return result;
     }

@@ -198,7 +198,7 @@ public class ReplicasInfoManager {
             result.setCodeAndRemark(ResponseCode.CONTROLLER_MASTER_NOT_AVAILABLE, "Failed to elect a new broker master");
             return result;
         }
-        result.setCodeAndRemark(ResponseCode.CONTROLLER_INVALID_REQUEST, "Broker metadata is not existed");
+        result.setCodeAndRemark(ResponseCode.CONTROLLER_BROKER_METADATA_NOT_EXIST, "Broker metadata is not existed");
         return result;
     }

@@ -271,7 +271,7 @@ public class ReplicasInfoManager {
         }

         response.setMasterAddress("");
-        result.setCodeAndRemark(ResponseCode.CONTROLLER_INVALID_REQUEST, "The broker has not master, and this new registered broker can't not be elected as master");
+        result.setCodeAndRemark(ResponseCode.CONTROLLER_MASTER_NOT_AVAILABLE, "The broker has not master, and this new registered broker can't not be elected as master");
         return result;
     }

16:02:29,698 |-ERROR in ch.qos.logback.core.joran.spi.Interpreter@22:17 - no applicable action for [append], current ElementPath  is [[configuration][appender][append]]
Tests run: 4, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 70.976 sec - in org.apache.rocketmq.controller.impl.controller.impl.DLedgerControllerTest
Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 3.976 sec - in org.apache.rocketmq.controller.impl.controller.impl.DefaultBrokerHeartbeatManagerTest
Tests run: 9, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.061 sec - in org.apache.rocketmq.controller.impl.controller.impl.manager.ReplicasInfoManagerTest
Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 18.347 sec - in org.apache.rocketmq.controller.impl.controller.ControllerManagerTest
Tests run: 15, Failures: 0, Errors: 0, Skipped: 0
 M common/src/main/java/org/apache/rocketmq/common/protocol/ResponseCode.java
 M controller/src/main/java/org/apache/rocketmq/controller/impl/manager/ReplicasInfoManager.java
 M controller/src/test/java/org/apache/rocketmq/controller/impl/controller/impl/manager/ReplicasInfoManagerTest.java
 M pom.xml

~~~

**Assistant**

~~~
The controller no longer answers most failures with `CONTROLLER_INVALID_REQUEST`; all but one now return a code that says what went wrong. All 15 controller module tests pass, including three I added to `ReplicasInfoManagerTest`. I didn't run the broker or tools tests, but no code there checks for the old code.

The changes are in `ReplicasInfoManager`, plus one new constant in `ResponseCode`:

| Request | Failure | New code |
|---|---|---|
| `alterSyncStateSet` | new set is the same as the current one | `CONTROLLER_ALTER_SYNC_STATE_SET_FAILED` (new, 2010) |
| `alterSyncStateSet` | new set leaves out the current master | `CONTROLLER_ALTER_SYNC_STATE_SET_FAILED` |
| `alterSyncStateSet`, `electMaster` | broker metadata doesn't exist | `CONTROLLER_BROKER_METADATA_NOT_EXIST`, as `getReplicaInfo` already returns |
| `registerBroker` | no master, and this broker can't be elected | `CONTROLLER_MASTER_NOT_AVAILABLE`, as a failed `electMaster` already returns |

- **Left as is:** `electMaster` still returns `CONTROLLER_INVALID_REQUEST` when the old master is still alive, because two existing tests require it. A dedicated code there would be clearer, but those tests would have to change with it.
- **New code's name:** I couldn't see the issue's screenshot, so the name and number of the new constant are my choice.
- **Compatibility:** any outside client that checks for 2005 in the cases above will now see the more specific codes. The error messages are unchanged.
~~~

Session completed.
