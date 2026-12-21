# SWE-rocketmq-7532 Trajectory

---

**Exported:** 2026-12-08T06:01:54.531Z

---

## SWE Benchmark Metadata

- **instanceId:** apache__rocketmq-7532
- **repo:** apache/rocketmq
- **baseCommit:** 46962c262c37554ff09afe9e02c7baf66a5ecc73
- **taskIndex:** 14
- **status:** completed

---

## Execution Metrics
| Metric | Value |
|---|---:|
| Prompt tokens | 0 |
| Completion tokens | 0 |
| Total tokens | 2600112 |
| Credits consumed | 0.647766 |
| Total execution time | 13m 43s |

---

## Complete Raw Conversation

# Chat Session Export

**Exported:** 2026-12-08T06:01:54.518Z

## 👤 **User**

The current working directory is already provisioned by the benchmark host at exactly the task base commit, with one reachable commit and no Git remotes. Work only in this isolated local source tree.

Do not add Git remotes, clone, fetch, or pull. Do not access GitHub, GitHub APIs, upstream pull requests, commits, patches, or issue solutions. Do not use curl/wget or web-search tools. The benchmark runtime blocks outbound tools and commands.

Do not read or update agent memory or consult Git commit history. Use git status and git diff only for the current working tree.

Fix the issue using only the problem statement and the isolated local source tree. Generate apache__rocketmq-7532.patch from the git diff,verify that git diff apache__rocketmq-7532.patch contains only implementation or production files and no test files or test artifacts and then place it at this exact path: /Users/mandixit5/Documents/running-swe-polybench/swe-results/apache__rocketmq-7532.patch.

Repository: apache/rocketmq
Base Commit: 46962c262c37554ff09afe9e02c7baf66a5ecc73
Problem: [Bug] The PopCk is incorrect after forwarding messages to another broker
### Before Creating the Bug Report

- [X] I found a bug, not just asking a question, which should be created in [GitHub Discussions](https://github.com/apache/rocketmq/discussions).

- [X] I have searched the [GitHub Issues](https://github.com/apache/rocketmq/issues) and [GitHub Discussions](https://github.com/apache/rocketmq/discussions)  of this repository and believe that this is not a duplicate.

- [X] I have confirmed that this bug belongs to the current repository, not other repositories of RocketMQ.

### Runtime platform environment

CentOS

### RocketMQ version

develop

### JDK Version

JDK 11

### Describe the Bug

The PopCk is incorrect when consuming messages from one broker, forwarding them to another broker as is, and then consuming them from the new broker.

### Steps to Reproduce

1. Start two broker.
2. Send messages to brokerA.
3. Pop messages from brokerA.
4. Forward these messages as is to broker B.
5. Pop messages from brokerB.
6. It will be noticed that the PopCk of the messages consumed from broker B is incorrect.

### What Did You Expect to See?

The correct PopCk should be used.

### What Did You See Instead?

PopCk is incorrect.

### Additional Context

_No response_

---

## 🤖 **Slingshot**

*08/12/2026, 11:18:13*

## Agent Execution Steps

1. **Tool call: register_tools**
Input:
```json
{
  "tool_names": [
    "get_workspace_files_list",
    "grep",
    "read_file",
    "edit_file",
    "write_file",
    "run_terminal_command"
  ],
  "toolPurpose": "- I want to inspect the isolated task checkout, identify the PopCk forwarding bug, implement the production-code fix, run focused verification, and generate the required patch artifact."
}
```
Output:
```
Tools [get_workspace_files_list, grep, read_file, edit_file, write_file, run_terminal_command] are now registered and immediately available for usage.
```

2. **Tool call: get_workspace_files_list**
Input:
```json
{
  "folderPaths": [
    "/"
  ],
  "maxTokens": 12000,
  "toolPurpose": "- I want to list the repository structure at the explicitly specified isolated task checkout `/` to locate RocketMQ modules relevant to PopCk handling."
}
```
Output:
```
The workspace folder structure was very large so it has been truncated to reduce the context length. If you need further information about any missing files/folders use the get_filenames_using_content_search tool to perform a semantic search that searches workspace based on a search query.
Here is the complete workspace folder structure for your reference:
- running-swe-polybench
  - .agent
  - apache__dubbo-3093
    - .codecov.yml
    - .github
      - ISSUE_TEMPLATE
        - dubbo-issue-report-template.md
    - .travis.yml
    - CHANGES.md
    - CODE_OF_CONDUCT.md
    - CONTRIBUTING.md
    - DISCLAIMER
    - LICENSE
    - NOTICE
    - PULL_REQUEST_TEMPLATE.md
    - README.md
    - codestyle
      - checkstyle-suppressions.xml
      - checkstyle.xml
      - dubbo_codestyle_for_idea.xml
      - manage_profiles.png
    - dubbo-all
      - pom.xml
    - dubbo-bom
      - pom.xml
    - dubbo-cluster
      - pom.xml
      - src
        - main
          - java
            - org
              - apache
                - dubbo
                  - rpc
                    - cluster
          - resources
            - META-INF
              - dubbo
                - internal
                  - org.apache.dubbo.rpc.cluster.Cluster
                  - org.apache.dubbo.rpc.cluster.ConfiguratorFactory
                  - org.apache.dubbo.rpc.cluster.LoadBalance
                  - org.apache.dubbo.rpc.cluster.Merger
                  - org.apache.dubbo.rpc.cluster.RouterFactory
        - test
          - java
            - org
              - apache
                - dubbo
                  - rpc
                    - cluster
          - resources
            - AppAnyServices.yml
            - AppMultiServices.yml
            - AppNoService.yml
            - ConditionRule.yml
            - ConsumerSpecificProviders.yml
            - ServiceGroupVersion.yml
            - ServiceMultiApps.yml
            - ServiceNoApp.yml
            - ServiceNoRule.yml
            - TagRule.yml
            - log4j.xml
            - org
              - apache
                - dubbo
                  - rpc
                    - cluster
    - dubbo-common
      - pom.xml
      - src
        - main
          - java
            - com
              - alibaba
                - dubbo
                  - common
                    - extension
            - org
              - apache
                - dubbo
                  - common
                    - Constants.java
                    - Extension.java
                    - Node.java
                    - Parameters.java
                    - Resetable.java
                    - URL.java
                    - Version.java
                    - beanutil
                    - bytecode
                    - compiler
                    - concurrent
                    - config
                    - extension
                    - io
                    - json
                    - logger
                    - status
                    - store
                    - threadlocal
                    - threadpool
                    - timer
                    - utils
          - resources
            - META-INF
              - dubbo
                - internal
                  - org.apache.dubbo.common.compiler.Compiler
                  - org.apache.dubbo.common.extension.ExtensionFactory
                  - org.apache.dubbo.common.logger.LoggerAdapter
                  - org.apache.dubbo.common.status.StatusChecker
                  - org.apache.dubbo.common.store.DataStore
                  - org.apache.dubbo.common.threadpool.ThreadPool
        - test
          - java
            - org
              - apache
                - dubbo
                  - common
                    - URLTest.java
                    - beanutil
                    - bytecode
                    - compiler
                    - concurrent
                    - config
                    - extension
                    - io
                    - json
                    - logger
                    - model
                    - status
                    - store
                    - threadlocal
                    - threadpool
                    - timer
                    - utils
                    - version
          - resources
            - META-INF
              - dubbo
                - internal
                  - org.apache.dubbo.common.extension.activate.ActivateExt1
                  - org.apache.dubbo.common.extension.adaptive.HasAdaptiveExt
                  - org.apache.dubbo.common.extension.compatible.CompatibleExt
                  - org.apache.dubbo.common.extension.ext1.SimpleExt
                  - org.apache.dubbo.common.extension.ext2.Ext2
                  - org.apache.dubbo.common.extension.ext3.UseProtocolKeyExt
                  - org.apache.dubbo.common.extension.ext4.NoUrlParamExt
                  - org.apache.dubbo.common.extension.ext5.NoAdaptiveMethodExt
                  - org.apache.dubbo.common.extension.ext6_inject.Ext6
                  - org.apache.dubbo.common.extension.ext6_wrap.WrappedExt
                  - org.apache.dubbo.common.extension.ext7.InitErrorExt
                  - org.apache.dubbo.common.extension.ext8_add.AddExt1
                  - org.apache.dubbo.common.extension.ext9_empty.Ext9Empty
                  - org.apache.dubbo.common.extension.injection.InjectExt
                  - org.apache.dubbo.common.extension.support.Filter0
                  - org.apache.dubbo.common.logger.LoggerAdapter
                  - org.apache.dubbo.common.status.StatusChecker
              - services
                - org.apache.dubbo.common.extension.activate.ActivateExt1
            - StreamUtilsTest.txt
            - dubbo.properties
            - json.flex
            - log4j.xml
            - md5.testfile.txt
            - org
              - apache
                - dubbo
                  - common
                    - serialize
            - properties.load
    - dubbo-compatible
      - README.md
      - pom.xml
      - src
        - main
          - java
            - com
              - alibaba
                - dubbo
                  - cache
                    - Cache.java
                    - CacheFactory.java
                    - support
                  - common
                    - Constants.java
                    - URL.java
                    - compiler
                    - extension
                    - logger
                    - serialize
                    - status
                    - store
                    - threadpool
                  - config
                    - ApplicationConfig.java
                    - ArgumentConfig.java
                    - ConsumerConfig.java
                    - MethodConfig.java
                    - ModuleConfig.java
                    - MonitorConfig.java
                    - ProtocolConfig.java
                    - ProviderConfig.java
                    - ReferenceConfig.java
                    - RegistryConfig.java
                    - ServiceConfig.java
                    - annotation
                    - spring
                  - container
                    - Container.java
                  - monitor
                    - Monitor.java
                    - MonitorFactory.java
                  - qos
                    - command
                  - registry
                    - NotifyListener.java
                    - Registry.java
                    - RegistryFactory.java
                  - remoting
                    - Channel.java
                    - ChannelHandler.java
                    - Codec.java
                    - Codec2.java
                    - Dispatcher.java
                    - RemotingException.java
                    - Transporter.java
                    - exchange
                    - http
                    - p2p
                    - telnet
                    - zookeeper
                  - rpc
                    - Exporter.java
                    - Filter.java
                    - Invocation.java
                    - Invoker.java
                    - InvokerListener.java
                    - Protocol.java
                    - ProxyFactory.java
                    - Result.java
                    - RpcContext.java
                    - RpcException.java
                    - cluster
                    - protocol
                  - validation
                    - Validation.java
                    - Validator.java
            - org
              - apache
                - dubbo
                  - config
                    - spring
        - test
          - java
            - org
              - apache
                - dubbo
                  - cache
                    - CacheTest.java
                    - MyCache.java
                    - MyCacheFactory.java
                  - common
                    - extension
                  - config
                    - ApplicationConfigTest.java
                    - ArgumentConfigTest.java
                    - ConfigTest.java
                    - ConsumerConfigTest.java
                    - MethodConfigTest.java
                    - ModuleConfigTest.java
                    - ProtocolConfigTest.java
                    - ProviderConfigTest.java
                    - ReferenceConfigTest.java
                    - RegistryConfigTest.java
                  - echo
                    - EchoServiceTest.java
                  - filter
                    - FilterTest.java
                    - MyFilter.java
                    - MyInvoker.java
                  - generic
                    - GenericServiceTest.java
                  - rpc
                    - cluster
                  - serialization
                    - MyObjectInput.java
                    - MyObjectOutput.java
                    - MySerialization.java
                    - SerializationTest.java
                  - service
                    - ComplexObject.java
                    - CustomArgument.java
                    - DemoService.java
                    - DemoServiceImpl.java
                    - MockInvocation.java
                    - Person.java
                    - Type.java
          - resources
            - META-INF
              - services
                - com.alibaba.dubbo.common.extension.ExtensionFactory
    - dubbo-config
      - dubbo-config-api
        - pom.xml
        - src
          - main
            - java
              - org
                - apache
                  - dubbo
                    - config
          - test
            - java
              - org
                - apache
                  - dubbo
                    - config
            - resources
              - META-INF
                - services
                  - org.apache.dubbo.common.status.StatusChecker
                  - org.apache.dubbo.common.threadpool.ThreadPool
                  - org.apache.dubbo.registry.RegistryFactory
                  - org.apache.dubbo.remoting.Codec
                  - org.apache.dubbo.remoting.Dispatcher
                  - org.apache.dubbo.remoting.Transporter
                  - org.apache.dubbo.remoting.exchange.Exchanger
                  - org.apache.dubbo.remoting.telnet.TelnetHandler
                  - org.apache.dubbo.rpc.ExporterListener
                  - org.apache.dubbo.rpc.Filter
                  - org.apache.dubbo.rpc.InvokerListener
                  - org.apache.dubbo.rpc.Protocol
                  - org.apache.dubbo.rpc.ProxyFactory
                  - org.apache.dubbo.rpc.cluster.Cluster
                  - org.apache.dubbo.rpc.cluster.LoadBalance
              - dubbo.properties
              - log4j.xml
      - dubbo-config-spring
        - pom.xml
        - src
          - main
            - java
              - org
                - apache
                  - dubbo
                    - config
            - resources
              - META-INF
                - compat
                  - dubbo.xsd
                - dubbo
                  - internal
                    - org.apache.dubbo.common.extension.ExtensionFactory
                    - org.apache.dubbo.common.status.StatusChecker
                - dubbo.xsd
                - spring.handlers
                - spring.schemas
          - test
            - java
              - org
                - apache
                  - dubbo
                    - config
            - resources
              - META-INF
                - config.properties
                - default.properties
                - dubbb-consumer.properties
                - dubbb-provider.properties
                - dubbo
                  - internal
                    - org.apache.dubbo.registry.RegistryFactory
                    - org.apache.dubbo.rpc.Filter
                - dubbo-consumer.properties
                - dubbo-provider.properties
                - dubbo.yml
                - spring
                  - dubbo-annotation-consumer.xml
                  - dubbo-annotation-provider.xml
                  - dubbo-consumer.xml
                  - dubbo-provider.xml
              - applicationContext.xml
              - dubbo.properties
              - log4j.xml
              - org
                - apache
                  - dubbo
                    - config
              - webapps
                - test
                  - WEB-INF
                    - web.xml
                - test2
                  - WEB-INF
                    - web.xml
                - test3
                  - WEB-INF
                    - web.xml
      - pom.xml
    - dubbo-configcenter
      - dubbo-configcenter-api
        - pom.xml
        - src
          - main
            - java
              - org
                - apache
                  - dubbo
                    - configcenter
            - resources
              - META-INF
                - dubbo
                  - internal
                    - org.apache.dubbo.configcenter.DynamicConfigurationFactory
          - test
            - java
              - org
                - apache
                  - dubbo
                    - configcenter
            - resources
              - META-INF
                - dubbo
                  - internal
                    - org.apache.dubbo.configcenter.DynamicConfigurationFactory
      - dubbo-configcenter-apollo
        - pom.xml
        - src
          - main
            - java
              - org
                - apache
                  - dubbo
                    - configcenter
            - resources
              - META-INF
                - dubbo
                  - internal
                    - org.apache.dubbo.configcenter.DynamicConfigurationFactory
      - dubbo-configcenter-zookeeper
        - pom.xml
        - src
          - main
            - java
              - org
                - apache
                  - dubbo
                    - configcenter
            - resources
              - META-INF
                - dubbo
                  - internal
                    - org.apache.dubbo.configcenter.DynamicConfigurationFactory
          - test
            - java
              - org
                - apache
                  - dubbo
                    - configcenter
      - pom.xml
    - dubbo-container
      - dubbo-container-api
        - pom.xml
        - src
          - main
            - java
              - org
                - apache
                  - dubbo
                    - container
            - resources
              - META-INF
                - assembly
                  - bin
                    - dump.sh
                    - restart.sh
                    - server.sh
                    - start.bat
                    - start.sh
                    - stop.sh
      - dubbo-container-log4j
        - pom.xml
        - src
          - main
            - java
              - org
                - apache
                  - dubbo
                    - container
            - resources
              - META-INF
                - dubbo
                  - internal
                    - org.apache.dubbo.container.Container
          - test
            - java
              - org
                - apache
                  - dubbo
                    - container
      - dubbo-container-logback
        - pom.xml
        - src
          - main
            - java
              - org
                - apache
                  - dubbo
                    - container
            - resources
              - META-INF
                - dubbo
                  - internal
                    - org.apache.dubbo.container.Container
          - test
            - java
              - org
                - apache
                  - dubbo
                    - container
      - dubbo-container-spring
        - pom.xml
        - src
          - main
            - java
              - org
                - apache
                  - dubbo
                    - container
            - resources
              - META-INF
                - dubbo
                  - internal
                    - org.apache.dubbo.container.Container
          - test
            - java
              - org
                - apache
                  - dubbo
                    - container
            - resources
              - META-INF
                - spring
                  - test.xml
              - log4j.xml
      - pom.xml
    - dubbo-demo
      - README.md
      - dubbo-demo-annotation
        - dubbo-demo-annotation-consumer
          - pom.xml
          - src
            - main
              - java
                - org
                  - apache
                    - dubbo
              - resources
                - log4j.properties
                - spring
                  - dubbo-consumer.properties
        - dubbo-demo-annotation-provider
          - pom.xml
          - src
            - main
              - java
                - org
                  - apache
                    - dubbo
              - resources
                - log4j.properties
                - spring
                  - dubbo-provider.properties
        - pom.xml
      - dubbo-demo-api
        - dubbo-demo-api-consumer
          - pom.xml
          - src
            - main
              - java
                - org
                  - apache
                    - dubbo
              - resources
                - log4j.properties
        - dubbo-demo-api-provider
          - pom.xml
          - src
            - main
              - java
                - org
                  - apache
                    - dubbo
              - resources
                - log4j.properties
        - pom.xml
      - dubbo-demo-interface
        - pom.xml
        - src
          - main
            - java
              - org
                - apache
                  - dubbo
                    - demo
      - dubbo-demo-xml
        - dubbo-demo-xml-consumer
          - pom.xml
          - src
            - main
              - java
                - org
                  - apache
                    - dubbo
              - resources
                - dubbo.properties
                - log4j.properties
                - spring
                  - dubbo-consumer.xml
        - dubbo-demo-xml-provider
          - pom.xml
          - src
            - main
              - java
                - org
                  - apache
                    - dubbo
              - resources
                - dubbo.properties
                - log4j.properties
                - spring
                  - dubbo-provider.xml
        - pom.xml
      - pom.xml
    - dubbo-dependencies-bom
      - pom.xml
    - dubbo-distribution
      - pom.xml
      - src
        - assembly
          - bin-release.xml
          - source-release.xml
    - dubbo-filter
      - dubbo-filter-cache
        - pom.xml
        - src
          - main
            - java
              - org
                - apache
                  - dubbo
                    - cache
            - resources
              - META-INF
                - dubbo
                  - internal
                    - org.apache.dubbo.cache.CacheFactory
                    - org.apache.dubbo.rpc.Filter
          - test
            - java
              - org
                - apache
                  - dubbo
                    - cache
      - dubbo-filter-validation
        - pom.xml
        - src
          - main
            - java
              - org
                - apache
                  - dubbo
                    - validation
            - resources
              - META-INF
                - dubbo
                  - internal
                    - org.apache.dubbo.rpc.Filter
                    - org.apache.dubbo.validation.Validation
          - test
            - java
              - org
                - apache
                  - dubbo
                    - validation
      - pom.xml
    - dubbo-metadata-report
      - dubbo-metadata-definition
        - pom.xml
        - src
          - main
            - java
              - org
                - apache
                  - dubbo
                    - metadata
          - test
            - java
              - org
                - apache
                  - dubbo
                    - metadata
      - dubbo-metadata-report-api
        - pom.xml
        - src
          - main
            - java
              - org
                - apache
                  - dubbo
                    - metadata
          - test
            - java
              - org
                - apache
                  - dubbo
                    - metadata
            - resources
              - META-INF
                - dubbo
                  - internal
                    - org.apache.dubbo.metadata.store.MetadataReportFactory
      - dubbo-metadata-report-redis
        - pom.xml
        - src
          - main
            - java
              - org
                - apache
                  - dubbo
                    - metadata
            - resources
              - META-INF
                - dubbo
                  - internal
                    - org.apache.dubbo.metadata.store.MetadataReportFactory
          - test
            - java
              - org
                - apache
                  - dubbo
                    - metadata
      - dubbo-metadata-report-zookeeper
        - pom.xml
        - src
          - main
            - java
              - org
                - apache
                  - dubbo
                    - metadata
            - resources
              - META-INF
                - dubbo
                  - internal
                    - org.apache.dubbo.metadata.store.MetadataReportFactory
          - test
            - java
              - org
                - apache
                  - dubbo
                    - metadata
      - pom.xml
    - dubbo-metrics
      - dubbo-metrics-api
        - pom.xml
        - src
          - main
            - java
              - org
                - apache
                  - dubbo
                    - metrics
          - test
            - java
              - org
                - apache
                  - dubbo
                    - metrics
      - pom.xml
    - dubbo-monitor
      - dubbo-monitor-api
        - pom.xml
        - src
          - main
            - java
              - org
                - apache
                  - dubbo
                    - monitor
            - resources
              - META-INF
                - dubbo
                  - internal
                    - org.apache.dubbo.rpc.Filter
          - test
            - java
              - org
                - apache
                  - dubbo
                    - monitor
      - dubbo-monitor-default
        - pom.xml
        - src
          - main
            - java
              - org
                - apache
                  - dubbo
                    - monitor
            - resources
              - META-INF
                - dubbo
                  - internal
                    - org.apache.dubbo.monitor.MonitorFactory
          - test
            - java
              - org
                - apache
                  - dubbo
                    - monitor
      - pom.xml
    - dubbo-plugin
      - dubbo-qos
        - pom.xml
        - src
          - main
            - java
              - org
                - apache
                  - dubbo
                    - qos
            - resources
              - META-INF
                - dubbo
                  - internal
                    - org.apache.dubbo.qos.command.BaseCommand
                    - org.apache.dubbo.rpc.Protocol
          - test
            - java
              - org
                - apache
                  - dubbo
                    - qos
            - resources
              - META-INF
                - services
                  - org.apache.dubbo.qos.command.BaseCommand
                  - org.apache.dubbo.registry.RegistryFactory
      - pom.xml
    - dubbo-registry
      - dubbo-registry-api
        - pom.xml
        - src
          - main
            - java
              - org
                - apache
                  - dubbo
                    - registry
            - resources
              - META-INF
                - dubbo
                  - internal
                    - org.apache.dubbo.common.status.StatusChecker
                    - org.apache.dubbo.rpc.Protocol
          - test
            - java
              - org
                - apache
                  - dubbo
                    - registry
            - resources
              - log4j.xml
      - dubbo-registry-default
        - pom.xml
        - src
          - main
            - java
              - org
                - apache
                  - dubbo
                    - registry
            - resources
              - META-INF
                - dubbo
                  - internal
                    - org.apache.dubbo.registry.RegistryFactory
          - test
            - java
              - org
                - apache
                  - dubbo
                    - registry
            - resources
              - log4j.xml
      - dubbo-registry-multicast
        - pom.xml
        - src
          - main
            - java
              - org
                - apache
                  - dubbo
                    - registry
            - resources
              - META-INF
                - dubbo
                  - internal
                    - org.apache.dubbo.registry.RegistryFactory
          - test
            - java
              - org
                - apache
                  - dubbo
                    - registry
      - dubbo-registry-redis
        - pom.xml
        - src
          - main
            - java
              - org
                - apache
                  - dubbo
                    - registry
            - resources
              - META-INF
                - dubbo
                  - internal
                    - org.apache.dubbo.registry.RegistryFactory
          - test
            - java
              - org
                - apache
                  - dubbo
                    - registry
      - dubbo-registry-zookeeper
        - pom.xml
        - src
          - main
            - java
              - org
                - apache
                  - dubbo
                    - registry
            - resources
              - META-INF
                - dubbo
                  - internal
                    - org.apache.dubbo.registry.RegistryFactory
          - test
            - java
              - org
                - apache
                  - dubbo
                    - registry
      - pom.xml
    - dubbo-remoting
      - dubbo-remoting-api
        - pom.xml
        - src
          - main
            - java
              - org
                - apache
                  - dubbo
                    - remoting
            - resources
              - META-INF
                - dubbo
                  - internal
                    - org.apache.dubbo.remoting.Codec2
                    - org.apache.dubbo.remoting.Dispatcher
                    - org.apache.dubbo.remoting.exchange.Exchanger
                    - org.apache.dubbo.remoting.telnet.TelnetHandler
          - test
            - java
              - org
                - apache
                  - dubbo
                    - remoting
            - resources
              - log4j.xml
      - dubbo-remoting-grizzly
        - pom.xml
        - src
          - main
            - java
              - org
                - apache
                  - dubbo
                    - remoting
            - resources
              - META-INF
                - dubbo
                  - internal
                    - org.apache.dubbo.remoting.Transporter
            - test
              - org
                - apache
                  - dubbo
                    - remoting
      - dubbo-remoting-http
        - pom.xml
        - src
          - main
            - java
              - org
                - apache
                  - dubbo
                    - remoting
            - resources
              - META-INF
                - dubbo
                  - internal
                    - org.apache.dubbo.remoting.http.HttpBinder
          - test
            - java
              - org
                - apache
                  - dubbo
                    - remoting
      - dubbo-remoting-mina
        - pom.xml
        - src
          - main
            - java
              - org
                - apache
                  - dubbo
                    - remoting
            - resources
              - META-INF
                - dubbo
                  - internal
                    - org.apache.dubbo.remoting.Transporter
          - test
            - java
              - org
                - apache
                  - remoting
                    - transport
      - dubbo-remoting-netty
        - pom.xml
        - src
          - main
            - java
              - org
                - apache
                  - dubbo
                    - remoting
            - resources
              - META-INF
                - dubbo
                  - internal
                    - org.apache.dubbo.remoting.Transporter
          - test
            - java
              - org
                - apache
                  - dubbo
                    - remoting
            - resources
              - log4j.xml
      - dubbo-remoting-netty4
        - pom.xml
        - src
          - main
            - java
              - org
                - apache
                  - dubbo
                    - remoting
            - resources
              - META-INF
                - dubbo
                  - internal
                    - org.apache.dubbo.remoting.Transporter
          - test
            - java
              - org
                - apache
                  - dubbo
                    - remoting
      - dubbo-remoting-p2p
        - pom.xml
        - src
          - main
            - java
              - org
                - apache
                  - dubbo
                    - remoting
            - resources
              - META-INF
                - dubbo
                  - internal
                    - org.apache.dubbo.remoting.p2p.Networker
          - test
            - java
              - org
                - apache
                  - dubbo
                    - remoting
      - dubbo-remoting-zookeeper
        - pom.xml
        - src
          - main
            - java
              - org
                - apache
                  - dubbo
                    - remoting
            - resources
              - META-INF
                - dubbo
                  - internal
                    - org.apache.dubbo.remoting.zookeeper.ZookeeperTransporter
          - test
            - java
              - org
                - apache
                  - dubbo
                    - remoting
      - pom.xml
    - dubbo-rpc
      - dubbo-rpc-api
        - pom.xml
        - src
          - main
            - java
              - com
                - alibaba
                  - dubbo
                    - rpc
              - org
                - apache
                  - dubbo
                    - rpc
            - resources
              - META-INF
                - dubbo
                  - internal
                    - org.apache.dubbo.rpc.Filter
                    - org.apache.dubbo.rpc.InvokerListener
                    - org.apache.dubbo.rpc.Protocol
                    - org.apache.dubbo.rpc.ProxyFactory
          - test
            - java
              - org
                - apache
                  - dubbo
                    - rpc
            - resources
              - log4j.xml
      - dubbo-rpc-dubbo
        - pom.xml
        - src
          - main
            - java
              - org
                - apache
                  - dubbo
                    - rpc
            - resources
              - META-INF
                - dubbo
                  - internal
                    - org.apache.dubbo.common.status.StatusChecker
                    - org.apache.dubbo.remoting.Codec2
                    - org.apache.dubbo.remoting.telnet.TelnetHandler
                    - org.apache.dubbo.rpc.Filter
                    - org.apache.dubbo.rpc.Protocol
          - test
            - java
              - org
                - apache
                  - dubbo
                    - rpc
            - resources
              - log4j.xml
      - dubbo-rpc-hessian
        - pom.xml
        - src
          - main
            - java
              - org
                - apache
                  - dubbo
                    - rpc
            - resources
              - META-INF
                - dubbo
                  - internal
                    - org.apache.dubbo.rpc.Protocol
          - test
            - java
              - org
                - apache
                  - dubbo
                    - rpc
      - dubbo-rpc-http
        - pom.xml
        - src
          - main
            - java
              - com
                - alibaba
                  - dubbo
                    - rpc
              - org
                - apache
                  - dubbo
                    - rpc
            - resources
              - META-INF
                - dubbo
                  - internal
                    - org.apache.dubbo.rpc.Protocol
          - test
            - java
              - org
                - apache
                  - dubbo
                    - rpc
      - dubbo-rpc-injvm
        - pom.xml
        - src
          - main
            - java
              - org
                - apache
                  - dubbo
                    - rpc
            - resources
              - META-INF
                - dubbo
                  - internal
                    - org.apache.dubbo.rpc.Protocol
          - test
            - java
              - org
                - apache
                  - dubbo
                    - rpc
      - dubbo-rpc-memcached
        - pom.xml
        - src
          - main
            - java
              - org
                - apache
                  - dubbo
                    - rpc
            - resources
              - META-INF
                - dubbo
                  - internal
                    - org.apache.dubbo.rpc.Protocol
          - test
            - java
              - org
                - apache
                  - dubbo
                    - rpc
      - dubbo-rpc-redis
        - pom.xml
        - src
          - main
            - java
              - org
                - apache
                  - dubbo
                    - rpc
            - resources
              - META-INF
                - dubbo
                  - internal
                    - org.apache.dubbo.rpc.Protocol
          - test
            - java
              - org
                - apache
                  - dubbo
                    - rpc
            - resources
              - META-INF
                - dubbo
                  - internal
                    - org.apache.dubbo.common.serialize.Serialization
      - dubbo-rpc-rest
        - pom.xml
        - src
          - main
            - java
              - org
                - apache
                  - dubbo
                    - rpc
            - resources
              - META-INF
                - dubbo
                  - internal
                    - org.apache.dubbo.rpc.Protocol
          - test
            - java
              - org
                - apache
                  - dubbo
                    - rpc
      - dubbo-rpc-rmi
        - pom.xml
        - src
          - main
            - java
              - com
                - alibaba
                  - dubbo
                    - rpc
              - org
                - apache
                  - dubbo
                    - rpc
            - resources
              - META-INF
                - dubbo
                  - internal
                    - org.apache.dubbo.rpc.Protocol
          - test
            - java
              - org
                - apache
                  - dubbo
                    - rpc
      - dubbo-rpc-thrift
        - pom.xml
        - src
          - main
            - java
              - org
                - apache
                  - dubbo
                    - rpc
            - resources
              - META-INF
                - dubbo
                  - internal
                    - org.apache.dubbo.remoting.Codec2
                    - org.apache.dubbo.rpc.Protocol
                    - org.apache.dubbo.rpc.protocol.thrift.ClassNameGenerator
          - test
            - java
              - $__ClassNameTestDubboStub.java
              - ClassNameTest.java
              - ClassNameTestDubbo.java
              - ClassNameTestThrift.java
              - org
                - apache
                  - dubbo
                    - rpc
            - resources
              - dubbo-demo-consumer.xml
              - dubbo-demo-provider.xml
            - thrift
              - ClassNameTestDubbo.thrift
              - ClassNameTestThrift.thrift
              - Demo.thrift
      - dubbo-rpc-webservice
        - pom.xml
        - src
          - main
            - java
              - org
                - apache
                  - dubbo
                    - rpc
            - resources
              - META-INF
                - dubbo
                  - internal
                    - org.apache.dubbo.rpc.Protocol
          - test
            - java
              - org
                - apache
                  - dubbo
                    - rpc
      - pom.xml
    - dubbo-serialization
      - dubbo-serialization-api
        - pom.xml
        - src
          - main
            - java
              - org
                - apache
                  - dubbo
                    - common
      - dubbo-serialization-fastjson
        - pom.xml
        - src
          - main
            - java
              - org
                - apache
                  - dubbo
                    - common
            - resources
              - META-INF
                - dubbo
                  - internal
                    - org.apache.dubbo.common.serialize.Serialization
      - dubbo-serialization-fst
        - pom.xml
        - src
          - main
            - java
              - org
                - apache
                  - dubbo
                    - common
            - resources
              - META-INF
                - dubbo
                  - internal
                    - org.apache.dubbo.common.serialize.Serialization
      - dubbo-serialization-hessian2
        - pom.xml
        - src
          - main
            - java
              - org
                - apache
                  - dubbo
                    - common
            - resources
              - META-INF
                - dubbo
                  - internal
                    - org.apache.dubbo.common.serialize.Serialization
      - dubbo-serialization-jdk
        - pom.xml
        - src
          - main
            - java
              - org
                - apache
                  - dubbo
                    - common
            - resources
              - META-INF
                - dubbo
                  - internal
                    - org.apache.dubbo.common.serialize.Serialization
      - dubbo-serialization-kryo
        - pom.xml
        - src
          - main
            - java
              - org
                - apache
                  - dubbo
                    - common
            - resources
              - META-INF
                - dubbo
                  - internal
                    - org.apache.dubbo.common.serialize.Serialization
      - dubbo-serialization-protostuff
        - pom.xml
        - src
          - main
            - java
              - org
                - apache
                  - dubbo
                    - common
            - resources
              - META-INF
                - dubbo
                  - internal
                    - org.apache.dubbo.common.serialize.Serialization
      - dubbo-serialization-test
        - pom.xml
        - src
          - test
            - java
              - org
                - apache
                  - dubbo
                    - common
            - resources
              - log4j.xml
              - org.apache.dubbo.common.serialize.dubbo
                - SimpleDO.fc
      - pom.xml
    - dubbo-test
      - dubbo-test-compatibility
        - dubbo-test-spring3
          - pom.xml
          - src
            - main
              - java
                - org
                  - apache
                    - dubbo
              - resources
                - META-INF
                  - spring
                    - dubbo-consumer.xml
                    - dubbo-provider.xml
        - pom.xml
      - dubbo-test-integration
        - pom.xml
      - pom.xml
    - mvnw
    - mvnw.cmd
    - pom.xml
  - apache__rocketmq-7532
    - .asf.yaml
    - .bazelrc
    - .bazelversion
    - .github
      - ISSUE_TEMPLATE
        - bug_report.yml
        - config.yml
        - doc.yml
        - enhancement_request.yml
        - feature_request.yml
      - PULL_REQUEST_TEMPLATE.md
      - asf-deploy-settings.xml
      - workflows
        - bazel.yml
        - codeql_analysis.yml
        - coverage.yml
        - license-checker.yaml
        - maven.yaml
        - misspell_check.yml
        - pr-ci.yml
        - pr-e2e-test.yml
        - push-ci.yml
        - snapshot-automation.yml
        - stale.yml
    - .licenserc.yaml
    - BUILD.bazel
    - BUILDING
    - CONTRIBUTING.md
    - LICENSE
    - NOTICE
    - README.md
    - WORKSPACE
    - acl
      - BUILD.bazel
      - pom.xml
      - src
        - main
          - java
            - org
              - apache
                - rocketmq
                  - acl
                    - AccessResource.java
                    - AccessValidator.java
                    - PermissionChecker.java
                    - common
                    - plain
        - test
          - java
            - org
              - apache
                - rocketmq
                  - acl
                    - RemotingClientAccessTest.java
                    - common
                    - plain
          - resources
            - access_acl_conf
              - acl
                - plain_acl.yml
            - both_acl_file_folder_conf
              - conf
                - acl
                  - plain_acl.yml
                - plain_acl.yml
            - conf
              - acl
                - plain_acl.yml
              - plain_acl.yml
              - plain_acl_bak.yml
              - plain_acl_correct.yml
              - plain_acl_delete.yml
              - plain_acl_global_white_addrs.yml
              - plain_acl_incomplete.yml
              - plain_acl_update_create.yml
              - plain_acl_with_no_accouts.yml
              - watch
                - plain_acl_watch.yml
            - empty_acl_folder_conf
              - conf
                - plain_acl.yml
            - only_acl_folder_conf
              - conf
                - acl
                  - plain_acl.yml
            - rmq.logback-test.xml
            - update_global_white_addr
              - conf
                - acl
                  - empty.yml
                  - plain_acl.yml
                - plain_acl.yml
    - bazel
      - BUILD.bazel
      - GenTestRules.bzl
    - broker
      - BUILD.bazel
      - pom.xml
      - src
        - main
          - java
            - org
              - apache
                - rocketmq
                  - broker
                    - BrokerController.java
                    - BrokerPathConfigHelper.java
                    - BrokerPreOnlineService.java
                    - BrokerStartup.java
                    - ShutdownHook.java
                    - client
                    - coldctr
                    - controller
                    - dledger
                    - failover
                    - filter
                    - latency
                    - loadbalance
                    - longpolling
                    - metrics
                    - mqtrace
                    - offset
                    - out
                    - pagecache
                    - plugin
                    - processor
                    - schedule
                    - slave
                    - subscription
                    - topic
                    - transaction
                    - util
          - resources
            - rmq.broker.logback.xml
            - transaction.sql
        - test
          - java
            - org
              - apache
                - rocketmq
                  - broker
                    - BrokerControllerTest.java
                    - BrokerOuterAPITest.java
                    - BrokerPathConfigHelperTest.java
                    - BrokerStartupTest.java
                    - client
                    - controller
                    - failover
                    - filter
                    - latency
                    - longpolling
                    - metrics
                    - offset
                    - pagecache
                    - processor
                    - schedule
                    - subscription
                    - topic
                    - transaction
                    - util
          - resources
            - META-INF
              - service
                - org.apache.rocketmq.acl.AccessValidator
                - org.apache.rocketmq.broker.transaction.AbstractTransactionalMessageCheckListener
                - org.apache.rocketmq.broker.transaction.TransactionalMessageService
            - rmq.logback-test.xml
    - client
      - BUILD.bazel
      - pom.xml
      - src
        - main
          - java
            - org
              - apache
                - rocketmq
                  - client
                    - AccessChannel.java
                    - ClientConfig.java
                    - MQAdmin.java
                    - MQHelper.java
                    - MqClientAdmin.java
                    - QueryResult.java
                    - Validators.java
                    - admin
                    - common
                    - consumer
                    - exception
                    - hook
                    - impl
                    - latency
                    - producer
                    - stat
                    - trace
                    - utils
          - resources
            - rmq.client.logback.xml
        - test
          - java
            - org
              - apache
                - rocketmq
                  - client
                    - ValidatorsTest.java
                    - common
                    - consumer
                    - impl
                    - latency
                    - producer
                    - trace
                    - utils
          -
```

3. **Tool call: grep**
Input:
```json
{
  "pattern": "PopCk|POP_CK|PROPERTY_POP_CK",
  "searchPath": "/running-swe-polybench/apache__rocketmq-7532",
  "outputMode": "grouped",
  "glob": [
    "**/src/main/**"
  ],
  "headLimit": 300,
  "toolPurpose": "- I need to find all production-code locations in the isolated RocketMQ checkout that create, preserve, or parse PopCk message properties."
}
```
Output:
```
{"success":true,"mode":"content","numFiles":12,"numLines":42,"pagination":{"offset":0,"limit":300,"returned":42,"total":42,"hasMore":false},"matchesByFile":{"common/src/main/java/org/apache/rocketmq/common/message/MessageConst.java":[{"file":"common/src/main/java/org/apache/rocketmq/common/message/MessageConst.java","line":60,"content":"public static final String PROPERTY_POP_CK = \"POP_CK\";","matches":["PROPERTY_POP_CK","POP_CK"]},{"file":"common/src/main/java/org/apache/rocketmq/common/message/MessageConst.java","line":61,"content":"public static final String PROPERTY_POP_CK_OFFSET = \"POP_CK_OFFSET\";","matches":["PROPERTY_POP_CK","POP_CK"]},{"file":"common/src/main/java/org/apache/rocketmq/common/message/MessageConst.java","line":131,"content":"STRING_HASH_SET.add(PROPERTY_POP_CK);","matches":["PROPERTY_POP_CK"]},{"file":"common/src/main/java/org/apache/rocketmq/common/message/MessageConst.java","line":132,"content":"STRING_HASH_SET.add(PROPERTY_POP_CK_OFFSET);","matches":["PROPERTY_POP_CK"]}],"proxy/src/main/java/org/apache/rocketmq/proxy/service/message/LocalMessageService.java":[{"file":"proxy/src/main/java/org/apache/rocketmq/proxy/service/message/LocalMessageService.java","line":255,"content":"// Value of POP_CK is used to determine whether it is a pop retry,","matches":["POP_CK"]},{"file":"proxy/src/main/java/org/apache/rocketmq/proxy/service/message/LocalMessageService.java","line":258,"content":"messageExt.getProperty(MessageConst.PROPERTY_POP_CK), messageExt.getQueueId());","matches":["PROPERTY_POP_CK"]},{"file":"proxy/src/main/java/org/apache/rocketmq/proxy/service/message/LocalMessageService.java","line":274,"content":"messageExt.getProperties().put(MessageConst.PROPERTY_POP_CK, map.get(key) + MessageConst.KEY_SEPARATOR + messageExt.getQueueOffset());","matches":["PROPERTY_POP_CK"]},{"file":"proxy/src/main/java/org/apache/rocketmq/proxy/service/message/LocalMessageService.java","line":276,"content":"if (messageExt.getProperty(MessageConst.PROPERTY_POP_CK) == null) {","matches":["PROPERTY_POP_CK"]},{"file":"proxy/src/main/java/org/apache/rocketmq/proxy/service/message/LocalMessageService.java","line":284,"content":"messageExt.getProperties().put(MessageConst.PROPERTY_POP_CK,","matches":["PROPERTY_POP_CK"]}],"common/src/main/java/org/apache/rocketmq/common/BrokerConfig.java":[{"file":"common/src/main/java/org/apache/rocketmq/common/BrokerConfig.java","line":431,"content":"public int getPopCkStayBufferTime() {","matches":["PopCk"]},{"file":"common/src/main/java/org/apache/rocketmq/common/BrokerConfig.java","line":435,"content":"public void setPopCkStayBufferTime(int popCkStayBufferTime) {","matches":["PopCk"]},{"file":"common/src/main/java/org/apache/rocketmq/common/BrokerConfig.java","line":439,"content":"public int getPopCkStayBufferTimeOut() {","matches":["PopCk"]},{"file":"common/src/main/java/org/apache/rocketmq/common/BrokerConfig.java","line":443,"content":"public void setPopCkStayBufferTimeOut(int popCkStayBufferTimeOut) {","matches":["PopCk"]},{"file":"common/src/main/java/org/apache/rocketmq/common/BrokerConfig.java","line":487,"content":"public int getPopCkMaxBufferSize() {","matches":["PopCk"]},{"file":"common/src/main/java/org/apache/rocketmq/common/BrokerConfig.java","line":491,"content":"public void setPopCkMaxBufferSize(int popCkMaxBufferSize) {","matches":["PopCk"]},{"file":"common/src/main/java/org/apache/rocketmq/common/BrokerConfig.java","line":495,"content":"public int getPopCkOffsetMaxQueueSize() {","matches":["PopCk"]},{"file":"common/src/main/java/org/apache/rocketmq/common/BrokerConfig.java","line":499,"content":"public void setPopCkOffsetMaxQueueSize(int popCkOffsetMaxQueueSize) {","matches":["PopCk"]}],"client/src/main/java/org/apache/rocketmq/client/impl/consumer/ConsumeMessagePopConcurrentlyService.java":[{"file":"client/src/main/java/org/apache/rocketmq/client/impl/consumer/ConsumeMessagePopConcurrentlyService.java","line":294,"content":"String extraInfo = msg.getProperty(MessageConst.PROPERTY_POP_CK);","matches":["PROPERTY_POP_CK"]},{"file":"client/src/main/java/org/apache/rocketmq/client/impl/consumer/ConsumeMessagePopConcurrentlyService.java","line":358,"content":"String extraInfo = msgs.get(0).getProperty(MessageConst.PROPERTY_POP_CK);","matches":["PROPERTY_POP_CK"]}],"client/src/main/java/org/apache/rocketmq/client/impl/consumer/DefaultMQPushConsumerImpl.java":[{"file":"client/src/main/java/org/apache/rocketmq/client/impl/consumer/DefaultMQPushConsumerImpl.java","line":782,"content":"final String extraInfo = message.getProperty(MessageConst.PROPERTY_POP_CK);","matches":["PROPERTY_POP_CK"]}],"client/src/main/java/org/apache/rocketmq/client/impl/MQClientAPIImpl.java":[{"file":"client/src/main/java/org/apache/rocketmq/client/impl/MQClientAPIImpl.java","line":1132,"content":"messageExt.getProperties().put(MessageConst.PROPERTY_POP_CK, map.get(key) + MessageConst.KEY_SEPARATOR + messageExt.getQueueOffset());","matches":["PROPERTY_POP_CK"]},{"file":"client/src/main/java/org/apache/rocketmq/client/impl/MQClientAPIImpl.java","line":1134,"content":"if (messageExt.getProperty(MessageConst.PROPERTY_POP_CK) == null) {","matches":["PROPERTY_POP_CK"]},{"file":"client/src/main/java/org/apache/rocketmq/client/impl/MQClientAPIImpl.java","line":1153,"content":"messageExt.getProperties().put(MessageConst.PROPERTY_POP_CK,","matches":["PROPERTY_POP_CK"]},{"file":"client/src/main/java/org/apache/rocketmq/client/impl/MQClientAPIImpl.java","line":1165,"content":"messageExt.getProperties().put(MessageConst.PROPERTY_POP_CK,","matches":["PROPERTY_POP_CK"]},{"file":"client/src/main/java/org/apache/rocketmq/client/impl/MQClientAPIImpl.java","line":1213,"content":"// Value of POP_CK is used to determine whether it is a pop retry,","matches":["POP_CK"]},{"file":"client/src/main/java/org/apache/rocketmq/client/impl/MQClientAPIImpl.java","line":1216,"content":"messageExt.getProperty(MessageConst.PROPERTY_POP_CK), messageExt.getQueueId());","matches":["PROPERTY_POP_CK"]}],"proxy/src/main/java/org/apache/rocketmq/proxy/processor/ConsumerProcessor.java":[{"file":"proxy/src/main/java/org/apache/rocketmq/proxy/processor/ConsumerProcessor.java","line":156,"content":"String handleString = createHandle(messageExt.getProperty(MessageConst.PROPERTY_POP_CK), messageExt.getCommitLogOffset());","matches":["PROPERTY_POP_CK"]},{"file":"proxy/src/main/java/org/apache/rocketmq/proxy/processor/ConsumerProcessor.java","line":162,"content":"MessageAccessor.putProperty(messageExt, MessageConst.PROPERTY_POP_CK, handleString);","matches":["PROPERTY_POP_CK"]}],"broker/src/main/java/org/apache/rocketmq/broker/processor/PopBufferMergeService.java":[{"file":"broker/src/main/java/org/apache/rocketmq/broker/processor/PopBufferMergeService.java","line":154,"content":"> brokerController.getBrokerConfig().getPopCkStayBufferTime() * 2) {","matches":["PopCk"]},{"file":"broker/src/main/java/org/apache/rocketmq/broker/processor/PopBufferMergeService.java","line":241,"content":"if (point.getReviveTime() - now  brokerController.getBrokerConfig().getPopCkStayBufferTime()) {","matches":["PopCk"]},{"file":"broker/src/main/java/org/apache/rocketmq/broker/processor/PopBufferMergeService.java","line":250,"content":"if (now - point.getPopTime() > brokerController.getBrokerConfig().getPopCkStayBufferTime() * 2L) {","matches":["PopCk"]},{"file":"broker/src/main/java/org/apache/rocketmq/broker/processor/PopBufferMergeService.java","line":323,"content":"if (eclipse > brokerController.getBrokerConfig().getPopCkStayBufferTimeOut() - 1000) {","matches":["PopCk"]},{"file":"broker/src/main/java/org/apache/rocketmq/broker/processor/PopBufferMergeService.java","line":420,"content":"return queue.get().size()  brokerController.getBrokerConfig().getPopCkMaxBufferSize()) {","matches":["PopCk"]},{"file":"broker/src/main/java/org/apache/rocketmq/broker/processor/PopBufferMergeService.java","line":542,"content":"if (point.getReviveTime() - now  brokerController.getBrokerConfig().getPopCkStayBufferTime() - 1500) {","matches":["PopCk"]}],"broker/src/main/java/org/apache/rocketmq/broker/processor/PopMessageProcessor.java":[{"file":"broker/src/main/java/org/apache/rocketmq/broker/processor/PopMessageProcessor.java","line":604,"content":"messageExt.getProperties().putIfAbsent(MessageConst.PROPERTY_POP_CK, ckInfo);","matches":["PROPERTY_POP_CK"]}],"proxy/src/main/java/org/apache/rocketmq/proxy/grpc/v2/consumer/ReceiveMessageActivity.java":[{"file":"proxy/src/main/java/org/apache/rocketmq/proxy/grpc/v2/consumer/ReceiveMessageActivity.java","line":140,"content":"String receiptHandle = messageExt.getProperty(MessageConst.PROPERTY_POP_CK);","matches":["PROPERTY_POP_CK"]}],"proxy/src/main/java/org/apache/rocketmq/proxy/grpc/v2/consumer/ReceiveMessageResponseStreamWriter.java":[{"file":"proxy/src/main/java/org/apache/rocketmq/proxy/grpc/v2/consumer/ReceiveMessageResponseStreamWriter.java","line":115,"content":"String handle = messageExt.getProperty(MessageConst.PROPERTY_POP_CK);","matches":["PROPERTY_POP_CK"]}],"proxy/src/main/java/org/apache/rocketmq/proxy/grpc/v2/common/GrpcConverter.java":[{"file":"proxy/src/main/java/org/apache/rocketmq/proxy/grpc/v2/common/GrpcConverter.java","line":226,"content":"String handle = messageExt.getProperty(MessageConst.PROPERTY_POP_CK);","matches":["PROPERTY_POP_CK"]}]}}
```

4. **Tool call: read_file**
Input:
```json
{
  "fileNames": [
    {
      "fileName": "/running-swe-polybench/apache__rocketmq-7532/broker/src/main/java/org/apache/rocketmq/broker/processor/PopMessageProcessor.java",
      "startLine": 1
    }
  ],
  "toolPurpose": "- I want to read the production broker pop-processing implementation in the isolated checkout to understand how PopCk is attached and why a forwarded message retains stale metadata."
}
```
Output:
```

File successfully read, file name PopMessageProcessor.java with file path: enc_file_88jgkl/Documents/running-swe-polybench/apache__rocketmq-7532/broker/src/main/java/org/apache/rocketmq/broker/processor/PopMessageProcessor.java

**File Read Information:**
- Lines read: 1 to 886 (886 lines)
- Total lines in file: 886
- Remaining lines: 0

Content:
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
package org.apache.rocketmq.broker.processor;

import com.alibaba.fastjson.JSON;
import com.googlecode.concurrentlinkedhashmap.ConcurrentLinkedHashMap;
import io.netty.channel.Channel;
import io.netty.channel.ChannelFutureListener;
import io.netty.channel.ChannelHandlerContext;
import io.netty.channel.FileRegion;
import io.opentelemetry.api.common.Attributes;
import java.nio.ByteBuffer;
import java.util.Iterator;
import java.util.List;
import java.util.Map.Entry;
import java.util.Objects;
import java.util.Random;
import java.util.concurrent.CompletableFuture;
import java.util.concurrent.ConcurrentHashMap;
import java.util.concurrent.ConcurrentSkipListSet;
import java.util.concurrent.TimeUnit;
import java.util.concurrent.atomic.AtomicBoolean;
import java.util.concurrent.atomic.AtomicLong;
import org.apache.rocketmq.broker.BrokerController;
import org.apache.rocketmq.broker.filter.ConsumerFilterData;
import org.apache.rocketmq.broker.filter.ConsumerFilterManager;
import org.apache.rocketmq.broker.filter.ExpressionMessageFilter;
import org.apache.rocketmq.broker.longpolling.PollingHeader;
import org.apache.rocketmq.broker.longpolling.PollingResult;
import org.apache.rocketmq.broker.longpolling.PopLongPollingService;
import org.apache.rocketmq.broker.longpolling.PopRequest;
import org.apache.rocketmq.broker.metrics.BrokerMetricsManager;
import org.apache.rocketmq.broker.pagecache.ManyMessageTransfer;
import org.apache.rocketmq.common.KeyBuilder;
import org.apache.rocketmq.common.MixAll;
import org.apache.rocketmq.common.PopAckConstants;
import org.apache.rocketmq.common.ServiceThread;
import org.apache.rocketmq.common.TopicConfig;
import org.apache.rocketmq.common.constant.ConsumeInitMode;
import org.apache.rocketmq.common.constant.LoggerName;
import org.apache.rocketmq.common.constant.PermName;
import org.apache.rocketmq.common.filter.ExpressionType;
import org.apache.rocketmq.common.help.FAQUrl;
import org.apache.rocketmq.common.message.MessageConst;
import org.apache.rocketmq.common.message.MessageDecoder;
import org.apache.rocketmq.common.message.MessageExt;
import org.apache.rocketmq.common.message.MessageExtBrokerInner;
import org.apache.rocketmq.common.topic.TopicValidator;
import org.apache.rocketmq.common.utils.DataConverter;
import org.apache.rocketmq.logging.org.slf4j.Logger;
import org.apache.rocketmq.logging.org.slf4j.LoggerFactory;
import org.apache.rocketmq.remoting.common.RemotingHelper;
import org.apache.rocketmq.remoting.exception.RemotingCommandException;
import org.apache.rocketmq.remoting.metrics.RemotingMetricsManager;
import org.apache.rocketmq.remoting.netty.NettyRemotingAbstract;
import org.apache.rocketmq.remoting.netty.NettyRequestProcessor;
import org.apache.rocketmq.remoting.protocol.RemotingCommand;
import org.apache.rocketmq.remoting.protocol.ResponseCode;
import org.apache.rocketmq.remoting.protocol.filter.FilterAPI;
import org.apache.rocketmq.remoting.protocol.header.ExtraInfoUtil;
import org.apache.rocketmq.remoting.protocol.header.PopMessageRequestHeader;
import org.apache.rocketmq.remoting.protocol.header.PopMessageResponseHeader;
import org.apache.rocketmq.remoting.protocol.heartbeat.ConsumeType;
import org.apache.rocketmq.remoting.protocol.heartbeat.MessageModel;
import org.apache.rocketmq.remoting.protocol.heartbeat.SubscriptionData;
import org.apache.rocketmq.remoting.protocol.subscription.SubscriptionGroupConfig;
import org.apache.rocketmq.store.GetMessageResult;
import org.apache.rocketmq.store.GetMessageStatus;
import org.apache.rocketmq.store.SelectMappedBufferResult;
import org.apache.rocketmq.store.pop.AckMsg;
import org.apache.rocketmq.store.pop.BatchAckMsg;
import org.apache.rocketmq.store.pop.PopCheckPoint;

import static org.apache.rocketmq.broker.metrics.BrokerMetricsConstant.LABEL_CONSUMER_GROUP;
import static org.apache.rocketmq.broker.metrics.BrokerMetricsConstant.LABEL_IS_RETRY;
import static org.apache.rocketmq.broker.metrics.BrokerMetricsConstant.LABEL_IS_SYSTEM;
import static org.apache.rocketmq.broker.metrics.BrokerMetricsConstant.LABEL_TOPIC;
import static org.apache.rocketmq.remoting.metrics.RemotingMetricsConstant.LABEL_REQUEST_CODE;
import static org.apache.rocketmq.remoting.metrics.RemotingMetricsConstant.LABEL_RESPONSE_CODE;
import static org.apache.rocketmq.remoting.metrics.RemotingMetricsConstant.LABEL_RESULT;

public class PopMessageProcessor implements NettyRequestProcessor {
    private static final Logger POP_LOGGER =
        LoggerFactory.getLogger(LoggerName.ROCKETMQ_POP_LOGGER_NAME);
    private final BrokerController brokerController;
    private final Random random = new Random(System.currentTimeMillis());
    String reviveTopic;
    private static final String BORN_TIME = "bornTime";

    private final PopLongPollingService popLongPollingService;
    private final PopBufferMergeService popBufferMergeService;
    private final QueueLockManager queueLockManager;
    private final AtomicLong ckMessageNumber;

    public PopMessageProcessor(final BrokerController brokerController) {
        this.brokerController = brokerController;
        this.reviveTopic = PopAckConstants.buildClusterReviveTopic(this.brokerController.getBrokerConfig().getBrokerClusterName());
        this.popLongPollingService = new PopLongPollingService(brokerController, this);
        this.queueLockManager = new QueueLockManager();
        this.popBufferMergeService = new PopBufferMergeService(this.brokerController, this);
        this.ckMessageNumber = new AtomicLong();
    }

    public PopLongPollingService getPopLongPollingService() {
        return popLongPollingService;
    }

    public PopBufferMergeService getPopBufferMergeService() {
        return this.popBufferMergeService;
    }

    public QueueLockManager getQueueLockManager() {
        return queueLockManager;
    }

    public static String genAckUniqueId(AckMsg ackMsg) {
        return ackMsg.getTopic()
            + PopAckConstants.SPLIT + ackMsg.getQueueId()
            + PopAckConstants.SPLIT + ackMsg.getAckOffset()
            + PopAckConstants.SPLIT + ackMsg.getConsumerGroup()
            + PopAckConstants.SPLIT + ackMsg.getPopTime()
            + PopAckConstants.SPLIT + ackMsg.getBrokerName()
            + PopAckConstants.SPLIT + PopAckConstants.ACK_TAG;
    }

    public static String genBatchAckUniqueId(BatchAckMsg batchAckMsg) {
        return batchAckMsg.getTopic()
                + PopAckConstants.SPLIT + batchAckMsg.getQueueId()
                + PopAckConstants.SPLIT + batchAckMsg.getAckOffsetList().toString()
                + PopAckConstants.SPLIT + batchAckMsg.getConsumerGroup()
                + PopAckConstants.SPLIT + batchAckMsg.getPopTime()
                + PopAckConstants.SPLIT + PopAckConstants.BATCH_ACK_TAG;
    }

    public static String genCkUniqueId(PopCheckPoint ck) {
        return ck.getTopic()
            + PopAckConstants.SPLIT + ck.getQueueId()
            + PopAckConstants.SPLIT + ck.getStartOffset()
            + PopAckConstants.SPLIT + ck.getCId()
            + PopAckConstants.SPLIT + ck.getPopTime()
            + PopAckConstants.SPLIT + ck.getBrokerName()
            + PopAckConstants.SPLIT + PopAckConstants.CK_TAG;
    }

    @Override
    public boolean rejectRequest() {
        return false;
    }

    public ConcurrentLinkedHashMap> getPollingMap() {
        return popLongPollingService.getPollingMap();
    }

    public void notifyLongPollingRequestIfNeed(String topic, String group, int queueId) {
        long popBufferOffset = this.brokerController.getPopMessageProcessor().getPopBufferMergeService().getLatestOffset(topic, group, queueId);
        long consumerOffset = this.brokerController.getConsumerOffsetManager().queryOffset(group, topic, queueId);
        long maxOffset = this.brokerController.getMessageStore().getMaxOffsetInQueue(topic, queueId);
        long offset = Math.max(popBufferOffset, consumerOffset);
        if (maxOffset > offset) {
            boolean notifySuccess = popLongPollingService.notifyMessageArriving(topic, group, -1);
            if (!notifySuccess) {
                // notify pop queue
                notifySuccess = popLongPollingService.notifyMessageArriving(topic, group, queueId);
            }
            this.brokerController.getNotificationProcessor().notifyMessageArriving(topic, queueId);
            if (this.brokerController.getBrokerConfig().isEnablePopLog()) {
                POP_LOGGER.info("notify long polling request. topic:{}, group:{}, queueId:{}, success:{}",
                    topic, group, queueId, notifySuccess);
            }
        }
    }

    public void notifyMessageArriving(final String topic, final int queueId) {
        popLongPollingService.notifyMessageArriving(topic, queueId);
    }

    public boolean notifyMessageArriving(final String topic, final String cid, final int queueId) {
        return popLongPollingService.notifyMessageArriving(topic, cid, queueId);
    }

    @Override
    public RemotingCommand processRequest(final ChannelHandlerContext ctx, RemotingCommand request)
        throws RemotingCommandException {
        request.addExtFieldIfNotExist(BORN_TIME, String.valueOf(System.currentTimeMillis()));
        if (Objects.equals(request.getExtFields().get(BORN_TIME), "0")) {
            request.addExtField(BORN_TIME, String.valueOf(System.currentTimeMillis()));
        }
        Channel channel = ctx.channel();

        RemotingCommand response = RemotingCommand.createResponseCommand(PopMessageResponseHeader.class);
        final PopMessageResponseHeader responseHeader = (PopMessageResponseHeader) response.readCustomHeader();
        final PopMessageRequestHeader requestHeader =
            (PopMessageRequestHeader) request.decodeCommandCustomHeader(PopMessageRequestHeader.class, true);
        StringBuilder startOffsetInfo = new StringBuilder(64);
        StringBuilder msgOffsetInfo = new StringBuilder(64);
        StringBuilder orderCountInfo = null;
        if (requestHeader.isOrder()) {
            orderCountInfo = new StringBuilder(64);
        }

        brokerController.getConsumerManager().compensateBasicConsumerInfo(requestHeader.getConsumerGroup(),
            ConsumeType.CONSUME_POP, MessageModel.CLUSTERING);

        response.setOpaque(request.getOpaque());

        if (brokerController.getBrokerConfig().isEnablePopLog()) {
            POP_LOGGER.info("receive PopMessage request command, {}", request);
        }

        if (requestHeader.isTimeoutTooMuch()) {
            response.setCode(ResponseCode.POLLING_TIMEOUT);
            response.setRemark(String.format("the broker[%s] pop message is timeout too much",
                this.brokerController.getBrokerConfig().getBrokerIP1()));
            return response;
        }
        if (!PermName.isReadable(this.brokerController.getBrokerConfig().getBrokerPermission())) {
            response.setCode(ResponseCode.NO_PERMISSION);
            response.setRemark(String.format("the broker[%s] pop message is forbidden",
                this.brokerController.getBrokerConfig().getBrokerIP1()));
            return response;
        }
        if (requestHeader.getMaxMsgNums() > 32) {
            response.setCode(ResponseCode.SYSTEM_ERROR);
            response.setRemark(String.format("the broker[%s] pop message's num is greater than 32",
                this.brokerController.getBrokerConfig().getBrokerIP1()));
            return response;
        }

        if (!brokerController.getMessageStore().getMessageStoreConfig().isTimerWheelEnable()) {
            response.setCode(ResponseCode.SYSTEM_ERROR);
            response.setRemark(String.format("the broker[%s] pop message is forbidden because timerWheelEnable is false",
                this.brokerController.getBrokerConfig().getBrokerIP1()));
            return response;
        }

        TopicConfig topicConfig =
            this.brokerController.getTopicConfigManager().selectTopicConfig(requestHeader.getTopic());
        if (null == topicConfig) {
            POP_LOGGER.error("The topic {} not exist, consumer: {} ", requestHeader.getTopic(),
                RemotingHelper.parseChannelRemoteAddr(channel));
            response.setCode(ResponseCode.TOPIC_NOT_EXIST);
            response.setRemark(String.format("topic[%s] not exist, apply first please! %s", requestHeader.getTopic(),
                FAQUrl.suggestTodo(FAQUrl.APPLY_TOPIC_URL)));
            return response;
        }

        if (!PermName.isReadable(topicConfig.getPerm())) {
            response.setCode(ResponseCode.NO_PERMISSION);
            response.setRemark("the topic[" + requestHeader.getTopic() + "] peeking message is forbidden");
            return response;
        }

        if (requestHeader.getQueueId() >= topicConfig.getReadQueueNums()) {
            String errorInfo = String.format("queueId[%d] is illegal, topic:[%s] topicConfig.readQueueNums:[%d] " +
                    "consumer:[%s]",
                requestHeader.getQueueId(), requestHeader.getTopic(), topicConfig.getReadQueueNums(),
                channel.remoteAddress());
            POP_LOGGER.warn(errorInfo);
            response.setCode(ResponseCode.SYSTEM_ERROR);
            response.setRemark(errorInfo);
            return response;
        }
        SubscriptionGroupConfig subscriptionGroupConfig =
            this.brokerController.getSubscriptionGroupManager().findSubscriptionGroupConfig(requestHeader.getConsumerGroup());
        if (null == subscriptionGroupConfig) {
            response.setCode(ResponseCode.SUBSCRIPTION_GROUP_NOT_EXIST);
            response.setRemark(String.format("subscription group [%s] does not exist, %s",
                requestHeader.getConsumerGroup(), FAQUrl.suggestTodo(FAQUrl.SUBSCRIPTION_GROUP_NOT_EXIST)));
            return response;
        }

        if (!subscriptionGroupConfig.isConsumeEnable()) {
            response.setCode(ResponseCode.NO_PERMISSION);
            response.setRemark("subscription group no permission, " + requestHeader.getConsumerGroup());
            return response;
        }

        ExpressionMessageFilter messageFilter = null;
        if (requestHeader.getExp() != null && requestHeader.getExp().length() > 0) {
            try {
                SubscriptionData subscriptionData = FilterAPI.build(requestHeader.getTopic(), requestHeader.getExp(), requestHeader.getExpType());
                brokerController.getConsumerManager().compensateSubscribeData(requestHeader.getConsumerGroup(),
                    requestHeader.getTopic(), subscriptionData);

                String retryTopic = KeyBuilder.buildPopRetryTopic(requestHeader.getTopic(), requestHeader.getConsumerGroup());
                SubscriptionData retrySubscriptionData = FilterAPI.build(retryTopic, SubscriptionData.SUB_ALL, requestHeader.getExpType());
                brokerController.getConsumerManager().compensateSubscribeData(requestHeader.getConsumerGroup(),
                    retryTopic, retrySubscriptionData);

                ConsumerFilterData consumerFilterData = null;
                if (!ExpressionType.isTagType(subscriptionData.getExpressionType())) {
                    consumerFilterData = ConsumerFilterManager.build(
                        requestHeader.getTopic(), requestHeader.getConsumerGroup(), requestHeader.getExp(),
                        requestHeader.getExpType(), System.currentTimeMillis()
                    );
                    if (consumerFilterData == null) {
                        POP_LOGGER.warn("Parse the consumer's subscription[{}] failed, group: {}",
                            requestHeader.getExp(), requestHeader.getConsumerGroup());
                        response.setCode(ResponseCode.SUBSCRIPTION_PARSE_FAILED);
                        response.setRemark("parse the consumer's subscription failed");
                        return response;
                    }
                }
                messageFilter = new ExpressionMessageFilter(subscriptionData, consumerFilterData,
                    brokerController.getConsumerFilterManager());
            } catch (Exception e) {
                POP_LOGGER.warn("Parse the consumer's subscription[{}] error, group: {}", requestHeader.getExp(),
                    requestHeader.getConsumerGroup());
                response.setCode(ResponseCode.SUBSCRIPTION_PARSE_FAILED);
                response.setRemark("parse the consumer's subscription failed");
                return response;
            }
        } else {
            try {
                SubscriptionData subscriptionData = FilterAPI.build(requestHeader.getTopic(), "*", ExpressionType.TAG);
                brokerController.getConsumerManager().compensateSubscribeData(requestHeader.getConsumerGroup(),
                    requestHeader.getTopic(), subscriptionData);

                String retryTopic = KeyBuilder.buildPopRetryTopic(requestHeader.getTopic(), requestHeader.getConsumerGroup());
                SubscriptionData retrySubscriptionData = FilterAPI.build(retryTopic, "*", ExpressionType.TAG);
                brokerController.getConsumerManager().compensateSubscribeData(requestHeader.getConsumerGroup(),
                    retryTopic, retrySubscriptionData);
            } catch (Exception e) {
                POP_LOGGER.warn("Build default subscription error, group: {}", requestHeader.getConsumerGroup());
            }
        }

        int randomQ = random.nextInt(100);
        int reviveQid;
        if (requestHeader.isOrder()) {
            reviveQid = KeyBuilder.POP_ORDER_REVIVE_QUEUE;
        } else {
            reviveQid = (int) Math.abs(ckMessageNumber.getAndIncrement() % this.brokerController.getBrokerConfig().getReviveQueueNum());
        }

        GetMessageResult getMessageResult = new GetMessageResult(requestHeader.getMaxMsgNums());
        ExpressionMessageFilter finalMessageFilter = messageFilter;
        StringBuilder finalOrderCountInfo = orderCountInfo;

        boolean needRetry = randomQ % 5 == 0;
        long popTime = System.currentTimeMillis();
        CompletableFuture getMessageFuture = CompletableFuture.completedFuture(0L);
        if (needRetry && !requestHeader.isOrder()) {
            TopicConfig retryTopicConfig =
                this.brokerController.getTopicConfigManager().selectTopicConfig(KeyBuilder.buildPopRetryTopic(requestHeader.getTopic(), requestHeader.getConsumerGroup()));
            if (retryTopicConfig != null) {
                for (int i = 0; i  popMsgFromQueue(requestHeader.getAttemptId(), true, getMessageResult, requestHeader, queueId, restNum, reviveQid, channel, popTime, finalMessageFilter,
                        startOffsetInfo, msgOffsetInfo, finalOrderCountInfo));
                }
            }
        }
        if (requestHeader.getQueueId()  popMsgFromQueue(requestHeader.getAttemptId(), false, getMessageResult, requestHeader, queueId, restNum, reviveQid, channel, popTime, finalMessageFilter,
                    startOffsetInfo, msgOffsetInfo, finalOrderCountInfo));
            }
        } else {
            int queueId = requestHeader.getQueueId();
            getMessageFuture = getMessageFuture.thenCompose(restNum -> popMsgFromQueue(requestHeader.getAttemptId(), false, getMessageResult, requestHeader, queueId, restNum, reviveQid, channel, popTime, finalMessageFilter,
                startOffsetInfo, msgOffsetInfo, finalOrderCountInfo));
        }
        // if not full , fetch retry again
        if (!needRetry && getMessageResult.getMessageMapedList().size()  popMsgFromQueue(requestHeader.getAttemptId(), true, getMessageResult, requestHeader, queueId, restNum, reviveQid, channel, popTime, finalMessageFilter,
                        startOffsetInfo, msgOffsetInfo, finalOrderCountInfo));
                }
            }
        }

        final RemotingCommand finalResponse = response;
        getMessageFuture.thenApply(restNum -> {
            if (!getMessageResult.getMessageBufferList().isEmpty()) {
                finalResponse.setCode(ResponseCode.SUCCESS);
                getMessageResult.setStatus(GetMessageStatus.FOUND);
                if (restNum > 0) {
                    // all queue pop can not notify specified queue pop, and vice versa
                    popLongPollingService.notifyMessageArriving(requestHeader.getTopic(), requestHeader.getConsumerGroup(),
                        requestHeader.getQueueId());
                }
            } else {
                PollingResult pollingResult = popLongPollingService.polling(ctx, request, new PollingHeader(requestHeader));
                if (PollingResult.POLLING_SUC == pollingResult) {
                    return null;
                } else if (PollingResult.POLLING_FULL == pollingResult) {
                    finalResponse.setCode(ResponseCode.POLLING_FULL);
                } else {
                    finalResponse.setCode(ResponseCode.POLLING_TIMEOUT);
                }
                getMessageResult.setStatus(GetMessageStatus.NO_MESSAGE_IN_QUEUE);
            }
            responseHeader.setInvisibleTime(requestHeader.getInvisibleTime());
            responseHeader.setPopTime(popTime);
            responseHeader.setReviveQid(reviveQid);
            responseHeader.setRestNum(restNum);
            responseHeader.setStartOffsetInfo(startOffsetInfo.toString());
            responseHeader.setMsgOffsetInfo(msgOffsetInfo.toString());
            if (requestHeader.isOrder() && finalOrderCountInfo != null) {
                responseHeader.setOrderCountInfo(finalOrderCountInfo.toString());
            }
            finalResponse.setRemark(getMessageResult.getStatus().name());
            switch (finalResponse.getCode()) {
                case ResponseCode.SUCCESS:
                    if (this.brokerController.getBrokerConfig().isTransferMsgByHeap()) {
                        final long beginTimeMills = this.brokerController.getMessageStore().now();
                        final byte[] r = this.readGetMessageResult(getMessageResult, requestHeader.getConsumerGroup(),
                            requestHeader.getTopic(), requestHeader.getQueueId());
                        this.brokerController.getBrokerStatsManager().incGroupGetLatency(requestHeader.getConsumerGroup(),
                            requestHeader.getTopic(), requestHeader.getQueueId(),
                            (int) (this.brokerController.getMessageStore().now() - beginTimeMills));
                        finalResponse.setBody(r);
                    } else {
                        final GetMessageResult tmpGetMessageResult = getMessageResult;
                        try {
                            FileRegion fileRegion =
                                new ManyMessageTransfer(finalResponse.encodeHeader(getMessageResult.getBufferTotalSize()),
                                    getMessageResult);
                            channel.writeAndFlush(fileRegion)
                                .addListener((ChannelFutureListener) future -> {
                                    tmpGetMessageResult.release();
                                    Attributes attributes = RemotingMetricsManager.newAttributesBuilder()
                                        .put(LABEL_REQUEST_CODE, RemotingHelper.getRequestCodeDesc(request.getCode()))
                                        .put(LABEL_RESPONSE_CODE, RemotingHelper.getResponseCodeDesc(finalResponse.getCode()))
                                        .put(LABEL_RESULT, RemotingMetricsManager.getWriteAndFlushResult(future))
                                        .build();
                                    RemotingMetricsManager.rpcLatency.record(request.getProcessTimer().elapsed(TimeUnit.MILLISECONDS), attributes);
                                    if (!future.isSuccess()) {
                                        POP_LOGGER.error("Fail to transfer messages from page cache to {}",
                                            channel.remoteAddress(), future.cause());
                                    }
                                });
                        } catch (Throwable e) {
                            POP_LOGGER.error("Error occurred when transferring messages from page cache", e);
                            getMessageResult.release();
                        }

                        return null;
                    }
                    break;
                default:
                    return finalResponse;
            }
            return finalResponse;
        }).thenAccept(result -> NettyRemotingAbstract.writeResponse(channel, request, result));
        return null;
    }

    private CompletableFuture popMsgFromQueue(String attemptId, boolean isRetry, GetMessageResult getMessageResult,
        PopMessageRequestHeader requestHeader, int queueId, long restNum, int reviveQid,
        Channel channel, long popTime, ExpressionMessageFilter messageFilter, StringBuilder startOffsetInfo,
        StringBuilder msgOffsetInfo, StringBuilder orderCountInfo) {
        String topic = isRetry ? KeyBuilder.buildPopRetryTopic(requestHeader.getTopic(),
            requestHeader.getConsumerGroup()) : requestHeader.getTopic();
        String lockKey =
            topic + PopAckConstants.SPLIT + requestHeader.getConsumerGroup() + PopAckConstants.SPLIT + queueId;
        boolean isOrder = requestHeader.isOrder();
        long offset = getPopOffset(topic, requestHeader.getConsumerGroup(), queueId, requestHeader.getInitMode(),
            false, lockKey, false);
        CompletableFuture future = new CompletableFuture();
        if (!queueLockManager.tryLock(lockKey)) {
            restNum = this.brokerController.getMessageStore().getMaxOffsetInQueue(topic, queueId) - offset + restNum;
            future.complete(restNum);
            return future;
        }

        try {
            future.whenComplete((result, throwable) -> queueLockManager.unLock(lockKey));
            offset = getPopOffset(topic, requestHeader.getConsumerGroup(), queueId, requestHeader.getInitMode(),
                true, lockKey, true);
            if (isOrder && brokerController.getConsumerOrderInfoManager().checkBlock(attemptId, topic,
                requestHeader.getConsumerGroup(), queueId, requestHeader.getInvisibleTime())) {
                future.complete(this.brokerController.getMessageStore().getMaxOffsetInQueue(topic, queueId) - offset + restNum);
                return future;
            }

            if (isOrder) {
                this.brokerController.getPopInflightMessageCounter().clearInFlightMessageNum(
                    topic,
                    requestHeader.getConsumerGroup(),
                    queueId
                );
            }

            if (getMessageResult.getMessageMapedList().size() >= requestHeader.getMaxMsgNums()) {
                restNum = this.brokerController.getMessageStore().getMaxOffsetInQueue(topic, queueId) - offset + restNum;
                future.complete(restNum);
                return future;
            }
        } catch (Exception e) {
            POP_LOGGER.error("Exception in popMsgFromQueue", e);
            future.complete(restNum);
            return future;
        }

        AtomicLong atomicRestNum = new AtomicLong(restNum);
        AtomicLong atomicOffset = new AtomicLong(offset);
        long finalOffset = offset;
        return this.brokerController.getMessageStore()
            .getMessageAsync(requestHeader.getConsumerGroup(), topic, queueId, offset,
                requestHeader.getMaxMsgNums() - getMessageResult.getMessageMapedList().size(), messageFilter)
            .thenCompose(result -> {
                if (result == null) {
                    return CompletableFuture.completedFuture(null);
                }
                // maybe store offset is not correct.
                if (GetMessageStatus.OFFSET_TOO_SMALL.equals(result.getStatus())
                    || GetMessageStatus.OFFSET_OVERFLOW_BADLY.equals(result.getStatus())
                    || GetMessageStatus.OFFSET_FOUND_NULL.equals(result.getStatus())) {
                    // commit offset, because the offset is not correct
                    // If offset in store is greater than cq offset, it will cause duplicate messages,
                    // because offset in PopBuffer is not committed.
                    POP_LOGGER.warn("Pop initial offset, because store is no correct, {}, {}->{}",
                        lockKey, atomicOffset.get(), result.getNextBeginOffset());
                    this.brokerController.getConsumerOffsetManager().commitOffset(channel.remoteAddress().toString(), requestHeader.getConsumerGroup(), topic,
                        queueId, result.getNextBeginOffset());
                    atomicOffset.set(result.getNextBeginOffset());
                    return this.brokerController.getMessageStore().getMessageAsync(requestHeader.getConsumerGroup(), topic, queueId, atomicOffset.get(),
                        requestHeader.getMaxMsgNums() - getMessageResult.getMessageMapedList().size(), messageFilter);
                }
                return CompletableFuture.completedFuture(result);
            }).thenApply(result -> {
                if (result == null) {
                    atomicRestNum.set(brokerController.getMessageStore().getMaxOffsetInQueue(topic, queueId) - atomicOffset.get() + atomicRestNum.get());
                    return atomicRestNum.get();
                }
                if (!result.getMessageMapedList().isEmpty()) {
                    this.brokerController.getBrokerStatsManager().incBrokerGetNums(requestHeader.getTopic(), result.getMessageCount());
                    this.brokerController.getBrokerStatsManager().incGroupGetNums(requestHeader.getConsumerGroup(), topic,
                        result.getMessageCount());
                    this.brokerController.getBrokerStatsManager().incGroupGetSize(requestHeader.getConsumerGroup(), topic,
                        result.getBufferTotalSize());

                    Attributes attributes = BrokerMetricsManager.newAttributesBuilder()
                        .put(LABEL_TOPIC, requestHeader.getTopic())
                        .put(LABEL_CONSUMER_GROUP, requestHeader.getConsumerGroup())
                        .put(LABEL_IS_SYSTEM, TopicValidator.isSystemTopic(requestHeader.getTopic()) || MixAll.isSysConsumerGroup(requestHeader.getConsumerGroup()))
                        .put(LABEL_IS_RETRY, isRetry)
                        .build();
                    BrokerMetricsManager.messagesOutTotal.add(result.getMessageCount(), attributes);
                    BrokerMetricsManager.throughputOutTotal.add(result.getBufferTotalSize(), attributes);

                    if (isOrder) {
                        this.brokerController.getConsumerOrderInfoManager().update(requestHeader.getAttemptId(), isRetry, topic,
                            requestHeader.getConsumerGroup(),
                            queueId, popTime, requestHeader.getInvisibleTime(), result.getMessageQueueOffset(),
                            orderCountInfo);
                        this.brokerController.getConsumerOffsetManager().commitOffset(channel.remoteAddress().toString(),
                            requestHeader.getConsumerGroup(), topic, queueId, finalOffset);
                    } else {
                        if (!appendCheckPoint(requestHeader, topic, reviveQid, queueId, finalOffset, result, popTime, this.brokerController.getBrokerConfig().getBrokerName())) {
                            return atomicRestNum.get() + result.getMessageCount();
                        }
                    }
                    ExtraInfoUtil.buildStartOffsetInfo(startOffsetInfo, isRetry, queueId, finalOffset);
                    ExtraInfoUtil.buildMsgOffsetInfo(msgOffsetInfo, isRetry, queueId,
                        result.getMessageQueueOffset());
                } else if ((GetMessageStatus.NO_MATCHED_MESSAGE.equals(result.getStatus())
                    || GetMessageStatus.OFFSET_FOUND_NULL.equals(result.getStatus())
                    || GetMessageStatus.MESSAGE_WAS_REMOVING.equals(result.getStatus())
                    || GetMessageStatus.NO_MATCHED_LOGIC_QUEUE.equals(result.getStatus()))
                    && result.getNextBeginOffset() > -1) {
                    popBufferMergeService.addCkMock(requestHeader.getConsumerGroup(), topic, queueId, finalOffset,
                        requestHeader.getInvisibleTime(), popTime, reviveQid, result.getNextBeginOffset(), brokerController.getBrokerConfig().getBrokerName());
//                this.brokerController.getConsumerOffsetManager().commitOffset(channel.remoteAddress().toString(), requestHeader.getConsumerGroup(), topic,
//                        queueId, getMessageTmpResult.getNextBeginOffset());
                }

                atomicRestNum.set(result.getMaxOffset() - result.getNextBeginOffset() + atomicRestNum.get());
                String brokerName = brokerController.getBrokerConfig().getBrokerName();
                for (SelectMappedBufferResult mapedBuffer : result.getMessageMapedList()) {
                    // We should not recode buffer when popResponseReturnActualRetryTopic is true or topic is not retry topic
                    if (brokerController.getBrokerConfig().isPopResponseReturnActualRetryTopic() || !isRetry) {
                        getMessageResult.addMessage(mapedBuffer);
                    } else {
                        List messageExtList = MessageDecoder.decodesBatch(mapedBuffer.getByteBuffer(),
                            true, false, true);
                        mapedBuffer.release();
                        for (MessageExt messageExt : messageExtList) {
                            try {
                                String ckInfo = ExtraInfoUtil.buildExtraInfo(finalOffset, popTime, requestHeader.getInvisibleTime(),
                                    reviveQid, messageExt.getTopic(), brokerName, messageExt.getQueueId(), messageExt.getQueueOffset());
                                messageExt.getProperties().putIfAbsent(MessageConst.PROPERTY_POP_CK, ckInfo);

                                // Set retry message topic to origin topic and clear message store size to recode
                                messageExt.setTopic(requestHeader.getTopic());
                                messageExt.setStoreSize(0);

                                byte[] encode = MessageDecoder.encode(messageExt, false);
                                ByteBuffer buffer = ByteBuffer.wrap(encode);
                                SelectMappedBufferResult tmpResult =
                                    new SelectMappedBufferResult(mapedBuffer.getStartOffset(), buffer, encode.length, null);
                                getMessageResult.addMessage(tmpResult);
                            } catch (Exception e) {
                                POP_LOGGER.error("Exception in recode retry message buffer, topic={}", topic, e);
                            }
                        }
                    }
                }
                this.brokerController.getPopInflightMessageCounter().incrementInFlightMessageNum(
                    topic,
                    requestHeader.getConsumerGroup(),
                    queueId,
                    result.getMessageCount()
                );
                return atomicRestNum.get();
            }).whenComplete((result, throwable) -> {
                if (throwable != null) {
                    POP_LOGGER.error("Pop message error, {}", lockKey, throwable);
                }
                queueLockManager.unLock(lockKey);
            });
    }

    private long getPopOffset(String topic, String group, int queueId, int initMode, boolean init, String lockKey,
        boolean checkResetOffset) {

        long offset = this.brokerController.getConsumerOffsetManager().queryOffset(group, topic, queueId);
        if (offset  messageBufferList = getMessageResult.getMessageBufferList();
            for (ByteBuffer bb : messageBufferList) {

                byteBuffer.put(bb);
                storeTimestamp = bb.getLong(MessageDecoder.MESSAGE_STORE_TIMESTAMP_POSITION);
            }
        } finally {
            getMessageResult.release();
        }

        this.brokerController.getBrokerStatsManager().recordDiskFallBehindTime(group, topic, queueId,
            this.brokerController.getMessageStore().now() - storeTimestamp);
        return byteBuffer.array();
    }

    static class TimedLock {
        private final AtomicBoolean lock;
        private volatile long lockTime;

        public TimedLock() {
            this.lock = new AtomicBoolean(true);
            this.lockTime = System.currentTimeMillis();
        }

        public boolean tryLock() {
            boolean ret = lock.compareAndSet(true, false);
            if (ret) {
                this.lockTime = System.currentTimeMillis();
                return true;
            } else {
                return false;
            }
        }

        public void unLock() {
            lock.set(true);
        }

        public boolean isLock() {
            return !lock.get();
        }

        public long getLockTime() {
            return lockTime;
        }
    }

    public class QueueLockManager extends ServiceThread {
        private final ConcurrentHashMap expiredLocalCache = new ConcurrentHashMap(100000);

        public String buildLockKey(String topic, String consumerGroup, int queueId) {
            return topic + PopAckConstants.SPLIT + consumerGroup + PopAckConstants.SPLIT + queueId;
        }

        public boolean tryLock(String topic, String consumerGroup, int queueId) {
            return tryLock(buildLockKey(topic, consumerGroup, queueId));
        }

        public boolean tryLock(String key) {
            TimedLock timedLock = expiredLocalCache.get(key);

            if (timedLock == null) {
                TimedLock old = expiredLocalCache.putIfAbsent(key, new TimedLock());
                if (old != null) {
                    return false;
                } else {
                    timedLock = expiredLocalCache.get(key);
                }
            }

            if (timedLock == null) {
                return false;
            }

            return timedLock.tryLock();
        }

        /**
         * is not thread safe, may cause duplicate lock
         *
         * @param usedExpireMillis the expired time in millisecond
         * @return total numbers of TimedLock
         */
        public int cleanUnusedLock(final long usedExpireMillis) {
            Iterator> iterator = expiredLocalCache.entrySet().iterator();

            int total = 0;
            while (iterator.hasNext()) {
                Entry entry = iterator.next();

                if (System.currentTimeMillis() - entry.getValue().getLockTime() > usedExpireMillis) {
                    iterator.remove();
                    POP_LOGGER.info("Remove unused queue lock: {}, {}, {}", entry.getKey(),
                        entry.getValue().getLockTime(),
                        entry.getValue().isLock());
                }

                total++;
            }

            return total;
        }

        public void unLock(String topic, String consumerGroup, int queueId) {
            unLock(buildLockKey(topic, consumerGroup, queueId));
        }

        public void unLock(String key) {
            TimedLock timedLock = expiredLocalCache.get(key);
            if (timedLock != null) {
                timedLock.unLock();
            }
        }

        @Override
        public String getServiceName() {
            if (PopMessageProcessor.this.brokerController.getBrokerConfig().isInBrokerContainer()) {
                return PopMessageProcessor.this.brokerController.getBrokerIdentity().getIdentifier() + QueueLockManager.class.getSimpleName();
            }
            return QueueLockManager.class.getSimpleName();
        }

        @Override
        public void run() {
            while (!isStopped()) {
                try {
                    this.waitForRunning(60000);
                    int count = cleanUnusedLock(60000);
                    POP_LOGGER.info("QueueLockSize={}", count);
                } catch (Exception e) {
                    PopMessageProcessor.POP_LOGGER.error("QueueLockManager run error", e);
                }
            }
        }
    }
}

```

5. **Tool call: grep**
Input:
```json
{
  "pattern": "putIfAbsent\\(MessageConst\\.PROPERTY_|PROPERTY_POP_CK",
  "searchPath": "/running-swe-polybench/apache__rocketmq-7532/broker/src",
  "outputMode": "grouped",
  "context": 4,
  "headLimit": 200,
  "toolPurpose": "- I need to inspect broker-side property-setting patterns and PopCk-related tests within the isolated checkout to infer the intended overwrite behavior."
}
```
Output:
```
{"success":true,"mode":"content","numFiles":1,"numLines":1,"pagination":{"offset":0,"limit":200,"returned":1,"total":1,"hasMore":false},"matchesByFile":{"main/java/org/apache/rocketmq/broker/processor/PopMessageProcessor.java":[{"file":"main/java/org/apache/rocketmq/broker/processor/PopMessageProcessor.java","line":604,"content":"messageExt.getProperties().putIfAbsent(MessageConst.PROPERTY_POP_CK, ckInfo);","contextBefore":[{"line":600,"content":"for (MessageExt messageExt : messageExtList) {"},{"line":601,"content":"try {"},{"line":602,"content":"String ckInfo = ExtraInfoUtil.buildExtraInfo(finalOffset, popTime, requestHeader.getInvisibleTime(),"},{"line":603,"content":"reviveQid, messageExt.getTopic(), brokerName, messageExt.getQueueId(), messageExt.getQueueOffset());"}],"contextAfter":[{"line":605,"content":""},{"line":606,"content":"// Set retry message topic to origin topic and clear message store size to recode"},{"line":607,"content":"messageExt.setTopic(requestHeader.getTopic());"},{"line":608,"content":"messageExt.setStoreSize(0);"}],"matches":["putIfAbsent(MessageConst.PROPERTY_"]}]}}
```

6. **Tool call: grep**
Input:
```json
{
  "pattern": "PROPERTY_POP_CK",
  "searchPath": "/running-swe-polybench/apache__rocketmq-7532",
  "outputMode": "files",
  "glob": [
    "**/src/test/**"
  ],
  "headLimit": 200,
  "toolPurpose": "- I need to identify existing PopCk test coverage in the isolated checkout for targeted verification without modifying test files."
}
```
Output:
```
{"success":true,"mode":"files","files":[{"file":"proxy/src/test/java/org/apache/rocketmq/proxy/grpc/v2/consumer/ReceiveMessageResponseStreamWriterTest.java","size":7621,"mtime":1796708890455},{"file":"proxy/src/test/java/org/apache/rocketmq/proxy/processor/BaseProcessorTest.java","size":5209,"mtime":1796708890457},{"file":"test/src/test/java/org/apache/rocketmq/test/offset/OffsetResetForPopIT.java","size":14604,"mtime":1796708890610},{"file":"test/src/test/java/org/apache/rocketmq/test/smoke/NormalMessageSendAndRecvIT.java","size":7372,"mtime":1796708890611},{"file":"test/src/test/java/org/apache/rocketmq/test/client/consumer/pop/BasePopOrderly.java","size":6098,"mtime":1796708890595},{"file":"test/src/test/java/org/apache/rocketmq/test/client/consumer/pop/BatchAckIT.java","size":6305,"mtime":1796708890595},{"file":"test/src/test/java/org/apache/rocketmq/test/client/consumer/pop/PopSubCheckIT.java","size":4091,"mtime":1796708890596}],"numFiles":7,"pagination":{"offset":0,"limit":200,"returned":7,"total":7,"hasMore":false}}
```

7. **Tool call: read_file**
Input:
```json
{
  "fileNames": [
    {
      "fileName": "/running-swe-polybench/apache__rocketmq-7532/client/src/main/java/org/apache/rocketmq/client/impl/MQClientAPIImpl.java",
      "startLine": 1
    },
    {
      "fileName": "/running-swe-polybench/apache__rocketmq-7532/proxy/src/main/java/org/apache/rocketmq/proxy/service/message/LocalMessageService.java",
      "startLine": 1
    }
  ],
  "toolPurpose": "- I want to compare the client and proxy PopCk construction paths in the isolated checkout, including normal and retry message decoding, to identify every stale-property path that forwarding can expose."
}
```
Output:
```
{"results":[{"status":"success","message":"\nFile successfully read, file name MQClientAPIImpl.java with file path: enc_file_88jgkl/Documents/running-swe-polybench/apache__rocketmq-7532/client/src/main/java/org/apache/rocketmq/client/impl/MQClientAPIImpl.java\n\n**File Read Information:**\n- Lines read: 1 to 3000 (3000 lines)\n- Total lines in file: 3296\n- Remaining lines: 296\n\n**IMPORTANT:**\n - In case the required context is not found in below content, then only read next set of lines using startLine: 3001\n\n\nContent:\n/*\n * Licensed to the Apache Software Foundation (ASF) under one or more\n * contributor license agreements.  See the NOTICE file distributed with\n * this work for additional information regarding copyright ownership.\n * The ASF licenses this file to You under the Apache License, Version 2.0\n * (the \"License\"); you may not use this file except in compliance with\n * the License.  You may obtain a copy of the License at\n *\n *     http://www.apache.org/licenses/LICENSE-2.0\n *\n * Unless required by applicable law or agreed to in writing, software\n * distributed under the License is distributed on an \"AS IS\" BASIS,\n * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.\n * See the License for the specific language governing permissions and\n * limitations under the License.\n */\npackage org.apache.rocketmq.client.impl;\n\nimport com.alibaba.fastjson.JSON;\nimport java.io.UnsupportedEncodingException;\nimport java.nio.ByteBuffer;\nimport java.util.ArrayList;\nimport java.util.Arrays;\nimport java.util.BitSet;\nimport java.util.Collections;\nimport java.util.HashMap;\nimport java.util.Iterator;\nimport java.util.List;\nimport java.util.Map;\nimport java.util.Properties;\nimport java.util.Set;\nimport java.util.concurrent.atomic.AtomicInteger;\nimport org.apache.commons.lang3.StringUtils;\nimport org.apache.rocketmq.client.ClientConfig;\nimport org.apache.rocketmq.client.Validators;\nimport org.apache.rocketmq.client.consumer.AckCallback;\nimport org.apache.rocketmq.client.consumer.AckResult;\nimport org.apache.rocketmq.client.consumer.AckStatus;\nimport org.apache.rocketmq.client.consumer.PopCallback;\nimport org.apache.rocketmq.client.consumer.PopResult;\nimport org.apache.rocketmq.client.consumer.PopStatus;\nimport org.apache.rocketmq.client.consumer.PullCallback;\nimport org.apache.rocketmq.client.consumer.PullResult;\nimport org.apache.rocketmq.client.consumer.PullStatus;\nimport org.apache.rocketmq.client.exception.MQBrokerException;\nimport org.apache.rocketmq.client.exception.MQClientException;\nimport org.apache.rocketmq.client.exception.OffsetNotFoundException;\nimport org.apache.rocketmq.client.hook.SendMessageContext;\nimport org.apache.rocketmq.client.impl.consumer.PullResultExt;\nimport org.apache.rocketmq.client.impl.factory.MQClientInstance;\nimport org.apache.rocketmq.client.impl.producer.DefaultMQProducerImpl;\nimport org.apache.rocketmq.client.impl.producer.TopicPublishInfo;\nimport org.apache.rocketmq.client.producer.SendCallback;\nimport org.apache.rocketmq.client.producer.SendResult;\nimport org.apache.rocketmq.client.producer.SendStatus;\nimport org.apache.rocketmq.common.BoundaryType;\nimport org.apache.rocketmq.common.MQVersion;\nimport org.apache.rocketmq.common.MixAll;\nimport org.apache.rocketmq.common.Pair;\nimport org.apache.rocketmq.common.PlainAccessConfig;\nimport org.apache.rocketmq.common.TopicConfig;\nimport org.apache.rocketmq.common.UtilAll;\nimport org.apache.rocketmq.common.attribute.AttributeParser;\nimport org.apache.rocketmq.common.constant.FIleReadaheadMode;\nimport org.apache.rocketmq.common.message.Message;\nimport org.apache.rocketmq.common.message.MessageBatch;\nimport org.apache.rocketmq.common.message.MessageClientIDSetter;\nimport org.apache.rocketmq.common.message.MessageConst;\nimport org.apache.rocketmq.common.message.MessageDecoder;\nimport org.apache.rocketmq.common.message.MessageExt;\nimport org.apache.rocketmq.common.message.MessageQueue;\nimport org.apache.rocketmq.common.message.MessageQueueAssignment;\nimport org.apache.rocketmq.common.message.MessageRequestMode;\nimport org.apache.rocketmq.common.namesrv.DefaultTopAddressing;\nimport org.apache.rocketmq.common.namesrv.NameServerUpdateCallback;\nimport org.apache.rocketmq.common.namesrv.TopAddressing;\nimport org.apache.rocketmq.common.sysflag.PullSysFlag;\nimport org.apache.rocketmq.common.topic.TopicValidator;\nimport org.apache.rocketmq.logging.org.slf4j.Logger;\nimport org.apache.rocketmq.logging.org.slf4j.LoggerFactory;\nimport org.apache.rocketmq.remoting.ChannelEventListener;\nimport org.apache.rocketmq.remoting.CommandCustomHeader;\nimport org.apache.rocketmq.remoting.InvokeCallback;\nimport org.apache.rocketmq.remoting.RPCHook;\nimport org.apache.rocketmq.remoting.RemotingClient;\nimport org.apache.rocketmq.remoting.common.HeartbeatV2Result;\nimport org.apache.rocketmq.remoting.common.RemotingHelper;\nimport org.apache.rocketmq.remoting.exception.RemotingCommandException;\nimport org.apache.rocketmq.remoting.exception.RemotingConnectException;\nimport org.apache.rocketmq.remoting.exception.RemotingException;\nimport org.apache.rocketmq.remoting.exception.RemotingSendRequestException;\nimport org.apache.rocketmq.remoting.exception.RemotingTimeoutException;\nimport org.apache.rocketmq.remoting.exception.RemotingTooMuchRequestException;\nimport org.apache.rocketmq.remoting.netty.NettyClientConfig;\nimport org.apache.rocketmq.remoting.netty.NettyRemotingClient;\nimport org.apache.rocketmq.remoting.netty.ResponseFuture;\nimport org.apache.rocketmq.remoting.protocol.DataVersion;\nimport org.apache.rocketmq.remoting.protocol.LanguageCode;\nimport org.apache.rocketmq.remoting.protocol.NamespaceUtil;\nimport org.apache.rocketmq.remoting.protocol.RemotingCommand;\nimport org.apache.rocketmq.remoting.protocol.RemotingSerializable;\nimport org.apache.rocketmq.remoting.protocol.RequestCode;\nimport org.apache.rocketmq.remoting.protocol.ResponseCode;\nimport org.apache.rocketmq.remoting.protocol.admin.ConsumeStats;\nimport org.apache.rocketmq.remoting.protocol.admin.TopicStatsTable;\nimport org.apache.rocketmq.remoting.protocol.body.BatchAck;\nimport org.apache.rocketmq.remoting.protocol.body.BatchAckMessageRequestBody;\nimport org.apache.rocketmq.remoting.protocol.body.BrokerMemberGroup;\nimport org.apache.rocketmq.remoting.protocol.body.BrokerReplicasInfo;\nimport org.apache.rocketmq.remoting.protocol.body.BrokerStatsData;\nimport org.apache.rocketmq.remoting.protocol.body.CheckClientRequestBody;\nimport org.apache.rocketmq.remoting.protocol.body.ClusterAclVersionInfo;\nimport org.apache.rocketmq.remoting.protocol.body.ClusterInfo;\nimport org.apache.rocketmq.remoting.protocol.body.ConsumeMessageDirectlyResult;\nimport org.apache.rocketmq.remoting.protocol.body.ConsumeStatsList;\nimport org.apache.rocketmq.remoting.protocol.body.ConsumerConnection;\nimport org.apache.rocketmq.remoting.protocol.body.ConsumerRunningInfo;\nimport org.apache.rocketmq.remoting.protocol.body.EpochEntryCache;\nimport org.apache.rocketmq.remoting.protocol.body.GetConsumerStatusBody;\nimport org.apache.rocketmq.remoting.protocol.body.GroupList;\nimport org.apache.rocketmq.remoting.protocol.body.HARuntimeInfo;\nimport org.apache.rocketmq.remoting.protocol.body.KVTable;\nimport org.apache.rocketmq.remoting.protocol.body.LockBatchRequestBody;\nimport org.apache.rocketmq.remoting.protocol.body.LockBatchResponseBody;\nimport org.apache.rocketmq.remoting.protocol.body.ProducerConnection;\nimport org.apache.rocketmq.remoting.protocol.body.ProducerTableInfo;\nimport org.apache.rocketmq.remoting.protocol.body.QueryAssignmentRequestBody;\nimport org.apache.rocketmq.remoting.protocol.body.QueryAssignmentResponseBody;\nimport org.apache.rocketmq.remoting.protocol.body.QueryConsumeQueueResponseBody;\nimport org.apache.rocketmq.remoting.protocol.body.QueryConsumeTimeSpanBody;\nimport org.apache.rocketmq.remoting.protocol.body.QueryCorrectionOffsetBody;\nimport org.apache.rocketmq.remoting.protocol.body.QuerySubscriptionResponseBody;\nimport org.apache.rocketmq.remoting.protocol.body.QueueTimeSpan;\nimport org.apache.rocketmq.remoting.protocol.body.ResetOffsetBody;\nimport org.apache.rocketmq.remoting.protocol.body.SetMessageRequestModeRequestBody;\nimport org.apache.rocketmq.remoting.protocol.body.SubscriptionGroupWrapper;\nimport org.apache.rocketmq.remoting.protocol.body.TopicConfigSerializeWrapper;\nimport org.apache.rocketmq.remoting.protocol.body.TopicList;\nimport org.apache.rocketmq.remoting.protocol.body.UnlockBatchRequestBody;\nimport org.apache.rocketmq.remoting.protocol.header.AckMessageRequestHeader;\nimport org.apache.rocketmq.remoting.protocol.header.AddBrokerRequestHeader;\nimport org.apache.rocketmq.remoting.protocol.header.ChangeInvisibleTimeRequestHeader;\nimport org.apache.rocketmq.remoting.protocol.header.ChangeInvisibleTimeResponseHeader;\nimport org.apache.rocketmq.remoting.protocol.header.CloneGroupOffsetRequestHeader;\nimport org.apache.rocketmq.remoting.protocol.header.ConsumeMessageDirectlyResultRequestHeader;\nimport org.apache.rocketmq.remoting.protocol.header.ConsumerSendMsgBackRequestHeader;\nimport org.apache.rocketmq.remoting.protocol.header.CreateAccessConfigRequestHeader;\nimport org.apache.rocketmq.remoting.protocol.header.CreateTopicRequestHeader;\nimport org.apache.rocketmq.remoting.protocol.header.DeleteAccessConfigRequestHeader;\nimport org.apache.rocketmq.remoting.protocol.header.DeleteSubscriptionGroupRequestHeader;\nimport org.apache.rocketmq.remoting.protocol.header.DeleteTopicRequestHeader;\nimport org.apache.rocketmq.remoting.protocol.header.EndTransactionRequestHeader;\nimport org.apache.rocketmq.remoting.protocol.header.ExtraInfoUtil;\nimport org.apache.rocketmq.remoting.protocol.header.GetAllProducerInfoRequestHeader;\nimport org.apache.rocketmq.remoting.protocol.header.GetBrokerAclConfigResponseHeader;\nimport org.apache.rocketmq.remoting.protocol.header.GetConsumeStatsInBrokerHeader;\nimport org.apache.rocketmq.remoting.protocol.header.GetConsumeStatsRequestHeader;\nimport org.apache.rocketmq.remoting.protocol.header.GetConsumerConnectionListRequestHeader;\nimport org.apache.rocketmq.remoting.protocol.header.GetConsumerListByGroupRequestHeader;\nimport org.apache.rocketmq.remoting.protocol.header.GetConsumerListByGroupResponseBody;\nimport org.apache.rocketmq.remoting.protocol.header.GetConsumerRunningInfoRequestHeader;\nimport org.apache.rocketmq.remoting.protocol.header.GetConsumerStatusRequestHeader;\nimport org.apache.rocketmq.remoting.protocol.header.GetEarliestMsgStoretimeRequestHeader;\nimport org.apache.rocketmq.remoting.protocol.header.GetEarliestMsgStoretimeResponseHeader;\nimport org.apache.rocketmq.remoting.protocol.header.GetMaxOffsetRequestHeader;\nimport org.apache.rocketmq.remoting.protocol.header.GetMaxOffsetResponseHeader;\nimport org.apache.rocketmq.remoting.protocol.header.GetMinOffsetRequestHeader;\nimport org.apache.rocketmq.remoting.protocol.header.GetMinOffsetResponseHeader;\nimport org.apache.rocketmq.remoting.protocol.header.GetProducerConnectionListRequestHeader;\nimport org.apache.rocketmq.remoting.protocol.header.GetSubscriptionGroupConfigRequestHeader;\nimport org.apache.rocketmq.remoting.protocol.header.GetTopicConfigRequestHeader;\nimport org.apache.rocketmq.remoting.protocol.header.GetTopicStatsInfoRequestHeader;\nimport org.apache.rocketmq.remoting.protocol.header.GetTopicsByClusterRequestHeader;\nimport org.apache.rocketmq.remoting.protocol.header.PopMessageRequestHeader;\nimport org.apache.rocketmq.remoting.protocol.header.PopMessageResponseHeader;\nimport org.apache.rocketmq.remoting.protocol.header.PullMessageRequestHeader;\nimport org.apache.rocketmq.remoting.protocol.header.PullMessageResponseHeader;\nimport org.apache.rocketmq.remoting.protocol.header.QueryConsumeQueueRequestHeader;\nimport org.apache.rocketmq.remoting.protocol.header.QueryConsumeTimeSpanRequestHeader;\nimport org.apache.rocketmq.remoting.protocol.header.QueryConsumerOffsetRequestHeader;\nimport org.apache.rocketmq.remoting.protocol.header.QueryConsumerOffsetResponseHeader;\nimport org.apache.rocketmq.remoting.protocol.header.QueryCorrectionOffsetHeader;\nimport org.apache.rocketmq.remoting.protocol.header.QueryMessageRequestHeader;\nimport org.apache.rocketmq.remoting.protocol.header.QuerySubscriptionByConsumerRequestHeader;\nimport org.apache.rocketmq.remoting.protocol.header.QueryTopicConsumeByWhoRequestHeader;\nimport org.apache.rocketmq.remoting.protocol.header.QueryTopicsByConsumerRequestHeader;\nimport org.apache.rocketmq.remoting.protocol.header.RemoveBrokerRequestHeader;\nimport org.apache.rocketmq.remoting.protocol.header.ResetMasterFlushOffsetHeader;\nimport org.apache.rocketmq.remoting.protocol.header.ResetOffsetRequestHeader;\nimport org.apache.rocketmq.remoting.protocol.header.ResumeCheckHalfMessageRequestHeader;\nimport org.apache.rocketmq.remoting.protocol.header.SearchOffsetRequestHeader;\nimport org.apache.rocketmq.remoting.protocol.header.SearchOffsetResponseHeader;\nimport org.apache.rocketmq.remoting.protocol.header.SendMessageRequestHeader;\nimport org.apache.rocketmq.remoting.protocol.header.SendMessageRequestHeaderV2;\nimport org.apache.rocketmq.remoting.protocol.header.SendMessageResponseHeader;\nimport org.apache.rocketmq.remoting.protocol.header.UnregisterClientRequestHeader;\nimport org.apache.rocketmq.remoting.protocol.header.UpdateConsumerOffsetRequestHeader;\nimport org.apache.rocketmq.remoting.protocol.header.UpdateGlobalWhiteAddrsConfigRequestHeader;\nimport org.apache.rocketmq.remoting.protocol.header.UpdateGroupForbiddenRequestHeader;\nimport org.apache.rocketmq.remoting.protocol.header.ViewBrokerStatsDataRequestHeader;\nimport org.apache.rocketmq.remoting.protocol.header.ViewMessageRequestHeader;\nimport org.apache.rocketmq.remoting.protocol.header.controller.ElectMasterRequestHeader;\nimport org.apache.rocketmq.remoting.protocol.header.controller.ElectMasterResponseHeader;\nimport org.apache.rocketmq.remoting.protocol.header.controller.GetMetaDataResponseHeader;\nimport org.apache.rocketmq.remoting.protocol.header.controller.admin.CleanControllerBrokerDataRequestHeader;\nimport org.apache.rocketmq.remoting.protocol.header.namesrv.AddWritePermOfBrokerRequestHeader;\nimport org.apache.rocketmq.remoting.protocol.header.namesrv.AddWritePermOfBrokerResponseHeader;\nimport org.apache.rocketmq.remoting.protocol.header.namesrv.DeleteKVConfigRequestHeader;\nimport org.apache.rocketmq.remoting.protocol.header.namesrv.DeleteTopicFromNamesrvRequestHeader;\nimport org.apache.rocketmq.remoting.protocol.header.namesrv.GetKVConfigRequestHeader;\nimport org.apache.rocketmq.remoting.protocol.header.namesrv.GetKVConfigResponseHeader;\nimport org.apache.rocketmq.remoting.protocol.header.namesrv.GetKVListByNamespaceRequestHeader;\nimport org.apache.rocketmq.remoting.protocol.header.namesrv.GetRouteInfoRequestHeader;\nimport org.apache.rocketmq.remoting.protocol.header.namesrv.PutKVConfigRequestHeader;\nimport org.apache.rocketmq.remoting.protocol.header.namesrv.WipeWritePermOfBrokerRequestHeader;\nimport org.apache.rocketmq.remoting.protocol.header.namesrv.WipeWritePermOfBrokerResponseHeader;\nimport org.apache.rocketmq.remoting.protocol.heartbeat.HeartbeatData;\nimport org.apache.rocketmq.remoting.protocol.heartbeat.MessageModel;\nimport org.apache.rocketmq.remoting.protocol.heartbeat.SubscriptionData;\nimport org.apache.rocketmq.remoting.protocol.route.TopicRouteData;\nimport org.apache.rocketmq.remoting.protocol.statictopic.TopicConfigAndQueueMapping;\nimport org.apache.rocketmq.remoting.protocol.statictopic.TopicQueueMappingDetail;\nimport org.apache.rocketmq.remoting.protocol.subscription.GroupForbidden;\nimport org.apache.rocketmq.remoting.protocol.subscription.SubscriptionGroupConfig;\nimport org.apache.rocketmq.remoting.rpchook.DynamicalExtFieldRPCHook;\nimport org.apache.rocketmq.remoting.rpchook.StreamTypeRPCHook;\n\nimport static org.apache.rocketmq.remoting.protocol.RemotingSysResponseCode.SUCCESS;\n\npublic class MQClientAPIImpl implements NameServerUpdateCallback {\n    private final static Logger log = LoggerFactory.getLogger(MQClientAPIImpl.class);\n    private static boolean sendSmartMsg =\n        Boolean.parseBoolean(System.getProperty(\"org.apache.rocketmq.client.sendSmartMsg\", \"true\"));\n\n    static {\n        System.setProperty(RemotingCommand.REMOTING_VERSION_KEY, Integer.toString(MQVersion.CURRENT_VERSION));\n    }\n\n    private final RemotingClient remotingClient;\n    private final TopAddressing topAddressing;\n    private final ClientRemotingProcessor clientRemotingProcessor;\n    private String nameSrvAddr = null;\n    private ClientConfig clientConfig;\n\n    public MQClientAPIImpl(final NettyClientConfig nettyClientConfig,\n        final ClientRemotingProcessor clientRemotingProcessor,\n        RPCHook rpcHook, final ClientConfig clientConfig) {\n        this(nettyClientConfig, clientRemotingProcessor, rpcHook, clientConfig, null);\n    }\n\n    public MQClientAPIImpl(final NettyClientConfig nettyClientConfig,\n        final ClientRemotingProcessor clientRemotingProcessor,\n        RPCHook rpcHook, final ClientConfig clientConfig, final ChannelEventListener channelEventListener) {\n        this.clientConfig = clientConfig;\n        topAddressing = new DefaultTopAddressing(MixAll.getWSAddr(), clientConfig.getUnitName());\n        topAddressing.registerChangeCallBack(this);\n        this.remotingClient = new NettyRemotingClient(nettyClientConfig, channelEventListener);\n        this.clientRemotingProcessor = clientRemotingProcessor;\n\n        // Inject stream rpc hook first to make reserve field signature\n        if (clientConfig.isEnableStreamRequestType()) {\n            this.remotingClient.registerRPCHook(new StreamTypeRPCHook());\n        }\n        this.remotingClient.registerRPCHook(rpcHook);\n        this.remotingClient.registerRPCHook(new DynamicalExtFieldRPCHook());\n        this.remotingClient.registerProcessor(RequestCode.CHECK_TRANSACTION_STATE, this.clientRemotingProcessor, null);\n\n        this.remotingClient.registerProcessor(RequestCode.NOTIFY_CONSUMER_IDS_CHANGED, this.clientRemotingProcessor, null);\n\n        this.remotingClient.registerProcessor(RequestCode.RESET_CONSUMER_CLIENT_OFFSET, this.clientRemotingProcessor, null);\n\n        this.remotingClient.registerProcessor(RequestCode.GET_CONSUMER_STATUS_FROM_CLIENT, this.clientRemotingProcessor, null);\n\n        this.remotingClient.registerProcessor(RequestCode.GET_CONSUMER_RUNNING_INFO, this.clientRemotingProcessor, null);\n\n        this.remotingClient.registerProcessor(RequestCode.CONSUME_MESSAGE_DIRECTLY, this.clientRemotingProcessor, null);\n\n        this.remotingClient.registerProcessor(RequestCode.PUSH_REPLY_MESSAGE_TO_CLIENT, this.clientRemotingProcessor, null);\n    }\n\n    public List getNameServerAddressList() {\n        return this.remotingClient.getNameServerAddressList();\n    }\n\n    public RemotingClient getRemotingClient() {\n        return remotingClient;\n    }\n\n    public String fetchNameServerAddr() {\n        try {\n            String addrs = this.topAddressing.fetchNSAddr();\n            if (!UtilAll.isBlank(addrs)) {\n                if (!addrs.equals(this.nameSrvAddr)) {\n                    log.info(\"name server address changed, old=\" + this.nameSrvAddr + \", new=\" + addrs);\n                    this.updateNameServerAddressList(addrs);\n                    this.nameSrvAddr = addrs;\n                    return nameSrvAddr;\n                }\n            }\n        } catch (Exception e) {\n            log.error(\"fetchNameServerAddr Exception\", e);\n        }\n        return nameSrvAddr;\n    }\n\n    @Override\n    public String onNameServerAddressChange(String namesrvAddress) {\n        if (namesrvAddress != null) {\n            if (!namesrvAddress.equals(this.nameSrvAddr)) {\n                log.info(\"name server address changed, old=\" + this.nameSrvAddr + \", new=\" + namesrvAddress);\n                this.updateNameServerAddressList(namesrvAddress);\n                this.nameSrvAddr = namesrvAddress;\n                return nameSrvAddr;\n            }\n        }\n        return nameSrvAddr;\n    }\n\n    public void updateNameServerAddressList(final String addrs) {\n        String[] addrArray = addrs.split(\";\");\n        List list = Arrays.asList(addrArray);\n        this.remotingClient.updateNameServerAddressList(list);\n    }\n\n    public void start() {\n        this.remotingClient.start();\n    }\n\n    public void shutdown() {\n        this.remotingClient.shutdown();\n    }\n\n    public Set queryAssignment(final String addr, final String topic,\n        final String consumerGroup, final String clientId, final String strategyName,\n        final MessageModel messageModel, final long timeoutMillis)\n        throws RemotingException, MQBrokerException, InterruptedException {\n        QueryAssignmentRequestBody requestBody = new QueryAssignmentRequestBody();\n        requestBody.setTopic(topic);\n        requestBody.setConsumerGroup(consumerGroup);\n        requestBody.setClientId(clientId);\n        requestBody.setMessageModel(messageModel);\n        requestBody.setStrategyName(strategyName);\n\n        RemotingCommand request = RemotingCommand.createRequestCommand(RequestCode.QUERY_ASSIGNMENT, null);\n        request.setBody(requestBody.encode());\n\n        RemotingCommand response = this.remotingClient.invokeSync(MixAll.brokerVIPChannel(this.clientConfig.isVipChannelEnabled(), addr),\n            request, timeoutMillis);\n        switch (response.getCode()) {\n            case ResponseCode.SUCCESS: {\n                QueryAssignmentResponseBody queryAssignmentResponseBody = QueryAssignmentResponseBody.decode(response.getBody(), QueryAssignmentResponseBody.class);\n                return queryAssignmentResponseBody.getMessageQueueAssignments();\n            }\n            default:\n                break;\n        }\n\n        throw new MQBrokerException(response.getCode(), response.getRemark());\n    }\n\n    public void createSubscriptionGroup(final String addr, final SubscriptionGroupConfig config,\n        final long timeoutMillis) throws RemotingException, InterruptedException, MQClientException {\n        RemotingCommand request = RemotingCommand.createRequestCommand(RequestCode.UPDATE_AND_CREATE_SUBSCRIPTIONGROUP, null);\n\n        byte[] body = RemotingSerializable.encode(config);\n        request.setBody(body);\n\n        RemotingCommand response = this.remotingClient.invokeSync(MixAll.brokerVIPChannel(this.clientConfig.isVipChannelEnabled(), addr),\n            request, timeoutMillis);\n        assert response != null;\n        switch (response.getCode()) {\n            case ResponseCode.SUCCESS: {\n                return;\n            }\n            default:\n                break;\n        }\n\n        throw new MQClientException(response.getCode(), response.getRemark());\n\n    }\n\n    public void createTopic(final String addr, final String defaultTopic, final TopicConfig topicConfig,\n        final long timeoutMillis)\n        throws RemotingException, MQBrokerException, InterruptedException, MQClientException {\n        Validators.checkTopicConfig(topicConfig);\n\n        CreateTopicRequestHeader requestHeader = new CreateTopicRequestHeader();\n        requestHeader.setTopic(topicConfig.getTopicName());\n        requestHeader.setDefaultTopic(defaultTopic);\n        requestHeader.setReadQueueNums(topicConfig.getReadQueueNums());\n        requestHeader.setWriteQueueNums(topicConfig.getWriteQueueNums());\n        requestHeader.setPerm(topicConfig.getPerm());\n        requestHeader.setTopicFilterType(topicConfig.getTopicFilterType().name());\n        requestHeader.setTopicSysFlag(topicConfig.getTopicSysFlag());\n        requestHeader.setOrder(topicConfig.isOrder());\n        requestHeader.setAttributes(AttributeParser.parseToString(topicConfig.getAttributes()));\n\n        RemotingCommand request = RemotingCommand.createRequestCommand(RequestCode.UPDATE_AND_CREATE_TOPIC, requestHeader);\n\n        RemotingCommand response = this.remotingClient.invokeSync(MixAll.brokerVIPChannel(this.clientConfig.isVipChannelEnabled(), addr),\n            request, timeoutMillis);\n        assert response != null;\n        switch (response.getCode()) {\n            case ResponseCode.SUCCESS: {\n                return;\n            }\n            default:\n                break;\n        }\n\n        throw new MQClientException(response.getCode(), response.getRemark());\n    }\n\n    public void createPlainAccessConfig(final String addr, final PlainAccessConfig plainAccessConfig,\n        final long timeoutMillis)\n        throws RemotingException, InterruptedException, MQClientException {\n        CreateAccessConfigRequestHeader requestHeader = new CreateAccessConfigRequestHeader();\n        requestHeader.setAccessKey(plainAccessConfig.getAccessKey());\n        requestHeader.setSecretKey(plainAccessConfig.getSecretKey());\n        requestHeader.setAdmin(plainAccessConfig.isAdmin());\n        requestHeader.setDefaultGroupPerm(plainAccessConfig.getDefaultGroupPerm());\n        requestHeader.setDefaultTopicPerm(plainAccessConfig.getDefaultTopicPerm());\n        requestHeader.setWhiteRemoteAddress(plainAccessConfig.getWhiteRemoteAddress());\n        requestHeader.setTopicPerms(UtilAll.join(plainAccessConfig.getTopicPerms(), \",\"));\n        requestHeader.setGroupPerms(UtilAll.join(plainAccessConfig.getGroupPerms(), \",\"));\n\n        RemotingCommand request = RemotingCommand.createRequestCommand(RequestCode.UPDATE_AND_CREATE_ACL_CONFIG, requestHeader);\n\n        RemotingCommand response = this.remotingClient.invokeSync(MixAll.brokerVIPChannel(this.clientConfig.isVipChannelEnabled(), addr),\n            request, timeoutMillis);\n        assert response != null;\n        switch (response.getCode()) {\n            case ResponseCode.SUCCESS: {\n                return;\n            }\n            default:\n                break;\n        }\n\n        throw new MQClientException(response.getCode(), response.getRemark());\n    }\n\n    public void deleteAccessConfig(final String addr, final String accessKey, final long timeoutMillis)\n        throws RemotingException, InterruptedException, MQClientException {\n        DeleteAccessConfigRequestHeader requestHeader = new DeleteAccessConfigRequestHeader();\n        requestHeader.setAccessKey(accessKey);\n\n        RemotingCommand request = RemotingCommand.createRequestCommand(RequestCode.DELETE_ACL_CONFIG, requestHeader);\n\n        RemotingCommand response = this.remotingClient.invokeSync(MixAll.brokerVIPChannel(this.clientConfig.isVipChannelEnabled(), addr),\n            request, timeoutMillis);\n        assert response != null;\n        switch (response.getCode()) {\n            case ResponseCode.SUCCESS: {\n                return;\n            }\n            default:\n                break;\n        }\n\n        throw new MQClientException(response.getCode(), response.getRemark());\n    }\n\n    public void updateGlobalWhiteAddrsConfig(final String addr, final String globalWhiteAddrs, String aclFileFullPath,\n        final long timeoutMillis)\n        throws RemotingException, MQBrokerException, InterruptedException, MQClientException {\n        UpdateGlobalWhiteAddrsConfigRequestHeader requestHeader = new UpdateGlobalWhiteAddrsConfigRequestHeader();\n        requestHeader.setGlobalWhiteAddrs(globalWhiteAddrs);\n        requestHeader.setAclFileFullPath(aclFileFullPath);\n\n        RemotingCommand request = RemotingCommand.createRequestCommand(RequestCode.UPDATE_GLOBAL_WHITE_ADDRS_CONFIG, requestHeader);\n\n        RemotingCommand response = this.remotingClient.invokeSync(MixAll.brokerVIPChannel(this.clientConfig.isVipChannelEnabled(), addr),\n            request, timeoutMillis);\n        assert response != null;\n        switch (response.getCode()) {\n            case ResponseCode.SUCCESS: {\n                return;\n            }\n            default:\n                break;\n        }\n\n        throw new MQClientException(response.getCode(), response.getRemark());\n    }\n\n    public ClusterAclVersionInfo getBrokerClusterAclInfo(final String addr,\n        final long timeoutMillis) throws RemotingCommandException, InterruptedException, RemotingTimeoutException,\n        RemotingSendRequestException, RemotingConnectException, MQBrokerException {\n        RemotingCommand request = RemotingCommand.createRequestCommand(RequestCode.GET_BROKER_CLUSTER_ACL_INFO, null);\n\n        RemotingCommand response = this.remotingClient.invokeSync(MixAll.brokerVIPChannel(this.clientConfig.isVipChannelEnabled(), addr), request, timeoutMillis);\n        assert response != null;\n        switch (response.getCode()) {\n            case ResponseCode.SUCCESS: {\n                GetBrokerAclConfigResponseHeader responseHeader =\n                    (GetBrokerAclConfigResponseHeader) response.decodeCommandCustomHeader(GetBrokerAclConfigResponseHeader.class);\n\n                ClusterAclVersionInfo clusterAclVersionInfo = new ClusterAclVersionInfo();\n                clusterAclVersionInfo.setClusterName(responseHeader.getClusterName());\n                clusterAclVersionInfo.setBrokerName(responseHeader.getBrokerName());\n                clusterAclVersionInfo.setBrokerAddr(responseHeader.getBrokerAddr());\n                clusterAclVersionInfo.setAclConfigDataVersion(DataVersion.fromJson(responseHeader.getVersion(), DataVersion.class));\n                HashMap dataVersionMap = JSON.parseObject(responseHeader.getAllAclFileVersion(), HashMap.class);\n                Map allAclConfigDataVersion = new HashMap(dataVersionMap.size(), 1);\n                for (Map.Entry entry : dataVersionMap.entrySet()) {\n                    allAclConfigDataVersion.put(entry.getKey(), DataVersion.fromJson(JSON.toJSONString(entry.getValue()), DataVersion.class));\n                }\n                clusterAclVersionInfo.setAllAclConfigDataVersion(allAclConfigDataVersion);\n                return clusterAclVersionInfo;\n            }\n            default:\n                break;\n        }\n\n        throw new MQBrokerException(response.getCode(), response.getRemark(), addr);\n\n    }\n\n    public SendResult sendMessage(\n        final String addr,\n        final String brokerName,\n        final Message msg,\n        final SendMessageRequestHeader requestHeader,\n        final long timeoutMillis,\n        final CommunicationMode communicationMode,\n        final SendMessageContext context,\n        final DefaultMQProducerImpl producer\n    ) throws RemotingException, MQBrokerException, InterruptedException {\n        return sendMessage(addr, brokerName, msg, requestHeader, timeoutMillis, communicationMode, null, null, null, 0, context, producer);\n    }\n\n    public SendResult sendMessage(\n        final String addr,\n        final String brokerName,\n        final Message msg,\n        final SendMessageRequestHeader requestHeader,\n        final long timeoutMillis,\n        final CommunicationMode communicationMode,\n        final SendCallback sendCallback,\n        final TopicPublishInfo topicPublishInfo,\n        final MQClientInstance instance,\n        final int retryTimesWhenSendFailed,\n        final SendMessageContext context,\n        final DefaultMQProducerImpl producer\n    ) throws RemotingException, MQBrokerException, InterruptedException {\n        long beginStartTime = System.currentTimeMillis();\n        RemotingCommand request = null;\n        String msgType = msg.getProperty(MessageConst.PROPERTY_MESSAGE_TYPE);\n        boolean isReply = msgType != null && msgType.equals(MixAll.REPLY_MESSAGE_FLAG);\n        if (isReply) {\n            if (sendSmartMsg) {\n                SendMessageRequestHeaderV2 requestHeaderV2 = SendMessageRequestHeaderV2.createSendMessageRequestHeaderV2(requestHeader);\n                request = RemotingCommand.createRequestCommand(RequestCode.SEND_REPLY_MESSAGE_V2, requestHeaderV2);\n            } else {\n                request = RemotingCommand.createRequestCommand(RequestCode.SEND_REPLY_MESSAGE, requestHeader);\n            }\n        } else {\n            if (sendSmartMsg || msg instanceof MessageBatch) {\n                SendMessageRequestHeaderV2 requestHeaderV2 = SendMessageRequestHeaderV2.createSendMessageRequestHeaderV2(requestHeader);\n                request = RemotingCommand.createRequestCommand(msg instanceof MessageBatch ? RequestCode.SEND_BATCH_MESSAGE : RequestCode.SEND_MESSAGE_V2, requestHeaderV2);\n            } else {\n                request = RemotingCommand.createRequestCommand(RequestCode.SEND_MESSAGE, requestHeader);\n            }\n        }\n        request.setBody(msg.getBody());\n\n        switch (communicationMode) {\n            case ONEWAY:\n                this.remotingClient.invokeOneway(addr, request, timeoutMillis);\n                return null;\n            case ASYNC:\n                final AtomicInteger times = new AtomicInteger();\n                long costTimeAsync = System.currentTimeMillis() - beginStartTime;\n                if (timeoutMillis  extraInfoList\n    ) throws RemotingException, MQBrokerException, InterruptedException {\n        String brokerName = null;\n        Map batchAckMap = new HashMap();\n        for (String extraInfo : extraInfoList) {\n            String[] extraInfoData = ExtraInfoUtil.split(extraInfo);\n            if (brokerName == null) {\n                brokerName = ExtraInfoUtil.getBrokerName(extraInfoData);\n            }\n            String mergeKey = ExtraInfoUtil.getRetry(extraInfoData) + \"@\" +\n                ExtraInfoUtil.getQueueId(extraInfoData) + \"@\" +\n                ExtraInfoUtil.getCkQueueOffset(extraInfoData) + \"@\" +\n                ExtraInfoUtil.getPopTime(extraInfoData);\n            BatchAck bAck = batchAckMap.computeIfAbsent(mergeKey, k -> {\n                BatchAck newBatchAck = new BatchAck();\n                newBatchAck.setConsumerGroup(consumerGroup);\n                newBatchAck.setTopic(topic);\n                newBatchAck.setRetry(ExtraInfoUtil.getRetry(extraInfoData));\n                newBatchAck.setStartOffset(ExtraInfoUtil.getCkQueueOffset(extraInfoData));\n                newBatchAck.setQueueId(ExtraInfoUtil.getQueueId(extraInfoData));\n                newBatchAck.setReviveQueueId(ExtraInfoUtil.getReviveQid(extraInfoData));\n                newBatchAck.setPopTime(ExtraInfoUtil.getPopTime(extraInfoData));\n                newBatchAck.setInvisibleTime(ExtraInfoUtil.getInvisibleTime(extraInfoData));\n                newBatchAck.setBitSet(new BitSet());\n                return newBatchAck;\n            });\n            bAck.getBitSet().set((int) (ExtraInfoUtil.getQueueOffset(extraInfoData) - ExtraInfoUtil.getCkQueueOffset(extraInfoData)));\n        }\n\n        BatchAckMessageRequestBody requestBody = new BatchAckMessageRequestBody();\n        requestBody.setBrokerName(brokerName);\n        requestBody.setAcks(new ArrayList(batchAckMap.values()));\n        batchAckMessageAsync(addr, timeOut, ackCallback, requestBody);\n    }\n\n    public void batchAckMessageAsync(\n        final String addr,\n        final long timeOut,\n        final AckCallback ackCallback,\n        final BatchAckMessageRequestBody requestBody\n    ) throws RemotingException, MQBrokerException, InterruptedException {\n        ackMessageAsync(addr, timeOut, ackCallback, null, requestBody);\n    }\n\n    protected void ackMessageAsync(\n        final String addr,\n        final long timeOut,\n        final AckCallback ackCallback,\n        final AckMessageRequestHeader requestHeader,\n        final BatchAckMessageRequestBody requestBody\n    ) throws RemotingException, MQBrokerException, InterruptedException {\n        RemotingCommand request;\n        if (requestHeader != null) {\n            request = RemotingCommand.createRequestCommand(RequestCode.ACK_MESSAGE, requestHeader);\n        } else {\n            request = RemotingCommand.createRequestCommand(RequestCode.BATCH_ACK_MESSAGE, null);\n            if (requestBody != null) {\n                request.setBody(requestBody.encode());\n            }\n        }\n        this.remotingClient.invokeAsync(addr, request, timeOut, new InvokeCallback() {\n            @Override\n            public void operationComplete(ResponseFuture responseFuture) {\n\n            }\n\n            @Override\n            public void operationSucceed(RemotingCommand response) {\n                AckResult ackResult = new AckResult();\n                if (ResponseCode.SUCCESS == response.getCode()) {\n                    ackResult.setStatus(AckStatus.OK);\n                } else {\n                    ackResult.setStatus(AckStatus.NO_EXIST);\n                }\n                ackCallback.onSuccess(ackResult);\n            }\n\n            @Override\n            public void operationFail(Throwable throwable) {\n                ackCallback.onException(throwable);\n            }\n        });\n    }\n\n    public void changeInvisibleTimeAsync(//\n        final String brokerName,\n        final String addr, //\n        final ChangeInvisibleTimeRequestHeader requestHeader,//\n        final long timeoutMillis,\n        final AckCallback ackCallback\n    ) throws RemotingException, MQBrokerException, InterruptedException {\n        final RemotingCommand request = RemotingCommand.createRequestCommand(RequestCode.CHANGE_MESSAGE_INVISIBLETIME, requestHeader);\n        this.remotingClient.invokeAsync(addr, request, timeoutMillis, new InvokeCallback() {\n            @Override\n            public void operationComplete(ResponseFuture responseFuture) {\n\n            }\n\n            @Override\n            public void operationSucceed(RemotingCommand response) {\n                try {\n                    ChangeInvisibleTimeResponseHeader responseHeader = (ChangeInvisibleTimeResponseHeader) response.decodeCommandCustomHeader(ChangeInvisibleTimeResponseHeader.class);\n                    AckResult ackResult = new AckResult();\n                    if (ResponseCode.SUCCESS == response.getCode()) {\n                        ackResult.setStatus(AckStatus.OK);\n                        ackResult.setPopTime(responseHeader.getPopTime());\n                        ackResult.setExtraInfo(ExtraInfoUtil\n                            .buildExtraInfo(requestHeader.getOffset(), responseHeader.getPopTime(), responseHeader.getInvisibleTime(),\n                                responseHeader.getReviveQid(), requestHeader.getTopic(), brokerName, requestHeader.getQueueId()) + MessageConst.KEY_SEPARATOR\n                            + requestHeader.getOffset());\n                    } else {\n                        ackResult.setStatus(AckStatus.NO_EXIST);\n                    }\n                    ackCallback.onSuccess(ackResult);\n                } catch (Exception e) {\n                    ackCallback.onException(e);\n                }\n            }\n\n            @Override\n            public void operationFail(Throwable throwable) {\n                ackCallback.onException(throwable);\n            }\n        });\n    }\n\n    private void pullMessageAsync(\n        final String addr,\n        final RemotingCommand request,\n        final long timeoutMillis,\n        final PullCallback pullCallback\n    ) throws RemotingException, InterruptedException {\n        this.remotingClient.invokeAsync(addr, request, timeoutMillis, new InvokeCallback() {\n            @Override\n            public void operationComplete(ResponseFuture responseFuture) {\n\n            }\n\n            @Override\n            public void operationSucceed(RemotingCommand response) {\n                try {\n                    PullResult pullResult = MQClientAPIImpl.this.processPullResponse(response, addr);\n                    pullCallback.onSuccess(pullResult);\n                } catch (Exception e) {\n                    pullCallback.onException(e);\n                }\n            }\n\n            @Override\n            public void operationFail(Throwable throwable) {\n                pullCallback.onException(throwable);\n            }\n        });\n    }\n\n    private PullResult pullMessageSync(\n        final String addr,\n        final RemotingCommand request,\n        final long timeoutMillis\n    ) throws RemotingException, InterruptedException, MQBrokerException {\n        RemotingCommand response = this.remotingClient.invokeSync(addr, request, timeoutMillis);\n        assert response != null;\n        return this.processPullResponse(response, addr);\n    }\n\n    private PullResult processPullResponse(\n        final RemotingCommand response,\n        final String addr) throws MQBrokerException, RemotingCommandException {\n        PullStatus pullStatus = PullStatus.NO_NEW_MSG;\n        switch (response.getCode()) {\n            case ResponseCode.SUCCESS:\n                pullStatus = PullStatus.FOUND;\n                break;\n            case ResponseCode.PULL_NOT_FOUND:\n                pullStatus = PullStatus.NO_NEW_MSG;\n                break;\n            case ResponseCode.PULL_RETRY_IMMEDIATELY:\n                pullStatus = PullStatus.NO_MATCHED_MSG;\n                break;\n            case ResponseCode.PULL_OFFSET_MOVED:\n                pullStatus = PullStatus.OFFSET_ILLEGAL;\n                break;\n\n            default:\n                throw new MQBrokerException(response.getCode(), response.getRemark(), addr);\n        }\n\n        PullMessageResponseHeader responseHeader =\n            (PullMessageResponseHeader) response.decodeCommandCustomHeader(PullMessageResponseHeader.class);\n\n        return new PullResultExt(pullStatus, responseHeader.getNextBeginOffset(), responseHeader.getMinOffset(),\n            responseHeader.getMaxOffset(), null, responseHeader.getSuggestWhichBrokerId(), response.getBody(), responseHeader.getOffsetDelta());\n    }\n\n    private PopResult processPopResponse(final String brokerName, final RemotingCommand response, String topic,\n        CommandCustomHeader requestHeader) throws MQBrokerException, RemotingCommandException {\n        PopStatus popStatus = PopStatus.NO_NEW_MSG;\n        List msgFoundList = null;\n        switch (response.getCode()) {\n            case ResponseCode.SUCCESS:\n                popStatus = PopStatus.FOUND;\n                ByteBuffer byteBuffer = ByteBuffer.wrap(response.getBody());\n                msgFoundList = MessageDecoder.decodesBatch(\n                    byteBuffer,\n                    clientConfig.isDecodeReadBody(),\n                    clientConfig.isDecodeDecompressBody(),\n                    true);\n                break;\n            case ResponseCode.POLLING_FULL:\n                popStatus = PopStatus.POLLING_FULL;\n                break;\n            case ResponseCode.POLLING_TIMEOUT:\n                popStatus = PopStatus.POLLING_NOT_FOUND;\n                break;\n            case ResponseCode.PULL_NOT_FOUND:\n                popStatus = PopStatus.POLLING_NOT_FOUND;\n                break;\n            default:\n                throw new MQBrokerException(response.getCode(), response.getRemark());\n        }\n\n        PopResult popResult = new PopResult(popStatus, msgFoundList);\n        PopMessageResponseHeader responseHeader = (PopMessageResponseHeader) response.decodeCommandCustomHeader(PopMessageResponseHeader.class);\n        popResult.setRestNum(responseHeader.getRestNum());\n        if (popStatus != PopStatus.FOUND) {\n            return popResult;\n        }\n        // it is a pop command if pop time greater than 0, we should set the check point info to extraInfo field\n        Map startOffsetInfo = null;\n        Map> msgOffsetInfo = null;\n        Map orderCountInfo = null;\n        if (requestHeader instanceof PopMessageRequestHeader) {\n            popResult.setInvisibleTime(responseHeader.getInvisibleTime());\n            popResult.setPopTime(responseHeader.getPopTime());\n            startOffsetInfo = ExtraInfoUtil.parseStartOffsetInfo(responseHeader.getStartOffsetInfo());\n            msgOffsetInfo = ExtraInfoUtil.parseMsgOffsetInfo(responseHeader.getMsgOffsetInfo());\n            orderCountInfo = ExtraInfoUtil.parseOrderCountInfo(responseHeader.getOrderCountInfo());\n        }\n        Map/*msg queueOffset*/> sortMap\n            = buildQueueOffsetSortedMap(topic, msgFoundList);\n        Map map = new HashMap(5);\n        for (MessageExt messageExt : msgFoundList) {\n            if (requestHeader instanceof PopMessageRequestHeader) {\n                if (startOffsetInfo == null) {\n                    // we should set the check point info to extraInfo field , if the command is popMsg\n                    // find pop ck offset\n                    String key = messageExt.getTopic() + messageExt.getQueueId();\n                    if (!map.containsKey(messageExt.getTopic() + messageExt.getQueueId())) {\n                        map.put(key, ExtraInfoUtil.buildExtraInfo(messageExt.getQueueOffset(), responseHeader.getPopTime(), responseHeader.getInvisibleTime(), responseHeader.getReviveQid(),\n                            messageExt.getTopic(), brokerName, messageExt.getQueueId()));\n\n                    }\n                    messageExt.getProperties().put(MessageConst.PROPERTY_POP_CK, map.get(key) + MessageConst.KEY_SEPARATOR + messageExt.getQueueOffset());\n                } else {\n                    if (messageExt.getProperty(MessageConst.PROPERTY_POP_CK) == null) {\n                        final String queueIdKey;\n                        final String queueOffsetKey;\n                        final int index;\n                        final Long msgQueueOffset;\n                        if (MixAll.isLmq(topic) && messageExt.getReconsumeTimes() == 0 && StringUtils.isNotEmpty(\n                            messageExt.getProperty(MessageConst.PROPERTY_INNER_MULTI_DISPATCH))) {\n                            // process LMQ, LMQ topic has only 1 queue, which queue id is 0\n                            queueIdKey = ExtraInfoUtil.getStartOffsetInfoMapKey(topic, MixAll.LMQ_QUEUE_ID);\n                            queueOffsetKey = ExtraInfoUtil.getQueueOffsetMapKey(topic, MixAll.LMQ_QUEUE_ID, Long.parseLong(\n                                messageExt.getProperty(MessageConst.PROPERTY_INNER_MULTI_QUEUE_OFFSET)));\n                            index = sortMap.get(queueIdKey).indexOf(\n                                Long.parseLong(messageExt.getProperty(MessageConst.PROPERTY_INNER_MULTI_QUEUE_OFFSET)));\n                            msgQueueOffset = msgOffsetInfo.get(queueIdKey).get(index);\n                            if (msgQueueOffset != Long.parseLong(\n                                messageExt.getProperty(MessageConst.PROPERTY_INNER_MULTI_QUEUE_OFFSET))) {\n                                log.warn(\"Queue offset[%d] of msg is strange, not equal to the stored in msg, %s\",\n                                    msgQueueOffset, messageExt);\n                            }\n                            messageExt.getProperties().put(MessageConst.PROPERTY_POP_CK,\n                                ExtraInfoUtil.buildExtraInfo(startOffsetInfo.get(queueIdKey), responseHeader.getPopTime(), responseHeader.getInvisibleTime(),\n                                    responseHeader.getReviveQid(), topic, brokerName, 0, msgQueueOffset)\n                            );\n                        } else {\n                            queueIdKey = ExtraInfoUtil.getStartOffsetInfoMapKey(messageExt.getTopic(), messageExt.getQueueId());\n                            queueOffsetKey = ExtraInfoUtil.getQueueOffsetMapKey(messageExt.getTopic(), messageExt.getQueueId(), messageExt.getQueueOffset());\n                            index = sortMap.get(queueIdKey).indexOf(messageExt.getQueueOffset());\n                            msgQueueOffset = msgOffsetInfo.get(queueIdKey).get(index);\n                            if (msgQueueOffset != messageExt.getQueueOffset()) {\n                                log.warn(\"Queue offset[%d] of msg is strange, not equal to the stored in msg, %s\", msgQueueOffset, messageExt);\n                            }\n                            messageExt.getProperties().put(MessageConst.PROPERTY_POP_CK,\n                                ExtraInfoUtil.buildExtraInfo(startOffsetInfo.get(queueIdKey), responseHeader.getPopTime(), responseHeader.getInvisibleTime(),\n                                    responseHeader.getReviveQid(), messageExt.getTopic(), brokerName, messageExt.getQueueId(), msgQueueOffset)\n                            );\n                        }\n                        if (((PopMessageRequestHeader) requestHeader).isOrder() && orderCountInfo != null) {\n                            Integer count = orderCountInfo.get(queueOffsetKey);\n                            if (count == null) {\n                                count = orderCountInfo.get(queueIdKey);\n                            }\n                            if (count != null && count > 0) {\n                                messageExt.setReconsumeTimes(count);\n                            }\n                        }\n                    }\n                }\n                messageExt.getProperties().computeIfAbsent(\n                    MessageConst.PROPERTY_FIRST_POP_TIME, k -> String.valueOf(responseHeader.getPopTime()));\n            }\n            messageExt.setBrokerName(brokerName);\n            messageExt.setTopic(NamespaceUtil.withoutNamespace(topic, this.clientConfig.getNamespace()));\n        }\n        return popResult;\n    }\n\n    /**\n     * Build queue offset sorted map\n     *\n     * @param topic pop consumer topic\n     * @param msgFoundList popped message list\n     * @return sorted map, key is topicMark@queueId, value is sorted msg queueOffset list\n     */\n    private static Map> buildQueueOffsetSortedMap(String topic, List msgFoundList) {\n        Map/*msg queueOffset*/> sortMap = new HashMap(16);\n        for (MessageExt messageExt : msgFoundList) {\n            final String key;\n            if (MixAll.isLmq(topic) && messageExt.getReconsumeTimes() == 0\n                && StringUtils.isNotEmpty(messageExt.getProperty(MessageConst.PROPERTY_INNER_MULTI_DISPATCH))) {\n                // process LMQ, LMQ topic has only 1 queue, which queue id is 0\n                key = ExtraInfoUtil.getStartOffsetInfoMapKey(\n                    messageExt.getProperty(MessageConst.PROPERTY_INNER_MULTI_DISPATCH), 0);\n                if (!sortMap.containsKey(key)) {\n                    sortMap.put(key, new ArrayList(4));\n                }\n                sortMap.get(key).add(\n                    Long.parseLong(messageExt.getProperty(MessageConst.PROPERTY_INNER_MULTI_QUEUE_OFFSET)));\n                continue;\n            }\n            // Value of POP_CK is used to determine whether it is a pop retry,\n            // cause topic could be rewritten by broker.\n            key = ExtraInfoUtil.getStartOffsetInfoMapKey(messageExt.getTopic(),\n                messageExt.getProperty(MessageConst.PROPERTY_POP_CK), messageExt.getQueueId());\n            if (!sortMap.containsKey(key)) {\n                sortMap.put(key, new ArrayList(4));\n            }\n            sortMap.get(key).add(messageExt.getQueueOffset());\n        }\n        return sortMap;\n    }\n\n    public MessageExt viewMessage(final String addr, final long phyoffset, final long timeoutMillis)\n        throws RemotingException, MQBrokerException, InterruptedException {\n        ViewMessageRequestHeader requestHeader = new ViewMessageRequestHeader();\n        requestHeader.setOffset(phyoffset);\n        RemotingCommand request = RemotingCommand.createRequestCommand(RequestCode.VIEW_MESSAGE_BY_ID, requestHeader);\n\n        RemotingCommand response = this.remotingClient.invokeSync(MixAll.brokerVIPChannel(this.clientConfig.isVipChannelEnabled(), addr),\n            request, timeoutMillis);\n        assert response != null;\n        switch (response.getCode()) {\n            case ResponseCode.SUCCESS: {\n                ByteBuffer byteBuffer = ByteBuffer.wrap(response.getBody());\n                MessageExt messageExt = MessageDecoder.clientDecode(byteBuffer, true);\n                //If namespace not null , reset Topic without namespace.\n                if (StringUtils.isNotEmpty(this.clientConfig.getNamespace())) {\n                    messageExt.setTopic(NamespaceUtil.withoutNamespace(messageExt.getTopic(), this.clientConfig.getNamespace()));\n                }\n                return messageExt;\n            }\n            default:\n                break;\n        }\n\n        throw new MQBrokerException(response.getCode(), response.getRemark(), addr);\n    }\n\n    @Deprecated\n    public long searchOffset(final String addr, final String topic, final int queueId, final long timestamp,\n        final long timeoutMillis)\n        throws RemotingException, MQBrokerException, InterruptedException {\n        SearchOffsetRequestHeader requestHeader = new SearchOffsetRequestHeader();\n        requestHeader.setTopic(topic);\n        requestHeader.setQueueId(queueId);\n        requestHeader.setTimestamp(timestamp);\n        RemotingCommand request = RemotingCommand.createRequestCommand(RequestCode.SEARCH_OFFSET_BY_TIMESTAMP, requestHeader);\n\n        RemotingCommand response = this.remotingClient.invokeSync(MixAll.brokerVIPChannel(this.clientConfig.isVipChannelEnabled(), addr),\n            request, timeoutMillis);\n        assert response != null;\n        switch (response.getCode()) {\n            case ResponseCode.SUCCESS: {\n                SearchOffsetResponseHeader responseHeader =\n                    (SearchOffsetResponseHeader) response.decodeCommandCustomHeader(SearchOffsetResponseHeader.class);\n                return responseHeader.getOffset();\n            }\n            default:\n                break;\n        }\n\n        throw new MQBrokerException(response.getCode(), response.getRemark(), addr);\n    }\n\n    public long searchOffset(final String addr, final MessageQueue messageQueue, final long timestamp,\n        final long timeoutMillis)\n        throws RemotingException, MQBrokerException, InterruptedException {\n        // default return lower boundary offset when there are more than one offsets.\n        return searchOffset(addr, messageQueue, timestamp, BoundaryType.LOWER, timeoutMillis);\n    }\n\n    public long searchOffset(final String addr, final MessageQueue messageQueue, final long timestamp,\n        final BoundaryType boundaryType, final long timeoutMillis)\n        throws RemotingException, MQBrokerException, InterruptedException {\n        SearchOffsetRequestHeader requestHeader = new SearchOffsetRequestHeader();\n        requestHeader.setTopic(messageQueue.getTopic());\n        requestHeader.setQueueId(messageQueue.getQueueId());\n        requestHeader.setBname(messageQueue.getBrokerName());\n        requestHeader.setTimestamp(timestamp);\n        requestHeader.setBoundaryType(boundaryType);\n        RemotingCommand request = RemotingCommand.createRequestCommand(RequestCode.SEARCH_OFFSET_BY_TIMESTAMP, requestHeader);\n        RemotingCommand response = this.remotingClient.invokeSync(MixAll.brokerVIPChannel(this.clientConfig.isVipChannelEnabled(), addr),\n            request, timeoutMillis);\n        assert response != null;\n        switch (response.getCode()) {\n            case ResponseCode.SUCCESS: {\n                SearchOffsetResponseHeader responseHeader =\n                    (SearchOffsetResponseHeader) response.decodeCommandCustomHeader(SearchOffsetResponseHeader.class);\n                return responseHeader.getOffset();\n            }\n            default:\n                break;\n        }\n\n        throw new MQBrokerException(response.getCode(), response.getRemark(), addr);\n    }\n\n    public long getMaxOffset(final String addr, final MessageQueue messageQueue, final long timeoutMillis)\n        throws RemotingException, MQBrokerException, InterruptedException {\n        GetMaxOffsetRequestHeader requestHeader = new GetMaxOffsetRequestHeader();\n        requestHeader.setTopic(messageQueue.getTopic());\n        requestHeader.setQueueId(messageQueue.getQueueId());\n        requestHeader.setBname(messageQueue.getBrokerName());\n        RemotingCommand request = RemotingCommand.createRequestCommand(RequestCode.GET_MAX_OFFSET, requestHeader);\n\n        RemotingCommand response = this.remotingClient.invokeSync(MixAll.brokerVIPChannel(this.clientConfig.isVipChannelEnabled(), addr),\n            request, timeoutMillis);\n        assert response != null;\n        switch (response.getCode()) {\n            case ResponseCode.SUCCESS: {\n                GetMaxOffsetResponseHeader responseHeader =\n                    (GetMaxOffsetResponseHeader) response.decodeCommandCustomHeader(GetMaxOffsetResponseHeader.class);\n\n                return responseHeader.getOffset();\n            }\n            default:\n                break;\n        }\n\n        throw new MQBrokerException(response.getCode(), response.getRemark(), addr);\n    }\n\n    public List getConsumerIdListByGroup(\n        final String addr,\n        final String consumerGroup,\n        final long timeoutMillis) throws RemotingConnectException, RemotingSendRequestException, RemotingTimeoutException,\n        MQBrokerException, InterruptedException {\n        GetConsumerListByGroupRequestHeader requestHeader = new GetConsumerListByGroupRequestHeader();\n        requestHeader.setConsumerGroup(consumerGroup);\n        RemotingCommand request = RemotingCommand.createRequestCommand(RequestCode.GET_CONSUMER_LIST_BY_GROUP, requestHeader);\n\n        RemotingCommand response = this.remotingClient.invokeSync(MixAll.brokerVIPChannel(this.clientConfig.isVipChannelEnabled(), addr),\n            request, timeoutMillis);\n        assert response != null;\n        switch (response.getCode()) {\n            case ResponseCode.SUCCESS: {\n                if (response.getBody() != null) {\n                    GetConsumerListByGroupResponseBody body =\n                        GetConsumerListByGroupResponseBody.decode(response.getBody(), GetConsumerListByGroupResponseBody.class);\n                    return body.getConsumerIdList();\n                }\n            }\n            default:\n                break;\n        }\n\n        throw new MQBrokerException(response.getCode(), response.getRemark(), addr);\n    }\n\n    public long getMinOffset(final String addr, final MessageQueue messageQueue, final long timeoutMillis)\n        throws RemotingException, MQBrokerException, InterruptedException {\n        GetMinOffsetRequestHeader requestHeader = new GetMinOffsetRequestHeader();\n        requestHeader.setTopic(messageQueue.getTopic());\n        requestHeader.setQueueId(messageQueue.getQueueId());\n        requestHeader.setBname(messageQueue.getBrokerName());\n        RemotingCommand request = RemotingCommand.createRequestCommand(RequestCode.GET_MIN_OFFSET, requestHeader);\n\n        RemotingCommand response = this.remotingClient.invokeSync(MixAll.brokerVIPChannel(this.clientConfig.isVipChannelEnabled(), addr),\n            request, timeoutMillis);\n        assert response != null;\n        switch (response.getCode()) {\n            case ResponseCode.SUCCESS: {\n                GetMinOffsetResponseHeader responseHeader =\n                    (GetMinOffsetResponseHeader) response.decodeCommandCustomHeader(GetMinOffsetResponseHeader.class);\n\n                return responseHeader.getOffset();\n            }\n            default:\n                break;\n        }\n\n        throw new MQBrokerException(response.getCode(), response.getRemark(), addr);\n    }\n\n    public long getEarliestMsgStoretime(final String addr, final MessageQueue mq, final long timeoutMillis)\n        throws RemotingException, MQBrokerException, InterruptedException {\n        GetEarliestMsgStoretimeRequestHeader requestHeader = new GetEarliestMsgStoretimeRequestHeader();\n        requestHeader.setTopic(mq.getTopic());\n        requestHeader.setQueueId(mq.getQueueId());\n        requestHeader.setBname(mq.getBrokerName());\n        RemotingCommand request = RemotingCommand.createRequestCommand(RequestCode.GET_EARLIEST_MSG_STORETIME, requestHeader);\n\n        RemotingCommand response = this.remotingClient.invokeSync(MixAll.brokerVIPChannel(this.clientConfig.isVipChannelEnabled(), addr),\n            request, timeoutMillis);\n        assert response != null;\n        switch (response.getCode()) {\n            case ResponseCode.SUCCESS: {\n                GetEarliestMsgStoretimeResponseHeader responseHeader =\n                    (GetEarliestMsgStoretimeResponseHeader) response.decodeCommandCustomHeader(GetEarliestMsgStoretimeResponseHeader.class);\n\n                return responseHeader.getTimestamp();\n            }\n            default:\n                break;\n        }\n\n        throw new MQBrokerException(response.getCode(), response.getRemark(), addr);\n    }\n\n    public long queryConsumerOffset(\n        final String addr,\n        final QueryConsumerOffsetRequestHeader requestHeader,\n        final long timeoutMillis\n    ) throws RemotingException, MQBrokerException, InterruptedException {\n        RemotingCommand request = RemotingCommand.createRequestCommand(RequestCode.QUERY_CONSUMER_OFFSET, requestHeader);\n\n        RemotingCommand response = this.remotingClient.invokeSync(MixAll.brokerVIPChannel(this.clientConfig.isVipChannelEnabled(), addr),\n            request, timeoutMillis);\n        assert response != null;\n        switch (response.getCode()) {\n            case ResponseCode.SUCCESS: {\n                QueryConsumerOffsetResponseHeader responseHeader =\n                    (QueryConsumerOffsetResponseHeader) response.decodeCommandCustomHeader(QueryConsumerOffsetResponseHeader.class);\n                return responseHeader.getOffset();\n            }\n            case ResponseCode.QUERY_NOT_FOUND: {\n                throw new OffsetNotFoundException(response.getCode(), response.getRemark(), addr);\n            }\n            default:\n                break;\n        }\n\n        throw new MQBrokerException(response.getCode(), response.getRemark(), addr);\n    }\n\n    public void updateConsumerOffset(\n        final String addr,\n        final UpdateConsumerOffsetRequestHeader requestHeader,\n        final long timeoutMillis\n    ) throws RemotingException, MQBrokerException, InterruptedException {\n        RemotingCommand request = RemotingCommand.createRequestCommand(RequestCode.UPDATE_CONSUMER_OFFSET, requestHeader);\n\n        RemotingCommand response = this.remotingClient.invokeSync(MixAll.brokerVIPChannel(this.clientConfig.isVipChannelEnabled(), addr),\n            request, timeoutMillis);\n        assert response != null;\n        switch (response.getCode()) {\n            case ResponseCode.SUCCESS: {\n                return;\n            }\n            default:\n                break;\n        }\n\n        throw new MQBrokerException(response.getCode(), response.getRemark(), addr);\n    }\n\n    public void updateConsumerOffsetOneway(\n        final String addr,\n        final UpdateConsumerOffsetRequestHeader requestHeader,\n        final long timeoutMillis\n    ) throws RemotingConnectException, RemotingTooMuchRequestException, RemotingTimeoutException, RemotingSendRequestException,\n        InterruptedException {\n        RemotingCommand request = RemotingCommand.createRequestCommand(RequestCode.UPDATE_CONSUMER_OFFSET, requestHeader);\n\n        this.remotingClient.invokeOneway(MixAll.brokerVIPChannel(this.clientConfig.isVipChannelEnabled(), addr), request, timeoutMillis);\n    }\n\n    public int sendHeartbeat(\n        final String addr,\n        final HeartbeatData heartbeatData,\n        final long timeoutMillis\n    ) throws RemotingException, MQBrokerException, InterruptedException {\n        RemotingCommand request = RemotingCommand.createRequestCommand(RequestCode.HEART_BEAT, null);\n        request.setLanguage(clientConfig.getLanguage());\n        request.setBody(heartbeatData.encode());\n        RemotingCommand response = this.remotingClient.invokeSync(addr, request, timeoutMillis);\n        assert response != null;\n        switch (response.getCode()) {\n            case ResponseCode.SUCCESS: {\n                return response.getVersion();\n            }\n            default:\n                break;\n        }\n\n        throw new MQBrokerException(response.getCode(), response.getRemark(), addr);\n    }\n\n    public HeartbeatV2Result sendHeartbeatV2(\n        final String addr,\n        final HeartbeatData heartbeatData,\n        final long timeoutMillis\n    ) throws RemotingException, MQBrokerException, InterruptedException {\n        RemotingCommand request = RemotingCommand.createRequestCommand(RequestCode.HEART_BEAT, null);\n        request.setLanguage(clientConfig.getLanguage());\n        request.setBody(heartbeatData.encode());\n        RemotingCommand response = this.remotingClient.invokeSync(addr, request, timeoutMillis);\n        assert response != null;\n        switch (response.getCode()) {\n            case ResponseCode.SUCCESS: {\n                if (response.getExtFields() != null) {\n                    return new HeartbeatV2Result(response.getVersion(), Boolean.parseBoolean(response.getExtFields().get(MixAll.IS_SUB_CHANGE)), Boolean.parseBoolean(response.getExtFields().get(MixAll.IS_SUPPORT_HEART_BEAT_V2)));\n                }\n                return new HeartbeatV2Result(response.getVersion(), false, false);\n            }\n            default:\n                break;\n        }\n\n        throw new MQBrokerException(response.getCode(), response.getRemark());\n    }\n\n    public void unregisterClient(\n        final String addr,\n        final String clientID,\n        final String producerGroup,\n        final String consumerGroup,\n        final long timeoutMillis\n    ) throws RemotingException, MQBrokerException, InterruptedException {\n        final UnregisterClientRequestHeader requestHeader = new UnregisterClientRequestHeader();\n        requestHeader.setClientID(clientID);\n        requestHeader.setProducerGroup(producerGroup);\n        requestHeader.setConsumerGroup(consumerGroup);\n        RemotingCommand request = RemotingCommand.createRequestCommand(RequestCode.UNREGISTER_CLIENT, requestHeader);\n\n        RemotingCommand response = this.remotingClient.invokeSync(addr, request, timeoutMillis);\n        assert response != null;\n        switch (response.getCode()) {\n            case ResponseCode.SUCCESS: {\n                return;\n            }\n            default:\n                break;\n        }\n\n        throw new MQBrokerException(response.getCode(), response.getRemark(), addr);\n    }\n\n    public void endTransactionOneway(\n        final String addr,\n        final EndTransactionRequestHeader requestHeader,\n        final String remark,\n        final long timeoutMillis\n    ) throws RemotingException, InterruptedException {\n        RemotingCommand request = RemotingCommand.createRequestCommand(RequestCode.END_TRANSACTION, requestHeader);\n\n        request.setRemark(remark);\n        this.remotingClient.invokeOneway(addr, request, timeoutMillis);\n    }\n\n    public void queryMessage(\n        final String addr,\n        final QueryMessageRequestHeader requestHeader,\n        final long timeoutMillis,\n        final InvokeCallback invokeCallback,\n        final Boolean isUnqiueKey\n    ) throws RemotingException, MQBrokerException, InterruptedException {\n        RemotingCommand request = RemotingCommand.createRequestCommand(RequestCode.QUERY_MESSAGE, requestHeader);\n        request.addExtField(MixAll.UNIQUE_MSG_QUERY_FLAG, isUnqiueKey.toString());\n        this.remotingClient.invokeAsync(MixAll.brokerVIPChannel(this.clientConfig.isVipChannelEnabled(), addr), request, timeoutMillis,\n            invokeCallback);\n    }\n\n    public boolean registerClient(final String addr, final HeartbeatData heartbeat, final long timeoutMillis)\n        throws RemotingException, InterruptedException {\n        RemotingCommand request = RemotingCommand.createRequestCommand(RequestCode.HEART_BEAT, null);\n\n        request.setBody(heartbeat.encode());\n        RemotingCommand response = this.remotingClient.invokeSync(addr, request, timeoutMillis);\n        return response.getCode() == ResponseCode.SUCCESS;\n    }\n\n    public void consumerSendMessageBack(\n        final String addr,\n        final String brokerName,\n        final MessageExt msg,\n        final String consumerGroup,\n        final int delayLevel,\n        final long timeoutMillis,\n        final int maxConsumeRetryTimes\n    ) throws RemotingException, MQBrokerException, InterruptedException {\n        ConsumerSendMsgBackRequestHeader requestHeader = new ConsumerSendMsgBackRequestHeader();\n        RemotingCommand request = RemotingCommand.createRequestCommand(RequestCode.CONSUMER_SEND_MSG_BACK, requestHeader);\n\n        requestHeader.setGroup(consumerGroup);\n        requestHeader.setOriginTopic(msg.getTopic());\n        requestHeader.setOffset(msg.getCommitLogOffset());\n        requestHeader.setDelayLevel(delayLevel);\n        requestHeader.setOriginMsgId(msg.getMsgId());\n        requestHeader.setMaxReconsumeTimes(maxConsumeRetryTimes);\n        requestHeader.setBname(brokerName);\n\n        RemotingCommand response = this.remotingClient.invokeSync(MixAll.brokerVIPChannel(this.clientConfig.isVipChannelEnabled(), addr),\n            request, timeoutMillis);\n        assert response != null;\n        switch (response.getCode()) {\n            case ResponseCode.SUCCESS: {\n                return;\n            }\n            default:\n                break;\n        }\n\n        throw new MQBrokerException(response.getCode(), response.getRemark(), addr);\n    }\n\n    public Set lockBatchMQ(\n        final String addr,\n        final LockBatchRequestBody requestBody,\n        final long timeoutMillis) throws RemotingException, MQBrokerException, InterruptedException {\n        RemotingCommand request = RemotingCommand.createRequestCommand(RequestCode.LOCK_BATCH_MQ, null);\n\n        request.setBody(requestBody.encode());\n        RemotingCommand response = this.remotingClient.invokeSync(MixAll.brokerVIPChannel(this.clientConfig.isVipChannelEnabled(), addr),\n            request, timeoutMillis);\n        switch (response.getCode()) {\n            case ResponseCode.SUCCESS: {\n                LockBatchResponseBody responseBody = LockBatchResponseBody.decode(response.getBody(), LockBatchResponseBody.class);\n                Set messageQueues = responseBody.getLockOKMQSet();\n                return messageQueues;\n            }\n            default:\n                break;\n        }\n\n        throw new MQBrokerException(response.getCode(), response.getRemark(), addr);\n    }\n\n    public void unlockBatchMQ(\n        final String addr,\n        final UnlockBatchRequestBody requestBody,\n        final long timeoutMillis,\n        final boolean oneway\n    ) throws RemotingException, MQBrokerException, InterruptedException {\n        RemotingCommand request = RemotingCommand.createRequestCommand(RequestCode.UNLOCK_BATCH_MQ, null);\n\n        request.setBody(requestBody.encode());\n\n        if (oneway) {\n            this.remotingClient.invokeOneway(addr, request, timeoutMillis);\n        } else {\n            RemotingCommand response = this.remotingClient\n                .invokeSync(MixAll.brokerVIPChannel(this.clientConfig.isVipChannelEnabled(), addr), request, timeoutMillis);\n            switch (response.getCode()) {\n                case ResponseCode.SUCCESS: {\n                    return;\n                }\n                default:\n                    break;\n            }\n\n            throw new MQBrokerException(response.getCode(), response.getRemark(), addr);\n        }\n    }\n\n    public TopicStatsTable getTopicStatsInfo(final String addr, final String topic,\n        final long timeoutMillis) throws InterruptedException,\n        RemotingTimeoutException, RemotingSendRequestException, RemotingConnectException, MQBrokerException {\n        GetTopicStatsInfoRequestHeader requestHeader = new GetTopicStatsInfoRequestHeader();\n        requestHeader.setTopic(topic);\n\n        RemotingCommand request = RemotingCommand.createRequestCommand(RequestCode.GET_TOPIC_STATS_INFO, requestHeader);\n\n        RemotingCommand response = this.remotingClient.invokeSync(MixAll.brokerVIPChannel(this.clientConfig.isVipChannelEnabled(), addr),\n            request, timeoutMillis);\n        switch (response.getCode()) {\n            case ResponseCode.SUCCESS: {\n                TopicStatsTable topicStatsTable = TopicStatsTable.decode(response.getBody(), TopicStatsTable.class);\n                return topicStatsTable;\n            }\n            default:\n                break;\n        }\n\n        throw new MQBrokerException(response.getCode(), response.getRemark(), addr);\n    }\n\n    public ConsumeStats getConsumeStats(final String addr, final String consumerGroup, final long timeoutMillis)\n        throws InterruptedException, RemotingTimeoutException, RemotingSendRequestException, RemotingConnectException,\n        MQBrokerException {\n        return getConsumeStats(addr, consumerGroup, null, timeoutMillis);\n    }\n\n    public ConsumeStats getConsumeStats(final String addr, final String consumerGroup, final String topic,\n        final long timeoutMillis)\n        throws InterruptedException, RemotingTimeoutException, RemotingSendRequestException, RemotingConnectException,\n        MQBrokerException {\n        GetConsumeStatsRequestHeader requestHeader = new GetConsumeStatsRequestHeader();\n        requestHeader.setConsumerGroup(consumerGroup);\n        requestHeader.setTopic(topic);\n\n        RemotingCommand request = RemotingCommand.createRequestCommand(RequestCode.GET_CONSUME_STATS, requestHeader);\n\n        RemotingCommand response = this.remotingClient.invokeSync(MixAll.brokerVIPChannel(this.clientConfig.isVipChannelEnabled(), addr),\n            request, timeoutMillis);\n        switch (response.getCode()) {\n            case ResponseCode.SUCCESS: {\n                ConsumeStats consumeStats = ConsumeStats.decode(response.getBody(), ConsumeStats.class);\n                return consumeStats;\n            }\n            default:\n                break;\n        }\n\n        throw new MQBrokerException(response.getCode(), response.getRemark(), addr);\n    }\n\n    public ProducerConnection getProducerConnectionList(final String addr, final String producerGroup,\n        final long timeoutMillis)\n        throws RemotingConnectException, RemotingSendRequestException, RemotingTimeoutException, InterruptedException,\n        MQBrokerException {\n        GetProducerConnectionListRequestHeader requestHeader = new GetProducerConnectionListRequestHeader();\n        requestHeader.setProducerGroup(producerGroup);\n\n        RemotingCommand request = RemotingCommand.createRequestCommand(RequestCode.GET_PRODUCER_CONNECTION_LIST, requestHeader);\n\n        RemotingCommand response = this.remotingClient.invokeSync(MixAll.brokerVIPChannel(this.clientConfig.isVipChannelEnabled(), addr),\n            request, timeoutMillis);\n        switch (response.getCode()) {\n            case ResponseCode.SUCCESS: {\n                return ProducerConnection.decode(response.getBody(), ProducerConnection.class);\n            }\n            default:\n                break;\n        }\n\n        throw new MQBrokerException(response.getCode(), response.getRemark(), addr);\n    }\n\n    public ProducerTableInfo getAllProducerInfo(final String addr, final long timeoutMillis)\n        throws RemotingConnectException, RemotingSendRequestException, RemotingTimeoutException, InterruptedException,\n        MQBrokerException {\n        GetAllProducerInfoRequestHeader requestHeader = new GetAllProducerInfoRequestHeader();\n\n        RemotingCommand request = RemotingCommand.createRequestCommand(RequestCode.GET_ALL_PRODUCER_INFO, requestHeader);\n\n        RemotingCommand response = this.remotingClient.invokeSync(MixAll.brokerVIPChannel(this.clientConfig.isVipChannelEnabled(), addr),\n            request, timeoutMillis);\n        switch (response.getCode()) {\n            case ResponseCode.SUCCESS: {\n                return ProducerTableInfo.decode(response.getBody(), ProducerTableInfo.class);\n            }\n            default:\n                break;\n        }\n\n        throw new MQBrokerException(response.getCode(), response.getRemark(), addr);\n    }\n\n    public ConsumerConnection getConsumerConnectionList(final String addr, final String consumerGroup,\n        final long timeoutMillis)\n        throws RemotingConnectException, RemotingSendRequestException, RemotingTimeoutException, InterruptedException,\n        MQBrokerException {\n        GetConsumerConnectionListRequestHeader requestHeader = new GetConsumerConnectionListRequestHeader();\n        requestHeader.setConsumerGroup(consumerGroup);\n\n        RemotingCommand request = RemotingCommand.createRequestCommand(RequestCode.GET_CONSUMER_CONNECTION_LIST, requestHeader);\n\n        RemotingCommand response = this.remotingClient.invokeSync(MixAll.brokerVIPChannel(this.clientConfig.isVipChannelEnabled(), addr),\n            request, timeoutMillis);\n        switch (response.getCode()) {\n            case ResponseCode.SUCCESS: {\n                return ConsumerConnection.decode(response.getBody(), ConsumerConnection.class);\n            }\n            default:\n                break;\n        }\n\n        throw new MQBrokerException(response.getCode(), response.getRemark(), addr);\n    }\n\n    public KVTable getBrokerRuntimeInfo(final String addr, final long timeoutMillis) throws RemotingConnectException,\n        RemotingSendRequestException, RemotingTimeoutException, InterruptedException, MQBrokerException {\n\n        RemotingCommand request = RemotingCommand.createRequestCommand(RequestCode.GET_BROKER_RUNTIME_INFO, null);\n\n        RemotingCommand response = this.remotingClient.invokeSync(MixAll.brokerVIPChannel(this.clientConfig.isVipChannelEnabled(), addr),\n            request, timeoutMillis);\n        switch (response.getCode()) {\n            case ResponseCode.SUCCESS: {\n                return KVTable.decode(response.getBody(), KVTable.class);\n            }\n            default:\n                break;\n        }\n\n        throw new MQBrokerException(response.getCode(), response.getRemark(), addr);\n    }\n\n    public void addBroker(final String addr, final String brokerConfigPath, final long timeoutMillis)\n        throws InterruptedException, RemotingTimeoutException, RemotingSendRequestException, RemotingConnectException, MQBrokerException {\n        AddBrokerRequestHeader requestHeader = new AddBrokerRequestHeader();\n        requestHeader.setConfigPath(brokerConfigPath);\n\n        RemotingCommand request = RemotingCommand.createRequestCommand(RequestCode.ADD_BROKER, requestHeader);\n        RemotingCommand response = this.remotingClient.invokeSync(addr, request, timeoutMillis);\n        assert response != null;\n\n        switch (response.getCode()) {\n            case ResponseCode.SUCCESS:\n                return;\n            default:\n                break;\n        }\n\n        throw new MQBrokerException(response.getCode(), response.getRemark());\n    }\n\n    public void removeBroker(final String addr, String clusterName, String brokerName, long brokerId,\n        final long timeoutMillis)\n        throws InterruptedException, RemotingTimeoutException, RemotingSendRequestException, RemotingConnectException, MQBrokerException {\n        RemoveBrokerRequestHeader requestHeader = new RemoveBrokerRequestHeader();\n        requestHeader.setBrokerClusterName(clusterName);\n        requestHeader.setBrokerName(brokerName);\n        requestHeader.setBrokerId(brokerId);\n\n        RemotingCommand request = RemotingCommand.createRequestCommand(RequestCode.REMOVE_BROKER, requestHeader);\n        RemotingCommand response = this.remotingClient.invokeSync(addr, request, timeoutMillis);\n        assert response != null;\n\n        switch (response.getCode()) {\n            case ResponseCode.SUCCESS:\n                return;\n            default:\n                break;\n        }\n\n        throw new MQBrokerException(response.getCode(), response.getRemark());\n    }\n\n    public void updateBrokerConfig(final String addr, final Properties properties, final long timeoutMillis)\n        throws RemotingConnectException, RemotingSendRequestException, RemotingTimeoutException, InterruptedException,\n        MQBrokerException, MQClientException, UnsupportedEncodingException {\n        Validators.checkBrokerConfig(properties);\n\n        RemotingCommand request = RemotingCommand.createRequestCommand(RequestCode.UPDATE_BROKER_CONFIG, null);\n\n        String str = MixAll.properties2String(properties);\n        if (str != null && str.length() > 0) {\n            request.setBody(str.getBytes(MixAll.DEFAULT_CHARSET));\n            RemotingCommand response = this.remotingClient\n                .invokeSync(MixAll.brokerVIPChannel(this.clientConfig.isVipChannelEnabled(), addr), request, timeoutMillis);\n            switch (response.getCode()) {\n                case ResponseCode.SUCCESS: {\n                    return;\n                }\n                default:\n                    break;\n            }\n\n            throw new MQBrokerException(response.getCode(), response.getRemark(), addr);\n        }\n    }\n\n    public Properties getBrokerConfig(final String addr, final long timeoutMillis)\n        throws RemotingConnectException, RemotingSendRequestException, RemotingTimeoutException, InterruptedException,\n        MQBrokerException, UnsupportedEncodingException {\n        RemotingCommand request = RemotingCommand.createRequestCommand(RequestCode.GET_BROKER_CONFIG, null);\n\n        RemotingCommand response = this.remotingClient.invokeSync(addr, request, timeoutMillis);\n        assert response != null;\n        switch (response.getCode()) {\n            case ResponseCode.SUCCESS: {\n                return MixAll.string2Properties(new String(response.getBody(), MixAll.DEFAULT_CHARSET));\n            }\n            default:\n                break;\n        }\n\n        throw new MQBrokerException(response.getCode(), response.getRemark(), addr);\n    }\n\n    public void updateColdDataFlowCtrGroupConfig(final String addr, final Properties properties, final long timeoutMillis)\n        throws RemotingConnectException, RemotingSendRequestException, RemotingTimeoutException, InterruptedException, MQBrokerException, UnsupportedEncodingException {\n        RemotingCommand request = RemotingCommand.createRequestCommand(RequestCode.UPDATE_COLD_DATA_FLOW_CTR_CONFIG, null);\n        String str = MixAll.properties2String(properties);\n        if (str != null && str.length() > 0) {\n            request.setBody(str.getBytes(MixAll.DEFAULT_CHARSET));\n            RemotingCommand response = this.remotingClient.invokeSync(\n                MixAll.brokerVIPChannel(this.clientConfig.isVipChannelEnabled(), addr), request, timeoutMillis);\n            switch (response.getCode()) {\n                case ResponseCode.SUCCESS: {\n                    return;\n                }\n                default:\n                    break;\n            }\n            throw new MQBrokerException(response.getCode(), response.getRemark());\n        }\n    }\n\n    public void removeColdDataFlowCtrGroupConfig(final String addr, final String consumerGroup, final long timeoutMillis)\n        throws RemotingConnectException, RemotingSendRequestException, RemotingTimeoutException, InterruptedException, MQBrokerException, UnsupportedEncodingException {\n        RemotingCommand request = RemotingCommand.createRequestCommand(RequestCode.REMOVE_COLD_DATA_FLOW_CTR_CONFIG, null);\n        if (consumerGroup != null && consumerGroup.length() > 0) {\n            request.setBody(consumerGroup.getBytes(MixAll.DEFAULT_CHARSET));\n            RemotingCommand response = this.remotingClient.invokeSync(\n                MixAll.brokerVIPChannel(this.clientConfig.isVipChannelEnabled(), addr), request, timeoutMillis);\n            switch (response.getCode()) {\n                case ResponseCode.SUCCESS: {\n                    return;\n                }\n                default:\n                    break;\n            }\n            throw new MQBrokerException(response.getCode(), response.getRemark());\n        }\n    }\n\n    public String getColdDataFlowCtrInfo(final String addr, final long timeoutMillis)\n        throws RemotingConnectException, RemotingSendRequestException, RemotingTimeoutException, InterruptedException, MQBrokerException, UnsupportedEncodingException {\n        RemotingCommand request = RemotingCommand.createRequestCommand(RequestCode.GET_COLD_DATA_FLOW_CTR_INFO, null);\n        RemotingCommand response = this.remotingClient.invokeSync(addr, request, timeoutMillis);\n        assert response != null;\n        switch (response.getCode()) {\n            case ResponseCode.SUCCESS: {\n                if (null != response.getBody() && response.getBody().length > 0) {\n                    return new String(response.getBody(), MixAll.DEFAULT_CHARSET);\n                }\n                return null;\n            }\n            default:\n                break;\n        }\n        throw new MQBrokerException(response.getCode(), response.getRemark());\n    }\n\n    public String setCommitLogReadAheadMode(final String addr, final String mode, final long timeoutMillis)\n        throws RemotingConnectException, RemotingSendRequestException, RemotingTimeoutException, InterruptedException, MQBrokerException {\n        RemotingCommand request = RemotingCommand.createRequestCommand(RequestCode.SET_COMMITLOG_READ_MODE, null);\n        HashMap extFields = new HashMap();\n        extFields.put(FIleReadaheadMode.READ_AHEAD_MODE, mode);\n        request.setExtFields(extFields);\n        RemotingCommand response = this.remotingClient.invokeSync(addr, request, timeoutMillis);\n        assert response != null;\n        switch (response.getCode()) {\n            case ResponseCode.SUCCESS: {\n                if (null != response.getRemark() && response.getRemark().length() > 0) {\n                    return response.getRemark();\n                }\n                return null;\n            }\n            default:\n                break;\n        }\n        throw new MQBrokerException(response.getCode(), response.getRemark());\n    }\n\n    public ClusterInfo getBrokerClusterInfo(\n        final long timeoutMillis) throws InterruptedException, RemotingTimeoutException,\n        RemotingSendRequestException, RemotingConnectException, MQBrokerException {\n        RemotingCommand request = RemotingCommand.createRequestCommand(RequestCode.GET_BROKER_CLUSTER_INFO, null);\n\n        RemotingCommand response = this.remotingClient.invokeSync(null, request, timeoutMillis);\n        assert response != null;\n        switch (response.getCode()) {\n            case ResponseCode.SUCCESS: {\n                return ClusterInfo.decode(response.getBody(), ClusterInfo.class);\n            }\n            default:\n                break;\n        }\n\n        throw new MQBrokerException(response.getCode(), response.getRemark());\n    }\n\n    public TopicRouteData getDefaultTopicRouteInfoFromNameServer(final long timeoutMillis)\n        throws RemotingException, MQClientException, InterruptedException {\n\n        return getTopicRouteInfoFromNameServer(TopicValidator.AUTO_CREATE_TOPIC_KEY_TOPIC, timeoutMillis, false);\n    }\n\n    public TopicRouteData getTopicRouteInfoFromNameServer(final String topic, final long timeoutMillis)\n        throws RemotingException, MQClientException, InterruptedException {\n        return getTopicRouteInfoFromNameServer(topic, timeoutMillis, true);\n    }\n\n    public TopicRouteData getTopicRouteInfoFromNameServer(final String topic, final long timeoutMillis,\n        boolean allowTopicNotExist) throws MQClientException, InterruptedException, RemotingTimeoutException, RemotingSendRequestException, RemotingConnectException {\n        GetRouteInfoRequestHeader requestHeader = new GetRouteInfoRequestHeader();\n        requestHeader.setTopic(topic);\n        RemotingCommand request = RemotingCommand.createRequestCommand(RequestCode.GET_ROUTEINFO_BY_TOPIC, requestHeader);\n\n        RemotingCommand response = this.remotingClient.invokeSync(null, request, timeoutMillis);\n        assert response != null;\n        switch (response.getCode()) {\n            case ResponseCode.TOPIC_NOT_EXIST: {\n                if (allowTopicNotExist) {\n                    log.warn(\"get Topic [{}] RouteInfoFromNameServer is not exist value\", topic);\n                }\n\n                break;\n            }\n            case ResponseCode.SUCCESS: {\n                byte[] body = response.getBody();\n                if (body != null) {\n                    return TopicRouteData.decode(body, TopicRouteData.class);\n                }\n            }\n            default:\n                break;\n        }\n\n        throw new MQClientException(response.getCode(), response.getRemark());\n    }\n\n    public TopicList getTopicListFromNameServer(final long timeoutMillis)\n        throws RemotingException, MQClientException, InterruptedException {\n        RemotingCommand request = RemotingCommand.createRequestCommand(RequestCode.GET_ALL_TOPIC_LIST_FROM_NAMESERVER, null);\n        RemotingCommand response = this.remotingClient.invokeSync(null, request, timeoutMillis);\n        assert response != null;\n        switch (response.getCode()) {\n            case ResponseCode.SUCCESS: {\n                byte[] body = response.getBody();\n                if (body != null) {\n                    return TopicList.decode(body, TopicList.class);\n                }\n            }\n            default:\n                break;\n        }\n\n        throw new MQClientException(response.getCode(), response.getRemark());\n    }\n\n    public int wipeWritePermOfBroker(final String namesrvAddr, String brokerName,\n        final long timeoutMillis) throws RemotingCommandException,\n        RemotingConnectException, RemotingSendRequestException, RemotingTimeoutException, InterruptedException, MQClientException {\n        WipeWritePermOfBrokerRequestHeader requestHeader = new WipeWritePermOfBrokerRequestHeader();\n        requestHeader.setBrokerName(brokerName);\n\n        RemotingCommand request = RemotingCommand.createRequestCommand(RequestCode.WIPE_WRITE_PERM_OF_BROKER, requestHeader);\n        RemotingCommand response = this.remotingClient.invokeSync(namesrvAddr, request, timeoutMillis);\n        assert response != null;\n        switch (response.getCode()) {\n            case ResponseCode.SUCCESS: {\n                WipeWritePermOfBrokerResponseHeader responseHeader =\n                    (WipeWritePermOfBrokerResponseHeader) response.decodeCommandCustomHeader(WipeWritePermOfBrokerResponseHeader.class);\n                return responseHeader.getWipeTopicCount();\n            }\n            default:\n                break;\n        }\n\n        throw new MQClientException(response.getCode(), response.getRemark());\n    }\n\n    public int addWritePermOfBroker(final String nameSrvAddr, String brokerName, final long timeoutMillis)\n        throws RemotingCommandException,\n        RemotingConnectException, RemotingSendRequestException, RemotingTimeoutException, InterruptedException, MQClientException {\n        AddWritePermOfBrokerRequestHeader requestHeader = new AddWritePermOfBrokerRequestHeader();\n        requestHeader.setBrokerName(brokerName);\n\n        RemotingCommand request = RemotingCommand.createRequestCommand(RequestCode.ADD_WRITE_PERM_OF_BROKER, requestHeader);\n\n        RemotingCommand response = this.remotingClient.invokeSync(nameSrvAddr, request, timeoutMillis);\n        assert response != null;\n        switch (response.getCode()) {\n            case ResponseCode.SUCCESS: {\n                AddWritePermOfBrokerResponseHeader responseHeader =\n                    (AddWritePermOfBrokerResponseHeader) response.decodeCommandCustomHeader(AddWritePermOfBrokerResponseHeader.class);\n                return responseHeader.getAddTopicCount();\n            }\n            default:\n                break;\n        }\n        throw new MQClientException(response.getCode(), response.getRemark());\n    }\n\n    public void deleteTopicInBroker(final String addr, final String topic, final long timeoutMillis)\n        throws RemotingException, InterruptedException, MQClientException {\n        DeleteTopicRequestHeader requestHeader = new DeleteTopicRequestHeader();\n        requestHeader.setTopic(topic);\n        RemotingCommand request = RemotingCommand.createRequestCommand(RequestCode.DELETE_TOPIC_IN_BROKER, requestHeader);\n        RemotingCommand response = this.remotingClient.invokeSync(MixAll.brokerVIPChannel(this.clientConfig.isVipChannelEnabled(), addr),\n            request, timeoutMillis);\n        assert response != null;\n        switch (response.getCode()) {\n            case ResponseCode.SUCCESS: {\n                return;\n            }\n            default:\n                break;\n        }\n\n        throw new MQClientException(response.getCode(), response.getRemark());\n    }\n\n    public void deleteTopicInNameServer(final String addr, final String topic, final long timeoutMillis)\n        throws RemotingException, InterruptedException, MQClientException {\n        DeleteTopicFromNamesrvRequestHeader requestHeader = new DeleteTopicFromNamesrvRequestHeader();\n        requestHeader.setTopic(topic);\n        RemotingCommand request = RemotingCommand.createRequestCommand(RequestCode.DELETE_TOPIC_IN_NAMESRV, requestHeader);\n        RemotingCommand response = this.remotingClient.invokeSync(addr, request, timeoutMillis);\n        assert response != null;\n        switch (response.getCode()) {\n            case ResponseCode.SUCCESS: {\n                return;\n            }\n            default:\n                break;\n        }\n\n        throw new MQClientException(response.getCode(), response.getRemark());\n    }\n\n    public void deleteTopicInNameServer(final String addr, final String clusterName, final String topic,\n        final long timeoutMillis)\n        throws RemotingException, MQBrokerException, InterruptedException, MQClientException {\n        DeleteTopicFromNamesrvRequestHeader requestHeader = new DeleteTopicFromNamesrvRequestHeader();\n        requestHeader.setTopic(topic);\n        requestHeader.setClusterName(clusterName);\n        RemotingCommand request = RemotingCommand.createRequestCommand(RequestCode.DELETE_TOPIC_IN_NAMESRV, requestHeader);\n        RemotingCommand response = this.remotingClient.invokeSync(addr, request, timeoutMillis);\n        assert response != null;\n        switch (response.getCode()) {\n            case ResponseCode.SUCCESS: {\n                return;\n            }\n            default:\n                break;\n        }\n\n        throw new MQClientException(response.getCode(), response.getRemark());\n    }\n\n    public void deleteSubscriptionGroup(final String addr, final String groupName, final boolean removeOffset,\n        final long timeoutMillis)\n        throws RemotingException, InterruptedException, MQClientException {\n        DeleteSubscriptionGroupRequestHeader requestHeader = new DeleteSubscriptionGroupRequestHeader();\n        requestHeader.setGroupName(groupName);\n        requestHeader.setCleanOffset(removeOffset);\n        RemotingCommand request = RemotingCommand.createRequestCommand(RequestCode.DELETE_SUBSCRIPTIONGROUP, requestHeader);\n\n        RemotingCommand response = this.remotingClient.invokeSync(MixAll.brokerVIPChannel(this.clientConfig.isVipChannelEnabled(), addr),\n            request, timeoutMillis);\n        assert response != null;\n        switch (response.getCode()) {\n            case ResponseCode.SUCCESS: {\n                return;\n            }\n            default:\n                break;\n        }\n\n        throw new MQClientException(response.getCode(), response.getRemark());\n    }\n\n    public String getKVConfigValue(final String namespace, final String key, final long timeoutMillis)\n        throws RemotingException, MQClientException, InterruptedException {\n        GetKVConfigRequestHeader requestHeader = new GetKVConfigRequestHeader();\n        requestHeader.setNamespace(namespace);\n        requestHeader.setKey(key);\n\n        RemotingCommand request = RemotingCommand.createRequestCommand(RequestCode.GET_KV_CONFIG, requestHeader);\n        RemotingCommand response = this.remotingClient.invokeSync(null, request, timeoutMillis);\n        assert response != null;\n        switch (response.getCode()) {\n            case ResponseCode.SUCCESS: {\n                GetKVConfigResponseHeader responseHeader =\n                    (GetKVConfigResponseHeader) response.decodeCommandCustomHeader(GetKVConfigResponseHeader.class);\n                return responseHeader.getValue();\n            }\n            default:\n                break;\n        }\n\n        throw new MQClientException(response.getCode(), response.getRemark());\n    }\n\n    public void putKVConfigValue(final String namespace, final String key, final String value, final long timeoutMillis)\n        throws RemotingException, MQClientException, InterruptedException {\n        PutKVConfigRequestHeader requestHeader = new PutKVConfigRequestHeader();\n        requestHeader.setNamespace(namespace);\n        requestHeader.setKey(key);\n        requestHeader.setValue(value);\n\n        RemotingCommand request = RemotingCommand.createRequestCommand(RequestCode.PUT_KV_CONFIG, requestHeader);\n\n        List nameServerAddressList = this.remotingClient.getNameServerAddressList();\n        if (nameServerAddressList != null) {\n            RemotingCommand errResponse = null;\n            for (String namesrvAddr : nameServerAddressList) {\n                RemotingCommand response = this.remotingClient.invokeSync(namesrvAddr, request, timeoutMillis);\n                assert response != null;\n                switch (response.getCode()) {\n                    case ResponseCode.SUCCESS: {\n                        break;\n                    }\n                    default:\n                        errResponse = response;\n                }\n            }\n\n            if (errResponse != null) {\n                throw new MQClientException(errResponse.getCode(), errResponse.getRemark());\n            }\n        }\n    }\n\n    public void deleteKVConfigValue(final String namespace, final String key, final long timeoutMillis)\n        throws RemotingException, MQClientException, InterruptedException {\n        DeleteKVConfigRequestHeader requestHeader = new DeleteKVConfigRequestHeader();\n        requestHeader.setNamespace(namespace);\n        requestHeader.setKey(key);\n\n        RemotingCommand request = RemotingCommand.createRequestCommand(RequestCode.DELETE_KV_CONFIG, requestHeader);\n\n        List nameServerAddressList = this.remotingClient.getNameServerAddressList();\n        if (nameServerAddressList != null) {\n            RemotingCommand errResponse = null;\n            for (String namesrvAddr : nameServerAddressList) {\n                RemotingCommand response = this.remotingClient.invokeSync(namesrvAddr, request, timeoutMillis);\n                assert response != null;\n                switch (response.getCode()) {\n                    case ResponseCode.SUCCESS: {\n                        break;\n                    }\n                    default:\n                        errResponse = response;\n                }\n            }\n            if (errResponse != null) {\n                throw new MQClientException(errResponse.getCode(), errResponse.getRemark());\n            }\n        }\n    }\n\n    public KVTable getKVListByNamespace(final String namespace, final long timeoutMillis)\n        throws RemotingException, MQClientException, InterruptedException {\n        GetKVListByNamespaceRequestHeader requestHeader = new GetKVListByNamespaceRequestHeader();\n        requestHeader.setNamespace(namespace);\n\n        RemotingCommand request = RemotingCommand.createRequestCommand(RequestCode.GET_KVLIST_BY_NAMESPACE, requestHeader);\n        RemotingCommand response = this.remotingClient.invokeSync(null, request, timeoutMillis);\n        assert response != null;\n        switch (response.getCode()) {\n            case ResponseCode.SUCCESS: {\n                return KVTable.decode(response.getBody(), KVTable.class);\n            }\n            default:\n                break;\n        }\n\n        throw new MQClientException(response.getCode(), response.getRemark());\n    }\n\n    public Map invokeBrokerToResetOffset(final String addr, final String topic, final String group,\n        final long timestamp, final boolean isForce, final long timeoutMillis)\n        throws RemotingException, MQClientException, InterruptedException {\n        return invokeBrokerToResetOffset(addr, topic, group, timestamp, isForce, timeoutMillis, false);\n    }\n\n    public Map invokeBrokerToResetOffset(final String addr, final String topic, final String group,\n        final long timestamp, int queueId, Long offset, final long timeoutMillis)\n        throws RemotingException, MQClientException, InterruptedException {\n\n        ResetOffsetRequestHeader requestHeader = new ResetOffsetRequestHeader();\n        requestHeader.setTopic(topic);\n        requestHeader.setGroup(group);\n        requestHeader.setQueueId(queueId);\n        requestHeader.setTimestamp(timestamp);\n        requestHeader.setOffset(offset);\n        RemotingCommand request = RemotingCommand.createRequestCommand(RequestCode.INVOKE_BROKER_TO_RESET_OFFSET,\n            requestHeader);\n\n        RemotingCommand response = remotingClient.invokeSync(\n            MixAll.brokerVIPChannel(this.clientConfig.isVipChannelEnabled(), addr), request, timeoutMillis);\n        switch (response.getCode()) {\n            case ResponseCode.SUCCESS: {\n                if (null != response.getBody()) {\n                    return ResetOffsetBody.decode(response.getBody(), ResetOffsetBody.class).getOffsetTable();\n                }\n                break;\n            }\n            case ResponseCode.TOPIC_NOT_EXIST:\n            case ResponseCode.SUBSCRIPTION_NOT_EXIST:\n            case ResponseCode.SYSTEM_ERROR:\n                log.warn(\"Invoke broker to reset offset error code={}, remark={}\",\n                    response.getCode(), response.getRemark());\n                break;\n            default:\n                break;\n        }\n        throw new MQClientException(response.getCode(), response.getRemark());\n    }\n\n    public Map invokeBrokerToResetOffset(final String addr, final String topic, final String group,\n        final long timestamp, final boolean isForce, final long timeoutMillis, boolean isC)\n        throws RemotingException, MQClientException, InterruptedException {\n        ResetOffsetRequestHeader requestHeader = new ResetOffsetRequestHeader();\n        requestHeader.setTopic(topic);\n        requestHeader.setGroup(group);\n        requestHeader.setTimestamp(timestamp);\n        requestHeader.setForce(isForce);\n        // offset is -1 means offset is null\n        requestHeader.setOffset(-1L);\n\n        RemotingCommand request = RemotingCommand.createRequestCommand(RequestCode.INVOKE_BROKER_TO_RESET_OFFSET, requestHeader);\n        if (isC) {\n            request.setLanguage(LanguageCode.CPP);\n        }\n        RemotingCommand response = this.remotingClient.invokeSync(MixAll.brokerVIPChannel(this.clientConfig.isVipChannelEnabled(), addr),\n            request, timeoutMillis);\n        assert response != null;\n        switch (response.getCode()) {\n            case ResponseCode.SUCCESS: {\n                if (response.getBody() != null) {\n                    ResetOffsetBody body = ResetOffsetBody.decode(response.getBody(), ResetOffsetBody.class);\n                    return body.getOffsetTable();\n                }\n            }\n            default:\n                break;\n        }\n\n        throw new MQClientException(response.getCode(), response.getRemark());\n    }\n\n    public Map> invokeBrokerToGetConsumerStatus(final String addr, final String topic,\n        final String group,\n        final String clientAddr,\n        final long timeoutMillis) throws RemotingException, MQClientException, InterruptedException {\n        GetConsumerStatusRequestHeader requestHeader = new GetConsumerStatusRequestHeader();\n        requestHeader.setTopic(topic);\n        requestHeader.setGroup(group);\n        requestHeader.setClientAddr(clientAddr);\n\n        RemotingCommand request = RemotingCommand.createRequestCommand(RequestCode.INVOKE_BROKER_TO_GET_CONSUMER_STATUS, requestHeader);\n        RemotingCommand response = this.remotingClient.invokeSync(MixAll.brokerVIPChannel(this.clientConfig.isVipChannelEnabled(), addr),\n            request, timeoutMillis);\n        assert response != null;\n        switch (response.getCode()) {\n            case ResponseCode.SUCCESS: {\n                if (response.getBody() != null) {\n                    GetConsumerStatusBody body = GetConsumerStatusBody.decode(response.getBody(), GetConsumerStatusBody.class);\n                    return body.getConsumerTable();\n                }\n            }\n            default:\n                break;\n        }\n\n        throw new MQClientException(response.getCode(), response.getRemark());\n    }\n\n    public GroupList queryTopicConsumeByWho(final String addr, final String topic, final long timeoutMillis)\n        throws RemotingConnectException, RemotingSendRequestException, RemotingTimeoutException, InterruptedException,\n        MQBrokerException {\n        QueryTopicConsumeByWhoRequestHeader requestHeader = new QueryTopicConsumeByWhoRequestHeader();\n        requestHeader.setTopic(topic);\n\n        RemotingCommand request = RemotingCommand.createRequestCommand(RequestCode.QUERY_TOPIC_CONSUME_BY_WHO, requestHeader);\n        RemotingCommand response = this.remotingClient.invokeSync(MixAll.brokerVIPChannel(this.clientConfig.isVipChannelEnabled(), addr),\n            request, timeoutMillis);\n        switch (response.getCode()) {\n            case ResponseCode.SUCCESS: {\n                GroupList groupList = GroupList.decode(response.getBody(), GroupList.class);\n                return groupList;\n            }\n            default:\n                break;\n        }\n\n        throw new MQBrokerException(response.getCode(), response.getRemark(), addr);\n    }\n\n    public TopicList queryTopicsByConsumer(final String addr, final String group, final long timeoutMillis)\n        throws RemotingConnectException, RemotingSendRequestException, RemotingTimeoutException, InterruptedException,\n        MQBrokerException {\n        QueryTopicsByConsumerRequestHeader requestHeader = new QueryTopicsByConsumerRequestHeader();\n        requestHeader.setGroup(group);\n\n        RemotingCommand request = RemotingCommand.createRequestCommand(RequestCode.QUERY_TOPICS_BY_CONSUMER, requestHeader);\n        RemotingCommand response = this.remotingClient.invokeSync(MixAll.brokerVIPChannel(this.clientConfig.isVipChannelEnabled(), addr),\n            request, timeoutMillis);\n        switch (response.getCode()) {\n            case ResponseCode.SUCCESS: {\n                TopicList topicList = TopicList.decode(response.getBody(), TopicList.class);\n                return topicList;\n            }\n            default:\n                break;\n        }\n\n        throw new MQBrokerException(response.getCode(), response.getRemark());\n    }\n\n    public SubscriptionData querySubscriptionByConsumer(final String addr, final String group, final String topic,\n        final long timeoutMillis)\n        throws RemotingConnectException, RemotingSendRequestException, RemotingTimeoutException, InterruptedException,\n        MQBrokerException {\n        QuerySubscriptionByConsumerRequestHeader requestHeader = new QuerySubscriptionByConsumerRequestHeader();\n        requestHeader.setGroup(group);\n        requestHeader.setTopic(topic);\n\n        RemotingCommand request = RemotingCommand.createRequestCommand(RequestCode.QUERY_SUBSCRIPTION_BY_CONSUMER, requestHeader);\n        RemotingCommand response = this.remotingClient.invokeSync(MixAll.brokerVIPChannel(this.clientConfig.isVipChannelEnabled(), addr),\n            request, timeoutMillis);\n        switch (response.getCode()) {\n            case ResponseCode.SUCCESS: {\n                QuerySubscriptionResponseBody subscriptionResponseBody =\n                    QuerySubscriptionResponseBody.decode(response.getBody(), QuerySubscriptionResponseBody.class);\n                return subscriptionResponseBody.getSubscriptionData();\n            }\n            default:\n                break;\n        }\n\n        throw new MQBrokerException(response.getCode(), response.getRemark());\n    }\n\n    public List queryConsumeTimeSpan(final String addr, final String topic, final String group,\n        final long timeoutMillis)\n        throws RemotingConnectException, RemotingSendRequestException, RemotingTimeoutException, InterruptedException,\n        MQBrokerException {\n        QueryConsumeTimeSpanRequestHeader requestHeader = new QueryConsumeTimeSpanRequestHeader();\n        requestHeader.setTopic(topic);\n        requestHeader.setGroup(group);\n\n        RemotingCommand request = RemotingCommand.createRequestCommand(RequestCode.QUERY_CONSUME_TIME_SPAN, requestHeader);\n        RemotingCommand response = this.remotingClient.invokeSync(MixAll.brokerVIPChannel(this.clientConfig.isVipChannelEnabled(), addr),\n            request, timeoutMillis);\n        switch (response.getCode()) {\n            case ResponseCode.SUCCESS: {\n                QueryConsumeTimeSpanBody consumeTimeSpanBody = GroupList.decode(response.getBody(), QueryConsumeTimeSpanBody.class);\n                return consumeTimeSpanBody.getConsumeTimeSpanSet();\n            }\n            default:\n                break;\n        }\n\n        throw new MQBrokerException(response.getCode(), response.getRemark(), addr);\n    }\n\n    public TopicList getTopicsByCluster(final String cluster, final long timeoutMillis)\n        throws RemotingException, MQClientException, InterruptedException {\n        GetTopicsByClusterRequestHeader requestHeader = new GetTopicsByClusterRequestHeader();\n        requestHeader.setCluster(cluster);\n        RemotingCommand request = RemotingCommand.createRequestCommand(RequestCode.GET_TOPICS_BY_CLUSTER, requestHeader);\n        RemotingCommand response = this.remotingClient.invokeSync(null, request, timeoutMillis);\n        assert response != null;\n        switch (response.getCode()) {\n            case ResponseCode.SUCCESS: {\n                byte[] body = response.getBody();\n                if (body != null) {\n                    TopicList topicList = TopicList.decode(body, TopicList.class);\n                    return topicList;\n                }\n            }\n            default:\n                break;\n        }\n\n        throw new MQClientException(response.getCode(), response.getRemark());\n    }\n\n    public TopicList getSystemTopicList(\n        final long timeoutMillis) throws RemotingException, MQClientException, InterruptedException {\n        RemotingCommand request = RemotingCommand.createRequestCommand(RequestCode.GET_SYSTEM_TOPIC_LIST_FROM_NS, null);\n        RemotingCommand response = this.remotingClient.invokeSync(null, request, timeoutMillis);\n        assert response != null;\n        switch (response.getCode()) {\n            case ResponseCode.SUCCESS: {\n                byte[] body = response.getBody();\n                if (body != null) {\n                    TopicList topicList = TopicList.decode(response.getBody(), TopicList.class);\n                    if (topicList.getTopicList() != null && !topicList.getTopicList().isEmpty()\n                        && !UtilAll.isBlank(topicList.getBrokerAddr())) {\n                        TopicList tmp = getSystemTopicListFromBroker(topicList.getBrokerAddr(), timeoutMillis);\n                        if (tmp.getTopicList() != null && !tmp.getTopicList().isEmpty()) {\n                            topicList.getTopicList().addAll(tmp.getTopicList());\n                        }\n                    }\n                    return topicList;\n                }\n            }\n            default:\n                break;\n        }\n\n        throw new MQClientException(response.getCode(), response.getRemark());\n    }\n\n    public TopicList getSystemTopicListFromBroker(final String addr, final long timeoutMillis)\n        throws RemotingException, MQClientException, InterruptedException {\n        RemotingCommand request = RemotingCommand.createRequestCommand(RequestCode.GET_SYSTEM_TOPIC_LIST_FROM_BROKER, null);\n        RemotingCommand response = this.remotingClient.invokeSync(MixAll.brokerVIPChannel(this.clientConfig.isVipChannelEnabled(), addr),\n            request, timeoutMillis);\n        assert response != null;\n        switch (response.getCode()) {\n            case ResponseCode.SUCCESS: {\n                byte[] body = response.getBody();\n                if (body != null) {\n                    TopicList topicList = TopicList.decode(body, TopicList.class);\n                    return topicList;\n                }\n            }\n            default:\n                break;\n        }\n\n        throw new MQClientException(response.getCode(), response.getRemark());\n    }\n\n    public boolean cleanExpiredConsumeQueue(final String addr,\n        long timeoutMillis) throws MQClientException, RemotingConnectException,\n        RemotingSendRequestException, RemotingTimeoutException, InterruptedException {\n        RemotingCommand request = RemotingCommand.createRequestCommand(RequestCode.CLEAN_EXPIRED_CONSUMEQUEUE, null);\n        RemotingCommand response = this.remotingClient.invokeSync(MixAll.brokerVIPChannel(this.clientConfig.isVipChannelEnabled(), addr),\n            request, timeoutMillis);\n        switch (response.getCode()) {\n            case ResponseCode.SUCCESS: {\n                return true;\n            }\n            default:\n                break;\n        }\n\n        throw new MQClientException(response.getCode(), response.getRemark());\n    }\n\n    public boolean deleteExpiredCommitLog(final String addr, long timeoutMillis) throws MQClientException,\n        RemotingConnectException, RemotingSendRequestException, RemotingTimeoutException, InterruptedException {\n        RemotingCommand request = RemotingCommand.createRequestCommand(RequestCode.DELETE_EXPIRED_COMMITLOG, null);\n        RemotingCommand response = this.remotingClient.invokeSync(MixAll.brokerVIPChannel(this.clientConfig.isVipChannelEnabled(), addr),\n            request, timeoutMillis);\n        switch (response.getCode()) {\n            case ResponseCode.SUCCESS: {\n                return true;\n            }\n            default:\n                break;\n        }\n\n        throw new MQClientException(response.getCode(), response.getRemark());\n    }\n\n    public boolean cleanUnusedTopicByAddr(final String addr,\n        long timeoutMillis) throws MQClientException, RemotingConnectException,\n        RemotingSendRequestException, RemotingTimeoutException, InterruptedException {\n        RemotingCommand request = RemotingCommand.createRequestCommand(RequestCode.CLEAN_UNUSED_TOPIC, null);\n        RemotingCommand response = this.remotingClient.invokeSync(MixAll.brokerVIPChannel(this.clientConfig.isVipChannelEnabled(), addr),\n            request, timeoutMillis);\n        switch (response.getCode()) {\n            case ResponseCode.SUCCESS: {\n                return true;\n            }\n            default:\n                break;\n        }\n\n        throw new MQClientException(response.getCode(), response.getRemark());\n    }\n\n    public ConsumerRunningInfo getConsumerRunningInfo(final String addr, String consumerGroup, String clientId,\n        boolean jstack,\n        final long timeoutMillis) throws RemotingException, MQClientException, InterruptedException {\n        GetConsumerRunningInfoRequestHeader requestHeader = new GetConsumerRunningInfoRequestHeader();\n        requestHeader.setConsumerGroup(consumerGroup);\n        requestHeader.setClientId(clientId);\n        requestHeader.setJstackEnable(jstack);\n\n        RemotingCommand request = RemotingCommand.createRequestCommand(RequestCode.GET_CONSUMER_RUNNING_INFO, requestHeader);\n\n        RemotingCommand response = this.remotingClient.invokeSync(MixAll.brokerVIPChannel(this.clientConfig.isVipChannelEnabled(), addr),\n            request, timeoutMillis);\n        assert response != null;\n        switch (response.getCode()) {\n            case ResponseCode.SUCCESS: {\n                byte[] body = response.getBody();\n                if (body != null) {\n                    ConsumerRunningInfo info = ConsumerRunningInfo.decode(body, ConsumerRunningInfo.class);\n                    return info;\n                }\n            }\n            default:\n                break;\n        }\n\n        throw new MQClientException(response.getCode(), response.getRemark());\n    }\n\n    public ConsumeMessageDirectlyResult consumeMessageDirectly(final String addr,\n        String consumerGroup,\n        String clientId,\n        String topic,\n        String msgId,\n        final long timeoutMillis) throws RemotingException, MQClientException, InterruptedException {\n        ConsumeMessageDirectlyResultRequestHeader requestHeader = new ConsumeMessageDirectlyResultRequestHeader();\n        requestHeader.setTopic(topic);\n        requestHeader.setConsumerGroup(consumerGroup);\n        requestHeader.setClientId(clientId);\n        requestHeader.setMsgId(msgId);\n\n        RemotingCommand request = RemotingCommand.createRequestCommand(RequestCode.CONSUME_MESSAGE_DIRECTLY, requestHeader);\n\n        RemotingCommand response = this.remotingClient.invokeSync(MixAll.brokerVIPChannel(this.clientConfig.isVipChannelEnabled(), addr),\n            request, timeoutMillis);\n        assert response != null;\n        switch (response.getCode()) {\n            case ResponseCode.SUCCESS: {\n                byte[] body = response.getBody();\n                if (body != null) {\n                    ConsumeMessageDirectlyResult info = ConsumeMessageDirectlyResult.decode(body, ConsumeMessageDirectlyResult.class);\n                    return info;\n                }\n            }\n            default:\n                break;\n        }\n\n        throw new MQClientException(response.getCode(), response.getRemark());\n    }\n\n    public Map queryCorrectionOffset(final String addr, final String topic, final String group,\n        Set filterGroup,\n        long timeoutMillis) throws MQClientException, RemotingConnectException, RemotingSendRequestException, RemotingTimeoutException,\n        InterruptedException {\n        QueryCorrectionOffsetHeader requestHeader = new QueryCorrectionOffsetHeader();\n        requestHeader.setCompareGroup(group);\n        requestHeader.setTopic(topic);\n        if (filterGroup != null) {\n            StringBuilder sb = new StringBuilder();\n            String splitor = \"\";\n            for (String s : filterGroup) {\n                sb.append(splitor).append(s);\n                splitor = \",\";\n            }\n            requestHeader.setFilterGroups(sb.toString());\n        }\n        RemotingCommand request = RemotingCommand.createRequestCommand(RequestCode.QUERY_CORRECTION_OFFSET, requestHeader);\n        RemotingCommand response = this.remotingClient.invokeSync(MixAll.brokerVIPChannel(this.clientConfig.isVipChannelEnabled(), addr),\n            request, timeoutMillis);\n        assert response != null;\n        switch (response.getCode()) {\n            case ResponseCode.SUCCESS: {\n                if (response.getBody() != null) {\n                    QueryCorrectionOffsetBody body = QueryCorrectionOffsetBody.decode(response.getBody(), QueryCorrectionOffsetBody.class);\n                    return body.getCorrectionOffsets();\n                }\n            }\n            default:\n                break;\n        }\n\n        throw new MQClientException(response.getCode(), response.getRemark());\n    }\n\n    public TopicList getUnitTopicList(final boolean containRetry, final long timeoutMillis)\n        throws RemotingException, MQClientException, InterruptedException {\n        RemotingCommand request = RemotingCommand.createRequestCommand(RequestCode.GET_UNIT_TOPIC_LIST, null);\n        RemotingCommand response = this.remotingClient.invokeSync(null, request, timeoutMillis);\n        assert response != null;\n        switch (response.getCode()) {\n            case ResponseCode.SUCCESS: {\n                byte[] body = response.getBody();\n                if (body != null) {\n                    TopicList topicList = TopicList.decode(response.getBody(), TopicList.class);\n                    if (!containRetry) {\n                        Iterator it = topicList.getTopicList().iterator();\n                        while (it.hasNext()) {\n                            String topic = it.next();\n                            if (topic.startsWith(MixAll.RETRY_GROUP_TOPIC_PREFIX)) {\n                                it.remove();\n                            }\n                        }\n                    }\n\n                    return topicList;\n                }\n            }\n            default:\n                break;\n        }\n\n        throw new MQClientException(response.getCode(), response.getRemark());\n    }\n\n    public TopicList getHasUnitSubTopicList(final boolean containRetry, final long timeoutMillis)\n        throws RemotingException, MQClientException, InterruptedException {\n        RemotingCommand request = RemotingCommand.createRequestCommand(RequestCode.GET_HAS_UNIT_SUB_TOPIC_LIST, null);\n        RemotingCommand response = this.remotingClient.invokeSync(null, request, timeoutMillis);\n        assert response != null;\n        switch (response.getCode()) {\n            case ResponseCode.SUCCESS: {\n                byte[] body = response.getBody();\n                if (body != null) {\n                    TopicList topicList = TopicList.decode(response.getBody(), TopicList.class);\n                    if (!containRetry) {\n                        Iterator it = topicList.getTopicList().iterator();\n                        while (it.hasNext()) {\n                            String topic = it.next();\n                            if (topic.startsWith(MixAll.RETRY_GROUP_TOPIC_PREFIX)) {\n                                it.remove();\n                            }\n                        }\n                    }\n                    return topicList;\n                }\n            }\n            default:\n                break;\n        }\n\n        throw new MQClientException(response.getCode(), response.getRemark());\n    }\n\n    public TopicList getHasUnitSubUnUnitTopicList(final boolean containRetry, final long timeoutMillis)\n        throws RemotingException, MQClientException, InterruptedException {\n        RemotingCommand request = RemotingCommand.createRequestCommand(RequestCode.GET_HAS_UNIT_SUB_UNUNIT_TOPIC_LIST, null);\n        RemotingCommand response = this.remotingClient.invokeSync(null, request, timeoutMillis);\n        assert response != null;\n        switch (response.getCode()) {\n            case ResponseCode.SUCCESS: {\n                byte[] body = response.getBody();\n                if (body != null) {\n                    TopicList topicList = TopicList.decode(response.getBody(), TopicList.class);\n                    if (!containRetry) {\n                        Iterator it = topicList.getTopicList().iterator();\n                        while (it.hasNext()) {\n                            String topic = it.next();\n                            if (topic.startsWith(MixAll.RETRY_GROUP_TOPIC_PREFIX)) {\n                                it.remove();\n                            }\n                        }\n                    }\n                    return topicList;\n                }\n            }\n            default:\n                break;\n        }\n\n        throw new MQClientException(response.getCode(), response.getRemark());\n    }\n\n    public void cloneGroupOffset(final String addr, final String srcGroup, final String destGroup, final String topic,\n        final boolean isOffline,\n        final long timeoutMillis) throws RemotingException, MQClientException, InterruptedException {\n        CloneGroupOffsetRequestHeader requestHeader = new CloneGroupOffsetRequestHeader();\n        requestHeader.setSrcGroup(srcGroup);\n        requestHeader.setDestGroup(destGroup);\n        requestHeader.setTopic(topic);\n        requestHeader.setOffline(isOffline);\n        RemotingCommand request = RemotingCommand.createRequestCommand(RequestCode.CLONE_GROUP_OFFSET, requestHeader);\n        RemotingCommand response = this.remotingClient.invokeSync(MixAll.brokerVIPChannel(this.clientConfig.isVipChannelEnabled(), addr),\n            request, timeoutMillis);\n        assert response != null;\n        switch (response.getCode()) {\n            case ResponseCode.SUCCESS: {\n                return;\n            }\n            default:\n                break;\n        }\n\n        throw new MQClientException(response.getCode(), response.getRemark());\n    }\n\n    public BrokerStatsData viewBrokerStatsData(String brokerAddr, String statsName, String statsKey, long timeoutMillis)\n        throws MQClientException, RemotingConnectException, RemotingSendRequestException, RemotingTimeoutException,\n        InterruptedException {\n        ViewBrokerStatsDataRequestHeader requestHeader = new ViewBrokerStatsDataRequestHeader();\n        requestHeader.setStatsName(statsName);\n        requestHeader.setStatsKey(statsKey);\n\n        RemotingCommand request = RemotingCommand.createRequestCommand(RequestCode.VIEW_BROKER_STATS_DATA, requestHeader);\n        RemotingCommand response = this.remotingClient\n            .invokeSync(MixAll.brokerVIPChannel(this.clientConfig.isVipChannelEnabled(), brokerAddr), request, timeoutMillis);\n        assert response != null;\n        switch (response.getCode()) {\n            case ResponseCode.SUCCESS: {\n                byte[] body = response.getBody();\n                if (body != null) {\n                    return BrokerStatsData.decode(body, BrokerStatsData.class);\n                }\n            }\n            default:\n                break;\n        }\n\n        throw new MQClientException(response.getCode(), response.getRemark());\n    }\n\n    public Set getClusterList(String topic,\n        long timeoutMillis) {\n        return Collections.EMPTY_SET;\n    }\n\n    public ConsumeStatsList fetchConsumeStatsInBroker(String brokerAddr, boolean isOrder,\n        long timeoutMillis) throws MQClientException,\n        RemotingConnectException, RemotingSendRequestException, RemotingTimeoutException, InterruptedException {\n        GetConsumeStatsInBrokerHeader requestHeader = new GetConsumeStatsInBrokerHeader();\n        requestHeader.setIsOrder(isOrder);\n\n        RemotingCommand request = RemotingCommand.createRequestCommand(RequestCode.GET_BROKER_CONSUME_STATS, requestHeader);\n        RemotingCommand response = this.remotingClient\n            .invokeSync(MixAll.brokerVIPChannel(this.clientConfig.isVipChannelEnabled(), brokerAddr), request, timeoutMillis);\n        assert response != null;\n        switch (response.getCode()) {\n            case ResponseCode.SUCCESS: {\n                byte[] body = response.getBody();\n                if (body != null) {\n                    return ConsumeStatsList.decode(body, ConsumeStatsList.class);\n                }\n            }\n            default:\n                break;\n        }\n\n        throw new MQClientException(response.getCode(), response.getRemark());\n    }\n\n    public SubscriptionGroupWrapper getAllSubscriptionGroup(final String brokerAddr,\n        long timeoutMillis) throws InterruptedException,\n        RemotingTimeoutException, RemotingSendRequestException, RemotingConnectException, MQBrokerException {\n        RemotingCommand request = RemotingCommand.createRequestCommand(RequestCode.GET_ALL_SUBSCRIPTIONGROUP_CONFIG, null);\n        RemotingCommand response = this.remotingClient\n            .invokeSync(MixAll.brokerVIPChannel(this.clientConfig.isVipChannelEnabled(), brokerAddr), request, timeoutMillis);\n        assert response != null;\n        switch (response.getCode()) {\n            case ResponseCode.SUCCESS: {\n                return SubscriptionGroupWrapper.decode(response.getBody(), SubscriptionGroupWrapper.class);\n            }\n            default:\n                break;\n        }\n        throw new MQBrokerException(response.getCode(), response.getRemark(), brokerAddr);\n    }\n\n    public SubscriptionGroupConfig getSubscriptionGroupConfig(final String brokerAddr, String group,\n        long timeoutMillis) throws InterruptedException,\n        RemotingTimeoutException, RemotingSendRequestException, RemotingConnectException, MQBrokerException {\n        GetSubscriptionGroupConfigRequestHeader header = new GetSubscriptionGroupConfigRequestHeader();\n        header.setGroup(group);\n        RemotingCommand request = RemotingCommand.createRequestCommand(RequestCode.GET_SUBSCRIPTIONGROUP_CONFIG, header);\n        RemotingCommand response = this.remotingClient\n            .invokeSync(MixAll.brokerVIPChannel(this.clientConfig.isVipChannelEnabled(), brokerAddr), request, timeoutMillis);\n        assert response != null;\n        switch (response.getCode()) {\n            case ResponseCode.SUCCESS: {\n                return RemotingSerializable.decode(response.getBody(), SubscriptionGroupConfig.class);\n            }\n            default:\n                break;\n        }\n        throw new MQBrokerException(response.getCode(), response.getRemark(), brokerAddr);\n    }\n\n    public TopicConfigSerializeWrapper getAllTopicConfig(final String addr,\n        long timeoutMillis) throws RemotingConnectException,\n        RemotingSendRequestException, RemotingTimeoutException, InterruptedException, MQBrokerException {\n        RemotingCommand request = RemotingCommand.createRequestCommand(RequestCode.GET_ALL_TOPIC_CONFIG, null);\n\n        RemotingCommand response = this.remotingClient.invokeSync(MixAll.brokerVIPChannel(this.clientConfig.isVipChannelEnabled(), addr),\n            request, timeoutMillis);\n        assert response != null;\n        switch (response.getCode()) {\n            case ResponseCode.SUCCESS: {\n                return TopicConfigSerializeWrapper.decode(response.getBody(), TopicConfigSerializeWrapper.class);\n            }\n            default:\n                break;\n        }\n\n        throw new MQBrokerException(response.getCode(), response.getRemark(), addr);\n    }\n\n    public void updateNameServerConfig(final Properties properties, final List nameServers, long timeoutMillis)\n        throws UnsupportedEncodingException, InterruptedException, RemotingTimeoutException, RemotingSendRequestException,\n        RemotingConnectException, MQClientException {\n        String str = MixAll.properties2String(properties);\n        if (str == null || str.length()  invokeNameServers = (nameServers == null || nameServers.isEmpty()) ?\n            this.remotingClient.getNameServerAddressList() : nameServers;\n        if (invokeNameServers == null || invokeNameServers.isEmpty()) {\n            return;\n        }\n\n        RemotingCommand request = RemotingCommand.createRequestCommand(RequestCode.UPDATE_NAMESRV_CONFIG, null);\n        request.setBody(str.getBytes(MixAll.DEFAULT_CHARSET));\n\n        RemotingCommand errResponse = null;\n        for (String nameServer : invokeNameServers) {\n            RemotingCommand response = this.remotingClient.invokeSync(nameServer, request, timeoutMillis);\n            assert response != null;\n            switch (response.getCode()) {\n                case ResponseCode.SUCCESS: {\n                    break;\n                }\n                default:\n                    errResponse = response;\n            }\n        }\n\n        if (errResponse != null) {\n            throw new MQClientException(errResponse.getCode(), errResponse.getRemark());\n        }\n    }\n\n    public Map getNameServerConfig(final List nameServers, long timeoutMillis)\n        throws InterruptedException,\n        RemotingTimeoutException, RemotingSendRequestException, RemotingConnectException,\n        MQClientException, UnsupportedEncodingException {\n        List invokeNameServers = (nameServers == null || nameServers.isEmpty()) ?\n            this.remotingClient.getNameServerAddressList() : nameServers;\n        if (invokeNameServers == null || invokeNameServers.isEmpty()) {\n            return null;\n        }\n\n        RemotingCommand request = RemotingCommand.createRequestCommand(RequestCode.GET_NAMESRV_CONFIG, null);\n\n        Map configMap = new HashMap(4);\n        for (String nameServer : invokeNameServers) {\n            RemotingCommand response = this.remotingClient.invokeSync(nameServer, request, timeoutMillis);\n\n            assert response != null;\n\n            if (ResponseCode.SUCCESS == response.getCode()) {\n                configMap.put(nameServer, MixAll.string2Properties(new String(response.getBody(), MixAll.DEFAULT_CHARSET)));\n            } else {\n                throw new MQClientException(response.getCode(), response.getRemark());\n            }\n        }\n        return configMap;\n    }\n\n    public QueryConsumeQueueResponseBody queryConsumeQueue(final String brokerAddr, final String topic,\n        final int queueId,\n        final long index, final int count, final String consumerGroup,\n        final long timeoutMillis) throws InterruptedException,\n        RemotingTimeoutException, RemotingSendRequestException, RemotingConnectException, MQClientException {\n\n        QueryConsumeQueueRequestHeader requestHeader = new QueryConsumeQueueRequestHeader();\n        requestHeader.setTopic(topic);\n        requestHeader.setQueueId(queueId);\n        requestHeader.setIndex(index);\n        requestHeader.setCount(count);\n        requestHeader.setConsumerGroup(consumerGroup);\n\n        RemotingCommand request = RemotingCommand.createRequestCommand(RequestCode.QUERY_CONSUME_QUEUE, requestHeader);\n        RemotingCommand response = this.remotingClient.invokeSync(MixAll.brokerVIPChannel(this.clientConfig.isVipChannelEnabled(), brokerAddr), request, timeoutMillis);\n\n        assert response != null;\n\n        if (ResponseCode.SUCCESS == response.getCode()) {\n            return QueryConsumeQueueResponseBody.decode(response.getBody(), QueryConsumeQueueResponseBody.class);\n        }\n\n        throw new MQClientException(response.getCode(), response.getRemark());\n    }\n\n    public void checkClientInBroker(final String brokerAddr, final String consumerGroup,\n        final String clientId, final SubscriptionData subscriptionData,\n        final long timeoutMillis)\n        throws InterruptedException, RemotingTimeoutException, RemotingSendRequestException,\n        RemotingConnectException, MQClientException {\n        RemotingCommand request = RemotingCommand.createRequestCommand(RequestCode.CHECK_CLIENT_CONFIG, null);\n\n        CheckClientRequestBody requestBody = new CheckClientRequestBody();\n        requestBody.setClientId(clientId);\n        requestBody.setGroup(consumerGroup);\n        requestBody.setSubscriptionData(subscriptionData);\n\n        request.setBody(requestBody.encode());\n\n        RemotingCommand response = this.remotingClient.invokeSync(MixAll.brokerVIPChannel(this.clientConfig.isVipChannelEnabled(), brokerAddr), request, timeoutMillis);\n\n        assert response != null;\n\n        if (ResponseCode.SUCCESS != response.getCode()) {\n            throw new MQClientException(response.getCode(), response.getRemark());\n        }\n    }\n\n    public boolean resumeCheckHalfMessage(final String addr, String msgId,\n        final long timeoutMillis) throws RemotingException, InterruptedException {\n        ResumeCheckHalfMessageRequestHeader requestHeader = new ResumeCheckHalfMessageRequestHeader();\n        requestHeader.setMsgId(msgId);\n\n        RemotingCommand request = RemotingCommand.createRequestCommand(RequestCode.RESUME_CHECK_HALF_MESSAGE, requestHeader);\n\n        RemotingCommand response = this.remotingClient.invokeSync(MixAll.brokerVIPChannel(this.clientConfig.isVipChannelEnabled(), addr),\n            request, timeoutMillis);\n        assert response != null;\n        switch (response.getCode()) {\n            case ResponseCode.SUCCESS: {\n                return true;\n            }\n            default:\n                log.error(\"Failed to resume half message check logic. Remark={}\", response.getRemark());\n                return false;\n        }\n    }\n\n","fileReadMetaData":{"startLine":1,"endLine":3000,"totalLines":3296,"remainingLines":296},"updatedFilePath":"/Users/mandixit5/Documents/running-swe-polybench/apache__rocketmq-7532/client/src/main/java/org/apache/rocketmq/client/impl/MQClientAPIImpl.java"},{"status":"success","message":"\nFile successfully read, file name LocalMessageService.java with file path: enc_file_88jgkl/Documents/running-swe-polybench/apache__rocketmq-7532/proxy/src/main/java/org/apache/rocketmq/proxy/service/message/LocalMessageService.java\n\n**File Read Information:**\n- Lines read: 1 to 479 (479 lines)\n- Total lines in file: 479\n- Remaining lines: 0\n\nContent:\n/*\n * Licensed to the Apache Software Foundation (ASF) under one or more\n * contributor license agreements.  See the NOTICE file distributed with\n * this work for additional information regarding copyright ownership.\n * The ASF licenses this file to You under the Apache License, Version 2.0\n * (the \"License\"); you may not use this file except in compliance with\n * the License.  You may obtain a copy of the License at\n *\n *     http://www.apache.org/licenses/LICENSE-2.0\n *\n * Unless required by applicable law or agreed to in writing, software\n * distributed under the License is distributed on an \"AS IS\" BASIS,\n * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.\n * See the License for the specific language governing permissions and\n * limitations under the License.\n */\npackage org.apache.rocketmq.proxy.service.message;\n\nimport io.netty.channel.ChannelHandlerContext;\nimport java.nio.ByteBuffer;\nimport java.util.ArrayList;\nimport java.util.BitSet;\nimport java.util.Collections;\nimport java.util.HashMap;\nimport java.util.List;\nimport java.util.Map;\nimport java.util.Set;\nimport java.util.concurrent.CompletableFuture;\nimport org.apache.commons.lang3.NotImplementedException;\nimport org.apache.rocketmq.broker.BrokerController;\nimport org.apache.rocketmq.client.consumer.AckResult;\nimport org.apache.rocketmq.client.consumer.AckStatus;\nimport org.apache.rocketmq.client.consumer.PopResult;\nimport org.apache.rocketmq.client.consumer.PopStatus;\nimport org.apache.rocketmq.client.consumer.PullResult;\nimport org.apache.rocketmq.client.producer.SendResult;\nimport org.apache.rocketmq.client.producer.SendStatus;\nimport org.apache.rocketmq.common.constant.LoggerName;\nimport org.apache.rocketmq.common.consumer.ReceiptHandle;\nimport org.apache.rocketmq.common.message.Message;\nimport org.apache.rocketmq.common.message.MessageBatch;\nimport org.apache.rocketmq.common.message.MessageClientIDSetter;\nimport org.apache.rocketmq.common.message.MessageConst;\nimport org.apache.rocketmq.common.message.MessageDecoder;\nimport org.apache.rocketmq.common.message.MessageExt;\nimport org.apache.rocketmq.common.message.MessageQueue;\nimport org.apache.rocketmq.proxy.common.ProxyContext;\nimport org.apache.rocketmq.proxy.common.ProxyException;\nimport org.apache.rocketmq.proxy.common.ProxyExceptionCode;\nimport org.apache.rocketmq.proxy.service.channel.ChannelManager;\nimport org.apache.rocketmq.proxy.service.channel.InvocationContext;\nimport org.apache.rocketmq.proxy.service.channel.SimpleChannel;\nimport org.apache.rocketmq.proxy.service.route.AddressableMessageQueue;\nimport org.apache.rocketmq.remoting.RPCHook;\nimport org.apache.rocketmq.remoting.protocol.RemotingCommand;\nimport org.apache.rocketmq.remoting.protocol.RequestCode;\nimport org.apache.rocketmq.remoting.protocol.ResponseCode;\nimport org.apache.rocketmq.remoting.protocol.body.BatchAck;\nimport org.apache.rocketmq.remoting.protocol.body.BatchAckMessageRequestBody;\nimport org.apache.rocketmq.remoting.protocol.body.LockBatchRequestBody;\nimport org.apache.rocketmq.remoting.protocol.body.UnlockBatchRequestBody;\nimport org.apache.rocketmq.remoting.protocol.header.AckMessageRequestHeader;\nimport org.apache.rocketmq.remoting.protocol.header.ChangeInvisibleTimeRequestHeader;\nimport org.apache.rocketmq.remoting.protocol.header.ChangeInvisibleTimeResponseHeader;\nimport org.apache.rocketmq.remoting.protocol.header.ConsumerSendMsgBackRequestHeader;\nimport org.apache.rocketmq.remoting.protocol.header.EndTransactionRequestHeader;\nimport org.apache.rocketmq.remoting.protocol.header.ExtraInfoUtil;\nimport org.apache.rocketmq.remoting.protocol.header.GetMaxOffsetRequestHeader;\nimport org.apache.rocketmq.remoting.protocol.header.GetMinOffsetRequestHeader;\nimport org.apache.rocketmq.remoting.protocol.header.PopMessageRequestHeader;\nimport org.apache.rocketmq.remoting.protocol.header.PopMessageResponseHeader;\nimport org.apache.rocketmq.remoting.protocol.header.PullMessageRequestHeader;\nimport org.apache.rocketmq.remoting.protocol.header.QueryConsumerOffsetRequestHeader;\nimport org.apache.rocketmq.remoting.protocol.header.SendMessageRequestHeader;\nimport org.apache.rocketmq.remoting.protocol.header.SendMessageResponseHeader;\nimport org.apache.rocketmq.remoting.protocol.header.UpdateConsumerOffsetRequestHeader;\nimport org.apache.rocketmq.logging.org.slf4j.Logger;\nimport org.apache.rocketmq.logging.org.slf4j.LoggerFactory;\n\npublic class LocalMessageService implements MessageService {\n    private static final Logger log = LoggerFactory.getLogger(LoggerName.PROXY_LOGGER_NAME);\n    private final BrokerController brokerController;\n    private final ChannelManager channelManager;\n\n    public LocalMessageService(BrokerController brokerController, ChannelManager channelManager, RPCHook rpcHook) {\n        this.brokerController = brokerController;\n        this.channelManager = channelManager;\n    }\n\n    @Override\n    public CompletableFuture> sendMessage(ProxyContext ctx, AddressableMessageQueue messageQueue,\n        List msgList, SendMessageRequestHeader requestHeader, long timeoutMillis) {\n        byte[] body;\n        String messageId;\n        if (msgList.size() > 1) {\n            requestHeader.setBatch(true);\n            MessageBatch msgBatch = MessageBatch.generateFromList(msgList);\n            MessageClientIDSetter.setUniqID(msgBatch);\n            body = msgBatch.encode();\n            msgBatch.setBody(body);\n            messageId = MessageClientIDSetter.getUniqID(msgBatch);\n        } else {\n            Message message = msgList.get(0);\n            body = message.getBody();\n            messageId = MessageClientIDSetter.getUniqID(message);\n        }\n        RemotingCommand request = LocalRemotingCommand.createRequestCommand(RequestCode.SEND_MESSAGE, requestHeader, ctx.getLanguage());\n        request.setBody(body);\n        CompletableFuture future = new CompletableFuture();\n        SimpleChannel channel = channelManager.createInvocationChannel(ctx);\n        InvocationContext invocationContext = new InvocationContext(future);\n        channel.registerInvocationContext(request.getOpaque(), invocationContext);\n        ChannelHandlerContext simpleChannelHandlerContext = channel.getChannelHandlerContext();\n        try {\n            RemotingCommand response = brokerController.getSendMessageProcessor().processRequest(simpleChannelHandlerContext, request);\n            if (response != null) {\n                invocationContext.handle(response);\n                channel.eraseInvocationContext(request.getOpaque());\n            }\n        } catch (Exception e) {\n            future.completeExceptionally(e);\n            channel.eraseInvocationContext(request.getOpaque());\n            log.error(\"Failed to process sendMessage command\", e);\n        }\n        return future.thenApply(r -> {\n            SendResult sendResult = new SendResult();\n            SendMessageResponseHeader responseHeader = (SendMessageResponseHeader) r.readCustomHeader();\n            SendStatus sendStatus;\n            switch (r.getCode()) {\n                case ResponseCode.FLUSH_DISK_TIMEOUT: {\n                    sendStatus = SendStatus.FLUSH_DISK_TIMEOUT;\n                    break;\n                }\n                case ResponseCode.FLUSH_SLAVE_TIMEOUT: {\n                    sendStatus = SendStatus.FLUSH_SLAVE_TIMEOUT;\n                    break;\n                }\n                case ResponseCode.SLAVE_NOT_AVAILABLE: {\n                    sendStatus = SendStatus.SLAVE_NOT_AVAILABLE;\n                    break;\n                }\n                case ResponseCode.SUCCESS: {\n                    sendStatus = SendStatus.SEND_OK;\n                    break;\n                }\n                default: {\n                    throw new ProxyException(ProxyExceptionCode.INTERNAL_SERVER_ERROR, r.getRemark());\n                }\n            }\n            sendResult.setSendStatus(sendStatus);\n            sendResult.setMsgId(messageId);\n            sendResult.setMessageQueue(new MessageQueue(requestHeader.getTopic(), brokerController.getBrokerConfig().getBrokerName(), requestHeader.getQueueId()));\n            sendResult.setQueueOffset(responseHeader.getQueueOffset());\n            sendResult.setTransactionId(responseHeader.getTransactionId());\n            sendResult.setOffsetMsgId(responseHeader.getMsgId());\n            return Collections.singletonList(sendResult);\n        });\n    }\n\n    @Override\n    public CompletableFuture sendMessageBack(ProxyContext ctx, ReceiptHandle handle, String messageId,\n        ConsumerSendMsgBackRequestHeader requestHeader, long timeoutMillis) {\n        SimpleChannel channel = channelManager.createChannel(ctx);\n        ChannelHandlerContext channelHandlerContext = channel.getChannelHandlerContext();\n        RemotingCommand command = LocalRemotingCommand.createRequestCommand(RequestCode.CONSUMER_SEND_MSG_BACK, requestHeader, ctx.getLanguage());\n        CompletableFuture future = new CompletableFuture();\n        try {\n            RemotingCommand response = brokerController.getSendMessageProcessor()\n                .processRequest(channelHandlerContext, command);\n            future.complete(response);\n        } catch (Exception e) {\n            log.error(\"Fail to process sendMessageBack command\", e);\n            future.completeExceptionally(e);\n        }\n        return future;\n    }\n\n    @Override\n    public CompletableFuture endTransactionOneway(ProxyContext ctx, String brokerName, EndTransactionRequestHeader requestHeader,\n        long timeoutMillis) {\n        CompletableFuture future = new CompletableFuture();\n        SimpleChannel channel = channelManager.createChannel(ctx);\n        ChannelHandlerContext channelHandlerContext = channel.getChannelHandlerContext();\n        RemotingCommand command = LocalRemotingCommand.createRequestCommand(RequestCode.END_TRANSACTION, requestHeader, ctx.getLanguage());\n        try {\n            brokerController.getEndTransactionProcessor()\n                .processRequest(channelHandlerContext, command);\n            future.complete(null);\n        } catch (Exception e) {\n            future.completeExceptionally(e);\n        }\n        return future;\n    }\n\n    @Override\n    public CompletableFuture popMessage(ProxyContext ctx, AddressableMessageQueue messageQueue,\n        PopMessageRequestHeader requestHeader, long timeoutMillis) {\n        requestHeader.setBornTime(System.currentTimeMillis());\n        RemotingCommand request = LocalRemotingCommand.createRequestCommand(RequestCode.POP_MESSAGE, requestHeader, ctx.getLanguage());\n        CompletableFuture future = new CompletableFuture();\n        SimpleChannel channel = channelManager.createInvocationChannel(ctx);\n        InvocationContext invocationContext = new InvocationContext(future);\n        channel.registerInvocationContext(request.getOpaque(), invocationContext);\n        ChannelHandlerContext simpleChannelHandlerContext = channel.getChannelHandlerContext();\n        try {\n            RemotingCommand response = brokerController.getPopMessageProcessor().processRequest(simpleChannelHandlerContext, request);\n            if (response != null) {\n                invocationContext.handle(response);\n                channel.eraseInvocationContext(request.getOpaque());\n            }\n        } catch (Exception e) {\n            future.completeExceptionally(e);\n            channel.eraseInvocationContext(request.getOpaque());\n            log.error(\"Failed to process popMessage command\", e);\n        }\n        return future.thenApply(r -> {\n            PopStatus popStatus;\n            List messageExtList = new ArrayList();\n            switch (r.getCode()) {\n                case ResponseCode.SUCCESS:\n                    popStatus = PopStatus.FOUND;\n                    ByteBuffer byteBuffer = ByteBuffer.wrap(r.getBody());\n                    messageExtList = MessageDecoder.decodesBatch(\n                        byteBuffer,\n                        true,\n                        false,\n                        true\n                    );\n                    break;\n                case ResponseCode.POLLING_FULL:\n                    popStatus = PopStatus.POLLING_FULL;\n                    break;\n                case ResponseCode.POLLING_TIMEOUT:\n                case ResponseCode.PULL_NOT_FOUND:\n                    popStatus = PopStatus.POLLING_NOT_FOUND;\n                    break;\n                default:\n                    throw new ProxyException(ProxyExceptionCode.INTERNAL_SERVER_ERROR, r.getRemark());\n            }\n            PopResult popResult = new PopResult(popStatus, messageExtList);\n            PopMessageResponseHeader responseHeader = (PopMessageResponseHeader) r.readCustomHeader();\n\n            if (popStatus == PopStatus.FOUND) {\n                Map startOffsetInfo;\n                Map> msgOffsetInfo;\n                Map orderCountInfo;\n                popResult.setInvisibleTime(responseHeader.getInvisibleTime());\n                popResult.setPopTime(responseHeader.getPopTime());\n                startOffsetInfo = ExtraInfoUtil.parseStartOffsetInfo(responseHeader.getStartOffsetInfo());\n                msgOffsetInfo = ExtraInfoUtil.parseMsgOffsetInfo(responseHeader.getMsgOffsetInfo());\n                orderCountInfo = ExtraInfoUtil.parseOrderCountInfo(responseHeader.getOrderCountInfo());\n                // \n                Map> sortMap = new HashMap(16);\n                for (MessageExt messageExt : messageExtList) {\n                    // Value of POP_CK is used to determine whether it is a pop retry,\n                    // cause topic could be rewritten by broker.\n                    String key = ExtraInfoUtil.getStartOffsetInfoMapKey(messageExt.getTopic(),\n                        messageExt.getProperty(MessageConst.PROPERTY_POP_CK), messageExt.getQueueId());\n                    if (!sortMap.containsKey(key)) {\n                        sortMap.put(key, new ArrayList(4));\n                    }\n                    sortMap.get(key).add(messageExt.getQueueOffset());\n                }\n                Map map = new HashMap(5);\n                for (MessageExt messageExt : messageExtList) {\n                    if (startOffsetInfo == null) {\n                        // we should set the check point info to extraInfo field , if the command is popMsg\n                        // find pop ck offset\n                        String key = messageExt.getTopic() + messageExt.getQueueId();\n                        if (!map.containsKey(messageExt.getTopic() + messageExt.getQueueId())) {\n                            map.put(key, ExtraInfoUtil.buildExtraInfo(messageExt.getQueueOffset(), responseHeader.getPopTime(), responseHeader.getInvisibleTime(), responseHeader.getReviveQid(),\n                                messageExt.getTopic(), messageQueue.getBrokerName(), messageExt.getQueueId()));\n                        }\n                        messageExt.getProperties().put(MessageConst.PROPERTY_POP_CK, map.get(key) + MessageConst.KEY_SEPARATOR + messageExt.getQueueOffset());\n                    } else {\n                        if (messageExt.getProperty(MessageConst.PROPERTY_POP_CK) == null) {\n                            String key = ExtraInfoUtil.getStartOffsetInfoMapKey(messageExt.getTopic(), messageExt.getQueueId());\n                            int index = sortMap.get(key).indexOf(messageExt.getQueueOffset());\n                            Long msgQueueOffset = msgOffsetInfo.get(key).get(index);\n                            if (msgQueueOffset != messageExt.getQueueOffset()) {\n                                log.warn(\"Queue offset [{}] of msg is strange, not equal to the stored in msg, {}\", msgQueueOffset, messageExt);\n                            }\n\n                            messageExt.getProperties().put(MessageConst.PROPERTY_POP_CK,\n                                ExtraInfoUtil.buildExtraInfo(startOffsetInfo.get(key), responseHeader.getPopTime(), responseHeader.getInvisibleTime(),\n                                    responseHeader.getReviveQid(), messageExt.getTopic(), messageQueue.getBrokerName(), messageExt.getQueueId(), msgQueueOffset)\n                            );\n                            if (requestHeader.isOrder() && orderCountInfo != null) {\n                                Integer count = orderCountInfo.get(key);\n                                if (count != null && count > 0) {\n                                    messageExt.setReconsumeTimes(count);\n                                }\n                            }\n                        }\n                    }\n                    messageExt.getProperties().computeIfAbsent(MessageConst.PROPERTY_FIRST_POP_TIME, k -> String.valueOf(responseHeader.getPopTime()));\n                    messageExt.setBrokerName(messageExt.getBrokerName());\n                    messageExt.setTopic(messageQueue.getTopic());\n                }\n            }\n            return popResult;\n        });\n    }\n\n    @Override\n    public CompletableFuture changeInvisibleTime(ProxyContext ctx, ReceiptHandle handle, String messageId,\n        ChangeInvisibleTimeRequestHeader requestHeader, long timeoutMillis) {\n        SimpleChannel channel = channelManager.createChannel(ctx);\n        ChannelHandlerContext channelHandlerContext = channel.getChannelHandlerContext();\n        RemotingCommand command = LocalRemotingCommand.createRequestCommand(RequestCode.CHANGE_MESSAGE_INVISIBLETIME, requestHeader, ctx.getLanguage());\n        CompletableFuture future = new CompletableFuture();\n        try {\n            RemotingCommand response = brokerController.getChangeInvisibleTimeProcessor()\n                .processRequest(channelHandlerContext, command);\n            future.complete(response);\n        } catch (Exception e) {\n            log.error(\"Fail to process changeInvisibleTime command\", e);\n            future.completeExceptionally(e);\n        }\n        return future.thenApply(r -> {\n            ChangeInvisibleTimeResponseHeader responseHeader = (ChangeInvisibleTimeResponseHeader) r.readCustomHeader();\n            AckResult ackResult = new AckResult();\n            if (ResponseCode.SUCCESS == r.getCode()) {\n                ackResult.setStatus(AckStatus.OK);\n            } else {\n                ackResult.setStatus(AckStatus.NO_EXIST);\n            }\n            ackResult.setPopTime(responseHeader.getPopTime());\n            ackResult.setExtraInfo(ReceiptHandle.builder()\n                .startOffset(handle.getStartOffset())\n                .retrieveTime(responseHeader.getPopTime())\n                .invisibleTime(responseHeader.getInvisibleTime())\n                .reviveQueueId(responseHeader.getReviveQid())\n                .topicType(handle.getTopicType())\n                .brokerName(handle.getBrokerName())\n                .queueId(handle.getQueueId())\n                .offset(handle.getOffset())\n                .build()\n                .encode());\n            return ackResult;\n        });\n    }\n\n    @Override\n    public CompletableFuture ackMessage(ProxyContext ctx, ReceiptHandle handle, String messageId,\n        AckMessageRequestHeader requestHeader, long timeoutMillis) {\n        SimpleChannel channel = channelManager.createChannel(ctx);\n        ChannelHandlerContext channelHandlerContext = channel.getChannelHandlerContext();\n        RemotingCommand command = LocalRemotingCommand.createRequestCommand(RequestCode.ACK_MESSAGE, requestHeader, ctx.getLanguage());\n        CompletableFuture future = new CompletableFuture();\n        try {\n            RemotingCommand response = brokerController.getAckMessageProcessor()\n                .processRequest(channelHandlerContext, command);\n            future.complete(response);\n        } catch (Exception e) {\n            log.error(\"Fail to process ackMessage command\", e);\n            future.completeExceptionally(e);\n        }\n        return future.thenApply(r -> {\n            AckResult ackResult = new AckResult();\n            if (ResponseCode.SUCCESS == r.getCode()) {\n                ackResult.setStatus(AckStatus.OK);\n            } else {\n                ackResult.setStatus(AckStatus.NO_EXIST);\n            }\n            return ackResult;\n        });\n    }\n\n    @Override\n    public CompletableFuture batchAckMessage(ProxyContext ctx, List handleList,\n        String consumerGroup, String topic, long timeoutMillis) {\n        SimpleChannel channel = channelManager.createChannel(ctx);\n        ChannelHandlerContext channelHandlerContext = channel.getChannelHandlerContext();\n        RemotingCommand command = LocalRemotingCommand.createRequestCommand(RequestCode.BATCH_ACK_MESSAGE, null);\n\n        Map batchAckMap = new HashMap();\n        for (ReceiptHandleMessage receiptHandleMessage : handleList) {\n            String extraInfo = receiptHandleMessage.getReceiptHandle().getReceiptHandle();\n            String[] extraInfoData = ExtraInfoUtil.split(extraInfo);\n            String mergeKey = ExtraInfoUtil.getRetry(extraInfoData) + \"@\" +\n                ExtraInfoUtil.getQueueId(extraInfoData) + \"@\" +\n                ExtraInfoUtil.getCkQueueOffset(extraInfoData) + \"@\" +\n                ExtraInfoUtil.getPopTime(extraInfoData);\n            BatchAck bAck = batchAckMap.computeIfAbsent(mergeKey, k -> {\n                BatchAck newBatchAck = new BatchAck();\n                newBatchAck.setConsumerGroup(consumerGroup);\n                newBatchAck.setTopic(topic);\n                newBatchAck.setRetry(ExtraInfoUtil.getRetry(extraInfoData));\n                newBatchAck.setStartOffset(ExtraInfoUtil.getCkQueueOffset(extraInfoData));\n                newBatchAck.setQueueId(ExtraInfoUtil.getQueueId(extraInfoData));\n                newBatchAck.setReviveQueueId(ExtraInfoUtil.getReviveQid(extraInfoData));\n                newBatchAck.setPopTime(ExtraInfoUtil.getPopTime(extraInfoData));\n                newBatchAck.setInvisibleTime(ExtraInfoUtil.getInvisibleTime(extraInfoData));\n                newBatchAck.setBitSet(new BitSet());\n                return newBatchAck;\n            });\n            bAck.getBitSet().set((int) (ExtraInfoUtil.getQueueOffset(extraInfoData) - ExtraInfoUtil.getCkQueueOffset(extraInfoData)));\n        }\n        BatchAckMessageRequestBody requestBody = new BatchAckMessageRequestBody();\n        requestBody.setBrokerName(brokerController.getBrokerConfig().getBrokerName());\n        requestBody.setAcks(new ArrayList(batchAckMap.values()));\n\n        command.setBody(requestBody.encode());\n        CompletableFuture future = new CompletableFuture();\n        try {\n            RemotingCommand response = brokerController.getAckMessageProcessor()\n                .processRequest(channelHandlerContext, command);\n            future.complete(response);\n        } catch (Exception e) {\n            log.error(\"Fail to process batchAckMessage command\", e);\n            future.completeExceptionally(e);\n        }\n        return future.thenApply(r -> {\n            AckResult ackResult = new AckResult();\n            if (ResponseCode.SUCCESS == r.getCode()) {\n                ackResult.setStatus(AckStatus.OK);\n            } else {\n                ackResult.setStatus(AckStatus.NO_EXIST);\n            }\n            return ackResult;\n        });\n    }\n\n    @Override\n    public CompletableFuture pullMessage(ProxyContext ctx, AddressableMessageQueue messageQueue,\n        PullMessageRequestHeader requestHeader, long timeoutMillis) {\n        throw new NotImplementedException(\"pullMessage is not implemented in LocalMessageService\");\n    }\n\n    @Override\n    public CompletableFuture queryConsumerOffset(ProxyContext ctx, AddressableMessageQueue messageQueue,\n        QueryConsumerOffsetRequestHeader requestHeader, long timeoutMillis) {\n        throw new NotImplementedException(\"queryConsumerOffset is not implemented in LocalMessageService\");\n    }\n\n    @Override\n    public CompletableFuture updateConsumerOffset(ProxyContext ctx, AddressableMessageQueue messageQueue,\n        UpdateConsumerOffsetRequestHeader requestHeader, long timeoutMillis) {\n        throw new NotImplementedException(\"updateConsumerOffset is not implemented in LocalMessageService\");\n    }\n\n    @Override\n    public CompletableFuture> lockBatchMQ(ProxyContext ctx, AddressableMessageQueue messageQueue,\n        LockBatchRequestBody requestBody, long timeoutMillis) {\n        throw new NotImplementedException(\"lockBatchMQ is not implemented in LocalMessageService\");\n    }\n\n    @Override\n    public CompletableFuture unlockBatchMQ(ProxyContext ctx, AddressableMessageQueue messageQueue,\n        UnlockBatchRequestBody requestBody, long timeoutMillis) {\n        throw new NotImplementedException(\"unlockBatchMQ is not implemented in LocalMessageService\");\n    }\n\n    @Override\n    public CompletableFuture getMaxOffset(ProxyContext ctx, AddressableMessageQueue messageQueue,\n        GetMaxOffsetRequestHeader requestHeader, long timeoutMillis) {\n        throw new NotImplementedException(\"getMaxOffset is not implemented in LocalMessageService\");\n    }\n\n    @Override\n    public CompletableFuture getMinOffset(ProxyContext ctx, AddressableMessageQueue messageQueue,\n        GetMinOffsetRequestHeader requestHeader, long timeoutMillis) {\n        throw new NotImplementedException(\"getMinOffset is not implemented in LocalMessageService\");\n    }\n\n    @Override\n    public CompletableFuture request(ProxyContext ctx, String brokerName, RemotingCommand request,\n        long timeoutMillis) {\n        throw new NotImplementedException(\"request is not implemented in LocalMessageService\");\n    }\n\n    @Override\n    public CompletableFuture requestOneway(ProxyContext ctx, String brokerName, RemotingCommand request,\n        long timeoutMillis) {\n        throw new NotImplementedException(\"requestOneway is not implemented in LocalMessageService\");\n    }\n}\n\n","fileReadMetaData":{"startLine":1,"endLine":479,"totalLines":479,"remainingLines":0},"updatedFilePath":"/Users/mandixit5/Documents/running-swe-polybench/apache__rocketmq-7532/proxy/src/main/java/org/apache/rocketmq/proxy/service/message/LocalMessageService.java"}]}
```

8. **Tool call: grep**
Input:
```json
{
  "pattern": "getStartOffsetInfoMapKey|buildExtraInfo",
  "searchPath": "/running-swe-polybench/apache__rocketmq-7532/remoting/src/main/java/org/apache/rocketmq/remoting/protocol/header/ExtraInfoUtil.java",
  "outputMode": "matches",
  "context": 8,
  "headLimit": 200,
  "toolPurpose": "- I need to inspect PopCk key and receipt-handle construction helpers to ensure stale metadata can be replaced without breaking retry-topic handling."
}
```
Output:
```
{"success":false,"error":"Search failed","details":"spawn ENOTDIR","code":"ENOTDIR","context":"Error occurred while searching: /running-swe-polybench/apache__rocketmq-7532/remoting/src/main/java/org/apache/rocketmq/remoting/protocol/header/ExtraInfoUtil.java"}
```

9. **Tool call: grep**
Input:
```json
{
  "pattern": "getStartOffsetInfoMapKey|buildExtraInfo",
  "searchPath": "/running-swe-polybench/apache__rocketmq-7532/remoting/src/main/java",
  "outputMode": "grouped",
  "glob": [
    "**/ExtraInfoUtil.java"
  ],
  "context": 6,
  "headLimit": 200,
  "toolPurpose": "- I need to inspect PopCk key and receipt-handle construction helpers to ensure stale metadata can be replaced without breaking retry-topic handling."
}
```
Output:
```
{"success":true,"mode":"content","numFiles":1,"numLines":4,"pagination":{"offset":0,"limit":200,"returned":4,"total":4,"hasMore":false},"matchesByFile":{"org/apache/rocketmq/remoting/protocol/header/ExtraInfoUtil.java":[{"file":"org/apache/rocketmq/remoting/protocol/header/ExtraInfoUtil.java","line":110,"content":"public static String buildExtraInfo(long ckQueueOffset, long popTime, long invisibleTime, int reviveQid, String topic, String brokerName, int queueId) {","contextBefore":[{"line":104,"content":"if (extraInfoStrs == null || extraInfoStrs.length (4));"},{"line":261,"content":"}"},{"line":262,"content":"sortMap.get(key).add(messageExt.getQueueOffset());"}],"matches":["PROPERTY_POP_CK"]},{"file":"proxy/src/main/java/org/apache/rocketmq/proxy/service/message/LocalMessageService.java","line":274,"content":"messageExt.getProperties().put(MessageConst.PROPERTY_POP_CK, map.get(key) + MessageConst.KEY_SEPARATOR + messageExt.getQueueOffset());","contextBefore":[{"line":270,"content":"if (!map.containsKey(messageExt.getTopic() + messageExt.getQueueId())) {"},{"line":271,"content":"map.put(key, ExtraInfoUtil.buildExtraInfo(messageExt.getQueueOffset(), responseHeader.getPopTime(), responseHeader.getInvisibleTime(), responseHeader.getReviveQid(),"},{"line":272,"content":"messageExt.getTopic(), messageQueue.getBrokerName(), messageExt.getQueueId()));"},{"line":273,"content":"}"}],"contextAfter":[{"line":275,"content":"} else {"}],"matches":["PROPERTY_POP_CK"]},{"file":"proxy/src/main/java/org/apache/rocketmq/proxy/service/message/LocalMessageService.java","line":276,"content":"if (messageExt.getProperty(MessageConst.PROPERTY_POP_CK) == null) {","contextBefore":[{"line":275,"content":"} else {"}],"contextAfter":[{"line":277,"content":"String key = ExtraInfoUtil.getStartOffsetInfoMapKey(messageExt.getTopic(), messageExt.getQueueId());"},{"line":278,"content":"int index = sortMap.get(key).indexOf(messageExt.getQueueOffset());"},{"line":279,"content":"Long msgQueueOffset = msgOffsetInfo.get(key).get(index);"},{"line":280,"content":"if (msgQueueOffset != messageExt.getQueueOffset()) {"}],"matches":["PROPERTY_POP_CK"]},{"file":"proxy/src/main/java/org/apache/rocketmq/proxy/service/message/LocalMessageService.java","line":284,"content":"messageExt.getProperties().put(MessageConst.PROPERTY_POP_CK,","contextBefore":[{"line":280,"content":"if (msgQueueOffset != messageExt.getQueueOffset()) {"},{"line":281,"content":"log.warn(\"Queue offset [{}] of msg is strange, not equal to the stored in msg, {}\", msgQueueOffset, messageExt);"},{"line":282,"content":"}"},{"line":283,"content":""}],"contextAfter":[{"line":285,"content":"ExtraInfoUtil.buildExtraInfo(startOffsetInfo.get(key), responseHeader.getPopTime(), responseHeader.getInvisibleTime(),"},{"line":286,"content":"responseHeader.getReviveQid(), messageExt.getTopic(), messageQueue.getBrokerName(), messageExt.getQueueId(), msgQueueOffset)"},{"line":287,"content":");"},{"line":288,"content":"if (requestHeader.isOrder() && orderCountInfo != null) {"}],"matches":["PROPERTY_POP_CK"]}],"common/src/main/java/org/apache/rocketmq/common/message/MessageAccessor.java":[{"file":"common/src/main/java/org/apache/rocketmq/common/message/MessageAccessor.java","line":24,"content":"public static void clearProperty(final Message msg, final String name) {","contextBefore":[{"line":20,"content":"import java.util.Map;"},{"line":21,"content":""},{"line":22,"content":"public class MessageAccessor {"},{"line":23,"content":""}],"matches":["clearProperty"]},{"file":"common/src/main/java/org/apache/rocketmq/common/message/MessageAccessor.java","line":25,"content":"msg.clearProperty(name);","contextAfter":[{"line":26,"content":"}"},{"line":27,"content":""},{"line":28,"content":"public static void setProperties(final Message msg, Map properties) {"},{"line":29,"content":"msg.setProperties(properties);"}],"matches":["clearProperty"]}],"broker/src/main/java/org/apache/rocketmq/broker/util/HookUtils.java":[{"file":"broker/src/main/java/org/apache/rocketmq/broker/util/HookUtils.java","line":161,"content":"MessageAccessor.clearProperty(msg, MessageConst.PROPERTY_TIMER_DELIVER_MS);","contextBefore":[{"line":157,"content":""},{"line":158,"content":"public static boolean checkIfTimerMessage(MessageExtBrokerInner msg) {"},{"line":159,"content":"if (msg.getDelayTimeLevel() > 0) {"},{"line":160,"content":"if (null != msg.getProperty(MessageConst.PROPERTY_TIMER_DELIVER_MS)) {"}],"contextAfter":[{"line":162,"content":"}"},{"line":163,"content":"if (null != msg.getProperty(MessageConst.PROPERTY_TIMER_DELAY_SEC)) {"}],"matches":["clearProperty"]},{"file":"broker/src/main/java/org/apache/rocketmq/broker/util/HookUtils.java","line":164,"content":"MessageAccessor.clearProperty(msg, MessageConst.PROPERTY_TIMER_DELAY_SEC);","contextBefore":[{"line":162,"content":"}"},{"line":163,"content":"if (null != msg.getProperty(MessageConst.PROPERTY_TIMER_DELAY_SEC)) {"}],"contextAfter":[{"line":165,"content":"}"},{"line":166,"content":"if (null != msg.getProperty(MessageConst.PROPERTY_TIMER_DELAY_MS)) {"}],"matches":["clearProperty"]},{"file":"broker/src/main/java/org/apache/rocketmq/broker/util/HookUtils.java","line":167,"content":"MessageAccessor.clearProperty(msg, MessageConst.PROPERTY_TIMER_DELAY_MS);","contextBefore":[{"line":165,"content":"}"},{"line":166,"content":"if (null != msg.getProperty(MessageConst.PROPERTY_TIMER_DELAY_MS)) {"}],"contextAfter":[{"line":168,"content":"}"},{"line":169,"content":"return false;"},{"line":170,"content":"//return this.defaultMessageStore.getMessageStoreConfig().isTimerInterceptDelayLevel();"},{"line":171,"content":"}"}],"matches":["clearProperty"]}],"common/src/main/java/org/apache/rocketmq/common/message/MessageExtBrokerInner.java":[{"file":"common/src/main/java/org/apache/rocketmq/common/message/MessageExtBrokerInner.java","line":63,"content":"super.clearProperty(name);","contextBefore":[{"line":59,"content":"}"},{"line":60,"content":""},{"line":61,"content":""},{"line":62,"content":"public void deleteProperty(String name) {"}],"contextAfter":[{"line":64,"content":"if (propertiesString != null) {"},{"line":65,"content":"int idx0 = 0;"},{"line":66,"content":"int idx1;"},{"line":67,"content":"int idx2;"}],"matches":["clearProperty"]},{"file":"common/src/main/java/org/apache/rocketmq/common/message/MessageExtBrokerInner.java","line":127,"content":"String waitStoreMsgOKValue = this.getProperties().remove(MessageConst.PROPERTY_WAIT_STORE_MSG_OK);","contextBefore":[{"line":123,"content":"public void removeWaitStorePropertyString() {"},{"line":124,"content":"if (this.getProperties().containsKey(MessageConst.PROPERTY_WAIT_STORE_MSG_OK)) {"},{"line":125,"content":"// There is no need to store \"WAIT=true\", remove it from propertiesString to save 9 bytes for each message."},{"line":126,"content":"// It works for most case. In some cases msgInner.setPropertiesString invoked later and replace it."}],"contextAfter":[{"line":128,"content":"this.setPropertiesString(MessageDecoder.messageProperties2String(this.getProperties()));"},{"line":129,"content":"// Reput to properties, since msgInner.isWaitStoreMsgOK() will be invoked later"},{"line":130,"content":"this.getProperties().put(MessageConst.PROPERTY_WAIT_STORE_MSG_OK, waitStoreMsgOKValue);"},{"line":131,"content":"} else {"}],"matches":["remove(MessageConst.PROPERTY"]}],"common/src/main/java/org/apache/rocketmq/common/message/MessageExt.java":[{"file":"common/src/main/java/org/apache/rocketmq/common/message/MessageExt.java","line":273,"content":"clearProperty(MessageConst.PROPERTY_TRANSIENT_TOPIC_CONFIG);","contextBefore":[{"line":269,"content":"* @param topicSysFlag"},{"line":270,"content":"*/"},{"line":271,"content":"public void setTopicSysFlag(Integer topicSysFlag) {"},{"line":272,"content":"if (topicSysFlag == null) {"}],"contextAfter":[{"line":274,"content":"} else {"},{"line":275,"content":"putProperty(MessageConst.PROPERTY_TRANSIENT_TOPIC_CONFIG, String.valueOf(topicSysFlag));"},{"line":276,"content":"}"},{"line":277,"content":"}"}],"matches":["clearProperty"]},{"file":"common/src/main/java/org/apache/rocketmq/common/message/MessageExt.java","line":301,"content":"clearProperty(MessageConst.PROPERTY_TRANSIENT_GROUP_CONFIG);","contextBefore":[{"line":297,"content":"* @param groupSysFlag"},{"line":298,"content":"*/"},{"line":299,"content":"public void setGroupSysFlag(Integer groupSysFlag) {"},{"line":300,"content":"if (groupSysFlag == null) {"}],"contextAfter":[{"line":302,"content":"} else {"},{"line":303,"content":"putProperty(MessageConst.PROPERTY_TRANSIENT_GROUP_CONFIG, String.valueOf(groupSysFlag));"},{"line":304,"content":"}"},{"line":305,"content":"}"}],"matches":["clearProperty"]}],"broker/src/main/java/org/apache/rocketmq/broker/schedule/ScheduleMessageService.java":[{"file":"broker/src/main/java/org/apache/rocketmq/broker/schedule/ScheduleMessageService.java","line":351,"content":"MessageAccessor.clearProperty(msgInner, MessageConst.PROPERTY_DELAY_TIME_LEVEL);","contextBefore":[{"line":347,"content":"msgInner.setStoreHost(msgExt.getStoreHost());"},{"line":348,"content":"msgInner.setReconsumeTimes(msgExt.getReconsumeTimes());"},{"line":349,"content":""},{"line":350,"content":"msgInner.setWaitStoreMsgOK(false);"}],"matches":["clearProperty"]},{"file":"broker/src/main/java/org/apache/rocketmq/broker/schedule/ScheduleMessageService.java","line":352,"content":"MessageAccessor.clearProperty(msgInner, MessageConst.PROPERTY_TIMER_DELIVER_MS);","matches":["clearProperty"]},{"file":"broker/src/main/java/org/apache/rocketmq/broker/schedule/ScheduleMessageService.java","line":353,"content":"MessageAccessor.clearProperty(msgInner, MessageConst.PROPERTY_TIMER_DELAY_SEC);","contextAfter":[{"line":354,"content":""},{"line":355,"content":"msgInner.setTopic(msgInner.getProperty(MessageConst.PROPERTY_REAL_TOPIC));"},{"line":356,"content":""},{"line":357,"content":"String queueIdStr = msgInner.getProperty(MessageConst.PROPERTY_REAL_QUEUE_ID);"}],"matches":["clearProperty"]}],"common/src/main/java/org/apache/rocketmq/common/message/MessageConst.java":[{"file":"common/src/main/java/org/apache/rocketmq/common/message/MessageConst.java","line":60,"content":"public static final String PROPERTY_POP_CK = \"POP_CK\";","contextBefore":[{"line":56,"content":"public static final String PROPERTY_REPLY_MESSAGE_ARRIVE_TIME = \"ARRIVE_TIME\";"},{"line":57,"content":"public static final String PROPERTY_PUSH_REPLY_TIME = \"PUSH_REPLY_TIME\";"},{"line":58,"content":"public static final String PROPERTY_CLUSTER = \"CLUSTER\";"},{"line":59,"content":"public static final String PROPERTY_MESSAGE_TYPE = \"MSG_TYPE\";"}],"matches":["PROPERTY_POP_CK"]},{"file":"common/src/main/java/org/apache/rocketmq/common/message/MessageConst.java","line":61,"content":"public static final String PROPERTY_POP_CK_OFFSET = \"POP_CK_OFFSET\";","contextAfter":[{"line":62,"content":"public static final String PROPERTY_FIRST_POP_TIME = \"1ST_POP_TIME\";"},{"line":63,"content":"public static final String PROPERTY_SHARDING_KEY = \"__SHARDINGKEY\";"},{"line":64,"content":"public static final String PROPERTY_FORWARD_QUEUE_ID = \"PROPERTY_FORWARD_QUEUE_ID\";"},{"line":65,"content":"public static final String PROPERTY_REDIRECT = \"REDIRECT\";"}],"matches":["PROPERTY_POP_CK"]},{"file":"common/src/main/java/org/apache/rocketmq/common/message/MessageConst.java","line":91,"content":"public static final HashSet STRING_HASH_SET = new HashSet(64);","contextBefore":[{"line":87,"content":"public static final String PROPERTY_TRANSIENT_GROUP_CONFIG = PROPERTY_TRANSIENT_PREFIX + \"GROUP_SYS_FLAG\";"},{"line":88,"content":""},{"line":89,"content":"public static final String KEY_SEPARATOR = \" \";"},{"line":90,"content":""}],"contextAfter":[{"line":92,"content":""},{"line":93,"content":"public static final String PROPERTY_TIMER_ENQUEUE_MS = \"TIMER_ENQUEUE_MS\";"},{"line":94,"content":"public static final String PROPERTY_TIMER_DEQUEUE_MS = \"TIMER_DEQUEUE_MS\";"},{"line":95,"content":"public static final String PROPERTY_TIMER_ROLL_TIMES = \"TIMER_ROLL_TIMES\";"}],"matches":["STRING_HASH_SET"]},{"file":"common/src/main/java/org/apache/rocketmq/common/message/MessageConst.java","line":109,"content":"STRING_HASH_SET.add(PROPERTY_TRACE_SWITCH);","contextBefore":[{"line":105,"content":"public static final String PROPERTY_DLQ_ORIGIN_TOPIC = \"DLQ_ORIGIN_TOPIC\";"},{"line":106,"content":"public static final String PROPERTY_DLQ_ORIGIN_MESSAGE_ID = \"DLQ_ORIGIN_MESSAGE_ID\";"},{"line":107,"content":""},{"line":108,"content":"static {"}],"matches":["STRING_HASH_SET"]},{"file":"common/src/main/java/org/apache/rocketmq/common/message/MessageConst.java","line":110,"content":"STRING_HASH_SET.add(PROPERTY_MSG_REGION);","matches":["STRING_HASH_SET"]},{"file":"common/src/main/java/org/apache/rocketmq/common/message/MessageConst.java","line":111,"content":"STRING_HASH_SET.add(PROPERTY_KEYS);","matches":["STRING_HASH_SET"]},{"file":"common/src/main/java/org/apache/rocketmq/common/message/MessageConst.java","line":112,"content":"STRING_HASH_SET.add(PROPERTY_TAGS);","matches":["STRING_HASH_SET"]},{"file":"common/src/main/java/org/apache/rocketmq/common/message/MessageConst.java","line":113,"content":"STRING_HASH_SET.add(PROPERTY_WAIT_STORE_MSG_OK);","matches":["STRING_HASH_SET"]},{"file":"common/src/main/java/org/apache/rocketmq/common/message/MessageConst.java","line":114,"content":"STRING_HASH_SET.add(PROPERTY_DELAY_TIME_LEVEL);","matches":["STRING_HASH_SET"]},{"file":"common/src/main/java/org/apache/rocketmq/common/message/MessageConst.java","line":115,"content":"STRING_HASH_SET.add(PROPERTY_RETRY_TOPIC);","matches":["STRING_HASH_SET"]},{"file":"common/src/main/java/org/apache/rocketmq/common/message/MessageConst.java","line":116,"content":"STRING_HASH_SET.add(PROPERTY_REAL_TOPIC);","matches":["STRING_HASH_SET"]},{"file":"common/src/main/java/org/apache/rocketmq/common/message/MessageConst.java","line":117,"content":"STRING_HASH_SET.add(PROPERTY_REAL_QUEUE_ID);","matches":["STRING_HASH_SET"]},{"file":"common/src/main/java/org/apache/rocketmq/common/message/MessageConst.java","line":118,"content":"STRING_HASH_SET.add(PROPERTY_TRANSACTION_PREPARED);","matches":["STRING_HASH_SET"]},{"file":"common/src/main/java/org/apache/rocketmq/common/message/MessageConst.java","line":119,"content":"STRING_HASH_SET.add(PROPERTY_PRODUCER_GROUP);","matches":["STRING_HASH_SET"]},{"file":"common/src/main/java/org/apache/rocketmq/common/message/MessageConst.java","line":120,"content":"STRING_HASH_SET.add(PROPERTY_MIN_OFFSET);","matches":["STRING_HASH_SET"]},{"file":"common/src/main/java/org/apache/rocketmq/common/message/MessageConst.java","line":121,"content":"STRING_HASH_SET.add(PROPERTY_MAX_OFFSET);","matches":["STRING_HASH_SET"]},{"file":"common/src/main/java/org/apache/rocketmq/common/message/MessageConst.java","line":122,"content":"STRING_HASH_SET.add(PROPERTY_BUYER_ID);","matches":["STRING_HASH_SET"]},{"file":"common/src/main/java/org/apache/rocketmq/common/message/MessageConst.java","line":123,"content":"STRING_HASH_SET.add(PROPERTY_ORIGIN_MESSAGE_ID);","matches":["STRING_HASH_SET"]},{"file":"common/src/main/java/org/apache/rocketmq/common/message/MessageConst.java","line":124,"content":"STRING_HASH_SET.add(PROPERTY_TRANSFER_FLAG);","matches":["STRING_HASH_SET"]},{"file":"common/src/main/java/org/apache/rocketmq/common/message/MessageConst.java","line":125,"content":"STRING_HASH_SET.add(PROPERTY_CORRECTION_FLAG);","matches":["STRING_HASH_SET"]},{"file":"common/src/main/java/org/apache/rocketmq/common/message/MessageConst.java","line":126,"content":"STRING_HASH_SET.add(PROPERTY_MQ2_FLAG);","matches":["STRING_HASH_SET"]},{"file":"common/src/main/java/org/apache/rocketmq/common/message/MessageConst.java","line":127,"content":"STRING_HASH_SET.add(PROPERTY_RECONSUME_TIME);","matches":["STRING_HASH_SET"]},{"file":"common/src/main/java/org/apache/rocketmq/common/message/MessageConst.java","line":128,"content":"STRING_HASH_SET.add(PROPERTY_UNIQ_CLIENT_MESSAGE_ID_KEYIDX);","matches":["STRING_HASH_SET"]},{"file":"common/src/main/java/org/apache/rocketmq/common/message/MessageConst.java","line":129,"content":"STRING_HASH_SET.add(PROPERTY_MAX_RECONSUME_TIMES);","matches":["STRING_HASH_SET"]},{"file":"common/src/main/java/org/apache/rocketmq/common/message/MessageConst.java","line":130,"content":"STRING_HASH_SET.add(PROPERTY_CONSUME_START_TIMESTAMP);","matches":["STRING_HASH_SET"]},{"file":"common/src/main/java/org/apache/rocketmq/common/message/MessageConst.java","line":131,"content":"STRING_HASH_SET.add(PROPERTY_POP_CK);","matches":["STRING_HASH_SET","PROPERTY_POP_CK"]},{"file":"common/src/main/java/org/apache/rocketmq/common/message/MessageConst.java","line":132,"content":"STRING_HASH_SET.add(PROPERTY_POP_CK_OFFSET);","matches":["STRING_HASH_SET","PROPERTY_POP_CK"]},{"file":"common/src/main/java/org/apache/rocketmq/common/message/MessageConst.java","line":133,"content":"STRING_HASH_SET.add(PROPERTY_FIRST_POP_TIME);","matches":["STRING_HASH_SET"]},{"file":"common/src/main/java/org/apache/rocketmq/common/message/MessageConst.java","line":134,"content":"STRING_HASH_SET.add(PROPERTY_TRANSACTION_PREPARED_QUEUE_OFFSET);","matches":["STRING_HASH_SET"]},{"file":"common/src/main/java/org/apache/rocketmq/common/message/MessageConst.java","line":135,"content":"STRING_HASH_SET.add(DUP_INFO);","matches":["STRING_HASH_SET"]},{"file":"common/src/main/java/org/apache/rocketmq/common/message/MessageConst.java","line":136,"content":"STRING_HASH_SET.add(PROPERTY_EXTEND_UNIQ_INFO);","matches":["STRING_HASH_SET"]},{"file":"common/src/main/java/org/apache/rocketmq/common/message/MessageConst.java","line":137,"content":"STRING_HASH_SET.add(PROPERTY_INSTANCE_ID);","matches":["STRING_HASH_SET"]},{"file":"common/src/main/java/org/apache/rocketmq/common/message/MessageConst.java","line":138,"content":"STRING_HASH_SET.add(PROPERTY_CORRELATION_ID);","matches":["STRING_HASH_SET"]},{"file":"common/src/main/java/org/apache/rocketmq/common/message/MessageConst.java","line":139,"content":"STRING_HASH_SET.add(PROPERTY_MESSAGE_REPLY_TO_CLIENT);","matches":["STRING_HASH_SET"]},{"file":"common/src/main/java/org/apache/rocketmq/common/message/MessageConst.java","line":140,"content":"STRING_HASH_SET.add(PROPERTY_MESSAGE_TTL);","matches":["STRING_HASH_SET"]},{"file":"common/src/main/java/org/apache/rocketmq/common/message/MessageConst.java","line":141,"content":"STRING_HASH_SET.add(PROPERTY_REPLY_MESSAGE_ARRIVE_TIME);","matches":["STRING_HASH_SET"]},{"file":"common/src/main/java/org/apache/rocketmq/common/message/MessageConst.java","line":142,"content":"STRING_HASH_SET.add(PROPERTY_PUSH_REPLY_TIME);","matches":["STRING_HASH_SET"]},{"file":"common/src/main/java/org/apache/rocketmq/common/message/MessageConst.java","line":143,"content":"STRING_HASH_SET.add(PROPERTY_CLUSTER);","matches":["STRING_HASH_SET"]},{"file":"common/src/main/java/org/apache/rocketmq/common/message/MessageConst.java","line":144,"content":"STRING_HASH_SET.add(PROPERTY_MESSAGE_TYPE);","matches":["STRING_HASH_SET"]},{"file":"common/src/main/java/org/apache/rocketmq/common/message/MessageConst.java","line":145,"content":"STRING_HASH_SET.add(PROPERTY_INNER_MULTI_QUEUE_OFFSET);","matches":["STRING_HASH_SET"]},{"file":"common/src/main/java/org/apache/rocketmq/common/message/MessageConst.java","line":146,"content":"STRING_HASH_SET.add(PROPERTY_TIMER_DELAY_MS);","matches":["STRING_HASH_SET"]},{"file":"common/src/main/java/org/apache/rocketmq/common/message/MessageConst.java","line":147,"content":"STRING_HASH_SET.add(PROPERTY_TIMER_DELAY_SEC);","matches":["STRING_HASH_SET"]},{"file":"common/src/main/java/org/apache/rocketmq/common/message/MessageConst.java","line":148,"content":"STRING_HASH_SET.add(PROPERTY_TIMER_DELIVER_MS);","matches":["STRING_HASH_SET"]},{"file":"common/src/main/java/org/apache/rocketmq/common/message/MessageConst.java","line":149,"content":"STRING_HASH_SET.add(PROPERTY_TIMER_ENQUEUE_MS);","matches":["STRING_HASH_SET"]},{"file":"common/src/main/java/org/apache/rocketmq/common/message/MessageConst.java","line":150,"content":"STRING_HASH_SET.add(PROPERTY_TIMER_DEQUEUE_MS);","matches":["STRING_HASH_SET"]},{"file":"common/src/main/java/org/apache/rocketmq/common/message/MessageConst.java","line":151,"content":"STRING_HASH_SET.add(PROPERTY_TIMER_ROLL_TIMES);","matches":["STRING_HASH_SET"]},{"file":"common/src/main/java/org/apache/rocketmq/common/message/MessageConst.java","line":152,"content":"STRING_HASH_SET.add(PROPERTY_TIMER_OUT_MS);","matches":["STRING_HASH_SET"]},{"file":"common/src/main/java/org/apache/rocketmq/common/message/MessageConst.java","line":153,"content":"STRING_HASH_SET.add(PROPERTY_TIMER_DEL_UNIQKEY);","matches":["STRING_HASH_SET"]},{"file":"common/src/main/java/org/apache/rocketmq/common/message/MessageConst.java","line":154,"content":"STRING_HASH_SET.add(PROPERTY_TIMER_DELAY_LEVEL);","matches":["STRING_HASH_SET"]},{"file":"common/src/main/java/org/apache/rocketmq/common/message/MessageConst.java","line":155,"content":"STRING_HASH_SET.add(PROPERTY_BORN_HOST);","matches":["STRING_HASH_SET"]},{"file":"common/src/main/java/org/apache/rocketmq/common/message/MessageConst.java","line":156,"content":"STRING_HASH_SET.add(PROPERTY_BORN_TIMESTAMP);","matches":["STRING_HASH_SET"]},{"file":"common/src/main/java/org/apache/rocketmq/common/message/MessageConst.java","line":157,"content":"STRING_HASH_SET.add(PROPERTY_DLQ_ORIGIN_TOPIC);","matches":["STRING_HASH_SET"]},{"file":"common/src/main/java/org/apache/rocketmq/common/message/MessageConst.java","line":158,"content":"STRING_HASH_SET.add(PROPERTY_DLQ_ORIGIN_MESSAGE_ID);","matches":["STRING_HASH_SET"]},{"file":"common/src/main/java/org/apache/rocketmq/common/message/MessageConst.java","line":159,"content":"STRING_HASH_SET.add(PROPERTY_CRC32);","contextAfter":[{"line":160,"content":"}"},{"line":161,"content":"}"}],"matches":["STRING_HASH_SET"]}],"common/src/main/java/org/apache/rocketmq/common/message/Message.java":[{"file":"common/src/main/java/org/apache/rocketmq/common/message/Message.java","line":77,"content":"void clearProperty(final String name) {","contextBefore":[{"line":73,"content":""},{"line":74,"content":"this.properties.put(name, value);"},{"line":75,"content":"}"},{"line":76,"content":""}],"contextAfter":[{"line":78,"content":"if (null != this.properties) {"},{"line":79,"content":"this.properties.remove(name);"},{"line":80,"content":"}"},{"line":81,"content":"}"}],"matches":["clearProperty"]},{"file":"common/src/main/java/org/apache/rocketmq/common/message/Message.java","line":84,"content":"if (MessageConst.STRING_HASH_SET.contains(name)) {","contextBefore":[{"line":80,"content":"}"},{"line":81,"content":"}"},{"line":82,"content":""},{"line":83,"content":"public void putUserProperty(final String name, final String value) {"}],"contextAfter":[{"line":85,"content":"throw new RuntimeException(String.format("},{"line":86,"content":"\"The Property is used by system, input another please\", name));"},{"line":87,"content":"}"},{"line":88,"content":""}],"matches":["STRING_HASH_SET"]}],"broker/src/main/java/org/apache/rocketmq/broker/transaction/queue/TransactionalMessageUtil.java":[{"file":"broker/src/main/java/org/apache/rocketmq/broker/transaction/queue/TransactionalMessageUtil.java","line":67,"content":"MessageAccessor.clearProperty(msgInner, MessageConst.PROPERTY_TRANSACTION_PREPARED_QUEUE_OFFSET);","contextBefore":[{"line":63,"content":"msgInner.setTransactionId(msgExt.getProperty(MessageConst.PROPERTY_UNIQ_CLIENT_MESSAGE_ID_KEYIDX));"},{"line":64,"content":""},{"line":65,"content":"MessageAccessor.setProperties(msgInner, msgExt.getProperties());"},{"line":66,"content":"MessageAccessor.putProperty(msgInner, MessageConst.PROPERTY_TRANSACTION_PREPARED, \"true\");"}],"matches":["clearProperty"]},{"file":"broker/src/main/java/org/apache/rocketmq/broker/transaction/queue/TransactionalMessageUtil.java","line":68,"content":"MessageAccessor.clearProperty(msgInner, MessageConst.PROPERTY_REAL_QUEUE_ID);","contextAfter":[{"line":69,"content":"msgInner.setPropertiesString(MessageDecoder.messageProperties2String(msgInner.getProperties()));"},{"line":70,"content":""},{"line":71,"content":"int sysFlag = msgExt.getSysFlag();"},{"line":72,"content":"sysFlag |= MessageSysFlag.TRANSACTION_PREPARED_TYPE;"}],"matches":["clearProperty"]}],"broker/src/main/java/org/apache/rocketmq/broker/processor/EndTransactionProcessor.java":[{"file":"broker/src/main/java/org/apache/rocketmq/broker/processor/EndTransactionProcessor.java","line":143,"content":"MessageAccessor.clearProperty(msgInner, MessageConst.PROPERTY_TRANSACTION_PREPARED);","contextBefore":[{"line":139,"content":"msgInner.setSysFlag(MessageSysFlag.resetTransactionValue(msgInner.getSysFlag(), requestHeader.getCommitOrRollback()));"},{"line":140,"content":"msgInner.setQueueOffset(requestHeader.getTranStateTableOffset());"},{"line":141,"content":"msgInner.setPreparedTransactionOffset(requestHeader.getCommitLogOffset());"},{"line":142,"content":"msgInner.setStoreTimestamp(result.getPrepareMessage().getStoreTimestamp());"}],"contextAfter":[{"line":144,"content":"RemotingCommand sendResult = sendFinalMessage(msgInner);"},{"line":145,"content":"if (sendResult.getCode() == ResponseCode.SUCCESS) {"},{"line":146,"content":"this.brokerController.getTransactionalMessageService().deletePrepareMessage(result.getPrepareMessage());"},{"line":147,"content":"}"}],"matches":["clearProperty"]},{"file":"broker/src/main/java/org/apache/rocketmq/broker/processor/EndTransactionProcessor.java","line":252,"content":"MessageAccessor.clearProperty(msgInner, MessageConst.PROPERTY_REAL_TOPIC);","contextBefore":[{"line":248,"content":"long tagsCodeValue = MessageExtBrokerInner.tagsString2tagsCode(topicFilterType, msgInner.getTags());"},{"line":249,"content":"msgInner.setTagsCode(tagsCodeValue);"},{"line":250,"content":"MessageAccessor.setProperties(msgInner, msgExt.getProperties());"},{"line":251,"content":"msgInner.setPropertiesString(MessageDecoder.messageProperties2String(msgExt.getProperties()));"}],"matches":["clearProperty"]},{"file":"broker/src/main/java/org/apache/rocketmq/broker/processor/EndTransactionProcessor.java","line":253,"content":"MessageAccessor.clearProperty(msgInner, MessageConst.PROPERTY_REAL_QUEUE_ID);","contextAfter":[{"line":254,"content":"return msgInner;"},{"line":255,"content":"}"},{"line":256,"content":""},{"line":257,"content":"private RemotingCommand sendFinalMessage(MessageExtBrokerInner msgInner) {"}],"matches":["clearProperty"]}],"store/src/main/java/org/apache/rocketmq/store/timer/TimerMessageStore.java":[{"file":"store/src/main/java/org/apache/rocketmq/store/timer/TimerMessageStore.java","line":1139,"content":"MessageAccessor.clearProperty(msgInner, MessageConst.PROPERTY_REAL_TOPIC);","contextBefore":[{"line":1135,"content":"msgInner.setQueueId(msgExt.getQueueId());"},{"line":1136,"content":"} else {"},{"line":1137,"content":"msgInner.setTopic(msgInner.getProperty(MessageConst.PROPERTY_REAL_TOPIC));"},{"line":1138,"content":"msgInner.setQueueId(Integer.parseInt(msgInner.getProperty(MessageConst.PROPERTY_REAL_QUEUE_ID)));"}],"matches":["clearProperty"]},{"file":"store/src/main/java/org/apache/rocketmq/store/timer/TimerMessageStore.java","line":1140,"content":"MessageAccessor.clearProperty(msgInner, MessageConst.PROPERTY_REAL_QUEUE_ID);","contextAfter":[{"line":1141,"content":"}"},{"line":1142,"content":"return msgInner;"},{"line":1143,"content":"}"},{"line":1144,"content":""}],"matches":["clearProperty"]}],"client/src/main/java/org/apache/rocketmq/client/impl/consumer/ConsumeMessagePopConcurrentlyService.java":[{"file":"client/src/main/java/org/apache/rocketmq/client/impl/consumer/ConsumeMessagePopConcurrentlyService.java","line":294,"content":"String extraInfo = msg.getProperty(MessageConst.PROPERTY_POP_CK);","contextBefore":[{"line":290,"content":"}"},{"line":291,"content":""},{"line":292,"content":"int[] delayLevelTable = this.defaultMQPushConsumerImpl.getPopDelayLevel();"},{"line":293,"content":"int delaySecond = delayLevel >= delayLevelTable.length ? delayLevelTable[delayLevelTable.length - 1] : delayLevelTable[delayLevel];"}],"contextAfter":[{"line":295,"content":""},{"line":296,"content":"try {"},{"line":297,"content":"this.defaultMQPushConsumerImpl.changePopInvisibleTimeAsync(msg.getTopic(), consumerGroup, extraInfo,"},{"line":298,"content":"delaySecond * 1000L, new AckCallback() {"}],"matches":["PROPERTY_POP_CK"]},{"file":"client/src/main/java/org/apache/rocketmq/client/impl/consumer/ConsumeMessagePopConcurrentlyService.java","line":358,"content":"String extraInfo = msgs.get(0).getProperty(MessageConst.PROPERTY_POP_CK);","contextBefore":[{"line":354,"content":"this.processQueue = processQueue;"},{"line":355,"content":"this.messageQueue = messageQueue;"},{"line":356,"content":""},{"line":357,"content":"try {"}],"contextAfter":[{"line":359,"content":"String[] extraInfoStrs = ExtraInfoUtil.split(extraInfo);"},{"line":360,"content":"popTime = ExtraInfoUtil.getPopTime(extraInfoStrs);"},{"line":361,"content":"invisibleTime = ExtraInfoUtil.getInvisibleTime(extraInfoStrs);"},{"line":362,"content":"} catch (Throwable t) {"}],"matches":["PROPERTY_POP_CK"]}],"client/src/main/java/org/apache/rocketmq/client/impl/MQClientAPIImpl.java":[{"file":"client/src/main/java/org/apache/rocketmq/client/impl/MQClientAPIImpl.java","line":1132,"content":"messageExt.getProperties().put(MessageConst.PROPERTY_POP_CK, map.get(key) + MessageConst.KEY_SEPARATOR + messageExt.getQueueOffset());","contextBefore":[{"line":1128,"content":"map.put(key, ExtraInfoUtil.buildExtraInfo(messageExt.getQueueOffset(), responseHeader.getPopTime(), responseHeader.getInvisibleTime(), responseHeader.getReviveQid(),"},{"line":1129,"content":"messageExt.getTopic(), brokerName, messageExt.getQueueId()));"},{"line":1130,"content":""},{"line":1131,"content":"}"}],"contextAfter":[{"line":1133,"content":"} else {"}],"matches":["PROPERTY_POP_CK"]},{"file":"client/src/main/java/org/apache/rocketmq/client/impl/MQClientAPIImpl.java","line":1134,"content":"if (messageExt.getProperty(MessageConst.PROPERTY_POP_CK) == null) {","contextBefore":[{"line":1133,"content":"} else {"}],"contextAfter":[{"line":1135,"content":"final String queueIdKey;"},{"line":1136,"content":"final String queueOffsetKey;"},{"line":1137,"content":"final int index;"},{"line":1138,"content":"final Long msgQueueOffset;"}],"matches":["PROPERTY_POP_CK"]},{"file":"client/src/main/java/org/apache/rocketmq/client/impl/MQClientAPIImpl.java","line":1153,"content":"messageExt.getProperties().put(MessageConst.PROPERTY_POP_CK,","contextBefore":[{"line":1149,"content":"messageExt.getProperty(MessageConst.PROPERTY_INNER_MULTI_QUEUE_OFFSET))) {"},{"line":1150,"content":"log.warn(\"Queue offset[%d] of msg is strange, not equal to the stored in msg, %s\","},{"line":1151,"content":"msgQueueOffset, messageExt);"},{"line":1152,"content":"}"}],"contextAfter":[{"line":1154,"content":"ExtraInfoUtil.buildExtraInfo(startOffsetInfo.get(queueIdKey), responseHeader.getPopTime(), responseHeader.getInvisibleTime(),"},{"line":1155,"content":"responseHeader.getReviveQid(), topic, brokerName, 0, msgQueueOffset)"},{"line":1156,"content":");"},{"line":1157,"content":"} else {"}],"matches":["PROPERTY_POP_CK"]},{"file":"client/src/main/java/org/apache/rocketmq/client/impl/MQClientAPIImpl.java","line":1165,"content":"messageExt.getProperties().put(MessageConst.PROPERTY_POP_CK,","contextBefore":[{"line":1161,"content":"msgQueueOffset = msgOffsetInfo.get(queueIdKey).get(index);"},{"line":1162,"content":"if (msgQueueOffset != messageExt.getQueueOffset()) {"},{"line":1163,"content":"log.warn(\"Queue offset[%d] of msg is strange, not equal to the stored in msg, %s\", msgQueueOffset, messageExt);"},{"line":1164,"content":"}"}],"contextAfter":[{"line":1166,"content":"ExtraInfoUtil.buildExtraInfo(startOffsetInfo.get(queueIdKey), responseHeader.getPopTime(), responseHeader.getInvisibleTime(),"},{"line":1167,"content":"responseHeader.getReviveQid(), messageExt.getTopic(), brokerName, messageExt.getQueueId(), msgQueueOffset)"},{"line":1168,"content":");"},{"line":1169,"content":"}"}],"matches":["PROPERTY_POP_CK"]},{"file":"client/src/main/java/org/apache/rocketmq/client/impl/MQClientAPIImpl.java","line":1216,"content":"messageExt.getProperty(MessageConst.PROPERTY_POP_CK), messageExt.getQueueId());","contextBefore":[{"line":1212,"content":"}"},{"line":1213,"content":"// Value of POP_CK is used to determine whether it is a pop retry,"},{"line":1214,"content":"// cause topic could be rewritten by broker."},{"line":1215,"content":"key = ExtraInfoUtil.getStartOffsetInfoMapKey(messageExt.getTopic(),"}],"contextAfter":[{"line":1217,"content":"if (!sortMap.containsKey(key)) {"},{"line":1218,"content":"sortMap.put(key, new ArrayList(4));"},{"line":1219,"content":"}"},{"line":1220,"content":"sortMap.get(key).add(messageExt.getQueueOffset());"}],"matches":["PROPERTY_POP_CK"]}],"proxy/src/main/java/org/apache/rocketmq/proxy/processor/ConsumerProcessor.java":[{"file":"proxy/src/main/java/org/apache/rocketmq/proxy/processor/ConsumerProcessor.java","line":156,"content":"String handleString = createHandle(messageExt.getProperty(MessageConst.PROPERTY_POP_CK), messageExt.getCommitLogOffset());","contextBefore":[{"line":152,"content":"List messageExtList = new ArrayList();"},{"line":153,"content":"for (MessageExt messageExt : popResult.getMsgFoundList()) {"},{"line":154,"content":"try {"},{"line":155,"content":"fillUniqIDIfNeed(messageExt);"}],"contextAfter":[{"line":157,"content":"if (handleString == null) {"},{"line":158,"content":"log.error(\"[BUG] pop message from broker but handle is empty. requestHeader:{}, msg:{}\", requestHeader, messageExt);"},{"line":159,"content":"messageExtList.add(messageExt);"},{"line":160,"content":"continue;"}],"matches":["PROPERTY_POP_CK"]},{"file":"proxy/src/main/java/org/apache/rocketmq/proxy/processor/ConsumerProcessor.java","line":162,"content":"MessageAccessor.putProperty(messageExt, MessageConst.PROPERTY_POP_CK, handleString);","contextBefore":[{"line":158,"content":"log.error(\"[BUG] pop message from broker but handle is empty. requestHeader:{}, msg:{}\", requestHeader, messageExt);"},{"line":159,"content":"messageExtList.add(messageExt);"},{"line":160,"content":"continue;"},{"line":161,"content":"}"}],"contextAfter":[{"line":163,"content":""},{"line":164,"content":"PopMessageResultFilter.FilterResult filterResult ="},{"line":165,"content":"popMessageResultFilter.filterMessage(ctx, consumerGroup, subscriptionData, messageExt);"},{"line":166,"content":"switch (filterResult) {"}],"matches":["PROPERTY_POP_CK"]}],"client/src/main/java/org/apache/rocketmq/client/impl/consumer/ConsumeMessageOrderlyService.java":[{"file":"client/src/main/java/org/apache/rocketmq/client/impl/consumer/ConsumeMessageOrderlyService.java","line":388,"content":"MessageAccessor.clearProperty(newMsg, MessageConst.PROPERTY_TRANSACTION_PREPARED);","contextBefore":[{"line":384,"content":"newMsg.setFlag(msg.getFlag());"},{"line":385,"content":"MessageAccessor.putProperty(newMsg, MessageConst.PROPERTY_RETRY_TOPIC, msg.getTopic());"},{"line":386,"content":"MessageAccessor.setReconsumeTime(newMsg, String.valueOf(msg.getReconsumeTimes() + 1));"},{"line":387,"content":"MessageAccessor.setMaxReconsumeTimes(newMsg, String.valueOf(getMaxReconsumeTimes()));"}],"contextAfter":[{"line":389,"content":"newMsg.setDelayTimeLevel(3 + msg.getReconsumeTimes());"},{"line":390,"content":""},{"line":391,"content":"this.defaultMQPushConsumerImpl.getmQClientFactory().getDefaultMQProducer().send(newMsg);"},{"line":392,"content":"return true;"}],"matches":["clearProperty"]}],"client/src/main/java/org/apache/rocketmq/client/impl/consumer/DefaultMQPushConsumerImpl.java":[{"file":"client/src/main/java/org/apache/rocketmq/client/impl/consumer/DefaultMQPushConsumerImpl.java","line":775,"content":"MessageAccessor.clearProperty(newMsg, MessageConst.PROPERTY_TRANSACTION_PREPARED);","contextBefore":[{"line":771,"content":"MessageAccessor.setProperties(newMsg, msg.getProperties());"},{"line":772,"content":"MessageAccessor.putProperty(newMsg, MessageConst.PROPERTY_RETRY_TOPIC, msg.getTopic());"},{"line":773,"content":"MessageAccessor.setReconsumeTime(newMsg, String.valueOf(msg.getReconsumeTimes() + 1));"},{"line":774,"content":"MessageAccessor.setMaxReconsumeTimes(newMsg, String.valueOf(getMaxReconsumeTimes()));"}],"contextAfter":[{"line":776,"content":"newMsg.setDelayTimeLevel(3 + msg.getReconsumeTimes());"},{"line":777,"content":""},{"line":778,"content":"this.mQClientFactory.getDefaultMQProducer().send(newMsg);"},{"line":779,"content":"}"}],"matches":["clearProperty"]},{"file":"client/src/main/java/org/apache/rocketmq/client/impl/consumer/DefaultMQPushConsumerImpl.java","line":782,"content":"final String extraInfo = message.getProperty(MessageConst.PROPERTY_POP_CK);","contextBefore":[{"line":778,"content":"this.mQClientFactory.getDefaultMQProducer().send(newMsg);"},{"line":779,"content":"}"},{"line":780,"content":""},{"line":781,"content":"void ackAsync(MessageExt message, String consumerGroup) {"}],"contextAfter":[{"line":783,"content":""},{"line":784,"content":"try {"},{"line":785,"content":"String[] extraInfoStrs = ExtraInfoUtil.split(extraInfo);"},{"line":786,"content":"String brokerName = ExtraInfoUtil.getBrokerName(extraInfoStrs);"}],"matches":["PROPERTY_POP_CK"]}],"broker/src/main/java/org/apache/rocketmq/broker/processor/PopMessageProcessor.java":[{"file":"broker/src/main/java/org/apache/rocketmq/broker/processor/PopMessageProcessor.java","line":604,"content":"messageExt.getProperties().putIfAbsent(MessageConst.PROPERTY_POP_CK, ckInfo);","contextBefore":[{"line":600,"content":"for (MessageExt messageExt : messageExtList) {"},{"line":601,"content":"try {"},{"line":602,"content":"String ckInfo = ExtraInfoUtil.buildExtraInfo(finalOffset, popTime, requestHeader.getInvisibleTime(),"},{"line":603,"content":"reviveQid, messageExt.getTopic(), brokerName, messageExt.getQueueId(), messageExt.getQueueOffset());"}],"contextAfter":[{"line":605,"content":""},{"line":606,"content":"// Set retry message topic to origin topic and clear message store size to recode"},{"line":607,"content":"messageExt.setTopic(requestHeader.getTopic());"},{"line":608,"content":"messageExt.setStoreSize(0);"}],"matches":["PROPERTY_POP_CK"]}],"client/src/main/java/org/apache/rocketmq/client/impl/producer/DefaultMQProducerImpl.java":[{"file":"client/src/main/java/org/apache/rocketmq/client/impl/producer/DefaultMQProducerImpl.java","line":959,"content":"MessageAccessor.clearProperty(msg, MessageConst.PROPERTY_RECONSUME_TIME);","contextBefore":[{"line":955,"content":"if (requestHeader.getTopic().startsWith(MixAll.RETRY_GROUP_TOPIC_PREFIX)) {"},{"line":956,"content":"String reconsumeTimes = MessageAccessor.getReconsumeTime(msg);"},{"line":957,"content":"if (reconsumeTimes != null) {"},{"line":958,"content":"requestHeader.setReconsumeTimes(Integer.valueOf(reconsumeTimes));"}],"contextAfter":[{"line":960,"content":"}"},{"line":961,"content":""},{"line":962,"content":"String maxReconsumeTimes = MessageAccessor.getMaxReconsumeTimes(msg);"},{"line":963,"content":"if (maxReconsumeTimes != null) {"}],"matches":["clearProperty"]},{"file":"client/src/main/java/org/apache/rocketmq/client/impl/producer/DefaultMQProducerImpl.java","line":965,"content":"MessageAccessor.clearProperty(msg, MessageConst.PROPERTY_MAX_RECONSUME_TIMES);","contextBefore":[{"line":961,"content":""},{"line":962,"content":"String maxReconsumeTimes = MessageAccessor.getMaxReconsumeTimes(msg);"},{"line":963,"content":"if (maxReconsumeTimes != null) {"},{"line":964,"content":"requestHeader.setMaxReconsumeTimes(Integer.valueOf(maxReconsumeTimes));"}],"contextAfter":[{"line":966,"content":"}"},{"line":967,"content":"}"},{"line":968,"content":""},{"line":969,"content":"SendResult sendResult = null;"}],"matches":["clearProperty"]},{"file":"client/src/main/java/org/apache/rocketmq/client/impl/producer/DefaultMQProducerImpl.java","line":1391,"content":"MessageAccessor.clearProperty(msg, MessageConst.PROPERTY_DELAY_TIME_LEVEL);","contextBefore":[{"line":1387,"content":"}"},{"line":1388,"content":""},{"line":1389,"content":"// ignore DelayTimeLevel parameter"},{"line":1390,"content":"if (msg.getDelayTimeLevel() != 0) {"}],"contextAfter":[{"line":1392,"content":"}"},{"line":1393,"content":""},{"line":1394,"content":"Validators.checkMessage(msg, this.defaultMQProducer);"},{"line":1395,"content":""}],"matches":["clearProperty"]}],"proxy/src/main/java/org/apache/rocketmq/proxy/processor/ProducerProcessor.java":[{"file":"proxy/src/main/java/org/apache/rocketmq/proxy/processor/ProducerProcessor.java","line":187,"content":"MessageAccessor.clearProperty(message, MessageConst.PROPERTY_RECONSUME_TIME);","contextBefore":[{"line":183,"content":"if (requestHeader.getTopic().startsWith(MixAll.RETRY_GROUP_TOPIC_PREFIX)) {"},{"line":184,"content":"String reconsumeTimes = MessageAccessor.getReconsumeTime(message);"},{"line":185,"content":"if (reconsumeTimes != null) {"},{"line":186,"content":"requestHeader.setReconsumeTimes(Integer.valueOf(reconsumeTimes));"}],"contextAfter":[{"line":188,"content":"}"},{"line":189,"content":""},{"line":190,"content":"String maxReconsumeTimes = MessageAccessor.getMaxReconsumeTimes(message);"},{"line":191,"content":"if (maxReconsumeTimes != null) {"}],"matches":["clearProperty"]},{"file":"proxy/src/main/java/org/apache/rocketmq/proxy/processor/ProducerProcessor.java","line":193,"content":"MessageAccessor.clearProperty(message, MessageConst.PROPERTY_MAX_RECONSUME_TIMES);","contextBefore":[{"line":189,"content":""},{"line":190,"content":"String maxReconsumeTimes = MessageAccessor.getMaxReconsumeTimes(message);"},{"line":191,"content":"if (maxReconsumeTimes != null) {"},{"line":192,"content":"requestHeader.setMaxReconsumeTimes(Integer.valueOf(maxReconsumeTimes));"}],"contextAfter":[{"line":194,"content":"}"},{"line":195,"content":"}"},{"line":196,"content":""},{"line":197,"content":"return requestHeader;"}],"matches":["clearProperty"]}],"proxy/src/main/java/org/apache/rocketmq/proxy/grpc/v2/consumer/ReceiveMessageActivity.java":[{"file":"proxy/src/main/java/org/apache/rocketmq/proxy/grpc/v2/consumer/ReceiveMessageActivity.java","line":140,"content":"String receiptHandle = messageExt.getProperty(MessageConst.PROPERTY_POP_CK);","contextBefore":[{"line":136,"content":"if (proxyConfig.isEnableProxyAutoRenew() && request.getAutoRenew()) {"},{"line":137,"content":"if (PopStatus.FOUND.equals(popResult.getPopStatus())) {"},{"line":138,"content":"List messageExtList = popResult.getMsgFoundList();"},{"line":139,"content":"for (MessageExt messageExt : messageExtList) {"}],"contextAfter":[{"line":141,"content":"if (receiptHandle != null) {"},{"line":142,"content":"MessageReceiptHandle messageReceiptHandle ="},{"line":143,"content":"new MessageReceiptHandle(group, topic, messageExt.getQueueId(), receiptHandle, messageExt.getMsgId(),"},{"line":144,"content":"messageExt.getQueueOffset(), messageExt.getReconsumeTimes());"}],"matches":["PROPERTY_POP_CK"]}],"proxy/src/main/java/org/apache/rocketmq/proxy/grpc/v2/consumer/ReceiveMessageResponseStreamWriter.java":[{"file":"proxy/src/main/java/org/apache/rocketmq/proxy/grpc/v2/consumer/ReceiveMessageResponseStreamWriter.java","line":115,"content":"String handle = messageExt.getProperty(MessageConst.PROPERTY_POP_CK);","contextBefore":[{"line":111,"content":""},{"line":112,"content":"protected void processThrowableWhenWriteMessage(Throwable throwable,"},{"line":113,"content":"ProxyContext ctx, ReceiveMessageRequest request, MessageExt messageExt) {"},{"line":114,"content":""}],"contextAfter":[{"line":116,"content":"if (handle == null) {"},{"line":117,"content":"return;"},{"line":118,"content":"}"},{"line":119,"content":""}],"matches":["PROPERTY_POP_CK"]}],"proxy/src/main/java/org/apache/rocketmq/proxy/grpc/v2/producer/SendMessageActivity.java":[{"file":"proxy/src/main/java/org/apache/rocketmq/proxy/grpc/v2/producer/SendMessageActivity.java","line":204,"content":"if (MessageConst.STRING_HASH_SET.contains(userPropertiesEntry.getKey())) {","contextBefore":[{"line":200,"content":"if (userProperties.size() > config.getUserPropertyMaxNum()) {"},{"line":201,"content":"throw new GrpcProxyException(Code.MESSAGE_PROPERTIES_TOO_LARGE, \"too many user properties, max is \" + config.getUserPropertyMaxNum());"},{"line":202,"content":"}"},{"line":203,"content":"for (Map.Entry userPropertiesEntry : userProperties.entrySet()) {"}],"contextAfter":[{"line":205,"content":"throw new GrpcProxyException(Code.ILLEGAL_MESSAGE_PROPERTY_KEY, \"property is used by system: \" + userPropertiesEntry.getKey());"},{"line":206,"content":"}"},{"line":207,"content":"if (GrpcValidator.getInstance().containControlCharacter(userPropertiesEntry.getKey())) {"},{"line":208,"content":"throw new GrpcProxyException(Code.ILLEGAL_MESSAGE_PROPERTY_KEY, \"the key of property cannot contain control character\");"}],"matches":["STRING_HASH_SET"]}],"proxy/src/main/java/org/apache/rocketmq/proxy/grpc/v2/common/GrpcConverter.java":[{"file":"proxy/src/main/java/org/apache/rocketmq/proxy/grpc/v2/common/GrpcConverter.java","line":117,"content":"if (!MessageConst.STRING_HASH_SET.contains(property.getKey())) {","contextBefore":[{"line":113,"content":"Map userAttributes = new HashMap();"},{"line":114,"content":"Map properties = messageExt.getProperties();"},{"line":115,"content":""},{"line":116,"content":"for (Map.Entry property : properties.entrySet()) {"}],"contextAfter":[{"line":118,"content":"userAttributes.put(property.getKey(), property.getValue());"},{"line":119,"content":"}"},{"line":120,"content":"}"},{"line":121,"content":""}],"matches":["STRING_HASH_SET"]},{"file":"proxy/src/main/java/org/apache/rocketmq/proxy/grpc/v2/common/GrpcConverter.java","line":226,"content":"String handle = messageExt.getProperty(MessageConst.PROPERTY_POP_CK);","contextBefore":[{"line":222,"content":"systemPropertiesBuilder.setMessageGroup(shardingKey);"},{"line":223,"content":"}"},{"line":224,"content":""},{"line":225,"content":"// receipt_handle && invisible_period"}],"contextAfter":[{"line":227,"content":"if (handle != null) {"},{"line":228,"content":"systemPropertiesBuilder.setReceiptHandle(handle);"},{"line":229,"content":"}"},{"line":230,"content":""}],"matches":["PROPERTY_POP_CK"]}]}}
```

11. **Tool call: read_file**
Input:
```json
{
  "fileNames": [
    {
      "fileName": "/running-swe-polybench/apache__rocketmq-7532/client/src/main/java/org/apache/rocketmq/client/impl/producer/DefaultMQProducerImpl.java",
      "startLine": 1
    },
    {
      "fileName": "/running-swe-polybench/apache__rocketmq-7532/proxy/src/main/java/org/apache/rocketmq/proxy/processor/ProducerProcessor.java",
      "startLine": 1
    }
  ],
  "toolPurpose": "- I want to inspect the complete producer send-path methods before making a precise fix that strips broker-specific PopCk metadata when forwarding messages."
}
```
Output:
```
{"results":[{"status":"success","message":"\nFile successfully read, file name DefaultMQProducerImpl.java with file path: enc_file_88jgkl/Documents/running-swe-polybench/apache__rocketmq-7532/client/src/main/java/org/apache/rocketmq/client/impl/producer/DefaultMQProducerImpl.java\n\n**File Read Information:**\n- Lines read: 1 to 1800 (1800 lines)\n- Total lines in file: 1800\n- Remaining lines: 0\n\nContent:\n/*\n * Licensed to the Apache Software Foundation (ASF) under one or more\n * contributor license agreements.  See the NOTICE file distributed with\n * this work for additional information regarding copyright ownership.\n * The ASF licenses this file to You under the Apache License, Version 2.0\n * (the \"License\"); you may not use this file except in compliance with\n * the License.  You may obtain a copy of the License at\n *\n *     http://www.apache.org/licenses/LICENSE-2.0\n *\n * Unless required by applicable law or agreed to in writing, software\n * distributed under the License is distributed on an \"AS IS\" BASIS,\n * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.\n * See the License for the specific language governing permissions and\n * limitations under the License.\n */\npackage org.apache.rocketmq.client.impl.producer;\n\nimport java.io.IOException;\nimport java.net.UnknownHostException;\nimport java.util.ArrayList;\nimport java.util.Arrays;\nimport java.util.HashSet;\nimport java.util.List;\nimport java.util.Random;\nimport java.util.Set;\nimport java.util.concurrent.BlockingQueue;\nimport java.util.concurrent.ConcurrentHashMap;\nimport java.util.concurrent.ConcurrentMap;\nimport java.util.concurrent.ExecutorService;\nimport java.util.concurrent.LinkedBlockingQueue;\nimport java.util.concurrent.RejectedExecutionException;\nimport java.util.concurrent.Semaphore;\nimport java.util.concurrent.ThreadPoolExecutor;\nimport java.util.concurrent.TimeUnit;\n\nimport com.google.common.base.Optional;\nimport org.apache.rocketmq.client.QueryResult;\nimport org.apache.rocketmq.client.Validators;\nimport org.apache.rocketmq.client.common.ClientErrorCode;\nimport org.apache.rocketmq.client.exception.MQBrokerException;\nimport org.apache.rocketmq.client.exception.MQClientException;\nimport org.apache.rocketmq.client.exception.RequestTimeoutException;\nimport org.apache.rocketmq.client.hook.CheckForbiddenContext;\nimport org.apache.rocketmq.client.hook.CheckForbiddenHook;\nimport org.apache.rocketmq.client.hook.EndTransactionContext;\nimport org.apache.rocketmq.client.hook.EndTransactionHook;\nimport org.apache.rocketmq.client.hook.SendMessageContext;\nimport org.apache.rocketmq.client.hook.SendMessageHook;\nimport org.apache.rocketmq.client.impl.CommunicationMode;\nimport org.apache.rocketmq.client.impl.MQClientManager;\nimport org.apache.rocketmq.client.impl.factory.MQClientInstance;\nimport org.apache.rocketmq.client.latency.MQFaultStrategy;\nimport org.apache.rocketmq.client.latency.Resolver;\nimport org.apache.rocketmq.client.latency.ServiceDetector;\nimport org.apache.rocketmq.client.producer.DefaultMQProducer;\nimport org.apache.rocketmq.client.producer.LocalTransactionExecuter;\nimport org.apache.rocketmq.client.producer.LocalTransactionState;\nimport org.apache.rocketmq.client.producer.MessageQueueSelector;\nimport org.apache.rocketmq.client.producer.RequestCallback;\nimport org.apache.rocketmq.client.producer.RequestFutureHolder;\nimport org.apache.rocketmq.client.producer.RequestResponseFuture;\nimport org.apache.rocketmq.client.producer.SendCallback;\nimport org.apache.rocketmq.client.producer.SendResult;\nimport org.apache.rocketmq.client.producer.SendStatus;\nimport org.apache.rocketmq.client.producer.TransactionCheckListener;\nimport org.apache.rocketmq.client.producer.TransactionListener;\nimport org.apache.rocketmq.client.producer.TransactionMQProducer;\nimport org.apache.rocketmq.client.producer.TransactionSendResult;\nimport org.apache.rocketmq.common.MixAll;\nimport org.apache.rocketmq.common.ServiceState;\nimport org.apache.rocketmq.common.ThreadFactoryImpl;\nimport org.apache.rocketmq.common.UtilAll;\nimport org.apache.rocketmq.common.compression.CompressionType;\nimport org.apache.rocketmq.common.compression.Compressor;\nimport org.apache.rocketmq.common.compression.CompressorFactory;\nimport org.apache.rocketmq.common.help.FAQUrl;\nimport org.apache.rocketmq.common.message.Message;\nimport org.apache.rocketmq.common.message.MessageAccessor;\nimport org.apache.rocketmq.common.message.MessageBatch;\nimport org.apache.rocketmq.common.message.MessageClientIDSetter;\nimport org.apache.rocketmq.common.message.MessageConst;\nimport org.apache.rocketmq.common.message.MessageDecoder;\nimport org.apache.rocketmq.common.message.MessageExt;\nimport org.apache.rocketmq.common.message.MessageId;\nimport org.apache.rocketmq.common.message.MessageQueue;\nimport org.apache.rocketmq.common.message.MessageType;\nimport org.apache.rocketmq.common.sysflag.MessageSysFlag;\nimport org.apache.rocketmq.common.utils.CorrelationIdUtil;\nimport org.apache.rocketmq.remoting.RPCHook;\nimport org.apache.rocketmq.remoting.exception.RemotingConnectException;\nimport org.apache.rocketmq.remoting.exception.RemotingException;\nimport org.apache.rocketmq.remoting.exception.RemotingTimeoutException;\nimport org.apache.rocketmq.remoting.exception.RemotingTooMuchRequestException;\nimport org.apache.rocketmq.remoting.protocol.NamespaceUtil;\nimport org.apache.rocketmq.remoting.protocol.header.CheckTransactionStateRequestHeader;\nimport org.apache.rocketmq.remoting.protocol.header.EndTransactionRequestHeader;\nimport org.apache.rocketmq.remoting.protocol.header.SendMessageRequestHeader;\nimport org.apache.rocketmq.logging.org.slf4j.Logger;\nimport org.apache.rocketmq.logging.org.slf4j.LoggerFactory;\n\npublic class DefaultMQProducerImpl implements MQProducerInner {\n\n    private final Logger log = LoggerFactory.getLogger(DefaultMQProducerImpl.class);\n    private final Random random = new Random();\n    private final DefaultMQProducer defaultMQProducer;\n    private final ConcurrentMap topicPublishInfoTable =\n        new ConcurrentHashMap();\n    private final ArrayList sendMessageHookList = new ArrayList();\n    private final ArrayList endTransactionHookList = new ArrayList();\n    private final RPCHook rpcHook;\n    private final BlockingQueue asyncSenderThreadPoolQueue;\n    private final ExecutorService defaultAsyncSenderExecutor;\n    protected BlockingQueue checkRequestQueue;\n    protected ExecutorService checkExecutor;\n    private ServiceState serviceState = ServiceState.CREATE_JUST;\n    private MQClientInstance mQClientFactory;\n    private ArrayList checkForbiddenHookList = new ArrayList();\n    private MQFaultStrategy mqFaultStrategy;\n    private ExecutorService asyncSenderExecutor;\n\n    // compression related\n    private int compressLevel = Integer.parseInt(System.getProperty(MixAll.MESSAGE_COMPRESS_LEVEL, \"5\"));\n    private CompressionType compressType = CompressionType.of(System.getProperty(MixAll.MESSAGE_COMPRESS_TYPE, \"ZLIB\"));\n    private final Compressor compressor = CompressorFactory.getCompressor(compressType);\n\n    // backpressure related\n    private Semaphore semaphoreAsyncSendNum;\n    private Semaphore semaphoreAsyncSendSize;\n\n    public DefaultMQProducerImpl(final DefaultMQProducer defaultMQProducer) {\n        this(defaultMQProducer, null);\n    }\n\n    public DefaultMQProducerImpl(final DefaultMQProducer defaultMQProducer, RPCHook rpcHook) {\n        this.defaultMQProducer = defaultMQProducer;\n        this.rpcHook = rpcHook;\n\n        this.asyncSenderThreadPoolQueue = new LinkedBlockingQueue(50000);\n        this.defaultAsyncSenderExecutor = new ThreadPoolExecutor(\n            Runtime.getRuntime().availableProcessors(),\n            Runtime.getRuntime().availableProcessors(),\n            1000 * 60,\n            TimeUnit.MILLISECONDS,\n            this.asyncSenderThreadPoolQueue,\n            new ThreadFactoryImpl(\"AsyncSenderExecutor_\"));\n        if (defaultMQProducer.getBackPressureForAsyncSendNum() > 10) {\n            semaphoreAsyncSendNum = new Semaphore(Math.max(defaultMQProducer.getBackPressureForAsyncSendNum(), 10), true);\n        } else {\n            semaphoreAsyncSendNum = new Semaphore(10, true);\n            log.info(\"semaphoreAsyncSendNum can not be smaller than 10.\");\n        }\n\n        if (defaultMQProducer.getBackPressureForAsyncSendSize() > 1024 * 1024) {\n            semaphoreAsyncSendSize = new Semaphore(Math.max(defaultMQProducer.getBackPressureForAsyncSendSize(), 1024 * 1024), true);\n        } else {\n            semaphoreAsyncSendSize = new Semaphore(1024 * 1024, true);\n            log.info(\"semaphoreAsyncSendSize can not be smaller than 1M.\");\n        }\n\n        ServiceDetector serviceDetector = new ServiceDetector() {\n            @Override\n            public boolean detect(String endpoint, long timeoutMillis) {\n                Optional candidateTopic = pickTopic();\n                if (!candidateTopic.isPresent()) {\n                    return false;\n                }\n                try {\n                    MessageQueue mq = new MessageQueue(candidateTopic.get(), null, 0);\n                    mQClientFactory.getMQClientAPIImpl()\n                            .getMaxOffset(endpoint, mq, timeoutMillis);\n                    return true;\n                } catch (Exception e) {\n                    return false;\n                }\n            }\n        };\n\n        this.mqFaultStrategy = new MQFaultStrategy(defaultMQProducer.cloneClientConfig(), new Resolver() {\n            @Override\n            public String resolve(String name) {\n                return DefaultMQProducerImpl.this.mQClientFactory.findBrokerAddressInPublish(name);\n            }\n        }, serviceDetector);\n    }\n    private Optional pickTopic() {\n        if (topicPublishInfoTable.isEmpty()) {\n            return Optional.absent();\n        }\n        return Optional.of(topicPublishInfoTable.keySet().iterator().next());\n    }\n    public void registerCheckForbiddenHook(CheckForbiddenHook checkForbiddenHook) {\n        this.checkForbiddenHookList.add(checkForbiddenHook);\n        log.info(\"register a new checkForbiddenHook. hookName={}, allHookSize={}\", checkForbiddenHook.hookName(),\n            checkForbiddenHookList.size());\n    }\n\n    public void setSemaphoreAsyncSendNum(int num) {\n        semaphoreAsyncSendNum = new Semaphore(num, true);\n    }\n\n    public void setSemaphoreAsyncSendSize(int size) {\n        semaphoreAsyncSendSize = new Semaphore(size, true);\n    }\n\n    public void initTransactionEnv() {\n        TransactionMQProducer producer = (TransactionMQProducer) this.defaultMQProducer;\n        if (producer.getExecutorService() != null) {\n            this.checkExecutor = producer.getExecutorService();\n        } else {\n            this.checkRequestQueue = new LinkedBlockingQueue(producer.getCheckRequestHoldMax());\n            this.checkExecutor = new ThreadPoolExecutor(\n                producer.getCheckThreadPoolMinSize(),\n                producer.getCheckThreadPoolMaxSize(),\n                1000 * 60,\n                TimeUnit.MILLISECONDS,\n                this.checkRequestQueue);\n        }\n    }\n\n    public void destroyTransactionEnv() {\n        if (this.checkExecutor != null) {\n            this.checkExecutor.shutdown();\n        }\n    }\n\n    public void registerSendMessageHook(final SendMessageHook hook) {\n        this.sendMessageHookList.add(hook);\n        log.info(\"register sendMessage Hook, {}\", hook.hookName());\n    }\n\n    public void registerEndTransactionHook(final EndTransactionHook hook) {\n        this.endTransactionHookList.add(hook);\n        log.info(\"register endTransaction Hook, {}\", hook.hookName());\n    }\n\n    public void start() throws MQClientException {\n        this.start(true);\n    }\n\n    public void start(final boolean startFactory) throws MQClientException {\n        switch (this.serviceState) {\n            case CREATE_JUST:\n                this.serviceState = ServiceState.START_FAILED;\n\n                this.checkConfig();\n\n                if (!this.defaultMQProducer.getProducerGroup().equals(MixAll.CLIENT_INNER_PRODUCER_GROUP)) {\n                    this.defaultMQProducer.changeInstanceNameToPID();\n                }\n\n                this.mQClientFactory = MQClientManager.getInstance().getOrCreateMQClientInstance(this.defaultMQProducer, rpcHook);\n\n                boolean registerOK = mQClientFactory.registerProducer(this.defaultMQProducer.getProducerGroup(), this);\n                if (!registerOK) {\n                    this.serviceState = ServiceState.CREATE_JUST;\n                    throw new MQClientException(\"The producer group[\" + this.defaultMQProducer.getProducerGroup()\n                        + \"] has been created before, specify another name please.\" + FAQUrl.suggestTodo(FAQUrl.GROUP_NAME_DUPLICATE_URL),\n                        null);\n                }\n\n                if (startFactory) {\n                    mQClientFactory.start();\n                }\n\n                this.mqFaultStrategy.startDetector();\n\n                log.info(\"the producer [{}] start OK. sendMessageWithVIPChannel={}\", this.defaultMQProducer.getProducerGroup(),\n                    this.defaultMQProducer.isSendMessageWithVIPChannel());\n                this.serviceState = ServiceState.RUNNING;\n                break;\n            case RUNNING:\n            case START_FAILED:\n            case SHUTDOWN_ALREADY:\n                throw new MQClientException(\"The producer service state not OK, maybe started once, \"\n                    + this.serviceState\n                    + FAQUrl.suggestTodo(FAQUrl.CLIENT_SERVICE_NOT_OK),\n                    null);\n            default:\n                break;\n        }\n\n        this.mQClientFactory.sendHeartbeatToAllBrokerWithLock();\n\n        RequestFutureHolder.getInstance().startScheduledTask(this);\n\n    }\n\n    private void checkConfig() throws MQClientException {\n        Validators.checkGroup(this.defaultMQProducer.getProducerGroup());\n\n        if (this.defaultMQProducer.getProducerGroup().equals(MixAll.DEFAULT_PRODUCER_GROUP)) {\n            throw new MQClientException(\"producerGroup can not equal \" + MixAll.DEFAULT_PRODUCER_GROUP + \", please specify another one.\",\n                null);\n        }\n    }\n\n    public void shutdown() {\n        this.shutdown(true);\n    }\n\n    public void shutdown(final boolean shutdownFactory) {\n        switch (this.serviceState) {\n            case CREATE_JUST:\n                break;\n            case RUNNING:\n                this.mQClientFactory.unregisterProducer(this.defaultMQProducer.getProducerGroup());\n                this.defaultAsyncSenderExecutor.shutdown();\n                if (shutdownFactory) {\n                    this.mQClientFactory.shutdown();\n                }\n                this.mqFaultStrategy.shutdown();\n                RequestFutureHolder.getInstance().shutdown(this);\n                log.info(\"the producer [{}] shutdown OK\", this.defaultMQProducer.getProducerGroup());\n                this.serviceState = ServiceState.SHUTDOWN_ALREADY;\n                break;\n            case SHUTDOWN_ALREADY:\n                break;\n            default:\n                break;\n        }\n    }\n\n    @Override\n    public Set getPublishTopicList() {\n        return new HashSet(this.topicPublishInfoTable.keySet());\n    }\n\n    @Override\n    public boolean isPublishTopicNeedUpdate(String topic) {\n        TopicPublishInfo prev = this.topicPublishInfoTable.get(topic);\n\n        return null == prev || !prev.ok();\n    }\n\n    /**\n     * @deprecated This method will be removed in the version 5.0.0 and {@link DefaultMQProducerImpl#getCheckListener} is recommended.\n     */\n    @Override\n    @Deprecated\n    public TransactionCheckListener checkListener() {\n        if (this.defaultMQProducer instanceof TransactionMQProducer) {\n            TransactionMQProducer producer = (TransactionMQProducer) defaultMQProducer;\n            return producer.getTransactionCheckListener();\n        }\n\n        return null;\n    }\n\n    @Override\n    public TransactionListener getCheckListener() {\n        if (this.defaultMQProducer instanceof TransactionMQProducer) {\n            TransactionMQProducer producer = (TransactionMQProducer) defaultMQProducer;\n            return producer.getTransactionListener();\n        }\n        return null;\n    }\n\n    @Override\n    public void checkTransactionState(final String addr, final MessageExt msg,\n        final CheckTransactionStateRequestHeader header) {\n        Runnable request = new Runnable() {\n            private final String brokerAddr = addr;\n            private final MessageExt message = msg;\n            private final CheckTransactionStateRequestHeader checkRequestHeader = header;\n            private final String group = DefaultMQProducerImpl.this.defaultMQProducer.getProducerGroup();\n\n            @Override\n            public void run() {\n                TransactionCheckListener transactionCheckListener = DefaultMQProducerImpl.this.checkListener();\n                TransactionListener transactionListener = getCheckListener();\n                if (transactionCheckListener != null || transactionListener != null) {\n                    LocalTransactionState localTransactionState = LocalTransactionState.UNKNOW;\n                    Throwable exception = null;\n                    try {\n                        if (transactionCheckListener != null) {\n                            localTransactionState = transactionCheckListener.checkLocalTransactionState(message);\n                        } else {\n                            log.debug(\"TransactionCheckListener is null, used new check API, producerGroup={}\", group);\n                            localTransactionState = transactionListener.checkLocalTransaction(message);\n                        }\n                    } catch (Throwable e) {\n                        log.error(\"Broker call checkTransactionState, but checkLocalTransactionState exception\", e);\n                        exception = e;\n                    }\n\n                    this.processTransactionState(\n                        localTransactionState,\n                        group,\n                        exception);\n                } else {\n                    log.warn(\"CheckTransactionState, pick transactionCheckListener by group[{}] failed\", group);\n                }\n            }\n\n            private void processTransactionState(\n                final LocalTransactionState localTransactionState,\n                final String producerGroup,\n                final Throwable exception) {\n                final EndTransactionRequestHeader thisHeader = new EndTransactionRequestHeader();\n                thisHeader.setCommitLogOffset(checkRequestHeader.getCommitLogOffset());\n                thisHeader.setProducerGroup(producerGroup);\n                thisHeader.setTranStateTableOffset(checkRequestHeader.getTranStateTableOffset());\n                thisHeader.setFromTransactionCheck(true);\n                thisHeader.setBname(checkRequestHeader.getBname());\n\n                String uniqueKey = message.getProperties().get(MessageConst.PROPERTY_UNIQ_CLIENT_MESSAGE_ID_KEYIDX);\n                if (uniqueKey == null) {\n                    uniqueKey = message.getMsgId();\n                }\n                thisHeader.setMsgId(uniqueKey);\n                thisHeader.setTransactionId(checkRequestHeader.getTransactionId());\n                switch (localTransactionState) {\n                    case COMMIT_MESSAGE:\n                        thisHeader.setCommitOrRollback(MessageSysFlag.TRANSACTION_COMMIT_TYPE);\n                        break;\n                    case ROLLBACK_MESSAGE:\n                        thisHeader.setCommitOrRollback(MessageSysFlag.TRANSACTION_ROLLBACK_TYPE);\n                        log.warn(\"when broker check, client rollback this transaction, {}\", thisHeader);\n                        break;\n                    case UNKNOW:\n                        thisHeader.setCommitOrRollback(MessageSysFlag.TRANSACTION_NOT_TYPE);\n                        log.warn(\"when broker check, client does not know this transaction state, {}\", thisHeader);\n                        break;\n                    default:\n                        break;\n                }\n\n                String remark = null;\n                if (exception != null) {\n                    remark = \"checkLocalTransactionState Exception: \" + UtilAll.exceptionSimpleDesc(exception);\n                }\n                doExecuteEndTransactionHook(msg, uniqueKey, brokerAddr, localTransactionState, true);\n\n                try {\n                    DefaultMQProducerImpl.this.mQClientFactory.getMQClientAPIImpl().endTransactionOneway(brokerAddr, thisHeader, remark,\n                        3000);\n                } catch (Exception e) {\n                    log.error(\"endTransactionOneway exception\", e);\n                }\n            }\n        };\n\n        this.checkExecutor.submit(request);\n    }\n\n    @Override\n    public void updateTopicPublishInfo(final String topic, final TopicPublishInfo info) {\n        if (info != null && topic != null) {\n            TopicPublishInfo prev = this.topicPublishInfoTable.put(topic, info);\n            if (prev != null) {\n                log.info(\"updateTopicPublishInfo prev is not null, \" + prev);\n            }\n        }\n    }\n\n    @Override\n    public boolean isUnitMode() {\n        return this.defaultMQProducer.isUnitMode();\n    }\n\n    public void createTopic(String key, String newTopic, int queueNum) throws MQClientException {\n        createTopic(key, newTopic, queueNum, 0);\n    }\n\n    public void createTopic(String key, String newTopic, int queueNum, int topicSysFlag) throws MQClientException {\n        this.makeSureStateOK();\n        Validators.checkTopic(newTopic);\n        Validators.isSystemTopic(newTopic);\n\n        this.mQClientFactory.getMQAdminImpl().createTopic(key, newTopic, queueNum, topicSysFlag, null);\n    }\n\n    private void makeSureStateOK() throws MQClientException {\n        if (this.serviceState != ServiceState.RUNNING) {\n            throw new MQClientException(\"The producer service state not OK, \"\n                + this.serviceState\n                + FAQUrl.suggestTodo(FAQUrl.CLIENT_SERVICE_NOT_OK),\n                null);\n        }\n    }\n\n    public List fetchPublishMessageQueues(String topic) throws MQClientException {\n        this.makeSureStateOK();\n        return this.mQClientFactory.getMQAdminImpl().fetchPublishMessageQueues(topic);\n    }\n\n    public long searchOffset(MessageQueue mq, long timestamp) throws MQClientException {\n        this.makeSureStateOK();\n        return this.mQClientFactory.getMQAdminImpl().searchOffset(mq, timestamp);\n    }\n\n    public long maxOffset(MessageQueue mq) throws MQClientException {\n        this.makeSureStateOK();\n        return this.mQClientFactory.getMQAdminImpl().maxOffset(mq);\n    }\n\n    public long minOffset(MessageQueue mq) throws MQClientException {\n        this.makeSureStateOK();\n        return this.mQClientFactory.getMQAdminImpl().minOffset(mq);\n    }\n\n    public long earliestMsgStoreTime(MessageQueue mq) throws MQClientException {\n        this.makeSureStateOK();\n        return this.mQClientFactory.getMQAdminImpl().earliestMsgStoreTime(mq);\n    }\n\n    public MessageExt viewMessage(\n        String msgId) throws RemotingException, MQBrokerException, InterruptedException, MQClientException {\n        this.makeSureStateOK();\n\n        return this.mQClientFactory.getMQAdminImpl().viewMessage(msgId);\n    }\n\n    public QueryResult queryMessage(String topic, String key, int maxNum, long begin, long end)\n        throws MQClientException, InterruptedException {\n        this.makeSureStateOK();\n        return this.mQClientFactory.getMQAdminImpl().queryMessage(topic, key, maxNum, begin, end);\n    }\n\n    public MessageExt queryMessageByUniqKey(String topic, String uniqKey)\n        throws MQClientException, InterruptedException {\n        this.makeSureStateOK();\n        return this.mQClientFactory.getMQAdminImpl().queryMessageByUniqKey(topic, uniqKey);\n    }\n\n    /**\n     * DEFAULT ASYNC -------------------------------------------------------\n     */\n    public void send(Message msg,\n        SendCallback sendCallback) throws MQClientException, RemotingException, InterruptedException {\n        send(msg, sendCallback, this.defaultMQProducer.getSendMsgTimeout());\n    }\n\n    /**\n     * @param msg\n     * @param sendCallback\n     * @param timeout      the `sendCallback` will be invoked at most time\n     * @throws RejectedExecutionException\n     * @deprecated It will be removed at 4.4.0 cause for exception handling and the wrong Semantics of timeout. A new one will be\n     * provided in next version\n     */\n    @Deprecated\n    public void send(final Message msg, final SendCallback sendCallback, final long timeout)\n        throws MQClientException, RemotingException, InterruptedException {\n        BackpressureSendCallBack newCallBack = new BackpressureSendCallBack(sendCallback);\n\n        final long beginStartTime = System.currentTimeMillis();\n        Runnable runnable = new Runnable() {\n            @Override\n            public void run() {\n                long costTime = System.currentTimeMillis() - beginStartTime;\n                if (timeout > costTime) {\n                    try {\n                        sendDefaultImpl(msg, CommunicationMode.ASYNC, newCallBack, timeout - costTime);\n                    } catch (Exception e) {\n                        newCallBack.onException(e);\n                    }\n                } else {\n                    newCallBack.onException(\n                        new RemotingTooMuchRequestException(\"DEFAULT ASYNC send call timeout\"));\n                }\n            }\n        };\n        executeAsyncMessageSend(runnable, msg, newCallBack, timeout, beginStartTime);\n    }\n\n    class BackpressureSendCallBack implements SendCallback {\n        public boolean isSemaphoreAsyncSizeAquired = false;\n        public boolean isSemaphoreAsyncNumAquired = false;\n        public int msgLen;\n        private final SendCallback sendCallback;\n\n        public BackpressureSendCallBack(final SendCallback sendCallback) {\n            this.sendCallback = sendCallback;\n        }\n\n        @Override\n        public void onSuccess(SendResult sendResult) {\n            if (isSemaphoreAsyncSizeAquired) {\n                semaphoreAsyncSendSize.release(msgLen);\n            }\n            if (isSemaphoreAsyncNumAquired) {\n                semaphoreAsyncSendNum.release();\n            }\n            sendCallback.onSuccess(sendResult);\n        }\n\n        @Override\n        public void onException(Throwable e) {\n            if (isSemaphoreAsyncSizeAquired) {\n                semaphoreAsyncSendSize.release(msgLen);\n            }\n            if (isSemaphoreAsyncNumAquired) {\n                semaphoreAsyncSendNum.release();\n            }\n            sendCallback.onException(e);\n        }\n    }\n\n    public void executeAsyncMessageSend(Runnable runnable, final Message msg, final BackpressureSendCallBack sendCallback,\n        final long timeout, final long beginStartTime)\n        throws MQClientException, InterruptedException {\n        ExecutorService executor = this.getAsyncSenderExecutor();\n        boolean isEnableBackpressureForAsyncMode = this.getDefaultMQProducer().isEnableBackpressureForAsyncMode();\n        boolean isSemaphoreAsyncNumAquired = false;\n        boolean isSemaphoreAsyncSizeAquired = false;\n        int msgLen = msg.getBody() == null ? 1 : msg.getBody().length;\n\n        try {\n            if (isEnableBackpressureForAsyncMode) {\n                long costTime = System.currentTimeMillis() - beginStartTime;\n                isSemaphoreAsyncNumAquired = timeout - costTime > 0\n                    && semaphoreAsyncSendNum.tryAcquire(timeout - costTime, TimeUnit.MILLISECONDS);\n                if (!isSemaphoreAsyncNumAquired) {\n                    sendCallback.onException(\n                        new RemotingTooMuchRequestException(\"send message tryAcquire semaphoreAsyncNum timeout\"));\n                    return;\n                }\n                costTime = System.currentTimeMillis() - beginStartTime;\n                isSemaphoreAsyncSizeAquired = timeout - costTime > 0\n                    && semaphoreAsyncSendSize.tryAcquire(msgLen, timeout - costTime, TimeUnit.MILLISECONDS);\n                if (!isSemaphoreAsyncSizeAquired) {\n                    sendCallback.onException(\n                        new RemotingTooMuchRequestException(\"send message tryAcquire semaphoreAsyncSize timeout\"));\n                    return;\n                }\n            }\n            sendCallback.isSemaphoreAsyncSizeAquired = isSemaphoreAsyncSizeAquired;\n            sendCallback.isSemaphoreAsyncNumAquired = isSemaphoreAsyncNumAquired;\n            sendCallback.msgLen = msgLen;\n            executor.submit(runnable);\n        } catch (RejectedExecutionException e) {\n            if (isEnableBackpressureForAsyncMode) {\n                runnable.run();\n            } else {\n                throw new MQClientException(\"executor rejected \", e);\n            }\n        }\n    }\n\n    public MessageQueue invokeMessageQueueSelector(Message msg, MessageQueueSelector selector, Object arg,\n                                                   final long timeout) throws MQClientException, RemotingTooMuchRequestException {\n        long beginStartTime = System.currentTimeMillis();\n        this.makeSureStateOK();\n        Validators.checkMessage(msg, this.defaultMQProducer);\n\n        TopicPublishInfo topicPublishInfo = this.tryToFindTopicPublishInfo(msg.getTopic());\n        if (topicPublishInfo != null && topicPublishInfo.ok()) {\n            MessageQueue mq = null;\n            try {\n                List messageQueueList =\n                        mQClientFactory.getMQAdminImpl().parsePublishMessageQueues(topicPublishInfo.getMessageQueueList());\n                Message userMessage = MessageAccessor.cloneMessage(msg);\n                String userTopic = NamespaceUtil.withoutNamespace(userMessage.getTopic(), mQClientFactory.getClientConfig().getNamespace());\n                userMessage.setTopic(userTopic);\n\n                mq = mQClientFactory.getClientConfig().queueWithNamespace(selector.select(messageQueueList, userMessage, arg));\n            } catch (Throwable e) {\n                throw new MQClientException(\"select message queue threw exception.\", e);\n            }\n\n            long costTime = System.currentTimeMillis() - beginStartTime;\n            if (timeout  nsList = this.getMqClientFactory().getMQClientAPIImpl().getNameServerAddressList();\n        if (null == nsList || nsList.isEmpty()) {\n            throw new MQClientException(\n                \"No name server address, please set it.\" + FAQUrl.suggestTodo(FAQUrl.NAME_SERVER_ADDR_NOT_EXIST_URL), null).setResponseCode(ClientErrorCode.NO_NAME_SERVER_EXCEPTION);\n        }\n\n    }\n\n    private SendResult sendDefaultImpl(\n        Message msg,\n        final CommunicationMode communicationMode,\n        final SendCallback sendCallback,\n        final long timeout\n    ) throws MQClientException, RemotingException, MQBrokerException, InterruptedException {\n        this.makeSureStateOK();\n        Validators.checkMessage(msg, this.defaultMQProducer);\n        final long invokeID = random.nextLong();\n        long beginTimestampFirst = System.currentTimeMillis();\n        long beginTimestampPrev = beginTimestampFirst;\n        long endTimestamp = beginTimestampFirst;\n        TopicPublishInfo topicPublishInfo = this.tryToFindTopicPublishInfo(msg.getTopic());\n        if (topicPublishInfo != null && topicPublishInfo.ok()) {\n            boolean callTimeout = false;\n            MessageQueue mq = null;\n            Exception exception = null;\n            SendResult sendResult = null;\n            int timesTotal = communicationMode == CommunicationMode.SYNC ? 1 + this.defaultMQProducer.getRetryTimesWhenSendFailed() : 1;\n            int times = 0;\n            String[] brokersSent = new String[timesTotal];\n            boolean resetIndex = false;\n            for (; times  0) {\n                    resetIndex = true;\n                }\n                MessageQueue mqSelected = this.selectOneMessageQueue(topicPublishInfo, lastBrokerName, resetIndex);\n                if (mqSelected != null) {\n                    mq = mqSelected;\n                    brokersSent[times] = mq.getBrokerName();\n                    try {\n                        beginTimestampPrev = System.currentTimeMillis();\n                        if (times > 0) {\n                            //Reset topic with namespace during resend.\n                            msg.setTopic(this.defaultMQProducer.withNamespace(msg.getTopic()));\n                        }\n                        long costTime = beginTimestampPrev - beginTimestampFirst;\n                        if (timeout = this.defaultMQProducer.getCompressMsgBodyOverHowmuch()) {\n                try {\n                    byte[] data = compressor.compress(body, compressLevel);\n                    if (data != null) {\n                        msg.setBody(data);\n                        return true;\n                    }\n                } catch (IOException e) {\n                    log.error(\"tryToCompressMessage exception\", e);\n                    if (log.isDebugEnabled()) {\n                        log.debug(msg.toString());\n                    }\n                }\n            }\n        }\n\n        return false;\n    }\n\n    public boolean hasCheckForbiddenHook() {\n        return !checkForbiddenHookList.isEmpty();\n    }\n\n    public void executeCheckForbiddenHook(final CheckForbiddenContext context) throws MQClientException {\n        if (hasCheckForbiddenHook()) {\n            for (CheckForbiddenHook hook : checkForbiddenHookList) {\n                hook.checkForbidden(context);\n            }\n        }\n    }\n\n    public boolean hasSendMessageHook() {\n        return !this.sendMessageHookList.isEmpty();\n    }\n\n    public void executeSendMessageHookBefore(final SendMessageContext context) {\n        if (!this.sendMessageHookList.isEmpty()) {\n            for (SendMessageHook hook : this.sendMessageHookList) {\n                try {\n                    hook.sendMessageBefore(context);\n                } catch (Throwable e) {\n                    log.warn(\"failed to executeSendMessageHookBefore\", e);\n                }\n            }\n        }\n    }\n\n    public void executeSendMessageHookAfter(final SendMessageContext context) {\n        if (!this.sendMessageHookList.isEmpty()) {\n            for (SendMessageHook hook : this.sendMessageHookList) {\n                try {\n                    hook.sendMessageAfter(context);\n                } catch (Throwable e) {\n                    log.warn(\"failed to executeSendMessageHookAfter\", e);\n                }\n            }\n        }\n    }\n\n    public boolean hasEndTransactionHook() {\n        return !this.endTransactionHookList.isEmpty();\n    }\n\n    public void executeEndTransactionHook(final EndTransactionContext context) {\n        if (!this.endTransactionHookList.isEmpty()) {\n            for (EndTransactionHook hook : this.endTransactionHookList) {\n                try {\n                    hook.endTransaction(context);\n                } catch (Throwable e) {\n                    log.warn(\"failed to executeEndTransactionHook\", e);\n                }\n            }\n        }\n    }\n\n    public void doExecuteEndTransactionHook(Message msg, String msgId, String brokerAddr, LocalTransactionState state,\n        boolean fromTransactionCheck) {\n        if (hasEndTransactionHook()) {\n            EndTransactionContext context = new EndTransactionContext();\n            context.setProducerGroup(defaultMQProducer.getProducerGroup());\n            context.setBrokerAddr(brokerAddr);\n            context.setMessage(msg);\n            context.setMsgId(msgId);\n            context.setTransactionId(msg.getTransactionId());\n            context.setTransactionState(state);\n            context.setFromTransactionCheck(fromTransactionCheck);\n            executeEndTransactionHook(context);\n        }\n    }\n\n    /**\n     * DEFAULT ONEWAY -------------------------------------------------------\n     */\n    public void sendOneway(Message msg) throws MQClientException, RemotingException, InterruptedException {\n        try {\n            this.sendDefaultImpl(msg, CommunicationMode.ONEWAY, null, this.defaultMQProducer.getSendMsgTimeout());\n        } catch (MQBrokerException e) {\n            throw new MQClientException(\"unknown exception\", e);\n        }\n    }\n\n    /**\n     * KERNEL SYNC -------------------------------------------------------\n     */\n    public SendResult send(Message msg, MessageQueue mq)\n        throws MQClientException, RemotingException, MQBrokerException, InterruptedException {\n        return send(msg, mq, this.defaultMQProducer.getSendMsgTimeout());\n    }\n\n    public SendResult send(Message msg, MessageQueue mq, long timeout)\n        throws MQClientException, RemotingException, MQBrokerException, InterruptedException {\n        long beginStartTime = System.currentTimeMillis();\n        this.makeSureStateOK();\n        Validators.checkMessage(msg, this.defaultMQProducer);\n\n        if (!msg.getTopic().equals(mq.getTopic())) {\n            throw new MQClientException(\"message's topic not equal mq's topic\", null);\n        }\n\n        long costTime = System.currentTimeMillis() - beginStartTime;\n        if (timeout  costTime) {\n                        try {\n                            sendKernelImpl(msg, mq, CommunicationMode.ASYNC, newCallBack, null,\n                                timeout - costTime);\n                        } catch (MQBrokerException e) {\n                            throw new MQClientException(\"unknown exception\", e);\n                        }\n                    } else {\n                        newCallBack.onException(new RemotingTooMuchRequestException(\"call timeout\"));\n                    }\n                } catch (Exception e) {\n                    newCallBack.onException(e);\n                }\n            }\n\n        };\n\n        executeAsyncMessageSend(runnable, msg, newCallBack, timeout, beginStartTime);\n    }\n\n    /**\n     * KERNEL ONEWAY -------------------------------------------------------\n     */\n    public void sendOneway(Message msg,\n        MessageQueue mq) throws MQClientException, RemotingException, InterruptedException {\n        this.makeSureStateOK();\n        Validators.checkMessage(msg, this.defaultMQProducer);\n\n        try {\n            this.sendKernelImpl(msg, mq, CommunicationMode.ONEWAY, null, null, this.defaultMQProducer.getSendMsgTimeout());\n        } catch (MQBrokerException e) {\n            throw new MQClientException(\"unknown exception\", e);\n        }\n    }\n\n    /**\n     * SELECT SYNC -------------------------------------------------------\n     */\n    public SendResult send(Message msg, MessageQueueSelector selector, Object arg)\n        throws MQClientException, RemotingException, MQBrokerException, InterruptedException {\n        return send(msg, selector, arg, this.defaultMQProducer.getSendMsgTimeout());\n    }\n\n    public SendResult send(Message msg, MessageQueueSelector selector, Object arg, long timeout)\n        throws MQClientException, RemotingException, MQBrokerException, InterruptedException {\n        return this.sendSelectImpl(msg, selector, arg, CommunicationMode.SYNC, null, timeout);\n    }\n\n    private SendResult sendSelectImpl(\n        Message msg,\n        MessageQueueSelector selector,\n        Object arg,\n        final CommunicationMode communicationMode,\n        final SendCallback sendCallback, final long timeout\n    ) throws MQClientException, RemotingException, MQBrokerException, InterruptedException {\n        long beginStartTime = System.currentTimeMillis();\n        this.makeSureStateOK();\n        Validators.checkMessage(msg, this.defaultMQProducer);\n\n        TopicPublishInfo topicPublishInfo = this.tryToFindTopicPublishInfo(msg.getTopic());\n        if (topicPublishInfo != null && topicPublishInfo.ok()) {\n            MessageQueue mq = null;\n            try {\n                List messageQueueList =\n                    mQClientFactory.getMQAdminImpl().parsePublishMessageQueues(topicPublishInfo.getMessageQueueList());\n                Message userMessage = MessageAccessor.cloneMessage(msg);\n                String userTopic = NamespaceUtil.withoutNamespace(userMessage.getTopic(), mQClientFactory.getClientConfig().getNamespace());\n                userMessage.setTopic(userTopic);\n\n                mq = mQClientFactory.getClientConfig().queueWithNamespace(selector.select(messageQueueList, userMessage, arg));\n            } catch (Throwable e) {\n                throw new MQClientException(\"select message queue threw exception.\", e);\n            }\n\n            long costTime = System.currentTimeMillis() - beginStartTime;\n            if (timeout  costTime) {\n                    try {\n                        try {\n                            sendSelectImpl(msg, selector, arg, CommunicationMode.ASYNC, newCallBack,\n                                timeout - costTime);\n                        } catch (MQBrokerException e) {\n                            throw new MQClientException(\"unknown exception\", e);\n                        }\n                    } catch (Exception e) {\n                        newCallBack.onException(e);\n                    }\n                } else {\n                    newCallBack.onException(new RemotingTooMuchRequestException(\"call timeout\"));\n                }\n            }\n\n        };\n        executeAsyncMessageSend(runnable, msg, newCallBack, timeout, beginStartTime);\n    }\n\n    /**\n     * SELECT ONEWAY -------------------------------------------------------\n     */\n    public void sendOneway(Message msg, MessageQueueSelector selector, Object arg)\n        throws MQClientException, RemotingException, InterruptedException {\n        try {\n            this.sendSelectImpl(msg, selector, arg, CommunicationMode.ONEWAY, null, this.defaultMQProducer.getSendMsgTimeout());\n        } catch (MQBrokerException e) {\n            throw new MQClientException(\"unknown exception\", e);\n        }\n    }\n\n    public TransactionSendResult sendMessageInTransaction(final Message msg,\n        final LocalTransactionExecuter localTransactionExecuter, final Object arg)\n        throws MQClientException {\n        TransactionListener transactionListener = getCheckListener();\n        if (null == localTransactionExecuter && null == transactionListener) {\n            throw new MQClientException(\"tranExecutor is null\", null);\n        }\n\n        // ignore DelayTimeLevel parameter\n        if (msg.getDelayTimeLevel() != 0) {\n            MessageAccessor.clearProperty(msg, MessageConst.PROPERTY_DELAY_TIME_LEVEL);\n        }\n\n        Validators.checkMessage(msg, this.defaultMQProducer);\n\n        SendResult sendResult = null;\n        MessageAccessor.putProperty(msg, MessageConst.PROPERTY_TRANSACTION_PREPARED, \"true\");\n        MessageAccessor.putProperty(msg, MessageConst.PROPERTY_PRODUCER_GROUP, this.defaultMQProducer.getProducerGroup());\n        try {\n            sendResult = this.send(msg);\n        } catch (Exception e) {\n            throw new MQClientException(\"send message Exception\", e);\n        }\n\n        LocalTransactionState localTransactionState = LocalTransactionState.UNKNOW;\n        Throwable localException = null;\n        switch (sendResult.getSendStatus()) {\n            case SEND_OK: {\n                try {\n                    if (sendResult.getTransactionId() != null) {\n                        msg.putUserProperty(\"__transactionId__\", sendResult.getTransactionId());\n                    }\n                    String transactionId = msg.getProperty(MessageConst.PROPERTY_UNIQ_CLIENT_MESSAGE_ID_KEYIDX);\n                    if (null != transactionId && !\"\".equals(transactionId)) {\n                        msg.setTransactionId(transactionId);\n                    }\n                    if (null != localTransactionExecuter) {\n                        localTransactionState = localTransactionExecuter.executeLocalTransactionBranch(msg, arg);\n                    } else {\n                        log.debug(\"Used new transaction API\");\n                        localTransactionState = transactionListener.executeLocalTransaction(msg, arg);\n                    }\n                    if (null == localTransactionState) {\n                        localTransactionState = LocalTransactionState.UNKNOW;\n                    }\n\n                    if (localTransactionState != LocalTransactionState.COMMIT_MESSAGE) {\n                        log.info(\"executeLocalTransactionBranch return: {} messageTopic: {} transactionId: {} tag: {} key: {}\",\n                            localTransactionState, msg.getTopic(), msg.getTransactionId(), msg.getTags(), msg.getKeys());\n                    }\n                } catch (Throwable e) {\n                    log.error(\"executeLocalTransactionBranch exception, messageTopic: {} transactionId: {} tag: {} key: {}\",\n                        msg.getTopic(), msg.getTransactionId(), msg.getTags(), msg.getKeys(), e);\n                    localException = e;\n                }\n            }\n            break;\n            case FLUSH_DISK_TIMEOUT:\n            case FLUSH_SLAVE_TIMEOUT:\n            case SLAVE_NOT_AVAILABLE:\n                localTransactionState = LocalTransactionState.ROLLBACK_MESSAGE;\n                break;\n            default:\n                break;\n        }\n\n        try {\n            this.endTransaction(msg, sendResult, localTransactionState, localException);\n        } catch (Exception e) {\n            log.warn(\"local transaction execute \" + localTransactionState + \", but end broker transaction failed\", e);\n        }\n\n        TransactionSendResult transactionSendResult = new TransactionSendResult();\n        transactionSendResult.setSendStatus(sendResult.getSendStatus());\n        transactionSendResult.setMessageQueue(sendResult.getMessageQueue());\n        transactionSendResult.setMsgId(sendResult.getMsgId());\n        transactionSendResult.setQueueOffset(sendResult.getQueueOffset());\n        transactionSendResult.setTransactionId(sendResult.getTransactionId());\n        transactionSendResult.setLocalTransactionState(localTransactionState);\n        return transactionSendResult;\n    }\n\n    /**\n     * DEFAULT SYNC -------------------------------------------------------\n     */\n    public SendResult send(\n        Message msg) throws MQClientException, RemotingException, MQBrokerException, InterruptedException {\n        return send(msg, this.defaultMQProducer.getSendMsgTimeout());\n    }\n\n    public void endTransaction(\n        final Message msg,\n        final SendResult sendResult,\n        final LocalTransactionState localTransactionState,\n        final Throwable localException) throws RemotingException, MQBrokerException, InterruptedException, UnknownHostException {\n        final MessageId id;\n        if (sendResult.getOffsetMsgId() != null) {\n            id = MessageDecoder.decodeMessageId(sendResult.getOffsetMsgId());\n        } else {\n            id = MessageDecoder.decodeMessageId(sendResult.getMsgId());\n        }\n        String transactionId = sendResult.getTransactionId();\n        final String destBrokerName = this.mQClientFactory.getBrokerNameFromMessageQueue(defaultMQProducer.queueWithNamespace(sendResult.getMessageQueue()));\n        final String brokerAddr = this.mQClientFactory.findBrokerAddressInPublish(destBrokerName);\n        EndTransactionRequestHeader requestHeader = new EndTransactionRequestHeader();\n        requestHeader.setTransactionId(transactionId);\n        requestHeader.setCommitLogOffset(id.getOffset());\n        requestHeader.setBname(destBrokerName);\n        switch (localTransactionState) {\n            case COMMIT_MESSAGE:\n                requestHeader.setCommitOrRollback(MessageSysFlag.TRANSACTION_COMMIT_TYPE);\n                break;\n            case ROLLBACK_MESSAGE:\n                requestHeader.setCommitOrRollback(MessageSysFlag.TRANSACTION_ROLLBACK_TYPE);\n                break;\n            case UNKNOW:\n                requestHeader.setCommitOrRollback(MessageSysFlag.TRANSACTION_NOT_TYPE);\n                break;\n            default:\n                break;\n        }\n\n        doExecuteEndTransactionHook(msg, sendResult.getMsgId(), brokerAddr, localTransactionState, false);\n        requestHeader.setProducerGroup(this.defaultMQProducer.getProducerGroup());\n        requestHeader.setTranStateTableOffset(sendResult.getQueueOffset());\n        requestHeader.setMsgId(sendResult.getMsgId());\n        String remark = localException != null ? (\"executeLocalTransactionBranch exception: \" + localException.toString()) : null;\n        this.mQClientFactory.getMQClientAPIImpl().endTransactionOneway(brokerAddr, requestHeader, remark,\n            this.defaultMQProducer.getSendMsgTimeout());\n    }\n\n    public void setCallbackExecutor(final ExecutorService callbackExecutor) {\n        this.mQClientFactory.getMQClientAPIImpl().getRemotingClient().setCallbackExecutor(callbackExecutor);\n    }\n\n    public ExecutorService getAsyncSenderExecutor() {\n        return null == asyncSenderExecutor ? defaultAsyncSenderExecutor : asyncSenderExecutor;\n    }\n\n    public void setAsyncSenderExecutor(ExecutorService asyncSenderExecutor) {\n        this.asyncSenderExecutor = asyncSenderExecutor;\n    }\n\n    public SendResult send(Message msg,\n        long timeout) throws MQClientException, RemotingException, MQBrokerException, InterruptedException {\n        return this.sendDefaultImpl(msg, CommunicationMode.SYNC, null, timeout);\n    }\n\n    public Message request(final Message msg,\n        long timeout) throws RequestTimeoutException, MQClientException, RemotingException, MQBrokerException, InterruptedException {\n        long beginTimestamp = System.currentTimeMillis();\n        prepareSendRequest(msg, timeout);\n        final String correlationId = msg.getProperty(MessageConst.PROPERTY_CORRELATION_ID);\n\n        try {\n            final RequestResponseFuture requestResponseFuture = new RequestResponseFuture(correlationId, timeout, null);\n            RequestFutureHolder.getInstance().getRequestFutureTable().put(correlationId, requestResponseFuture);\n\n            long cost = System.currentTimeMillis() - beginTimestamp;\n            this.sendDefaultImpl(msg, CommunicationMode.ASYNC, new SendCallback() {\n                @Override\n                public void onSuccess(SendResult sendResult) {\n                    requestResponseFuture.setSendRequestOk(true);\n                }\n\n                @Override\n                public void onException(Throwable e) {\n                    requestResponseFuture.setSendRequestOk(false);\n                    requestResponseFuture.putResponseMessage(null);\n                    requestResponseFuture.setCause(e);\n                }\n            }, timeout - cost);\n\n            return waitResponse(msg, timeout, requestResponseFuture, cost);\n        } finally {\n            RequestFutureHolder.getInstance().getRequestFutureTable().remove(correlationId);\n        }\n    }\n\n    public void request(Message msg, final RequestCallback requestCallback, long timeout)\n        throws RemotingException, InterruptedException, MQClientException, MQBrokerException {\n        long beginTimestamp = System.currentTimeMillis();\n        prepareSendRequest(msg, timeout);\n        final String correlationId = msg.getProperty(MessageConst.PROPERTY_CORRELATION_ID);\n\n        final RequestResponseFuture requestResponseFuture = new RequestResponseFuture(correlationId, timeout, requestCallback);\n        RequestFutureHolder.getInstance().getRequestFutureTable().put(correlationId, requestResponseFuture);\n\n        long cost = System.currentTimeMillis() - beginTimestamp;\n        this.sendDefaultImpl(msg, CommunicationMode.ASYNC, new SendCallback() {\n            @Override\n            public void onSuccess(SendResult sendResult) {\n                requestResponseFuture.setSendRequestOk(true);\n                requestResponseFuture.executeRequestCallback();\n            }\n\n            @Override\n            public void onException(Throwable e) {\n                requestResponseFuture.setCause(e);\n                requestFail(correlationId);\n            }\n        }, timeout - cost);\n    }\n\n    public Message request(final Message msg, final MessageQueueSelector selector, final Object arg,\n        final long timeout) throws MQClientException, RemotingException, MQBrokerException,\n        InterruptedException, RequestTimeoutException {\n        long beginTimestamp = System.currentTimeMillis();\n        prepareSendRequest(msg, timeout);\n        final String correlationId = msg.getProperty(MessageConst.PROPERTY_CORRELATION_ID);\n\n        try {\n            final RequestResponseFuture requestResponseFuture = new RequestResponseFuture(correlationId, timeout, null);\n            RequestFutureHolder.getInstance().getRequestFutureTable().put(correlationId, requestResponseFuture);\n\n            long cost = System.currentTimeMillis() - beginTimestamp;\n            this.sendSelectImpl(msg, selector, arg, CommunicationMode.ASYNC, new SendCallback() {\n                @Override\n                public void onSuccess(SendResult sendResult) {\n                    requestResponseFuture.setSendRequestOk(true);\n                }\n\n                @Override\n                public void onException(Throwable e) {\n                    requestResponseFuture.setSendRequestOk(false);\n                    requestResponseFuture.putResponseMessage(null);\n                    requestResponseFuture.setCause(e);\n                }\n            }, timeout - cost);\n\n            return waitResponse(msg, timeout, requestResponseFuture, cost);\n        } finally {\n            RequestFutureHolder.getInstance().getRequestFutureTable().remove(correlationId);\n        }\n    }\n\n    public void request(final Message msg, final MessageQueueSelector selector, final Object arg,\n        final RequestCallback requestCallback, final long timeout)\n        throws RemotingException, InterruptedException, MQClientException, MQBrokerException {\n        long beginTimestamp = System.currentTimeMillis();\n        prepareSendRequest(msg, timeout);\n        final String correlationId = msg.getProperty(MessageConst.PROPERTY_CORRELATION_ID);\n\n        final RequestResponseFuture requestResponseFuture = new RequestResponseFuture(correlationId, timeout, requestCallback);\n        RequestFutureHolder.getInstance().getRequestFutureTable().put(correlationId, requestResponseFuture);\n\n        long cost = System.currentTimeMillis() - beginTimestamp;\n        this.sendSelectImpl(msg, selector, arg, CommunicationMode.ASYNC, new SendCallback() {\n            @Override\n            public void onSuccess(SendResult sendResult) {\n                requestResponseFuture.setSendRequestOk(true);\n            }\n\n            @Override\n            public void onException(Throwable e) {\n                requestResponseFuture.setCause(e);\n                requestFail(correlationId);\n            }\n        }, timeout - cost);\n\n    }\n\n    public Message request(final Message msg, final MessageQueue mq, final long timeout)\n        throws MQClientException, RemotingException, MQBrokerException, InterruptedException, RequestTimeoutException {\n        long beginTimestamp = System.currentTimeMillis();\n        prepareSendRequest(msg, timeout);\n        final String correlationId = msg.getProperty(MessageConst.PROPERTY_CORRELATION_ID);\n\n        try {\n            final RequestResponseFuture requestResponseFuture = new RequestResponseFuture(correlationId, timeout, null);\n            RequestFutureHolder.getInstance().getRequestFutureTable().put(correlationId, requestResponseFuture);\n\n            long cost = System.currentTimeMillis() - beginTimestamp;\n            this.sendKernelImpl(msg, mq, CommunicationMode.ASYNC, new SendCallback() {\n                @Override\n                public void onSuccess(SendResult sendResult) {\n                    requestResponseFuture.setSendRequestOk(true);\n                }\n\n                @Override\n                public void onException(Throwable e) {\n                    requestResponseFuture.setSendRequestOk(false);\n                    requestResponseFuture.putResponseMessage(null);\n                    requestResponseFuture.setCause(e);\n                }\n            }, null, timeout - cost);\n\n            return waitResponse(msg, timeout, requestResponseFuture, cost);\n        } finally {\n            RequestFutureHolder.getInstance().getRequestFutureTable().remove(correlationId);\n        }\n    }\n\n    private Message waitResponse(Message msg, long timeout, RequestResponseFuture requestResponseFuture,\n        long cost) throws InterruptedException, RequestTimeoutException, MQClientException {\n        Message responseMessage = requestResponseFuture.waitResponseMessage(timeout - cost);\n        if (responseMessage == null) {\n            if (requestResponseFuture.isSendRequestOk()) {\n                throw new RequestTimeoutException(ClientErrorCode.REQUEST_TIMEOUT_EXCEPTION,\n                    \"send request message to  OK, but wait reply message timeout, \" + timeout + \" ms.\");\n            } else {\n                throw new MQClientException(\"send request message to  fail\", requestResponseFuture.getCause());\n            }\n        }\n        return responseMessage;\n    }\n\n    public void request(final Message msg, final MessageQueue mq, final RequestCallback requestCallback, long timeout)\n        throws RemotingException, InterruptedException, MQClientException, MQBrokerException {\n        long beginTimestamp = System.currentTimeMillis();\n        prepareSendRequest(msg, timeout);\n        final String correlationId = msg.getProperty(MessageConst.PROPERTY_CORRELATION_ID);\n\n        final RequestResponseFuture requestResponseFuture = new RequestResponseFuture(correlationId, timeout, requestCallback);\n        RequestFutureHolder.getInstance().getRequestFutureTable().put(correlationId, requestResponseFuture);\n\n        long cost = System.currentTimeMillis() - beginTimestamp;\n        this.sendKernelImpl(msg, mq, CommunicationMode.ASYNC, new SendCallback() {\n            @Override\n            public void onSuccess(SendResult sendResult) {\n                requestResponseFuture.setSendRequestOk(true);\n            }\n\n            @Override\n            public void onException(Throwable e) {\n                requestResponseFuture.setCause(e);\n                requestFail(correlationId);\n            }\n        }, null, timeout - cost);\n    }\n\n    private void requestFail(final String correlationId) {\n        RequestResponseFuture responseFuture = RequestFutureHolder.getInstance().getRequestFutureTable().remove(correlationId);\n        if (responseFuture != null) {\n            responseFuture.setSendRequestOk(false);\n            responseFuture.putResponseMessage(null);\n            try {\n                responseFuture.executeRequestCallback();\n            } catch (Exception e) {\n                log.warn(\"execute requestCallback in requestFail, and callback throw\", e);\n            }\n        }\n    }\n\n    private void prepareSendRequest(final Message msg, long timeout) {\n        String correlationId = CorrelationIdUtil.createCorrelationId();\n        String requestClientId = this.getMqClientFactory().getClientId();\n        MessageAccessor.putProperty(msg, MessageConst.PROPERTY_CORRELATION_ID, correlationId);\n        MessageAccessor.putProperty(msg, MessageConst.PROPERTY_MESSAGE_REPLY_TO_CLIENT, requestClientId);\n        MessageAccessor.putProperty(msg, MessageConst.PROPERTY_MESSAGE_TTL, String.valueOf(timeout));\n\n        boolean hasRouteData = this.getMqClientFactory().getTopicRouteTable().containsKey(msg.getTopic());\n        if (!hasRouteData) {\n            long beginTimestamp = System.currentTimeMillis();\n            this.tryToFindTopicPublishInfo(msg.getTopic());\n            this.getMqClientFactory().sendHeartbeatToAllBrokerWithLock();\n            long cost = System.currentTimeMillis() - beginTimestamp;\n            if (cost > 500) {\n                log.warn(\"prepare send request for  cost {} ms\", msg.getTopic(), cost);\n            }\n        }\n    }\n\n    public ConcurrentMap getTopicPublishInfoTable() {\n        return topicPublishInfoTable;\n    }\n\n    public int getCompressLevel() {\n        return compressLevel;\n    }\n\n    public void setCompressLevel(int compressLevel) {\n        this.compressLevel = compressLevel;\n    }\n\n    public CompressionType getCompressType() {\n        return compressType;\n    }\n\n    public void setCompressType(CompressionType compressType) {\n        this.compressType = compressType;\n    }\n\n    public ServiceState getServiceState() {\n        return serviceState;\n    }\n\n    public void setServiceState(ServiceState serviceState) {\n        this.serviceState = serviceState;\n    }\n\n    public long[] getNotAvailableDuration() {\n        return this.mqFaultStrategy.getNotAvailableDuration();\n    }\n\n    public void setNotAvailableDuration(final long[] notAvailableDuration) {\n        this.mqFaultStrategy.setNotAvailableDuration(notAvailableDuration);\n    }\n\n    public long[] getLatencyMax() {\n        return this.mqFaultStrategy.getLatencyMax();\n    }\n\n    public void setLatencyMax(final long[] latencyMax) {\n        this.mqFaultStrategy.setLatencyMax(latencyMax);\n    }\n\n    public boolean isSendLatencyFaultEnable() {\n        return this.mqFaultStrategy.isSendLatencyFaultEnable();\n    }\n\n    public void setSendLatencyFaultEnable(final boolean sendLatencyFaultEnable) {\n        this.mqFaultStrategy.setSendLatencyFaultEnable(sendLatencyFaultEnable);\n    }\n\n    public DefaultMQProducer getDefaultMQProducer() {\n        return defaultMQProducer;\n    }\n}\n\n","fileReadMetaData":{"startLine":1,"endLine":1800,"totalLines":1800,"remainingLines":0},"updatedFilePath":"/Users/mandixit5/Documents/running-swe-polybench/apache__rocketmq-7532/client/src/main/java/org/apache/rocketmq/client/impl/producer/DefaultMQProducerImpl.java"},{"status":"success","message":"\nFile successfully read, file name ProducerProcessor.java with file path: enc_file_88jgkl/Documents/running-swe-polybench/apache__rocketmq-7532/proxy/src/main/java/org/apache/rocketmq/proxy/processor/ProducerProcessor.java\n\n**File Read Information:**\n- Lines read: 1 to 235 (235 lines)\n- Total lines in file: 235\n- Remaining lines: 0\n\nContent:\n/*\n * Licensed to the Apache Software Foundation (ASF) under one or more\n * contributor license agreements.  See the NOTICE file distributed with\n * this work for additional information regarding copyright ownership.\n * The ASF licenses this file to You under the Apache License, Version 2.0\n * (the \"License\"); you may not use this file except in compliance with\n * the License.  You may obtain a copy of the License at\n *\n *     http://www.apache.org/licenses/LICENSE-2.0\n *\n * Unless required by applicable law or agreed to in writing, software\n * distributed under the License is distributed on an \"AS IS\" BASIS,\n * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.\n * See the License for the specific language governing permissions and\n * limitations under the License.\n */\npackage org.apache.rocketmq.proxy.processor;\n\nimport java.util.List;\nimport java.util.concurrent.CompletableFuture;\nimport java.util.concurrent.ExecutorService;\n\nimport org.apache.commons.lang3.StringUtils;\nimport org.apache.rocketmq.client.producer.SendResult;\nimport org.apache.rocketmq.client.producer.SendStatus;\nimport org.apache.rocketmq.common.MixAll;\nimport org.apache.rocketmq.common.attribute.TopicMessageType;\nimport org.apache.rocketmq.common.constant.LoggerName;\nimport org.apache.rocketmq.common.consumer.ReceiptHandle;\nimport org.apache.rocketmq.common.message.Message;\nimport org.apache.rocketmq.common.message.MessageAccessor;\nimport org.apache.rocketmq.common.message.MessageClientIDSetter;\nimport org.apache.rocketmq.common.message.MessageConst;\nimport org.apache.rocketmq.common.message.MessageDecoder;\nimport org.apache.rocketmq.common.message.MessageId;\nimport org.apache.rocketmq.common.sysflag.MessageSysFlag;\nimport org.apache.rocketmq.common.topic.TopicValidator;\nimport org.apache.rocketmq.logging.org.slf4j.Logger;\nimport org.apache.rocketmq.logging.org.slf4j.LoggerFactory;\nimport org.apache.rocketmq.proxy.common.ProxyContext;\nimport org.apache.rocketmq.proxy.common.ProxyException;\nimport org.apache.rocketmq.proxy.common.ProxyExceptionCode;\nimport org.apache.rocketmq.proxy.common.utils.FutureUtils;\nimport org.apache.rocketmq.proxy.config.ConfigurationManager;\nimport org.apache.rocketmq.proxy.processor.validator.DefaultTopicMessageTypeValidator;\nimport org.apache.rocketmq.proxy.processor.validator.TopicMessageTypeValidator;\nimport org.apache.rocketmq.proxy.service.ServiceManager;\nimport org.apache.rocketmq.proxy.service.route.AddressableMessageQueue;\nimport org.apache.rocketmq.remoting.protocol.NamespaceUtil;\nimport org.apache.rocketmq.remoting.protocol.RemotingCommand;\nimport org.apache.rocketmq.remoting.protocol.ResponseCode;\nimport org.apache.rocketmq.remoting.protocol.header.ConsumerSendMsgBackRequestHeader;\nimport org.apache.rocketmq.remoting.protocol.header.SendMessageRequestHeader;\n\npublic class ProducerProcessor extends AbstractProcessor {\n    private static final Logger log = LoggerFactory.getLogger(LoggerName.PROXY_LOGGER_NAME);\n    private final ExecutorService executor;\n    private final TopicMessageTypeValidator topicMessageTypeValidator;\n\n    public ProducerProcessor(MessagingProcessor messagingProcessor,\n        ServiceManager serviceManager, ExecutorService executor) {\n        super(messagingProcessor, serviceManager);\n        this.executor = executor;\n        this.topicMessageTypeValidator = new DefaultTopicMessageTypeValidator();\n    }\n\n    public CompletableFuture> sendMessage(ProxyContext ctx, QueueSelector queueSelector,\n        String producerGroup, int sysFlag, List messageList, long timeoutMillis) {\n        CompletableFuture> future = new CompletableFuture();\n        long beginTimestampFirst = System.currentTimeMillis();\n        AddressableMessageQueue messageQueue = null;\n        try {\n            Message message = messageList.get(0);\n            String topic = message.getTopic();\n            if (ConfigurationManager.getProxyConfig().isEnableTopicMessageTypeCheck()) {\n                if (topicMessageTypeValidator != null) {\n                    // Do not check retry or dlq topic\n                    if (!NamespaceUtil.isRetryTopic(topic) && !NamespaceUtil.isDLQTopic(topic)) {\n                        TopicMessageType topicMessageType = serviceManager.getMetadataService().getTopicMessageType(ctx, topic);\n                        TopicMessageType messageType = TopicMessageType.parseFromMessageProperty(message.getProperties());\n                        topicMessageTypeValidator.validate(topicMessageType, messageType);\n                    }\n                }\n            }\n            messageQueue = queueSelector.select(ctx,\n                this.serviceManager.getTopicRouteService().getCurrentMessageQueueView(ctx, topic));\n            if (messageQueue == null) {\n                throw new ProxyException(ProxyExceptionCode.FORBIDDEN, \"no writable queue\");\n            }\n\n            for (Message msg : messageList) {\n                MessageClientIDSetter.setUniqID(msg);\n            }\n            SendMessageRequestHeader requestHeader = buildSendMessageRequestHeader(messageList, producerGroup, sysFlag, messageQueue.getQueueId());\n\n            AddressableMessageQueue finalMessageQueue = messageQueue;\n            future = this.serviceManager.getMessageService().sendMessage(\n                ctx,\n                messageQueue,\n                messageList,\n                requestHeader,\n                timeoutMillis)\n                .thenApplyAsync(sendResultList -> {\n                    for (SendResult sendResult : sendResultList) {\n                        int tranType = MessageSysFlag.getTransactionValue(requestHeader.getSysFlag());\n                        if (SendStatus.SEND_OK.equals(sendResult.getSendStatus()) &&\n                            tranType == MessageSysFlag.TRANSACTION_PREPARED_TYPE &&\n                            StringUtils.isNotBlank(sendResult.getTransactionId())) {\n                            fillTransactionData(ctx, producerGroup, finalMessageQueue, sendResult, messageList);\n                        }\n                    }\n                    return sendResultList;\n                }, this.executor)\n                    .whenComplete((result, exception) -> {\n                        long endTimestamp = System.currentTimeMillis();\n                        if (exception != null) {\n                            this.serviceManager.getTopicRouteService().updateFaultItem(finalMessageQueue.getBrokerName(), endTimestamp - beginTimestampFirst, true, false);\n                        } else {\n                            this.serviceManager.getTopicRouteService().updateFaultItem(finalMessageQueue.getBrokerName(),endTimestamp - beginTimestampFirst, false, true);\n                        }\n                    });\n        } catch (Throwable t) {\n            future.completeExceptionally(t);\n        }\n        return FutureUtils.addExecutor(future, this.executor);\n    }\n\n    protected void fillTransactionData(ProxyContext ctx, String producerGroup, AddressableMessageQueue messageQueue, SendResult sendResult, List messageList) {\n        try {\n            MessageId id;\n            if (sendResult.getOffsetMsgId() != null) {\n                id = MessageDecoder.decodeMessageId(sendResult.getOffsetMsgId());\n            } else {\n                id = MessageDecoder.decodeMessageId(sendResult.getMsgId());\n            }\n            this.serviceManager.getTransactionService().addTransactionDataByBrokerName(\n                ctx,\n                messageQueue.getBrokerName(),\n                producerGroup,\n                sendResult.getQueueOffset(),\n                id.getOffset(),\n                sendResult.getTransactionId(),\n                messageList.get(0)\n            );\n        } catch (Throwable t) {\n            log.warn(\"fillTransactionData failed. messageQueue: {}, sendResult: {}\", messageQueue, sendResult, t);\n        }\n    }\n\n    protected SendMessageRequestHeader buildSendMessageRequestHeader(List messageList,\n        String producerGroup, int sysFlag, int queueId) {\n        SendMessageRequestHeader requestHeader = new SendMessageRequestHeader();\n\n        Message message = messageList.get(0);\n\n        requestHeader.setProducerGroup(producerGroup);\n        requestHeader.setTopic(message.getTopic());\n        requestHeader.setDefaultTopic(TopicValidator.AUTO_CREATE_TOPIC_KEY_TOPIC);\n        requestHeader.setDefaultTopicQueueNums(4);\n        requestHeader.setQueueId(queueId);\n        requestHeader.setSysFlag(sysFlag);\n        /*\n        In RocketMQ 4.0, org.apache.rocketmq.remoting.protocol.header.SendMessageRequestHeader.bornTimestamp\n        represents the timestamp when the message was born. In RocketMQ 5.0, the bornTimestamp of the message\n        is a message attribute, that is, the timestamp when message was constructed, and there is no\n        bornTimestamp in the SendMessageRequest of RocketMQ 5.0.\n        Note: When using grpc sendMessage to send multiple messages, the bornTimestamp in the requestHeader\n        is set to the bornTimestamp of the first message, which may not be accurate. When a bornTimestamp is\n        required, the bornTimestamp of the message property should be used.\n        * */\n        try {\n            requestHeader.setBornTimestamp(Long.parseLong(message.getProperty(MessageConst.PROPERTY_BORN_TIMESTAMP)));\n        } catch (Exception e) {\n            log.warn(\"parse born time error, with value:{}\", message.getProperty(MessageConst.PROPERTY_BORN_TIMESTAMP));\n            requestHeader.setBornTimestamp(System.currentTimeMillis());\n        }\n        requestHeader.setFlag(message.getFlag());\n        requestHeader.setProperties(MessageDecoder.messageProperties2String(message.getProperties()));\n        requestHeader.setReconsumeTimes(0);\n        if (messageList.size() > 1) {\n            requestHeader.setBatch(true);\n        }\n        if (requestHeader.getTopic().startsWith(MixAll.RETRY_GROUP_TOPIC_PREFIX)) {\n            String reconsumeTimes = MessageAccessor.getReconsumeTime(message);\n            if (reconsumeTimes != null) {\n                requestHeader.setReconsumeTimes(Integer.valueOf(reconsumeTimes));\n                MessageAccessor.clearProperty(message, MessageConst.PROPERTY_RECONSUME_TIME);\n            }\n\n            String maxReconsumeTimes = MessageAccessor.getMaxReconsumeTimes(message);\n            if (maxReconsumeTimes != null) {\n                requestHeader.setMaxReconsumeTimes(Integer.valueOf(maxReconsumeTimes));\n                MessageAccessor.clearProperty(message, MessageConst.PROPERTY_MAX_RECONSUME_TIMES);\n            }\n        }\n\n        return requestHeader;\n    }\n\n    public CompletableFuture forwardMessageToDeadLetterQueue(ProxyContext ctx, ReceiptHandle handle,\n        String messageId, String groupName, String topicName, long timeoutMillis) {\n        CompletableFuture future = new CompletableFuture();\n        try {\n            if (handle.getCommitLogOffset()  {\n                if (t == null && remotingCommand.getCode() == ResponseCode.SUCCESS) {\n                    this.messagingProcessor.ackMessage(ctx, handle, messageId,\n                        groupName, topicName, timeoutMillis);\n                }\n            }, this.executor);\n        } catch (Throwable t) {\n            future.completeExceptionally(t);\n        }\n        return FutureUtils.addExecutor(future, this.executor);\n    }\n\n}\n\n","fileReadMetaData":{"startLine":1,"endLine":235,"totalLines":235,"remainingLines":0},"updatedFilePath":"/Users/mandixit5/Documents/running-swe-polybench/apache__rocketmq-7532/proxy/src/main/java/org/apache/rocketmq/proxy/processor/ProducerProcessor.java"}]}
```

12. **Tool call: grep**
Input:
```json
{
  "pattern": "messageProperties2String|setPropertiesString|setProperties\\(|string2messageProperties",
  "searchPath": "/running-swe-polybench/apache__rocketmq-7532/broker/src/main/java/org/apache/rocketmq/broker/processor",
  "outputMode": "grouped",
  "glob": [
    "**/SendMessageProcessor.java"
  ],
  "context": 8,
  "headLimit": 200,
  "toolPurpose": "- I need to locate where the broker converts inbound send properties into stored message properties so stale PopCk can be sanitized at the language-independent trust boundary."
}
```
Output:
```
{"success":true,"mode":"content","numFiles":1,"numLines":6,"pagination":{"offset":0,"limit":200,"returned":6,"total":6,"hasMore":false},"matchesByFile":{"SendMessageProcessor.java":[{"file":"SendMessageProcessor.java","line":256,"content":"Map oriProps = MessageDecoder.string2messageProperties(requestHeader.getProperties());","contextBefore":[{"line":248,"content":"if (queueIdInt  oriProps = MessageDecoder.string2messageProperties(requestHeader.getProperties());","contextBefore":[{"line":290,"content":""}],"contextAfter":[{"line":292,"content":"String traFlag = oriProps.get(MessageConst.PROPERTY_TRANSACTION_PREPARED);"},{"line":293,"content":"boolean sendTransactionPrepareMessage = false;"},{"line":294,"content":"if (Boolean.parseBoolean(traFlag)"},{"line":295,"content":"&& !(msgInner.getReconsumeTimes() > 0 && msgInner.getDelayTimeLevel() > 0)) { //For client under version 4.6.1"},{"line":296,"content":"if (this.brokerController.getBrokerConfig().isRejectTransactionMessage()) {"},{"line":297,"content":"response.setCode(ResponseCode.NO_PERMISSION);"},{"line":298,"content":"response.setRemark("},{"line":299,"content":"\"the broker[\" + this.brokerController.getBrokerConfig().getBrokerIP1()"}],"matches":["string2messageProperties"]},{"file":"SendMessageProcessor.java","line":563,"content":"MessageAccessor.setProperties(messageExtBatch, MessageDecoder.string2messageProperties(requestHeader.getProperties()));","contextBefore":[{"line":555,"content":""},{"line":556,"content":"int sysFlag = requestHeader.getSysFlag();"},{"line":557,"content":"if (TopicFilterType.MULTI_TAG == topicConfig.getTopicFilterType()) {"},{"line":558,"content":"sysFlag |= MessageSysFlag.MULTI_TAGS_FLAG;"},{"line":559,"content":"}"},{"line":560,"content":"messageExtBatch.setSysFlag(sysFlag);"},{"line":561,"content":""},{"line":562,"content":"messageExtBatch.setFlag(requestHeader.getFlag());"}],"contextAfter":[{"line":564,"content":"messageExtBatch.setBody(request.getBody());"},{"line":565,"content":"messageExtBatch.setBornTimestamp(requestHeader.getBornTimestamp());"},{"line":566,"content":"messageExtBatch.setBornHost(ctx.channel().remoteAddress());"},{"line":567,"content":"messageExtBatch.setStoreHost(this.getStoreHost());"},{"line":568,"content":"messageExtBatch.setReconsumeTimes(requestHeader.getReconsumeTimes() == null ? 0 : requestHeader.getReconsumeTimes());"},{"line":569,"content":"String clusterName = this.brokerController.getBrokerConfig().getBrokerClusterName();"},{"line":570,"content":"MessageAccessor.putProperty(messageExtBatch, MessageConst.PROPERTY_CLUSTER, clusterName);"},{"line":571,"content":""}],"matches":["setProperties(","string2messageProperties"]},{"file":"SendMessageProcessor.java","line":583,"content":"messageExtBatch.setPropertiesString(MessageDecoder.messageProperties2String(messageExtBatch.getProperties()));","contextBefore":[{"line":575,"content":"// newly introduced inner-batch message"},{"line":576,"content":"messageExtBatch.setSysFlag(messageExtBatch.getSysFlag() | MessageSysFlag.NEED_UNWRAP_FLAG);"},{"line":577,"content":"messageExtBatch.setSysFlag(messageExtBatch.getSysFlag() | MessageSysFlag.INNER_BATCH_FLAG);"},{"line":578,"content":"messageExtBatch.setInnerBatch(true);"},{"line":579,"content":""},{"line":580,"content":"int innerNum = MessageDecoder.countInnerMsgNum(ByteBuffer.wrap(messageExtBatch.getBody()));"},{"line":581,"content":""},{"line":582,"content":"MessageAccessor.putProperty(messageExtBatch, MessageConst.PROPERTY_INNER_NUM, String.valueOf(innerNum));"}],"contextAfter":[{"line":584,"content":""},{"line":585,"content":"// tell the producer that it's an inner-batch message response."},{"line":586,"content":"responseHeader.setBatchUniqId(MessageClientIDSetter.getUniqID(messageExtBatch));"},{"line":587,"content":""},{"line":588,"content":"isInnerBatch = true;"},{"line":589,"content":"}"},{"line":590,"content":""},{"line":591,"content":"long beginTimeMillis = this.brokerController.getMessageStore().now();"}],"matches":["setPropertiesString","messageProperties2String"]}]}}
```

13. **Tool call: read_file**
Input:
```json
{
  "fileNames": [
    {
      "fileName": "/running-swe-polybench/apache__rocketmq-7532/remoting/src/main/java/org/apache/rocketmq/remoting/protocol/header/ExtraInfoUtil.java",
      "startLine": 1
    }
  ],
  "toolPurpose": "- I want to read the complete PopCk utility implementation so I can add a small reusable validation helper with exact surrounding context."
}
```
Output:
```

File successfully read, file name ExtraInfoUtil.java with file path: enc_file_88jgkl/Documents/running-swe-polybench/apache__rocketmq-7532/remoting/src/main/java/org/apache/rocketmq/remoting/protocol/header/ExtraInfoUtil.java

**File Read Information:**
- Lines read: 1 to 301 (301 lines)
- Total lines in file: 301
- Remaining lines: 0

Content:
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
package org.apache.rocketmq.remoting.protocol.header;

import java.util.ArrayList;
import java.util.HashMap;
import java.util.List;
import java.util.Map;
import org.apache.rocketmq.common.KeyBuilder;
import org.apache.rocketmq.common.MixAll;
import org.apache.rocketmq.common.message.MessageConst;

public class ExtraInfoUtil {
    private static final String NORMAL_TOPIC = "0";
    public static final String RETRY_TOPIC = "1";
    private static final String QUEUE_OFFSET = "qo";

    public static String[] split(String extraInfo) {
        if (extraInfo == null) {
            throw new IllegalArgumentException("split extraInfo is null");
        }
        return extraInfo.split(MessageConst.KEY_SEPARATOR);
    }

    public static Long getCkQueueOffset(String[] extraInfoStrs) {
        if (extraInfoStrs == null || extraInfoStrs.length  0) {
            stringBuilder.append(";");
        }

        stringBuilder.append(retry ? RETRY_TOPIC : NORMAL_TOPIC)
            .append(MessageConst.KEY_SEPARATOR).append(queueId)
            .append(MessageConst.KEY_SEPARATOR).append(startOffset);
    }

    public static void buildQueueIdOrderCountInfo(StringBuilder stringBuilder, boolean retry, int queueId, int orderCount) {
        if (stringBuilder == null) {
            stringBuilder = new StringBuilder(64);
        }

        if (stringBuilder.length() > 0) {
            stringBuilder.append(";");
        }

        stringBuilder.append(retry ? RETRY_TOPIC : NORMAL_TOPIC)
                .append(MessageConst.KEY_SEPARATOR).append(queueId)
                .append(MessageConst.KEY_SEPARATOR).append(orderCount);
    }

    public static void buildQueueOffsetOrderCountInfo(StringBuilder stringBuilder, boolean retry, long queueId, long queueOffset, int orderCount) {
        if (stringBuilder == null) {
            stringBuilder = new StringBuilder(64);
        }

        if (stringBuilder.length() > 0) {
            stringBuilder.append(";");
        }

        stringBuilder.append(retry ? RETRY_TOPIC : NORMAL_TOPIC)
            .append(MessageConst.KEY_SEPARATOR).append(getQueueOffsetKeyValueKey(queueId, queueOffset))
            .append(MessageConst.KEY_SEPARATOR).append(orderCount);
    }

    public static void buildMsgOffsetInfo(StringBuilder stringBuilder, boolean retry, int queueId, List msgOffsets) {
        if (stringBuilder == null) {
            stringBuilder = new StringBuilder(64);
        }

        if (stringBuilder.length() > 0) {
            stringBuilder.append(";");
        }

        stringBuilder.append(retry ? RETRY_TOPIC : NORMAL_TOPIC)
            .append(MessageConst.KEY_SEPARATOR).append(queueId)
            .append(MessageConst.KEY_SEPARATOR);

        for (int i = 0; i > parseMsgOffsetInfo(String msgOffsetInfo) {
        if (msgOffsetInfo == null || msgOffsetInfo.length() == 0) {
            return null;
        }

        Map> msgOffsetMap = new HashMap(4);
        String[] array;
        if (msgOffsetInfo.indexOf(";") (8));
            String[] msgOffsets = split[2].split(",");
            for (String msgOffset : msgOffsets) {
                msgOffsetMap.get(key).add(Long.valueOf(msgOffset));
            }
        }

        return msgOffsetMap;
    }

    public static Map parseStartOffsetInfo(String startOffsetInfo) {
        if (startOffsetInfo == null || startOffsetInfo.length() == 0) {
            return null;
        }
        Map startOffsetMap = new HashMap(4);
        String[] array;
        if (startOffsetInfo.indexOf(";")  parseOrderCountInfo(String orderCountInfo) {
        if (orderCountInfo == null || orderCountInfo.length() == 0) {
            return null;
        }
        Map startOffsetMap = new HashMap(4);
        String[] array;
        if (orderCountInfo.indexOf(";") /*msg queueOffset*/> sortMap\n            = buildQueueOffsetSortedMap(topic, msgFoundList);\n        Map map = new HashMap(5);\n        for (MessageExt messageExt : msgFoundList) {\n            if (requestHeader instanceof PopMessageRequestHeader) {\n                if (startOffsetInfo == null) {\n                    // we should set the check point info to extraInfo field , if the command is popMsg\n                    // find pop ck offset\n",
      "newContent": "        Map/*msg queueOffset*/> sortMap\n            = buildQueueOffsetSortedMap(topic, msgFoundList, responseHeader.getPopTime());\n        Map map = new HashMap(5);\n        for (MessageExt messageExt : msgFoundList) {\n            if (requestHeader instanceof PopMessageRequestHeader) {\n                if (startOffsetInfo == null) {\n                    // we should set the check point info to extraInfo field , if the command is popMsg\n                    // find pop ck offset\n"
    },
    {
      "filePath": "/running-swe-polybench/apache__rocketmq-7532/client/src/main/java/org/apache/rocketmq/client/impl/MQClientAPIImpl.java",
      "originalContent": "                    messageExt.getProperties().put(MessageConst.PROPERTY_POP_CK, map.get(key) + MessageConst.KEY_SEPARATOR + messageExt.getQueueOffset());\n                } else {\n                    if (messageExt.getProperty(MessageConst.PROPERTY_POP_CK) == null) {\n                        final String queueIdKey;\n                        final String queueOffsetKey;\n                        final int index;\n                        final Long msgQueueOffset;\n                        if (MixAll.isLmq(topic) && messageExt.getReconsumeTimes() == 0 && StringUtils.isNotEmpty(\n",
      "newContent": "                    messageExt.getProperties().put(MessageConst.PROPERTY_POP_CK, map.get(key) + MessageConst.KEY_SEPARATOR + messageExt.getQueueOffset());\n                } else {\n                    if (!ExtraInfoUtil.isValidPopCk(messageExt.getProperty(MessageConst.PROPERTY_POP_CK), responseHeader.getPopTime())) {\n                        final String queueIdKey;\n                        final String queueOffsetKey;\n                        final int index;\n                        final Long msgQueueOffset;\n                        if (MixAll.isLmq(topic) && messageExt.getReconsumeTimes() == 0 && StringUtils.isNotEmpty(\n"
    },
    {
      "filePath": "/running-swe-polybench/apache__rocketmq-7532/client/src/main/java/org/apache/rocketmq/client/impl/MQClientAPIImpl.java",
      "originalContent": "    private static Map> buildQueueOffsetSortedMap(String topic, List msgFoundList) {\n        Map/*msg queueOffset*/> sortMap = new HashMap(16);\n        for (MessageExt messageExt : msgFoundList) {\n            final String key;\n            if (MixAll.isLmq(topic) && messageExt.getReconsumeTimes() == 0\n                && StringUtils.isNotEmpty(messageExt.getProperty(MessageConst.PROPERTY_INNER_MULTI_DISPATCH))) {\n                // process LMQ, LMQ topic has only 1 queue, which queue id is 0\n                key = ExtraInfoUtil.getStartOffsetInfoMapKey(\n                    messageExt.getProperty(MessageConst.PROPERTY_INNER_MULTI_DISPATCH), 0);\n                if (!sortMap.containsKey(key)) {\n                    sortMap.put(key, new ArrayList(4));\n                }\n                sortMap.get(key).add(\n                    Long.parseLong(messageExt.getProperty(MessageConst.PROPERTY_INNER_MULTI_QUEUE_OFFSET)));\n                continue;\n            }\n            // Value of POP_CK is used to determine whether it is a pop retry,\n            // cause topic could be rewritten by broker.\n            key = ExtraInfoUtil.getStartOffsetInfoMapKey(messageExt.getTopic(),\n                messageExt.getProperty(MessageConst.PROPERTY_POP_CK), messageExt.getQueueId());\n            if (!sortMap.containsKey(key)) {\n                sortMap.put(key, new ArrayList(4));\n            }\n            sortMap.get(key).add(messageExt.getQueueOffset());\n        }\n        return sortMap;\n    }\n",
      "newContent": "    private static Map> buildQueueOffsetSortedMap(String topic, List msgFoundList,\n        long popTime) {\n        Map/*msg queueOffset*/> sortMap = new HashMap(16);\n        for (MessageExt messageExt : msgFoundList) {\n            final String key;\n            if (MixAll.isLmq(topic) && messageExt.getReconsumeTimes() == 0\n                && StringUtils.isNotEmpty(messageExt.getProperty(MessageConst.PROPERTY_INNER_MULTI_DISPATCH))) {\n                // process LMQ, LMQ topic has only 1 queue, which queue id is 0\n                key = ExtraInfoUtil.getStartOffsetInfoMapKey(\n                    messageExt.getProperty(MessageConst.PROPERTY_INNER_MULTI_DISPATCH), 0);\n                if (!sortMap.containsKey(key)) {\n                    sortMap.put(key, new ArrayList(4));\n                }\n                sortMap.get(key).add(\n                    Long.parseLong(messageExt.getProperty(MessageConst.PROPERTY_INNER_MULTI_QUEUE_OFFSET)));\n                continue;\n            }\n            // Value of POP_CK is used to determine whether it is a pop retry,\n            // cause topic could be rewritten by broker. Ignore a stale POP_CK carried by a forwarded message.\n            String popCk = messageExt.getProperty(MessageConst.PROPERTY_POP_CK);\n            key = ExtraInfoUtil.getStartOffsetInfoMapKey(messageExt.getTopic(),\n                ExtraInfoUtil.isValidPopCk(popCk, popTime) ? popCk : null, messageExt.getQueueId());\n            if (!sortMap.containsKey(key)) {\n                sortMap.put(key, new ArrayList(4));\n            }\n            sortMap.get(key).add(messageExt.getQueueOffset());\n        }\n        return sortMap;\n    }\n"
    },
    {
      "filePath": "/running-swe-polybench/apache__rocketmq-7532/proxy/src/main/java/org/apache/rocketmq/proxy/service/message/LocalMessageService.java",
      "originalContent": "                Map> sortMap = new HashMap(16);\n                for (MessageExt messageExt : messageExtList) {\n                    // Value of POP_CK is used to determine whether it is a pop retry,\n                    // cause topic could be rewritten by broker.\n                    String key = ExtraInfoUtil.getStartOffsetInfoMapKey(messageExt.getTopic(),\n                        messageExt.getProperty(MessageConst.PROPERTY_POP_CK), messageExt.getQueueId());\n                    if (!sortMap.containsKey(key)) {\n                        sortMap.put(key, new ArrayList(4));\n                    }\n                    sortMap.get(key).add(messageExt.getQueueOffset());\n                }\n                Map map = new HashMap(5);\n",
      "newContent": "                Map> sortMap = new HashMap(16);\n                for (MessageExt messageExt : messageExtList) {\n                    // Value of POP_CK is used to determine whether it is a pop retry,\n                    // cause topic could be rewritten by broker. Ignore a stale POP_CK carried by a forwarded message.\n                    String popCk = messageExt.getProperty(MessageConst.PROPERTY_POP_CK);\n                    String key = ExtraInfoUtil.getStartOffsetInfoMapKey(messageExt.getTopic(),\n                        ExtraInfoUtil.isValidPopCk(popCk, responseHeader.getPopTime()) ? popCk : null, messageExt.getQueueId());\n                    if (!sortMap.containsKey(key)) {\n                        sortMap.put(key, new ArrayList(4));\n                    }\n                    sortMap.get(key).add(messageExt.getQueueOffset());\n                }\n                Map map = new HashMap(5);\n"
    },
    {
      "filePath": "/running-swe-polybench/apache__rocketmq-7532/proxy/src/main/java/org/apache/rocketmq/proxy/service/message/LocalMessageService.java",
      "originalContent": "                        }\n                        messageExt.getProperties().put(MessageConst.PROPERTY_POP_CK, map.get(key) + MessageConst.KEY_SEPARATOR + messageExt.getQueueOffset());\n                    } else {\n                        if (messageExt.getProperty(MessageConst.PROPERTY_POP_CK) == null) {\n                            String key = ExtraInfoUtil.getStartOffsetInfoMapKey(messageExt.getTopic(), messageExt.getQueueId());\n                            int index = sortMap.get(key).indexOf(messageExt.getQueueOffset());\n                            Long msgQueueOffset = msgOffsetInfo.get(key).get(index);\n                            if (msgQueueOffset != messageExt.getQueueOffset()) {\n                                log.warn(\"Queue offset [{}] of msg is strange, not equal to the stored in msg, {}\", msgQueueOffset, messageExt);\n                            }\n",
      "newContent": "                        }\n                        messageExt.getProperties().put(MessageConst.PROPERTY_POP_CK, map.get(key) + MessageConst.KEY_SEPARATOR + messageExt.getQueueOffset());\n                    } else {\n                        if (!ExtraInfoUtil.isValidPopCk(messageExt.getProperty(MessageConst.PROPERTY_POP_CK), responseHeader.getPopTime())) {\n                            String key = ExtraInfoUtil.getStartOffsetInfoMapKey(messageExt.getTopic(), messageExt.getQueueId());\n                            int index = sortMap.get(key).indexOf(messageExt.getQueueOffset());\n                            Long msgQueueOffset = msgOffsetInfo.get(key).get(index);\n                            if (msgQueueOffset != messageExt.getQueueOffset()) {\n                                log.warn(\"Queue offset [{}] of msg is strange, not equal to the stored in msg, {}\", msgQueueOffset, messageExt);\n                            }\n"
    },
    {
      "filePath": "/running-swe-polybench/apache__rocketmq-7532/broker/src/main/java/org/apache/rocketmq/broker/processor/PopMessageProcessor.java",
      "originalContent": "                        for (MessageExt messageExt : messageExtList) {\n                            try {\n                                String ckInfo = ExtraInfoUtil.buildExtraInfo(finalOffset, popTime, requestHeader.getInvisibleTime(),\n                                    reviveQid, messageExt.getTopic(), brokerName, messageExt.getQueueId(), messageExt.getQueueOffset());\n                                messageExt.getProperties().putIfAbsent(MessageConst.PROPERTY_POP_CK, ckInfo);\n\n                                // Set retry message topic to origin topic and clear message store size to recode\n                                messageExt.setTopic(requestHeader.getTopic());\n                                messageExt.setStoreSize(0);\n",
      "newContent": "                        for (MessageExt messageExt : messageExtList) {\n                            try {\n                                String ckInfo = ExtraInfoUtil.buildExtraInfo(finalOffset, popTime, requestHeader.getInvisibleTime(),\n                                    reviveQid, messageExt.getTopic(), brokerName, messageExt.getQueueId(), messageExt.getQueueOffset());\n                                messageExt.getProperties().put(MessageConst.PROPERTY_POP_CK, ckInfo);\n\n                                // Set retry message topic to origin topic and clear message store size to recode\n                                messageExt.setTopic(requestHeader.getTopic());\n                                messageExt.setStoreSize(0);\n"
    }
  ],
  "toolPurpose": "- I want to update PopCk handling so only checkpoint metadata generated for the current pop is trusted, stale forwarded metadata is replaced in client and proxy paths, and retry recoding always emits the current checkpoint.",
  "references": {
    "hasJiraContext": false,
    "hasFigmaContext": false
  }
}
```
Output:
```
{"results":[{"status":"success","message":"Successfully replaced content in file /running-swe-polybench/apache__rocketmq-7532/remoting/src/main/java/org/apache/rocketmq/remoting/protocol/header/ExtraInfoUtil.java","updatedFilePath":"/Users/mandixit5/Documents/running-swe-polybench/apache__rocketmq-7532/remoting/src/main/java/org/apache/rocketmq/remoting/protocol/header/ExtraInfoUtil.java","filePath":"/Users/mandixit5/Documents/running-swe-polybench/apache__rocketmq-7532/remoting/src/main/java/org/apache/rocketmq/remoting/protocol/header/ExtraInfoUtil.java"},{"status":"success","message":"Successfully replaced content in file /running-swe-polybench/apache__rocketmq-7532/client/src/main/java/org/apache/rocketmq/client/impl/MQClientAPIImpl.java","updatedFilePath":"/Users/mandixit5/Documents/running-swe-polybench/apache__rocketmq-7532/client/src/main/java/org/apache/rocketmq/client/impl/MQClientAPIImpl.java","filePath":"/Users/mandixit5/Documents/running-swe-polybench/apache__rocketmq-7532/client/src/main/java/org/apache/rocketmq/client/impl/MQClientAPIImpl.java"},{"status":"success","message":"Successfully replaced content in file /running-swe-polybench/apache__rocketmq-7532/client/src/main/java/org/apache/rocketmq/client/impl/MQClientAPIImpl.java","updatedFilePath":"/Users/mandixit5/Documents/running-swe-polybench/apache__rocketmq-7532/client/src/main/java/org/apache/rocketmq/client/impl/MQClientAPIImpl.java","filePath":"/Users/mandixit5/Documents/running-swe-polybench/apache__rocketmq-7532/client/src/main/java/org/apache/rocketmq/client/impl/MQClientAPIImpl.java"},{"status":"success","message":"Successfully replaced content in file /running-swe-polybench/apache__rocketmq-7532/client/src/main/java/org/apache/rocketmq/client/impl/MQClientAPIImpl.java","updatedFilePath":"/Users/mandixit5/Documents/running-swe-polybench/apache__rocketmq-7532/client/src/main/java/org/apache/rocketmq/client/impl/MQClientAPIImpl.java","filePath":"/Users/mandixit5/Documents/running-swe-polybench/apache__rocketmq-7532/client/src/main/java/org/apache/rocketmq/client/impl/MQClientAPIImpl.java"},{"status":"success","message":"Successfully replaced content in file /running-swe-polybench/apache__rocketmq-7532/proxy/src/main/java/org/apache/rocketmq/proxy/service/message/LocalMessageService.java","updatedFilePath":"/Users/mandixit5/Documents/running-swe-polybench/apache__rocketmq-7532/proxy/src/main/java/org/apache/rocketmq/proxy/service/message/LocalMessageService.java","filePath":"/Users/mandixit5/Documents/running-swe-polybench/apache__rocketmq-7532/proxy/src/main/java/org/apache/rocketmq/proxy/service/message/LocalMessageService.java"},{"status":"success","message":"Successfully replaced content in file /running-swe-polybench/apache__rocketmq-7532/proxy/src/main/java/org/apache/rocketmq/proxy/service/message/LocalMessageService.java","updatedFilePath":"/Users/mandixit5/Documents/running-swe-polybench/apache__rocketmq-7532/proxy/src/main/java/org/apache/rocketmq/proxy/service/message/LocalMessageService.java","filePath":"/Users/mandixit5/Documents/running-swe-polybench/apache__rocketmq-7532/proxy/src/main/java/org/apache/rocketmq/proxy/service/message/LocalMessageService.java"},{"status":"success","message":"Successfully replaced content in file /running-swe-polybench/apache__rocketmq-7532/broker/src/main/java/org/apache/rocketmq/broker/processor/PopMessageProcessor.java","updatedFilePath":"/Users/mandixit5/Documents/running-swe-polybench/apache__rocketmq-7532/broker/src/main/java/org/apache/rocketmq/broker/processor/PopMessageProcessor.java","filePath":"/Users/mandixit5/Documents/running-swe-polybench/apache__rocketmq-7532/broker/src/main/java/org/apache/rocketmq/broker/processor/PopMessageProcessor.java"}]}
```

15. **Tool call: run_terminal_command**
Input:
```json
{
  "commands": [
    {
      "command": "/Users/mandixit5/.slingshot/bin/rtk git status --short && /Users/mandixit5/.slingshot/bin/rtk git --no-pager diff --check && /Users/mandixit5/.slingshot/bin/rtk git --no-pager diff --stat",
      "cwd": "/running-swe-polybench/apache__rocketmq-7532",
      "profileName": "zsh",
      "timeoutMs": 30000,
      "isInteractive": false,
      "readTerminalFullOutput": true
    }
  ],
  "toolPurpose": "- I want to inspect the isolated checkout's current working-tree status and validate the production changes for whitespace errors before compiling."
}
```
Output:
```
I ran all provided commands and below are the outcomes for each command with their status. Please analyze each output carefully and run the commands again for which you see errors to get their output by correcting the command and other parameters.

=== EXECUTION SUMMARY ===
Total Commands: 1
Number of Successful Commands: 1
Number of Failed Commands: 0
Number of Timed Out Commands: 0
Number of Aborted Commands: 0
========================

╔══════════════════════════════════════════════════════════════════════╗
║ COMMAND 1 of 1                                                        ║
╚══════════════════════════════════════════════════════════════════════╝
Command: /usr/bin/sandbox-exec -p '(version 1) (allow default) (deny network*)' /bin/zsh -lc '/Users/mandixit5/.slingshot/bin/rtk git status --short && /Users/mandixit5/.slingshot/bin/rtk git --no-pager diff --check && /Users/mandixit5/.slingshot/bin/rtk git --no-pager diff --stat'
Status: SUCCESS
─────────────────────────────────────────────────────────────────────────
Output:
Command success.

--- Full Output ---
M broker/src/main/java/org/apache/rocketmq/broker/processor/PopMessageProcessor.java
 M client/src/main/java/org/apache/rocketmq/client/impl/MQClientAPIImpl.java
 M proxy/src/main/java/org/apache/rocketmq/proxy/service/message/LocalMessageService.java
 M remoting/src/main/java/org/apache/rocketmq/remoting/protocol/header/ExtraInfoUtil.java
.../rocketmq/broker/processor/PopMessageProcessor.java       |  2 +-
 .../org/apache/rocketmq/client/impl/MQClientAPIImpl.java     | 12 +++++++-----
 .../rocketmq/proxy/service/message/LocalMessageService.java  |  7 ++++---
 .../rocketmq/remoting/protocol/header/ExtraInfoUtil.java     | 11 +++++++++++
 4 files changed, 23 insertions(+), 9 deletions(-)
__CMD_FINISHED__ 0
--- End of Full Output ---
═════════════════════════════════════════════════════════════════════════

```

16. **Tool call: run_terminal_command**
Input:
```json
{
  "commands": [
    {
      "command": "/Users/mandixit5/.slingshot/bin/rtk mvn -pl remoting,client,broker,proxy -am -DskipTests compile",
      "cwd": "/running-swe-polybench/apache__rocketmq-7532",
      "profileName": "zsh",
      "timeoutMs": 120000,
      "isInteractive": false,
      "readTerminalFullOutput": false
    }
  ],
  "toolPurpose": "- I want to compile all affected RocketMQ modules and their dependencies in the isolated checkout to verify the PopCk fix is syntactically and type correct."
}
```
Output:
```
I ran all provided commands and below are the outcomes for each command with their status. Please analyze each output carefully and run the commands again for which you see errors to get their output by correcting the command and other parameters.

=== EXECUTION SUMMARY ===
Total Commands: 1
Number of Successful Commands: 0
Number of Failed Commands: 0
Number of Timed Out Commands: 1
Number of Aborted Commands: 0
========================

╔══════════════════════════════════════════════════════════════════════╗
║ COMMAND 1 of 1                                                        ║
╚══════════════════════════════════════════════════════════════════════╝
Command: /usr/bin/sandbox-exec -p '(version 1) (allow default) (deny network*)' /bin/zsh -lc '/Users/mandixit5/.slingshot/bin/rtk mvn -pl remoting,client,broker,proxy -am -DskipTests compile'
Status: TIMEOUT
─────────────────────────────────────────────────────────────────────────
Output:
Command timed out after 120 seconds. Process tree was terminated.

(Command produced no output — shell may have failed before execution)
═════════════════════════════════════════════════════════════════════════

```

17. **Tool call: run_terminal_command**
Input:
```json
{
  "commands": [
    {
      "command": "/Users/mandixit5/.slingshot/bin/rtk mvn -pl remoting,client,broker,proxy -am -DskipTests compile",
      "cwd": "/running-swe-polybench/apache__rocketmq-7532",
      "profileName": "zsh",
      "timeoutMs": 300000,
      "isInteractive": false,
      "readTerminalFullOutput": false
    }
  ],
  "toolPurpose": "- I want to rerun the affected-module compilation with enough time for RocketMQ's multi-module build to complete after the initial timeout."
}
```
Output:
```
I ran all provided commands and below are the outcomes for each command with their status. Please analyze each output carefully and run the commands again for which you see errors to get their output by correcting the command and other parameters.

=== EXECUTION SUMMARY ===
Total Commands: 1
Number of Successful Commands: 0
Number of Failed Commands: 0
Number of Timed Out Commands: 1
Number of Aborted Commands: 0
========================

╔══════════════════════════════════════════════════════════════════════╗
║ COMMAND 1 of 1                                                        ║
╚══════════════════════════════════════════════════════════════════════╝
Command: /usr/bin/sandbox-exec -p '(version 1) (allow default) (deny network*)' /bin/zsh -lc '/Users/mandixit5/.slingshot/bin/rtk mvn -pl remoting,client,broker,proxy -am -DskipTests compile'
Status: TIMEOUT
─────────────────────────────────────────────────────────────────────────
Output:
Command timed out after 300 seconds. Process tree was terminated.

(Command produced no output — shell may have failed before execution)
═════════════════════════════════════════════════════════════════════════

```

18. **Tool call: run_terminal_command**
Input:
```json
{
  "commands": [
    {
      "command": "mvn -o -pl remoting,client,broker,proxy -am -DskipTests compile",
      "cwd": "/running-swe-polybench/apache__rocketmq-7532",
      "profileName": "zsh",
      "timeoutMs": 180000,
      "isInteractive": false,
      "readTerminalFullOutput": false
    }
  ],
  "toolPurpose": "- I want to retry compilation without the RTK wrapper and in offline mode because the wrapped builds timed out without output in the network-isolated benchmark."
}
```
Output:
```
I ran all provided commands and below are the outcomes for each command with their status. Please analyze each output carefully and run the commands again for which you see errors to get their output by correcting the command and other parameters.

=== EXECUTION SUMMARY ===
Total Commands: 1
Number of Successful Commands: 0
Number of Failed Commands: 0
Number of Timed Out Commands: 1
Number of Aborted Commands: 0
========================

╔══════════════════════════════════════════════════════════════════════╗
║ COMMAND 1 of 1                                                        ║
╚══════════════════════════════════════════════════════════════════════╝
Command: /usr/bin/sandbox-exec -p '(version 1) (allow default) (deny network*)' /bin/zsh -lc 'mvn -o -pl remoting,client,broker,proxy -am -DskipTests compile'
Status: TIMEOUT
─────────────────────────────────────────────────────────────────────────
Output:
Command timed out after 180 seconds. Process tree was terminated.

--- Output (last 78 lines, 4439 chars) ---
[INFO] Scanning for projects...
[INFO] ------------------------------------------------------------------------
[INFO] Reactor Build Order:
[INFO] 
[INFO] Apache RocketMQ 5.1.5-SNAPSHOT                                     [pom]
[INFO] rocketmq-common 5.1.5-SNAPSHOT                                     [jar]
[INFO] rocketmq-remoting 5.1.5-SNAPSHOT                                   [jar]
[INFO] rocketmq-client 5.1.5-SNAPSHOT                                     [jar]
[INFO] rocketmq-store 5.1.5-SNAPSHOT                                      [jar]
[INFO] rocketmq-tiered-store 5.1.5-SNAPSHOT                               [jar]
[INFO] rocketmq-srvutil 5.1.5-SNAPSHOT                                    [jar]
[INFO] rocketmq-filter 5.1.5-SNAPSHOT                                     [jar]
[INFO] rocketmq-acl 5.1.5-SNAPSHOT                                        [jar]
[INFO] rocketmq-broker 5.1.5-SNAPSHOT                                     [jar]
[INFO] rocketmq-proxy 5.1.5-SNAPSHOT                                      [jar]
[INFO] 
[INFO] ------------------------------------
[INFO] Building Apache RocketMQ 5.1.5-SNAPSHOT 5.1.5-SNAPSHOT            [1/11]
[INFO]   from pom.xml
[INFO] --------------------------------[ pom ]---------------------------------
[WARNING] 1 problem was encountered while building the effective model for org.javassist:javassist:jar:3.20.0-GA during dependency collection step for project (use -X to see details)
[INFO] 
[INFO] --- enforcer:1.4.1:enforce (enforce-ban-circular-dependencies) @ rocketmq-all ---
[INFO] 
[INFO] --- checkstyle:3.2.0:check (validate) @ rocketmq-all ---
[INFO] Starting audit...
Audit done.
[INFO] You have 0 Checkstyle violations.
[INFO] 
[INFO] --- jacoco:0.8.5:prepare-agent (default-prepare-agent) @ rocketmq-all ---
[INFO] argLine set to -javaagent:/Users/mandixit5/.m2/repository/org/jacoco/org.jacoco.agent/0.8.5/org.jacoco.agent-0.8.5-runtime.jar=destfile=/Users/mandixit5/Documents/running-swe-polybench/apache__rocketmq-7532/target/jacoco.exec
[INFO] 
[INFO] --- remote-resources:1.5:process (process-resource-bundles) @ rocketmq-all ---
[INFO] 
[INFO] >>> spotbugs:4.2.2:check (check) > :spotbugs @ rocketmq-all >>>
[INFO] 
[INFO] --- spotbugs:4.2.2:spotbugs (spotbugs) @ rocketmq-all ---
[INFO] 
[INFO] -----------------
[INFO] Building rocketmq-common 5.1.5-SNAPSHOT 5.1.5-SNAPSHOT            [2/11]
[INFO]   from common/pom.xml
[INFO] --------------------------------[ jar ]---------------------------------
[INFO] 
[INFO] --- enforcer:1.4.1:enforce (enforce-ban-circular-dependencies) @ rocketmq-common ---
[INFO] 
[INFO] --- checkstyle:3.2.0:check (validate) @ rocketmq-common ---
[INFO] Starting audit...
Audit done.
[INFO] You have 0 Checkstyle violations.
[INFO] 
[INFO] --- jacoco:0.8.5:prepare-agent (default-prepare-agent) @ rocketmq-common ---
[INFO] argLine set to -javaagent:/Users/mandixit5/.m2/repository/org/jacoco/org.jacoco.agent/0.8.5/org.jacoco.agent-0.8.5-runtime.jar=destfile=/Users/mandixit5/Documents/running-swe-polybench/apache__rocketmq-7532/common/target/jacoco.exec
[INFO] 
[INFO] --- remote-resources:1.5:process (process-resource-bundles) @ rocketmq-common ---
[INFO] 
[INFO] --- resources:3.0.2:resources (default-resources) @ rocketmq-common ---
[INFO] Using 'UTF-8' encoding to copy filtered resources.
[INFO] Copying 1 resource
[INFO] Copying 3 resources
[INFO] 
[INFO] --- compiler:3.5.1:compile (default-compile) @ rocketmq-common ---
[INFO] Nothing to compile - all classes are up to date
[INFO] 
[INFO] >>> spotbugs:4.2.2:check (check) > :spotbugs @ rocketmq-common >>>
[INFO] 
[INFO] --- spotbugs:4.2.2:spotbugs (spotbugs) @ rocketmq-common ---
[INFO] Fork Value is false
     [java] JVM args ignored when same JVM is used.
     [java] Exception in thread "ExecuteJava" java.lang.UnsupportedOperationException: Setting a Security Manager is not supported
     [java] 	at java.base/java.lang.System.setSecurityManager(System.java:304)
     [java] 	at org.apache.tools.ant.types.Permissions.restoreSecurityManager(Permissions.java:173)
     [java] 	at org.apache.tools.ant.taskdefs.ExecuteJava.run(ExecuteJava.java:228)
     [java] 	at java.base/java.lang.Thread.run(Thread.java:1516)
--- End of Output ---
═════════════════════════════════════════════════════════════════════════

```

19. **Tool call: run_terminal_command**
Input:
```json
{
  "commands": [
    {
      "command": "/Users/mandixit5/.slingshot/bin/rtk mvn -o -pl remoting,client,broker,proxy -am -DskipTests -Dspotbugs.skip=true -Dcheckstyle.skip=true compile",
      "cwd": "/running-swe-polybench/apache__rocketmq-7532",
      "profileName": "zsh",
      "timeoutMs": 300000,
      "isInteractive": false,
      "readTerminalFullOutput": false
    }
  ],
  "toolPurpose": "- I want to compile the affected modules offline while skipping the environment-incompatible SpotBugs phase and redundant style checks, which blocked the prior verification run."
}
```
Output:
```
I ran all provided commands and below are the outcomes for each command with their status. Please analyze each output carefully and run the commands again for which you see errors to get their output by correcting the command and other parameters.

=== EXECUTION SUMMARY ===
Total Commands: 1
Number of Successful Commands: 1
Number of Failed Commands: 0
Number of Timed Out Commands: 0
Number of Aborted Commands: 0
========================

╔══════════════════════════════════════════════════════════════════════╗
║ COMMAND 1 of 1                                                        ║
╚══════════════════════════════════════════════════════════════════════╝
Command: /usr/bin/sandbox-exec -p '(version 1) (allow default) (deny network*)' /bin/zsh -lc '/Users/mandixit5/.slingshot/bin/rtk mvn -o -pl remoting,client,broker,proxy -am -DskipTests -Dspotbugs.skip=true -Dcheckstyle.skip=true compile'
Status: SUCCESS
─────────────────────────────────────────────────────────────────────────
Output:
Command success.

--- Partial Output (last 72 lines, 5000 chars) ---
...precated
[WARNING] /Users/mandixit5/Documents/running-swe-polybench/apache__rocketmq-7532/store/src/main/java/org/apache/rocketmq/store/StoreUtil.java:[41,79] getTotalPhysicalMemorySize() in com.sun.management.OperatingSystemMXBean has been deprecated
[WARNING] /Users/mandixit5/Documents/running-swe-polybench/apache__rocketmq-7532/store/src/main/java/org/apache/rocketmq/store/dledger/DLedgerCommitLog.java:[102,22] setPreferredLeaderId(java.lang.String) in io.openmessaging.storage.dledger.DLedgerConfig has been deprecated
[WARNING] /Users/mandixit5/Documents/running-swe-polybench/apache__rocketmq-7532/store/src/main/java/org/apache/rocketmq/store/dledger/DLedgerCommitLog.java:[108,64] getdLedgerStore() in io.openmessaging.storage.dledger.DLedgerServer has been deprecated
[INFO] ---------------------------
[INFO] Building rocketmq-tiered-store 5.1.5-SNAPSHOT 5.1.5-SNAPSHOT      [6/11]
[INFO] --------------------------------
[INFO] Building rocketmq-srvutil 5.1.5-SNAPSHOT 5.1.5-SNAPSHOT           [7/11]
[INFO] ---------------------------------
[INFO] Building rocketmq-filter 5.1.5-SNAPSHOT 5.1.5-SNAPSHOT            [8/11]
[WARNING] /Users/mandixit5/Documents/running-swe-polybench/apache__rocketmq-7532/filter/src/main/java/org/apache/rocketmq/filter/expression/NowExpression.java:[30,16] Long(long) in java.lang.Long has been deprecated
[WARNING] /Users/mandixit5/Documents/running-swe-polybench/apache__rocketmq-7532/filter/src/main/java/org/apache/rocketmq/filter/expression/ConstantExpression.java:[47,24] Long(java.lang.String) in java.lang.Long has been deprecated
[WARNING] /Users/mandixit5/Documents/running-swe-polybench/apache__rocketmq-7532/filter/src/main/java/org/apache/rocketmq/filter/expression/ConstantExpression.java:[57,24] Double(java.lang.String) in java.lang.Double has been deprecated
[WARNING] /Users/mandixit5/Documents/running-swe-polybench/apache__rocketmq-7532/filter/src/main/java/org/apache/rocketmq/filter/expression/ComparisonExpression.java:[551,30] Float(float) in java.lang.Float has been deprecated
[WARNING] /Users/mandixit5/Documents/running-swe-polybench/apache__rocketmq-7532/filter/src/main/java/org/apache/rocketmq/filter/expression/ComparisonExpression.java:[553,30] Double(double) in java.lang.Double has been deprecated
[WARNING] /Users/mandixit5/Documents/running-swe-polybench/apache__rocketmq-7532/filter/src/main/java/org/apache/rocketmq/filter/expression/ComparisonExpression.java:[615,30] Float(double) in java.lang.Float has been deprecated
[WARNING] /Users/mandixit5/Documents/running-swe-polybench/apache__rocketmq-7532/filter/src/main/java/org/apache/rocketmq/filter/expression/UnaryExpression.java:[201,20] Integer(int) in java.lang.Integer has been deprecated
[INFO] ------------------------------------
[INFO] Building rocketmq-acl 5.1.5-SNAPSHOT 5.1.5-SNAPSHOT               [9/11]
[WARNING] /Users/mandixit5/Documents/running-swe-polybench/apache__rocketmq-7532/acl/src/main/java/org/apache/rocketmq/acl/plain/PlainAccessValidator.java:[64,19] getAclConfigVersion() in org.apache.rocketmq.acl.AccessValidator has been deprecated
[WARNING] /Users/mandixit5/Documents/running-swe-polybench/apache__rocketmq-7532/acl/src/main/java/org/apache/rocketmq/acl/plain/PlainAccessValidator.java:[65,29] getAclConfigDataVersion() in org.apache.rocketmq.acl.plain.PlainPermissionManager has been deprecated
[INFO] ---------------------------------
[INFO] Building rocketmq-broker 5.1.5-SNAPSHOT 5.1.5-SNAPSHOT           [10/11]
[WARNING] /Users/mandixit5/Documents/running-swe-polybench/apache__rocketmq-7532/broker/src/main/java/org/apache/rocketmq/broker/pagecache/OneMessageTransfer.java:[46,17] transfered() in io.netty.channel.FileRegion has been deprecated
[INFO] ----------------------------------
[INFO] Building rocketmq-proxy 5.1.5-SNAPSHOT 5.1.5-SNAPSHOT            [11/11]
[WARNING] /Users/mandixit5/Documents/running-swe-polybench/apache__rocketmq-7532/proxy/src/main/java/org/apache/rocketmq/proxy/service/channel/SimpleChannelHandlerContext.java:[243,24] hasAttr(io.netty.util.AttributeKey) in io.netty.channel.ChannelHandlerContext has been deprecated
[WARNING] /Users/mandixit5/Documents/running-swe-polybench/apache__rocketmq-7532/proxy/src/main/java/org/apache/rocketmq/proxy/service/channel/SimpleChannelHandlerContext.java:[238,29] attr(io.netty.util.AttributeKey) in io.netty.channel.ChannelHandlerContext has been deprecated
[WARNING] /Users/mandixit5/Documents/running-swe-polybench/apache__rocketmq-7532/proxy/src/main/java/org/apache/rocketmq/proxy/grpc/interceptor/HeaderInterceptor.java:[52,58] keys() in io.grpc.Attributes has been deprecated
[INFO] BUILD SUCCESS
[INFO] Total time:  8.315 s
[INFO] Finished at: 2026-12-08T11:30:08+05:30

__CMD_FINISHED__ 0
--- End of Partial Output ---
═════════════════════════════════════════════════════════════════════════

```

20. **Tool call: grep**
Input:
```json
{
  "pattern": "class ExtraInfoUtilTest|buildQueueOffsetSortedMap|processPopResponse",
  "searchPath": "/running-swe-polybench/apache__rocketmq-7532",
  "outputMode": "files",
  "glob": [
    "**/src/test/**/*.java"
  ],
  "headLimit": 100,
  "toolPurpose": "- I need to locate existing focused tests for PopCk utilities and pop response processing so I can run relevant verification without adding test artifacts."
}
```
Output:
```
{"success":true,"mode":"files","files":[{"file":"remoting/src/test/java/org/apache/rocketmq/remoting/protocol/header/ExtraInfoUtilTest.java","size":1864,"mtime":1796708890532}],"numFiles":1,"pagination":{"offset":0,"limit":100,"returned":1,"total":1,"hasMore":false}}
```

21. **Tool call: run_terminal_command**
Input:
```json
{
  "commands": [
    {
      "command": "/Users/mandixit5/.slingshot/bin/rtk mvn -o -pl remoting -am -Dspotbugs.skip=true -Dcheckstyle.skip=true -Dtest=ExtraInfoUtilTest -Dsurefire.failIfNoSpecifiedTests=false test",
      "cwd": "/running-swe-polybench/apache__rocketmq-7532",
      "profileName": "zsh",
      "timeoutMs": 180000,
      "isInteractive": false,
      "readTerminalFullOutput": false
    }
  ],
  "toolPurpose": "- I want to run the existing focused ExtraInfoUtil unit test in the isolated checkout to verify checkpoint parsing and helper behavior remain compatible."
}
```
Output:
```
I ran all provided commands and below are the outcomes for each command with their status. Please analyze each output carefully and run the commands again for which you see errors to get their output by correcting the command and other parameters.

=== EXECUTION SUMMARY ===
Total Commands: 1
Number of Successful Commands: 1
Number of Failed Commands: 0
Number of Timed Out Commands: 0
Number of Aborted Commands: 0
========================

╔══════════════════════════════════════════════════════════════════════╗
║ COMMAND 1 of 1                                                        ║
╚══════════════════════════════════════════════════════════════════════╝
Command: /usr/bin/sandbox-exec -p '(version 1) (allow default) (deny network*)' /bin/zsh -lc '/Users/mandixit5/.slingshot/bin/rtk mvn -o -pl remoting -am -Dspotbugs.skip=true -Dcheckstyle.skip=true -Dtest=ExtraInfoUtilTest -Dsurefire.failIfNoSpecifiedTests=false test'
Status: SUCCESS
─────────────────────────────────────────────────────────────────────────
Output:
Command success.

--- Output (last 18 lines, 1028 chars) ---
[INFO] Scanning for projects...
[INFO] ------------------------------------
[INFO] Building Apache RocketMQ 5.1.5-SNAPSHOT 5.1.5-SNAPSHOT             [1/3]
[INFO] ---------------------------------
[INFO] Building rocketmq-common 5.1.5-SNAPSHOT 5.1.5-SNAPSHOT             [2/3]
[INFO] -------------------------------
[INFO] Building rocketmq-remoting 5.1.5-SNAPSHOT 5.1.5-SNAPSHOT           [3/3]
[INFO] Reactor Summary for Apache RocketMQ 5.1.5-SNAPSHOT 5.1.5-SNAPSHOT:
[INFO] 
[INFO] Apache RocketMQ 5.1.5-SNAPSHOT ..................... SUCCESS [  1.148 s]
[INFO] rocketmq-common 5.1.5-SNAPSHOT ..................... SUCCESS [  1.081 s]
[INFO] rocketmq-remoting 5.1.5-SNAPSHOT ................... SUCCESS [  1.774 s]
[INFO] ------------------------------------------------------------------------
[INFO] BUILD SUCCESS
[INFO] Total time:  4.100 s
[INFO] Finished at: 2026-12-08T11:30:19+05:30

__CMD_FINISHED__ 0
--- End of Output ---
═════════════════════════════════════════════════════════════════════════

```

22. **Tool call: run_terminal_command**
Input:
```json
{
  "commands": [
    {
      "command": "/Users/mandixit5/.slingshot/bin/rtk git --no-pager diff > /Users/mandixit5/Documents/running-swe-polybench/swe-results/apache__rocketmq-7532.patch",
      "cwd": "/running-swe-polybench/apache__rocketmq-7532",
      "profileName": "zsh",
      "timeoutMs": 30000,
      "isInteractive": false,
      "readTerminalFullOutput": false
    }
  ],
  "toolPurpose": "- I want to generate the requested patch artifact from the isolated checkout's current Git diff at the exact benchmark output path."
}
```
Output:
```
I ran all provided commands and below are the outcomes for each command with their status. Please analyze each output carefully and run the commands again for which you see errors to get their output by correcting the command and other parameters.

=== EXECUTION SUMMARY ===
Total Commands: 1
Number of Successful Commands: 1
Number of Failed Commands: 0
Number of Timed Out Commands: 0
Number of Aborted Commands: 0
========================

╔══════════════════════════════════════════════════════════════════════╗
║ COMMAND 1 of 1                                                        ║
╚══════════════════════════════════════════════════════════════════════╝
Command: /usr/bin/sandbox-exec -p '(version 1) (allow default) (deny network*)' /bin/zsh -lc '/Users/mandixit5/.slingshot/bin/rtk git --no-pager diff > /Users/mandixit5/Documents/running-swe-polybench/swe-results/apache__rocketmq-7532.patch'
Status: SUCCESS
─────────────────────────────────────────────────────────────────────────
Output:
Command success.

--- Output (last 1 lines, 18 chars) ---
__CMD_FINISHED__ 0
--- End of Output ---
═════════════════════════════════════════════════════════════════════════

```

23. **Tool call: run_terminal_command**
Input:
```json
{
  "commands": [
    {
      "command": "/Users/mandixit5/.slingshot/bin/rtk git --no-pager diff --name-only && /Users/mandixit5/.slingshot/bin/rtk grep -E \"^(diff --git|--- |\\+\\+\\+ )\" /Users/mandixit5/Documents/running-swe-polybench/swe-results/apache__rocketmq-7532.patch && test -s /Users/mandixit5/Documents/running-swe-polybench/swe-results/apache__rocketmq-7532.patch",
      "cwd": "/running-swe-polybench/apache__rocketmq-7532",
      "profileName": "zsh",
      "timeoutMs": 30000,
      "isInteractive": false,
      "readTerminalFullOutput": true
    }
  ],
  "toolPurpose": "- I want to verify that the current diff and generated patch contain only the four intended production Java files, include no test paths or artifacts, and that the patch file is non-empty."
}
```
Output:
```
I ran all provided commands and below are the outcomes for each command with their status. Please analyze each output carefully and run the commands again for which you see errors to get their output by correcting the command and other parameters.

=== EXECUTION SUMMARY ===
Total Commands: 1
Number of Successful Commands: 0
Number of Failed Commands: 1
Number of Timed Out Commands: 0
Number of Aborted Commands: 0
========================

╔══════════════════════════════════════════════════════════════════════╗
║ COMMAND 1 of 1                                                        ║
╚══════════════════════════════════════════════════════════════════════╝
Command: /usr/bin/sandbox-exec -p '(version 1) (allow default) (deny network*)' /bin/zsh -lc '/Users/mandixit5/.slingshot/bin/rtk git --no-pager diff --name-only && /Users/mandixit5/.slingshot/bin/rtk grep -E "^(diff --git|--- |\+\+\+ )" /Users/mandixit5/Documents/running-swe-polybench/swe-results/apache__rocketmq-7532.patch && test -s /Users/mandixit5/Documents/running-swe-polybench/swe-results/apache__rocketmq-7532.patch'
Status: ERROR
─────────────────────────────────────────────────────────────────────────
Output:
Command failed with exit code 1.

--- Full Output ---
broker/src/main/java/org/apache/rocketmq/broker/processor/PopMessageProcessor.java
client/src/main/java/org/apache/rocketmq/client/impl/MQClientAPIImpl.java
proxy/src/main/java/org/apache/rocketmq/proxy/service/message/LocalMessageService.java
remoting/src/main/java/org/apache/rocketmq/remoting/protocol/header/ExtraInfoUtil.java

Changes:

__CMD_FINISHED__ 1
--- End of Full Output ---
═════════════════════════════════════════════════════════════════════════

```

24. **Tool call: run_terminal_command**
Input:
```json
{
  "commands": [
    {
      "command": "grep -E \"^(diff --git|--- |\\+\\+\\+ )\" /Users/mandixit5/Documents/running-swe-polybench/swe-results/apache__rocketmq-7532.patch && test -s /Users/mandixit5/Documents/running-swe-polybench/swe-results/apache__rocketmq-7532.patch && ! grep -E \"(^diff --git .*src/test/|^diff --git .*target/|^diff --git .*\\.class)\" /Users/mandixit5/Documents/running-swe-polybench/swe-results/apache__rocketmq-7532.patch",
      "cwd": "/running-swe-polybench/apache__rocketmq-7532",
      "profileName": "zsh",
      "timeoutMs": 30000,
      "isInteractive": false,
      "readTerminalFullOutput": true
    }
  ],
  "toolPurpose": "- I want to retry patch-header inspection without RTK after its grep wrapper failed, and explicitly assert that the patch is non-empty and contains no test paths, target artifacts, or class files."
}
```
Output:
```
I ran all provided commands and below are the outcomes for each command with their status. Please analyze each output carefully and run the commands again for which you see errors to get their output by correcting the command and other parameters.

=== EXECUTION SUMMARY ===
Total Commands: 1
Number of Successful Commands: 0
Number of Failed Commands: 1
Number of Timed Out Commands: 0
Number of Aborted Commands: 0
========================

╔══════════════════════════════════════════════════════════════════════╗
║ COMMAND 1 of 1                                                        ║
╚══════════════════════════════════════════════════════════════════════╝
Command: /usr/bin/sandbox-exec -p '(version 1) (allow default) (deny network*)' /bin/zsh -lc 'grep -E "^(diff --git|--- |\+\+\+ )" /Users/mandixit5/Documents/running-swe-polybench/swe-results/apache__rocketmq-7532.patch && test -s /Users/mandixit5/Documents/running-swe-polybench/swe-results/apache__rocketmq-7532.patch && ! grep -E "(^diff --git .*src/test/|^diff --git .*target/|^diff --git .*\.class)" /Users/mandixit5/Documents/running-swe-polybench/swe-results/apache__rocketmq-7532.patch'
Status: ERROR
─────────────────────────────────────────────────────────────────────────
Output:
Command failed with exit code 1.

--- Full Output ---
__CMD_FINISHED__ 1
--- End of Full Output ---
═════════════════════════════════════════════════════════════════════════

```

25. **Tool call: read_file**
Input:
```json
{
  "fileNames": [
    {
      "fileName": "/Users/mandixit5/Documents/running-swe-polybench/swe-results/apache__rocketmq-7532.patch",
      "startLine": 1
    }
  ],
  "toolPurpose": "- I want to inspect the exact generated patch artifact after header verification failed, to confirm whether RTK emitted a usable Git patch or an empty/compacted result."
}
```
Output:
```

File successfully read, file name apache__rocketmq-7532.patch with file path: enc_file_88jgkl/Documents/running-swe-polybench/swe-results/apache__rocketmq-7532.patch

**File Read Information:**
- Lines read: 1 to 110 (110 lines)
- Total lines in file: 110
- Remaining lines: 0

Content:
.../rocketmq/broker/processor/PopMessageProcessor.java       |  2 +-
 .../org/apache/rocketmq/client/impl/MQClientAPIImpl.java     | 12 +++++++-----
 .../rocketmq/proxy/service/message/LocalMessageService.java  |  7 ++++---
 .../rocketmq/remoting/protocol/header/ExtraInfoUtil.java     | 11 +++++++++++
 4 files changed, 23 insertions(+), 9 deletions(-)

Changes:

broker/src/main/java/org/apache/rocketmq/broker/processor/PopMessageProcessor.java
@@ -601,7 +601,7 @@ public class PopMessageProcessor implements NettyRequestProcessor {
                             try {
                                 String ckInfo = ExtraInfoUtil.buildExtraInfo(finalOffset, popTime, requestHeader.getInvisibleTime(),
                                     reviveQid, messageExt.getTopic(), brokerName, messageExt.getQueueId(), messageExt.getQueueOffset());
-                                messageExt.getProperties().putIfAbsent(MessageConst.PROPERTY_POP_CK, ckInfo);
+                                messageExt.getProperties().put(MessageConst.PROPERTY_POP_CK, ckInfo);
 
                                 // Set retry message topic to origin topic and clear message store size to recode
                                 messageExt.setTopic(requestHeader.getTopic());
  +1 -1

client/src/main/java/org/apache/rocketmq/client/impl/MQClientAPIImpl.java
@@ -1116,7 +1116,7 @@ public class MQClientAPIImpl implements NameServerUpdateCallback {
             orderCountInfo = ExtraInfoUtil.parseOrderCountInfo(responseHeader.getOrderCountInfo());
         }
         Map/*msg queueOffset*/> sortMap
-            = buildQueueOffsetSortedMap(topic, msgFoundList);
+            = buildQueueOffsetSortedMap(topic, msgFoundList, responseHeader.getPopTime());
         Map map = new HashMap(5);
         for (MessageExt messageExt : msgFoundList) {
             if (requestHeader instanceof PopMessageRequestHeader) {
@@ -1131,7 +1131,7 @@ public class MQClientAPIImpl implements NameServerUpdateCallback {
                     }
                     messageExt.getProperties().put(MessageConst.PROPERTY_POP_CK, map.get(key) + MessageConst.KEY_SEPARATOR + messageExt.getQueueOffset());
                 } else {
-                    if (messageExt.getProperty(MessageConst.PROPERTY_POP_CK) == null) {
+                    if (!ExtraInfoUtil.isValidPopCk(messageExt.getProperty(MessageConst.PROPERTY_POP_CK), responseHeader.getPopTime())) {
                         final String queueIdKey;
                         final String queueOffsetKey;
                         final int index;
@@ -1194,7 +1194,8 @@ public class MQClientAPIImpl implements NameServerUpdateCallback {
      * @param msgFoundList popped message list
      * @return sorted map, key is topicMark@queueId, value is sorted msg queueOffset list
      */
-    private static Map> buildQueueOffsetSortedMap(String topic, List msgFoundList) {
+    private static Map> buildQueueOffsetSortedMap(String topic, List msgFoundList,
+        long popTime) {
         Map/*msg queueOffset*/> sortMap = new HashMap(16);
         for (MessageExt messageExt : msgFoundList) {
             final String key;
@@ -1211,9 +1212,10 @@ public class MQClientAPIImpl implements NameServerUpdateCallback {
                 continue;
             }
             // Value of POP_CK is used to determine whether it is a pop retry,
-            // cause topic could be rewritten by broker.
+            // cause topic could be rewritten by broker. Ignore a stale POP_CK carried by a forwarded message.
+            String popCk = messageExt.getProperty(MessageConst.PROPERTY_POP_CK);
             key = ExtraInfoUtil.getStartOffsetInfoMapKey(messageExt.getTopic(),
-                messageExt.getProperty(MessageConst.PROPERTY_POP_CK), messageExt.getQueueId());
+                ExtraInfoUtil.isValidPopCk(popCk, popTime) ? popCk : null, messageExt.getQueueId());
             if (!sortMap.containsKey(key)) {
                 sortMap.put(key, new ArrayList(4));
             }
  +7 -5

proxy/src/main/java/org/apache/rocketmq/proxy/service/message/LocalMessageService.java
@@ -253,9 +253,10 @@ public class LocalMessageService implements MessageService {
                 Map> sortMap = new HashMap(16);
                 for (MessageExt messageExt : messageExtList) {
                     // Value of POP_CK is used to determine whether it is a pop retry,
-                    // cause topic could be rewritten by broker.
+                    // cause topic could be rewritten by broker. Ignore a stale POP_CK carried by a forwarded message.
+                    String popCk = messageExt.getProperty(MessageConst.PROPERTY_POP_CK);
                     String key = ExtraInfoUtil.getStartOffsetInfoMapKey(messageExt.getTopic(),
-                        messageExt.getProperty(MessageConst.PROPERTY_POP_CK), messageExt.getQueueId());
+                        ExtraInfoUtil.isValidPopCk(popCk, responseHeader.getPopTime()) ? popCk : null, messageExt.getQueueId());
                     if (!sortMap.containsKey(key)) {
                         sortMap.put(key, new ArrayList(4));
                     }
@@ -273,7 +274,7 @@ public class LocalMessageService implements MessageService {
                         }
                         messageExt.getProperties().put(MessageConst.PROPERTY_POP_CK, map.get(key) + MessageConst.KEY_SEPARATOR + messageExt.getQueueOffset());
                     } else {
-                        if (messageExt.getProperty(MessageConst.PROPERTY_POP_CK) == null) {
+                        if (!ExtraInfoUtil.isValidPopCk(messageExt.getProperty(MessageConst.PROPERTY_POP_CK), responseHeader.getPopTime())) {
                             String key = ExtraInfoUtil.getStartOffsetInfoMapKey(messageExt.getTopic(), messageExt.getQueueId());
                             int index = sortMap.get(key).indexOf(messageExt.getQueueOffset());
                             Long msgQueueOffset = msgOffsetInfo.get(key).get(index);
  +4 -3

remoting/src/main/java/org/apache/rocketmq/remoting/protocol/header/ExtraInfoUtil.java
@@ -286,6 +286,17 @@ public class ExtraInfoUtil {
         return ((topic.startsWith(MixAll.RETRY_GROUP_TOPIC_PREFIX) || popCk != null) ? RETRY_TOPIC : NORMAL_TOPIC) + "@" + key;
     }
 
+    public static boolean isValidPopCk(String popCk, long popTime) {
+        if (popCk == null) {
+            return false;
+        }
+        try {
+            return getPopTime(split(popCk)) == popTime;
+        } catch (RuntimeException e) {
+            return false;
+        }
+    }
+
     public static String getQueueOffsetKeyValueKey(long queueId, long queueOffset) {
         return QUEUE_OFFSET + queueId + "%" + queueOffset;
     }
  +11 -0

```

26. **Tool call: run_terminal_command**
Input:
```json
{
  "commands": [
    {
      "command": "git --no-pager diff > /Users/mandixit5/Documents/running-swe-polybench/swe-results/apache__rocketmq-7532.patch",
      "cwd": "/running-swe-polybench/apache__rocketmq-7532",
      "profileName": "zsh",
      "timeoutMs": 30000,
      "isInteractive": false,
      "readTerminalFullOutput": false
    }
  ],
  "toolPurpose": "- I want to regenerate the patch with unfiltered Git output because RTK compacted the diff into a non-applicable report instead of a standard patch."
}
```
Output:
```
I ran all provided commands and below are the outcomes for each command with their status. Please analyze each output carefully and run the commands again for which you see errors to get their output by correcting the command and other parameters.

=== EXECUTION SUMMARY ===
Total Commands: 1
Number of Successful Commands: 1
Number of Failed Commands: 0
Number of Timed Out Commands: 0
Number of Aborted Commands: 0
========================

╔══════════════════════════════════════════════════════════════════════╗
║ COMMAND 1 of 1                                                        ║
╚══════════════════════════════════════════════════════════════════════╝
Command: /usr/bin/sandbox-exec -p '(version 1) (allow default) (deny network*)' /bin/zsh -lc 'git --no-pager diff > /Users/mandixit5/Documents/running-swe-polybench/swe-results/apache__rocketmq-7532.patch'
Status: SUCCESS
─────────────────────────────────────────────────────────────────────────
Output:
Command success.

--- Output (last 1 lines, 18 chars) ---
__CMD_FINISHED__ 0
--- End of Output ---
═════════════════════════════════════════════════════════════════════════

```

27. **Tool call: run_terminal_command**
Input:
```json
{
  "commands": [
    {
      "command": "grep -E \"^(diff --git|--- |\\+\\+\\+ )\" /Users/mandixit5/Documents/running-swe-polybench/swe-results/apache__rocketmq-7532.patch && test -s /Users/mandixit5/Documents/running-swe-polybench/swe-results/apache__rocketmq-7532.patch && ! grep -E \"(^diff --git .*src/test/|^diff --git .*target/|^diff --git .*\\.class)\" /Users/mandixit5/Documents/running-swe-polybench/swe-results/apache__rocketmq-7532.patch && git apply --check /Users/mandixit5/Documents/running-swe-polybench/swe-results/apache__rocketmq-7532.patch",
      "cwd": "/running-swe-polybench/apache__rocketmq-7532",
      "profileName": "zsh",
      "timeoutMs": 30000,
      "isInteractive": false,
      "readTerminalFullOutput": true
    }
  ],
  "toolPurpose": "- I want to verify the regenerated artifact is a standard non-empty applicable Git patch whose file headers list only intended production sources and no test or build-artifact paths."
}
```
Output:
```
I ran all provided commands and below are the outcomes for each command with their status. Please analyze each output carefully and run the commands again for which you see errors to get their output by correcting the command and other parameters.

=== EXECUTION SUMMARY ===
Total Commands: 1
Number of Successful Commands: 0
Number of Failed Commands: 1
Number of Timed Out Commands: 0
Number of Aborted Commands: 0
========================

╔══════════════════════════════════════════════════════════════════════╗
║ COMMAND 1 of 1                                                        ║
╚══════════════════════════════════════════════════════════════════════╝
Command: /usr/bin/sandbox-exec -p '(version 1) (allow default) (deny network*)' /bin/zsh -lc 'grep -E "^(diff --git|--- |\+\+\+ )" /Users/mandixit5/Documents/running-swe-polybench/swe-results/apache__rocketmq-7532.patch && test -s /Users/mandixit5/Documents/running-swe-polybench/swe-results/apache__rocketmq-7532.patch && ! grep -E "(^diff --git .*src/test/|^diff --git .*target/|^diff --git .*\.class)" /Users/mandixit5/Documents/running-swe-polybench/swe-results/apache__rocketmq-7532.patch && git apply --check /Users/mandixit5/Documents/running-swe-polybench/swe-results/apache__rocketmq-7532.patch'
Status: ERROR
─────────────────────────────────────────────────────────────────────────
Output:
Command failed with exit code 1.

--- Full Output ---
diff --git a/broker/src/main/java/org/apache/rocketmq/broker/processor/PopMessageProcessor.java b/broker/src/main/java/org/apache/rocketmq/broker/processor/PopMessageProcessor.java
--- a/broker/src/main/java/org/apache/rocketmq/broker/processor/PopMessageProcessor.java
+++ b/broker/src/main/java/org/apache/rocketmq/broker/processor/PopMessageProcessor.java
diff --git a/client/src/main/java/org/apache/rocketmq/client/impl/MQClientAPIImpl.java b/client/src/main/java/org/apache/rocketmq/client/impl/MQClientAPIImpl.java
--- a/client/src/main/java/org/apache/rocketmq/client/impl/MQClientAPIImpl.java
+++ b/client/src/main/java/org/apache/rocketmq/client/impl/MQClientAPIImpl.java
diff --git a/proxy/src/main/java/org/apache/rocketmq/proxy/service/message/LocalMessageService.java b/proxy/src/main/java/org/apache/rocketmq/proxy/service/message/LocalMessageService.java
--- a/proxy/src/main/java/org/apache/rocketmq/proxy/service/message/LocalMessageService.java
+++ b/proxy/src/main/java/org/apache/rocketmq/proxy/service/message/LocalMessageService.java
diff --git a/remoting/src/main/java/org/apache/rocketmq/remoting/protocol/header/ExtraInfoUtil.java b/remoting/src/main/java/org/apache/rocketmq/remoting/protocol/header/ExtraInfoUtil.java
--- a/remoting/src/main/java/org/apache/rocketmq/remoting/protocol/header/ExtraInfoUtil.java
+++ b/remoting/src/main/java/org/apache/rocketmq/remoting/protocol/header/ExtraInfoUtil.java
error: patch failed: broker/src/main/java/org/apache/rocketmq/broker/processor/PopMessageProcessor.java:601
error: broker/src/main/java/org/apache/rocketmq/broker/processor/PopMessageProcessor.java: patch does not apply
error: patch failed: client/src/main/java/org/apache/rocketmq/client/impl/MQClientAPIImpl.java:1116
error: client/src/main/java/org/apache/rocketmq/client/impl/MQClientAPIImpl.java: patch does not apply
error: patch failed: proxy/src/main/java/org/apache/rocketmq/proxy/service/message/LocalMessageService.java:253
error: proxy/src/main/java/org/apache/rocketmq/proxy/service/message/LocalMessageService.java: patch does not apply
error: patch failed: remoting/src/main/java/org/apache/rocketmq/remoting/protocol/header/ExtraInfoUtil.java:286
error: remoting/src/main/java/org/apache/rocketmq/remoting/protocol/header/ExtraInfoUtil.java: patch does not apply
__CMD_FINISHED__ 1
--- End of Full Output ---
═════════════════════════════════════════════════════════════════════════

```

28. **Tool call: run_terminal_command**
Input:
```json
{
  "commands": [
    {
      "command": "test -s /Users/mandixit5/Documents/running-swe-polybench/swe-results/apache__rocketmq-7532.patch && ! grep -E \"(^diff --git .*src/test/|^diff --git .*target/|^diff --git .*\\.class)\" /Users/mandixit5/Documents/running-swe-polybench/swe-results/apache__rocketmq-7532.patch && git apply --check --reverse /Users/mandixit5/Documents/running-swe-polybench/swe-results/apache__rocketmq-7532.patch && git --no-pager diff --check && git status --short",
      "cwd": "/running-swe-polybench/apache__rocketmq-7532",
      "profileName": "zsh",
      "timeoutMs": 30000,
      "isInteractive": false,
      "readTerminalFullOutput": true
    }
  ],
  "toolPurpose": "- I want to complete final verification by checking the patch reverses cleanly against the modified tree, excludes tests and artifacts, has no whitespace errors, and leaves only the intended source files modified."
}
```
Output:
```
I ran all provided commands and below are the outcomes for each command with their status. Please analyze each output carefully and run the commands again for which you see errors to get their output by correcting the command and other parameters.

=== EXECUTION SUMMARY ===
Total Commands: 1
Number of Successful Commands: 1
Number of Failed Commands: 0
Number of Timed Out Commands: 0
Number of Aborted Commands: 0
========================

╔══════════════════════════════════════════════════════════════════════╗
║ COMMAND 1 of 1                                                        ║
╚══════════════════════════════════════════════════════════════════════╝
Command: /usr/bin/sandbox-exec -p '(version 1) (allow default) (deny network*)' /bin/zsh -lc 'test -s /Users/mandixit5/Documents/running-swe-polybench/swe-results/apache__rocketmq-7532.patch && ! grep -E "(^diff --git .*src/test/|^diff --git .*target/|^diff --git .*\.class)" /Users/mandixit5/Documents/running-swe-polybench/swe-results/apache__rocketmq-7532.patch && git apply --check --reverse /Users/mandixit5/Documents/running-swe-polybench/swe-results/apache__rocketmq-7532.patch && git --no-pager diff --check && git status --short'
Status: SUCCESS
─────────────────────────────────────────────────────────────────────────
Output:
Command success.

--- Full Output ---
M broker/src/main/java/org/apache/rocketmq/broker/processor/PopMessageProcessor.java
 M client/src/main/java/org/apache/rocketmq/client/impl/MQClientAPIImpl.java
 M proxy/src/main/java/org/apache/rocketmq/proxy/service/message/LocalMessageService.java
 M remoting/src/main/java/org/apache/rocketmq/remoting/protocol/header/ExtraInfoUtil.java
__CMD_FINISHED__ 0
--- End of Full Output ---
═════════════════════════════════════════════════════════════════════════

```

## Final Response

Implemented the PopCk forwarding fix:

- Detects and ignores stale PopCk metadata using the current pop timestamp.
- Rebuilds PopCk for forwarded messages in both client and proxy consumption paths.
- Ensures retry-message recoding overwrites stale PopCk values.
- Preserves current retry checkpoint behavior.

Verification completed:

- Affected modules compiled successfully.
- `ExtraInfoUtilTest` passed.
- `git diff --check` passed.
- Patch contains only four production Java files—no tests or build artifacts.
- Patch reverse-application validation passed.

Patch created at:

`/Users/mandixit5/Documents/running-swe-polybench/swe-results/apache__rocketmq-7532.patch`

---
