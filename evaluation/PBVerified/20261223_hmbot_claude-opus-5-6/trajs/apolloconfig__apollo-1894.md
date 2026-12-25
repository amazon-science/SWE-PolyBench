# apolloconfig__apollo-1894

Local evaluation result: resolved.

Submitted patch SHA-256: `64a282e95651500e3709595cd23cb71b5e976cac634eaa0eddc7256b42e695b4`

## Submitted run

Claude Code 2.1.354 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
cd /testbed; git log --oneline | head -5; git status --short; grep -rln "AppNamespace" --include=*.java . ; cat apollo-portal/src/main/java/com/ctrip/framework/apollo/portal/service/AppNamespaceService.java apollo-portal/src/main/java/com/ctrip/framework/apollo/portal/controller/NamespaceController.java
~~~

**Result 1**

~~~
exit code 0, 0.3s
b794f38a add known user
99eb4525 add known user
a83c7787 Merge pull request #1870 from nobodyiam/add-known-user
bb816f62 add known user
5be80080 add known user
./apollo-adminservice/src/main/java/com/ctrip/framework/apollo/adminservice/controller/ClusterController.java
./apollo-adminservice/src/main/java/com/ctrip/framework/apollo/adminservice/controller/AppNamespaceController.java
./apollo-adminservice/src/test/java/com/ctrip/framework/apollo/adminservice/controller/AppNamespaceControllerTest.java
./apollo-configservice/src/main/java/com/ctrip/framework/apollo/configservice/service/AppNamespaceServiceWithCache.java
./apollo-configservice/src/main/java/com/ctrip/framework/apollo/configservice/controller/ConfigController.java
./apollo-configservice/src/main/java/com/ctrip/framework/apollo/configservice/util/WatchKeysUtil.java
./apollo-configservice/src/main/java/com/ctrip/framework/apollo/configservice/util/NamespaceUtil.java
./apollo-configservice/src/test/java/com/ctrip/framework/apollo/configservice/service/AppNamespaceServiceWithCacheTest.java
./apollo-configservice/src/test/java/com/ctrip/framework/apollo/configservice/integration/AbstractBaseIntegrationTest.java
./apollo-configservice/src/test/java/com/ctrip/framework/apollo/configservice/integration/ConfigFileControllerIntegrationTest.java
./apollo-configservice/src/test/java/com/ctrip/framework/apollo/configservice/integration/NotificationControllerIntegrationTest.java
./apollo-configservice/src/test/java/com/ctrip/framework/apollo/configservice/integration/ConfigControllerIntegrationTest.java
./apollo-configservice/src/test/java/com/ctrip/framework/apollo/configservice/controller/ConfigControllerTest.java
./apollo-configservice/src/test/java/com/ctrip/framework/apollo/configservice/util/WatchKeysUtilTest.java
./apollo-configservice/src/test/java/com/ctrip/framework/apollo/configservice/util/NamespaceUtilTest.java
./apollo-biz/src/main/java/com/ctrip/framework/apollo/biz/service/NamespaceService.java
./apollo-biz/src/main/java/com/ctrip/framework/apollo/biz/service/AppNamespaceService.java
./apollo-biz/src/main/java/com/ctrip/framework/apollo/biz/service/ClusterService.java
./apollo-biz/src/main/java/com/ctrip/framework/apollo/biz/service/NamespaceBranchService.java
./apollo-biz/src/main/java/com/ctrip/framework/apollo/biz/service/AdminService.java
./apollo-biz/src/main/java/com/ctrip/framework/apollo/biz/repository/AppNamespaceRepository.java
./apollo-biz/src/test/java/com/ctrip/framework/apollo/biz/service/AdminServiceTransactionTest.java
./apollo-biz/src/test/java/com/ctrip/framework/apollo/biz/service/AdminServiceTest.java
./apollo-biz/src/test/java/com/ctrip/framework/apollo/biz/service/NamespaceServiceIntegrationTest.java
./apollo-biz/src/test/java/com/ctrip/framework/apollo/biz/service/NamespaceServiceTest.java
./apollo-biz/src/test/java/com/ctrip/framework/apollo/biz/MockBeanFactory.java
./apollo-biz/src/test/java/com/ctrip/framework/apollo/biz/repository/AppNamespaceRepositoryTest.java
./apollo-common/src/main/java/com/ctrip/framework/apollo/common/utils/InputValidator.java
./apollo-common/src/main/java/com/ctrip/framework/apollo/common/dto/AppNamespaceDTO.java
./apollo-common/src/main/java/com/ctrip/framework/apollo/common/entity/AppNamespace.java
./apollo-portal/src/main/java/com/ctrip/framework/apollo/openapi/v1/controller/NamespaceController.java
./apollo-portal/src/main/java/com/ctrip/framework/apollo/openapi/util/OpenApiBeanUtils.java
./apollo-portal/src/main/java/com/ctrip/framework/apollo/portal/api/AdminServiceAPI.java
./apollo-portal/src/main/java/com/ctrip/framework/apollo/portal/component/emailbuilder/ConfigPublishEmailBuilder.java
./apollo-portal/src/main/java/com/ctrip/framework/apollo/portal/component/PermissionValidator.java
./apollo-portal/src/main/java/com/ctrip/framework/apollo/portal/listener/CreationListener.java
./apollo-portal/src/main/java/com/ctrip/framework/apollo/portal/listener/DeletionListener.java
./apollo-portal/src/main/java/com/ctrip/framework/apollo/portal/listener/AppNamespaceDeletionEvent.java
./apollo-portal/src/main/java/com/ctrip/framework/apollo/portal/listener/AppNamespaceCreationEvent.java
./apollo-portal/src/main/java/com/ctrip/framework/apollo/portal/service/AppService.java
./apollo-portal/src/main/java/com/ctrip/framework/apollo/portal/service/NamespaceService.java
./apollo-portal/src/main/java/com/ctrip/framework/apollo/portal/service/AppNamespaceService.java
./apollo-portal/src/main/java/com/ctrip/framework/apollo/portal/controller/NamespaceController.java
./apollo-portal/src/main/java/com/ctrip/framework/apollo/portal/repository/AppNamespaceRepository.java
./apollo-portal/src/test/java/com/ctrip/framework/apollo/openapi/v1/controller/NamespaceControllerTest.java
./apollo-portal/src/test/java/com/ctrip/framework/apollo/portal/service/AppNamespaceServiceTest.java
./apollo-portal/src/test/java/com/ctrip/framework/apollo/portal/service/NamespaceServiceTest.java
./apollo-openapi/src/main/java/com/ctrip/framework/apollo/openapi/dto/OpenAppNamespaceDTO.java
./apollo-openapi/src/main/java/com/ctrip/framework/apollo/openapi/client/ApolloOpenApiClient.java
./apollo-openapi/src/main/java/com/ctrip/framework/apollo/openapi/client/service/NamespaceOpenApiService.java
./apollo-openapi/src/test/java/com/ctrip/framework/apollo/openapi/client/service/NamespaceOpenApiServiceTest.java
package com.ctrip.framework.apollo.portal.service;

import com.ctrip.framework.apollo.common.entity.App;
import com.ctrip.framework.apollo.common.entity.AppNamespace;
import com.ctrip.framework.apollo.common.exception.BadRequestException;
import com.ctrip.framework.apollo.core.ConfigConsts;
import com.ctrip.framework.apollo.core.enums.ConfigFileFormat;
import com.ctrip.framework.apollo.core.utils.StringUtils;
import com.ctrip.framework.apollo.portal.repository.AppNamespaceRepository;
import com.ctrip.framework.apollo.portal.spi.UserInfoHolder;
import com.google.common.base.Joiner;
import com.google.common.collect
...[10761 characters omitted]...
fig portalConfig,
      final PermissionValidator permissionValidator,
      final AdminServiceAPI.NamespaceAPI namespaceAPI) {
    this.publisher = publisher;
    this.userInfoHolder = userInfoHolder;
    this.namespaceService = namespaceService;
    this.appNamespaceService = appNamespaceService;
    this.roleInitializationService = roleInitializationService;
    this.portalConfig = portalConfig;
    this.permissionValidator = permissionValidator;
    this.namespaceAPI = namespaceAPI;
  }


  @GetMapping("/appnamespaces/public")
  public List<AppNamespace> findPublicAppNamespaces() {
    return appNamespaceService.findPublicAppNamespaces();
  }

  @GetMapping("/apps/{appId}/envs/{env}/clusters/{clusterName}/namespaces")
  public List<NamespaceBO> findNamespaces(@PathVariable String appId, @PathVariable String env,
                                          @PathVariable String clusterName) {

    List<NamespaceBO> namespaceBOs = namespaceService.findNamespaceBOs(appId, Env.valueOf(env), clusterName);

    for (NamespaceBO namespaceBO : namespaceBOs) {
      if (permissionValidator.shouldHideConfigToCurrentUser(appId, env, namespaceBO.getBaseInfo().getNamespaceName())) {
        namespaceBO.hideItems();
      }
    }

    return namespaceBOs;
  }

  @GetMapping("/apps/{appId}/envs/{env}/clusters/{clusterName}/namespaces/{namespaceName:.+}")
  public NamespaceBO findNamespace(@PathVariable String appId, @PathVariable String env,
                                   @PathVariable String clusterName, @PathVariable String namespaceName) {

    NamespaceBO namespaceBO = namespaceService.loadNamespaceBO(appId, Env.valueOf(env), clusterName, namespaceName);

    if (namespaceBO != null && permissionValidator.shouldHideConfigToCurrentUser(appId, env, namespaceName)) {
      namespaceBO.hideItems();
    }

    return namespaceBO;
  }

  @GetMapping("/envs/{env}/apps/{appId}/clusters/{clusterName}/namespaces/{namespaceName}/associated-public-namespace")
  public NamespaceBO findPublicNamespaceForAssociatedNamespace(@PathVariable String env,
                                                               @PathVariable String appId,
                                                               @PathVariable String namespaceName,
                                                               @PathVariable String clusterName) {

    return namespaceService.findPublicNamespaceForAssociatedNamespace(Env.valueOf(env), appId, clusterName, namespaceName);
  }

  @PreAuthorize(value = "@permissionValidator.hasCreateNamespacePermission(#appId)")
  @PostMapping("/apps/{appId}/namespaces")
  public ResponseEntity<Void> createNamespace(@PathVariable String appId,
                                              @RequestBody List<NamespaceCreationModel> models) {

    checkModel(!CollectionUtils.isEmpty(models));

    String namespaceName = models.get(0).getNamespace().getNamespaceName();
    String operator = userInfoHolder.getUser().getUserId();

    roleInitializationService.initNamespaceRoles(appId, namespaceName, operator);
    roleInitializationService.initNamespaceEnvRoles(appId, namespaceName, operator);

    for (NamespaceCreationModel model : models) {
      NamespaceDTO namespace = model.getNamespace();
      RequestPrecondition.checkArgumentsNotEmpty(model.getEnv(), namespace.getAppId(),
                                                 namespace.getClusterName(), namespace.getNamespaceName());

      try {
        namespaceService.createNamespace(Env.valueOf(model.getEnv()), namespace);
      } catch (Exception e) {
        logger.error("create namespace fail.", e);
        Tracer.logError(
                String.format("create namespace fail. (env=%s namespace=%s)", model.getEnv(),
                        namespace.getNamespaceName()), e);
      }
    }

    namespaceService.assignNamespaceRoleToOperator(appId, namespaceName,userInfoHolder.getUser().getUserId());

    return ResponseEntity.ok().build();
  }

  @PreAuthorize(value = "@permissionValidator.hasDeleteNamespacePermission(#appId)")
  @DeleteMapping("/apps/{appId}/envs/{env}/clusters/{clusterName}/namespaces/{namespaceName:.+}")
  public ResponseEntity<Void> deleteNamespace(@PathVariable String appId, @PathVariable String env,
                                              @PathVariable String clusterName, @PathVariable String namespaceName) {

    namespaceService.deleteNamespace(appId, Env.valueOf(env), clusterName, namespaceName);

    return ResponseEntity.ok().build();
  }

  @PreAuthorize(value = "@permissionValidator.isSuperAdmin()")
  @DeleteMapping("/apps/{appId}/appnamespaces/{namespaceName:.+}")
  public ResponseEntity<Void> deleteAppNamespace(@PathVariable String appId, @PathVariable String namespaceName) {

    AppNamespace appNamespace = appNamespaceService.deleteAppNamespace(appId, namespaceName);

    publisher.publishEvent(new AppNamespaceDeletionEvent(appNamespace));

    return ResponseEntity.ok().build();
  }

  @GetMapping("/apps/{appId}/appnamespaces/{namespaceName:.+}")
  public AppNamespaceDTO findAppNamespace(@PathVariable String appId, @PathVariable String namespaceName) {
    AppNamespace appNamespace = appNamespaceService.findByAppIdAndName(appId, namespaceName);

    if (appNamespace == null) {
      throw new BadRequestException(
          String.format("AppNamespace not exists. AppId = %s, NamespaceName = %s", appId, namespaceName));
    }

    return BeanUtils.transform(AppNamespaceDTO.class, appNamespace);
  }

  @PreAuthorize(value = "@permissionValidator.hasCreateAppNamespacePermission(#appId, #appNamespace)")
  @PostMapping("/apps/{appId}/appnamespaces")
  public AppNamespace createAppNamespace(@PathVariable String appId,
      @RequestParam(defaultValue = "true") boolean appendNamespacePrefix,
      @Valid @RequestBody AppNamespace appNamespace) {
    AppNamespace createdAppNamespace = appNamespaceService.createAppNamespaceInLocal(appNamespace, appendNamespacePrefix);

    if (portalConfig.canAppAdminCreatePrivateNamespace() || createdAppNamespace.isPublic()) {
      namespaceService.assignNamespaceRoleToOperator(appId, appNamespace.getName(),
          userInfoHolder.getUser().getUserId());
    }

    publisher.publishEvent(new AppNamespaceCreationEvent(createdAppNamespace));

    return createdAppNamespace;
  }

  /**
   * env -> cluster -> cluster has not published namespace?
   * Example:
   * dev ->
   *  default -> true   (default cluster has not published namespace)
   *  customCluster -> false (customCluster cluster's all namespaces had published)
   */
  @GetMapping("/apps/{appId}/namespaces/publish_info")
  public Map<String, Map<String, Boolean>> getNamespacesPublishInfo(@PathVariable String appId) {
    return namespaceService.getNamespacesPublishInfo(appId);
  }

  @GetMapping("/envs/{env}/appnamespaces/{publicNamespaceName}/namespaces")
  public List<NamespaceDTO> getPublicAppNamespaceAllNamespaces(@PathVariable String env,
                                                               @PathVariable String publicNamespaceName,
                                                               @RequestParam(name = "page", defaultValue = "0") int page,
                                                               @RequestParam(name = "size", defaultValue = "10") int size) {

    return namespaceService.getPublicAppNamespaceAllNamespaces(Env.fromString(env), publicNamespaceName, page, size);

  }

  @GetMapping("/apps/{appId}/envs/{env}/clusters/{clusterName}/missing-namespaces")
  public MultiResponseEntity<String> findMissingNamespaces(@PathVariable String appId, @PathVariable String env, @PathVariable String clusterName) {

    MultiResponseEntity<String> response = MultiResponseEntity.ok();

    Set<String> missingNamespaces = findMissingNamespaceNames(appId, env, clusterName);

    for (String missingNamespace : missingNamespaces) {
      response.addResponseEntity(RichResponseEntity.ok(missingNamespace));
    }

    return response;
  }

  @PostMapping("/apps/{appId}/envs/{env}/clusters/{clusterName}/missing-namespaces")
  public ResponseEntity<Void> createMissingNamespaces(@PathVariable String appId, @PathVariable String env, @PathVariable String clusterName) {

    Set<String> missingNamespaces = findMissingNamespaceNames(appId, env, clusterName);

    for (String missingNamespace : missingNamespaces) {
      namespaceAPI.createMissingAppNamespace(Env.fromString(env), findAppNamespace(appId, missingNamespace));
    }

    return ResponseEntity.ok().build();
  }

  private Set<String> findMissingNamespaceNames(String appId, String env, String clusterName) {
    List<AppNamespaceDTO> configDbAppNamespaces = namespaceAPI.getAppNamespaces(appId, Env.fromString(env));
    List<NamespaceDTO> configDbNamespaces = namespaceService.findNamespaces(appId, Env.fromString(env), clusterName);
    List<AppNamespace> portalDbAppNamespaces = appNamespaceService.findByAppId(appId);

    Set<String> configDbAppNamespaceNames = configDbAppNamespaces.stream().map(AppNamespaceDTO::getName)
            .collect(Collectors.toSet());
    Set<String> configDbNamespaceNames = configDbNamespaces.stream().map(NamespaceDTO::getNamespaceName)
        .collect(Collectors.toSet());

    Set<String> portalDbAllAppNamespaceNames = Sets.newHashSet();
    Set<String> portalDbPrivateAppNamespaceNames = Sets.newHashSet();

    for (AppNamespace appNamespace : portalDbAppNamespaces) {
      portalDbAllAppNamespaceNames.add(appNamespace.getName());
      if (!appNamespace.isPublic()) {
        portalDbPrivateAppNamespaceNames.add(appNamespace.getName());
      }
    }

    // AppNamespaces should be the same
    Set<String> missingAppNamespaceNames = Sets.difference(portalDbAllAppNamespaceNames, configDbAppNamespaceNames);
    // Private namespaces should all exist
    Set<String> missingNamespaceNames = Sets.difference(portalDbPrivateAppNamespaceNames, configDbNamespaceNames);

    return Sets.union(missingAppNamespaceNames, missingNamespaceNames);
  }
}

~~~

#### 2. bash

~~~
cd /testbed; cat apollo-portal/src/main/java/com/ctrip/framework/apollo/portal/repository/AppNamespaceRepository.java; find apollo-portal/src/test | grep -v node_modules; cat apollo-portal/src/test/java/com/ctrip/framework/apollo/portal/service/AppNamespaceServiceTest.java apollo-portal/src/test/java/com/ctrip/framework/apollo/portal/AllTests.java; cat $(find . -name AppNamespaceService.java -path '*biz*') $(find . -name AppNamespaceController.java -path '*src/main*')
~~~

**Result 2**

~~~
exit code 0, 0.3s
package com.ctrip.framework.apollo.portal.repository;

import com.ctrip.framework.apollo.common.entity.AppNamespace;
import java.util.List;
import org.springframework.data.jpa.repository.Modifying;
import org.springframework.data.jpa.repository.Query;
import org.springframework.data.repository.PagingAndSortingRepository;

public interface AppNamespaceRepository extends PagingAndSortingRepository<AppNamespace, Long> {

  AppNamespace findByAppIdAndName(String appId, String namespaceName);

  AppNamespace findByName(String namespaceName);

  List<AppNamespace> findByNameAndIsPublic(String namespaceName, boolean isPublic);

  List<AppNamespace> findByIsPublicTrue();

  List<AppNamespace> findByAppId(String appId);

  @Modifying
  @Query("UPDATE AppNamespace SET IsDeleted=1,DataChange_LastModifiedBy=?2 WHERE AppId=?1")
  int batchDeleteByAppId(String appId, String operator);

  @Modifying
  @Query("UPDATE AppNamespace SET IsDeleted=1,DataChange_LastModifiedBy = ?3 WHERE AppId=?1 and Name = ?2")
  int delete(String appId, String namespaceName, String operator);
}
apollo-portal/src/test
apollo-portal/src/test/java
apollo-portal/src/test/java/com
apollo-portal/src/test/java/com/ctrip
apollo-portal/src/test/java/com/ctrip/framework
apollo-portal/src/test/java/com/ctrip/framework/apollo
apollo-portal/src/test/java/com/ctrip/framework/apollo/LocalPortalApplication.java
apollo-portal/src/test/java/com/ctrip/framework/apollo/SkipAuthorizationConfiguration.java
apollo-portal/src/test/java/com/ctrip/framework/apollo/openapi
apollo-portal/src/test/java/com/ctrip/framework/apollo/openapi/v1
apollo-portal/src/test/java/com/ctrip/framework/apollo/openapi/v1/controller
apollo-portal/src/test/java/com/ctrip/framework/apollo/openapi/v1/controller/NamespaceControllerTest.java
apollo-portal/src/test/java/com/ctrip/framework/apollo/openapi/v1/controller/AbstractControllerTest.java
apollo-portal/src/test/java/com/ctrip/framework/apollo/openapi/service
apollo-portal/src/test/java/com/ctrip/framework/apollo/openapi/service/ConsumerRolePermissionServiceTest.java
apollo-portal/src/test/java/com/ctrip/framework/apollo/openapi/service/ConsumerServiceTest.java
apollo-portal/src/test/java/com/ctrip/framework/apollo/openapi/filter
apollo-portal/src/test/java/com/ctrip/framework/apollo/openapi/filter/ConsumerAuthenticationFilterTest.java
apollo-portal/src/test/java/com/ctrip/framework/apollo/openapi/util
apollo-portal/src/test/java/com/ctrip/framework/apollo/openapi/util/ConsumerAuthUtilTest.java
apollo-portal/src/test/java/com/ctrip/framework/apollo/openapi/util/ConsumerAuditUtilTest.java
apollo-portal/src/test/java/com/ctrip/framework/apollo/portal
apollo-portal/src/test/java/com/ctrip/framework/apollo/portal/spi
apollo-portal/src/test/java/com/ctrip/framework/apollo/portal/spi/defaultImpl
apollo-portal/src/test/java/com/ctrip/framework/apollo/portal/spi/defaultImpl/RoleInitializationServiceTest.java
apollo-portal/src/test/java/com/ctrip/framework/apollo/portal/spi/defaultImpl/RolePermissionServiceTest.java
apollo-portal/src/test/java/com/ctrip/framework/apollo/portal/spi/ctrip
apollo-portal/src/test/java/com/ctrip/framework/apollo/portal/spi/ctrip/CtripUserServiceTest.java
apollo-portal/src/test/java/com/ctrip/framework/apollo/portal/component
apollo-portal/src/test/java/com/ctrip/framework/apollo/portal/component/txtresolver
apollo-portal/src/test/java/com/ctrip/framework/apollo/portal/component/txtresolver/FileTextResolverTest.java
apollo-portal/src/test/java/com/ctrip/framework/apollo/portal/component/txtresolver/PropertyResolverTest.java
apollo-portal/src/test/java/com/ctrip/framework/apollo/portal/AbstractIntegrationTest.java
apollo-portal/src/test/java/com/ctrip/framework/apollo/portal/config
apollo-portal/src/test/java/com/ctrip/framework/apollo/portal/config/ConfigTest.java
apollo-portal/src/test/java/com/ctrip/framework/apollo/portal/RetryableRestTemplateTest.java
apollo-portal/src/test/java/com/ctrip/framework/apollo/portal/AbstractUnitTest.java
apollo-portal/src/test/java/com/ctrip/framework/apollo/portal/ServiceExceptionTest.java
apollo-portal/src/test/java/com/ctrip/framework/apollo/portal/service
apollo-portal/src/test/java/com/ctrip/framework/apollo/portal/service/AppNamespaceServiceTest.java
apollo-portal/src/test/java/com/ctrip/framework/apollo/portal/service/ConfigServiceTest.java
apollo-portal/src/test/java/com/ctrip/framework/apollo/portal/service/NamespaceServiceTest.java
apollo-portal/src/test/java/com/ctrip/framework/apollo/portal/service/FavoriteServiceTest.java
apollo-portal/src/test/java/com/ctrip/framework/apollo/portal/util
apollo-portal/src/test/java/com/ctrip/framework/apollo/portal/util/RoleUtilsTest.java
apollo-portal/src/test/resources
apollo-portal/src/test/resources/application.yml
apollo-portal/src/test/resources/application.properties
apollo-portal/src/test/resources/sql
apollo-portal/src/test/resources/sql/cleanup.sql
apollo-portal/src/test/resources/sql/favorites
apollo-portal/src/test/resources/sql/favorites/favorites.sql
apollo-portal/src/test/resources/sql/appnamespaceservice
apollo-portal/src/test/resources/sql/appnamespaceservice/init-appnamespace.sql
apollo-portal/src/test/resources/sql/permission
apollo-portal/src/test/resources/sql/permission/insert-test-userroles.sql
apollo-portal/src/test/resources/sql/permission/insert-test-permissions.sql
apollo-portal/src/test/resources/sql/permission/insert-test-roles.sql
apollo-portal/src/test/resources/sql/permission/insert-test-rolepermissions.sql
apollo-portal/src/test/resources/sql/permission/insert-test-consumerroles.sql
apollo-portal/src/test/resources/logback-test.xml
package com.ctrip.framework.apollo.portal.service;

import com.ctrip.framework.apollo.common.entity.AppNamespace;
import com.ctrip.framework.apollo.common.exception.BadRequestException;
import com.ctrip.framework.apollo.core.ConfigConsts;
import com.ctrip.framework.apollo.core.enums.ConfigFileFormat;
import com.ctrip.framework.apollo.portal.AbstractIntegrationTe
...[7530 characters omitted]...
pNamespaceRepository;
  private final NamespaceService namespaceService;
  private final ClusterService clusterService;
  private final AuditService auditService;

  public AppNamespaceService(
      final AppNamespaceRepository appNamespaceRepository,
      final @Lazy NamespaceService namespaceService,
      final @Lazy ClusterService clusterService,
      final AuditService auditService) {
    this.appNamespaceRepository = appNamespaceRepository;
    this.namespaceService = namespaceService;
    this.clusterService = clusterService;
    this.auditService = auditService;
  }

  public boolean isAppNamespaceNameUnique(String appId, String namespaceName) {
    Objects.requireNonNull(appId, "AppId must not be null");
    Objects.requireNonNull(namespaceName, "Namespace must not be null");
    return Objects.isNull(appNamespaceRepository.findByAppIdAndName(appId, namespaceName));
  }

  public AppNamespace findPublicNamespaceByName(String namespaceName) {
    Preconditions.checkArgument(namespaceName != null, "Namespace must not be null");
    return appNamespaceRepository.findByNameAndIsPublicTrue(namespaceName);
  }

  public List<AppNamespace> findByAppId(String appId) {
    return appNamespaceRepository.findByAppId(appId);
  }

  public List<AppNamespace> findPublicNamespacesByNames(Set<String> namespaceNames) {
    if (namespaceNames == null || namespaceNames.isEmpty()) {
      return Collections.emptyList();
    }

    return appNamespaceRepository.findByNameInAndIsPublicTrue(namespaceNames);
  }

  public List<AppNamespace> findPrivateAppNamespace(String appId) {
    return appNamespaceRepository.findByAppIdAndIsPublic(appId, false);
  }

  public AppNamespace findOne(String appId, String namespaceName) {
    Preconditions
        .checkArgument(!StringUtils.isContainEmpty(appId, namespaceName), "appId or Namespace must not be null");
    return appNamespaceRepository.findByAppIdAndName(appId, namespaceName);
  }

  public List<AppNamespace> findByAppIdAndNamespaces(String appId, Set<String> namespaceNames) {
    Preconditions.checkArgument(!Strings.isNullOrEmpty(appId), "appId must not be null");
    if (namespaceNames == null || namespaceNames.isEmpty()) {
      return Collections.emptyList();
    }
    return appNamespaceRepository.findByAppIdAndNameIn(appId, namespaceNames);
  }

  @Transactional
  public void createDefaultAppNamespace(String appId, String createBy) {
    if (!isAppNamespaceNameUnique(appId, ConfigConsts.NAMESPACE_APPLICATION)) {
      throw new ServiceException("appnamespace not unique");
    }
    AppNamespace appNs = new AppNamespace();
    appNs.setAppId(appId);
    appNs.setName(ConfigConsts.NAMESPACE_APPLICATION);
    appNs.setComment("default app namespace");
    appNs.setFormat(ConfigFileFormat.Properties.getValue());
    appNs.setDataChangeCreatedBy(createBy);
    appNs.setDataChangeLastModifiedBy(createBy);
    appNamespaceRepository.save(appNs);

    auditService.audit(AppNamespace.class.getSimpleName(), appNs.getId(), Audit.OP.INSERT,
                       createBy);
  }

  @Transactional
  public AppNamespace createAppNamespace(AppNamespace appNamespace) {
    String createBy = appNamespace.getDataChangeCreatedBy();
    if (!isAppNamespaceNameUnique(appNamespace.getAppId(), appNamespace.getName())) {
      throw new ServiceException("appnamespace not unique");
    }
    appNamespace.setId(0);//protection
    appNamespace.setDataChangeCreatedBy(createBy);
    appNamespace.setDataChangeLastModifiedBy(createBy);

    appNamespace = appNamespaceRepository.save(appNamespace);

    createNamespaceForAppNamespaceInAllCluster(appNamespace.getAppId(), appNamespace.getName(), createBy);

    auditService.audit(AppNamespace.class.getSimpleName(), appNamespace.getId(), Audit.OP.INSERT, createBy);
    return appNamespace;
  }

  public AppNamespace update(AppNamespace appNamespace) {
    AppNamespace managedNs = appNamespaceRepository.findByAppIdAndName(appNamespace.getAppId(), appNamespace.getName());
    BeanUtils.copyEntityProperties(appNamespace, managedNs);
    managedNs = appNamespaceRepository.save(managedNs);

    auditService.audit(AppNamespace.class.getSimpleName(), managedNs.getId(), Audit.OP.UPDATE,
                       managedNs.getDataChangeLastModifiedBy());

    return managedNs;
  }

  public void createNamespaceForAppNamespaceInAllCluster(String appId, String namespaceName, String createBy) {
    List<Cluster> clusters = clusterService.findParentClusters(appId);

    for (Cluster cluster : clusters) {

      // in case there is some dirty data, e.g. public namespace deleted in other app and now created in this app
      if (!namespaceService.isNamespaceUnique(appId, cluster.getName(), namespaceName)) {
        continue;
      }

      Namespace namespace = new Namespace();
      namespace.setClusterName(cluster.getName());
      namespace.setAppId(appId);
      namespace.setNamespaceName(namespaceName);
      namespace.setDataChangeCreatedBy(createBy);
      namespace.setDataChangeLastModifiedBy(createBy);

      namespaceService.save(namespace);
    }
  }

  @Transactional
  public void batchDelete(String appId, String operator) {
    appNamespaceRepository.batchDeleteByAppId(appId, operator);
  }

  @Transactional
  public void deleteAppNamespace(AppNamespace appNamespace, String operator) {
    String appId = appNamespace.getAppId();
    String namespaceName = appNamespace.getName();

    logger.info("{} is deleting AppNamespace, appId: {}, namespace: {}", operator, appId, namespaceName);

    // 1. delete namespaces
    List<Namespace> namespaces = namespaceService.findByAppIdAndNamespaceName(appId, namespaceName);

    if (namespaces != null) {
      for (Namespace namespace : namespaces) {
        namespaceService.deleteNamespace(namespace, operator);
      }
    }

    // 2. delete app namespace
    appNamespaceRepository.delete(appId, namespaceName, operator);
  }
}
package com.ctrip.framework.apollo.adminservice.controller;

import com.ctrip.framework.apollo.biz.entity.Namespace;
import com.ctrip.framework.apollo.biz.service.AppNamespaceService;
import com.ctrip.framework.apollo.biz.service.NamespaceService;
import com.ctrip.framework.apollo.common.dto.AppNamespaceDTO;
import com.ctrip.framework.apollo.common.dto.NamespaceDTO;
import com.ctrip.framework.apollo.common.entity.AppNamespace;
import com.ctrip.framework.apollo.common.exception.BadRequestException;
import com.ctrip.framework.apollo.common.utils.BeanUtils;
import com.ctrip.framework.apollo.core.enums.ConfigFileFormat;
import com.ctrip.framework.apollo.core.utils.StringUtils;
import org.springframework.data.domain.Pageable;
import org.springframework.web.bind.annotation.DeleteMapping;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.PathVariable;
import org.springframework.web.bind.annotation.PostMapping;
import org.springframework.web.bind.annotation.RequestBody;
import org.springframework.web.bind.annotation.RequestParam;
import org.springframework.web.bind.annotation.RestController;

import java.util.List;

@RestController
public class AppNamespaceController {

  private final AppNamespaceService appNamespaceService;
  private final NamespaceService namespaceService;

  public AppNamespaceController(
      final AppNamespaceService appNamespaceService,
      final NamespaceService namespaceService) {
    this.appNamespaceService = appNamespaceService;
    this.namespaceService = namespaceService;
  }

  @PostMapping("/apps/{appId}/appnamespaces")
  public AppNamespaceDTO create(@RequestBody AppNamespaceDTO appNamespace,
                                @RequestParam(defaultValue = "false") boolean silentCreation) {

    AppNamespace entity = BeanUtils.transform(AppNamespace.class, appNamespace);
    AppNamespace managedEntity = appNamespaceService.findOne(entity.getAppId(), entity.getName());

    if (managedEntity == null) {
      if (StringUtils.isEmpty(entity.getFormat())){
        entity.setFormat(ConfigFileFormat.Properties.getValue());
      }

      entity = appNamespaceService.createAppNamespace(entity);
    } else if (silentCreation) {
      appNamespaceService.createNamespaceForAppNamespaceInAllCluster(appNamespace.getAppId(), appNamespace.getName(),
          appNamespace.getDataChangeCreatedBy());

      entity = managedEntity;
    } else {
      throw new BadRequestException("app namespaces already exist.");
    }

    return BeanUtils.transform(AppNamespaceDTO.class, entity);
  }

  @DeleteMapping("/apps/{appId}/appnamespaces/{namespaceName:.+}")
  public void delete(@PathVariable("appId") String appId, @PathVariable("namespaceName") String namespaceName,
      @RequestParam String operator) {
    AppNamespace entity = appNamespaceService.findOne(appId, namespaceName);
    if (entity == null) {
      throw new BadRequestException("app namespace not found for appId: " + appId + " namespace: " + namespaceName);
    }
    appNamespaceService.deleteAppNamespace(entity, operator);
  }

  @GetMapping("/appnamespaces/{publicNamespaceName}/namespaces")
  public List<NamespaceDTO> findPublicAppNamespaceAllNamespaces(@PathVariable String publicNamespaceName, Pageable pageable) {

    List<Namespace> namespaces = namespaceService.findPublicAppNamespaceAllNamespaces(publicNamespaceName, pageable);

    return BeanUtils.batchTransform(NamespaceDTO.class, namespaces);
  }

  @GetMapping("/appnamespaces/{publicNamespaceName}/associated-namespaces/count")
  public int countPublicAppNamespaceAssociatedNamespaces(@PathVariable String publicNamespaceName) {
    return namespaceService.countPublicAppNamespaceAssociatedNamespaces(publicNamespaceName);
  }

  @GetMapping("/apps/{appId}/appnamespaces")
  public List<AppNamespaceDTO> getAppNamespaces(@PathVariable("appId") String appId) {

    List<AppNamespace> appNamespaces = appNamespaceService.findByAppId(appId);

    return BeanUtils.batchTransform(AppNamespaceDTO.class, appNamespaces);
  }
}

~~~

#### 3. bash

~~~
cd /testbed/apollo-portal; cat src/main/java/com/ctrip/framework/apollo/portal/service/AppNamespaceService.java
~~~

**Result 3**

~~~
exit code 0, 0.2s
package com.ctrip.framework.apollo.portal.service;

import com.ctrip.framework.apollo.common.entity.App;
import com.ctrip.framework.apollo.common.entity.AppNamespace;
import com.ctrip.framework.apollo.common.exception.BadRequestException;
import com.ctrip.framework.apollo.core.ConfigConsts;
import com.ctrip.framework.apollo.core.enums.ConfigFileFormat;
import com.ctrip.framework.apollo.core.utils.StringUtils;
import com.ctrip.framework.apollo.portal.repository.AppNamespaceRepository;
import com.ctrip.framework.apollo.portal.spi.UserInfoHolder;
import com.google.common.base.Joiner;
import com.google.common.collect.Sets;
import org.springframework.context.annotation.Lazy;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;
import org.springframework.util.CollectionUtils;

import java.util.List;
import java.util.Objects;
import java.util.Set;

@Service
public class AppNamespaceService {

  private static final int PRIVATE_APP_NAMESPACE_NOTIFICATION_COUNT = 5;
  private static final Joiner APP_NAMESPACE_JOINER = Joiner.on(",").skipNulls();

  private final UserInfoHolder userInfoHolder;
  private final AppNamespaceRepository appNamespaceRepository;
  private final RoleInitializationService roleInitializationService;
  private final AppService appService;
  private final RolePermissionService rolePermissionService;

  public AppNamespaceService(
      final UserInfoHolder userInfoHolder,
      final AppNamespaceRepository appNamespaceRepository,
      final RoleInitializationService roleInitializationService,
      final @Lazy AppService appService,
      final RolePermissionService rolePermissionService) {
    this.userInfoHolder = userInfoHolder;
    this.appNamespaceRepository = appNamespaceRepository;
    this.roleInitializationService = roleInitializationService;
    this.appService = appService;
    this.rolePermissionService = rolePermissionService;
  }

  /**
   * 公共的app ns,能被其它项目关联到的app ns
   */
  public List<AppNamespace> findPublicAppNamespaces() {
    return appNamespaceRepository.findByIsPublicTrue();
  }

  public AppNamespace findPublicAppNamespace(String namespaceName) {
    List<AppNamespace> appNamespaces = appNamespaceRepository.findByNameAndIsPublic(namespaceName, true);

    if (CollectionUtils.isEmpty(appNamespaces)) {
      return null;
    }

    return appNamespaces.get(0);
  }

  private List<AppNamespace> findAllPrivateAppNamespaces(String namespaceName) {
    return appNamespaceRepository.findByNameAndIsPublic(namespaceName, false);
  }

  public AppNamespace findByAppIdAndName(String appId, String namespaceName) {
    return appNamespaceRepository.findByAppIdAndName(appId, namespaceName);
  }

  public List<AppNamespace> findByAppId(String appId) {
    return appNamespaceRepository.findByAppId(appId);
  }

  @Transactional
  public void createDefaultAppNamespace(String appId) {
    if (!isAppNamespaceNameUnique(appId, ConfigConsts.NAMESPACE_APPLICATION)) {
      throw new BadRequestException(String.format("App already has application namespace. AppId = %s", appId));
    }

    AppNamespace appNs = new AppNamespace();
    appNs.setAppId(appId);
    appNs.setName(ConfigConsts.NAMESPACE_APPLICATION);
    appNs.setComment("default app namespace");
    appNs.setFormat(ConfigFileFormat.Properties.getValue());
    String userId = userInfoHolder.getUser().getUserId();
    appNs.setDataChangeCreatedBy(userId);
    appNs.setDataChangeLastModifiedBy(userId);

    appNamespaceRepository.save(appNs);
  }

  public boolean isAppNamespaceNameUnique(String appId, String namespaceName) {
    Objects.requireNonNull(appId, "AppId must not be null");
    Objects.requireNonNull(namespaceName, "Namespace must not be null");
    return Objects.isNull(appNamespaceRepository.findByAppIdAndName(appId, namespaceName));
  }

  public AppNamespace createAppNamespaceInLocal(AppNamespace appNamespace) {
    return createAppNamespaceInLocal(appNamespace, true);
  }

  @Transactional
  public AppNamespace createAppNamespaceInLocal(AppNamespace appNamespace, boolean appendNamespacePrefix) {
    String appId = appNamespace.getAppId();

    //add app org id as prefix
    App app = appService.load(appId);
    if (app == null) {
      throw new BadRequestException("App not exist. AppId = " + appId);
    }

    StringBuilder appNamespaceName = new StringBuilder();
    //add prefix postfix
    appNamespaceName
        .append(appNamespace.isPublic() && appendNamespacePrefix ? app.getOrgId() + "." : "")
        .append(appNamespace.getName())
        .append(appNamespace.formatAsEnum() == ConfigFileFormat.Properties ? "" : "." + appNamespace.getFormat());
    appNamespace.setName(appNamespaceName.toString());

    if (appNamespace.getComment() == null) {
      appNamespace.setComment("");
    }

    if (!ConfigFileFormat.isValidFormat(appNamespace.getFormat())) {
     throw new BadRequestException("Invalid namespace format. format must be properties、json、yaml、yml、xml");
    }

    String operator = appNamespace.getDataChangeCreatedBy();
    if (StringUtils.isEmpty(operator)) {
      operator = userInfoHolder.getUser().getUserId();
      appNamespace.setDataChangeCreatedBy(operator);
    }

    appNamespace.setDataChangeLastModifiedBy(operator);

    // globally uniqueness check
    if (appNamespace.isPublic()) {
      checkAppNamespaceGlobalUniqueness(appNamespace);
    }

    if (!appNamespace.isPublic() &&
        appNamespaceRepository.findByAppIdAndName(appNamespace.getAppId(), appNamespace.getName()) != null) {
      throw new BadRequestException("Private AppNamespace " + appNamespace.getName() + " already exists!");
    }

    AppNamespace createdAppNamespace = appNamespaceRepository.save(appNamespace);

    roleInitializationService.initNamespaceRoles(appNamespace.getAppId(), appNamespace.getName(), operator);
    roleInitializationService.initNamespaceEnvRoles(appNamespace.getAppId(), appNamespace.getName(), operator);

    return createdAppNamespace;
  }

  private void checkAppNamespaceGlobalUniqueness(AppNamespace appNamespace) {
    AppNamespace publicAppNamespace = findPublicAppNamespace(appNamespace.getName());
    if (publicAppNamespace != null) {
      throw new BadRequestException("Public AppNamespace " + appNamespace.getName() + " already exists in appId: " + publicAppNamespace.getAppId() + "!");
    }

    List<AppNamespace> privateAppNamespaces = findAllPrivateAppNamespaces(appNamespace.getName());

    if (!CollectionUtils.isEmpty(privateAppNamespaces)) {
      Set<String> appIds = Sets.newHashSet();
      for (AppNamespace ans : privateAppNamespaces) {
        appIds.add(ans.getAppId());
        if (appIds.size() == PRIVATE_APP_NAMESPACE_NOTIFICATION_COUNT) {
          break;
        }
      }

      throw new BadRequestException(
          "Public AppNamespace " + appNamespace.getName() + " already exists as private AppNamespace in appId: "
              + APP_NAMESPACE_JOINER.join(appIds) + ", etc. Please select another name!");
    }
  }


  @Transactional
  public AppNamespace deleteAppNamespace(String appId, String namespaceName) {
    AppNamespace appNamespace = appNamespaceRepository.findByAppIdAndName(appId, namespaceName);
    if (appNamespace == null) {
      throw new BadRequestException(
          String.format("AppNamespace not exists. AppId = %s, NamespaceName = %s", appId, namespaceName));
    }

    String operator = userInfoHolder.getUser().getUserId();

    // this operator is passed to com.ctrip.framework.apollo.portal.listener.DeletionListener.onAppNamespaceDeletionEvent
    appNamespace.setDataChangeLastModifiedBy(operator);

    // delete app namespace in portal db
    appNamespaceRepository.delete(appId, namespaceName, operator);

    // delete Permission and Role related data
    rolePermissionService.deleteRolePermissionsByAppIdAndNamespace(appId, namespaceName, operator);

    return appNamespace;
  }

  public void batchDeleteByAppId(String appId, String operator) {
    appNamespaceRepository.batchDeleteByAppId(appId, operator);
  }
}

~~~

#### 4. bash

~~~
cd /testbed/apollo-portal/src/test; cat java/com/ctrip/framework/apollo/portal/service/AppNamespaceServiceTest.java resources/sql/appnamespaceservice/init-appnamespace.sql resources/sql/cleanup.sql java/com/ctrip/framework/apollo/portal/AbstractIntegrationTest.java
~~~

**Result 4**

~~~
exit code 0, 0.2s
package com.ctrip.framework.apollo.portal.service;

import com.ctrip.framework.apollo.common.entity.AppNamespace;
import com.ctrip.framework.apollo.common.exception.BadRequestException;
import com.ctrip.framework.apollo.core.ConfigConsts;
import com.ctrip.framework.apollo.core.enums.ConfigFileFormat;
import com.ctrip.framework.apollo.portal.AbstractIntegrationTest;

import org.junit.Assert;
import org.junit.Test;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.test.context.jdbc.Sql;

import java.util.List;

public class AppNamespaceServiceTest extends AbstractIntegrationTest {

  @Autowired
  private AppNamespaceService appNamespaceService;

  private final String APP = "app-test";

  @Test
  @Sql(scripts = "/sql/appnamespaceservice/init-appnamespace.sql", executionPhase = Sql.ExecutionPhase.BEFORE_TEST_METHOD)
  @Sql(scripts = "/sql/cleanup.sql", executionPhase = Sql.ExecutionPhase.AFTER_TEST_METHOD)
  public void testFindPublicAppNamespace() {

    List<AppNamespace> appNamespaceList = appNamespaceService.findPublicAppNamespaces();

    Assert.assertNotNull(appNamespaceList);
    Assert.assertEquals(5, appNamespaceList.size());

  }

  @Test
  @Sql(scripts = "/sql/appnamespaceservice/init-appnamespace.sql", executionPhase = Sql.ExecutionPhase.BEFORE_TEST_METHOD)
  @Sql(scripts = "/sql/cleanup.sql", executionPhase = Sql.ExecutionPhase.AFTER_TEST_METHOD)
  public void testFindPublicAppNamespaceByName() {

    Assert.assertNotNull(appNamespaceService.findPublicAppNamespace("datasourcexml"));

    Assert.assertNull(appNamespaceService.findPublicAppNamespace("TFF.song0711-02"));
  }

  @Test
  @Sql(scripts = "/sql/appnamespaceservice/init-appnamespace.sql", executionPhase = Sql.ExecutionPhase.BEFORE_TEST_METHOD)
  @Sql(scripts = "/sql/cleanup.sql", executionPhase = Sql.ExecutionPhase.AFTER_TEST_METHOD)
  public void testFindPublicAppNamespaceByAppAndName() {

    Assert.assertNotNull(appNamespaceService.findByAppIdAndName("100003173", "datasourcexml"));

    Assert.assertNull(appNamespaceService.findByAppIdAndName("100003173", "TFF.song0711-02"));
  }


  @Test
  @Sql(scripts = "/sql/cleanup.sql", executionPhase = Sql.ExecutionPhase.AFTER_TEST_METHOD)
  public void testCreateDefaultAppNamespace() {
    appNamespaceService.createDefaultAppNamespace(APP);

    AppNamespace appNamespace = appNamespaceService.findByAppIdAndName(APP, ConfigConsts.NAMESPACE_APPLICATION);

    Assert.assertNotNull(appNamespace);
    Assert.assertEquals(ConfigFileFormat.Properties.getValue(), appNamespace.getFormat());

  }

  @Test(expected = BadRequestException.class)
  @Sql(scripts = "/sql/appnamespaceservice/init-appnamespace.sql", executionPhase = Sql.ExecutionPhase.BEFORE_TEST_METHOD)
  @Sql(scripts = "/sql/cleanup.sql", executionPhase = Sql.ExecutionPhase.AFTER_TEST_METHOD)
  public void testCreatePublicAppNamespaceExisted() {
    AppNamespace appNamespace = assmbleBaseAppNamespace();
    appNamespace.setPublic(true);
    appNamespace.setName("old");

    appNamespaceService.createAppNamespaceInLocal(appNamespace);
  }

  @Test
  @Sql(scripts = "/sql/appnamespaceservice/init-appnamespace.sql", executionPhase = Sql.ExecutionPhase.BEFORE_TEST_METHOD)
  @Sql(scripts = "/sql/cleanup.sql", executionPhase = Sql.ExecutionPhase.AFTER_TEST_METHOD)
  public void testCreatePublicAppNamespaceNotExistedWithNoAppendnamespacePrefix() {
    AppNamespace appNamespace = assmbleBaseAppNamespace();
    appNamespace.setPublic(true);
    appNamespace.setName("old");

    AppNamespace createdAppNamespace = appNamespaceService.createAppNamespaceInLocal(appNamespace, false);

    Assert.assertNotNull(createdAppNamespace);
    Assert.assertEquals(appNamespace.getName(), createdAppNamespace.getName());
  }

  @Test(expected = BadRequestException.class)
  @Sql(scripts = "/sql/appnamespaceservice/init-appnamespace.sql", executionPhase = Sql.ExecutionPhase.BEFORE_TEST_METHOD)
  @Sql(scripts = "/sql/cleanup.sql", executionPhase = Sql.ExecutionPhase.AFTER_TEST_METHOD)
  public void testCreatePublicAppNamespaceExistedWithNoAppendnamespacePrefix() {
    AppNamespace appNamespace = assmbleBaseAppNamespace();
    appNamespace.setPublic(true);
    appNamespace.setName("datasource");

    appNamespaceService.createAppNamespaceInLocal(appNamespace, false);
  }

  @Test
  @Sql(scripts = "/sql/appnamespaceservice/init-appnamespace.sql", executionPhase = Sql.ExecutionPhase.BEFORE_TEST_METHOD)
  @Sql(scripts = "/sql/cleanup.sql", executionPhase = Sql.ExecutionPhase.AFTER_TEST_METHOD)
  public void testCreatePublicAppNamespaceNotExisted() {
    AppNamespace appNamespace = assmbleBaseAppNamespace();
    appNamespace.setPublic(true);

    appNamespaceService.createAppNamespaceInLocal(appNamespace);

    AppNamespace createdAppNamespace = appNamespaceService.findPublicAppNamespace(appNamespace.getName());

    Assert.assertNotNull(createdAppNamespace);
    Assert.assertEquals(appNamespace.getName(), createdAppNamespace.getName());
  }

  @Test(expected = BadRequestException.class)
  @Sql(scripts = "/sql/appnamespaceservice/init-appnamespace.sql", executionPhase = Sql.ExecutionPhase.BEFORE_TEST_METHOD)
  @Sql(scripts = "/sql/cleanup.sql", executionPhase = Sql.ExecutionPhase.AFTER_TEST_METHOD)
  public void testCreatePrivateAppNamespaceExisted() {
    AppNamespace appNamespace = assmbleBaseAppNamespace();
    appNamespace.setPublic(false);
    appNamespace.setName("datasource.xml");
    appNamespace.setAppId("100003173");

    appNamespaceService.createAppNamespaceInLocal(appNamespace);
  }

  @Test
  @Sql(scripts = "/sql/appnamespaceservice/init-appnamespace.sql", executionPhase = Sql.ExecutionPhase.BEFORE_TEST_METHOD)
  @Sql(scripts = "/sql/cleanup.sql", executionPhase = Sql.ExecutionPhase.AFTER_TEST_METHOD)
  public void testCreatePrivateAppNamespaceNotExisted() {
    AppNamespace appNamespace = assmbleBaseAppNamespace();
    appNamespace.setPublic(false);

    appNamespaceService.createAppNamespaceInLocal(appNamespace);

    AppNamespace createdAppNamespace =
        appNamespaceService.findByAppIdAndName(appNamespace.getAppId(), appNamespace.getName());

    Assert.assertNotNull(createdAppNamespace);
    Assert.assertEquals(appNamespace.getName(), createdAppNamespace.getName());
  }

  private AppNamespace assmbleBaseAppNamespace() {
    AppNamespace appNamespace = new AppNamespace();
    appNamespace.setName("appNamespace");
    appNamespace.setAppId("1000");
    appNamespace.setFormat(ConfigFileFormat.XML.getValue());
    return appNamespace;
  }

}
INSERT INTO `appnamespace` (`Id`, `Name`, `AppId`, `Format`, `IsPublic`, `Comment`, `IsDeleted`, `DataChange_CreatedBy`, `DataChange_CreatedTime`, `DataChange_LastModifiedBy`, `DataChange_LastTime`)
VALUES
	(139, 'FX.old.xml', '100003173', 'properties', 1, '', 0, 'zhanglea', '2016-07-11 10:00:58', 'zhanglea', '2016-07-11 10:00:58'),
	(140, 'SCC.song0711-03', 'song0711-01', 'properties', 1, '', 0, 'song_s', '2016-07-11 10:04:09', 'song_s', '2016-07-11 10:04:09'),
	(141, 'SCC.song0711-04', 'song0711-01', 'properties', 1, '', 0, 'song_s', '2016-07-11 10:06:29', 'song_s', '2016-07-11 10:06:29'),
	(142, 'application', 'song0711-02', 'properties', 1, 'default app namespace', 0, 'song_s', '2016-07-11 11:18:24', 'song_s', '2016-07-11 11:18:24'),
	(143, 'TFF.song0711-02', 'song0711-02', 'properties', 0, '', 0, 'song_s', '2016-07-11 11:15:11', 'song_s', '2016-07-11 11:15:11'),
	(144, 'datasourcexml', '100003173', 'xml', 1, '', 0, 'apollo', '2016-07-11 12:08:29', 'apollo', '2016-07-11 12:08:29'),
	(145, 'datasource.xml', '100003173', 'xml', 0, '', 0, 'apollo', '2016-07-11 12:09:30', 'apollo', '2016-07-11 12:09:30');

INSERT INTO `app` (`AppId`, `Name`, `OrgId`, `OrgName`, `OwnerName`, `OwnerEmail`, `IsDeleted`, `DataChange_CreatedBy`, `DataChange_LastModifiedBy`)
VALUES
	('1000', 'apollo-portal', 'FX', '框架', 'song_s', '[email removed]', 0, 'song_s', 'song_s');
delete from Permission;
delete from Role;
delete from RolePermission;
delete from UserRole;
delete from AppNamespace;
DELETE FROM Favorite;
DELETE FROM ServerConfig;
DELETE FROM App;
package com.ctrip.framework.apollo.portal;


import org.junit.runner.RunWith;
import org.springframework.beans.factory.annotation.Value;
import org.springframework.boot.test.context.SpringBootTest;
import org.springframework.boot.test.context.SpringBootTest.WebEnvironment;
import org.springframework.boot.test.web.client.TestRestTemplate;
import org.springframework.test.context.junit4.SpringJUnit4ClassRunner;
import org.springframework.web.client.DefaultResponseErrorHandler;
import org.springframework.web.client.RestTemplate;

import javax.annotation.PostConstruct;

@RunWith(SpringJUnit4ClassRunner.class)
@SpringBootTest(classes = PortalApplication.class, webEnvironment = WebEnvironment.RANDOM_PORT)
public abstract class AbstractIntegrationTest {

  protected RestTemplate restTemplate = (new TestRestTemplate()).getRestTemplate();

  @PostConstruct
  private void postConstruct() {
    System.setProperty("spring.profiles.active", "test");
    restTemplate.setErrorHandler(new DefaultResponseErrorHandler());
  }

  @Value("${local.server.port}")
  int port;

}

~~~

#### 5. bash

~~~
cd /testbed/apollo-portal; cat src/main/java/com/ctrip/framework/apollo/portal/service/NamespaceService.java; grep -rn "createNamespace\b\|createNamespace(" --include=*.java --include=*.js src/main ../apollo-openapi/src
~~~

**Result 5**

~~~
exit code 0, 0.2s
package com.ctrip.framework.apollo.portal.service;

import com.ctrip.framework.apollo.common.constants.GsonType;
import com.ctrip.framework.apollo.common.dto.ItemDTO;
import com.ctrip.framework.apollo.common.dto.NamespaceDTO;
import com.ctrip.framework.apollo.common.dto.ReleaseDTO;
import com.ctrip.framework.apollo.common.entity.AppNamespace;
import com.ctrip.framework.apollo.common.exception.BadRequestException;
import com.ctrip.framework.apollo.common.utils.BeanUtils;
import com.ctrip.framework.apollo.core.enums.ConfigFileFormat;
import com.ctrip.framework.apollo.core.enums.Env;
import com.ctrip.framework.apollo.core.utils.StringUtils;
import com.ctrip.framework.apollo.portal.api.AdminServiceAPI;
import com.ctrip.framework.apollo.portal.component.PortalSettings;
import com.ctrip.framework.apollo.portal.component.config.PortalConfig;
import com.ctrip.framework.apollo.portal.constant.RoleType;
import com.ctrip.framework.apollo.portal.constant.TracerEventType;
import com.ctrip.framework.apollo.portal.entity.bo.ItemBO;
import com.ctrip.framework.apollo.portal.entity.bo.NamespaceBO;
import com.ctrip.framework.apollo.portal.spi.UserInfoHolder;
import com.ctrip.framework.apollo.portal.util.RoleUtils;
import com.ctrip.framework.apollo.tracer.Tracer;
import com.google.common.collect.Maps;
import com.google.common.collect.Sets;
import com.google.gson.Gson;
import java.util.HashMap;
import java.util.LinkedList;
import java.util.List;
import java.util.Map;
import java.util.Set;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.context.annotation.Lazy;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

@Service
public class NamespaceService {

  private Logger logger = LoggerFactory.getLogger(NamespaceService.class);
  private Gson gson = new Gson();

  private final PortalConfig portalConfig;
  private final PortalSettings portalSettings;
  private final UserInfoHolder userInfoHolder;
  private final AdminServiceAPI.NamespaceAPI namespaceAPI;
  private final ItemService itemService;
  private final ReleaseService releaseService;
  private final AppNamespaceService appNamespaceService;
  private final InstanceService instanceService;
  private final NamespaceBranchService branchService;
  private final RolePermissionService rolePermissionService;

  public NamespaceService(
      final PortalConfig portalConfig,
      final PortalSettings portalSettings,
      final UserInfoHolder userInfoHolder,
      final AdminServiceAPI.NamespaceAPI namespaceAPI,
      final ItemService itemService,
      final ReleaseService releaseService,
      final AppNamespaceService appNamespaceService,
      final InstanceService instanceService,
      final @Lazy NamespaceBranchService branchService,
      final RolePermissionService rolePermissionService) {
    this.portalConfig = portalConfig;
    this.portalSettings = portalSettings;
    this.userInfoHolder = userInfoHolder;
    this.namespaceAPI = namespaceAPI;
    this.itemService = itemService;
    this.releaseService = releaseService;
    this.appNamespaceService = appNamespaceService;
    this.instanceService = instanceService;
    this.branchService = branchService;
    this.rolePermissionService = rolePermissionService;
  }


  public NamespaceDTO createNamespace(Env env, NamespaceDTO namespace) {
    if (StringUtils.isEmpty(namespace.getDataChangeCreatedBy())) {
      namespace.setDataChangeCreatedBy(userInfoHolder.getUser().getUserId());
    }
    namespace.setDataChangeLastModifiedBy(userInfoHolder.getUser().getUserId());
    NamespaceDTO createdNamespace = namespaceAPI.createNamespace(env, namespace);

    Tracer.logEvent(TracerEventType.CREATE_NAMESPACE,
        String.format("%s+%s+%s+%s", namespace.getAppId(), env, namespace.getClusterName(),
            namespace.getNamespaceName()));
    return createdNamespace;
  }


  @Transactional
  public void deleteNamespace(String appId, Env env, String clusterName, String namespaceName) {

    AppNamespace appNamespace = appNamespaceService.findByAppIdAndName(appId, namespaceName);

    //1. check parent namespace has not instances
    if (namespaceHasInstances(appId, env, clusterName, namespaceName)) {
      throw new BadRequestException(
          "Can not delete namespace because namespace has active instances");
    }

    //2. check child namespace has not instances
    NamespaceDTO childNamespace = branchService
        .findBranchBaseInfo(appId, env, clusterName, namespaceName);
    if (childNamespace != null &&
        namespaceHasInstances(appId, env, childNamespace.getClusterName(), namespaceName)) {
      throw new BadRequestException(
          "Can not delete namespace because namespace's branch has active instances");
    }

    //3. check public namespace has not associated namespace
    if (appNamespace != null && appNamespace.isPublic() && publicAppNamespaceHasAssociatedNamespace(
        namespaceName, env)) {
      throw new BadRequestException(
          "Can not delete public namespace which has associated namespaces");
    }

    String operator = userInfoHolder.getUser().getUserId();

    namespaceAPI.deleteNamespace(env, appId, clusterName, namespaceName, operator);
  }

  public NamespaceDTO loadNamespaceBaseInfo(String appId, Env env, String clusterName,
      String namespaceName) {
    NamespaceDTO namespace = namespaceAPI.loadNamespace(appId, env, clusterName, namespaceName);
    if (namespace == null) {
      throw new BadRequestException("namespaces not exist");
    }
    return namespace;
  }

  /**
   * load cluster all namespace info with items
   */
  public List<NamespaceBO> findNamespaceBOs(String appId, Env env, String clusterName) {

    List<NamespaceDTO> namespaces = namespaceAPI.findNamespaceByCluster(appId, env, clusterName);
    if (namespaces == null || namespaces.size() == 0) {
      throw new BadRequestException("namespaces not exist");
    }

    List<NamespaceBO> namespaceBOs = new LinkedList<>();
    for (NamespaceDTO namespace : namespaces) {

      NamespaceBO namespaceBO;
      try {
        namespaceBO = transformNamespace2BO(env, namespace);
        namespaceBOs.add(namespaceBO);
      } catch (Exception e) {
        logger.error("parse namespace error. app id:{}, env:{}, clusterName:{}, namespace:{}",
            appId, env, clusterName, namespace.getNamespaceName(), e);
        throw e;
      }
    }

    return namespaceBOs;
  }

  public List<NamespaceDTO> findNamespaces(String appId, Env env, String clusterName) {
    return namespaceAPI.findNamespaceByCluster(appId, env, clusterName);
  }

  public List<NamespaceDTO> getPublicAppNamespaceAllNamespaces(Env env, String publicNamespaceName,
      int page,
      int size) {
    return namespaceAPI.getPublicAppNamespaceAllNamespaces(env, publicNamespaceName, page, size);
  }

  public NamespaceBO loadNamespaceBO(String appId, Env env, String clusterName,
      String namespaceName) {
    NamespaceDTO namespace = namespaceAPI.loadNamespace(appId, env, clusterName, namespaceName);
    if (namespace == null) {
      throw new BadRequestException("namespaces not exist");
    }
    return transformNamespace2BO(env, namespace);
  }

  public boolean namespaceHasInstances(String appId, Env env, String clusterName,
      String namespaceName) {
    return instanceService.getInstanceCountByNamepsace(appId, env, clusterName, namespaceName) > 0;
  }

  public boolean publicAppNamespaceHasAssociatedNamespace(String publicNamespaceName, Env env) {
    return namespaceAPI.countPublicAppNamespaceAssociatedNamespaces(env, publicNamespaceName) > 0;
  }

  public NamespaceBO findPublicNamespaceForAssociatedNamespace(Env env, String appId,
      String clusterName, String namespaceName) {
    NamespaceDTO namespace =
        namespaceAPI
            .findPublicNamespaceForAssociatedNamespace(env, appId, clusterName, namespaceName);

    return transformNamespace2BO(env, namespace);
  }

  public Map<String, Map<String, Boolean>> getNamespacesPublishInfo(String appId) {
    Map<String, Map<String, Boolean>> result = Maps.newHashMap();

    Set<Env> envs = portalConfig.publishTipsSupportedEnvs();
    for (Env env : envs) {
      if (portalSettings.isEnvActive(env)) {
        result.put(env.toString(), namespaceAPI.getNamespacePublishInfo(env, appId));
      }
    }

    return result;
  }

  private NamespaceBO transformNamespace2BO(Env env, NamespaceDTO namespace) {
    NamespaceBO namespaceBO = new NamespaceBO();
    namespaceBO.setBaseInfo(namespace);

    String appId = namespace.getAppId();
    String clusterName = namespace.getClusterName();
    String namespaceName = namespace.getNamespaceName();

    fillAppNamespaceProperties(namespaceBO);

    List<ItemBO> itemBOs = new LinkedList<>();
    namespaceBO.setItems(itemBOs);

    //latest Release
    ReleaseDTO latestRelease;
    Map<String, String> releaseItems = new HashMap<>();
    latestRelease = releaseService.loadLatestRelease(appId, env, clusterName, namespaceName);
    if (latestRelease != null) {
      releaseItems = gson.fromJson(latestRelease.getConfigurations(), GsonType.CONFIG);
    }

    //not Release config items
    List<ItemDTO> items = itemService.findItems(appId, env, clusterName, namespaceName);
    int modifiedItemCnt = 0;
    for (ItemDTO itemDTO : items) {

      ItemBO itemBO = transformItem2BO(itemDTO, releaseItems);

      if (itemBO.isModified()) {
        modifiedItemCnt++;
      }

      itemBOs.add(itemBO);
    }

    //deleted items
    List<ItemBO> deletedItems = parseDeletedItems(items, releaseItems);
    itemBOs.addAll(deletedItems);
    modifiedItemCnt += deletedItems.size();

    namespaceBO.setItemModifiedCnt(modifiedItemCnt);

    return namespaceBO;
  }

  private void fillAppNamespaceProperties(NamespaceBO namespace) {

    NamespaceDTO namespaceDTO = namespace.getBaseInfo();
    //先从当前appId下面找,包含私有的和公共的
    AppNamespace appNamespace =
        appNamespaceService
            .findByAppIdAndName(namespaceDTO.getAppId(), namespaceDTO.getNamespaceName());
    //再从公共的app namespace里面找
    if (appNamespace == null) {
      appNamespace = appNamespaceService.findPublicAppNamespace(namespaceDTO.getNamespaceName());
    }

    String format;
    boolean isPublic;
    if (appNamespace == null) {
      //dirty data
      format = ConfigFileFormat.Properties.getValue();
      isPublic = true; // set to true, because public namespace allowed to delete by user
    } else {
      format = appNamespace.getFormat();
      isPublic = appNamespace.isPublic();
      namespace.setParentAppId(appNamespace.getAppId());
      namespace.setComment(appNamespace.getComment());
    }
    namespace.setFormat(format);
    namespace.setPublic(isPublic);
  }

  private List<ItemBO> parseDeletedItems(List<ItemDTO> newItems, Map<String, String> releaseItems) {
    Map<String, ItemDTO> newItemMap = BeanUtils.mapByKey("key", newItems);

    List<ItemBO> deletedItems = new LinkedList<>();
    for (Map.Entry<String, String> entry : releaseItems.entrySet()) {
      String key = entry.getKey();
      if (newItemMap.get(key) == null) {
        ItemBO deletedItem = new ItemBO();

        deletedItem.setDeleted(true);
        ItemDTO deletedItemDto = new ItemDTO();
        deletedItemDto.setKey(key);
        String oldValue = entry.getValue();
        deletedItem.setItem(deletedItemDto);

        deletedItemDto.setValue(oldValue);
        deletedItem.setModified(true);
        deletedItem.setOldValue(oldValue);
        deletedItem.setNewValue("");
        deletedItems.add(deletedItem);
      }
    }
    return deletedItems;
  }

  private ItemBO transformItem2BO(ItemDTO itemDTO, Map<String, String> releaseItems) {
    String key = itemDTO.getKey();
    ItemBO itemBO = new ItemBO();
    itemBO.setItem(itemDTO);
    String newValue = itemDTO.getValue();
    String oldValue = releaseItems.get(key);
    //new item or modified
    if (!StringUtils.isEmpty(key) && (oldValue == null || !newValue.equals(oldValue))) {
      itemBO.setModified(true);
      itemBO.setOldValue(oldValue == null ? "" : oldValue);
      itemBO.setNewValue(newValue);
    }
    return itemBO;
  }

  public void assignNamespaceRoleToOperator(String appId, String namespaceName, String operator) {
    //default assign modify、release namespace role to namespace creator

    rolePermissionService
        .assignRoleToUsers(
            RoleUtils.buildNamespaceRoleName(appId, namespaceName, RoleType.MODIFY_NAMESPACE),
            Sets.newHashSet(operator), operator);
    rolePermissionService
        .assignRoleToUsers(
            RoleUtils.buildNamespaceRoleName(appId, namespaceName, RoleType.RELEASE_NAMESPACE),
            Sets.newHashSet(operator), operator);
  }
}
src/main/java/com/ctrip/framework/apollo/openapi/v1/controller/NamespaceController.java:59:  public OpenAppNamespaceDTO createNamespace(@PathVariable String appId,
src/main/java/com/ctrip/framework/apollo/portal/api/AdminServiceAPI.java:97:    public NamespaceDTO createNamespace(Env env, NamespaceDTO namespace) {
src/main/java/com/ctrip/framework/apollo/portal/service/NamespaceService.java:79:  public NamespaceDTO createNamespace(Env env, NamespaceDTO namespace) {
src/main/java/com/ctrip/framework/apollo/portal/service/NamespaceService.java:84:    NamespaceDTO createdNamespace = namespaceAPI.createNamespace(env, namespace);
src/main/java/com/ctrip/framework/apollo/portal/controller/NamespaceController.java:125:  public ResponseEntity<Void> createNamespace(@PathVariable String appId,
src/main/java/com/ctrip/framework/apollo/portal/controller/NamespaceController.java:142:        namespaceService.createNamespace(Env.valueOf(model.getEnv()), namespace);
src/main/resources/static/scripts/services/NamespaceService.js:8:        createNamespace: {
src/main/resources/static/scripts/services/NamespaceService.js:51:    function createNamespace(appId, namespaceCreationModel) {
src/main/resources/static/scripts/services/NamespaceService.js:53:        namespace_source.createNamespace({
src/main/resources/static/scripts/services/NamespaceService.js:158:        createNamespace: createNamespace,
src/main/resources/static/scripts/controller/NamespaceController.js:73:                                 $scope.createNamespace = function () {
src/main/resources/static/scripts/controller/NamespaceController.js:103:                                         NamespaceService.createNamespace($scope.appId, namespaceCreationModels)

~~~

#### 6. bash

~~~
cd /testbed/apollo-portal; cat src/main/java/com/ctrip/framework/apollo/openapi/v1/controller/NamespaceController.java src/main/java/com/ctrip/framework/apollo/portal/listener/CreationListener.java; cat src/main/resources/static/scripts/controller/NamespaceController.js; git log --oneline -8 -- src/main/java/com/ctrip/framework/apollo/portal/service/AppNamespaceService.java src/test/java/com/ctrip/framework/apollo/portal/service/AppNamespaceServiceTest.java
~~~

**Result 6**

~~~
exit code 0, 0.2s
package com.ctrip.framework.apollo.openapi.v1.controller;


import com.ctrip.framework.apollo.common.dto.NamespaceDTO;
import com.ctrip.framework.apollo.common.dto.NamespaceLockDTO;
import com.ctrip.framework.apollo.common.entity.AppNamespace;
import com.ctrip.framework.apollo.common.exception.BadRequestException;
import com.ctrip.framework.apollo.common.utils.InputValidator;
import com.ctrip.framework.apollo.common.utils.RequestPrecondition;
import com.ctrip.framework.apollo.core.enums.ConfigFileFormat;
import com.ctrip.framework.apollo.core.enums.Env;
import com.ctrip.framework.apollo.openapi.dto.OpenAppNamespaceDTO;
import com.ctrip.framework.apollo.openapi.dto.OpenNamespaceDTO;
import com.ctrip.framework.apollo.openapi.dto.OpenNamespaceLockDTO;
import com.ctrip.framework.apollo.openapi.util.OpenApiBeanUtils;
import com.ctrip.framework.apollo.portal.entity.bo.NamespaceBO;
import com.ctrip.framework.apollo.portal.listener.AppNamespaceCreationEvent;
import com.ctrip.framework.apollo.portal.service.AppNamespaceService;
import com.ctrip.framework.apollo.portal.service.NamespaceLockService;
import com.ctrip.framework.apollo.portal.service.NamespaceService;
import com.ctrip.framework.apollo.portal.spi.UserService;
import org.springframework.context.ApplicationEventPublisher;
import org.springframework.security.access.prepost.PreAuthorize;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.PathVariable;
import org.springframework.web.bind.annotation.PostMapping;
import org.springframework.web.bind.annotation.RequestBody;
import org.springframework.web.bind.annotation.RestController;

import javax.servlet.http.HttpServletRequest;
import java.util.List;
import java.util.Objects;

@RestController("openapiNamespaceController")
public class NamespaceController {

  private final NamespaceLockService namespaceLockService;
  private final NamespaceService namespaceService;
  private final AppNamespaceService appNamespaceService;
  private final ApplicationEventPublisher publisher;
  private final UserService userService;

  public NamespaceController(
      final NamespaceLockService namespaceLockService,
      final NamespaceService namespaceService,
      final AppNamespaceService appNamespaceService,
      final ApplicationEventPublisher publisher,
      final UserService userService) {
    this.namespaceLockService = namespaceLockService;
    this.namespaceService = namespaceService;
    this.appNamespaceService = appNamespaceService;
    this.publisher = publisher;
    this.userService = userService;
  }


  @PreAuthorize(value = "@consumerPermissionValidator.hasCreateNamespacePermission(#request, #appId)")
  @PostMapping(value = "/openapi/v1/apps/{appId}/appnamespaces")
  public OpenAppNamespaceDTO createNamespace(@PathVariable String appId,
                                             @RequestBody OpenAppNamespaceDTO appNamespaceDTO,
                                             HttpServletRequest request) {

    if (!Objects.equals(appId, appNamespaceDTO.getAppId())) {
      throw new BadRequestException(String.format("AppId not equal. AppId in path = %s, AppId in payload = %s", appId,
                                                  appNamespaceDTO.getAppId()));
    }
    RequestPrecondition.checkArgumentsNotEmpty(appNamespaceDTO.getAppId(), appNamespaceDTO.getName(),
                                               appNamespaceDTO.getFormat(), appNamespaceDTO.getDataChangeCreatedBy());

    if (!InputValidator.isValidAppNamespace(appNamespaceDTO.getName())) {
      throw new BadRequestException(String.format("Namespace格式错误: %s",
                                                  InputValidator.INVALID_CLUSTER_NAMESPACE_MESSAGE + " & "
                                                  + InputValidator.INVALID_NAMESPACE_NAMESPACE_MESSAGE));
    }

    if (!ConfigFileFormat.isValidFormat(appNamespaceDTO.getFormat())) {
      throw new BadRequestException(String.format("Invalid namespace format. format = %s", appNamespaceDTO.getFormat()));
    }

    String operator = appNamespaceDTO.getDataChangeCreatedBy();
    if (userService.findByUserId(operator) == null) {
      throw new BadRequestException(String.format("Illegal user. user = %s", operator));
    }

    AppNamespace appNamespace = OpenApiBeanUtils.transformToAppNamespace(appNamespaceDTO);
    AppNamespace createdAppNamespace = appNamespaceService.createAppNamespaceInLocal(appNamespace, appNamespaceDTO.isAppendNamespacePrefix());

    publisher.publishEvent(new AppNamespaceCreationEvent(createdAppNamespace));

    return OpenApiBeanUtils.transformToOpenAppNamespaceDTO(createdAppNamespace);
  }

  @GetMapping(value = "/openapi/v1/envs/{env}/apps/{appId}/clusters/{clusterName}/namespaces")
  public List<OpenNamespaceDTO> findNamespaces(@PathVariable String appId, @PathVariable String env,
                                               @PathVariable String clusterName) {

    return OpenApiBeanUtils
        .batchTransformFromNamespaceBOs(namespaceService.findNamespaceBOs(appId, Env
            .fromString(env), clusterName));
  }

  @GetMapping(value = "/openapi/v1/envs/{env}/apps/{appId}/clusters/{clusterName}/namespaces/{namespaceName:.+}")
  public OpenNamespaceDTO loadNamespace(@PathVariable String appId, @PathVariable String env,
                                        @PathVariable String clusterName, @PathVariable String
                                            namespaceName) {
    NamespaceBO namespaceBO = namespaceService.loadNamespaceBO(appId, Env.fromString
        (env), clusterName, namespaceName);
    if (namespaceBO == null) {
      return null;
    }
    return OpenApiBeanUtils.transformFromNamespaceBO(namespaceBO);
  }

  @GetMapping(value = "/openapi/v1/envs/{env}/apps/{appId}/clusters/{clusterName}/namespaces/{namespaceName}/lock")
  public OpenNamespaceLockDTO getNamespaceLock(@PathVariable String appId, @PathVariable String env,

...[3236 characters omitted]...
                                 PermissionService, CommonService) {

                                 var params = AppUtil.parseParams($location.$$url);
                                 $scope.appId = params.appid;
                                 $scope.type = 'link';

                                 $scope.step = 1;

                                 $scope.submitBtnDisabled = false;
                                 $scope.appendNamespacePrefix = true;

                                 PermissionService.has_root_permission().then(function (result) {
                                     $scope.hasRootPermission = result.hasPermission;
                                 });

                                 CommonService.getPageSetting().then(function (setting) {
                                    $scope.pageSetting = setting;
                                 });

                                 NamespaceService.find_public_namespaces().then(function (result) {
                                     var publicNamespaces = [];
                                     result.forEach(function (item) {
                                         var namespace = {};
                                         namespace.id = item.name;
                                         namespace.text = item.name;
                                         publicNamespaces.push(namespace);
                                     });
                                     $('#namespaces').select2({
                                                                  placeholder: '请选择Namespace',
                                                                  width: '100%',
                                                                  data: publicNamespaces
                                                              });
                                     $(".apollo-container").removeClass("hidden");
                                 }, function (result) {
                                     toastr.error(AppUtil.errorMsg(result), "load public namespace error");
                                 });

                                 AppService.load($scope.appId).then(function (result) {
                                     $scope.appBaseInfo = result;
                                     $scope.appBaseInfo.namespacePrefix = result.orgId + '.';
                                 }, function (result) {
                                     toastr.error(AppUtil.errorMsg(result), "加载App信息出错");
                                 });

                                 $scope.appNamespace = {
                                     appId: $scope.appId,
                                     name: '',
                                     comment: '',
                                     isPublic: true,
                                     format: 'properties'
                                 };

                                 $scope.switchNSType = function (type) {
                                     $scope.appNamespace.isPublic = type;
                                 };

                                 $scope.concatNamespace = function () {
                                     if (!$scope.appBaseInfo) {
                                         return '';
                                     }
                                     return $scope.appBaseInfo.namespacePrefix +
                                            ($scope.appNamespace.name ? $scope.appNamespace.name : '');
                                 };

                                 var selectedClusters = [];
                                 $scope.collectSelectedClusters = function (data) {
                                     selectedClusters = data;
                                 };
                                 $scope.createNamespace = function () {
                                     if ($scope.type == 'link') {
                                         if (selectedClusters.length == 0) {
                                             toastr.warning("请选择集群");
                                             return;
                                         }

                                         if ($scope.namespaceType == 1) {
                                             var selectedNamespaceName = $('#namespaces').select2('data')[0].id;
                                             if (!selectedNamespaceName) {
                                                 toastr.warning("请选择Namespace");
                                                 return;
                                             }

                                             $scope.namespaceName = selectedNamespaceName;
                                         }

                                         var namespaceCreationModels = [];
                                         selectedClusters.forEach(function (cluster) {
                                             namespaceCreationModels.push({
                                                                              env: cluster.env,
                                                                              namespace: {
                                                                                  appId: $scope.appId,
                                                                                  clusterName: cluster.clusterName,
                                                                                  namespaceName: $scope.namespaceName
                                                                              }
                                                                          });
                                         });

                                         $scope.submitBtnDisabled = true;
                                         NamespaceService.createNamespace($scope.appId, namespaceCreationModels)
                                             .then(function (result) {
                                                 toastr.success("创建成功");
                                                 $scope.step = 2;
                                                 setInterval(function () {
                                                     $scope.submitBtnDisabled = false;
                                                     $window.location.href =
                                                         '/namespace/role.html?#appid=' + $scope.appId
                                                         + "&namespaceName=" + $scope.namespaceName;
                                                 }, 1000);
                                             }, function (result) {
                                                 $scope.submitBtnDisabled = false;
                                                 toastr.error(AppUtil.errorMsg(result));
                                             });
                                     } else {

                                         var namespaceNameLength = $scope.concatNamespace().length;
                                         if (namespaceNameLength > 32) {
                                             toastr.error("namespace名称不能大于32个字符. 部门前缀"
                                                          + (namespaceNameLength - $scope.appNamespace.name.length)
                                                          + "个字符, 名称" + $scope.appNamespace.name.length + "个字符"
                                             );
                                             return;
                                         }

                                         $scope.submitBtnDisabled = true;
                                         //only append namespace prefix for public app namespace
                                         var appendNamespacePrefix = $scope.appNamespace.isPublic ? $scope.appendNamespacePrefix : false;
                                         NamespaceService.createAppNamespace($scope.appId, $scope.appNamespace, appendNamespacePrefix).then(
                                             function (result) {
                                                 $scope.step = 2;
                                                 setTimeout(function () {
                                                     $scope.submitBtnDisabled = false;
                                                     $window.location.href =
                                                         "/namespace/role.html?#/appid=" + $scope.appId
                                                         + "&namespaceName=" + result.name;
                                                 }, 1000);
                                             }, function (result) {
                                                 $scope.submitBtnDisabled = false;
                                                 toastr.error(AppUtil.errorMsg(result), "创建失败");
                                             });
                                     }

                                 };

                                 $scope.namespaceType = 1;
                                 $scope.selectNamespaceType = function (type) {
                                     $scope.namespaceType = type;
                                 };

                                 $scope.back = function () {
                                     $window.location.href = '/config.html?#appid=' + $scope.appId;
                                 };

                                 $scope.switchType = function (type) {
                                     $scope.type = type;
                                 };
                             }]);

d9275527 enhancement: use constructor injection instead of field injection (#1839)
e4572e13 allow users to create missing private namespaces
b949afac allow public namespace created with no org prefix
c4dc744b bug fix
cefdda6d 实现了权限精确到环境
d1db52ab add delete app namespace api
2d9ece83 refactor a little bit
e25fe0ce feat:添加Apollo-Portal项目删除接口.

~~~

**Solver note**

~~~
The clash check for private namespaces in `createAppNamespaceInLocal` is weaker than the public one, which explains the bug. I'm writing tests first and checking whether the UI text or docs describe the rule.


~~~

#### 7. edit

~~~
{
 "path": "/testbed/apollo-portal/src/test/java/com/ctrip/framework/apollo/portal/service/AppNamespaceServiceTest.java",
 "old": "  private AppNamespace assmbleBaseAppNamespace() {",
 "new": "  @Test\n  @Sql(scripts = \"/sql/appnamespaceservice/init-appnamespace.sql\", executionPhase = Sql.ExecutionPhase.BEFORE_TEST_METHOD)\n  @Sql(scripts = \"/sql/cleanup.sql\", executionPhase = Sql.ExecutionPhase.AFTER_TEST_METHOD)\n  public void testCreatePrivateAppNamespaceExistedAsPublicInAnotherApp() {\n    AppNamespace appNamespace = assmbleBaseAppNamespace();\n    appNamespace.setPublic(false);\n    appNamespace.setName(\"SCC.song0711-03\");\n    appNamespace.setFormat(ConfigFileFormat.Properties.getValue());\n\n    assertCreationRejectedAsPublicExisted(appNamespace, \"SCC.song0711-03\", \"song0711-01\");\n    Assert.assertNull(appNamespaceService.findByAppIdAndName(\"1000\", \"SCC.song0711-03\"));\n  }\n\n  @Test\n  @Sql(scripts = \"/sql/appnamespaceservice/init-appnamespace.sql\", executionPhase = Sql.ExecutionPhase.BEFORE_TEST_METHOD)\n  @Sql(scripts = \"/sql/cleanup.sql\", executionPhase = Sql.ExecutionPhase.AFTER_TEST_METHOD)\n  public void testCreatePrivateAppNamespaceWithFormatSuffixExistedAsPublicInAnotherApp() {\n    AppNamespace appNamespace = assmbleBaseAppNamespace();\n    appNamespace.setPublic(false);\n    appNamespace.setName(\"FX.old\");\n\n    assertCreationRejectedAsPublicExisted(appNamespace, \"FX.old.xml\", \"100003173\");\n  }\n\n  @Test\n  @Sql(scripts = \"/sql/appnamespaceservice/init-appnamespace.sql\", executionPhase = Sql.ExecutionPhase.BEFORE_TEST_METHOD)\n  @Sql(scripts = \"/sql/cleanup.sql\", executionPhase = Sql.ExecutionPhase.AFTER_TEST_METHOD)\n  public void testCreatePrivateAppNamespaceExistedAsPublicInSameApp() {\n    AppNamespace appNamespace = assmbleBaseAppNamespace();\n    appNamespace.setPublic(true);\n    appNamespace.setName(\"dubbo\");\n    appNamespace.setFormat(ConfigFileFormat.Properties.getValue());\n    appNamespaceService.createAppNamespaceInLocal(appNamespace, false);\n\n    AppNamespace privateAppNamespace = assmbleBaseAppNamespace();\n    privateAppNamespace.setPublic(false);\n    privateAppNamespace.setName(\"dubbo\");\n    privateAppNamespace.setFormat(ConfigFileFormat.Properties.getValue());\n\n    assertCreationRejectedAsPublicExisted(privateAppNamespace, \"dubbo\", \"1000\");\n    Assert.assertTrue(appNamespaceService.findByAppIdAndName(\"1000\", \"dubbo\").isPublic());\n  }\n\n  @Test\n  @Sql(scripts = \"/sql/appnamespaceservice/init-appnamespace.sql\", executionPhase = Sql.ExecutionPhase.BEFORE_TEST_METHOD)\n  @Sql(scripts = \"/sql/cleanup.sql\", executionPhase = Sql.ExecutionPhase.AFTER_TEST_METHOD)\n  public void testCreatePrivateAppNamespaceExistedAsPrivateInAnotherApp() {\n    AppNamespace appNamespace = assmbleBaseAppNamespace();\n    appNamespace.setPublic(false);\n    appNamespace.setName(\"TFF.song0711-02\");\n    appNamespace.setFormat(ConfigFileFormat.Properties.getValue());\n\n    appNamespaceService.createAppNamespaceInLocal(appNamespace);\n\n    AppNamespace createdAppNamespace = appNamespaceService.findByAppIdAndName(\"1000\", \"TFF.song0711-02\");\n\n    Assert.assertNotNull(createdAppNamespace);\n    Assert.assertFalse(createdAppNamespace.isPublic());\n  }\n\n  @Test(expected = BadRequestException.class)\n  @Sql(scripts = \"/sql/appnamespaceservice/init-appnamespace.sql\", executionPhase = Sql.ExecutionPhase.BEFORE_TEST_METHOD)\n  @Sql(scripts = \"/sql/cleanup.sql\", executionPhase = Sql.ExecutionPhase.AFTER_TEST_METHOD)\n  public void testCreatePublicAppNamespaceExistedAsPrivate() {\n    AppNamespace appNamespace = assmbleBaseAppNamespace();\n    appNamespace.setPublic(true);\n    appNamespace.setName(\"TFF.song0711-02\");\n    appNamespace.setFormat(ConfigFileFormat.Properties.getValue());\n\n    appNamespaceService.createAppNamespaceInLocal(appNamespace, false);\n  }\n\n  @Test\n  @Sql(scripts = \"/sql/appnamespaceservice/init-appnamespace.sql\", executionPhase = Sql.ExecutionPhase.BEFORE_TEST_METHOD)\n  @Sql(scripts = \"/sql/cleanup.sql\", executionPhase = Sql.ExecutionPhase.AFTER_TEST_METHOD)\n  public void testCreateDefaultAppNamespaceExistedAsPublicInAnotherApp() {\n    appNamespaceService.createDefaultAppNamespace(APP);\n\n    Assert.assertNotNull(appNamespaceService.findByAppIdAndName(APP, ConfigConsts.NAMESPACE_APPLICATION));\n  }\n\n  private void assertCreationRejectedAsPublicExisted(AppNamespace appNamespace, String namespaceName,\n      String publicAppId) {\n    try {\n      appNamespaceService.createAppNamespaceInLocal(appNamespace);\n    } catch (BadRequestException e) {\n      Assert.assertEquals(\n          \"Public AppNamespace \" + namespaceName + \" already exists in appId: \" + publicAppId + \"!\",\n          e.getMessage());\n      return;\n    }\n    Assert.fail(\"private app namespace should not have the same name as a public one\");\n  }\n\n  private AppNamespace assmbleBaseAppNamespace() {"
}
~~~

**Result 7**

~~~
Edited /testbed/apollo-portal/src/test/java/com/ctrip/framework/apollo/portal/service/AppNamespaceServiceTest.java (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 8. bash

~~~
{
 "command": "cd /testbed; (mvn -o -q -pl apollo-portal -am -DfailIfNoTests=false -Dtest=AppNamespaceServiceTest test 2>&1 | grep -v DEBUG | tail -50); grep -rnE \"同名|重名|覆盖\" --include=*.html --include=*.md --include=*.js . | grep -v vendor | cut -c1-250 | head; cat apollo-portal/src/main/resources/static/namespace.html | sed -n 90,240p",
 "timeout_s": 900
}
~~~

**Result 8**

~~~
exit code 0, 24.2s
	at com.ctrip.framework.apollo.portal.api.AdminServiceAPI$HealthAPI.health(AdminServiceAPI.java:43)
	at com.ctrip.framework.apollo.portal.component.PortalSettings$HealthCheckTask.isUp(PortalSettings.java:126)
	at com.ctrip.framework.apollo.portal.component.PortalSettings$HealthCheckTask.run(PortalSettings.java:102)
	at java.util.concurrent.Executors$RunnableAdapter.call(Executors.java:511)
	at java.util.concurrent.FutureTask.runAndReset(FutureTask.java:308)
	at java.util.concurrent.ScheduledThreadPoolExecutor$ScheduledFutureTask.access$301(ScheduledThreadPoolExecutor.java:180)
	at java.util.concurrent.ScheduledThreadPoolExecutor$ScheduledFutureTask.run(ScheduledThreadPoolExecutor.java:294)
	at java.util.concurrent.ThreadPoolExecutor.runWorker(ThreadPoolExecutor.java:1149)
	at java.util.concurrent.ThreadPoolExecutor$Worker.run(ThreadPoolExecutor.java:624)
	at java.lang.Thread.run(Thread.java:750)
[ERROR] com.ctrip.framework.apollo.portal.component.PortalSettings - Env health check failed for 1 times which less than down threshold. down threshold:2, env: LOCAL, meta server address: http://localhost:8080
Tests run: 16, Failures: 3, Errors: 0, Skipped: 0, Time elapsed: 11.908 sec <<< FAILURE! - in com.ctrip.framework.apollo.portal.service.AppNamespaceServiceTest
testCreatePrivateAppNamespaceWithFormatSuffixExistedAsPublicInAnotherApp(com.ctrip.framework.apollo.portal.service.AppNamespaceServiceTest)  Time elapsed: 0.051 sec  <<< FAILURE!
java.lang.AssertionError: private app namespace should not have the same name as a public one
	at com.ctrip.framework.apollo.portal.service.AppNamespaceServiceTest.assertCreationRejectedAsPublicExisted(AppNamespaceServiceTest.java:238)
	at com.ctrip.framework.apollo.portal.service.AppNamespaceServiceTest.testCreatePrivateAppNamespaceWithFormatSuffixExistedAsPublicInAnotherApp(AppNamespaceServiceTest.java:168)

testCreatePrivateAppNamespaceExistedAsPublicInAnotherApp(com.ctrip.framework.apollo.portal.service.AppNamespaceServiceTest)  Time elapsed: 0.024 sec  <<< FAILURE!
java.lang.AssertionError: private app namespace should not have the same name as a public one
	at com.ctrip.framework.apollo.portal.service.AppNamespaceServiceTest.assertCreationRejectedAsPublicExisted(AppNamespaceServiceTest.java:238)
	at com.ctrip.framework.apollo.portal.service.AppNamespaceServiceTest.testCreatePrivateAppNamespaceExistedAsPublicInAnotherApp(AppNamespaceServiceTest.java:156)

testCreatePrivateAppNamespaceExistedAsPublicInSameApp(com.ctrip.framework.apollo.portal.service.AppNamespaceServiceTest)  Time elapsed: 0.036 sec  <<< FAILURE!
org.junit.ComparisonFailure: expected:<P[ublic AppNamespace dubbo already exists in appId: 1000]!> but was:<P[rivate AppNamespace dubbo already exists]!>
	at com.ctrip.framework.apollo.portal.service.AppNamespaceServiceTest.assertCreationRejectedAsPublicExisted(AppNamespaceServiceTest.java:233)
	at com.ctrip.framework.apollo.portal.service.AppNamespaceServiceTest.testCreatePrivateAppNamespaceExistedAsPublicInSameApp(AppNamespaceServiceTest.java:186)


Results :

Failed tests:
  AppNamespaceServiceTest.testCreatePrivateAppNamespaceExistedAsPublicInAnotherApp:156->assertCreationRejectedAsPublicExisted:238 private app namespace should not have the same name as a public one
  AppNamespaceServiceTest.testCreatePrivateAppNamespaceExistedAsPublicInSameApp:186->assertCreationRejectedAsPublicExisted:233 expected:<P[ublic AppNamespace dubbo already exists in appId: 1000]!> but was:<P[rivate AppNamespace dubbo already exists]!>
  AppNamespaceServiceTest.testCreatePrivateAppNamespaceWithFormatSuffixExistedAsPublicInAnotherApp:168->assertCreationRejectedAsPublicExisted:238 private app namespace should not have the same name as a public one

Tests run: 16, Failures: 3, Errors: 0, Skipped: 0

[ERROR] Failed to execute goal org.apache.maven.plugins:maven-surefire-plugin:2.19.1:test (default-test) on project apollo-portal: There are test failures.
[ERROR]
[ERROR] Please refer to /testbed/apollo-portal/target/surefire-reports for the individual test results.
[ERROR] -> [Help 1]
[ERROR]
[ERROR] To see the full stack trace of the errors, re-run Maven with the -e switch.
[ERROR] Re-run Maven using the -X switch to enable full debug logging.
[ERROR]
[ERROR] For more information about the errors and possible solutions, please read the following articles:
[ERROR] [Help 1] http://cwiki.apache.org/confluence/display/MAVEN/MojoFailureException
[ERROR]
[ERROR] After correcting the problems, you can resume the build with the command
[ERROR]   mvn <args> -rf :apollo-portal
./apollo-portal/src/main/resources/static/views/component/namespace-panel-master-tab.html:313:                                覆盖的配置
./apollo-portal/src/main/resources/static/views/component/namespace-panel-master-tab.html:418:                        <h5>无覆盖的配置</h5>
./apollo-portal/src/main/resources/static/views/component/namespace-panel-master-tab.html:529:                                             title="覆盖此配置"
./apollo-portal/src/main/resources/static/views/component/namespace-panel-master-tab.html:613:                                    <img src="img/gray.png" data-tooltip="tooltip" data-placement="bottom" title="覆盖此配置"
./apollo-portal/src/main/resources/static/views/component/namespace-panel-header.html:14:                          title="namespace({{namespace.baseInfo.namespaceName}})的配置将会覆盖公共namespace的配置, 且合并之后的配置只能被A
./apollo-portal/src/main/resources/static/server_config.html:24:                    <small>（维护ApolloPortalDB.ServerConfig表数据，如果已存在配置项则会覆盖，否则会创建配置项。配置更新后，一分钟后自动生效）
./apollo-portal/src/main/resources/static/namespace.html:44:                            <li>应用可以通过关联公共namespace来覆盖公共Namespace的配置</li>
./apollo-portal/src/main/resources/static/namespace.html:45:                            <li>如果应用不需要覆盖公共Namespace的配置，那么无需关联公共Namespace</li>
./apollo-portal/src/main/resources/static/namespace.html:52:                            <li>如果其它应用需要覆盖公共部分的配置，可以在其它应用那里关联公共Namespace，然后在关联的Namespace里面配置需要覆盖�
./apollo-portal/src/main/resources/static/namespace.html:53:                            <li>如果其它应用不需要覆盖公共部分的配置，那么就不需要在其它应用那里关联公共Namespace</li>
                                                           apollo-select="collectSelectedClusters"></apolloclusterselector>
                                </div>
                            </div>
                        </div>
                        <div class="form-group" ng-show="type == 'create'">
                            <label class="col-sm-3 control-label">
                                <apollorequiredfield></apollorequiredfield>
                                名称</label>
                            <div class="col-sm-5" valdr-form-group>
                                <div ng-class="{'input-group':appNamespace.isPublic && appendNamespacePrefix}">
                                    <span class="input-group-addon" ng-show="appNamespace.isPublic && appendNamespacePrefix"
                                          ng-bind="appBaseInfo.namespacePrefix"></span>
                                    <input type="text" name="namespaceName" class="form-control"
                                           ng-model="appNamespace.name">
                                </div>
                            </div>

                            <!--public namespace can only be properties -->
                            <div class="col-sm-2" ng-show="!appNamespace.isPublic">
                                <select class="form-control" name="format" ng-model="appNamespace.format">
                                    <option value="properties">properties</option>
                                    <option value="xml">xml</option>
                                    <option value="json">json</option>
                                    <option value="yml">yml</option>
                                    <option value="yaml">yaml</option>
                                </select>
                            </div>

                            &nbsp;&nbsp;
                            <span ng-show="appNamespace.isPublic && appendNamespacePrefix" ng-bind="concatNamespace()"
                                  style="line-height: 34px;"></span>
                        </div>

                        <div class="form-group" ng-show="type == 'create' && appNamespace.isPublic">
                            <label class="col-sm-3 control-label">
                                自动添加部门前缀
                            </label>
                            <div class="col-sm-6" valdr-form-group>
                                <div>
                                    <label class="checkbox-inline">
                                        <input type="checkbox" ng-model="appendNamespacePrefix" />
                                        {{appBaseInfo.namespacePrefix}}
                                    </label>
                                </div>
                                <small>(公共Namespace的名称需要全局唯一，添加部门前缀有助于保证全局唯一性)</small>
                            </div>
                        </div>

                        <div class="form-group" ng-show="type == 'create' && (pageSetting.canAppAdminCreatePrivateNamespace || hasRootPermission)">
                            <label class="col-sm-3 control-label">
                                <apollorequiredfield></apollorequiredfield>
                                类型</label>
                            <div class="col-sm-4" valdr-form-group>
                                <label class="radio-inline">
                                    <input type="radio" name="namespaceType" value="true" ng-value="true"
                                           ng-model="appNamespace.isPublic"> public
                                </label>
                                <label class="radio-inline">
                                    <input type="radio" name="namespaceType" value="false" ng-value="false"
                                           ng-model="appNamespace.isPublic"> private
                                </label>
                            </div>
                        </div>
                        <div class="form-group" ng-show="type == 'create'" valdr-form-group>
                            <label class="col-sm-3 control-label">备注</label>
                            <div class="col-sm-7" valdr-form-group>
                                <textarea class="form-control" rows="3" name="comment"
                                          ng-model="appNamespace.comment"></textarea>
                            </div>
                        </div>
                        <div class="form-group" ng-show="type == 'link'">
                            <label class="col-sm-3 control-label">
                                <apollorequiredfield></apollorequiredfield>
                                namespace</label>
                            <div class="col-sm-4" valdr-form-group>
                                <select id="namespaces">
                                    <option></option>
                                </select>
                            </div>
                        </div>

                        <div class="form-group">
                            <div class="col-sm-offset-3 col-sm-10">
                                <button type="submit" class="btn btn-primary"
                                        ng-disabled="(type == 'create' && namespaceForm.$invalid) || submitBtnDisabled">
                                    提交
                                </button>
                            </div>
                        </div>
                    </form>

                    <div class="row text-center" ng-show="step == 2">
                        <img src="img/sync-succ.png" style="height: 100px; width: 100px">
                        <h3>创建成功!</h3>
                    </div>
                </div>
            </div>
        </div>
    </div>
</div>


<div ng-include="'views/common/footer.html'"></div>

<!--angular-->
<script src="vendor/angular/angular.min.js"></script>
<script src="vendor/angular/angular-resource.min.js"></script>
<script src="vendor/angular/angular-toastr-1.4.1.tpls.min.js"></script>
<script src="vendor/angular/loading-bar.min.js"></script>

<!-- jquery.js -->
<script src="vendor/jquery.min.js" type="text/javascript"></script>

<script src="vendor/select2/select2.min.js" type="text/javascript"></script>


<!-- bootstrap.js -->
<script src="vendor/bootstrap/js/bootstrap.min.js" type="text/javascript"></script>

<script src="vendor/valdr/valdr.min.js" type="text/javascript"></script>
<script src="vendor/valdr/valdr-message.min.js" type="text/javascript"></script>

<script type="application/javascript" src="scripts/app.js"></script>
<script type="application/javascript" src="scripts/services/AppService.js"></script>
<script type="application/javascript" src="scripts/services/EnvService.js"></script>
<script type="application/javascript" src="scripts/services/UserService.js"></script>
<script type="application/javascript" src="scripts/services/CommonService.js"></script>
<script type="application/javascript" src="scripts/services/NamespaceService.js"></script>
<script type="application/javascript" src="scripts/services/PermissionService.js"></script>
<script type="application/javascript" src="scripts/AppUtils.js"></script>

<!--directive-->
<script type="application/javascript" src="scripts/directive/directive.js"></script>

<script type="application/javascript" src="scripts/controller/NamespaceController.js"></script>

<script src="scripts/valdr.js" type="text/javascript"></script>

</body>
</html>

~~~

**Solver note**

~~~
The three bug tests fail while the unchanged cases pass, and the UI text says public names must be globally unique. I'm applying the fix next.


~~~

#### 9. edit

~~~
{
 "path": "/testbed/apollo-portal/src/main/java/com/ctrip/framework/apollo/portal/service/AppNamespaceService.java",
 "old": "    // globally uniqueness check\n    if (appNamespace.isPublic()) {\n      checkAppNamespaceGlobalUniqueness(appNamespace);\n    }\n\n    if (!appNamespace.isPublic() &&\n        appNamespaceRepository.findByAppIdAndName(appNamespace.getAppId(), appNamespace.getName()) != null) {\n      throw new BadRequestException(\"Private AppNamespace \" + appNamespace.getName() + \" already exists!\");\n    }\n",
 "new": "    // neither public nor private app namespace could have the same name as an existing public one\n    checkPublicAppNamespaceNotExists(appNamespace.getName());\n\n    if (appNamespace.isPublic()) {\n      // public app namespace should be globally unique, so check the private ones of all apps as well\n      checkPrivateAppNamespaceNotExists(appNamespace.getName());\n    } else if (!isAppNamespaceNameUnique(appNamespace.getAppId(), appNamespace.getName())) {\n      // private app namespace only needs to be unique within the app\n      throw new BadRequestException(\"Private AppNamespace \" + appNamespace.getName() + \" already exists!\");\n    }\n"
}
~~~

**Result 9**

~~~
Edited /testbed/apollo-portal/src/main/java/com/ctrip/framework/apollo/portal/service/AppNamespaceService.java (1 replacement(s)).
~~~

#### 10. edit

~~~
{
 "path": "/testbed/apollo-portal/src/main/java/com/ctrip/framework/apollo/portal/service/AppNamespaceService.java",
 "old": "  private void checkAppNamespaceGlobalUniqueness(AppNamespace appNamespace) {\n    AppNamespace publicAppNamespace = findPublicAppNamespace(appNamespace.getName());\n    if (publicAppNamespace != null) {\n      throw new BadRequestException(\"Public AppNamespace \" + appNamespace.getName() + \" already exists in appId: \" + publicAppNamespace.getAppId() + \"!\");\n    }\n\n    List<AppNamespace> privateAppNamespaces = findAllPrivateAppNamespaces(appNamespace.getName());\n",
 "new": "  private void checkPublicAppNamespaceNotExists(String namespaceName) {\n    AppNamespace publicAppNamespace = findPublicAppNamespace(namespaceName);\n    if (publicAppNamespace != null) {\n      throw new BadRequestException(\"Public AppNamespace \" + namespaceName + \" already exists in appId: \" + publicAppNamespace.getAppId() + \"!\");\n    }\n  }\n\n  private void checkPrivateAppNamespaceNotExists(String namespaceName) {\n    List<AppNamespace> privateAppNamespaces = findAllPrivateAppNamespaces(namespaceName);\n"
}
~~~

**Result 10**

~~~
Edited /testbed/apollo-portal/src/main/java/com/ctrip/framework/apollo/portal/service/AppNamespaceService.java (1 replacement(s)).
~~~

#### 11. edit

~~~
{
 "path": "/testbed/apollo-portal/src/main/java/com/ctrip/framework/apollo/portal/service/AppNamespaceService.java",
 "old": "          \"Public AppNamespace \" + appNamespace.getName() + \" already exists as",
 "new": "          \"Public AppNamespace \" + namespaceName + \" already exists as"
}
~~~

**Result 11**

~~~
Edited /testbed/apollo-portal/src/main/java/com/ctrip/framework/apollo/portal/service/AppNamespaceService.java (1 replacement(s)).
~~~

#### 12. bash

~~~
{
 "command": "cd /testbed; mvn -o -pl apollo-portal -am -DfailIfNoTests=false -Dtest='com.ctrip.framework.apollo.portal.**.*Test,com.ctrip.framework.apollo.openapi.**.*Test' test 2>&1 | grep -E \"Tests run|FAIL|BUILD|ERROR.*java|Tests in error|Test\\.\" | tail -50; git status --short; git diff apollo-portal/src/main",
 "timeout_s": 1200
}
~~~

**Result 12**

~~~
exit code 0, 24.2s
Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.682 sec - in com.ctrip.framework.apollo.openapi.client.ApolloOpenApiClientTest
Tests run: 8, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.117 sec - in com.ctrip.framework.apollo.openapi.client.service.NamespaceOpenApiServiceTest
Tests run: 4, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 sec - in com.ctrip.framework.apollo.openapi.client.service.ReleaseOpenApiServiceTest
Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0 sec - in com.ctrip.framework.apollo.openapi.client.service.AppOpenApiServiceTest
Tests run: 10, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.009 sec - in com.ctrip.framework.apollo.openapi.client.service.ItemOpenApiServiceTest
Tests run: 26, Failures: 0, Errors: 0, Skipped: 0
Tests run: 1, Failures: 0, Errors: 0, Skipped: 1, Time elapsed: 0.533 sec - in com.ctrip.framework.apollo.openapi.v1.controller.NamespaceControllerTest
Tests run: 9, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.216 sec - in com.ctrip.framework.apollo.openapi.service.ConsumerServiceTest
Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 9.815 sec - in com.ctrip.framework.apollo.openapi.service.ConsumerRolePermissionServiceTest
Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.037 sec - in com.ctrip.framework.apollo.openapi.filter.ConsumerAuthenticationFilterTest
Tests run: 5, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.021 sec - in com.ctrip.framework.apollo.openapi.util.ConsumerAuthUtilTest
Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.061 sec - in com.ctrip.framework.apollo.openapi.util.ConsumerAuditUtilTest
Tests run: 13, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.34 sec - in com.ctrip.framework.apollo.portal.spi.defaultImpl.RolePermissionServiceTest
Tests run: 5, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.043 sec - in com.ctrip.framework.apollo.portal.spi.defaultImpl.RoleInitializationServiceTest
Tests run: 6, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.058 sec - in com.ctrip.framework.apollo.portal.spi.ctrip.CtripUserServiceTest
Tests run: 11, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.009 sec - in com.ctrip.framework.apollo.portal.component.txtresolver.PropertyResolverTest
Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 sec - in com.ctrip.framework.apollo.portal.component.txtresolver.FileTextResolverTest
Tests run: 4, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.01 sec - in com.ctrip.framework.apollo.portal.config.ConfigTest
	at com.ctrip.framework.apollo.portal.RetryableRestTemplateTest.testPostSocketTimeoutNotRetry(RetryableRestTemplateTest.java:112)
	at com.ctrip.framework.apollo.portal.RetryableRestTemplateTest.init(RetryableRestTemplateTest.java:53)
	at com.ctrip.framework.apollo.portal.RetryableRestTemplateTest.testAllServerDown(RetryableRestTemplateTest.java:77)
	at com.ctrip.framework.apollo.portal.RetryableRestTemplateTest.init(RetryableRestTemplateTest.java:53)
	at com.ctrip.framework.apollo.portal.RetryableRestTemplateTest.testAllServerDown(RetryableRestTemplateTest.java:77)
	at com.ctrip.framework.apollo.portal.RetryableRestTemplateTest.init(RetryableRestTemplateTest.java:55)
	at com.ctrip.framework.apollo.portal.RetryableRestTemplateTest.testAllServerDown(RetryableRestTemplateTest.java:77)
	at com.ctrip.framework.apollo.portal.RetryableRestTemplateTest.init(RetryableRestTemplateTest.java:57)
	at com.ctrip.framework.apollo.portal.RetryableRestTemplateTest.testOneServerDown(RetryableRestTemplateTest.java:96)
	at com.ctrip.framework.apollo.portal.RetryableRestTemplateTest.init(RetryableRestTemplateTest.java:53)
Tests run: 6, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.01 sec - in com.ctrip.framework.apollo.portal.RetryableRestTemplateTest
Tests run: 10, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.178 sec - in com.ctrip.framework.apollo.portal.service.FavoriteServiceTest
Tests run: 16, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.518 sec - in com.ctrip.framework.apollo.portal.service.AppNamespaceServiceTest
Tests run: 6, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.049 sec - in com.ctrip.framework.apollo.portal.service.NamespaceServiceTest
Tests run: 3, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.018 sec - in com.ctrip.framework.apollo.portal.service.ConfigServiceTest
Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.006 sec - in com.ctrip.framework.apollo.portal.ServiceExceptionTest
Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 sec - in com.ctrip.framework.apollo.portal.util.RoleUtilsTest
Tests run: 104, Failures: 0, Errors: 0, Skipped: 1
[INFO] BUILD SUCCESS
 M apollo-portal/src/main/java/com/ctrip/framework/apollo/portal/service/AppNamespaceService.java
 M apollo-portal/src/test/java/com/ctrip/framework/apollo/portal/service/AppNamespaceServiceTest.java
diff --git a/apollo-portal/src/main/java/com/ctrip/framework/apollo/portal/service/AppNamespaceService.java b/apollo-portal/src/main/java/com/ctrip/framework/apollo/portal/service/AppNamespaceService.java
index e29ed819..b709e962 100644
--- a/apollo-portal/src/main/java/com/ctrip/framework/apollo/portal/service/AppNamespaceService.java
+++ b/apollo-portal/src/main/java/com/ctrip/framework/apollo/portal/service/AppNamespaceService.java
@@ -135,13 +135,14 @@ public class AppNamespaceService {

     appNamespace.setDataChangeLastModifiedBy(operator);

-    // globally uniqueness check
-    if (appNamespace.isPublic()) {
-      checkAppNamespaceGlobalUniqueness(appNamespace);
-    }
+    // neither public nor private app namespace could have the same name as an existing public one
+    checkPublicAppNamespaceNotExists(appNamespace.getName());

-    if (!appNamespace.isPublic() &&
-        appNamespaceRepository.findByAppIdAndName(appNamespace.getAppId(), appNamespace.getName()) != null) {
+    if (appNamespace.isPublic()) {
+      // public app namespace should be globally unique, so check the private ones of all apps as well
+      checkPrivateAppNamespaceNotExists(appNamespace.getName());
+    } else if (!isAppNamespaceNameUnique(appNamespace.getAppId(), appNamespace.getName())) {
+      // private app namespace only needs to be unique within the app
       throw new BadRequestException("Private AppNamespace " + appNamespace.getName() + " already exists!");
     }

@@ -153,13 +154,15 @@ public class AppNamespaceService {
     return createdAppNamespace;
   }

-  private void checkAppNamespaceGlobalUniqueness(AppNamespace appNamespace) {
-    AppNamespace publicAppNamespace = findPublicAppNamespace(appNamespace.getName());
+  private void checkPublicAppNamespaceNotExists(String namespaceName) {
+    AppNamespace publicAppNamespace = findPublicAppNamespace(namespaceName);
     if (publicAppNamespace != null) {
-      throw new BadRequestException("Public AppNamespace " + appNamespace.getName() + " already exists in appId: " + publicAppNamespace.getAppId() + "!");
+      throw new BadRequestException("Public AppNamespace " + namespaceName + " already exists in appId: " + publicAppNamespace.getAppId() + "!");
     }
+  }

-    List<AppNamespace> privateAppNamespaces = findAllPrivateAppNamespaces(appNamespace.getName());
+  private void checkPrivateAppNamespaceNotExists(String namespaceName) {
+    List<AppNamespace> privateAppNamespaces = findAllPrivateAppNamespaces(namespaceName);

     if (!CollectionUtils.isEmpty(privateAppNamespaces)) {
       Set<String> appIds = Sets.newHashSet();
@@ -171,7 +174,7 @@ public class AppNamespaceService {
       }

       throw new BadRequestException(
-          "Public AppNamespace " + appNamespace.getName() + " already exists as private AppNamespace in appId: "
+          "Public AppNamespace " + namespaceName + " already exists as private AppNamespace in appId: "
               + APP_NAMESPACE_JOINER.join(appIds) + ", etc. Please select another name!");
     }
   }

~~~

**Assistant**

~~~
You can no longer create a private namespace with the same name as an existing public one. In the issue's case, step 2 now fails with `Public AppNamespace dubbo already exists in appId: …!`, so the linked `dubbo` is never silently overridden. All the `apollo-portal` tests pass, including the new ones.

**Cause:** creating a public namespace checked for clashes with every public and private name. Creating a private one only checked names within the same app. A private `dubbo` was therefore accepted next to the public one, and it replaced the linked namespace.

**Fix** (`AppNamespaceService.createAppNamespaceInLocal` in `apollo-portal`): the check against public names now runs for both types. The other rules are unchanged:
- A public name also can't match any app's private namespace.
- A private name must be unique within its app, but different apps can still use the same private name.
- Every app still gets its default `application` namespace.

The web portal and the Open API both create namespaces through this method, so both are covered.

**Tests:** I added six cases to `AppNamespaceServiceTest`. Three failed before the fix: a private name matching a public one in another app, in the same app, and with a format suffix such as `.xml`. The other three confirm behaviour that should stay the same.

**Not changed:**
- **Existing clashes:** an app that already has a private `dubbo` hiding the public one still has to delete it and link the public one again.
- **False success when linking:** linking a namespace that already exists still reports success, as in step 3 of the issue. `NamespaceController.createNamespace` logs errors for each environment without returning them. Showing those errors would change what happens when only some environments fail, so I'd handle it as a separate change.
~~~

Session completed.
