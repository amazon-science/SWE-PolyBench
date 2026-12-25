# apache__rocketmq-5633

Local evaluation result: unresolved.

Submitted patch SHA-256: `43ef57889b5b0132f59c5928d6dc35631077cc248ee702fa3670b634898e5448`

## Submitted run

Claude Code 2.1.355 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
git log --oneline | head -5; git status --short | head; grep -rln "ReplicasInfoManager\|registerBroker(" --include=*.java . ; cat controller/src/main/java/org/apache/rocketmq/controller/impl/manager/ReplicasInfoManager.java
~~~

#### 2. bash

~~~
cat controller/src/main/java/org/apache/rocketmq/controller/impl/DLedgerController.java; cat controller/src/main/java/org/apache/rocketmq/controller/ControllerManager.java; grep -rn "isBrokerActive\|BiPredicate" --include=*.java . | head -40
~~~

**Result 1**

~~~
exit code 0, 1.1s
e5fadc7db Deprecated the ambiguous methods of lite pull consumer (#5640)
59acc7d35 Try to make AutoSwitchRoleIntegrationTest more stable (#5638)
fac311206  [ISSUE #5626] Optimize DefaultMessageStore#getEarliestMessageTime and DefaultMessageStore#pickupStoreTimestamp (#5627)
80b63ab1d Persist consumer offset should not be disabled when auto commit is turned off (#5635)
31a7edd61 Add else handle for notification
 M pom.xml
./namesrv/src/main/java/org/apache/rocketmq/namesrv/routeinfo/RouteInfoManager.java
./namesrv/src/main/java/org/apache/rocketmq/namesrv/processor/DefaultRequestProcessor.java
./namesrv/src/test/java/org/apache/rocketmq/namesrv/routeinfo/GetRouteInfoBenchmark.java
./namesrv/src/test/java/org/apache/rocketmq/namesrv/routeinfo/RouteInfoManagerTest.java
./namesrv/src/test/java/org/apache/rocketmq/namesrv/routeinfo/RouteInfoManagerBrokerRegisterTest.java
./namesrv/src/test/java/org/apache/rocketmq/namesrv/routeinfo/RegisterBrokerBenchmark.java
./namesrv/src/test/java/org/apache/rocketmq/namesrv/routeinfo/RouteInfoManagerNewTest.java
./namesrv/src/test/java/org/apache/rocketmq/namesrv/routeinfo/RouteInfoManagerTestBase.java
./namesrv/src/test/java/org/apache/rocketmq/namesrv/processor/RequestProcessorTest.java
./namesrv/target/generated-test-sources/test-annotations/org/apache/rocketmq/namesrv/routeinfo/generated/RegisterBrokerBenchmark_registerBroker_jmhTest.java
./broker/src/main/java/org/apache/rocketmq/broker/out/BrokerOuterAPI.java
./controller/src/main/java/org/apache/rocketmq/controller/BrokerHeartbeatManager.java
./controller/src/main/java/org/apache/rocketmq/controller/impl/DLedgerController.java
./controller/src/main/java/org/apache/rocketmq/controller/impl/DefaultBrokerHeartbeatManager.java
./controller/src/main/java/org/apache/rocketmq/controller/impl/DLedgerControllerStateMachine.java
./controller/src/main/java/org/apache/rocketmq/controller/impl/manager/ReplicasInfoManager.java
./controller/src/main/java/org/apache/rocketmq/controller/processor/ControllerRequestProcessor.java
./controller/src/main/java/org/apache/rocketmq/controller/Controller.java
./controller/src/test/java/org/apache/rocketmq/controller/impl/controller/impl/DLedgerControllerTest.java
./controller/src/test/java/org/apache/rocketmq/controller/impl/controller/impl/DefaultBrokerHeartbeatManagerTest.java
./controller/src/test/java/org/apache/rocketmq/controller/impl/controller/impl/manager/ReplicasInfoManagerTest.java
./controller/src/test/java/org/apache/rocketmq/controller/impl/controller/ControllerManagerTest.java
./test/src/test/java/org/apache/rocketmq/test/container/ContainerIntegrationTestBase.java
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
package org.apache.rocketmq.controller.impl.manager;

import java.util.ArrayList;
import java.util.HashMap;
import java.util.HashSet;
import java.util.List;
import java.util.Map;
import java.util.Set;
import java.util.function.BiPredicate;
import java.util.stream.Collectors;
import java.util.stream.Stream;
import org.apache.commons.lang3.StringUtils;
import org.apache.rocketmq.common.ControllerConfig;
import org.apache.rocketmq.common.MixAll;
import org.apache.rocketmq.common.constant.LoggerName;
import org.apache.rocketmq.controller.elect.ElectPolicy;
import org.apache.rocketmq.controller.impl.event.AlterSyncStateSetEvent;
import org.apache.rocketmq.controller.impl.event.ApplyBrokerIdEvent;
import org.apache.rocketmq.controller.impl.event.CleanBrokerDataEvent;
import org.apache.rocketmq.controller.impl.event.ControllerResult;
import org.apache.rocketmq.controller.impl.event.ElectMasterEvent;
import org.apache.rocketmq.controller.impl.event.EventMessage;
import org.apache.rocketmq.controller.impl.event.EventType;
import org.apache.rocketmq.logging.org.slf4j.Logger;
import org.apache.rocketmq.logging.org.slf4j.LoggerFactory;
import org.apache.rocketmq.remoting.protocol.ResponseCode;
import org.apache.rocketmq.remoting.protocol.body.BrokerMemberGroup;
import org.apache.rocketmq.remoting.protocol.body.InSyncStateData;
import org.apache.rocketmq.remoting.protocol.body.SyncStateSet;
import org.apache.rocketmq.remoting.protocol.header.controller.AlterSyncStateSetRequestHeader;
import org.apache.rocketmq.remoting.protocol.header.controller.AlterSyncStateSetResponseHeader;
import org.apache.rocketmq.remoting.protocol.header.controller.CleanControllerBrokerDataRequestHeader;
import org.apache.rocketmq.remoting.protocol.header.controller.ElectMasterRequestHeader;
import org.apache.rocketmq.remoting.protocol.header.controller.ElectMasterResponseHeader;
import org.apache.rocketmq.remoting.protocol.header.controller.GetReplicaInfoRequestHeader;
import org.apache.rocketmq.remoting.protocol.header.controller.GetReplicaInfoResponseHeader;
import org.apache.rocketmq.remoting.protocol.header.controller.RegisterBrokerToControllerRequestHeader;
import org.apache.rocketmq.remoting.protocol.header.controller.RegisterBrokerToControllerResponseHeader;

/**
 * The manager that manages the replicas info for all brokers. We can think of this class as the controller's memory
 * state machine It should be noted that this class is not thread safe, and the upper layer needs to ensure that it can
 * be called sequentially
 */
public class Repl
...[12433 characters omitted]...
ss("");
        result.setCodeAndRemark(ResponseCode.CONTROLLER_REGISTER_BROKER_FAILED, "The broker has not master, and this new registered broker can't not be elected as master");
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
package org.apache.rocketmq.controller.impl;

import io.openmessaging.storage.dledger.AppendFuture;
import io.openmessaging.storage.dledger.DLedgerConfig;
import io.openmessaging.storage.dledger.DLedgerLeaderElector;
import io.openmessaging.storage.dledger.DLedgerServer;
import io.openmessaging.storage.dledger.MemberState;
import io.openmessaging.storage.dledger.protocol.AppendEntryRequest;
import io.openmessaging.storage.dledger.protocol.AppendEntryResponse;
import io.openmessaging.storage.dledger.protocol.BatchAppendEntryRequest;
import java.util.ArrayList;
import java.util.List;
import java.util.Map;
import java.util.concurrent.BlockingQueue;
import java.util.concurrent.CompletableFuture;
import java.util.concurrent.ExecutorService;
import java.util.concurrent.Executors;
import java.util.concurrent.LinkedBlockingQueue;
import java.util.concurrent.TimeUnit;
import java.util.concurrent.atomic.AtomicBoolean;
import java.util.function.BiPredicate;
import java.util.function.Supplier;
import org.apache.rocketmq.common.ControllerConfig;
import org.apache.rocketmq.common.ServiceThread;
import org.apache.rocketmq.common.ThreadFactoryImpl;
import org.apache.rocketmq.common.constant.LoggerName;
import org.apache.rocketmq.controller.Controller;
import org.apache.rocketmq.controller.elect.ElectPolicy;
import org.apache.rocketmq.controller.elect.impl.DefaultElectPolicy;
import org.apache.rocketmq.controller.impl.event.ControllerResult;
import org.apache.rocketmq.controller.impl.event.EventMessage;
import org.apache.rocketmq.controller.impl.event.EventSerializer;
import org.apache.rocketmq.controller.impl.manager.ReplicasInfoManager;
import org.apache.rocketmq.logging.org.slf4j.Logger;
import org.apache.rocketmq.logging.org.slf4j.LoggerFactory;
import org.apache.rocketmq.remoting.ChannelEventListener;
import org.apache.rocketmq.remoting.CommandCustomHeader;
import org.apache.rocketmq.remoting.RemotingServer;
import org.apache.rocketmq.remoting.netty.NettyClientConfig;
import org.apache.rocketmq.remoting.netty.NettyServerConfig;
import org.apache.rocketmq.remoting.protocol.RemotingCommand;
import org.apache.rocketmq.remoting.protocol.ResponseCode;
import org.apache.rocketmq.remoting.protocol.body.SyncStateSet;
import org.apache.rocketmq.remoting.protocol.header.controller.AlterSyncStateSetRequestHeader;
import org.apache.rocketmq.remoting.protocol.header.controller.CleanControllerBrokerDataRequestHeader;
import org.apache.rocketmq.remoting.protocol.header.controller.ElectMasterRequestHeader;
import org.apache.rocketmq.remoting.protocol.header.controller.GetMetaDataResponseHeader;
import org.apache.rocketmq.remoting.protocol.header.controller.GetReplicaInfoRequestHeader;
import org.apache.rocketmq.remoting.protocol.header.controller.RegisterBrokerToControllerRequestHeader;

/**
 * The implementation of controller, based on DLedger (raft).
 */
public class DLedgerController implements Controller {

    private static final Logger log = LoggerFactory.getLogger(LoggerName.CONTROLLER_LOGGER_NAME);
    private final DLedgerServer dLedgerServer;
    private final ControllerConfig controllerConfig;
    private final DLedgerConfig dLedgerConfig;
    private final ReplicasInfoManager replicasInfoManager;
    private final EventScheduler scheduler;
    private final EventSerializer eventSerializer;
    private final RoleChangeHandler roleHandler;
    private final DLedgerControllerStateMachine statemachine;
    // Usr for checking whether the broker is alive
    private BiPredicate<String, String> brokerAlivePredicate;
    // use for elect a master
    private ElectPolicy electPolicy;

    private AtomicBoolean isScheduling = new AtomicBoolean(false);

    public DLedgerController(final ControllerConfig config, final BiPredicate<String, String> brokerAlivePredicate) {
        this(config, brokerAlivePredicate, null, null, null, null);
    }

    public DLedgerController(final ControllerConfig controllerConfig,
        final BiPredicate<String, String> brokerAlivePredicate, final NettyServerConfig nettyServerConfig,
        final NettyClientConfig nettyClientConfig, final ChannelEventListener channelEventListener,
        final ElectPolicy electPolicy) {
        this.controllerConfig = controllerConfig;
        this.eventSerializer = new EventSerializer();
        this.scheduler = new EventScheduler();
        this.brokerAlivePredicate = brokerAlivePredicate;
        this.electPolicy = electPolicy == null ? new DefaultElectPolicy() : electPolicy;
        this.dLedgerConfig = new DLedgerConfig();
        this.dLedgerConfig.setGroup(controllerConfig.getControllerDLegerGroup());
        this.dLedgerConfig.setPeers(controllerConfig.getControllerDLegerPeers());
        this.dLedgerConfig.setSelfId(controllerConfig.getControllerDLegerSelfId());
        this.dLedgerConfig.setStoreBaseDir(controllerConfig.getControllerStorePath());
        this.dLedgerConfig.setMappedFileSizeForEntryData(controllerConfig.getMappedFileSize());

        this.roleHandler = new RoleChangeHandler(dLedgerConfig.getSelfId());
        this.replicasInfoManager = new ReplicasInfoManager(controllerConfig);
        this.statemachine = new DLedgerControllerStateM
...[22678 characters omitted]...
) {
                }
            } else {
                log.info("Broker{}' master shutdown", brokerName);
            }
        }
    }

    /**
     * Notify master and all slaves for a broker that the master role changed.
     */
    public void notifyBrokerRoleChanged(final ElectMasterResponseHeader electMasterResult, final String clusterName) {
        final BrokerMemberGroup memberGroup = electMasterResult.getBrokerMemberGroup();
        if (memberGroup != null) {
            // First, inform the master
            final String master = electMasterResult.getNewMasterAddress();
            if (StringUtils.isNoneEmpty(master) && this.heartbeatManager.isBrokerActive(clusterName, master)) {
                doNotifyBrokerRoleChanged(master, MixAll.MASTER_ID, electMasterResult);
            }

            // Then, inform all slaves
            final Map<Long, String> brokerIdAddrs = memberGroup.getBrokerAddrs();
            for (Map.Entry<Long, String> broker : brokerIdAddrs.entrySet()) {
                if (!broker.getValue().equals(master) && this.heartbeatManager.isBrokerActive(clusterName, broker.getValue())) {
                    doNotifyBrokerRoleChanged(broker.getValue(), broker.getKey(), electMasterResult);
                }
            }

        }
    }

    public void doNotifyBrokerRoleChanged(final String brokerAddr, final Long brokerId,
                                          final ElectMasterResponseHeader responseHeader) {
        if (StringUtils.isNoneEmpty(brokerAddr)) {
            log.info("Try notify broker {} with id {} that role changed, responseHeader:{}", brokerAddr, brokerId, responseHeader);
            final NotifyBrokerRoleChangedRequestHeader requestHeader = new NotifyBrokerRoleChangedRequestHeader(responseHeader.getNewMasterAddress(),
                    responseHeader.getMasterEpoch(), responseHeader.getSyncStateSetEpoch(), brokerId);
            final RemotingCommand request = RemotingCommand.createRequestCommand(RequestCode.NOTIFY_BROKER_ROLE_CHANGED, requestHeader);
            try {
                this.remotingClient.invokeOneway(brokerAddr, request, 3000);
            } catch (final Exception e) {
                log.error("Failed to notify broker {} with id {} that role changed", brokerAddr, brokerId, e);
            }
        }
    }

    public void registerProcessor() {
        final ControllerRequestProcessor controllerRequestProcessor = new ControllerRequestProcessor(this);
        final RemotingServer controllerRemotingServer = this.controller.getRemotingServer();
        assert controllerRemotingServer != null;
        controllerRemotingServer.registerProcessor(RequestCode.CONTROLLER_ALTER_SYNC_STATE_SET, controllerRequestProcessor, this.controllerRequestExecutor);
        controllerRemotingServer.registerProcessor(RequestCode.CONTROLLER_ELECT_MASTER, controllerRequestProcessor, this.controllerRequestExecutor);
        controllerRemotingServer.registerProcessor(RequestCode.CONTROLLER_REGISTER_BROKER, controllerRequestProcessor, this.controllerRequestExecutor);
        controllerRemotingServer.registerProcessor(RequestCode.CONTROLLER_GET_REPLICA_INFO, controllerRequestProcessor, this.controllerRequestExecutor);
        controllerRemotingServer.registerProcessor(RequestCode.CONTROLLER_GET_METADATA_INFO, controllerRequestProcessor, this.controllerRequestExecutor);
        controllerRemotingServer.registerProcessor(RequestCode.CONTROLLER_GET_SYNC_STATE_DATA, controllerRequestProcessor, this.controllerRequestExecutor);
        controllerRemotingServer.registerProcessor(RequestCode.BROKER_HEARTBEAT, controllerRequestProcessor, this.controllerRequestExecutor);
        controllerRemotingServer.registerProcessor(RequestCode.UPDATE_CONTROLLER_CONFIG, controllerRequestProcessor, this.controllerRequestExecutor);
        controllerRemotingServer.registerProcessor(RequestCode.GET_CONTROLLER_CONFIG, controllerRequestProcessor, this.controllerRequestExecutor);
        controllerRemotingServer.registerProcessor(RequestCode.CLEAN_BROKER_DATA, controllerRequestProcessor, this.controllerRequestExecutor);
    }

    public void start() {
        this.heartbeatManager.start();
        this.controller.startup();
        this.remotingClient.start();
    }

    public void shutdown() {
        this.heartbeatManager.shutdown();
        this.controllerRequestExecutor.shutdown();
        this.controller.shutdown();
        this.remotingClient.shutdown();
    }

    public BrokerHeartbeatManager getHeartbeatManager() {
        return heartbeatManager;
    }

    public ControllerConfig getControllerConfig() {
        return controllerConfig;
    }

    public Controller getController() {
        return controller;
    }

    public NettyServerConfig getNettyServerConfig() {
        return nettyServerConfig;
    }

    public NettyClientConfig getNettyClientConfig() {
        return nettyClientConfig;
    }

    public BrokerHousekeepingService getBrokerHousekeepingService() {
        return brokerHousekeepingService;
    }

    public Configuration getConfiguration() {
        return configuration;
    }
}
./tools/src/main/java/org/apache/rocketmq/tools/command/cluster/ClusterListSubCommand.java:225:                        boolean isBrokerActive = false;
./tools/src/main/java/org/apache/rocketmq/tools/command/cluster/ClusterListSubCommand.java:228:                            isBrokerActive = Boolean.parseBoolean(kvTable.getTable().get("brokerActive"));
./tools/src/main/java/org/apache/rocketmq/tools/command/cluster/ClusterListSubCommand.java:295:                            isBrokerActive
./controller/src/main/java/org/apache/rocketmq/controller/BrokerHeartbeatManager.java:67:    boolean isBrokerActive(final String clusterName, final String brokerAddr);
./controller/src/main/java/org/apache/rocketmq/controller/impl/DLedgerController.java:37:import java.util.function.BiPredicate;
./controller/src/main/java/org/apache/rocketmq/controller/impl/DLedgerController.java:82:    private BiPredicate<String, String> brokerAlivePredicate;
./controller/src/main/java/org/apache/rocketmq/controller/impl/DLedgerController.java:88:    public DLedgerController(final ControllerConfig config, final BiPredicate<String, String> brokerAlivePredicate) {
./controller/src/main/java/org/apache/rocketmq/controller/impl/DLedgerController.java:93:        final BiPredicate<String, String> brokerAlivePredicate, final NettyServerConfig nettyServerConfig,
./controller/src/main/java/org/apache/rocketmq/controller/impl/DLedgerController.java:232:    public void setBrokerAlivePredicate(BiPredicate<String, String> brokerAlivePredicate) {
./controller/src/main/java/org/apache/rocketmq/controller/impl/DefaultBrokerHeartbeatManager.java:174:    public boolean isBrokerActive(String clusterName, String brokerAddr) {
./controller/src/main/java/org/apache/rocketmq/controller/impl/manager/ReplicasInfoManager.java:25:import java.util.function.BiPredicate;
./controller/src/main/java/org/apache/rocketmq/controller/impl/manager/ReplicasInfoManager.java:75:        final BiPredicate<String, String> brokerAlivePredicate) {
./controller/src/main/java/org/apache/rocketmq/controller/impl/manager/ReplicasInfoManager.java:324:        final BiPredicate<String, String> brokerAlivePredicate) {
./controller/src/main/java/org/apache/rocketmq/controller/ControllerManager.java:98:        this.controller = new DLedgerController(this.controllerConfig, this.heartbeatManager::isBrokerActive,
./controller/src/main/java/org/apache/rocketmq/controller/ControllerManager.java:100:                new DefaultElectPolicy(this.heartbeatManager::isBrokerActive, this.heartbeatManager::getBrokerLiveInfo));
./controller/src/main/java/org/apache/rocketmq/controller/ControllerManager.java:148:            if (StringUtils.isNoneEmpty(master) && this.heartbeatManager.isBrokerActive(clusterName, master)) {
./controller/src/main/java/org/apache/rocketmq/controller/ControllerManager.java:155:                if (!broker.getValue().equals(master) && this.heartbeatManager.isBrokerActive(clusterName, broker.getValue())) {
./controller/src/main/java/org/apache/rocketmq/controller/elect/impl/DefaultElectPolicy.java:27:import java.util.function.BiPredicate;
./controller/src/main/java/org/apache/rocketmq/controller/elect/impl/DefaultElectPolicy.java:34:    private BiPredicate<String, String> validPredicate;
./controller/src/main/java/org/apache/rocketmq/controller/elect/impl/DefaultElectPolicy.java:49:    public DefaultElectPolicy(BiPredicate<String, String> validPredicate, BiFunction<String, String, BrokerLiveInfo> additionalInfoGetter) {
./controller/src/main/java/org/apache/rocketmq/controller/elect/impl/DefaultElectPolicy.java:130:    public BiPredicate<String, String> getValidPredicate() {
./controller/src/main/java/org/apache/rocketmq/controller/elect/impl/DefaultElectPolicy.java:134:    public void setValidPredicate(BiPredicate<String, String> validPredicate) {
./controller/src/test/java/org/apache/rocketmq/controller/impl/controller/impl/manager/ReplicasInfoManagerTest.java:167:        ElectPolicy electPolicy = new DefaultElectPolicy(this.heartbeatManager::isBrokerActive, this.heartbeatManager::getBrokerLiveInfo);
./controller/src/test/java/org/apache/rocketmq/controller/impl/controller/impl/manager/ReplicasInfoManagerTest.java:178:        ElectPolicy electPolicy = new DefaultElectPolicy(this.heartbeatManager::isBrokerActive, this.heartbeatManager::getBrokerLiveInfo);
./controller/src/test/java/org/apache/rocketmq/controller/impl/controller/impl/manager/ReplicasInfoManagerTest.java:192:        ElectPolicy electPolicy = new DefaultElectPolicy(this.heartbeatManager::isBrokerActive, this.heartbeatManager::getBrokerLiveInfo);
./controller/src/test/java/org/apache/rocketmq/controller/impl/controller/impl/manager/ReplicasInfoManagerTest.java:206:        ElectPolicy electPolicy = new DefaultElectPolicy(this.heartbeatManager::isBrokerActive, this.heartbeatManager::getBrokerLiveInfo);

~~~

#### 3. bash

~~~
find controller/src/test -name '*.java' | xargs wc -l; cat controller/src/test/java/org/apache/rocketmq/controller/impl/controller/impl/manager/ReplicasInfoManagerTest.java controller/src/test/java/org/apache/rocketmq/controller/impl/manager/ReplicasInfoManagerTest.java 2>/dev/null; git log --oneline -8 -- controller
~~~

**Result 3**

~~~
exit code 0, 0.4s
  317 controller/src/test/java/org/apache/rocketmq/controller/impl/controller/impl/DLedgerControllerTest.java
   50 controller/src/test/java/org/apache/rocketmq/controller/impl/controller/impl/DefaultBrokerHeartbeatManagerTest.java
  311 controller/src/test/java/org/apache/rocketmq/controller/impl/controller/impl/manager/ReplicasInfoManagerTest.java
  202 controller/src/test/java/org/apache/rocketmq/controller/impl/controller/ControllerManagerTest.java
  880 total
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
import org.apache.rocketmq.controller.elect.ElectPolicy;
import org.apache.rocketmq.controller.elect.impl.DefaultElectPolicy;
import org.apache.rocketmq.controller.impl.DefaultBrokerHeartbeatManager;
import org.apache.rocketmq.controller.impl.event.ControllerResult;
import org.apache.rocketmq.controller.impl.event.ElectMasterEvent;
import org.apache.rocketmq.controller.impl.event.EventMessage;
import org.apache.rocketmq.controller.impl.manager.ReplicasInfoManager;
import org.apache.rocketmq.remoting.protocol.RemotingSerializable;
import org.apache.rocketmq.remoting.protocol.ResponseCode;
import org.apache.rocketmq.remoting.protocol.body.SyncStateSet;
import org.apache.rocketmq.remoting.protocol.header.controller.AlterSyncStateSetRequestHeader;
import org.apache.rocketmq.remoting.protocol.header.controller.AlterSyncStateSetResponseHeader;
import org.apache.rocketmq.remoting.protocol.header.controller.CleanControllerBrokerDataRequestHeader;
import org.apache.rocketmq.remoting.protocol.header.controller.ElectMasterRequestHeader;
import org.apache.rocketmq.remoting.protocol.header.controller.ElectMasterResponseHeader;
import org.apache.rocketmq.remoting.protocol.header.controller.GetReplicaInfoRequestHeader;
import org.apache.rocketmq.remoting.protocol.header.controller.GetReplicaInfoResponseHeader;
import org.apache.rocketmq.remoting.protocol.header.controller.RegisterBrokerToControllerRequestHeader;
import org.apache.rocketmq.remoting.protocol.header.controller.RegisterBrokerToControllerResponseHeader;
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
        final GetReplicaInfoResponseHeader replicaInfo = resp.getResponse();
        final SyncStateSet syncStateSet
...[3185 characters omitted]...
StillAlive();
        final ControllerResult<ElectMasterResponseHeader> cResult = this.replicasInfoManager.electMaster(request,
            electPolicy);
        assertEquals(ResponseCode.CONTROLLER_ELECT_MASTER_FAILED, cResult.getResponseCode());
    }

    @Test
    public void testElectMasterPreferHigherEpoch() {
        mockMetaData();
        final ElectMasterRequestHeader request = new ElectMasterRequestHeader("broker1");
        ElectPolicy electPolicy = new DefaultElectPolicy(this.heartbeatManager::isBrokerActive, this.heartbeatManager::getBrokerLiveInfo);
        mockHeartbeatDataHigherEpoch();
        final ControllerResult<ElectMasterResponseHeader> cResult = this.replicasInfoManager.electMaster(request,
            electPolicy);
        final ElectMasterResponseHeader response = cResult.getResponse();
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
        final ElectMasterResponseHeader response = cResult.getResponse();
        assertEquals(response.getMasterEpoch(), 2);
        assertFalse(response.getNewMasterAddress().isEmpty());
        assertEquals("127.0.0.1:9002", response.getNewMasterAddress());
    }

    @Test
    public void testElectMasterPreferHigherPriorityWhenEpochAndOffsetEquals() {
        mockMetaData();
        final ElectMasterRequestHeader request = new ElectMasterRequestHeader("broker1");
        ElectPolicy electPolicy = new DefaultElectPolicy(this.heartbeatManager::isBrokerActive, this.heartbeatManager::getBrokerLiveInfo);
        mockHeartbeatDataHigherPriority();
        final ControllerResult<ElectMasterResponseHeader> cResult = this.replicasInfoManager.electMaster(request,
                electPolicy);
        final ElectMasterResponseHeader response = cResult.getResponse();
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
        assertEquals(cResult1.getResponseCode(), ResponseCode.CONTROLLER_ELECT_MASTER_FAILED);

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
c5e8a8b80 Fix dleger logging issue (#5607)
93e82c820 [ISSUE #5569]Support broker priority election for controller mode (#5548)
bfa02529c [ISSUE #5572]Remove useless introduction in BrokerInfo
139dad04c [ISSUE #5558] Fix typos in DLedgerController
4469fb51d Update group id of rocketmq logging (#5564)
a68078fef [ISSUE #5484] Replace logging module with the shaded logback (#5540)
d78127165 Move the header of the controller to the upper layer (#5550)
5293eba54 [ISSUE #5544] Replace DLedgerServer#getdLedgerLeaderElector deprecated method (#5545)

~~~

#### 4. view

~~~
{
 "path": "controller/src/main/java/org/apache/rocketmq/controller/impl/manager/ReplicasInfoManager.java",
 "start": 58,
 "end": 280
}
~~~

**Result 4**

~~~
controller/src/main/java/org/apache/rocketmq/controller/impl/manager/ReplicasInfoManager.java, lines 58-280 of 469
58	 * state machine It should be noted that this class is not thread safe, and the upper layer needs to ensure that it can
59	 * be called sequentially
60	 */
61	public class ReplicasInfoManager {
62	    private static final Logger log = LoggerFactory.getLogger(LoggerName.CONTROLLER_LOGGER_NAME);
63	    private final ControllerConfig controllerConfig;
64	    private final Map<String/* brokerName */, BrokerInfo> replicaInfoTable;
65	    private final Map<String/* brokerName */, SyncStateInfo> syncStateSetInfoTable;
66
67	    public ReplicasInfoManager(final ControllerConfig config) {
68	        this.controllerConfig = config;
69	        this.replicaInfoTable = new HashMap<>();
70	        this.syncStateSetInfoTable = new HashMap<>();
71	    }
72
73	    public ControllerResult<AlterSyncStateSetResponseHeader> alterSyncStateSet(
74	        final AlterSyncStateSetRequestHeader request, final SyncStateSet syncStateSet,
75	        final BiPredicate<String, String> brokerAlivePredicate) {
76	        final String brokerName = request.getBrokerName();
77	        final ControllerResult<AlterSyncStateSetResponseHeader> result = new ControllerResult<>(new AlterSyncStateSetResponseHeader());
78	        final AlterSyncStateSetResponseHeader response = result.getResponse();
79
80	        if (isContainsBroker(brokerName)) {
81	            final Set<String> newSyncStateSet = syncStateSet.getSyncStateSet();
82	            final SyncStateInfo syncStateInfo = this.syncStateSetInfoTable.get(brokerName);
83	            final BrokerInfo brokerInfo = this.replicaInfoTable.get(brokerName);
84
85	            // Check whether the oldSyncStateSet is equal with newSyncStateSet
86	            final Set<String> oldSyncStateSet = syncStateInfo.getSyncStateSet();
87	            if (oldSyncStateSet.size() == newSyncStateSet.size() && oldSyncStateSet.containsAll(newSyncStateSet)) {
88	                String err = "The newSyncStateSet is equal with oldSyncStateSet, no needed to update syncStateSet";
89	                log.warn("{}", err);
90	                result.setCodeAndRemark(ResponseCode.CONTROLLER_ALTER_SYNC_STATE_SET_FAILED, err);
91	                return result;
92	            }
93
94	            // Check master
95	            if (!syncStateInfo.getMasterAddress().equals(request.getMasterAddress())) {
96	                String err = String.format("Rejecting alter syncStateSet request because the current leader is:{%s}, not {%s}",
97	                    syncStateInfo.getMasterAddress(), request.getMasterAddress());
98	                log.error("{}", err);
99	                result.setCodeAndRemark(ResponseCode.CONTROLLER_INVALID_MASTER, err);
100	                return result;
101	            }
102
103	            // Check master epoch
104	            if (request.getMasterEpoch() != syncStateInfo.getMasterEpoch()) {
105	                String err = String.format("Rejecting alter syncStateSet request because the current master epoch is:{%d}, not {%d}",
106	                    syncStateInfo.getMasterEpoch(), request.getMasterEpoch());
107	                log.error("{}", err);
108	                result.setCodeAndRemark(ResponseCode.CONTROLLER_FENCED_MASTER_EPOCH, err);
109	                return result;
110	            }
111
112	            // Check syncStateSet epoch
113	            if (syncStateSet.getSyncStateSetEpoch() != syncStateInfo.getSyncStateSetEpoch()) {
114	                String err = String.format("Rejecting alter syncStateSet request because the current syncStateSet epoch is:{%d}, not {%d}",
115	                    syncStateInfo.getSyncStateSetEpoch(), syncStateSet.getSyncStateSetEpoch());
116	                log.error("{}", err);
117	                result.setCodeAndRemark(ResponseCode.CONTROLLER_FENCED_SYNC_STATE_SET_EPOCH, err);
118	                return result;
119	            }
120
121	            // Check newSyncStateSet correctness
122	            for (String replicas : newSyncStateSet) {
123	                if (!brokerInfo.isBrokerExist(replicas)) {
124	                    String err = String.format("Rejecting alter syncStateSet request because the replicas {%s} don't exist", replicas);
125	                    log.error("{}", err);
126	                    result.setCodeAndRemark(ResponseCode.CONTROLLER_INVALID_REPLICAS, err);
127	                    return result;
128	                }
129	                if (!brokerAlivePredicate.test(brokerInfo.getClusterName(), replicas)) {
130	                    String err = String.format("Rejecting alter syncStateSet request because the replicas {%s} don't alive", replicas);
131	                    log.error(err);
132	                    result.setCodeAndRemark(ResponseCode.CONTROLLER_BROKER_NOT_ALIVE, err);
133	                    return result;
134	                }
135	            }
136
137	            if (!newSyncStateSet.contains(syncStateInfo.getMasterAddress())) {
138	                String err = String.format("Rejecting alter syncStateSet request because the newSyncStateSet don't contains origin leader {%s}", syncStateInfo.getMasterAddress());
139	                log.error(err);
140	                result.setCodeAndRemark(ResponseCode.CONTROLLER_ALTER_SYNC_STATE_SET_FAILED, err);
141	                return result;
142	            }
143
144	            // Generate event
145	            int epoch = syncStateInfo.getSyncStateSetEpoch() + 1;
146	            response.setNewSyncStateSetEpoch(epoch);
147	            result.setBody(new SyncStateSet(newSyncStateSet, epoch).encode());
148	            final AlterSyncStateSetEvent event = new AlterSyncStateSetEvent(brokerName, newSyncStateSet);
149	            result.addEvent(event);
150	            return result;
151	        }
152	        result.setCodeAndRemark(ResponseCode.CONTROLLER_ALTER_SYNC_STATE_SET_FAILED, "Broker metadata is not existed");
153	        return result;
154	    }
155
156	    public ControllerResult<ElectMasterResponseHeader> electMaster(final ElectMasterRequestHeader request,
157	        final ElectPolicy electPolicy) {
158	        final String brokerName = request.getBrokerName();
159	        final String assignBrokerAddress = request.getBrokerAddress();
160	        final ControllerResult<ElectMasterResponseHeader> result = new ControllerResult<>(new ElectMasterResponseHeader());
161	        if (isContainsBroker(brokerName)) {
162	            final SyncStateInfo syncStateInfo = this.syncStateSetInfoTable.get(brokerName);
163	            final BrokerInfo brokerInfo = this.replicaInfoTable.get(brokerName);
164	            final Set<String> syncStateSet = syncStateInfo.getSyncStateSet();
165	            final String oldMaster = syncStateInfo.getMasterAddress();
166	            Set<String> allReplicaBrokers = controllerConfig.isEnableElectUncleanMaster() ? brokerInfo.getAllBroker() : null;
167
168	            // elect by policy
169	            String newMaster = electPolicy.elect(brokerInfo.getClusterName(), syncStateSet, allReplicaBrokers, oldMaster, assignBrokerAddress);
170	            if (StringUtils.isNotEmpty(newMaster) && newMaster.equals(oldMaster)) {
171	                // old master still valid, change nothing
172	                String err = String.format("The old master %s is still alive, not need to elect new master for broker %s", oldMaster, brokerInfo.getBrokerName());
173	                log.warn("{}", err);
174	                result.setCodeAndRemark(ResponseCode.CONTROLLER_ELECT_MASTER_FAILED, err);
175	                return result;
176	            }
177	            // a new master is elected
178	            if (StringUtils.isNotEmpty(newMaster)) {
179	                final int masterEpoch = this.syncStateSetInfoTable.get(brokerName).getMasterEpoch();
180	                final int syncStateSetEpoch = this.syncStateSetInfoTable.get(brokerName).getSyncStateSetEpoch();
181	                final ElectMasterResponseHeader response = result.getResponse();
182	                response.setNewMasterAddress(newMaster);
183	                response.setMasterEpoch(masterEpoch + 1);
184	                response.setSyncStateSetEpoch(syncStateSetEpoch);
185	                BrokerMemberGroup brokerMemberGroup = buildBrokerMemberGroup(brokerName);
186	                if (null != brokerMemberGroup) {
187	                    response.setBrokerMemberGroup(brokerMemberGroup);
188	                    result.setBody(brokerMemberGroup.encode());
189	                }
190	                final ElectMasterEvent event = new ElectMasterEvent(brokerName, newMaster);
191	                result.addEvent(event);
192	                return result;
193	            }
194	            // If elect failed, we still need to apply an ElectMasterEvent to tell the statemachine
195	            // that the master was shutdown and no new master was elected.
196	            final ElectMasterEvent event = new ElectMasterEvent(false, brokerName);
197	            result.addEvent(event);
198	            result.setCodeAndRemark(ResponseCode.CONTROLLER_MASTER_NOT_AVAILABLE, "Failed to elect a new broker master");
199	            return result;
200	        }
201	        result.setCodeAndRemark(ResponseCode.CONTROLLER_ELECT_MASTER_FAILED, "Broker metadata is not existed");
202	        return result;
203	    }
204
205	    private BrokerMemberGroup buildBrokerMemberGroup(final String brokerName) {
206	        if (isContainsBroker(brokerName)) {
207	            final BrokerInfo brokerInfo = this.replicaInfoTable.get(brokerName);
208	            final BrokerMemberGroup group = new BrokerMemberGroup(brokerInfo.getClusterName(), brokerName);
209	            final HashMap<String, Long> brokerIdTable = brokerInfo.getBrokerIdTable();
210	            final HashMap<Long, String> memberGroup = new HashMap<>();
211	            brokerIdTable.forEach((addr, id) -> memberGroup.put(id, addr));
212	            group.setBrokerAddrs(memberGroup);
213	            return group;
214	        }
215	        return null;
216	    }
217
218	    public ControllerResult<RegisterBrokerToControllerResponseHeader> registerBroker(
219	        final RegisterBrokerToControllerRequestHeader request) {
220	        final String brokerName = request.getBrokerName();
221	        final String brokerAddress = request.getBrokerAddress();
222	        final ControllerResult<RegisterBrokerToControllerResponseHeader> result = new ControllerResult<>(new RegisterBrokerToControllerResponseHeader());
223	        final RegisterBrokerToControllerResponseHeader response = result.getResponse();
224	        boolean canBeElectedAsMaster;
225	        if (isContainsBroker(brokerName)) {
226	            final SyncStateInfo syncStateInfo = this.syncStateSetInfoTable.get(brokerName);
227	            final BrokerInfo brokerInfo = this.replicaInfoTable.get(brokerName);
228
229	            // Get brokerId.
230	            long brokerId;
231	            if (!brokerInfo.isBrokerExist(brokerAddress)) {
232	                // If this broker replicas is first time come online, we need to apply a new id for this replicas.
233	                brokerId = brokerInfo.newBrokerId();
234	                final ApplyBrokerIdEvent applyIdEvent = new ApplyBrokerIdEvent(request.getBrokerName(), brokerAddress, brokerId);
235	                result.addEvent(applyIdEvent);
236	            } else {
237	                brokerId = brokerInfo.getBrokerId(brokerAddress);
238	            }
239	            response.setBrokerId(brokerId);
240	            response.setMasterEpoch(syncStateInfo.getMasterEpoch());
241	            response.setSyncStateSetEpoch(syncStateInfo.getSyncStateSetEpoch());
242
243	            if (syncStateInfo.isMasterExist()) {
244	                // If the master is alive, just return master info.
245	                final String masterAddress = syncStateInfo.getMasterAddress();
246	                response.setMasterAddress(masterAddress);
247	                return result;
248	            } else {
249	                // If the master is not alive, we should elect a new master:
250	                // Case1: This replicas was in sync state set list
251	                // Case2: The option {EnableElectUncleanMaster} is true
252	                canBeElectedAsMaster = syncStateInfo.getSyncStateSet().contains(brokerAddress) || this.controllerConfig.isEnableElectUncleanMaster();
253	            }
254	        } else {
255	            // If the broker's metadata does not exist in the state machine, the replicas can be elected as master directly.
256	            canBeElectedAsMaster = true;
257	        }
258
259	        if (canBeElectedAsMaster) {
260	            final boolean isBrokerExist = isContainsBroker(brokerName);
261	            int masterEpoch = isBrokerExist ? this.syncStateSetInfoTable.get(brokerName).getMasterEpoch() + 1 : 1;
262	            int syncStateSetEpoch = isBrokerExist ? this.syncStateSetInfoTable.get(brokerName).getSyncStateSetEpoch() + 1 : 1;
263	            response.setMasterAddress(request.getBrokerAddress());
264	            response.setMasterEpoch(masterEpoch);
265	            response.setSyncStateSetEpoch(syncStateSetEpoch);
266	            response.setBrokerId(MixAll.MASTER_ID);
267
268	            final ElectMasterEvent event = new ElectMasterEvent(true, brokerName, brokerAddress, request.getClusterName());
269	            result.addEvent(event);
270	            return result;
271	        }
272
273	        response.setMasterAddress("");
274	        result.setCodeAndRemark(ResponseCode.CONTROLLER_REGISTER_BROKER_FAILED, "The broker has not master, and this new registered broker can't not be elected as master");
275	        return result;
276	    }
277
278	    public ControllerResult<GetReplicaInfoResponseHeader> getReplicaInfo(final GetReplicaInfoRequestHeader request) {
279	        final String brokerName = request.getBrokerName();
280	        final ControllerResult<GetReplicaInfoResponseHeader> result = new ControllerResult<>(new GetReplicaInfoResponseHeader());
~~~

#### 5. view

~~~
{
 "path": "controller/src/main/java/org/apache/rocketmq/controller/impl/DLedgerController.java",
 "start": 110,
 "end": 330
}
~~~

**Result 5**

~~~
controller/src/main/java/org/apache/rocketmq/controller/impl/DLedgerController.java, lines 110-330 of 482
110	        this.statemachine = new DLedgerControllerStateMachine(replicasInfoManager, this.eventSerializer, dLedgerConfig.getSelfId());
111
112	        // Register statemachine and role handler.
113	        this.dLedgerServer = new DLedgerServer(dLedgerConfig, nettyServerConfig, nettyClientConfig, channelEventListener);
114	        this.dLedgerServer.registerStateMachine(this.statemachine);
115	        this.dLedgerServer.getDLedgerLeaderElector().addRoleChangeHandler(this.roleHandler);
116	    }
117
118	    @Override
119	    public void startup() {
120	        this.dLedgerServer.startup();
121	    }
122
123	    @Override
124	    public void shutdown() {
125	        this.dLedgerServer.shutdown();
126	    }
127
128	    @Override
129	    public void startScheduling() {
130	        if (this.isScheduling.compareAndSet(false, true)) {
131	            log.info("Start scheduling controller events");
132	            this.scheduler.start();
133	        }
134	    }
135
136	    @Override
137	    public void stopScheduling() {
138	        if (this.isScheduling.compareAndSet(true, false)) {
139	            log.info("Stop scheduling controller events");
140	            this.scheduler.shutdown(true);
141	        }
142	    }
143
144	    @Override
145	    public boolean isLeaderState() {
146	        return this.roleHandler.isLeaderState();
147	    }
148
149	    public ControllerConfig getControllerConfig() {
150	        return controllerConfig;
151	    }
152
153	    @Override
154	    public CompletableFuture<RemotingCommand> alterSyncStateSet(AlterSyncStateSetRequestHeader request,
155	        final SyncStateSet syncStateSet) {
156	        return this.scheduler.appendEvent("alterSyncStateSet",
157	            () -> this.replicasInfoManager.alterSyncStateSet(request, syncStateSet, this.brokerAlivePredicate), true);
158	    }
159
160	    @Override
161	    public CompletableFuture<RemotingCommand> electMaster(final ElectMasterRequestHeader request) {
162	        return this.scheduler.appendEvent("electMaster",
163	            () -> this.replicasInfoManager.electMaster(request, this.electPolicy), true);
164	    }
165
166	    @Override
167	    public CompletableFuture<RemotingCommand> registerBroker(RegisterBrokerToControllerRequestHeader request) {
168	        return this.scheduler.appendEvent("registerBroker",
169	            () -> this.replicasInfoManager.registerBroker(request), true);
170	    }
171
172	    @Override
173	    public CompletableFuture<RemotingCommand> getReplicaInfo(final GetReplicaInfoRequestHeader request) {
174	        return this.scheduler.appendEvent("getReplicaInfo",
175	            () -> this.replicasInfoManager.getReplicaInfo(request), false);
176	    }
177
178	    @Override
179	    public CompletableFuture<RemotingCommand> getSyncStateData(List<String> brokerNames) {
180	        return this.scheduler.appendEvent("getSyncStateData",
181	            () -> this.replicasInfoManager.getSyncStateData(brokerNames), false);
182	    }
183
184	    @Override
185	    public RemotingCommand getControllerMetadata() {
186	        final MemberState state = getMemberState();
187	        final Map<String, String> peers = state.getPeerMap();
188	        final StringBuilder sb = new StringBuilder();
189	        for (Map.Entry<String, String> entry : peers.entrySet()) {
190	            final String peer = entry.getKey() + ":" + entry.getValue();
191	            sb.append(peer).append(";");
192	        }
193	        return RemotingCommand.createResponseCommandWithHeader(ResponseCode.SUCCESS, new GetMetaDataResponseHeader(
194	            state.getGroup(), state.getLeaderId(), state.getLeaderAddr(), state.isLeader(), sb.toString()));
195	    }
196
197	    @Override
198	    public RemotingServer getRemotingServer() {
199	        return this.dLedgerServer.getRemotingServer();
200	    }
201
202	    @Override
203	    public CompletableFuture<RemotingCommand> cleanBrokerData(
204	        final CleanControllerBrokerDataRequestHeader requestHeader) {
205	        return this.scheduler.appendEvent("cleanBrokerData",
206	            () -> this.replicasInfoManager.cleanBrokerData(requestHeader, this.brokerAlivePredicate), true);
207	    }
208
209	    /**
210	     * Append the request to DLedger, and wait for DLedger to commit the request.
211	     */
212	    private boolean appendToDLedgerAndWait(final AppendEntryRequest request) throws Throwable {
213	        if (request != null) {
214	            request.setGroup(this.dLedgerConfig.getGroup());
215	            request.setRemoteId(this.dLedgerConfig.getSelfId());
216
217	            final AppendFuture<AppendEntryResponse> dLedgerFuture = (AppendFuture<AppendEntryResponse>) dLedgerServer.handleAppend(request);
218	            if (dLedgerFuture.getPos() == -1) {
219	                return false;
220	            }
221	            dLedgerFuture.get(5, TimeUnit.SECONDS);
222	            return true;
223	        }
224	        return false;
225	    }
226
227	    // Only for test
228	    public MemberState getMemberState() {
229	        return this.dLedgerServer.getMemberState();
230	    }
231
232	    public void setBrokerAlivePredicate(BiPredicate<String, String> brokerAlivePredicate) {
233	        this.brokerAlivePredicate = brokerAlivePredicate;
234	    }
235
236	    public void setElectPolicy(ElectPolicy electPolicy) {
237	        this.electPolicy = electPolicy;
238	    }
239
240	    /**
241	     * Event handler that handle event
242	     */
243	    interface EventHandler<T> {
244	        /**
245	         * Run the controller event
246	         */
247	        void run() throws Throwable;
248
249	        /**
250	         * Return the completableFuture
251	         */
252	        CompletableFuture<RemotingCommand> future();
253
254	        /**
255	         * Handle Exception.
256	         */
257	        void handleException(final Throwable t);
258	    }
259
260	    /**
261	     * Event scheduler, schedule event handler from event queue
262	     */
263	    class EventScheduler extends ServiceThread {
264	        private final BlockingQueue<EventHandler> eventQueue;
265
266	        public EventScheduler() {
267	            this.eventQueue = new LinkedBlockingQueue<>(1024);
268	        }
269
270	        @Override
271	        public String getServiceName() {
272	            return EventScheduler.class.getName();
273	        }
274
275	        @Override
276	        public void run() {
277	            log.info("Start event scheduler.");
278	            while (!isStopped()) {
279	                EventHandler handler;
280	                try {
281	                    handler = this.eventQueue.poll(5, TimeUnit.SECONDS);
282	                } catch (final InterruptedException e) {
283	                    continue;
284	                }
285	                try {
286	                    if (handler != null) {
287	                        handler.run();
288	                    }
289	                } catch (final Throwable e) {
290	                    handler.handleException(e);
291	                }
292	            }
293	        }
294
295	        public <T> CompletableFuture<RemotingCommand> appendEvent(final String name,
296	            final Supplier<ControllerResult<T>> supplier, boolean isWriteEvent) {
297	            if (isStopped() || !DLedgerController.this.roleHandler.isLeaderState()) {
298	                final RemotingCommand command = RemotingCommand.createResponseCommand(ResponseCode.CONTROLLER_NOT_LEADER, "The controller is not in leader state");
299	                final CompletableFuture<RemotingCommand> future = new CompletableFuture<>();
300	                future.complete(command);
301	                return future;
302	            }
303
304	            final EventHandler<T> event = new ControllerEventHandler<>(name, supplier, isWriteEvent);
305	            int tryTimes = 0;
306	            while (true) {
307	                try {
308	                    if (!this.eventQueue.offer(event, 5, TimeUnit.SECONDS)) {
309	                        continue;
310	                    }
311	                    return event.future();
312	                } catch (final InterruptedException e) {
313	                    log.error("Error happen in EventScheduler when append event", e);
314	                    tryTimes++;
315	                    if (tryTimes > 3) {
316	                        return null;
317	                    }
318	                }
319	            }
320	        }
321	    }
322
323	    /**
324	     * Event handler, get events from supplier, and append events to DLedger
325	     */
326	    class ControllerEventHandler<T> implements EventHandler<T> {
327	        private final String name;
328	        private final Supplier<ControllerResult<T>> supplier;
329	        private final CompletableFuture<RemotingCommand> future;
330	        private final boolean isWriteEvent;
~~~

#### 6. bash

~~~
sed -n 60,317p controller/src/test/java/org/apache/rocketmq/controller/impl/controller/impl/DLedgerControllerTest.java
~~~

**Result 6**

~~~
exit code 0, 0.3s

    public DLedgerController launchController(final String group, final String peers, final String selfId,
        String storeType, final boolean isEnableElectUncleanMaster) {
        String tmpdir = System.getProperty("java.io.tmpdir");
        final String path = (StringUtils.endsWith(tmpdir, File.separator) ? tmpdir : tmpdir + File.separator) + group + File.separator + selfId;
        baseDirs.add(path);

        final ControllerConfig config = new ControllerConfig();
        config.setControllerDLegerGroup(group);
        config.setControllerDLegerPeers(peers);
        config.setControllerDLegerSelfId(selfId);
        config.setControllerStorePath(path);
        config.setMappedFileSize(10 * 1024 * 1024);
        config.setEnableElectUncleanMaster(isEnableElectUncleanMaster);

        final DLedgerController controller = new DLedgerController(config, (str1, str2) -> true);

        controller.startup();
        return controller;
    }

    @Before
    public void startup() {
        this.baseDirs = new ArrayList<>();
        this.controllers = new ArrayList<>();
    }

    @After
    public void tearDown() {
        for (Controller controller : this.controllers) {
            controller.shutdown();
        }
        for (String dir : this.baseDirs) {
            new File(dir).delete();
        }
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
        final SyncStateSet syncStateSet = RemotingSerializable.decode(getInfoResponse.getBody(), SyncStateSet.class);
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

#### 7. bash

~~~
sed -n 50,202p controller/src/test/java/org/apache/rocketmq/controller/impl/controller/ControllerManagerTest.java; sed -n 100,165p controller/src/test/java/org/apache/rocketmq/controller/impl/controller/impl/manager/ReplicasInfoManagerTest.java
~~~

**Result 7**

~~~
exit code 0, 0.4s
import static org.awaitility.Awaitility.await;
import static org.junit.Assert.assertEquals;
import static org.junit.Assert.assertTrue;

public class ControllerManagerTest {
    private List<String> baseDirs;
    private List<ControllerManager> controllers;
    private NettyRemotingClient remotingClient;
    private NettyRemotingClient remotingClient1;

    public ControllerManager launchManager(final String group, final String peers, final String selfId) {
        String tmpdir = System.getProperty("java.io.tmpdir");
        final String path = (StringUtils.endsWith(tmpdir, File.separator) ? tmpdir : tmpdir + File.separator) + group + File.separator + selfId;
        baseDirs.add(path);

        final ControllerConfig config = new ControllerConfig();
        config.setControllerDLegerGroup(group);
        config.setControllerDLegerPeers(peers);
        config.setControllerDLegerSelfId(selfId);
        config.setControllerStorePath(path);
        config.setMappedFileSize(10 * 1024 * 1024);
        config.setEnableElectUncleanMaster(true);
        config.setScanNotActiveBrokerInterval(1000L);

        final NettyServerConfig serverConfig = new NettyServerConfig();

        final ControllerManager manager = new ControllerManager(config, serverConfig, new NettyClientConfig());
        manager.initialize();
        manager.start();
        this.controllers.add(manager);
        return manager;
    }

    @Before
    public void startup() {
        this.baseDirs = new ArrayList<>();
        this.controllers = new ArrayList<>();
        this.remotingClient = new NettyRemotingClient(new NettyClientConfig());
        this.remotingClient.start();
        this.remotingClient1 = new NettyRemotingClient(new NettyClientConfig());
        this.remotingClient1.start();
    }

    public ControllerManager waitLeader(final List<ControllerManager> controllers) throws Exception {
        if (controllers.isEmpty()) {
            return null;
        }
        DLedgerController c1 = (DLedgerController) controllers.get(0).getController();

        ControllerManager manager = await().atMost(Duration.ofSeconds(10)).until(() -> {
            String leaderId = c1.getMemberState().getLeaderId();
            if (null == leaderId) {
                return null;
            }
            for (ControllerManager controllerManager : controllers) {
                final DLedgerController controller = (DLedgerController) controllerManager.getController();
                if (controller.getMemberState().getSelfId().equals(leaderId) && controller.isLeaderState()) {
                    return controllerManager;
                }
            }
            return null;
        }, item -> item != null);
        return manager;
    }

    public void mockData() {
        String group = UUID.randomUUID().toString();
        String peers = String.format("n0-localhost:%d;n1-localhost:%d;n2-localhost:%d", 30000, 30001, 30002);
        launchManager(group, peers, "n0");
        launchManager(group, peers, "n1");
        launchManager(group, peers, "n2");
    }

    /**
     * Register broker to controller
     */
    public RegisterBrokerToControllerResponseHeader registerBroker(
        final String controllerAddress, final String clusterName,
        final String brokerName, final String address, final RemotingClient client,
        final long heartbeatTimeoutMillis) throws Exception {

        final RegisterBrokerToControllerRequestHeader requestHeader = new RegisterBrokerToControllerRequestHeader(clusterName, brokerName, address);
        // Timeout = 3000
        requestHeader.setHeartbeatTimeoutMillis(heartbeatTimeoutMillis);
        final RemotingCommand request = RemotingCommand.createRequestCommand(RequestCode.CONTROLLER_REGISTER_BROKER, requestHeader);
        final RemotingCommand response = client.invokeSync(controllerAddress, request, 3000);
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

    @Test
    public void testSomeApi() throws Exception {
        mockData();
        final ControllerManager leader = waitLeader(this.controllers);
        String leaderAddr = "localhost" + ":" + leader.getController().getRemotingServer().localListenPort();

        // Register two broker, the first one is master.
        final RegisterBrokerToControllerResponseHeader responseHeader1 = registerBroker(leaderAddr, "cluster1", "broker1", "127.0.0.1:8000", this.remotingClient, 1000L);
        assert responseHeader1 != null;
        assertEquals(responseHeader1.getBrokerId(), MixAll.MASTER_ID);

        final RegisterBrokerToControllerResponseHeader responseHeader2 = registerBroker(leaderAddr, "cluster1", "broker1", "127.0.0.1:8001", this.remotingClient1, 4000L);
        assert responseHeader2 != null;
        assertEquals(responseHeader2.getBrokerId(), 2);

        // Send heartbeat for broker2
        ScheduledExecutorService executor = Executors.newSingleThreadScheduledExecutor();
        executor.scheduleAtFixedRate(() -> {
            final BrokerHeartbeatRequestHeader heartbeatRequestHeader = new BrokerHeartbeatRequestHeader();
            heartbeatRequestHeader.setClusterName("cluster1");
            heartbeatRequestHeader.setBrokerName("broker1");
            heartbeatRequestHeader.setBrokerAddr("127.0.0.1:8001");
            final RemotingCommand request = RemotingCommand.createRequestCommand(RequestCode.BROKER_HEARTBEAT, heartbeatRequestHeader);
            try {
                final RemotingCommand remotingCommand = this.remotingClient1.invokeSync(leaderAddr, request, 3000);
            } catch (Exception e) {
                e.printStackTrace();
            }
        }, 0, 2000L, TimeUnit.MILLISECONDS);
        Boolean flag = await().atMost(Duration.ofSeconds(5)).until(() -> {
            final GetReplicaInfoRequestHeader requestHeader = new GetReplicaInfoRequestHeader("broker1");
            final RemotingCommand request = RemotingCommand.createRequestCommand(RequestCode.CONTROLLER_GET_REPLICA_INFO, requestHeader);
            final RemotingCommand response = this.remotingClient1.invokeSync(leaderAddr, request, 3000);
            final GetReplicaInfoResponseHeader responseHeader = (GetReplicaInfoResponseHeader) response.decodeCommandCustomHeader(GetReplicaInfoResponseHeader.class);
            return StringUtils.equals(responseHeader.getMasterAddress(), "127.0.0.1:8001");
        }, item -> item);

        // The new master should be broker2.
        assertTrue(flag);

        executor.shutdown();
    }

    @After
    public void tearDown() {
        for (ControllerManager controller : this.controllers) {
            controller.shutdown();
        }
        for (String dir : this.baseDirs) {
            new File(dir).delete();
        }
        this.remotingClient.shutdown();
        this.remotingClient1.shutdown();
    }
}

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
            1, 3L, 0);
        this.heartbeatManager.registerBroker("cluster1", "broker1", "127.0.0.1:9001", 1L, 10000000000L, null,
            1, 2L, 0);
        this.heartbeatManager.registerBroker("cluster1", "broker1", "127.0.0.1:9002", 1L, 10000000000L, null,
            1, 3L, 0);
    }

    public void mockHeartbeatDataHigherEpoch() {
        this.heartbeatManager.registerBroker("cluster1", "broker1", "127.0.0.1:9000", 1L, -10000L, null,
            1, 3L, 0);
        this.heartbeatManager.registerBroker("cluster1", "broker1", "127.0.0.1:9001", 1L, 10000000000L, null,
            1, 2L, 0);
        this.heartbeatManager.registerBroker("cluster1", "broker1", "127.0.0.1:9002", 1L, 10000000000L, null,
            0, 3L, 0);
    }

    public void mockHeartbeatDataHigherOffset() {
        this.heartbeatManager.registerBroker("cluster1", "broker1", "127.0.0.1:9000", 1L, -10000L, null,
            1, 3L, 0);
        this.heartbeatManager.registerBroker("cluster1", "broker1", "127.0.0.1:9001", 1L, 10000000000L, null,
            1, 2L, 0);
        this.heartbeatManager.registerBroker("cluster1", "broker1", "127.0.0.1:9002", 1L, 10000000000L, null,
            1, 3L, 0);
    }

    public void mockHeartbeatDataHigherPriority() {
        this.heartbeatManager.registerBroker("cluster1", "broker1", "127.0.0.1:9000", 1L, -10000L, null,
                1, 3L, 3);
        this.heartbeatManager.registerBroker("cluster1", "broker1", "127.0.0.1:9001", 1L, 10000000000L, null,
                1, 3L, 2);
        this.heartbeatManager.registerBroker("cluster1", "broker1", "127.0.0.1:9002", 1L, 10000000000L, null,
                1, 3L, 1);
    }

    @Test
    public void testElectMasterOldMasterStillAlive() {
        mockMetaData();

~~~

#### 8. bash

~~~
sed -n 75,150p controller/src/main/java/org/apache/rocketmq/controller/ControllerManager.java; sed -n 40,200p controller/src/main/java/org/apache/rocketmq/controller/impl/DefaultBrokerHeartbeatManager.java
~~~

**Result 8**

~~~
exit code 0, 0.3s
    }

    public boolean initialize() {
        this.controllerRequestThreadPoolQueue = new LinkedBlockingQueue<>(this.controllerConfig.getControllerRequestThreadPoolQueueCapacity());
        this.controllerRequestExecutor = new ThreadPoolExecutor(
                this.controllerConfig.getControllerThreadPoolNums(),
                this.controllerConfig.getControllerThreadPoolNums(),
                1000 * 60,
                TimeUnit.MILLISECONDS,
                this.controllerRequestThreadPoolQueue,
                new ThreadFactoryImpl("ControllerRequestExecutorThread_")) {
            @Override
            protected <T> RunnableFuture<T> newTaskFor(final Runnable runnable, final T value) {
                return new FutureTaskExt<>(runnable, value);
            }
        };
        this.heartbeatManager = new DefaultBrokerHeartbeatManager(this.controllerConfig);
        if (StringUtils.isEmpty(this.controllerConfig.getControllerDLegerPeers())) {
            throw new IllegalArgumentException("Attribute value controllerDLegerPeers of ControllerConfig is null or empty");
        }
        if (StringUtils.isEmpty(this.controllerConfig.getControllerDLegerSelfId())) {
            throw new IllegalArgumentException("Attribute value controllerDLegerSelfId of ControllerConfig is null or empty");
        }
        this.controller = new DLedgerController(this.controllerConfig, this.heartbeatManager::isBrokerActive,
                this.nettyServerConfig, this.nettyClientConfig, this.brokerHousekeepingService,
                new DefaultElectPolicy(this.heartbeatManager::isBrokerActive, this.heartbeatManager::getBrokerLiveInfo));

        // Register broker inactive listener
        this.heartbeatManager.addBrokerLifecycleListener(this::onBrokerInactive);
        registerProcessor();
        return true;
    }

    /**
     * When the heartbeatManager detects the "Broker is not active",
     * we call this method to elect a master and do something else.
     * @param clusterName The cluster name of this inactive broker
     * @param brokerName The inactive broker name
     * @param brokerAddress The inactive broker address(ip)
     * @param brokerId The inactive broker id
     */
    private void onBrokerInactive(String clusterName, String brokerName, String brokerAddress, long brokerId) {
        if (brokerId == MixAll.MASTER_ID) {
            if (controller.isLeaderState()) {
                final CompletableFuture<RemotingCommand> future = controller.electMaster(new ElectMasterRequestHeader(brokerName));
                try {
                    final RemotingCommand response = future.get(5, TimeUnit.SECONDS);
                    final ElectMasterResponseHeader responseHeader = (ElectMasterResponseHeader) response.readCustomHeader();
                    if (responseHeader != null) {
                        log.info("Broker {}'s master {} shutdown, elect a new master done, result:{}", brokerName, brokerAddress, responseHeader);
                        if (StringUtils.isNotEmpty(responseHeader.getNewMasterAddress())) {
                            heartbeatManager.changeBrokerMetadata(clusterName, responseHeader.getNewMasterAddress(), MixAll.MASTER_ID);
                        }
                        if (controllerConfig.isNotifyBrokerRoleChanged()) {
                            notifyBrokerRoleChanged(responseHeader, clusterName);
                        }
                    }
                } catch (Exception ignored) {
                }
            } else {
                log.info("Broker{}' master shutdown", brokerName);
            }
        }
    }

    /**
     * Notify master and all slaves for a broker that the master role changed.
     */
    public void notifyBrokerRoleChanged(final ElectMasterResponseHeader electMasterResult, final String clusterName) {
        final BrokerMemberGroup memberGroup = electMasterResult.getBrokerMemberGroup();
        if (memberGroup != null) {
            // First, inform the master
            final String master = electMasterResult.getNewMasterAddress();
            if (StringUtils.isNoneEmpty(master) && this.heartbeatManager.isBrokerActive(clusterName, master)) {
                doNotifyBrokerRoleChanged(master, MixAll.MASTER_ID, electMasterResult);
            }
public class DefaultBrokerHeartbeatManager implements BrokerHeartbeatManager {
    private static final Logger log = LoggerFactory.getLogger(LoggerName.CONTROLLER_LOGGER_NAME);
    private static final long DEFAULT_BROKER_CHANNEL_EXPIRED_TIME = 1000 * 10;
    private final ScheduledExecutorService scheduledService = Executors.newSingleThreadScheduledExecutor(new ThreadFactoryImpl("DefaultBrokerHeartbeatManager_scheduledService_"));
    private final ExecutorService executor = Executors.newFixedThreadPool(2, new ThreadFactoryImpl("DefaultBrokerHeartbeatManager_executorService_"));

    private final ControllerConfig controllerConfig;
    private final Map<BrokerAddrInfo/* brokerAddr */, BrokerLiveInfo> brokerLiveTable;
    private final List<BrokerLifecycleListener> brokerLifecycleListeners;

    public DefaultBrokerHeartbeatManager(final ControllerConfig controllerConfig) {
        this.controllerConfig = controllerConfig;
        this.brokerLiveTable = new ConcurrentHashMap<>(256);
        this.brokerLifecycleListeners = new ArrayList<>();
    }

    @Override
    public void start() {
        this.scheduledService.scheduleAtFixedRate(this::scanNotActiveBroker, 2000, this.controllerConfig.getScanNotActiveBrokerInterval(), TimeUnit.MILLISECONDS);
    }

    @Override
    public void shutdown() {
        this.scheduledService.shutdown();
        this.executor.shutdown();
    }

    public void scanNotActiveBroker() {
        try {
            log.info("start scanNotActiveBroker");
            final Iterator<Map.Entry<BrokerAddrInfo, BrokerLiveInfo>> iterator = this.brokerLiveTable.entrySet().iterator();
            while (iterator.hasNext()) {
                final Map.Entry<BrokerAddrInfo, BrokerLiveInfo> next = iterator.next();
                long last = next.getValue().getLastUpdateTimestamp();
                long timeoutMillis = next.getValue().getHeartbeatTimeoutMillis();
                if ((last + timeoutMillis) < System.currentTimeMillis()) {
                    final Channel channel = next.getValue().getChannel();
                    iterator.remove();
                    if (channel != null) {
                        RemotingHelper.closeChannel(channel);
                    }
                    this.executor.submit(() ->
                        notifyBrokerInActive(next.getKey().getClusterName(), next.getValue().getBrokerName(), next.getKey().getBrokerAddr(), next.getValue().getBrokerId()));
                    log.warn("The broker channel {} expired, brokerInfo {}, expired {}ms", next.getValue().getChannel(), next.getKey(), timeoutMillis);
                }
            }
        } catch (Exception e) {
            log.error("scanNotActiveBroker exception", e);
        }
    }

    private void notifyBrokerInActive(String clusterName, String brokerName, String brokerAddr, Long brokerId) {
        for (BrokerLifecycleListener listener : this.brokerLifecycleListeners) {
            listener.onBrokerInactive(clusterName, brokerName, brokerAddr, brokerId);
        }
    }

    @Override
    public void addBrokerLifecycleListener(BrokerLifecycleListener listener) {
        this.brokerLifecycleListeners.add(listener);
    }

    @Override
    public void registerBroker(String clusterName, String brokerName, String brokerAddr,
        long brokerId, Long timeoutMillis, Channel channel, Integer epoch, Long maxOffset, final Integer electionPriority) {
        final BrokerAddrInfo addrInfo = new BrokerAddrInfo(clusterName, brokerAddr);
        final BrokerLiveInfo prevBrokerLiveInfo = this.brokerLiveTable.put(addrInfo,
            new BrokerLiveInfo(brokerName,
                brokerAddr,
                brokerId,
                System.currentTimeMillis(),
                timeoutMillis == null ? DEFAULT_BROKER_CHANNEL_EXPIRED_TIME : timeoutMillis,
                channel,
                epoch == null ? -1 : epoch,
                maxOffset == null ? -1 : maxOffset,
                electionPriority == null ? Integer.MAX_VALUE : electionPriority));
        if (prevBrokerLiveInfo == null) {
            log.info("new broker registered, {}, brokerId:{}", addrInfo, brokerId);
        }
    }

    @Override
    public void changeBrokerMetadata(String clusterName, String brokerAddr, Long brokerId) {
        BrokerAddrInfo addrInfo = new BrokerAddrInfo(clusterName, brokerAddr);
        BrokerLiveInfo prev = this.brokerLiveTable.get(addrInfo);
        if (prev != null) {
            prev.setBrokerId(brokerId);
            log.info("Change broker {}'s brokerId to {}", brokerAddr, brokerId);
        }
    }

    @Override
    public void onBrokerHeartbeat(String clusterName, String brokerAddr, Integer epoch, Long maxOffset,
        Long confirmOffset) {
        BrokerAddrInfo addrInfo = new BrokerAddrInfo(clusterName, brokerAddr);
        BrokerLiveInfo prev = this.brokerLiveTable.get(addrInfo);
        if (null == prev) {
            return;
        }
        int realEpoch = Optional.ofNullable(epoch).orElse(-1);
        long realMaxOffset = Optional.ofNullable(maxOffset).orElse(-1L);
        long realConfirmOffset = Optional.ofNullable(confirmOffset).orElse(-1L);

        prev.setLastUpdateTimestamp(System.currentTimeMillis());
        if (realEpoch > prev.getEpoch() || realEpoch == prev.getEpoch() && realMaxOffset > prev.getMaxOffset()) {
            prev.setEpoch(realEpoch);
            prev.setMaxOffset(realMaxOffset);
            prev.setConfirmOffset(realConfirmOffset);
        }
    }

    @Override
    public void onBrokerChannelClose(Channel channel) {
        BrokerAddrInfo addrInfo = null;
        for (Map.Entry<BrokerAddrInfo, BrokerLiveInfo> entry : this.brokerLiveTable.entrySet()) {
            if (entry.getValue().getChannel() == channel) {
                log.info("Channel {} inactive, broker {}, addr:{}, id:{}", entry.getValue().getChannel(), entry.getValue().getBrokerName(), entry.getKey().getBrokerAddr(), entry.getValue().getBrokerId());
                addrInfo = entry.getKey();
                this.executor.submit(() ->
                    notifyBrokerInActive(entry.getKey().getClusterName(), entry.getValue().getBrokerName(), entry.getKey().getBrokerAddr(), entry.getValue().getBrokerId()));
                break;
            }
        }
        if (addrInfo != null) {
            this.brokerLiveTable.remove(addrInfo);
        }
    }

    @Override
    public BrokerLiveInfo getBrokerLiveInfo(String clusterName, String brokerAddr) {
        return this.brokerLiveTable.get(new BrokerAddrInfo(clusterName, brokerAddr));
    }

    @Override
    public boolean isBrokerActive(String clusterName, String brokerAddr) {
        final BrokerLiveInfo info = this.brokerLiveTable.get(new BrokerAddrInfo(clusterName, brokerAddr));
        if (info != null) {
            long last = info.getLastUpdateTimestamp();
            long timeoutMillis = info.getHeartbeatTimeoutMillis();
            return (last + timeoutMillis) >= System.currentTimeMillis();
        }
        return false;
    }

}

~~~

#### 9. bash

~~~
sed -n 17,200p controller/src/main/java/org/apache/rocketmq/controller/processor/ControllerRequestProcessor.java; sed -n 30,140p controller/src/main/java/org/apache/rocketmq/controller/elect/impl/DefaultElectPolicy.java
~~~

**Result 9**

~~~
exit code 0, 0.3s
package org.apache.rocketmq.controller.processor;

import io.netty.channel.ChannelHandlerContext;
import java.io.UnsupportedEncodingException;
import java.util.List;
import java.util.Properties;
import java.util.concurrent.CompletableFuture;
import java.util.concurrent.TimeUnit;
import org.apache.commons.lang3.StringUtils;
import org.apache.rocketmq.common.MixAll;
import org.apache.rocketmq.common.constant.LoggerName;
import org.apache.rocketmq.controller.BrokerHeartbeatManager;
import org.apache.rocketmq.controller.ControllerManager;
import org.apache.rocketmq.logging.org.slf4j.Logger;
import org.apache.rocketmq.logging.org.slf4j.LoggerFactory;
import org.apache.rocketmq.remoting.common.RemotingHelper;
import org.apache.rocketmq.remoting.netty.NettyRequestProcessor;
import org.apache.rocketmq.remoting.protocol.RemotingCommand;
import org.apache.rocketmq.remoting.protocol.RemotingSerializable;
import org.apache.rocketmq.remoting.protocol.ResponseCode;
import org.apache.rocketmq.remoting.protocol.body.SyncStateSet;
import org.apache.rocketmq.remoting.protocol.header.namesrv.BrokerHeartbeatRequestHeader;
import org.apache.rocketmq.remoting.protocol.header.controller.AlterSyncStateSetRequestHeader;
import org.apache.rocketmq.remoting.protocol.header.controller.CleanControllerBrokerDataRequestHeader;
import org.apache.rocketmq.remoting.protocol.header.controller.ElectMasterRequestHeader;
import org.apache.rocketmq.remoting.protocol.header.controller.ElectMasterResponseHeader;
import org.apache.rocketmq.remoting.protocol.header.controller.GetReplicaInfoRequestHeader;
import org.apache.rocketmq.remoting.protocol.header.controller.RegisterBrokerToControllerRequestHeader;
import org.apache.rocketmq.remoting.protocol.header.controller.RegisterBrokerToControllerResponseHeader;

import static org.apache.rocketmq.remoting.protocol.RequestCode.BROKER_HEARTBEAT;
import static org.apache.rocketmq.remoting.protocol.RequestCode.CLEAN_BROKER_DATA;
import static org.apache.rocketmq.remoting.protocol.RequestCode.CONTROLLER_ALTER_SYNC_STATE_SET;
import static org.apache.rocketmq.remoting.protocol.RequestCode.CONTROLLER_ELECT_MASTER;
import static org.apache.rocketmq.remoting.protocol.RequestCode.CONTROLLER_GET_METADATA_INFO;
import static org.apache.rocketmq.remoting.protocol.RequestCode.CONTROLLER_GET_REPLICA_INFO;
import static org.apache.rocketmq.remoting.protocol.RequestCode.CONTROLLER_GET_SYNC_STATE_DATA;
import static org.apache.rocketmq.remoting.protocol.RequestCode.CONTROLLER_REGISTER_BROKER;
import static org.apache.rocketmq.remoting.protocol.RequestCode.GET_CONTROLLER_CONFIG;
import static org.apache.rocketmq.remoting.protocol.RequestCode.UPDATE_CONTROLLER_CONFIG;

/**
 * Processor for controller request
 */
public class ControllerRequestProcessor implements NettyRequestProcessor {
    private static final Logger log = LoggerFactory.getLogger(LoggerName.CONTROLLER_LOGGER_NAME);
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
                                                             responseHeader.getBrokerId(), controllerRequest.getHeartbeatTimeoutMillis(), ctx.channel(),
                                                             controllerRequest.getEpoch(), controllerRequest.getMaxOffset(), controllerRequest.getElectionPriority());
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
public class DefaultElectPolicy implements ElectPolicy {

    // <clusterName, brokerAddr>, Used to judge whether a broker
    // has preliminary qualification to be selected as master
    private BiPredicate<String, String> validPredicate;

    // <clusterName, brokerAddr, BrokerLiveInfo>, Used to obtain the BrokerLiveInfo information of a broker
    private BiFunction<String, String, BrokerLiveInfo> additionalInfoGetter;

    // Sort in descending order according to<epoch, offset>, and sort in ascending order according to priority
    private final Comparator<BrokerLiveInfo> comparator = (o1, o2) -> {
        if (o1.getEpoch() == o2.getEpoch()) {
            return o1.getMaxOffset() == o2.getMaxOffset() ? o1.getElectionPriority() - o2.getElectionPriority() :
                    (int) (o2.getMaxOffset() - o1.getMaxOffset());
        } else {
            return o2.getEpoch() - o1.getEpoch();
        }
    };

    public DefaultElectPolicy(BiPredicate<String, String> validPredicate, BiFunction<String, String, BrokerLiveInfo> additionalInfoGetter) {
        this.validPredicate = validPredicate;
        this.additionalInfoGetter = additionalInfoGetter;
    }

    public DefaultElectPolicy() {

    }

    /**
     * We will try to select a new master from syncStateBrokers and allReplicaBrokers in turn.
     * The strategies are as follows:
     *    - Filter alive brokers by 'validPredicate'.
     *    - Check whether the old master is still valid.
     *    - If preferBrokerAddr is not empty and valid, select it as master.
     *    - Otherwise, we will sort the array of 'brokerLiveInfo' according to (epoch, offset, electionPriority), and select the best candidate as the new master.
     *
     * @param clusterName       the brokerGroup belongs
     * @param syncStateBrokers  all broker replicas in syncStateSet
     * @param allReplicaBrokers all broker replicas
     * @param oldMaster         old master
     * @param preferBrokerAddr  the broker prefer to be elected
     * @return master elected by our own policy
     */
    @Override
    public String elect(String clusterName, Set<String> syncStateBrokers, Set<String> allReplicaBrokers, String oldMaster, String preferBrokerAddr) {
        String newMaster = null;
        // try to elect in syncStateBrokers
        if (syncStateBrokers != null) {
            newMaster = tryElect(clusterName, syncStateBrokers, oldMaster, preferBrokerAddr);
        }
        if (StringUtils.isNotEmpty(newMaster)) {
            return newMaster;
        }

        // try to elect in all allReplicaBrokers
        if (allReplicaBrokers != null) {
            newMaster = tryElect(clusterName, allReplicaBrokers, oldMaster, preferBrokerAddr);
        }
        return newMaster;
    }


    private String tryElect(String clusterName, Set<String> brokers, String oldMaster, String preferBrokerAddr) {
        if (this.validPredicate != null) {
            brokers = brokers.stream().filter(brokerAddr -> this.validPredicate.test(clusterName, brokerAddr)).collect(Collectors.toSet());
        }
        if (!brokers.isEmpty()) {
            // if old master is still valid, and preferBrokerAddr is blank or is equals to oldMaster
            if (brokers.contains(oldMaster) && (StringUtils.isBlank(preferBrokerAddr) || preferBrokerAddr.equals(oldMaster))) {
                return oldMaster;
            }

            // if preferBrokerAddr is valid, we choose it, otherwise we choose nothing
            if (StringUtils.isNotBlank(preferBrokerAddr)) {
                return brokers.contains(preferBrokerAddr) ? preferBrokerAddr : null;
            }

            if (this.additionalInfoGetter != null) {
                // sort brokerLiveInfos by (epoch,maxOffset)
                TreeSet<BrokerLiveInfo> brokerLiveInfos = new TreeSet<>(this.comparator);
                brokers.forEach(brokerAddr -> brokerLiveInfos.add(this.additionalInfoGetter.apply(clusterName, brokerAddr)));
                if (brokerLiveInfos.size() >= 1) {
                    return brokerLiveInfos.first().getBrokerAddr();
                }
            }
            // elect random
            return brokers.iterator().next();
        }
        return null;
    }


    public BiFunction<String, String, BrokerLiveInfo> getAdditionalInfoGetter() {
        return additionalInfoGetter;
    }

    public void setAdditionalInfoGetter(BiFunction<String, String, BrokerLiveInfo> additionalInfoGetter) {
        this.additionalInfoGetter = additionalInfoGetter;
    }

    public BiPredicate<String, String> getValidPredicate() {
        return validPredicate;
    }

    public void setValidPredicate(BiPredicate<String, String> validPredicate) {
        this.validPredicate = validPredicate;
    }
}

~~~

#### 10. bash

~~~
sed -n 60,420p broker/src/main/java/org/apache/rocketmq/broker/controller/ReplicasManager.java; cat controller/src/main/java/org/apache/rocketmq/controller/impl/manager/SyncStateInfo.java | sed -n 20,140p
~~~

**Result 10**

~~~
exit code 0, 0.3s
    private static final int RETRY_INTERVAL_SECOND = 5;

    private final ScheduledExecutorService scheduledService;
    private final ExecutorService executorService;
    private final BrokerController brokerController;
    private final AutoSwitchHAService haService;
    private final BrokerConfig brokerConfig;
    private final String localAddress;
    private final BrokerOuterAPI brokerOuterAPI;
    private final List<String> controllerAddresses;

    private volatile String controllerLeaderAddress = "";
    private volatile State state = State.INITIAL;

    private ScheduledFuture<?> checkSyncStateSetTaskFuture;
    private ScheduledFuture<?> slaveSyncFuture;

    private Set<String> syncStateSet;
    private int syncStateSetEpoch = 0;
    private String masterAddress = "";
    private int masterEpoch = 0;
    private long lastSyncTimeMs = System.currentTimeMillis();

    public ReplicasManager(final BrokerController brokerController) {
        this.brokerController = brokerController;
        this.brokerOuterAPI = brokerController.getBrokerOuterAPI();
        this.scheduledService = Executors.newScheduledThreadPool(3, new ThreadFactoryImpl("ReplicasManager_ScheduledService_", brokerController.getBrokerIdentity()));
        this.executorService = Executors.newFixedThreadPool(3, new ThreadFactoryImpl("ReplicasManager_ExecutorService_", brokerController.getBrokerIdentity()));
        this.haService = (AutoSwitchHAService) brokerController.getMessageStore().getHaService();
        this.brokerConfig = brokerController.getBrokerConfig();
        final String controllerPaths = this.brokerConfig.getControllerAddr();
        final String[] controllers = controllerPaths.split(";");
        assert controllers.length > 0;
        this.controllerAddresses = new ArrayList<>(Arrays.asList(controllers));
        this.syncStateSet = new HashSet<>();
        this.localAddress = brokerController.getBrokerAddr();
        this.haService.setLocalAddress(this.localAddress);
    }

    public long getConfirmOffset() {
        return this.haService.getConfirmOffset();
    }

    enum State {
        INITIAL,
        FIRST_TIME_SYNC_CONTROLLER_METADATA_DONE,
        RUNNING,
        SHUTDOWN,
    }

    public void start() {
        if (!startBasicService()) {
            LOGGER.error("Failed to start replicasManager");
            this.executorService.submit(() -> {
                int retryTimes = 0;
                do {
                    try {
                        TimeUnit.SECONDS.sleep(RETRY_INTERVAL_SECOND);
                    } catch (InterruptedException ignored) {

                    }
                    retryTimes++;
                    LOGGER.warn("Failed to start replicasManager, retry times:{}, current state:{}, try it again", retryTimes, this.state);
                }
                while (!startBasicService());

                LOGGER.info("Start replicasManager success, retry times:{}", retryTimes);
            });
        }
    }

    private boolean startBasicService() {
        if (this.state == State.INITIAL) {
            if (schedulingSyncControllerMetadata()) {
                LOGGER.info("First time sync controller metadata success");
                this.state = State.FIRST_TIME_SYNC_CONTROLLER_METADATA_DONE;
            } else {
                return false;
            }
        }

        if (this.state == State.FIRST_TIME_SYNC_CONTROLLER_METADATA_DONE) {
            if (registerBrokerToController()) {
                LOGGER.info("First time register broker success");
                this.state = State.RUNNING;
            } else {
                return false;
            }
        }

        schedulingSyncBrokerMetadata();

        // Register syncStateSet changed listener.
        this.haService.registerSyncStateSetChangedListener(this::doReportSyncStateSetChanged);
        return true;
    }

    public void shutdown() {
        this.state = State.SHUTDOWN;
        this.executorService.shutdown();
        this.scheduledService.shutdown();
    }

    public synchronized void changeBrokerRole(final String newMasterAddress, final int newMasterEpoch,
        final int syncStateSetEpoch, final long brokerId) {
        if (StringUtils.isNoneEmpty(newMasterAddress) && newMasterEpoch > this.masterEpoch) {
            if (StringUtils.equals(newMasterAddress, this.localAddress)) {
                changeToMaster(newMasterEpoch, syncStateSetEpoch);
            } else {
                changeToSlave(newMasterAddress, newMasterEpoch, brokerId);
            }
        }
    }

    public void changeToMaster(final int newMasterEpoch, final int syncStateSetEpoch) {
        synchronized (this) {
            if (newMasterEpoch > this.masterEpoch) {
                LOGGER.info("Begin to change to master, brokerName:{}, replicas:{}, new Epoch:{}", this.brokerConfig.getBrokerName(), this.localAddress, newMasterEpoch);

                this.masterEpoch = newMasterEpoch;

                // Change sync state set
                final HashSet<String> newSyncStateSet = new HashSet<>();
                newSyncStateSet.add(this.localAddress);
                changeSyncStateSet(newSyncStateSet, syncStateSetEpoch);

                // Change record
                this.masterAddress = this.localAddress;

                // Handle the slave synchronise
                handleSlaveSynchronize(BrokerRole.SYNC_MASTER);

                // Notify ha service, change to master
                this.haService.changeToMaster(newMasterEpoch);

                this.brokerController.getBrokerConfig().setBrokerId(MixAll.MASTER_ID);
                this.brokerController.getMessageStoreConfig().setBrokerRole(BrokerRole.SYNC_MASTER);
                this.brokerController.changeSpecialServiceStatus(true);

                schedulingCheckSyncStateSet();

                this.executorService.submit(() -> {
                    // Register broker to name-srv
                    try {
                        this.brokerC
...[2494 characters omitted]...
StateSetEpoch) {
                LOGGER.info("Sync state set changed from {} to {}", this.syncStateSet, newSyncStateSet);
                this.syncStateSetEpoch = newSyncStateSetEpoch;
                this.syncStateSet = new HashSet<>(newSyncStateSet);
                this.haService.setSyncStateSet(newSyncStateSet);
            }
        }
    }

    private void handleSlaveSynchronize(final BrokerRole role) {
        if (role == BrokerRole.SLAVE) {
            if (this.slaveSyncFuture != null) {
                this.slaveSyncFuture.cancel(false);
            }
            this.brokerController.getSlaveSynchronize().setMasterAddr(this.masterAddress);
            slaveSyncFuture = this.brokerController.getScheduledExecutorService().scheduleAtFixedRate(() -> {
                try {
                    if (System.currentTimeMillis() - lastSyncTimeMs > 10 * 1000) {
                        brokerController.getSlaveSynchronize().syncAll();
                        lastSyncTimeMs = System.currentTimeMillis();
                    }
                    //timer checkpoint, latency-sensitive, so sync it more frequently
                    brokerController.getSlaveSynchronize().syncTimerCheckPoint();
                } catch (final Throwable e) {
                    LOGGER.error("ScheduledTask SlaveSynchronize syncAll error.", e);
                }
            }, 1000 * 3, 1000 * 3, TimeUnit.MILLISECONDS);

        } else {
            if (this.slaveSyncFuture != null) {
                this.slaveSyncFuture.cancel(false);
            }
            this.brokerController.getSlaveSynchronize().setMasterAddr(null);
        }
    }

    private boolean registerBrokerToController() {
        // Register this broker to controller, get brokerId and masterAddress.
        try {
            final RegisterBrokerToControllerResponseHeader registerResponse = this.brokerOuterAPI.registerBrokerToController(this.controllerLeaderAddress,
                this.brokerConfig.getBrokerClusterName(), this.brokerConfig.getBrokerName(), this.localAddress,
                this.haService.getLastEpoch(), this.brokerController.getMessageStore().getMaxPhyOffset(), this.brokerConfig.getBrokerElectionPriority());
            final String newMasterAddress = registerResponse.getMasterAddress();
            if (StringUtils.isNoneEmpty(newMasterAddress)) {
                if (StringUtils.equals(newMasterAddress, this.localAddress)) {
                    changeToMaster(registerResponse.getMasterEpoch(), registerResponse.getSyncStateSetEpoch());
                } else {
                    changeToSlave(newMasterAddress, registerResponse.getMasterEpoch(), registerResponse.getBrokerId());
                }
                // Set isolated to false, make broker can register to namesrv regularly
                brokerController.setIsolated(false);
            } else {
                LOGGER.warn("No master in controller");
                return false;
            }
            return true;
        } catch (final Exception e) {
            LOGGER.error("Failed to register broker to controller", e);
            return false;
        }
    }

    /**
     * Scheduling sync broker metadata form controller.
     */
    private void schedulingSyncBrokerMetadata() {
        this.scheduledService.scheduleAtFixedRate(() -> {
            try {
                final Pair<GetReplicaInfoResponseHeader, SyncStateSet> result = this.brokerOuterAPI.getReplicaInfo(this.controllerLeaderAddress, this.brokerConfig.getBrokerName(), this.localAddress);
                final GetReplicaInfoResponseHeader info = result.getObject1();
                final SyncStateSet syncStateSet = result.getObject2();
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
                LOGGER.warn("Error happen when get broker {}'s metadata", this.brokerConfig.getBrokerName(), exception);
                if (exception.getResponseCode() == CONTROLLER_BROKER_METADATA_NOT_EXIST) {
                    try {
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
import java.util.Set;

/**
 * Manages the syncStateSet of broker replicas.
 */
public class SyncStateInfo {
    private final String clusterName;
    private final String brokerName;

    private Set<String/*Address*/> syncStateSet;
    private int syncStateSetEpoch;

    private String masterAddress;
    private int masterEpoch;

    public SyncStateInfo(String clusterName, String brokerName, String masterAddress) {
        this.clusterName = clusterName;
        this.brokerName = brokerName;
        this.masterAddress = masterAddress;
        this.masterEpoch = 1;
        this.syncStateSet = new HashSet<>();
        this.syncStateSet.add(masterAddress);
        this.syncStateSetEpoch = 1;
    }

    public void updateMasterInfo(String masterAddress) {
        this.masterAddress = masterAddress;
        this.masterEpoch++;
    }

    public void updateSyncStateSetInfo(Set<String> newSyncStateSet) {
        this.syncStateSet = new HashSet<>(newSyncStateSet);
        this.syncStateSetEpoch++;
    }

    public boolean isMasterExist() {
        return !this.masterAddress.isEmpty();
    }

    public String getClusterName() {
        return clusterName;
    }

    public String getBrokerName() {
        return brokerName;
    }

    public Set<String> getSyncStateSet() {
        return new HashSet<>(syncStateSet);
    }

    public int getSyncStateSetEpoch() {
        return syncStateSetEpoch;
    }

    public String getMasterAddress() {
        return masterAddress;
    }

    public int getMasterEpoch() {
        return masterEpoch;
    }

    public void removeSyncState(final String address) {
        syncStateSet.remove(address);
    }
}

~~~

**Solver note**

~~~
`registerBroker` trusts a stored master address, unlike its sibling `alterSyncStateSet`, which checks an alive predicate. I'm next checking how failed results are committed, who else calls this method, and how heartbeats reach the controllers.


~~~

#### 11. bash

~~~
sed -n 323,482p controller/src/main/java/org/apache/rocketmq/controller/impl/DLedgerController.java; grep -rn "new DLedgerController(\|replicasInfoManager.registerBroker\|\.setBrokerAlivePredicate" --include=*.java .
~~~

**Result 11**

~~~
exit code 0, 0.4s
    /**
     * Event handler, get events from supplier, and append events to DLedger
     */
    class ControllerEventHandler<T> implements EventHandler<T> {
        private final String name;
        private final Supplier<ControllerResult<T>> supplier;
        private final CompletableFuture<RemotingCommand> future;
        private final boolean isWriteEvent;

        ControllerEventHandler(final String name, final Supplier<ControllerResult<T>> supplier,
            final boolean isWriteEvent) {
            this.name = name;
            this.supplier = supplier;
            this.future = new CompletableFuture<>();
            this.isWriteEvent = isWriteEvent;
        }

        @Override
        public void run() throws Throwable {
            final ControllerResult<T> result = this.supplier.get();
            log.info("Event queue run event {}, get the result {}", this.name, result);
            boolean appendSuccess = true;

            if (!this.isWriteEvent || result.getEvents() == null || result.getEvents().isEmpty()) {
                // read event, or write event with empty events in response which also equals to read event
                if (DLedgerController.this.controllerConfig.isProcessReadEvent()) {
                    // Now the DLedger don't have the function of Read-Index or Lease-Read,
                    // So we still need to propose an empty request to DLedger.
                    final AppendEntryRequest request = new AppendEntryRequest();
                    request.setBody(new byte[0]);
                    appendSuccess = appendToDLedgerAndWait(request);
                }
            } else {
                // write event
                final List<EventMessage> events = result.getEvents();
                final List<byte[]> eventBytes = new ArrayList<>(events.size());
                for (final EventMessage event : events) {
                    if (event != null) {
                        final byte[] data = DLedgerController.this.eventSerializer.serialize(event);
                        if (data != null && data.length > 0) {
                            eventBytes.add(data);
                        }
                    }
                }
                // Append events to DLedger
                if (!eventBytes.isEmpty()) {
                    // batch append events
                    final BatchAppendEntryRequest request = new BatchAppendEntryRequest();
                    request.setBatchMsgs(eventBytes);
                    appendSuccess = appendToDLedgerAndWait(request);
                }
            }

            if (appendSuccess) {
                final RemotingCommand response = RemotingCommand.createResponseCommandWithHeader(result.getResponseCode(), (CommandCustomHeader) result.getResponse());
                if (result.getBody() != null) {
                    response.setBody(result.getBody());
                }
                if (result.getRemark() != null) {
                    response.setRemark(result.getRemark());
                }
                this.future.complete(response);
            } else {
                log.error("Failed to append event to DLedger, the response is {}, try cancel the future", result.getResponse());
                this.future.cancel(true);
            }
        }

        @Override
        public CompletableFuture<RemotingCommand> future() {
            return this.future;
        }

        @Override
        public void handleException(final Throwable t) {
            log.error("Error happen when handle event {}", this.name, t);
            this.future.completeExceptionally(t);
        }
    }

    /**
     * Role change handler, trigger the startScheduling() and stopScheduling() when role change.
     */
    class RoleChangeHandler implements DLedgerLeaderElector.RoleChangeHandler {

        private final String selfId;
        private final ExecutorService executorService = Executors.newSingleThreadExecutor(new ThreadFactoryImpl("DLedgerControllerRoleChangeHandler_"));
        private volatile MemberState.Role currentRole = MemberState.Role.FOLLOWER;

        public RoleChangeHandler(final String selfId) {
            this.selfId = selfId;
        }

        @Override
        public void handle(long term, MemberState.Role role) {
            Runnable runnable = () -> {
                switch (role) {
                    case CANDIDATE:
                        this.currentRole = MemberState.Role.CANDIDATE;
                        log.info("Controller {} change role to candidate", this.selfId);
                        DLedgerController.this.stopScheduling();
                        break;
                    case FOLLOWER:
                        this.currentRole = MemberState.Role.FOLLOWER;
                        log.info("Controller {} change role to Follower, leaderId:{}", this.selfId, getMemberState().getLeaderId());
                        DLedgerController.this.stopScheduling();
                        break;
                    case LEADER: {
                        log.info("Controller {} change role to leader, try process a initial proposal", this.selfId);
                        // Because the role becomes to leader, but the memory statemachine of the controller is still in the old point,
                        // some committed logs have not been applied. Therefore, we must first process an empty request to DLedger,
                        // and after the request is committed, the controller can provide services(startScheduling).
                        int tryTimes = 0;
                        while (true) {
                            final AppendEntryRequest request = new AppendEntryRequest();
                            request.setBody(new byte[0]);
                            try {
                                if (appendToDLedgerAndWait(request)) {
                                    this.currentRole = MemberState.Role.LEADER;
                                    DLedgerController.this.startScheduling();
                                    break;
                                }
                            } catch (final Throwable e) {
                                log.error("Error happen when controller leader append initial request to DLedger", e);
                            }
                            if (!DLedgerController.this.getMemberState().isLeader()) {
                                // now is not a leader
                                log.error("Append a initial log failed because current state is not leader");
                                break;
                            }
                            tryTimes++;
                            log.error(String.format("Controller leader append initial log failed, try %d times", tryTimes));
                            if (tryTimes % 3 == 0) {
                                log.warn("Controller leader append initial log failed too many times, please wait a while");
                            }
                        }
                        break;
                    }
                }
            };
            this.executorService.submit(runnable);
        }

        @Override
        public void startup() {
        }

        @Override
        public void shutdown() {
            if (this.currentRole == MemberState.Role.LEADER) {
                DLedgerController.this.stopScheduling();
            }
            this.executorService.shutdown();
        }

        public boolean isLeaderState() {
            return this.currentRole == MemberState.Role.LEADER;
        }
    }
}
./controller/src/main/java/org/apache/rocketmq/controller/impl/DLedgerController.java:169:            () -> this.replicasInfoManager.registerBroker(request), true);
./controller/src/main/java/org/apache/rocketmq/controller/ControllerManager.java:98:        this.controller = new DLedgerController(this.controllerConfig, this.heartbeatManager::isBrokerActive,
./controller/src/test/java/org/apache/rocketmq/controller/impl/controller/impl/DLedgerControllerTest.java:75:        final DLedgerController controller = new DLedgerController(config, (str1, str2) -> true);
./controller/src/test/java/org/apache/rocketmq/controller/impl/controller/impl/DLedgerControllerTest.java:188:        controller.setBrokerAlivePredicate((clusterName, brokerAddress) -> {
./controller/src/test/java/org/apache/rocketmq/controller/impl/controller/impl/manager/ReplicasInfoManagerTest.java:79:        final ControllerResult<RegisterBrokerToControllerResponseHeader> registerResult = this.replicasInfoManager.registerBroker(registerRequest);

~~~

#### 12. bash

~~~
grep -n -i "heartbeat.*controller" -r broker/src/main/java | head -20; grep -n -A32 "registerBrokerToController" broker/src/main/java/org/apache/rocketmq/broker/out/BrokerOuterAPI.java; grep -rln "ControllerManager" --include=*.java . ; git log --oneline -6 -- controller/src/test; git log --oneline -5 -S"brokerAlivePredicate"
~~~

#### 13. bash

~~~
{
 "command": "(mvn -o -q -pl controller -am test -DfailIfNoTests=false -Dtest='ReplicasInfoManagerTest,DLedgerControllerTest,ControllerManagerTest' 2>&1 | tail -40)",
 "timeout_s": 900
}
~~~

**Result 12**

~~~
exit code 0, 1.3s
broker/src/main/java/org/apache/rocketmq/broker/out/BrokerOuterAPI.java:1208:     * Send heartbeat to controller
broker/src/main/java/org/apache/rocketmq/broker/out/BrokerOuterAPI.java:1210:    public void sendHeartbeatToController(final String controllerAddress,
broker/src/main/java/org/apache/rocketmq/broker/out/BrokerOuterAPI.java:1239:                    LOGGER.error("Error happen when send heartbeat to controller {}", controllerAddress, e);
broker/src/main/java/org/apache/rocketmq/broker/BrokerController.java:1730:                    this.brokerOuterAPI.sendHeartbeatToController(
1162:    public RegisterBrokerToControllerResponseHeader registerBrokerToController(
1163-            final String controllerAddress, final String clusterName,
1164-            final String brokerName, final String address, final int epoch, final long maxOffset, final int electionPriority) throws Exception {
1165-
1166-        final RegisterBrokerToControllerRequestHeader requestHeader = new RegisterBrokerToControllerRequestHeader(clusterName, brokerName, address, epoch, maxOffset, electionPriority);
1167-        final RemotingCommand request = RemotingCommand.createRequestCommand(RequestCode.CONTROLLER_REGISTER_BROKER, requestHeader);
1168-        final RemotingCommand response = this.remotingClient.invokeSync(controllerAddress, request, 3000);
1169-        assert response != null;
1170-        switch (response.getCode()) {
1171-            case SUCCESS: {
1172-                return (RegisterBrokerToControllerResponseHeader) response.decodeCommandCustomHeader(RegisterBrokerToControllerResponseHeader.class);
1173-            }
1174-            case CONTROLLER_NOT_LEADER: {
1175-                throw new MQBrokerException(response.getCode(), "Controller leader was changed");
1176-            }
1177-        }
1178-        throw new MQBrokerException(response.getCode(), response.getRemark());
1179-    }
1180-
1181-    /**
1182-     * Get broker replica info
1183-     */
1184-    public Pair<GetReplicaInfoResponseHeader, SyncStateSet> getReplicaInfo(final String controllerAddress,
1185-                                                                           final String brokerName, final String brokerAddress) throws Exception {
1186-        final GetReplicaInfoRequestHeader requestHeader = new GetReplicaInfoRequestHeader(brokerName, brokerAddress);
1187-        final RemotingCommand request = RemotingCommand.createRequestCommand(RequestCode.CONTROLLER_GET_REPLICA_INFO, requestHeader);
1188-        final RemotingCommand response = this.remotingClient.invokeSync(controllerAddress, request, 3000);
1189-        assert response != null;
1190-        switch (response.getCode()) {
1191-            case SUCCESS: {
1192-                final GetReplicaInfoResponseHeader header = (GetReplicaInfoResponseHeader) response.decodeCommandCustomHeader(GetReplicaInfoResponseHeader.class);
1193-                assert response.getBody() != null;
1194-                final SyncStateSet stateSet = RemotingSerializable.decode(response.getBody(), SyncStateSet.class);
./namesrv/src/main/java/org/apache/rocketmq/namesrv/NamesrvStartup.java
./controller/src/main/java/org/apache/rocketmq/controller/ControllerStartup.java
./controller/src/main/java/org/apache/rocketmq/controller/BrokerHousekeepingService.java
./controller/src/main/java/org/apache/rocketmq/controller/processor/ControllerRequestProcessor.java
./controller/src/main/java/org/apache/rocketmq/controller/ControllerManager.java
./controller/src/test/java/org/apache/rocketmq/controller/impl/controller/ControllerManagerTest.java
./test/src/test/java/org/apache/rocketmq/test/autoswitchrole/AutoSwitchRoleIntegrationTest.java
93e82c820 [ISSUE #5569]Support broker priority election for controller mode (#5548)
a68078fef [ISSUE #5484] Replace logging module with the shaded logback (#5540)
d78127165 Move the header of the controller to the upper layer (#5550)
506b563f5 Revert "[ISSUE #5484] Replace Logging Module with Shaded Logback (#5524)" (#5537)
809ff6b3e [ISSUE #5484] Replace Logging Module with Shaded Logback (#5524)
ec5d3236f invert dependency between remoting and common module (#5503)
a961d1b44 [ISSUE #4817] Add a command to clear broker data from controller for CLI (#4823)
c5f80713b [ISSUE #4813] Add elect policy for controller (#4809)
5eaeeabf5 [Summer of code] Let broker register to controller again when master not existed. (#4450)
8515a8d09 [Summer of code] Reuse dledger remotingServer in controller mode. (#4409)
4e9e4e3ef [Summer of code] Stand alone a new controller module (#4333)

~~~

**Result 13**

~~~
exit code 0, 282.1s
	at io.openmessaging.storage.dledger.DLedgerRpcNettyService.push(DLedgerRpcNettyService.java:242)
	at io.openmessaging.storage.dledger.DLedgerEntryPusher$EntryDispatcher.doCompare(DLedgerEntryPusher.java:742)
	at io.openmessaging.storage.dledger.DLedgerEntryPusher$EntryDispatcher.doWork(DLedgerEntryPusher.java:820)
	at io.openmessaging.storage.dledger.ShutdownAbleThread.run(ShutdownAbleThread.java:87)
08:37:19.637 [EntryDispatcher-n2-n0] ERROR io.openmessaging.storage.dledger.DLedgerEntryPusher - [Push-n0]Error in EntryDispatcher-n2-n0 writeIndex=-1 compareIndex=3
io.openmessaging.storage.dledger.exception.DLedgerException: [code=302,name=NETWORK_ERROR,desc=] compareIndex=3
	at io.openmessaging.storage.dledger.utils.PreConditions.check(PreConditions.java:40)
	at io.openmessaging.storage.dledger.DLedgerEntryPusher$EntryDispatcher.doCompare(DLedgerEntryPusher.java:745)
	at io.openmessaging.storage.dledger.DLedgerEntryPusher$EntryDispatcher.doWork(DLedgerEntryPusher.java:820)
	at io.openmessaging.storage.dledger.ShutdownAbleThread.run(ShutdownAbleThread.java:87)
08:37:19.647 [EntryDispatcher-n2-n0] INFO io.openmessaging.storage.dledger.DLedgerEntryPusher - [Push-n0]Change state from COMPARE to COMPARE at -1
08:37:20.156 [EntryDispatcher-n2-n0] ERROR io.openmessaging.storage.dledger.DLedgerRpcNettyService - Send push request failed, info[group=fb580d59-8628-48ac-b15a-ed13b19b689e,term=2,code=200,local=n2,remote=n0,leader=n2]
org.apache.rocketmq.remoting.exception.RemotingConnectException: connect to localhost:30000 failed
	at org.apache.rocketmq.remoting.netty.NettyRemotingClient.invokeAsync(NettyRemotingClient.java:769)
	at io.openmessaging.storage.dledger.DLedgerRpcNettyService.push(DLedgerRpcNettyService.java:242)
	at io.openmessaging.storage.dledger.DLedgerEntryPusher$EntryDispatcher.doCompare(DLedgerEntryPusher.java:742)
	at io.openmessaging.storage.dledger.DLedgerEntryPusher$EntryDispatcher.doWork(DLedgerEntryPusher.java:820)
	at io.openmessaging.storage.dledger.ShutdownAbleThread.run(ShutdownAbleThread.java:87)
08:37:20.157 [EntryDispatcher-n2-n0] ERROR io.openmessaging.storage.dledger.DLedgerEntryPusher - [Push-n0]Error in EntryDispatcher-n2-n0 writeIndex=-1 compareIndex=3
io.openmessaging.storage.dledger.exception.DLedgerException: [code=302,name=NETWORK_ERROR,desc=] compareIndex=3
	at io.openmessaging.storage.dledger.utils.PreConditions.check(PreConditions.java:40)
	at io.openmessaging.storage.dledger.DLedgerEntryPusher$EntryDispatcher.doCompare(DLedgerEntryPusher.java:745)
	at io.openmessaging.storage.dledger.DLedgerEntryPusher$EntryDispatcher.doWork(DLedgerEntryPusher.java:820)
	at io.openmessaging.storage.dledger.ShutdownAbleThread.run(ShutdownAbleThread.java:87)
08:37:20.157 [EntryDispatcher-n2-n0] INFO io.openmessaging.storage.dledger.DLedgerEntryPusher - [Push-n0]Change state from COMPARE to COMPARE at -1
08:37:20.237 [QuorumAckChecker-n2] INFO io.openmessaging.storage.dledger.DLedgerEntryPusher - [n2][LEADER] term=2 ledgerBegin=0 ledgerEnd=4 committed=4 watermarks={2:{"n0":-1,"n1":4,"n2":4}} appliedIndex=4
08:37:20.569 [EntryDispatcher-n2-n1] ERROR io.openmessaging.storage.dledger.DLedgerRpcNettyService - Send push request failed, info[group=fb580d59-8628-48ac-b15a-ed13b19b689e,term=2,code=200,local=n2,remote=n1,leader=n2]
org.apache.rocketmq.remoting.exception.RemotingConnectException: connect to localhost:30001 failed
	at org.apache.rocketmq.remoting.netty.NettyRemotingClient.invokeAsync(NettyRemotingClient.java:769)
	at io.openmessaging.storage.dledger.DLedgerRpcNettyService.push(DLedgerRpcNettyService.java:242)
	at io.openmessaging.storage.dledger.DLedgerEntryPusher$EntryDispatcher.doCommit(DLedgerEntryPusher.java:535)
	at io.openmessaging.storage.dledger.DLedgerEntryPusher$EntryDispatcher.doAppend(DLedgerEntryPusher.java:558)
	at io.openmessaging.storage.dledger.DLedgerEntryPusher$EntryDispatcher.doWork(DLedgerEntryPusher.java:817)
	at io.openmessaging.storage.dledger.ShutdownAbleThread.run(ShutdownAbleThread.java:87)
Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 18.02 sec - in org.apache.rocketmq.controller.impl.controller.ControllerManagerTest

Results :

Tests run: 12, Failures: 0, Errors: 0, Skipped: 0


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

**Assistant**

~~~
The baseline is green (12 tests). I'll start with behavioural tests at the controller level. They compile against the current code, so they should show the bug itself.
~~~

#### 14. edit

~~~
{
 "path": "controller/src/test/java/org/apache/rocketmq/controller/impl/controller/impl/DLedgerControllerTest.java",
 "old": "    @Test\n    public void testChangeControllerLeader() throws Exception {",
 "new": "    private void assertRegister(Controller leader, String brokerAddress, int expectCode, long expectBrokerId,\n        String expectMaster, int expectMasterEpoch) throws Exception {\n        final RemotingCommand resp = leader.registerBroker(\n            new RegisterBrokerToControllerRequestHeader(\"cluster1\", \"broker1\", brokerAddress)).get(10, TimeUnit.SECONDS);\n        final RegisterBrokerToControllerResponseHeader header = (RegisterBrokerToControllerResponseHeader) resp.readCustomHeader();\n        assertEquals(expectMaster, header.getMasterAddress());\n        assertEquals(expectCode, resp.getCode());\n        assertEquals(expectBrokerId, header.getBrokerId());\n        assertEquals(expectMasterEpoch, header.getMasterEpoch());\n    }\n\n    @Test\n    public void testRegisterBrokerWhenMasterNotAlive() throws Exception {\n        final DLedgerController leader = mockMetaData(false);\n        // The master recorded in statemachine is still 127.0.0.1:9000, but it is not alive.\n        setBrokerAlivePredicate(leader, \"127.0.0.1:9000\");\n\n        // A new replicas is not in syncStateSet, so it can neither be elected nor follow the dead master.\n        assertRegister(leader, \"127.0.0.1:9003\", ResponseCode.CONTROLLER_REGISTER_BROKER_FAILED, 4, \"\", 1);\n        // A replicas in syncStateSet will be elected as master.\n        assertRegister(leader, \"127.0.0.1:9001\", ResponseCode.SUCCESS, 0, \"127.0.0.1:9001\", 2);\n        // The new master is alive, just return it.\n        assertRegister(leader, \"127.0.0.1:9003\", ResponseCode.SUCCESS, 4, \"127.0.0.1:9001\", 2);\n    }\n\n    @Test\n    public void testRegisterBrokerWhenMasterNotAliveWithEnableElectUnCleanMaster() throws Exception {\n        final DLedgerController leader = mockMetaData(true);\n        setBrokerAlivePredicate(leader, \"127.0.0.1:9000\");\n        assertRegister(leader, \"127.0.0.1:9003\", ResponseCode.SUCCESS, 0, \"127.0.0.1:9003\", 2);\n    }\n\n    @Test\n    public void testChangeControllerLeader() throws Exception {"
}
~~~

**Result 14**

~~~
Edited controller/src/test/java/org/apache/rocketmq/controller/impl/controller/impl/DLedgerControllerTest.java (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 15. bash

~~~
{
 "command": "mvn -o -q -pl controller -am test -DfailIfNoTests=false -Dtest='DLedgerControllerTest#testRegisterBroker*' > /tmp/t1.log 2>&1; grep -nE \"Tests run|FAIL|expected|COMPILATION|ERROR\\] .*java|DLedgerControllerTest\\.java\" /tmp/t1.log | head -30",
 "timeout_s": 900
}
~~~

**Result 15**

~~~
exit code 0, 91.8s
201:Tests run: 2, Failures: 1, Errors: 0, Skipped: 1, Time elapsed: 22.102 sec <<< FAILURE! - in org.apache.rocketmq.controller.impl.controller.impl.DLedgerControllerTest
202:testRegisterBrokerWhenMasterNotAliveWithEnableElectUnCleanMaster(org.apache.rocketmq.controller.impl.controller.impl.DLedgerControllerTest)  Time elapsed: 21.755 sec  <<< FAILURE!
203:org.junit.ComparisonFailure: expected:<127.0.0.1:900[3]> but was:<127.0.0.1:900[0]>
204:	at org.apache.rocketmq.controller.impl.controller.impl.DLedgerControllerTest.assertRegister(DLedgerControllerTest.java:293)
205:	at org.apache.rocketmq.controller.impl.controller.impl.DLedgerControllerTest.testRegisterBrokerWhenMasterNotAliveWithEnableElectUnCleanMaster(DLedgerControllerTest.java:317)
211:  DLedgerControllerTest.testRegisterBrokerWhenMasterNotAliveWithEnableElectUnCleanMaster:317->assertRegister:293 expected:<127.0.0.1:900[3]> but was:<127.0.0.1:900[0]>
213:Tests run: 2, Failures: 1, Errors: 0, Skipped: 1

~~~

**Solver note**

~~~
The failing test is due to the dead `:9000` being returned as master, and the other test was skipped after the first failure. I'm now moving to the state-machine tests and the fix, keeping the one-argument `registerBroker` so the existing tests run unchanged.


~~~

#### 16. edit

~~~
{
 "path": "controller/src/test/java/org/apache/rocketmq/controller/impl/controller/impl/manager/ReplicasInfoManagerTest.java",
 "old": "    @Test\n    public void testElectMasterOldMasterStillAlive() {",
 "new": "    private void assertRegister(String brokerAddress, BiPredicate<String, String> alivePredicate, int expectCode,\n        long expectBrokerId, String expectMaster, int expectMasterEpoch, int expectSyncStateSetEpoch) {\n        final ControllerResult<RegisterBrokerToControllerResponseHeader> result = this.replicasInfoManager.registerBroker(\n            new RegisterBrokerToControllerRequestHeader(\"cluster1\", \"broker1\", brokerAddress), alivePredicate);\n        apply(result.getEvents());\n        final RegisterBrokerToControllerResponseHeader response = result.getResponse();\n        assertEquals(expectCode, result.getResponseCode());\n        assertEquals(expectMaster, response.getMasterAddress());\n        assertEquals(expectBrokerId, response.getBrokerId());\n        assertEquals(expectMasterEpoch, response.getMasterEpoch());\n        assertEquals(expectSyncStateSetEpoch, response.getSyncStateSetEpoch());\n    }\n\n    @Test\n    public void testRegisterFirstBroker() {\n        // No broker metadata, no matter what the predicate says, the first replicas is elected as master.\n        assertRegister(\"127.0.0.1:9000\", (cluster, addr) -> false, ResponseCode.SUCCESS, 0, \"127.0.0.1:9000\", 1, 1);\n    }\n\n    @Test\n    public void testRegisterWithMasterAlive() {\n        mockMetaData();\n        final BiPredicate<String, String> onlyMasterAlive = (cluster, addr) -> \"cluster1\".equals(cluster) && \"127.0.0.1:9000\".equals(addr);\n        assertRegister(\"127.0.0.1:9001\", onlyMasterAlive, ResponseCode.SUCCESS, 2, \"127.0.0.1:9000\", 1, 2);\n        assertRegister(\"127.0.0.1:9003\", onlyMasterAlive, ResponseCode.SUCCESS, 4, \"127.0.0.1:9000\", 1, 2);\n    }\n\n    @Test\n    public void testRegisterWithMasterNotAlive() {\n        mockMetaData();\n        // Not in syncStateSet, can't be elected.\n        assertRegister(\"127.0.0.1:9003\", (cluster, addr) -> false, ResponseCode.CONTROLLER_REGISTER_BROKER_FAILED, 4, \"\", 1, 2);\n        // In syncStateSet, elected as the new master.\n        assertRegister(\"127.0.0.1:9001\", (cluster, addr) -> false, ResponseCode.SUCCESS, 0, \"127.0.0.1:9001\", 2, 3);\n\n        final ControllerResult<GetReplicaInfoResponseHeader> info = this.replicasInfoManager.getReplicaInfo(new GetReplicaInfoRequestHeader(\"broker1\"));\n        assertEquals(\"127.0.0.1:9001\", info.getResponse().getMasterAddress());\n        assertEquals(2, info.getResponse().getMasterEpoch());\n        final SyncStateSet syncStateSet = RemotingSerializable.decode(info.getBody(), SyncStateSet.class);\n        assertEquals(Collections.singleton(\"127.0.0.1:9001\"), syncStateSet.getSyncStateSet());\n    }\n\n    @Test\n    public void testRegisterOldMasterRestart() {\n        mockMetaData();\n        assertRegister(\"127.0.0.1:9000\", (cluster, addr) -> false, ResponseCode.SUCCESS, 0, \"127.0.0.1:9000\", 2, 3);\n    }\n\n    @Test\n    public void testRegisterWithHeartbeatManager() {\n        mockMetaData();\n        // The master 127.0.0.1:9000 is expired in heartbeatManager.\n        mockHeartbeatDataHigherEpoch();\n        assertRegister(\"127.0.0.1:9002\", this.heartbeatManager::isBrokerActive, ResponseCode.SUCCESS, 0, \"127.0.0.1:9002\", 2, 3);\n    }\n\n    @Test\n    public void testElectMasterOldMasterStillAlive() {"
}
~~~

**Result 16**

~~~
Edited controller/src/test/java/org/apache/rocketmq/controller/impl/controller/impl/manager/ReplicasInfoManagerTest.java (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 17. edit

~~~
{
 "path": "controller/src/test/java/org/apache/rocketmq/controller/impl/controller/impl/manager/ReplicasInfoManagerTest.java",
 "old": "import java.util.HashSet;\nimport java.util.List;\nimport java.util.Set;\n",
 "new": "import java.util.Collections;\nimport java.util.HashSet;\nimport java.util.List;\nimport java.util.Set;\nimport java.util.function.BiPredicate;\n"
}
~~~

**Result 17**

~~~
Edited controller/src/test/java/org/apache/rocketmq/controller/impl/controller/impl/manager/ReplicasInfoManagerTest.java (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 18. edit

~~~
{
 "path": "controller/src/main/java/org/apache/rocketmq/controller/impl/manager/ReplicasInfoManager.java",
 "old": "    public ControllerResult<RegisterBrokerToControllerResponseHeader> registerBroker(\n        final RegisterBrokerToControllerRequestHeader request) {\n        final String brokerName",
 "new": "    /**\n     * Register a broker without liveness information: the master recorded in the statemachine is regarded as alive.\n     */\n    public ControllerResult<RegisterBrokerToControllerResponseHeader> registerBroker(\n        final RegisterBrokerToControllerRequestHeader request) {\n        return registerBroker(request, (clusterName, brokerAddress) -> true);\n    }\n\n    public ControllerResult<RegisterBrokerToControllerResponseHeader> registerBroker(\n        final RegisterBrokerToControllerRequestHeader request,\n        final BiPredicate<String, String> brokerAlivePredicate) {\n        final String brokerName"
}
~~~

**Result 18**

~~~
Edited controller/src/main/java/org/apache/rocketmq/controller/impl/manager/ReplicasInfoManager.java (1 replacement(s)).
~~~

#### 19. edit

~~~
{
 "path": "controller/src/main/java/org/apache/rocketmq/controller/impl/manager/ReplicasInfoManager.java",
 "old": "            if (syncStateInfo.isMasterExist()) {\n                // If the master is alive, just return master info.\n                final String masterAddress = syncStateInfo.getMasterAddress();\n                response.setMasterAddress(masterAddress);\n                return result;\n            } else {\n                // If the master is not alive, we should elect a new master:",
 "new": "            final String masterAddress = syncStateInfo.getMasterAddress();\n            if (syncStateInfo.isMasterExist() && brokerAlivePredicate.test(brokerInfo.getClusterName(), masterAddress)) {\n                // If the master is alive, just return master info.\n                response.setMasterAddress(masterAddress);\n                return result;\n            } else {\n                // If the master does not exist or is not alive, we should elect a new master:"
}
~~~

**Result 19**

~~~
Edited controller/src/main/java/org/apache/rocketmq/controller/impl/manager/ReplicasInfoManager.java (1 replacement(s)).
~~~

#### 20. edit

~~~
{
 "path": "controller/src/main/java/org/apache/rocketmq/controller/impl/DLedgerController.java",
 "old": "registerBroker(request), true);",
 "new": "registerBroker(request, this.brokerAlivePredicate), true);"
}
~~~

**Result 20**

~~~
Edited controller/src/main/java/org/apache/rocketmq/controller/impl/DLedgerController.java (1 replacement(s)).
~~~

#### 21. bash

~~~
{
 "command": "mvn -o -q -pl controller -am test -DfailIfNoTests=false -Dtest='ReplicasInfoManagerTest,DLedgerControllerTest,ControllerManagerTest,DefaultBrokerHeartbeatManagerTest' > /tmp/t2.log 2>&1; echo rc $?; grep -nE \"Tests run|FAIL|expected:|COMPILATION|ERROR\\] .*java|WARN.*checkstyle\" /tmp/t2.log | head -30; git status --short; git diff -- controller/src/main; sed -n 1715,1750p broker/src/main/java/org/apache/rocketmq/broker/BrokerController.java",
 "timeout_s": 1200
}
~~~

**Result 21**

~~~
exit code 0, 202.2s
rc 0
1614:Tests run: 6, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 106.915 sec - in org.apache.rocketmq.controller.impl.controller.impl.DLedgerControllerTest
1616:Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 2.614 sec - in org.apache.rocketmq.controller.impl.controller.impl.DefaultBrokerHeartbeatManagerTest
1618:Tests run: 12, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.072 sec - in org.apache.rocketmq.controller.impl.controller.impl.manager.ReplicasInfoManagerTest
1853:Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 17.514 sec - in org.apache.rocketmq.controller.impl.controller.ControllerManagerTest
1857:Tests run: 20, Failures: 0, Errors: 0, Skipped: 0
 M controller/src/main/java/org/apache/rocketmq/controller/impl/DLedgerController.java
 M controller/src/main/java/org/apache/rocketmq/controller/impl/manager/ReplicasInfoManager.java
 M controller/src/test/java/org/apache/rocketmq/controller/impl/controller/impl/DLedgerControllerTest.java
 M controller/src/test/java/org/apache/rocketmq/controller/impl/controller/impl/manager/ReplicasInfoManagerTest.java
 M pom.xml
diff --git a/controller/src/main/java/org/apache/rocketmq/controller/impl/DLedgerController.java b/controller/src/main/java/org/apache/rocketmq/controller/impl/DLedgerController.java
index 71e8e465c..fab4f6005 100644
--- a/controller/src/main/java/org/apache/rocketmq/controller/impl/DLedgerController.java
+++ b/controller/src/main/java/org/apache/rocketmq/controller/impl/DLedgerController.java
@@ -166,7 +166,7 @@ public class DLedgerController implements Controller {
     @Override
     public CompletableFuture<RemotingCommand> registerBroker(RegisterBrokerToControllerRequestHeader request) {
         return this.scheduler.appendEvent("registerBroker",
-            () -> this.replicasInfoManager.registerBroker(request), true);
+            () -> this.replicasInfoManager.registerBroker(request, this.brokerAlivePredicate), true);
     }

     @Override
diff --git a/controller/src/main/java/org/apache/rocketmq/controller/impl/manager/ReplicasInfoManager.java b/controller/src/main/java/org/apache/rocketmq/controller/impl/manager/ReplicasInfoManager.java
index 02ea9a6b6..61e8db3fb 100644
--- a/controller/src/main/java/org/apache/rocketmq/controller/impl/manager/ReplicasInfoManager.java
+++ b/controller/src/main/java/org/apache/rocketmq/controller/impl/manager/ReplicasInfoManager.java
@@ -215,8 +215,17 @@ public class ReplicasInfoManager {
         return null;
     }

+    /**
+     * Register a broker without liveness information: the master recorded in the statemachine is regarded as alive.
+     */
     public ControllerResult<RegisterBrokerToControllerResponseHeader> registerBroker(
         final RegisterBrokerToControllerRequestHeader request) {
+        return registerBroker(request, (clusterName, brokerAddress) -> true);
+    }
+
+    public ControllerResult<RegisterBrokerToControllerResponseHeader> registerBroker(
+        final RegisterBrokerToControllerRequestHeader request,
+        final BiPredicate<String, String> brokerAlivePredicate) {
         final String brokerName = request.getBrokerName();
         final String brokerAddress = request.getBrokerAddress();
         final ControllerResult<RegisterBrokerToControllerResponseHeader> result = new ControllerResult<>(new RegisterBrokerToControllerResponseHeader());
@@ -240,13 +249,13 @@ public class ReplicasInfoManager {
             response.setMasterEpoch(syncStateInfo.getMasterEpoch());
             response.setSyncStateSetEpoch(syncStateInfo.getSyncStateSetEpoch());

-            if (syncStateInfo.isMasterExist()) {
+            final String masterAddress = syncStateInfo.getMasterAddress();
+            if (syncStateInfo.isMasterExist() && brokerAlivePredicate.test(brokerInfo.getClusterName(), masterAddress)) {
                 // If the master is alive, just return master info.
-                final String masterAddress = syncStateInfo.getMasterAddress();
                 response.setMasterAddress(masterAddress);
                 return result;
             } else {
-                // If the master is not alive, we should elect a new master:
+                // If the master does not exist or is not alive, we should elect a new master:
                 // Case1: This replicas was in sync state set list
                 // Case2: The option {EnableElectUncleanMaster} is true
                 canBeElectedAsMaster = syncStateInfo.getSyncStateSet().contains(brokerAddress) || this.controllerConfig.isEnableElectUncleanMaster();
            oneway,
            this.brokerConfig.getRegisterBrokerTimeoutMills(),
            this.brokerConfig.isEnableSlaveActingMaster(),
            this.brokerConfig.isCompressedRegister(),
            this.brokerConfig.isEnableSlaveActingMaster() ? this.brokerConfig.getBrokerNotActiveTimeoutMillis() : null,
            this.getBrokerIdentity());

        handleRegisterBrokerResult(registerBrokerResultList, checkOrderConfig);
    }

    protected void sendHeartbeat() {
        if (this.brokerConfig.isEnableControllerMode()) {
            final List<String> controllerAddresses = this.replicasManager.getControllerAddresses();
            for (String controllerAddress : controllerAddresses) {
                if (StringUtils.isNotEmpty(controllerAddress)) {
                    this.brokerOuterAPI.sendHeartbeatToController(
                        controllerAddress,
                        this.brokerConfig.getBrokerClusterName(),
                        this.getBrokerAddr(),
                        this.brokerConfig.getBrokerName(),
                        this.brokerConfig.getBrokerId(),
                        this.brokerConfig.getSendHeartbeatTimeoutMillis(),
                        this.brokerConfig.isInBrokerContainer(), this.replicasManager.getLastEpoch(),
                        this.messageStore.getMaxPhyOffset(),
                        this.replicasManager.getConfirmOffset()
                    );
                }
            }
        }

        if (this.brokerConfig.isEnableSlaveActingMaster()) {
            if (this.brokerConfig.isCompatibleWithOldNameSrv()) {
                this.brokerOuterAPI.sendHeartbeatViaDataVersion(
                    this.brokerConfig.getBrokerClusterName(),
                    this.getBrokerAddr(),
                    this.brokerConfig.getBrokerName(),

~~~

**Assistant**

~~~
All 20 pass. `AutoSwitchRoleIntegrationTest` runs real brokers against a real controller, so I'll run that too.
~~~

#### 22. bash

~~~
{
 "command": "timeout 1500 mvn -o -q -pl test -am test -DfailIfNoTests=false -DskipAfterFailureCount=0 -Dtest='AutoSwitchRoleIntegrationTest' > /tmp/t3.log 2>&1; echo rc $?; grep -nE \"Tests run|FAILURE|expected:|COMPILATION|ERROR\\] \" /tmp/t3.log | head -20; tail -5 /tmp/t3.log | cut -c1-300",
 "timeout_s": 1600
}
~~~

**Result 22**

~~~
exit code 0, 715.8s
rc 0
1001:Tests run: 4, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 199.241 sec - in org.apache.rocketmq.test.autoswitchrole.AutoSwitchRoleIntegrationTest
1005:Tests run: 4, Failures: 0, Errors: 0, Skipped: 0

Results :

Tests run: 4, Failures: 0, Errors: 0, Skipped: 0


~~~

**Assistant**

~~~
A broker that registers with the controller no longer gets a dead master back. All 20 tests I ran in the `controller` module pass, and so do the 4 in `AutoSwitchRoleIntegrationTest`, which uses real brokers and a controller.

**Cause:** `registerBroker` only checked that a master address was recorded. After a controller restart that address is restored from the log even if the broker is gone.

**Fix:**
- **`ReplicasInfoManager`**: `registerBroker` now also takes the "is this broker alive" check that `alterSyncStateSet` already uses. The recorded master is returned only if it is alive.
- **`DLedgerController`**: it now passes its alive check in.
- **Old one-argument `registerBroker`**: I kept it because existing tests call it. It still assumes the master is alive, and production code no longer uses it.

**When the recorded master is dead**, the existing election rules apply:
- A broker in the sync state set, including the old master restarting, becomes master with a higher epoch.
- Any other broker becomes master only if `enableElectUncleanMaster` is on. Otherwise registration fails with `CONTROLLER_REGISTER_BROKER_FAILED` and an empty master address, and the broker keeps retrying. With that option off, this is what the new broker in the issue would now see.

I added tests for these cases, for a live master and for the first broker to register. Before the fix, the unclean-election test failed by returning the dead `:9000`.

**Two related problems I left alone:**
- **Live master treated as dead:** a restarted or newly elected controller ignores heartbeats from brokers that haven't registered with it. A master that is still running can therefore look dead, and another eligible broker that registers then can take over from it. `alterSyncStateSet` already has the same blind spot. Fixing it means having heartbeats register unknown brokers, which is worth a follow-up.
- **`cleanBrokerData` without broker addresses:** it still treats any recorded master as alive, so it can refuse to clean up a broker group whose master is dead.
~~~

Session completed.
